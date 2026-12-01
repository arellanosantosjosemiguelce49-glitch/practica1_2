# Anexo: Investigación de términos y herramientas

**Materia:** Fundamentos de Ingeniería de Software
**Unidad:** 4 - Git y GitHub
**Profesor:** Diego Alberto Bollas Paredes
**Alumno:** José Miguel Arellano Santos
**Fecha:** 30 de noviembre de 2026

---

## 1. Conceptos de Git y GitHub

### Git y GitHub

**Git** es un sistema de control de versiones: guarda el historial de los cambios de un proyecto para poder ver qué se cambió, cuándo y volver atrás si algo sale mal. Funciona en mi computadora, sin necesidad de internet.

**GitHub** es una plataforma en internet donde se guardan repositorios de Git. Permite compartir el proyecto, trabajar en equipo y revisar cambios con herramientas como los Pull Requests.

*En mis prácticas:* usé Git en la terminal para guardar mis cambios y GitHub para tener una copia en línea del repositorio `practica-git`.

### Repositorio

Es la carpeta del proyecto junto con todo su historial de cambios (Git lo guarda en una carpeta oculta llamada `.git`).

*En mis prácticas:* trabajé en el repositorio `practica-git`. Por eso, cuando estaba fuera de esa carpeta, Git me mostró `fatal: not a git repository`.

### Repositorio remoto y `origin`

Un remoto es una copia del repositorio que está en otro lugar, por ejemplo en GitHub. `origin` es el nombre que normalmente se le da al remoto principal, o sea, al que se conectó primero.

*En mis prácticas:* en `git push -u origin agrega-seccion-metas`, `origin` es mi repositorio de GitHub.

### Commit

Es una "foto" de los cambios guardados en un momento. Cada commit lleva un mensaje que explica qué se cambió y un identificador único (el *hash*, por ejemplo `6233fa1`).

*En mis prácticas:* hice un commit con la sección de metas y otro con el texto equivocado.

### Área de preparación (staging area) y directorio de trabajo

El **directorio de trabajo** (*working tree*) son los archivos tal como los veo y edito. El **área de preparación** (*staging area*) es una zona intermedia donde se ponen los cambios que se van a incluir en el siguiente commit. El flujo es: edito → `git add` (preparo) → `git commit` (guardo).

*En mis prácticas:* por eso `git status` mostraba `README.md` en rojo antes del `git add`, y por eso me marcó el error cuando escribí `git add` sin indicar qué archivos agregar.

### Rama (branch)

Es una línea de trabajo paralela dentro del mismo proyecto. Permite hacer cambios sin afectar la versión principal, y después se incorporan cuando están listos.

*En mis prácticas:* creé la rama `agrega-seccion-metas` y comprobé que `main` no cambiaba mientras trabajaba en ella.

### `main` y `master`

Son nombres de la rama principal. Antes Git usaba `master` por defecto; hoy se usa más `main`.

*En mis prácticas:* la guía usaba `master`, pero mi rama principal se llama `main`, así que usé ese nombre.

### Pull Request (PR)

Es una solicitud en GitHub para que los cambios de una rama se incorporen a otra. Ahí se pueden revisar las líneas cambiadas (pestaña *Files changed*), comentar y, si todo está bien, fusionar.

*En mis prácticas:* abrí el Pull Request #1 desde `agrega-seccion-metas` hacia `main`.

### Merge (fusión)

Es unir los cambios de una rama con otra. GitHub lo hace con el botón **Merge pull request** y crea un commit de merge.

*En mis prácticas:* fusioné mi PR con **Merge pull request → Confirm merge**.

### Fast-forward

Ocurre cuando una rama solo tiene que "avanzar" hasta el último commit de otra, porque no hay cambios distintos en medio. Git no necesita crear un commit nuevo para unirlas, solo mueve el puntero.

*En mis prácticas:* al hacer `git pull` después del merge, Git mostró `Fast-forward` porque mi `main` local solo tuvo que ponerse al día con el `main` de GitHub.

### HEAD

Es el puntero que indica dónde estoy parado: normalmente apunta a la rama actual y, por medio de ella, a su último commit.

