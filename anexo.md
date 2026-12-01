# Anexo: términos y herramientas investigadas

**Alumno:** José Miguel Arellano Santos
**Materia:** Fundamentos de Ingeniería de Software - Unidad 4

Este anexo reúne los términos y herramientas que aparecieron durante las prácticas y que eran nuevos o poco claros.

## Conceptos de Git

| Término | Explicación |
|---|---|
| **Control de versiones** | Sistema que registra los cambios de un proyecto a lo largo del tiempo, permitiendo volver a versiones anteriores y trabajar en equipo. |
| **Repositorio** | Carpeta del proyecto que Git vigila. Guarda los archivos y todo su historial dentro de la carpeta oculta `.git`. |
| **Commit** | Una "foto" guardada del proyecto en un momento dado, con un mensaje que explica qué cambió y un código identificador (por ejemplo `57a9f46`). |
| **Staging (área de preparación)** | Zona intermedia donde se colocan los cambios con `git add` antes de confirmarlos con `git commit`. Permite elegir qué entra en cada commit. |
| **Working directory (directorio de trabajo)** | Los archivos tal como están en la carpeta, con los cambios que aún no se han preparado. |
| **Untracked** | Archivo nuevo que Git ve pero no está siguiendo todavía. |
| **Rama (branch)** | Línea independiente de desarrollo. La rama principal se llamaba `master` y hoy GitHub usa `main` por defecto. |
| **HEAD** | Puntero que indica en qué commit y rama se encuentra el usuario en ese momento. |
| **Remote / origin** | Un *remote* es una copia del repositorio alojada en otro lugar (como GitHub). `origin` es el nombre convencional del remoto principal. |
| **Root-commit** | El primer commit de un repositorio, el que no tiene commit anterior. |
| **`.gitignore`** | Archivo donde se listan los archivos o carpetas que Git debe ignorar (por ejemplo `*.log`). |

## Comandos utilizados

| Comando | Qué hace |
|---|---|
| `git init` | Convierte la carpeta actual en un repositorio de Git. |
| `git status` | Muestra el estado de los archivos: sin seguimiento, preparados o confirmados. |
| `git add <archivo>` | Pasa un archivo al área de preparación. `git add .` agrega todos los cambios de la carpeta. |
| `git commit -m "mensaje"` | Guarda los cambios preparados como un commit. |
| `git diff` | Muestra las diferencias entre lo que hay en la carpeta y lo último preparado. |
| `git log --oneline` | Muestra el historial de commits en una línea cada uno. |
| `git config --global` | Establece configuraciones de Git para el usuario, como nombre y correo. |
| `git remote add origin <URL>` | Conecta el repositorio local con uno remoto. |
| `git remote -v` | Lista los remotos configurados y sus URL. |
| `git remote set-url` | Cambia la URL de un remoto ya existente (se usó para pasar de HTTPS a SSH). |
| `git branch -M main` | Renombra la rama actual a `main`. |
| `git push -u origin main` | Sube los commits de la rama `main` a GitHub; `-u` deja enlazadas ambas ramas para usar solo `git push` después. |

## Herramientas y tecnologías

- **GitHub:** plataforma web que aloja repositorios Git en la nube, permite compartirlos y colaborar.
- **SSH (Secure Shell):** protocolo de comunicación cifrada. Con Git permite autenticarse en GitHub usando un par de llaves (pública y privada) en lugar de usuario y contraseña.
- **Llave ed25519:** algoritmo moderno de firma digital para las llaves SSH; es corto, rápido y seguro.
- **Passphrase:** contraseña opcional que protege la llave privada. En la práctica se dejó vacía.
- **Token personal de acceso (PAT):** cadena generada en GitHub que reemplaza a la contraseña cuando se usa HTTPS.
- **HTTPS vs SSH:** dos formas de conectarse a GitHub. HTTPS usa la URL `https://github.com/...` y pide token; SSH usa `git@github.com:...` y se autentica con llaves.
- **Markdown (.md):** lenguaje de marcado ligero para dar formato a texto (títulos, listas, código, imágenes). GitHub lo muestra formateado.
- **VirtualBox:** software de virtualización que permite ejecutar un sistema operativo (aquí Ubuntu 20.04) dentro de otro (macOS).
- **`echo` y redirección (`>` y `>>`):** `echo` imprime texto; `>` lo guarda en un archivo reemplazando su contenido y `>>` lo agrega al final.
