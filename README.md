# Tutorial: Instalación de Git y GitHub en Debian

> **Requisitos:** Debian 11 (Bullseye) o superior · Acceso a terminal con `sudo` · Conexión a internet

---

## Paso 1 — Actualizar el sistema

Antes de instalar cualquier paquete, sincroniza los repositorios y aplica las actualizaciones pendientes:

```bash
sudo apt update && sudo apt upgrade -y
```

> **Nota:** Se te pedirá tu contraseña de administrador (`sudo`). Es normal que no veas caracteres al escribirla.

---

## Paso 2 — Instalar Git

Git está disponible directamente en los repositorios oficiales de Debian, sin necesidad de agregar fuentes externas:

```bash
sudo apt install git -y
```

Verifica que la instalación fue exitosa:

```bash
git --version
```

Deberías ver algo como:

```
git version 2.39.x
```

---

## Paso 3 — Configurar tu identidad en Git

Git necesita saber quién eres para registrar cada cambio (commit). Esta configuración es global para tu usuario del sistema:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@correo.com"
```

Confirma que quedó guardada:

```bash
git config --list
```

> **Importante:** Usa el mismo correo que registrarás en GitHub. De lo contrario, tus commits no aparecerán asociados a tu perfil.

---

## Paso 4 — Crear cuenta en GitHub e instalar GitHub CLI

Si aún no tienes cuenta, regístrate en [github.com](https://github.com) con tu nombre de usuario, correo electrónico y contraseña.

Opcionalmente, instala la CLI oficial de GitHub (`gh`) para trabajar desde la terminal:

```bash
sudo apt install gh -y
```

Verifica la instalación:

```bash
gh --version
```

La CLI `gh` te permite crear repositorios, abrir pull requests, gestionar issues y más, todo sin salir de la terminal.

---

## Paso 5 — Autenticarte con GitHub mediante SSH

La forma más segura de conectarte a GitHub es con claves SSH. Sigue estos pasos en orden:

### 5.1 Generar el par de claves SSH

```bash
ssh-keygen -t ed25519 -C "tu@correo.com"
```

Presiona `Enter` para aceptar la ruta por defecto (`~/.ssh/id_ed25519`). Puedes agregar una frase de contraseña (passphrase) para mayor seguridad o dejarla vacía.

### 5.2 Iniciar el agente SSH y agregar la clave

```bash
eval $(ssh-agent -s)
ssh-add ~/.ssh/id_ed25519
```

### 5.3 Copiar la clave pública

```bash
cat ~/.ssh/id_ed25519.pub
```

Copia **toda** la línea que aparece en pantalla (empieza con `ssh-ed25519`).

### 5.4 Agregar la clave en GitHub

1. Ve a [github.com](https://github.com) → **Settings** → **SSH and GPG keys**
2. Haz clic en **New SSH key**
3. Ponle un nombre descriptivo (ej.: `Debian laptop`)
4. Pega la clave pública copiada
5. Haz clic en **Add SSH key**

---

## Paso 6 — Verificar la conexión y primer uso

### 6.1 Probar la conexión SSH

```bash
ssh -T git@github.com
```

Si todo está correcto, verás:

```
Hi usuario! You have successfully authenticated, but GitHub does not provide shell access.
```

### 6.2 Crear tu primer repositorio local

```bash
mkdir mi-proyecto
cd mi-proyecto
git init
```

### 6.3 Conectar con un repositorio en GitHub

Crea primero el repositorio en [github.com](https://github.com/new) y luego conecta tu carpeta local:

```bash
git remote add origin git@github.com:tu-usuario/mi-proyecto.git
```

### 6.4 Flujo básico de trabajo

```bash
# Ver el estado de los archivos
git status

# Agregar archivos al área de preparación
git add .

# Crear un commit con un mensaje descriptivo
git commit -m "primer commit"

# Subir los cambios a GitHub
git push -u origin main
```

---

## Referencia rápida de comandos

| Acción | Comando |
|---|---|
| Verificar versión de Git | `git --version` |
| Ver configuración global | `git config --list` |
| Inicializar repositorio | `git init` |
| Ver estado del repositorio | `git status` |
| Agregar todos los cambios | `git add .` |
| Crear commit | `git commit -m "mensaje"` |
| Subir cambios | `git push` |
| Bajar cambios | `git pull` |
| Clonar repositorio | `git clone git@github.com:usuario/repo.git` |
| Ver historial de commits | `git log --oneline` |

---

## Recursos adicionales

- [Documentación oficial de Git](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com)
- [Manual de GitHub CLI](https://cli.github.com/manual/)
- [Hoja de referencia de Git (GitHub)](https://education.github.com/git-cheat-sheet-education.pdf)
