See https://help.github.com/articles/syncing-a-fork/,
https://help.github.com/articles/configuring-a-remote-for-a-fork/,
https://help.github.com/articles/pushing-to-a-remote/

Open Git Bash and cd to local repository
     
    $ cd /c/prepost-gui

If necessary add upstream remote [iric] to sync with (original that was forked)
(verify using 'git remote -v')

    $ git remote add iric git@github.com:i-RIC/prepost-gui.git

Verify remotes.

    $ git remote -v
    iric    git@github.com:i-RIC/prepost-gui.git (fetch)
    iric    git@github.com:i-RIC/prepost-gui.git (push)
    keisuke git@github.com:kskinoue0612/prepost-gui.git (fetch)
    keisuke git@github.com:kskinoue0612/prepost-gui.git (push)
    leon    git@github.com:Leon-Zhang/prepost-gui.git (fetch)
    leon    git@github.com:Leon-Zhang/prepost-gui.git (push)
    origin  git@github.com:scharlton2/prepost-gui.git (fetch)
    origin  git@github.com:scharlton2/prepost-gui.git (push)

Fetch the branches and their respective commits from all remote repositories.
Commits to [master] will be stored in a local branch, [iric/master].

    $ git fetch --all

Verify that the correct local branch is selected [master], if not check it out

    $ git checkout master

Merge the changes from [iric/master] into your local [master] branch.
This brings your local branch [master] into sync with the upstream
repository [iric], without losing your local changes.

    $ git merge iric/master

Push the changes to your remote forked repository [origin]

    $ git push origin master
