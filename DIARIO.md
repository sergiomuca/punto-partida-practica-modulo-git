# Laboratorio Git

Guía práctica para trabajar con forks, ramas, pull requests y resolución de conflictos usando Git y GitHub.

---

# Tarea 1 — Fork y configuración inicial

---

## 1.0 Realizar un fork del repositorio

Haz un **fork** del repositorio del instructor en tu cuenta de GitHub.

Esto creará una copia del proyecto en tu propio perfil.

> Repositorio original del instructor:
>
> `https://github.com/Lemoncode/punto-partida-practica-modulo-git.git`

---

## 1.1 Clonar tu fork en local

### Paso 1 — Crear clave SSH

Primero generamos una clave SSH para poder autenticarnos con GitHub sin usar usuario y contraseña.

```bash
$ ssh-keygen -t ed25519 -C "sergiomuca@hotmail.com"
```

Después, añade la **clave pública** a GitHub.

La encontrarás normalmente en:

```bash
~/.ssh/id_ed25519.pub
```

---

### Paso 2 — Comprobar conexión SSH

Verificamos que la autenticación funciona correctamente:

```bash
$ ssh -T git@github-sergiomuca
```

Salida esperada:

```bash
$ Enter passphrase for key '/c/Users/sergi/.ssh/github_sergiomuca':

$ Hi sergiomuca! You've successfully authenticated, but GitHub does not provide shell access.
```
---
### Paso 3 — Clonar el repositorio
> `github-sergiomuca` es el alias SSH configurado en el fichero `config` dentro de `.ssh`

```bash
$ git clone git@github-sergiomuca:sergiomuca/punto-partida-practica-modulo-git.git
```

---

## 1.2 Instalar dependencias y arrancar la aplicación

Entramos en la carpeta del proyecto y comprobamos que todo funciona correctamente.

### Instalar dependencias

```bash
$ npm install
```
> Ejecutar desde terminal Bash
---

### Ejecutar la aplicación

```bash
$ npm run dev
```
> Esto levantará la aplicación en modo desarrollo
---

## 1.3 Añadir el repositorio original como `upstream`
Añadimos el repositorio del instructor como referencia externa.

```bash
$ git remote add upstream https://github.com/Lemoncode/punto-partida-practica-modulo-git.git
```
---
## 1.4 Verificar los remotes configurados

Comprobamos que existen tanto:
* `origin` → tu fork
* `upstream` → repositorio original del instructor
```bash
$ git remote -v
```

Salida esperada:

```bash
origin   git@github-sergiomuca:sergiomuca/punto-partida-practica-modulo-git.git (fetch)
origin   git@github-sergiomuca:sergiomuca/punto-partida-practica-modulo-git.git (push)

upstream https://github.com/Lemoncode/punto-partida-practica-modulo-git.git (fetch)
upstream https://github.com/Lemoncode/punto-partida-practica-modulo-git.git (push)
```

## Captura Tarea 1
Resultado de ejecutar git remote:
![Terminal mostrando git remote](./capturas/tarea1-git-remote.png)

---

## 1.5 Crear la rama `dev`
Crear la rama de desarrollo y subirla al fork.
```bash
$ git switch -c dev     #$ git checkout -b dev
$ git push -u origin dev
$ git branch
```
Resultado de ejecutar git branch:
![Terminal mostrando git branch con la rama dev](./capturas/tarea1-git-remote_branch.png)
---
---
# Tarea 2 — Feature Branch A: añadir la Opción 5
Esta rama parte de dev.

2.1 Crea la rama feature/opcion-5 desde dev. Los dos primeros pasos no son necesarios si sabes que la rama está actualizada.
```bash
$ git checkout dev
$ git pull origin dev
$ git checkout -b feature/opcion-5
```

2.2 Abre src/app.tsx y añade la siguiente tarjeta al array OPTIONS:
{
  id: 5,
  title: "Opción 5",
  description: "Pull Request",
  message:    "Una Pull Request es una propuesta formal para incorporar cambios de una rama a otra. Permite revisar el código antes de mergear y deja un historial claro de qué se hizo y por qué.",
  featureFlag: false,
},
Además, cambia el campo description de la Opción 3 de su valor actual a:

description: "Flujo de trabajo",
2.3 Arranca la app y verifica en el navegador que aparece la Opción 5.

2.5 Haz un commit con el mensaje: feat: añadir Opción 5 y actualizar descripción de Opción 3

2.6 Sube la rama a tu fork.

Diario: Explica por qué la rama parte de dev y no de main. Adjunta la captura 3.

