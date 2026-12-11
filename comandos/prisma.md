# ⚡ Comandos de Prisma 8 CLI y Data Contracts

> Referencia de comandos CLI para la instalación con PNPM, inicialización interactiva, contratos de datos en TypeScript, flujo profesional de migraciones en entornos de Desarrollo y Producción (`migration plan` + `db migrate`), e inspección del esquema en Prisma 8.

---

## 📑 Índice

- [1. Instalación y Configuración Inicial](#1-instalación-y-configuración-inicial)
- [2. Entorno de Desarrollo (Dev)](#2-entorno-de-desarrollo-dev)
  - [2.1. Primera vez (Setup Inicial y Migración Base)](#21-primera-vez-setup-inicial-y-migración-base)
  - [2.2. Actualizar (Flujo Diario de Modificaciones)](#22-actualizar-flujo-diario-de-modificaciones)
  - [2.3. Resetear o Recrear Base de Datos Local (Desde Cero)](#23-resetear-o-recrear-base-de-datos-local-desde-cero)
- [3. Entorno de Producción (Prod)](#3-entorno-de-producción-prod)
  - [3.1. Primera vez (Setup Inicial en Servidor)](#31-primera-vez-setup-inicial-en-servidor)
  - [3.2. Actualizar (Despliegue de Nuevas Migraciones)](#32-actualizar-despliegue-de-nuevas-migraciones)
- [4. Inspección de Esquema y Semillas (Seed)](#4-inspección-de-esquema-y-semillas-seed)

---

## 1. Instalación y Configuración Inicial

### Instalación de dependencias

```bash
# Instalar Prisma CLI como dependencia de desarrollo
pnpm add -D prisma
```

### Aprobación de binarios nativos en PNPM

> [!IMPORTANT]
> En versiones modernas de PNPM (v10+, incluido v12), los scripts de compilación de dependencias nativas se bloquean por defecto por seguridad arrojando la advertencia `[ERR_PNPM_IGNORED_BUILDS]`.

```bash
# Autorizar scripts de compilación requeridos por Prisma (msgpackr-extract, workerd)
pnpm approve-builds
```

### Inicialización del ORM con Target PostgreSQL

> [!NOTE]
> Durante el asistente interactivo de la CLI, selecciona estas respuestas:
>
> - **How do you want to write your schema?** → `TypeScript (.ts)`
> - **Where should the schema file go?** → `src/prisma/contract.ts`
> - **Also write a .env file from .env.example?** → `No`

```bash
# Inicializar el contrato de Prisma 8 especificando PostgreSQL como motor
pnpm prisma orm init --target postgres
```

> **Estructura generada automáticamente:**
>
> - `src/prisma/contract.ts` (esquema del contrato tipado)
> - `prisma.config.ts` (configuración del runtime)
> - `src/prisma/db.ts` (cliente de base de datos tipado)

---

## 2. Entorno de Desarrollo (Dev)

### 2.1. Primera vez (Setup Inicial y Migración Base)

Para generar la primera migración oficial (`init`) desde un estado limpio y dejar la base de datos local lista y verificada:

```bash
# 1. Compilar src/prisma/contract.ts y generar los artefactos tipados (contract.json y .d.ts)
pnpm prisma contract emit

# 2. Crear el paquete de migración inicial desde un estado vacío (@empty)
pnpm prisma migration plan --from @empty --name "init"

# 3. Aplicar la migración a la base de datos local y fijar el puntero de referencia 'db'
pnpm prisma db migrate --advance-ref db

# 4. Verificar que la base de datos física cumpla exactamente con el contrato emitido
pnpm prisma db verify

# 5. Comprobar que el historial de migraciones esté al día y sin pendientes
pnpm prisma migration status
```

> [!NOTE]
> **Sobre `--advance-ref db`.** El puntero `db` (guardado en `migrations/app/refs/db.json`) es el origen que usa `migration plan` para calcular el siguiente diff. En local, `db migrate` **ya lo avanza por defecto**: solo deja de hacerlo si pasas `--db <url>` o si la CLI detecta CI. Por eso el `--advance-ref db` de este paso es equivalente pero redundante; resulta útil cuando quieres forzarlo explícitamente (por ejemplo, junto a `--db`).

---

### 2.2. Actualizar (Flujo Diario de Modificaciones)

Cada vez que agregues tablas, relaciones o campos en `src/prisma/contract.ts`:

```bash
# 1. Recompilar el contrato tras editar el esquema
pnpm prisma contract emit

# 2. Planificar la migración generando el paquete en disco (parte del puntero 'db')
pnpm prisma migration plan --name "agregar_campo_x"

# Si renombraste un modelo o un campo, usa --rename <viejo>:<nuevo> para conservar los datos:
# pnpm prisma migration plan --rename ModeloViejo:ModeloNuevo --name "renombrar_modelo"
# Formas aceptadas en cada lado: Model | namespace.Model | Model.field | namespace.Model.field
# Si aceptas perder los datos de algo, indícalo con --delete <sujeto>

# 3. Aplicar la migración a la base de datos local (avanza el ref 'db' automáticamente)
pnpm prisma db migrate

# 4. Comprobar que no exista ninguna desalineación
pnpm prisma db verify

# 5. Comprobar que el historial de migraciones esté al día y sin pendientes
pnpm prisma migration status
```

---

### 2.3. Resetear o Recrear Base de Datos Local (Desde Cero)

> [!WARNING]
> En desarrollo puedes vaciar, borrar o recrear la base de datos PostgreSQL local cuantas veces quieras, pero **NUNCA borres la carpeta `migrations/`**, ya que contiene el historial inmutable versionado en Git.

Si borraste y recreaste tu base de datos local en PostgreSQL (o si un compañero clona el proyecto en una máquina limpia):

```bash
# 1. Reaplicar todo el historial de migraciones existentes a la base de datos limpia
pnpm prisma db migrate

# 2. Verificar que la base de datos física cumpla al 100% con el contrato emitido
pnpm prisma db verify

# 3. Comprobar que el historial de migraciones esté al día y sin pendientes
pnpm prisma migration status
```

> [!TIP]
> Si la base local quedó en un estado intermedio que no te interesa conservar (no es el caso de reaplicar el historial, sino de reconciliarla), usa `pnpm prisma db update`: lleva la base al contrato actual sin pasar por las migraciones. Está pensado para bases de desarrollo, staging o preview; se niega a operar sobre una base cuyo _change policy_ permite solo migraciones (es decir, producción).

---

## 3. Entorno de Producción (Prod)

### 3.1. Primera vez (Setup Inicial en Servidor)

#### Opción A: Base de datos en Producción limpia / vacía

Si estás levantando la base de datos de producción desde cero:

```bash
# 1. Ejecutar todo el grafo de migraciones en orden determinista
pnpm prisma db migrate

# 2. Verificar que la estructura física coincida con el contrato
pnpm prisma db verify

# 3. Comprobar que el historial de migraciones esté al día
pnpm prisma migration status
```

#### Opción B: Base de datos en Producción que ya tiene las tablas creadas

Si la base de datos ya contiene las tablas correspondientes al contrato actual:

```bash
# 1. Firmar la base de datos con el hash del contrato actual (no reaplica migraciones)
#    db sign ya avanza el ref 'db' a ese contrato; en CI/despliegue añade --no-advance-ref
pnpm prisma db sign --db "$DATABASE_URL" --no-advance-ref

# 2. Verificar que todo coincida al 100% sin discrepancias
pnpm prisma db verify

# 3. Consultar el estado del historial de migraciones
pnpm prisma migration status
```

> [!NOTE]
> **No hace falta `migration ref set db @contract`.** `db sign` ya avanza el ref `db` al contrato firmado por sí solo (igual que `db migrate`). Además, `migration ref set <nombre> <contrato>` solo acepta como contrato un hash o prefijo, otro nombre de ref, o un nombre/ruta de directorio de migración (o `<dir>^`) — `@contract` no es una referencia válida para ese comando, y el contrato debe ser ya un nodo del grafo en disco.

#### Casos adicionales en producción y CI/CD

- **Base de datos a medio construir (`db init`):** si a la base de producción le **faltan** estructuras del contrato, usa `pnpm prisma db init`. Crea solo lo que falta con operaciones aditivas, se detiene si necesitara un cambio destructivo y firma la base con el contrato resultante (usa `--dry-run` para previsualizar).
- **Comportamiento del ref `db` en CI/CD:** en producción y CI/CD, `pnpm prisma db migrate` **no** avanza el ref `db` cuando la conexión viene por `--db <url>` o cuando detecta entorno CI (`CI`, `GITHUB_ACTIONS`, `BUILD_NUMBER`). Así `refs/db.json` viaja siempre controlado desde desarrollo por Git; añade `--no-advance-ref` si quieres garantizarlo explícitamente.

---

### 3.2. Actualizar (Despliegue de Nuevas Migraciones)

Una vez probados los cambios en desarrollo y tras realizar commit/push de la carpeta `migrations/`:

```bash
# 1. Aplicar las migraciones pendientes en el servidor de producción
pnpm prisma db migrate

# 2. Verificar que la base de datos física cumpla exactamente con el contrato emitido
pnpm prisma db verify

# 3. Consultar el estado y orden de las migraciones ejecutadas
pnpm prisma migration status
```

---

## 4. Inspección de Esquema y Semillas (Seed)

> [!WARNING]
> **Prisma Studio no existe en Prisma 8.** `pnpm prisma studio` falla con `✘ [CLI.V7_COMMAND] prisma studio is a Prisma 7 command and is not available in Prisma 8`. Para explorar los datos usa `db schema` (árbol de solo lectura), un cliente SQL contra PostgreSQL, o una GUI de terceros. Si necesitas Studio específicamente, la CLI de Prisma 7 se instala aparte como `@prisma/prisma7@7` y se invoca con `prisma7 studio`.

```bash
# Inspeccionar el esquema real de la base de datos en vivo (árbol, solo lectura)
pnpm prisma db schema

# Igual, pero en JSON
pnpm prisma db schema --json

# Listar las migraciones en disco por contract space
pnpm prisma migration list

# Ver la topología del grafo de migraciones
pnpm prisma migration graph

# Ver el historial de migraciones ya ejecutadas
pnpm prisma migration log

# Ejecutar el script de siembra (seed) de datos con tsx
pnpm tsx src/prisma/seed.ts
```

> [!NOTE]
> `db schema`, `migration list`, `migration graph` y `migration log` no escriben archivos ni modifican la base de datos.

---

[← Volver al README](../README.md)
