<h4>CSV Tricks and Notes</h4>

<ul>
<li>When building a csv file use double quotes around each column, then if the data has commas it won't cause an issue when you open or load the csv into Excel.  For instance say your data has a name like "Jo,e" the double quotes will keep Excel happy.
<pre><code>"name","id","comments"
"Jo,e","0","Test1"
"Jill","1","Test2"
"Bob","2","test3"</code></pre></li>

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
select '"'||my_varchar_num||'","=TEXT('||my_varchar_num||',""'||lpad('0',length(my_varchar_num),'0')||'"")"' from cte_select;
</code></pre>

<br>So you end up with a csv something like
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

</ul>



<h4>Todo</h4>Add some database code to generate a csv using UTL_FILE as an example