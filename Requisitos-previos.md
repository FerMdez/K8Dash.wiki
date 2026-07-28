# ✅ Requisitos previos

**🌐 Idioma:** Español · [English](EN-Prerequisites)

Antes de instalar K8Dash, comprueba que dispones de lo siguiente. Los requisitos varían
ligeramente según el **método de instalación** elegido.

---

## 1. Un cluster de Kubernetes accesible

K8Dash necesita poder hablar con un cluster de Kubernetes. Puede ser:

- Un cluster real (on-premise, en la nube: EKS, GKE, AKS, DigitalOcean, etc.).
- Un cluster local de desarrollo: [kind](https://kind.sigs.k8s.io/),
  [minikube](https://minikube.sigs.k8s.io/), [k3s](https://k3s.io/), Docker Desktop...

Para comprobar que tienes acceso desde tu máquina:

```bash
kubectl get nodes
```

Si ese comando lista tus nodos, ya tienes acceso al cluster.

---

## 2. Un `kubeconfig` válido (para Docker o binario)

Cuando ejecutas K8Dash **fuera** del cluster (con Docker o el binario), necesita un fichero
`kubeconfig` con las credenciales de acceso. Normalmente está en:

- **Linux/macOS:** `~/.kube/config`
- **Windows:** `C:\Users\TuUsuario\.kube\config`

> ℹ️ Si ejecutas K8Dash **dentro** del cluster (método Kubernetes), **no** necesitas
> kubeconfig: usa automáticamente la identidad del pod (ServiceAccount).

---

## 3. Requisitos según el método de instalación

| Método | Necesitas |
|--------|-----------|
| 🐳 **Docker** | [Docker](https://docs.docker.com/get-docker/) instalado y tu `kubeconfig`. |
| ☸️ **Kubernetes** | `kubectl` configurado con permisos para aplicar manifiestos (crear namespace, RBAC, deployment). |
| 📦 **Binario** | Nada especial: es un ejecutable autocontenido. Solo tu `kubeconfig`. |

---

## 4. (Opcional pero recomendado) `metrics-server`

Para ver el **uso real de CPU y memoria** de nodos y pods, tu cluster debe tener instalado
[`metrics-server`](https://github.com/kubernetes-sigs/metrics-server).

Comprueba si ya lo tienes:

```bash
kubectl get deployment metrics-server -n kube-system
```

Si no está instalado, K8Dash **sigue funcionando** perfectamente: simplemente no mostrará
las métricas de uso de recursos (el resto de funcionalidades no se ven afectadas).

Instalación rápida (si tienes permisos de administrador del cluster):

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

> ⚠️ En clusters locales (kind/minikube) puede que necesites añadir la opción
> `--kubelet-insecure-tls` al `metrics-server`. Consulta su documentación oficial.

---

## 5. Un navegador web moderno

K8Dash es una aplicación web. Funciona en cualquier navegador moderno (Chrome, Edge, Firefox,
Safari) tanto en escritorio como en móvil, y puede **instalarse como PWA**.

---

Cuando cumplas los requisitos de tu método, continúa con la guía correspondiente:
[Docker](Instalacion-Docker) - [Kubernetes](Instalacion-Kubernetes) - [Binario](Instalacion-Binario).
