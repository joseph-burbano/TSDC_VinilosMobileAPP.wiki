# Diseño arquitectónico — VinilosApp

> **Documento complementario**: [Pruebas Sprint2](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Pruebas-Sprint2) — estrategia de pruebas (cubre cómo se valida cada componente descrito aquí).

## 0. Alcance del documento

Este documento describe la arquitectura tal como está implementada en `develop` al momento del Sprint 2. Cubre las siguientes Historias de Usuario y _epics_ implementados:

| ID         | Historia / Issue                                                      | Pantalla principal                                                            | Estado       |
|------------|-----------------------------------------------------------------------|-------------------------------------------------------------------------------|--------------|
| HU01       | Como visitante, navegar el catálogo de álbumes                        | [AlbumListScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/albums/AlbumListScreen.kt) | Implementada |
| HU02       | Como visitante, ver el detalle de un álbum                            | [AlbumDetailScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/albums/AlbumDetailScreen.kt) | Implementada |
| HU03       | Como visitante, navegar el listado de artistas                        | [ArtistListScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/artists/ArtistListScreen.kt) | Implementada |
| HU04       | Como visitante, ver el detalle de un artista con sus álbumes          | [ArtistDetailScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/artists/ArtistDetailScreen.kt) | Implementada |
| HU05       | Como visitante, navegar el listado de coleccionistas                  | [CollectorListScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/collectors/CollectorListScreen.kt) | Implementada |
| HU06       | Como visitante, ver el detalle de un coleccionista                    | [CollectorDetailScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/collectors/CollectorDetailScreen.kt) | Implementada |
| issue-01   | Página de inicio (Home) con secciones destacadas                      | [HomeScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/home/HomeScreen.kt) | Implementada |
| issue-02   | Selección de rol al ingresar (Visitante / Coleccionista) y persistencia | [RoleSelectionScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/role/RoleSelectionScreen.kt) | Implementada |

Cada HU referencia el código real bajo el _root_ del proyecto. El documento se organiza primero por _patrones_ (MVVM, Repository, Service Adapter), luego por diagramas transversales (paquetes, componentes, despliegue) y finalmente por _diagramas de clases por HU_.

---

## 1. Estilo arquitectónico

La aplicación sigue el patrón **MVVM** (Model–View–ViewModel) con organización por _feature folder_, complementado con un patrón **Repository** que aplica caché _cache-first_ (Room → API REST como _fallback_). La inyección de dependencias es **mixta**:

- **Hilt** para dependencias _cross-cutting_ instaladas en `SingletonComponent`: `DataStore<Preferences>`, `IPreferencesRepository` y el `AppViewModel` que las consume — ver [di/AppModule.kt](app/src/main/java/com/uniandes/vinilos/di/AppModule.kt) y [VinilosApplication.kt](app/src/main/java/com/uniandes/vinilos/VinilosApplication.kt) (`@HiltAndroidApp`).
- **Inyección manual** vía `ViewModelProvider.Factory` para los ViewModels de _feature_ (`AlbumViewModel`, `ArtistViewModel`, `CollectorViewModel`) que dependen de DAOs construidos por `VinilosDatabase.getDatabase(context)`. Esto mantiene la cadena de dependencias visible y los tests pueden inyectar mocks directamente por constructor sin runtime de Hilt.

**Principios rectores:**

- _Unidirectional Data Flow_: la UI observa `StateFlow<UiState>` y reacciona; los eventos del usuario disparan métodos del ViewModel que mutan el _state_.
- _Single source of truth_: Room es la fuente de verdad local; la API REST solo refresca el caché. DataStore es la fuente de verdad de preferencias (rol y tema).
- _Separación por capas_: ninguna capa conoce las internas de la siguiente; los modelos se mapean explícitamente entre fronteras (Entity ↔ Model).
- _Testabilidad por construcción_: cada ViewModel y Repository acepta sus dependencias por constructor; las pruebas inyectan _mocks_ con MockK sin _frameworks_ pesados.
- _Resiliencia offline_: caché en disco a dos niveles — Room (datos de dominio) y OkHttp (respuestas HTTP crudas hasta 7 días en modo _stale_).

---

## 2. Patrón MVVM

### 2.1 Roles y responsabilidades

| Capa                  | Responsabilidad                                                                          | Tecnología                                                  |
|-----------------------|------------------------------------------------------------------------------------------|-------------------------------------------------------------|
| **View** (Composable) | Renderizar el _state_ que emite el ViewModel; reportar eventos vía _callbacks_           | Jetpack Compose, Material 3, Coil                           |
| **ViewModel**         | Mantener estado de UI, exponer `StateFlow`, orquestar coroutines y traducir excepciones  | `androidx.lifecycle.ViewModel`, `kotlinx.coroutines.Flow`   |
| **Model**             | Entidades de dominio (`Album`, `Performer`, `Collector`, `UserRole`, …)                  | `data class` y `enum class` puros de Kotlin                 |

### 2.2 Diagrama de componentes MVVM

```mermaid
flowchart LR
    User([Usuario]) -->|gesto / tap| View
    subgraph V[Vista — Compose]
        View[Screen Composable<br/>colecciona StateFlow con<br/>collectAsStateWithLifecycle]
    end
    subgraph VM[ViewModel]
        State[(StateFlow<UiState>)]
        Logic[load / refresh / loadMore<br/>findById / setUserRole]
    end
    subgraph M[Model + Capa de datos]
        Repo[Repository]
        Domain[Album / Performer / Collector<br/>UserRole / Comment / Track]
    end
    View -->|eventos: onClick, onRefresh| Logic
    Logic -->|mutate| State
    State -->|emite| View
    Logic -->|llama suspend| Repo
    Repo -->|retorna| Domain
```

