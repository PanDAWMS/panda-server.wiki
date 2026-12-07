## 07 Dec 2026 (DB version 0.1.11): Widen USERS.DN, too short for some real DNs
```
ALTER TABLE "ATLAS_PANDAMETA"."USERS" MODIFY ("DN" VARCHAR2(255 BYTE));

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=1, patch=11 where component ='PanDA';
```
## 01 Dec 2026 (DB version 0.1.10): Add column to relax locality check per dataset (ATLASPANDA-1936)
```
ALTER TABLE "ATLAS_PANDA"."JEDI_DATASETS" ADD ("LASTFROZENTIME" DATE);

COMMENT ON COLUMN "ATLAS_PANDA"."JEDI_DATASETS"."LASTFROZENTIME" IS 'Set every time the record is frozen. FROZENTIME keeps when it was frozen first. Both are unset once the record is no longer frozen';

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=1, patch=10 where component ='PanDA';
```
## 17 Nov 2026 (DB version 0.1.9): Add table to record task command history (ATLASPANDA-1919)

```
--------------------------------------------------------
--  DDL for Sequence TASKS_COMMANDLOG_ID_SEQ
--------------------------------------------------------

CREATE SEQUENCE "ATLAS_PANDA"."TASKS_COMMANDLOG_ID_SEQ"
  MINVALUE 1 MAXVALUE 999999999999 INCREMENT BY 1 START WITH 1 CACHE 20 NOORDER NOCYCLE;

--------------------------------------------------------
--  DDL for Table TASKS_COMMANDLOG
--------------------------------------------------------

CREATE TABLE "ATLAS_PANDA"."TASKS_COMMANDLOG" (
  "COMMAND_ID"    NUMBER(12,0)       NOT NULL,
  "JEDITASKID"    NUMBER(11,0)       NOT NULL,
  "COMMAND"       VARCHAR2(64 BYTE)  NOT NULL,
  "PARAMETERS"    CLOB,
  "REQUESTER"     VARCHAR2(256 BYTE),
  "PROD_ROLE"     NUMBER(1,0),
  "CLIENT_ADDR"   VARCHAR2(64 BYTE),
  "SERVER_HOST"   VARCHAR2(128 BYTE),
  "COMMAND_TIME"  TIMESTAMP(6)       NOT NULL,
  "STATUS"        VARCHAR2(16 BYTE)  NOT NULL,
  "STATUS_TIME"   TIMESTAMP(6)       NOT NULL,
  "STATUS_REASON" VARCHAR2(256 BYTE),
  "RESPONSE"      CLOB,
  "RESPONSE_TIME" TIMESTAMP(6),
  CONSTRAINT "TASKS_COMMANDLOG_PARAMS_JSON" CHECK ("PARAMETERS" IS JSON (STRICT)),
  CONSTRAINT "TASKS_COMMANDLOG_RESPONSE_JSON" CHECK ("RESPONSE" IS JSON (STRICT))
)
PARTITION BY RANGE ("COMMAND_TIME")
INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) (
    PARTITION "P_BASE" VALUES LESS THAN (TO_DATE('2026-12-01', 'YYYY-MM-DD'))
);

COMMENT ON TABLE "ATLAS_PANDA"."TASKS_COMMANDLOG" IS 'Task commands received through the PanDA API, one row per task per command, with what became of each command';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."COMMAND_ID" IS 'ID of the API request, from TASKS_COMMANDLOG_ID_SEQ. Shared by the rows of a request that targets several tasks';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."JEDITASKID" IS 'Task the command targets';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."COMMAND" IS 'Name of the API endpoint, e.g. retry or change_attribute';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."PARAMETERS" IS 'Arguments of the request other than the task ID, as JSON';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."REQUESTER" IS 'User name of the requester, the compact form of the DN';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."PROD_ROLE" IS '1 if the requester had a production role, otherwise 0';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."CLIENT_ADDR" IS 'Address of the client that sent the command';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."SERVER_HOST" IS 'PanDA server host that received the command';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."COMMAND_TIME" IS 'Time the command was received, in UTC';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."STATUS" IS 'Where the command is: received, responded, error, queued, accepted, rejected or superseded';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."STATUS_TIME" IS 'Time STATUS last changed, in UTC';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."STATUS_REASON" IS 'Why STATUS moved on from queued: the task status change, the reason JEDI rejected it, or the command that superseded it';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."RESPONSE" IS 'Response the API returned to the client, as JSON';
COMMENT ON COLUMN "ATLAS_PANDA"."TASKS_COMMANDLOG"."RESPONSE_TIME" IS 'Time the API returned the response, in UTC';

ALTER TABLE "ATLAS_PANDA"."TASKS_COMMANDLOG" ADD CONSTRAINT "TASKS_COMMANDLOG_PK"
  PRIMARY KEY ("COMMAND_ID", "JEDITASKID", "COMMAND_TIME")
  USING INDEX LOCAL (PARTITION "P_BASE") ENABLE;
CREATE INDEX "ATLAS_PANDA"."TASKS_COMMANDLOG_TASKID_IDX"
  ON "ATLAS_PANDA"."TASKS_COMMANDLOG" ("JEDITASKID") LOCAL;

--------------------------------------------------------
--  DDL for Procedure TASKS_COMMANDLOG_SL_WINDOW
--------------------------------------------------------
set define off;

CREATE OR REPLACE PROCEDURE "ATLAS_PANDA"."TASKS_COMMANDLOG_SL_WINDOW" (MONTHS_OFFSET NUMBER DEFAULT 13) AUTHID DEFINER
AS
-- Procedure for sustaining a MONTHS_OFFSET months sliding window in the ATLAS_PANDA.TASKS_COMMANDLOG table,
-- which has automatic INTERVAL partitioning NUMTOYMINTERVAL(1,'MONTH') on COMMAND_TIME.
-- The default is to keep data for at least the last 13 months.

resource_busy EXCEPTION;
PRAGMA exception_init (resource_busy,-54);

stmt VARCHAR2(4000);
TYPE part_names IS TABLE OF VARCHAR2(30) INDEX BY BINARY_INTEGER;
coll_parts part_names;
messg VARCHAR2(10);

BEGIN

-- ver 1.0

-- Note: Oracle does NOT allow dropping of the last remaining non-interval partition (ORA-14758)! That is why is better to have INTERVAL = 'YES' condition in the WHERE clause
-- get the partitions older than the last MONTHS_OFFSET partitions (months)

SELECT partition_name BULK COLLECT INTO coll_parts
FROM USER_TAB_PARTITIONS
WHERE table_name = 'TASKS_COMMANDLOG'
AND INTERVAL = 'YES' AND partition_position <= (SELECT MAX(partition_position) - (MONTHS_OFFSET - 1) FROM USER_TAB_PARTITIONS WHERE table_name = 'TASKS_COMMANDLOG' );

-- do NOT drop partitions that are within MONTHS_OFFSET months from now. In that case exit the procedure
IF (coll_parts.COUNT <= 0) THEN
	stmt:= 'USER DEFINED INFO: There are NOT partitions with data older than ' || to_char(MONTHS_OFFSET) || ' months for drop!';
	-- this RAISE call is commented out as the procedure will be called from within a daily scheduler job and would be not good to be shown error on the shifters page
	-- RAISE_APPLICATION_ERROR(-20101, stmt );
	return;
END IF;

-- Verification and partition drop part --

FOR j IN 1 .. coll_parts.COUNT LOOP

	-- for each candidate partition check whether the MAX(command_time) is actually older than MONTHS_OFFSET months
	stmt := 'SELECT (CASE WHEN MAX(command_time) < ADD_MONTHS(SYSDATE, -' || to_char(MONTHS_OFFSET) || ') THEN ''OK'' ELSE ''NOT OK'' END ) FROM ATLAS_PANDA.TASKS_COMMANDLOG PARTITION ( ' || coll_parts(j) || ')' ;
	EXECUTE IMMEDIATE stmt INTO messg;

	IF (messg = 'OK') THEN
		stmt := 'ALTER TABLE ATLAS_PANDA.TASKS_COMMANDLOG DROP PARTITION ' || coll_parts(j) || ' UPDATE GLOBAL INDEXES';

		-- loop until gets exclusive lock on the table
		LOOP
		   BEGIN
			EXECUTE IMMEDIATE stmt;
		     	EXIT;
		   EXCEPTION
    			WHEN resource_busy THEN DBMS_LOCK.sleep(1);
		   END;
		END LOOP;
	END IF;

END LOOP;

END TASKS_COMMANDLOG_SL_WINDOW;

/


--------------------------------------------------------
--  Scheduled job: run TASKS_COMMANDLOG_SL_WINDOW daily
--------------------------------------------------------

BEGIN
    dbms_scheduler.create_job(
        job_name        => 'PANDA_TASKS_COMMANDLOG_SLWINDOW',
        job_type        => 'PLSQL_BLOCK',
        job_action      => 'BEGIN ATLAS_PANDA.TASKS_COMMANDLOG_SL_WINDOW(13); END;',
        start_date      => SYSTIMESTAMP,
        repeat_interval => 'FREQ=DAILY;INTERVAL=1',
        auto_drop       => FALSE,
        enabled         => TRUE,
        comments        => 'Sustains 13 months of data sliding window on the TASKS_COMMANDLOG table! The table is partitioned monthly using the automatic INTERVAL approach'
    );
END;
/

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=1, patch=9 where component ='PanDA';
```

## 29 Sept 2026 (DB version 0.1.8): Add table for pilot attributes and job to clean old partitions

```
--------------------------------------------------------
--  DDL for Table PILOT_ATTRIBUTES
--------------------------------------------------------
 CREATE TABLE "ATLAS_PANDA"."PILOT_ATTRIBUTES" (                                                                                                                                                                                                                                                                   
      "PANDAID" NUMBER(11) NOT NULL,                                                                                                                                                                                                                                                                                
      "PILOT_VERSION" VARCHAR2(50),                                                                                                                                                                                                                                                                                 
      "ATTRIBUTES" CLOB,                                                                                                                                                                                                                                                                                            
      "MODIFICATION_TIME" DATE NOT NULL,                                                                                                                                                                                                                                                                            
      CONSTRAINT "PK_PILOT_ATTRIBUTES" PRIMARY KEY ("PANDAID"),                                                                                                                                                                                                                                                     
      CONSTRAINT "CK_PILOT_ATTRIBUTES_JSON" CHECK ("ATTRIBUTES" IS JSON (STRICT))                                                                                                                                                                                                                                   
  )                                                                                                                                                                                                                                                                                                                 
  PARTITION BY RANGE ("MODIFICATION_TIME")                                                                                                                                                                                                                                                                          
  INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) (                                                                                                                                                                                                                                                                          
      PARTITION "P_BASE" VALUES LESS THAN (TO_DATE('2026-10-01', 'YYYY-MM-DD'))                                                                                                                                                                                                                                     
  );                          

COMMENT ON TABLE "ATLAS_PANDA"."PILOT_ATTRIBUTES" IS 'Attributes reported by the pilot for a job. Inserted once per job and never updated.';                                                                                                                                                                      
COMMENT ON COLUMN "ATLAS_PANDA"."PILOT_ATTRIBUTES"."PANDAID" IS 'PandaID of the job';
COMMENT ON COLUMN "ATLAS_PANDA"."PILOT_ATTRIBUTES"."PILOT_VERSION" IS 'Version of the pilot running';
COMMENT ON COLUMN "ATLAS_PANDA"."PILOT_ATTRIBUTES"."ATTRIBUTES" IS 'Serialized JSON dictionary of pilot attributes';
COMMENT ON COLUMN "ATLAS_PANDA"."PILOT_ATTRIBUTES"."MODIFICATION_TIME" IS 'Timestamp of the last update, in UTC.';


--------------------------------------------------------
--  DDL for Procedure PILOT_ATTRIBUTES_SL_WINDOW
--------------------------------------------------------
set define off;

CREATE OR REPLACE PROCEDURE "ATLAS_PANDA"."PILOT_ATTRIBUTES_SL_WINDOW" (MONTHS_OFFSET NUMBER DEFAULT 3) AUTHID DEFINER
AS
-- Procedure for sustaining a MONTHS_OFFSET months sliding window in the ATLAS_PANDA.PILOT_ATTRIBUTES table,
-- which has automatic INTERVAL partitioning NUMTOYMINTERVAL(1,'MONTH') on MODIFICATION_TIME.
-- The default is to keep data for at least the last 3 months.

resource_busy EXCEPTION;
PRAGMA exception_init (resource_busy,-54);

stmt VARCHAR2(4000);
TYPE part_names IS TABLE OF VARCHAR2(30) INDEX BY BINARY_INTEGER;
coll_parts part_names;
messg VARCHAR2(10);

BEGIN

-- ver 1.0

-- Note: Oracle does NOT allow dropping of the last remaining non-interval partition (ORA-14758)! That is why is better to have INTERVAL = 'YES' condition in the WHERE clause
-- get the partitions older than the last MONTHS_OFFSET partitions (months)

SELECT partition_name BULK COLLECT INTO coll_parts
FROM USER_TAB_PARTITIONS
WHERE table_name = 'PILOT_ATTRIBUTES'
AND INTERVAL = 'YES' AND partition_position <= (SELECT MAX(partition_position) - (MONTHS_OFFSET - 1) FROM USER_TAB_PARTITIONS WHERE table_name = 'PILOT_ATTRIBUTES' );

-- do NOT drop partitions that are within MONTHS_OFFSET months from now. In that case exit the procedure
IF (coll_parts.COUNT <= 0) THEN
	stmt:= 'USER DEFINED INFO: There are NOT partitions with data older than ' || to_char(MONTHS_OFFSET) || ' months for drop!';
	-- this RAISE call is commented out as the procedure will be called from within a daily scheduler job and would be not good to be shown error on the shifters page
	-- RAISE_APPLICATION_ERROR(-20101, stmt );
	return;
END IF;

-- Verification and partition drop part --

FOR j IN 1 .. coll_parts.COUNT LOOP

	-- for each candidate partition check whether the MAX(modification_time) is actually older than MONTHS_OFFSET months
	stmt := 'SELECT (CASE WHEN MAX(modification_time) < ADD_MONTHS(SYSDATE, -' || to_char(MONTHS_OFFSET) || ') THEN ''OK'' ELSE ''NOT OK'' END ) FROM ATLAS_PANDA.PILOT_ATTRIBUTES PARTITION ( ' || coll_parts(j) || ')' ;
	EXECUTE IMMEDIATE stmt INTO messg;

	IF (messg = 'OK') THEN
		stmt := 'ALTER TABLE ATLAS_PANDA.PILOT_ATTRIBUTES DROP PARTITION ' || coll_parts(j) || ' UPDATE GLOBAL INDEXES';

		-- loop until gets exclusive lock on the table
		LOOP
		   BEGIN
			EXECUTE IMMEDIATE stmt;
		     	EXIT;
		   EXCEPTION
    			WHEN resource_busy THEN DBMS_LOCK.sleep(1);
		   END;
		END LOOP;
	END IF;

END LOOP;

END PILOT_ATTRIBUTES_SL_WINDOW;

/


--------------------------------------------------------
--  Scheduled job: run PILOT_ATTRIBUTES_SL_WINDOW daily
--------------------------------------------------------

BEGIN
    dbms_scheduler.create_job(
        job_name        => 'PANDA_PILOT_ATTRIBUTES_SLWINDOW',
        job_type        => 'PLSQL_BLOCK',
        job_action      => 'BEGIN ATLAS_PANDA.PILOT_ATTRIBUTES_SL_WINDOW(3); END;',
        start_date      => SYSTIMESTAMP,
        repeat_interval => 'FREQ=DAILY;INTERVAL=1',
        auto_drop       => FALSE,
        enabled         => TRUE,
        comments        => 'Sustains 3 months of data sliding window on the PILOT_ATTRIBUTES table! The table is partitioned monthly using the automatic INTERVAL approach'
    );
END;
/

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=1, patch=8 where component ='PanDA';
```

