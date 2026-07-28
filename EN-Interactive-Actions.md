# 🧩 Interactive actions

**🌐 Language:** [Español](Acciones-interactivas) · English

Besides **viewing** resources, K8Dash lets you **operate** them straight from the browser. Every
action honours the permissions (RBAC) of the kubeconfig or ServiceAccount the dashboard runs
with: if you do not have permission for an operation, you will not be able to perform it.

> ⚠️ Many of these actions **modify the cluster** (scale, restart, delete, edit). Use them
> carefully, especially in production.

---

## Pods

- **View logs** in real time (with container selection and timestamps).
- **Open an interactive terminal** inside the container.
- **Delete** the pod.

### Real-time logs

From a pod, open the **logs** view. They are streamed live over WebSocket. You can choose the
container (if the pod has several) and show the *timestamps*.

There are also **aggregated logs** for a whole workload (all the pods of a Deployment or
StatefulSet at once), with the option to **stream** or **download** them in a single file.

### Interactive terminal

Open a **terminal** (`kubectl exec`) into the pod's container, with a custom VT100/ANSI emulator
(colours, cursor, resizing) and a real TTY experience. Ideal for debugging without leaving the
browser.

---

## Deployments and StatefulSets

- **Scale:** change the number of replicas.
- **Restart (rolling restart):** restart the pods in a controlled way, with no downtime.
- **View aggregated logs** of all their pods.
- **Delete.**

## DaemonSets

- **Restart** and **delete.**

## ReplicaSets

- **Scale** and **delete.**
- **Bulk prune:** delete in one go the old/unused ReplicaSets left behind by rolling updates.

## Jobs and CronJobs

- **Jobs:** delete.
- **CronJobs:** suspend/resume, **trigger** a run manually and delete. The **next run** computed
  from the cron expression is displayed.

## PodDisruptionBudgets

- **Delete**, with a view of the policy (minAvailable/maxUnavailable), healthy/desired pods,
  allowed disruptions and health status.

---

## Secrets

- In the **list** only metadata is shown (type and number of keys): values are never exposed by
  default.
- When you open a specific Secret you can **view and edit its values** in real time.

> Editing Secrets is a **write operation** that requires the matching RBAC permissions.

---

## YAML manifest editor

From the detail panel of almost any resource (including CRDs) you can:

1. **View** the complete YAML manifest.
2. **Edit it** in the built-in editor.
3. **Save** the changes, with **optimistic concurrency control**: if somebody modified the
   resource while you were editing, K8Dash warns you so you do not overwrite others' changes.
4. **Reload** the manifest from the cluster.

---

## Helm v3 release management

For the Helm releases installed in the cluster you can:

- **List** and **inspect** them: values, manifest, notes, history and resources.
- **Rollback** to a previous revision.
- **Uninstall** completely.

---

## Built-in port forwarding

Forward a port of a **pod** or **service** to your browser through the dashboard itself. It works
in any deployment (on-premise, Docker or inside the cluster with several replicas behind a load
balancer). It offers two modes:

- **HTTP/WebSocket proxy:** for web applications. It opens the target application directly in the
  browser under the proxy prefix.
- **Raw TCP tunnel (WebSocket):** for **non-HTTP** protocols (databases, Redis, gRPC...), usable
  with a client that speaks that WebSocket.

### How to create a forward

1. Go to the **Port forwarding** section (or from a pod/service detail view).
2. State the **resource**, the target **port** and the mode (HTTP or TCP).
3. Create the session: it will appear in the list of active sessions.
4. Open it (HTTP proxy) or connect to it (TCP tunnel). **Stop** the session when you are done.

> ⚠️ Port-forward, the terminal and the Helm actions (rollback/uninstall) allow direct
> interaction with the workloads: grant them only to trusted operators.

---

## Namespaces

- **Delete** an entire namespace (with care!).

---

## Something not responding?

See [Troubleshooting](EN-Troubleshooting).
