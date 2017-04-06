## Release Checklist

1. check a release branch out of develop: `release-1.x.x`
2. Update changelog with release info
    * bugs, features, usage info
3. Remove `console.log` statements
4. Merge release branch into `master`
5. run publishing sequence from master: `apm publish major/minor/patch`
6. Merge changes from master into develop
7. go to the [GitHub Releases page](https://github.com/robbawebba/night-light/releases/) and edit the release info to include updates from the changelog