---
# Tarea 2 — Feature Branch A: añadir la Opción 5

---
Esta rama parte desde `dev`, ya que es la rama de desarrollo donde se integran nuevas funcionalidades antes de pasar a `main`.
> `main` debe mantenerse siempre estable y lista para producción.
---

## 2.1 Crear la rama `feature/opcion-5`
Primero nos aseguramos de estar en la rama `dev`:
```bash
$ git switch dev
```
Actualizar la rama por si hubiera cambios pendientes:
```bash
$ git pull origin dev
```
Crear la nueva rama de trabajo:

```bash
$ git switch -c feature/opcion-5
```
---

## 2.2 Modificar `src/app.tsx`

Abrir el archivo:

```text
src/app.tsx
```

Dentro del array `OPTIONS`, añadir la nueva tarjeta y descomentar la opción 4 (hecho en clase):

```ts
{
  id: 5,
  title: "Opción 5",
  description: "Pull Request",
  message:
    "Una Pull Request es una propuesta formal para incorporar cambios de una rama a otra. Permite revisar el código antes de mergear y deja un historial claro de qué se hizo y por qué.",
  featureFlag: false,
},
```

Además, modificar la **Opción 3** cambiando:

```ts
description: "Flujo de trabajo",
```

---

## 2.3 Arrancar la aplicación y verificar
Instalar dependencias si aún no están instaladas:
```bash
$ npm install
```
Ejecutar la aplicación:

```bash
$ npm run dev
```
Abrir el navegador y comprobar que aparece correctamente la nueva **Opción 5**.

---

## 2.4 Captura obligatoria

Realizar la:

# Captura 3

La aplicación en el navegador mostrando la nueva **Opción 5**, he descomentado la **Opción 5** y también he realizado la tarea opcional para activar la **Opción 3**.

Ejemplo:

![Captura opción 5](./capturas/tarea2-visibleOpcion3_4_5.png)

---

## 2.5 Crear commit

Guardar los cambios realizados:

```bash 
$ git add .
```

Crear el commit con el mensaje indicado:

```bash
$ git commit -m "feat: añadir Opción 5 y actualizar descripción de Opción 3"
```

---

## 2.6 Subir la rama al fork

Enviar la nueva rama al repositorio remoto:

```bash
$ git push -u origin feature/opcion-5
```
---

# 2 Diario — Explicación
---
## ¿Por qué la rama parte de `dev` y no de `main`?

En el desarrollo profesional, ma`main`in es el producto final que ya están usando los clientes, por lo que debe estar siempre perfecto y sin errores. Por el contrario, `dev` es la rama destinada al desarrollo e integración de nuevas funcionalidades, donde se construye y prueba todo lo nuevo. 

Trabajar desde `dev` permite:

* mantener `main` protegida
* integrar cambios progresivamente
* revisar funcionalidades mediante Pull Requests
* resolver conflictos antes de llegar a producción
* seguir un flujo de trabajo profesional y ordenado

De este modo, `feature/opcion-5` desarrolla nuevas funcionalidades del proyecto sin comprometer la estabilidad de la rama principal.

---
# Tarea 3 — Feature Branch B: añadir la Opción 6 (conflicto)


Esta rama debe crearse **antes de hacer el merge de la Tarea 2**, para que ambas ramas (`feature/opcion-5` y `feature/opcion-6`) partan exactamente del mismo punto en `dev`.

Esto es lo que provocará posteriormente el conflicto de merge.

---

## 3.1 Volver a la rama `dev` y Crear la rama `feature/opcion-6`

Primero regresamos a la rama base:

```bash
$ git switch dev
$ git switch -c feature/opcion-6
```

---

## 3.2 

Creamos la nueva rama de trabajo:

```bash
$ git switch -c feature/opcion-6
```

---

## 3.3 Modificar `src/app.tsx`

Abrimos el archivo:

```text
src/app.tsx
```

Dentro del array `OPTIONS`, añadimos la nueva tarjeta:

```ts id="j49n2m"
{
  id: 6,
  title: "Opción 6",
  description: "gitignore",
  message:
    "El fichero .gitignore le dice a Git qué ficheros debe ignorar. Úsalo para excluir ficheros de entorno (.env), dependencias (node_modules) y cualquier cosa que no deba estar en el repositorio.",
  featureFlag: false,
},
```

---

## 3.4 Modificar la Opción 3

Cambiar también el campo:

```ts
description: "Flujo profesional",
```

---

## Importante sobre el conflicto

