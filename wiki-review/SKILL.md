---
name: wiki-review
description: Revisa la carpeta wiki/ de un proyecto contra su código y la actualiza en la rama main del repo del proyecto. Usar cuando el usuario pida revisar, auditar, sincronizar o actualizar la wiki o documentación de un proyecto.
---

# Revisar y actualizar wiki

## Ubicación
La wiki se edita en `<ruta>/<PROYECTO>/wiki/`, dentro del repo del proyecto.
No se edita `<PROYECTO>.wiki`; para publicar allí está la skill `wiki-replicate`.

## Verificación de ramas (antes de todo)
1. `git fetch` y `git status`.
2. Si la rama actual no es `main`, **avisar**.
3. Si `origin/main` difiere de `origin/production`, **avisar**, con los commits de cada lado
   y los archivos distintos:
   `git rev-list --left-right --count origin/main...origin/production`
   `git diff --stat origin/main origin/production`
4. Avisar también si `main` local está atrasada, o si no existe `main` o `production`.

Con cualquier aviso, esperar la decisión del usuario. No cambiar de rama, mergear ni hacer
stash por cuenta propia.

## Si no existe `wiki/`
**Preguntar al usuario si quiere crearla.** No crear nada sin un sí.
- Sí: proponer la lista de páginas (con `Home.md` y `_Sidebar.md`) según el código, y
  escribirlas tras el OK. Si existe `<PROYECTO>.wiki`, ofrecerla como base y contrastarla
  con el código.
- No: detenerse.

## Flujo
1. **Inventariar** las páginas de `wiki/`, incluidos `Home.md`, `_Sidebar.md` y `_Footer.md`.
2. **Contrastar con el código** (fuente de verdad): rutas y endpoints, comandos, variables de
   entorno, modelos y tablas, integraciones, dependencias y despliegue.
3. **Revisar estructura**: links rotos, páginas huérfanas, duplicados, temas sin documentar.
4. **Informar** antes de editar:

   | Página | Problema | Evidencia (archivo:línea) | Cambio propuesto |

5. **Aplicar** tras el OK del usuario.
6. **Cerrar**: páginas modificadas, `git status --short -- wiki/`, `git diff --stat -- wiki/`
   y lo que no se pudo verificar.

## Reglas
- Modificar solo `wiki/`.
- No hacer commit ni push salvo pedido explícito en ese turno.
- No editar páginas Swagger/OpenAPI autogeneradas.
- No copiar secretos ni valores de `.env`; solo nombres de variables.
- Respetar idioma, tono y formato. Documentación técnica, sin resúmenes ejecutivos.
- Al renombrar o eliminar una página, corregir los links entrantes.
- Lo no confirmado en el código se marca como pendiente, no se inventa.
- No delegar en el agente `wiki`, que trabaja sobre `.wiki`.