*En mis prácticas:* `git revert HEAD` quiere decir "revierte el último commit en el que estoy". La primera vez, `HEAD` era el commit del merge, y por eso Git no me dejó revertirlo sin la opción `-m`, que sirve para decirle cuál de los dos lados del merge se considera el principal.

### Upstream

Es la rama remota con la que se enlaza una rama local. Con `git push -u origin nombre-rama` se deja configurado ese enlace, y así después `git push` y `git pull` funcionan sin tener que escribir el destino.

*En mis prácticas:* usé `-u` en el primer `push` de mi rama.

---

## 2. Comandos

| Comando | Para qué sirve | Dónde lo usé |
|---|---|---|
| `git switch` | Cambiar de rama. Con `-c` crea la rama nueva y se cambia a ella. | Pasos 1, 2 y 4 |
| `git branch` | Lista las ramas y marca con `*` la actual. Con `-d` borra una rama ya fusionada. | Pasos 2 y 8 |
| `git status` | Muestra el estado: qué archivos cambiaron y cuáles están preparados. | Pasos 3 y 9 |
| `git diff` | Muestra las líneas que cambiaron respecto al último commit. | Paso 3 |
| `git add` | Pasa archivos al área de preparación. `git add .` agrega todos los cambios de la carpeta. | Pasos 3 y 9 |
| `git commit -m` | Guarda un commit con un mensaje. | Pasos 3 y 9 |
| `git push` | Sube los commits locales a GitHub. | Pasos 5 y 9 |
| `git pull` | Trae los cambios de GitHub y los junta con mi copia local. | Pasos 1 y 8 |
| `git log --oneline` | Muestra el historial de commits, uno por línea. | Pasos 8 y 9 |
| `git restore` | Descarta los cambios de un archivo que todavía no se guardaron en un commit y lo regresa a como estaba. | Paso 9, opción A |
| `git revert` | Crea un commit nuevo que deshace otro commit ya hecho, sin borrar el historial. | Paso 9, opción B |

**Diferencia entre `restore` y `revert`:** `restore` se usa antes de hacer commit, y el cambio simplemente se descarta. `revert` se usa cuando el commit ya existe y no quiero borrarlo del historial. Por eso es la opción segura cuando los cambios ya se compartieron.

---

## 3. Herramientas

### Terminal

Es el programa donde se escriben los comandos de texto. Con ella usé Git en lugar de una interfaz gráfica.

### Clave SSH y aviso de clave ECDSA

**SSH** es un protocolo para conectarse de forma segura a otro equipo. GitHub lo usa para comprobar que soy yo sin pedirme la contraseña cada vez, por medio de una pareja de claves (una pública y una privada).

**ECDSA** es un tipo de algoritmo de firma con el que el servidor se identifica. La primera vez que me conecté, Git mostró un aviso diciendo que agregaba la clave del servidor a mi lista de equipos conocidos. Es un aviso normal, no un error.

### nano

Es un editor de texto que funciona dentro de la terminal. Se abrió solo cuando corrí `git revert HEAD`, para que escribiera o confirmara el mensaje del commit. Para guardar y salir usé `Ctrl+O`, Enter y `Ctrl+X`.

La guía mencionaba otro editor, **Vim**, que es más difícil de usar al principio: para salir se escribe `Esc`, luego `:wq` y Enter.

### Markdown (.md)

Es un lenguaje sencillo para dar formato a un texto escribiendo símbolos, por ejemplo `#` para títulos, `**texto**` para negritas y `![]()` para imágenes. GitHub lo muestra ya con formato, y por eso mi documentación y el `README.md` están en este formato.

---

## Conclusiones

Hacer esta investigación me ayudó a entender cosas que antes solo copiaba de la guía, como la diferencia entre `restore` y `revert`, qué es `HEAD` y por qué un merge no se revierte igual que un commit normal. También me sirvió para relacionar mis errores con los conceptos: el `git add` sin punto tuvo que ver con el área de preparación, y el error con `git revert HEAD` tuvo que ver con qué commit era `HEAD` en ese momento.

---

## Referencias

- Documentación oficial de Git: https://git-scm.com/doc
- Documentación de GitHub: https://docs.github.com