*Figura 1 — Vista funcional de MVVM tal como se aplica en VinilosApp.*

### 2.3 Secuencia: ciclo de vida de una pantalla

```mermaid
sequenceDiagram
    actor U as Usuario
    participant S as AlbumListScreen
    participant VM as AlbumViewModel
    participant R as AlbumRepository

    U->>S: abre la pantalla
    S->>VM: viewModel(factory = AlbumViewModel.factory(context))
    activate VM
    VM->>VM: init { load() } emite Loading
    VM->>+R: getAlbums() (suspend)
    Note over VM,R: viewModelScope cancela<br/>si la Activity muere
    R-->>-VM: List<Album>
    VM->>VM: _uiState = Success(albums)
    VM-->>S: visibleAlbums.collectAsStateWithLifecycle
    S->>U: render lista paginada
    U->>S: pull-to-refresh
    S->>VM: refresh()
    VM->>VM: _isRefreshing = true
    VM->>R: refreshAlbums() (limpia DAO + API)
    R-->>VM: List<Album>
    VM->>VM: _uiState = Success(albums)<br/>_isRefreshing = false
    deactivate VM
```

*Figura 2 — Secuencia MVVM ante carga inicial y _pull-to-refresh_.*

### 2.4 Variantes de `UiState` en el código real

Hay **dos patrones de exposición de estado** convivendo en el repositorio (ambos aceptados por el equipo):

- **Sellado** ([AlbumViewModel](app/src/main/java/com/uniandes/vinilos/ui/albums/AlbumViewModel.kt)) — `sealed interface AlbumsUiState { Loading; Success(albums); Error(message) }` expuesto como un único `StateFlow`. Útil cuando la UI necesita un único `when` exhaustivo.
- **Granular** ([ArtistViewModel](app/src/main/java/com/uniandes/vinilos/ui/artists/ArtistViewModel.kt), [CollectorViewModel](app/src/main/java/com/uniandes/vinilos/ui/collectors/CollectorViewModel.kt)) — flujos separados (`_isLoading`, `_isRefreshing`, `_error: StateFlow<String?>`, `_<list>`). Útil cuando la UI necesita reaccionar a sub-estados independientes (p. ej. mostrar el _refresh indicator_ encima de datos previos).

Ambas exponen además `visibleX` y `hasMore` derivados con `combine + stateIn(WhileSubscribed(5_000L))` para implementar paginación local de tipo "Cargar más".

---

## 3. Patrón Repository (cache-first)

### 3.1 Política

Toda lectura de datos de dominio sigue la misma política:

1. **Consultar el DAO Room.** Si retorna lista no vacía, mapear a modelo y retornar.
2. **Si el caché está vacío**, llamar a `VinilosApi` (Retrofit, ver §4), insertar el resultado en Room y retornar.
3. **`refreshX()`** — usado por _pull-to-refresh_ y el botón "Reintentar" — borra el caché (`dao.deleteAll()`) y vuelve al paso 2.

Casos especiales:

- [AlbumRepository.fetchAndCache()](app/src/main/java/com/uniandes/vinilos/repository/AlbumRepository.kt) trunca `releaseDate` a los primeros 4 caracteres antes de cachear, porque la UI solo muestra el año.
- [ArtistRepository.getPerformers()](app/src/main/java/com/uniandes/vinilos/repository/ArtistRepository.kt) **concatena `musicians + bands`** — el backend no expone un único endpoint de _performers_. Las dos llamadas se ejecutan en paralelo con `async { … }` dentro de un `coroutineScope`.
- [CollectorRepository.getCollector(id)](app/src/main/java/com/uniandes/vinilos/repository/CollectorRepository.kt) hace _per-id lookup_: `dao.findById` → si no existe, `api.getCollector(id)` → cachea resultado. Patrón a reutilizar cuando el detalle no llega en el _payload_ del listado.

### 3.2 Diagrama de secuencia _cache-first_

```mermaid
sequenceDiagram
    participant VM as ViewModel
    participant R as Repository
    participant DAO as Room DAO
    participant API as VinilosApi
    participant DB as SQLite

    VM->>+R: getAlbums()
    R->>+DAO: getAll()
    DAO->>+DB: SELECT * FROM albums
    DB-->>-DAO: rows
    DAO-->>-R: List<AlbumEntity>
    alt caché no vacío
        R->>R: entities.map { it.toAlbum() }
        R-->>VM: List<Album>
    else caché vacío
        R->>+API: GET /albums
        API-->>-R: List<Album>
        R->>R: take(4) en releaseDate
        R->>+DAO: insertAll(entities)
        DAO->>+DB: INSERT REPLACE
        DB-->>-DAO: ok
        DAO-->>-R: ok
        R-->>VM: List<Album>
    end

    Note over VM,R: refreshAlbums() ejecuta<br/>dao.deleteAll() y luego<br/>la rama "caché vacío".
```

*Figura 3 — Secuencia cache-first.*

### 3.3 Repository de preferencias (Hilt)

