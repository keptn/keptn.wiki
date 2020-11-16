This document describes the process currently required on how to create a new Keptn release. If you have any questions, ideas, improvements, etc... for this process, please raise it via a [GitHub Issue](https://github.com/keptn/keptn/issues/new/choose).

**AUTOMATION WANTED** - we want to automate this process as much as possible. If you want to help us, please get in touch with us via Slack!

Creating a new Keptn release consists of multiple steps.

1. The keptn spec needs to be released
2. Keptn examples need to be released
3. Keptn kubernetes-utils and go-utils need to be released
4. (relevant) keptn-contrib and keptn-sandbox services need to be updated accordingly
5. A hidden Keptn release is created (as in: not publicily announced)
6. Keptn release and keptn-contrib releases need to be tested together
7. Release it to public

**Important**: Most steps in this process require at least **WRITE** access to the respective GitHub repositories (some of them even **ADMIN** access).


## Preparations

* Finish all stories, issues, etc. defined for the release
* Call out a :snowflake: **FEATURE FREEZE** :snowflake:
* Define a release manager (responsible for driving/leading the release process)
* Ensure documentation has been prepared (e.g., keptn.sh/docs)
* Each sub-folder in our mono-repo and every service that we offer has a README.md explaining the core functionality of the service, developer guidance (e.g., how to start developing), and config options
* If not already defined, define the preferred version number (e.g., major release vs. minor release vs. patch release) for keptn/keptn and keptn/go-utils (e.g., keptn/go-utils:vx.x.x and keptn/keptn:x.x.x - we try to use the same major/minor version for keptn/keptn and keptn/go-utils)
* Define the preferred version number for the Keptn spec (e.g., keptn/spec:a.b.c)
* Set a release date
* Create a new issue called **Release x.y.z** in keptn/keptn using this template
* Define which keptn-contrib services should be part of this release (e.g., to ensure compatibility)
* Pipeline on master branch of keptn/go-utils needs to be green 
* Pipeline on master branch of keptn/keptn needs to be green (e.g., keptn/keptn:x.y.z)
* Bugs :bug: first policy is strict - if a bug is found, it needs to be fixed.
* If during testing a problem is found, it should be fixed with a Pull Request straight away. It is not required to create a new GitHub issue about it, but feel free to do so (especially if you can't fix it straight away, or if someone else should fix it). 
* Notify https://github.com/keptn/tutorials owners about the upcoming release
* Once a **release manager** is defined, assign the issue to them

---

# Keptn x.x.x

* **Link to milestone: [Milestone x.y.z](https://github.com/keptn/keptn/milestone/INSERTLINKTOMILESTONE)**
* **Release Date: <= October XX th, 2020**
* **Release Manager: Firstname Lastname (Insert GitHub Handle here)**

## Prerequisites

### Step 1 - Release of keptn/spec [OPTIONAL]

**Artifact:** GitHub Release `keptn/spec:x.y.z` (also referred as ``spec.keptn.sh/x.y.z``)

**Assignee**: Firstname Lastname (insert GitHub handle here)

**Repo**: https://github.com/keptn/spec

**Note**: Not every Keptn release requires a new Keptn spec.

- [ ] All release-related PRs/discussions are resolved and are merged into master (please check back with the Issue/PR owner)
- [ ] **Cleanup (Requires ADMIN role):** Inactive branches are deleted
- [ ] *Draft* a new release https://github.com/keptn/spec/releases with release notes (collect them from PR/discussion titles) on master branch
- [ ] Ask for feedback (e.g., on Slack)
- [ ] **ONLY FOR RELEASE MANAGER**: Release notes approved
- [ ] If you're happy with everything, pull the trigger and release the spec
- [ ] **ONLY FOR RELEASE MANAGER**: keptn/spec:x.y.z released on GitHub
- [ ] Notify Developers on Slack that a new release has been created (**AUTOMATION WANTED**)

---
### Step 2 - Release of keptn/examples

**Artifact:** GitHub Release `keptn/examples:x.x.x`

**Assignee**: Firstname Lastname (insert GitHub handle here)

**Repo**: https://github.com/keptn/examples

**Note**: Use the same version as for keptn/keptn (every Keptn release requires a new release of Keptn examples)

- [ ] All release-related feature/bugfix/hotfix branches are merged into master (please check back with the PR owner)
- [ ] **Cleanup (Requires ADMIN role):** Inactive branches are deleted
- [ ] Created `release-x.x.x` branch: `git checkout -b release-x.x.x`
- [ ] _on release-x.x.x branch:_ releasenotes_develop.md renamed to releasenotes_**Vx.x.x**.md (**AUTOMATION WANTED**)
- [ ] _on release-x.x.x branch:_ collect release-notes either based on GitHub Issues for this Release or via commit messages (**AUTOMATION WANTED**)
- [ ] _on release-x.x.x branch:_ Update README.md with links to *Maintained Examples and Keptn Use cases* (not for beta releases)
- [ ] _on release-x.x.x branch:_ `git commit`
- [ ] Create PR from release-x.x.x to master and request reviews (review on release notes is mandatory)
- [ ] **ONLY FOR RELEASE MANAGER**: Release notes approved
- [ ] Once the PR is approved and merged into master, *draft* a new release https://github.com/keptn/examples/releases with the release notes on the `release-x.x.x` branch (**AUTOMATION WANTED**)
- [ ] If you're happy with everything, pull the trigger and release the examples
- [ ] **ONLY FOR RELEASE MANAGER**: keptn/examples:x.x.x released on GitHub
- [ ] Notify Developers on Slack that a new release has been created (**AUTOMATION WANTED**)
- [ ] Created new and empty release notes (releasenotes_develop.md) file on master branch

--- 
### Step 3 - Release of Keptn kubernetes-utils

**Artifact:** GitHub Release of `keptn/kubernetes-utils:vx.x.x` 

**Assignee**: Firstname Lastname (insert GitHub handle here)

**Repo**: https://github.com/keptn/kubernetes-utils

**Note:** The `v` in the version, which can be used in GoLang using `go get github.com/keptn/kubernetes-utils@vx.x.x`

- [ ] All release-related feature/bugfix/hotfix branches are merged into master (please check back with the PR owner)
- [ ] **Cleanup (Requires ADMIN role):** Inactive branches are deleted
- [ ] Created `release-x.x.x` branch: `git checkout -b release-x.x.x`
- [ ] _on release-x.x.x branch:_ version bump (**Is this needed?**)
- [ ] _on release-x.x.x branch:_ releasenotes_develop.md renamed to releasenotes_**Vx.x.x**.md
- [ ] _on release-x.x.x branch:_ collect release-notes either based on GitHub Issues for this Release or via commit messages (**AUTOMATION WANTED**)
- [ ] _on release-x.x.x branch:_ `git commit`
- [ ] Create PR from release-x.x.x to master and request reviews (review on release notes is mandatory)
- [ ] **ONLY FOR RELEASE MANAGER**: Release notes approved
- [ ] Once the PR is approved and merged into master, *draft* a new release https://github.com/keptn/kubernetes-utils/releases with the release notes on the `release-x.x.x` branch - please note the prefix `v` in the version name (**AUTOMATION WANTED**)
- [ ] If you're happy with everything, pull the trigger and release the examples
- [ ] **ONLY FOR RELEASE MANAGER**: keptn/kubernetes-utils:vx.x.x released on GitHub
- [ ] Notify Developers on Slack that a new release has been created (**AUTOMATION WANTED**)
- [ ] Created new and empty release notes (releasenotes_develop.md) file on master branch

--- 
### Step 4 - Release of Keptn go-utils

**Artifact:** GitHub Release of `keptn/go-utils:vx.x.x` 

**Assignee**: Firstname Lastname (insert GitHub handle here)

**Repo**: https://github.com/keptn/go-utils

**Note:** The `v` in the version, which can be used in GoLang using `go get github.com/keptn/go-utils@vx.x.x`

- [ ] All release-related feature/bugfix/hotfix branches are merged into master (please check back with the PR owner)
- [ ] **Cleanup (Requires ADMIN role):** Inactive branches are deleted
- [ ] Created `release-x.x.x` branch: `git checkout -b release-x.x.x`
- [ ] _on release-x.x.x branch:_ version bump (**Is this needed?**)
- [ ] _on release-x.x.x branch:_ releasenotes_develop.md renamed to releasenotes_**Vx.x.x**.md
- [ ] _on release-x.x.x branch:_ collect release-notes either based on GitHub Issues for this Release or via commit messages (**AUTOMATION WANTED**)
- [ ] _on release-x.x.x branch:_ `git commit`
- [ ] Create PR from release-x.x.x to master and request reviews (review on release notes is mandatory)
- [ ] **ONLY FOR RELEASE MANAGER**: Release notes approved
- [ ] Once the PR is approved and merged into master, *draft* a new release https://github.com/keptn/go-utils/releases with the release notes on the `release-x.x.x` branch - please note the prefix `v` in the version name (**AUTOMATION WANTED**)
- [ ] If you're happy with everything, pull the trigger and release the examples
- [ ] **ONLY FOR RELEASE MANAGER**: keptn/go-utils:vx.x.x released on GitHub
- [ ] Notify Developers on Slack that a new release has been created (**AUTOMATION WANTED**)
- [ ] Created new and empty release notes (releasenotes_develop.md) file on master branch


## Release of Keptn

:warning: **WARNING/STOP/DANGERZONE**: Do not start with this section unless **all the above steps** have been completed successfully.

---
### Step 5 - Release of keptn-contrib services

**Please update version tags of below services accordingly; use semantic versioning**

**foreach:**
- [ ] dynatrace-service > **dynatrace-service:x.x.x**
- [ ] dynatrace-sli-service > **dynatrace-sli-service:x.x.x**
- [ ] prometheus-service > **prometheus-service:x.x.x**
- [ ] prometheus-sli-service > **prometheus-sli-service:x.x.x**
- [ ] argo-service > **argo-service:x.x.x**
- [ ] servicenow-service > **servicenow-service:x.x.x**
- [ ] notification-service > **notification-service:x.x.x**
- [ ] unleash-service > **unleash-service:x.x.x**

follow https://github.com/keptn/keptn/wiki/Keptn-Contrib-Release-Checklist Step 1

---
### Step 6 - Release of Keptn
- [ ] `keptn upgrade` - verify if any changes/migrations/... in the CLI command are needed for this release
- [ ] `keptn upgrade` - Create a PR at https://github.com/keptn/get.keptn.sh and modify [version.json](https://github.com/keptn/get.keptn.sh/blob/master/src/version.json) accordingly
- [ ] Upgrade docs available in https://keptn.sh/docs/
- [ ] Git submodule for *specification* directory in keptn release branch are updated (e.g., `cd specification && git fetch && git checkout a.b.c && cd .. && git add specification && git commit -m "updated spec to a.b.c" && git push`) 
   - **Note**: In case the `specification` directory in the keptn/keptn repo is empty, execute the following command **before**: `git submodule update --init`.
- [ ] All feature/bugfix/hotfix branches are merged into master
- [ ] **Cleanup (Requires ADMIN role):** Inactive branches are deleted
- [ ] Latest go-utils version is used (run: `go get github.com/keptn/go-utils@vx.x.x`) in all sub-folders that use it (see [this code snippet](https://github.com/keptn/go-utils/blob/247b98ef868c6234cf5cb5f852551c4746d472ea/.travis.yml#L56-L69) to use an example)
- [ ] Latest kubernetes-utils version is used (run: `go get github.com/keptn/kubernetes-utils@vx.x.x`) in all sub-folders that use it: `api`, `cli`, `configuration-service`, `gatekeeper-service`, `helm-service`.
- [ ] Keptn release notes are up-to-date and spec version is referenced in release notes 
- [ ] releasenotes_develop.md renamed to releasenotes_**Vx.x.x**.md
- [ ] Created `release-x.x.x` branch: `git checkout -b release-x.x.x`
- [ ] _on release-x.x.x branch:_ Set release version in: `installer/manifests/keptn/Chart.yaml` 
- [ ] _on release-x.x.x branch:_ Set release version in: `installer/manifests/keptn/charts/continuous-delivery/Chart.yaml` 
- [ ] _on release-x.x.x branch:_ Set release version in: `installer/manifests/keptn/charts/continuous-delivery/charts/openshift/Chart.yaml` 
- [ ] _on release-x.x.x branch:_ Set release version in: `installer/manifests/keptn/charts/control-plane/Chart.yaml` 
- [ ] _on release-x.x.x branch:_ Set release version in: `installer/manifests/keptn/charts/control-plane/charts/mongodb/Chart.yaml` 
- [ ] Changes pushed to release branch: `git push` > Travis built image > see [DockerHub](https://cloud.docker.com/u/keptn/repository/list) & see [GCP Cloud Storage](https://console.cloud.google.com/storage/browser/keptn-cli?project=sai-research)
- [ ] Ask stakeholders to review the release notes (*Note:* Do not use a GitHub DRAFT Release, it does not allow editing from multiple parties at the same time and we will lose changes**)

Check on DockerHub (**AUTOMATION WANTED**): 
- [ ] api:x.x.x
- [ ] bridge2:x.x.x
- [ ] configuration-service:x.x.x
- [ ] distributor:x.x.x
- [ ] eventbroker-go:x.x.x
- [ ] gatekeeper-service:x.x.x
- [ ] helm-service:x.x.x
- [ ] jmeter-service:x.x.x
- [ ] lighthouse-service:x.x.x
- [ ] mongodb-datastore:x.x.x
- [ ] openshift-route-service:x.x.x
- [ ] shipyard-service:x.x.x
- [ ] remediation-service:x.x.x

Check on GCP Cloud Storage: 
- [ ] keptn-cli x.x.x
- [ ] keptn-installer x.x.x

Notify certain users and stakeholders about the release, such that they can test it and ensure compatibility with their services/docs. Make sure to provide instructions on how to download the CLI and install Keptn. **Make sure to let them know that this might not the final release, rather that it is a release candidate.**

- [ ] Notify developers, keptn/tutorials CODEOWNERS, keptn-contrib and keptn-sandbox repo owners via Keptn Slack (e.g., keptn-integrations channel) about the upcoming release and provide a preview to the release notes


---
### Step 7 - Preparation phase

- [ ] keptn-sockshop/carts released 
- [ ] keptn.sh/docs/integrations/ is up-to-date
- [ ] keptn CLI command docu generated and updated on keptn.sh/docs/x.x.x/reference/cli/commands/
- [ ] keptn.sh/docs/ is up-to-date
- [ ] tutorials.keptn.sh: update of tutorials in this branch: xyz

---
### Step 8 - Test phase

Upgrader:
- [ ] Upgrade command tested for full installation (GKE or K3s)
- [ ] Upgrade command tested for quality-gates/control-plane installation (GKE or K3s)
- [ ] Upgrade command tested for full installation (OpenShift 3.11 or MiniShift)
- [ ] Upgrade command tested for quality-gates/control-plane installation (OpenShift 3.11 or MiniShift)

Tests:
- Download of **keptn CLI x.x.x** > [ToDo: LINK to CLI]()
- Install keptn cli and execute: `keptn version`
- For keptn-contrib services: follow https://github.com/keptn/keptn/wiki/Keptn-Contrib-Release-Checklist Step 2
- Pre-view of **keptn.sh/docs** > [ToDo: LINK]()
- [ ] GCP - GKE - **Keptn core team**
  - [ ] installation: `keptn install`
    - [ ] quality gates UC completed according to keptn.sh/docs with Dynatrace
    - [ ] quality gates UC completed according to keptn.sh/docs with Prometheus
  - [ ] Installation: `keptn install --use-case=continuous-delivery`
    - [ ] All tutorials completed with Dynatrace
        - [ ] Onboarding a Service
        - [ ] Deployments with Quality Gates
        - [ ] Up-scale with Dynatrace
        - [ ] Self-healing with Feature Flags
    - [ ] All tutorials completed with Prometheus 
        - [ ] Onboarding a Service
        - [ ] Deployments with Quality Gates
        - [ ] Up-scale with Prometheus
  - [ ] Bridge verified
  - [ ] Delete a project used in the use cases: `keptn delete project`
  - [ ] Uninstall Keptn from cluster: `keptn uninstall`
  - [ ] Update https://keptn.sh/docs/x.x.x/operate/install/ based on used K8s version
- [ ] Azure - AKS
  - [ ] Update https://keptn.sh/docs/x.x.x/operate/install/ based on used K8s version
- [ ] AWS - EKS
  - [ ] All tutorials completed with Dynatrace
      - [ ] Onboarding a Service
      - [ ] Deployments with Quality Gates
      - [ ] Up-scale with Dynatrace
      - [ ] Self-healing with Feature Flags
  - [ ] Update https://keptn.sh/docs/x.x.x/operate/install/ based on used K8s version
- [ ] (AG) OpenShift 3.11 - MiniShift
  - [ ] Update https://keptn.sh/docs/x.x.x/operate/install/ based on used OpenShift version
- [ ] OpenShift 4.x
  - [ ] All tutorials completed with Dynatrace
      - [ ] Onboarding a Service
      - [ ] Deployments with Quality Gates
      - [ ] Self-healing with Feature Flags
  - [ ] Update https://keptn.sh/docs/x.x.x/operate/install/ based on used OpenShift version
  - [ ] Update support matrix on keptn.sh/docs and release notes (key announcement + special thanks to Marc)
- [ ] Kubernetes (e.g., Rancher)
  - [ ] Update https://keptn.sh/docs/x.x.x/operate/install/ based on used K8s version

---
### Step 9 - Official release of keptn-contrib services

**foreach:**
- [ ] dynatrace-service > **dynatrace-service:x.x.x**
- [ ] dynatrace-sli-service > **dynatrace-sli-service:x.x.x**
- [ ] prometheus-service > **prometheus-service:x.x.x**
- [ ] prometheus-sli-service > **prometheus-sli-service:x.x.x**
- [ ] argo-service > **argo-service:x.x.x**
- [ ] servicenow-service > **servicenow-service::x.x.x**
- [ ] notification-service > **notification-service:x.x.x**
- [ ] unleash-service > **unleash-service:x.x.x**

follow https://github.com/keptn/keptn/wiki/Keptn-Contrib-Release-Checklist Step 3

---
### Step 10 - Official release of Keptn

**Note**: Some steps are only for GA releases, not for alpha, beta, etc.
- [ ] PR from release-x.x.x to master (**only if needed**)
- [ ] `keptn upgrade` - merge the PR at https://github.com/keptn/get.keptn.sh [version.json](https://github.com/keptn/get.keptn.sh/blob/master/src/version.json)
- [ ] Travis built image > see [DockerHub](https://cloud.docker.com/u/keptn/repository/list)

Check on DockerHub (**AUTOMATION WANTED**): 
- [ ] api:x.x.x
- [ ] bridge2:x.x.x
- [ ] configuration-service:x.x.x
- [ ] distributor:x.x.x
- [ ] eventbroker-go:x.x.x
- [ ] gatekeeper-service:x.x.x
- [ ] helm-service:x.x.x
- [ ] jmeter-service:x.x.x
- [ ] lighthouse-service:x.x.x
- [ ] mongodb-datastore:x.x.x
- [ ] openshift-route-service:x.x.x
- [ ] remediation-service:x.x.x
- [ ] shipyard-service:x.x.x

Check on GCP Cloud Storage: 
- [ ] keptn-cli x.x.x
- [ ] keptn-installer x.x.x

Release Keptn
- [ ] Keptn on GitHub released based on release notes (**AUTOMATION WANTED**)
- [ ] Make sure CLI binaries are added as assets to the release (**AUTOMATION WANTED**)
- [ ] **release-x.x.x** branch tagged with **x.x.x** (**AUTOMATION WANTED**)
- [ ] Merge PR from **release-x.x.x** to **master** (**merge only if needed**)
- [ ] Created new and empty release notes (releasenotes_develop.md) file on master branch

---
### Final steps
- [ ] Update **Quick Start** on keptn.sh with newest release (**only for GA, not for alpha/beta releases**)
- [ ] Update [get.keptn.sh repo](https://github.com/keptn/get.keptn.sh) (which auto-uploads to get.keptn.sh S3 bucket with) newest release (**only for GA, not for alpha/beta releases**)
- [ ] Add release notes to: https://keptn.sh/docs/news/release_announcements/ (**AUTOMATION WANTED**)
- [ ] Release of keptn.sh
- [ ] Send out Slack/Twitter notification
- [ ] Send out Release-Email
- [ ] Make sure any (relevant) changes to the release checklist are also saved in the [wiki](https://github.com/keptn/keptn/wiki/Release-Checklist)