# Performance Analysis & Code Corrections
## Function Module: Z_SCE_MOB_SEND_MAIL

**File:** `ZSCE_MLR_MOB/Function Modules/Z_SCE_MOB_SEND_MAIL.fugr.abap`  
**Related FM:** `ZSCM_FCM_FG/Function Modules/Z_SCM_CN_CREATE_DETAILS.fugr.abap`  
**Analysis Date:** 11-Mar-2026  
**Analyzed By:** Cursor AI  
**Issue:** User not receiving consignment note mail immediately — excessive delay in mail delivery.

---

## Root Cause Summary

The entire processing chain runs **synchronously in a single dialog process**:

```
PDF Data Fetch → Z_SCM_CN_CREATE_DETAILS (PDF Build) → Z_DIGI_SIGN_DMS_PFX (Digital Sign)
    → Y_DMS_MAIL_ATTACH (DMS Fetch) → zcl_15cacb_utility=>send_mail (SMTP Send)
```

The calling user's session is **blocked** until every step above completes before the mail is dispatched. In addition, several code-level inefficiencies add unnecessary database overhead to an already heavy process.

---

## Issue Priority Matrix

| # | Priority | Issue | Lines Affected | Effort |
|---|----------|-------|----------------|--------|
| 1 | 🔴 Critical | SELECT statement inside DO loop | 1690–1701 | Low |
| 2 | 🔴 Critical | Fully synchronous mail dispatch | 1914–1984 | Medium |
| 3 | 🟠 Major | SELECT * on heavy tables | 694, 790, 815, 893, 906, 924 | Low |
| 4 | 🟠 Major | Redundant double SELECT on EKKO | 790 & 833 | Low |
| 5 | 🟠 Major | Missing CLIENT SPECIFIED | 1001, 1097, 1138, 1311, 860, 868 | Low |
| 6 | 🟡 Moderate | ENDSELECT loops with UP TO 1 ROWS | Multiple | Low |
| 7 | 🟡 Moderate | SmartForms called 3× in a loop | 1660–1771 | Medium |

---

## Fix 1 — 🔴 CRITICAL: Move SELECT Out of DO Loop (Lines 1690–1701)

### Problem
The `SELECT` on `ZLOG_EXEC_VAR` executes **3 times** inside the `DO 3 TIMES` loop because it is placed inside the loop body. Since the data being fetched does not change between iterations, this is a completely redundant repeated database call.

### Current Code (INCORRECT)
```abap
DO 3 TIMES.
  lw_count = lw_count + 1 .
  IF lw_count = '1'.
    lw_text = 'Consignee Copy'(044).
  ELSEIF lw_count = '2'.
    lw_text = 'Consignor Copy'(045).
  ELSEIF lw_count = '3'.
    lw_text = 'Driver Copy'(047).
  ENDIF.

  "BOC by Gagan/Shubam  RD2K9A4P2W  05/04/2024
  SELECT name active remarks errormsg FROM zlog_exec_var
    INTO TABLE lt_pam
    WHERE name IN (lc_nam,lc_nam1)
    AND   active = abap_true.
  IF sy-subrc = 0.
    SORT : lt_param BY name.
    READ TABLE lt_pam INTO lw_pam WITH KEY name = lc_nam1 BINARY SEARCH.
    IF sy-subrc = 0.
      lv_value1_2 =  lw_pam-remarks.
      lv_value2_2 = lw_pam-errormsg.
    ENDIF.
  ENDIF.
  "EOC by Gagan/Shubam  RD2K9A4P2W  05/04/2024

  CALL FUNCTION lw_fname
    ...
ENDDO.
```

### Corrected Code
```abap
"--- BOC Performance Fix: Move SELECT outside DO loop - fetched once, reused 3 times ---
CLEAR lt_pam[].
SELECT name active remarks errormsg FROM zlog_exec_var CLIENT SPECIFIED
  INTO TABLE lt_pam
  WHERE mandt  = sy-mandt
  AND   name   IN (lc_nam, lc_nam1)
  AND   active = abap_true.
IF sy-subrc = 0.
  SORT lt_pam BY name.
  READ TABLE lt_pam INTO lw_pam WITH KEY name = lc_nam1 BINARY SEARCH.
  IF sy-subrc = 0.
    lv_value1_2 = lw_pam-remarks.
    lv_value2_2 = lw_pam-errormsg.
  ENDIF.
ENDIF.
"--- EOC Performance Fix ---

DO 3 TIMES.
  lw_count = lw_count + 1 .
  IF lw_count = '1'.
    lw_text = 'Consignee Copy'(044).
  ELSEIF lw_count = '2'.
    lw_text = 'Consignor Copy'(045).
  ELSEIF lw_count = '3'.
    lw_text = 'Driver Copy'(047).
  ENDIF.

  " SELECT removed from here — values lv_value1_2 / lv_value2_2 already populated above

  CALL FUNCTION lw_fname
    ...
ENDDO.
```