El componente [PreferencesRepository](app/src/main/java/com/uniandes/vinilos/repository/PreferencesRepository.kt) usa **Jetpack DataStore** y es independiente de Room. Se accede mediante la interfaz `IPreferencesRepository` que provee Hilt:

```mermaid
classDiagram
    class IPreferencesRepository {
        <<interface>>
        +userRole: Flow~UserRole?~
        +isDarkTheme: Flow~Boolean~
        +setUserRole(role)
        +clearUserRole()
        +setDarkTheme(enabled)
    }
    class PreferencesRepository {
        -dataStore: DataStore~Preferences~
        +KEY_ROLE
        +KEY_DARK_THEME
    }
    class AppModule {
        <<@Module @InstallIn(SingletonComponent)>>
        +provideDataStore(context): DataStore~Preferences~
        +providePreferencesRepository(ds): IPreferencesRepository
    }
    PreferencesRepository ..|> IPreferencesRepository
    AppModule ..> PreferencesRepository : @Provides
    AppModule ..> DataStore : @Provides
```

*Figura 4 — Repository de preferencias inyectado por Hilt.*

---

## 4. Service Adapter (red)

### 4.1 Componente y configuración

El acceso al backend se canaliza por un único objeto _singleton_, [NetworkServiceAdapter](app/src/main/java/com/uniandes/vinilos/network/NetworkServiceAdapter.kt). Se inicializa _una vez_ en `VinilosApplication.onCreate()` y luego cualquier capa consume la propiedad `api: VinilosApi`. La interfaz Retrofit [VinilosApi.kt](app/src/main/java/com/uniandes/vinilos/network/VinilosApi.kt) declara seis _endpoints_ y deserializa directamente sobre los modelos de dominio (no hay DTOs separados).

```mermaid
flowchart TB
    subgraph App["Aplicación"]
        Repo["Repositorios<br/>AlbumRepository, ArtistRepository,<br/>CollectorRepository"]
    end
    subgraph NA["NetworkServiceAdapter — singleton"]
        direction TB
        Init["init(context) idempotente"]
        Retro["Retrofit<br/>baseUrl Heroku<br/>GsonConverterFactory"]
        OkHttp["OkHttpClient"]
        OkHttp --> CacheLayer["Cache disco<br/>vinilos_http_cache 10 MiB"]
        OkHttp --> Net["NetworkInterceptor<br/>fuerza Cache-Control max-age 60s"]
        OkHttp --> Off["Interceptor<br/>onlyIfCached + maxStale 7 días<br/>cuando no hay red"]
        OkHttp --> Log["HttpLoggingInterceptor BASIC"]
        Retro --> OkHttp
    end
    Backend[("Backend Vinilos<br/>NestJS + PostgreSQL<br/>Heroku")]
    Repo -->|api.getX| Retro
    OkHttp -->|HTTPS| Backend
    Init -.crea.-> Retro
```

*Figura 5 — Service Adapter con doble caché (Room a nivel dominio + OkHttp a nivel HTTP).*

### 4.2 Endpoints expuestos

| Verbo | Ruta                       | Modelo retornado     | Consumidor                      |
|-------|----------------------------|----------------------|---------------------------------|
| GET   | `/musicians`               | `List<Performer>`    | `ArtistRepository.getPerformers` |
| GET   | `/bands`                   | `List<Performer>`    | `ArtistRepository.getPerformers` |
| GET   | `/albums`                  | `List<Album>`        | `AlbumRepository.getAlbums`     |
| GET   | `/albums/{id}`             | `Album`              | (reservado para detalle remoto) |
| GET   | `/collectors`              | `List<Collector>`    | `CollectorRepository.getCollectors` |
| GET   | `/collectors/{id}`         | `Collector`          | `CollectorRepository.getCollector` |

`baseUrl` se centraliza en [util/Constants.kt](app/src/main/java/com/uniandes/vinilos/util/Constants.kt) apuntando al despliegue Heroku.

### 4.3 Estrategia de caché HTTP

El backend (NestJS) no envía `Cache-Control`, así que la app la **fuerza del lado cliente** con dos interceptors:

- **`rewriteCacheHeaders` (network interceptor)**: re-escribe la respuesta entrante para fijar `Cache-Control: max-age=60` — evita golpear Heroku en cada navegación entre _tabs_ dentro del mismo minuto.
- **`offlineFallback` (interceptor)**: si `ConnectivityManager` reporta sin red, fuerza `onlyIfCached + maxStale=7d` en la _request_ de salida — la app sigue funcionando _offline_ con datos de hasta una semana.

Esta capa es **complementaria** al caché Room: Room sobrevive reinicios de proceso y permite consultas relacionales locales; el caché HTTP elimina _round-trips_ cuando la app vuelve a pedir el mismo recurso por red.

---

## 5. Diagrama de paquetes

Estructura por _feature_ dentro del namespace raíz `com.uniandes.vinilos`:

