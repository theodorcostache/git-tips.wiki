## Description

This guide presents useful basic operations like defining aliases and setting default editors but also covers more advanced operations like *"merge vs rebase"* and *interactive rebasing*. It also briefly describes the *reference log* and how it can be used to recover a deleted branch.  

## The basics

### Tell git who you are
```bash
$ git config --global user.name "Your Name"
$ git config --global user.email your.email@your-email.com
```

### Define aliases for basic commands

```bash
$ git config --global alias.co checkout
$ git config --global alias.br branch
$ git config --global alias.ci commit
$ git config --global alias.st status
```

### Printing the log

```bash
$ git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(cyan)<%an>%Creset' --abbrev-commit --relative-date --decorate --all"
```

### Display all aliases

```bash
$ git config --get-regexp alias
```

### Delete an alias
```bash
$ git config --global --unset alias.lg
```

### Intialize the repository

First we need to build something to work on:

```bash
$ git init
$ echo “line” -> a.txt
$ git st
$ git add a.txt
$ git st
$ git ci -a -m “Initial commit”
$ git st
$ git lg
```

Now let us make some more commits:

```bash
$ echo line > f1.txt && git add . && git commit -m "commit 1"
$ echo line > f2.txt && git add . && git commit -m "commit 2"
```

The git log output should look like this now:

```bash
$ git lg
* a91d000 - (HEAD -> master) commit 2 (3 seconds ago) <Theodor Costache>
* 9788fd3 - commit 1 (8 seconds ago) <Theodor Costache>
* a5a5263 - Initial commit (59 seconds ago) <Theodor Costache>
```
### Setting the default editor

To use gedit as the core editor for git, the core.editor property needs to be set.

```bash
$ git config --global core.editor gedit
```
### Going back to the original default editor

The *unset* flag deletes the property from the .gitconfig file.

```bash
$ git config –global –unset core.editor
```

### Set a custom merge tool and diff tool

```bash
$ git config --global merge.tool meld
$ git config --global diff.guitool meld
```

For windows we need to set also the path to the tool

```bash
$ git config --global mergetool.meld.cmd <path_to_tool>
$ git config --global difftool.meld.cmd <path_to_tool>
```

### Resolving conflicts using the mergetool

Let's create a conflict and resolve it using the mergetool.

```bash
$ git checkout -b branch
$ echo branch > problem.txt && git add . && git commit -m "problem branch"
$ git checkout master
$ echo master > problem.txt && git add . && git commit -m "problem master"
$ git merge branch
Auto-merging problem.txt
CONFLICT (add/add): Merge conflict in problem.txt
Automatic merge failed; fix conflicts and then commit the result.
```

Now try and use the merge tool, fix the conflict and commit the changes.

```bash
$ git mergetool
Merging:
problem.txt

Normal merge conflict for 'problem.txt':
  {local}: created file
  {remote}: created file

$ git commit
Merge branch 'branch'

# Conflicts:
#	problem.txt
#
# It looks like you may be committing a merge.
# If this is not correct, please remove the file
#	.git/MERGE_HEAD
# and try again.


# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
# On branch master
# All conflicts fixed but you are still merging.
#
# Changes to be committed:
#	modified:   problem.txt
#
# Untracked files:
#	problem.txt.orig
#
```

After everything is solved, the original file remains untracked and we need to
remove it.

```bash
$ git clean -n
Would remove problem.txt.orig
$ git clean -f
Removing problem.txt.orig
```

### Using the reference log - *git reflog*

> Reference logs, or "reflogs", record when the tips of branches
> and other references were updated in the local repository.

Now, let's suppose we need to undo the merge we just performed. To do this we could check out the reflog:

```bash
$ git reflog
8a74307 HEAD@{0}: commit (merge): Merge branch 'branch'
534c7f1 HEAD@{1}: commit: problem master
a91d000 HEAD@{2}: checkout: moving from branch to master
ad1f633 HEAD@{3}: commit: problem branch
a91d000 HEAD@{4}: checkout: moving from master to branch
a91d000 HEAD@{5}: commit: commit 2
9788fd3 HEAD@{6}: commit: commit 1
a5a5263 HEAD@{7}: commit (initial): Initial commit
```

To go back to the point before the merge we need to hard reset to HEAD@{1}.

```bash
$ git reset --hard HEAD@{1}
```

Now, let's delete the branch and then try to get it back using the reflog.

