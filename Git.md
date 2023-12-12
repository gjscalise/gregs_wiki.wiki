<h2>Git Bash Configuration</h2>
Use your git username <code>$ git config --global user.name "joe.smith"</code>

The email account you setup for git.
`$ git config --global user.email "joe.smith@att.net"`

<pre><code>$ cat ~/.gitconfig
[user]
        name = joe.smith
        email = joe.smith@att.net
</code>
</pre>

You'll see your username and email
`$ git config --list`


`$ git config --global credential.helper manager-core`

Create a directory for the self-signed github.com SSL certificate.  In my example I created it in C:\Users\myuser\git_repos\certs\, then saved a copy of the cert as cacerts.crt or you would append the certificate if you have multiple.

Add the "http" tag and update the path to where you created the cacert.crt file.  See below as an example.
<pre><code>
$ vi ~/.gitconfig
[user]
        name = joe.smith
        email = joe.smith@att.net
[credential]
        helper = manager-core

[http "https://github.com"]
        ##################################
        # Self Signed Server Certificate #
        ##################################
        # MUST be PEM format
        # Some situations require both the CAPath AND CAInfo
        sslCAInfo = C:/Users/myuser/git_repos/certs/cacerts.crt
        sslCAPath = C:/Users/myuser/git_repos/certs/
        sslVerify = true
</pre></code>

Then you can run your `git clone` to get a local copy of a repo.  For example 
<pre><code>git clone https://github.com/foobar/myrepo.git</code></pre>

<h2>How to clone a Git wiki</h2>
Use the normal git clone url, but add "wiki" after the repo name and before ".git".  For example 
<pre><code>$ git clone https://github.com/foobar/myrepo.wiki.git</code></pre>

Merge info
<pre><code>
$ git show :/^Merge
$ git log --merges --simplify-merges
</code></pre>

show branch
`$ git branch`

Change branch
`$ git switch master`

<h3>Example using the develop branch</h3>
<p>
Clone <code>$ git clone https://github.com/foobar/myrepo.git</code>

Switch branch `$ git switch develop`

Verify branch `$ git branch`

Make changes... Add, Remove files, etc. `git add foobar`

Commit changes `$ git commit -m "tt-1234556 - Fixed issue for sprint x.x"`

Push changes to remote `$ git push -u origin develop:develop`

... Merge request or cherry pick the changes to push to the master branch?


<h3>Compare files between 2 branches.</h3>
Shows the changes between the master branch and the develop branch ignoring extra white spaces.  FYI the green text will be changes that are not in the master branch.  So red would be what will be removed.
<pre><code>git diff -w master develop </code></pre>

<h3>Merging specific files to master</h3>
<p>One project I worked on had a mix of changes on the master branch and a shared develop branch with 700+ file changes, so it was hard to determine what changes should be merged in one shot.  Check out the following article to move specific files from the "develop" branch to the master branch if you need to work through a long list of changes one at a time rather than a large merge. 
<a href="https://jasonrudolph.com/blog/2009/02/25/git-tip-how-to-merge-specific-files-from-another-branch/">See Merge Specific files</a>
Should be on master checkout file or directory from "develop" branch
<pre><code>git switch master
git branch 
git checkout develop AppScan/
git status
git commit -m "Merged change ###### from 'develop' branch
git push
</pre></code>

<h3>Check remote's name</h3>
<br><code>git remote -v</code>

<h3>See available branches</h3>
<br><code>git branch -r</code>

<h3>Pull from specific remote</h3>
<code>git pull origin master</code>
***Note that origin is the name of the remote and master is the branch name.

<h3>Refreshing Branch</h3>
Checkout branch
<code>git checkout -b develop</code>
Push the remote
<code>git push -u origin develop</code>

<h3>Dealing with Merge conflicts</h3>
<a href="https://stackoverflow.com/questions/161813/how-do-i-resolve-merge-conflicts-in-a-git-repository">stackoverflow.com</a><br>
<pre><code>
git config merge.tool vimdiff
git config merge.conflictstyle diff3
git config mergetool.prompt false
git mergetool
</code></pre>
If you want to get changes from REMOTE

:diffg RE
If you want to get changes from BASE

:diffg BA
If you want to get changes from LOCAL

:diffg LO

:wqa save and exit from vi

git commit -m "message"

See git clean but be careful not to delete untracked files.

<h3>Override the global git email and username</h3>
<ul>
<li>Change to the repo directory
<br><code>cd ~/git/my_repo</code></pre>
<br>Run config command
<br>
<br><pre><code>git config user.name "joe.smith"
git config user.email "joe.smith.v"</code></pre>


<h3>Set up ssh keys</h3>
I'm not sure how this can or would work with 2 factor authentication?
<ol>
<li>Settup ssh keys... key-gen
<li>Under setting in git add the public key
<li>Might need to setup the ~/.ssh/config
<br><pre><code>Host mygitalias
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_rsa.pub
</code></pre>
<li>You can test the ssh connection with??? or try to do a git clone
<br><pre>ssh -v git@github.com
<li>Update the remote
<br><code>git remote set-url origin git@github.com/myclondpath/mygitrepo.git
<li>Set the local or override git user.email and user.name if required (using multiple git accounts)
</ul>

<h3>Multiple accounts with GIT CLI</h3>
Install GIT CLI if required.  From gitbash
<br><code>winget install --id GitHub.cli</code>
<br>
<br>Login the approriate account by using this command
<br><code>gh auth login</code>

<p>Verify the repo url has the correct account under https://account@git_clone_url.git.
<pre>git remote -v
origin  https://gjscalise@github.com/gjscalise/gregs_wiki.wiki.git (fetch)
origin  https://gjscalise@github.com/gjscalise/gregs_wiki.wiki.git (push)</pre>

<p>Use add or set-url to add or modify the remote if needed.
git remote set-url origin https://gjscalise@github.com/gjscalise/gregs_wiki.wiki.git

<p>To push changes.  Logout/Login the correct account in the browser, then it should prmopt you on the account to use.


<h3>Remove files and history from git repo</h3>
<ol>
<li>Create a backout of your repo
<li>Run the delete command.  
<br>The -f is to force if you have some histories already saved (from doing multiple cleanups), so you might want to remove that.
<br><code>git filter-branch -f --index-filter 'git rm -r --cached --ignore-unmatch run_wrapper/test/myfolder/my_folder_to_delete/' HEAD</code>
<li>Force Push the changes
<br><code>git push origin --force --all</code>
</ol>

<h3>Search the history</h3>
<ul>
<li>I'm not sure how well this will work for larger repos, but I pushed all the changes out to a text file.  It's useful for searching for things like the author email address.
<code>git log --all --full-history > greg.txt</code>
<br>
<li>Another option to search for email/author, such at *potter*
<br><code>git log --format="%an <%ae>" | grep potter</code>
</ul>

<h3>List of all the files that have been added even if they've been deleted</h3>
<br><code>git log --pretty=format: --name-only --diff-filter=A | sort -u</code>

