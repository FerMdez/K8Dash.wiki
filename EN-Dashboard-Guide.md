# 🖥️ Dashboard user guide

**🌐 Language:** [Español](Uso-del-Dashboard) · English

A tour of the K8Dash interface. It assumes you already have it running (if not, start with the
[Quick start](EN-Quick-Start)).

---

## The interface at a glance

- **Top bar:** global **namespace** selector, search box, **light/dark theme** toggle,
  **language** picker (Spanish/English) and access to **Settings** (gear icon). Every option in
  the panel is detailed in [Dashboard settings](EN-Dashboard-Settings).
- **Sidebar:** navigation by resource category. On mobile it becomes a sliding panel.
- **Main area:** resource tables with search, filtering and column sorting.
- **Detail panel (drawer):** clicking a resource opens it on the right with all its information.

> Data is **auto-refreshed every 10 seconds**. You can also use the search box to filter any
> table instantly.

---

## First contact: the welcome screen

The **first time** you open K8Dash, a welcome screen appears to **choose the language**. Your
choice is saved in the browser; you can change it later from the top bar.

---

## Namespace selector

At the top you have the **namespace selector**. It affects every namespaced resource view (pods,
deployments, services, etc.). Choose *all* to see the whole cluster or a specific namespace to
focus on it.

---

## Cluster overview

The home page shows:

- **Metric cards:** real **CPU and memory** usage (requires `metrics-server`), number of nodes,
  pods and a count of every workload.
- **Trend charts** of CPU, memory and pods over time.
- **Node status** of the cluster.

> If you do not see the CPU/memory metrics, `metrics-server` is probably missing from the
> cluster. The rest of the dashboard works the same. See [Prerequisites](EN-Prerequisites).

---

## Resource navigation

The sidebar groups resources into categories:

### General
- **Nodes:** capacity, status and detail of each node.
- **Events:** recent cluster events.

### Workloads
- **Pods, Deployments, StatefulSets, DaemonSets, ReplicaSets, Jobs, CronJobs** and
  **PodDisruptionBudgets.**

### Network
- **Services, Ingresses, Endpoints, Gateways and GatewayClasses** (Gateway API).

### Configuration and storage
- **ConfigMaps, Secrets, PersistentVolumes, PVCs, StorageClasses** and
  **HorizontalPodAutoscalers.**

### Access (RBAC)
- **ServiceAccounts, Roles, RoleBindings, ClusterRoles** and **ClusterRoleBindings.**

### Helm
- Helm v3 **releases** installed in the cluster.

In every table you can **search**, **sort by column** and click a row to open its **detail
panel**.

---

## Contextual warnings

Recent *Warning* events are **grouped per object** and shown as badges in the pods and workloads
tables, so you can spot problems at a glance without opening each resource.

---

## Detail panel

When you open a resource you will see, depending on its type:

- Metadata, *labels* and *annotations*.
- **Related events** and **related pods**.
- Conditions and status.
- Type-specific details (Gateway listeners/routes, HPA metrics, PDB policy, etc.).
- A button to **view/edit the resource's YAML manifest**.

---

## Viewing the YAML of any resource

From the detail panel you can **view and edit the YAML manifest** in real time, even for CRDs.
Changes are saved with optimistic concurrency control (it warns you if somebody modified it
while you were editing). Read more in [Interactive actions](EN-Interactive-Actions).

---

## Installing as an app (PWA)

K8Dash is an **installable PWA**. In supported browsers you will see a button/prompt to install
it as an application on Windows, macOS, Linux, Android or iOS, with its own icon and full-screen
behaviour.

---

## Checking for a new version

In the **"Information"** section you will find the project metadata and an **automatic check for
new versions**. It tells you whether an update is available and shows the relevant changes of
that version.

---

## Next steps

- Learn how to operate resources (scale, restart, logs, terminal, port-forward...) in
  [Interactive actions](EN-Interactive-Actions).
