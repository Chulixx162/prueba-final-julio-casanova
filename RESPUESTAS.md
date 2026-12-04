# Respuestas

## a. ¿Qué diferencia hay entre fork, clone y rama?

- **Fork:** Es una copia independiente de un repositorio remoto en tu propia cuenta (por ejemplo, en GitHub). Se usa cuando quieres trabajar sobre un proyecto ajeno sin tener permisos directos en el repositorio original.
- **Clone:** Es descargar una copia de un repositorio remoto a tu computadora local, incluyendo su historial, para poder editarlo y hacer commits desde tu equipo.
- **Rama (branch):** Es una línea de desarrollo paralela dentro de un mismo repositorio. Sirve para aislar el trabajo de una nueva funcionalidad o corrección sin afectar la rama principal (`main`).

## b. ¿Cuándo se usa `git revert` y cuándo `git reset --soft`?

- **`git revert`:** Se usa cuando los cambios ya fueron subidos a un repositorio compartido (`push`). Crea un nuevo commit que deshace los cambios de un commit anterior sin borrar el historial, evitando conflictos con el trabajo del resto del equipo.
- **`git reset --soft`:** Se usa de forma local (antes de hacer `push`) cuando quieres deshacer uno o más commits recientes pero mantener los cambios en el área de preparación (*staging*), por ejemplo para corregir el mensaje o juntar varios commits en uno.

## c. Si un proyecto está en la versión `1.2.0`, ¿qué versión sigue si se agrega una funcionalidad? ¿Y si se corrige un error?

De acuerdo con el **Versionado Semántico (`MAYOR.MENOR.PARCHE`)**:

- **Si se agrega una funcionalidad** (sin romper compatibilidad): sube la versión menor y el parche se reinicia a cero → **`1.3.0`**.
- **Si se corrige un error**: sube únicamente la versión de parche → **`1.2.1`**.

## d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?

- **¿Para qué sirve?** Un *pull request* (PR) permite proponer la integración de los cambios de una rama hacia otra (por ejemplo, hacia `main`), facilitando revisar el código modificado y verificar que todo esté correcto antes de fusionarlo.
- **¿Por qué debe revisarlo otra persona?** Porque ayuda a detectar errores, fallos de seguridad o mejoras de diseño que el autor pudo pasar por alto, garantiza que se cumplan las convenciones del equipo y mantiene a otros miembros al tanto de los cambios del proyecto.

## e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?

- **Archivos que no se deben subir:** Archivos con credenciales o datos sensibles (`.env`, claves de API, contraseñas, tokens), carpetas de dependencias pesadas (`node_modules/`), archivos compilados o temporales (`dist/`, `build/`, `.log`) y configuraciones locales del entorno o editor.
- **¿Cómo se evita?** Agregando un archivo **`.gitignore`** en la raíz del proyecto con los nombres, extensiones o rutas de los archivos y carpetas que Git debe ignorar.
