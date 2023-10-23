<h2>Oracle Dates and Bind variables</h2>

<h3>SQLPLUS</h3>
<p>SQLPLUS is the Oracle Database CLI (command line interface).

<p>Do your own research on this, there might be a better way to store bind variables with Oracle SQL Developer.  I generally use substitution or &amp; variables for testing.  I include some notes on bind variables because I occasionally set them manually for testing SQL/PLSQL changes.

<h3>Bind variables</h3>
<p>In SQLplus and Oracle SQL Developer you cannot define a "date" data type variable, but you can define a varchar/string variable and convert it to a date.  While Oracle will take a literal date string matching the NLS format and convert it, I recommend using TO_DATE or using the "date" keyword. i.e. `date 'YYYY-MM-DD' to avoid issues and have clearer statements.

> [!NOTE]
> The format of the string "date" will depend on your NLS_DATE format.  !!!You must match what you have set in NLS!

<p>Bind variable example... variable... execute...

```sql
set serveroutput on size unlimited;

variable var2 VARCHAR2(30)
execute :var2 := trunc(sysdate);

-- test bind variable var1
select :var2 from dual;

SELECT
     :var2 AS Date_ID
     ,to_char(to_date(:var2,'YYYY-MM-DD HH24:MI'),'MM/DD/YYYY' ) AS Full_Date
     ,to_char(to_date(:var2,'YYYY-MM-DD HH24:MI'),'DD') AS Days
     ,to_char(to_date(:var2,'YYYY-MM-DD HH24:MI'),'Mon') AS Month_Short
     ,to_char(to_date(:var2,'YYYY-MM-DD HH24:MI'),'MM') AS Month_Num
     ,to_char(to_date(:var2,'YYYY-MM-DD HH24:MI'),'Month') AS Month_Long
     ,to_char(to_date(:var2,'YYYY-MM-DD HH24:MI'),'YYYY') AS Year     
FROM dual;
```

> [!NOTE]
> You can run the following using **SQLplus** or using the "Run Script (F5)" button in **Oracle SQL Developer**.  If you use the <b>Run statement (ctrl-enter)</b> button in Oracle SQL Developer you will be prompted to enter the string date value each time you run a query with it. Either way the date string variable you would enter a string in the NLS_DATE format, then use to_date and to_char to change it in the SQL to the desired display format.  

<h3>NSL settings</h3>

```sql
select * from nls_database_parameters;  -- database nls setting (informational)
SELECT * FROM NLS_SESSION_PARAMETERS;   -- session nls setting (What you are currently using)
```

<h3>Example with NLS</h3>

```sql
alter session set NLS_DATE_FORMAT = 'YYYY-MM-DD';  -- Example... NLS 2023-10-23  

variable var1 VARCHAR2(30)
execute :var1 := date '2023-10-23'

select to_date(:var1,'YYYY-MM-DD') from dual;  -- set the var1 to your nsl date format in my case 2023-10-03
select to_char(to_date(:var1,'YYYY-MM-DD'),'MM/DD/YYYY') from dual;  -- use to_char to output the string that you want to display

SELECT
     :var1 AS Date_ID,
     TO_CHAR(to_date(:var1,'YYYY-MM-DD'),'MM/DD/YYYY' ) AS Full_Date,
     TO_CHAR(to_date(:var1,'YYYY-MM-DD'),'DD') AS Days, 
     TO_CHAR(to_date(:var1,'YYYY-MM-DD'),'Mon') AS Month_Short,
     TO_CHAR(to_date(:var1,'YYYY-MM-DD'),'MM') AS Month_Num,
     TO_CHAR(to_date(:var1,'YYYY-MM-DD'),'Month') AS Month_Long,
     TO_CHAR(to_date(:var1,'YYYY-MM-DD'),'YYYY') AS Year     
FROM dual;
```

<h3>Sysdate/Now</h3>

<p>If you want today or some number of days before or after today it's easiest to use the pseudocolumn <b>sysdate</b> in a query rather than a variable.  This is common if you want today or x - or + days from a date... Or some developers might know it as "now".

```sql
SELECT
     trunc(sysdate) AS Date_ID,
     TO_CHAR(trunc(sysdate),'MM/DD/YYYY' ) AS Full_Date,
     TO_CHAR(trunc(sysdate),'DD') AS Days, 
     TO_CHAR(trunc(sysdate),'Mon') AS Month_Short,
     TO_CHAR(trunc(sysdate),'MM') AS Month_Num,
     TO_CHAR(trunc(sysdate),'Month') AS Month_Long,
     TO_CHAR(trunc(sysdate),'YYYY') AS Year     
FROM dual;
```

<h3>x-days with SQL only</h3>

<p>Someone asked me about generating some dates for x-days for reporting purposes.  Here's an example SQL-only solution where I put together 30-days worth of data without using variables.

```sql
SELECT
     trunc(sysdate) - LEVEL + 1 AS Date_ID,
     TO_CHAR(trunc(sysdate) - LEVEL + 1,'MM/DD/YYYY' ) AS Full_Date,
     TO_CHAR(trunc(sysdate) - LEVEL + 1,'DD') AS Days, 
     TO_CHAR(trunc(sysdate) - LEVEL + 1,'Mon') AS Month_Short,
     TO_CHAR(trunc(sysdate) - LEVEL + 1,'MM') AS Month_Num,
     TO_CHAR(trunc(sysdate) - LEVEL + 1,'Month') AS Month_Long,
     TO_CHAR(trunc(sysdate) - LEVEL + 1,'YYYY') AS Year 
FROM   DUAL
CONNECT BY LEVEL <= 30;
```

<h3>Substution variables</h3>

<p>Oracle SQL Developer and SQLplus support <b>&amp;</b> variables.  You can set them at run time or by using the <b>define</b> command to set them.  If you forget to set them Oracle Sql Developer will prompt you. (SQLplus will prompt you depending on the settings, but by default, it should also prompt you for the values.).  

```sql
define mydate = trunc(sysdate);

-- test it
select &mydate from dual;

-- You can use it anywhere, sql files, queries, etc.
SELECT
     &mydate AS Date_ID,
     TO_CHAR(&mydate,'MM/DD/YYYY' ) AS Full_Date,
     TO_CHAR(&mydate,'DD') AS Days, 
     TO_CHAR(&mydate,'Mon') AS Month_Short,
     TO_CHAR(&mydate,'MM') AS Month_Num,
     TO_CHAR(&mydate,'Month') AS Month_Long,
     TO_CHAR(&mydate,'YYYY') AS Year     
FROM dual;
```

> [!NOTE]
> You can set the <b>&amp;</b> values then use the Oracle SQL Developer with the both the "Run Statement" and the "Run Script" buttons or when executing an SQL file through SQLplus

<h3>Providing Date Strings</h3>
<p>Example if you use a string date when updating or querying you can use <b>date</b> keyword.
<code>select date '2023-10-23' from dual;</code>

> [!NOTE]
> I haven't looked up the documents on the <b>date</b> keyword, but the above seems to work with a different NLS.  I still prefer to use TO_DATE with an explicit date format.  But I do often use the above form when quering the data base looking into data issues.  `where my_date = date '2023-10-23'`