**Impact:** Eliminates 2 unnecessary DB round-trips per LR mail send.

---

## Fix 2 — 🔴 CRITICAL: Asynchronous Mail Dispatch (Lines 1914–1984)

### Problem
`zcl_15cacb_utility=>send_mail` is called synchronously. The user's session waits for SMTP handshake and delivery confirmation before the FM returns. This is the primary reason users experience a delay in mail receipt — the entire PDF generation + DMS + signing chain must complete before even attempting mail send.

### Step 1 — Create New RFC-Enabled Function Module

Create a new **RFC-enabled** function module `Z_SCE_MOB_SEND_MAIL_ASYNC` in the same function group (`ZSCE_MLR_MOB`) with the following interface:

```abap
FUNCTION Z_SCE_MOB_SEND_MAIL_ASYNC
  IMPORTING
    VALUE(IM_LRNO)       TYPE YLRNO
    VALUE(IM_MAILID)     TYPE AD_SMTPADR
    VALUE(IM_XSTRING)    TYPE XSTRING       " Pre-built PDF binary
    VALUE(IM_SUBJECT)    TYPE SO_OBJ_DES
    VALUE(IM_MIME_TYPE)  TYPE MIMETYPES-TYPE
  EXPORTING
    VALUE(EV_STATUS)     TYPE C.

  " Body of this FM:
  DATA: lt_attachments   TYPE zattach_details_tt,
        lw_attachments   TYPE zattach_details_st,
        lt_recipients    TYPE zehs_email_recipients_tt,
        lw_recipients    TYPE zehs_email_recipients_st,
        lt_email_content TYPE bcsy_text,
        lw_email_content TYPE soli,
        lw_status        TYPE c,
        lt_note_string   TYPE ccrctt_string,
        lw_note_string   TYPE LINE OF ccrctt_string.

  CONSTANTS: lc_to TYPE zehs_email_type VALUE 'TO'.

  " Build attachment
  lw_attachments-content  = im_xstring.
  CONCATENATE im_lrno '.pdf'(024) INTO lw_attachments-filename.
  lw_attachments-mimetype = im_mime_type.
  APPEND lw_attachments TO lt_attachments.

  " Build recipient
  lw_recipients-email_type = lc_to.
  lw_recipients-mail_id    = im_mailid.
  APPEND lw_recipients TO lt_recipients.

  " Build email body
  CONCATENATE 'Kindly find the attachment for LR No. '(025) im_lrno
    INTO lw_email_content-line SEPARATED BY space.
  APPEND lw_email_content TO lt_email_content.
  CLEAR ww_email_content.

  CALL METHOD zcl_abap=>get_email_content
    IMPORTING et_line = lt_note_string.
  LOOP AT lt_note_string INTO lw_note_string.
    lw_email_content-line = lw_note_string.
    APPEND lw_email_content TO lt_email_content.
    CLEAR lw_email_content.
  ENDLOOP.

  " Send mail
  CALL METHOD zcl_15cacb_utility=>send_mail
    EXPORTING
      im_subject       = im_subject
      im_sender        = sy-uname
      it_recipients    = lt_recipients
      it_email_content = lt_email_content
      im_content_type  = 'HTM'
      it_attachments   = lt_attachments
    IMPORTING
      ex_status        = lw_status.

  ev_status = lw_status.

ENDFUNCTION.
```

### Step 2 — Replace Synchronous Send in Z_SCE_MOB_SEND_MAIL

