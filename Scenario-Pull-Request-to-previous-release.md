## Purpose

The purpose of this scenario is to simulate a pull request to an old release (in this case previous-release) branch on GitHub, and subsequent local merge (including sign-off), followed by a push to upstream (outside GitHub), and finally forward-ported to all latest release branches (including master).
The outcome should contain a series of merge commits in upstream.
The first being the merge commit for the pull request (looking like the one in [here](https://github.com/schubergphilis/cloudstack-git-tree-manipulation/wiki/Scenario-Pull-Request-to-master)), followed by merge commits for bringing the fix forward.
These should look like this:
```
Merge fix release {source branch} to {current branch}

* {source branch}:
  {list of commit messages}
```

## Description

In this scenario there are 3 remotes:
* upstream (Apache git repository)
* origin (Apache on GitHub repository)
* fork (a fork of origin on GitHub)

Initially, both upstream and origin contain 3 branches:
* previous-release (with 3 commits)
* current-release (with 6 commits, 3 of which are in previous-release)
* master (with 8 commits, 6 of which are in the other branches)

[[/images/scenario/pull-request/to-previous-release/upstream-master-initial.png]]

([Initial upstream/master](https://github.com/schubergphilis/cloudstack-git-tree-manipulation/commits/scenario/pull-request/to-previous-release-remotes/upstream-branches/master))

Someone forks origin, makes changes to previous-release in their fork and opens a pull request from their fork to previous-release on origin (in GitHub).
The pull request is reviewed accordingly, and if accepted it needs to be merged to previous-release on upstream (origin will be automatically updated because it mirrors upstream).

Before the pull request is merged, the remotes and respective branches look like this:

[[/images/scenario/pull-request/to-previous-release/fork-pr3.png]]

([Pull Request](https://github.com/schubergphilis/cloudstack-git-tree-manipulation/pull/3))
([Pull request branch](https://github.com/schubergphilis/cloudstack-git-tree-manipulation/commits/scenario/pull-request/to-previous-release-remotes/fork-branches/pr3))

Then a ACS committer merges the pull request branch into his local previous-release branch (local previous-release is a local copy of upstream/previous-release).

After the merge is completed and pushed to previous-release on upstream, the remotes and respective branches look like this:

[[/images/scenario/pull-request/to-previous-release/upstream-previous-release-after-merge.png]]

([upstream/previous-release after merge](https://github.com/schubergphilis/cloudstack-git-tree-manipulation/commits/scenario/pull-request/to-previous-release-remotes/upstream-branches/previous-release-after-merge))

Once the pull request is merged and pushed upstream, it is necessary to forward-port it to subsequent releases (including master), in the right order.
To this end:
* branch previous-release on upstream needs to be merged into branch current-release on upstream;
[[/images/scenario/pull-request/to-previous-release/upstream-current-release-after-merge.png]]

([upstream/previous-release after merge](https://github.com/schubergphilis/cloudstack-git-tree-manipulation/commits/scenario/pull-request/to-previous-release-remotes/upstream-branches/current-release-after-merge))
* and subsequently current-release on upstream needs to be merged into master on upstream.
[[/images/scenario/pull-request/to-previous-release/upstream-master-final.png]]

([upstream/previous-release after merge](https://github.com/schubergphilis/cloudstack-git-tree-manipulation/commits/scenario/pull-request/to-previous-release-remotes/upstream-branches/master-after-merge))

The final result of this scenario are all branches in upstream and origin containing the exact same commits from the pr branch in the fork remote. By exact we mean the commits have the same hashes. In addition there should also be an extra merge commit per merge made.

The actual merge commit for the pr in this example looks like this:
```
Commit: 8fc2af2bcf7502789bb37de65a4ab51bd16180e9 [8fc2af2]
Parents: 67318804de, 953579f456
Author: Miguel Ferreira <miguelferreira@me.com>
Date: 30 Jul 2015 14:36:48 CEST

Merge pull request #3 from @miguelaferreira

Pull request to previous release fixing a bug

* pr/3:
Commit 9 - Bug Fix

Signed-off-by: miguelaferreira <miguelferreira@me.com>
```
The actual merge commits to bring the fix forward in this example look like this:
```
Commit: 622d71e6c8c5a3edc2c4f1ec047ee3c0db366ffb [622d71e]
Parents: 87bf7140fb, 8fc2af2bcf
Author: Miguel Ferreira <miguelferreira@me.com>
Date: 30 Jul 2015 15:28:12 CEST
Commit Date: 30 Jul 2015 15:28:47 CEST

Merge fix release upstream/previous-release to current-release

* upstream/previous-release:
Commit 9 - Bug Fix
```
```
Commit: afe459c217d618626216d6c9acbc205f447128d8 [afe459c]
Parents: 8491badd9c, 622d71e6c8
Author: Miguel Ferreira <miguelferreira@me.com>
Date: 30 Jul 2015 15:31:15 CEST
Commit Date: 30 Jul 2015 15:31:24 CEST

Merge fix release upstream/current-release to master

* upstream/current-release:
Commit 9 - Bug Fix
```