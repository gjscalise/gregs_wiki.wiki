<h3>DDL lock timeout</h3>
Set lock wait time out from 0 to 15 minutes.
<br><code>alter session set ddl_lock_timeout = 15;</code>

<h3>Enable parallel query and DML.</h3>  

```sql
alter session enable parallel query;
alter session enable parallel dml;
```

<br>Also you can also use "force"

```sql
alter session force parallel ddl parallel 16;
alter session force parallel query parallel 16;
alter session force parallel dml parallel 16;
```


<h3>Excel column compare.</h3>

```sql
with cte_select as (
select partition_name,high_value,
row_number() over (order by  partition_name) as "rn"
 from all_IND_PARTITIONS where index_name = 'MY_INDEX1'
 --and rownum < 10
)
select partition_name,high_value --,"rn"+2
,'=IF(G'||to_number("rn"+2)||'=I'||to_number("rn"+2)||',TRUE,FALSE)' as t1
,'=IF(H'||to_number("rn"+2)||'=J'||to_number("rn"+2)||',TRUE,FALSE)' as t1
from cte_select;
```

<h3>Tablespace usage</h3>

```sql
column "Tablespace" format a13
column "Used MB"    format 99,999,999
column "Free MB"    format 99,999,999
column "Total MB"   format 99,999,999
select
   fs.tablespace_name                          "Tablespace",
   (df.totalspace - fs.freespace)              "Used MB",
   fs.freespace                                "Free MB",
   df.totalspace                               "Total MB",
   round(100 * (fs.freespace / df.totalspace)) "Pct. Free"
from
   (select
      tablespace_name,
      round(sum(bytes) / 1048576) TotalSpace
   from
      dba_data_files
   group by
      tablespace_name
   ) df,
   (select
      tablespace_name,
      round(sum(bytes) / 1048576) FreeSpace
   from
      dba_free_space
   group by
      tablespace_name
   ) fs
where
   df.tablespace_name = fs.tablespace_name
   and df.tablespace_name like 'MY_TABLESPACE%';
```

<h3>Create indexes</h3>
Check if they are local by looking at the locality and after creation, make them degree=1 (i.e. noparallel)
<br><code>select * from dba_part_indexes where table_name = 'TABLE1'; -- locality all = local</code>
<br><code>select * from user_indexes where table_name = 'TABLE1';</code>

<p>Snipit

```sql
alter session force parallel ddl parallel 16;
set timing on;
 
prompt MY_INDEX1_IDX
CREATE /*+ PARALLEL(16) */ INDEX "USER_ADM"."MY_TAB1_IDX" ON "USER_ADM"."TABLE1" (TRUNC("LOAD_DATE")) 
ONLINE LOCAL TABLESPACE "MY_INDX_TS" ;
alter index LD_PTARC_IDX noparallel;
```

Verify noparallel was set.
<br><code>select index_name,table_name,degree from all_indexes where table_name in ('TABLE1','TABLE2');</code>

<h3>Gather stats on a table</h3>

```sql
BEGIN
  SYS.DBMS_STATS.GATHER_TABLE_STATS (
     OwnName        => 'my_ADM'
    ,TabName        => 'my_table'
    ,Estimate_Percent  => dbms_stats.auto_sample_size
    ,Method_Opt        => 'for all columns size auto'
    ,Degree            => 16
    ,Cascade           => True
    ,No_Invalidate     => FALSE);
END;
/
```

<h3>DBMS_SCHEDULER one time job example</h3>
<p>One project using Control-M to schedule jobs and they would timeout and fail if they ran longer than 15 minutes.  So I created this script to launch the job, so it would be run in the background using DBMS_SCHEDULER.  If Control-M tried to launch the job again and the previous job was still running it would fail to due to a job already existing, which was the desired result.  I'm not sure if there is a better way to handle this.  I'm not sure if using "END" for the here mark was a good idea, but it worked fine.

```bash
#!/bin/bash

echo exit | $ORACLE_HOME/bin/sqlplus -s /${MYWALLET} <<END

set serveroutput on size unlimited

WHENEVER SQLERROR EXIT 1

BEGIN

  DBMS_SCHEDULER.CREATE_JOB (
   job_name           =>  'MY_RUN_ONCE_JOB',
   job_type           =>  'STORED_PROCEDURE',
   job_action         =>  'My_SCHEMA.RUN_LOAD_P',
   start_date         =>  sysdate + 45/(24*60*60),
   repeat_interval    =>  null,
   enabled            =>  TRUE,
   end_date           =>  null,
   auto_drop          =>  TRUE,
   comments           =>  'Loads data every 15 minutes though scheduled control-M job.');
END;
/

END
```

