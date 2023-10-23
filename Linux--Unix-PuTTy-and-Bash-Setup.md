<h2>PuTTy Settings
<h3>Default Window Size</h3>

<p>I'm always resizing my windows, so decided to change the default number of columns and rows to something larger.

<p>In Putty under <br><code>Window-> (Columns, Rows)</code></b> I set my to (120, 45)

<h3>Font</h3>
<p>Try <b>Lucida Console</b> or <b>Lucida Console Typewriter</b> Size 11.  On the same page set <b>Gap between text and window edge:</b> to 3

<h3>Keeping sessions alive</h3>
<p>Some of the worksites kill inactive sessions pretty quickly which can be annoying if you have multiple sessions open troubleshooting an issue, etc.  In <b>PuTTy</b> under <b>Connection</b> You can set the keepalives to 60 and check the "Enable TCP keepalives" to keep your session active.  

<h2>Bash User Setup</h2>

<h3>Example Bash profile</h3>

```bash
# ~/.bash_profile
if [ -f ~/.bashrc ]; then
    . ~/.bashrc
else
    echo "missing .bashrc"
fi

SHELL=/bin/bash

EDITOR=vim
set -o vi
```

<h3>Example Bash bashrc</h3>

```bash
# ~/.bashrc
PROMPT_DIRTRIM=3
PS1='\[\e[1;32m\]\u@\h\[\e[0m\]:\[\e[1;34m\]\w\[\e[0m\]\$ '

HISTSIZE=10000
#HISTFILESIZE=
HISTTIMEFORMAT="%Y/%m/%d %H:%M:%S "
HISTCONTROL="ignoredups"
```