**Current Code (Lines 1914–1984) — REPLACE:**
```abap
  IF i_mail_skip IS INITIAL. "Kalpesh 15.06.2023

    CONCATENATE: 'Consignment No. :'(023) im_lrno INTO lw_subject.
    IF lv_conf = 'X'.
      lw_attachments-content =  lw_out-xstring.
      ...
    ELSE.
      lw_attachments-content = lw_xstring.
      ...
    ENDIF.
    ...
    CALL METHOD zcl_15cacb_utility=>send_mail
      ...
    IF lw_status EQ abap_true.
      ...
    ENDIF.

  ENDIF.
```

**Corrected Code:**
```abap
  IF i_mail_skip IS INITIAL.

    CONCATENATE: 'Consignment No. :'(023) im_lrno INTO lw_subject.

    " Determine which xstring to use (signed or unsigned)
    DATA lv_send_xstring TYPE xstring.
    IF lv_conf = 'X'.
      lv_send_xstring = lw_out-xstring.
    ELSE.
      lv_send_xstring = lw_xstring.
    ENDIF.
    CLEAR lv_conf.

    CALL FUNCTION 'SDOK_MIMETYPE_GET'
      EXPORTING  extension = 'PDF'
      IMPORTING  mimetype  = lw_mime_type.

    "--- BOC Performance Fix: Dispatch mail asynchronously ---
    CALL FUNCTION 'Z_SCE_MOB_SEND_MAIL_ASYNC'
      IN BACKGROUND TASK
      DESTINATION 'NONE'
      EXPORTING
        im_lrno      = im_lrno
        im_mailid    = im_mailid
        im_xstring   = lv_send_xstring
        im_subject   = lw_subject
        im_mime_type = lw_mime_type.
    COMMIT WORK.   " Triggers background LUW — mail sent in background WP
    "--- EOC Performance Fix ---

    " Return queued-success to caller immediately
    lw_return-type    = lc_s.
    lw_return-message = 'Mail queued for sending'(026).
    APPEND lw_return TO et_return.
    CLEAR lw_return.

  ENDIF.
```

**Impact:** The calling user's session is released immediately after PDF is ready. Mail is delivered within seconds by a background work process without holding up the dialog.

> **Note:** `COMMIT WORK` after `CALL FUNCTION ... IN BACKGROUND TASK` is mandatory — it triggers the background LUW. Ensure no open DB LUW conflicts exist at this point in the program flow.

---

## Fix 3 — 🟠 MAJOR: Replace SELECT * with Specific Field Lists

### 3a. ZPTC_LRPO — Line 694

**Current:**
```abap
SELECT *
  FROM zptc_lrpo CLIENT SPECIFIED
  INTO TABLE lt_zptc_lrpo
  WHERE mandt = sy-mandt
  AND   lr_no = im_lrno.
```

**Corrected:**
```abap
SELECT ebeln ebelp shnumber mblnr exnum exdat
       quantity_l goods_val truck_no vbeln_d meins
       load_temp density material azone lzone
       vendor_code name1 lr_no created_on
  FROM zptc_lrpo CLIENT SPECIFIED
  INTO CORRESPONDING FIELDS OF TABLE lt_zptc_lrpo
  WHERE mandt = sy-mandt
  AND   lr_no = im_lrno.
```

---

### 3b. EKKO — Line 790 (First read — for PSU vendor check)

**Current:**
```abap
SELECT SINGLE *
  FROM  ekko CLIENT SPECIFIED
  INTO lw_ekko
  WHERE mandt  = sy-mandt
  AND ebeln  = lw_ponum.
```

**Corrected:**
```abap
SELECT SINGLE ebeln bukrs lifnr reswk bsart inco2
  FROM ekko CLIENT SPECIFIED
  INTO CORRESPONDING FIELDS OF lw_ekko
  WHERE mandt = sy-mandt
  AND   ebeln = lw_ponum.
```

---

### 3c. YTTSTM0001 — Line 815

**Current:**
```abap
SELECT SINGLE *
  FROM yttstm0001 CLIENT SPECIFIED
  INTO lw_yttstm0001
  WHERE mandt = sy-mandt
  AND   truck_no = lw_truck.
```

**Corrected:**
```abap
SELECT SINGLE truck_no truck_type transptrcd
  FROM yttstm0001 CLIENT SPECIFIED
  INTO CORRESPONDING FIELDS OF lw_yttstm0001
  WHERE mandt    = sy-mandt
  AND   truck_no = lw_truck.
```

---

### 3d. T001W — Line 893

