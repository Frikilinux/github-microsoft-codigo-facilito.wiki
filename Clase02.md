# Clase 02 Bootcamp de GitHub Foundations

## Comandos básicos de Git y su descripción

### Inicialización

- `git init`  
  Inicializa un nuevo repositorio Git en el directorio actual.

### Estado y seguimiento

- `git status`  
  Muestra el estado del repositorio: archivos modificados, en staging o sin seguimiento.

- `git diff`  
  Muestra los cambios entre el working directory y el área de staging.

- `git diff --staged`  
  Muestra los cambios que ya están en staging pero aún no han sido commiteados.

### Añadir archivos

- `git add <archivo>`  
  Añade un archivo específico al área de staging.

- `git add .`  
  Añade todos los cambios del directorio actual y sus subdirectorios al staging.

- `git add -A` / `git add --all`  
  Añade todos los archivos modificados, nuevos o eliminados al área de staging.

### Commits

- `git commit -m "mensaje"`  
  Crea un commit con los cambios en staging y un mensaje descriptivo.

- `git commit --amend`  
  Modifica el último commit: puedes cambiar su mensaje o añadir nuevos cambios que olvidaste incluir. **Nota:** Úsalo solo si aún no has hecho `push`.

- `git show [hash]`  
   Muestra detalles de un commit específico (por defecto, el último).

> [!NOTE]
> Un commit en Git es una instantánea de los cambios realizados en el proyecto en un momento específico. Representa un punto en el historial del repositorio al que puedes regresar si es necesario. Cada commit incluye un mensaje descriptivo que ayuda a entender los cambios realizados y un identificador único (hash) que lo distingue de otros commits.
>
> Documentación:
>
> [Sugerencias para un buen commit](https://www.conventionalcommits.org/es/v1.0.0/)

### Historial

- `git log`  
  Muestra el historial completo de commits.

- `git log --oneline`  
  Muestra el historial en formato compacto (una línea por commit).

- `git log --oneline --graph`  
  Muestra el historial en formato gráfico.

### Ramas

- `git branch`  
  Lista todas las ramas y muestra en cuál estás.

- `git checkout <rama>`  
  Cambia a otra rama.

- `git checkout -b <nueva-rama>`  
  Crea y cambia a una nueva rama.

- `git merge <rama>`  
  Fusiona la rama indicada con la rama actual.

### Control remoto

- `git clone <url>`  
  Clona un repositorio remoto.

- `git remote -v`  
  Muestra las URLs del repositorio remoto (fetch y push).

- `git push`  
  Envía los commits locales al repositorio remoto.

- `git pull`  
  Trae y fusiona los últimos cambios del repositorio remoto.

### Reset y limpieza

- `git reset <archivo>`  
  Quita el archivo del staging (sin perder los cambios locales).

- `git reset --hard`  
  Restaura el working directory al último commit. **Nota:** Pierde cambios no guardados.

### Stash (guardar cambios temporalmente)

- `git stash`  
  Guarda temporalmente los cambios que no están listos para hacer commit, dejándote con un working directory limpio.

- `git stash list`  
  Muestra una lista de los cambios almacenados.

- `git stash apply`  
  Aplica los últimos cambios guardados sin eliminarlos del stash.

- `git stash pop`  
  Aplica los últimos cambios guardados y los elimina del stash.

- `git stash drop`  
  Elimina una entrada específica del stash.

- `git stash clear`  
  Borra todas las entradas del stash.

---

## GitFlow: ¿Qué es y cómo funciona?

### ¿Qué es GitFlow?

GitFlow es un modelo de ramificación para proyectos en Git, propuesto por **Vincent Driessen**, que organiza el desarrollo en varias ramas con roles específicos. Está pensado para facilitar la colaboración y el control de versiones en equipos de desarrollo.

### ¿Cómo funciona GitFlow?

GitFlow define las siguientes ramas:

- **`main`**  
  Contiene siempre el código en producción, estable y listo para ser lanzado.

- **`develop`**  
  Rama donde se integran todas las nuevas funcionalidades antes de llegar a producción.

- **`feature/<nombre>`**  
  Se crean desde `develop` para trabajar en nuevas características. Se fusionan de vuelta en `develop`.

- **`release/<versión>`**  
  Se crean desde `develop` cuando se quiere preparar un nuevo lanzamiento. Se fusionan en `main` y `develop`.

- **`hotfix/<nombre>`**  
  Se crean desde `main` para corregir errores críticos en producción. Se fusionan en `main` y `develop`.

---

### Ejemplos prácticos

#### Crear una nueva funcionalidad (feature)

```sh
git checkout develop
git checkout -b feature/login-feature
# trabajar en el código...
git add .
git commit -m "Implementa la funcionalidad de inicio de sesión"
git checkout develop
git merge feature/login-feature
git branch -d feature/login-feature
```

#### Crear otra funcionalidad (feature)

```sh
git checkout develop
git checkout -b release/v1.0
# pruebas y ajustes...
git checkout main
git merge release/v1.0
git checkout develop
git merge release/v1.0
git branch -d release/v1.0
```

#### Corregir errores en producción (hotfix):

```sh
git checkout main
git checkout -b hotfix/fix-login-bug
# corregir el bug...
git add .
git commit -m "Corrige error en login"
git checkout main
git merge hotfix/fix-login-bug
git checkout develop
git merge hotfix/fix-login-bug
git branch -d hotfix/fix-login-bug
```

> [!NOTE]
>
> **Ventajas de GitFlow**
>
> Mejora la organización del trabajo en equipo.
>
> Facilita la entrega continua con ramas bien definidas.
>
> Disminuye errores en fusiones complejas.
>
> Ideal para proyectos con múltiples versiones o entornos.
>
> Permite corregir errores en producción sin afectar el desarrollo activo.

### ¿Existe una rama `staging` en GitFlow?

En el modelo **GitFlow clásico**, las ramas principales son:

- **`main`**: contiene el código listo para producción.
- **`develop`**: integra las nuevas funcionalidades antes de pasar a producción.
- **`feature/*`**: ramas para desarrollar nuevas funcionalidades.
- **`release/*`**: ramas para preparar versiones estables.
- **`hotfix/*`**: ramas para corregir errores críticos directamente en producción.

---

#### ¿Y qué pasa con la rama `staging`?

Aunque **`staging` no forma parte del GitFlow original**, muchos equipos la incluyen como una rama **intermedia entre `develop` y `main`** para gestionar entornos de **pre-producción**. Sus usos comunes son:

- Probar la versión final antes de lanzarla.
- Simular el entorno de producción.
- Tener un entorno de QA (Quality Assurance) separado.

---

#### Tabla resumen

| Rama      | ¿En GitFlow oficial? | Propósito                                                                |
| --------- | -------------------- | ------------------------------------------------------------------------ |
| `main`    | ✅                   | Producción                                                               |
| `develop` | ✅                   | Desarrollo e integración                                                 |
| `feature` | ✅                   | Nuevas funcionalidades                                                   |
| `release` | ✅                   | Preparar lanzamientos                                                    |
| `hotfix`  | ✅                   | Corregir bugs críticos en producción                                     |
| `staging` | ❌ (personalizado)   | Entorno previo a producción para pruebas finales y validación de calidad |