```mermaid
flowchart TB
    Root[com.uniandes.vinilos<br/>MainActivity, VinilosApplication, AppViewModel]

    Root --> di[di/<br/>AppModule]
    Root --> model[model/<br/>Album · Performer · Collector<br/>Track · Comment · CollectorAlbum<br/>UserRole]
    Root --> network[network/<br/>VinilosApi · NetworkServiceAdapter]
    Root --> repo[repository/<br/>AlbumRepository · ArtistRepository<br/>CollectorRepository · PreferencesRepository<br/>IPreferencesRepository]
    Root --> db[database/<br/>VinilosDatabase · Converters<br/>AlbumMappers · Mappers · CollectorMappers]
    Root --> dao[database/dao/<br/>AlbumDao · PerformerDao · CollectorDao]
    Root --> ent[database/entities/<br/>AlbumEntity · PerformerEntity · CollectorEntity]
    Root --> util[util/<br/>Constants · FakeData]
    Root --> ui[ui/]

    ui --> ui_nav[navigation/<br/>AppNavigation · Screen · BottomNavItem]
    ui --> ui_home[home/<br/>HomeScreen]
    ui --> ui_role[role/<br/>RoleSelectionScreen]
    ui --> ui_albums[albums/<br/>AlbumListScreen · AlbumDetailScreen<br/>AlbumViewModel]
    ui --> ui_artists[artists/<br/>ArtistListScreen · ArtistDetailScreen<br/>ArtistViewModel]
    ui --> ui_collectors[collectors/<br/>CollectorListScreen · CollectorDetailScreen<br/>CollectorViewModel]
    ui --> ui_components[components/<br/>AlbumCover · VinilosTopBar<br/>HamburgerMenuButton · AppSettingsDrawer]
    ui --> ui_theme[theme/<br/>Theme · Color · Type]
```

*Figura 6 — Diagrama de paquetes.*

**Justificación.** Cada HU concentra su código en su propia carpeta dentro de `ui/<feature>/`, lo que minimiza conflictos de _merge_ cuando varios miembros del equipo trabajan en paralelo y facilita localizar el código que implementa una historia. Los paquetes _horizontales_ (`network/`, `repository/`, `database/`) agrupan código transversal compartido entre HUs.

---

## 6. Diagrama de componentes

Capas lógicas y dependencias unidireccionales:

```mermaid
flowchart TB
    subgraph Presentation["Capa de presentación — Compose"]
        direction TB
        Nav["AppNavigation<br/>Scaffold + NavHost + BottomBar<br/>+ ModalNavigationDrawer"]
        Screens["Screens por HU<br/>Home · RoleSelection<br/>Album/Artist/Collector List & Detail"]
        Comp["Componentes compartidos<br/>VinilosTopBar · AlbumCover<br/>AppSettingsDrawer"]
    end

    subgraph VMLayer["Capa de ViewModels"]
        direction TB
        AppVM["AppViewModel<br/>(@HiltViewModel)<br/>userRole · isDarkTheme · isReady"]
        FeatureVM["Feature ViewModels<br/>Album/Artist/Collector<br/>activity-scoped vía factory"]
    end

    subgraph DataLayer["Capa de datos"]
        direction TB
        Repos["Repositorios<br/>Album · Artist · Collector"]
        PrefRepo["PreferencesRepository<br/>(@Singleton vía Hilt)"]
        Adapter["NetworkServiceAdapter<br/>Retrofit + OkHttp + caché HTTP"]
        DAOs["DAOs Room<br/>Album · Performer · Collector"]
        DataStore[("DataStore<br/>Preferences")]
        RoomDB[("VinilosDatabase v3<br/>SQLite")]
    end

    subgraph External["Servicios externos"]
        Backend[("Backend NestJS<br/>Heroku<br/>vinyls-backend-miso-g-013")]
    end

    Screens --> Nav
    Screens --> Comp
    Screens -->|collectAsStateWithLifecycle| FeatureVM
    Screens -->|collectAsStateWithLifecycle| AppVM
    FeatureVM --> Repos
    AppVM --> PrefRepo
    Repos --> DAOs
    Repos --> Adapter
    PrefRepo --> DataStore
    DAOs --> RoomDB
    Adapter -->|HTTPS| Backend
```

*Figura 7 — Diagrama de componentes.*

---

## 7. Diagramas de clases por Historia de Usuario

### 7.1 HU01 + HU02 — Catálogo y detalle de álbumes

Ambas HU comparten el `AlbumViewModel` _activity-scoped_ desde `AppNavigation` para evitar dos cargas separadas del catálogo: la pantalla de detalle resuelve el álbum llamando a `findById(albumId)` sobre el VM ya cargado.

```mermaid
classDiagram
    direction LR
    class Album {
        +id: Int
        +name: String
        +cover: String
        +releaseDate: String
        +description: String
        +genre: String
        +recordLabel: String
        +tracks: List~Track~
        +performers: List~Performer~
        +comments: List~Comment~
    }
    class Track {
        +id: Int
        +name: String
        +duration: String
    }
    class Comment {
        +id: Int
        +description: String
        +rating: Int
    }
    class AlbumEntity {
        +id: Int
        +name, cover, ...
        +tracksJson: String
        +performersJson: String
        +commentsJson: String
    }
    class AlbumDao {
        <<interface>>
        +getAll(): List~AlbumEntity~
        +findById(id): AlbumEntity?
        +insertAll(albums)
        +deleteAll()
    }
    class AlbumRepository {
        -dao: AlbumDao
        -api: VinilosApi
        +getAlbums(): List~Album~
        +refreshAlbums(): List~Album~
    }
    class AlbumsUiState {
        <<sealed>>
        Loading
        Success(albums)
        Error(message)
    }
    class AlbumViewModel {
        -repository: AlbumRepository
        +uiState: StateFlow~AlbumsUiState~
        +visibleAlbums: StateFlow~List~Album~~
        +hasMore: StateFlow~Boolean~
        +isRefreshing: StateFlow~Boolean~
        +load()
        +refresh()
        +loadMore()
        +findById(id) Album?
    }
    class AlbumListScreen {
        <<Composable>>
        viewModel: AlbumViewModel
        onAlbumClick: (Int) -> Unit
    }
    class AlbumDetailScreen {
        <<Composable>>
        albumId: Int
        viewModel: AlbumViewModel
        onBack: () -> Unit
    }

    AlbumListScreen --> AlbumViewModel : observa
    AlbumDetailScreen --> AlbumViewModel : findById
    AlbumViewModel --> AlbumRepository
    AlbumViewModel --> AlbumsUiState
    AlbumRepository --> AlbumDao
    AlbumRepository --> VinilosApi
    AlbumDao --> AlbumEntity
    AlbumRepository ..> Album
    Album "1" --> "*" Track
    Album "1" --> "*" Comment
```