La rama anterior (`feature/opcion-5`) modificó esa misma línea con este valor:

```ts
description: "Flujo de trabajo",
```

Mientras que esta nueva rama la cambia a:

```ts
description: "Flujo profesional",
```

Ambas ramas parten del mismo punto en `dev`, pero modifican exactamente la misma línea de forma diferente.

Esto provocará un conflicto de merge.

---

## 3.5 Crear el commit

Guardar los cambios y Crear el commit:

```bash
$ git add .
$ git commit -m "feat: añadir Opción 6 y actualizar descripción de Opción 3"
```
---

## 3.6 Subir la rama al fork

Enviar la rama al repositorio remoto:

```bash
$ git push -u origin feature/opcion-6
```

---

# 3 Diario — Explicación

---

## ¿Qué es un conflicto en Git?

Un conflicto en Git ocurre cuando dos ramas modifican la misma parte de un mismo archivo y Git no puede decidir automáticamente cuál de los cambios debe conservar.

Git puede fusionar cambios automáticamente cuando afectan a líneas diferentes, pero si ambas ramas modifican exactamente la misma línea, necesita que el desarrollador intervenga manualmente.

---

## ¿Por qué se produce aquí?

En este caso, tanto `feature/opcion-5` como `feature/opcion-6` parten desde la misma rama `dev`.

Las dos ramas modifican el mismo campo de la Opción 3. La rama 5 con el valor de Flujo de trabajo y la rama 6 con el valor de Flujo Profesional.


Cuando Git intente fusionar ambas ramas, detectará que no puede saber cuál de los dos cambios debe mantenerse, generando un conflicto.

---

# Tarea 4 — Pull Request 1: Feature A a `dev`

---

## 4.1 Crear la Pull Request en GitHub

Abrir una Pull Request en GitHub desde:
![PR Feature A - Files changed](./capturas/Tarea4_1-crearPullRequest-Feature5.png)

---

## 4.2 Título de la Pull Request
![PR Feature A - Files changed](./capturas/Tarea4_2-crearPullReques-Feature5.png)

---

## 4.3 Revisar la pestaña **Files changed**

Antes de hacer merge, abrir la pestaña:
![Revisar Cambios en la Pull Request](./capturas/Tarea4_3-RevisarCambiosPullRequest.png)


---

## 4.4 Mergear la Pull Request

Una vez revisado todo:
![Revisar Cambios en la Pull Request](./capturas/Tarea4_5-Git-Pull.png)


Con esto, los cambios pasan de `feature/opcion-5` a `dev`.

---

## 4.5 Actualizar la rama local `dev`

```bash
$ git switch dev
$ git pull origin dev
```

---

# 4 Diario — Explicación

---

## ¿Qué revisé en la pestaña Files changed?

En la pestaña **Files changed** revisé exactamente qué líneas habían cambiado respecto a la rama `dev`.

Comprobé que:

* la nueva tarjeta de la Opción 5 estaba correctamente añadida
* la modificación de la Opción 3 era la esperada
* no existían cambios accidentales en otras partes del proyecto
* no se habían incluido ficheros innecesarios como dependencias o configuraciones no deseadas

Esto permite asegurar que el Pull Request contiene únicamente los cambios previstos.

---

## ¿Por qué es útil hacerlo antes de mergear?

Revisar esta pestaña ayuda a detectar errores antes de integrar cambios en una rama compartida.

Es especialmente útil porque:

* evita subir errores a la rama de desarrollo
* permite revisar el código antes de aprobarlo
* mejora el control del historial del proyecto
* facilita el trabajo colaborativo
* reduce futuros conflictos y problemas de integración

Es una práctica fundamental en entornos profesionales.

---
---
# Tarea 5 — Pull Request 2: Feature B a `dev` (conflicto)

## 5.1 Crear la Pull Request

Abrir una nueva Pull Request desde:
![PR Feature B con conflicto](./capturas/Tarea5_2_Conflicto_Cant_Automatically_Merge.png)
---

## 5.2 GitHub detectará un conflicto

Como ambas ramas modifican la misma línea de la Opción 3, GitHub no podrá hacer el merge automáticamente.

Aparecerá el aviso de conflicto en rojo.
![PR Feature B con conflicto](./capturas/Tarea5_2b_Conflicto_FilesChanges.png)
---

## 5.3 Resolver el conflicto en local

---

### Paso 1 — Cambiar a la rama correspondiente, Descargar la última versión de `dev` y Fusionar con la rama remota

```bash 
$ git switch feature/opcion-6
$ git fetch origin dev
$ git merge origin/dev
```

