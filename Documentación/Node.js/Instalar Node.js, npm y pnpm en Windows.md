# Instalar Node.js, npm y pnpm en Windows (desde Warp)

Guía paso a paso para instalar todo desde la terminal **Warp** en Windows, entender la diferencia entre **npm** y **pnpm** y usarlos en un proyecto.

> Warp en Windows usa **PowerShell** por defecto. Todos los comandos de instalación de esta guía son de PowerShell.

Ver también: [[Comandos Windows]] · [[Configurar varias cuentas de GitHub]]

---

## ¿Qué es cada cosa?

| Herramienta | Qué es |
|---|---|
| **Node.js** | Permite ejecutar JavaScript fuera del navegador. Lo usan Vite, React, ESLint, los tests, etc. |
| **npm** | El gestor de paquetes que **viene con Node.js**. Instala librerías y ejecuta scripts. |
| **pnpm** | Otro gestor de paquetes, compatible con npm, pero **más rápido** y que **ocupa menos espacio**. Se instala aparte. |

> Instalando Node.js ya tienes npm. pnpm es opcional, pero muy recomendable.

---

## Paso 1: Instalar Node.js (incluye npm)

Usa **winget**, el instalador de programas que trae Windows:

```powershell
# Comprobar que winget está disponible
winget --version

# Instalar la versión LTS de Node.js (la estable, recomendada)
winget install OpenJS.NodeJS.LTS
```

> **LTS** (Long Term Support) es la versión estable con soporte a largo plazo. Úsala salvo que un proyecto pida otra.

### Cerrar y abrir Warp de nuevo ⚠️

Después de instalar, **cierra Warp por completo y vuelve a abrirlo**. Una terminal que ya estaba abierta no ve los programas recién instalados y daría errores como `node: command not found`.

> Pasa lo mismo con VS Code y otros editores. Si un hook de Git (Husky) dice `pnpm: command not found`, casi siempre es porque el editor se abrió antes de instalar.

### Comprobar la instalación

```powershell
node -v    # p. ej. v24.x.x
npm -v     # p. ej. 11.x.x
```

### Si PowerShell bloquea `npm`

Si al ejecutar `npm` aparece un error de *"la ejecución de scripts está deshabilitada en este sistema"*, permite los scripts locales (solo hace falta una vez):

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

---

## Paso 2: Instalar pnpm

Hay varias formas. Elige **una**.

### Opción A: script oficial (recomendada)

```powershell
Invoke-WebRequest https://get.pnpm.io/install.ps1 -UseBasicParsing | Invoke-Expression
```

- Instala pnpm en `C:\Users\<usuario>\AppData\Local\pnpm` y lo añade al PATH.
- No depende de npm, y pnpm se puede actualizar solo con `pnpm self-update`.

### Opción B: con winget

```powershell
winget install pnpm.pnpm
```

### Opción C: con npm

```powershell
npm install -g pnpm
```

> No mezcles métodos. Si instalas pnpm de dos formas, puedes acabar con dos versiones distintas y no saber cuál se está usando.

### Cerrar y abrir Warp de nuevo, y comprobar

```powershell
pnpm -v
```

Para ver **desde qué ruta** se está ejecutando cada herramienta:

```powershell
(Get-Command node).Source
(Get-Command pnpm).Source
```

---

## Diferencias entre npm y pnpm

### Cómo guardan los paquetes

- **npm** copia cada librería dentro de la carpeta `node_modules` de **cada proyecto**. Si 10 proyectos usan React, tienes 10 copias de React en el disco.
- **pnpm** guarda cada versión de una librería **una sola vez** en un almacén global (*store*) y la enlaza a cada proyecto. Con 10 proyectos que usan React, hay 1 sola copia.

```
npm:   proyecto1/node_modules/react   (copia)
       proyecto2/node_modules/react   (copia)

pnpm:  ~/.pnpm-store/react@19   ← una sola copia
         ↑ enlace           ↑ enlace
       proyecto1         proyecto2
```

### Comparativa

| | npm | pnpm |
|---|---|---|
| Viene con Node.js | ✅ Sí | ❌ Se instala aparte |
| Velocidad | Normal | Más rápido |
| Espacio en disco | Una copia por proyecto | Una copia compartida |
| Dependencias "fantasma" | Permite usar paquetes que no están en tu `package.json` | **No lo permite**: solo puedes importar lo que has declarado |
| Archivo de bloqueo | `package-lock.json` | `pnpm-lock.yaml` |
| Ejecutar un paquete sin instalarlo | `npx paquete` | `pnpm dlx paquete` |
| Monorepos (varios proyectos en un repo) | Workspaces básicos | Workspaces muy completos (`pnpm-workspace.yaml`) |