```bash
$ git lg
* 534c7f1 - (HEAD -> master) problem master (22 minutes ago) <Theodor Costache>
| * ad1f633 - (branch) problem branch (22 minutes ago) <Theodor Costache>
|/  
* a91d000 - commit 2 (42 minutes ago) <Theodor Costache>
* 9788fd3 - commit 1 (42 minutes ago) <Theodor Costache>
* a5a5263 - Initial commit (43 minutes ago) <Theodor Costache>

$ git branch -D branch
$ git lg
* 534c7f1 - (HEAD -> master) problem master (24 minutes ago) <Theodor Costache>
* a91d000 - commit 2 (44 minutes ago) <Theodor Costache>
* 9788fd3 - commit 1 (44 minutes ago) <Theodor Costache>
* a5a5263 - Initial commit (45 minutes ago) <Theodor Costache>
```

The reflog still has the commit hash from when the problem.txt file has been
committed.

```bash
$ git reflog
534c7f1 HEAD@{0}: reset: moving to HEAD@{1}
8a74307 HEAD@{1}: commit (merge): Merge branch 'branch'
534c7f1 HEAD@{2}: commit: problem master
a91d000 HEAD@{3}: checkout: moving from branch to master
ad1f633 HEAD@{4}: commit: problem branch
a91d000 HEAD@{5}: checkout: moving from master to branch
a91d000 HEAD@{6}: commit: commit 2
9788fd3 HEAD@{7}: commit: commit 1
a5a5263 HEAD@{8}: commit (initial): Initial commit
```

To recover the branch we just need to checkout the commit into a branch called *branch*.

```bash
$ git checkout HEAD@{4} -b branch
Switched to a new branch 'branch'
```

And everything is back again:

```bash
$ git lg
* 534c7f1 - (master) problem master (27 minutes ago) <Theodor Costache>
| * ad1f633 - (HEAD -> branch) problem branch (27 minutes ago) <Theodor Costache>
|/  
* a91d000 - commit 2 (47 minutes ago) <Theodor Costache>
* 9788fd3 - commit 1 (47 minutes ago) <Theodor Costache>
* a5a5263 - Initial commit (48 minutes ago) <Theodor Costache>
```

### Rebasing vs merging

Let's make a new branch from a previous commit and add a new file.

```bash
$ git co -b demo master~2
$ echo test > demo.txt && git add . && git commit -m "Demo"
$ git lg
* 32e849a - (HEAD -> demo) Demo (3 seconds ago) <Theodor Costache>
| * 534c7f1 - (master) problem master (3 hours ago) <Theodor Costache>
| | * ad1f633 - (branch) problem branch (3 hours ago) <Theodor Costache>
| |/  
| * a91d000 - commit 2 (4 hours ago) <Theodor Costache>
|/  
* 9788fd3 - commit 1 (4 hours ago) <Theodor Costache>
* a5a5263 - Initial commit (4 hours ago) <Theodor Costache>
```
By merging the branch into master, a new merge commit will be generated because a fast forward is not possible.

```bash
$ git co master && git merge demo
Merge made by the 'recursive' strategy.
 demo.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 demo.txt
$ git lg
*   13b6471 - (HEAD -> master) Merge branch 'demo' (29 seconds ago) <Theodor Costache>
|\  
| * 32e849a - (demo) Demo (3 minutes ago) <Theodor Costache>
* | 534c7f1 - problem master (3 hours ago) <Theodor Costache>
| | * ad1f633 - (branch) problem branch (3 hours ago) <Theodor Costache>
| |/  
|/|   
* | a91d000 - commit 2 (4 hours ago) <Theodor Costache>
|/  
* 9788fd3 - commit 1 (4 hours ago) <Theodor Costache>
* a5a5263 - Initial commit (4 hours ago) <Theodor Costache>
```

The history above doesn't look that pretty now. A way to avoid such things is to rebase and do a fast forward merge. Now let's reset the last merge and perform a rebase before merging.

```bash
$ git reset --hard HEAD@{1}
$ git co demo && git rebase master  
Switched to branch 'demo'
First, rewinding head to replay your work on top of it...
Applying: Demo
$ git co master && git merge demo --ff-only
Switched to branch 'master'
Updating 534c7f1..7c5abe5
Fast-forward
 demo.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 demo.txt
```

The git log will look a lot cleaner now and much easier to read.

