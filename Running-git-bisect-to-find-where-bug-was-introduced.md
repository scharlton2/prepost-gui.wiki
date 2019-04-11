I assumed that it was correctly running at the beginning of November 2018.  I used the history for the definition.xml file: https://github.com/i-RIC/online_update/commits/master/prod_src/packages/gui.prepost/data/definition.xml

to get the github-sha1 value (75a8fd8e98f72ced1cafa79149074983c822531a) from the Nov 8, 2018 commit:

https://github.com/i-RIC/online_update/commit/74a9daa2b71fd457dc09a80637f85c34aa9854db#diff-b6ba5f4ccf8df04c8fb1dc54b8293547

This is the commit I verified to be 'good' and started the bisection with.

I assumed that it was correctly running at the beginning of November 2018.  I used the history for the definition.xml file: https://github.com/i-RIC/online_update/commits/master/prod_src/packages/gui.prepost/data/definition.xml

to get the github-sha1 value (75a8fd8e98f72ced1cafa79149074983c822531a) from the Nov 8, 2018 commit:

https://github.com/i-RIC/online_update/commit/74a9daa2b71fd457dc09a80637f85c34aa9854db#diff-b6ba5f4ccf8df04c8fb1dc54b8293547

This is the commit I verified to be 'good' and started the bisection with.

```
charlton@iric-jenkins MINGW64 /c/prepost-gui (master)
$ git checkout 75a8fd8e98f72ced1cafa79149074983c822531a
Note: checking out '75a8fd8e98f72ced1cafa79149074983c822531a'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by performing another checkout.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -b with the checkout command again. Example:

  git checkout -b <new-branch-name>

HEAD is now at 75a8fd8e... Merge pull request #444 from kskinoue0612/compound_refactor
M       tools/data/dirExt.prop

charlton@iric-jenkins MINGW64 /c/prepost-gui ((75a8fd8e...))
$ git bisect start

charlton@iric-jenkins MINGW64 /c/prepost-gui ((75a8fd8e...)|BISECTING)
$ git bisect good

charlton@iric-jenkins MINGW64 /c/prepost-gui ((75a8fd8e...)|BISECTING)
$ git bisect bad master
Bisecting: 98 revisions left to test after this (roughly 7 steps)
[eb56bb5140c659aebb659624fdfb0dff7cb2e26d] Refactoring: GeoDataRiverSurvey::MouseShiftRiverPathCenterCommand is moved to separated files.

charlton@iric-jenkins MINGW64 /c/prepost-gui ((eb56bb51...)|BISECTING)
$ git bisect good
Bisecting: 54 revisions left to test after this (roughly 6 steps)
[4046ad890fbbf5ea4cd2956a1631649b81b245c5] Bug FIX: now zooming and rotating operation is finished successfully with mouse release event.

charlton@iric-jenkins MINGW64 /c/prepost-gui ((4046ad89...)|BISECTING)
$ git bisect good
Bisecting: 27 revisions left to test after this (roughly 5 steps)
[65b2345126034e7eb462757536989e72970db877] Merge remote-tracking branch 'inoue/issue-433'

charlton@iric-jenkins MINGW64 /c/prepost-gui ((65b23451...)|BISECTING)
$ git bisect bad
Bisecting: 13 revisions left to test after this (roughly 4 steps)
[051afc91d40d351296f08a397cbfb008cc428e27] Modification to avoid assertion error in debug mode.

charlton@iric-jenkins MINGW64 /c/prepost-gui ((051afc91...)|BISECTING)
$ git bisect good
Bisecting: 6 revisions left to test after this (roughly 3 steps)
[1ace6025204d6c7656993266f55b75c4c78048a7] Dialog message on information dialog is updated, so that user can find how to enter dialog edit mode.

charlton@iric-jenkins MINGW64 /c/prepost-gui ((1ace6025...)|BISECTING)
$ git bisect good
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[00713e24924ce28947070d61a28802ab4787bf11] Translation dictionary updated.

charlton@iric-jenkins MINGW64 /c/prepost-gui ((00713e24...)|BISECTING)
$ git bisect bad
Bisecting: 0 revisions left to test after this (roughly 1 step)
[5b1f0f7fd2d515c2553ec4b8ad4d0648d6c66edf] Calculated result function implemented.

charlton@iric-jenkins MINGW64 /c/prepost-gui ((5b1f0f7f...)|BISECTING)
$ git bisect bad
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[3b2d9c1ab5ae3b83103cc858f5295c4d41e9ef1f] Refactoring: PostZonePointSeriesDataContainer implementation is moved from header to source.

charlton@iric-jenkins MINGW64 /c/prepost-gui ((3b2d9c1a...)|BISECTING)
$ git bisect good
5b1f0f7fd2d515c2553ec4b8ad4d0648d6c66edf is the first bad commit
commit 5b1f0f7fd2d515c2553ec4b8ad4d0648d6c66edf
Author: Keisuke Inoue <kskinoue@gmail.com>
Date:   Wed Jan 23 11:12:55 2019 +0900

    Calculated result function implemented.

:040000 040000 8c0bead585f2089deb2e5ba8d64c0dc52f10a11b 287ddcae26f47598089196008e016a5b53751c08 M      libs
```
And to end the session:
```
charlton@iric-jenkins MINGW64 /c/prepost-gui ((3b2d9c1a...)|BISECTING)
$ git bisect reset
Previous HEAD position was 3b2d9c1a... Refactoring: PostZonePointSeriesDataContainer implementation is moved from header to source.
HEAD is now at 75a8fd8e... Merge pull request #444 from kskinoue0612/compound_refactor
M       tools/data/dirExt.prop

```