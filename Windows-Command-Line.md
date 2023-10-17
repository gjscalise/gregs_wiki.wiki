<h2>Windows Command Prompt - CMD</h2>

<h3>How to get return code</h3>
<code>echo %ErrorLevel%</code>

<h3>Windows Command to check file signature.</h3>
<code>certutil -hashfile npp.8.5.4.portable.x64.zip sha256
<br>certutil -hashfile python-3.11.5-amd64.exe md5</code>

<h3>How to create a symbolic link on Windows.</h3>
<p>Right-click on "Command Prompt" and select "Run as Administrator" 
<br>
<p>Folder Example that creates an sql_worksheet link in the current directory to the a folder on a one drive.  
<code>mklink /D sql_worksheets "C:\Users\greg\OneDrive\Desktop\greg\sql_worksheets"</code>

<p>For files remove the /D, but the same idea.