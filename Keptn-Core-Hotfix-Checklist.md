# Create a hotfix release for Keptn Core

1. Collect all PRs relevant for this hotfix

  * e.g., https://github.com/keptn/keptn/pull/3892

2. Create a release-branch based on an existing release using the [Create Release Branch Action](https://github.com/keptn/keptn/actions/workflows/create_release_branch.yml)

  * Use workflow from: master
  * Version (e.g., 0.8.0): 0.8.2-hotfix
  * Which branch to create the release from (e.g., master): release-0.8.2

3. Wait for the action to run. This should create a new branch called `release-0.8.2-hotfix1`, a PR from this branch back to master, and CI tasks should be running.

4. Checkout the release branch locally, and create backports for each of the above linked PRs by cherry-pick all commits (not the Pull Requests itself)

4.a: 
```
git checkout master
git pull
git checkout release-0.8.2-hotfix1
git pull
# for each backport, branch away from release-0.8.2-hotfix1
git checkout -b backport/1234/my-feature
git cherry-pick COMMITID
git push -u origin backport/1234/my-feature
```
Create a PR from backport/1234/my-feature to release-0.8.2-hotfix1

5. Get the backport reviewed and merged into the release-0.8.2-hotfix1 branch

6. Create release notes as a PR to the release-0.8.2-hotfix1 branch