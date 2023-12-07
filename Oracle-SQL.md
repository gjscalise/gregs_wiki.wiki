<h3>Variables in cursors ORA-00907</h3>
<p>I had an issue where it was complaining about missing () ... <b>ORA-00907: missing right parenthesis</b> when using a variable in the cursor select for the timezone.  

<p>I wanted to pull the tz from a properties table in case it needs to be changed.  We didn't have DBTIMEZONE set, so wasn't sure where else to get it.  The literal sql text worked, but with a variable, I was getting the error.

<p>Putting the variable in () fixed this issue.  Changing from <code>"... AT TIME ZONE c_db_tz"</code> to ... <code>"AT TIME ZONE (c_db_tz)"</code>

<p>See (c_db_tz) which will be set to something like 'US\Central' 

```sql
        with cte_audit_trail as (
            select
                OS_USERNAME
                ,regexp_replace(USERHOST, '\d{1,3}(\.|-)\d{1,3}(-|\.)(\d{1,3}(-|\.)\d{1,3})', '###-###-\3') as "MASKED_USERHOST"
                ,DBUSERNAME
                ,CURRENT_USER
                ,regexp_replace(CLIENT_PROGRAM_NAME, '\d{1,3}(\.|-)\d{1,3}(-|\.)(\d{1,3}(-|\.)\d{1,3})', '###-###-\3') as "MASKED_CLIENT_PROGRAM_NAME"
                ,to_char(from_tz(EVENT_TIMESTAMP_UTC, 'UTC' ) AT TIME ZONE (c_db_tz), 'YYYY-MM-DD HH24:MI') as "EVENT_TS"
            from
                unified_audit_trail 
            where
                unified_audit_policies = 'ORA_LOGON_FAILURES' 
                and dbusername = c_dbusername
                and return_code=1017
                and event_timestamp > sysdate - 1
            ), grp_by_min as (
            select * from cte_audit_trail 
            group by OS_USERNAME, "MASKED_USERHOST", DBUSERNAME, CURRENT_USER, "MASKED_CLIENT_PROGRAM_NAME", "EVENT_TS"
            --order by DBUSERNAME, "EVENT_TS"
            ), rnk as (
            select
            t.*
            ,row_number() over (partition by dbusername order by "EVENT_TS" desc) rn
            from grp_by_min t
            )
            select * from rnk where rn <= c_display_limit
            ;
```