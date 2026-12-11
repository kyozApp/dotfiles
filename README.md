# dotfiles · Windows 11 + WSL2 Ubuntu 26.04 LTS

> Entorno de desarrollo moderno, configuraciones listas para copiar y catálogo personal de comandos operativos.
>
> **Stack:** WSL2 Mirrored · Ubuntu 26.04 LTS · FNM + Node.js 26 LTS + PNPM 12 · Podman 5 Rootless · PostgreSQL 18 · Prisma 8 · Zed  
> **Última actualización:** 11/12/2026

---

## Instalación desde Cero

¿Equipo recién formateado o nueva instancia de WSL2? Sigue la guía lineal completa (Pasos 0–7 + verificación):

- [🚀 **Guía de Instalación Completa (Windows 11 + WSL2 + Zed)**](instalacion.md)

---

## Configuraciones Listas

| Archivo                                          | Destino                    | Propósito                                                                        |
| :----------------------------------------------- | :------------------------- | :------------------------------------------------------------------------------- |
| [`windows/.wslconfig`](windows/.wslconfig)       | `%USERPROFILE%\.wslconfig` | Red `mirrored`, DNS tunneling y proxy automático para WSL2                       |
| [`services/compose.yaml`](services/compose.yaml) | `~/services/compose.yaml`  | Stack local compartido: PostgreSQL 18 (`dev_pg`), Gotenberg 8.36 y Mailpit v1.30 |
| [`zed/settings.json`](zed/settings.json)         | Zed → _Open Settings File_ | Configuración global de Zed (extensiones, UI, tema y formateadores)              |

---

## Guías y Comandos

### Entorno Local y Sistema

| Guía                                                               | Contenido principal                                                            |
| :----------------------------------------------------------------- | :----------------------------------------------------------------------------- |
| [🪟 WSL2 en Windows](comandos/wsl.md)                              | Motor WSL2, instancias, apagado y copias de seguridad `.tar`                   |
| [🟠 Ubuntu 26 en WSL2](comandos/ubuntu-26.md)                      | Limpieza `apt`, `wsl.conf`, `systemd`, monitoreo de puertos y llaves SSH       |
| [🔑 Acceso SSH a WSL2 en Red Local](comandos/ssh-wsl-red-local.md) | OpenSSH con puerto dedicado, firewall de Windows y transferencia `scp`/`rsync` |
| [🐙 Git y GitHub CLI](comandos/git.md)                             | Configuración global, repositorios con `gh`, flujo `main`/ramas y `stash`      |
| [🟢 Node.js (FNM, Node 26 y PNPM 12)](comandos/node.md)            | Instalación y actualización en Linux/WSL y Windows                             |
| [🦭 Podman y Podman Compose](comandos/podman.md)                   | Rootless, `linger`, `containers.conf`, contenedores, imágenes y volúmenes      |

### Desarrollo, Datos y Despliegue VPS

| Guía                                                                           | Contenido principal                                                              |
| :----------------------------------------------------------------------------- | :------------------------------------------------------------------------------- |
| [🗄️ Base de Datos (PostgreSQL)](comandos/base-de-datos.md)                     | `psql`, usuarios/roles, respaldos `.sql`/`.dump` y migración de `ENUM`           |
| [⚡ Prisma 8 CLI y Data Contracts](comandos/prisma.md)                         | Contratos en TypeScript, `migration plan`, `db migrate`, `db verify` y `db sign` |
| [🔒 Caddy (Proxy Inverso y HTTPS)](comandos/caddy.md)                          | Instalación DEB822, SSL automático y plantillas `Caddyfile`                      |
| [⚙️ PM2 (Gestor de Procesos)](comandos/pm2.md)                                 | `pm2-logrotate`, `systemd` con ruta estable de Node y `ecosystem.config.cjs`     |
| [🚀 Despliegue en VPS (Systemd y Rsync)](comandos/despliegue-vps-systemctl.md) | Sincronización segura, unidades `.service` con Cgroups v2 y `journalctl`         |