**Current:**
```abap
SELECT  *
  FROM t001w CLIENT SPECIFIED
  INTO TABLE lt_t001w
  WHERE mandt = sy-mandt
  AND   werks IN lt_werks_r_t.
```

**Corrected:**
```abap
SELECT werks kunnr adrnr stras regio j_1bbranch
  FROM t001w CLIENT SPECIFIED
  INTO CORRESPONDING FIELDS OF TABLE lt_t001w
  WHERE mandt = sy-mandt
  AND   werks IN lt_werks_r_t.
```

---

### 3e. J_1IMOCUST — Line 906

**Current:**
```abap
SELECT *
  FROM j_1imocust CLIENT SPECIFIED
  INTO TABLE lt_j_1imocust
  FOR ALL ENTRIES IN lt_t001w_t
  WHERE mandt = sy-mandt
  AND   kunnr = lt_t001w_t-kunnr.
```

**Corrected:**
```abap
SELECT kunnr j_1itinno j_1icstno j_1ilstno
  FROM j_1imocust CLIENT SPECIFIED
  INTO CORRESPONDING FIELDS OF TABLE lt_j_1imocust
  FOR ALL ENTRIES IN lt_t001w_t
  WHERE mandt = sy-mandt
  AND   kunnr = lt_t001w_t-kunnr.
```

---

### 3f. ADRC — Line 924

**Current:**
```abap
SELECT *
  FROM adrc CLIENT SPECIFIED
  INTO TABLE lt_adrc
  FOR ALL ENTRIES IN lt_t001w_t
  WHERE client     = sy-mandt
  AND   addrnumber = lt_t001w_t-adrnr.
```

**Corrected:**
```abap
SELECT addrnumber name1 name2 name3 name4
       city1 transpzone street str_suppl1
  FROM adrc CLIENT SPECIFIED
  INTO CORRESPONDING FIELDS OF TABLE lt_adrc
  FOR ALL ENTRIES IN lt_t001w_t
  WHERE client     = sy-mandt
  AND   addrnumber = lt_t001w_t-adrnr.
```

---

## Fix 4 — 🟠 MAJOR: Eliminate Redundant Double SELECT on EKKO

### Problem
EKKO is read twice — once for `lw_ponum` (Line 790) and again for `lw_po` (Line 833). In the majority of cases, `lw_po` and `lw_ponum` point to the **same purchase order** since both are assigned from `<lfs_lrpo>-ebeln`.

### Current Code (Lines 790–843)
```abap
" First read — Line 790
SELECT SINGLE *
  FROM  ekko CLIENT SPECIFIED
  INTO lw_ekko
  WHERE mandt  = sy-mandt
  AND ebeln  = lw_ponum.
IF sy-subrc EQ 0.
  CALL FUNCTION 'Z_SCE_MOB_PSUVEN_MLR'
    ...
ENDIF.
...
" Second read — Line 833 (same table, possibly same key)
SELECT SINGLE *
  FROM  ekko CLIENT SPECIFIED
  INTO lw_ekko
  WHERE mandt  = sy-mandt
  AND ebeln  = lw_po.
IF sy-subrc EQ 0.
  IF lw_ekko-reswk IS NOT INITIAL.
    ...
  ENDIF.
ENDIF.
```

### Corrected Code
```abap
DATA lw_ekko_cached TYPE ekko.   " Add to DATA declarations

" First read — Line 790 (unchanged logic, just cache the result)
SELECT SINGLE ebeln bukrs lifnr reswk bsart inco2
  FROM ekko CLIENT SPECIFIED
  INTO CORRESPONDING FIELDS OF lw_ekko
  WHERE mandt = sy-mandt
  AND   ebeln = lw_ponum.
IF sy-subrc EQ 0.
  lw_ekko_cached = lw_ekko.   " Cache for reuse
  CALL FUNCTION 'Z_SCE_MOB_PSUVEN_MLR'
    ...
ENDIF.
...
" Second read — Line 833 (replaced with cache check)
IF lw_po = lw_ponum AND lw_ekko_cached IS NOT INITIAL.
  lw_ekko = lw_ekko_cached.      " Reuse cached EKKO — no DB hit
  sy-subrc = 0.
ELSE.
  SELECT SINGLE ebeln bukrs lifnr reswk bsart inco2
    FROM ekko CLIENT SPECIFIED
    INTO CORRESPONDING FIELDS OF lw_ekko
    WHERE mandt = sy-mandt
    AND   ebeln = lw_po.
ENDIF.
IF sy-subrc EQ 0.
  IF lw_ekko-reswk IS NOT INITIAL.
    lw_werks_r-low = lw_ekko-reswk.
    APPEND lw_werks_r TO lt_werks_r.
  ENDIF.
ENDIF.
```