*Figura 8 — Clases para HU01 (lista) + HU02 (detalle).*

### 7.2 HU03 + HU04 — Listado y detalle de artistas

Misma estructura que para álbumes, sustituyendo `Album` por `Performer`. La particularidad es que el DAO no recibe directamente del API: el repositorio hace **dos llamadas paralelas** (`musicians` + `bands`) y las concatena.

```mermaid
classDiagram
    direction LR
    class Performer {
        +id: Int
        +name: String
        +image: String
        +description: String
        +birthDate: String?
        +creationDate: String?
        +albums: List~Album~
    }
    class PerformerEntity {
        +id: Int
        +name, image, ...
        +albumsJson: String
    }
    class PerformerDao {
        <<interface>>
        +getAll(): List~PerformerEntity~
        +findById(id): PerformerEntity?
        +insertAll(performers)
        +deleteAll()
    }
    class ArtistRepository {
        -dao: PerformerDao
        -api: VinilosApi
        +getPerformers(): List~Performer~
        +refreshPerformers(): List~Performer~
    }
    class ArtistViewModel {
        -repository: ArtistRepository
        +artists: StateFlow~List~Performer~~
        +visibleArtists: StateFlow~List~Performer~~
        +hasMore, isLoading, isRefreshing, error: StateFlow
        +load()
        +refresh()
        +loadMore()
        +findPerformerById(id): Performer?
    }
    class ArtistListScreen {
        <<Composable>>
    }
    class ArtistDetailScreen {
        <<Composable>>
    }

    ArtistListScreen --> ArtistViewModel
    ArtistDetailScreen --> ArtistViewModel : findPerformerById
    ArtistViewModel --> ArtistRepository
    ArtistRepository --> PerformerDao
    ArtistRepository --> VinilosApi : async{getMusicians} + async{getBands}
    PerformerDao --> PerformerEntity
    ArtistRepository ..> Performer
    Performer "*" --> "*" Album
```

*Figura 9 — Clases para HU03 (lista) + HU04 (detalle).*

### 7.3 HU05 + HU06 — Listado y detalle de coleccionistas

Coleccionistas introducen el patrón _per-id lookup_: el detalle puede resolverse desde caché o, si no existe, hace una llamada puntual al API y persiste el resultado.

```mermaid
classDiagram
    direction LR
    class Collector {
        +id: Int
        +name: String
        +telephone: String?
        +email: String?
        +description: String?
        +image: String?
        +comments: List~Comment~
        +favoritePerformers: List~Performer~
        +collectorAlbums: List~CollectorAlbum~
    }
    class CollectorAlbum {
        +id: Int
        +price: Double
        +status: String
    }
    class CollectorEntity {
        +id, name, telephone, email, ...
        +collectorAlbums: String  // JSON
        +favoritePerformers: String  // JSON
    }
    class CollectorDao {
        <<interface>>
        +getAll(): List~CollectorEntity~
        +findById(id): CollectorEntity?
        +insertAll(collectors)
        +deleteAll()
    }
    class CollectorRepository {
        -dao: CollectorDao
        -api: VinilosApi
        +getCollectors(): List~Collector~
        +refreshCollectors(): List~Collector~
        +getCollector(id): Collector?
    }
    class CollectorViewModel {
        -repository: CollectorRepository
        +collectors, visibleCollectors: StateFlow
        +selected: StateFlow~Collector?~
        +isLoading, isRefreshing, error: StateFlow
        +load(), refresh(), loadMore()
        +loadDetail(id)
    }
    class CollectorListScreen
    class CollectorDetailScreen

    CollectorListScreen --> CollectorViewModel
    CollectorDetailScreen --> CollectorViewModel : loadDetail
    CollectorViewModel --> CollectorRepository
    CollectorRepository --> CollectorDao
    CollectorRepository --> VinilosApi : getCollectors / getCollector(id)
    CollectorDao --> CollectorEntity
    CollectorRepository ..> Collector
    Collector "1" --> "*" CollectorAlbum
    Collector "*" --> "*" Performer : favoritePerformers
```

*Figura 10 — Clases para HU05 (lista) + HU06 (detalle con per-id lookup).*

### 7.4 issue-02 — Login por Roles + tema de la app

La selección de rol y el tema se manejan en un **AppViewModel _app-scoped_** inyectado por Hilt y observado tanto desde [MainActivity.kt](app/src/main/java/com/uniandes/vinilos/MainActivity.kt) como desde [AppNavigation.kt](app/src/main/java/com/uniandes/vinilos/ui/navigation/AppNavigation.kt). El _splash screen_ se mantiene visible hasta que `isReady` emite `true` (es decir, hasta que `DataStore` haya entregado el primer valor de `userRole`), evitando un parpadeo entre la pantalla de selección y la Home.