> **Dependencias "fantasma":** con npm, si instalas A y A usa B, tu código puede importar B aunque no esté en tu `package.json`. Funciona... hasta que A deja de usar B y tu proyecto se rompe. pnpm evita ese problema.

### ¿Cuál uso?

- **El proyecto ya tiene `pnpm-lock.yaml`** → usa **pnpm**.
- **El proyecto ya tiene `package-lock.json`** → usa **npm**.
- **Proyecto nuevo** → **pnpm** es la opción más recomendable.

> ⚠️ **En un mismo proyecto usa siempre el mismo gestor.** Si mezclas los dos, se crean dos archivos de bloqueo distintos y pueden acabar instaladas versiones diferentes.

---

## Usarlos en un proyecto

### Crear un proyecto nuevo

```powershell
mkdir mi-proyecto
cd mi-proyecto

npm init -y      # con npm
pnpm init        # con pnpm
```

Así se crea el `package.json`, el archivo que describe el proyecto: su nombre, sus dependencias y sus scripts.

O crea directamente un proyecto con plantilla (por ejemplo, React + TypeScript con Vite):

```powershell
npm create vite@latest mi-app -- --template react-ts
pnpm create vite mi-app --template react-ts
```

### Instalar las dependencias de un proyecto que ya existe

Al clonar un repo, la carpeta `node_modules` no viene incluida. Para instalarla:

```powershell
npm install
pnpm install
```

### Tabla de comandos equivalentes

| Acción | npm | pnpm |
|---|---|---|
| Instalar todas las dependencias | `npm install` | `pnpm install` |
| Añadir una librería | `npm install axios` | `pnpm add axios` |
| Añadir una librería de desarrollo (tests, linters...) | `npm install -D vitest` | `pnpm add -D vitest` |
| Quitar una librería | `npm uninstall axios` | `pnpm remove axios` |
| Actualizar las librerías | `npm update` | `pnpm update` |
| Ejecutar un script del `package.json` | `npm run dev` | `pnpm dev` (o `pnpm run dev`) |
| Ejecutar los tests | `npm test` | `pnpm test` |
| Ejecutar un paquete sin instalarlo | `npx create-vite` | `pnpm dlx create-vite` |
| Ver las librerías desactualizadas | `npm outdated` | `pnpm outdated` |
| Instalar una herramienta global | `npm install -g paquete` | `pnpm add -g paquete` |

### Dependencias normales y de desarrollo

- **`dependencies`**: lo que la app necesita para funcionar (React, axios...).
- **`devDependencies`** (`-D`): lo que solo hace falta para desarrollar (Vitest, ESLint, Prettier, TypeScript...).

### Scripts

En `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "test": "vitest",
    "lint": "eslint ."
  }
}
```

Se ejecutan con `pnpm dev`, `pnpm build`, `pnpm test`... (con npm, `npm run dev`, etc.).

### Fijar el gestor de paquetes del proyecto (recomendado)

Añade esto al `package.json` para que quede claro qué gestor usa el proyecto, y en qué versión:

```json
{
  "packageManager": "pnpm@<versión>"
}
```

> Pon la versión que te dé `pnpm -v`.

### Pasar un proyecto de npm a pnpm

```powershell
pnpm import              # crea pnpm-lock.yaml a partir del package-lock.json
Remove-Item package-lock.json
Remove-Item -Recurse -Force node_modules
pnpm install
```

---

## Qué se sube a Git y qué no

| Archivo | ¿Se sube a Git? |
|---|---|
| `package.json` | ✅ Sí |
| `pnpm-lock.yaml` / `package-lock.json` | ✅ **Sí**: así todo el equipo instala exactamente las mismas versiones |
| `node_modules/` | ❌ **No**: añádelo al `.gitignore` |

```gitignore
node_modules/
```

---

## Problemas típicos

| Problema | Solución |
|---|---|
| `node`, `npm` o `pnpm`: *command not found* / *no se reconoce como comando* | Cierra y abre de nuevo Warp (o VS Code) después de instalar |
| *La ejecución de scripts está deshabilitada* | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| Un hook de Husky dice `pnpm: command not found` | El editor se abrió antes de instalar pnpm. Reinícialo por completo |
| Error al importar un paquete con pnpm que con npm funcionaba | Es una dependencia "fantasma": añádela con `pnpm add paquete` |
| pnpm avisa de que ignora los *build scripts* de algún paquete | pnpm bloquea por seguridad los scripts de instalación. Si te fías del paquete, ejecuta `pnpm approve-builds` |
| Hay a la vez `package-lock.json` y `pnpm-lock.yaml` | Elige un gestor y borra el archivo de bloqueo del otro |
| Algo raro con las dependencias | Borra `node_modules` y vuelve a ejecutar `pnpm install` |
