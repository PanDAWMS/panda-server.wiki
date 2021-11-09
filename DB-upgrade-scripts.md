## 9 Nov 2021: creation of METRICS table

```
CREATE TABLE "ATLAS_PANDA"."METRICS"
(
  computingsite VARCHAR2(128),
  gshare VARCHAR2(32),
  data_json CLOB,
  CONSTRAINT ensure_json_metrics CHECK (data_json IS JSON),
  CONSTRAINT METRICS_SITE_GSHARE_UQ UNIQUE (computingsite, gshare)
);
```