**Impact:** Eliminates 1 DB round-trip to a frequently-accessed large table (EKKO).

---

## Fix 5 — 🟠 MAJOR: Add Missing CLIENT SPECIFIED

Several `SELECT` statements are missing `CLIENT SPECIFIED` and the `mandt` filter, which prevents proper primary-key index usage and may cause unintended cross-client reads.

### 5a. ZLOG_EXEC_VAR — Line 1001

**Current:**
```abap
SELECT name
       function
       werks
       lgort FROM zlog_exec_var INTO TABLE lt_zlog_exec_var WHERE name = 'ZSCM_CN_MOB_APP_ADDRESS'.
```

**Corrected:**
```abap
SELECT name function werks lgort
  FROM zlog_exec_var CLIENT SPECIFIED
  INTO TABLE lt_zlog_exec_var
  WHERE mandt = sy-mandt
  AND   name  = 'ZSCM_CN_MOB_APP_ADDRESS'.
```

---

### 5b. ZLOG_EXEC_VAR — Line 1097 (ELSE branch)

**Current:**
```abap
SELECT name
       function
       werks
       lgort FROM zlog_exec_var INTO TABLE lt_zlog_exec_var WHERE name      = 'ZSCM_CN_MOB_APP_ADDRESS'
                                                            AND   function  = lw_ymogphdr-bukrs
                                                            AND   werks     = lw_ymogpdtl-werks
                                                            AND   lgort     = lw_ymogpdtl-lgort.
```

**Corrected:**
```abap
SELECT name function werks lgort
  FROM zlog_exec_var CLIENT SPECIFIED
  INTO TABLE lt_zlog_exec_var
  WHERE mandt    = sy-mandt
  AND   name     = 'ZSCM_CN_MOB_APP_ADDRESS'
  AND   function = lw_ymogphdr-bukrs
  AND   werks    = lw_ymogpdtl-werks
  AND   lgort    = lw_ymogpdtl-lgort.
```

---

### 5c. ZSDLOGISTICS — Line 1138

**Current:**
```abap
SELECT zchtyp INTO lw_zchtyp UP TO 1 ROWS
    FROM zsdlogistics WHERE ordno = lw_ekko-ebeln.
ENDSELECT .
```

**Corrected:**
```abap
SELECT SINGLE zchtyp
  FROM zsdlogistics CLIENT SPECIFIED
  INTO lw_zchtyp
  WHERE mandt = sy-mandt
  AND   ordno = lw_ekko-ebeln.
```

---

### 5d. VTTP — Lines 1311–1317

**Current:**
```abap
REFRESH:lt_vttp.
SELECT vbeln
  FROM vttp
  INTO TABLE lt_vttp
  WHERE tknum = lw_shpnum.
IF sy-subrc = 0.
  SORT lt_vttp BY vbeln.
ENDIF.
```

**Corrected:**
```abap
REFRESH lt_vttp.
SELECT vbeln
  FROM vttp CLIENT SPECIFIED
  INTO TABLE lt_vttp
  WHERE mandt = sy-mandt
  AND   tknum = lw_shpnum.
IF sy-subrc = 0.
  SORT lt_vttp BY vbeln.
ENDIF.
```

---

### 5e. YMOGPHDR — Line 860

**Current:**
```abap
SELECT trntyp docyr docno lifnr bukrs werks lgort ogpno
FROM ymogphdr
INTO TABLE lt_ymogphdr
FOR ALL ENTRIES IN lt_ogp
WHERE ogpno = lt_ogp-ogp.
```

**Corrected:**
```abap
SELECT trntyp docyr docno lifnr bukrs werks lgort ogpno
  FROM ymogphdr CLIENT SPECIFIED
  INTO TABLE lt_ymogphdr
  FOR ALL ENTRIES IN lt_ogp
  WHERE mandt = sy-mandt
  AND   ogpno = lt_ogp-ogp.
```

---

### 5f. YMOGPDTL — Line 868

