# 🟢 Comandos de Node.js y PNPM 12

> Referencia para instalar y mantener actualizados PNPM 12 y Node.js LTS: usando **`pnpm runtime`** en Linux/WSL (una sola herramienta, sin FNM) y **FNM + `npx get-pnpm`** en Windows.

---

## 📑 Índice

- [1. Instalación en Linux (WSL y Servidores)](#1-instalación-en-linux-wsl-y-servidores)
- [2. Instalación en Windows](#2-instalación-en-windows)
- [3. Actualización de Node.js](#3-actualización-de-nodejs)
- [4. Actualización de PNPM](#4-actualización-de-pnpm)

---

## 1. Instalación en Linux (WSL y Servidores)

### Instalar PNPM 12 y Node.js LTS con `pnpm runtime`

```bash
# Instalar curl si no está presente
sudo apt install -y curl

# Instalar PNPM 12 con el script standalone oficial (no requiere Node.js)
curl -fsSL https://get.pnpm.io | sh -

# Recargar la terminal para aplicar PNPM_HOME y PATH
source ~/.bashrc

# Instalar Node.js 26 LTS globalmente gestionado por PNPM
pnpm runtime set node 26 -g

# Opcional: instalar npm y npx (pnpm runtime solo instala el binario node)
pnpm add -g npm

# Verificar las versiones
pnpm --version   # 12.x.x
node --version   # v26.x.x  (LTS activa)
npm --version    # 11.x.x
```

> [!TIP]
> Desde **pnpm 12.7+**, el comando `node` gestionado por `pnpm runtime` es _project-aware_: detecta automáticamente `devEngines.runtime` en `package.json`, `.node-version` y `.nvmrc` sin hooks en `.bashrc`, y mantiene una ruta fija en `~/.local/share/pnpm/bin/node` (ideal para **PM2** y **Systemd**). También permite instalar `deno` o `bun` con `pnpm runtime set <runtime> <version> -g`.
> [!WARNING]
> No instales PNPM con **Corepack**: Node.js dejó de distribuirlo desde la v25 y PNPM lo desaconseja. Usa el script standalone en Linux/WSL o `npx get-pnpm` en Windows.

---

## 2. Instalación en Windows

Ejecutar en **PowerShell**. En Windows se usa **FNM + `npx get-pnpm`** porque es el método recomendado oficialmente por PNPM para evitar bloqueos de Windows Defender con el instalador de PowerShell.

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
# Recomendado oficial en Windows (instala el binario standalone en PNPM_HOME; requiere Node.js 22.13+)
npx get-pnpm

# Verificar las versiones (abrir una nueva terminal para aplicar el PATH de PNPM)
node --version   # v26.x.x  (LTS activa)
npm --version    # 11.x.x
pnpm --version   # 12.x.x
```

> [!NOTE]
> `npx get-pnpm` instala el binario nativo independiente en `PNPM_HOME`, por lo que no se pierde al cambiar o actualizar de versión de Node.js con FNM. Si prefieres otras opciones: `npm install -g pnpm@latest` (Node.js 18+) o el script de PowerShell `irm https://get.pnpm.io/ps1 | iex` (puede ser bloqueado por Windows Defender).

---

## 3. Actualización de Node.js

### En Linux / WSL (`pnpm runtime`)

```bash
# Actualizar el Node.js global a la última versión LTS disponible
pnpm runtime set node lts -g

# O fijar una versión mayor específica
pnpm runtime set node 26 -g

# Opcional: desvincular el Node.js global gestionado por PNPM
pnpm runtime unset node -g
```

> [!NOTE]
> `pnpm runtime` descarga y enlaza la versión activa dentro de `~/.local/share/pnpm/bin/node`. Los archivos antiguos en el store se limpian con `pnpm store prune`.

### En Windows (FNM)

FNM no actualiza una versión in situ: instala la nueva y luego la fijas como predeterminada.

```powershell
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
> `pnpm self-update` instala la versión resuelta en `PNPM_HOME` y la deja como binario activo (requiere pnpm v11.10.0+ para actualizar directo a v12). Sin argumento sube a `latest` y nunca degrada. Dentro de un proyecto con el campo `packageManager` en `package.json`, solo actualiza ese pin en lugar de la instalación global.

---

[← Volver al README](../README.md)
