h1. Git branch workflow for Gamma

h2. Create a branch

<pre>
user@host:~/workspace/gamma (master)$ git checkout -b SCM-558
user@host:~/workspace/gamma (SCM-558)$ 
</pre>

This creates a feature branch and switches you to it.

h2. Write some code

Make changes to your code, add them, and commit them like usual. 

h2. Catch up with master

Occasionally, say once daily, you will want to rebase on top of master to make sure your branch does not fall too far behind.

<pre>
user@host:~/workspace/gamma (SCM-558)$ git fetch github
user@host:~/workspace/gamma (SCM-558)$ git rebase github/master
</pre>

h2. Merge the branch and push changes to github

<pre>
user@host:~/workspace/gamma (SCM-558)$ git checkout master
user@host:~/workspace/gamma (master)$ git pull github master
user@host:~/workspace/gamma (master)$ git merge SCM-558
user@host:~/workspace/gamma (maser)$ git push github master
</pre>

h2. Delete the feature branch

<pre>
user@host:~/workspace/gamma (SCM-558)$ git branch -d SCM-558
</pre>
