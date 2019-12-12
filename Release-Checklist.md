# Keptn x.x.x

**Release Date: <= $ENTER_RELEASE_DATE**

---
### Step 1 - Release of keptn/examples

**Result:** examples> **examples:x.x.x**

- [ ] all feature/bugfix/hotfix branches merged into master
- [ ] inactive branches deleted
- [ ] Update README.md with links to Maintained Examples and Keptn Usecases (not for beta releases)
- [ ] examples on [GitHub released](https://github.com/keptn/examples/releases) based on release notes
- [ ] master branch tagged (happens automatically with GitHub release)

---
### Step 2 - Release of keptn/spec

**Result:** spec > **spec:a.b.c**

**Note**: [Spec repo](https://github.com/keptn/spec) has ongoing discussions within PRs (and branches).

- [ ] make sure all relevant PRs/discussions are resolved and merged
- [ ] GitHub Release/Tag on master branch
- [ ] update git submodule for [specification](https://github.com/keptn/keptn/tree/develop/specification) directory in keptn release branch (e.g., `cd specification && git fetch && git checkout a.b.c && cd .. && git add specification && git commit -m "updated spec to a.b.c" && git push`) 
- [ ] note spec version in Keptn Release

--- 
### Step 3 - Release of Keptn go-utils

**Result:** go-utils > **go-utils:vx.x.x**

- [ ] all feature/bugfix/hotfix branches merged into develop
- [ ] inactive branches deleted
- [ ] _on develop branch:_ release notes are up-to-date
- [ ] _on develop branch:_ version bump
- [ ] _on develop branch:_ releasenotes_develop.md renamed to releasenotes_**Vx.x.x**.md
- [ ] _on develop branch:_ `git commit`
- [ ] release-x.x.x branch created: `git checkout -b release-x.x.x`
- [ ] PR from release-x.x.x to master
- [ ] go-utils on GitHub released based on release notes (please mind the prefix **v** for the version name)
- [ ] master branch tagged
- [ ] PR from master to develop
- [ ] new (empty) release notes (releasenotes_develop.md) file on develop branch

---
### Step 4 - Release of keptn-contrib services

**foreach:**
- [ ] dynatrace-service > **dynatrace-service:0.5.0.latest**
- [ ] dynatrace-sli-service > **dynatrace-sli-service:0.2.0.latest**
- [ ] prometheus-service > **prometheus-service:0.3.0.latest**
- [ ] prometheus-sli-service > **prometheus-sli-service:0.1.0.latest**
- [ ] servicenow-service > **servicenow-service:0.1.x.latest**
- [ ] notification-service > **notification-service:0.3.x.latest**

  **begin**

    - [ ] all feature/bugfix/hotfix branches merged into develop
    - [ ] inactive branches deleted
    - [ ] _on develop branch:_ use latest go-utils (run: `go get github.com/keptn/go-utils@x.y.z`)
    - [ ] _on develop branch:_ release notes are up-to-date
    - [ ] _on develop branch:_ version bump (if necessary; some services use git tags for that)
    - [ ] _on develop branch:_ releasenotes_develop.md renamed to releasenotes_**Vx.x.x**.md
    - [ ] _on develop branch:_ `git commit`
    - [ ] release-x.x.x branch created: `git checkout -b release-x.x.x`
    - [ ] _on release-x.x.x branch_: deploy/*.yaml updated, i.e., use **x.x.x.latest** tags for service images
    - [ ] changes pushed to release branch: `git push` > Travis built image > see [DockerHub](https://cloud.docker.com/u/keptn/repository/list)

  **end**

---
### Step 5 - Release of Keptn
- [ ] upgrade script from keptn 0.4.0, 0.5.0 to keptn 0.6.0 available (**to be decided**)
- [ ] each service has a README.md explaining the service's core functionality
- [ ] update version compatibilities in README.md of keptn/keptn
- [ ] all feature/bugfix/hotfix branches merged into develop
- [ ] inactive branches deleted
- [ ] installer/manifests/keptn/uniform-services.yaml updated, i.e., use **x.x.x** tags
- [ ] installer/manifests/keptn/uniform-services-openshift.yaml updated, i.e., use **x.x.x** tags 
- [ ] installer/manifests/keptn/uniform-distributors.yaml updated, i.e., use **x.x.x** tags 
- [ ] installer/manifests/keptn/uniform-distributors-openshift.yaml updated, i.e., use **x.x.x** tags
- [ ] installer/manifests/keptn/core.yaml updated, i.e., use **x.x.x** tags for service images
- [ ] installer/manifests/keptn/continuous-deployment.yaml updated, i.e., use **x.x.x** tags
- [ ] installer/manifests/keptn/continuous-operations.yaml updated, i.e., use **x.x.x** tags
- [ ] installer/manifests/keptn/quality-gates.yaml updated, i.e., use **x.x.x** tags
- [ ] installer/manifests/logging/mongodb-datastore/k8s/mongodb-datastore.yaml updated, i.e., use **x.x.x** tags
- [ ] installer/manifests/logging/mongodb-datastore/openshift/mongodb-datastore.yaml updated, i.e., use **x.x.x** tags
- [ ] installer/manifests/logging/mongodb-datastore/mongodb-datastore-distributor.yaml updated, i.e., use **x.x.x** tags
- [ ] installer/manifests/installer/installer.yaml updated, i.e., reference to **installer:x.x.x**
- [ ] use latest go-utils (run: `go get github.com/keptn/go-utils@x.y.z`)
- [ ] release notes are up-to-date
- [ ] version bump to **x.x.x**
- [ ] releasenotes_develop.md renamed to releasenotes_**Vx.x.x**.md
- [ ] _on develop branch:_ `git commit`
- [ ] release-x.x.x branch created: `git checkout -b release-x.x.x`
- [ ] changes pushed to release branch: `git push` > Travis built image > see [DockerHub](https://cloud.docker.com/u/keptn/repository/list) & see [GCP Cloud Storage](https://console.cloud.google.com/storage/browser/keptn-cli?project=sai-research)

Check on DockerHub: 
- [ ] api:x.x.x
- [ ] bridge:x.x.x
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
- [ ] wait-service:x.x.x
- [ ] remediation-service:x.x.x
- [ ] installer:x.x.x

Check on GCP Cloud Storage: 
- [ ] keptn cli x.x.x

---
### Step 6 - Preparation phase
- [ ] keptn.sh/docs is up-to-date
- [ ] keptn-sockshop/carts released 

---
### Step 7- Test phase
- [ ] upgrade script tested
- [ ] download of **keptn CLI x.x.x** > [ToDo: LINK to CLI](https://console.cloud.google.com/storage/browser/keptn-cli/x.x.x-20191204.1329)
- [ ] install keptn cli and execute: `keptn version`
- [ ] pre-view of **keptn.sh/docs** > [ToDo: LINK](https://deploy-preview-364--keptn.netlify.com/docs/0.6.0/)
- [ ] GCP - GKE - **Keptn core team**
  - [ ] installation: `keptn install -p=gke --keptn-version=release-x.x.x --use-case=quality-gates`
    - [ ] quality gates UC completed according to keptn.sh/docs with Dynatrace
    - [ ] quality gates UC completed according to keptn.sh/docs with Prometheus
  - [ ] installation: `keptn install -p=gke --keptn-version=release-x.x.x`
    - [ ] all tutorials completed according to keptn.sh/docs without monitoring
    - [ ] all tutorials completed according to keptn.sh/docs with Dynatrace
    - [ ] all tutorials completed according to keptn.sh/docs with Prometheus
  - [ ] bridge entries verified
  - [ ] delete a project used in the use cases: `keptn delete project`
  - [ ] uninstall Keptn from cluster: `keptn uninstall`
- [ ] Azure - AKS
- [ ] AWS - EKS
- [ ] Pivotal - PKS
- [ ] OpenShift 3.11
- [ ] Kubernetes (e.g., Rancher)

---
### Step 8 - Official release of keptn-contrib services
**foreach:**
- [ ] dynatrace-service > **dynatrace-service:0.5.0**
- [ ] dynatrace-sli-service > **dynatrace-sli-service:0.2.0**
- [ ] prometheus-service > **prometheus-service:0.3.0**
- [ ] prometheus-sli-service > **prometheus-sli-service:0.1.0**
- [ ] servicenow-service > **servicenow-service:0.1.x**
- [ ] notification-service > **notification-service:0.3.x**

  **begin**

    - [ ] check if all PRs are merged
    - [ ] _on release-x.x.x branch:_ deploy/*.yaml updated, i.e., reference to **tag**
    - [ ] PR from release-x.x.x to master
    - [ ] Travis built image > see [DockerHub](https://cloud.docker.com/u/keptn/repository/list)
    - [ ] service on GitHub released based on release notes
    - [ ] master branch tagged
    - [ ] PR from master to develop
    - [ ] new (empty) release notes (releasenotes_develop.md) file on develop branch

  **end**

---
### Step 9 - Official release of Keptn

**WARNING: Watch out, some steps are only for GA releases, not for alpha, beta, etc...**

- [ ] _on release-x.x.x branch:_ installer/manifests/keptn/uniform-services.yaml updated, i.e., reference to **tag**
- [ ] _on release-x.x.x branch:_ installer/manifests/keptn/uniform-services-openshift.yaml updated, i.e., reference to **tag**
- [ ] _on release-x.x.x branch:_ installer/manifests/keptn/uniform-distributors.yaml updated, i.e., reference to **tag**
- [ ] _on release-x.x.x branch:_ installer/manifests/keptn/uniform-distributors-openshift.yaml updated, i.e., ref to **tag**
- [ ] _on release-x.x.x branch:_ installer/manifests/keptn/core.yaml updated, i.e., env variables reference to **tag**
- [ ] _on release-x.x.x branch:_ installer/manifests/keptn/core-distributors.yaml updated, i.e., env variables reference to **tag**
- [ ] _on release-x.x.x branch:_installer/manifests/logging/mongodb-datastore/k8s/mongodb-datastore.yaml updated, i.e., use **tag** tags for mongodb-datastore image
- [ ] _on release-x.x.x branch:_ installer/manifests/logging/mongodb-datastore/openshift/mongodb-datastore.yaml updated, i.e., use **tag** tags for mongodb-datastore image
- [ ] _on release-x.x.x branch:_ installer/manifests/logging/mongodb-datastore/mongodb-datastore-distributor.yaml updated, i.e., use **tag** tags for distributor image
- [ ] _on release-x.x.x branch:_ installer/manifests/installer/installer.yaml updated, i.e., reference to **tag** 
- [ ] _on release-x.x.x branch:_ upgradeKeptn.sh updated, i.e., reference to **tag**
- [ ] PR from release-x.x.x to master (**only for GA releases, not for alpha, beta, etc...**)
- [ ] Travis built image > see [DockerHub](https://cloud.docker.com/u/keptn/repository/list)

Check on DockerHub: 
- [ ] api:x.x.x
- [ ] bridge:x.x.x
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
- [ ] wait-service:x.x.x
- [ ] installer:x.x.x

Check on GCP Cloud Storage: 
- [ ] keptn cli x.x.x

Release Keptn
- [ ] Keptn on GitHub released based on release notes
- [ ] **release-x.x.x** branch tagged with **x.x.x**
- [ ] PR from **release-x.x.x** (and depending on the changes also from **master**) to **develop**
- [ ] new (empty) release notes (releasenotes_develop.md) file on develop branch

---
### Final steps
- [ ] update **Get Started** on keptn.sh with newest release (**only for GA, not for alpha/beta releases**)
- [ ] update [get.keptn.sh repo](https://github.com/keptn/get.keptn.sh) (which auto-uploads to get.keptnsh S3 bucket with) newest release (**only for GA, not for alpha/beta releases**)
- [ ] release of keptn.sh
- [ ] send out Slack/Twitter notification
- [ ] send out Release-Email
- [ ] Make sure any (relevant) changes to the release checklist are also saved in the [wiki](https://github.com/keptn/keptn/wiki/Release-Checklist)