Aquí Git detectará el conflicto.

---

### Paso 4 — Abrir el archivo conflictivo

Abrir:

```text
src/app.tsx
```

en Visual Studio Code y localizar:

```text id="s5t8lu"
<<<<<<< HEAD
=======
>>>>>>>
```

![Marcadores de conflicto en VS Code](./capturas/Tarea5_3_ResolucionLocalConflictos.png)

---

### Paso 5 — Resolver manualmente

Decidir qué versión conservar.

En este caso:

```ts
description: "Flujo profesional"
```

Se mantiene esta versión porque pertenece a esta rama (`feature/opcion-6`).

Eliminar los marcadores de conflicto.

---

### Paso 6 — Verificar la aplicación

Ejecutar:

```bash
$ npm run dev
```

Comprobar en el navegador que todas las opciones se muestran correctamente.
![Aplicación final con todas las opciones](./capturas/Tarea5_4_ConflictosResueltos.png)

---

### Paso 7 — Crear commit de resolución

Guardar cambios, hacer commit y push:

```bash
$ git add .
$ git commit -m "merge: resolver conflicto de descripción en Opción 3"

```

### Paso 8 — Subir la rama

```bash
$ git push origin feature/opcion-6
```

---

## 5.4 Volver al PR y hacer merge

Regresar a GitHub.

El conflicto ya habrá desaparecido y se podrá hacer:

```text
Merge Pull Request
```

![Aplicación final con todas las opciones](./capturas/Tarea5_5_MergeSinConflictos.png)
---

## 5.5 Actualizar la rama local `dev`

```bash id="t2p6mw"
$ git switch dev
$ git pull origin dev
```

---

# 5 Diario — Explicación

---

## ¿Qué significan los marcadores de conflicto?

Cuando Git no puede decidir automáticamente qué cambio conservar, inserta marcadores especiales:

Su significado es:

* `<<<<<<< HEAD` → inicio de la versión actual
* `>>>>>>>` → final de la versión que llega desde el merge

Esto permite al desarrollador decidir manualmente qué contenido debe mantenerse.

---

## ¿Qué criterio usé para resolverlo?

En este caso decidí conservar los cambios de mi rama con la opción-6:

```ts
description: "Flujo profesional"
```
porque esa era la modificación correspondiente a la rama `feature/opcion-6`, que era la funcionalidad que estaba integrando en ese momento.

---
# Tarea 6 — Limpieza y cierre del diario


## 6.1 Eliminar las ramas feature en GitHub

Una vez que ambas Pull Requests han sido mergeadas correctamente en `dev`, ya no es necesario mantener las ramas de trabajo.

Desde GitHub:

* Pulsar el botón **Delete branch**
* o acceder a la pestaña **Branches**

y eliminar:

```text
feature/opcion-5
feature/opcion-6
```

![Delete Branches](./capturas/Tarea6_1_DeleteBranches.png)

## 6.2 Eliminar las ramas feature en local

Desde terminal:

```bash
$ git branch -d feature/opcion-5
$ git branch -d feature/opcion-6
```
El parámetro `-d` elimina la rama solo si ya ha sido mergeada correctamente.

---

## 6.3 Verificar ramas restantes

Comprobar que únicamente permanecen:

* `main`
* `dev`

```bash
$ git branch
```
Salida :

```bash
* dev
  main
```

---

## 6.4 Completar `DIARIO.md`

---

## Guardar cambios finales

Añadir el diario y crear commit:

```bash id="u6m3pf"
$ git add DIARIO.md
$ git commit -m "docs: completar diario final de laboratorio Git"
```

Subir al repositorio:

```bash 
$ git push origin dev
```

---

# Diario — Cierre final

---

## Captura 8

Ejecutar:

```bash id="r4k2pm"
$ git log --oneline
```

Ejemplo:

```text id="j7m8sq"
a3f8c21 docs: completar diario final de laboratorio Git
b6d2f90 merge: resolver conflicto de descripción en Opción 3
c8e4a11 feat: añadir Opción 6 y actualizar descripción de Opción 3
d1f7b52 feat: añadir Opción 5 y actualizar descripción de Opción 3
```

Insertar la captura:

```md id="v3p6rx"
![Git log final](./capturas/tarea8-git-log-final.png)
```

---

## Reflexión personal

Lo que me resultó más difícil fue entender correctamente cómo se producen los conflictos de merge y cómo resolverlos sin cometer errores.

