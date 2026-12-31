---
name: wiki-replicate
description: Copia la carpeta wiki/ del repo de un proyecto a su repo <PROYECTO>.wiki y trae production a main. Usar cuando el usuario pida replicar, publicar, copiar o sincronizar la wiki de un proyecto en su .wiki.
---

# Replicar wiki/ en PROYECTO.wiki

## Ubicación
- Origen: `<ruta>/<PROYECTO>/wiki/` (rama `production`, la principal)
- Destino: `<ruta>/<PROYECTO>.wiki/`

Si falta alguna, o el destino no es un repo git, avisar y detenerse.

## Verificación previa
En el proyecto:
1. `git fetch` y `git status`.
2. Avisar si la rama actual no es `production` o si no existe.
3. `production` debe estar al día con `origin/production`: si está atrasada,
   `git pull --ff-only`; si tiene commits sin pushear o está divergida, avisar.
4. Avisar si `wiki/` tiene cambios sin commitear.

En la wiki destino:
1. `git fetch` y `git status`.
2. Avisar si está atrasada respecto a su remoto.
3. Los cambios sin pushear (sin commitear o en commits locales) **se ignoran**: no avisar
   por ellos, sobrescribirlos con el origen y **no generar backup** (ni copias, ni stash, ni ramas).

Con cualquier aviso, esperar la decisión del usuario. Fuera del pull en `main` (ver abajo),
no cambiar de rama ni mergear por cuenta propia. Nunca hacer stash.

## Flujo
1. **Comparar**: `diff -rq -x .git -x .DS_Store <PROYECTO>/wiki <PROYECTO>.wiki`
2. **Clasificar**, con la fecha de `git log -1` de cada archivo en cada repo:

   | Página | Estado: nueva / modificada / solo en destino | Último cambio origen | Último cambio destino |

3. **Mostrar la tabla** y esperar el OK. Destacar las páginas donde el destino es más
   reciente, porque copiar pisaría esos cambios. No contar como recientes los cambios sin pushear.
4. **Copiar** las páginas nuevas y modificadas aprobadas, incluidas imágenes y adjuntos.
5. **Verificar**: repetir el `diff` y revisar links de `Home.md` y `_Sidebar.md`.
6. **Traer `production` a `main`** (ver abajo).
7. **Cerrar**: páginas copiadas, omitidas y solo en destino, `git status --short` de la wiki
   y resultado del pull en `main`.

## Pull de `production` en `main`
En el repo del proyecto, después de replicar:
1. Si hay cambios sin commitear o no existe `main`, avisar y omitir este paso.
2. `git checkout main` y `git pull --ff-only`. Si falla, avisar y omitir el pull.
3. `git pull --no-rebase --no-edit origin production`
4. Si hay conflictos: `git merge --abort` y avisar con los archivos en conflicto.
5. Volver siempre a `production` con `git checkout production`.

No pushear `main` salvo pedido explícito; informar cuántos commits quedan sin pushear.

## Reglas
- La wiki de origen es de solo lectura; el contenido se copia sin reescribir.
- No usar `git reset`, `git checkout` ni `git clean` en la wiki; basta con copiar encima.
- No borrar páginas que solo están en el destino sin un OK para cada una.
- No hacer commit ni push salvo pedido explícito en ese turno. La única excepción es el
  commit de merge que genere el pull en `main`.
