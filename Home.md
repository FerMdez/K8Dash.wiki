# ⎈ K8Dash - Wiki

**🌐 Idioma:** Español · [English](EN-Home)

[![Sponsor](https://img.shields.io/badge/Sponsor-FerMdez-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/FerMdez)

Bienvenido a la Wiki oficial de **K8Dash**, un dashboard web **moderno, rápido y ligero**
para clusters de Kubernetes: una alternativa al *Kubernetes Dashboard* oficial con una
interfaz mejorada, métricas en tiempo real y un único binario sin dependencias externas.

Esta Wiki está pensada para **cualquier usuario final** que quiera **instalar, configurar y
usar** K8Dash desde cero. No contiene detalles sobre el código fuente ni sobre el desarrollo
interno de la aplicación.

> ℹ️ Esta Wiki se genera y publica **automáticamente** en cada nueva versión, por lo que
> siempre está sincronizada con la versión más reciente de K8Dash.

> 📚 **¿Prefieres una lectura más cómoda?** El mismo contenido está disponible como sitio
> web navegable, con índice lateral y navegación entre páginas:
> **[k8dash.fermdez.net/docs/es](https://k8dash.fermdez.net/docs/es/)**
> (EN: **[k8dash.fermdez.net/docs/en](https://k8dash.fermdez.net/docs/en/)**).

---

## 🚀 Empezar en 1 minuto

Si solo quieres probar K8Dash lo más rápido posible con Docker:

```bash
docker run --rm -p 8080:8080 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  fermdez96/k8dash:latest
```

Abre el navegador en **http://localhost:8080**. ¡Listo!

Para el resto de escenarios (Kubernetes, binario, autenticación, etc.), sigue las guías de abajo.

---

## 📚 Contenido de la Wiki

### Primeros pasos
- 🏁 [Inicio rápido](Inicio-rapido) - la forma más rápida de tener K8Dash funcionando.
- ✨ [Características](Caracteristicas) - todo lo que K8Dash puede hacer.
- ✅ [Requisitos previos](Requisitos-previos) - qué necesitas antes de instalar.

### Métodos de instalación (paso a paso)
- 🐳 [Instalación con Docker](Instalacion-Docker) - la opción recomendada para probar y para escritorio.
- ☸️ [Despliegue en Kubernetes](Instalacion-Kubernetes) - ejecutar K8Dash dentro del cluster.
- 📦 [Ejecución del binario](Instalacion-Binario) - sin Docker, con el ejecutable directamente.
- 🔐 [Verificar la integridad del binario](Verificar-Integridad) - comprobar el checksum SHA-256.

### Configuración y seguridad
- 🎛️ [Configuración del dashboard](Configuracion-Dashboard) - opciones de la interfaz (tema, idioma, notificaciones...).
- ⚙️ [Configuración (variables de entorno)](Configuracion) - puertos, kubeconfig, namespaces...
- 🔒 [Autenticación (login opcional)](Autenticacion) - usuario/contraseña u OIDC/OAuth2, con ejemplos por proveedor.
- 🛡️ [Seguridad](Seguridad) - CORS, cabeceras de seguridad, proxies de confianza, anti-CSRF y duración de sesiones.
- 🌐 [Exposición con Ingress y TLS](Exposicion-Ingress) - publicar el dashboard con HTTPS.
- 🚀 **[Despliegue en producción](Despliegue-Produccion)** - **lista de comprobación** que resume todas las recomendaciones de la Wiki.

### Uso del dashboard
- 🖥️ [Guía de uso del dashboard](Uso-del-Dashboard) - recorrido completo por todas las secciones.
- 🧩 [Acciones interactivas](Acciones-interactivas) - escalar, reiniciar, logs, terminal, port-forward...

### Ayuda
- 🩺 [Solución de problemas](Solucion-de-Problemas) - errores comunes y cómo resolverlos.
- ❓ [Preguntas frecuentes (FAQ)](FAQ) - dudas habituales.

---

## 💖 Apoya el proyecto

K8Dash es un proyecto **gratuito** que desarrollo y mantengo en mi tiempo libre. Si te
resulta útil y quieres ayudar a que siga evolucionando (nuevas funcionalidades, correcciones
y documentación), puedes hacerlo mediante **GitHub Sponsors**:

[![Patrocinar en GitHub](https://img.shields.io/badge/💖%20Patrocinar%20en%20GitHub-FerMdez-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/FerMdez)

¡Cualquier aportación, por pequeña que sea, es enormemente apreciada!

---

## 📝 Licencia

Creative Commons Attribution-NonCommercial-ShareAlike (CC BY-NC-SA).

## ©️ Autor

[Fernando Méndez Torrubiano](https://fermdez.net/)
