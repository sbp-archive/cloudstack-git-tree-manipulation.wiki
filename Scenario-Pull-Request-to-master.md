## Purpose

The purpose of this scenario is to simulate a pull request to master branch on GitHub, and subsequent local merge (including sign-off), and finally a push to upstream (outside GitHub).
The outcome should be a merge commit in upstream that looks like this:
```
Merge pull request #{pr number} from @{user name of pr author}

{pr title}

* pr/{pr number}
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

Someone forks origin, makes changes in their fork and opens a pull request from their fork to master on origin in GitHub.
The pull request is reviewed accordingly, and if accepted it needs to be merged to upstream (origin will be automatically updated because it mirrors upstream).

Before the pull request is merged, the remotes and respective branches look like this:

[[/images/scenario/pull-request/to-master/fork-pr1.png]]

Then a ACS committer does the merge of the pull request branch into his local master branch (local master is a local copy of upstream/master).

After the merge is completed and pushed to upstream, the remotes and respective branches look like this:

[[/images/scenario/pull-request/to-master/upstream-master-final.png]]

The final result of this scenario are both master branches in upstream and origin containing the exact same commits from the pr branch in the fork remote. By exact we mean the commits have the same hashes. In addition there should also be an extra merge commit that complies with the above described format.