# Práctica 2: Ramas y Pull Request

**Materia:** Fundamentos de Ingeniería de Software
**Unidad:** 4 - Git y GitHub
**Profesor:** Diego Alberto Bollas Paredes
**Alumno:** José Miguel Arellano Santos
**Fecha:** 30 de noviembre de 2026

---

## Introducción

En esta práctica simulé la forma en que se trabaja en un proyecto real: en lugar de cambiar directamente la rama principal, creé una **rama** aparte, hice mis cambios ahí, los subí a GitHub y pedí que se incorporaran a la rama principal mediante un **Pull Request**. Al final practiqué dos formas de deshacer errores: descartar un cambio que todavía no se guardó y revertir un commit que ya estaba hecho.

Usé el mismo repositorio de la Práctica 1 (`practica-git`). Los comandos que practiqué fueron `switch`, `branch`, `push`, `pull`, `restore` y `revert`.

**Nota:** la guía usa la rama `master`, pero en mi repositorio la rama principal se llama `main` (la renombré en la Práctica 1). Por eso en todos los comandos y en el Pull Request usé `main` en lugar de `master`.

---

## Desarrollo

### Paso 1. Asegurarme de estar actualizado

Entré a la carpeta del proyecto, me aseguré de estar en la rama principal y traje los últimos cambios de GitHub.

```bash
cd practica-git
git switch main
git pull
```

**Resultado:** Git me dijo `Already on 'main'` y `Already up to date`, es decir, mi copia local ya estaba al día. (El aviso sobre la clave ECDSA que aparece es normal: GitHub tiene varias direcciones y Git guarda cada una la primera vez que se conecta.)

*Nota:* la primera vez que lo intenté me salió `fatal: not a git repository`, porque estaba en mi carpeta de inicio y no dentro de `practica-git`. Se arregló entrando a la carpeta con `cd`.

![Paso 1: switch y pull](imagenes/p2_01.png)

### Paso 2. Crear una rama nueva

Una rama es como una copia paralela del proyecto donde puedo trabajar sin afectar la versión principal. La creé con `git switch -c` y comprobé con `git branch` en cuál estoy.

```bash
git switch -c agrega-seccion-metas
git branch
```

**Resultado:** apareció la lista de ramas, con un asterisco en `agrega-seccion-metas`, que es la rama en la que estoy ahora, y `main`.

![Paso 2: crear la rama](imagenes/p2_02.png)

### Paso 3. Hacer cambios en la rama

Agregué una sección de metas al archivo `README.md`:

```bash
echo "" >> README.md
echo "## metas" >> README.md
echo "- dominar los comandos basicos de git" >> README.md
echo "- colaborar en un proyecto de github" >> README.md
git status
cat README.md
git diff
```

**Resultado:** `git status` mostró `README.md` como modificado (en rojo), `cat` mostró el texto con la nueva sección y `git diff` marcó las líneas agregadas con `+` en verde.

![Paso 3: cambios en el README](imagenes/p2_03.png)

Después guardé el cambio con un commit:

```bash
git add README.md
git commit -m "agrega seccion de metas al README"
```

**Resultado:** se creó el commit `6233fa1` dentro de la rama `agrega-seccion-metas`, con 1 archivo cambiado y 4 líneas nuevas.

![Paso 3: commit en la rama](imagenes/p2_04.png)

### Paso 4. Comprobar que `main` no cambió

Cambié a la rama principal y vi el contenido del README:

```bash
git switch main
cat README.md
```

**Resultado:** el README apareció **sin** la sección de metas, solo con la línea original. Esto demuestra que mis cambios viven únicamente en la otra rama.

![Paso 4: main sin cambios](imagenes/p2_05.png)

Luego regresé a mi rama:

```bash
git switch agrega-seccion-metas
cat README.md
```

**Resultado:** ahora sí aparece la sección de metas.

![Paso 4: de vuelta en la rama](imagenes/p2_06.png)

### Paso 5. Subir la rama a GitHub

```bash
git push -u origin agrega-seccion-metas
```

**Resultado:** Git subió la rama nueva (`[new branch] agrega-seccion-metas -> agrega-seccion-metas`) y GitHub incluso me mostró un enlace para crear el Pull Request.

![Paso 5: push de la rama](imagenes/p2_07.png)

### Paso 6. Abrir el Pull Request

Un Pull Request es una solicitud para que los cambios de una rama se incorporen a otra. Entré al repositorio `practica-git` en GitHub, donde apareció un aviso con el botón **Compare & pull request** (en mi navegador salía traducido como "Comparar y solicitar extracción").

![Paso 6: aviso de la rama recién subida](imagenes/p2_08.png)

Lo abrí, revisé que la base fuera `main` y la rama a comparar `agrega-seccion-metas`, escribí un título y una descripción y creé el Pull Request. Quedó como el **#1**, con estado *Open* (abierto).