```mermaid
classDiagram
    direction LR
    class UserRole {
        <<enum>>
        VISITOR
        COLLECTOR
    }
    class IPreferencesRepository {
        <<interface>>
        +userRole: Flow~UserRole?~
        +isDarkTheme: Flow~Boolean~
        +setUserRole(role)
        +clearUserRole()
        +setDarkTheme(enabled)
    }
    class PreferencesRepository {
        <<@Singleton @Inject>>
        -dataStore: DataStore~Preferences~
        +KEY_ROLE
        +KEY_DARK_THEME
    }
    class DataStore {
        <<Jetpack DataStore>>
        Preferences
    }
    class AppViewModel {
        <<@HiltViewModel @Inject>>
        -prefs: IPreferencesRepository
        +userRole: StateFlow~UserRole?~
        +isDarkTheme: StateFlow~Boolean~
        +isReady: StateFlow~Boolean~
        +setUserRole(role)
        +clearUserRole()
        +toggleDarkTheme()
    }
    class AppModule {
        <<@Module @InstallIn(SingletonComponent)>>
        +provideDataStore(ctx): DataStore
        +providePreferencesRepository(ds): IPreferencesRepository
    }
    class RoleSelectionScreen {
        <<Composable>>
        onRoleSelected(role)
    }
    class MainActivity {
        <<@AndroidEntryPoint>>
        -appViewModel: AppViewModel
        installSplashScreen()
        keepOnScreenCondition !isReady
    }
    class AppSettingsDrawer {
        <<Composable>>
        userRole, isDarkTheme
        onToggleTheme, onBecomeCollector,<br/>onLeaveCollector, onCloseDrawer
    }

    PreferencesRepository ..|> IPreferencesRepository
    PreferencesRepository --> DataStore
    AppModule ..> PreferencesRepository : @Provides
    AppModule ..> DataStore : @Provides
    AppViewModel --> IPreferencesRepository
    AppViewModel ..> UserRole
    MainActivity --> AppViewModel
    RoleSelectionScreen ..> AppViewModel : setUserRole
    AppSettingsDrawer ..> AppViewModel : toggleDarkTheme<br/>setUserRole
```

*Figura 11 — Clases para issue-02 (Login por Roles) y persistencia de tema.*

**Flujo de arranque (issue-02 + issue-01):**

```mermaid
sequenceDiagram
    actor U as Usuario
    participant App as VinilosApplication
    participant Act as MainActivity
    participant VM as AppViewModel
    participant Pref as PreferencesRepository
    participant DS as DataStore
    participant Nav as AppNavigation

    App->>App: HiltAndroidApp inicia
    App->>App: NetworkServiceAdapter.init(this)
    Act->>Act: installSplashScreen()
    Act->>VM: by viewModels (Hilt resuelve)
    VM->>Pref: collect userRole
    Pref->>DS: data.map { prefs[KEY_ROLE] }
    DS-->>Pref: emite valor o null
    Pref-->>VM: Flow<UserRole?>
    VM->>VM: isReady = true
    Act->>Act: splash.keepOnScreen=false
    Act->>Nav: setContent { AppNavigation }
    alt userRole == null
        Nav->>U: RoleSelectionScreen
        U->>Nav: tap "Visitante" / "Coleccionista"
        Nav->>VM: setUserRole(role)
        VM->>Pref: setUserRole(role) (suspend)
        Pref->>DS: edit { prefs[KEY_ROLE] = role.name }
        Nav->>Nav: navigate(Home)
    else userRole presente
        Nav->>U: HomeScreen directo
    end
```

*Figura 12 — Secuencia de arranque, splash gating y selección de rol.*

### 7.5 issue-01 — HomeScreen y composición de ViewModels

`HomeScreen` consume **los tres feature ViewModels en simultáneo** para presentar tres _carruseles_ destacados (álbumes, artistas, coleccionistas). Por eso `AppNavigation` instancia los tres VMs una sola vez vía _factory_ y los pasa al composable de Home. La misma instancia se reutiliza al navegar a las pestañas de listado, evitando refetch.

```mermaid
classDiagram
    direction LR
    class HomeScreen {
        <<Composable>>
        albumViewModel
        artistViewModel
        collectorViewModel
        userRole
        onAlbumClick / onArtistClick / onCollectorClick
        onMenuClick
    }
    class AppNavigation {
        <<Composable>>
        navController
        viewModel(factory) x3
    }
    class AlbumViewModel
    class ArtistViewModel
    class CollectorViewModel

    AppNavigation --> AlbumViewModel : viewModel(factory)
    AppNavigation --> ArtistViewModel : viewModel(factory)
    AppNavigation --> CollectorViewModel : viewModel(factory)
    AppNavigation --> HomeScreen : pasa los 3 VMs
    HomeScreen --> AlbumViewModel : observa visibleAlbums
    HomeScreen --> ArtistViewModel : observa visibleArtists
    HomeScreen --> CollectorViewModel : observa visibleCollectors
```

*Figura 13 — Composición del Home con los tres ViewModels.*

### 7.6 Persistencia y red — clases compartidas

Componentes transversales que sirven a todas las HU.

