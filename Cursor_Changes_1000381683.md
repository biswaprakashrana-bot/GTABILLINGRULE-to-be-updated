# Cursor Changes - Ticket 1000381683

## What Cursor Did
- Analyzed FM `Z_SCME_CHANGE_TDN` and related DDIC/table data.
- Identified missing handling for `GTABILLINGRULE` in FM mapping logic.
- Prepared ABAP insertion for billing-rule mapping into `ZEM_EVNT_ITEM` flow.

## ABAP Change Suggested
Insert in `CASE lw_fieldnames-fieldname`:

```abap
              WHEN 'GTABILLINGRULE'.
                lw_zevt_id = lc_shp_hdr.               " 'Z_SCM_SHP_HDR'
                lw_zfld_name = 'Z_GTA_BILL_RULE'.      " Keep in sync with ZEM_FIELDMAP
                ASSIGN i_ship_header-gtabillingrule TO <lfs_field_val>.
```

## Why Needed
- `GTABILLINGRULE` exists in `ZSHIPMNT_HEADER` but was not mapped in FM.
- Without this branch, billing-rule value is never appended to `gt_zem_evnt_item`.
- So `MODIFY zem_evnt_item FROM TABLE gt_zem_evnt_item` cannot persist it.

## Dependency
Ensure `ZEM_FIELDMAP` has matching entry for shipment object/event/field and correct `ZFLD_TYPE`.
