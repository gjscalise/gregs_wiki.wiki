<p>This page is used to describe a few CSV tricks and notes to use when creating CSV files from SQL or a programming language.

<!-- TODO: add cheatsheet -->
<table>
<caption><h3>Cheat Sheet</h3></caption>
<tr><th>Command/Value</th><th>Comments</th></tr>
<tr><td>1 million</td><td>You can only load a little over a million rows to Excel</td></tr>
<tr><td>""</td><td>How to escape double-quotes in a CSV</td></tr> 
<!-- 
<tr><td></td><td></td></tr> 
-->
</table>

<h3>Tip #1 - Use double quotes. </h3>
<li>When generating a csv file with sql or a programming language add a double quote to any double quotes to escape them <code>""</code> and wrap each column in double quotes (<code>"my column"</code> or <code>"my column text with ""quotes"" example"</code>).
then if the data has commas it won't cause an issue when you open or load the csv into Excel.  For instance say your data has a name like "Jo,e" the double quotes will keep Excel happy.
<pre>"name","id","comments"
"Jo,e","0","Test1"
"Jill","1","Test2"
"Bob","2","test3"
"Tom","3","my column text with ""quotes"" example"</pre>
</li>

<h3>Tip #2 - Dealing with Numbers</h3>
<p>How to create a CSV without Excel converting your numbers to scientific notation or losing the leading zeros.

<li>This might be a bit dumb, but I like to provide CSV files to users without them having to do much.  In order to stop Excel from messing with my numbers I use sql
or a programming language output Excel functions when creating csv files to save the database number format. (See examples below) 

<p>Testing the Excel function <code><b>CONCATENATE</b></code> seemed to work the best for me in the senerioes I tested...  But an alternate that only worked
on the leading zeroes was the Excel <code><b>TEXT</b></code> function.  See examples below.

<P>A <b><code>CONCATENATE</b></code> example... to stop Excel from losing leading zero or changing the number to scientific notation i.e. 9.87654321098765E+28 in you csv file.
```sql
with cte_select as (
select '0011223344' as my_varchar_num from dual
union
select '0022223344' as my_varchar_num from dual
union 
select '0033223344' as my_varchar_num from dual
union
select '98765432109876543210987654321' as my_varchar_num from dual
)
select 0 as sort_key, '"my_varchar_num","string value"' from dual
union
select rownum, '"'||my_varchar_num||'","=CONCATENATE(""'||my_varchar_num||'"")"' from cte_select 
order by 1
;
```

<p>So the output might look somehting like this. (Ignoring the sort key)
<pre>
"my_varchar_num","string value"
"0011223344","=CONCATENATE(""0011223344"")"
"0022223344","=CONCATENATE(""0022223344"")"
"0033223344","=CONCATENATE(""0033223344"")"
"98765432109876543210987654321","=CONCATENATE(""98765432109876543210987654321"")"
</pre>

<p>An alternate solution that only works with the leading zeros is to use the Excel function <b><code>TEXT</code></b>

If you want to generate a csv from Oracle or some other source where you have a number or "number" with leading zero's you can use this trick... I'm taking the "column" in my select and generating the csv value of "=TEXT(col1,""0000"")"  where 0000 is the number of characters in my varchar number with leading zeros.  In my case the length of the numbers was inconsistent, so I had to deal with that with sql.  If the nubmer is 2 digits, then you would use "00".  If the number was 4 digitis you would use "0000".

<b>Leading zeros only solution in Excel building the csv with sql</b>
<p>
<pre>
with cte_select as (
select '0011223344' as my_varchar_num from dual
union
select '0022223344' as my_varchar_num from dual
union 
select '0033223344' as my_varchar_num from dual
)
select '"my_varchar_num","string value"' from dual
union
select '"'||my_varchar_num||'","=TEXT('||my_varchar_num||',""'||lpad('0',length(my_varchar_num),'0')||'"")"' from cte_select;</pre>

<p>The sql above generates the following literal text that you could save to a csv file.  Save the contents to a file, then double click the file to check the values in Excel.  Or drag to a word editor to view the actual contents.
<pre>"my_varchar_num","string value"
"0033223344","=TEXT(0033223344,""0000000000"")"
"0022223344","=TEXT(0022223344,""0000000000"")"
"0011223344","=TEXT(0011223344,""0000000000"")"</pre>
</li>


<h3>Alternate Seperator</h3>
<p>Creating a CSV with an alternate seperator

<li>If you want to use an alternate separator in a csv file other than a comma you can add a "sep" option at the top to tell programs like Excel how to open the data. For instance if you wanted to use a | you can add “sep=|” to the top of the csv file and Excel will open when you double-click it.
<pre>sep=|
name|id|comments
Joe|0|Test1
Jill|1|Test2
Bob|2|test3</pre>
</li>

<h3>Oracle hint</h3>
<p>Easy Oracle CSV file using a hint

<li>I'm not sure if this works everywhere and every case, but a shortcut to generate a csv in oracle with the <code>/*csv*/</code> hint.  This will create the columns in double quotes.
<br><code>select /*csv*/ * from My_Oracle_Table;</code>
</li>

<h3>How to property escape in CSV/Excel</h3>
<p>You can escape a double quote with another double quote.  
<br><code>""</code>
</li>

<h3>Spooling a csv file from Oracle cli sqlplus</h3>
<li>This is from the Ask Tom website, but this might be useful if you want to generate from a Linux client to create a csv with large data.   See my other Database tips for more on parallel.  Also your dba may or may not like the idea of using parallel...
<a href="https://asktom.oracle.com/pls/apex/f?p=100:11:0::::P11_QUESTION_ID:9536328100346697722#:~:text=You%20can%20take%20advantage%20of%20the%20CSV%20sql,select%20%2F%2A%2B%20parallel%20%2A%2F%2A%20from%20t%3B%20spool%20off">asktom post about csv, spool, utl_file example, etc</a>

```sql
set term off
set feed off
set sqlformat csv
spool out.csv
select /*+ parallel */* from t;
spool off
```
</li>


<h4>Todo</h4>
<ul>
<li>Add some database code to generate a csv using UTL_FILE as an example
<li>Look into how you do a cheatsheet with md.  I think there is a shortcut, maybe edit in Visual Studio code rather than on GitHub
