# 🌐 Exposición con Ingress y TLS

**🌐 Idioma:** Español · [English](EN-Ingress-Exposure)

Cuando despliegas K8Dash [dentro del cluster](Instalacion-Kubernetes), lo habitual es querer
acceder a él con un **dominio propio y HTTPS**, en lugar de usar `port-forward`. Esto se hace
con un recurso `Ingress`.

> 🔒 **Antes de exponerlo**, activa la [autenticación](Autenticacion). No publiques el
> dashboard en Internet sin una capa de acceso.

> 🚀 Si esta exposición es para un entorno **de producción**, repasa antes la lista de
> comprobación completa: **[Despliegue en producción](Despliegue-Produccion)**.

---

## Requisitos

- Un **Ingress Controller** instalado en el cluster (por ejemplo
  [ingress-nginx](https://kubernetes.github.io/ingress-nginx/) o Traefik).
- Un **dominio** apuntando a la IP del Ingress Controller.
- *(Recomendado)* [cert-manager](https://cert-manager.io/) para certificados TLS automáticos
  con Let's Encrypt.

---

## Ejemplo de Ingress (ingress-nginx)

El manifiesto de despliegue incluye un `Ingress` de ejemplo (comentado). A continuación tienes
una versión lista para adaptar:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: k8dash
  namespace: k8dash
  annotations:
    # Timeouts amplios y soporte de WebSocket para logs/eventos y el terminal interactivo.
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
    # (Con cert-manager) emite el certificado automáticamente:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - dashboard.example.com
      secretName: k8dash-tls
  rules:
    - host: dashboard.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: k8dash
                port:
                  number: 80
```

Aplícalo con:

```bash
kubectl apply -f ingress-k8dash.yaml
```

Y accede a **https://dashboard.example.com**.

---

## Puntos clave

> [!IMPORTANT]
> El streaming de logs/eventos y el terminal interactivo usan **WebSockets** (rutas
> `/api/ws/...`). Si el proxy/Ingress no propaga la cabecera *Upgrade* o cierra las conexiones
> ociosas demasiado pronto, verás en el navegador *"WebSocket connection failed"*. Por eso el
> ejemplo incluye timeouts amplios.

- **HTTPS obligatorio en producción:** solo bajo HTTPS la cookie de sesión se marca como
  `Secure`. Si terminas TLS en el Ingress, asegúrate de que reenvía la cabecera
  `X-Forwarded-Proto: https` al backend.
- **Otros controladores (Traefik, HAProxy...):** adapta las *annotations* a tu controlador
  manteniendo los timeouts y el soporte de WebSocket.
- **Declara tu Ingress como proxy de confianza:** define `K8DASH_TRUSTED_PROXIES` con la red
  del controlador para que se respeten las cabeceras `X-Forwarded-*` (ver
  [Seguridad](Seguridad)).
- **Restringe CORS a tu dominio** con `K8DASH_CORS_ORIGINS` una vez tengas el host definitivo.

---

## Alternativa sencilla: `port-forward`

Si solo necesitas acceso puntual, no hace falta Ingress:

```bash
kubectl -n k8dash port-forward svc/k8dash 8080:80
```

Abre **http://localhost:8080**.

---

## Siguiente paso

- Lista de comprobación integral para producción: [🚀 Despliegue en producción](Despliegue-Produccion).
- Endurecer el servidor: [🛡️ Seguridad](Seguridad).
- ¿WebSockets fallando? [🩺 Solución de problemas](Solucion-de-Problemas).