```mermaid
classDiagram
    class VinilosDatabase {
        <<@Database version=3>>
        @TypeConverters(Converters)
        +albumDao(): AlbumDao
        +performerDao(): PerformerDao
        +collectorDao(): CollectorDao
        +getDatabase(ctx): VinilosDatabase
    }
    class Converters {
        <<TypeConverters>>
        Gson para List~Track~,<br/>List~Performer~, List~Comment~,<br/>List~CollectorAlbum~, etc.
    }
    class MIGRATION_1_2 {
        <<Migration>>
        ALTER TABLE performers<br/>ADD COLUMN albums TEXT
    }
    class MIGRATION_2_3 {
        <<Migration>>
        CREATE TABLE collectors
    }
    class VinilosApi {
        <<interface @Retrofit>>
        +getMusicians()
        +getBands()
        +getAlbums()
        +getAlbum(id)
        +getCollectors()
        +getCollector(id)
    }
    class NetworkServiceAdapter {
        <<object>>
        -httpClient: OkHttpClient
        -retrofit: Retrofit
        +init(context)
        +api: VinilosApi
    }
    class Constants {
        +BASE_URL: String
    }

    VinilosDatabase --> Converters
    VinilosDatabase --> MIGRATION_1_2
    VinilosDatabase --> MIGRATION_2_3
    NetworkServiceAdapter --> VinilosApi : retrofit.create
    NetworkServiceAdapter --> Constants : BASE_URL
```

*Figura 14 — Persistencia (Room) y red (Retrofit + OkHttp) compartidas.*

---

## 8. Modelo de datos persistido (Room v3)

```mermaid
erDiagram
    ALBUMS {
        int id PK
        string name
        string cover
        string releaseDate
        string genre
        string recordLabel
        string description
        string tracksJson
        string performersJson
        string commentsJson
    }
    PERFORMERS {
        int id PK
        string name
        string image
        string description
        string birthDate
        string creationDate
        string albumsJson
    }
    COLLECTORS {
        int id PK
        string name
        string telephone
        string email
        string birthDate
        string description
        string image
        string collectorAlbums
        string favoritePerformers
    }
```

*Figura 15 — Tablas Room v3.*

**Migrations** ([VinilosDatabase.kt](app/src/main/java/com/uniandes/vinilos/database/VinilosDatabase.kt)):

| De → A | Cambio                                                       |
|--------|--------------------------------------------------------------|
| 1 → 2  | `ALTER TABLE performers ADD COLUMN albums TEXT NOT NULL DEFAULT '[]'` |
| 2 → 3  | `CREATE TABLE collectors (id, name, telephone, email, birthDate, description, image, collectorAlbums, favoritePerformers)` |

> Las listas se serializan a JSON con Gson vía [Converters.kt](app/src/main/java/com/uniandes/vinilos/database/Converters.kt). Cuando una HU añada un nuevo `List<T>`, se debe extender ese mismo archivo para mantener un único punto de configuración de los _type converters_.

---

## 9. Trazabilidad HU ↔ código

| HU       | Pantalla                          | ViewModel               | Repository             | Persistencia                        | Endpoint(s)                     |
|----------|-----------------------------------|-------------------------|------------------------|-------------------------------------|---------------------------------|
| HU01     | `AlbumListScreen`                 | `AlbumViewModel`        | `AlbumRepository`      | `AlbumDao` + `AlbumEntity`          | `GET /albums`                   |
| HU02     | `AlbumDetailScreen`               | `AlbumViewModel` (reusa) | (reusa)                | (reusa caché HU01)                  | (consume catálogo HU01)         |
| HU03     | `ArtistListScreen`                | `ArtistViewModel`       | `ArtistRepository`     | `PerformerDao` + `PerformerEntity`  | `GET /musicians` + `GET /bands` |
| HU04     | `ArtistDetailScreen`              | `ArtistViewModel` (reusa) | (reusa)              | Migración v1→v2 añade `performers.albums` | (consume catálogo HU03)   |
| HU05     | `CollectorListScreen`             | `CollectorViewModel`    | `CollectorRepository`  | `CollectorDao` + `CollectorEntity`  | `GET /collectors`               |
| HU06     | `CollectorDetailScreen`           | `CollectorViewModel`    | `CollectorRepository.getCollector(id)` | (reusa o `findById`)        | `GET /collectors/{id}`          |
| issue-01 | `HomeScreen`                      | Album/Artist/Collector VMs (3 simultáneos) | (los 3 repos) | (reusa cachés)                      | (todas las del catálogo)        |
| issue-02 | `RoleSelectionScreen` + `AppSettingsDrawer` | `AppViewModel`        | `PreferencesRepository`| DataStore (`vinilos_prefs`)         | (no consume API)                |

---

## 10. Decisiones arquitectónicas

