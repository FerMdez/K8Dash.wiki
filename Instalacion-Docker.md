# 🐳 Instalación con Docker

**🌐 Idioma:** Español · [English](EN-Installation-Docker)

La forma **más rápida y recomendada** de probar K8Dash en tu ordenador o en un servidor. La
imagen oficial es multi-arquitectura (`linux/amd64` + `linux/arm64`) y pesa ~15 MB.

- 📦 Imagen oficial: [`fermdez96/k8dash`](https://hub.docker.com/r/fermdez96/k8dash)

---

## Requisitos

- [Docker](https://docs.docker.com/get-docker/) instalado.
- Un fichero `kubeconfig` válido (ver [Requisitos previos](Requisitos-previos)).

---

## Paso 1 - Descargar la imagen

```bash
docker pull fermdez96/k8dash:latest
```

## Paso 2 - Ejecutar el contenedor

Monta tu `kubeconfig` dentro del contenedor y dile a K8Dash dónde encontrarlo con la variable
`KUBECONFIG`:

**Linux / macOS:**

```bash
docker run --rm -p 8080:8080 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  fermdez96/k8dash:latest
```

**Windows (PowerShell):**

```powershell
docker run --rm -p 8080:8080 `
  -v ${HOME}\.kube\config:/kube/config:ro `
  -e KUBECONFIG=/kube/config `
  fermdez96/k8dash:latest
```

## Paso 3 - Abrir el dashboard

Abre el navegador en **http://localhost:8080**. 🎉

---

## Fijar una versión concreta

Además de `latest`, cada release publica su tag semántico (`vX.Y.Z`). Es una buena práctica
fijar la versión en producción:

```bash
docker pull fermdez96/k8dash:1.36.17
docker run --rm -p 8080:8080 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  fermdez96/k8dash:1.36.17
```

> Consulta la lista de versiones disponibles en
> [Docker Hub](https://hub.docker.com/r/fermdez96/k8dash/tags) o en las
> [Releases de GitHub](https://github.com/FerMdez/K8Dash/releases).

---

## Ejecutar en segundo plano (como servicio)

Para dejarlo corriendo permanentemente y que se reinicie solo:

```bash
docker run -d --name k8dash \
  --restart unless-stopped \
  -p 8080:8080 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  fermdez96/k8dash:latest
```

- Ver logs: `docker logs -f k8dash`
- Detener: `docker stop k8dash`
- Eliminar: `docker rm -f k8dash`

---

## docker-compose

Si prefieres `docker compose`, crea un fichero `docker-compose.yml`:

```yaml
services:
  k8dash:
    image: fermdez96/k8dash:latest
    container_name: k8dash
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      KUBECONFIG: /kube/config
    volumes:
      - ${HOME}/.kube/config:/kube/config:ro
```

Y arráncalo con:

```bash
docker compose up -d
```

---

## Notas importantes

> ⚠️ **Cluster local (kind/minikube):** si tu API server es accesible vía `127.0.0.1`, el
> contenedor no podrá alcanzarlo con la red por defecto. En Linux añade `--network host`
> (y elimina `-p 8080:8080`). En Docker Desktop, usa `host.docker.internal` en tu kubeconfig.

> 🔒 Si vas a exponer el dashboard más allá de tu equipo, activa la
> [autenticación](Autenticacion) y sírvelo tras [HTTPS](Exposicion-Ingress).

> 🚀 Para un uso **en producción**, sigue la lista de comprobación de
> [Despliegue en producción](Despliegue-Produccion): fijar la versión, endurecer el contenedor
> con variables de entorno y publicarlo tras TLS.

---

## Siguiente paso

- Personaliza el comportamiento en [Configuración](Configuracion).
- Prepáralo para producción: [🚀 Despliegue en producción](Despliegue-Produccion).
- Aprende a usarlo en la [Guía de uso del dashboard](Uso-del-Dashboard).
- ¿Problemas? Consulta [Solución de problemas](Solucion-de-Problemas).
