```
ALTER TABLE "ATLAS_PANDA"."MV_JOBSACTIVE4_STATS" ADD ("RESOURCE_TYPE" VARCHAR2(56 BYTE));


--------------------------------------------------------
--  DDL for Table MV_JOBSACTIVE4_STATS
--------------------------------------------------------

  CREATE TABLE "ATLAS_PANDA"."MV_JOBSACTIVE4_STATS" 
   (    ...,
        "RESOURCE_TYPE" VARCHAR2(56 BYTE);
   ) ;

   ...
   COMMENT ON COLUMN "ATLAS_PANDA"."MV_JOBSACTIVE4_STATS"."VO" IS 'Virtual organization ';
   COMMENT ON COLUMN "ATLAS_PANDA"."MV_JOBSACTIVE4_STATS"."WORKQUEUE_ID" IS 'Work queue identifier';
   COMMENT ON COLUMN "ATLAS_PANDA"."MV_JOBSACTIVE4_STATS"."RESOURCE_TYPE" IS 'Resource type (SCORE, MCORE...)';


--------------------------------------------------------
--  DDL for Procedure UPDATE_JOBSACTIVE_STATS
--------------------------------------------------------
set define off;

  CREATE OR REPLACE PROCEDURE "ATLAS_PANDA"."UPDATE_JOBSACTIVE_STATS" 
AS
BEGIN

-- 2026 02 23, ver 1.4 , added RESOURCE_TYPE column
-- ver 1.3 , last modified on 2nd September 2024
-- added NUM_OF_CORES columns
-- ver 1.2 , last modified on 2th July 2013
-- added VO and WORKQUEUE_ID columns

-- to easy identify the session and better view on resource usage by setting a dedicated module for the PanDA jobs
DBMS_APPLICATION_INFO.SET_MODULE( module_name => 'PanDA scheduler job', action_name => 'Aggregates data for the active jobs!');
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => sys_context('userenv', 'host') || ' ( ' || sys_context('userenv', 'ip_address') || ' )' );


DELETE from mv_jobsactive4_stats;

INSERT INTO mv_jobsactive4_stats
  (CUR_DATE,
  CLOUD,
  COMPUTINGSITE,
  COUNTRYGROUP,
  WORKINGGROUP,
  RELOCATIONFLAG,
  JOBSTATUS,
  PROCESSINGTYPE,
  PRODSOURCELABEL,
  CURRENTPRIORITY,
  VO,
  WORKQUEUE_ID,
  NUM_OF_JOBS,
  NUM_OF_CORES,
  RESOURCE_TYPE
  )
  SELECT
    sysdate,
    cloud,
    computingSite,
    countrygroup,
    workinggroup,
    relocationflag,
    jobStatus,
    processingType,
    prodSourceLabel,
    TRUNC(currentPriority, -1) AS currentPriority,
    VO,
    WORKQUEUE_ID,
    COUNT(*)  AS num_of_jobs,
    SUM(COALESCE(actualcorecount, corecount)) AS num_of_cores,
    RESOURCE_TYPE
  FROM jobsActive4
  GROUP BY
    sysdate,
    cloud,
    computingSite,
    countrygroup,
    workinggroup,
    relocationflag,
    jobStatus,
    processingType,
    prodSourceLabel,
    TRUNC(currentPriority, -1),
    VO,
    WORKQUEUE_ID,
    RESOURCE_TYPE;
commit;

DBMS_APPLICATION_INFO.SET_MODULE( module_name => null, action_name => null);
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => null);

end;

/
```