![Paso 6: Pull Request #1 abierto](imagenes/p2_09.png)

En la pestaña **Files changed** se ve que el PR agrega 4 líneas, y GitHub mostró el mensaje **Ready to merge** (listo para fusionar), porque no había conflictos.

![Paso 6: Pull Request listo para fusionar](imagenes/p2_10.png)

### Paso 7. Fusionar (Merge)

Hice clic en **Merge pull request** y después en **Confirm merge**. GitHub propuso el mensaje `Merge pull request #1 from ...agrega-seccion-metas`.

![Paso 7: confirmar el merge](imagenes/p2_11.png)

### Paso 8. Actualizar mi copia local

Después del merge, los cambios ya estaban en `main` en GitHub, pero no en mi computadora. Los traje con `git pull` y revisé el historial:

```bash
git switch main
git pull
git log --oneline
```

**Resultado:** `git pull` trajo el cambio (`Fast-forward`, `README.md | 4 ++++`). En el historial aparece arriba el commit del merge (`Merge pull request #1 ...`) y debajo mi commit de metas, junto con los de la Práctica 1.

![Paso 8: pull y log](imagenes/p2_12.png)

Como la rama ya cumplió su función, la borré en mi equipo:

```bash
git branch -d agrega-seccion-metas
```

**Resultado:** `Deleted branch agrega-seccion-metas`.

![Paso 8: borrar la rama](imagenes/p2_13.png)

### Paso 9. Practicar cómo deshacer errores

Hice un cambio equivocado a propósito en `pendientes.md`.

**Opción A: descartar el cambio (todavía sin commit).**

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git status
git restore pendientes.md
git status
```

**Resultado:** primero `git status` mostró `pendientes.md` modificado y, después de `git restore`, el estado quedó en `nothing to commit, working tree clean`: el archivo volvió a como estaba.

**Error que cometí:** al repetir el cambio escribí `git add` sin el punto, y Git respondió `Nothing specified, nothing added. Maybe you wanted to say 'git add .'?`. Faltaba indicar qué archivos agregar, así que lo repetí con `git add .`.

![Paso 9: restore y error con git add](imagenes/p2_14.png)

**Opción B: revertir un commit ya hecho.**

```bash
git add .
git commit -m "agrega texto por error"
git log --oneline
git revert HEAD
```

**Otro error que cometí:** la primera vez que corrí `git revert HEAD` todavía no había hecho el commit equivocado (por el problema del `git add`). Entonces `HEAD` era el commit del merge del Pull Request y Git no me dejó revertirlo (`is a merge but no -m option was given`). No se perdió nada. Hice el commit con `git add .` y volví a correr `git revert HEAD`.

Al ejecutarlo se abrió el editor `nano` con el mensaje `Revert "agrega texto por error"`. Lo guardé y cerré con `Ctrl+O`, Enter y `Ctrl+X`.

![Paso 9: editor nano del revert](imagenes/p2_15.png)

Revisé el historial y el archivo, y subí todo a GitHub:

```bash
git log --oneline
cat pendientes.md
git push
```

**Resultado:** el historial conserva los dos movimientos: el commit `agrega texto por error` y, encima, el commit `Revert "agrega texto por error"`. `pendientes.md` quedó sin el texto equivocado. El `git push` subió los cambios a `main`.

(En esa captura también se ve que escribí `cat pendientes` sin la extensión y me dio `No such file or directory`; lo corregí con `cat pendientes.md`.)

![Paso 9: log, cat y push](imagenes/p2_16.png)

---

## Punto de control

Para cerrar la práctica revisé en GitHub que se cumpliera cada punto.

**1. El Pull Request #1 se fusionó en `main`.** Entré a la pestaña **Pull requests** y abrí la lista **Closed**.

**Resultado:** ahí aparece el Pull Request #1 (`agrega seccion de metas al README`) con el ícono morado de *merged*, es decir, ya fusionado. En **Open** aparece 0, porque ya no queda ningún Pull Request pendiente y el único que hice está en **Closed**.

![Punto de control: Pull Request #1 fusionado](imagenes/p2_17.png)

**2. El `README.md` de `main` incluye la sección de metas.** Abrí el archivo `README.md` en GitHub, con la rama `main` seleccionada.

**Resultado:** en la vista previa se ve la línea original (`proyecto de practica para aprender git`) y debajo la sección **metas** con las dos líneas que agregué. Además, GitHub muestra como último commit del archivo el `6233fa1` (`agrega seccion de metas al README`), que es el mismo que hice en mi rama en el paso 3. Con esto comprobé que el merge del Pull Request sí llevó mis cambios a la rama principal.

![Punto de control: README.md en main con la sección de metas](imagenes/p2_18.png)

**3. El historial muestra el commit equivocado y su `revert`.** Esto se comprobó en el paso 9: en la captura del `git log --oneline` aparecen el commit `agrega texto por error` y, encima, el commit `Revert "agrega texto por error"`.

---

## Conclusiones

Con esta práctica entendí por qué se trabaja con ramas: me permiten hacer cambios y probarlos sin tocar la versión principal, y solo se incorporan cuando están listos. Comprobé que `main` no cambiaba mientras yo trabajaba en mi rama, y que el Pull Request es el paso donde los cambios se revisan antes de fusionarse.

También aprendí las dos formas de deshacer errores. `git restore` sirve cuando todavía no hice commit y quiero volver el archivo a como estaba. `git revert` sirve cuando el commit ya existe: no borra el historial, sino que crea un commit nuevo que deshace el anterior, y por eso es una forma segura de corregir cosas ya compartidas.

Los errores que tuve (estar fuera de la carpeta del repositorio, olvidar el punto en `git add .`, escribir mal el nombre de un archivo y querer revertir un merge) me enseñaron a leer con cuidado los mensajes de Git y a revisar con `git status` y `git log` en qué punto estoy antes de ejecutar el siguiente comando. Al igual que en la Práctica 1, usé `main` en lugar de `master`, y el objetivo se cumplió: el flujo completo, desde la rama hasta el Pull Request fusionado, quedó funcionando.
