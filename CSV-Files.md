<h4>CSV Tricks and Notes</h4>

<ul>
<li>When you want to build a csv file with a select (or any language...) Add double quotes and then if the data has commas it won't cause an issue.  For instance say your data has a name like "Jo,e" the double quotes will keep excel happy.
<pre><code>"name","id","comments"
"Jo,e","0","Test1"
"Jill","1","Test2"
"Bob","2","test3"</code></pre></li>

<li>If you want to use a different separator like |, you can append “sep=|” to the top of the csv and it will open when you double-click it.  
<pre><code>sep=|
name|id|comments
Joe|0|Test1
Jill|1|Test2
Bob|2|test3</code></pre></li>

</ul>