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

# Diario — Explicación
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