**Current:**
```abap
SELECT trntyp docyr docno werks lgort
FROM ymogpdtl
INTO TABLE lt_ymogpdtl
FOR ALL ENTRIES IN lt_ymogphdr
WHERE trntyp = lt_ymogphdr-trntyp
AND   docyr = lt_ymogphdr-docyr
AND   docno = lt_ymogphdr-docno.
```

**Corrected:**
```abap
SELECT trntyp docyr docno werks lgort
  FROM ymogpdtl CLIENT SPECIFIED
  INTO TABLE lt_ymogpdtl
  FOR ALL ENTRIES IN lt_ymogphdr
  WHERE mandt  = sy-mandt
  AND   trntyp = lt_ymogphdr-trntyp
  AND   docyr  = lt_ymogphdr-docyr
  AND   docno  = lt_ymogphdr-docno.
```

---

## Fix 6 — 🟡 MODERATE: Replace ENDSELECT Loops with SELECT SINGLE

`SELECT ... UP TO 1 ROWS ... ENDSELECT` should be replaced with `SELECT SINGLE` for single-record reads.

### 6a. /OBIZ/ZMB_BEITM — Line 1201

**Current:**
```abap
SELECT doctype docno docyear version
  INTO lw_doc
  FROM /obiz/zmb_beitm CLIENT SPECIFIED UP TO 1 ROWS
  FOR ALL ENTRIES IN lt_zptc_lrpo_t
  WHERE mandt = sy-mandt
  AND scn_no = lt_zptc_lrpo_t-vbeln_d.
ENDSELECT.
```

**Corrected:**
```abap
" Read first entry to get scn_no, then single select
READ TABLE lt_zptc_lrpo_t INDEX 1 INTO DATA(lw_lrpo_t_first).
IF sy-subrc = 0.
  SELECT SINGLE doctype docno docyear version
    INTO lw_doc
    FROM /obiz/zmb_beitm CLIENT SPECIFIED
    WHERE mandt  = sy-mandt
    AND   scn_no = lw_lrpo_t_first-vbeln_d.
ENDIF.
```

---

### 6b. /OBIZ/RIMP_PRTMS — Line 1218

**Current:**
```abap
SELECT description
  INTO lw_from UP TO 1 ROWS
  FROM /obiz/rimp_prtms CLIENT SPECIFIED
  WHERE mandt = sy-mandt
  AND portcode = lw_regnport.
ENDSELECT.
```

**Corrected:**
```abap
SELECT SINGLE description
  INTO lw_from
  FROM /obiz/rimp_prtms CLIENT SPECIFIED
  WHERE mandt    = sy-mandt
  AND   portcode = lw_regnport.
```

---

### 6c. /OBIZ/RIMP_PRTMS — Line 1230

**Current:**
```abap
SELECT description
  INTO lw_regnport_desc
  FROM /obiz/rimp_prtms CLIENT SPECIFIED UP TO 1 ROWS
  WHERE mandt = sy-mandt
  AND portcode = lw_regnport.
ENDSELECT.
```

**Corrected:**
```abap
SELECT SINGLE description
  INTO lw_regnport_desc
  FROM /obiz/rimp_prtms CLIENT SPECIFIED
  WHERE mandt    = sy-mandt
  AND   portcode = lw_regnport.
```

---

### 6d. YRTLADRC — Line 1463

**Current:**
```abap
SELECT name1
  FROM yrtladrc
  UP TO 1 ROWS
  INTO lw_name75
  WHERE addrnumber = lw_fcpl.
ENDSELECT.
```

**Corrected:**
```abap
SELECT SINGLE name1
  INTO lw_name75
  FROM yrtladrc
  WHERE addrnumber = lw_fcpl.
```

---

## Fix 7 — 🟡 MODERATE: Consolidate SmartForms Copies

### Problem
SmartForms is called **3 times** in `DO 3 TIMES` (Lines 1660–1771) — once per copy (Consignee, Consignor, Driver). Each SmartForms call has significant overhead in the print framework.

### Current Approach
```abap
DO 3 TIMES.
  " Set lw_text to copy label
  CALL FUNCTION lw_fname        " SmartForms FM — called 3 times
    EXPORTING
      i_text = lw_text
      ...
    IMPORTING
      job_output_info = lw_job_output.
  APPEND LINES OF lw_job_output-otfdata TO lt_otp.
ENDDO.
```