Al principio parecía confuso ver los marcadores `<<<<<<<`, `=======` y `>>>>>>>`, porque no estaba claro qué parte pertenecía a cada rama y cuál debía conservarse.

También fue importante comprender la diferencia entre `origin` y `upstream`, así como el motivo por el que las ramas feature deben salir desde `dev` y no desde `main`.

Ahora tiene mucho más sentido el flujo completo de trabajo con ramas, Pull Requests y revisiones antes del merge, ya que permite mantener el proyecto más limpio, organizado y profesional.

Especialmente entendí mejor por qué `main` debe mantenerse estable y cómo `dev` actúa como zona de integración antes de producción.

---

# Tareas opcionales

---

# Opcional 1 — Feature Flag

---

## Modificar el fichero `.env`

Abrir:

```text id="f9m2vw"
.env
```

Buscar:

```env id="p7n4kx"
VITE_FEATURE_OPCION_3=true
```

Cambiar temporalmente a:

```env id="y1r8mz"
VITE_FEATURE_OPCION_3=false
```

---

## Ejecutar la aplicación

```bash id="c5q9pu"
$ npm run dev
```

Comprobar en el navegador que la **Opción 3 desaparece** sin modificar el código fuente.

Esto demuestra cómo funcionan los **feature flags**.

Después, volver a dejar:

```env id="b2v6rx"
VITE_FEATURE_OPCION_3=true
```

y reiniciar el servidor.

---

## Diario — Explicación

### ¿Por qué `.env` no está en Git?

El fichero `.env` suele contener información sensible o específica del entorno local, como:

* credenciales
* claves API
* configuraciones privadas
* variables temporales
* configuraciones distintas entre desarrollo y producción

Por seguridad, este archivo normalmente está incluido en `.gitignore` para evitar subirlo al repositorio.

---

### ¿Para qué sirve `.env.example`?

El archivo `.env.example` sirve como plantilla pública.

Permite indicar:

* qué variables necesita el proyecto
* qué nombres deben tener
* qué configuración mínima es necesaria

pero sin exponer valores reales ni información sensible.

Es una guía para que otros desarrolladores puedan crear su propio `.env`.

---

# Opcional 2 — PR final: `dev` → `main`

---

## Crear Pull Request de release

Abrir una Pull Request desde:

```text id="d6k1py"
dev → main
```

Título:

```text id="m4r8qs"
release: Opciones 5 y 6 + mejoras Opción 3
```

---

## Revisar Files changed

Comprobar que se incluyen:

* Opción 5
* Opción 6
* cambios en Opción 3
* resolución de conflictos
* diario final

Solo cuando todo esté correcto, proceder al merge.

---

## Mergear la release

```text id="t8p3mx"
Merge Pull Request
```

Con esto, los cambios pasan finalmente a producción (`main`).

---

## Actualizar `main` en local

```bash id="n7q2pv"
$ git switch main
```

```bash id="s3v9kr"
$ git pull origin main
```

---

## Diario — Explicación

### ¿Por qué el release se hace desde `dev` y no desde una feature branch?

Porque `dev` actúa como rama de integración donde se reúnen, prueban y validan todas las funcionalidades antes de llegar a producción.

Las feature branches contienen cambios aislados e individuales, pero no garantizan que todo el sistema funcione correctamente en conjunto.

Hacer el release desde `dev` permite:

* validar el conjunto completo de cambios
* resolver conflictos previamente
* asegurar estabilidad antes de producción
* mantener un flujo de trabajo profesional
* proteger la rama `main`

Por eso nunca se debería pasar directamente de una feature branch a `main`, sino primero integrar todo en `dev`.




# Capturas obligatorias

---

| Nº      | Evidencia requerida                                                                 |
| ------- | ----------------------------------------------------------------------------------- |
| Tarea 1 | Terminal con `git remote -v` mostrando `origin` y `upstream`                        |
| Tarea 2 | GitHub con la rama `dev` visible en el desplegable de ramas                         |
| Tarea 3 | La app en el navegador con la Opción 5 recién añadida                               |
| Tarea 4 | El PR de Feature A en GitHub con la pestaña **Files changed** abierta               |
| Tarea 5 | El PR de Feature B mostrando el banner rojo de conflicto                            |
| Tarea 6 | Los marcadores de conflicto (`<<<<<<<`, `=======`, `>>>>>>>`) en Visual Studio Code |
| Tarea 7 | La app en el navegador con todas las opciones visibles tras resolver el conflicto   |
| Tarea 8 | Terminal con `git log --oneline` en `main` mostrando todos los commits              |





