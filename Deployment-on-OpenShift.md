```shell
# Step 1: create "ImageStream"
# This indicates which image we want to use for s2i
oc import-image nodejs:16 --from=quay.io/fedora/nodejs-16 --confirm

# Step 2: create BuildConfig and Deployment
# the command `oc new-app` attempts to do almost everything:
# given a Github repo URL, create a BuildConfig, Deployment, Service,
# and start a build.
oc new-app nodejs:16~https://github.com/FNNDSC/ChRIS_ui.git
# After this command, I had to manually set the build environment variables
# e.g. REACT_APP_CHRIS_UI_URL=https://cube.chrisproject.org/api/v1/
# from the UI, and also set the git ref (branch name) to "s2i",
# other stuff like `runPolicy: SerialLatestOnly`

# Step 3: increase memory limit
# Default limit is 2Gi mem, it needs to be increased
oc patch bc/chrisui --patch '{"spec":{"resources":{"limits":{"memory":"8Gi"}}}}'

# Step 4: add webhook to Github project
# https://docs.openshift.com/container-platform/4.7/cicd/builds/triggering-builds-build-hooks.html
# https://github.com/FNNDSC/ChRIS_ui/settings/hooks

# Step 5: everything works?

# Step 6: create route
```