### Also in 0.1.8: Widen MAXVMEM/AVGVMEM to NUMBER(15,0) (ATLASPANDA-1886)

```
-- Fernando reported ORA-01438 (value larger than specified precision allowed for this column)
-- from updateJobStatus writing a max_vmem value of 10358102388 (11 digits) into a NUMBER(10,0) column.
-- Postgres is unaffected - maxvmem/avgvmem are already bigint there.

ALTER TABLE ATLAS_PANDA.JOBSACTIVE4 MODIFY ("MAXVMEM" NUMBER(15,0));
ALTER TABLE ATLAS_PANDA.JOBSACTIVE4 MODIFY ("AVGVMEM" NUMBER(15,0));
ALTER TABLE ATLAS_PANDA.JOBSARCHIVED4 MODIFY ("MAXVMEM" NUMBER(15,0));
ALTER TABLE ATLAS_PANDA.JOBSARCHIVED4 MODIFY ("AVGVMEM" NUMBER(15,0));
ALTER TABLE ATLAS_PANDA.JOBSDEFINED4 MODIFY ("MAXVMEM" NUMBER(15,0));
ALTER TABLE ATLAS_PANDA.JOBSDEFINED4 MODIFY ("AVGVMEM" NUMBER(15,0));
ALTER TABLE ATLAS_PANDA.JOBSWAITING4 MODIFY ("MAXVMEM" NUMBER(15,0));
ALTER TABLE ATLAS_PANDA.JOBSWAITING4 MODIFY ("AVGVMEM" NUMBER(15,0));
ALTER TABLE ATLAS_PANDAARCH.JOBSARCHIVED MODIFY ("MAXVMEM" NUMBER(15,0));
ALTER TABLE ATLAS_PANDAARCH.JOBSARCHIVED MODIFY ("AVGVMEM" NUMBER(15,0));
```

### Also in 0.1.8: Widen FSIZE/OUTPUTFILEBYTES to NUMBER(15,0) (ATLASPANDA-1902)

```
-- Same bug class as ATLASPANDA-1886 above, different pair of columns: these were NUMBER(11,0)
-- and large output file sizes can exceed that limit, also raising ORA-01438.
-- Postgres is unaffected - fsize/outputfilebytes are already bigint there.

ALTER TABLE ATLAS_PANDA.FILESTABLE4 MODIFY ("FSIZE" NUMBER(15,0));
ALTER TABLE ATLAS_PANDA.JEDI_DATASET_CONTENTS MODIFY ("FSIZE" NUMBER(15,0));
ALTER TABLE ATLAS_PANDA.JOBSACTIVE4 MODIFY ("OUTPUTFILEBYTES" NUMBER(15,0));
ALTER TABLE ATLAS_PANDA.JOBSARCHIVED4 MODIFY ("OUTPUTFILEBYTES" NUMBER(15,0));
ALTER TABLE ATLAS_PANDA.JOBSDEFINED4 MODIFY ("OUTPUTFILEBYTES" NUMBER(15,0));
ALTER TABLE ATLAS_PANDA.JOBSWAITING4 MODIFY ("OUTPUTFILEBYTES" NUMBER(15,0));
ALTER TABLE ATLAS_PANDAARCH.JOBSARCHIVED MODIFY ("OUTPUTFILEBYTES" NUMBER(15,0));
```


## 02 Sept 2026 (DB version 0.1.7): Add table for WN metrics by queue and job to update it

```
--------------------------------------------------------
--  DDL for Table WORKER_NODE_METRICS_BY_QUEUE
--------------------------------------------------------
CREATE TABLE "ATLAS_PANDA"."WORKER_NODE_METRICS_BY_QUEUE"(
    "SITE" varchar2(128),
    "PANDA_QUEUE" varchar2(128),
    "HOST_NAME" varchar2(128),
    "TIMESTAMP" TIMESTAMP DEFAULT SYSTIMESTAMP AT TIME ZONE 'UTC',
    "KEY" varchar2(20),
    "STATISTICS" varchar2(500),
    CONSTRAINT wn_metrics_q_json CHECK ("STATISTICS" IS JSON) ENABLE
)
PARTITION BY RANGE ("TIMESTAMP")
INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) (
    PARTITION "WN_METRICS_Q_BASE" VALUES LESS THAN (TO_DATE('2026-08-01', 'YYYY-MM-DD'))
);

CREATE INDEX "WN_METRICS_Q_IDX" ON "ATLAS_PANDA"."WORKER_NODE_METRICS_BY_QUEUE"("PANDA_QUEUE", "HOST_NAME", "TIMESTAMP");
CREATE INDEX "WN_METRICS_Q_TIMESTAMP_IDX" ON "ATLAS_PANDA"."WORKER_NODE_METRICS_BY_QUEUE" ("TIMESTAMP");

-- Table Comment
COMMENT ON TABLE "ATLAS_PANDA"."WORKER_NODE_METRICS_BY_QUEUE" IS 'Metrics related to a worker node';

-- Column Comments
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_METRICS_BY_QUEUE"."SITE" IS 'The name of the site (not PanDA queue) where the worker node is located.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_METRICS_BY_QUEUE"."PANDA_QUEUE" IS 'The name of the PanDA queue where the worker node is located.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_METRICS_BY_QUEUE"."HOST_NAME" IS 'The hostname of the worker node.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_METRICS_BY_QUEUE"."TIMESTAMP" IS 'Timestamp the metrics were collected.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_METRICS_BY_QUEUE"."KEY" IS 'Key of the metrics entry.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_METRICS_BY_QUEUE"."STATISTICS" IS 'Metrics in json format.';





--------------------------------------------------------
--  DDL for Procedure UPDATE_WORKER_NODE_METRICS_QUEUE
--------------------------------------------------------
set define off;

create or replace PROCEDURE UPDATE_WORKER_NODE_METRICS_QUEUE
AS
BEGIN

-- 2025 09 02, ver 1.0
-- to easily identify the session and better view on resource usage by setting a dedicated module for the PanDA jobs
DBMS_APPLICATION_INFO.SET_MODULE( module_name => 'PanDA scheduler job', action_name => 'Updates worker node statistics with last days job and worker data by queue');
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => sys_context('userenv', 'host') || ' ( ' || sys_context('userenv', 'ip_address') || ' )' );


INSERT INTO "ATLAS_PANDA"."WORKER_NODE_METRICS_BY_QUEUE" (site, panda_queue, host_name, key, statistics)
WITH sc_slimmed AS (
    SELECT
        panda_queue,
        scj.data.atlas_site AS atlas_site
    FROM
        atlas_panda.schedconfig_json scj
),
pilot_statistics AS(
SELECT
    sc_slimmed.atlas_site,
    sc_slimmed.panda_queue,
    CASE
        WHEN REGEXP_LIKE(jobsarchived4.modificationhost, '^[^@]+@atlprd[0-9]+-[^-]+-[^.]+\.cern\.ch$')
        THEN REGEXP_SUBSTR(jobsarchived4.modificationhost, '@atlprd[0-9]+-[^-]+-([^.]+\.cern\.ch)', 1, 1, NULL, 1)
        WHEN INSTR(jobsarchived4.modificationhost, '@') > 0
        THEN REGEXP_SUBSTR(jobsarchived4.modificationhost, '@(.+)', 1, 1, NULL, 1)
        ELSE jobsarchived4.modificationhost
    END as worker_node,
    'jobs' as KEY,
    JSON_OBJECT(
        KEY 'jobs_failed' VALUE COUNT(CASE WHEN jobstatus = 'failed' THEN 1 END),
        KEY 'jobs_finished' VALUE COUNT(CASE WHEN jobstatus = 'finished' THEN 1 END),
        KEY 'hc_failed' VALUE COUNT(CASE WHEN jobstatus = 'failed' AND produsername = 'gangarbt' THEN 1 END),
        KEY 'hc_finished' VALUE COUNT(CASE WHEN jobstatus = 'finished' AND produsername = 'gangarbt' THEN 1 END),
        KEY 'hssec_failed' VALUE SUM(CASE WHEN jobstatus = 'failed' THEN hs06sec ELSE 0 END),
        KEY 'hssec_finished' VALUE SUM(CASE WHEN jobstatus = 'finished' THEN hs06sec ELSE 0 END)
    ) AS pilot
FROM atlas_panda.jobsarchived4
JOIN sc_slimmed ON computingsite = sc_slimmed.panda_queue
WHERE endtime > CAST(SYSTIMESTAMP AT TIME ZONE 'UTC' AS DATE) - INTERVAL '1' DAY
AND jobstatus IN ('finished', 'failed')
AND modificationhost not like 'aipanda%'
AND modificationhost not like 'grid-job-%'
GROUP BY 
    sc_slimmed.atlas_site,
    sc_slimmed.panda_queue,
    CASE
        WHEN REGEXP_LIKE(jobsarchived4.modificationhost, '^[^@]+@atlprd[0-9]+-[^-]+-[^.]+\.cern\.ch$')
        THEN REGEXP_SUBSTR(jobsarchived4.modificationhost, '@atlprd[0-9]+-[^-]+-([^.]+\.cern\.ch)', 1, 1, NULL, 1)
        WHEN INSTR(jobsarchived4.modificationhost, '@') > 0
        THEN REGEXP_SUBSTR(jobsarchived4.modificationhost, '@(.+)', 1, 1, NULL, 1)
        ELSE jobsarchived4.modificationhost
    END),
harvester_statistics AS (
SELECT
    sc_slimmed.atlas_site,
    sc_slimmed.panda_queue,
    TO_CHAR(SYSDATE, 'YYYY-MM-DD HH24:MI:SS') AS timestamp,
    'workers' AS KEY,
    JSON_OBJECT(
        KEY 'worker_failed' VALUE COUNT(CASE WHEN status = 'failed' THEN 1 END),
        KEY 'worker_finished' VALUE COUNT(CASE WHEN status = 'finished' THEN 1 END),
        KEY 'worker_cancelled' VALUE COUNT(CASE WHEN status = 'cancelled' THEN 1 END)
    ) AS harvester,
    CASE
        WHEN REGEXP_LIKE(nodeid, '^[^@]+@atlprd[0-9]+-[^-]+-[^.]+\.cern\.ch$')
        THEN REGEXP_SUBSTR(nodeid, '@atlprd[0-9]+-[^-]+-([^.]+\.cern\.ch)', 1, 1, NULL, 1)
        WHEN INSTR(nodeid, '@') > 0
        THEN REGEXP_SUBSTR(nodeid, '@(.+)', 1, 1, NULL, 1)
        ELSE nodeid
    END AS worker_node
FROM atlas_panda.harvester_workers
JOIN sc_slimmed ON computingsite = sc_slimmed.panda_queue
WHERE endtime > CAST(SYSTIMESTAMP AT TIME ZONE 'UTC' AS DATE) - INTERVAL '1' DAY
AND status IN ('finished', 'failed')
AND nodeid not like 'grid-job-%'
GROUP BY
    sc_slimmed.atlas_site,
    sc_slimmed.panda_queue,
    CASE
        WHEN REGEXP_LIKE(nodeid, '^[^@]+@atlprd[0-9]+-[^-]+-[^.]+\.cern\.ch$')
        THEN REGEXP_SUBSTR(nodeid, '@atlprd[0-9]+-[^-]+-([^.]+\.cern\.ch)', 1, 1, NULL, 1)
        WHEN INSTR(nodeid, '@') > 0
        THEN REGEXP_SUBSTR(nodeid, '@(.+)', 1, 1, NULL, 1)
        ELSE nodeid
    END)
SELECT atlas_site, panda_queue, worker_node, key, pilot FROM pilot_statistics
UNION ALL
SELECT atlas_site, panda_queue, worker_node, key, harvester FROM harvester_statistics;

COMMIT;

DBMS_APPLICATION_INFO.SET_MODULE( module_name => null, action_name => null);
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => null);

end;

/

--------------------------------------------------------
--  DDL for Job UPDATE_WORKER_NODE_METRICS_QUEUE_JOB
--------------------------------------------------------

BEGIN
    dbms_scheduler.create_job(
        job_name => 'UPDATE_WORKER_NODE_METRICS_QUEUE_JOB',
        job_type => 'PLSQL_BLOCK',
        job_action => 'BEGIN ATLAS_PANDA.UPDATE_WORKER_NODE_METRICS_QUEUE;	END;',
        start_date => SYSTIMESTAMP,
        repeat_interval => 'FREQ=DAILY; BYHOUR=8; BYMINUTE=10; BYSECOND=0;',
        auto_drop => FALSE,
        enabled => TRUE,
        comments => 'Runs every day at 8:10 AM to refresh WORKER_NODE_METRICS data.'
        );
END;
/

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=1, patch=7 where component ='PanDA';
```

## 20 Jul 2026 (DB version 0.1.6): Add index on jedi_tasks (reqid, username) for reqID->taskIDs lookup (ATLASPANDA-1766)

```
-- jedi_tasks is partitioned by jeditaskid, so queries filtering on reqid/username
-- do a full table scan across all partitions. A composite index on (reqid, username)
-- resolves both equality predicates directly, dropping plan cost from ~828K to an index range lookup.

CREATE INDEX ATLAS_PANDA.JEDI_TASKS_REQID_IDX ON ATLAS_PANDA.JEDI_TASKS (REQID, USERNAME);
```

### Also in 0.1.6: New space columns on ATLAS_PANDA.ddm_endpoint (ATLASPANDA-1806, ATLASPANDA-1805)

```
ALTER TABLE "ATLAS_PANDA"."DDM_ENDPOINT"
ADD "SPACE_MIN_FREE" NUMBER(11,0);
ALTER TABLE "ATLAS_PANDA"."DDM_ENDPOINT"
ADD "SPACE_UNAVAILABLE" NUMBER(11,0);

COMMENT ON COLUMN "ATLAS_PANDA"."DDM_ENDPOINT"."SPACE_MIN_FREE"
IS 'Min_free target space of a DDM endpoint as reported by Rucio. Below this value Rucio deletes secondary data. Value in GB';
COMMENT ON COLUMN "ATLAS_PANDA"."DDM_ENDPOINT"."SPACE_UNAVAILABLE"
IS 'Unavailable space of a DDM endpoint as reported by Rucio. This is the amount of data yet to be transferred. Value in GB';

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=1, patch=6 where component ='PanDA';
```

## 26 May 2026 (DB version 0.1.5): Add async processing tables (PANDA-1754)

