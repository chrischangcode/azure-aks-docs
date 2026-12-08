---
title: Best practices for keeping AKS clusters current with security patches
description: Prescriptive guidance to configure Azure Kubernetes Service (AKS) clusters, node pools, and Azure Kubernetes Fleet Manager so that your environments receive the latest security patches safely and continuously.
ms.topic: best-practice
ms.subservice: aks-security
ms.service: azure-kubernetes-service
author: chrischang
ms.author: chrischang
ms.date: 12/08/2026
ai-usage: ai-assisted
# Customer intent: As a platform or security engineer, I want a clear, prescriptive configuration for my AKS clusters and fleet, so that every environment receives the latest security patches in an order that matches my safe deployment practices.
---

# Best practices for keeping AKS clusters current with security patches

Microsoft builds, tests, and releases security fixes for every layer of an Azure Kubernetes Service (AKS) cluster. Your clusters get those fixes only when they run the latest releases. This article tells you how to configure your clusters and your fleet so that this happens automatically, in the order you choose, and with failures that you can see.

The guidance has four parts:

1. [Understand the AKS supply chain](#understand-the-aks-supply-chain). Learn where node images and container images come from and how fixes reach them.
1. [Configure each cluster to stay current](#configure-each-cluster-to-stay-current). Set the Kubernetes and node OS auto-upgrade channels and maintenance windows.
1. [Monitor update operations](#monitor-update-operations). Make sure every update succeeds, and fix failures quickly.
1. [Orchestrate updates across your fleet](#orchestrate-updates-across-your-fleet). Use Azure Kubernetes Fleet Manager to apply updates in the order of your safe deployment practices.

> [!TIP]
> [AKS Automatic](./intro-aks-automatic.md) preconfigures Kubernetes upgrades with `stable` and node OS upgrades with `NodeImage`. You can't change these channels to `rapid`, `SecurityPatch`, or `none`. See [AKS Automatic settings](#aks-automatic-settings) for the controls that you manage.

## Summary of recommendations

| Area | Recommendation |
| ---- | -------------- |
| Kubernetes version | Set the cluster auto-upgrade channel to `rapid` (latest minor version) or `stable` (N-1 minor version). Don't use `none`, unless a Fleet Manager auto-upgrade profile upgrades the cluster instead. Use `patch` only if you have a separate process for minor version upgrades. |
| Node OS (Linux, AKS Standard) | Set the node OS upgrade channel to `SecurityPatch` on clusters that support it. |
| Node OS (Windows and other node images that don't support `SecurityPatch`) | Set the node OS upgrade channel to `NodeImage`. |
| AKS Automatic | Keep the preconfigured `stable` and `NodeImage` channels. Review maintenance windows and monitor updates. |
| Maintenance windows | Configure `aksManagedAutoUpgradeSchedule` and `aksManagedNodeOSUpgradeSchedule`. Make the node OS window weekly and at least four hours long. |
| Cluster extensions | Keep `autoUpgradeMinorVersion` set to `true`. |
| Unused container images | Enable Image Cleaner on AKS Standard. It's preconfigured on AKS Automatic. |
| Monitoring | Alert on failed upgrades and node pool rolling failures. Review version drift across all clusters every week. |
| Multiple clusters | Use Fleet Manager update strategies and auto-upgrade profiles to roll out updates from development to production with approval gates. |

## Understand the AKS supply chain

An AKS cluster runs software from two supply chains:

- **Node images (VHDs)**: The operating system and node-level components on each virtual machine.
- **Container images**: Kubernetes components, add-ons, and extensions that run as containers.

Most of this software is open source. Microsoft builds it from source, scans it, signs it, tests it, and publishes it. The fastest way to get a security fix is to stay on the latest supported release of each layer.

### Node images (VHDs)

AKS builds Linux node images with [AgentBaker](https://github.com/Azure/AgentBaker), an open-source project. Each node image build:

1. Starts from the base OS for the distribution, such as Ubuntu from Canonical or Azure Linux from Microsoft.
1. Updates **all** OS packages to the latest versions available from the distribution at build time.
1. Installs node components at versions that AKS validates together, such as `kubelet`, `containerd`, `runc`, and the CNI plugins.
1. Caches container images that nodes need at startup, such as `kube-proxy`, CoreDNS, and the CSI drivers. Caching makes node startup faster and more reliable.
1. Passes compatibility tests and vulnerability scans before release.

AKS releases new Linux node images on a weekly to biweekly cadence. Windows node images release monthly, after the Windows security updates on the second Tuesday of each month. Each release rolls out region by region with safe deployment practices, and a release can take up to two weeks to reach all regions. To see the latest node image in each region, use the [AKS release tracker](./release-tracker.md). To see the packages and component versions in each image, use the [AKS VHD notes](https://github.com/Azure/AKS/tree/master/vhd-notes).

Because every build takes the latest OS packages and tests them with the matching Kubernetes components, a new node image is a known-good, compatible set. You don't have to patch packages on the node yourself.

For more information, see [Node images in AKS](./node-images.md).

### Container images

AKS runs three kinds of containerized components. Microsoft publishes their images to the Microsoft Artifact Registry (`mcr.microsoft.com`).

| Component type | Examples | How you get updates |
| -------------- | -------- | ------------------- |
| Kubernetes components | `kube-apiserver`, `kube-scheduler`, `etcd` (control plane, managed by AKS); `kube-proxy` and `kubelet` (nodes) | Kubernetes patch and minor version upgrades |
| Add-ons | CoreDNS, Metrics Server, Azure CNI, Azure Disk and Azure Files CSI drivers, KEDA, Azure Policy | AKS releases and Kubernetes version upgrades. AKS manages the add-on version for each Kubernetes version. |
| Cluster extensions | Flux (GitOps), Dapr, Azure Machine Learning, Azure Backup | Extension minor version auto-upgrade, which is on by default |

Microsoft builds these images from the upstream source and releases new builds when dependencies get security fixes. To see the component versions for each Kubernetes version, see [AKS components by version](./supported-kubernetes-versions.md#aks-components-breaking-changes-by-version).

You don't upgrade these images one by one. They update when your cluster takes AKS releases, Kubernetes upgrades, and node image upgrades. The configuration in the next section makes this happen automatically.

### Backported fixes

Sometimes an open-source project doesn't release a fix fast enough, or doesn't release a fix for an older version. In these cases, AKS fills the gap:

- **Kubernetes and add-on images**: AKS releases a new build of the same version that contains the patched dependency or the backported fix.
- **Long-term support (LTS)**: During the LTS year, AKS backports security fixes to the Kubernetes version. For more information, see [Long-term support](./long-term-support.md).
- **OS packages**: Azure Linux backports security fixes into its packages. The package version can stay the same as the upstream version. For more information, see [AKS security bulletins](./security-bulletins/overview.md).

You don't need to take a separate action to get backported fixes. They arrive through the same upgrade channels as all other fixes. This is another reason to keep auto-upgrade turned on.

> [!NOTE]
> Some vulnerability scanners compare only the upstream version number. These scanners can report a vulnerability that a backport already fixed. To check the status of a vulnerability in AKS, use the [AKS Vulnerability Data API](./concepts-security-vulnerability-data-api.md).

## Configure each cluster to stay current

For AKS Standard, configure the following five controls. Use the [Bicep and Terraform examples](#configure-upgrades-with-infrastructure-as-code) to manage upgrade channels, maintenance windows, and Image Cleaner in code.

### AKS Automatic settings

[AKS Automatic](./intro-aks-automatic.md#node-management-scaling-and-cluster-operations) configures automatic upgrades for you, but its channels differ from the AKS Standard recommendation:

| Setting | AKS Automatic behavior | Your action |
| ------- | ---------------------- | ----------- |
| Kubernetes upgrades | Preconfigured as `stable`, which tracks minor version N-1 and its latest patch. You can't change the channel. | Keep the preconfigured channel. |
| Node OS upgrades | Preconfigured as `NodeImage`, which includes security fixes and bug fixes. You can't change it to `SecurityPatch`. | Keep `NodeImage`. Don't apply the AKS Standard channel examples to Automatic. |
| Maintenance windows | Automatic provides maintenance schedules that you can change. | Review both schedules. Use weekly windows of at least four hours. |
| Image Cleaner | Preconfigured to remove unused images with vulnerabilities. | No separate enable command is needed. Verify cleanup runs. |
| Update monitoring | Automatic upgrades don't replace operational monitoring. | Set up the alerts and weekly reviews in [Monitor update operations](#monitor-update-operations). |

AKS Automatic uses node auto-provisioning (NAP). NAP manages node image updates separately from the cluster's `NodeImage` and `SecurityPatch` channels.
Use [NAP maintenance and disruption controls](./node-auto-provisioning-upgrade-image.md) to manage these updates.
Don't pin node images indefinitely or use disruption budgets that block all replacements.

### 1. Upgrade Kubernetes versions automatically

The Kubernetes patch versions contain security fixes for Kubernetes components and add-ons. New minor versions get fixes first, and older minor versions eventually go out of support. Upgrade both the patch version and the minor version automatically.

| Channel | Behavior | Recommendation |
| ------- | -------- | -------------- |
| `rapid` | Latest patch of the latest supported minor version (N) | **Recommended**. Gets fixes and new minor versions first. |
| `stable` | Latest patch of minor version N-1 | **Recommended** if you want one more minor version of soak time. This is the default for AKS Automatic. |
| `patch` | Latest patch of the current minor version | Use only if you also have a scheduled process for minor version upgrades. Otherwise, the cluster falls out of support. |
| `none` | No automatic upgrades | **Not recommended**, unless a Fleet Manager auto-upgrade profile upgrades the cluster instead. See [Choose what starts each update](#choose-what-starts-each-update). |

```azurecli-interactive
az aks update \
  --resource-group <resource-group-name> \
  --name <cluster-name> \
  --auto-upgrade-channel rapid
```

A cluster that falls out of support gets a [platform-initiated upgrade](./platform-initiated-upgrades.md) at a time that you don't control. Automatic minor version upgrades prevent this. For more information, see [Automatically upgrade an AKS cluster](./auto-upgrade-cluster.md).

Before a minor version upgrade, AKS checks for deprecated Kubernetes API usage and can stop the upgrade. For more information, see [Stop cluster upgrades on API breaking changes](./stop-cluster-upgrade-api-breaking-changes.md).

### 2. Use the SecurityPatch node OS channel

Set the node OS upgrade channel to `SecurityPatch`:

```azurecli-interactive
az aks update \
  --resource-group <resource-group-name> \
  --name <cluster-name> \
  --node-os-upgrade-channel SecurityPatch
```

Canonical and Azure Linux publish OS security updates every day. With `SecurityPatch`, AKS tests these updates and applies them to your Linux nodes faster than a full node image release. `SecurityPatch` gives you these advantages:

- **Faster fixes.** You don't wait for the next weekly or biweekly node image to reach your region.
- **Less disruption.** When a patch doesn't need a reboot, AKS applies it to the running nodes without draining pods. AKS reimages nodes only when necessary, for example for some kernel updates. Reimages honor your maintenance window and surge settings.
- **Patched new nodes.** AKS updates the node image for your node pool, so new nodes from scale-out start with the patches.

`SecurityPatch` carries only security fixes. You still get bug fixes and new node components because every Kubernetes upgrade also upgrades the node image to the latest version.

`SecurityPatch` has these limits:

- It stores the patched node images in your node resource group, which adds a small cost.
- Windows nodes don't get OS updates from `SecurityPatch`. Flatcar Container Linux, Azure Linux with OS Guard, and Azure Linux GPU node pools don't support it. For clusters with these node pools, use `NodeImage`.

The `NodeImage` channel applies the full weekly node image, which contains security fixes and bug fixes. Every update reimages the nodes. Don't use `None` or `Unmanaged`. For more information, see [Autoupgrade node OS images](./auto-upgrade-node-os-image.md).

> [!NOTE]
> AKS Automatic keeps its preconfigured `NodeImage` channel. It doesn't support switching to `SecurityPatch`. For NAP-managed nodes, use the [NAP node image update guidance](./node-auto-provisioning-upgrade-image.md).

### 3. Set maintenance windows

Maintenance windows control when automatic updates happen. Configure both windows on every cluster:

- `aksManagedAutoUpgradeSchedule` for Kubernetes version upgrades.
- `aksManagedNodeOSUpgradeSchedule` for node OS updates.

Follow these rules:

- Make each window **at least four hours** long.
- Schedule the node OS window **weekly**. A less frequent window delays security fixes.
- Stagger windows across clusters to avoid throttling. To reuse a schedule across clusters, use a [shared maintenance window](./planned-maintenance.md#use-a-shared-maintenance-window-preview).

```azurecli-interactive
az aks maintenanceconfiguration add \
  --resource-group <resource-group-name> \
  --cluster-name <cluster-name> \
  --name aksManagedNodeOSUpgradeSchedule \
  --schedule-type Weekly \
  --day-of-week Tuesday \
  --interval-weeks 1 \
  --duration 4 \
  --start-time 02:00 \
  --utc-offset +00:00
```

For more information, see [Use planned maintenance](./planned-maintenance.md).

### 4. Prepare workloads for node updates

Node updates drain and replace nodes. Workloads that block a drain also block security fixes.

- Define a [PodDisruptionBudget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/) for each production workload. Make sure that the budget lets at least one pod move. A budget with `maxUnavailable: 0`, or with `minAvailable` equal to the replica count, blocks the drain.
- Run at least two replicas of each critical workload.
- Configure surge settings (`maxSurge`) for each node pool. Make sure that you have the virtual machine quota and subnet IP addresses for the surge nodes.
- Keep cluster extensions on auto-upgrade. Don't set `--auto-upgrade-minor-version false` unless you have a process to update the extension. For more information, see [Cluster extensions](./cluster-extensions.md).

### 5. Remove unused vulnerable images with Image Cleaner

Enable [Image Cleaner](./image-cleaner.md) on AKS Standard to remove unused container images with vulnerabilities from Linux nodes.
Use a 24-hour cleanup interval to limit how long these images remain on your nodes.
The minimum interval is 24 hours; the Azure CLI default is one week.

```azurecli-interactive
az aks update \
  --resource-group <resource-group-name> \
  --name <cluster-name> \
  --enable-image-cleaner \
  --image-cleaner-interval-hours 24
```

AKS Automatic preconfigures Image Cleaner. You don't need a separate enable command.
Image Cleaner doesn't support Windows node pools or AKS virtual nodes.

> [!IMPORTANT]
> Image Cleaner doesn't patch images or remove images that running containers use.
> Rebuild your application images with patched dependencies, then redeploy your workloads.
> Cluster upgrades remain necessary for AKS-managed components.

### Configure upgrades with infrastructure as code

Keep the upgrade settings in your Bicep or Terraform configuration to prevent later deployments from reverting them.
These examples configure AKS Standard with `rapid`, `SecurityPatch`, two weekly maintenance windows, and daily image cleanup.
Use `stable` instead of `rapid` if you prefer minor version N-1.
Use `NodeImage` for clusters that don't support `SecurityPatch`.

The examples cover upgrade settings, not a complete cluster deployment.
Keep your existing identity, network, node pool, and security settings.
For existing resources, review a Bicep what-if or Terraform plan before deployment.
Don't apply a plan that replaces a cluster or changes unrelated settings.

#### Bicep

Add these properties inside the `properties` object of your existing `Microsoft.ContainerService/managedClusters` resource.
If `securityProfile` already exists, merge `imageCleaner` into it without removing other security settings.

```bicep
autoUpgradeProfile: {
  upgradeChannel: 'rapid'
  nodeOSUpgradeChannel: 'SecurityPatch'
}
securityProfile: {
  imageCleaner: {
    enabled: true
    intervalHours: 24
  }
}
```

Add these child resources to the same template.
Replace `aks` with your cluster resource's symbolic name.
Both schedules run weekly from 02:00 to 06:00 UTC, on different days:

```bicep
resource kubernetesMaintenance 'Microsoft.ContainerService/managedClusters/maintenanceConfigurations@2025-01-01' = {
  parent: aks
  name: 'aksManagedAutoUpgradeSchedule'
  properties: {
    maintenanceWindow: {
      schedule: {
        weekly: {
          intervalWeeks: 1
          dayOfWeek: 'Wednesday'
        }
      }
      durationHours: 4
      startTime: '02:00'
      utcOffset: '+00:00'
    }
  }
}

resource nodeMaintenance 'Microsoft.ContainerService/managedClusters/maintenanceConfigurations@2025-01-01' = {
  parent: aks
  name: 'aksManagedNodeOSUpgradeSchedule'
  properties: {
    maintenanceWindow: {
      schedule: {
        weekly: {
          intervalWeeks: 1
          dayOfWeek: 'Tuesday'
        }
      }
      durationHours: 4
      startTime: '02:00'
      utcOffset: '+00:00'
    }
  }
}
```

For the resource schemas, see [Cluster upgrade settings](/azure/templates/microsoft.containerservice/managedclusters#managedclusterautoupgradeprofile) and [Maintenance configurations](/azure/templates/microsoft.containerservice/managedclusters/maintenanceconfigurations).

#### Terraform

Add these arguments and blocks inside your existing `azurerm_kubernetes_cluster` resource.
Use AzureRM provider version 4.0 or later. Version 3.x uses different argument names.
Both schedules match the Bicep example:

```terraform
automatic_upgrade_channel = "rapid"
node_os_upgrade_channel   = "SecurityPatch"

image_cleaner_enabled        = true
image_cleaner_interval_hours = 24

maintenance_window_auto_upgrade {
  frequency   = "Weekly"
  interval    = 1
  duration    = 4
  day_of_week = "Wednesday"
  start_time  = "02:00"
  utc_offset  = "+00:00"
}

maintenance_window_node_os {
  frequency   = "Weekly"
  interval    = 1
  duration    = 4
  day_of_week = "Tuesday"
  start_time  = "02:00"
  utc_offset  = "+00:00"
}
```

Don't pin an older Kubernetes patch version in `kubernetes_version` or the node pool's `orchestrator_version`.
Keep version declarations compatible with automatic upgrades.
Check the plan after AKS upgrades your cluster.
For the provider schema, see [`azurerm_kubernetes_cluster`](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/kubernetes_cluster).

For AKS Automatic, keep `stable`, `NodeImage`, and Image Cleaner enabled in your cluster configuration.
You can use the maintenance window examples to change its schedules.

## Monitor update operations

Automatic updates don't help if they fail without anyone noticing. Use the following controls on every cluster.

### Get notified of every upgrade

- **AKS Communication Manager**: Create alert rules that tell you when an automatic Kubernetes upgrade (`K8sVersionUpgrade`) or node OS upgrade (`NodeOSUpgrade`) is scheduled, starts, completes, or fails. For more information, see [Set up the AKS Communication Manager](./aks-communication-manager.md).
- **Azure Event Grid**: Subscribe to AKS events and send them to your alerting or ticketing system. At a minimum, handle these events:

    | Event | Action |
    | ----- | ------ |
    | `Microsoft.ContainerService.NodePoolRollingFailed` | Investigate and fix the failure. Until you fix it, the node pool doesn't get new security fixes. |
    | `Microsoft.ContainerService.ClusterSupportEnding` | Upgrade the minor version before the support end date. |
    | `Microsoft.ContainerService.ClusterSupportEnded` | Upgrade immediately to avoid a platform-initiated upgrade. |

    For more information, see [Subscribe to AKS events with Azure Event Grid](./quickstart-event-grid.md).

### Verify image cleanup

Check the Image Cleaner configuration:

```azurecli-interactive
az aks show \
  --resource-group <resource-group-name> \
  --name <cluster-name> \
  --query securityProfile.imageCleaner \
  --output json
```

An enabled configuration doesn't prove that cleanup succeeds.
Review the `eraser-aks-` worker logs for completed scans, image removals, and errors.
Workers disappear after cleanup, so retain their logs with Container insights.
Make sure your collection settings include the `kube-system` namespace.
For instructions, see [Review Image Cleaner cleanup logs](./image-cleaner.md#how-to-review-images-were-cleaned-up-by-image-cleaner).

### Review version drift every week

Run the following Azure Resource Graph query every week. It shows the state, versions, and channels of every cluster and node pool in your subscriptions.

```kusto
resources
| where type =~ 'microsoft.containerservice/managedclusters'
| mv-expand pool = properties.agentPoolProfiles
| project
    clusterName = name,
    subscriptionId,
    resourceGroup,
    location,
    clusterState = tostring(properties.provisioningState),
    kubernetesVersion = tostring(properties.currentKubernetesVersion),
    upgradeChannel = tostring(properties.autoUpgradeProfile.upgradeChannel),
    nodeOSChannel = tostring(properties.autoUpgradeProfile.nodeOSUpgradeChannel),
    poolName = tostring(pool.name),
    poolState = tostring(pool.provisioningState),
    osSku = tostring(pool.osSKU),
    nodeImageVersion = tostring(pool.nodeImageVersion)
| order by clusterState asc, kubernetesVersion asc, clusterName asc
```

Look for these problems:

- A `clusterState` or `poolState` value of `Failed`.
- An `upgradeChannel` value of `none` or empty, or a `nodeOSChannel` value of `None` or `Unmanaged`. These values are expected only on fleet members that a Fleet Manager auto-upgrade profile upgrades instead. Make sure that those members match a stage in the profile's update strategy.
- A `kubernetesVersion` value near the end of support. Compare it to the [AKS release calendar](./supported-kubernetes-versions.md#aks-kubernetes-release-calendar-and-upcoming-versions).
- A `nodeImageVersion` value older than the versions in the [release tracker](./release-tracker.md) for the region. The date in the version string, for example `202611.20.0`, shows when AKS built the image. Node image versions are supported for 90 days.

### Fix failed upgrades

When an upgrade fails, AKS keeps the cluster on its current version. The cluster doesn't get security fixes until you fix the cause.

1. Find the error. Use the **Diagnose and solve problems** page for the cluster, the activity log, or `az aks show --query provisioningState`. To find drain failures, run `kubectl get events --all-namespaces --field-selector reason=FailedEviction` or check the error message for the PodDisruptionBudget name.
1. Fix the cause. The most common causes are:
    - A PodDisruptionBudget that blocks the drain.
    - Not enough virtual machine quota or subnet IP addresses for surge nodes.
    - A maintenance window that is too short.
    - Deprecated Kubernetes APIs in use.
1. Run the upgrade again. Use `az aks upgrade` to retry a Kubernetes upgrade, or `az aks nodepool upgrade --node-image-only` to retry a node image upgrade.

For troubleshooting guides, see [Troubleshoot AKS upgrades](/troubleshoot/azure/azure-kubernetes/welcome-azure-kubernetes).

## Orchestrate updates across your fleet

When you have more than one cluster, use [Azure Kubernetes Fleet Manager](/azure/kubernetes-fleet/overview) to control the order of updates. Fleet Manager updates your development and test clusters first, waits, asks for your approval, and then updates production. It uses the same AKS releases, and it honors the maintenance windows on each cluster.

### Recommended fleet structure

1. **Create one Fleet Manager** and join all your AKS clusters as members.
1. **Label every member** by environment and, if needed, by region or ring:

    ```azurecli-interactive
    az fleet member update \
      --resource-group <resource-group-name> \
      --fleet-name <fleet-name> \
      --name <member-name> \
      --labels "env=prod ring=1"
    ```

1. **Create an update strategy** that matches your safe deployment practices. The following example updates `dev`, then `test`, then production in two rings. It waits one day after the `dev` and `test` stages and asks for approval before production.

    ```json
    {
      "stages": [
        {
          "name": "dev",
          "memberSelector": { "byLabel": "env=dev" },
          "maxConcurrency": "50%",
          "afterStageWaitInSeconds": 86400
        },
        {
          "name": "test",
          "memberSelector": { "byLabel": "env=test" },
          "maxConcurrency": "50%",
          "afterStageWaitInSeconds": 86400
        },
        {
          "name": "prod-ring-1",
          "memberSelector": { "byLabel": "env=prod,ring=1" },
          "maxConcurrency": "1",
          "beforeGates": [ { "displayName": "Approve production", "type": "Approval" } ],
          "afterStageWaitInSeconds": 86400
        },
        {
          "name": "prod-ring-2",
          "memberSelector": { "byLabel": "env=prod,ring=2" },
          "maxConcurrency": "25%"
        }
      ]
    }
    ```

    ```azurecli-interactive
    az fleet updatestrategy create \
      --resource-group <resource-group-name> \
      --fleet-name <fleet-name> \
      --name safe-rollout \
      --stages safe-rollout.json
    ```

1. **Create two auto-upgrade profiles** that use the strategy. One profile upgrades Kubernetes versions. The other applies node OS security patches.

    ```azurecli-interactive
    # Kubernetes versions: use Rapid or Stable, and validate the same node image in every stage.
    az fleet autoupgradeprofile create \
      --resource-group <resource-group-name> \
      --fleet-name <fleet-name> \
      --name kubernetes-upgrades \
      --channel Rapid \
      --node-image-selection Consistent \
      --update-strategy-id <strategy-resource-id>

    # Node OS security patches for Linux nodes.
    az fleet autoupgradeprofile create \
      --resource-group <resource-group-name> \
      --fleet-name <fleet-name> \
      --name node-security-patches \
      --channel SecurityPatch \
      --update-strategy-id <strategy-resource-id>
    ```

    The Fleet `SecurityPatch` channel skips Windows nodes. If your fleet has Windows node pools, add a third profile with the `NodeImage` channel.

1. **Choose what starts each update.** See the next section.

### Choose what starts each update

A member cluster keeps its own AKS auto-upgrade channels after it joins a fleet. When a channel is set on the cluster, AKS can upgrade the cluster in its own maintenance window, separately from the order in your Fleet update strategy. For each update type, choose one of these approaches:

> [!IMPORTANT]
> The strict-order option below applies to AKS Standard. AKS Automatic doesn't allow disabling its preconfigured upgrade channels. Don't assume Fleet gates prevent Automatic's own upgrades.

| Approach | Cluster channels | Result |
| -------- | ---------------- | ------ |
| **Fastest patching** | Keep the channels from [Configure each cluster to stay current](#configure-each-cluster-to-stay-current). | Each cluster gets updates in its own maintenance window. Fleet Manager doesn't control the order. Use update runs for visibility and for on-demand updates. |
| **Strict order** | Set the matching cluster channel to `none` (Kubernetes) or `None` (node OS) on the members that the Fleet auto-upgrade profile covers. | Fleet Manager controls the order, gates, and wait times. Clusters get updates only from the Fleet profile. |

If you choose **strict order**, do these steps:

- Keep the Fleet auto-upgrade profile enabled. Clusters that have no channel and no enabled profile don't get updates.
- Make sure that every member matches a stage in the update strategy. Fleet Manager doesn't update members that the strategy doesn't select.
- Monitor update runs. A failed or stopped run holds back all later stages.
- Keep each cluster on a supported Kubernetes version. If a version goes out of support, AKS can upgrade the cluster directly, outside your strategy and maintenance windows. For more information, see [AKS platform-initiated upgrades](/azure/kubernetes-fleet/concepts-update-orchestration#aks-platform-initiated-upgrades).
- Test the configuration on a nonproduction fleet before you apply it to production.

### Fleet Manager capabilities for safe rollouts

| Capability | Use it to |
| ---------- | --------- |
| **Update stages** | Update environments in sequence, for example `dev` before `prod`. |
| **Update groups and member labels** | Select clusters by label and update groups in a stage in parallel. |
| **Wait time** (`afterStageWaitInSeconds`) | Soak a release in a stage before the next stage starts. |
| **Approval gates** | Pause before or after a stage or group until a person or automation approves. Use `az fleet gate approve` to continue. |
| **Scheduled start gates** | Pause until a specific day and time, for example after a release freeze. |
| **Maximum concurrency** | Limit how many clusters update at the same time in a stage or group. |
| **Maximum allowed failures** (preview) | Choose how many cluster failures a stage or group can tolerate before the run stops. The default is to stop at the first failure. |
| **Consistent node image selection** | Use the same node image version in every stage, so that production gets the image that you tested in earlier stages. Use `Latest` if you prefer the newest image in each region. |
| **Auto-upgrade profile channels** | `Rapid`, `Stable`, or `TargetKubernetesVersion` for Kubernetes versions. `SecurityPatch` or `NodeImage` for node images. |
| **On-demand update runs** | Start an update run immediately, for example for a critical vulnerability. Use `az fleet autoupgradeprofile generate-update-run`. |
| **Skip and restart** | Skip a cluster, group, or stage that has a known problem. Restart a stopped or failed run from the last unprocessed cluster. |

### Monitor fleet update runs

- Check update run status in the Azure portal or with `az fleet updaterun list`. A run with a `Failed` or `Stopped` status doesn't update later stages, so production stays unpatched until you act.
- A member in `Pending` status is waiting for its maintenance window or for the release to reach its region. This status is normal.
- A `Completed` run can still contain failed members when you use maximum allowed failures. Check the status of each member.
- Keep the per-cluster alerts from [Monitor update operations](#monitor-update-operations) on every member cluster.

For more information, see [Update orchestration concepts](/azure/kubernetes-fleet/concepts-update-orchestration) and [Automate upgrades with auto-upgrade profiles](/azure/kubernetes-fleet/update-automation).

## Related content

- [Vulnerability management for AKS](./concepts-vulnerability-management.md)
- [AKS production upgrade strategies](./aks-production-upgrade-strategies.md)
- [Subscribe to AKS security bulletins](./security-bulletins/overview.md)
- [AKS release tracker](./release-tracker.md)
