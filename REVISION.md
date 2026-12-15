# Revisión final del proyecto

## 1. ¿Qué conflictos tuvimos y cómo los resolvimos?

Durante el desarrollo del proyecto encontramos un conflicto al modificar el archivo `ssh-firewall.md`.

Los dos integrantes habíamos realizado cambios en la misma parte del documento. Uno añadió reglas específicas para UFW y el otro incorporó la configuración general del cortafuegos.

Para resolverlo practicamos el uso de `git rebase`. Git detectó los cambios incompatibles y tuvimos que resolver el conflicto manualmente, conservando las aportaciones de ambos integrantes.

Después añadimos el archivo resuelto con `git add` y continuamos el proceso mediante `git rebase --continue`.

También aprendimos que es importante actualizar las ramas desde `main` y coordinar el orden de integración de los Pull Requests.

## 2. ¿Qué comandos Git usamos más?

Durante el proyecto utilizamos principalmente estos comandos:

- `git status`: consultar el estado del repositorio.
- `git branch`: visualizar las ramas existentes.
- `git switch`: cambiar de rama.
- `git checkout`: crear ramas y recuperar archivos.
- `git add`: preparar los cambios.
- `git commit`: guardar los cambios en el historial.
- `git push`: subir los cambios a GitHub.
- `git pull`: actualizar nuestra rama con los cambios remotos.
- `git fetch`: consultar los cambios del repositorio remoto.
- `git merge`: integrar los cambios de otras ramas.
- `git rebase`: actualizar una rama y resolver conflictos.
- `git log`: consultar el historial de commits.

## 3. ¿Qué haríamos diferente en un próximo proyecto?

En un próximo proyecto mejoraríamos la coordinación desde el principio.

Antes de comenzar cada tarea comprobaríamos que ambos integrantes parten de una rama `main` actualizada y acordaríamos qué archivos va a modificar cada persona.

También intentaríamos evitar modificar simultáneamente las mismas secciones de un documento, realizar commits más pequeños y frecuentes y revisar los Pull Requests antes de integrarlos.

Por último, prestaríamos más atención al orden de integración de las ramas para evitar conflictos innecesarios.

## 4. ¿Cómo nos funcionó el intercambio de roles?

El intercambio de roles nos permitió conocer mejor las distintas partes del proyecto.

Cada integrante pudo trabajar tanto en la documentación de la plataforma como en la de operaciones, comprendiendo mejor la relación entre la instalación de los servicios, su configuración y su mantenimiento.

También nos permitió revisar el trabajo del compañero desde otra perspectiva y detectar posibles mejoras en la documentación.