```
-- New tables for async request dispatch and result collection.
-- machine_heartbeat: liveness registry updated by async_request_daemon on each cycle.
-- async_requests:    one row per submitted request; records target service/machine and parameters.
-- async_results:     one row per (request x machine); tracks processing status and output.

CREATE TABLE ATLAS_PANDA.machine_heartbeat (
    machine_name VARCHAR2(128) PRIMARY KEY,
    service_name VARCHAR2(64)  NOT NULL,
    last_seen    TIMESTAMP
);
COMMENT ON TABLE  ATLAS_PANDA.machine_heartbeat              IS 'Liveness registry updated by async_request_daemon on each cycle; used to snapshot expected machines at request submission time';
COMMENT ON COLUMN ATLAS_PANDA.machine_heartbeat.machine_name IS 'Hostname of the machine (e.g. aipanda090)';
COMMENT ON COLUMN ATLAS_PANDA.machine_heartbeat.service_name IS 'Logical service this machine belongs to (e.g. server, jedi)';
COMMENT ON COLUMN ATLAS_PANDA.machine_heartbeat.last_seen    IS 'Timestamp of the last daemon heartbeat';

CREATE TABLE ATLAS_PANDA.async_requests (
    request_id        VARCHAR2(64)  PRIMARY KEY,
    request_type      VARCHAR2(64)  NOT NULL,
    service_name      VARCHAR2(64),
    machine_name      VARCHAR2(128),
    parameters        CLOB,
    expected_machines CLOB,
    created_at        TIMESTAMP
);
CREATE INDEX async_req_target_idx ON ATLAS_PANDA.async_requests (service_name, machine_name);
COMMENT ON TABLE  ATLAS_PANDA.async_requests                    IS 'One row per submitted async request; records what to do and which machines are expected to process it';
COMMENT ON COLUMN ATLAS_PANDA.async_requests.request_id         IS 'UUID identifying this request; returned to the caller at submission time for polling';
COMMENT ON COLUMN ATLAS_PANDA.async_requests.request_type       IS 'Type of work to perform (e.g. grep); drives handler dispatch in async_request_daemon';
COMMENT ON COLUMN ATLAS_PANDA.async_requests.service_name       IS 'If set, every alive machine in this service processes the request; mutually exclusive with machine_name';
COMMENT ON COLUMN ATLAS_PANDA.async_requests.machine_name       IS 'If set, only this specific machine processes the request; mutually exclusive with service_name';
COMMENT ON COLUMN ATLAS_PANDA.async_requests.parameters         IS 'JSON object with request-type-specific inputs, e.g. {"pattern":"ERROR","log_filename":"panda.log"}';
COMMENT ON COLUMN ATLAS_PANDA.async_requests.expected_machines  IS 'JSON array of hostnames snapshotted from machine_heartbeat at submission time; used by get_result to determine overall completion';
COMMENT ON COLUMN ATLAS_PANDA.async_requests.created_at         IS 'Submission timestamp; used as the basis for TTL-based cleanup';

CREATE TABLE ATLAS_PANDA.async_results (
    request_id   VARCHAR2(64)   NOT NULL,
    machine_name VARCHAR2(128)  NOT NULL,
    status       VARCHAR2(16)   DEFAULT 'running',
    result       CLOB,
    stderr       CLOB,
    return_code  NUMBER(4),
    truncated    NUMBER(1)      DEFAULT 0,
    error_msg    VARCHAR2(2048),
    attempts     NUMBER(3)      DEFAULT 0,
    started_at   TIMESTAMP,
    finished_at  TIMESTAMP,
    PRIMARY KEY (request_id, machine_name),
    FOREIGN KEY (request_id) REFERENCES ATLAS_PANDA.async_requests(request_id)
);
CREATE INDEX async_results_req_idx ON ATLAS_PANDA.async_results (request_id);
COMMENT ON TABLE  ATLAS_PANDA.async_results              IS 'One row per (request x machine); inserted when a machine first claims a request; persists across retries';
COMMENT ON COLUMN ATLAS_PANDA.async_results.request_id   IS 'FK to async_requests.request_id';
COMMENT ON COLUMN ATLAS_PANDA.async_results.machine_name IS 'Hostname of the machine processing this result';
COMMENT ON COLUMN ATLAS_PANDA.async_results.status       IS 'Processing status: pending (awaiting retry), running (in progress), done (success), failed (error/timeout/max-retries)';
COMMENT ON COLUMN ATLAS_PANDA.async_results.result       IS 'Output of the async operation (e.g. grep stdout); NULL until status = done';
COMMENT ON COLUMN ATLAS_PANDA.async_results.stderr       IS 'Stderr of the async operation';
COMMENT ON COLUMN ATLAS_PANDA.async_results.return_code  IS 'Return code of the async operation';
COMMENT ON COLUMN ATLAS_PANDA.async_results.truncated    IS '1 if result was cut off at 1 MB due to size; 0 otherwise';
COMMENT ON COLUMN ATLAS_PANDA.async_results.error_msg    IS 'Error description when status = failed (e.g. timeout, max retries exceeded)';
COMMENT ON COLUMN ATLAS_PANDA.async_results.attempts     IS 'Number of processing attempts made by this machine; incremented on each claim; capped at max_retries (default 3)';
COMMENT ON COLUMN ATLAS_PANDA.async_results.started_at   IS 'Timestamp when this machine most recently began processing';
COMMENT ON COLUMN ATLAS_PANDA.async_results.finished_at  IS 'Timestamp when this machine completed processing; NULL while status = running or pending';

GRANT SELECT ON ATLAS_PANDA.MACHINE_HEARTBEAT TO ATLAS_PANDA_READER;
GRANT SELECT ON ATLAS_PANDA.ASYNC_REQUESTS    TO ATLAS_PANDA_READER;
GRANT SELECT ON ATLAS_PANDA.ASYNC_RESULTS     TO ATLAS_PANDA_READER;

GRANT SELECT, INSERT, UPDATE, DELETE ON ATLAS_PANDA.MACHINE_HEARTBEAT TO ATLAS_PANDA_WRITER;
GRANT SELECT, INSERT, UPDATE, DELETE ON ATLAS_PANDA.ASYNC_REQUESTS    TO ATLAS_PANDA_WRITER;
GRANT SELECT, INSERT, UPDATE, DELETE ON ATLAS_PANDA.ASYNC_RESULTS     TO ATLAS_PANDA_WRITER;

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=1, patch=5 where component ='PanDA';
```

### Also in 0.1.5: Add CONSTITUENT_ID to JEDI_DATASET_CONTENTS (PANDA-1755)

```
ALTER TABLE ATLAS_PANDA.JEDI_Dataset_Contents ADD constituent_id NUMBER(11);
COMMENT ON COLUMN ATLAS_PANDA.JEDI_Dataset_Contents.constituent_id IS 'Constituent dataset ID to which the file belongs within the dataset container';
```

## 08 May 2026 (DB version 0.1.4): Add ARCHITECTURE and DRIVER_VERSION to MV_WORKER_NODE_GPU_SUMMARY

```
-- Drop and recreate MV_WORKER_NODE_GPU_SUMMARY with ARCHITECTURE and DRIVER_VERSION columns
-- These fields are available in WORKER_NODE_GPUS but were not projected into the summary MV,
-- preventing their use in GPU brokerage (ATLASPANDA-1684).

DROP MATERIALIZED VIEW ATLAS_PANDA.MV_WORKER_NODE_GPU_SUMMARY;

CREATE MATERIALIZED VIEW "ATLAS_PANDA"."MV_WORKER_NODE_GPU_SUMMARY"
BUILD IMMEDIATE
REFRESH COMPLETE ON DEMAND
START WITH SYSDATE
NEXT SYSDATE + 1/24
AS
SELECT
  wng.site,
  wnq.panda_queue,
  wng.vendor,
  wng.model,
  wng.vram,
  wng.architecture,
  wng.framework,
  wng.framework_version,
  wng.driver_version,
  wng.count AS gpus_per_host,
  COUNT(*) AS host_count
FROM ATLAS_PANDA.worker_node_gpus wng,
     ATLAS_PANDA.worker_node_queue wnq
WHERE wng.last_seen > SYSDATE - INTERVAL '1' MONTH
  AND wng.site = wnq.site
  AND wng.host_name = wnq.host_name
GROUP BY
  wng.site,
  wnq.panda_queue,
  wng.vendor,
  wng.model,
  wng.vram,
  wng.architecture,
  wng.framework,
  wng.framework_version,
  wng.driver_version,
  wng.count;

GRANT SELECT ON ATLAS_PANDA.MV_WORKER_NODE_GPU_SUMMARY TO ATLAS_PANDA_READER;
GRANT SELECT ON ATLAS_PANDA.MV_WORKER_NODE_GPU_SUMMARY TO ATLAS_PANDA_WRITER;

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=1, patch=4 where component ='PanDA';
```

## 20 Feb 2026 (DB version 0.1.1): Add RESOURCE_TYPE column in MV_JOBSACTIVE4_STATS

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

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=1, patch=1 where component ='PanDA';
```


## 3 Feb 2026 (DB version 0.1.0): PanDA native workflow tables

```
CREATE SEQUENCE  "ATLAS_PANDA"."WORKFLOW_ID_SEQ"  MINVALUE 1 MAXVALUE 9999999999999999999999999999 INCREMENT BY 1 START WITH 1 NOCACHE  NOORDER NOCYCLE;
CREATE SEQUENCE  "ATLAS_PANDA"."WORKFLOW_STEP_ID_SEQ"  MINVALUE 1 MAXVALUE 9999999999999999999999999999 INCREMENT BY 1 START WITH 1 NOCACHE  NOORDER NOCYCLE;
CREATE SEQUENCE  "ATLAS_PANDA"."WORKFLOW_DATA_ID_SEQ"  MINVALUE 1 MAXVALUE 9999999999999999999999999999 INCREMENT BY 1 START WITH 1 NOCACHE  NOORDER NOCYCLE;


CREATE TABLE "ATLAS_PANDA"."WORKFLOWS" (
    "WORKFLOW_ID" NUMBER NOT NULL,
    "NAME" VARCHAR2(256 BYTE),
    "PARENT_ID" NUMBER,
    "LOOP_COUNT" NUMBER,
    "STATUS" VARCHAR2(32 BYTE),
    "PRODSOURCELABEL" VARCHAR2(32 BYTE),
    "USERNAME" VARCHAR2(128 BYTE),
    "CREATION_TIME" DATE,
    "START_TIME" DATE,
    "END_TIME" DATE,
    "MODIFICATION_TIME" DATE,
    "CHECK_TIME" DATE,
    "LOCKED_BY" VARCHAR2(64 BYTE),
    "LOCK_TIME" DATE,
    "RAW_REQUEST_JSON" CLOB,
    "DEFINITION_JSON" CLOB,
    "PARAMETERS" CLOB,
    CONSTRAINT ensure_json_WORKFLOWS_RAW_REQUEST_JSON CHECK ("RAW_REQUEST_JSON" IS JSON) ENABLE,
    CONSTRAINT ensure_json_WORKFLOWS_DEFINITION_JSON CHECK ("DEFINITION_JSON" IS JSON) ENABLE,
    CONSTRAINT ensure_json_WORKFLOWS_PARAMETERS CHECK ("PARAMETERS" IS JSON) ENABLE,
    CONSTRAINT "WORKFLOW_ID_PK" PRIMARY KEY ("WORKFLOW_ID") ENABLE
);

COMMENT ON TABLE "ATLAS_PANDA"."WORKFLOWS" IS 'Table for PanDA workflow definitions and status tracking';-- Table Comments
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."WORKFLOW_ID" IS 'Unique workflow identifier, generated from WORKFLOW_ID_SEQ sequence';-- Column Comments
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."NAME" IS 'Name of the workflow';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."PARENT_ID" IS 'ID of parent workflow for nested/hierarchical workflows';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."LOOP_COUNT" IS 'Counter for loop iterations in loop-type workflows';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."STATUS" IS 'Workflow status: registered, parsed, checking, checked, starting, running, done, failed, cancelled';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."PRODSOURCELABEL" IS 'Production source label (e.g., managed, user)';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."USERNAME" IS 'User who submitted the workflow';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."CREATION_TIME" IS 'Timestamp when workflow was created';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."START_TIME" IS 'Timestamp when workflow started';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."END_TIME" IS 'Timestamp when workflow ended';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."MODIFICATION_TIME" IS 'Timestamp of last modification';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."CHECK_TIME" IS 'Timestamp of last workflow status check';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."LOCKED_BY" IS 'Agent/process currently holding lock on this workflow';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."LOCK_TIME" IS 'Timestamp when lock was acquired';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."RAW_REQUEST_JSON" IS 'Original workflow request JSON from user submission';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."DEFINITION_JSON" IS 'Parsed workflow definition JSON with steps, data, and conditions';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOWS"."PARAMETERS" IS 'Additional workflow-level parameters in JSON format';


CREATE TABLE "ATLAS_PANDA"."WORKFLOW_STEPS" (
    "STEP_ID" NUMBER NOT NULL,
    "NAME" VARCHAR2(256 BYTE),
    "WORKFLOW_ID" NUMBER NOT NULL,
    "MEMBER_ID" NUMBER NOT NULL,
    "TYPE" VARCHAR2(32 BYTE),
    "STATUS" VARCHAR2(32 BYTE),
    "FLAVOR" VARCHAR2(32 BYTE),
    "TARGET_ID" VARCHAR2(128 BYTE),
    "CREATION_TIME" DATE,
    "START_TIME" DATE,
    "END_TIME" DATE,
    "MODIFICATION_TIME" DATE,
    "CHECK_TIME" DATE,
    "LOCKED_BY" VARCHAR2(64 BYTE),
    "LOCK_TIME" DATE,
    "DEFINITION_JSON" CLOB,
    "PARAMETERS" CLOB,
    CONSTRAINT ensure_json_WORKFLOW_STEPS_DEFINITION_JSON CHECK ("DEFINITION_JSON" IS JSON) ENABLE,
    CONSTRAINT ensure_json_WORKFLOW_STEPS_PARAMETERS CHECK ("PARAMETERS" IS JSON) ENABLE,
    CONSTRAINT "WORKFLOW_STEP_PK" PRIMARY KEY ("STEP_ID") ENABLE
);

COMMENT ON TABLE "ATLAS_PANDA"."WORKFLOW_STEPS" IS 'Table for workflow steps representing individual tasks or processing units within workflows';-- Table Comments
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."STEP_ID" IS 'Unique step identifier, generated from WORKFLOW_STEP_ID_SEQ sequence';-- Column Comments
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."NAME" IS 'Name of the workflow step';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."WORKFLOW_ID" IS 'Foreign key reference to parent workflow';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."MEMBER_ID" IS 'Member or sub-step identifier for hierarchical steps';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."TYPE" IS 'Type of step: ordinary, conditional, loop, scatter, or other type';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."STATUS" IS 'Step status: registered, checking, checked_true, checked_false, pending, ready, starting, running, done, failed, cancelled, or closed';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."FLAVOR" IS 'Flavor or vaiant type of the step handler';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."TARGET_ID" IS 'Target task ID or reference to associated processing unit';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."CREATION_TIME" IS 'Timestamp when step was created';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."START_TIME" IS 'Timestamp when step started';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."END_TIME" IS 'Timestamp when step ended';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."MODIFICATION_TIME" IS 'Timestamp of last modification';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."CHECK_TIME" IS 'Timestamp of last status check';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."LOCKED_BY" IS 'Agent/process currently holding lock on this step';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."LOCK_TIME" IS 'Timestamp when lock was acquired';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."DEFINITION_JSON" IS 'Step definition JSON containing inputs, outputs, conditions, parents, and task parameters';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_STEPS"."PARAMETERS" IS 'Additional step-level parameters in JSON format';


CREATE TABLE "ATLAS_PANDA"."WORKFLOW_DATA" (
    "DATA_ID" NUMBER NOT NULL,
    "NAME" VARCHAR2(256 BYTE),
    "WORKFLOW_ID" NUMBER NOT NULL,
    "SOURCE_STEP_ID" NUMBER,
    "TYPE" VARCHAR2(32 BYTE),
    "STATUS" VARCHAR2(32 BYTE),
    "FLAVOR" VARCHAR2(32 BYTE),
    "TARGET_ID" VARCHAR2(256 BYTE),
    "CREATION_TIME" DATE,
    "START_TIME" DATE,
    "END_TIME" DATE,
    "MODIFICATION_TIME" DATE,
    "CHECK_TIME" DATE,
    "LOCKED_BY" VARCHAR2(64 BYTE),
    "LOCK_TIME" DATE,
    "METADATA" CLOB,
    "PARAMETERS" CLOB,
    CONSTRAINT ensure_json_WORKFLOW_DATA_METADATA CHECK ("METADATA" IS JSON) ENABLE,
    CONSTRAINT ensure_json_WORKFLOW_DATA_PARAMETERS CHECK ("PARAMETERS" IS JSON) ENABLE,
    CONSTRAINT "WORKFLOW_DATA_PK" PRIMARY KEY ("DATA_ID") ENABLE
);

