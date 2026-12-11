# 🟢 Comandos de Node.js (FNM, Node LTS y PNPM)

> Referencia para instalar FNM (Fast Node Manager), Node.js LTS y PNPM según las recomendaciones oficiales de Node.js y pnpm, en Linux y Windows, y mantenerlos actualizados.

---

## 📑 Índice

- [1. Instalación en Linux (WSL)](#1-instalación-en-linux-wsl)
- [2. Instalación en Windows](#2-instalación-en-windows)
- [3. Actualización de Node.js](#3-actualización-de-nodejs)
- [4. Actualización de PNPM](#4-actualización-de-pnpm)

---

## 1. Instalación en Linux (WSL)

### Instalar Node.js LTS con FNM (Linux)

```bash
# Instala curl y unzip requeridos por el instalador de FNM
sudo apt install -y curl unzip

# Instala FNM (Node.js recomienda FNM como gestor de versiones)
curl -fsSL https://fnm.vercel.app/install | bash

# Cargar fnm en la terminal actual
source ~/.bashrc

# Instalar y activar la última versión LTS (v26.x.x)
fnm install --use 26
```

### Instalar PNPM (Linux)

```bash
# Instalar PNPM con el script standalone oficial (no requiere Node.js)
curl -fsSL https://get.pnpm.io/install.sh | sh -

# Recargar la terminal para aplicar el PATH de PNPM
source ~/.bashrc

# Verificar las versiones
node --version   # v26.x.x  (LTS activa)
npm --version    # 11.x.x
pnpm --version   # 12.x.x
```

> [!WARNING]
> No instales PNPM con **Corepack**: Node.js dejó de distribuirlo desde la v25 y PNPM lo desaconseja. Usa el script standalone (Linux) o `npm`/`npx get-pnpm` (Windows).

---

## 2. Instalación en Windows

Ejecutar en **PowerShell**.

### Instalar Node.js LTS con FNM (Windows)

```powershell
# Instalar FNM con winget
winget install Schniz.fnm

# Cargar fnm en la sesión actual
fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression

# Instalar y activar la última versión LTS (v26.x.x)
fnm install --use 26
```

### Instalar PNPM (Windows)

```powershell
# En Windows PNPM recomienda npm por el bloqueo de Windows Defender
npm install -g pnpm@latest

# Verificar las versiones
node --version   # v26.x.x  (LTS activa)
npm --version    # 11.x.x
pnpm --version   # 12.x.x
```

> [!NOTE]
> El script standalone de PNPM puede ser bloqueado por Windows Defender, por eso la doc oficial recomienda `npm`. Alternativa: `npx get-pnpm` (requiere Node.js 22.13+).

---

## 3. Actualización de Node.js

FNM no actualiza una versión in situ: instala la nueva y luego la fijas como predeterminada.

```bash
# Instalar la última versión LTS (se suma a las ya instaladas)
fnm install --lts

# Fijarla como la versión predeterminada de nuevas terminales
fnm default lts-latest

# Listar las versiones instaladas y ver cuál está activa
fnm list

# Opcional: eliminar una versión antigua que ya no uses
fnm uninstall <version>
```

> [!TIP]
> `fnm install --lts` crea el alias `lts-latest`; fijarlo con `fnm default` deja las nuevas terminales en la LTS más reciente. Para la última versión (no LTS) usa `fnm install --latest` (alias `latest`).
>
> En servicios de **Systemd** o **PM2** en servidores Linux, apunta al enlace simbólico estable `~/.local/share/fnm/aliases/default/bin/node` en lugar de la ruta temporal `fnm_multishells` devuelta por `which node`.

---

## 4. Actualización de PNPM

```bash
# Actualizar PNPM a la última versión (nunca degrada)
pnpm self-update

# Actualizar a una versión o dist-tag concreto
pnpm self-update 12
pnpm self-update next-12
pnpm self-update 12.6.5
```

> [!NOTE]
> `pnpm self-update` instala la versión resuelta en `PNPM_HOME` y la deja como binario activo. Sin argumento sube a `latest` y nunca degrada.

---

[← Volver al README](../README.md)