### Recommended Approach
Pass the total number of copies and all copy labels as a table/structure to the SmartForms form. Inside the form, use a loop to print each copy within a **single FM invocation**. This reduces SmartForms framework overhead from 3 calls to 1 call.

```abap
" Build copy labels table
DATA: lt_copy_labels TYPE TABLE OF char30,
      lv_copy_label  TYPE char30.

lv_copy_label = 'Consignee Copy'(044).  APPEND lv_copy_label TO lt_copy_labels.
lv_copy_label = 'Consignor Copy'(045).  APPEND lv_copy_label TO lt_copy_labels.
lv_copy_label = 'Driver Copy'(047).     APPEND lv_copy_label TO lt_copy_labels.

" Single SmartForms call with copy table
CALL FUNCTION lw_fname
  EXPORTING
    control_parameters = lw_control_param
    output_options     = lw_options
    ...other params...
  IMPORTING
    job_output_info    = lw_job_output
  TABLES
    gt_item            = lt_item
    gt_copy_labels     = lt_copy_labels.   " New table parameter in form
```

> **Note:** This requires a corresponding change to the SmartForms form `ZPTC_FCPL_LR_A4_2` to accept and loop over the copy labels table. Assess feasibility with the functional team.

---

## Execution Plan — Recommended Implementation Order

| Step | Fix | Effort | Risk | Expected Gain |
|------|-----|--------|------|---------------|
| 1 | Add CLIENT SPECIFIED (Fix 5a–5f) | 1 hour | None | Low-Medium |
| 2 | Move SELECT out of DO loop (Fix 1) | 30 min | None | Medium |
| 3 | Replace SELECT * (Fix 3a–3f) | 2 hours | Low | Medium |
| 4 | Eliminate redundant EKKO read (Fix 4) | 1 hour | Low | Low-Medium |
| 5 | Replace ENDSELECT with SELECT SINGLE (Fix 6) | 1 hour | None | Low |
| 6 | Async mail dispatch (Fix 2) | 4–6 hours | Medium | **Very High** |
| 7 | Consolidate SmartForms copies (Fix 7) | 1–2 days | Medium | Medium-High |

---

## Testing Checklist After Applying Fixes

- [ ] Test with an LR that has a valid shipment number (FCM path via `Z_SCM_CN_CREATE_DETAILS`)
- [ ] Test with an LR without shipment (Non-FCM path — SmartForms)
- [ ] Test with PSU vendor (`lw_psu_vend_frm = abap_true` path)
- [ ] Test with `I_MAIL_SKIP = 'X'` to verify skip logic still works
- [ ] Test with import scenario (`lw_imp_flag = abap_true`)
- [ ] Test with material LR (`lw_mat_lr = abap_true`)
- [ ] Verify mail is received when async dispatch (Fix 2) is applied
- [ ] Verify DMS document number (`EV_DOCNR`) is still populated correctly
- [ ] Run SM50/SM66 during execution to verify no long-running dialog processes after Fix 2

---

## Additional Recommendations

### A. SM59 Destination for Async Dispatch
After creating `Z_SCE_MOB_SEND_MAIL_ASYNC` as RFC-enabled, use `DESTINATION 'NONE'` for local asynchronous background processing. No new RFC destination configuration is required.

### B. Error Handling for Background Mail
Since the mail send is now asynchronous, create a monitoring report (e.g., `ZSCE_MAIL_MONITOR`) that reads a custom logging table populated by `Z_SCE_MOB_SEND_MAIL_ASYNC` on success/failure, so operations can track and retry failed deliveries.

### C. DB Index Review
Request the BASIS/DBA team to verify that the following tables have appropriate secondary indexes for the WHERE conditions used in this FM:
- `ZPTC_LRPO` on `(MANDT, LR_NO)`
- `ZLOG_EXEC_VAR` on `(MANDT, NAME, ACTIVE)`
- `YSIGN_EX_INVOICE` on `(MANDT, REFDOCNO)`
- `ZPOLICYTEXT` on `(MANDT, SPART, WERKS)`

---

*Document prepared for SAP ABAP performance optimization — Z_SCE_MOB_SEND_MAIL function module.*  
*All line numbers reference the file: `ZSCE_MLR_MOB/Function Modules/Z_SCE_MOB_SEND_MAIL.fugr.abap`*