COMMENT ON TABLE "ATLAS_PANDA"."WORKFLOW_DATA" IS 'Table for workflow data objects representing datasets/containers or intermediate data products within workflows which determine dependencies between steps';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."DATA_ID" IS 'Unique data identifier, generated from WORKFLOW_DATA_ID_SEQ sequence';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."NAME" IS 'Name or prefix of the data object (dataset, container, or file)';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."WORKFLOW_ID" IS 'Foreign key reference to parent workflow';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."SOURCE_STEP_ID" IS 'ID of the step that generates this data; NULL for input data';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."TYPE" IS 'Type of data: input, output, cond_out (conditional output), or mid (intermediate)';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."STATUS" IS 'Data status: registered, checking, checked_nonexist, binding, generating_bound, generating_insuffi, generating_suffice, done_generated, checked_insuffi, waiting_insuffi, checked_partial, waiting_suffice, done_waited, checked_complete, done_skipped, cancelled, or retired';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."FLAVOR" IS 'Flavor or variant type of the data handler';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."TARGET_ID" IS 'Reference to associated DDM DID or other identifier';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."CREATION_TIME" IS 'Timestamp when data object was created';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."START_TIME" IS 'Timestamp when data generation started';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."END_TIME" IS 'Timestamp when data generation or processing ended';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."MODIFICATION_TIME" IS 'Timestamp of last modification';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."CHECK_TIME" IS 'Timestamp of last data status check';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."LOCKED_BY" IS 'Agent/process currently holding lock on this data object';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."LOCK_TIME" IS 'Timestamp when lock was acquired';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."METADATA" IS 'Data metadata in JSON format including size, file count, output types, etc.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKFLOW_DATA"."PARAMETERS" IS 'Additional data-level parameters in JSON format';


UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=1, patch=0 where component ='PanDA';
```



## 28 Jan 2026 (DB version 0.0.32): A new column in JEDI_Tasks
```
ALTER TABLE ATLAS_PANDA.JEDI_Tasks
  ADD (ACTIONTIME DATE NULL);

COMMENT ON COLUMN ATLAS_PANDA.JEDI_Tasks.ACTIONTIME
  IS 'Timestamp when a periodic action is executed on the task';

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=32 where component ='PanDA';
```
## 6 Nov 2025 (DB version 0.0.31): New WN map table and materialized views
```
CREATE TABLE "ATLAS_PANDA"."WORKER_NODE_QUEUE" (
  site        VARCHAR2(128),
  host_name   VARCHAR2(128),
  panda_queue VARCHAR2(128),
  last_seen   DATE,
  CONSTRAINT PK_WORKER_NODE_QUEUE PRIMARY KEY (site, host_name, panda_queue)
);

-- CPU summary by site / queue / CPU arch
CREATE MATERIALIZED VIEW "ATLAS_PANDA"."MV_WORKER_NODE_SUMMARY"
BUILD IMMEDIATE
REFRESH COMPLETE ON DEMAND
START WITH SYSDATE
NEXT SYSDATE + 1/24
AS
SELECT
    wn.site,
    wnq.panda_queue,
    wn.cpu_architecture_level,
    SUM(wn.n_logical_cpus) AS total_logical_cpus,
    ROUND(
        100 * SUM(wn.n_logical_cpus)
        / SUM(SUM(wn.n_logical_cpus)) OVER (PARTITION BY wnq.panda_queue),
        2
    ) AS pct_within_pq
FROM atlas_panda.worker_node wn, atlas_panda.worker_node_queue wnq
WHERE wnq.last_seen > sysdate - interval '1' month
AND wn.site = wnq.site AND wn.host_name = wnq.host_name
GROUP BY wn.site, wnq.panda_queue, wn.cpu_architecture_level;

-- GPU inventory summary (per host configuration) by site/queue
CREATE MATERIALIZED VIEW "ATLAS_PANDA"."MV_WORKER_NODE_GPU_SUMMARY"
BUILD IMMEDIATE
REFRESH COMPLETE ON DEMAND
START WITH SYSDATE
NEXT SYSDATE + 1/24
AS
SELECT
  wng.site,
  wnq.panda_queue,
  wng.vendor,
  wng.model,
  wng.vram,
  wng.framework,
  wng.framework_version,
  wng.count AS gpus_per_host,
  COUNT(*) AS host_count
FROM ATLAS_PANDA.worker_node_gpus wng,
     ATLAS_PANDA.worker_node_queue wnq
WHERE wnq.last_seen > SYSDATE - INTERVAL '1' MONTH
  AND wng.site = wnq.site
  AND wng.host_name = wnq.host_name
GROUP BY
  wng.site,
  wnq.panda_queue,
  wng.vendor,
  wng.model,
  wng.vram,
  wng.framework,
  wng.framework_version,
  wng.count;


UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=31 where component ='PanDA';

```
## 21 Oct 2025 (DB version 0.0.30): Alter JEDI_DATASET_CONTENTS table
```
ALTER SESSION set DDL_LOCK_TIMEOUT = 30;

ALTER TABLE ATLAS_PANDA.JEDI_TASKS
  MODIFY (ERRORDIALOG VARCHAR2(510 BYTE));

create or replace PROCEDURE                         DELETE_JEDI_EVENTS_PROC AS 
  rows_cnt number;
  taskid_cnt number;
  row_sum number := 0;
  part_cnt number := 1;
BEGIN
  execute immediate 'alter session set ddl_lock_timeout=30';

  for p in (select PARTITION_NAME from user_tab_partitions where table_name = 'JEDI_EVENTS') loop
  
    execute immediate 'SELECT COUNT(*) FROM ATLAS_PANDA.JEDI_Events PARTITION ('||p.PARTITION_NAME||')' into rows_cnt;
  
    execute immediate 'SELECT COUNT(*) 
                      FROM ATLAS_PANDA.JEDI_Tasks t 
                      JOIN ATLAS_PANDA.JEDI_Events PARTITION ('||p.PARTITION_NAME||') e 
                      ON (t.JEDITASKID = e.JEDITASKID)
                      WHERE t.STATUS IN (''done'', ''finished'', ''aborted'', ''failed'', ''broken'') 
                      AND t.MODIFICATIONTIME < sysdate - 30' into taskid_cnt;
      
    if (rows_cnt = taskid_cnt and rows_cnt <> 0) then
      --dbms_output.put_line('ALTER TABLE ATLAS_PANDA.JEDI_Events DROP PARTITION '||p.PARTITION_NAME||' update global indexes;');
      execute immediate 'ALTER TABLE ATLAS_PANDA.JEDI_Events DROP PARTITION '||p.PARTITION_NAME;
      --dbms_output.put_line(part_cnt||' '||p.PARTITION_NAME||' >>> '||rows_cnt);
      --row_sum := row_sum + taskid_cnt;
      --part_cnt := part_cnt + 1;
    end if;    
    
  end loop;
  --dbms_output.put_line(row_sum);
END DELETE_JEDI_EVENTS_PROC;

create or replace PROCEDURE             ENSURE_JEDI_EVENTS_PARTITIONS_AUTO
(
  p_ahead   IN PLS_INTEGER DEFAULT 12,    -- how many future partitions to ensure
  p_step    IN NUMBER      DEFAULT NULL,  -- step override; NULL = auto-detect
  p_dryrun  IN BOOLEAN     DEFAULT FALSE  -- TRUE = log only
)
AS
  c_prefix CONSTANT VARCHAR2(30) := 'JEDI_EVENTS_TASKSIDS_';

  TYPE num_tab IS TABLE OF NUMBER;
  l_vals      num_tab;
  l_max_name  NUMBER := NULL;
  l_step      NUMBER := NULL;
  l_max_task  NUMBER := 0;
  l_start     NUMBER := NULL;
  l_need_high NUMBER;
  l_part_name VARCHAR2(30);

  -- Euclid GCD
  FUNCTION gcd(a NUMBER, b NUMBER) RETURN NUMBER IS
    x NUMBER := ABS(a); y NUMBER := ABS(b); t NUMBER;
  BEGIN
    IF x IS NULL THEN RETURN y; END IF;
    IF y IS NULL THEN RETURN x; END IF;
    WHILE y != 0 LOOP t := MOD(x,y); x := y; y := t; END LOOP;
    RETURN CASE WHEN x IS NULL OR x = 0 THEN NULL ELSE x END;
  END;
BEGIN
  EXECUTE IMMEDIATE 'ALTER SESSION SET ddl_lock_timeout = 30';

  -- 1) Grab numeric suffixes from partition names that match the scheme (top recent ones)
  SELECT TO_NUMBER(REGEXP_SUBSTR(partition_name, '(\d+)$'))
  BULK COLLECT INTO l_vals
  FROM   user_tab_partitions
  WHERE  table_name = 'JEDI_EVENTS'
  AND    REGEXP_LIKE(partition_name, '^' || c_prefix || '\d+$')
  ORDER  BY TO_NUMBER(REGEXP_SUBSTR(partition_name, '(\d+)$')) DESC
  FETCH FIRST 40 ROWS ONLY;

  IF l_vals.COUNT = 0 THEN
    RAISE_APPLICATION_ERROR(-20001, 'No partitions found matching prefix '||c_prefix);
  END IF;

  l_max_name := l_vals(1);

  -- 2) Determine step
  IF p_step IS NOT NULL THEN
    l_step := p_step;
  ELSE
    -- compute GCD of differences among the top suffixes
    FOR i IN 2 .. l_vals.COUNT LOOP
      l_step := COALESCE(gcd(l_step, l_vals(i-1) - l_vals(i)), l_step);
    END LOOP;
    -- sanity fallbacks if GCD not obvious
    IF l_step IS NULL OR l_step = 0 THEN l_step := 100000; END IF;
    -- normalize to common sizes
    IF MOD(l_step, 100000) = 0 THEN l_step := 100000; END IF;
  END IF;

  -- 3) Also look at current MAX(JEDITASKID)
  SELECT NVL(MAX(jeditaskid),0) INTO l_max_task FROM ATLAS_PANDA.JEDI_TASKS;

  -- 4) Start from the larger of (highest existing bound + step) or (ceil(max_taskid/step)*step)
  l_start := GREATEST(l_max_name + l_step, CEIL((l_max_task + 1)/l_step) * l_step);

  DBMS_OUTPUT.PUT_LINE('Detected step='||l_step||
                       ', highest_partition='||l_max_name||
                       ', max_taskid='||l_max_task||
                       ', start_high='||l_start);

  -- 5) Create p_ahead future partitions
  FOR i IN 0 .. p_ahead-1 LOOP
    l_need_high := l_start + i*l_step;
    l_part_name := c_prefix || TO_CHAR(l_need_high);

    IF p_dryrun THEN
      DBMS_OUTPUT.PUT_LINE('Would add partition '||l_part_name||
                           ' VALUES LESS THAN ('||l_need_high||')');
    ELSE
      BEGIN
        EXECUTE IMMEDIATE
          'ALTER TABLE ATLAS_PANDA.JEDI_EVENTS '||
          'ADD PARTITION '||l_part_name||' VALUES LESS THAN ('||l_need_high||')';
        DBMS_OUTPUT.PUT_LINE('Created '||l_part_name||
                             ' VALUES LESS THAN ('||l_need_high||')');
      EXCEPTION
        WHEN OTHERS THEN
          -- Ignore benign "already exists/collides" errors
          IF SQLCODE IN (-14048, -14074, -14075) THEN
            DBMS_OUTPUT.PUT_LINE('Skip (exists/collides): '||l_part_name);
          ELSE
            RAISE;
          END IF;
      END;
    END IF;
  END LOOP;
END;


BEGIN
  DBMS_SCHEDULER.DROP_JOB(job_name => 'UPDATE_WORKER_NODE_MAP_JOB');
END;
/
DROP PROCEDURE "UPDATE_WORKER_NODE_MAP";
DROP TABLE "ATLAS_PANDA"."WORKER_NODE_MAP";

--------------------------------------------------------
--  DDL for Procedure UPDATE_WORKER_NODE_METRICS
--------------------------------------------------------
set define off;

create or replace PROCEDURE UPDATE_WORKER_NODE_METRICS
AS
BEGIN

-- 2025 03 19, ver 1.0
-- 2025 07 04, ver 1.1
-- 2025 09 24, ver 1.2
-- to easy identify the session and better view on resource usage by setting a dedicated module for the PanDA jobs
DBMS_APPLICATION_INFO.SET_MODULE( module_name => 'PanDA scheduler job', action_name => 'Updates worker node statistics with last days job and worker data');
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => sys_context('userenv', 'host') || ' ( ' || sys_context('userenv', 'ip_address') || ' )' );


INSERT INTO "ATLAS_PANDA"."WORKER_NODE_METRICS" (site, host_name, key, statistics)
WITH sc_slimmed AS (
    SELECT
        panda_queue,
        scj.data.atlas_site AS atlas_site
    FROM
        atlas_panda.schedconfig_json scj
),
pilot_statistics AS(
SELECT
    sc_slimmed.atlas_site,
    CASE
        WHEN REGEXP_LIKE(jobsarchived4.modificationhost, '^[^@]+@atlprd[0-9]+-[^-]+-[^.]+\.cern\.ch$')
        THEN REGEXP_SUBSTR(jobsarchived4.modificationhost, '@atlprd[0-9]+-[^-]+-([^.]+\.cern\.ch)', 1, 1, NULL, 1)
        WHEN INSTR(jobsarchived4.modificationhost, '@') > 0
        THEN REGEXP_SUBSTR(jobsarchived4.modificationhost, '@(.+)', 1, 1, NULL, 1)
        ELSE jobsarchived4.modificationhost
    END as worker_node,
    'jobs' as KEY,
    JSON_OBJECT(
        KEY 'jobs_failed' VALUE COUNT(CASE WHEN jobstatus = 'failed' THEN 1 END),
        KEY 'jobs_finished' VALUE COUNT(CASE WHEN jobstatus = 'finished' THEN 1 END),
        KEY 'hc_failed' VALUE COUNT(CASE WHEN jobstatus = 'failed' AND produsername = 'gangarbt' THEN 1 END),
        KEY 'hc_finished' VALUE COUNT(CASE WHEN jobstatus = 'finished' AND produsername = 'gangarbt' THEN 1 END),
        KEY 'hssec_failed' VALUE SUM(CASE WHEN jobstatus = 'failed' THEN hs06sec ELSE 0 END),
        KEY 'hssec_finished' VALUE SUM(CASE WHEN jobstatus = 'finished' THEN hs06sec ELSE 0 END)
    ) AS pilot
FROM atlas_panda.jobsarchived4
JOIN sc_slimmed ON computingsite = sc_slimmed.panda_queue
WHERE endtime > CAST(SYSTIMESTAMP AT TIME ZONE 'UTC' AS DATE) - INTERVAL '1' DAY
AND jobstatus IN ('finished', 'failed')
AND modificationhost not like 'aipanda%'
AND modificationhost not like 'grid-job-%'
GROUP BY sc_slimmed.atlas_site,
    CASE
        WHEN REGEXP_LIKE(jobsarchived4.modificationhost, '^[^@]+@atlprd[0-9]+-[^-]+-[^.]+\.cern\.ch$')
        THEN REGEXP_SUBSTR(jobsarchived4.modificationhost, '@atlprd[0-9]+-[^-]+-([^.]+\.cern\.ch)', 1, 1, NULL, 1)
        WHEN INSTR(jobsarchived4.modificationhost, '@') > 0
        THEN REGEXP_SUBSTR(jobsarchived4.modificationhost, '@(.+)', 1, 1, NULL, 1)
        ELSE jobsarchived4.modificationhost
    END),
