## Purpose

The purpose of this scenario is to simulate a pull request to master branch on GitHub, and subsequent local merge (including sign-off), and finally a push to upstream (outside GitHub).
The outcome should contain a merge commit in upstream that looks like this:
```
Merge pull request #{pr number} from @{user name of pr author}

{pr title}

* pr/{pr number}:
  {list of commit messages}

Signed-off-by: {name and email of ACS committer that merges the pr}
```

## Description

In this scenario there are 3 remotes:
* upstream (Apache git repository)
* origin (Apache on GitHub repository)
* fork (a fork of origin on GitHub)

Initially, master on upstream (and origin, btw) has 3 commits, and looks like this:

[[/images/scenario/pull-request/to-master/upstream-master-initial.png]]

([Initial upstream/master](https://github.com/schubergphilis/cloudstack-git-tree-manipulation/commits/scenario/pull-request/to-master-remotes/upstream-branches/master))

Someone forks origin, makes changes in their fork and opens a pull request from their fork to master on origin (in GitHub).
The pull request is reviewed accordingly, and if accepted it needs to be merged to upstream (origin will be automatically updated because it mirrors upstream).

Before the pull request is merged, the remotes and respective branches look like this:

[[/images/scenario/pull-request/to-master/fork-pr1.png]]

([Pull Request](https://github.com/schubergphilis/cloudstack-git-tree-manipulation/pull/1))
([Pull request branch](https://github.com/schubergphilis/cloudstack-git-tree-manipulation/commits/scenario/pull-request/to-master-remotes/fork-branches/pr1))

Then a ACS committer does the merge of the pull request branch into his local master branch (local master is a local copy of upstream/master).

After the merge is completed and pushed to upstream, the remotes and respective branches look like this:

[[/images/scenario/pull-request/to-master/upstream-master-final.png]]

([Final upstream/master](https://github.com/schubergphilis/cloudstack-git-tree-manipulation/commits/scenario/pull-request/to-master-remotes/upstream-branches/master-after-merge))

The final result of this scenario are both master branches in upstream and origin containing the exact same commits from the pr branch in the fork remote. By exact we mean the commits have the same hashes. In addition there should also be an extra merge commit that complies with the above described format.

The actual merge commit in this example looks like this:
```
Commit: 45387c4cafd5e4658525131acdb18fa9e3074e6d [45387c4]
Parents: b2f7c2719a, 209fdb2617
Author: miguelaferreira <miguelferreira@me.com>
Date: 30 Jul 2015 11:42:52 CEST

Merge pull request #1 from @miguelaferreira

Scenario pull request to master from fork branch pr1

* pr/1:
Commit 5
Commit 4

Signed-off-by: miguelaferreira <miguelferreira@me.com>
```