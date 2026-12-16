# Cómo trabajamos con Git (Git Flow)

Esta guía explica cómo se organizan las ramas de Travel Search API, cómo se empieza y se termina una tarea y cómo se publica
una versión. Es el mismo flujo que en el resto de mis proyectos.

---

## 1. Las ramas

```
master   ●───────────────────────●──────────●──────▶   producción (v1.1.0, v1.2.0, v1.2.1…)
          \                     / \        /
develop    ●──●────●──────●────●───●──────●────────▶   integración
               \  /        \  /     \    /
feature/…       ●●          ●●       hotfix/… (sale de master)
```

| Rama | Qué contiene | Reglas |
|---|---|---|
| **`master`** | Lo que está **publicado**. Cada fusión aquí es una versión y lleva una etiqueta `vX.Y.Z` | Nunca se hacen commits directos. Solo recibe `release/*` y `hotfix/*` |
| **`develop`** | Lo **terminado y revisado** que saldrá en la próxima versión. Es la rama por defecto en GitHub | Nunca se hacen commits directos. Recibe `feature/*` mediante *pull request* |
| **`feature/<nombre>`** | **Una** funcionalidad, tarea o arreglo no urgente | Sale de `develop` y vuelve a `develop` |
| **`release/<versión>`** | Preparación de una versión: subir el número y últimos ajustes | Sale de `develop`; vuelve a `master` (con etiqueta) y a `develop` |
| **`hotfix/<versión>`** | Arreglo **urgente** de algo que ya está en producción | Sale de `master`; vuelve a `master` (con etiqueta) y a `develop` |

### Protección de `master` y `develop`

El código está en un **repositorio privado** y GitHub no aplica reglas de protección de ramas en repositorios privados
con la cuenta gratuita. Por eso la protección es **local**: el *hook* `.githooks/pre-commit`
rechaza cualquier commit hecho directamente en `master` o `develop`. Se activa una vez por clon con `git config core.hooksPath .githooks`.

Además:

- `develop` es la rama por defecto: las *pull requests* apuntan ahí sin tener que elegirla.
- Las ramas se borran solas al fusionar su *pull request*. Por eso **nunca** se abre una *pull request* cuyo origen sea
  `master` o `develop`: al fusionarla, GitHub borraría esa rama (pasó en Lumbre con la v1.10.0 y la v1.10.1).
- Se permiten **Squash and merge** (para `feature/*`) y **Create a merge commit** (para `release/*`, `hotfix/*` y
  `sync/*`). *Rebase and merge* está desactivado.

El escaparate público (`<proyecto>-showcase`, sin código) sí tiene el *ruleset* «master y develop solo por pull
request» de GitHub.

### Nombres de las ramas

En minúsculas, con guiones y sin acentos. Que se entienda qué es sin abrirla.

| Tipo de trabajo | Prefijo | Ejemplos |
|---|---|---|
| Funcionalidad, tarea o arreglo que puede esperar | `feature/` | `feature/filtro-por-fecha`, `feature/arreglo-zona-horaria`, `feature/docs-despliegue` |
| Versión | `release/` | `release/1.2.0` |
| Arreglo urgente en producción | `hotfix/` | `hotfix/1.1.1` |

---

## 2. Día a día: una funcionalidad

### Empezar

```bash
git switch develop
git pull
git switch -c feature/nombre-de-la-tarea
```

### Mientras trabajas

Commits pequeños y frecuentes:

```bash
git add -A
git commit -m "Añade el filtro por fecha"
git push -u origin feature/nombre-de-la-tarea   # la primera vez; luego basta con: git push
```

### Terminar

1. Comprueba en local `./mvnw verify` (compila y pasa los tests; la CI además construye la imagen Docker). La CI repite lo mismo en la *pull request*.
2. Abre una *pull request* hacia `develop`:
   ```bash
   gh pr create --base develop --fill
   ```
3. Revisa los cambios en GitHub y fusiónala con **Squash and merge** (deja un único commit limpio en `develop`).
4. Vuelve a `develop` y actualízala: `git switch develop && git pull`.

---

## 3. Publicar una versión

Las versiones siguen [SemVer](https://semver.org/lang/es/): `MAJOR.MINOR.PATCH`. Funcionalidades nuevas suben
MINOR; arreglos, PATCH.

1. Crea la rama de la versión desde `develop` y sube el número:
   ```bash
   git switch develop && git pull
   git switch -c release/X.Y.Z
   ./mvnw versions:set -DnewVersion=X.Y.Z -DgenerateBackupPoms=false   # pom.xml
   git commit -am "Prepara la versión X.Y.Z"
   git push -u origin release/X.Y.Z
   ```
2. Abre la *pull request* hacia `master` y fusiónala con **Create a merge commit**:
   ```bash
   gh pr create --base master --title "Versión X.Y.Z" --fill
   ```
3. Etiqueta la versión en `master`:
   ```bash
   git switch master && git pull
   git tag -a vX.Y.Z -m "Versión X.Y.Z"
   git push origin vX.Y.Z
   ```
4. Devuelve los cambios a `develop` desde una rama temporal `sync/vX.Y.Z` sacada de `master` (nunca con una
   *pull request* cuyo origen sea `master`), también con **Create a merge commit**:
   ```bash
   git switch master && git pull
   git switch -c sync/vX.Y.Z
   git push -u origin sync/vX.Y.Z
   gh pr create --base develop --head sync/vX.Y.Z --title "master → develop tras la versión X.Y.Z" --body "Sincroniza develop con la versión publicada."
   ```
5. Actualiza el escaparate público con la documentación y capturas de la versión:
   ```bash
   node scripts/sync-showcase.mjs
   ```
   Copia a `<proyecto>-showcase` lo que indica `showcase.config.json` (README, `docs/`, capturas), sin código, y lo
   fusiona allí siguiendo también Git Flow.

---

## 4. Arreglo urgente (hotfix)

Para algo roto en producción que no puede esperar a la siguiente versión:

```bash
git switch master && git pull
git switch -c hotfix/X.Y.Z
# arreglo + subir la versión (PATCH) como en el paso 1 de la sección 3
git commit -am "Arregla …"
git push -u origin hotfix/X.Y.Z
gh pr create --base master --fill
```

Después, igual que en una versión: fusión con **Create a merge commit**, etiqueta `vX.Y.Z`, rama `sync/vX.Y.Z` hacia
`develop` y escaparate.

---

## 5. Qué se despliega y dónde

| Rama | Resultado |
|---|---|
| `master` | **Producción** en Vercel: [travel-api.adrianmartinezmedina.dev](https://travel-api.adrianmartinezmedina.dev), con la base de datos de la demo (Neon) |
| `develop`, `feature/*`, `release/*` | **Nada.** Solo despliega `master`: el resto de ramas está desactivado en `vercel.json` (`git.deploymentEnabled`), porque el plan Hobby permite 100 despliegues al día para toda la cuenta y el 04/12/2026 las vistas previas lo agotaron (24 h sin poder desplegar). La CI de GitHub ya construye cada rama; para una vista previa puntual, `vercel` desde la CLI. |
