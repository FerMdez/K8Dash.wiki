# 🎛️ Dashboard settings

**🌐 Language:** [Español](Configuracion-Dashboard) · English

Besides the [environment variables](EN-Configuration) (which are set at startup), K8Dash offers
a **Settings** panel inside the interface itself, with preferences you can change on the fly.
You reach it from the **gear icon** in the top bar.

> ℹ️ **Where is each thing stored?**
> - **Interface preferences** (language, theme, density, notifications...) are stored in the
>   **browser** (`localStorage`): they are personal to each user/device.
> - **Security and access** (authentication) is stored on the **server** (a Kubernetes Secret
>   named `k8dash-auth`): it is global for the whole dashboard. See [Authentication](EN-Authentication).

The panel is split into sections. Every option is described below.

---

## 🖊️ Personalisation

| Option | What it does |
|--------|--------------|
| **Language** | Interface language (**Español** / **English**). It is remembered permanently in this browser. |

---

## 🔄 Data and refresh

| Option | What it does |
|--------|--------------|
| **Automatic view refresh** | Refreshes in the background the table or view you are looking at (pods, deployments, nodes...). Enabled by default (every ~10 s). |
| **Pause refresh now** | **Temporarily** stops the refresh without changing the setting. Useful to review a list calmly. It is remembered until you resume it. It requires automatic refresh to be enabled. |

---

## 🎨 Appearance

| Option | What it does |
|--------|--------------|
| **Theme** | **Dark**, **Light** or **follow the operating system**. |
| **Font size** | Base size of the interface text (12-18 px). |
| **Table density** | Spacing of rows and elements: **Compact**, normal or comfortable. |

---

## 🎚️ Behaviour

| Option | What it does |
|--------|--------------|
| **Confirm destructive actions** | Asks for confirmation before **deleting or restarting** resources. It is advisable to leave it enabled. |
| **Remember last view** | When you reopen the dashboard, it shows the last section you were viewing. |
| **Remember namespaces** | Keeps the namespace filter across sessions. |
| **Relative times** | Shows `3m`, `2h`... instead of absolute dates. |

---

## 📊 Content

| Option | What it does |
|--------|--------------|
| **Trend points** | Number of samples drawn in the overview charts (10-100). |
| **Initial log lines** | How many lines to show when opening a pod's logs (50-2000). |

---

## 🔔 Notifications

K8Dash can warn you when a cluster resource becomes unavailable. It requires enabling the
**notification permission** (master switch). It works on Android, Windows, iOS, macOS and Linux
(on iOS/iPadOS, install the app as a [PWA](EN-Dashboard-Guide) first).

### Delivery channels

| Option | What it does |
|--------|--------------|
| **In-app banner** | Shows the alert inside the dashboard (bottom right) while you have it open. Clicking it takes you to the affected resource. |
| **System notifications (Push)** | Shows the alert as an operating system notification, even with the dashboard in the background. Requires browser permission. |

### Which resources to watch

Enable/disable independently the alerts for: **Pods** (CrashLoopBackOff, Error, OOMKilled,
ImagePullBackOff...), **Deployments**, **StatefulSets**, **DaemonSets**, **Services** (with no
endpoints), **Nodes** (NotReady) and **K8Dash updates** (new version available).

### Additional options

| Option | What it does |
|--------|--------------|
| **Notify on recovery** | Also notifies when a resource becomes available again. |
| **Alert monitor frequency** | How often (in seconds) the monitor checks resources in the background (10-300 s). It does not affect the view refresh. |
| **Keep until dismissed (Push)** | The push notification stays visible until you close it. |
| **Silent (Push)** | Push notifications with no sound or vibration. |

---

## 🔒 Security and access

This is where the dashboard's **optional login** is configured (username/password or OIDC).
Given its importance and length, it has its own page:

👉 **[Authentication (optional login)](EN-Authentication)**

> ⚠️ **Manual save.** Unlike the rest of the configuration (which applies instantly),
> **Security and access** changes are **not saved automatically**: because this is a critical
> access configuration, you must edit the fields and press **“Save configuration”** at the end
> of the section to apply them. While there are pending changes, an **“Unsaved changes”** badge
> is shown next to the button. If a save does not apply, the reason (for example, a missing
> **current password**) is shown next to the button itself.
>
> ℹ️ **Multiple replicas.** The access configuration is stored in a Kubernetes Secret
> (`k8dash-auth`) shared by all dashboard replicas. Each pod keeps a short-lived cache and
> refreshes it from the Secret, so a change saved on one pod propagates to the rest within a
> few seconds. After pressing “Save configuration”, the dashboard re-reads the state **forcing
> a refresh**, so you will see the value you just saved even if the load balancer serves you
> from a different replica.

---

## ♻️ Reset

The panel includes a button to **reset all interface preferences** to their default values.
This does **not** affect the Security and access configuration (which lives on the server).

---

## Next steps

- Configure access: [Authentication (optional login)](EN-Authentication).
- Environment variables (startup): [Configuration](EN-Configuration).
