# CAIPROD upgrade RHOAI 3.5.7 -> 3.6.0

Based on the [CAI Field Manual 3.6 platform upgrade](https://rh-aiservices-bu.github.io/CAI-Field-Manual-MaaS/maas/upgrade/platform-upgrade-36/) and the [rhoai-nightly](https://github.com/rh-aiservices-bu/rhoai-nightly) manifests, but with `stable-3.6` from `redhat-operators` (no nightly catalog).

The upgrade is one way. OLM does not allow going back to 3.5 once 3.6 is installed, so only backups can save you.

## What changes in git (branch `rhoai36`)

- `components/operators/rhoai-operator/patch-channel.yaml`: channel `stable-3.6`, installPlanApproval stays `Automatic`.
- `components/instances/rhoai-instance/base/datasciencecluster.yaml` (stays `v2`, the operator converts it to v3):
  - `kserve.modelsAsService` removed (MaaS is `aigateway.modelsAsAService` since 3.5).
  - `llamastackoperator` removed (not in the 3.6 schema, OGX replaces it).
  - `trainingoperator` to `Removed` (3.6 webhook rejects Managed, trainer v2 stays Managed).
  - `mcplifecycleoperator` added as `Managed`.
- `clusters/overlays/rhoaibu-cluster-caiprod/*`: all appsets point to `rhoai36`.

## Gotchas

- **No OLM path from 3.5.7.** `rhods-operator.3.6.0` has `replaces: rhods-operator.3.5.5` and no skipRange. Changing the channel alone ends in `AtLatestKnown` and nothing happens. We need an operator level reinstall: delete Subscription + CSV, keep the DSC, CRDs and MaaS objects. Never delete the DSC or the CRDs.
- **Do not sync `instance-rhoai` before the 3.6 CSV is Succeeded.** The new DSC drops `llamastackoperator`, and that is only safe on 3.6.
- **Do not full sync `instance-rhoai`.** It has live drift (`notebook-controller-culler-config`, `model-catalog-sources`, `odh-dashboard-config` template order). Sync only the DSC resource.
- `instance-maas` is a hand made app (not in git), auto sync. Its revision is patched by hand.
- Two live workarounds have `opendatahub.io/managed: "false"`: ConfigMap `federation-config` (3.5 module list + 6 community plugins) and Deployment `opendatahub-feast-operator` (1Gi memory, OOM at 512Mi). They must come off before the upgrade, or the 3.6 dashboard keeps the 3.5 module list.
- Leftover `default-llamastackoperator` (from 3.4.6) still runs `llama-stack-k8s-operator-controller-manager`, used by 2 LlamaStackDistributions (`llm/lsd-genai-playground`, `hospital-helpdesk/lsd-genai-playground`). In 3.6 they will probably lose the operator. Pods should keep running but are not managed anymore. Move them to OGX later.
- **Found during the caiprod upgrade (2026-12-29):** after the reinstall, `WorkbenchesReady=False ManifestApplyFailed` because 3.6 moves the metrics port of `notebook-controller-service` (8080 -> 8443, name `nbc-metrics`) and `odh-notebook-controller-service` (name `metrics`). Server side apply keeps the old 8080 port, so the name is duplicated. Fix: backup and delete both Services, the operator recreates them.
- **Found during the caiprod upgrade:** `AIPipelinesReady=False MonitoringReconcileFailed`, COO policy denies `servicemonitors` create in `redhat-ods-monitoring`. In 3.6 the DSPO reconciles the aipipelines module, so its SA `data-science-pipelines-operator-controller-manager` is now in `rhods-operator-coo-authz.yaml`.
- **Found during the caiprod upgrade:** the 3.6.0 `maas-api` crashloops with `no migration found for version 9`. 3.5.7 maas-api embeds two extra migrations (8 `display_name`, 9 `issuer`, both `ADD COLUMN IF NOT EXISTS ... NOT NULL DEFAULT ''`) that 3.6.0 doesn't have (3.6.0 only knows up to 7, it is built on top of 3.5.5). The old 3.5.7 pod keeps serving during the rolling update. Fix: `pg_dump` the `maas` DB (postgres in redhat-ods-applications), then `UPDATE schema_migrations SET version=7, dirty=false WHERE version=9`. The columns stay, inserts work with the defaults. Undo: set version back to 9.
- **Found during the caiprod upgrade:** `kserve-module-controller-manager` (new in 3.6) OOMKilled at 1Gi ~30s after start on caiprod (big cluster cache). Workaround: 2Gi + `opendatahub.io/managed=false`. Feast operator OOM at 512Mi again: 1Gi + `opendatahub.io/managed=false`.
- **Found during the caiprod upgrade:** the 3.6 KServe changes the predictor pod template, so all InferenceServices roll a new ReplicaSet. With all GPUs in use, RollingUpdate surge pods can steal a GPU from another model. Single-replica GPU models in a 1-GPU-quota namespace need `deploymentStrategy: Recreate`, or the rollout waits forever on the quota.
- In 3.6 the operator rewrites `federation-config` with 13 modules (agentOps, automl, autorag, coreBff, dataConnectHub, evalHub, genAi, maas, mlflow, mlflowEmbedded, modelRegistry, notebooks, perses) and adds an empty `community-federation-config.json` key, but the dashboard still reads only `module-federation-config.json`. So the 6 community plugins are appended there again, with `opendatahub.io/managed=false`.
- Old `Tenant models-as-a-service/default-tenant` shows `PlatformReconcileFailed` (Perses denial from 12-20). It's 3.4 era, 3.5 uses `AITenant`. Recheck after the upgrade.

## Runbook

```bash
export C="--context=<caiprod-admin-context>"
mkdir -p ~/caiprod-rhoai36-upgrade && cd ~/caiprod-rhoai36-upgrade
```

### 0. Point ArgoCD to rhoai36 (done 2026-12-29, when rhoai36 was equal to rhoai34)

```bash
kustomize build clusters/overlays/rhoaibu-cluster-caiprod | oc $C apply -f -
oc $C -n openshift-gitops patch applications.argoproj.io instance-maas --type=merge \
  -p '{"spec":{"source":{"targetRevision":"rhoai36"}}}'
```

### 1. Backups

```bash
oc $C get datasciencecluster.v2.datasciencecluster.opendatahub.io default-dsc -o yaml > dsc-v2-backup.yaml
oc $C get dsc default-dsc -o yaml > dsc-backup.yaml
oc $C get dsci -o yaml > dsci-backup.yaml
oc $C get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications -o yaml > dashboard-config-backup.yaml
oc $C get cm federation-config -n redhat-ods-applications -o yaml > federation-config-backup.yaml
oc $C get deploy opendatahub-feast-operator -n redhat-ods-applications -o yaml > feast-operator-backup.yaml
oc $C get sub,csv -n redhat-ods-operator -o yaml > olm-backup.yaml
oc $C get aitenants,maastenantconfigs,tenants,maassubscriptions,maasauthpolicies,maasmodelrefs,externalmodels -A -o yaml > maas-objects-backup.yaml
```

### 2. Remove the live workarounds

```bash
oc $C annotate cm federation-config -n redhat-ods-applications opendatahub.io/managed-
oc $C annotate deploy opendatahub-feast-operator -n redhat-ods-applications opendatahub.io/managed-
```

### 3. Reinstall the operator on stable-3.6

Merge the rhoai36 PR first, then refresh the `rhoai-operator` app and check that the diff is only the channel.

```bash
CSV=$(oc $C get sub rhods-operator -n redhat-ods-operator -o jsonpath='{.status.installedCSV}')
oc $C delete sub rhods-operator -n redhat-ods-operator
oc $C delete csv "$CSV" -n redhat-ods-operator
```

Now sync the `rhoai-operator` app in ArgoCD (it creates the Subscription with `stable-3.6`). Then watch:

```bash
oc $C get sub rhods-operator -n redhat-ods-operator -o jsonpath='{.spec.channel} {.status.state}{"\n"}'
oc $C get csv -n redhat-ods-operator -w
oc $C get crd datascienceclusters.datasciencecluster.opendatahub.io \
  -o jsonpath='{range .spec.versions[*]}{.name}={.storage} {end}{"\n"}'   # v2=false v3=true
```

### 4. Wait for payload-processing self heal (Issue 4)

After the operator level reinstall `MaasTenantConfig` can show `PlatformReconcileFailed` (`IPP writer openshift-ingress/payload-processing is terminating`) for ~2 min after the CSV is Succeeded. The controller recreates both Deployments by itself. Wait. Only if it stays failing, delete the three leftovers together (deleting only the Deployment gives CrashLoopBackOff):

```bash
oc $C get maastenantconfig default-tenant -n models-as-a-service \
  -o jsonpath='{.status.conditions[?(@.type=="Ready")].status} {.status.conditions[?(@.type=="Ready")].message}{"\n"}'
# only if still failing after a few minutes:
# oc $C delete deploy payload-processing payload-pre-processing -n openshift-ingress
# oc $C delete cm payload-processing-plugins -n openshift-ingress
```

### 5. Pipelines cleanup (Issue 1, RHAI-135889)

```bash
oc $C delete datasciencepipelines.components.platform.opendatahub.io default-datasciencepipelines --ignore-not-found
oc $C delete deploy data-science-pipelines-operator-controller-manager -n redhat-ods-applications --ignore-not-found
oc $C get aipipelines.components.platform.opendatahub.io
```

### 6. Training operator cleanup (Issue 2, RHAI-151063)

No PyTorchJob/TFJob/MPIJob in use on caiprod (checked 2026-12-29).

```bash
oc $C delete trainingoperators.components.platform.opendatahub.io default-trainingoperator --ignore-not-found
```

### 6b. Workbenches Services with duplicated metrics port

```bash
for s in notebook-controller-service odh-notebook-controller-service; do
  oc $C get svc $s -n redhat-ods-applications -o yaml > $s-backup.yaml
  oc $C delete svc $s -n redhat-ods-applications
done
```

### 7. Sync the DSC from git

In ArgoCD, app `instance-rhoai`: sync only `DataScienceCluster/default-dsc`. Then:

```bash
oc $C get crd datascienceclusters.datasciencecluster.opendatahub.io -o jsonpath='{.status.storedVersions}{"\n"}'  # ["v3"]
oc $C get dsc default-dsc -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
```

### 8. Dashboard federation and feast

The operator rewrites `federation-config` with the 3.6 module list. Add back the 6 community plugins (communityPluginsCatalog, brewet, maaspal, quickstartsManager, kueueVisualizer, gpuBooking) from `federation-config-backup.yaml`, without touching the new 3.6 modules, and annotate again:

```bash
oc $C annotate cm federation-config -n redhat-ods-applications opendatahub.io/managed=false --overwrite
oc $C rollout restart deploy rhods-dashboard -n redhat-ods-applications
```

Feast: watch for OOMKilled at 512Mi. If it happens, put 1Gi back and annotate again with `opendatahub.io/managed=false`.

### 9. Checks

- CSV `rhods-operator.3.6.0` Succeeded, sub on `stable-3.6`.
- DSC Ready, `ModelsAsAServiceReady=True`, `MCPLifecycleOperatorReady=True`, `AIPipelinesReady=True`.
- `oc $C get aitenants,configs.maas -A` ready, `maas-api` running in `redhat-ai-gateway-infra`.
- MaaS call with `X-MaaS-Subscription` works, dashboard loads (MaaS portal, AI assets, community plugins).
- Perses datasources and dashboards created (no COO denial), `Tenant default-tenant` status.
- LlamaStackDistributions in `llm` and `hospital-helpdesk` still running.
- Dashboard config has no `connectionTest` (pruned in 3.6).
