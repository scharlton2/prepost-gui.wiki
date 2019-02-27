***
### Sync with remote (iric)
***
    $ git checkout master
    $ git fetch --all
    $ git status
    $ git merge iric/master
    $ git status
    $ git push

***
### Verify history
***
    $ git log
    commit 65b2345126034e7eb462757536989e72970db877 (HEAD -> master, origin/master, iric/master)
    Merge: c5f68677 4046ad89
    Author: Keisuke Inoue <kskinoue@gmail.com>
    Date:   Thu Feb 21 21:48:48 2019 +0900
    
        Merge remote-tracking branch 'inoue/issue-433'
    
    commit c5f6867747801315f60f6846153bbe30231c2e67
    Merge: bbb4b6e3 1ace6025
    Author: Keisuke Inoue <kskinoue@gmail.com>
    Date:   Thu Feb 21 21:42:51 2019 +0900
    
        Merge remote-tracking branch 'inoue/issue-431'
    
    commit bbb4b6e3219e1268ee546db58d025a318045370d (issue-74)
    Merge: d7fd645b bdcfc896
    Author: Scott Charlton <charlton@usgs.gov>
    Date:   Wed Feb 20 21:33:54 2019 -0700
    
        Merge pull request #485 from kskinoue0612/issue-484
    
        Closes i-RIC/prepost-gui#484
    
    commit 1ace6025204d6c7656993266f55b75c4c78048a7 (keisuke/issue-431)
    Author: Keisuke Inoue <kskinoue@gmail.com>
    Date:   Sat Feb 16 22:24:01 2019 +0900
    
        Dialog message on information dialog is updated, so that user can find how to enter dialog edit mode.
    
    commit bdcfc89621f033574d7c67259339ed846af66c91 (keisuke/issue-484)
    Author: Keisuke Inoue <kskinoue@gmail.com>
    Date:   Sat Feb 16 21:12:37 2019 +0900
    
        Bug fixed that calculated results are removed when the solver runs again.
    
    commit 00713e24924ce28947070d61a28802ab4787bf11
    Author: Keisuke Inoue <kskinoue@gmail.com>
    Date:   Wed Feb 6 11:27:33 2019 +0900
    
        Translation dictionary updated.
    
    commit 5b1f0f7fd2d515c2553ec4b8ad4d0648d6c66edf
    Author: Keisuke Inoue <kskinoue@gmail.com>
    Date:   Wed Jan 23 11:12:55 2019 +0900
    
        Calculated result function implemented.
*** 
### Checkout temporary branch (_issue-74) and copy to permanent branch (issue-74)
***
    $ git checkout _issue-74
    $ git checkout -b issue-74
***
### Start the rebase
***    
    $ git rebase -i master
***
### In the default editor change the following:
***
    pick 2cde4ca6 PreProcessorDataModelInterface now has function to get the default geoDataTopDataItem.
    pick 99a24344 function to get reference information group from post-processor window added.
    pick dcfd14fe Graph2dHybridWindowResultSetting now can get the list of polylines.
    pick 5598f41f Initial commit for issue-74; still needs cleanup ... connected to graph windows
    pick 27fa6093 Cleanup and added polyline deletion handling
    
    # Rebase 65b23451..27fa6093 onto 65b23451 (5 commands)
    #
    # Commands:
    # p, pick = use commit
    # r, reword = use commit, but edit the commit message
    # e, edit = use commit, but stop for amending
    # s, squash = use commit, but meld into previous commit
    # f, fixup = like "squash", but discard this commit's log message
    # x, exec = run command (the rest of the line) using shell
    # d, drop = remove commit
    #
    # These lines can be re-ordered; they are executed from top to bottom.
    #
    # If you remove a line here THAT COMMIT WILL BE LOST.
    #
    # However, if you remove everything, the rebase will be aborted.
    #
    # Note that empty commits are commented out
***
### To (merge 5598f41f and 27fa6093 and change the commit message to 'Implements issue-74')
***
    pick 2cde4ca6 PreProcessorDataModelInterface now has function to get the default geoDataTopDataItem.
    pick 99a24344 function to get reference information group from post-processor window added.
    pick dcfd14fe Graph2dHybridWindowResultSetting now can get the list of polylines.
    reword 5598f41f Initial commit for issue-74; still needs cleanup ... connected to graph windows
    fixup 27fa6093 Cleanup and added polyline deletion handling
    
    # Rebase 65b23451..27fa6093 onto 65b23451 (5 commands)
    #
    # Commands:
    # p, pick = use commit
    # r, reword = use commit, but edit the commit message
    # e, edit = use commit, but stop for amending
    # s, squash = use commit, but meld into previous commit
    # f, fixup = like "squash", but discard this commit's log message
    # x, exec = run command (the rest of the line) using shell
    # d, drop = remove commit
    #
    # These lines can be re-ordered; they are executed from top to bottom.
    #
    # If you remove a line here THAT COMMIT WILL BE LOST.
    #
    # However, if you remove everything, the rebase will be aborted.
    #
    # Note that empty commits are commented out
***
### Save and close default editor
***
    $ git rebase -i master
    error: could not apply 2cde4ca6... PreProcessorDataModelInterface now has function to ... geoDataTopDataItem.
    
    Resolve all conflicts manually, mark them as resolved with
    "git add/rm <conflicted_files>", then run "git rebase --continue".
    You can instead skip this commit: run "git rebase --skip".
    To abort and get back to the state before "git rebase", run "git rebase --abort".
    
    Could not apply 2cde4ca6... PreProcessorDataModelInterface now has function to get the default geoDataTopDataItem.
    Auto-merging libs/pre/preprocessordatamodel.h
    Auto-merging libs/pre/preprocessordatamodel.cpp
    CONFLICT (content): Merge conflict in libs/pre/preprocessordatamodel.cpp
    Auto-merging libs/guicore/pre/base/preprocessordatamodelinterface.h
    
    charlton@iric-jenkins MINGW64 /c/prepost-gui (issue-74|REBASE-i 1/5)
***
### Fix conflicts
*** 
    $ code libs/pre/preprocessordatamodel.cpp
***
### Continue the rebase
*** 
    $ git add libs/pre/preprocessordatamodel.cpp
    $ git rebase --continue
*** 
### Update commit messages using default editor
*** 
    Change
        'Initial commit for issue-74; still needs cleanup ... connected to graph windows'
    To
        'Implements issue-74'
    And save to file
        File->Save
***
### Push permanent branch to origin
*** 
    $ git push origin issue-74
    Counting objects: 47, done.
    Delta compression using up to 8 threads.
    Compressing objects: 100% (47/47), done.
    Writing objects: 100% (47/47), 9.81 KiB | 386.00 KiB/s, done.
    Total 47 (delta 41), reused 0 (delta 0)
    remote: Resolving deltas: 100% (41/41), completed with 30 local objects.
    remote:
    remote: Create a pull request for 'issue-74' on GitHub by visiting:
    remote:      https://github.com/scharlton2/prepost-gui/pull/new/issue-74
    remote:
    To github.com:scharlton2/prepost-gui.git
     * [new branch]        issue-74 -> issue-74
    
