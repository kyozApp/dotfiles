# 🚀 Instalación desde Cero · Windows 11 + WSL2 Ubuntu 26.04 LTS

> Guía lineal para aprovisionar un equipo de desarrollo completo desde cero: fuentes, WSL2 con red mirrored, Ubuntu 26.04 LTS, Git/GitHub CLI, PNPM 12 + Node.js 26 LTS, Podman 5 rootless, servicios locales y Zed.

---

## 📑 Índice

| # | Paso |
| :-: | :--- |
| 0 | [🖥️ Instalar Fuentes](#paso-0-instalar-fuentes) |
| 1 | [⚙️ Plataforma WSL2 y Red](#paso-1-plataforma-wsl2-y-red) |
| 2 | [🐧 Ubuntu 26.04 LTS en WSL2](#paso-2-ubuntu-2604-lts-en-wsl2) |
| 3 | [🐙 GitHub, Git y dotfiles](#paso-3-github-git-y-dotfiles) |
| 4 | [🟢 PNPM 12 y Node.js 26 LTS](#paso-4-pnpm-12-y-nodejs-26-lts) |
| 5 | [🦭 Podman Rootless](#paso-5-podman-rootless) |
| 6 | [🗄️ Servicios de Desarrollo Local](#paso-6-servicios-de-desarrollo-local) |
| 7 | [🟦 Instalar y Configurar Zed](#paso-7-instalar-y-configurar-zed) |
| — | [✅ Verificación Final](#verificación-final) |

---

## Paso 0: Instalar Fuentes

Descarga **0xProto Nerd Font** desde [nerdfonts.com/font-downloads](https://www.nerdfonts.com/font-downloads), descomprime el `.zip` y selecciona los 3 archivos de la variante estándar:

- `0xProtoNerdFont-Regular.ttf`
- `0xProtoNerdFont-Bold.ttf`
- `0xProtoNerdFont-Italic.ttf`

Haz clic derecho sobre los 3 seleccionados → **Instalar** (o **Instalar para todos los usuarios**).

---

## Paso 1: Plataforma WSL2 y Red

### Habilitar WSL2

Abre **Terminal como Administrador** (clic derecho → _Ejecutar como administrador_):

```powershell
wsl --install --no-distribution
Restart-Computer
```

### Configurar red mirrored

Al volver del reinicio:

1. Presiona `Win + R`, escribe `notepad %USERPROFILE%\.wslconfig` y pulsa `Enter` (crea el archivo si te lo solicita).
2. Copia el contenido de [`windows/.wslconfig`](windows/.wslconfig), pégalo y guarda.

> [!NOTE]
> `networkingMode=mirrored` comparte automáticamente todos los puertos de WSL con Windows (`localhost:3000`, `localhost:5432`, `localhost:8025`, etc.) sin reglas de firewall manuales. Más comandos de WSL en [comandos/wsl.md](comandos/wsl.md).

---

## Paso 2: Ubuntu 26.04 LTS en WSL2

### Instalar y abrir la distribución

```powershell
wsl --install -d Ubuntu-26.04 --name <nombre-instancia>
wsl -l -v
wsl -d <nombre-instancia> ~
```

Al primer inicio configura tu usuario y contraseña de Linux (Ubuntu 26.04 activa `systemd=true` automáticamente en `/etc/wsl.conf`).

### Verificar red mirrored y actualizar el sistema

```bash
# Confirmar modo mirrored (salida esperada: mirrored)
wslinfo --networking-mode

# Actualizar paquetes base y limpiar residuales
sudo apt update
sudo apt upgrade -y
sudo apt full-upgrade -y
sudo apt autoremove --purge -y
sudo apt clean
```

### Configurar navegador de Windows para CLI

Para que herramientas como `gh auth login` abran el navegador de Windows automáticamente, edita `~/.bashrc`:

```bash
nano ~/.bashrc
```

Agrega al final del archivo:

```bash
# Navegador de Windows desde WSL
export BROWSER="cmd.exe /c start"
```

Guarda con `Ctrl + O` → `Enter` → `Ctrl + X` y recarga la sesión:

```bash
source ~/.bashrc
```

> [!TIP]
> Para monitoreo, puertos y `wsl.conf` consulta [comandos/ubuntu-26.md](comandos/ubuntu-26.md). Para acceso SSH desde la red local revisa [comandos/ssh-wsl-red-local.md](comandos/ssh-wsl-red-local.md).

---

## Paso 3: GitHub, Git y dotfiles

```bash
# Instalar Git y GitHub CLI
sudo apt install -y git gh

# Autenticar con GitHub (GitHub.com -> HTTPS -> Login with a web browser)
gh auth login
gh auth status

# Configurar identidad y valores globales
git config --global user.name "<tu-usuario>"
git config --global user.email "<tu-correo@ejemplo.com>"
git config --global init.defaultBranch main
git config --global core.autocrlf input

# Clonar este repositorio
mkdir -p ~/proyectos && cd ~/proyectos
gh repo clone kyozApp/dotfiles
```

> [!TIP]
> En `user.email` puedes usar el correo anónimo de GitHub (`ID+usuario@users.noreply.github.com`) para no exponer tu correo personal en commits públicos. Flujos de ramas, PRs y `stash` en [comandos/git.md](comandos/git.md).

---

## Paso 4: PNPM 12 y Node.js 26 LTS

```bash
# Instalar curl si no está disponible
sudo apt install -y curl

# Instalar PNPM 12 standalone (binario nativo, no requiere Node.js)
curl -fsSL https://get.pnpm.io | sh -
source ~/.bashrc

# Instalar Node.js 26 LTS globalmente gestionado por PNPM
pnpm runtime set node 26 -g

# Opcional: instalar npm y npx para herramientas externas o CLIs que los requieran
pnpm add -g npm

# Verificar versiones
pnpm --version && node --version && npm --version
```

> [!TIP]
> Desde **pnpm 12.7+**, el shim global de `node` detecta automáticamente la versión definida en `devEngines.runtime`, `.node-version` o `.nvmrc` sin hooks en `.bashrc` ni gestores adicionales. No instales PNPM con **Corepack** (removido desde Node 25). Para instalación en Windows (con FNM) y actualización de versiones consulta [comandos/node.md](comandos/node.md).

---

## Paso 5: Podman Rootless

```bash
# Instalar Podman y Podman Compose
sudo apt install -y podman podman-compose

# Habilitar socket, reinicio automático y persistencia al cerrar la terminal
systemctl --user enable --now podman.socket
systemctl --user enable --now podman-restart.service
loginctl enable-linger $USER
loginctl show-user $USER | grep Linger

# Probar motor rootless y limpiar imagen de prueba
podman run --rm docker.io/library/hello-world
podman rmi docker.io/library/hello-world
```

> [!TIP]
> Para silenciar el aviso del proveedor externo (`containers.conf`) y administrar contenedores, imágenes y volúmenes, consulta [comandos/podman.md](comandos/podman.md).

---

## Paso 6: Servicios de Desarrollo Local

Suite compartida en [`services/compose.yaml`](services/compose.yaml):

| Servicio | Imagen | Puerto | Propósito |
| :--- | :--- | :---: | :--- |
| `dev_pg` | `postgres:18-alpine` | `5432` | PostgreSQL 18 |
| `gotenberg` | `gotenberg:8.36.0` | `3000` | Generador de PDFs |
| `mailpit` | `mailpit:v1.30` | `1025` `8025` | SMTP local + webmail |

```bash
mkdir -p ~/services
cp ~/proyectos/dotfiles/services/compose.yaml ~/services/compose.yaml
cd ~/services
podman-compose up -d
podman ps
```

> [!TIP]
> Para conectarte a `dev_pg`, crear bases de datos o respaldar con `pg_dump`/`pg_restore`, consulta [comandos/base-de-datos.md](comandos/base-de-datos.md).

---

## Paso 7: Instalar y Configurar Zed

1. Descarga e instala Zed desde [zed.dev/download](https://zed.dev/download).
2. En Zed (Windows), abre **Menu** → **Open Settings File** (`Ctrl + ,`), reemplaza el contenido con [`zed/settings.json`](zed/settings.json) y guarda (`Ctrl + S`).
3. Conecta Zed a WSL: presiona `F1` → `open wsl` → elige tu distribución → **Open Folder** → `/home/<usuario>/proyectos`.

---

## Verificación Final

### Endpoints en el navegador de Windows

| URL | Servicio |
| :--- | :--- |
| [localhost:8025](http://localhost:8025) | Mailpit |
| [localhost:3000/health](http://localhost:3000/health) | Gotenberg |

PostgreSQL queda disponible en `localhost:5432` (usuario `dev_user`, contenedor `dev_pg`).

### Comprobación rápida en WSL

```bash
wslinfo --networking-mode
pnpm --version && node --version && npm --version
podman --version && podman ps
git --version && gh auth status
```

---

[← Volver al README](README.md)
