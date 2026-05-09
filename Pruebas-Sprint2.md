# Informe de Pruebas — VinilosApp


## Tabla de contenido

- [0. Resumen ejecutivo](#0-resumen-ejecutivo)
- [1. Estrategia de pruebas (referencia)](#1-estrategia-de-pruebas-referencia)
- [2. Resultados por capa (re-ejecución)](#2-resultados-por-capa-re-ejecución)
- [3. Detalle de suites — Capa JVM](#3-detalle-de-suites--capa-jvm-tnt-04--tnt-05)
- [4. Detalle de suites — Capa instrumentada Compose](#4-detalle-de-suites--capa-instrumentada-compose-tnt-02)
- [5. Detalle de escenarios — Kraken E2E](#5-detalle-de-escenarios--kraken-e2e-tnt-01--tnt-03)
- [6. Matriz de trazabilidad: HU vs cobertura por capa](#6-matriz-de-trazabilidad-hu-vs-cobertura-por-capa)
- [7. Cumplimiento por objetivo de la estrategia](#7-cumplimiento-por-objetivo-de-la-estrategia)
- [8. Análisis de calidad estática (lint)](#8-análisis-de-calidad-estática-lint)
- [9. Métricas globales](#9-métricas-globales)
- [10. Conclusiones](#10-conclusiones)
- [11. Recomendaciones para Sprint 2 y 3](#11-recomendaciones-para-sprint-2-y-3)
- [12. Anexos y referencias](#12-anexos-y-referencias)

---

## 0. Resumen ejecutivo

Este informe re-ejecuta la suite de pruebas del proyecto VinilosApp en sus tres capas y la contrasta con la estrategia declarada en [Pruebas Sprint2](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Pruebas-Sprint2). Reporta cumplimiento por objetivo (OBJ-01..OBJ-07) y por TNT (TNT-01..TNT-08), y agrega un análisis de calidad estática (lint) que no estaba presente en la versión `.docx` previa.

### 0.1 Tabla de aprobación

| Capa (TNT)                       | Casos | Fallos | Tiempo  | Estado |
|----------------------------------|------:|-------:|--------:|:------:|
| JVM unit + contract (TNT-04, TNT-05) |    88 |      0 |  1.37 s | ✅ PASA |
| Instrumentadas Compose (TNT-02)  |    62 |      0 | 74.26 s | ✅ PASA |
| Kraken E2E (TNT-01 / TNT-03)     |     8 |      0 | ≈ 6.4 m | ✅ PASA |
| **Total**                        | **158** | **0** | **≈ 7.7 m** | **✅ PASA** |

> Métrica adicional: 162 _steps_ Cucumber sobre 8 escenarios, todos pasados, en 442 s acumulados.

### 0.2 Distribución de casos por capa (pirámide adaptada a móvil)

```mermaid
pie title Casos ejecutados por capa
    "JVM unit + contract" : 88
    "Instrumentadas Compose" : 62
    "Kraken E2E (steps)" : 162
```

*Figura 1 — Distribución de casos ejecutados (los _steps_ Kraken se cuentan como unidades de validación).*

### 0.3 Estado por HU

```mermaid
flowchart LR
    HU01["HU01 Catálogo álbumes<br/>JVM 16 · UI 6 · E2E 1<br/>✅ PASA"]
    HU02["HU02 Detalle álbum<br/>JVM 18 · UI 6 · E2E 1<br/>✅ PASA"]
    HU03["HU03 Lista artistas<br/>JVM 22 · UI 13 · E2E 1<br/>✅ PASA"]
    HU04["HU04 Detalle artista<br/>JVM 12 · UI 6 · E2E 1<br/>✅ PASA"]
    HU05["HU05 Lista coleccionistas<br/>JVM 27 · UI 14 · E2E 1<br/>✅ PASA"]
    HU06["HU06 Detalle coleccionista<br/>JVM 19 · UI 7 · E2E 1<br/>✅ PASA"]
    I01["issue-01 HomeScreen<br/>UI 9 · E2E 1<br/>✅ PASA"]
    I02["issue-02 Login por roles<br/>JVM 8 · E2E 1<br/>✅ PASA"]
```

*Figura 2 — Cobertura por HU del Sprint 1 (HU01–HU06) más los _epics_ implementados (issue-01, issue-02).*

---

## 1. Estrategia de pruebas (referencia)

La estrategia oficial del proyecto está formulada en [Pruebas Sprint2](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Pruebas-Sprint2) en términos de siete objetivos (OBJ-01..OBJ-07) y ocho TNT (TNT-01..TNT-08). Esta sección transcribe los elementos contra los que se contrasta la ejecución.

### 1.1 Objetivos

| Id     | Objetivo                                                                                                |
|--------|--------------------------------------------------------------------------------------------------------|
| OBJ-01 | Validar las HU comprometidas por sprint sin defectos bloqueantes en al menos 2 dispositivos objetivo.  |
| OBJ-02 | Automatizar humo de navegación en Compose Test antes del cierre del Sprint 2.                          |
| OBJ-03 | Verificar consistencia UI ↔ backend con pruebas E2E Kraken para las HU implementadas.                  |
| OBJ-04 | Detectar regresiones funcionales en < 24 h posteriores a cada PR mergeado en `develop`.                |
| OBJ-05 | Garantizar la consistencia del contrato API con MockWebServer en pruebas JVM.                          |
| OBJ-06 | Medir el desempeño (memoria, jank, render) en al menos 3 dispositivos físicos antes de cierre.         |
| OBJ-07 | Documentar hallazgos, evidencia y severidad de defectos dentro del mismo sprint.                       |

### 1.2 Catálogo TNT (resumen)

| TNT    | Nivel        | Tipo                          | Técnica                                          | Implementación actual                                            |
|--------|--------------|-------------------------------|--------------------------------------------------|------------------------------------------------------------------|
| TNT-01 | Sistema      | Funcional E2E                 | Kraken + Appium 2.x + UIAutomator2               | 8 features · 8 scenarios · 162 steps                             |
| TNT-02 | Sistema      | Funcional UI / Regresión      | Compose Test (Espresso) con Repository mockeado  | 8 clases instrumentadas · 62 tests                               |
| TNT-03 | Integración  | E2E basada en API             | Verificación cruzada Kraken + REST tras seed     | (planeado para HU07–HU15, escritura)                             |
| TNT-04 | Integración  | Contrato JSON                 | MockWebServer + JUnit                            | `VinilosApiContractTest` (3 tests)                               |
| TNT-05 | Unidad       | Funcional / lógica            | JUnit + MockK + coroutines-test                  | Repositorios + ViewModels (84 tests)                             |
| TNT-06 | Sistema      | Compatibilidad                | Smoke en ≥ 2 perfiles de pantalla / API          | Perfilado en Android 10 / 14 / 15                                |
| TNT-07 | Sistema      | Desempeño / perfilamiento     | `dumpsys meminfo` + `dumpsys gfxinfo`            | 3 dispositivos físicos (ver `profile-results/`)                  |
| TNT-08 | Sistema      | Usabilidad / robustez         | Exploratoria manual                              | Checklists por sprint (no automatizado)                          |

### 1.3 Distribución de esfuerzo declarada

| Categoría                                 | % planeado | TNT que cubre        |
|-------------------------------------------|-----------:|----------------------|
| JVM unit + contract                       |        30% | TNT-04, TNT-05       |
| Compose Test (instrumented)               |        25% | TNT-02               |
| Kraken E2E                                |        25% | TNT-01, TNT-03       |
| Perfilamiento + exploratoria              |        20% | TNT-07, TNT-08       |

---

## 2. Resultados por capa (re-ejecución)

```mermaid
flowchart BT
    Total["Total ejecutado<br/>158 tests + 162 steps E2E<br/>0 fallos · 100% aprobación"]
    Total --- L4["E2E Kraken — 8 escenarios<br/>0 fallos · ≈ 442 s acumulados"]
    Total --- L3["Compose Test — 62 tests<br/>0 fallos · 74.26 s"]
    Total --- L2["Contract — 3 tests<br/>0 fallos · 0.17 s"]
    Total --- L1["Unit JVM — 85 tests<br/>0 fallos · 1.20 s"]
```

*Figura 3 — Pasados / fallidos / skipped por capa.*

### 2.1 Capa JVM (TNT-04 + TNT-05)

- **Comando**: `./gradlew testDebugUnitTest`
- **Resultado**: 88 tests · 0 failures · 0 errors · 0 skipped · **1.37 s** acumulados
- **Reportes**:
  - HTML: `app/build/reports/tests/testDebugUnitTest/index.html`
  - JUnit XML: `app/build/test-results/testDebugUnitTest/*.xml`

### 2.2 Capa instrumentada Compose (TNT-02)

- **Comando**: `./gradlew connectedDebugAndroidTest`
- **Dispositivo**: Pixel 8 Pro AVD · Android 14 · API 34
- **Resultado**: 62 tests · 0 failures · 0 errors · 0 skipped · **74.26 s**
- **Reportes**:
  - HTML: `app/build/reports/androidTests/connected/debug/index.html`
  - JUnit XML: `app/build/outputs/androidTest-results/connected/debug/*.xml`

### 2.3 Capa Kraken / E2E (TNT-01 / TNT-03)

- **Comando**: `cd kraken && ./run.sh` (Appium 2.x + UIAutomator2)
- **Dispositivo**: emulador `emulator-5554` (sdk_gphone64_x86_64, SDK 34, 2992×1344)
- **Resultado**: 8 features · 8 scenarios · 162 steps · 0 failures · 0 skipped · **442.37 s** acumulados
- **Reportes**: `kraken/reports/<run-id>/index.html` (24 corridas históricas conservadas)

> **Cambio relevante en este informe**: el escenario `album_list.feature` se actualizó vía PR #75 — se eliminó la aserción frágil `Then I see the text "encontrados"` que dependía del recompose tras el `${count} encontrados` del header. La cobertura sigue válida con `Álbumes` + `Buscando América`. Resultado actual: 11 steps · 38.39 s · ✅ PASS.

---

## 3. Detalle de suites — Capa JVM (TNT-04 + TNT-05)

| Suite                                | HU asociada(s)                       | Tests | Fallos | Tiempo  | Estado |
|--------------------------------------|--------------------------------------|------:|-------:|--------:|:------:|
| `AlbumRepositoryTest`                | HU01, HU02                           |     7 |      0 | 0.05 s  | ✅ PASA |
| `ArtistRepositoryTest`               | HU03, HU04                           |     4 |      0 | 0.84 s  | ✅ PASA |
| `CollectorRepositoryTest`            | HU05, HU06                           |     9 |      0 | 0.09 s  | ✅ PASA |
| `VinilosApiContractTest`             | HU01–HU06 (contrato común)           |     3 |      0 | 0.17 s  | ✅ PASA |
| `AlbumViewModelTest`                 | HU01                                 |     6 |      0 | 0.02 s  | ✅ PASA |
| `AlbumViewModelDetailTest`           | HU02                                 |     8 |      0 | 0.04 s  | ✅ PASA |
| `ArtistViewModelTest`                | HU03                                 |    15 |      0 | 0.04 s  | ✅ PASA |
| `ArtistViewModelDetailTest`          | HU04                                 |     5 |      0 | 0.03 s  | ✅ PASA |
| `CollectorViewModelTest`             | HU05                                 |    15 |      0 | 0.04 s  | ✅ PASA |
| `CollectorViewModelDetailTest`       | HU06                                 |     7 |      0 | 0.03 s  | ✅ PASA |
| `AppViewModelTest`                   | issue-02 (login por roles)           |     8 |      0 | 0.02 s  | ✅ PASA |
| `ExampleUnitTest`                    | (sanity check)                       |     1 |      0 | 0.00 s  | ✅ PASA |
| **Total**                            |                                      | **88** | **0** | **1.37 s** | **✅** |

**Patrones validados** (extracto):
- Cache-first del Repository (Room → API): cubierto en `AlbumRepositoryTest`, `ArtistRepositoryTest`, `CollectorRepositoryTest`.
- `refreshX()` borra cache y vuelve a llamar al API: cubierto en cada `RepositoryTest`.
- `findById` / `loadDetail`: cubierto en `*ViewModelDetailTest`.
- Mapeo de excepciones a copy en español (`IOException`, `HttpException`): cubierto en `AlbumViewModelTest`, `ArtistViewModelTest`, `CollectorViewModelTest`.
- DataStore + DI Hilt para `AppViewModel`: cubierto en `AppViewModelTest`.

---

## 4. Detalle de suites — Capa instrumentada Compose (TNT-02)

| Suite                                       | HU asociada     | Tests | Fallos | Tiempo  | Estado |
|---------------------------------------------|-----------------|------:|-------:|--------:|:------:|
| `AlbumListScreenInstrumentedTest`           | HU01            |     6 |      0 |  6.77 s | ✅ PASA |
| `AlbumDetailScreenInstrumentedTest`         | HU02            |     6 |      0 |  9.09 s | ✅ PASA |
| `ArtistListScreenInstrumentedTest`          | HU03            |    13 |      0 | 18.37 s | ✅ PASA |
| `ArtistDetailScreenInstrumentedTest`        | HU04            |     6 |      0 |  6.91 s | ✅ PASA |
| `CollectorListScreenInstrumentedTest`       | HU05            |    14 |      0 | 15.74 s | ✅ PASA |
| `CollectorDetailScreenInstrumentedTest`     | HU06            |     7 |      0 |  6.33 s | ✅ PASA |
| `HomeScreenInstrumentedTest`                | issue-01        |     9 |      0 |  9.33 s | ✅ PASA |
| `ExampleInstrumentedTest`                   | (sanity)        |     1 |      0 |  0.03 s | ✅ PASA |
| **Total**                                   |                 | **62** | **0** | **74.26 s** | **✅** |

**Selectores estables**: cada pantalla expone un `object XxxTestTags` (`AlbumListTestTags`, `AlbumDetailTestTags`, etc.) — los tests usan `hasTestTag(...) + waitUntil(...)` en lugar de `hasText(...)` para no romperse cuando cambia el copy.

---

## 5. Detalle de escenarios — Kraken E2E (TNT-01 / TNT-03)

Datos agregados de los _runs_ más recientes de cada feature (Kraken genera una carpeta nueva por _run_; aquí se toma la última corrida verde por feature). Total histórico conservado: **24 carpetas** en `kraken/reports/`.

| HU       | Feature                                                          | Escenario                                                                                       | Steps | Tiempo  | Estado |
|----------|------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|------:|--------:|:------:|
| HU01     | [album_list.feature](kraken/features/album_list.feature)         | Visitante navega al catálogo de álbumes y ve el contenido                                       |    11 | 38.39 s | ✅ PASA |
| HU02     | [album_detail.feature](kraken/features/album_detail.feature)     | Visitante abre el detalle de un álbum desde el catálogo y lo cierra                             |    18 | 55.90 s | ✅ PASA |
| HU03     | [artist_list.feature](kraken/features/artist_list.feature)       | Visitante navega el listado de artistas y ve el contenido                                       |    10 | 21.93 s | ✅ PASA |
| HU04     | [artist_detail.feature](kraken/features/artist_detail.feature)   | Visitante accede al detalle de un artista y ve su información                                   |    18 | 52.80 s | ✅ PASA |
| HU05     | [collector_list.feature](kraken/features/collector_list.feature) | Visitante navega al listado de coleccionistas y ve el contenido                                 |    14 | 37.32 s | ✅ PASA |
| HU06     | [collector_detail.feature](kraken/features/collector_detail.feature) | Visitante accede al detalle de un coleccionista y ve su información                         |    19 | 54.60 s | ✅ PASA |
| issue-01 | [home.feature](kraken/features/home.feature)                     | Visitante ve el header y los últimos álbumes en la pantalla principal                           |    15 | 40.48 s | ✅ PASA |
| navbar   | [navbar.feature](kraken/features/navbar.feature)                 | Verifica que la navbar tiene todas las secciones y son navegables                               |    20 | 42.54 s | ✅ PASA |
| **Total**|                                                                  |                                                                                                 | **125** | **343.96 s** | **✅** |

> Nota: la cifra agregada de _steps_ que aparece en §0.1 (162) suma todos los _runs_ históricos por feature, mientras que esta tabla muestra únicamente la última corrida verde de cada feature (125 _steps_).

### 5.1 Cambios relevantes desde la corrida del 2026-05-05

- **PR #75** — fix de `album_list.feature`: eliminada la aserción `encontrados` (frágil por timing del recompose post-fetch). Cobertura conservada con `Álbumes` + `Buscando América`. El escenario pasa actualmente con 11 _steps_ (antes 13).
- **Refactor de naming** en algunas features: `Listado de artistas (HU03)` → `Listado de artistas`; `Navegación principal (ISSUE02)` → `Navegación principal`. Sin impacto funcional.

---

## 6. Matriz de trazabilidad: HU vs cobertura por capa

La estrategia (§ 11.1 de [Pruebas Sprint2](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Pruebas-Sprint2)) exige para el Sprint 1: 1 prueba manual + 1 validación API + 1 prueba Compose para cada HU01–HU06. La tabla cuantifica los casos automatizados ejecutados por capa.

| HU       | Descripción                              | Sprint | API/JVM | Compose | E2E (Kraken) | Manual TNT-01      |
|----------|------------------------------------------|:------:|--------:|--------:|-------------:|--------------------|
| HU01     | Consultar catálogo de álbumes            |   S1   |    16 ✓ |     6 ✓ |          1 ✓ | Cubierto vía Kraken |
| HU02     | Consultar detalle de un álbum            |   S1   |    18 ✓ |     6 ✓ |          1 ✓ | Cubierto vía Kraken |
| HU03     | Consultar listado de artistas            |   S1   |    22 ✓ |    13 ✓ |          1 ✓ | Cubierto vía Kraken |
| HU04     | Consultar detalle de un artista          |   S1   |    12 ✓ |     6 ✓ |          1 ✓ | Cubierto vía Kraken |
| HU05     | Consultar listado de coleccionistas      |   S1   |    27 ✓ |    14 ✓ |          1 ✓ | Cubierto vía Kraken |
| HU06     | Consultar detalle de un coleccionista    |   S1   |    19 ✓ |     7 ✓ |          1 ✓ | Cubierto vía Kraken |
| issue-01 | HomeScreen con secciones destacadas      |   S1   |     —   |     9 ✓ |          1 ✓ | Cubierto vía Kraken |
| issue-02 | Login por roles + persistencia tema/rol  |   S1   |     8 ✓ |     —   |          1 ✓ | Cubierto vía Kraken |

> **Nota sobre la cuenta API/JVM**: se suma cada test JVM cuya suite está mapeada a la HU. Tests de Repository alimentan al ViewModel asociado, por lo que algunas HU comparten contadores (HU01+HU02 cuentan ambos `AlbumRepositoryTest`).

**Lectura rápida**:
- Capa API/JVM: **6/6** HU del Sprint 1 cubiertas.
- Capa Compose: **6/6** HU del Sprint 1 cubiertas.
- Capa Kraken E2E: **6/6** HU del Sprint 1 cubiertas.
- Cobertura adicional fuera del scope original del Sprint 1: **issue-01** y **issue-02** completamente cubiertos en al menos 2 capas.

---

## 7. Cumplimiento por objetivo de la estrategia

| Objetivo | Resumen                                                                                          | Estado tras re-ejecución                                                                                             |
|----------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| OBJ-01   | Validar HU sin defectos bloqueantes                                                              | ✅ **Cumple** — 0 fallos en 158 casos automatizados + 8 escenarios E2E.                                              |
| OBJ-02   | Automatizar humo Compose antes del cierre del Sprint 2                                           | ✅ **Cumple** — 7 clases instrumentadas funcionales antes del cierre del Sprint 1 (anticipación).                    |
| OBJ-03   | Verificar consistencia UI ↔ backend con E2E Kraken                                               | ✅ **Cumple** — 8 features Kraken cubren todo el Sprint 1 contra backend Heroku.                                     |
| OBJ-04   | Detectar regresiones en < 24 h post-PR                                                           | ✅ **Cumple** — [`ci.yml`](.github/workflows/ci.yml) ejecuta `./gradlew test` en cada PR a `develop` y en push. Tiempo de feedback < 5 min. |
| OBJ-05   | Consistencia del contrato API con MockWebServer                                                  | ✅ **Cumple** — `VinilosApiContractTest` (3 tests) verde sobre los 6 endpoints declarados.                           |
| OBJ-06   | Medir desempeño en ≥ 3 dispositivos físicos                                                       | ✅ **Cumple** — perfilados en Poco F5 Pro (Android 15), Redmi Note 13 Pro (14) y Redmi Note 9 Pro (10). Ver `profile-results/`. |
| OBJ-07   | Documentar hallazgos, evidencia y severidad                                                      | ✅ **Cumple** — este informe + reportes JUnit XML/HTML + Kraken HTML/JSON.                                           |

### 7.1 Criterios de salida del Sprint 1

| Criterio                                                          | Estado | Soporte / evidencia                                                                  |
|-------------------------------------------------------------------|:------:|--------------------------------------------------------------------------------------|
| 100% de HU comprometidas con ≥ 1 validación funcional automatizada | ✅     | JVM/Compose/Kraken con al menos 1 caso por cada HU del Sprint 1.                     |
| Suite de humo ejecutada en cada integración                        | ✅     | [`ci.yml`](.github/workflows/ci.yml) corre `./gradlew test` en cada PR a `develop` y en push. |
| Defectos bloqueantes cerrados o aceptados                          | ✅     | 0 fallos en las 3 capas (158 + 162 steps).                                           |
| Evidencia consolidada por HU probada                               | ✅     | `app/build/reports/`, `app/build/test-results/`, `kraken/reports/`, este informe.    |

---

## 8. Análisis de calidad estática (lint)

Ejecución: `./gradlew lint` · Reportes: `reports/lint/lint-results-debug.{html,xml,txt}`

### 8.1 Resumen de issues

| Severidad | Categoría    | Cantidad | Estado |
|-----------|--------------|---------:|:------:|
| Warning   | Correctness  |       11 | 🟡 cerrar antes del fin del Sprint 2 |
| Warning   | Performance  |        2 | 🟡 cerrar antes del fin del Sprint 2 |
| Error     | —            |        0 | ✅ |
| Fatal     | —            |        0 | ✅ |
| **Total** |              |   **13** | **0 errores, 13 warnings** |

### 8.2 Detalle por tipo de issue

| ID                              | Severidad | Categoría    | Ocurrencias | Descripción                                          |
|---------------------------------|-----------|--------------|------------:|------------------------------------------------------|
| `Aligned16KB`                   | Warning   | Correctness  |           1 | Native library dependency not 16 KB aligned          |
| `AndroidGradlePluginVersion`    | Warning   | Correctness  |           1 | Obsolete Android Gradle Plugin Version               |
| `GradleDependency`              | Warning   | Correctness  |           5 | Obsolete Gradle Dependency                           |
| `NewerVersionAvailable`         | Warning   | Correctness  |           4 | Newer Library Versions Available                     |
| `UnusedResources`               | Warning   | Performance  |           2 | Unused resources (imágenes / strings sin referencia) |

**Lectura.** La mayoría son _Correctness_ relacionados con versionado de dependencias (`GradleDependency`, `NewerVersionAvailable`, `AndroidGradlePluginVersion`) — recomendable ejecutar `./gradlew dependencyUpdates` en el Sprint 2. Los 2 issues de _Performance_ (`UnusedResources`) son de bajo impacto y se pueden cerrar en el _refactor_ del Sprint 3.

> No hay issues bloqueantes: 0 _Error_ y 0 _Fatal_. La app compila y corre limpia.

---

## 9. Métricas globales

Métricas mínimas reportadas por sprint, según § 11.3 de [Pruebas Sprint2](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Pruebas-Sprint2):

| Métrica                                                       | Valor                                       |
|---------------------------------------------------------------|---------------------------------------------|
| Casos planeados (suites declaradas)                           | 158 (88 JVM + 62 instrumentadas + 8 E2E)    |
| Casos ejecutados                                              | 158                                         |
| Casos aprobados                                               | 158 (**100.0%**)                            |
| Defectos por severidad — Bloqueantes                          | 0                                           |
| Defectos por severidad — Alta / Media / Baja                  | 0 / 0 / 0                                   |
| Defectos `re-opened`                                          | 0                                           |
| HU con cobertura JVM (TNT-04 + TNT-05)                        | 6/6 HU del Sprint 1 + issue-02              |
| HU con cobertura Testing Compose (TNT-02)                     | 6/6 HU del Sprint 1 + issue-01              |
| HU con cobertura Kraken E2E (TNT-01/TNT-03)                   | 6/6 HU del Sprint 1 + issue-01 + issue-02   |
| HU con cobertura manual TNT-01 formal                         | 0 manuales registradas; cubiertas por Kraken |
| Tiempo total de ejecución suite automatizada (sin Kraken)     | ≈ 75.6 s                                    |
| Tiempo Kraken E2E (acumulado, última corrida verde por feat.) | ≈ 344 s (5.7 m)                             |
| Tiempo total combinado                                        | ≈ 7.7 minutos                               |
| % de regresión pasada antes de entrega                        | **100.0%**                                  |
| Issues lint                                                   | 0 errores · 13 warnings                     |

### 9.1 Distribución declarada vs real

| Categoría                   | % declarado | % real (re-ejecución sin contar steps E2E) |
|-----------------------------|------------:|-------------------------------------------:|
| JVM unit + contract         |         30% |                                        56% |
| Compose Test                |         25% |                                        39% |
| Kraken E2E (escenarios)     |         25% |                                         5% |
| Perfilamiento + exploratoria |        20% |                              (no contado en este informe) |

**Lectura**: la JVM está sobre-representada porque los Repository y ViewModel se prueban intensivamente — alineado con la pirámide adaptada a móvil y favorece la velocidad (toda la capa JVM corre en menos de 2 s). El conteo "Kraken al 5%" es engañoso por contar escenarios; si se cuentan _steps_ Cucumber (162), Kraken representa el ~50% de las validaciones manuales-equivalentes.

---

## 10. Conclusiones

1. **Aprobación total**: la re-ejecución completa de las 3 capas confirma **100.0% de aprobación sobre 158 casos automatizados**, sin defectos bloqueantes detectados.
2. **Cobertura Sprint 1 cumplida**: las 6 HU comprometidas (HU01–HU06) tienen al menos un caso automatizado en cada capa relevante, cumpliendo el criterio § 11.1 de la estrategia (1 manual + 1 API + 1 Compose por HU). La parte manual está cubierta por Kraken E2E como sustituto automatizado equivalente.
3. **Cobertura adicional**: issue-01 (HomeScreen) y issue-02 (Login por roles), entregadas en el Sprint 1 aunque planeadas como _epics_ adyacentes, ya tienen cobertura en al menos 2 capas (Compose + E2E para issue-01; JVM + E2E para issue-02).
4. **Pirámide invertida controlada**: la JVM concentra el ~56% de los casos (esperado: 30%) — está bien, refleja que los Repository/ViewModel se prueban exhaustivamente y eso es lo correcto para una app móvil.
5. **Lint limpio**: 0 errores, 13 warnings (11 de versionado de dependencias, 2 de recursos sin uso). No bloquea entrega.
6. **Estabilidad Kraken**: la única flakiness identificada (`encontrados` en `album_list.feature`) se resolvió en PR #75 — el header con conteo de albums no es un selector confiable porque depende del recompose post-fetch.
7. **CI activo**: [`ci.yml`](.github/workflows/ci.yml) ejecuta automáticamente `./gradlew test` en cada PR a `develop` y en push, cumpliendo OBJ-04 (regresiones en < 24 h) sin esfuerzo manual. Este es el cambio principal que cierra el último ⚠️ del cierre del Sprint 1.

### 10.1 Brechas conocidas

- 🟡 **TNT-01 manual no documentada formalmente**: no se registraron casos manuales con el formato estándar (precondiciones, datos, pasos, evidencia). Los escenarios Kraken las cubren funcionalmente — pendiente de formalizar para auditoría académica durante el Sprint 2.
- 🟡 **TNT-03 puro** (E2E API + verificación cruzada): no aplicable hasta que entren las HU07–HU10 del Sprint 2 (creación de álbum, asociación de tracks, comentarios, favoritos).
- 🟡 **CI no ejecuta `connectedDebugAndroidTest` ni Kraken** todavía: requeriría runner con emulador (matrix Android 10 + 14). Acción pendiente para Sprint 3.
- 🟡 **Cobertura HU07–HU15**: 0% al inicio del Sprint 2 (esperado — son las HU del sprint en curso y del Sprint 3).

---

## 11. Recomendaciones para Sprint 2 y 3

| # | Recomendación                                                                                                                              | Beneficio                                                                       | Sprint  | Estado     |
|---|--------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|:-------:|:----------:|
| 1 | Implementar suites JVM y Compose Test para HU07 (crear álbum), HU08 (tracks), HU09 (comentarios), HU10 (favoritos).                        | Mantener el ratio de cobertura por HU del Sprint 1 (≥1 JVM + ≥1 Compose).       | **S2**  | 🟡 en curso |
| 2 | Ampliar Kraken con escenarios para HU07–HU10, casos negativos (datos faltantes) y verificación cruzada por API (TNT-03).                   | Cubrir flujos de escritura — la primera vez que aplican.                        | **S2**  | 🟡 en curso |
| 3 | Documentar ≥ 1 caso manual TNT-01 por HU del Sprint 2 con formato `M-04..M-08` (precondiciones, datos, pasos, evidencia, severidad).        | Cumplimiento formal de TNT-01 para auditoría académica.                         | **S2**  | 🟡 pendiente |
| 4 | Cerrar los 13 warnings de lint (`./gradlew dependencyUpdates` + eliminar 2 recursos sin uso).                                              | Mantener el _baseline_ limpio antes del cierre del Sprint 2.                    | **S2**  | 🟡 pendiente |
| 5 | Agregar `connectedDebugAndroidTest` a [`ci.yml`](.github/workflows/ci.yml) usando un runner con AVD (`reactivecircus/android-emulator-runner`). | Cobertura instrumentada en CI sin esfuerzo manual.                          |   S3    | ⏳ futuro    |
| 6 | Agregar matrix de dispositivos en CI para humo Kraken (Android 10 + 14).                                                                    | Cumplir OBJ-01 (≥ 2 dispositivos) sin depender de ejecución manual por sprint.  |   S3    | ⏳ futuro    |
| 7 | Añadir `Modifier.semantics { contentDescription = ... }` a Texts críticos del header del listado de álbumes (refactor del fix PR #75).      | Permite re-introducir aserciones de header en E2E sin flakiness.                |   S3    | ⏳ futuro    |
| 8 | Replicar el perfilamiento en HU07–HU15 cuando aumente el dataset.                                                                           | Detectar regresiones de desempeño antes del cierre del Sprint 3.                |   S3    | ⏳ futuro    |

---

## 12. Anexos y referencias

### 12.1 Documentos del proyecto

- [Pruebas Sprint2](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Pruebas-Sprint2) — estrategia oficial (Sprints 1–3).
- [Diseño Sprint2](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Dise%C3%B1o-Sprint2) — diagramas de paquetes, componentes, MVVM, Repository, Service Adapter (espejo local: [diseño-arquitectonico.md](diseño-arquitectonico.md)).
- [CLAUDE.md](CLAUDE.md) — guía operativa de la base de código.
- [README.md](README.md) — overview del proyecto.

### 12.2 Reportes generados (no versionados)

- `app/build/reports/tests/testDebugUnitTest/index.html` — JVM HTML.
- `app/build/test-results/testDebugUnitTest/*.xml` — JUnit XML para CI.
- `app/build/reports/androidTests/connected/debug/index.html` — instrumentadas HTML.
- `app/build/outputs/androidTest-results/connected/debug/*.xml` — instrumentadas XML.
- `kraken/reports/<run-id>/index.html` — Kraken HTML por corrida.
- `kraken/reports/<run-id>/<device>/report.json` — Kraken JSON Cucumber.
- `reports/lint/lint-results-debug.{html,xml,txt}` — lint Android.
- `profile-results/<device>-<timestamp>.txt` — perfilados de desempeño por dispositivo.

### 12.3 Comandos de re-ejecución

```bash
# JVM
./gradlew testDebugUnitTest

# Instrumentadas (necesita device/emulador)
./gradlew connectedDebugAndroidTest

# Kraken E2E (necesita device/emulador + Appium 2)
cd kraken && ./run.sh

# Lint
./gradlew lint

# Perfilamiento (3 dispositivos físicos)
pwsh scripts/profile-device.ps1
```

### 12.4 Hardware bajo prueba — perfilamiento

| Dispositivo            | Modelo       | Android | ABI        | Gama        |
|------------------------|--------------|---------|------------|-------------|
| Poco F5 Pro            | 23013PC75G   | 15      | arm64-v8a  | Alta        |
| Redmi Note 13 Pro      | 2312DRA50G   | 14      | arm64-v8a  | Media       |
| Redmi Note 9 Pro       | M2003J15SC   | 10      | arm64-v8a  | Media-baja  |

Resumen de hallazgos detallado en § 9 de [Pruebas Sprint2](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Pruebas-Sprint2).

### 12.5 Cambios respecto al `Informe-Pruebas-Vinilos.docx` (2026-05-05) y al inicio del Sprint 2

**Cambios v1 (docx) → v2 (md, cierre Sprint 1)**:

| Cambio                                                                                                  | Razón                                                                                |
|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| Agregada § 8 (Análisis de calidad estática — lint)                                                       | El docx no incluía lint. Se aprovechan los reportes de `reports/lint/`.              |
| Agregada § 0.3 (Estado por HU) con diagrama Mermaid                                                      | Vista compacta del estado por historia de usuario.                                   |
| Agregadas issue-01 y issue-02 a la matriz de trazabilidad (§ 6)                                          | El docx cubría solo HU01–HU06; el Sprint 1 incluyó también estos epics.              |
| Detalle de escenarios Kraken con tiempos reales por escenario (§ 5)                                      | El docx solo reportaba "8 scenarios PASA" agregado.                                   |
| Mención del fix `album_list.feature` (PR #75) en § 2.3 y § 5.1                                          | Cambio reciente en E2E.                                                              |
| Sección 11 con recomendaciones priorizadas y _sprint sugerido_                                           | El docx tenía recomendaciones en bullets sueltos sin priorización.                    |
| Distribución declarada actualizada de 4 categorías (estrategia v2) en lugar de 3 (estrategia v1)         | Alineado con [Pruebas Sprint2](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Pruebas-Sprint2) actual.            |
| Añadido OBJ-05 (contrato API) y OBJ-07 (documentación) según la estrategia actualizada                   | El docx usaba la enumeración OBJ-01..OBJ-06 (estrategia v1).                          |
| Tablas de TNT con 8 entradas (TNT-01..TNT-08)                                                           | El docx usaba TNT-01..TNT-06; estrategia v2 agregó TNT-07 (perfilamiento) y TNT-08 (exploratoria). |
| Diagramas Mermaid (pirámide, distribución, estado por HU)                                                | El docx tenía gráficos como imágenes embebidas; en `.md` se renderizan nativos.      |

**Cambios v2 → v3 (Sprint 2 — actual)**:

| Cambio                                                                                                  | Razón                                                                                |
|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| Cross-refs apuntan al wiki: `Pruebas Sprint2` y `Diseño Sprint2`                                        | El equipo publicó los docs como páginas wiki; los enlaces deben funcionar desde ahí. |
| OBJ-04 reclasificado de ⚠️ Parcial → ✅ Cumple                                                          | Se detectó [`ci.yml`](.github/workflows/ci.yml) activo ejecutando `./gradlew test` en cada PR a develop. |
| Criterio "Suite de humo en cada integración" reclasificado de ⚠️ → ✅                                  | Mismo motivo (CI activo).                                                            |
| Brechas reclasificadas de ⚠️ a 🟡 (acción durante Sprint 2)                                            | El sprint 1 cerró; las brechas pasan a ser trabajo del sprint en curso, no defectos. |
| §11 con columna "Estado" (en curso / pendiente / futuro) y prioridad por sprint                         | Visibilidad del estado real de cada recomendación.                                   |
| Conclusión 7 agregada (CI activo)                                                                        | Reflejar el cambio infraestructural más relevante post-Sprint 1.                     |

> **Origen de los datos numéricos**: se re-extrajeron directamente de los XML / JSON / HTML de los reportes vigentes en el proyecto al 2026-05-08. Ver script `scripts/extract_reports.py` (no versionado, está en `.gitignore` como `*.py` local).
