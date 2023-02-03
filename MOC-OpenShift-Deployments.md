https://console-openshift-console.apps.ocp-prod.massopen.cloud/k8s/ns/chris-public/buildconfigs

- https://freeze.chrisproject.org is automated by a BuildConfig which is triggered by a Github webhook.
- https://nightly.chrisproject.org is automated by a BuildConfig which is triggered by a Github webhook.
- https://past.chrisproject.org is automated by an ImageStream which is triggered by Github Actions [past.yml](https://github.com/FNNDSC/ChRIS_ui/actions/workflows/past.yml).
