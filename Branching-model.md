In order to keep the development process as clear as possible and avoid tedious merging procedures, we adhere to a strict branching model throughout the development process.

# master branch

The branch `master` is the production ready branch. It contains only code that is also at some point released and intended to run in production. Each commit on this branch is thus tagged with a version number. It is also run regularly under continuous integration.

## Version numbering scheme

We apply the common version numbering scheme: `major.minor[.build]`

# development branch

The branch `development` is the branch where most of the changes are pushed to. It is also under continuous integration but does not adhere to the same stability principles as the master branch.

# feature branches

All other branches are considered feature branches (although they might not strictly only be used for feature development but for any sort of changes on the code). They can only be kept locally but may be pushed for collaboration.

## Creation of a feature branch

Create a feature branch with the following command:

    git checkout -b myfeature development

## Merging

Use the following command to merge changes back into the development branch:

    git checkout develop
    git merge --no-ff myfeature
    git branch -d myfeature
    git push origin develop

# Source

This is blatently copied and inspired from the following source:

http://nvie.com/posts/a-successful-git-branching-model/