<h3>sqlplus prompt</h3>
<p>To set the sqlplus prompt to something like mylogin@mydev1> rather than sql&gt;

<p>Add this line to <b>global.sql</b> located where you installed the oracle client. Something like <code>C:\app\client\product\19.0.0\client_1\sqlplus\admin</code>
<br><code>set sqlprompt "_user'@'_connect_identifier'> '"</code>

<p>I've always set this for all users, but you could look into adding a login.sql if each users wants there own customizations.


<h3>Oracle explain plan</h3>

```sql
explain plan for 
select 1 from dual;

select * from table(dbms_xplan.display);
```

<h3>Oracle run sql and get stats example</h3>
<p>Connect to sqlplus

```sql
sqlplus user/pass@mydb
set linesize 200
set pagesize 1000
set autotrace traceonly
spool myfile.txt
@myfile_with_sql.sql
```

<h3>AWS Tablespace resize</h3>
<p>See <a href="https://repost.aws/knowledge-center/rds-oracle-resize-tablespace">rds-oracle-resize-tablespace</a>

<p>Tablespace usage and max size

```sql
select tablespace_name
    ,round(bytes/1024/1024/1024,2) as file_size_in_GB
    ,round(maxbytes/1024/1024/1024,2) as MAX_SIZE_GB
    ,round((maxbytes - bytes)/1024/1024/1024,2) as Available_GB
from dba_data_files ;
```

<p>See AWS docs, but aws is typically set to bigfile and auto extend, but you can check a tablespace with...

```sql
SELECT TABLESPACE_NAME, CONTENTS, BIGFILE FROM DBA_TABLESPACES;
```

and

```sql
SET LINESIZE 400
set long 999999
SELECT DBMS_METADATA.GET_DDL('TABLESPACE','MYTS_DATA') FROM DUAL;
```

<p>Increase space. See oracle docs, G=GB, T=TB, etc.

```sql
ALTER tablespace MYTS_DATA autoextend on maxsize 10000G;
```

<h3>AWS Oracle RDS sys grants</h3>

```sql
begin
    rdsadmin.rdsadmin_util.grant_sys_object(
        p_obj_name     => 'DBMS_SYSTEM',
        p_grantee      => 'MYUSER',
        p_privilege    => 'EXECUTE',
        p_grant_option => true);
end;
/
```

<h3>Alert log 12c?</h3>

```sql
select * from alertlog;
```

<h3>Write to Alert log</h3>

```sql
sys.DBMS_System.ksdwrt(2, l_msg);
```


<h3>Commands</h3>
To see error for Oracle subprograms, Packages, Procedures, Triggers, etc

```sql
show errors {object_type} {object_name}
show errors package my_package;
```

<h3>PL/SQL - Package and Procedure Names</h3>

```sql
        v_pkg_name      VARCHAR2(30) := utl_call_stack.subprogram (1)(1);
        v_object_name   VARCHAR2(30) := utl_call_stack.subprogram (1)(2);
```

<h3>Get the the call stack</h3>

```sql
begin
  FOR i IN 1 .. UTL_CALL_STACK.dynamic_depth LOOP
    DBMS_OUTPUT.put_line(
      RPAD(i, 10) ||
      RPAD(UTL_CALL_STACK.lexical_depth(i), 10) ||
      RPAD(TO_CHAR(UTL_CALL_STACK.unit_line(i),'99'), 10) ||
      RPAD(NVL(UTL_CALL_STACK.owner(i),' '), 10) ||
      RPAD(NVL(UTL_CALL_STACK.current_edition(i),' '), 10) ||
      UTL_CALL_STACK.concatenate_subprogram(UTL_CALL_STACK.subprogram(i))
    );
  END LOOP;
end;
/
```

<h3>Search the call stack</h3>

```sql
function called_by_prc_x return boolean as
    l_call_stack VARCHAR2(32767);
begin
    l_call_stack := DBMS_UTILITY.FORMAT_CALL_STACK;
    
    if instr(l_call_stack, 'PRC_X') > 0 then
        return true;
    end if;
    -- else
    return false;
EXCEPTION
    WHEN OTHERS THEN
        return false;
end;
/
```