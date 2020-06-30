# Keptn x.x.x

## Preprations

* Finish all stories, issues, etc... defined within the release
* Ensure documentation has been prepared (e.g., keptn.sh/docs); also, each service has a README.md explaining the service's core functionality
* If not already defined, discuss (e.g, within the community meeting) the preferred version number (e.g., major release vs. minor release vs. patch release) for keptn/keptn and keptn/go-utils (e.g., keptn/go-utils:vx.x.x and keptn/keptn:x.x.x - we try to use the same major/minor version for keptn/keptn and keptn/go-utils)
* Discuss (e.g., within the community meeting) the preferred version number for the Keptn spec (e.g., keptn/spec:a.b.c)
* Set a release date
* Create a new issue called "Release x.y.z" in keptn/keptn using this template
* Define which keptn-contrib services should be part of this release (e.g., to keep compatibility)
* Pipeline on master branch of keptn/go-utils needs to be green 
* Pipeline on master branch of keptn/keptn needs to be green (e.g., keptn/keptn:x.y.z)
* Notify https://github.com/keptn/tutorials owners about the upcoming release

**Release Date: <= $ENTER_RELEASE_DATE**

---
### Step 1 - Release of keptn/spec:a.b.c (if needed)

**Artefact:** GitHub Release ``keptn/spec:a.b.c`` (sometimes also referred to ``spec.keptn.sh/a.b.c``)

