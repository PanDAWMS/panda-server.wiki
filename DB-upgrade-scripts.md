### 09 August 2021
```
--------------------------------------------------------
-- Create table
--------------------------------------------------------
  CREATE TABLE "ATLAS_PANDA"."MV_RUNNING_JUMBO_TASK_COUNT"
   (	"CUR_DATE" DATE,
    "VO" VARCHAR2(16 BYTE),
	"CLOUD" VARCHAR2(10 BYTE),
    "PRODSOURCELABEL" VARCHAR2(20 BYTE),
    "USEJUMBO" CHAR(1 BYTE),
    "STATUS" VARCHAR2(64 BYTE),
    "GSHARE" VARCHAR2(32 BYTE),
    "WORKQUEUE_ID" NUMBER(5,0),
    "TASK_COUNT" NUMBER
   ) ;

   COMMENT ON COLUMN "ATLAS_PANDA"."MV_RUNNING_JUMBO_TASK_COUNT"."CUR_DATE" IS 'The timestamp of the Materialized view refresh';
   COMMENT ON COLUMN "ATLAS_PANDA"."MV_RUNNING_JUMBO_TASK_COUNT"."VO" IS 'Virtual organization owning the task';
   COMMENT ON COLUMN "ATLAS_PANDA"."MV_RUNNING_JUMBO_TASK_COUNT"."CLOUD" IS 'cloud (associated with Tier 1) where the job is submitted to';
   COMMENT ON COLUMN "ATLAS_PANDA"."MV_RUNNING_JUMBO_TASK_COUNT"."PRODSOURCELABEL" IS 'activity name of the name such as managed, user, and ddm';
   COMMENT ON COLUMN "ATLAS_PANDA"."MV_RUNNING_JUMBO_TASK_COUNT"."USEJUMBO" IS 'Internal status for Jumbo jobs';
   COMMENT ON COLUMN "ATLAS_PANDA"."MV_RUNNING_JUMBO_TASK_COUNT"."STATUS" IS 'Task status. Only active tasks are considered';
   COMMENT ON COLUMN "ATLAS_PANDA"."MV_RUNNING_JUMBO_TASK_COUNT"."GSHARE" IS 'Global share of the task';
   COMMENT ON COLUMN "ATLAS_PANDA"."MV_RUNNING_JUMBO_TASK_COUNT"."WORKQUEUE_ID" IS 'JEDI Workqueue of the task';
   COMMENT ON COLUMN "ATLAS_PANDA"."MV_RUNNING_JUMBO_TASK_COUNT"."TASK_COUNT" IS 'Number of tasks';
   COMMENT ON TABLE "ATLAS_PANDA"."MV_RUNNING_JUMBO_TASK_COUNT"  IS 'Table (simulating a Materialized View) which collects count for Jumbo Job tasks.';


--------------------------------------------------------
--  DDL for Procedure UPDATE_RUN_JUMBO_COUNT
--------------------------------------------------------
set define off;

  CREATE OR REPLACE PROCEDURE "ATLAS_PANDA"."UPDATE_RUN_JUMBO_COUNT"
AS
BEGIN

-- ver 0.1 , 09 August 2021

-- to easy identify the session and better view on resource usage by setting a dedicated module for the PanDA jobs
DBMS_APPLICATION_INFO.SET_MODULE( module_name => 'PanDA scheduler job', action_name => 'Aggregates data for the Jumbo task count!');
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => sys_context('userenv', 'host') || ' ( ' || sys_context('userenv', 'ip_address') || ' )' );


DELETE from MV_RUNNING_JUMBO_TASK_COUNT;

INSERT INTO MV_RUNNING_JUMBO_TASK_COUNT
  ( cur_date,
    vo,
	cloud,
    prodsourcelabel,
    usejumbo,
    status,
    gshare,
    workqueue_id,
    task_count
  )
  SELECT
    sysdate,
    vo,
	cloud,
    prodsourcelabel,
    usejumbo,
    status,
    gshare,
    workqueue_id,
    COUNT(*) AS task_count
  FROM JEDI_TASKS
  WHERE status IN ('running', 'pending', 'ready')
  AND usejumbo IS NOT NULL
  GROUP BY
    sysdate,
    vo,
	cloud,
    prodsourcelabel,
    usejumbo,
    status,
    gshare,
    workqueue_id;
commit;

DBMS_APPLICATION_INFO.SET_MODULE( module_name => null, action_name => null);
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => null);

end;

/

--------------------------------------------------------
-- Schedule the procedure
--------------------------------------------------------

BEGIN
dbms_scheduler.create_job(
	job_name => 'UPDATE_RUN_JUMBO_COUNT_JOB',
	job_type => 'PLSQL_BLOCK',
	job_action => 'BEGIN UPDATE_RUN_JUMBO_COUNT(); END;',
	start_date => SYSTIMESTAMP,
	repeat_interval => 'FREQ=MINUTELY;INTERVAL=2;',
	auto_drop => TRUE,
	enabled => TRUE,
	comments =>  '');
END;
