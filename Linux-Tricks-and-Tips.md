<h4>Send script output to a file and to the console/standard out in bash</h4>
<code>
<pre>#!/bin/bash
log_file=/tmp/somelog.log
exec &> >(tee -a "$mylog")</pre>
</code>
