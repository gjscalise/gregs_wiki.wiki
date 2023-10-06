<ul>
<li>Send script output to a file and to the console/standard out in bash</h5>
<pre><code>#!/bin/bash
log_file=/tmp/somelog.log
exec &> >(tee -a "$log_file")</code></pre>
</li>

<li><b>Get the script directory regardless of how the script was run</b> (/full/path/to/script/test.sh or ./test.sh, etc. ) - Useful for stuff like batch scripts ran manually or through a scheduler like cron or control-m, etc.  I use this to setup some some script that were ran on nfs shares that might have multiple directories on some environments, so I could figure out where the script was started and alias an environment variable to setup the runtime environment.
<pre><code>#!/bin/bash
DIR="$(dirname "$(readlink -f "$0")")"
ONE_DIR_UP="${DIR%/*}"
TWO_DIRS_UP=`basename ${DIR%/*/*}`

echo "your dir     ${DIR}"
echo "one  dir up  ${ONE_DIR_UP}"
echo "two  dirs up ${TWO_DIRS_UP}"
</pre></code>