```bash
$ git lg
* 7c5abe5 - (HEAD -> master, demo) Demo (81 seconds ago) <Theodor Costache>
* 534c7f1 - problem master (3 hours ago) <Theodor Costache>
| * ad1f633 - (branch) problem branch (3 hours ago) <Theodor Costache>
|/  
* a91d000 - commit 2 (4 hours ago) <Theodor Costache>
* 9788fd3 - commit 1 (4 hours ago) <Theodor Costache>
* a5a5263 - Initial commit (4 hours ago) <Theodor Costache>
```

### Interactive rebasing

Running git rebase with -i starts an interactive rebasing session. This allows
the altering of individual commits, and is very useful in cleaning up the history
 by removing, squashing or editing commits. Let us create a new branch now and do some commits.

```bash
$ git co -b rebase_demo
$ echo rb1 > rb1.txt && git add . && git commit -m "Rebase commit 1"
$ echo rb2 > rb2.txt && git add . && git commit -m "Rebase commit 2"
$ echo rb3 > rb3.txt && git add . && git commit -m "Rebase commit 3"
```

What we want now is to change the history in such a way the first two commits
are squashed together with the commit message "Rebase demo commit 1 and 2" and
the third commit message says "Rebase demo commit 3" instead of "Rebase commit 3".


```bash
$ git rebase -i HEAD~3
```

This will output something like this:

```bash
pick 93b1052 Rebase commit 1
pick 6e06629 Rebase commit 2
pick 563bb54 Rebase commit 3

# Rebase 7c5abe5..563bb54 onto 7c5abe5 (3 command(s))
#
# Commands:
# p, pick = use commit
# r, reword = use commit, but edit the commit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like "squash", but discard this commit's log message
# x, exec = run command (the rest of the line) using shell
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out
```

For squashing the second commit into the first commit, the *pick* command has to
be changed into a *squash* command and for editing the message for the third commit,
the *reword* command is needed.

Change the file in the following way, save it and exit the editor.

```bash
pick 93b1052 Rebase commit 1
s 6e06629 Rebase commit 2
r 563bb54 Rebase commit 3

# Rebase 7c5abe5..563bb54 onto 7c5abe5 (3 command(s))
#
# Commands:
# p, pick = use commit
# r, reword = use commit, but edit the commit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like "squash", but discard this commit's log message
# x, exec = run command (the rest of the line) using shell
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out
~                                                       
```

Now the editor for the squash commit message will come up. Let's change the  message
to "Rebase demo commit 1 and 2".

```bash
# This is a combination of 2 commits.
# The first commit's message is:

Rebase commit 1

# This is the 2nd commit message:

Rebase commit 2

# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
#
# Date:      Sat Sep 5 09:40:42 2015 +0200
#
# rebase in progress; onto 7c5abe5
# You are currently editing a commit while rebasing branch 'rebase_demo' on '7c5abe5'.
#
# Changes to be committed:
#       new file:   rb1.txt
#       new file:   rb2.txt
#
```

```bash
# This is a combination of 2 commits.
# The first commit's message is:

Rebase demo commit 1 and 2

# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
#
# Date:      Sat Sep 5 09:40:42 2015 +0200
#
# rebase in progress; onto 7c5abe5
# You are currently editing a commit while rebasing branch 'rebase_demo' on '7c5abe5'.
#
# Changes to be committed:
#       new file:   rb1.txt
#       new file:   rb2.txt
```

Save and close this editor. Now, the editor for the reword command will open and
allow the editing of the third commit message. Change the message, save and close the editor.
The output of the rebase process should look something like this now:

```bash
$ git rebase -i HEAD~3
[detached HEAD 9287f38] Rebase demo commit 1 and 2
 Date: Sat Sep 5 09:40:42 2015 +0200
 2 files changed, 2 insertions(+)
 create mode 100644 rb1.txt
 create mode 100644 rb2.txt
[detached HEAD 155d509] Rebase demo commit 3
 Date: Sat Sep 5 09:41:59 2015 +0200
 1 file changed, 1 insertion(+)
 create mode 100644 rb3.txt
Successfully rebased and updated refs/heads/rebase_demo.
```
# Reference

* [Pro Git](http://git-scm.com/book/en/v2/) - http://git-scm.com/book/en/v2/

* [Git aliases](https://www.mediawiki.org/wiki/Git/aliases) - https://www.mediawiki.org/wiki/Git/aliases

* Git manual - man git [command]