harvester_statistics AS (
SELECT
    sc_slimmed.atlas_site,
    TO_CHAR(SYSDATE, 'YYYY-MM-DD HH24:MI:SS') AS timestamp,
    'workers' AS KEY,
    JSON_OBJECT(
        KEY 'worker_failed' VALUE COUNT(CASE WHEN status = 'failed' THEN 1 END),
        KEY 'worker_finished' VALUE COUNT(CASE WHEN status = 'finished' THEN 1 END),
        KEY 'worker_cancelled' VALUE COUNT(CASE WHEN status = 'cancelled' THEN 1 END)
    ) AS harvester,
    CASE
        WHEN REGEXP_LIKE(nodeid, '^[^@]+@atlprd[0-9]+-[^-]+-[^.]+\.cern\.ch$')
        THEN REGEXP_SUBSTR(nodeid, '@atlprd[0-9]+-[^-]+-([^.]+\.cern\.ch)', 1, 1, NULL, 1)
        WHEN INSTR(nodeid, '@') > 0
        THEN REGEXP_SUBSTR(nodeid, '@(.+)', 1, 1, NULL, 1)
        ELSE nodeid
    END AS workernode
FROM atlas_panda.harvester_workers
JOIN sc_slimmed ON computingsite = sc_slimmed.panda_queue
WHERE endtime > CAST(SYSTIMESTAMP AT TIME ZONE 'UTC' AS DATE) - INTERVAL '1' DAY
AND status IN ('finished', 'failed')
AND nodeid not like 'grid-job-%'
GROUP BY
    sc_slimmed.atlas_site,
    CASE
        WHEN REGEXP_LIKE(nodeid, '^[^@]+@atlprd[0-9]+-[^-]+-[^.]+\.cern\.ch$')
        THEN REGEXP_SUBSTR(nodeid, '@atlprd[0-9]+-[^-]+-([^.]+\.cern\.ch)', 1, 1, NULL, 1)
        WHEN INSTR(nodeid, '@') > 0
        THEN REGEXP_SUBSTR(nodeid, '@(.+)', 1, 1, NULL, 1)
        ELSE nodeid
    END)
SELECT atlas_site, worker_node, key, pilot FROM pilot_statistics
UNION ALL
SELECT atlas_site, workernode, key, harvester FROM harvester_statistics;

COMMIT;

DBMS_APPLICATION_INFO.SET_MODULE( module_name => null, action_name => null);
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => null);

end;
/

ALTER TABLE "ATLAS_PANDA"."WORKER_NODE" ADD ("CPU_MODEL_NORMALIZED" VARCHAR2(128 BYTE));
ALTER TABLE "ATLAS_PANDA"."CPU_BENCHMARKS" ADD ("CPU_TYPE_NORMALIZED" VARCHAR2(128 BYTE));
CREATE INDEX "ATLAS_PANDA"."IDX_WORKER_NODE_CPU_MODEL_NORM"
ON "ATLAS_PANDA"."WORKER_NODE" ("CPU_MODEL_NORMALIZED");
CREATE INDEX "ATLAS_PANDA"."IDX_WORKER_NODE_CPU_TYPE_NORM"
ON "ATLAS_PANDA"."CPU_BENCHMARKS" ("CPU_TYPE_NORMALIZED");

-- This DDL will implicitly commit; it cannot be rolled back.
TRUNCATE TABLE "ATLAS_PANDA"."PANDADB_VERSION";  -- optional: REUSE STORAGE

INSERT INTO "ATLAS_PANDA"."PANDADB_VERSION" (component, major, minor, patch)
VALUES ('PanDA', 0, 0, 30);

COMMIT;  -- commits the INSERT; TRUNCATE already committed


```
## 8 Sept 2025 (DB version 0.0.29): Alter JEDI_DATASET_CONTENTS table
```
ALTER SESSION set DDL_LOCK_TIMEOUT = 30;
alter table "ATLAS_PANDA".JEDI_DATASET_CONTENTS MODIFY
(
FIRSTEVENT               NUMBER(11),
STARTEVENT               NUMBER(11),    
ENDEVENT                 NUMBER(11)    
);

CREATE INDEX "WN_METRICS_TIMESTAMP_IDX" ON "ATLAS_PANDA"."WORKER_NODE_METRICS" ("TIMESTAMP");

ALTER TABLE atlas_panda.ddm_endpoint
  ADD (detailed_status CLOB 
       CONSTRAINT detailed_status_is_json
       CHECK (detailed_status IS JSON) ENABLE);

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=29 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=29 where component ='SERVER';
commit;
```
## 23 June 2025 (DB version 0.0.28): Create WORKER_NODE_GPUS table and alter DATA_CAROUSEL_REQUESTS table
```
CREATE TABLE "ATLAS_PANDA"."WORKER_NODE_GPUS"(
    "SITE" varchar2(128),
    "HOST_NAME" varchar2(128),
    "VENDOR" varchar(128),
    "MODEL" varchar(128),
    "COUNT" number(3, 0),
    "VRAM" number(20, 0),
    "ARCHITECTURE" varchar(128),
    "FRAMEWORK" varchar(128),
    "FRAMEWORK_VERSION" varchar(20),
    "DRIVER_VERSION" varchar(20),
    "LAST_SEEN" date,
    CONSTRAINT PK_WORKER_NODE_GPU PRIMARY KEY ("SITE", "HOST_NAME", "VENDOR", "MODEL")
)ORGANIZATION INDEX COMPRESS 1;

CREATE INDEX IDX_WORKER_NODE_GPU_LAST_SEEN ON "ATLAS_PANDA"."WORKER_NODE_GPUS"("LAST_SEEN");-- Table Comment
COMMENT ON TABLE "ATLAS_PANDA"."WORKER_NODE_GPUS" IS 'Stores information about the GPUs associated to a worker node seen by PanDA pilots';-- Column Comments
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_GPUS"."SITE" IS 'The name of the site (not PanDA queue) where the worker node is located.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_GPUS"."HOST_NAME" IS 'The hostname of the worker node.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_GPUS"."VENDOR" IS 'GPU vendor, e.g. NVIDIA.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_GPUS"."MODEL" IS 'GPU model, e.g. A100 80GB.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_GPUS"."COUNT" IS 'Number of GPUs of this type in the worker node.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_GPUS"."VRAM" IS 'VRAM memory in MB.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_GPUS"."ARCHITECTURE" IS 'GPU architecture, e.g. Tesla, Ampere.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_GPUS"."FRAMEWORK" IS 'Driver framework available, e.g. CUDA.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_GPUS"."FRAMEWORK_VERSION" IS 'Version of the driver framework, e.g. 12.2';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_GPUS"."DRIVER_VERSION" IS 'Version of the driver, e.g. 575.51.03.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_GPUS"."LAST_SEEN" IS 'Timestamp of the last time the worker node was active.';


ALTER TABLE "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS" 
ADD (
    "LAST_STAGED_TIME" DATE,
    "LOCKED_BY" VARCHAR2(64 BYTE),
    "LOCK_TIME" DATE
);

COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."LAST_STAGED_TIME" IS 'Last time of update about staged files';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."LOCKED_BY" IS 'The process which locks the request entry';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."LOCK_TIME" IS 'Timestamp when the request entry was locked';

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=28 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=28 where component ='SERVER';
COMMIT; 
```
## 30 April 2025 (DB version 0.0.27): add NUCLEUS in JOBS_SHARE_STATS and adjust the oracle job accordingly
```
alter table "ATLAS_PANDA"."JOBS_SHARE_STATS" add "NUCLEUS" VARCHAR2(52 BYTE);
COMMENT ON COLUMN "ATLAS_PANDA"."JOBS_SHARE_STATS"."NUCLEUS" IS 'Name of the site where the task is assigned in WORLD cloud';
alter table "ATLAS_PANDA"."JOBSDEFINED_SHARE_STATS" add "NUCLEUS" VARCHAR2(52 BYTE);
COMMENT ON COLUMN "ATLAS_PANDA"."JOBSDEFINED_SHARE_STATS"."NUCLEUS" IS 'Name of the site where the task is assigned in WORLD cloud';

--------------------------------------------------------
--  DDL for Procedure UPDATE_JOBSACT_STATS_BY_GSHARE
--------------------------------------------------------
set define off;

CREATE OR REPLACE PROCEDURE "ATLAS_PANDA"."UPDATE_JOBSACT_STATS_BY_GSHARE"
AS
BEGIN
-- 16th Sept 2024 , ver 1.6
-- 14th Nov 2023 , ver 1.5
-- 27th Nov 2020 , ver 1.4
-- 29th Jan 2018 , ver 1.3
-- to easily identify the session and better view on resource usage by setting a dedicated module for the PanDA jobs
DBMS_APPLICATION_INFO.SET_MODULE( module_name => 'PanDA scheduler job', action_name => 'Aggregates data by global share for the active jobs!');
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => sys_context('userenv', 'host') || ' ( ' || sys_context('userenv', 'ip_address') || ' )' );

DELETE from ATLAS_PANDA.JOBS_SHARE_STATS;

INSERT INTO ATLAS_PANDA.JOBS_SHARE_STATS (TS, GSHARE, WORKQUEUE_ID, RESOURCE_TYPE,
                                          COMPUTINGSITE, JOBSTATUS,
                                          MAXPRIORITY, PRORATED_DISKIO_AVG, PRORATED_MEM_AVG, NJOBS, HS, VO, NUCLEUS)
WITH
    sc_slimmed AS (
    SELECT /*+ MATERIALIZE */ sc.panda_queue AS pq, sc.data.corepower AS cp
    FROM ATLAS_PANDA.schedconfig_json sc
    )
SELECT sysdate, gshare, workqueue_id, ja4.resource_type, computingSite, jobStatus,
      MAX(currentPriority) AS maxPriority,
      AVG(diskIO/NVL(ja4.coreCount, 1)) AS proratedDiskioAvg, AVG(minRamCount/NVL(ja4.coreCount, 1)) AS proratedMemAvg,
      COUNT(*) AS num_of_jobs, COUNT(*) * NVL(ja4.coreCount, 1) * sc_s.cp AS HS, VO, NUCLEUS
FROM ATLAS_PANDA.jobsActive4 ja4, sc_slimmed sc_s
WHERE ja4.computingsite = sc_s.pq
GROUP BY sysdate, gshare, workqueue_id, ja4.resource_type, computingSite, jobStatus, ja4.coreCount, sc_s.cp, VO, NUCLEUS;


COMMIT;

DBMS_APPLICATION_INFO.SET_MODULE( module_name => null, action_name => null);
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => null);

end;
/


--------------------------------------------------------
--  DDL for Procedure UPDATE_JOBSDEF_STATS_BY_GSHARE
--------------------------------------------------------
set define off;

CREATE OR REPLACE PROCEDURE "ATLAS_PANDA"."UPDATE_JOBSDEF_STATS_BY_GSHARE"
AS
BEGIN
-- 16th Sept 2024 , ver 1.2
-- 14th Nov 2023 , ver 1.1
-- 27th Nov 2020 , ver 1.0
-- Based on UPDATE_JOBSACT_STATS_BY_GSHARE
-- to easily identify the session and better view on resource usage by setting a dedicated module for the PanDA jobs
DBMS_APPLICATION_INFO.SET_MODULE( module_name => 'PanDA scheduler job', action_name => 'Aggregates data by global share for the active jobs!');
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => sys_context('userenv', 'host') || ' ( ' || sys_context('userenv', 'ip_address') || ' )' );


DELETE from ATLAS_PANDA.JOBSDEFINED_SHARE_STATS;

INSERT INTO ATLAS_PANDA.JOBSDEFINED_SHARE_STATS (TS, GSHARE, WORKQUEUE_ID, RESOURCE_TYPE,
                                          COMPUTINGSITE, JOBSTATUS,
                                          MAXPRIORITY, PRORATED_DISKIO_AVG, PRORATED_MEM_AVG, NJOBS, HS, VO, NUCLEUS)
WITH
    sc_slimmed AS (
    SELECT /*+ MATERIALIZE */ sc.panda_queue AS pq, sc.data.corepower AS cp
    FROM ATLAS_PANDA.schedconfig_json sc
    )
SELECT sysdate, gshare, workqueue_id, ja4.resource_type, computingSite, jobStatus,
      MAX(currentPriority) AS maxPriority,
      AVG(diskIO/NVL(ja4.coreCount, 1)) AS proratedDiskioAvg, AVG(minRamCount/NVL(ja4.coreCount, 1)) AS proratedDiskioAvg,
      COUNT(*) AS num_of_jobs, COUNT(*) * NVL(ja4.coreCount, 1) * sc_s.cp AS HS, VO, NUCLEUS
FROM ATLAS_PANDA.jobsDefined4 ja4, sc_slimmed sc_s
WHERE ja4.computingsite = sc_s.pq
GROUP BY sysdate, gshare, workqueue_id, ja4.resource_type, computingSite, jobStatus, ja4.coreCount, sc_s.cp, VO, NUCLEUS;


COMMIT;

DBMS_APPLICATION_INFO.SET_MODULE( module_name => null, action_name => null);
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => null);

end;
/

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=27 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=27 where component ='SERVER';
COMMIT;
```

## 09 April 2025 (DB version 0.0.26): add total local disk to worker node
```
ALTER TABLE "ATLAS_PANDA"."WORKER_NODE"
ADD "TOTAL_LOCAL_DISK" number(9,0);
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."CLOCK_SPEED" IS 'Clock speed of the CPU in MHz.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."TOTAL_LOCAL_DISK" IS 'Total local disk in GB.';

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=26 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=26 where component ='SERVER';
COMMIT;
```
## 24 February 2025 (DB version 0.0.25): add worker node map and cpu benchmarks
```
CREATE TABLE "ATLAS_PANDA"."WORKER_NODE"(
    "SITE" varchar2(128),
    "HOST_NAME" varchar2(128),
    "CPU_MODEL" varchar(128),
    "N_LOGICAL_CPUS" number(9,0),
    "N_SOCKETS" number(9,0),
    "CORES_PER_SOCKET" number(9,0),
    "THREADS_PER_CORE" number(9,0),
    "CPU_ARCHITECTURE" varchar2(20),
    "CPU_ARCHITECTURE_LEVEL" varchar2(20),
    "CLOCK_SPEED" number(9,2),
    "TOTAL_MEMORY" number(9,0),
    "LAST_SEEN" date,
    CONSTRAINT PK_WORKER_NODE PRIMARY KEY ("SITE", "HOST_NAME", "CPU_MODEL")
)ORGANIZATION INDEX COMPRESS 1;

CREATE INDEX IDX_WORKER_NODE_LAST_SEEN ON "ATLAS_PANDA"."WORKER_NODE"("LAST_SEEN");

-- Table Comment
COMMENT ON TABLE "ATLAS_PANDA"."WORKER_NODE" IS 'Stores information about worker nodes seen by PanDA pilots';

-- Column Comments
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."SITE" IS 'The name of the site (not PanDA queue) where the worker node is located.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."HOST_NAME" IS 'The hostname of the worker node.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."CPU_MODEL" IS 'The specific model of the CPU.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."N_LOGICAL_CPUS" IS 'Total number of logical CPUs (calculated as sockets * cores per socket * threads per core).';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."N_SOCKETS" IS 'Number of physical CPU sockets.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."CORES_PER_SOCKET" IS 'Number of CPU cores per physical socket.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."THREADS_PER_CORE" IS 'Number of threads per CPU core.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."CPU_ARCHITECTURE" IS 'The CPU architecture (e.g., x86_64, ARM).';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."CPU_ARCHITECTURE_LEVEL" IS 'The specific level/version of the CPU architecture.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."CLOCK_SPEED" IS 'Clock speed of the CPU in GHz.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."TOTAL_MEMORY" IS 'Total amount of RAM in MB.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE"."LAST_SEEN" IS 'Timestamp of the last time the worker node was active.';

