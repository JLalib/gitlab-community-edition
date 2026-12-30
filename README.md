# 🦊 GitLab Community Edition: Plataforma DevOps completa

[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/genbyte/gitlab-community-edition)
[![Docker](https://img.shields.io/badge/Docker-Image-2496ED?style=for-the-badge&logo=docker)](https://hub.docker.com/r/gitlab/gitlab-ce)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](https://opensource.org/licenses/MIT)

## 📋 Descripción general

GitLab Community Edition (CE) es una plataforma DevOps de código abierto que integra gestión de repositorios Git, integración y despliegue continuos (CI/CD), revisión de código mediante merge requests, seguimiento de incidencias, tableros de planificación y wikis. El repositorio gitlabhq/gitlabhq en GitHub es un espejo de solo lectura; el desarrollo canónico ocurre en GitLab.com (gitlab-org/gitlab). La edición Community (CE) se distribuye bajo licencia MIT Expat, mientras que las ediciones Enterprise (EE) y JiHu (JH) incluyen funcionalidades adicionales bajo licencias propietarias. GitLab CE permite alojar una instancia completa de control de versiones y automatización en infraestructura propia sin coste de licencia.

## ✨ Características principales

- Gestión de repositorios Git con controles de acceso granulares para mantener el código seguro.
- Revisión de código y merge requests: flujo de trabajo colaborativo con revisiones, discusiones y aprobaciones antes de fusionar cambios.
- CI/CD integrado: pipelines de integración y despliegue continuos para construir, probar y desplegar aplicaciones directamente desde la plataforma.
- Seguimiento de incidencias y planificación: rastreador de issues, tableros tipo Kanban y wikis por proyecto para organizar el trabajo.
- Arquitectura open-core: la mayor parte del código es MIT; los directorios `/ee` y `/jh` contienen código propietario pero con código fuente disponible.

## 📋 Requisitos del sistema

- Sistema operativo: Ubuntu, Debian, CentOS, RHEL u OpenSUSE
- Ruby (MRI) 3.3.10
- Git 2.33 o superior
- Redis 6.0 o superior
- PostgreSQL 16.5 o superior

## 🐳 Instalación

### Instalación con Docker Compose (espejo)

El repositorio incluye un `docker-compose.yml` mínimo que levanta la imagen oficial `gitlab/gitlab-ce:latest`. Esta configuración es básica y no expone puertos, volúmenes ni variables de entorno; para producción se recomienda consultar la documentación oficial de Docker de GitLab.

```yaml
version: "3.6"
services:
  app:
    image: gitlab/gitlab-ce:latest
```

Levantar el servicio:

```bash
docker compose up -d
```

### Instalación recomendada: Paquetes Omnibus

La forma recomendada por el proyecto es utilizar los paquetes Omnibus (Deb/RPM) que incluyen todas las dependencias y servicios configurados.

```bash
# Ejemplo para Debian/Ubuntu
curl -fsSL https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash
sudo apt-get install gitlab-ce

# Configurar y arrancar
sudo gitlab-ctl reconfigure
```

## ⚙️ Configuración

1. Acceso a la interfaz web: la configuración Docker Compose del repositorio no define puertos publicados. En una instalación estándar con Omnibus o la imagen Docker oficial documentada, GitLab expone HTTP en el puerto 80 y HTTPS en el 443. El primer acceso requiere establecer la contraseña del usuario root.
2. Acceso SSH para Git: el servicio SSH para operaciones Git suele escucharse en el puerto 22 (o el configurado en `gitlab.rb` / variables de entorno).
3. Documentación de acceso: consulta la guía oficial de instalación y configuración de red en https://docs.gitlab.com/install/ para ajustar puertos, dominios, certificados TLS y acceso SSH según tu entorno.

## 🚀 Primeros pasos

1. Clona el repositorio o descarga el archivo `docker-compose.yml`.
2. Ejecuta `docker compose up -d` para levantar el contenedor.
3. Accede a la interfaz web de GitLab (por defecto en http://localhost si expones el puerto 80).
4. Establece la contraseña del usuario root en el primer inicio de sesión.
5. Configura tus proyectos, repositorios Git y pipelines de CI/CD según tus necesidades.

## 💡 Casos de uso

- Alojamiento privado de repositorios Git con control de acceso basado en roles.
- Automatización de pipelines de CI/CD para proyectos internos o de cliente.
- Revisión de código colaborativa con merge requests y aprobaciones obligatorias.
- Gestión de incidencias, planificación de sprints y documentación en wikis integradas.
- Migración desde GitHub, Bitbucket u otros proveedores manteniendo historial y metadatos.

## 🔒 Acceso remoto seguro (opcional)

Para acceder de forma segura a tu instancia de GitLab desde fuera de tu red local, se recomienda configurar un túnel VPN, un proxy inverso con TLS (por ejemplo, Nginx Proxy Manager, Traefik o Caddy) o utilizar herramientas como Cloudflare Tunnel. No expongas los puertos de GitLab directamente a Internet sin cifrado ni autenticación adecuada.

## 🛠️ Gestión y mantenimiento

### Actualizaciones de versión

GitLab publica versiones mensuales. El proceso de actualización varía según el método de instalación: paquetes Omnibus, Docker o auto-compilado. Consulta la página de actualización oficial para rutas de upgrade y notas de versión.

```bash
# Omnibus: actualizar paquete y reconfigurar
sudo apt-get update
sudo apt-get install gitlab-ce
sudo gitlab-ctl reconfigure

# Docker: obtener nueva imagen y recrear contenedor
docker compose pull
docker compose up -d
```

### Copias de seguridad

GitLab incluye utilidad de backup integrada que genera un archivo tar con bases de datos, repositorios, adjuntos y configuración.

```bash
# Omnibus
sudo gitlab-backup create

# Docker
docker exec -t container gitlab-backup create
```

### Restauración

La restauración requiere la misma versión de GitLab que generó el backup.

```bash
# Omnibus
sudo gitlab-backup restore BACKUP=timestamp

# Docker
docker exec -t container gitlab-backup restore BACKUP=timestamp
```

### Mantenimiento de la base de datos

PostgreSQL requiere tareas periódicas como vacuum, reindex y monitorización de bloat. GitLab documenta procedimientos específicos para mantenimiento de BD en entornos grandes.

## 📝 Licencia

MIT Expat (CE): https://github.com/gitlabhq/gitlabhq/blob/master/LICENSE

---

> 📖 **Artículo relacionado:** [GitLab Community Edition: Plataforma DevOps completa](https://genbyte.blogspot.com/2026/12/gitlab-community-edition-plataforma.html)