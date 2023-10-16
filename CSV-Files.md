<h4>CSV Tricks and Notes</h4>

<!-- TODO: add cheatsheet -->
<table>
<caption><h3>Cheat Sheet</h3></caption>
<tr><th>Command/Value</th><th>Comments</th></tr>
<tr><td>1 million</td><td>You can only load a little over a million rows to excel</td></tr>
<tr><td>""</td><td>How to escape double-quotes in a CSV</td></tr> 
<!-- 
<tr><td></td><td></td></tr> 
-->
</table>

<h3>Tip #1 - Use double quotes. </h3>
<li>When building a csv file use double quotes around each column, then if the data has commas it won't cause an issue when you open or load the csv into Excel.  For instance say your data has a name like "Jo,e" the double quotes will keep Excel happy.
<pre><code>"name","id","comments"
"Jo,e","0","Test1"
"Jill","1","Test2"
"Bob","2","test3"</code></pre></li>

<h3>Tip #2 - How to create a CSV without Excel converting your numbers to scientific notation or losing the leading zeros.
<li>Use the Excel function... CONCATENATE to stop Excel from losing leading zero or changing the number to scientific notation i.e. 9.87654321098765E+28 in you csv file.
<code><pre>
with cte_select as (
select '0011223344' as my_varchar_num from dual
union
select '0022223344' as my_varchar_num from dual
union 
select '0033223344' as my_varchar_num from dual
union
select '98765432109876543210987654321' as my_varchar_num from dual
)
select 0, '"my_varchar_num","string value"' from dual
union
select rownum, '"'||my_varchar_num||'","=CONCATENATE(""'||my_varchar_num||'"")"' from cte_select 
order by 1
;</pre></code>

<li>This might be a bit dumb, but I get annoyed how Excel messes up numbers.  I think you could build this with a query fairly easily.
For instance...
<br><PRE>"Mary","=TEXT(01,""00"")","Do formula work"</PRE>
<br>You could 

<li>If you want to use an alternate separator in a csv file other than a comma you can add a "sep" option at the top to tell programs like Excel how to open the data. For instance if you wanted to use a | you can append “sep=|” to the top of the csv file and it will open when you double-click it.
<pre><code>sep=|
name|id|comments
Joe|0|Test1
Jill|1|Test2
Bob|2|test3</code></pre></li>

<li>I'm not sure if this works everywhere to generate a csv, but this script the file with double-quotes
<br><code>select /*csv*/ * from My_Oracle_Table;</code>

<li><b>Dealing with leading zeros in Excel</b>
<p>The common sense option is to import import the data, but I prefer to give people basic csv or have to do as little as possible in Excel, so this might seem a bit silly.  I find dealing with Oracle data in Excel if a bit of a pain.  If you want to generate a csv from Oracle or some other source where you have a number or "number" with leading zero's you can use this trick... Assuming you're using sql or a programming language.  Basically, I'm taking the "column" in my select and generating the csv value of "=TEXT(col1,""0000"")"  where 0000 is the number of characters in my varchar number with leading zeros.  In my case the length of the numbers was inconsistent, so I had to deal with that.
<pre><code>
with cte_select as (
select '0011223344' as my_varchar_num from dual
union
select '0022223344' as my_varchar_num from dual
union 
select '0033223344' as my_varchar_num from dual
)
select '"my_varchar_num","string value"' from dual
union
select '"'||my_varchar_num||'","=TEXT('||my_varchar_num||',""'||lpad('0',length(my_varchar_num),'0')||'"")"' from cte_select;</code></pre>

<br>You end up with a csv something like...
<pre><code>"my_varchar_num","string value"
"0033223344","=TEXT(0033223344,""0000000000"")"
"0022223344","=TEXT(0022223344,""0000000000"")"
"0011223344","=TEXT(0011223344,""0000000000"")"</code></pre>

<br>You should be able to open or view the expected numbers in Excel with leading zeros.
<br>
<br>This might also work with long numbers where Excel starts converting them to scientific notation.
</li>

<li>How to property escape in CSV/Excel? 
<p>I'm not sure about this but when using a comma as the delimiter, you can escape a double quote with another double quote.  
<br><ode>""</code>
<br>So when generating a csv file with sql or a programming language it might be best to add a double quote to any double quotes.

</li>

<li>This is from the ask tom website, but this might be useful if you want to generate from a Linux client to create a csv with large data.   See my other Database tips for more on parallel.  Also your dba may or may not like the idea of using parallel...
<a href="https://asktom.oracle.com/pls/apex/f?p=100:11:0::::P11_QUESTION_ID:9536328100346697722#:~:text=You%20can%20take%20advantage%20of%20the%20CSV%20sql,select%20%2F%2A%2B%20parallel%20%2A%2F%2A%20from%20t%3B%20spool%20off">asktom post about csv, spool, utl_file example, etc</a>
<pre><code>set term off
set feed off
set sqlformat csv
spool out.csv
select /*+ parallel */* from t;
spool off</code></pre>

</ul>


<h4>Todo</h4>
<ul>
<li>Add some database code to generate a csv using UTL_FILE as an example
<li>Look into how you do a cheatsheet with md.  I think there is a shortcut, maybe edit in Visual Studio code rather than on GitHub