CREATE TABLE "ATLAS_PANDA"."CPU_BENCHMARKS" (
    "CPU_TYPE" VARCHAR2(128),
    "SMT_ENABLED" NUMBER(1),  -- 0 or 1
    "SOCKETS" NUMBER(2),
    "CORES_PER_SOCKET" NUMBER(9),
    "NCORES" NUMBER(9),
    "SITE" VARCHAR2(128),
    "SCORE_PER_CORE" NUMBER(10,2),
    "TIMESTAMP" DATE,
    "SOURCE" VARCHAR2(256)
);

CREATE TABLE "ATLAS_PANDA"."WORKER_NODE_MAP"(
    "ATLAS_SITE" varchar2(128),
    "WORKER_NODE" varchar2(128),
    "CPU_TYPE" varchar(128),
    "LAST_SEEN" date,
    "CORES" number(9,0),
    "ARCHITECTURE_LEVEL" varchar2(20),
    CONSTRAINT PK_WORKER_NODE_MAP PRIMARY KEY ("ATLAS_SITE", "WORKER_NODE")
);


create or replace PROCEDURE UPDATE_WORKER_NODE_MAP
AS
BEGIN

-- 2025 02 24, ver 1.0
-- to easy identify the session and better view on resource usage by setting a dedicated module for the PanDA jobs
DBMS_APPLICATION_INFO.SET_MODULE( module_name => 'PanDA scheduler job', action_name => 'Updates worker node map with last days job data');
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => sys_context('userenv', 'host') || ' ( ' || sys_context('userenv', 'ip_address') || ' )' );

MERGE INTO ATLAS_PANDA.WORKER_NODE_MAP WNM
USING (
    WITH sc_slimmed AS (
        SELECT
            panda_queue,
            scj.data.atlas_site AS atlas_site
        FROM
            atlas_panda.schedconfig_json scj
    )
    SELECT
        DISTINCT
        sc_slimmed.atlas_site,
        CASE
            WHEN INSTR(jobsarchived4.modificationhost, '@') > 0
            THEN REGEXP_SUBSTR(jobsarchived4.modificationhost, '@(.+)', 1, 1, NULL, 1)
            ELSE jobsarchived4.modificationhost
        END AS WORKERNODE,
        REGEXP_SUBSTR(
            cpuconsumptionunit,
            's?\+?(.+?)\s\d+-Core',
            1, 1, NULL, 1
        ) AS CPU_TYPE,
        MAX(
            CASE
                WHEN cpuconsumptionunit IS NULL OR TRIM(cpuconsumptionunit) = ''
                THEN 0
                WHEN cpuconsumptionunit NOT LIKE '%-Core%'
                THEN 0
                ELSE
                    TO_NUMBER(NVL(REGEXP_SUBSTR(cpuconsumptionunit, '(\d+)-Core', 1, 1, NULL, 1), -1))
            END
        ) AS NUM_CORE,
        CPU_ARCHITECTURE_LEVEL
    FROM
        atlas_panda.jobsarchived4
    JOIN
        sc_slimmed
        ON jobsarchived4.computingsite = sc_slimmed.panda_queue
    WHERE
        endtime > sysdate - interval '1' day
        AND jobstatus IN ('finished', 'failed')
        AND modificationhost NOT LIKE 'aipanda%'
        AND CPU_ARCHITECTURE_LEVEL IS NOT NULL
        AND REGEXP_SUBSTR(
            cpuconsumptionunit,
            's?\+?(.+?)\s\d+-Core',
            1, 1, NULL, 1
        ) IS NOT NULL
    GROUP BY
        sc_slimmed.atlas_site,
        CASE
            WHEN INSTR(jobsarchived4.modificationhost, '@') > 0
            THEN REGEXP_SUBSTR(jobsarchived4.modificationhost, '@(.+)', 1, 1, NULL, 1)
            ELSE jobsarchived4.modificationhost
        END,
        REGEXP_SUBSTR(
            cpuconsumptionunit,
            's?\+?(.+?)\s\d+-Core',
            1, 1, NULL, 1
        ),
        CPU_ARCHITECTURE_LEVEL
) source
ON (
    source.ATLAS_SITE = WNM.ATLAS_SITE
    AND source.WORKERNODE = WNM.WORKER_NODE
    AND source.CPU_TYPE = WNM.CPU_TYPE
)
WHEN MATCHED THEN
    UPDATE SET
        WNM.LAST_SEEN = SYSDATE
WHEN NOT MATCHED THEN
    INSERT (
        ATLAS_SITE, WORKER_NODE, CPU_TYPE, CORES, ARCHITECTURE_LEVEL, LAST_SEEN
    )
    VALUES (
        source.ATLAS_SITE, source.WORKERNODE, source.CPU_TYPE, source.NUM_CORE,
        source.CPU_ARCHITECTURE_LEVEL, SYSDATE
    );

COMMIT;

DBMS_APPLICATION_INFO.SET_MODULE( module_name => null, action_name => null);
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => null);

end;


BEGIN
    dbms_scheduler.create_job(
        job_name => 'UPDATE_WORKER_NODE_MAP_JOB',
        job_type => 'PLSQL_BLOCK',
        job_action => 'BEGIN ATLAS_PANDA.UPDATE_WORKER_NODE_MAP;	END;',
        start_date => SYSTIMESTAMP,
        repeat_interval => 'FREQ=DAILY; BYHOUR=8; BYMINUTE=0; BYSECOND=0;',
        auto_drop => FALSE,
        enabled => TRUE,
        comments => 'Runs every day at 8 AM to refresh WORKER_NODE_MAP data.'
        );
END;
/

CREATE TABLE "ATLAS_PANDA"."WORKER_NODE_METRICS"(
    "SITE" varchar2(128),
    "HOST_NAME" varchar2(128),
    "TIMESTAMP" TIMESTAMP DEFAULT SYSTIMESTAMP AT TIME ZONE 'UTC',
    "KEY" varchar2(20),
    "STATISTICS" varchar2(500),
    CONSTRAINT wn_metrics_json CHECK ("STATISTICS" IS JSON) ENABLE
)
PARTITION BY RANGE ("TIMESTAMP")
INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) (
    PARTITION "WN_METRICS_BASE" VALUES LESS THAN (TO_DATE('2025-03-01', 'YYYY-MM-DD'))
);

CREATE INDEX mn_metrics_idx ON "ATLAS_PANDA"."WORKER_NODE_METRICS"("SITE", "HOST_NAME", "TIMESTAMP");

-- Table Comment
COMMENT ON TABLE "ATLAS_PANDA"."WORKER_NODE_METRICS" IS 'Metrics related to a worker node';

-- Column Comments
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_METRICS"."SITE" IS 'The name of the site (not PanDA queue) where the worker node is located.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_METRICS"."HOST_NAME" IS 'The hostname of the worker node.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_METRICS"."TIMESTAMP" IS 'Timestamp the metrics were collected.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_METRICS"."KEY" IS 'Key of the metrics entry.';
COMMENT ON COLUMN "ATLAS_PANDA"."WORKER_NODE_METRICS"."STATISTICS" IS 'Metrics in json format.';


create or replace PROCEDURE UPDATE_WORKER_NODE_METRICS
AS
BEGIN

-- 2025 03 19, ver 1.0
-- to easy identify the session and better view on resource usage by setting a dedicated module for the PanDA jobs
DBMS_APPLICATION_INFO.SET_MODULE( module_name => 'PanDA scheduler job', action_name => 'Updates worker node statistics with last days job and worker data');
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => sys_context('userenv', 'host') || ' ( ' || sys_context('userenv', 'ip_address') || ' )' );


INSERT INTO "ATLAS_PANDA"."WORKER_NODE_METRICS" (site, host_name, key, statistics)
WITH sc_slimmed AS (
    SELECT
        panda_queue,
        scj.data.atlas_site AS atlas_site
    FROM
        atlas_panda.schedconfig_json scj
),
pilot_statistics AS(
SELECT 
    sc_slimmed.atlas_site,
    CASE
        WHEN INSTR(jobsarchived4.modificationhost, '@') > 0
        THEN REGEXP_SUBSTR(jobsarchived4.modificationhost, '@(.+)', 1, 1, NULL, 1)
        ELSE jobsarchived4.modificationhost
    END as worker_node,
    'jobs' as KEY,
    JSON_OBJECT(
        KEY 'jobs_failed' VALUE COUNT(CASE WHEN jobstatus = 'failed' THEN 1 END),
        KEY 'jobs_finished' VALUE COUNT(CASE WHEN jobstatus = 'finished' THEN 1 END),
        KEY 'hc_failed' VALUE COUNT(CASE WHEN jobstatus = 'failed' AND produsername = 'gangarbt' THEN 1 END),
        KEY 'hc_finished' VALUE COUNT(CASE WHEN jobstatus = 'finished' AND produsername = 'gangarbt' THEN 1 END),
        KEY 'hssec_failed' VALUE SUM(CASE WHEN jobstatus = 'failed' THEN hs06sec ELSE 0 END),
        KEY 'hssec_finished' VALUE SUM(CASE WHEN jobstatus = 'finished' THEN hs06sec ELSE 0 END)
    ) AS pilot
FROM atlas_panda.jobsarchived4
JOIN sc_slimmed ON computingsite = sc_slimmed.panda_queue
WHERE endtime > CAST(SYSTIMESTAMP AT TIME ZONE 'UTC' AS DATE) - INTERVAL '1' DAY
AND jobstatus IN ('finished', 'failed')
AND modificationhost not like 'aipanda%'
GROUP BY sc_slimmed.atlas_site,
    CASE
        WHEN INSTR(jobsarchived4.modificationhost, '@') > 0
        THEN REGEXP_SUBSTR(jobsarchived4.modificationhost, '@(.+)', 1, 1, NULL, 1)
        ELSE jobsarchived4.modificationhost
    END),
harvester_statistics AS (
SELECT 
    sc_slimmed.atlas_site,
    TO_CHAR(SYSDATE, 'YYYY-MM-DD HH24:MI:SS') AS timestamp, 
    'workers' AS KEY,
    JSON_OBJECT(
        KEY 'worker_failed' VALUE COUNT(CASE WHEN status = 'failed' THEN 1 END),
        KEY 'worker_finished' VALUE COUNT(CASE WHEN status = 'finished' THEN 1 END),
        KEY 'worker_cancelled' VALUE COUNT(CASE WHEN status = 'cancelled' THEN 1 END)
    ) AS harvestor,
    CASE
        WHEN INSTR(nodeid, '@') > 0
        THEN REGEXP_SUBSTR(nodeid, '@(.+)', 1, 1, NULL, 1)
        ELSE nodeid
    END AS workernode
FROM atlas_panda.harvester_workers
JOIN sc_slimmed ON computingsite = sc_slimmed.panda_queue
WHERE endtime > CAST(SYSTIMESTAMP AT TIME ZONE 'UTC' AS DATE) - INTERVAL '1' DAY
AND status IN ('finished', 'failed')
GROUP BY 
    sc_slimmed.atlas_site,
    CASE
        WHEN INSTR(nodeid, '@') > 0
        THEN REGEXP_SUBSTR(nodeid, '@(.+)', 1, 1, NULL, 1)
        ELSE nodeid
    END)
SELECT atlas_site, worker_node, key, pilot FROM pilot_statistics
UNION ALL
SELECT atlas_site, workernode, key, harvestor FROM harvester_statistics;

COMMIT;

DBMS_APPLICATION_INFO.SET_MODULE( module_name => null, action_name => null);
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => null);

end;


BEGIN
    dbms_scheduler.create_job(
        job_name => 'UPDATE_WORKER_NODE_METRICS_JOB',
        job_type => 'PLSQL_BLOCK',
        job_action => 'BEGIN ATLAS_PANDA.UPDATE_WORKER_NODE_METRICS;	END;',
        start_date => SYSTIMESTAMP,
        repeat_interval => 'FREQ=DAILY; BYHOUR=8; BYMINUTE=0; BYSECOND=0;',
        auto_drop => FALSE,
        enabled => TRUE,
        comments => 'Runs every day at 8 AM to refresh WORKER_NODE_METRICS data.'
        );
END;
/

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=25 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=25 where component ='SERVER';
COMMIT;
```

## 14 February 2025 (DB version 0.0.24): add system metric related tables and columns

```
ALTER TABLE "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS" 
ADD (
    "SOURCE_TAPE" VARCHAR2(64 BYTE),
    "PARAMETERS" CLOB
);

ALTER TABLE "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS" ADD CONSTRAINT ensure_json_parameters CHECK ("PARAMETERS" IS JSON);

COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."SOURCE_TAPE" IS 'Physical tape behind source RSE';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."PARAMETERS" IS 'Extra parameters of staging in JSON';

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=24 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=24 where component ='SERVER';
COMMIT;
```

## 04 December 2024 (DB version 0.0.23): add system metric related tables and columns

```
CREATE TABLE "ATLAS_PANDA"."JOB_METRICS" (
    "PANDAID" NUMBER(11) NOT NULL,
    "JEDITASKID" NUMBER(11),
    "CREATIONTIME" DATE,
    "MODIFICATIONTIME" DATE,
    "DATA" CLOB,
    CONSTRAINT "PK_JOB_METRICS" PRIMARY KEY ("PANDAID")
)
PARTITION BY RANGE ("MODIFICATIONTIME") 
INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) (
    PARTITION "P_BASE" VALUES LESS THAN (TO_DATE('2024-12-01', 'YYYY-MM-DD'))
);

COMMENT ON TABLE "ATLAS_PANDA"."JOB_METRICS" IS 'System metrics per job';
COMMENT ON COLUMN "ATLAS_PANDA"."JOB_METRICS"."PANDAID" IS 'PandaID for the job';
COMMENT ON COLUMN "ATLAS_PANDA"."JOB_METRICS"."JEDITASKID" IS 'JEDI task ID for the job';
COMMENT ON COLUMN "ATLAS_PANDA"."JOB_METRICS"."CREATIONTIME" IS 'Time of data creation';
COMMENT ON COLUMN "ATLAS_PANDA"."JOB_METRICS"."MODIFICATIONTIME" IS 'Time of last update';
COMMENT ON COLUMN "ATLAS_PANDA"."JOB_METRICS"."DATA" IS 'Serialized dictionary of job metrics';


CREATE TABLE "ATLAS_PANDA"."TASK_METRICS" (
    "JEDITASKID" NUMBER(11) NOT NULL,
    "CREATIONTIME" DATE,
    "MODIFICATIONTIME" DATE,
    "DATA" CLOB,
    CONSTRAINT "PK_TASK_METRICS" PRIMARY KEY ("JEDITASKID")
)
PARTITION BY RANGE ("MODIFICATIONTIME") 
INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) (
    PARTITION "P_BASE" VALUES LESS THAN (TO_DATE('2024-12-01', 'YYYY-MM-DD'))
);

COMMENT ON TABLE "ATLAS_PANDA"."TASK_METRICS" IS 'System metrics per task';
COMMENT ON COLUMN "ATLAS_PANDA"."TASK_METRICS"."JEDITASKID" IS 'JEDI task ID for the task';
COMMENT ON COLUMN "ATLAS_PANDA"."TASK_METRICS"."CREATIONTIME" IS 'Time of data creation';
COMMENT ON COLUMN "ATLAS_PANDA"."TASK_METRICS"."MODIFICATIONTIME" IS 'Time of last update';
COMMENT ON COLUMN "ATLAS_PANDA"."TASK_METRICS"."DATA" IS 'Serialized dictionary of task metrics';

