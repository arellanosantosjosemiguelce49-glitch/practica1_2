# Práctica 1: Mi primer repositorio, de local a GitHub

**Materia:** Fundamentos de Ingeniería de Software
**Unidad:** 4 - Git y GitHub
**Profesor:** Diego Alberto Bollas Paredes
**Alumno:** José Miguel Arellano Santos
**Fecha:** 30 de noviembre de 2026

---

## Introducción

Git es una herramienta que sirve para guardar las distintas versiones de un proyecto, de modo que se pueda ver qué cambió y cuándo, y volver atrás si algo sale mal. GitHub es una página web donde se pueden guardar esos proyectos en internet y compartirlos.

En esta práctica creé un proyecto desde cero en mi servidor con Ubuntu (una máquina virtual), guardé tres versiones de él, revisé su historial y al final lo subí a GitHub. Los comandos que usé fueron `init`, `status`, `add`, `commit`, `log`, `diff`, `remote` y `push`.

---

## Desarrollo

### Paso 1. Crear la carpeta e iniciar el repositorio

Primero creé una carpeta llamada `practica-git`, entré en ella y le dije a Git que empezara a vigilarla con `git init`.

```bash
mkdir practica-git
cd practica-git
git init
```

**Resultado:** Git me avisó con el mensaje `Initialized empty Git repository`, lo que significa que el repositorio se creó vacío y listo para usarse.

![Paso 1: git init](imagenes/01_init.jpg)

### Paso 2. Revisar el estado

Con `git status` le pregunté a Git cómo estaba mi proyecto.

```bash
git status
```

**Resultado:** me mostró que estaba en la rama `master` y que todavía no había ningún commit (`No commits yet`). Es lo esperado, porque la carpeta aún estaba vacía.

![Paso 2: git status inicial](imagenes/02_status_inicial.jpg)

### Paso 3. Crear mi primer archivo

Creé un archivo llamado `pendientes.md` con un título y volví a revisar el estado.

```bash
echo "# Mi lista de pendientes" > pendientes.md
git status
```

**Resultado:** el archivo `pendientes.md` apareció en rojo, como archivo sin seguimiento (*untracked*). Esto quiere decir que Git ya lo ve, pero todavía no lo está guardando.

![Paso 3: archivo sin seguimiento](imagenes/03_archivo_sin_seguimiento.jpg)

### Paso 4. Preparar el archivo y hacer el primer commit

Para que Git guarde el archivo, primero hay que prepararlo con `git add`.

```bash
git add pendientes.md
git status
```

**Resultado:** ahora el archivo aparece en verde, dentro de *Changes to be committed*, es decir, ya está listo para guardarse.

![Paso 4: git add](imagenes/04_git_add.jpg)

Antes de guardar, Git necesita saber quién soy, así que configuré mi nombre y mi correo. Después hice el primer commit, que es como guardar una "foto" del proyecto con un mensaje que explica qué se hizo.

```bash
git config --global user.name "miguel"
git config --global user.email "arellanosantosjosemiguel.ce49@gmail.com"
git commit -m "crea lista de pendientes"
```

**Resultado:** Git confirmó que se guardó el primer commit, con 1 archivo cambiado.

![Paso 4: primer commit](imagenes/05_primer_commit.jpg)

### Paso 5. Hacer un segundo cambio

Agregué dos tareas más a mi lista y usé `git diff` para ver qué había cambiado antes de guardarlo.

```bash
echo "- Aprender git" >> pendientes.md
echo "- Crear mi cuenta github" >> pendientes.md
git diff
```

**Resultado:** `git diff` me mostró las dos líneas nuevas marcadas con el signo `+` en verde, que son justo las que acababa de agregar.

![Paso 5: git diff](imagenes/06_git_diff.jpg)

Después guardé ese cambio como un segundo commit:

```bash
git add .
git commit -m "agrega dos tareas a la lista"
```

**Resultado:** el segundo commit se guardó con 1 archivo cambiado y 2 líneas nuevas.

![Paso 5: segundo commit](imagenes/07_segundo_commit.jpg)

### Paso 6. Tercer commit con un archivo nuevo

Creé un archivo `README.md` que describe el proyecto y lo guardé como tercer commit.

```bash
echo "proyecto de practica para aprender git" > README.md
git add README.md
git commit -m "agrega README"
```

