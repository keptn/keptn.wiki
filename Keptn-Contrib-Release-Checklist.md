### Step 1 - Create release branch of keptn-contrib service version x.x.x

  - [ ] all (relevant) feature/bugfix/hotfix branches merged into **master** and inactive branches deleted
  - [ ] _on master branch:_ use latest go-utils (run: `go get github.com/keptn/go-utils@v0.y.z`)
  - [ ] _on master branch:_ version bump (if necessary; some services use git tags or release branch naming rules for that)
  - [ ] _on master branch:_ release notes are up-to-date
  - [ ] _on master branch:_ **releasenotes_develop.md** renamed to releasenotes_**Vx.x.x**.md; new **releasenotes_develop.md** created 
  - [ ] release-x.x.x branch created: `git checkout -b release-x.x.x`
  - [ ] _on release-x.x.x branch_: deploy/*.yaml updated, i.e., use **x.x.x** tags for service images
  - [ ] changes pushed to release branch: `git push` > Travis built image > see [DockerHub](https://cloud.docker.com/u/keptn/repository/list)
  - [ ] If applicable: keptn upgrader job needs to be updated to consider the latest version of the service, e.g., **x.x.x** 

### Step 2 - Testing

  - [ ] Ensure that the release of the service works with the relevant Keptn Versions (as in: install it in an existing cluster)
  - [ ] Ensure unit/integration tests for this release are executed

### Step 3 - Official release of keptn-contrib service version x.x.x

  - [ ] check if all PRs for **release-x.x.x** branch are merged
  - [ ] _on release-x.x.x branch:_ deploy/*.yaml updated, i.e., reference to **tag** `x.x.x`
  - [ ] `git commit` and `git push`
  - [ ] Travis built image > see [DockerHub](https://cloud.docker.com/u/keptn/repository/list)
  - [ ] service on GitHub released based on release notes
  - [ ] release branch tagged - no more changes allowed on release branch allowed!!!
  - [ ] PR from release-x.x.x to master (e.g., for bugfixes/last minute changes)
  - [ ] _on master branch_: deploy/*.yaml updated, i.e., use **latest** tag for service images