ALTER SESSION set DDL_LOCK_TIMEOUT = 30;
ALTER TABLE "ATLAS_PANDA"."JEDI_TASKS" ADD "ACTIVATEDTIME" DATE;
ALTER TABLE "ATLAS_PANDA"."JEDI_TASKS" ADD "QUEUEDTIME" DATE;

COMMENT ON COLUMN "ATLAS_PANDA"."JEDI_TASKS"."ACTIVATEDTIME" IS 'Time of activation processing workload';
COMMENT ON COLUMN "ATLAS_PANDA"."JEDI_TASKS"."QUEUEDTIME" IS 'Start time of queuing period ready to generate jobs';

ALTER TABLE "ATLAS_PANDA"."CONFIG"
ADD "VALUE_JSON" CLOB 
CONSTRAINT "VALUE_JSON_IS_JSON" CHECK ("VALUE_JSON" IS JSON);

ALTER TABLE "ATLAS_PANDA"."CONFIG"
DROP CONSTRAINT "CONFIG_VALUE_NN";

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=23 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=23 where component ='SERVER';
```



## 21 November 2024 (DB version 0.0.22): add ERROR_CLASSIFICATION table

```
CREATE TABLE "ATLAS_PANDA"."ERROR_CLASSIFICATION" ( 
"ID" NUMBER GENERATED ALWAYS AS IDENTITY ( START WITH 1000000 INCREMENT BY 1 NOCACHE NOORDER ) NOT NULL, 
"ERROR_SOURCE" VARCHAR2(30 BYTE) NOT NULL, 
"ERROR_CODE" NUMBER(10, 0) NOT NULL, 
"ERROR_DIAG" VARCHAR2(256 BYTE) NOT NULL, 
"DESCRIPTION" VARCHAR2(250 BYTE), 
"ERROR_CLASS" VARCHAR2(30 BYTE) NOT NULL, 
"ACTIVE" CHAR(1 BYTE) NOT NULL,
"REG_DATE" TIMESTAMP(6) DEFAULT CURRENT_TIMESTAMP, 
CONSTRAINT "PK_ERROR_CLASSIFICATION" PRIMARY KEY (ID)
);

COMMENT ON TABLE "ATLAS_PANDA"."ERROR_CLASSIFICATION" IS 'Classification of job error codes+messages to system, user or others';
COMMENT ON COLUMN "ATLAS_PANDA"."ERROR_CLASSIFICATION"."ID" IS 'Sequential ID of the request. 1M offset to avoid overlapping IDs with retry module';
COMMENT ON COLUMN "ATLAS_PANDA"."ERROR_CLASSIFICATION"."ERROR_SOURCE" IS 'Source of the error: pilotErrorCode, exeErrorCode, ddmErrorCode...';
COMMENT ON COLUMN "ATLAS_PANDA"."ERROR_CLASSIFICATION"."ERROR_CODE" IS 'Error code number';
COMMENT ON COLUMN "ATLAS_PANDA"."ERROR_CLASSIFICATION"."ERROR_DIAG" IS 'Error message';
COMMENT ON COLUMN "ATLAS_PANDA"."ERROR_CLASSIFICATION"."DESCRIPTION" IS 'Any description or comment on the entry';
COMMENT ON COLUMN "ATLAS_PANDA"."ERROR_CLASSIFICATION"."ERROR_CLASS" IS 'Error class: system, user,...';
COMMENT ON COLUMN "ATLAS_PANDA"."ERROR_CLASSIFICATION"."ACTIVE" IS 'Y or N. Depending on whether the entry is confirmed';
COMMENT ON COLUMN "ATLAS_PANDA"."ERROR_CLASSIFICATION"."REG_DATE" IS 'Registration date, defaults to current timestamp';

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=22 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=22 where component ='SERVER';
COMMIT;
```


## 18 November 2024 (DB version 0.0.21): add DATA_CAROUSEL tables&sequence. Add new column JEDI_TASKS.framework

```
CREATE TABLE "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS" (
    "REQUEST_ID" NUMBER NOT NULL,
    "DATASET" VARCHAR2(256 BYTE) NOT NULL,
    "SOURCE_RSE" VARCHAR2(64 BYTE),
    "DESTINATION_RSE" VARCHAR2(64 BYTE),
    "DDM_RULE_ID" VARCHAR2(64 BYTE),
    "STATUS" VARCHAR2(32 BYTE),
    "TOTAL_FILES" NUMBER(9,0),
    "STAGED_FILES" NUMBER(9,0),
    "DATASET_SIZE" NUMBER(18,0),
    "STAGED_SIZE" NUMBER(18,0),
    "CREATION_TIME" DATE,
    "START_TIME" DATE,
    "END_TIME" DATE,
    "MODIFICATION_TIME" DATE,
    "CHECK_TIME" DATE,
    CONSTRAINT "DATA_CAROU_REQ_PK" PRIMARY KEY ("REQUEST_ID") ENABLE
);

COMMENT ON TABLE "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS" IS 'Table of Data Carousel requests';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."REQUEST_ID" IS 'Sequential ID of the request, generated from Oracle sequence object ATLAS_PANDA.JEDI_DATA_CAROUSEL_REQUEST_ID_SEQ when new request is inserted';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."DATASET" IS 'Dataset to stage';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."SOURCE_RSE" IS 'Source RSE (usually tape) of staging';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."DESTINATION_RSE" IS 'Destination RSE (usually DATADISK) of staging';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."DDM_RULE_ID" IS 'DDM rule ID of the staging rule';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."STATUS" IS 'Status of the request';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."TOTAL_FILES" IS 'Number of total files of the dataset';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."STAGED_FILES" IS 'Number of files already staged';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."DATASET_SIZE" IS 'Size in bytes of the dataset';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."STAGED_SIZE" IS 'Size in bytes of files already staged';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."CREATION_TIME" IS 'Timestamp when the request is created';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."START_TIME" IS 'Timestamp when the request starts staging';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."END_TIME" IS 'Timestamp when the request ended';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."MODIFICATION_TIME" IS 'Timestamp of the last request update';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_REQUESTS"."CHECK_TIME" IS 'Last time when the request was checked';

CREATE SEQUENCE  "ATLAS_PANDA"."JEDI_DATA_CAROUSEL_REQUEST_ID_SEQ"  MINVALUE 1 MAXVALUE 9999999999999999999999999999 INCREMENT BY 1 START WITH 1 NOCACHE  NOORDER NOCYCLE;

CREATE TABLE "ATLAS_PANDA"."DATA_CAROUSEL_RELATIONS" (
    "REQUEST_ID" NUMBER(12,0) NOT NULL,
    "TASK_ID" NUMBER(12,0) NOT NULL,
    CONSTRAINT "DATA_CAROU_REL_UC" UNIQUE ("REQUEST_ID", "TASK_ID") ENABLE
);

COMMENT ON TABLE "ATLAS_PANDA"."DATA_CAROUSEL_RELATIONS" IS 'Table of mapping between Data Carousel requests and tasks';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_RELATIONS"."REQUEST_ID" IS 'ID of the request';
COMMENT ON COLUMN "ATLAS_PANDA"."DATA_CAROUSEL_RELATIONS"."TASK_ID" IS 'ID of the task';

ALTER TABLE "ATLAS_PANDA"."JEDI_TASKS" ADD "FRAMEWORK" VARCHAR2(50);
COMMENT ON COLUMN "ATLAS_PANDA"."JEDI_TASKS"."FRAMEWORK" IS 'Submission framework that was used to generate the task';


UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=21 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=21 where component ='SERVER';

```


## 16 September 2024 (DB version 0.0.20): add ATLAS_PANDA.JOBS_SHARE_STATS.PRORATED_MEM_AVG and ATLAS_PANDA.JOBSDEFINED_SHARE_STATS.PRORATED_MEM_AVG 

```
ALTER SESSION set DDL_LOCK_TIMEOUT = 30;
ALTER TABLE "ATLAS_PANDA"."JOBS_SHARE_STATS" ADD "PRORATED_MEM_AVG" NUMBER(11,2);
ALTER TABLE "ATLAS_PANDA"."JOBSDEFINED_SHARE_STATS" ADD "PRORATED_MEM_AVG" NUMBER(11,2);    

COMMENT ON COLUMN "ATLAS_PANDA"."JOBS_SHARE_STATS"."PRORATED_MEM_AVG" IS 'avg(minRamCount/corecount)';
COMMENT ON COLUMN "ATLAS_PANDA"."JOBSDEFINED_SHARE_STATS"."PRORATED_MEM_AVG" IS 'avg(minRamCount/corecount)';

set define off;

CREATE OR REPLACE PROCEDURE "ATLAS_PANDA"."UPDATE_JOBSACT_STATS_BY_GSHARE"
AS
BEGIN
-- 16th Sept 2024 , ver 1.6
-- 14th Nov 2023 , ver 1.5
-- 27th Nov 2020 , ver 1.4
-- 29th Jan 2018 , ver 1.3
-- to easily identify the session and better view on resource usage by setting a dedicated module for the PanDA jobs
DBMS_APPLICATION_INFO.SET_MODULE( module_name => 'PanDA scheduler job', action_name => 'Aggregates data by global share for the active jobs!');
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => sys_context('userenv', 'host') || ' ( ' || sys_context('userenv', 'ip_address') || ' )' );

DELETE from ATLAS_PANDA.JOBS_SHARE_STATS;

INSERT INTO ATLAS_PANDA.JOBS_SHARE_STATS (TS, GSHARE, WORKQUEUE_ID, RESOURCE_TYPE,
                                          COMPUTINGSITE, JOBSTATUS,
                                          MAXPRIORITY, PRORATED_DISKIO_AVG, PRORATED_MEM_AVG, NJOBS, HS, VO)
WITH
    sc_slimmed AS (
    SELECT /*+ MATERIALIZE */ sc.panda_queue AS pq, sc.data.corepower AS cp
    FROM ATLAS_PANDA.schedconfig_json sc
    )
SELECT sysdate, gshare, workqueue_id, ja4.resource_type, computingSite, jobStatus,
      MAX(currentPriority) AS maxPriority,
      AVG(diskIO/NVL(ja4.coreCount, 1)) AS proratedDiskioAvg, AVG(minRamCount/NVL(ja4.coreCount, 1)) AS proratedMemAvg,
      COUNT(*) AS num_of_jobs, COUNT(*) * NVL(ja4.coreCount, 1) * sc_s.cp AS HS, VO
FROM ATLAS_PANDA.jobsActive4 ja4, sc_slimmed sc_s
WHERE ja4.computingsite = sc_s.pq
GROUP BY sysdate, gshare, workqueue_id, ja4.resource_type, computingSite, jobStatus, ja4.coreCount, sc_s.cp, VO;


COMMIT;

DBMS_APPLICATION_INFO.SET_MODULE( module_name => null, action_name => null);
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => null);

end;
/


--------------------------------------------------------
--  DDL for Procedure UPDATE_JOBSDEF_STATS_BY_GSHARE
--------------------------------------------------------
set define off;

CREATE OR REPLACE PROCEDURE "ATLAS_PANDA"."UPDATE_JOBSDEF_STATS_BY_GSHARE"
AS
BEGIN
-- 16th Sept 2024 , ver 1.2
-- 14th Nov 2023 , ver 1.1
-- 27th Nov 2020 , ver 1.0
-- Based on UPDATE_JOBSACT_STATS_BY_GSHARE
-- to easily identify the session and better view on resource usage by setting a dedicated module for the PanDA jobs
DBMS_APPLICATION_INFO.SET_MODULE( module_name => 'PanDA scheduler job', action_name => 'Aggregates data by global share for the active jobs!');
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => sys_context('userenv', 'host') || ' ( ' || sys_context('userenv', 'ip_address') || ' )' );


DELETE from ATLAS_PANDA.JOBSDEFINED_SHARE_STATS;

INSERT INTO ATLAS_PANDA.JOBSDEFINED_SHARE_STATS (TS, GSHARE, WORKQUEUE_ID, RESOURCE_TYPE,
                                          COMPUTINGSITE, JOBSTATUS,
                                          MAXPRIORITY, PRORATED_DISKIO_AVG, PRORATED_MEM_AVG, NJOBS, HS, VO)
WITH
    sc_slimmed AS (
    SELECT /*+ MATERIALIZE */ sc.panda_queue AS pq, sc.data.corepower AS cp
    FROM ATLAS_PANDA.schedconfig_json sc
    )
SELECT sysdate, gshare, workqueue_id, ja4.resource_type, computingSite, jobStatus,
      MAX(currentPriority) AS maxPriority,
      AVG(diskIO/NVL(ja4.coreCount, 1)) AS proratedDiskioAvg, AVG(minRamCount/NVL(ja4.coreCount, 1)) AS proratedDiskioAvg,
      COUNT(*) AS num_of_jobs, COUNT(*) * NVL(ja4.coreCount, 1) * sc_s.cp AS HS, VO
FROM ATLAS_PANDA.jobsDefined4 ja4, sc_slimmed sc_s
WHERE ja4.computingsite = sc_s.pq
GROUP BY sysdate, gshare, workqueue_id, ja4.resource_type, computingSite, jobStatus, ja4.coreCount, sc_s.cp, VO;


COMMIT;

DBMS_APPLICATION_INFO.SET_MODULE( module_name => null, action_name => null);
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => null);

end;
/


UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=20 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=20 where component ='SERVER';
COMMIT;
```

## 2 September 2024 (DB version 0.0.19): add NUM_OF_CORES column to mv_jobsactive4_stats

```
ALTER SESSION set DDL_LOCK_TIMEOUT = 30;
ALTER TABLE "ATLAS_PANDA"."MV_JOBSACTIVE4_STATS" ADD "NUM_OF_CORES" NUMBER;

COMMENT ON COLUMN "ATLAS_PANDA"."MV_JOBSACTIVE4_STATS"."NUM_OF_CORES" IS 'Number of cores computed by grouping all set of attributes(columns) listed in that column, ';

set define off;

  CREATE OR REPLACE PROCEDURE "ATLAS_PANDA"."UPDATE_JOBSACTIVE_STATS" 
AS
BEGIN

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
  NUM_OF_CORES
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
    SUM(COALESCE(actualcorecount, corecount)) AS num_of_cores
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
    WORKQUEUE_ID;
commit;

DBMS_APPLICATION_INFO.SET_MODULE( module_name => null, action_name => null);
DBMS_APPLICATION_INFO.SET_CLIENT_INFO ( client_info => null);

end;

/

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=19 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=19 where component ='SERVER';
COMMIT;
```



## 10 July 2024 (DB version 0.0.18): add MINRAMCOUNT column to Harvester Worker table

```
ALTER SESSION set DDL_LOCK_TIMEOUT = 30;
ALTER TABLE "ATLAS_PANDA"."HARVESTER_WORKERS" ADD "MINRAMCOUNT" NUMBER(11,0);

COMMENT ON COLUMN "ATLAS_PANDA"."HARVESTER_WORKERS"."MINRAMCOUNT" IS 'Worker memory requirements';

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=18 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=18 where component ='SERVER';
COMMIT;
```


## 21 May 2024 (DB version 0.0.17): add OUTPUTFILETYPE column to JOBS tables

```
-- As ATLAS_PANDA
ALTER SESSION set DDL_LOCK_TIMEOUT = 30;
ALTER TABLE "ATLAS_PANDA"."JOBSDEFINED4" ADD "OUTPUTFILETYPE" VARCHAR2(32);
ALTER TABLE "ATLAS_PANDA"."JOBSWAITING4" ADD "OUTPUTFILETYPE" VARCHAR2(32);
ALTER TABLE "ATLAS_PANDA"."JOBSACTIVE4" ADD "OUTPUTFILETYPE" VARCHAR2(32);
ALTER TABLE "ATLAS_PANDA"."JOBSARCHIVED4" ADD "OUTPUTFILETYPE" VARCHAR2(32);