**Note**: [Spec repo](https://github.com/keptn/spec) has ongoing discussions within PRs (and branches).

- [ ] make sure all release-relevant PRs/discussions are resolved and merged into master
- [ ] GitHub Release/Tag on master branch

---
### Step 2 - Release of keptn/examples

**Artefact:** GitHub Release **keptn/examples:x.x.x** (note: we use the same version as keptn/keptn)

**Note**: [keptn/examples](https://github.com/keptn/examples) has ongoing discussions within PRs (and branches).

- [ ] all release-relevant feature/bugfix/hotfix branches merged into master
- [ ] inactive branches deleted
- [ ] Update README.md with links to Maintained Examples and Keptn Usecases (not for beta releases)
- [ ] examples on [GitHub released](https://github.com/keptn/examples/releases) based on release notes
- [ ] master branch tagged (happens automatically with GitHub release)


--- 
### Step 3 - Release of Keptn go-utils

**Artefact:** GitHub Release of `keptn/go-utils:vx.x.x` (please note the `v` in the version) which can be used in GoLang using `go get github.com/keptn/go-utils@vx.x.x`)

- [ ] all feature/bugfix/hotfix branches merged into master
- [ ] inactive branches deleted
- [ ] _on master branch:_ release notes are up-to-date
- [ ] _on master branch:_ version bump
- [ ] _on master branch:_ releasenotes_develop.md renamed to releasenotes_**Vx.x.x**.md
- [ ] _on master branch:_ `git commit`
- [ ] release-x.x.x branch created: `git checkout -b release-x.x.x`
- [ ] PR from release-x.x.x to master
- [ ] go-utils on GitHub released based on release notes (please mind the prefix **v** for the version name)
- [ ] master branch tagged
- [ ] new (empty) release notes (releasenotes_develop.md) file on master branch

---
### Step 4 - Release of keptn-contrib services

**Please update version tags of below services accordingly; use semantic versioning as you deem it appropriate**

**foreach:**
- [ ] dynatrace-service > **dynatrace-service:0.5.0**
- [ ] dynatrace-sli-service > **dynatrace-sli-service:0.2.0**
- [ ] prometheus-service > **prometheus-service:0.3.0**
- [ ] prometheus-sli-service > **prometheus-sli-service:0.1.0**
- [ ] argo-service > **argo-service:0.1.0**
- [ ] servicenow-service > **servicenow-service:0.1.x**
- [ ] notification-service > **notification-service:0.3.x**

follow https://github.com/keptn/keptn/wiki/Keptn-Contrib-Release-Checklist Step 1

---
### Step 5 - Release of Keptn
- [ ] upgrade job available (from last version to current one)
- [ ] upgrade docs available
- [ ] update information in README.md regarding current Keptn version
- [ ] update git submodule for *specification* directory in keptn release branch (e.g., `cd specification && git fetch && git checkout a.b.c && cd .. && git add specification && git commit -m "updated spec to a.b.c" && git push`) 
   - **Note**: In case the `specification` directory in the keptn/keptn repo is empty, execute the following command **before**: `git submodule update --init`.
- [ ] all feature/bugfix/hotfix branches merged into master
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
- [ ] use latest go-utils (run: `go get github.com/keptn/go-utils@vx.x.x`) in all sub-folders that use it (see [this code snippet](https://github.com/keptn/go-utils/blob/247b98ef868c6234cf5cb5f852551c4746d472ea/.travis.yml#L56-L69) to use an example)
- [ ] Keptn release notes are up-to-date
- [ ] note spec version in Keptn Release Notes
- [ ] releasenotes_develop.md renamed to releasenotes_**Vx.x.x**.md
- [ ] release-x.x.x branch created: `git checkout -b release-x.x.x`
- [ ] changes pushed to release branch: `git push` > Travis built image > see [DockerHub](https://cloud.docker.com/u/keptn/repository/list) & see [GCP Cloud Storage](https://console.cloud.google.com/storage/browser/keptn-cli?project=sai-research)
- [ ] Ask stakeholders to review the release notes (**Do not use a GitHub DRAFT Release, it does not allow editing from multiple parties at the same time and we will lose changes**)

Check on DockerHub: 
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
- [ ] installer:x.x.x

Check on GCP Cloud Storage: 
- [ ] keptn cli x.x.x

Notify certain users and stakeholders about the release, such that they can test it and ensure compatibility with their services/docs. Make sure to provide instructions on how to download the CLI and install Keptn. **Make sure to let them know that this might not the final release, rather that it is a release candidate.**

- [ ] Notify https://github.com/keptn/tutorials CODEOWNERS
- [ ] Notify https://github.com/keptn-contrib repo owners
- [ ] Notify https://github.com/keptn-sandbox repo owners

---
### Step 6 - Preparation phase
- [ ] keptn-sockshop/carts released 
- [ ] keptn.sh/docs/integrations/ is up-to-date
- [ ] keptn.sh/docs/ is up-to-date
- [ ] tutorials.keptn.sh might not be up-to-date, but a pull request is ready to go to stay compatible


---
### Step 7 - Test phase
- [ ] upgrade job tested for full installation (GKE or K3s)
- [ ] upgrade job tested for quality-gates/control-plane installation (GKE or K3s)
- [ ] upgrade job tested for full installation (OpenShift 3.11 or MiniShift)
- [ ] upgrade job tested for quality-gates/control-plane installation (OpenShift 3.11 or MiniShift)
- [ ] download of **keptn CLI x.x.x** > [ToDo: LINK to CLI](https://console.cloud.google.com/storage/browser/keptn-cli/x.x.x-20191204.1329)
- [ ] install keptn cli and execute: `keptn version`
- [ ] For keptn-contrib services: follow https://github.com/keptn/keptn/wiki/Keptn-Contrib-Release-Checklist Step 2
- [ ] pre-view of **keptn.sh/docs** > [ToDo: LINK](https://deploy-preview-364--keptn.netlify.com/docs/0.6.0/)
- [ ] GCP - GKE - **Keptn core team**
  - [ ] installation: `keptn install -p=gke --keptn-version=release-x.x.x --use-case=quality-gates`
    - [ ] quality gates UC completed according to keptn.sh/docs with Dynatrace
    - [ ] quality gates UC completed according to keptn.sh/docs with Prometheus
  - [ ] installation: `keptn install -p=gke --keptn-version=release-x.x.x`
    - [ ] all tutorials completed according to keptn.sh/docs with Dynatrace
        - [ ] Onboarding a Service
        - [ ] Deployments with Quality Gates
        - [ ] Up-scale with Dynatrace
        - [ ] Self-healing with Feature Flags
    - [ ] all tutorials completed according to keptn.sh/docs with Prometheus 
        - [ ] Onboarding a Service
        - [ ] Deployments with Quality Gates
        - [ ] Up-scale with Prometheus
  - [ ] bridge entries verified
  - [ ] delete a project used in the use cases: `keptn delete project`
  - [ ] uninstall Keptn from cluster: `keptn uninstall`
  - [ ] update https://keptn.sh/docs/x.x.x/installation/setup-keptn/ based on used K8s version
- [ ] Azure - AKS
  - [ ] update https://keptn.sh/docs/x.x.x/installation/setup-keptn/ based on used K8s version
- [ ] AWS - EKS
  - [ ] update https://keptn.sh/docs/x.x.x/installation/setup-keptn/ based on used K8s version
- [ ] Pivotal - PKS
  - [ ] update https://keptn.sh/docs/x.x.x/installation/setup-keptn/ based on used K8s version
- [ ] OpenShift 3.11
  - [ ] update https://keptn.sh/docs/x.x.x/installation/setup-keptn/ based on used K8s version
- [ ] Kubernetes (e.g., Rancher)
  - [ ] update https://keptn.sh/docs/x.x.x/installation/setup-keptn/ based on used K8s version

---
### Step 8 - Official release of keptn-contrib services
**foreach:**
- [ ] dynatrace-service > **dynatrace-service:0.5.0**
- [ ] dynatrace-sli-service > **dynatrace-sli-service:0.2.0**
- [ ] prometheus-service > **prometheus-service:0.3.0**
- [ ] prometheus-sli-service > **prometheus-sli-service:0.1.0**
- [ ] argo-service > **argo-service:0.1.0**
- [ ] servicenow-service > **servicenow-service:0.1.x**
- [ ] notification-service > **notification-service:0.3.x**

follow https://github.com/keptn/keptn/wiki/Keptn-Contrib-Release-Checklist Step 3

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
- [ ] PR from release-x.x.x to master (**only if needed**)
- [ ] Travis built image > see [DockerHub](https://cloud.docker.com/u/keptn/repository/list)

Check on DockerHub: 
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
- [ ] installer:x.x.x

Check on GCP Cloud Storage: 
- [ ] keptn cli x.x.x

Release Keptn
- [ ] Keptn on GitHub released based on release notes
- [ ] **release-x.x.x** branch tagged with **x.x.x**
- [ ] PR from **release-x.x.x** to **master** (**only if needed**)
- [ ] new (empty) release notes (releasenotes_develop.md) file on master branch

---
### Final steps
- [ ] update **Get Started** on keptn.sh with newest release (**only for GA, not for alpha/beta releases**)
- [ ] update [get.keptn.sh repo](https://github.com/keptn/get.keptn.sh) (which auto-uploads to get.keptnsh S3 bucket with) newest release (**only for GA, not for alpha/beta releases**)
- [ ] release of keptn.sh
- [ ] send out Slack/Twitter notification
- [ ] send out Release-Email
- [ ] Make sure any (relevant) changes to the release checklist are also saved in the [wiki](https://github.com/keptn/keptn/wiki/Release-Checklist)