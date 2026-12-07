# Install Intent-Spawner on an existing JupyterHub

Install it once on the Hub. Every user who can start a notebook server will see a workload form when they click **Start My Server**. P2 Local recommends CPU, memory, and a notebook image without an API key.

This guide assumes your Hub uses **Zero to JupyterHub (Helm) and KubeSpawner**. Start on staging. Use your existing chart version and values to preserve sign-in, ingress, the Hub database, and user storage.

## Before you start

Clone the repo on the machine you use to run Helm and kubectl. If you already have a checkout, open that directory and skip the clone.

```bash
git clone https://github.com/mthang1201/intent-spawner.git
cd intent-spawner
```

## 1. Add the Hub configuration

From the repo root, copy the [sample Helm values](../helm/intent-spawner-values.yaml.example) to the filename used by the deploy commands.

```bash
cp helm/intent-spawner-values.yaml.example intent-spawner-values.yaml
```

This file tells Helm how to load Intent-Spawner. In step 2, the packaging script bundles the code from the repo into a ConfigMap that the Hub mounts.

If your Hub already sets `PYTHONPATH`, append the new path. If it already defines extra volumes or mounts, include them in the lists above because Helm replaces those lists. If you have a custom start form or `pre_spawn_hook`, merge the existing behavior with Intent-Spawner before deploying. [Hub configuration reference](https://z2jh.jupyter.org/en/4.0.0/resources/reference.html#hub-extraconfig)

## 2. Upgrade the existing Helm release

Run the commands below in Bash from the repo root. Replace the first five values with your staging settings. Set `VALUES` to the file you already use to deploy the Hub. If you deploy with several values files, include all their `-f` flags in `hub_values`, in their usual order, before the Intent-Spawner files.

```bash
CONTEXT='your-staging-context'
NAMESPACE='your-hub-namespace'
RELEASE='your-helm-release'
CHART_VERSION='your-current-chart-version'
VALUES='/path/to/your-existing-values.yaml'

work_dir=$(mktemp -d)
hub_target=(--kube-context "$CONTEXT" --namespace "$NAMESPACE")
hub_values=(--version "$CHART_VERSION" -f "$VALUES"
  -f intent-spawner-values.yaml -f helm/recommender-p2-values.yaml
  -f "$work_dir/rollout.json")

python3 scripts/recommender_package.py manifest --namespace "$NAMESPACE" \
  > "$work_dir/recommender.json"
python3 scripts/recommender_package.py rollout-values > "$work_dir/rollout.json"

helm history "$RELEASE" "${hub_target[@]}"
helm template "$RELEASE" jupyterhub/jupyterhub --is-upgrade \
  "${hub_target[@]}" "${hub_values[@]}" > "$work_dir/rendered.yaml"
```

Record the current deployed revision from `helm history`. Check that the rendered config keeps your sign-in and storage settings and sets `RECOMMENDER_BACKEND` to `p2`. If Helm cannot find the chart repository, run `helm repo add jupyterhub https://hub.jupyter.org/helm-chart/`.

Then apply the package and upgrade the release in the same shell.

```bash
kubectl --context "$CONTEXT" --namespace "$NAMESPACE" \
  apply --server-side -f "$work_dir/recommender.json" &&
helm upgrade "$RELEASE" jupyterhub/jupyterhub \
  "${hub_target[@]}" "${hub_values[@]}" --wait --timeout 10m
```

## 3. Verify before enabling it for everyone

1. Sign in as a regular user. Click **Start My Server**, describe a workload, then click **Preview recommendation** and **Confirm recommendation**. Check that the pod uses the selected image and CPU/memory settings.
2. Repeat with a second user. Save a file, stop the server, start it again, and check that the file is still there. Try **Manual Override** and any existing ways of starting a server, especially API automation, which needs separate integration because startup expects a confirmed preview.
3. Repeat the Helm upgrade with your production settings once staging passes. Users will see the form the next time they start a server.

To undo the first install, roll back to the recorded Helm revision. To roll back to a revision that already included Intent-Spawner, restore that revision's ConfigMap first so it matches the package checksum. [Rollback and troubleshooting](HELM_BACKEND_DEPLOYMENT.md#rollback)