COMMENT ON COLUMN "ATLAS_PANDA"."JOBSDEFINED4"."OUTPUTFILETYPE" IS 'Comma-separated list of output file types for the job';
COMMENT ON COLUMN "ATLAS_PANDA"."JOBSWAITING4"."OUTPUTFILETYPE" IS 'Comma-separated list of output file types for the job';
COMMENT ON COLUMN "ATLAS_PANDA"."JOBSACTIVE4"."OUTPUTFILETYPE" IS 'Comma-separated list of output file types for the job';
COMMENT ON COLUMN "ATLAS_PANDA"."JOBSARCHIVED4"."OUTPUTFILETYPE" IS 'Comma-separated list of output file types for the job';

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=17 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=17 where component ='SERVER';
COMMIT;

-- Update BULKCOPY_PANDA_PARTITIONS

-- As ATLAS_PANDAARCH
ALTER TABLE "ATLAS_PANDAARCH"."JOBSARCHIVED" ADD "OUTPUTFILETYPE" VARCHAR2(32);

COMMENT ON COLUMN "ATLAS_PANDAARCH"."JOBSARCHIVED"."OUTPUTFILETYPE" IS 'Comma-separated list of output file types for the job';

```

## 28 Aug 2023 (DB version 0.0.16): add REALMODIFICATIONTIME column to JEDI_TASKS table

```
ALTER SESSION set DDL_LOCK_TIMEOUT = 30;

-- MODIFICATIONTIME TRIGGER
-- New column JEDI_TASKS.REALMODIFICATIONTIME
ALTER TABLE "ATLAS_PANDA"."JEDI_TASKS" ADD ("REALMODIFICATIONTIME" DATE);
COMMENT ON COLUMN "ATLAS_PANDA"."JEDI_TASKS"."REALMODIFICATIONTIME" IS 'Set ALWAYS to last modification time, without any tricks like old timestamps';

CREATE INDEX "ATLAS_PANDA"."JEDI_TASKS_REALMODTIME_IDX" ON "ATLAS_PANDA"."JEDI_TASKS" ("REALMODIFICATIONTIME");

-- Trigger to set JEDI_TASKS.REALMODIFICATIONTIME to current UTC timestamp
CREATE OR REPLACE TRIGGER "ATLAS_PANDA"."UPDATE_REALMODIFICATIONTIME"
BEFORE UPDATE OR INSERT OF MODIFICATIONTIME ON "ATLAS_PANDA"."JEDI_TASKS"
FOR EACH ROW
BEGIN
    :NEW."REALMODIFICATIONTIME" := SYS_EXTRACT_UTC(systimestamp);
END;
/

-- SQL_QUEUE TABLE

CREATE TABLE "ATLAS_PANDA"."SQL_QUEUE" 
   (	
    "TOPIC" VARCHAR2(50 BYTE),
    "PANDAID" NUMBER(11,0), 
    "EXECUTION_ORDER" NUMBER(5,0),
    "JEDITASKID" NUMBER(11,0), 
    "CREATIONTIME" DATE,
    "DATA" VARCHAR2(4000 BYTE),
    CONSTRAINT "SQL_QUEUE_PK" PRIMARY KEY ("TOPIC", "PANDAID", "EXECUTION_ORDER")
   );

CREATE INDEX "ATLAS_PANDA"."SQL_QUEUE_TOPIC_TASK_IDX" ON "ATLAS_PANDA"."SQL_QUEUE" ("TOPIC", "JEDITASKID");
CREATE INDEX "ATLAS_PANDA"."SQL_QUEUE_TOPIC_CREATIONTIME_IDX" ON "ATLAS_PANDA"."SQL_QUEUE" ("TOPIC", "CREATIONTIME");
   
COMMENT ON TABLE "ATLAS_PANDA"."SQL_QUEUE" IS 'Queue to send messages between agents';   
COMMENT ON COLUMN "ATLAS_PANDA"."SQL_QUEUE"."TOPIC" IS 'Topic of the message';
COMMENT ON COLUMN "ATLAS_PANDA"."SQL_QUEUE"."PANDAID" IS 'Job ID';
COMMENT ON COLUMN "ATLAS_PANDA"."SQL_QUEUE"."EXECUTION_ORDER" IS 'In case multiple SQLs need to be executed together';
COMMENT ON COLUMN "ATLAS_PANDA"."SQL_QUEUE"."JEDITASKID" IS 'JEDI Task ID in case the messages want to be batched';
COMMENT ON COLUMN "ATLAS_PANDA"."SQL_QUEUE"."CREATIONTIME" IS 'Timestamp when the message was created';
COMMENT ON COLUMN "ATLAS_PANDA"."SQL_QUEUE"."DATA" IS 'CLOB in JSON format containing the SQL query and variables';

-- Update versions
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=16 where component='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=16 where component='SERVER';
COMMIT;
```


## 28 Jun 2023 (DB version 0.0.15): add ERROR_DIAG column to JEDI_EVENTS table

```
-- AS ATLAS_PANDA
ALTER SESSION set DDL_LOCK_TIMEOUT = 30;
ALTER TABLE "ATLAS_PANDA"."JEDI_EVENTS" ADD ("ERROR_DIAG" VARCHAR2(500 BYTE));

DELETE FROM "ATLAS_PANDA"."PANDADB_VERSION" WHERE component='SCHEMA';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=15 where component='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=15 where component='SERVER';
COMMIT;
```

## 28 Mar 2023 (DB version 0.0.14): add ERROR_DIAG column to job tables

```
-- AS ATLAS_PANDA
ALTER SESSION set DDL_LOCK_TIMEOUT = 30;

ALTER TABLE "ATLAS_PANDA"."JOBSDEFINED4" ADD ("CPU_ARCHITECTURE_LEVEL" VARCHAR2(20));
ALTER TABLE "ATLAS_PANDA"."JOBSWAITING4" ADD ("CPU_ARCHITECTURE_LEVEL" VARCHAR2(20));
ALTER TABLE "ATLAS_PANDA"."JOBSACTIVE4" ADD ("CPU_ARCHITECTURE_LEVEL" VARCHAR2(20));
ALTER TABLE "ATLAS_PANDA"."JOBSARCHIVED4" ADD ("CPU_ARCHITECTURE_LEVEL" VARCHAR2(20));

COMMENT ON COLUMN "ATLAS_PANDA"."JOBSDEFINED4"."CPU_ARCHITECTURE_LEVEL" IS 'Micro architecture level, e.g. x86-64-v1';
COMMENT ON COLUMN "ATLAS_PANDA"."JOBSWAITING4"."CPU_ARCHITECTURE_LEVEL" IS 'Micro architecture level, e.g. x86-64-v1';
COMMENT ON COLUMN "ATLAS_PANDA"."JOBSACTIVE4"."CPU_ARCHITECTURE_LEVEL" IS 'Micro architecture level, e.g. x86-64-v1';
COMMENT ON COLUMN "ATLAS_PANDA"."JOBSARCHIVED4"."CPU_ARCHITECTURE_LEVEL" IS 'Micro architecture level, e.g. x86-64-v1';

-- ADD THE COLUMNS TO THE BULKCOPY_PANDA_PARTITIONS JOB

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=14 where component ='SCHEMA';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=14 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=14 where component ='SERVER';
COMMIT;

-- As ATLAS_PANDAARCH
ALTER TABLE "ATLAS_PANDAARCH"."JOBSARCHIVED" ADD ("CPU_ARCHITECTURE_LEVEL" VARCHAR2(20));

```

## 10 Feb 2023 (DB version 0.0.13): add ATLAS_PANDA.CARBON_REGION_EMISSIONS table

```
-- AS ATLAS_PANDA
CREATE TABLE "ATLAS_PANDA"."CARBON_REGION_EMISSIONS" 
   (	
    "REGION" VARCHAR2(16 BYTE), 
	"TIMESTAMP" DATE, 
	"VALUE" NUMBER(10,0), 
	CONSTRAINT "CARBON_REGION_EMISSIONS_PK" PRIMARY KEY ("REGION", "TIMESTAMP") ENABLE
   ) ORGANIZATION INDEX COMPRESS 1;

COMMENT ON TABLE "ATLAS_PANDA"."CARBON_REGION_EMISSIONS"  IS 'Table to store CO2 emission time series for a region or country';
COMMENT ON COLUMN "ATLAS_PANDA"."CARBON_REGION_EMISSIONS"."REGION" IS 'The name of the region. The region is usually a country, but can be more fine grained in large countries';
COMMENT ON COLUMN "ATLAS_PANDA"."CARBON_REGION_EMISSIONS"."TIMESTAMP" IS 'When the value was taken';
COMMENT ON COLUMN "ATLAS_PANDA"."CARBON_REGION_EMISSIONS"."VALUE" IS 'Emissions value in gCO2/kWh';

ALTER SESSION set DDL_LOCK_TIMEOUT = 30;
ALTER TABLE "ATLAS_PANDA"."JOBSDEFINED4" ADD ("GCO2_REGIONAL" NUMBER(10, 2), "GCO2_GLOBAL NUMBER"(10, 2));
ALTER TABLE "ATLAS_PANDA"."JOBSWAITING4" ADD ("GCO2_REGIONAL" NUMBER(10, 2), "GCO2_GLOBAL NUMBER"(10, 2));
ALTER TABLE "ATLAS_PANDA"."JOBSACTIVE4" ADD ("GCO2_REGIONAL" NUMBER(10, 2), "GCO2_GLOBAL NUMBER"(10, 2));
ALTER TABLE "ATLAS_PANDA"."JOBSARCHIVED4" ADD ("GCO2_REGIONAL" NUMBER(10, 2), "GCO2_GLOBAL NUMBER"(10, 2));

-- ALSO ADD THE COLUMNS TO BULKCOPY_PANDA_PARTITIONS

UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=13 where component ='SCHEMA';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=13 where component ='JEDI';
UPDATE "ATLAS_PANDA"."PANDADB_VERSION" SET major=0, minor=0, patch=13 where component ='SERVER';
COMMIT;

-- As ATLAS_PANDAARCH
ALTER TABLE ATLAS_PANDAARCH.JOBSARCHIVED ADD (GCO2_REGIONAL NUMBER(10, 2), GCO2_GLOBAL NUMBER(10, 2));

```

## 16 Sept 2022: add ATLAS_PANDA.TASK_EVALUATION table

```
CREATE TABLE "ATLAS_PANDA"."TASK_EVALUATION"
(
  "JEDITASKID" NUMBER(11) NOT NULL,
  "METRIC" VARCHAR2(128),
  "VALUE_JSON" CLOB,
  "TIMESTAMP" DATE,
  CONSTRAINT ensure_json_task_evaluation CHECK (value_json IS JSON),
  CONSTRAINT TASK_EVALUATION_PK PRIMARY KEY(jeditaskid, metric)
);

COMMENT ON TABLE "ATLAS_PANDA"."TASK_EVALUATION"  IS 'Evaluation values for active user tasks used to improve analysis job brokerage';
COMMENT ON COLUMN "ATLAS_PANDA"."TASK_EVALUATION"."JEDITASKID" IS 'Task id';
COMMENT ON COLUMN "ATLAS_PANDA"."TASK_EVALUATION"."METRIC" IS 'Metric being stored';
COMMENT ON COLUMN "ATLAS_PANDA"."TASK_EVALUATION"."VALUE_JSON" IS 'Value in JSON format';
COMMENT ON COLUMN "ATLAS_PANDA"."TASK_EVALUATION"."TIMESTAMP" IS 'Timestamp when metric was generated';
```

## 20 Jul 2022: add JEDI_DATASETS.NFILESMISSNG
```
ALTER SESSION SET DDL_LOCK_TIMEOUT=600;

ALTER TABLE ATLAS_PANDA.JEDI_DATASETS ADD NFILESMISSING NUMBER(10);
COMMENT ON COLUMN "ATLAS_PANDA"."JEDI_DATASETS"."NFILESMISSING" IS 'The number of missing files for datasets';

commit;
```

## 15 Jun 2022: add validation for schedconfig json
```
ALTER TABLE ATLAS_PANDA.schedconfig_json
ADD CONSTRAINT schedconfig_data_validation check (data is JSON);
```

## 24 May 2022: add TASK_ATTEMPTS table and schedule clean up job to keep only last years data
```
CREATE TABLE "ATLAS_PANDA"."TASK_ATTEMPTS"
  (
    jeditaskid NUMBER(11),
    attemptnr NUMBER(6),
    starttime DATE,
    endtime DATE,
    startstatus VARCHAR2(32),
    endstatus VARCHAR2(32),
    CONSTRAINT TASK_ATTEMPTS_PK PRIMARY KEY (jeditaskid, attemptnr)
  )
  PARTITION BY RANGE (starttime) INTERVAL (NUMTODSINTERVAL(1, 'DAY')) 
    (PARTITION "DATA_BEFORE_20220524" VALUES LESS THAN (TIMESTAMP '2022-05-24 00:00:00') )
  ;

BEGIN
dbms_scheduler.create_job(
	job_name => 'SL_WINDOW_TASK_ATTEMPTS_1YEAR',
	job_type => 'PLSQL_BLOCK',
	job_action => 'BEGIN ATLAS_PANDA.PANDA_TABLE_SL_WINDOW(''TASK_ATTEMPTS'',''STARTTIME'', 365); END; ',
	start_date => SYSTIMESTAMP,
	repeat_interval => 'FREQ=WEEKLY; BYDAY=TUE; BYHOUR=11; BYMINUTE=0; BYSECOND=0;',
	auto_drop => FALSE,
	enabled => TRUE,
	comments =>  'Sustains 365 days of data sliding window on the TASK_ATTEMPTS table! The table is partitioned daily using the automatic INTERVAL approach');
END;
```

## 26 Nov 2021: add floating point precision to MEMORY_LEAK_X2 columns
```
ALTER TABLE ATLAS_PANDAARCH.JOBSARCHIVED modify memory_leak_x2 NUMBER(14,3);

ALTER TABLE ATLAS_PANDA.JOBSDEFINED4 modify memory_leak_x2 NUMBER(14,3);
ALTER TABLE ATLAS_PANDA.JOBSWAITING4 modify memory_leak_x2 NUMBER(14,3);
ALTER TABLE ATLAS_PANDA.JOBSACTIVE4 modify memory_leak_x2 NUMBER(14,3);
ALTER TABLE ATLAS_PANDA.JOBSARCHIVED4 modify memory_leak_x2 NUMBER(14,3);

ALTER TABLE ATLAS_PANDA.JEDI_TASKS modify memory_leak_x2 NUMBER(14,3);
```

## 22 Nov 2021: creation of SECRETS table
```
CREATE TABLE "ATLAS_PANDA"."SECRETS"
   ( "OWNER" VARCHAR2(60) NOT NULL ENABLE,
     "UPDATED_AT" TIMESTAMP (6) NOT NULL ENABLE,
     "DATA" CLOB,
     PRIMARY KEY ("OWNER")
  );
```

## 9 Nov 2021: creation of METRICS table and adding new columns to HARVESTER_WORKERS
```
ALTER TABLE ATLAS_PANDA.HARVESTER_WORKERS ADD (pilotStartTime DATE,
                                               pilotEndTime DATE,
                                               pilotStatus VARCHAR2(80 BYTE),
                                               pilotStatusSyncTime DATE);

CREATE TABLE "DOMA_PANDA"."METRICS"
  (
    computingsite VARCHAR2(128),
    gshare VARCHAR2(32),
    metric VARCHAR2(128),
    value_json CLOB,
    timestamp DATE,
    CONSTRAINT ensure_json_metrics CHECK (value_json IS JSON),
    CONSTRAINT METRICS_SITE_GSHARE_METRIC_UQ UNIQUE (computingsite, gshare, metric)
  );
```