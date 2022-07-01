The deployment of *ChRIS_ui* on https://app.chrisproject.org is managed by an Openshift BuildConfig.

https://console-openshift-console.apps.ocp-prod.massopen.cloud/k8s/ns/chris-public/buildconfigs

To update/redeploy the application, push the `app-chrisproject-org` git tag.

```shell
git tag -d app-chrisproject-org
git tag app-chrisproject-org
git push -f --tags
```

## About next.chrisproject.org

*master* branch is automatically deployed to https://next.chrisproject.org — no action necessary.