---
name: wiki-replicate
description: Copia la carpeta wiki/ del repo de un proyecto a su repo <PROYECTO>.wiki. Usar cuando el usuario pida replicar, publicar, copiar o sincronizar la wiki de un proyecto en su .wiki.
---

# Replicar wiki/ en PROYECTO.wiki

## Ubicación
- Origen: `<ruta>/<PROYECTO>/wiki/` (rama `main`)
- Destino: `<ruta>/<PROYECTO>.wiki/`

Si falta alguna, o el destino no es un repo git, avisar y detenerse.

## Verificación previa
En el proyecto:
1. `git fetch` y `git status`.
2. Avisar si la rama actual no es `main`, si `main` difiere de `origin/main`, si `origin/main`
   difiere de `origin/production`, o si falta alguna de esas ramas.
3. Avisar si `wiki/` tiene cambios sin commitear.

En la wiki destino:
1. `git fetch` y `git status`.
2. Avisar si está atrasada respecto a su remoto.
3. Los cambios sin pushear (sin commitear o en commits locales) **se ignoran**: no avisar
   por ellos, sobrescribirlos con el origen y **no generar backup** (ni copias, ni stash, ni ramas).

Con cualquier aviso, esperar la decisión del usuario. No cambiar de rama, mergear ni hacer
stash por cuenta propia.

## Flujo
1. **Comparar**: `diff -rq -x .git -x .DS_Store <PROYECTO>/wiki <PROYECTO>.wiki`
2. **Clasificar**, con la fecha de `git log -1` de cada archivo en cada repo:

   | Página | Estado: nueva / modificada / solo en destino | Último cambio origen | Último cambio destino |

3. **Mostrar la tabla** y esperar el OK. Destacar las páginas donde el destino es más
   reciente, porque copiar pisaría esos cambios. No contar como recientes los cambios sin pushear.
4. **Copiar** las páginas nuevas y modificadas aprobadas, incluidas imágenes y adjuntos.
5. **Verificar**: repetir el `diff` y revisar links de `Home.md` y `_Sidebar.md`.
6. **Cerrar**: páginas copiadas, omitidas y solo en destino, y `git status --short` de la wiki.

## Reglas
- El origen es de solo lectura; el contenido se copia sin reescribir.
- No usar `git reset`, `git checkout` ni `git clean` en la wiki; basta con copiar encima.
- No borrar páginas que solo están en el destino sin un OK para cada una.
- No hacer commit ni push salvo pedido explícito en ese turno.
