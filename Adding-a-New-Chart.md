To add a new chart, do the following in the root directory of the repo:

* Add a chart directory to `charts/` or create one (Example: `helm create mychart charts/mychart`)
* Once done adding/creating your chart, generate the tar by running: `helm package charts/mychart`
* Move the generated `.tgz` file to the `public/` directory: `mv mychart-0.1.0.tgz public/`
* Re-generate the `index.yaml` file: `helm repo index .  --url https://akuity.github.io/demo-helm-charts/`
* Commit and PR to the `main` branch
