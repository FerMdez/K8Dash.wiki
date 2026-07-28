# 🏁 Inicio rápido

**🌐 Idioma:** Español · [English](EN-Quick-Start)

Esta guía te lleva de cero a tener **K8Dash funcionando** en pocos minutos. Elige el método
que mejor se adapte a ti; todos los pasos están detallados en sus propias páginas.

---

## Opción A - Docker (recomendada para probar)

Es la forma más rápida de arrancar el dashboard en tu ordenador.

```bash
docker run --rm -p 8080:8080 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  fermdez96/k8dash:latest
```

Abre **http://localhost:8080** en tu navegador.

👉 Guía completa: [Instalación con Docker](Instalacion-Docker)

---

## Opción B - Dentro del cluster de Kubernetes

Ideal para dejar el dashboard permanentemente disponible en tu cluster. Un único manifiesto
crea todo lo necesario (namespace, permisos, deployment y service).

```bash
kubectl apply -f https://raw.githubusercontent.com/FerMdez/K8Dash/main/deploy/kubernetes.yaml
kubectl -n k8dash port-forward svc/k8dash 8080:80
```

Abre **http://localhost:8080**.

👉 Guía completa: [Despliegue en Kubernetes](Instalacion-Kubernetes)

---

## Opción C - Binario (sin Docker)

Descarga el ejecutable desde las [Releases de GitHub](https://github.com/FerMdez/K8Dash/releases)
y ejecútalo apuntando a tu kubeconfig.

```bash
# Linux/macOS
export KUBECONFIG=~/.kube/config
./k8dash
```

Abre **http://localhost:8080**.

👉 Guía completa: [Ejecución del binario](Instalacion-Binario)

---

## ¿Y ahora qué?

- Aprende a moverte por la interfaz en la [Guía de uso del dashboard](Uso-del-Dashboard).
- Activa el [login opcional](Autenticacion) si vas a exponer el dashboard.
- Ajusta puertos y opciones en [Configuración](Configuracion).
- ¿Algo no funciona? Revisa [Solución de problemas](Solucion-de-Problemas).