| Decisión                                                       | Justificación                                                                                                                              |
|----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| MVVM + Repository en lugar de MVI o Redux                      | Curva de aprendizaje baja; alineado con la _Android Architecture Guide_ oficial; suficiente para el alcance del proyecto.                  |
| **DI mixta**: Hilt para _cross-cutting_, _factory_ manual para _features_ | Hilt simplifica la propagación de DataStore y AppViewModel, pero los repositorios de _feature_ se dejan inyectables por constructor para que los tests no requieran `@HiltAndroidTest`. |
| VM _activity-scoped_ compartido entre Home, Lista y Detalle    | Evita una segunda llamada al API al abrir el detalle; mantiene una única fuente de verdad del catálogo en memoria.                         |
| Cache-first (Room → API)                                       | Permite navegación _offline_ tras la primera carga; reduce latencia percibida; `refresh()` explícito limpia y vuelve a cargar.             |
| Caché HTTP adicional en OkHttp (10 MiB, max-age 60s, max-stale 7d) | Cubre el escenario "vuelvo a abrir la app sin red"; el backend NestJS no envía `Cache-Control`, así que la app la fuerza con interceptors. |
| Mapeo Entity ↔ Model en fronteras (`database/<X>Mappers.kt`)   | Aísla cambios del backend y permite ciclos de vida distintos por capa (p. ej. truncar `releaseDate` al año al cachear).                    |
| Migrations Room versionadas (v1→v2→v3)                         | Permite agregar columnas y tablas sin perder datos; reemplaza `fallbackToDestructiveMigration` (no se activa).                             |
| Dos variantes de `UiState`: sealed (Albums) vs granular (Artists, Collectors) | Patrones equivalentes; el equipo aceptó ambos en _code review_. No se uniforma sin acuerdo explícito.                            |
| Splash _gated_ por `isReady` (DataStore)                       | Evita _flash_ de RoleSelection cuando el rol ya estaba persistido y se cargó del disco después del primer frame.                            |
| TestTags para Compose + `contentDescription` para Appium       | TestTag es invisible para Espresso/Compose Test; `contentDescription` es lo que UIAutomator2/Appium consume vía accessibility id. No son intercambiables. |

---

## 11. Diagrama de despliegue

```mermaid
flowchart LR
    subgraph DevDevice["Dispositivo / Emulador"]
        APP["VinilosApp APK<br/>min SDK 24, target SDK 36"]
        APP --> RoomFile[("/data/data/.../databases/<br/>vinilos_database")]
        APP --> CacheDir[("/data/data/.../cache/<br/>vinilos_http_cache 10 MiB")]
        APP --> DSFile[("/data/data/.../files/datastore/<br/>vinilos_prefs.preferences_pb")]
    end

    subgraph Heroku["Heroku — entorno productivo"]
        Backend["NestJS + TypeORM<br/>vinyls-backend-miso-g-013<br/>5fad2b4cf522.herokuapp.com"]
        Backend --> PG[("PostgreSQL<br/>Heroku Postgres")]
    end

    subgraph LocalDev["Backend local opcional (dev)"]
        BackendLocal["NestJS local :3000"]
        BackendLocal --> PGLocal[("PostgreSQL Docker")]
    end

    APP -- HTTPS --> Backend
    APP -. "dev: adb reverse tcp:3000" .-> BackendLocal

    subgraph CI["CI / Releases"]
        GH["GitHub Actions<br/>build.yml + release.yml"]
        GH -->|on PR| BuildArtifact["vinilos.apk debug"]
        GH -->|on tag v*| Release["GitHub Release con APK"]
    end
```

*Figura 16 — Despliegue.*

**Conectividad:**

- Producción: HTTPS contra Heroku (`Constants.BASE_URL`).
- Desarrollo local con backend embebido: emulador usa `10.0.2.2:3000` (alias del host); dispositivo físico requiere `adb reverse tcp:3000 tcp:3000` — Kraken `run.sh` lo aplica automáticamente.

---

## 12. Convenciones de nombres

- **Modelos de dominio** (`com.uniandes.vinilos.model.*`): nombre singular, sin sufijo (`Album`, `Performer`, `Track`, `Collector`, `Comment`, `UserRole`, `CollectorAlbum`).
- **Entities Room** (`database.entities.*`): `<Modelo>Entity` (`AlbumEntity`, `PerformerEntity`, `CollectorEntity`).
- **DAOs** (`database.dao.*`): `<Modelo>Dao` (`AlbumDao`, `PerformerDao`, `CollectorDao`).
- **Sin DTOs separados**: Retrofit deserializa directamente en los modelos de dominio. Solo se introduciría un DTO si el _shape_ JSON divergiera del modelo.
- **ViewModels**: `ui.<feature>.<Feature>ViewModel`.
- **Screens**: `ui.<feature>.<Feature>Screen` — _composable_ principal por pantalla.
- **TestTags**: nombres semánticos en `snake_case` (`album_list`, `album_item_<id>`, `album_detail_back`).
- **Accessibility ids para Kraken/Appium**: `nav_<label.lowercase()>` para los _tabs_ del bottom bar (`nav_vinilos`, `nav_álbumes`, `nav_artistas`, `nav_colecc.`). Renombrar un _tab_ rompe E2E silenciosamente.

---

## 13. Cómo evolucionar el documento

Cuando se agregue una HU nueva:

1. Añadirla a la tabla de §0 con su pantalla y estado.
2. Si introduce una nueva _feature folder_, actualizar el diagrama de paquetes (§5).
3. Si toca el _layering_ (p. ej. agregar GraphQL, otro DataStore, _workers_ de WorkManager), actualizar el diagrama de componentes (§6).
4. Crear su propia subsección bajo §7 con el _classDiagram_ correspondiente.
5. Si introduce migración Room, agregar fila en §8 y aumentar `version` en `@Database`.
6. Actualizar la tabla de trazabilidad (§9).
7. Reflejar la nueva cobertura en [Pruebas Sprint2](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Pruebas-Sprint2) — al menos 1 test JVM + 1 Compose Test + 1 escenario Kraken por HU (criterio § 11.1 de la estrategia).

---
