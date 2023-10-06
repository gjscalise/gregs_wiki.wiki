<ul>
<li>Send script output to a file and to the console/standard out in bash</h5>
<pre><code>#!/bin/bash
log_file=/tmp/somelog.log
exec &> >(tee -a "$log_file")</code></pre>
</li>
