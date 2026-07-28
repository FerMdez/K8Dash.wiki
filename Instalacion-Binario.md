# 📦 Ejecución del binario

**🌐 Idioma:** Español · [English](EN-Installation-Binary)

Si prefieres no usar Docker, puedes ejecutar K8Dash directamente como un **binario
autocontenido**. No tiene dependencias externas: el frontend va embebido dentro del propio
ejecutable.

Se publican tres binarios de Linux en cada release:

- `k8dash` - genérico (arquitectura por defecto).
- `k8dash-amd64` - para procesadores Intel/AMD de 64 bits.
- `k8dash-arm64` - para procesadores ARM de 64 bits (Raspberry Pi, Apple Silicon en Linux, etc.).

---

## Paso 1 - Descargar el binario

Descárgalo desde los *assets* de la última
[GitHub Release](https://github.com/FerMdez/K8Dash/releases):

```bash
# Ejemplo para linux/amd64 (ajusta la versión y la arquitectura que necesites)
curl -LO https://github.com/FerMdez/K8Dash/releases/latest/download/k8dash-amd64
curl -LO https://github.com/FerMdez/K8Dash/releases/latest/download/SHA256SUMS.txt
```

## Paso 2 - Verificar la integridad (recomendado)

Comprueba que el binario descargado no ha sido alterado antes de ejecutarlo:

```bash
sha256sum --ignore-missing -c SHA256SUMS.txt
# Salida esperada:  k8dash-amd64: OK
```

👉 Instrucciones detalladas para Linux, macOS y Windows en
[Verificar la integridad del binario](Verificar-Integridad).

## Paso 3 - Dar permisos de ejecución

```bash
chmod +x k8dash-amd64
```

## Paso 4 - Ejecutar

K8Dash lee la configuración de acceso desde la variable de entorno **`KUBECONFIG`**:

**Linux / macOS:**

```bash
export KUBECONFIG=~/.kube/config
./k8dash-amd64
```

**Windows (PowerShell):**

```powershell
$env:KUBECONFIG = "C:\Users\TuUsuario\.kube\config"
.\k8dash.exe
```

## Paso 5 - Abrir el dashboard

Abre el navegador en **http://localhost:8080**. 🎉

> Si `KUBECONFIG` no está definida, K8Dash intenta usar la configuración *in-cluster* (cuando
> se ejecuta dentro de un pod) y, como último recurso, `~/.kube/config`.

---

## Cambiar el puerto de escucha

Por defecto escucha en el puerto `8080`. Puedes cambiarlo con `K8DASH_ADDR`:

```bash
export K8DASH_ADDR=":9090"
./k8dash-amd64
```

Consulta todas las opciones en [Configuración](Configuracion).

---

## Ejecutar como servicio (systemd, Linux)

Para dejarlo funcionando permanentemente, crea un servicio de systemd en
`/etc/systemd/system/k8dash.service`:

```ini
[Unit]
Description=K8Dash - Dashboard para Kubernetes
After=network.target

[Service]
ExecStart=/opt/k8dash/k8dash-amd64
Environment=KUBECONFIG=/etc/k8dash/kubeconfig
Environment=K8DASH_ADDR=:8080
Restart=on-failure
User=k8dash

[Install]
WantedBy=multi-user.target
```

Después:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now k8dash
sudo systemctl status k8dash
```

---

## Reconstruir la imagen desde el repositorio público (opcional)

El repositorio público incluye un `Dockerfile` que construye una imagen a partir del binario
precompilado, sin necesidad del código fuente:

```bash
git clone https://github.com/FerMdez/K8Dash.git
cd K8Dash

docker build -t k8dash:local .
# O para una arquitectura concreta:
docker build --build-arg BIN=k8dash-amd64 -t k8dash:amd64 .
docker build --build-arg BIN=k8dash-arm64 -t k8dash:arm64 .
```

---

## Siguiente paso

- Ajusta opciones en [Configuración](Configuracion).
- Prepáralo para producción: [🚀 Despliegue en producción](Despliegue-Produccion).
- Aprende a usarlo en la [Guía de uso del dashboard](Uso-del-Dashboard).
