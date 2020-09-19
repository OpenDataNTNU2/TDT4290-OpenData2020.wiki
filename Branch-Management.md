The primary branch of this project is "release". This branch should only have its code updated by merging with dev, and should always contain a stable build. The commit history should be simplified. The plan is to push our development code to release at the end of each sprint.

The secondary branch of this project is "dev". This branch should primarily have its code updated by merging with feature branches, but can be pushed to directly to fix smaller problems after merging. This branch should contain a full commit history.

Feature branches are branches for writing new code in. They should be named after their intended feature ("sorting", "forum", "customtags"). Feature branches should branch off of dev, and should merge back into dev, ideally just once.

(We may choose to use individual release branches to allow parallel release-preparation and new-feature preparation. In which case, a "release-x.x" branch is branched off dev, and eventually edited/prepared, before merging into release.)

### Merging dev into release:
We do not care to preserve commit history in release, so we use a squash merge.

    git checkout release
    git merge --squash dev
    git commit

This can also be done on GitHub, with a "Squash and Merge".  
Afterwards, at least two other people need to review and approve the code before completing the pull request. The commit message will contain all squashed commits and can be edited down if needed.

### Creating new feature branches:
GitHub makes it difficult to branch off of branches that are not the default (release). We may change the default to be dev, but for the moment, it is better to start new branches using the git bash:

    git checkout -b newbranchname dev

### Merging feature branch into dev:
We want to preserve commit history in dev, so we use a merge with the --no-ff flag.

    git checkout dev
    git merge --no-ff featurebranchname

On GitHub, this is the default pull request/merge commit.  
Afterwards, at least one other person should review and approve the code before completing the pull request.
Then, if the feature is completed, we delete the branch.

    git branch -d featurebranchname

(It is important to push the changes after this.)