**Resultado:** el tercer commit se guardó e incluyó el archivo nuevo `README.md`.

![Paso 6: tercer commit](imagenes/08_tercer_commit.jpg)

### Paso 7. Revisar el historial

Con `git log --oneline` pude ver la lista de todos los commits que llevaba hasta ahora.

```bash
git log --oneline
```

**Resultado:** aparecieron mis tres commits, del más reciente al más antiguo:

```
10bb715 agrega README
f476863 agrega dos tareas a la lista
57a9f46 crea lista de pendientes
```

![Paso 7: git log](imagenes/09_git_log.jpg)

### Paso 8. Crear el repositorio en GitHub

Entré a GitHub y creé un repositorio llamado `practica-git`. Lo dejé vacío, sin README ni otros archivos, para que no hubiera conflictos con lo que ya tenía en mi computadora.

### Paso 9. Conectar y subir mi proyecto

Primero conecté mi proyecto con el repositorio de GitHub y cambié el nombre de la rama a `main`, que es el nombre que GitHub usa actualmente (la guía usaba `master`).

```bash
git remote add origin https://github.com/arellanosantosjosemiguelce49-glitch/practica-git.git
git branch -M main
```

![Paso 9: conectar con GitHub y cambiar a main](imagenes/10_remote_add_branch.jpg)

**Un problema que tuve:** al usar la dirección con HTTPS, GitHub pide un *token* (una especie de clave especial) en lugar de la contraseña, y se me complicó configurarlo. Por eso usé otra forma que también menciona la guía: **SSH**, que funciona con un par de llaves. Una llave pública se la doy a GitHub y la privada se queda en mi equipo, así GitHub me reconoce sin pedirme contraseña.

Los pasos que seguí fueron:

1. Generé la llave con `ssh-keygen -t ed25519`. Al principio escribí mal el tipo de llave (`ad25519` en lugar de `ed25519`) y apareció el error `unknown key type`; lo corregí y funcionó.
2. Copié la llave pública (`cat ~/.ssh/id_ed25519.pub`) y la agregué en GitHub, en *Settings → SSH and GPG keys*.
3. Cambié la dirección del repositorio de HTTPS a SSH y probé la conexión:

```bash
git remote set-url origin git@github.com:arellanosantosjosemiguelce49-glitch/practica-git.git
ssh -T git@github.com
```

**Resultado:** GitHub me respondió `Hi arellanosantosjosemiguelce49-glitch! You've successfully authenticated`, es decir, me reconoció correctamente. (La parte que dice que no da acceso a terminal es normal.)

![Conexión con SSH exitosa](imagenes/11_ssh_autenticacion.jpg)

4. Por último, subí mi proyecto:

```bash
git push -u origin main
```

**Resultado:** Git envió los archivos y creó la rama `main` en GitHub.

![git push](imagenes/12_git_push.jpg)

También revisé que el repositorio remoto quedara bien configurado con `git remote -v`:

![git remote -v](imagenes/15_remote_v.jpg)

### Punto de control

Recargué mi repositorio en GitHub y ya aparecen los archivos `README.md` y `pendientes.md`:

![Repositorio en GitHub](imagenes/13_repositorio_github.jpg)

Y en la sección de commits aparecen mis tres commits con sus mensajes:

![Commits en GitHub](imagenes/14_commits_github.jpg)

---

## Conclusiones

Con esta práctica aprendí cómo es el flujo básico de trabajo con Git: crear un repositorio, ver el estado de los archivos, prepararlos con `git add`, guardarlos con `git commit`, ver los cambios con `git diff` y consultar el historial con `git log`. Entendí que un archivo pasa por varias etapas (sin seguimiento, preparado y guardado) y que `git status` sirve para saber en cuál está cada uno.

También aprendí a subir un proyecto a GitHub con `git remote` y `git push`. Lo más difícil fue la autenticación: el token con HTTPS se me complicó, pero con las llaves SSH pude resolverlo y además es más cómodo, porque ya no pide contraseña cada vez. El error que cometí al escribir `ad25519` me enseñó que hay que leer con calma los mensajes de error, porque casi siempre dicen qué hay que corregir.

Finalmente, usé la rama `main` en lugar de `master` y SSH en lugar de HTTPS, que son diferencias respecto a la guía, pero el objetivo se cumplió: mi proyecto y sus tres commits ya están en GitHub.
