<h4>Pip</h4>

<ul>
<li>List installed packages
<br><code>pip list</code>

<li>Show detailed information about a package such as flask
<br><code>pip show flask</code>

<li>Remove package such as setuptools
<br><code>pip uninstall setuptools

</ul>

<h4>Creating a file indicating the required packages</h4>
<ul>
<li>
Create a file called <code><b>requirements.txt</b></code> add the packages and versions that you require.  == or <= or >= or blank for development.
<pre><code># requirements.txt
python-dotenv>=0.20.0
PyYAML>=6.0.1
setuptools>=65.5.0
</pre></code></li>

<li>Install the package with 
<br><code>pip install -r requirements.txt</code>

</ul>




