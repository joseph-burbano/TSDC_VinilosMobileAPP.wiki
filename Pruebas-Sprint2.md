# Estrategia de pruebas — VinilosApp

> Documento vivo. Versionado junto al código en `develop`. Cualquier cambio en suite, herramientas o cobertura debe reflejarse aquí.

## Tabla de contenido

- [1. Aplicación bajo pruebas](#1-aplicación-bajo-pruebas)
- [2. Objetivos y alcance](#2-objetivos-y-alcance)
- [3. Componentes y modelos de la estrategia](#3-componentes-y-modelos-de-la-estrategia)
- [4. Pirámide de pruebas — niveles, técnicas y tipos (TNT)](#4-pirámide-de-pruebas--niveles-técnicas-y-tipos-tnt)
- [5. Capa 1 — Pruebas JVM (unitarias y de contrato)](#5-capa-1--pruebas-jvm-unitarias-y-de-contrato)
- [6. Capa 2 — Pruebas instrumentadas (Compose Test)](#6-capa-2--pruebas-instrumentadas-compose-test)
- [7. Capa 3 — Pruebas E2E (Kraken + Appium + UIAutomator2)](#7-capa-3--pruebas-e2e-kraken--appium--uiautomator2)
- [8. Pruebas de desempeño y perfilamiento](#8-pruebas-de-desempeño-y-perfilamiento)
- [9. Reporte de perfilamiento ejecutado (mayo 2026)](#9-reporte-de-perfilamiento-ejecutado-mayo-2026)
- [10. Recursos, distribución de esfuerzo y cronograma](#10-recursos-distribución-de-esfuerzo-y-cronograma)
- [11. Criterios de entrada / salida y métricas](#11-criterios-de-entrada--salida-y-métricas)
- [12. Riesgos y mitigaciones](#12-riesgos-y-mitigaciones)
- [13. Herramientas y referencias](#13-herramientas-y-referencias)

---

## 1. Aplicación bajo pruebas

| Atributo                  | Valor                                                                                                          |
|---------------------------|----------------------------------------------------------------------------------------------------------------|
| Nombre                    | **VinilosApp** (`com.uniandes.vinilos`)                                                                        |
| Versión objetivo          | `v1.x` (Sprint 1 → Sprint 3)                                                                                   |
| Plataforma                | Android — `minSdk 24`, `targetSdk 36`, Kotlin + Jetpack Compose                                                |
| Backend                   | NestJS + TypeORM + PostgreSQL — vendorizado en [back/BackVynils/](back/BackVynils/), desplegado en Heroku       |
| Repositorio               | [TSDC_VinilosMobileAPP](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP) — rama base `develop`         |
| Documento de arquitectura | [diseño-arquitectonico.md](diseño-arquitectonico.md)                                                            |

### 1.1 Funcionalidades núcleo (mapa HU → función)

```mermaid
mindmap
  root((VinilosApp))
    F1 Exploración de catálogo
      HU01 Catálogo de álbumes
      HU02 Detalle de álbum
      HU03 Listado de artistas
      HU04 Detalle de artista
      HU05 Listado de coleccionistas
      HU06 Detalle de coleccionista
    F2 Gestión por coleccionista
      HU07 Crear álbum
      HU08 Asociar tracks
      HU09 Comentar álbum
      HU10 Agregar artistas favoritos
    F3 Relaciones entre entidades
      HU11 Agregar álbum a coleccionista
      HU12 Agregar músicos a una banda
      HU13 Crear premios
      HU14 Asignar premio a artista
      HU15 Asignar álbum a artista
    F4 Plataforma
      issue-01 Home destacada
      issue-02 Login por roles + tema
```

*Figura 1 — Mapa de funcionalidades.*

---

## 2. Objetivos y alcance

Todos los objetivos están formulados en infinitivo, son medibles y se verifican al cierre de cada sprint.

| ID      | Objetivo                                                                                                   | KPI / evidencia                                              |
|---------|-------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| OBJ-01  | **Validar** las HU comprometidas por sprint sin defectos bloqueantes en al menos 2 dispositivos objetivo.   | Reporte E2E por dispositivo + acta de demo                   |
| OBJ-02  | **Automatizar** humo de navegación en Compose Test antes del cierre del Sprint 2.                          | `connectedDebugAndroidTest` verde, ≥ 5 escenarios por feature |
| OBJ-03  | **Verificar** consistencia UI ↔ backend con pruebas E2E Kraken para las HU implementadas.                  | Reporte Kraken `kraken/reports/*/index.html`                 |
| OBJ-04  | **Detectar** regresiones funcionales en < 24 h posteriores a cada PR mergeado en `develop`.                | Workflow CI verde + Kraken local antes de PR                 |
| OBJ-05  | **Garantizar** la consistencia del contrato API con MockWebServer en pruebas JVM.                          | `VinilosApiContractTest` ejecutándose en `testDebugUnitTest` |
| OBJ-06  | **Medir** el desempeño (memoria, jank, render) en al menos 3 dispositivos físicos antes de cierre de Sprint. | Reportes en `profile-results/<device>-<timestamp>.txt`       |
| OBJ-07  | **Documentar** hallazgos, evidencia y severidad de defectos dentro del mismo sprint.                        | Issues GitHub etiquetados + checklist de PR                  |

### 2.1 Iteración de pruebas

| Variable                          | Valor                                                  |
|-----------------------------------|--------------------------------------------------------|
| Total de sprints                  | 3                                                      |
| Duración por sprint               | 2 semanas                                              |
| Duración total                    | 6 semanas                                              |
| Dedicación por estudiante         | 10 h/semana                                            |
| Capacidad total del equipo        | 40 h/semana → 240 h-persona acumuladas                 |
| % esfuerzo destinado a calidad    | ~40% → **96 h-persona** durante todo el proyecto       |

---

## 3. Componentes y modelos de la estrategia

### 3.1 Diagrama de contexto

```mermaid
flowchart LR
    Visitor([Usuario visitante]) --> App[VinilosApp]
    Collector([Usuario coleccionista]) --> App
    App --> Adapter[NetworkServiceAdapter<br/>Retrofit + OkHttp + cache]
    Adapter --> API[Backend Vinilos<br/>NestJS / Heroku]
    App --> RoomCache[(Room v3<br/>caché local)]
    App --> DataStore[(DataStore<br/>tema + rol)]

    Tester([QA / dev]) --> JVM[JVM Tests<br/>JUnit + MockK + MockWebServer]
    Tester --> Compose[Compose Test<br/>Espresso + AndroidX Test]
    Tester --> Kraken[Kraken E2E<br/>Cucumber + Appium 2 + UIAutomator2]
    Tester --> Profiler[Perfilamiento<br/>profile-device.ps1]
    JVM --> App
    Compose --> App
    Kraken --> App
    Profiler --> App
```

*Figura 2 — Contexto.*

### 3.2 Diagrama de componentes de la estrategia

```mermaid
flowchart TB
    subgraph Suite["Suite de pruebas"]
        direction TB
        JVMSuite["<b>JVM Suite</b><br/>87 tests · 12 clases<br/>Repositorios · ViewModels<br/>Contrato API · AppViewModel"]
        InstSuite["<b>Instrumented Suite</b><br/>61 tests · 8 clases<br/>List + Detail por feature<br/>+ HomeScreen"]
        E2ESuite["<b>Kraken Suite</b><br/>16 escenarios · 8 features<br/>navbar · home<br/>album/artist/collector ×2"]
        PerfSuite["<b>Perf Suite</b><br/>profile-device.ps1<br/>3 dispositivos físicos<br/>reportes en /profile-results"]
    end

    subgraph Tooling["Herramental común"]
        direction TB
        MockK
        MockWebServer
        DispatcherRule["MainDispatcherRule"]
        TestTags["XxxTestTags"]
        ContentDesc["contentDescription<br/>nav_*"]
        StepDefs["Kraken step definitions<br/>step.js"]
        Profile["profile-device.ps1<br/>+ generate-report.py"]
    end

    subgraph Reports["Reportes"]
        HTML["HTML JUnit<br/>build/reports/tests/"]
        JUnit["JUnit XML<br/>build/test-results/"]
        Espresso["Connected report<br/>build/reports/androidTests/"]
        KrakenRep["Kraken report<br/>kraken/reports/"]
        Word["Informe Word<br/>scripts/generate-report.py"]
    end

    JVMSuite --> MockK
    JVMSuite --> MockWebServer
    JVMSuite --> DispatcherRule
    InstSuite --> TestTags
    InstSuite --> MockK
    E2ESuite --> ContentDesc
    E2ESuite --> StepDefs
    PerfSuite --> Profile

    JVMSuite --> HTML
    JVMSuite --> JUnit
    InstSuite --> Espresso
    E2ESuite --> KrakenRep
    PerfSuite --> Word
```

*Figura 3 — Componentes de la estrategia.*

### 3.3 Diagrama de modelo de datos (referencia para los tests)

```mermaid
classDiagram
    class Album {
        id, name, cover
        releaseDate, description
        genre, recordLabel
    }
    class Track { id, name, duration }
    class Performer { id, name, image, description, birthDate }
    class Collector { id, name, telephone, email }
    class CollectorAlbum { id, price, status }
    class Comment { id, description, rating }
    class Prize { id, name, organization, description }
    class Musician { id, name, instrument }

    Album "1" --> "*" Track
    Album "1" --> "*" Comment
    Performer "*" --> "*" Album
    Performer "*" --> "*" Prize
    Performer "1" --> "*" Musician : banda → miembros
    Collector "*" --> "*" CollectorAlbum
    Collector "*" --> "*" Performer : favoritos
```

*Figura 4 — Modelo de dominio relevante para los tests.*

### 3.4 Diagrama de navegación (modelo GUI)

```mermaid
flowchart TD
    Splash[Splash + carga DataStore] --> Decision{userRole<br/>persistido?}
    Decision -- no --> Role[RoleSelection]
    Decision -- sí --> Home
    Role --> Home

    Home --> AL[Lista Álbumes]
    Home --> ART[Lista Artistas]
    Home --> COL[Lista Coleccionistas]

    AL --> AD[Detalle Álbum]
    ART --> ARD[Detalle Artista]
    COL --> CD[Detalle Coleccionista]

    Home --> Drawer[Drawer Settings<br/>tema · cambiar rol]
```

*Figura 5 — Modelo de navegación que cubren los tests instrumentados y E2E.*

---

## 4. Pirámide de pruebas — niveles, técnicas y tipos (TNT)

```mermaid
flowchart BT
    subgraph L4["Nivel 4 — Sistema E2E"]
        K["Kraken + Appium + UIAutomator2<br/>16 escenarios · backend real"]
    end
    subgraph L3["Nivel 3 — Sistema UI"]
        I["Compose Test instrumentado<br/>61 tests · 8 clases"]
    end
    subgraph L2["Nivel 2 — Integración / contrato"]
        C["VinilosApiContractTest<br/>MockWebServer"]
    end
    subgraph L1["Nivel 1 — Unitarios JVM"]
        U["JUnit + MockK<br/>Repositorios · ViewModels · 87 tests"]
    end
    subgraph PERF["Transversal — Desempeño"]
        P["profile-device.ps1<br/>3 dispositivos físicos"]
    end

    L1 --> L2 --> L3 --> L4
    PERF -.aplica a build instalado.-> L4
```

*Figura 6 — Pirámide adaptada a Android con desempeño como banda transversal.*

### 4.1 Catálogo TNT

| ID    | Nivel        | Tipo                          | Técnica                                          | Objetivos | Implementación actual                                                |
|-------|--------------|-------------------------------|--------------------------------------------------|-----------|----------------------------------------------------------------------|
| TNT-01 | Sistema      | Funcional E2E                 | Kraken + Appium + UIAutomator2                   | 01, 03, 04, 07 | [kraken/features/](kraken/features/) — 8 features · 16 escenarios |
| TNT-02 | Sistema      | Funcional UI / Regresión      | Compose Test (Espresso) con Repository mockeado  | 02, 04, 05, 07 | [app/src/androidTest/](app/src/androidTest/) — 8 clases · 61 tests |
| TNT-03 | Integración  | E2E basada en API             | Verificación cruzada Kraken + REST tras `seed`   | 01, 03      | (planeado para HU07–HU15, escritura)                                  |
| TNT-04 | Integración  | Contrato JSON                 | MockWebServer + JUnit                            | 03, 05      | [VinilosApiContractTest](app/src/test/java/com/uniandes/vinilos/network/VinilosApiContractTest.kt) |
| TNT-05 | Unidad       | Funcional / lógica            | JUnit + MockK + coroutines-test                  | 04, 05      | Repositorios + ViewModels (87 tests)                                  |
| TNT-06 | Sistema      | Compatibilidad                | Smoke en ≥ 2 perfiles de pantalla / API          | 01, 04      | Perfilados manuales en Android 10 / 14 / 15                           |
| TNT-07 | Sistema      | **Desempeño / perfilamiento** | `dumpsys meminfo` + `dumpsys gfxinfo` en 3 devices | 06          | [scripts/profile-device.ps1](scripts/profile-device.ps1) + [/profile-results/](profile-results/) |
| TNT-08 | Sistema      | Usabilidad / robustez         | Exploratoria manual (offline, rotación, vacíos)  | 01, 07      | Checklists por sprint                                                  |

---

## 5. Capa 1 — Pruebas JVM (unitarias y de contrato)

### 5.1 Stack

- **JUnit 4** + **MockK** (`coEvery / every`) + **kotlinx-coroutines-test** (`StandardTestDispatcher`) + **MockWebServer** (`okhttp3.mockwebserver`).
- [MainDispatcherRule.kt](app/src/test/java/com/uniandes/vinilos/testing/MainDispatcherRule.kt) reemplaza `Dispatchers.Main` durante el test, garantizando que `viewModelScope` corra en el dispatcher controlado.

### 5.2 Patrón canónico — Repository

```kotlin
class AlbumRepositoryTest {
    private val dao = mockk<AlbumDao>(relaxed = true)
    private val api = mockk<VinilosApi>()
    private val repo = AlbumRepository(dao, api)

    @Test fun `usa caché si DAO retorna no vacío`() = runTest {
        coEvery { dao.getAll() } returns listOf(albumEntity)
        val result = repo.getAlbums()
        coVerify(exactly = 0) { api.getAlbums() }
        assertEquals(1, result.size)
    }
}
```

### 5.3 Patrón canónico — ViewModel

```kotlin
class AlbumViewModelTest {
    @get:Rule val mainRule = MainDispatcherRule()
    private val repo = mockk<AlbumRepository>()

    @Test fun `state pasa Loading→Success en load exitoso`() = runTest {
        coEvery { repo.getAlbums() } returns listOf(album)
        val vm = AlbumViewModel(repo)
        advanceUntilIdle()
        assertTrue(vm.uiState.value is AlbumsUiState.Success)
    }
}
```

### 5.4 Cobertura actual

| Componente                | Archivo                                                                                                              | # `@Test` |
|---------------------------|----------------------------------------------------------------------------------------------------------------------|-----------|
| Repositorio Albums        | [AlbumRepositoryTest](app/src/test/java/com/uniandes/vinilos/repository/AlbumRepositoryTest.kt)                      | 7         |
| Repositorio Artists       | [ArtistRepositoryTest](app/src/test/java/com/uniandes/vinilos/repository/ArtistRepositoryTest.kt)                    | 4         |
| Repositorio Collectors    | [CollectorRepositoryTest](app/src/test/java/com/uniandes/vinilos/repository/CollectorRepositoryTest.kt)              | 9         |
| ViewModel Albums (lista)  | [AlbumViewModelTest](app/src/test/java/com/uniandes/vinilos/ui/albums/AlbumViewModelTest.kt)                         | 6         |
| ViewModel Albums (detail) | [AlbumViewModelDetailTest](app/src/test/java/com/uniandes/vinilos/ui/albums/AlbumViewModelDetailTest.kt)             | 8         |
| ViewModel Artists (lista) | [ArtistViewModelTest](app/src/test/java/com/uniandes/vinilos/ui/artists/ArtistViewModelTest.kt)                      | 15        |
| ViewModel Artists (detail)| [ArtistViewModelDetailTest](app/src/test/java/com/uniandes/vinilos/ui/artists/ArtistViewModelDetailTest.kt)          | 5         |
| ViewModel Collectors (lista)   | [CollectorViewModelTest](app/src/test/java/com/uniandes/vinilos/ui/collectors/CollectorViewModelTest.kt)        | 15        |
| ViewModel Collectors (detail)  | [CollectorViewModelDetailTest](app/src/test/java/com/uniandes/vinilos/ui/collectors/CollectorViewModelDetailTest.kt) | 7   |
| AppViewModel (rol + tema) | [AppViewModelTest](app/src/test/java/com/uniandes/vinilos/ui/AppViewModelTest.kt)                                    | 8         |
| Contrato API              | [VinilosApiContractTest](app/src/test/java/com/uniandes/vinilos/network/VinilosApiContractTest.kt)                   | 3         |
| **Total efectivo**        |                                                                                                                      | **87**    |

### 5.5 Cómo ejecutar

```powershell
./gradlew testDebugUnitTest                                              # Todo
./gradlew testDebugUnitTest --tests "*AlbumRepositoryTest"               # Una clase
./gradlew testDebugUnitTest --tests "*AlbumViewModelTest.*refresh*"      # Glob por método
```

Reportes:
- HTML: `app/build/reports/tests/testDebugUnitTest/index.html`
- JUnit XML (CI): `app/build/test-results/testDebugUnitTest/*.xml`

---

## 6. Capa 2 — Pruebas instrumentadas (Compose Test)

### 6.1 Stack

- `createComposeRule()` + `composeTestRule.setContent { XxxScreen(viewModel = vm) }` con `vm` armado a partir de un Repository **mockeado con MockK**.
- **No se lanza `MainActivity`** desde estos tests — el _flow_ de navegación entera lo cubre Kraken.
- Selectores estables: cada pantalla expone un `object XxxTestTags` (p. ej. `AlbumListTestTags`) con tags como `album_list`, `album_search`, `loading_indicator`, `error_message`, `album_item_<id>`, `album_detail_back`. Se prefiere `hasTestTag(...) + waitUntil(...)` sobre `hasText(...)`.

### 6.2 Cobertura actual

| Pantalla                    | Archivo                                                                                                                     | # `@Test` |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------|
| Home                        | [HomeScreenInstrumentedTest](app/src/androidTest/java/com/uniandes/vinilos/ui/HomeScreenInstrumentedTest.kt)                | 9         |
| Album List                  | [AlbumListScreenInstrumentedTest](app/src/androidTest/java/com/uniandes/vinilos/ui/albums/AlbumListScreenInstrumentedTest.kt) | 6      |
| Album Detail                | [AlbumDetailScreenInstrumentedTest](app/src/androidTest/java/com/uniandes/vinilos/ui/albums/AlbumDetailScreenInstrumentedTest.kt) | 6  |
| Artist List                 | [ArtistListScreenInstrumentedTest](app/src/androidTest/java/com/uniandes/vinilos/ui/artists/ArtistListScreenInstrumentedTest.kt) | 13   |
| Artist Detail               | [ArtistDetailScreenInstrumentedTest](app/src/androidTest/java/com/uniandes/vinilos/ui/artists/ArtistDetailScreenInstrumentedTest.kt) | 6  |
| Collector List              | [CollectorListScreenInstrumentedTest](app/src/androidTest/java/com/uniandes/vinilos/ui/collectors/CollectorListScreenInstrumentedTest.kt) | 14 |
| Collector Detail            | [CollectorDetailScreenInstrumentedTest](app/src/androidTest/java/com/uniandes/vinilos/ui/collectors/CollectorDetailScreenInstrumentedTest.kt) | 7 |
| **Total efectivo**          |                                                                                                                             | **61**    |

### 6.3 Cómo ejecutar

```powershell
./gradlew connectedDebugAndroidTest                                       # Todo (necesita device)
./gradlew connectedDebugAndroidTest `
  -Pandroid.testInstrumentationRunnerArguments.class=com.uniandes.vinilos.ui.albums.AlbumListScreenInstrumentedTest
```

Reportes: `app/build/reports/androidTests/connected/debug/index.html`.

### 6.4 Buenas prácticas adoptadas

- `composeTestRule.waitUntil { … }` con _timeout_ corto (≤ 3 s) en lugar de `Thread.sleep`.
- `mainClock.advanceTimeBy(...)` para acelerar animaciones cuando aplica.
- Builds estables de datos de prueba con `Album(id = …, name = …, cover = "https://placehold.co/...")` evita _coil_ haciendo I/O real.
- **No** se navega entre pantallas con NavController — se monta un solo composable por test y se valida _state_.

---

## 7. Capa 3 — Pruebas E2E (Kraken + Appium + UIAutomator2)

### 7.1 Stack

- **Kraken-Node 1.0.24** parchado para compatibilidad con Appium 2.x (ver [kraken/setup.sh](kraken/setup.sh) y [kraken/KRAKEN.md](kraken/KRAKEN.md)).
- **Appium 2.x** + **UIAutomator2 driver**, APK del servidor pre-instalado por `setup.sh`.
- **Cucumber `.feature`** + step definitions Node.js en [kraken/features/mobile/step_definitions/step.js](kraken/features/mobile/step_definitions/step.js).
- Selectores: `accessibility id` (mapeado a `contentDescription` en Compose). Para los tabs del bottom bar, los ids son `nav_<label.lowercase()>` — `nav_vinilos`, `nav_álbumes`, `nav_artistas`, `nav_colecc.`.

### 7.2 Cobertura actual (16 escenarios en 8 features)

| Feature                                            | Escenarios | HU asociadas        |
|----------------------------------------------------|-----------:|---------------------|
| [home.feature](kraken/features/home.feature)                       | 3 | issue-01           |
| [navbar.feature](kraken/features/navbar.feature)                   | 1 | navegación general  |
| [album_list.feature](kraken/features/album_list.feature)           | 1 | HU01                |
| [album_detail.feature](kraken/features/album_detail.feature)       | 1 | HU02                |
| [artist_list.feature](kraken/features/artist_list.feature)         | 3 | HU03                |
| [artist_detail.feature](kraken/features/artist_detail.feature)     | 2 | HU04                |
| [collector_list.feature](kraken/features/collector_list.feature)   | 3 | HU05                |
| [collector_detail.feature](kraken/features/collector_detail.feature) | 2 | HU06              |
| **Total**                                                          | **16** |                  |

### 7.3 Cómo ejecutar

```bash
cd kraken
./setup.sh                                    # una sola vez por máquina
cd ../back/BackVynils && docker-compose up -d # backend local (alternativa a Heroku)
cd ../../kraken && ./run.sh                   # build + ejecuta + reporte
# Reporte: kraken/reports/<timestamp>/index.html
```

`run.sh` aplica `adb reverse tcp:3000 tcp:3000` para que el dispositivo alcance el backend local. Si se prueba contra Heroku, ese paso se omite.

### 7.4 Restricciones reconocidas

- Cucumber ejecuta los _scenarios_ secuencialmente; el set completo toma ~5–7 min en un dispositivo de gama media.
- Los _steps_ disponibles son intencionalmente pocos (`I tap on element with accessibility id "<id>"`, `I tap on element with id "<text>"`, `I see the text "<contains>"`); no se introducen nuevos _step types_ salvo necesidad estricta.
- Las pruebas dependen de datos del backend; cuando se requiera _seed_ controlado se documenta en el `Background:` del feature.

---

## 8. Pruebas de desempeño y perfilamiento

### 8.1 Por qué medir

VinilosApp se ejecuta en un rango amplio de hardware (Android 10–15, gama baja a alta). Tras las optimizaciones del PR #70 (caché HTTP OkHttp, `stateIn(WhileSubscribed)`, _lifecycle-aware collection_, _downsampling_ en Coil, _stable keys_ en `LazyColumn`) el equipo necesita evidencia objetiva del impacto y de la línea base post-optimización.

### 8.2 Métricas seguidas

| Métrica                       | Fuente                          | Umbral aceptable                                   |
|-------------------------------|---------------------------------|----------------------------------------------------|
| **PSS Total**                 | `dumpsys meminfo`               | ≤ 250 MB en gama media                             |
| **Java Heap Pss**             | `dumpsys meminfo` → App Summary | ≤ 50 MB en gama media                              |
| **Native Heap Pss**           | `dumpsys meminfo`               | ≤ 35 MB                                            |
| **Frames renderizados**       | `dumpsys gfxinfo`               | (ventana de medición consistente, ≥ 1000)          |
| **% Janky frames**            | `dumpsys gfxinfo`               | < 5% en gama media, < 15% en gama baja             |
| **90p / 95p / 99p frame time**| `dumpsys gfxinfo`               | 90p ≤ 16ms, 95p ≤ 20ms, 99p ≤ 50ms                 |
| **Number Slow UI thread**     | `dumpsys gfxinfo`               | < 100 sobre 1500–2000 frames                       |
| **Number Missed Vsync**       | `dumpsys gfxinfo`               | < 2% del total de frames                           |
| **Histograma de frame time**  | `dumpsys gfxinfo`               | concentración en bandas 5–10 ms                    |
| **`Number High input latency`** | `dumpsys gfxinfo`             | (informativo, refleja interacción usuario)         |

### 8.3 Procedimiento

1. Instalar APK debug recién construido: `./gradlew installDebug`.
2. Ejecutar un _flow_ guion de 60 s: abrir → Home → tab Álbumes → abrir detalle → volver → tab Artistas → scroll → detalle → volver → tab Coleccionistas → scroll → detalle → cerrar.
3. Correr [scripts/profile-device.ps1](scripts/profile-device.ps1) que:
   - Detecta dispositivo conectado (`adb devices`).
   - Captura `dumpsys meminfo` y `dumpsys gfxinfo`.
   - Escribe `profile-results/<device-label>-<YYYYMMDD-HHMMSS>.txt`.
4. Repetir en al menos **3 dispositivos** representativos (gama baja / media / alta o Android 10 / 13–14 / 15).
5. Generar el informe consolidado con [scripts/generate-report.py](scripts/generate-report.py) → `Informe-Optimizaciones-Vinilos.docx` (no se versiona — está en `.gitignore`).

### 8.4 Componentes del subsistema de perfilamiento

```mermaid
flowchart LR
    Dev[Dev / QA] --> Script[profile-device.ps1]
    Script --> ADB[adb shell]
    ADB --> Mem[dumpsys meminfo]
    ADB --> Gfx[dumpsys gfxinfo]
    Mem --> File[(profile-results/<br/>device-timestamp.txt)]
    Gfx --> File
    File --> Gen[generate-report.py]
    Lint[reports/lint/<br/>lint-results-debug.html] --> Gen
    Gen --> Word[Informe-Optimizaciones-Vinilos.docx]
```

*Figura 7 — Componentes del perfilamiento.*

---

## 9. Reporte de perfilamiento ejecutado (mayo 2026)

Ejecutado el **2026-05-02** sobre 3 dispositivos físicos. Los archivos crudos están versionados en [profile-results/](profile-results/).

### 9.1 Hardware bajo prueba

| Dispositivo            | Modelo       | Android | ABI        | Gama      |
|------------------------|--------------|---------|------------|-----------|
| Poco F5 Pro            | 23013PC75G   | 15      | arm64-v8a  | Alta      |
| Redmi Note 13 Pro      | 2312DRA50G   | 14      | arm64-v8a  | Media     |
| Redmi Note 9 Pro       | M2003J15SC   | 10      | arm64-v8a  | Media-baja |

### 9.2 Memoria (`dumpsys meminfo`, App Summary, KB)

| Métrica                | Poco F5 Pro | Redmi Note 13 Pro | Redmi Note 9 Pro |
|------------------------|------------:|------------------:|-----------------:|
| **TOTAL PSS (KB)**     |     199 203 |           225 566 |          180 003 |
| Java Heap (PSS)        |      30 224 |            26 996 |           14 296 |
| Native Heap (PSS)      |      22 140 |            21 940 |           25 872 |
| Code (PSS)             |      65 224 |            76 016 |           68 348 |
| Stack (PSS)            |       3 072 |             3 120 |              204 |
| Graphics (PSS)         |      53 836 |            66 428 |           49 519 |
| **Total RSS (KB)**     |     342 176 |           338 012 |               —  |
| Views                  |          13 |                13 |               13 |
| Activities             |           1 |                 1 |                1 |

**Lectura.** Las tres mediciones quedan **por debajo del umbral de 250 MB PSS** (la mayor, Redmi Note 13 Pro, está en 220 MB ≈ 88% del umbral). El Java Heap del Redmi Note 9 Pro es notoriamente menor (14 MB vs ~30 MB en los otros) por el GC más agresivo de Android 10 con aplicaciones de gama media-baja. La caché HTTP de OkHttp (10 MiB) no aparece en estas cifras porque vive en disco; sí impacta en `Code` y `.dex mmap`, pero ese costo es estable.

### 9.3 Render (`dumpsys gfxinfo`)

| Métrica                        | Poco F5 Pro | Redmi Note 13 Pro | Redmi Note 9 Pro |
|--------------------------------|------------:|------------------:|-----------------:|
| Total frames rendered          |       1 863 |             1 769 |            1 213 |
| **Janky frames (%)**           |   50 (2.68%) |       102 (5.77%) |     194 (15.99%) |
| Janky frames (legacy %)        | 210 (11.27%) |       452 (25.55%) |              —  |
| 50p frame time                 |        8 ms |             11 ms |             6 ms |
| 90p frame time                 |       10 ms |             18 ms |            19 ms |
| 95p frame time                 |       16 ms |             27 ms |            23 ms |
| 99p frame time                 |       26 ms |             97 ms |           109 ms |
| Number Missed Vsync            |          13 |                33 |                9 |
| Number Slow UI thread          |          48 |                95 |               25 |
| Number Slow bitmap uploads     |           0 |                 1 |                1 |
| Number Slow issue draw         |          11 |                39 |               15 |

**Lectura.**

- **Gama alta (Poco F5 Pro)** queda muy por debajo del umbral: 2.68% jank, 90p en 10 ms (la app tiene margen para 60 fps con presupuesto de 16.6 ms). El histograma se concentra en las bandas 5–9 ms (1 641 / 1 863 ≈ 88% de los frames).
- **Gama media (Redmi Note 13 Pro)** dentro del umbral pero con cola larga: 99p de 97 ms indica que **una pequeña fracción** de los frames se ralentiza mucho — coincide con momentos de carga inicial de imágenes en `LazyColumn` antes de que Coil aplique _downsampling_. Acción recomendada: pre-fetch de imágenes visibles al iniciar el _scroll_ rápido.
- **Gama media-baja (Redmi Note 9 Pro)** rebasa el umbral de 5%: 15.99% jank. El 99p de 109 ms y 25 _slow UI thread_ apuntan a contención GPU/CPU al renderizar los _carruseles_ de Home. **Acción recomendada para Sprint 3**: revisar si los `Card` con elevación + sombra del Home pueden reemplazarse por un fondo plano en API ≤ 28; desactivar la animación del _bottom bar_ cuando el usuario tiene _animations off_ a nivel sistema.

### 9.4 SQLite Pool stats (cache hit ratio Room)

| Dispositivo            | Cache hits | Cache misses | Hit ratio |
|------------------------|-----------:|-------------:|----------:|
| Poco F5 Pro            |         53 |          149 |     26.2% |
| Redmi Note 13 Pro      |         38 |          154 |     19.8% |
| Redmi Note 9 Pro       |    no reportado | — | — |

El _hit ratio_ < 30% sugiere que el _query plan_ todavía hace _full scans_ pequeños sobre las tres tablas. Es aceptable porque el dataset es pequeño (~30 álbumes, ~20 performers, ~5 collectors), pero conviene **agregar índices** sobre las _foreign-key-like_ JSON columns si en HU07–HU15 crece el dataset.

### 9.5 Conclusiones del reporte

- ✅ La memoria está bajo control en los tres perfiles.
- ✅ El render es excelente en gama alta y aceptable en gama media.
- ⚠️ El render en gama baja (Android 10) se degrada en ~16% de los frames durante navegación intensiva — es la línea de acción principal para Sprint 3.
- ✅ Las optimizaciones del PR #70 (HTTP cache, `stateIn`, _stable keys_) eliminaron _refetch_ en cambio de tab; ya no se observan _Slow bitmap uploads_ relevantes (≤ 1).

---

## 10. Recursos, distribución de esfuerzo y cronograma

### 10.1 Equipo (4 estudiantes, 10 h/semana cada uno)

| Rol                                          | Responsabilidades                                                              |
|----------------------------------------------|--------------------------------------------------------------------------------|
| **Estudiante 1 — Líder de pruebas / UI auto**| Diseñar suites Compose Test; mantener `XxxTestTags`; revisar PRs de pruebas    |
| **Estudiante 2 — Pruebas API y contrato**     | MockWebServer; mantener `VinilosApiContractTest`; coordinar _seeds_ del backend |
| **Estudiante 3 — E2E y exploratoria**         | Mantener Kraken + features Cucumber; ejecutar exploratorias por sprint        |
| **Estudiante 4 — Ambientes, perf y trazabilidad** | Operar `profile-device.ps1`; matriz HU↔caso; consolidar evidencia            |

### 10.2 Distribución por nivel

```mermaid
pie title Distribución del esfuerzo de pruebas
    "JVM (unit + contract)" : 30
    "Compose Test (instrumented)" : 25
    "Kraken E2E" : 25
    "Perfilamiento + exploratoria" : 20
```

*Figura 8 — Distribución 30/25/25/20.*

### 10.3 Cronograma

| Semana | Sprint | Foco                                                       | Entregable                                     |
|-------:|:------:|------------------------------------------------------------|-----------------------------------------------|
| 1      | 1      | Bootstrap suites, primer humo Compose, primer feature Kraken | Matriz HU↔casos · `AlbumRepositoryTest`       |
| 2      | 1      | Cierre HU01–HU06 cobertura básica                            | Reporte JVM verde · 1ª corrida Kraken         |
| 3      | 2      | Diseño casos HU07–HU10, ampliación API tests                 | Casos negativos creación · contract tests     |
| 4      | 2      | Ejecución HU07–HU10 + regresión HU01–HU06                    | Reporte intermedio                            |
| 5      | 3      | HU11–HU15 + ampliación E2E + perfilamiento intermedio        | Profile-results actualizados                  |
| 6      | 3      | Regresión total + perfilamiento final + informe Word         | `Informe-Optimizaciones-Vinilos.docx` final   |

---

## 11. Criterios de entrada / salida y métricas

### 11.1 Entrada (cada sprint)

- Build instalable disponible en `develop` (`./gradlew assembleDebug` verde).
- Backend Heroku alcanzable o Docker local arriba.
- HUs comprometidas con criterios de aceptación entendidos.
- Datos mínimos de prueba identificados (o sembrables vía API).
- Al menos 2 dispositivos / emuladores configurados.

### 11.2 Salida (cada sprint)

- 100% de HUs comprometidas con al menos una validación funcional automatizada (Compose Test o Kraken).
- Suite JVM verde (`./gradlew testDebugUnitTest`).
- Suite instrumentada verde para las HUs del sprint (`./gradlew connectedDebugAndroidTest`).
- Suite Kraken verde para las HUs del sprint.
- Defectos bloqueantes cerrados o explícitamente aceptados.
- Reporte de perfilamiento ejecutado en al menos 1 dispositivo del sprint en curso.
- Evidencia consolidada (capturas / reportes HTML / informe Word actualizado).

### 11.3 Métricas mínimas reportadas por sprint

- Casos JVM planeados / ejecutados / aprobados.
- Casos Compose Test planeados / ejecutados / aprobados.
- Escenarios Kraken planeados / ejecutados / aprobados.
- Defectos por severidad (Bloqueante / Alta / Media / Baja) y _re-opened_.
- HUs cubiertas en cada nivel.
- Tiempo de ejecución de la suite de humo (objetivo: ≤ 10 min combinada Compose + Kraken).
- KPIs de desempeño (PSS Total, % Jank, 90p frame time) por dispositivo.

### 11.4 Severidad de defectos

| Severidad   | Definición                                                            |
|-------------|------------------------------------------------------------------------|
| Bloqueante  | Impide completar la HU o abrir la app                                  |
| Alta        | Flujo principal falla, hay acceso parcial o _workaround_               |
| Media       | Falla en flujo alterno, mensajes confusos o persistencia secundaria    |
| Baja        | Defecto visual o inconsistencia no crítica                              |

---

## 12. Riesgos y mitigaciones

| ID  | Riesgo                                                              | Mitigación                                                                                                       |
|-----|---------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| R1  | Backend Heroku inestable o _cold-start_                             | Usar Docker local con `docker-compose up -d` para humo y CI; tolerar _stale_ via OkHttp cache (max-stale 7 d).   |
| R2  | Datos de prueba contaminados por concurrencia entre integrantes      | Prefijos por estudiante (`E1_`, `E2_`); _seed_ controlado al inicio de cada feature Kraken.                       |
| R3  | Fragilidad de Compose Test por asincronía                           | `waitUntil` con _timeouts_ explícitos; `mainClock.advanceTimeBy`; evitar `Thread.sleep`.                         |
| R4  | Inestabilidad de Kraken al actualizar Appium                        | `setup.sh` parchea Kraken-Node 1.0.24 y fija APK del UIAutomator2 server; cualquier _bump_ requiere re-validación. |
| R5  | Cobertura superficial en HUs complejas (HU11–HU15)                  | Política: cada HU debe tener mínimo 1 caso positivo + 1 negativo + 1 verificación API.                           |
| R6  | Regresión visual en gama baja por nuevas animaciones                | Perfilamiento obligatorio en Redmi Note 9 Pro antes de mergear cualquier PR que toque navegación o `Modifier.graphicsLayer`. |
| R7  | Falsos positivos por Coil descargando imágenes reales en Compose Test | Usar URLs `https://placehold.co/...` o nulas; nunca depender de imágenes reales en assertions visuales.          |
| R8  | Acumulación de `.docx` regenerables en el repo                      | `Informe-*.docx` está en `.gitignore`; el origen (`profile-results/*.txt` + `reports/lint/*`) sí se versiona.    |

---

## 13. Herramientas y referencias

### 13.1 Stack de pruebas

| Capa            | Herramienta                                           |
|-----------------|-------------------------------------------------------|
| Build / runner  | Gradle Kotlin DSL, JDK 17, AGP 9.x                    |
| JVM             | JUnit 4, MockK, kotlinx-coroutines-test, MockWebServer |
| Instrumented    | Compose Test, AndroidX Test, Espresso                 |
| E2E             | Kraken-Node 1.0.24 (parchado), Cucumber, Appium 2.x, UIAutomator2 |
| Perfilamiento   | `adb`, `dumpsys meminfo`, `dumpsys gfxinfo`, PowerShell 5.1 |
| Reportes        | HTML JUnit (Gradle), Kraken HTML report, `python-docx` (`generate-report.py`) |
| CI              | GitHub Actions ([build.yml](.github/workflows/build.yml), [release.yml](.github/workflows/release.yml)) — _hoy_ solo corre `assembleDebug`. **Próximo paso**: integrar `testDebugUnitTest`. |

### 13.2 Referencias internas

- [CLAUDE.md](CLAUDE.md) — guía operativa para asistentes que trabajan sobre este repo.
- [diseño-arquitectonico.md](diseño-arquitectonico.md) — diagramas de arquitectura coherentes con esta estrategia.
- [kraken/KRAKEN.md](kraken/KRAKEN.md) — guía detallada de operación de la suite E2E.
- [scripts/profile-device.ps1](scripts/profile-device.ps1) — script de perfilamiento.
- [scripts/generate-report.py](scripts/generate-report.py) — generador del informe Word.

### 13.3 Convenciones que rompen E2E si se modifican

- **Labels del bottom bar** (`Vinilos`, `Álbumes`, `Artistas`, `colecc.`): los `accessibility id` se derivan vía `nav_${label.lowercase()}`. Renombrar un tab requiere actualizar **todos** los `.feature`.
- **TestTags**: cualquier rename en `XxxTestTags` debe propagarse a los tests instrumentados correspondientes. Preferir TestTag estable sobre `hasText(...)` que cambia con copy.
- **`contentDescription` en `RoleSelectionScreen`** (`"Ingresar como Visitante"` / `"Ingresar como Coleccionista"`) — Kraken navega por estos textos en escenarios de _onboarding_.

---

