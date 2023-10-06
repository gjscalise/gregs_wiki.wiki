<h4>CSV Tricks and Notes</h4>

<ul>
<li>When building a csv file use double quotes around each column, then if the data has commas it won't cause an issue when you open or load the csv into Excel.  For instance say your data has a name like "Jo,e" the double quotes will keep Excel happy.
<pre><code>"name","id","comments"
"Jo,e","0","Test1"
"Jill","1","Test2"
"Bob","2","test3"</code></pre></li>

<li>If you want to use an alternate separator in a csv file other than a comma you can add a "sep" option at the top to tell programs like Excel how to open the data. For instance if you wanted to use a | you can append “sep=|” to the top of the csv file and it will open when you double-click it.
<pre><code>sep=|
name|id|comments
Joe|0|Test1
Jill|1|Test2
Bob|2|test3</code></pre></li>

<li>I'm not sure if this works everywhere to generate a csv, but this script the file with double-quotes
<br><code>select /*csv*/ * from My_Oracle_Table;</code>

</ul>

<h4>Todo</h4>Add some database code to generate a csv using UTL_FILE as an example