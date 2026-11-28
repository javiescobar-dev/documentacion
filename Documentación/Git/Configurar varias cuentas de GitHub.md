# Configurar Git con varias cuentas de GitHub

Guía para usar **dos cuentas de GitHub en el mismo ordenador** (por ejemplo, una profesional y otra personal) sin tener que cambiar nada a mano.

**Idea principal:** cada cuenta tiene su propia carpeta. Git mira en qué carpeta está el repositorio y elige solo:
- el **nombre y email** con el que se firman los commits
- la **clave SSH** con la que se hace push

```
C:\Users\<usuario>\Trabajo\   →  cuenta A
C:\Users\<usuario>\Personal\  →  cuenta B
```

> En los ejemplos uso `cuenta-a` y `cuenta-b`. Cámbialos por los nombres que quieras.
> Los comandos son para **Git Bash** (en Windows viene con Git).

Ver también: [[Comandos Git]]

---

## Paso 1: Crear las carpetas

Crea una carpeta para los repos de cada cuenta:

```sh
mkdir -p ~/Trabajo ~/Personal
```

> `~` es tu carpeta de usuario (`C:\Users\<usuario>`).

---

## Paso 2: Crear una clave SSH para cada cuenta

```sh
mkdir -p ~/.ssh
ssh-keygen -t ed25519 -C "email-cuenta-a@ejemplo.com" -f ~/.ssh/id_ed25519_cuenta-a
ssh-keygen -t ed25519 -C "email-cuenta-b@ejemplo.com" -f ~/.ssh/id_ed25519_cuenta-b
```

- Te pedirá una contraseña (passphrase). Puedes dejarla vacía pulsando Enter, aunque es más seguro poner una.
- Cada comando crea dos archivos:
  - `id_ed25519_cuenta-a`: la clave **privada**. **No la compartas nunca.**
  - `id_ed25519_cuenta-a.pub`: la clave **pública**. Es la que se sube a GitHub.

---

## Paso 3: Subir cada clave pública a su cuenta de GitHub

1. Muestra la clave pública y cópiala entera:
   ```sh
   cat ~/.ssh/id_ed25519_cuenta-a.pub
   ```
2. Entra en GitHub **con la cuenta A** y ve a **Settings → SSH and GPG keys → New SSH key**.
3. Ponle un título (por ejemplo, "Portátil"), pega la clave y guarda.
4. Repite los pasos con `id_ed25519_cuenta-b.pub` en la **cuenta B**.

Comprueba que funcionan. Cada comando debe responder `Hi <usuario>! You've successfully authenticated...`:

```sh
ssh -T -i ~/.ssh/id_ed25519_cuenta-a git@github.com
ssh -T -i ~/.ssh/id_ed25519_cuenta-b git@github.com
```

> La primera vez pregunta si confías en `github.com`. Escribe `yes`.

---

## Paso 4: Crear un archivo de configuración por cuenta

Crea el archivo `~/.gitconfig-cuenta-a` con este contenido:

```ini
[user]
	name = Nombre Cuenta A
	email = email-cuenta-a@ejemplo.com
[core]
	sshCommand = ssh -i ~/.ssh/id_ed25519_cuenta-a -o IdentitiesOnly=yes
```

Y el archivo `~/.gitconfig-cuenta-b`:

```ini
[user]
	name = Nombre Cuenta B
	email = email-cuenta-b@ejemplo.com
[core]
	sshCommand = ssh -i ~/.ssh/id_ed25519_cuenta-b -o IdentitiesOnly=yes
```

> `sshCommand` le dice a Git qué clave usar. `IdentitiesOnly=yes` evita que pruebe otras claves por su cuenta.

---

## Paso 5: Decirle a Git qué archivo usar en cada carpeta

```sh
git config --global "includeIf.gitdir/i:C:/Users/<usuario>/Trabajo/.path" "~/.gitconfig-cuenta-a"
git config --global "includeIf.gitdir/i:C:/Users/<usuario>/Personal/.path" "~/.gitconfig-cuenta-b"
```

Importante:
- Usa barras normales `/`, no `\`.
- La ruta tiene que **terminar en `/`**. Así se aplica a todos los repos que haya dentro.
- `gitdir/i` hace que no importen mayúsculas ni minúsculas (útil en Windows).

Tu `~/.gitconfig` quedará más o menos así:

```ini
[includeIf "gitdir/i:C:/Users/<usuario>/Trabajo/"]
	path = ~/.gitconfig-cuenta-a
[includeIf "gitdir/i:C:/Users/<usuario>/Personal/"]
	path = ~/.gitconfig-cuenta-b
```

---

## Paso 6: Ajustes recomendados (opcional)

```sh
# Si un repo está fuera de esas carpetas, Git no deja hacer commit
# en vez de inventarse un nombre o email
git config --global user.useConfigOnly true

# Los repos nuevos empiezan en la rama "main" en vez de "master"
git config --global init.defaultBranch main

# Al hacer pull, aplica tus cambios encima de los del remoto (historial más limpio)
git config --global pull.rebase true
```

En Windows también conviene ejecutar esto **dentro de cada repo**, para que Git no marque como cambiados archivos que solo han cambiado de permisos:

```sh
git config core.filemode false
```

> Si en tu config global tienes `user.name` y `user.email`, bórralos. Si no, en las carpetas que no tengan regla se usarán esos datos:
> ```sh
> git config --global --unset user.name
> git config --global --unset user.email
> ```

---

## Paso 7: Clonar y conectar repos siempre por SSH

Para que se use la clave correcta, la URL del repo tiene que ser **SSH**, no HTTPS:

```sh
# Bien
git clone git@github.com:cuenta-a/mi-repo.git

# Mal: no usa la clave SSH
git clone https://github.com/cuenta-a/mi-repo.git
```

Si un repo ya está conectado por HTTPS, cámbialo así:

```sh
git remote set-url origin git@github.com:cuenta-a/mi-repo.git
```

Para conectar un repo local a un repo nuevo de GitHub:

```sh
git remote add origin git@github.com:cuenta-a/mi-repo.git
```

---

## Paso 8: Comprobar que todo está bien

Entra en un repo de cada carpeta y ejecuta:

```sh
git config user.email    # debe salir el email de esa cuenta
git config --show-origin user.email   # además dice de qué archivo sale
git remote -v            # debe empezar por git@github.com:
```

> Las reglas solo funcionan **dentro de un repositorio** (después de `git clone` o `git init`). En una carpeta vacía no se aplican.

---

## Problemas típicos

| Problema | Solución |
|---|---|
| El commit sale con el email equivocado | El repo no está dentro de la carpeta correcta, o la ruta del Paso 5 no termina en `/` o usa `\` |
| El repo tiene su propio `user.email` y no usa el de la carpeta | Bórralo con `git config --unset user.email` (y lo mismo con `user.name`) |
| `Permission denied (publickey)` | La clave pública no está subida a esa cuenta, o el remoto usa HTTPS (mira el Paso 7) |
| `fatal: no email was given` | El repo está fuera de las carpetas configuradas (lo provoca `useConfigOnly`). Muévelo a una de ellas |
| Git pide usuario y contraseña al hacer push | El remoto está en HTTPS. Cámbialo a SSH con `git remote set-url` |
