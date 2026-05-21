# Estrategia de pruebas — VinilosApp

> Documento vivo. Publicado como página de wiki del repositorio **TSDC_VinilosMobileAPP**. Cualquier cambio en suite, herramientas o cobertura debe reflejarse aquí.
>
> **Sprint vigente:** Sprint 3 — actualización de cierre.  
> **Actualización incorporada:** pruebas instrumentadas reportadas para HU01–HU08, HU10 y HU13; pruebas de reconocimiento aleatorias con Android Monkey y pruebas de reconocimiento sistemáticas/guiadas con Firebase Test Lab Robo Test.

## Tabla de contenido

- [1. Aplicación bajo pruebas](#1-aplicación-bajo-pruebas)
- [2. Objetivos y alcance](#2-objetivos-y-alcance)
- [3. Componentes y modelos de la estrategia](#3-componentes-y-modelos-de-la-estrategia)
- [4. Pirámide de pruebas — niveles, técnicas y tipos (TNT)](#4-pirámide-de-pruebas--niveles-técnicas-y-tipos-tnt)
- [5. Capa 1 — Pruebas JVM (unitarias y de contrato)](#5-capa-1--pruebas-jvm-unitarias-y-de-contrato)
- [6. Capa 2 — Pruebas instrumentadas (Compose Test)](#6-capa-2--pruebas-instrumentadas-compose-test)
- [7. Capa 3 — Pruebas E2E (Kraken + Appium + UIAutomator2)](#7-capa-3--pruebas-e2e-kraken--appium--uiautomator2)
- [8. Pruebas de desempeño y perfilamiento](#8-pruebas-de-desempeño-y-perfilamiento)
- [9. Reporte de perfilamiento ejecutado](#9-reporte-de-perfilamiento-ejecutado)
- [10. Recursos, distribución de esfuerzo y cronograma](#10-recursos-distribución-de-esfuerzo-y-cronograma)
- [11. Criterios de entrada / salida y métricas](#11-criterios-de-entrada--salida-y-métricas)
- [12. Resultados de re-ejecución y actualización Sprint 3](#12-resultados-de-re-ejecución-y-actualización-sprint-3)
- [13. Riesgos y mitigaciones](#13-riesgos-y-mitigaciones)
- [14. Herramientas y referencias](#14-herramientas-y-referencias)

---

## 1. Aplicación bajo pruebas

| Atributo | Valor |
|---|---|
| Nombre | **VinilosApp** (`com.uniandes.vinilos`) |
| Versión objetivo | `v1.x` (Sprint 1 → Sprint 3) |
| Plataforma | Android — `minSdk 24`, `targetSdk 36`, Kotlin + Jetpack Compose |
| Backend | NestJS + TypeORM + PostgreSQL — vendorizado en `back/BackVynils/`, desplegado en Heroku |
| Repositorio | [TSDC_VinilosMobileAPP](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP) — rama base `develop` |
| Documento de arquitectura | [Diseño Sprint2](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Dise%C3%B1o-Sprint2) (wiki) · `diseño-arquitectonico.md` (local) |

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

### 1.2 Historias de usuario consideradas en la estrategia

| HU | Nombre | Resumen |
|---|---|---|
| HU01 | Consultar catálogo de álbumes | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan. |
| HU02 | Consultar la información detallada de un álbum | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él. |
| HU03 | Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesan. |
| HU04 | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él. |
| HU05 | Consultar listado de coleccionistas | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese. |
| HU06 | Consultar la información detallada de coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales. |
| HU07 | Crear un álbum | Como coleccionista quiero agregar un álbum al listado. |
| HU08 | Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo. |
| HU09 | Comentar un álbum | Como coleccionista quiero comentar un álbum para dar a conocer mi opinión. |
| HU10 | Agregar artistas favoritos | Como coleccionista quiero agregar mis artistas favoritos para que los demás usuarios conozcan mis gustos musicales. |
| HU11 | Agregar álbum a coleccionista | Como coleccionista quiero agregar un álbum para poder venderlo o intercambiarlo. |
| HU12 | Agregar músicos a una banda | Como coleccionista quiero agregar músicos a una banda para actualizar su información. |
| HU13 | Crear premios | Como coleccionista quiero crear nuevos premios para poder asociarlos a los artistas. |

---

## 2. Objetivos y alcance

Todos los objetivos están formulados en infinitivo, son medibles y se verifican al cierre de cada sprint.

| ID | Objetivo | KPI / evidencia |
|---|---|---|
| OBJ-01 | **Validar** las HU comprometidas por sprint sin defectos bloqueantes en al menos 2 dispositivos objetivo. | Reporte E2E por dispositivo + acta de demo |
| OBJ-02 | **Automatizar** humo de navegación en Compose Test antes del cierre del Sprint 2. | `connectedDebugAndroidTest` verde, ≥ 5 escenarios por feature |
| OBJ-03 | **Verificar** consistencia UI ↔ backend con pruebas E2E Kraken para las HU implementadas. | Reporte Kraken `kraken/reports/*/index.html` |
| OBJ-04 | **Detectar** regresiones funcionales en < 24 h posteriores a cada PR mergeado en `develop`. | Workflow CI verde + Kraken local antes de PR |
| OBJ-05 | **Garantizar** la consistencia del contrato API con MockWebServer en pruebas JVM. | `VinilosApiContractTest` ejecutándose en `testDebugUnitTest` |
| OBJ-06 | **Medir** el desempeño, memoria, jank y render, en al menos 3 dispositivos físicos antes de cierre de sprint. | Reportes en `profile-results/<device>-<timestamp>.txt` |
| OBJ-07 | **Documentar** hallazgos, evidencia y severidad de defectos dentro del mismo sprint. | Issues GitHub etiquetados + checklist de PR |
| OBJ-08 | **Ejecutar** pruebas de reconocimiento exploratorias sobre la aplicación para observar estabilidad general, navegación y compatibilidad. | Informe de Monkey Test + Firebase Test Lab Robo Test, con crashes y ANR en cero. |

### 2.1 Iteración de pruebas

| Variable | Valor |
|---|---|
| Total de sprints | 3 |
| Duración por sprint | 2 semanas |
| Duración total | 6 semanas |
| Dedicación por estudiante | 10 h/semana |
| Capacidad total del equipo | 40 h/semana → 240 h-persona acumuladas |
| % esfuerzo destinado a calidad | ~40% → **96 h-persona** durante todo el proyecto |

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
    Tester --> Recognition[Reconocimiento<br/>Android Monkey + Firebase Robo Test]
    JVM --> App
    Compose --> App
    Kraken --> App
    Profiler --> App
    Recognition --> App
```

*Figura 2 — Contexto.*

### 3.2 Diagrama de componentes de la estrategia

```mermaid
flowchart TB
    subgraph Suite["Suite de pruebas"]
        direction TB
        JVMSuite["JVM Suite<br/>Repositorios · ViewModels<br/>Contrato API · AppViewModel"]
        InstSuite["Instrumented Suite<br/>Compose Test<br/>HU01-HU08 · HU10 · HU13"]
        E2ESuite["Kraken Suite<br/>Cucumber + Appium<br/>navbar · home · flujos de catálogo"]
        PerfSuite["Perf Suite<br/>profile-device.ps1<br/>reportes en /profile-results"]
        RecognitionSuite["Recognition Suite<br/>Monkey local + Firebase Robo Test<br/>estabilidad · navegación · compatibilidad"]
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
        ADB["adb shell monkey"]
        Firebase["Firebase Test Lab<br/>Robo Test"]
    end
    subgraph Reports["Reportes"]
        HTML["HTML JUnit<br/>build/reports/tests/"]
        JUnit["JUnit XML<br/>build/test-results/"]
        Espresso["Connected report<br/>build/reports/androidTests/"]
        KrakenRep["Kraken report<br/>kraken/reports/"]
        Word["Informe Word<br/>scripts/generate-report.py"]
        RecognitionRep["Informe pruebas de reconocimiento<br/>logs · screenshots · actions.json · videos"]
    end
    JVMSuite --> MockK
    JVMSuite --> MockWebServer
    JVMSuite --> DispatcherRule
    InstSuite --> TestTags
    InstSuite --> MockK
    E2ESuite --> ContentDesc
    E2ESuite --> StepDefs
    PerfSuite --> Profile
    RecognitionSuite --> ADB
    RecognitionSuite --> Firebase
    JVMSuite --> HTML
    JVMSuite --> JUnit
    InstSuite --> Espresso
    E2ESuite --> KrakenRep
    PerfSuite --> Word
    RecognitionSuite --> RecognitionRep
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

*Figura 5 — Modelo de navegación que cubren los tests instrumentados, E2E y de reconocimiento.*

---

## 4. Pirámide de pruebas — niveles, técnicas y tipos (TNT)

```mermaid
flowchart BT
    subgraph L4["Nivel 4 — Sistema E2E"]
        K["Kraken + Appium + UIAutomator2<br/>escenarios contra backend real"]
    end
    subgraph L3["Nivel 3 — Sistema UI"]
        I["Compose Test instrumentado<br/>HU01-HU08 · HU10 · HU13"]
    end
    subgraph L2["Nivel 2 — Integración / contrato"]
        C["VinilosApiContractTest<br/>MockWebServer"]
    end
    subgraph L1["Nivel 1 — Unitarios JVM"]
        U["JUnit + MockK<br/>Repositorios · ViewModels"]
    end
    subgraph PERF["Transversal — Desempeño"]
        P["profile-device.ps1<br/>dumpsys meminfo + gfxinfo"]
    end
    subgraph REC["Transversal — Reconocimiento"]
        R["Android Monkey + Firebase Robo Test<br/>exploración aleatoria y guiada"]
    end
    L1 --> L2 --> L3 --> L4
    PERF -.aplica a build instalado.-> L4
    REC -.aplica a APK debug.-> L4
```

*Figura 6 — Pirámide adaptada a Android con desempeño y reconocimiento como bandas transversales.*

### 4.1 Catálogo TNT

| ID | Nivel | Tipo | Técnica | Objetivos | Implementación actual |
|---|---|---|---|---|---|
| TNT-01 | Sistema | Funcional E2E | Kraken + Appium + UIAutomator2 | 01, 03, 04, 07 | `kraken/features/` — escenarios de navegación y flujos funcionales. |
| TNT-02 | Sistema | Funcional UI / Regresión | Compose Test con Repository mockeado | 02, 04, 05, 07 | `app/src/androidTest/` — cobertura instrumentada para HU01–HU08, HU10 y HU13. |
| TNT-03 | Integración | E2E basada en API | Verificación cruzada Kraken + REST tras `seed` | 01, 03 | Aplicable especialmente a flujos de escritura HU07–HU15. |
| TNT-04 | Integración | Contrato JSON | MockWebServer + JUnit | 03, 05 | `VinilosApiContractTest`. |
| TNT-05 | Unidad | Funcional / lógica | JUnit + MockK + coroutines-test | 04, 05 | Repositorios + ViewModels. |
| TNT-06 | Sistema | Compatibilidad | Smoke en ≥ 2 perfiles de pantalla / API | 01, 04 | Perfilados manuales en Android 10 / 14 / 15 y ejecución en Test Lab. |
| TNT-07 | Sistema | Desempeño / perfilamiento | `dumpsys meminfo` + `dumpsys gfxinfo` | 06 | `scripts/profile-device.ps1` + `/profile-results/`. |
| TNT-08 | Sistema | Usabilidad / robustez | Exploratoria manual y de reconocimiento | 01, 07, 08 | Checklists por sprint + Android Monkey + Firebase Test Lab Robo Test. |
| TNT-09 | Sistema | Reconocimiento aleatorio | Android Monkey | 01, 07, 08 | 500 eventos pseudoaleatorios sobre `com.uniandes.vinilos`; resultado final `OK`. |
| TNT-10 | Sistema | Reconocimiento sistemático/guiado | Firebase Test Lab Robo Test | 01, 06, 07, 08 | Exploración guiada de UI en múltiples dispositivos, con screenshots, logs, actions.json y videos. |

> Nota de clasificación: las pruebas de reconocimiento no sustituyen los casos funcionales con aserciones por historia de usuario. Su oráculo principal es de estabilidad: la aplicación no debe crashear, bloquearse, lanzar ANR ni impedir la navegación básica durante la exploración.

---

## 5. Capa 1 — Pruebas JVM (unitarias y de contrato)

### 5.1 Stack

- **JUnit 4** + **MockK** (`coEvery / every`) + **kotlinx-coroutines-test** (`StandardTestDispatcher`) + **MockWebServer** (`okhttp3.mockwebserver`).
- `MainDispatcherRule.kt` reemplaza `Dispatchers.Main` durante el test, garantizando que `viewModelScope` corra en el dispatcher controlado.

### 5.2 Patrón canónico — Repository

```kotlin
class AlbumRepositoryTest {
    private val dao = mockk<AlbumDao>(relaxed = true)
    private val api = mockk<VinilosApi>()
    private val repo = AlbumRepository(dao, api)

    @Test
    fun `usa caché si DAO retorna no vacío`() = runTest {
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

    @Test
    fun `state pasa Loading a Success en load exitoso`() = runTest {
        coEvery { repo.getAlbums() } returns listOf(album)
        val vm = AlbumViewModel(repo)
        advanceUntilIdle()
        assertTrue(vm.uiState.value is AlbumsUiState.Success)
    }
}
```

### 5.4 Cobertura base

| Componente | Archivo | # `@Test` |
|---|---|---:|
| Repositorio Albums | `AlbumRepositoryTest` | 7 |
| Repositorio Artists | `ArtistRepositoryTest` | 4 |
| Repositorio Collectors | `CollectorRepositoryTest` | 9 |
| ViewModel Albums (lista) | `AlbumViewModelTest` | 6 |
| ViewModel Albums (detail) | `AlbumViewModelDetailTest` | 8 |
| ViewModel Artists (lista) | `ArtistViewModelTest` | 15 |
| ViewModel Artists (detail) | `ArtistViewModelDetailTest` | 5 |
| ViewModel Collectors (lista) | `CollectorViewModelTest` | 15 |
| ViewModel Collectors (detail) | `CollectorViewModelDetailTest` | 7 |
| AppViewModel (rol + tema) | `AppViewModelTest` | 8 |
| Contrato API | `VinilosApiContractTest` | 3 |
| **Total base efectivo** |  | **87** |

### 5.5 Cómo ejecutar

```powershell
./gradlew testDebugUnitTest
./gradlew testDebugUnitTest --tests "*AlbumRepositoryTest"
./gradlew testDebugUnitTest --tests "*AlbumViewModelTest.*refresh*"
```

Reportes:

- HTML: `app/build/reports/tests/testDebugUnitTest/index.html`
- JUnit XML: `app/build/test-results/testDebugUnitTest/*.xml`

---

## 6. Capa 2 — Pruebas instrumentadas (Compose Test)

### 6.1 Stack

- `createComposeRule()` + `composeTestRule.setContent { XxxScreen(viewModel = vm) }` con `vm` armado a partir de un Repository mockeado con MockK.
- No se lanza `MainActivity` desde estos tests; el flujo de navegación entera lo cubre Kraken.
- Selectores estables: cada pantalla expone un `object XxxTestTags`, por ejemplo `AlbumListTestTags`, con tags como `album_list`, `album_search`, `loading_indicator`, `error_message`, `album_item_<id>`, `album_detail_back`.
- Se prefiere `hasTestTag(...) + waitUntil(...)` sobre `hasText(...)`.

### 6.2 Cobertura base antes de Sprint 3

| Pantalla | Archivo | # `@Test` |
|---|---|---:|
| Home | `HomeScreenInstrumentedTest` | 9 |
| Album List | `AlbumListScreenInstrumentedTest` | 6 |
| Album Detail | `AlbumDetailScreenInstrumentedTest` | 6 |
| Artist List | `ArtistListScreenInstrumentedTest` | 13 |
| Artist Detail | `ArtistDetailScreenInstrumentedTest` | 6 |
| Collector List | `CollectorListScreenInstrumentedTest` | 14 |
| Collector Detail | `CollectorDetailScreenInstrumentedTest` | 7 |
| **Total base efectivo** |  | **61** |

### 6.3 Cobertura instrumentada actualizada — Sprint 3

Para el Sprint 3, se registra cobertura instrumentada sobre las siguientes historias de usuario:

| HU | Historia | Estado en pruebas instrumentadas |
|---|---|---|
| HU01 | Consultar catálogo de álbumes | Cubierta |
| HU02 | Consultar la información detallada de un álbum | Cubierta |
| HU03 | Consultar el listado de artistas | Cubierta |
| HU04 | Consultar la información detallada de un artista | Cubierta |
| HU05 | Consultar listado de coleccionistas | Cubierta |
| HU06 | Consultar la información detallada de coleccionista | Cubierta |
| HU07 | Crear un álbum | Cubierta |
| HU08 | Asociar tracks con un álbum | Cubierta |
| HU10 | Agregar artistas favoritos | Cubierta |
| HU13 | Crear premios | Cubierta |

Las historias HU09, HU11, HU12, HU14 y HU15 no se reportan como historias con pruebas instrumentadas dentro de este corte de Sprint 3.

### 6.4 Cómo ejecutar

```powershell
./gradlew connectedDebugAndroidTest
./gradlew connectedDebugAndroidTest `
  -Pandroid.testInstrumentationRunnerArguments.class=com.uniandes.vinilos.ui.albums.AlbumListScreenInstrumentedTest
```

Reporte: `app/build/reports/androidTests/connected/debug/index.html`.

### 6.5 Buenas prácticas adoptadas

- `composeTestRule.waitUntil { … }` con timeout corto, preferiblemente ≤ 3 s, en lugar de `Thread.sleep`.
- `mainClock.advanceTimeBy(...)` para acelerar animaciones cuando aplica.
- Datos de prueba estables con modelos como `Album(id = …, name = …, cover = "https://placehold.co/...")`, evitando depender de I/O real de imágenes.
- No se navega entre pantallas con NavController dentro de esta capa; se monta un solo composable por test y se valida el estado.

---

## 7. Capa 3 — Pruebas E2E (Kraken + Appium + UIAutomator2)

### 7.1 Stack

- **Kraken-Node 1.0.24** parchado para compatibilidad con Appium 2.x.
- **Appium 2.x** + **UIAutomator2 driver**, APK del servidor preinstalado por `setup.sh`.
- **Cucumber `.feature`** + step definitions Node.js en `kraken/features/mobile/step_definitions/step.js`.
- Selectores: `accessibility id`, mapeado a `contentDescription` en Compose. Para tabs del bottom bar, los ids son `nav_<label.lowercase()>`: `nav_vinilos`, `nav_álbumes`, `nav_artistas`, `nav_colecc.`.

### 7.2 Cobertura base

| Feature | Escenarios | HU asociadas |
|---|---:|---|
| `home.feature` | 3 | issue-01 |
| `navbar.feature` | 1 | navegación general |
| `album_list.feature` | 1 | HU01 |
| `album_detail.feature` | 1 | HU02 |
| `artist_list.feature` | 3 | HU03 |
| `artist_detail.feature` | 2 | HU04 |
| `collector_list.feature` | 3 | HU05 |
| `collector_detail.feature` | 2 | HU06 |
| **Total base** | **16** |  |

### 7.3 Cómo ejecutar

```bash
cd kraken
./setup.sh
cd ../back/BackVynils && docker-compose up -d
cd ../../kraken && ./run.sh
# Reporte: kraken/reports/<timestamp>/index.html
```

`run.sh` aplica `adb reverse tcp:3000 tcp:3000` para que el dispositivo alcance el backend local. Si se prueba contra Heroku, ese paso se omite.

### 7.4 Restricciones reconocidas

- Cucumber ejecuta los escenarios secuencialmente; el set completo toma aproximadamente 5–7 minutos en un dispositivo de gama media.
- Los steps disponibles son intencionalmente pocos: `I tap on element with accessibility id "<id>"`, `I tap on element with id "<text>"`, `I see the text "<contains>"`.
- Las pruebas dependen de datos del backend; cuando se requiere seed controlado se documenta en el `Background:` del feature.

---

## 8. Pruebas de desempeño y perfilamiento

### 8.1 Por qué medir

VinilosApp se ejecuta en un rango amplio de hardware: Android 10–15, gama baja a alta. Tras las optimizaciones del PR #70, caché HTTP OkHttp, `stateIn(WhileSubscribed)`, lifecycle-aware collection, downsampling en Coil y stable keys en `LazyColumn`, el equipo necesita evidencia objetiva del impacto y de la línea base post-optimización.

### 8.2 Métricas seguidas

| Métrica | Fuente | Umbral aceptable |
|---|---|---|
| **PSS Total** | `dumpsys meminfo` | ≤ 250 MB en gama media |
| **Java Heap Pss** | `dumpsys meminfo` → App Summary | ≤ 50 MB en gama media |
| **Native Heap Pss** | `dumpsys meminfo` | ≤ 35 MB |
| **Frames renderizados** | `dumpsys gfxinfo` | Ventana consistente, ≥ 1000 frames |
| **% Janky frames** | `dumpsys gfxinfo` | < 5% en gama media, < 15% en gama baja |
| **90p / 95p / 99p frame time** | `dumpsys gfxinfo` | 90p ≤ 16 ms, 95p ≤ 20 ms, 99p ≤ 50 ms |
| **Number Slow UI thread** | `dumpsys gfxinfo` | < 100 sobre 1500–2000 frames |
| **Number Missed Vsync** | `dumpsys gfxinfo` | < 2% del total de frames |
| **Histograma de frame time** | `dumpsys gfxinfo` | Concentración en bandas 5–10 ms |
| **Number High input latency** | `dumpsys gfxinfo` | Informativo |

### 8.3 Procedimiento

1. Instalar APK debug recién construido: `./gradlew installDebug`.
2. Ejecutar un flow guion de 60 s: abrir → Home → tab Álbumes → abrir detalle → volver → tab Artistas → scroll → detalle → volver → tab Coleccionistas → scroll → detalle → cerrar.
3. Correr `scripts/profile-device.ps1`, que detecta dispositivo conectado, captura `dumpsys meminfo` y `dumpsys gfxinfo`, y escribe `profile-results/<device-label>-<YYYYMMDD-HHMMSS>.txt`.
4. Repetir en al menos 3 dispositivos representativos.
5. Generar el informe consolidado con `scripts/generate-report.py` → `Informe-Optimizaciones-Vinilos.docx`.

### 8.4 Componentes del subsistema de perfilamiento

```mermaid
flowchart LR
    Dev["Dev / QA"] --> Script["profile-device.ps1"]
    Script --> ADB["adb shell"]
    ADB --> Mem["dumpsys meminfo"]
    ADB --> Gfx["dumpsys gfxinfo"]
    Mem --> File[("profile-results/device-timestamp.txt")]
    Gfx --> File
    File --> Gen["generate-report.py"]
    Lint["reports/lint/lint-results-debug.html"] --> Gen
    Gen --> Word["Informe-Optimizaciones-Vinilos.docx"]
```

*Figura 7 — Componentes del perfilamiento.*

---

## 9. Reporte de perfilamiento ejecutado

Ejecutado el **2026-05-02** sobre 3 dispositivos físicos. Los archivos crudos están versionados en `profile-results/`.

### 9.1 Hardware bajo prueba

| Dispositivo | Modelo | Android | ABI | Gama |
|---|---|---:|---|---|
| Poco F5 Pro | 23013PC75G | 15 | arm64-v8a | Alta |
| Redmi Note 13 Pro | 2312DRA50G | 14 | arm64-v8a | Media |
| Redmi Note 9 Pro | M2003J15SC | 10 | arm64-v8a | Media-baja |

### 9.2 Memoria (`dumpsys meminfo`, App Summary, KB)

| Métrica | Poco F5 Pro | Redmi Note 13 Pro | Redmi Note 9 Pro |
|---|---:|---:|---:|
| **TOTAL PSS (KB)** | 199 203 | 225 566 | 180 003 |
| Java Heap (PSS) | 30 224 | 26 996 | 14 296 |
| Native Heap (PSS) | 22 140 | 21 940 | 25 872 |
| Code (PSS) | 65 224 | 76 016 | 68 348 |
| Stack (PSS) | 3 072 | 3 120 | 204 |
| Graphics (PSS) | 53 836 | 66 428 | 49 519 |
| **Total RSS (KB)** | 342 176 | 338 012 | — |
| Views | 13 | 13 | 13 |
| Activities | 1 | 1 | 1 |

Lectura: las tres mediciones quedan por debajo del umbral de 250 MB PSS. La mayor, Redmi Note 13 Pro, está en aproximadamente 220 MB, cerca del 88% del umbral.

### 9.3 Render (`dumpsys gfxinfo`)

| Métrica | Poco F5 Pro | Redmi Note 13 Pro | Redmi Note 9 Pro |
|---|---:|---:|---:|
| Total frames rendered | 1 863 | 1 769 | 1 213 |
| **Janky frames (%)** | 50 (2.68%) | 102 (5.77%) | 194 (15.99%) |
| Janky frames (legacy %) | 210 (11.27%) | 452 (25.55%) | — |
| 50p frame time | 8 ms | 11 ms | 6 ms |
| 90p frame time | 10 ms | 18 ms | 19 ms |
| 95p frame time | 16 ms | 27 ms | 23 ms |
| 99p frame time | 26 ms | 97 ms | 109 ms |
| Number Missed Vsync | 13 | 33 | 9 |
| Number Slow UI thread | 48 | 95 | 25 |
| Number Slow bitmap uploads | 0 | 1 | 1 |
| Number Slow issue draw | 11 | 39 | 15 |

Lectura:

- Gama alta, Poco F5 Pro: 2.68% jank, 90p en 10 ms, con margen para 60 fps.
- Gama media, Redmi Note 13 Pro: dentro de un umbral tolerable, aunque con cola larga; el 99p de 97 ms indica ralentización puntual durante carga inicial de imágenes.
- Gama media-baja, Redmi Note 9 Pro: 15.99% jank; el 99p de 109 ms y 25 slow UI thread apuntan a contención GPU/CPU al renderizar carruseles de Home.

### 9.4 SQLite Pool stats (cache hit ratio Room)

| Dispositivo | Cache hits | Cache misses | Hit ratio |
|---|---:|---:|---:|
| Poco F5 Pro | 53 | 149 | 26.2% |
| Redmi Note 13 Pro | 38 | 154 | 19.8% |
| Redmi Note 9 Pro | no reportado | — | — |

El hit ratio < 30% sugiere que el query plan todavía hace full scans pequeños sobre las tres tablas. Es aceptable por el tamaño reducido del dataset, pero conviene agregar índices sobre columnas equivalentes a foreign keys si en HU07–HU15 crece el dataset.

### 9.5 Conclusiones del reporte

- La memoria está bajo control en los tres perfiles.
- El render es excelente en gama alta y aceptable en gama media.
- El render en gama baja, Android 10, se degrada en ~16% de los frames durante navegación intensiva.
- Las optimizaciones del PR #70 eliminaron refetch en cambio de tab; ya no se observan slow bitmap uploads relevantes.

---

## 10. Recursos, distribución de esfuerzo y cronograma

### 10.1 Equipo

| Rol | Responsabilidades |
|---|---|
| **Estudiante 1 — Líder de pruebas / UI auto** | Diseñar suites Compose Test; mantener `XxxTestTags`; revisar PRs de pruebas. |
| **Estudiante 2 — Pruebas API y contrato** | MockWebServer; mantener `VinilosApiContractTest`; coordinar seeds del backend. |
| **Estudiante 3 — E2E y exploratoria** | Mantener Kraken + features Cucumber; ejecutar exploratorias por sprint. |
| **Estudiante 4 — Ambientes, perf y trazabilidad** | Operar `profile-device.ps1`; matriz HU↔caso; consolidar evidencia. |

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

| Semana | Sprint | Foco | Entregable |
|---:|:---:|---|---|
| 1 | 1 | Bootstrap suites, primer humo Compose, primer feature Kraken | Matriz HU↔casos · `AlbumRepositoryTest` |
| 2 | 1 | Cierre HU01–HU06 cobertura básica | Reporte JVM verde · 1ª corrida Kraken |
| 3 | 2 | Diseño casos HU07–HU10, ampliación API tests | Casos negativos creación · contract tests |
| 4 | 2 | Ejecución HU07–HU10 + regresión HU01–HU06 | Reporte intermedio |
| 5 | 3 | HU11–HU15 + ampliación E2E + perfilamiento intermedio | Profile-results actualizados |
| 6 | 3 | Regresión total + perfilamiento final + reconocimiento | Informe actualizado de estrategia + informe de reconocimiento |

---

## 11. Criterios de entrada / salida y métricas

### 11.1 Entrada por sprint

- Build instalable disponible en `develop` con `./gradlew assembleDebug` verde.
- Backend Heroku alcanzable o Docker local arriba.
- HUs comprometidas con criterios de aceptación entendidos.
- Datos mínimos de prueba identificados o sembrables vía API.
- Al menos 2 dispositivos o emuladores configurados.
- APK debug disponible para pruebas de reconocimiento.

### 11.2 Salida por sprint

- 100% de HUs comprometidas con al menos una validación funcional automatizada, sea Compose Test o Kraken, cuando aplique.
- Suite JVM verde: `./gradlew testDebugUnitTest`.
- Suite instrumentada verde para las HUs del sprint: `./gradlew connectedDebugAndroidTest`.
- Suite Kraken verde para las HUs del sprint, cuando aplique.
- Defectos bloqueantes cerrados o explícitamente aceptados.
- Reporte de perfilamiento ejecutado en al menos 1 dispositivo del sprint en curso.
- Evidencia consolidada: capturas, reportes HTML, logs, actions.json, videos o informe Word actualizado.
- Para Sprint 3, informe de pruebas de reconocimiento con Android Monkey y Firebase Test Lab.

### 11.3 Métricas mínimas reportadas por sprint

- Casos JVM planeados / ejecutados / aprobados.
- Casos Compose Test planeados / ejecutados / aprobados.
- Escenarios Kraken planeados / ejecutados / aprobados.
- Defectos por severidad: Bloqueante / Alta / Media / Baja, y re-opened.
- HUs cubiertas en cada nivel.
- Tiempo de ejecución de la suite de humo, con objetivo ≤ 10 min combinada Compose + Kraken.
- KPIs de desempeño: PSS Total, % Jank, 90p frame time por dispositivo.
- Métricas de reconocimiento: eventos generados/procesados, acciones exitosas, pantallas exploradas, dispositivos cubiertos, crashes, ANR y resultado final.

### 11.4 Severidad de defectos

| Severidad | Definición |
|---|---|
| Bloqueante | Impide completar la HU o abrir la app. |
| Alta | Flujo principal falla, hay acceso parcial o workaround. |
| Media | Falla en flujo alterno, mensajes confusos o persistencia secundaria. |
| Baja | Defecto visual o inconsistencia no crítica. |

---

## 12. Resultados de re-ejecución y actualización Sprint 3

> **Cierre Sprint 3.** Esta sección actualiza la estrategia con la evidencia reportada en la página de Sprint 3 y en el informe de pruebas de reconocimiento. Se mantiene la estructura general de la estrategia previa, pero se agrega la cobertura instrumentada reportada para HU01–HU08, HU10 y HU13, además de las pruebas de reconocimiento aleatorias y sistemáticas/guiadas ejecutadas sobre el APK debug.

### 12.1 Resumen ejecutivo Sprint 3

| Capa / técnica | Alcance ejecutado | Resultado | Estado |
|---|---|---|:---:|
| Pruebas instrumentadas Compose | HU01–HU08, HU10 y HU13 | Cobertura reportada para 10 historias de usuario | Actualizado |
| Android Monkey | 500 eventos pseudoaleatorios sobre `com.uniandes.vinilos` | 499 eventos procesados, 1 evento descartado, final result `OK` | Pasa |
| Firebase Test Lab Robo Test | Exploración guiada en múltiples configuraciones de dispositivo | 0 crashes y 0 ANR reportados; acciones exitosas en dispositivos registrados | Pasa |
| Reconocimiento consolidado | +1,100 eventos/acciones aproximadas, 7 configuraciones totales, APIs 30 y 34 | 0 crashes, 0 ANR | Pasa |

### 12.2 Pruebas instrumentadas por historia de usuario

| HU | Descripción | Sprint | Instrumentada Compose | Observación |
|---|---|:---:|:---:|---|
| HU01 | Consultar catálogo de álbumes | S1 | Sí | Cobertura heredada de catálogo. |
| HU02 | Consultar detalle de un álbum | S1 | Sí | Cobertura heredada de detalle. |
| HU03 | Consultar listado de artistas | S1 | Sí | Cobertura heredada de listado. |
| HU04 | Consultar detalle de artista | S1 | Sí | Cobertura heredada de detalle. |
| HU05 | Consultar listado de coleccionistas | S1 | Sí | Cobertura heredada de listado. |
| HU06 | Consultar detalle de coleccionista | S1 | Sí | Cobertura heredada de detalle. |
| HU07 | Crear un álbum | S2/S3 | Sí | Cobertura instrumentada reportada para flujo de creación. |
| HU08 | Asociar tracks con un álbum | S2/S3 | Sí | Cobertura instrumentada reportada para asociación de tracks. |
| HU09 | Comentar un álbum | S2/S3 | No reportada | No aparece dentro del conjunto de HUs instrumentadas indicado para este corte. |
| HU10 | Agregar artistas favoritos | S2/S3 | Sí | Cobertura instrumentada reportada para favoritos. |
| HU11 | Agregar álbum a coleccionista | S3 | No reportada | No aparece dentro del conjunto de HUs instrumentadas indicado para este corte. |
| HU12 | Agregar músicos a una banda | S3 | No reportada | No aparece dentro del conjunto de HUs instrumentadas indicado para este corte. |
| HU13 | Crear premios | S3 | Sí | Cobertura instrumentada reportada para creación de premios. |
| HU14 | Asignar premio a artista | S3 | No reportada | No aparece dentro del conjunto de HUs instrumentadas indicado para este corte. |
| HU15 | Asignar álbum a artista | S3 | No reportada | No aparece dentro del conjunto de HUs instrumentadas indicado para este corte. |

Lectura: para Sprint 3, la estrategia reporta cobertura instrumentada en 10 historias: HU01, HU02, HU03, HU04, HU05, HU06, HU07, HU08, HU10 y HU13. Esto amplía la cobertura inicial del Sprint 1, que estaba concentrada en HU01–HU06, y agrega flujos de gestión como creación de álbum, asociación de tracks, favoritos y creación de premios.

### 12.3 Pruebas de reconocimiento aleatorias — Android Monkey

Las pruebas de reconocimiento aleatorias se ejecutaron mediante Android Monkey sobre el paquete `com.uniandes.vinilos`, con el objetivo de estresar la aplicación mediante eventos pseudoaleatorios y observar su estabilidad general.

#### Configuración

| Parámetro | Valor |
|---|---|
| Dispositivo | Google Pixel 3 / `sdk_gphone64_x86_64` |
| API Level | 34, Android 14 |
| Arquitectura | x86_64 |
| Resolución | 1080 × 2400 px |
| RAM asignada | 4 GB |
| APK | `app-debug.apk` |
| Package | `com.uniandes.vinilos` |
| Comando | `adb shell monkey -p com.uniandes.vinilos -v 500` |
| Seed | `1779377121358` |
| Duración | 7.604 segundos |

#### Distribución de eventos

| Tipo de evento | Porcentaje | Eventos aproximados |
|---|---:|---:|
| Touch interactions | 15.0% | 75 |
| Motion gestures | 10.0% | 50 |
| Trackball events | 2.0% | 10 |
| Navigation | 15.0% | 75 |
| System navigation | 0.0% | 0 |
| System keys | 25.0% | 125 |
| Activity launch | 15.0% | 75 |
| Miscellaneous | 13.0% | 65 |
| Other | 5.0% | 25 |
| **Total** | **100%** | **500** |

#### Métricas de ejecución

```text
:Monkey: seed=1779377121358 count=500
:AllowPackage: com.uniandes.vinilos
Events injected: 500
Events processed: 499
Events dropped: 1 (key event)
:Dropped: keys=1 pointers=0 trackballs=0 flips=1 rotations=0
Network stats: elapsed time=7604ms
:Monkey: final result = OK
```

#### Resultado

| Aspecto | Resultado | Lectura |
|---|---|---|
| Crashes detectados | 0 | No se reportaron cierres inesperados durante la ejecución. |
| ANR / bloqueos | 0 | No se reportaron congelamientos de la aplicación. |
| Eventos exitosos | 499 / 500 | 99.8% de eventos procesados. |
| Evento descartado | 1 | Evento de sistema rechazado, esperado en emulador y sin impacto funcional. |
| Resultado final | `OK` | La ejecución de Monkey finalizó correctamente. |

El oráculo de esta prueba no es funcional por HU; se basa en estabilidad y robustez: la aplicación debe soportar eventos inesperados sin crashear, bloquearse o quedar en un estado inutilizable.

### 12.4 Pruebas de reconocimiento sistemáticas/guiadas — Firebase Test Lab Robo Test

Las pruebas de reconocimiento sistemáticas/guiadas se ejecutaron mediante Firebase Test Lab Robo Test. A diferencia de Monkey, Robo Test explora la interfaz de manera guiada por la estructura de UI, capturando screenshots, acciones, logs, video y métricas de ejecución. En este contexto, se consideran sistemáticas porque siguen una exploración automatizada dirigida por el modelo de interfaz; no equivalen a pruebas funcionales con asserts específicos por historia de usuario.

#### Configuración general

| Elemento | Valor |
|---|---|
| Proyecto Firebase | Vinilos-Mobile |
| APK | `app-debug.apk` |
| Package | `com.uniandes.vinilos` |
| Build type | Debug |
| Tipo de prueba | Robo Test exploratorio |
| Evidencias | `actions.json`, `logcat.txt`, `performance.txt`, screenshots, video |

#### Dispositivos y configuraciones reportadas

| Configuración | Dispositivo | API | Tipo | Resultado |
|---|---|---:|---|---|
| Lote `web-build_20260520_h959` | Google Pixel 5 / Redfin | 30 | Phone | 106 acciones exitosas, 0 crashes, 0 ANR |
| Lote `web-build_20260520_qe8o` | AndroidTablet270dpi.arm | 30 | Tablet | 111 eventos reportados, 0 crashes, 0 ANR |
| Lote `web-build_20260520_qe8o` | MediumPhone.arm | 34 | Phone | 125 eventos reportados, 0 crashes, 0 ANR |
| Lote `web-build_20260520_qe8o` | MediumTablet.arm | 34 | Tablet | 118 eventos reportados, 0 crashes, 0 ANR |
| Lote `web-build_20260520_qe8o` | SmallPhone.arm | 34 | Phone | 106 eventos reportados, 0 crashes, 0 ANR |

El informe consolida la ejecución como 6 configuraciones de Firebase Test Lab y aproximadamente 600+ acciones. En el detalle visible se listan 5 configuraciones con conteos específicos; se conserva el total consolidado reportado por el informe para la lectura global.

#### Detalle Pixel 5 / Redfin

| Métrica | Valor |
|---|---:|
| Acciones totales | 106 |
| Acciones exitosas | 106 |
| Acciones fallidas | 0 |
| Duración | 304.697 segundos |
| Pantallas únicas visitadas | 30 |
| Screenshots | 25+ |
| Crashes | 0 |
| ANR | 0 |

#### Desglose de acciones Pixel 5

| Tipo de acción | Cantidad | Porcentaje |
|---|---:|---:|
| LAUNCH | 1 | 0.9% |
| TAP | 86 | 81.1% |
| SWIPE | 5 | 4.7% |
| TYPE_TEXT | 6 | 5.7% |
| BACK | 4 | 3.8% |
| HOME | 2 | 1.9% |
| WAIT | 1 | 0.9% |
| **Total** | **106** | **100%** |

#### Patrones de navegación observados

- Ciclo frecuente `Screen 2 ↔ Screen 12`: hub principal ↔ navigation drawer.
- Ciclo frecuente `Screen 2 → Screen 3/13/15 → Screen 2`: navegación a detalle y retorno al hub.
- Navegación profunda `Screen 13 → Screen 15`.
- Re-lanzamiento de app desde launcher: `Screen 27 → Screen 28`.
- Pantallas más visitadas: `Screen 2` con 15 visitas, `Screen 12` con 13 visitas y `Screen 15` con 12 visitas.

#### Casos explorados por Robo Test

| Caso explorado | Evidencia reportada | Resultado |
|---|---|---|
| Input de texto en formularios | Eventos `TYPE_TEXT`, por ejemplo eventos #16 y #18 en Pixel 5 | Exitoso |
| Navegación entre pantallas | 30 pantallas distintas en Pixel 5 | Exitoso |
| Scrolling en listas | Eventos `SWIPE`, por ejemplo #41 y #81 | Exitoso |
| Back / Home / relanzamiento | Eventos `BACK`, `HOME`, `LAUNCH` | Exitoso |
| Compatibilidad multi-dispositivo | Teléfonos y tablets, API 30 y API 34 | Sin crashes ni ANR |

### 12.5 Consolidado de pruebas de reconocimiento

| Métrica | Resultado consolidado |
|---|---|
| Monkey Test local | 500 eventos pseudoaleatorios |
| Firebase Test Lab | ~600+ acciones guiadas reportadas |
| Total aproximado | +1,100 eventos/acciones |
| Configuraciones totales | 7, considerando emulador local + configuraciones de Test Lab |
| APIs cubiertas | 30 y 34 en Firebase; 34 en emulador local |
| Tamaños de pantalla | Teléfono pequeño, mediano, Pixel 5, tablet mediana, tablet 270 DPI |
| Crashes | 0 |
| ANR | 0 |
| Resultado general | Pasa |

### 12.6 Cumplimiento por objetivo tras Sprint 3

| Objetivo | Resumen | Estado tras actualización Sprint 3 |
|---|---|---|
| OBJ-01 | Validar HU sin defectos bloqueantes | Cumple para las HUs con cobertura automatizada reportada y reconocimiento sin crashes/ANR. |
| OBJ-02 | Automatizar humo Compose | Cumple; se reportan pruebas instrumentadas para HU01–HU08, HU10 y HU13. |
| OBJ-03 | Verificar consistencia UI ↔ backend con E2E Kraken | Se mantiene como capa de estrategia; no se reemplaza por reconocimiento. |
| OBJ-04 | Detectar regresiones en < 24 h post-PR | Se mantiene con CI y pruebas automatizadas disponibles. |
| OBJ-05 | Consistencia de contrato API | Se mantiene mediante MockWebServer y pruebas JVM. |
| OBJ-06 | Medir desempeño | Cumple con perfilamiento previo en 3 dispositivos y evidencia adicional de Test Lab. |
| OBJ-07 | Documentar hallazgos y evidencia | Cumple mediante reportes, logs, actions.json, screenshots y videos. |
| OBJ-08 | Ejecutar reconocimiento exploratorio | Cumple con Monkey Test local y Firebase Test Lab Robo Test. |

### 12.7 Métricas reportadas vs §11.3

| Métrica | Valor Sprint 3 |
|---|---|
| HUs con pruebas instrumentadas | HU01–HU08, HU10, HU13 |
| Pruebas de reconocimiento aleatorias | Monkey Test local, 500 eventos |
| Pruebas de reconocimiento sistemáticas/guiadas | Firebase Test Lab Robo Test |
| Eventos Monkey procesados | 499 / 500 |
| Tasa efectiva Monkey | 99.8% de eventos procesados; resultado final `OK` |
| Acciones Pixel 5 en Firebase | 106 / 106 exitosas |
| Pantallas exploradas Pixel 5 | 30 |
| Dispositivos / configuraciones Firebase | 6 configuraciones reportadas; 5 detalladas con conteo específico visible |
| APIs cubiertas por Test Lab | API 30 y API 34 |
| Crashes / ANR | 0 / 0 |

### 12.8 Conclusiones, brechas y recomendaciones

#### Conclusiones de cierre Sprint 3

1. La estrategia mantiene las capas originales de pruebas JVM, instrumentadas, E2E, desempeño y exploratorias.
2. Para Sprint 3 se amplía explícitamente la cobertura instrumentada a HU01–HU08, HU10 y HU13.
3. Las pruebas de reconocimiento aleatorias con Monkey permiten observar estabilidad ante eventos inesperados; la ejecución terminó con resultado `OK`.
4. Las pruebas de reconocimiento sistemáticas/guiadas con Firebase Robo Test permiten observar navegación, compatibilidad y estabilidad en varios tamaños de pantalla y versiones de Android.
5. El resultado consolidado reporta 0 crashes y 0 ANR, por lo que no se evidencian defectos bloqueantes de estabilidad durante la exploración.
6. Estas pruebas no sustituyen los oráculos funcionales por HU; complementan la estrategia al cubrir robustez, compatibilidad y exploración automatizada.

#### Brechas remanentes

- HU09, HU11, HU12, HU14 y HU15 no aparecen como HUs con pruebas instrumentadas en el corte indicado.
- El informe de Firebase menciona 6 configuraciones, pero el detalle visible enumera 5 con conteo específico; conviene completar la configuración faltante o ajustar el total en la wiki.
- Algunas métricas de Firebase tienen placeholders, por ejemplo duración por dispositivo en el lote 2; conviene reemplazarlos por valores reales si están disponibles en Test Lab.
- Las afirmaciones de memory leaks deben mantenerse como “no se observó OutOfMemoryError ni fallos de memoria durante la ejecución”, no como demostración absoluta de ausencia de fugas.

#### Recomendaciones priorizadas

| # | Recomendación | Beneficio | Estado sugerido |
|---:|---|---|---|
| 1 | Completar trazabilidad exacta de clases instrumentadas para HU07, HU08, HU10 y HU13. | Evita que la cobertura quede solo a nivel de HU y permite auditar archivos/clases. | Pendiente |
| 2 | Agregar HU09, HU11, HU12, HU14 y HU15 a Compose Test si son parte del alcance final. | Cierra brechas de cobertura instrumentada. | Pendiente |
| 3 | Completar datos faltantes del lote 2 de Firebase: duración y acciones por cada dispositivo. | Mejora la calidad del informe de reconocimiento. | Pendiente |
| 4 | Mantener Monkey con seed registrada en futuras regresiones. | Permite reproducibilidad de fallos si aparecen. | Adoptado |
| 5 | Separar explícitamente reconocimiento de pruebas funcionales con oráculo por HU. | Evita confundir exploración de estabilidad con validación funcional. | Adoptado |

---

## 13. Riesgos y mitigaciones

| ID | Riesgo | Mitigación |
|---|---|---|
| R1 | Backend Heroku inestable o cold-start | Usar Docker local con `docker-compose up -d` para humo y CI; tolerar stale vía OkHttp cache. |
| R2 | Datos de prueba contaminados por concurrencia entre integrantes | Prefijos por estudiante y seed controlado al inicio de features Kraken. |
| R3 | Fragilidad de Compose Test por asincronía | `waitUntil` con timeouts explícitos; `mainClock.advanceTimeBy`; evitar `Thread.sleep`. |
| R4 | Inestabilidad de Kraken al actualizar Appium | Fijar versiones; cualquier bump requiere revalidación. |
| R5 | Cobertura superficial en HUs complejas | Cada HU debe tener mínimo un caso positivo, uno negativo y, si aplica, verificación API. |
| R6 | Regresión visual en gama baja por nuevas animaciones | Perfilamiento obligatorio en Redmi Note 9 Pro antes de mergear cambios de navegación o render. |
| R7 | Falsos positivos por Coil descargando imágenes reales en Compose Test | Usar URLs estables o nulas; no depender de imágenes reales en assertions visuales. |
| R8 | Acumulación de `.docx` regenerables en el repo | Mantener `Informe-*.docx` en `.gitignore`; versionar fuentes y resultados crudos. |
| R9 | Interpretar reconocimiento como validación funcional completa | Documentar que Monkey y Robo Test tienen oráculo de estabilidad, no oráculo funcional por HU. |
| R10 | Datos incompletos en Firebase Test Lab | Completar lote faltante y reemplazar placeholders por métricas reales de Test Lab. |

---

## 14. Herramientas y referencias

### 14.1 Stack de pruebas

| Capa | Herramienta |
|---|---|
| Build / runner | Gradle Kotlin DSL, JDK 17, Android Gradle Plugin |
| JVM | JUnit 4, MockK, kotlinx-coroutines-test, MockWebServer |
| Instrumented | Compose Test, AndroidX Test, Espresso |
| E2E | Kraken-Node 1.0.24, Cucumber, Appium 2.x, UIAutomator2 |
| Perfilamiento | `adb`, `dumpsys meminfo`, `dumpsys gfxinfo`, PowerShell 5.1 |
| Reconocimiento aleatorio | Android Monkey (`adb shell monkey`) |
| Reconocimiento sistemático/guiado | Firebase Test Lab Robo Test |
| Reportes | HTML JUnit, Kraken HTML report, logs, actions.json, screenshots, videos, `python-docx` |
| CI | GitHub Actions: `build.yml`, `ci.yml`, `release.yml` |

### 14.2 Referencias internas

- [Estrategia de pruebas actualizada](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Estrategia-de-pruebas-actualizada)
- [Sprint_3](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Sprint_3)
- [Informe pruebas de reconocimiento](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Informe-pruebas-de-reconocimento)
- [Diseño Sprint2](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Dise%C3%B1o-Sprint2)
- `kraken/KRAKEN.md` — guía de operación de la suite E2E.
- `scripts/profile-device.ps1` — script de perfilamiento.
- `scripts/generate-report.py` — generador del informe Word.

### 14.3 Convenciones que rompen E2E si se modifican

- Labels del bottom bar: `Vinilos`, `Álbumes`, `Artistas`, `colecc.`. Los `accessibility id` se derivan vía `nav_${label.lowercase()}`.
- TestTags: cualquier rename en `XxxTestTags` debe propagarse a los tests instrumentados correspondientes.
- `contentDescription` en `RoleSelectionScreen`: `Ingresar como Visitante` / `Ingresar como Coleccionista`.

---

> **Notas de versión.**
>
> - **v1 (Sprint 0–1):** documento original con 3 niveles de pruebas y catálogo TNT-01..TNT-06.
> - **v2 (cierre Sprint 1):** reescritura con 4 niveles, E2E real, TNT ampliado a TNT-01..TNT-08, perfilamiento y cobertura real inicial.
> - **v3 (Sprint 2):** actualización con informe de re-ejecución, CI activo, brechas reclasificadas como acciones del Sprint 2.
> - **v4 (Sprint 3):** actualización integral con cobertura instrumentada HU01–HU08, HU10 y HU13; incorporación de pruebas de reconocimiento aleatorias con Android Monkey y sistemáticas/guiadas con Firebase Test Lab Robo Test; consolidado de estabilidad con 0 crashes y 0 ANR.
