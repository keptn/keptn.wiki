Our integrations tests are running using a GH actions workflow: https://github.com/keptn/keptn/blob/master/.github/workflows/integration_tests.yml

The workflow creates Kubernetes clusters 

* directly within the GH Action runner using K3s, K3d and MiniShift (3.11)
* on Google Kubernetes Engine

where we install Keptn from the specified branch (e.g., `master`, `release-x.y.z`, `feature/1234/abcd`).

When an integration test fails, a new GH issue is created, e.g.: https://github.com/keptn/keptn/issues/5512

This issue states which tests have failed. By opening the run (click on "Link to run"), you can get more information.

It is advised to 

* look at the support archive which contains Kubernetes debug information as well as logs of each service (note: scroll down to build-artifacts to download the support-archive)
* look at the log output within each individual run (note: don't just look at the failing steps, also look at the preceding steps which might contain hints)

Here is a 3 minute video that shows you those steps: https://youtu.be/gzTrP4grF8A

The integration tests are monitored with Dynatrace to help debug errors. Please, reach out to a maintainer of the project to get access to it.
