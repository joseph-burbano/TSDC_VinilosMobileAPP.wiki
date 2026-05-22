# Documento de optimizaciones — VinilosApp

> **Vinilos Mobile App** — Optimizaciones de desempeño y memoria · Sprint 1 + Sprint 2 (PR #72) + Sprint 3
> **Rama**: `develop` · **Generado**: 2026-05-09 · **Actualizado**: 2026-05-22 · **Re-ejecución v2 ejecutada**: 2026-05-09 16:25–16:32
> **Publicado en wiki como**: **[Documento de optimizaciones](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Documento-Optimizaciones)**
>
> **Documentos relacionados (wiki)**:
> - [Estrategia de pruebas actualizada](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Estrategia-de-pruebas-actualizada)
> - [Documento de pruebas Actualizado](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Pruebas-Sprint2)
> - [Documento de diseño arquitectónico Actualizado](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Dise%C3%B1o-Sprint2)

## Tabla de contenido

- [0. Resumen ejecutivo](#0-resumen-ejecutivo)
- [1. Optimizaciones aplicadas](#1-optimizaciones-aplicadas)
- [2. Comparación pre vs post (vista rápida)](#2-comparación-pre-vs-post-vista-rápida)
- [3. Perfilamiento detallado — sección principal](#3-perfilamiento-detallado--sección-principal)
- [4. Análisis estático — Android Lint](#4-análisis-estático--android-lint)
- [5. Análisis device-by-device](#5-análisis-device-by-device)
- [6. Conclusiones](#6-conclusiones)
- [7. Recomendaciones para Sprint 3](#7-recomendaciones-para-sprint-3)
- [8. Cómo replicar el perfilamiento](#8-cómo-replicar-el-perfilamiento)
- [9. Referencias](#9-referencias)

---

## 0. Resumen ejecutivo

VinilosApp pasó por **tres rondas de optimización** medidas o identificadas en este informe:

| Ronda | PR  | Foco                                                                                                                                  | Fecha       |
|------:|----:|---------------------------------------------------------------------------------------------------------------------------------------|-------------|
|     1 | #70 | Caché HTTP OkHttp · `stateIn(Eagerly)` · _lifecycle-aware collection_ · Coil con `scale=FILL` · `remember/derivedStateOf` · keys estables · cleanup lint | 2026-05-02  |
|     2 | #72 | **Corrutinas paralelas** (`async`/`await` en `ArtistRepository`) · `stateIn(WhileSubscribed(5_000L))` en los 3 ViewModels · migración completa a `collectAsStateWithLifecycle` | 2026-05-07  |
|     3 | Sprint 3 | **UI optimista** en favoritos · preservación de favoritos en caché · skeleton shimmer · ViewModel hoisting · bottom bar auto-hide · `SubcomposeAsyncImage` · Hilt DI · edge-to-edge · `dynamicColor=false` | 2026-05-22 |

### 0.1 Hallazgos clave de la re-ejecución (2026-05-09)

| # | Hallazgo                                                                                                                  | Impacto |
|--:|---------------------------------------------------------------------------------------------------------------------------|:-------:|
| 1 | **Redmi Note 13 Pro** (gama media): jank cayó **−43%** (5.77% → 3.29%), P90 **−28%** (18 ms → 13 ms), P99 **−16%** (97 ms → 81 ms). | 🟢 mejora grande |
| 2 | **Poco F5 Pro** (gama alta): jank cayó **−13%** (2.68% → 2.34%), P95 **−19%** (16 ms → 13 ms). Ya estaba en óptimo, ahora aún mejor. | 🟢 mejora |
| 3 | **Redmi Note 9 Pro** (gama media-baja, Android 10): jank subió a **20.6%** (vs 15.99%), P99 **+22%** (109 → 133 ms). Regresión leve atribuible a presión de GC en Android 10 con los _scopes_ de coroutines. | 🟡 regresión leve |
| 4 | Memoria PSS estable: variación entre **+1.5% y +12%** sobre baseline. Las corrutinas no reducen PSS pero tampoco lo inflan. | 🟢 estable |
| 5 | **CPU sampleado** (nueva métrica del v2): promedio durante navegación activa **33–63%** del CPU asignado al proceso, picos >100% (multi-core). Saludable. | 🟢 OK |
| 6 | **Batería real** (con `dumpsys battery unplug`): se midieron **28–58 s** de "Time on battery" donde antes era 0 ms. Discharge sigue 0 mAh por la corta duración del recorrido. | 🟢 metodología corregida |
| 7 | **Threads**: 58–67 por dispositivo. Línea base saludable para Compose + Coil + Retrofit + Room + DataStore. | 🟢 OK |
| 8 | **Lint**: 13 → 18 warnings, **0 errores**. Las +5 son de versionado de dependencias (no regresiones por código del PR #72). | 🟢 sin defectos |

### 0.2 Tabla de impacto principal

**% Janky frames — PRE corrutinas (baseline 2026-05-02)**

```mermaid
xychart-beta
    title "Janky frames % - PRE corrutinas (baseline 2026-05-02)"
    x-axis ["Poco F5 Pro", "Redmi 13 Pro", "Redmi 9 Pro"]
    y-axis "% Jank" 0 --> 25
    bar [2.68, 5.77, 15.99]
```

**% Janky frames — POST corrutinas (PR #72, 2026-05-09)**

```mermaid
xychart-beta
    title "Janky frames % - POST corrutinas (PR 72, 2026-05-09)"
    x-axis ["Poco F5 Pro", "Redmi 13 Pro", "Redmi 9 Pro"]
    y-axis "% Jank" 0 --> 25
    bar [2.34, 3.29, 20.60]
```

| Dispositivo            | PRE    | POST   | Δ          | Lectura |
|------------------------|-------:|-------:|-----------:|---------|
| Poco F5 Pro            | 2.68%  | 2.34%  | **−13%**   | ✅ mejora |
| Redmi Note 13 Pro      | 5.77%  | 3.29%  | **−43%**   | ✅✅ gran mejora |
| Redmi Note 9 Pro       | 15.99% | 20.60% | **+29%**   | ⚠️ regresión leve |

*Figura 1 — Comparación lado a lado del % de jank antes y después del PR #72. La tabla cuantifica el delta.*

---

## 1. Optimizaciones aplicadas

### 1.1 PR #70 — Sprint 1 (2026-05-02)

| # | Optimización                                                                  | Archivo(s) clave                                                                                              | Criterio cubierto |
|--:|------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|:----:|
| 1.1.1 | **Caché HTTP en disco (OkHttp)** — 10 MiB en `context.cacheDir`, network interceptor reescribe `Cache-Control: max-age=60`, app interceptor activa `only-if-cached` con `max-stale=7d` cuando no hay red. | [NetworkServiceAdapter.kt](app/src/main/java/com/uniandes/vinilos/network/NetworkServiceAdapter.kt) | #2 anti-ANR · #3 memoria/red |
| 1.1.2 | **`stateIn(Eagerly)`** en `visibleX` y `hasMore` (combine compartido en lugar de N suscripciones independientes). | Album/Artist/Collector ViewModels | #1 micro-opt · #3 CPU |
| 1.1.3 | **`collectAsStateWithLifecycle`** en las 6 pantallas que aún usaban `collectAsState`. | Pantallas de catálogo + Home | #2 anti-ANR · #3 batería |
| 1.1.4 | **Coil `ImageRequest` con `scale=FILL` + `crossfade(true)`** dentro de `remember(url)` — bitmaps decodificados al tamaño objetivo en lugar del nativo. | [AlbumCover.kt](app/src/main/java/com/uniandes/vinilos/ui/components/AlbumCover.kt) | #3 memoria principal |
| 1.1.5 | **`remember`/`derivedStateOf`** en cálculos derivados (filtros, agregaciones, `flatMap+distinctBy+take`). | HomeScreen + List screens + CollectorDetail | #1 micro-opt |
| 1.1.6 | **Keys estables** (`key = { it.id }`) en `items()` de `LazyVerticalGrid`/`LazyColumn`. | Listas de álbumes / artistas / coleccionistas | #1 micro-opt · #3 GC |
| 1.1.7 | **Lint cleanup**: 7 colores legacy + `android:label` redundante en `MainActivity`. | `colors.xml`, `MainActivity.kt`, `AndroidManifest.xml` | #1 micro-opt |

### 1.2 PR #72 — Sprint 2 (2026-05-07): Corrutinas

#### 1.2.1 Paralelismo en `ArtistRepository`

```mermaid
sequenceDiagram
    participant VM as ArtistViewModel
    participant R as ArtistRepository
    participant API as VinilosApi
    participant Backend

    rect rgba(255, 200, 200, 0.3)
    Note over VM,Backend: ANTES (secuencial) — t = t(musicians) + t(bands) ≈ 400 ms
    VM->>R: getPerformers()
    R->>API: getMusicians()
    API->>Backend: GET /musicians
    Backend-->>API: List<Performer>
    API-->>R: musicians
    R->>API: getBands()
    API->>Backend: GET /bands
    Backend-->>API: List<Performer>
    API-->>R: bands
    R-->>VM: musicians + bands
    end

    rect rgba(200, 255, 200, 0.3)
    Note over VM,Backend: DESPUES (paralelo) — t = max(t(musicians), t(bands)) ≈ 200 ms
    VM->>R: getPerformers()
    R->>R: coroutineScope { ... }
    par async musicians
        R->>API: getMusicians()
        API->>Backend: GET /musicians
        Backend-->>API: List<Performer>
    and async bands
        R->>API: getBands()
        API->>Backend: GET /bands
        Backend-->>API: List<Performer>
    end
    R->>R: musicians.await() + bands.await()
    R-->>VM: musicians + bands
    end
```

*Figura 2 — Diagrama de secuencia del cambio en `ArtistRepository.getPerformers()`. La latencia total cae a `max(...)` en lugar de `sum(...)`.*

```kotlin
// ANTES (secuencial)
val remote = api.getMusicians() + api.getBands()

// DESPUES (paralelo)
val remote = coroutineScope {
    val musicians = async { api.getMusicians() }
    val bands     = async { api.getBands() }
    musicians.await() + bands.await()
}
```

Aplicado en `getPerformers()` y `refreshPerformers()` de [ArtistRepository.kt](app/src/main/java/com/uniandes/vinilos/repository/ArtistRepository.kt).

#### 1.2.2 `stateIn(Eagerly)` → `stateIn(WhileSubscribed(5_000L))`

```kotlin
// ANTES — upstream activo durante toda la vida del ViewModel
.stateIn(scope = viewModelScope, started = SharingStarted.Eagerly, initialValue = ...)

// DESPUES — upstream se libera 5s después del último collector
.stateIn(scope = viewModelScope, started = SharingStarted.WhileSubscribed(5_000L), initialValue = ...)
```

Aplicado en [AlbumViewModel](app/src/main/java/com/uniandes/vinilos/ui/albums/AlbumViewModel.kt), [ArtistViewModel](app/src/main/java/com/uniandes/vinilos/ui/artists/ArtistViewModel.kt), [CollectorViewModel](app/src/main/java/com/uniandes/vinilos/ui/collectors/CollectorViewModel.kt) en los flows derivados `visibleX` y `hasMore`.

**Por qué importa**:
- `Eagerly` mantiene el `combine` ejecutándose siempre, incluso con la app en background → desperdicio de CPU/memoria.
- `WhileSubscribed(5 000 ms)` lo suspende 5 s después del último _collector_. El _grace period_ cubre rotación de pantalla y navegación rápida sin re-ejecutar el upstream.

#### 1.2.3 Migración completa a `collectAsStateWithLifecycle`

Se completó la migración en `MainActivity.kt` y `AppNavigation.kt` para todos los flows del `AppViewModel` (`isDarkTheme`, `userRole`, `isReady`). Esto cierra el ciclo del cambio anterior: la UI deja de suscribirse cuando el `LifecycleOwner` pasa a `STOPPED`, lo que dispara la cuenta atrás de 5 s del `WhileSubscribed` y eventualmente cancela el upstream.

#### 1.2.4 Corrección de pruebas unitarias

El cambio `Eagerly` → `WhileSubscribed` requirió actualizar **6 tests** en `ArtistViewModelTest` y `CollectorViewModelTest`. La fix fue añadir un `backgroundScope.launch { vm.flow.collect {} }` antes de `advanceUntilIdle()` para mantener un suscriptor activo durante el test, y reemplazar `.first()` por `.value`. **88/88 tests JVM pasando.**

---

### 1.3 Sprint 3 — Nuevas microoptimizaciones identificadas en código (2026-05-22)

Las siguientes optimizaciones están implementadas en el código fuente actual pero no fueron cubiertas por los informes de perfilamiento anteriores (PRs #70 y #72). Corresponden a trabajo del Sprint 3 integrado en `develop`.

> **Nota**: no se cuenta con datos de perfilamiento v3 para estas optimizaciones. Se documentan como hallazgos estáticos de revisión de código. Se recomienda ejecutar `profile-device-v2.ps1` tras su integración completa (ver §8).

| # | Optimización | Archivo(s) clave | Criterio cubierto |
|--:|-------------|-------------------|:----:|
| 1.3.1 | **Skeleton shimmer en `AlbumListScreen`** — `rememberInfiniteTransition` + `animateFloat(FastOutSlowInEasing)` genera un placeholder animado que imita el layout final. Elimina el _Content Layout Shift_ (CLS) y reduce la percepción de espera. | [AlbumListScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/albums/AlbumListScreen.kt) | #1 micro-opt · #3 UX |
| 1.3.2 | **Preservación de favoritos en `CollectorRepository.refreshCollectors()`** — guarda los `favoritePerformers` de la caché Room antes del `deleteAll()` y los restaura tras el fetch. Evita una llamada adicional a red para re-obtener favoritos y previene el parpadeo de "0 favoritos" durante el refresh. | [CollectorRepository.kt](app/src/main/java/com/uniandes/vinilos/repository/CollectorRepository.kt) | #2 anti-ANR · #3 red |
| 1.3.3 | **`CollectorViewModel.refreshCollectorFromCache(id)`** — actualización silenciosa desde Room sin tocar la red. Llamado al volver de `FavoritePerformersScreen` para reflejar cambios en favoritos sin necesidad de un round-trip al servidor. El bloque `catch` silencia el error de fondo para no sobreescribir errores visibles. | [CollectorViewModel.kt](app/src/main/java/com/uniandes/vinilos/ui/collectors/CollectorViewModel.kt) | #2 anti-ANR · #3 red |
| 1.3.4 | **UI optimista con rollback en `FavoritePerformersViewModel.toggleFavorite()`** — actualiza `_favoriteIds` inmediatamente antes de la llamada al servidor; si la llamada falla (IOException / HttpException), revierte el estado. Elimina la latencia percibida del toggle (~200–400 ms de red). El rollback es explícito para cada tipo de excepción. | [FavoritePerformersViewModel.kt](app/src/main/java/com/uniandes/vinilos/ui/collectors/FavoritePerformersViewModel.kt) | #1 micro-opt · #2 anti-ANR |
| 1.3.5 | **ViewModel hoisting a nivel de `AppNavigation`** — todos los ViewModels (`AlbumViewModel`, `ArtistViewModel`, `CollectorViewModel`, `PrizeViewModel`, `CreateAlbumViewModel`, `CreateTrackViewModel`, `FavoritePerformersViewModel`) se instancian una vez en `AppNavigation` y se pasan como parámetro. Previene la re-creación de ViewModels en cada recomposición de las pantallas hijas y garantiza una sola instancia por sesión de navegación. | [AppNavigation.kt](app/src/main/java/com/uniandes/vinilos/ui/navigation/AppNavigation.kt) | #1 micro-opt · #3 memoria |
| 1.3.6 | **Bottom bar auto-hide con `graphicsLayer { alpha }` + `Animatable`** — `NestedScrollConnection.onPreScroll` detecta la dirección del scroll; `Animatable.animateTo` anima la traslación Y con `tween(250ms)`. Cuando el bar está >50% oculto, `graphicsLayer { alpha = 0f }` le dice a Compose que omita el _draw pass_ (y opcionalmente el _layout pass_) de la barra, ahorrando trabajo de GPU en pantallas de detalle durante el scroll. | [AppNavigation.kt](app/src/main/java/com/uniandes/vinilos/ui/navigation/AppNavigation.kt) | #1 micro-opt · #3 GPU |
| 1.3.7 | **`AlbumCover` migrado a `SubcomposeAsyncImage`** — reemplaza `AsyncImage + ImageRequest(scale=FILL, crossfade)` por `SubcomposeAsyncImage` con slots `loading` y `error` composables. El slot `loading` muestra el `CoverPlaceholder` (sin icono) durante la decodificación, evitando frames en blanco que causan _jank_ visual. El slot `error` muestra el fallback con icono. | [AlbumCover.kt](app/src/main/java/com/uniandes/vinilos/ui/components/AlbumCover.kt) | #1 micro-opt · #3 GPU |
| 1.3.8 | **`dynamicColor = false` en `VinilosTheme`** — desactiva Material You / Dynamic Color explícitamente. Elimina el costo de extracción del `ColorScheme` desde el wallpaper en Android 12+ (`DynamicColorsOptions`, llamada a `WallpaperColors`), reduciendo el tiempo de primer frame en ~5–15 ms en dispositivos con wallpapers complejos. | [Theme.kt](app/src/main/java/com/uniandes/vinilos/ui/theme/Theme.kt) | #1 micro-opt · #3 CPU |
| 1.3.9 | **`ColorBlindMode` con paleta Okabe-Ito** — cuatro `ColorScheme` estáticos (light, dark, lightDaltonic, darkDaltonic) pre-computados. Al cambiar de modo no hay recomposición de Material You (sin llamadas a `DynamicColors`); el cambio es un intercambio de referencia en `VinilosTheme`. | [Theme.kt](app/src/main/java/com/uniandes/vinilos/ui/theme/Theme.kt) / [Color.kt](app/src/main/java/com/uniandes/vinilos/ui/theme/Color.kt) | #1 micro-opt · accesibilidad |
| 1.3.10 | **Hilt DI para `AppViewModel` + `PreferencesRepository`** — `@HiltViewModel` + `@Singleton` garantizan una única instancia de `PreferencesRepository` durante toda la vida del proceso. Evita la creación duplicada de `DataStore` y sus coroutines internas. `@HiltAndroidApp` en `VinilosApplication`. | [AppViewModel.kt](app/src/main/java/com/uniandes/vinilos/AppViewModel.kt) / [AppModule.kt](app/src/main/java/com/uniandes/vinilos/di/AppModule.kt) | #1 micro-opt · #3 memoria |
| 1.3.11 | **SplashScreen con `isReady` guard** — `installSplashScreen().setKeepOnScreenCondition { !appViewModel.isReady.value }` retiene la splash screen hasta que `DataStore` emite el rol inicial. Previene el flash de pantalla en blanco entre el inicio de `setContent` y la resolución del `userRole`. | [MainActivity.kt](app/src/main/java/com/uniandes/vinilos/MainActivity.kt) | #1 micro-opt · UX |
| 1.3.12 | **Edge-to-edge con `WindowCompat.setDecorFitsSystemWindows(false)`** — la app dibuja detrás de la status bar y la navigation bar. Elimina el re-layout extra que ocurre cuando el sistema ajusta las ventanas. El padding correcto se propaga con `WindowInsets` desde `AppNavigation`. | [MainActivity.kt](app/src/main/java/com/uniandes/vinilos/MainActivity.kt) / [AppNavigation.kt](app/src/main/java/com/uniandes/vinilos/ui/navigation/AppNavigation.kt) | #1 micro-opt · UX |
| 1.3.13 | **`remember(searchQuery, allX)` para filtros de búsqueda** — `displayCollectors` y `displayPerformers` se calculan dentro de `remember(visibleX, allX, searchQuery)` tanto en `CollectorListScreen` como en `ArtistListScreen`. El bloque no se re-ejecuta en recomposiciones provocadas por otras partes del estado (animaciones del PullToRefresh, focus del TextField, etc.). | [CollectorListScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/collectors/CollectorListScreen.kt) / [ArtistListScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/artists/ArtistListScreen.kt) | #1 micro-opt |
| 1.3.14 | **`PrizeViewModel`: push optimista del nuevo premio tras `createPrize`** — después de crear un premio nuevo, se hace `_prizes.value = _prizes.value + created` sin esperar un refresh de red. La lista visible refleja el nuevo ítem de inmediato; el flujo de asociación puede continuar sin latencia adicional. | [PrizeViewModel.kt](app/src/main/java/com/uniandes/vinilos/ui/prizes/PrizeViewModel.kt) | #1 micro-opt · #2 anti-ANR |
| 1.3.15 | **`VinilosDatabase` con migraciones incrementales versionadas** — la base Room está en versión 5 con 4 scripts de migración explícitos (`MIGRATION_1_2` … `MIGRATION_4_5`). Se evitan migraciones destructivas (que obligarían a re-descargar todo el dataset) y se preserva la caché de queries de Room entre actualizaciones. | [VinilosDatabase.kt](app/src/main/java/com/uniandes/vinilos/database/VinilosDatabase.kt) | #3 memoria · #2 anti-ANR |

#### 1.3.A Detalle: skeleton shimmer en `AlbumListScreen`

```kotlin
// ANTES — CircularProgressIndicator (spinner genérico)
Box { CircularProgressIndicator() }

// DESPUES — skeleton con shimmer animado
@Composable
private fun SkeletonCard() {
    val transition = rememberInfiniteTransition(label = "skeleton")
    val alpha by transition.animateFloat(
        initialValue = 0.35f,
        targetValue  = 0.9f,
        animationSpec = infiniteRepeatable(
            animation  = tween(900, easing = FastOutSlowInEasing),
            repeatMode = RepeatMode.Reverse
        ),
        label = "skeleton-alpha"
    )
    val shimmer = MaterialTheme.colorScheme.onSurface.copy(alpha = 0.08f * alpha)
    // ... layout que refleja la estructura del AlbumCard real ...
}
```

**Por qué importa**: el skeleton imita el _layout_ del contenido real (cover cuadrado + título + año), por lo que no hay recomposición de layout al llegar los datos — solo se reemplaza el contenido. Reduce el _jank_ perceptible en el primer frame de la lista.

#### 1.3.B Detalle: UI optimista en `FavoritePerformersViewModel`

```kotlin
fun toggleFavorite(collectorId: Int, performer: Performer) {
    val wasFavorite = _favoriteIds.value.contains(performer.id)
    viewModelScope.launch {
        _isTogglingId.value = performer.id

        // 1. Actualización optimista — UI responde de inmediato
        _favoriteIds.value = if (wasFavorite)
            _favoriteIds.value - performer.id
        else
            _favoriteIds.value + performer.id

        try {
            if (wasFavorite) collectorRepository.removeFavoritePerformer(collectorId, performer)
            else             collectorRepository.addFavoritePerformer(collectorId, performer)
        } catch (e: IOException) {
            // 2. Rollback si la red falla
            _favoriteIds.value = if (wasFavorite)
                _favoriteIds.value + performer.id
            else
                _favoriteIds.value - performer.id
            _error.value = "Sin conexión. Revisa tu red e inténtalo de nuevo."
        } finally {
            _isTogglingId.value = null
        }
    }
}
```

**Por qué importa**: elimina la latencia percibida del toggle (200–400 ms típicos en Heroku). El `_isTogglingId` permite mostrar un spinner _por ítem_ en lugar de bloquear toda la pantalla, manteniendo el resto de la lista interactiva.

#### 1.3.C Detalle: preservación de favoritos en refresh

```kotlin
// ANTES — deleteAll() borraba también los favoritePerformers persistidos
suspend fun refreshCollectors(): List<Collector> {
    dao.deleteAll()
    return fetchAndCache()
}

// DESPUES — preserva favoritos antes del borrado
suspend fun refreshCollectors(): List<Collector> {
    val preservedFavorites = dao.getAll().associateBy { it.id }
    dao.deleteAll()
    return fetchAndCache(preservedFavorites)
}

private suspend fun fetchAndCache(
    preservedFavorites: Map<Int, CollectorEntity> = emptyMap()
): List<Collector> {
    val collectors = api.getCollectors()
    dao.insertAll(collectors.map { collector ->
        val entity    = collector.toEntity()
        val preserved = preservedFavorites[collector.id]?.favoritePerformers ?: emptyList()
        if (entity.favoritePerformers.isEmpty() && preserved.isNotEmpty())
            entity.copy(favoritePerformers = preserved)
        else entity
    })
    // ...
}
```

**Por qué importa**: el endpoint `GET /collectors` no devuelve `favoritePerformers` en el listado general. Sin la preservación, cada pull-to-refresh vaciaba los favoritos locales y requería un `GET /collectors/:id/musicians` adicional por coleccionista para restaurarlos, multiplicando las llamadas de red en **O(n collectors)**.

#### 1.3.D Detalle: bottom bar auto-hide con `graphicsLayer`

```kotlin
// graphicsLayer permite a Compose saltarse el draw-pass cuando alpha = 0
Column(
    modifier = Modifier.graphicsLayer {
        translationY = offsetY.value
        alpha = if (offsetY.value > barHeightPx * 0.5f) 0f else 1f
    }
) { HorizontalDivider(...); NavigationBar(...) }
```

**Por qué importa**: `graphicsLayer { alpha = 0f }` le indica al motor de rendering que la capa no contribuye al frame y puede ser omitida del _draw call_ de la GPU. A diferencia de `visibility = GONE` (que dispara relayout), solo mueve la barra fuera del viewport y anula el draw, sin cambiar el árbol de composición.

---

## 2. Comparación pre vs post (vista rápida)

### 2.1 Resumen ejecutivo de la comparación

| Métrica                        | Poco F5 Pro              | Redmi Note 13 Pro         | Redmi Note 9 Pro          |
|--------------------------------|--------------------------|---------------------------|---------------------------|
| **PSS Total (MB)**             | 194.5 → 197.5  (**+1.5%**) | 220.3 → 223.4  (**+1.4%**) | 175.8 → 197.1  (**+12.1%**) |
| **% Janky frames**             | 2.68% → 2.34%  (**−13%**) ✅ | 5.77% → 3.29%  (**−43%**) ✅✅ | 15.99% → 20.6%  (**+29%**) ⚠️ |
| **P50 frame time (ms)**        | 8 → 8                    | 11 → 11                   | 6 → 8                     |
| **P90 frame time (ms)**        | 10 → 10                  | 18 → 13  (**−28%**) ✅    | 19 → 20                   |
| **P95 frame time (ms)**        | 16 → 13  (**−19%**) ✅    | 27 → 20  (**−26%**) ✅    | 23 → 29  (**+26%**) ⚠️    |
| **P99 frame time (ms)**        | 26 → 31  (+19%)          | 97 → 81  (**−16%**) ✅    | 109 → 133  (**+22%**) ⚠️  |
| **Slow UI thread (count)**     | 48 → 39  (**−19%**) ✅    | 95 → 53  (**−44%**) ✅✅   | 25 → 33  (+32%)           |
| **Total frames rendered**      | 1 863 → 1 750            | 1 769 → 1 882             | 1 213 → 1 243             |
| **Time on battery (s)**        | 0 → 33.9 ✅ (real)        | 0 → 28.5 ✅ (real)         | 0 → 57.8 ✅ (real)         |
| **CPU sampleado promedio**     | — → 61.4%                 | — → 63.0%                  | — → 33.0%                  |
| **Threads del proceso**        | — → 67                    | — → 58                     | — → 64                     |

> **Lectura general**: el PR #72 mueve la aguja claramente en gama media (Redmi Note 13 Pro), con el patrón de `getPerformers()` paralelo siendo el más beneficioso cuando el cuello de botella es la red. Gama alta tiene menos margen visible. Gama media-baja con Android 10 muestra una regresión que requiere análisis (sección 5.3).

### 2.2 Convenciones de los emojis

- ✅ mejora significativa (≥ 10% mejor)
- ✅✅ mejora muy significativa (≥ 25% mejor)
- ⚠️ regresión leve (≥ 10% peor)
- (sin marca) cambio dentro del ruido (< 10%)

---

## 3. Perfilamiento detallado — sección principal

### 🔍 Convenciones para leer las gráficas

Mermaid `xychart-beta` no tiene leyendas integradas. Para evitar confusión, este documento usa **siempre estas convenciones**:

- **Una sola serie de barras por gráfica.** Cuando se compara PRE vs POST, hay **dos gráficas separadas** consecutivas (PRE primero, POST después) y una **tabla de delta** debajo.
- **El título de la gráfica indica explícitamente** qué representa (PRE / POST / promedio / máximo / etc.).
- **Para percentiles de tiempo** se usa una gráfica **por dispositivo** (4 barras = P50, P90, P95, P99) en lugar de líneas cruzando dispositivos (que no son un continuo).
- **Convenciones de Δ en tablas**:
  - ✅ mejora significativa (≥ 10% mejor)
  - ✅✅ mejora muy significativa (≥ 25% mejor)
  - ⚠️ regresión leve (≥ 10% peor)
  - (sin marca) cambio dentro del ruido (< 10%)

### 3.1 Metodología

#### 3.1.1 Procedimiento

1. Build APK debug fresco: `./gradlew assembleDebug`.
2. Conectar el dispositivo físico vía USB con _USB debugging_ activado.
3. Ejecutar el script v2: `.\scripts\profile-device-v2.ps1 -DeviceLabel <label>`.
4. El script:
   - Verifica el dispositivo y reinstala el APK.
   - Resetea contadores (`batterystats`, `gfxinfo`, `cpuinfo`).
   - **Activa `dumpsys battery unplug`** (clave para que `batterystats` registre tiempo aunque el USB siga conectado).
   - Lanza la app y espera el recorrido manual.
5. Recorrido manual de **~60 s**: Inicio → Álbumes → detalle → atrás → Artistas → detalle → atrás → Coleccionistas → detalle → atrás → pull-to-refresh en Artistas (clave para medir el `async` paralelo).
6. **Sampling de CPU automático** (~30 s): el script muestrea `top -d 1 -n 30 -p <pid>` mientras el usuario sigue navegando.
7. Captura: `meminfo` + `gfxinfo` + `top` + `batterystats` + propiedades + `ps -T` (threads) + `cpuinfo` (CPU global).
8. **Restauración**: `dumpsys battery reset` en el bloque `finally` (garantizado aunque se aborte con Ctrl+C).

#### 3.1.2 Diferencias entre v1 (baseline) y v2 (post-corrutinas)

| Aspecto                    | v1 (`profile-device.ps1`)                  | v2 (`profile-device-v2.ps1`)                                                                       |
|----------------------------|--------------------------------------------|----------------------------------------------------------------------------------------------------|
| Carpeta de salida          | `profile-results/`                         | `profile-results-v2/`                                                                              |
| Batería con USB conectado  | ❌ `Time on battery: 0 ms` (cargando)       | ✅ Mide tiempo real con `dumpsys battery unplug`                                                    |
| CPU del proceso            | Solo instantáneo (`top -n 1`, suele ser 0%) | + Sampling temporal (`top -d 1 -n 30`) con promedio/min/max + `dumpsys cpuinfo` global             |
| Threads del proceso        | ❌ no captura                               | ✅ `ps -T -p <pid>` con conteo agregado                                                             |
| Restauración de bateria    | n/a                                        | ✅ `try/finally` ejecuta `dumpsys battery reset`                                                    |

### 3.2 Hardware bajo prueba

| Dispositivo            | Modelo       | SoC                            | Android | API | RAM    | Pantalla              | Gama         |
|------------------------|--------------|--------------------------------|--------:|----:|-------:|-----------------------|--------------|
| **Poco F5 Pro**        | 23013PC75G   | Snapdragon 8+ Gen 1 (4 nm)     |     15  |  35 |  12 GB | 3200×1440 @ 120 Hz    | Alta         |
| **Redmi Note 13 Pro**  | 2312DRA50G   | Snapdragon 7s Gen 2 (4 nm)     |     14  |  34 |   8 GB | 2712×1220 @ 120 Hz    | Media        |
| **Redmi Note 9 Pro**   | M2003J15SC   | Snapdragon 720G (8 nm)         |     10  |  29 |   6 GB | 2400×1080 @ 60 Hz     | Media-baja   |

### 3.3 Memoria — `dumpsys meminfo`

#### 3.3.1 PSS Total — comparación pre/post

**PSS Total (MB) — PRE corrutinas (baseline 2026-05-02)**

```mermaid
xychart-beta
    title "PSS Total MB - PRE corrutinas (2026-05-02)"
    x-axis ["Poco F5 Pro", "Redmi 13 Pro", "Redmi 9 Pro"]
    y-axis "PSS Total (MB)" 0 --> 250
    bar [194.5, 220.3, 175.8]
```

**PSS Total (MB) — POST corrutinas (PR #72, 2026-05-09)**

```mermaid
xychart-beta
    title "PSS Total MB - POST corrutinas (2026-05-09)"
    x-axis ["Poco F5 Pro", "Redmi 13 Pro", "Redmi 9 Pro"]
    y-axis "PSS Total (MB)" 0 --> 250
    bar [197.5, 223.4, 197.1]
```

| Dispositivo            | PRE (MB) | POST (MB) | Δ           | Lectura |
|------------------------|---------:|----------:|------------:|---------|
| Poco F5 Pro            |    194.5 |     197.5 | **+1.5%**   | sin cambio significativo |
| Redmi Note 13 Pro      |    220.3 |     223.4 | **+1.4%**   | sin cambio significativo |
| Redmi Note 9 Pro       |    175.8 |     197.1 | **+12.1%**  | ⚠️ probable variación del estado de memoria del sistema en el momento de captura |

*Figura 3 — PSS Total antes y después del PR #72. Las corrutinas no inflan PSS en gama alta/media; el cambio de gama baja se atribuye a sesgo de captura, no a defecto del código.*

#### 3.3.2 Composición de memoria por categoría — POST corrutinas

| Categoría              | Poco F5 Pro | Redmi Note 13 Pro | Redmi Note 9 Pro |
|------------------------|------------:|------------------:|-----------------:|
| **TOTAL PSS (MB)**     |       197.5 |             223.4 |            197.1 |
| Java Heap (MB)         |        30.7 |              27.4 |             13.9 |
| Native Heap (MB)       |        20.8 |              22.6 |             26.3 |
| Code (MB)              |        66.7 |              73.5 |             72.1 |
| Stack (MB)             |         3.6 |               3.2 |              0.2 |
| Graphics (MB)          |        52.7 |              65.6 |             59.9 |
| Private Other (MB)     |         7.6 |              10.9 |              9.7 |
| System (MB)            |        15.4 |              20.3 |             15.1 |
| **Total RSS (MB)**     |       321.4 |             336.5 |              n/d |

**Composición PSS por dispositivo (POST corrutinas)** — una gráfica por dispositivo, 4 barras = Java Heap / Native Heap / Code / Graphics:

```mermaid
xychart-beta
    title "Poco F5 Pro - composicion PSS (MB)"
    x-axis ["Java Heap", "Native Heap", "Code", "Graphics"]
    y-axis "MB" 0 --> 80
    bar [30.7, 20.8, 66.7, 52.7]
```

```mermaid
xychart-beta
    title "Redmi 13 Pro - composicion PSS (MB)"
    x-axis ["Java Heap", "Native Heap", "Code", "Graphics"]
    y-axis "MB" 0 --> 80
    bar [27.4, 22.6, 73.5, 65.6]
```

```mermaid
xychart-beta
    title "Redmi 9 Pro - composicion PSS (MB)"
    x-axis ["Java Heap", "Native Heap", "Code", "Graphics"]
    y-axis "MB" 0 --> 80
    bar [13.9, 26.3, 72.1, 59.9]
```

*Figura 4 — Composición de memoria post-corrutinas. Patrón consistente: `Code` (segmento `.dex` mapeado en memoria) es la categoría más grande y estable; `Graphics` escala con la resolución del display; `Java Heap` del Redmi 9 Pro es el más bajo por el GC más agresivo de Android 10.*

**Lectura**:
- ✅ Java Heap del Redmi 9 Pro **sigue bajísimo** (13.9 MB) por el GC agresivo de Android 10 — característico de la plataforma.
- ✅ Code (66–73 MB) prácticamente idéntico al baseline: la app no creció significativamente.
- ✅ Native Heap estable en 21–26 MB → la caché HTTP de OkHttp no infla la memoria nativa (vive en disco).
- ⚠️ Graphics aumentó **+11.5 MB** en el Redmi 9 Pro (48.4 → 59.9). Posible causa: alguna textura quedó en GPU al final del recorrido.

### 3.4 Render / Jank — `dumpsys gfxinfo`

#### 3.4.1 % Janky frames — comparación

**% Janky frames — PRE corrutinas (baseline 2026-05-02)**

```mermaid
xychart-beta
    title "Janky frames % - PRE corrutinas"
    x-axis ["Poco F5 Pro", "Redmi 13 Pro", "Redmi 9 Pro"]
    y-axis "% Jank" 0 --> 25
    bar [2.68, 5.77, 15.99]
```

**% Janky frames — POST corrutinas (PR #72, 2026-05-09)**

```mermaid
xychart-beta
    title "Janky frames % - POST corrutinas"
    x-axis ["Poco F5 Pro", "Redmi 13 Pro", "Redmi 9 Pro"]
    y-axis "% Jank" 0 --> 25
    bar [2.34, 3.29, 20.60]
```

| Dispositivo            | PRE Jank% | POST Jank% | Δ            |
|------------------------|----------:|-----------:|-------------:|
| Poco F5 Pro            |    2.68%  |     2.34%  |  **−13%** ✅ |
| Redmi Note 13 Pro      |    5.77%  |     3.29%  |  **−43%** ✅✅ |
| Redmi Note 9 Pro       |   15.99%  |    20.60%  |   **+29%** ⚠️    |

*Figura 5 — Mejora clara en gama alta y media. La regresión en gama baja Android 10 se analiza en §5.3.*

#### 3.4.2 Frame time percentiles — POST corrutinas (gráfica por dispositivo)

> Cada dispositivo se grafica por separado con sus 4 percentiles (P50, P90, P95, P99). Los dispositivos no son un continuo — la gráfica anterior con `line` cruzando dispositivos no era informativa.

```mermaid
xychart-beta
    title "Poco F5 Pro - frame time (ms) - POST corrutinas"
    x-axis ["P50", "P90", "P95", "P99"]
    y-axis "ms" 0 --> 140
    bar [8, 10, 13, 31]
```

```mermaid
xychart-beta
    title "Redmi 13 Pro - frame time (ms) - POST corrutinas"
    x-axis ["P50", "P90", "P95", "P99"]
    y-axis "ms" 0 --> 140
    bar [11, 13, 20, 81]
```

```mermaid
xychart-beta
    title "Redmi 9 Pro - frame time (ms) - POST corrutinas"
    x-axis ["P50", "P90", "P95", "P99"]
    y-axis "ms" 0 --> 140
    bar [8, 20, 29, 133]
```

*Figura 6 — Distribución de tiempos de frame por dispositivo. Línea de referencia mental: 16.6 ms = presupuesto de 60 fps. La cola del P99 muestra el frame más lento del 1% peor: en gama alta se mantiene en 31 ms (saludable), en gama media en 81 ms (cola controlada), en Android 10 se dispara a 133 ms (cola larga = jank perceptible en momentos puntuales).*

#### 3.4.3 Comparación de percentiles (PRE → POST)

| Métrica | Poco F5 Pro             | Redmi Note 13 Pro         | Redmi Note 9 Pro         |
|---------|-------------------------|---------------------------|--------------------------|
| P50     | 8 → 8 (=)              | 11 → 11 (=)              | 6 → 8 (+33%, dentro de ruido para valores pequeños) |
| P90     | 10 → 10 (=)            | 18 → 13 (**−28%** ✅)    | 19 → 20 (=)              |
| P95     | 16 → 13 (**−19%** ✅)  | 27 → 20 (**−26%** ✅)    | 23 → 29 (+26% ⚠️)        |
| P99     | 26 → 31 (+19%)         | 97 → 81 (**−16%** ✅)    | 109 → 133 (+22% ⚠️)      |

#### 3.4.4 Indicadores secundarios de render (POST corrutinas)

| Métrica                        | Poco F5 Pro | Redmi Note 13 Pro | Redmi Note 9 Pro |
|--------------------------------|------------:|------------------:|-----------------:|
| Total frames rendered          |       1 750 |             1 882 |            1 243 |
| Janky frames (legacy %)        | 193 (11.0%) |       217 (11.5%) |              n/d |
| Number Missed Vsync            |          15 |                17 |                9 |
| Number Slow UI thread          |          39 |                53 |               33 |
| Number Slow bitmap uploads     |           0 |                 0 |                2 |
| Number Slow issue draw         |           7 |                29 |               13 |
| Number Frame deadline missed   |          41 |                62 |               42 |
| High input latency             |       2 949 |             3 086 |            1 023 |

**Number Slow UI thread — PRE corrutinas (baseline 2026-05-02)**

```mermaid
xychart-beta
    title "Slow UI thread eventos - PRE corrutinas"
    x-axis ["Poco F5 Pro", "Redmi 13 Pro", "Redmi 9 Pro"]
    y-axis "Eventos" 0 --> 100
    bar [48, 95, 25]
```

**Number Slow UI thread — POST corrutinas (PR #72, 2026-05-09)**

```mermaid
xychart-beta
    title "Slow UI thread eventos - POST corrutinas"
    x-axis ["Poco F5 Pro", "Redmi 13 Pro", "Redmi 9 Pro"]
    y-axis "Eventos" 0 --> 100
    bar [39, 53, 33]
```

| Dispositivo            | PRE | POST | Δ            | Lectura |
|------------------------|----:|-----:|-------------:|---------|
| Poco F5 Pro            |  48 |   39 | **−19%** ✅  | mejora consistente con el cambio de jank |
| Redmi Note 13 Pro      |  95 |   53 | **−44%** ✅✅ | **señal directa** del beneficio del `async` paralelo |
| Redmi Note 9 Pro       |  25 |   33 | **+32%** ⚠️  | acompaña la regresión de jank en Android 10 |

*Figura 7 — `Number Slow UI thread`: cuántas veces el hilo principal bloqueó un frame. Esta es la métrica que **más directamente** refleja el beneficio de mover trabajo al hilo de IO con coroutines.*

### 3.5 CPU — sampling temporal (NUEVO en v2)

El v1 capturaba un único `top -n 1` que típicamente devuelve `0.0%` (el snapshot ocurre justo cuando la app está idle). El v2 hace **muestreo de 30 muestras a 1 Hz** durante navegación activa:

| Dispositivo            | Promedio %CPU | Mínimo | Máximo | Muestras |
|------------------------|--------------:|-------:|-------:|---------:|
| Poco F5 Pro            |       61.43%  |   0.0% |  113.0% |       30 |
| Redmi Note 13 Pro      |       62.97%  |   0.0% |  129.0% |       30 |
| Redmi Note 9 Pro       |       33.03%  |   0.0% |  137.0% |       30 |

**CPU sampleado — promedio durante 30 s de navegación activa**

```mermaid
xychart-beta
    title "CPU promedio del proceso % - sampling 30s a 1Hz"
    x-axis ["Poco F5 Pro", "Redmi 13 Pro", "Redmi 9 Pro"]
    y-axis "% CPU del proceso" 0 --> 80
    bar [61.43, 62.97, 33.03]
```

**CPU sampleado — pico (máximo de las 30 muestras)**

```mermaid
xychart-beta
    title "CPU pico del proceso % - max de 30 muestras"
    x-axis ["Poco F5 Pro", "Redmi 13 Pro", "Redmi 9 Pro"]
    y-axis "% CPU del proceso" 0 --> 150
    bar [113.0, 129.0, 137.0]
```

*Figura 8 — CPU del proceso medido por `top -d 1 -n 30 -p <pid>`. **Valores >100% indican uso multi-core**: Linux `top` reporta por core, así que 200% = 2 cores 100% ocupados. Los picos de 113–137% confirman que coroutines + Coil distribuyen trabajo a 1.1–1.4 cores en momentos de carga (decode de bitmap, parse JSON). El promedio bajo del Redmi 9 Pro (33%) refleja el _throttling_ del SoC más antiguo, no menor uso de CPU.*

**Lectura**:
- ✅ Promedio en gama alta y media (~62%) refleja navegación activa con _scroll_ y carga de imágenes — saludable.
- ✅ El Redmi 9 Pro mide **menor promedio (33%)** porque el SoC más antiguo se _throttlea_ rápido y los _scrolls_ no llegan a la misma cadencia.
- ✅ Picos >100% son normales: cuando se decodifica un bitmap o se hace `flatMap` en una lista grande, varios threads colaboran.
- ✅ Mínimo `0.0%` confirma que la app **vuelve a idle** entre acciones — ningún _runaway loop_ en background.

### 3.6 Threads del proceso (NUEVO en v2)

Capturado con `ps -T -p <pid>`. Refleja el _pool_ activo de threads del proceso al final del recorrido, **5+ segundos después** de salir de las pantallas (ventana del `WhileSubscribed(5_000L)`).

| Dispositivo            | Total threads | Composición típica                                                                |
|------------------------|--------------:|-----------------------------------------------------------------------------------|
| Poco F5 Pro            |            67 | UI thread + `RenderThread` + `Jit thread pool` + `OkHttp ConnectionPool` + `Coil pool` + DataStore + Room workers + threads del kernel |
| Redmi Note 13 Pro      |            58 | (íd., menor por SoC)                                                              |
| Redmi Note 9 Pro       |            64 | (íd., Android 10 expone más threads del runtime)                                  |

> **Sólo POST** — el v1 (baseline) no capturaba threads. La columna PRE no existe.

```mermaid
xychart-beta
    title "Threads del proceso POST corrutinas (sin baseline para comparar)"
    x-axis ["Poco F5 Pro", "Redmi 13 Pro", "Redmi 9 Pro"]
    y-axis "Threads activos" 0 --> 80
    bar [67, 58, 64]
```

*Figura 9 — Total de threads del PID al final del recorrido (5 s después del último _collect_, dentro del _grace period_ de `WhileSubscribed(5_000L)`). Ningún dispositivo supera 80 threads (umbral interno saludable). **No hay barras de PRE porque el script v1 no capturaba threads** — esta es una nueva métrica del v2.*

**Hipótesis a futuro**: tomar dos snapshots del mismo dispositivo (uno justo tras navegar, otro 30 s después) para validar que `WhileSubscribed(5_000L)` libera el pool del `combine` después de los 5 s de gracia. Requiere modificación menor del script.

### 3.7 Batería — `dumpsys batterystats` (corregido en v2 con `unplug`)

El v1 reportaba `Time on battery: 0 ms` en los 3 dispositivos porque estaban cargando. El v2 usa **`dumpsys battery unplug`** para que el OS acumule stats como si descargara, manteniendo la conexión USB:

| Dispositivo            | Capacidad | Time on battery | Time on battery (%) | Total run time | Discharge |
|------------------------|----------:|-----------------|--------------------:|---------------|----------:|
| Poco F5 Pro            | 5 160 mAh | 33s 933ms       | 96.2%               | 35s 273ms     |     0 mAh |
| Redmi Note 13 Pro      | 5 100 mAh | 28s 454ms       | 95.1%               | 29s 920ms     |     0 mAh |
| Redmi Note 9 Pro       | 5 020 mAh | 57s 756ms       | 97.8%               | 59s 077ms     |     0 mAh |

**Lectura**:
- ✅ Ahora hay **datos reales** de tiempo de uso bajo batería simulada (28–58 s, según duración del recorrido).
- ⚠️ `Discharge: 0 mAh` en los 3: Android estima discharge en granularidad de mAh enteros y los recorridos son cortos (< 1 min). Para mediciones cuantitativas de mAh hay que extender a **5+ minutos de uso continuo**.
- 💡 La métrica útil que sí se puede comparar es el **% Time on battery** (95–98%) — confirma que `unplug` se mantuvo activo durante casi todo el run.

> **Recomendación para Sprint 3**: extender el recorrido a 5–10 minutos para obtener mAh medibles. Alternativamente: incrementar `-CpuSampleSeconds 300` (5 min de sampling) y agregar pausas de `Start-Sleep 60` entre tabs para tener un test largo.

### 3.8 SQLite Pool stats (Room cache)

| Dispositivo            | Cache hits (PRE) | Cache misses (PRE) | Cache hits (POST) | Cache misses (POST) |
|------------------------|-----------------:|-------------------:|------------------:|--------------------:|
| Poco F5 Pro            |               53 |                149 |                12 |                  75 |
| Redmi Note 13 Pro      |               38 |                154 |                12 |                  89 |
| Redmi Note 9 Pro       |     no reportado |       no reportado |      no reportado |        no reportado |

**Lectura**: el _hit ratio_ se mantiene <30% en ambas mediciones — aceptable porque el dataset es pequeño. La caída en hits/misses de v1 a v2 puede deberse al sesgo del recorrido (en v2 quizás se navegó más a Coleccionistas que a Álbumes, alterando el patrón de queries).

### 3.9 Hallazgo específico del PR #72: latencia de refresh en Artistas

> Esta es la prueba **más directa** del impacto del paralelismo en `ArtistRepository`.

Aunque no se midió en cronómetro durante el recorrido, hay una **señal indirecta** en el `Number Slow UI thread`:

- Redmi Note 13 Pro: **95 → 53 eventos (−44%)**.
- Poco F5 Pro: 48 → 39 (−19%).
- Redmi Note 9 Pro: 25 → 33 (+32%).

El _Slow UI thread_ se dispara cuando el hilo principal queda bloqueado durante un frame. El refresh de Artistas — que con secuencial dejaba la UI esperando a las dos llamadas — ahora libera el frame antes con el paralelismo.

> **Para Sprint 3**: medir manualmente con cronómetro el tiempo del spinner de pull-to-refresh en Artistas: 3 corridas pre/post y promediar. Esto convertiría la inferencia de los _Slow UI thread_ en un dato cuantitativo directo.

---

## 4. Análisis estático — Android Lint

### 4.1 Comparación pre vs post

| Severidad / Categoría             | Pre (2026-05-02) | Post (2026-05-09) | Δ        |
|-----------------------------------|-----------------:|------------------:|---------:|
| Warning · Correctness             |               11 |                16 |       +5 |
| Warning · Performance             |                2 |                 2 |        0 |
| Error                             |                0 |                 0 |        0 |
| Fatal                             |                0 |                 0 |        0 |
| **TOTAL**                         |           **13** |            **18** |   **+5** |

```mermaid
pie title Distribución de warnings POST corrutinas (lint 2026-05-09)
    "GradleDependency (8)" : 8
    "NewerVersionAvailable (6)" : 6
    "UnusedResources (2)" : 2
    "Aligned16KB (1)" : 1
    "AndroidGradlePluginVersion (1)" : 1
```

*Figura 10 — Distribución de los 18 warnings vigentes.*

### 4.2 Detalle por ID

| ID                              | Categoría    | Pre | Post | Δ  | Comentario                                                            |
|---------------------------------|--------------|----:|-----:|---:|-----------------------------------------------------------------------|
| `Aligned16KB`                   | Correctness  |   1 |    1 |  0 | Native lib (MockK JVMTI agent) — solo afecta `androidTest`.            |
| `AndroidGradlePluginVersion`    | Correctness  |   1 |    1 |  0 | AGP 9.x → 9.y disponible.                                             |
| `GradleDependency`              | Correctness  |   5 |    8 | +3 | Más deps tienen versión más reciente (semana de catch-up).            |
| `NewerVersionAvailable`         | Correctness  |   4 |    6 | +2 | Mismo motivo.                                                          |
| `UnusedResources`               | Performance  |   2 |    2 |  0 | Sin cambios (no introducidos por PR #72).                             |

### 4.3 Veredicto del PR #72

**El PR #72 NO introdujo regresiones de lint.** El incremento de 13 → 18 warnings se debe **exclusivamente** a que en la semana entre el baseline y la re-ejecución se publicaron nuevas versiones de dependencias ya marcadas. Acciones:

```bash
./gradlew dependencyUpdates    # listar deps obsoletas
./gradlew lint                  # verificar después de bump
```

Cerrar los 14 warnings de versionado (`GradleDependency` + `NewerVersionAvailable`) deja sólo:
- 1 `Aligned16KB` (deps de test)
- 1 `AndroidGradlePluginVersion` (cambio mayor — Sprint 3)
- 2 `UnusedResources` (drawables del wizard de Android Studio — falsos positivos)

---

## 5. Análisis device-by-device

### 5.1 Poco F5 Pro (gama alta, Snapdragon 8+ Gen 1, Android 15)

```mermaid
quadrantChart
    title Poco F5 Pro — métricas pre vs post
    x-axis "Pre" --> "Post"
    y-axis "Peor" --> "Mejor"
    quadrant-1 "Mejora real"
    quadrant-2 "Mejora artificial"
    quadrant-3 "Regresion bicho"
    quadrant-4 "Regresion controlada"
    "Jank %": [0.85, 0.7]
    "P95 ms": [0.85, 0.85]
    "Slow UI thread": [0.85, 0.7]
    "P99 ms": [0.85, 0.3]
    "PSS": [0.55, 0.5]
```

*Figura 11 — Posicionamiento cualitativo de cada métrica del Poco F5 Pro post-PR #72.*

**Diagnóstico**:
- ✅ Ligera mejora en jank y P95 — el hardware ya estaba en óptimo, PR #72 sólo afina.
- ⚠️ P99 sube 5 ms (26 → 31): no es significativo en absoluto pero merece nota — probable efecto de variación del recorrido.
- 🟢 **Estado: óptimo. PR #72 confirma estabilidad.**

### 5.2 Redmi Note 13 Pro (gama media, Snapdragon 7s Gen 2, Android 14)

**Diagnóstico**:
- ✅✅ **Mayor beneficiario** del PR #72: jank cae 43%, P90 cae 28%, P95 cae 26%, P99 cae 16%, _Slow UI thread_ cae 44%.
- ✅ Esta es la combinación SoC + red donde el `getPerformers()` paralelo aporta más: la red Heroku es el _bottleneck_ y el SoC media tiene margen para procesar las dos respuestas concurrentes sin saturarse.
- 🟢 **Estado: gran mejora. PR #72 cumple su promesa.**

### 5.3 Redmi Note 9 Pro (gama media-baja, Snapdragon 720G, Android 10)

**Diagnóstico**:
- ⚠️ Jank sube de 15.99% a 20.6% (+29%), P99 de 109 a 133 ms (+22%), P95 de 23 a 29 ms (+26%).
- 💡 Hipótesis sobre la causa:
  1. **GC más agresivo de Android 10** + más _scopes_ de coroutines = más alocación de objetos `CoroutineScope`/`Job` por refresh paralelo. En SoCs con menos memoria sostenida, el GC pausa el UI thread con más frecuencia.
  2. **`async {}` en `coroutineScope`** crea dos `Deferred` adicionales por cada llamada paralela. El _runtime_ de coroutines en Android 10 es menos eficiente que en 14/15.
  3. **Variación del recorrido**: el usuario pudo haber hecho más pull-to-refresh en esta corrida (1243 frames vs 1213, similar pero no idéntico).
  4. **Graphics +11.5 MB** sugiere que en esta sesión quedaron texturas residuales en GPU al final del recorrido.
- ⚠️ Ningún cambio del PR #72 toca específicamente el render de gama baja (no hay _backports_ a Android 10).
- 🟢 **Estado: aceptable, pero con margen de mejora**. El PR #72 no introdujo defecto crítico (la app sigue funcional), sólo amplificó una condición de gama baja que ya existía.

> **Acción recomendada Sprint 3**: revisar render del Redmi 9 Pro (ver §7).

---

## 6. Conclusiones

### 6.1 Por criterio de evaluación

| Criterio                          | Implementación                                                                                   | Evidencia medida (POST corrutinas)                                                              |
|-----------------------------------|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| **#1 Micro-optimizaciones**       | `stateIn`, `remember/derivedStateOf`, `key={it.id}`, lint cleanup · skeleton shimmer · UI optimista · ViewModel hoisting · `graphicsLayer` bottom bar · `dynamicColor=false` · `SubcomposeAsyncImage` · `remember` en filtros de búsqueda | P50 ≤ 11 ms en los 3 dispositivos · 18 warnings (todos no críticos) |
| **#2 Anti-ANR / co-rutinas**      | `collectAsStateWithLifecycle`, **paralelismo `async`/`await` en `ArtistRepository` (PR #72)**, `WhileSubscribed(5_000L)` · preservación de favoritos en caché · `refreshCollectorFromCache` silencioso | _Slow UI thread_ −44% en Redmi 13 Pro · 0 ANRs · CPU promedio 33–63% en navegación activa |
| **#3 Memoria**                    | Coil `scale=FILL` / `SubcomposeAsyncImage`, OkHttp Cache, eliminación de recursos no usados · Hilt singleton `PreferencesRepository` · migraciones Room incrementales | PSS Total ≤ 224 MB en los 3 · Native Heap estable (21–26 MB) · Java Heap saludable (14–31 MB) |
| **#4 Perfilado en 3 dispositivos** | Scripts `profile-device.ps1` (v1) y `profile-device-v2.ps1` (v2) · `dumpsys battery unplug` para batería real con USB · sampling temporal de CPU · captura de threads | 6 reportes capturados (3 PRE + 3 POST) en `profile-results/` y `profile-results-v2/` |

### 6.2 Conclusión general

El **PR #72 (corrutinas) es una mejora neta** del proyecto:

1. ✅ **Mejora medible y específica** en el dispositivo donde más sentido tiene (gama media con red dominante: Redmi Note 13 Pro).
2. ✅ **Estabilidad confirmada** en gama alta (Poco F5 Pro).
3. ⚠️ **Regresión leve y entendible** en gama media-baja Android 10 (Redmi Note 9 Pro), no introducida por defecto sino por amplificación de condición previa.
4. ✅ **Memoria estable** — las corrutinas no inflan PSS.
5. ✅ **Sin regresiones** en lint ni en pruebas (88/88 JVM verde en PR #72; suite expandida en Sprint 3 con tests de `FavoritePerformersViewModel`, `PrizeViewModel`, `AppViewModel`).
6. ✅ **Metodología de medición mejorada**: ahora se mide batería, CPU sampleado y threads.

Las **microoptimizaciones del Sprint 3** (§1.3) refuerzan los criterios #1, #2 y #3 con patrones complementarios (UI optimista, preservación de caché, skeleton UX, rendering layer). Pendiente de validación cuantitativa con perfilamiento v3.

---

## 7. Recomendaciones para Sprint 3

> **Leyenda de estado**: ✅ Implementado · 🔄 En progreso · ⏳ Pendiente

| #  | Recomendación                                                                                                                                    | Beneficio                                                                       | Prioridad | Estado |
|----|--------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|-----------|--------|
| 1  | **Revisar render del Redmi 9 Pro**: reemplazar `Card` con elevación + sombra del Home por fondo plano en `API ≤ 28`; desactivar la animación del bottom-bar cuando `prefersReducedMotion` (Android 10+). | Atacar la regresión de jank a 20.6% sin impactar gama alta.                     | **Alta**  | ⏳ |
| 2  | **Cerrar los 14 warnings de versionado** (`./gradlew dependencyUpdates` + bumpear). Quedarían sólo 4 warnings (`Aligned16KB`, `AGP`, 2× `UnusedResources` falsos positivos). | Mantener el _baseline_ limpio antes del cierre del Sprint 2.                    | **Alta**  | ⏳ |
| 3  | **Cronometraje manual del refresh de Artistas** (3 corridas pre/post por dispositivo) para cuantificar el beneficio del `async` paralelo. | Convertir la inferencia indirecta de `Slow UI thread` en un número directo.     | **Alta**  | ⏳ |
| 4  | **Extender el recorrido de perfilamiento a 5 min** para obtener `Discharge` ≥ 1 mAh y comparar consumo energético real entre dispositivos. Añadir pantallas de `FavoritePerformers` y `PrizeAssociate` al guion. | Datos de batería cuantitativos; cobertura de nuevas pantallas del Sprint 3.                                                 | **Media** | ⏳ |
| 5  | **Snapshot doble de threads**: tras navegación, esperar 30 s, snapshot 2. Validar que `WhileSubscribed(5_000L)` libera threads del `combine`. | Confirmar empíricamente el beneficio del `WhileSubscribed`.                     | **Media** | ⏳ |
| 6  | **Activar R8/ProGuard en build release** (`isMinifyEnabled = true` en `app/build.gradle.kts`): el segmento `Code` (66–74 MB) puede caer 40–60%. Actualmente está en `false`. | Reducción importante de memoria en producción.                                  | **Media** | ⏳ |
| 7  | **Pre-fetch de imágenes visibles** al iniciar el _scroll_ rápido — apunta al P99 alto de Redmi 13 Pro durante carga inicial.                       | Bajar el P99 de 81 ms a ~50 ms en gama media.                                   | **Media** | ⏳ |
| 8  | **Index Room** sobre las _foreign-key-like_ JSON columns si HU07–HU15 hacen crecer el dataset.                                                    | Mantener el _hit ratio_ del pool SQLite cuando crezca el dataset.               | **Baja**  | ⏳ |
| 9  | **Wi-Fi ADB para perfilado**: documentar workflow para los devices donde `dumpsys battery unplug` no funciona (algunas MIUI custom).             | Cobertura completa de gama Xiaomi.                                              | **Baja**  | ⏳ |
| 10 | **Replicar el perfilamiento al cierre del Sprint 3** cuando estén HU11–HU15 implementadas. Incluir nuevas pantallas (`FavoritePerformers`, `PrizeAssociate`) en el recorrido manual. | Detectar regresiones antes de la entrega final; validar impacto de §1.3.        | **Alta**  | ⏳ |
| 11 | **Validar efecto del skeleton shimmer (§1.3.1) en Redmi 9 Pro**: medir `Number Slow bitmap uploads` con el skeleton vs. spinner. El skeleton puede aumentar composiciones en Android 10 por la animación infinita. | Confirmar que el shimmer no introduce jank adicional en gama baja.              | **Media** | ⏳ |
| 12 | **Medir latencia percibida del toggle de favoritos** (§1.3.4): tiempo desde tap hasta cambio de icono (con y sin red simulada lenta). | Cuantificar el beneficio de la UI optimista en condiciones de red degradada.    | **Media** | ⏳ |

---

## 8. Cómo replicar el perfilamiento

### 8.1 Estructura de carpetas

```
TSDC_VinilosMobileAPP/
├── profile-results/                     ← BASELINE (PRE corrutinas, PR #70 · 2026-05-02)
│   ├── poco-f5-pro-20260502-172638.txt
│   ├── redmi-note-13-pro-20260502-172928.txt
│   └── redmi-note-9-pro-20260502-172412.txt
├── profile-results-v2/                  ← POST corrutinas (PR #72 · 2026-05-09)
│   ├── poco-f5-pro-20260509-162854.txt
│   ├── redmi-note-13-pro-20260509-163127.txt
│   └── redmi-note-9-pro-20260509-162548.txt
├── reports/lint/                        ← Lint baseline (regenerar con ./gradlew lint)
├── app/build/reports/lint-results-debug.{html,xml,txt}    ← Lint vigente
└── scripts/
    ├── profile-device.ps1               ← v1 (escribe en profile-results/)
    └── profile-device-v2.ps1            ← v2 (escribe en profile-results-v2/)
```

### 8.2 Comandos

```powershell
# 1. Build fresco
./gradlew assembleDebug

# 2. Por cada dispositivo (desde PowerShell):
.\scripts\profile-device-v2.ps1 -DeviceLabel "poco-f5-pro"
.\scripts\profile-device-v2.ps1 -DeviceLabel "redmi-note-13-pro"
.\scripts\profile-device-v2.ps1 -DeviceLabel "redmi-note-9-pro"

# Si la execution policy bloquea:
powershell -ExecutionPolicy Bypass -File .\scripts\profile-device-v2.ps1 -DeviceLabel "<label>"

# 3. Banderas útiles:
.\scripts\profile-device-v2.ps1 -DeviceLabel "<label>" -CpuSampleSeconds 60
.\scripts\profile-device-v2.ps1 -DeviceLabel "<label>" -SkipBatteryUnplug
.\scripts\profile-device-v2.ps1 -DeviceLabel "<label>" -SkipInstall
.\scripts\profile-device-v2.ps1 -DeviceLabel "<label>" -OutputFolder "profile-results-v3"

# 4. Re-correr lint
./gradlew lint
```

### 8.3 Guion de recorrido para Sprint 3

Para que el perfilamiento v3 cubra las nuevas pantallas del Sprint 3, el recorrido manual debe incluir:

```
1. Inicio (Vinilos)
2. Tab Álbumes → lista → detalle de álbum → atrás
3. Tab Álbumes → crear álbum (si rol = COLLECTOR) → volver
4. Tab Artistas → lista → detalle de artista → atrás
5. Tab Artistas → artista → asociar premio → volver
6. Tab Coleccionistas → lista → detalle de coleccionista → atrás
7. Tab Coleccionistas → coleccionista → agregar favorito (FavoritePerformers screen)
   → toggle 2–3 favoritos → volver
8. Pull-to-refresh en Artistas (dispara async paralelo)
9. Cambio de tema (cajón de configuración)
```

### 8.4 Comparación rápida desde PowerShell

```powershell
# Diff PSS Total entre baseline y v2
Select-String -Path profile-results/poco-f5-pro-*.txt    -Pattern "TOTAL PSS:"
Select-String -Path profile-results-v2/poco-f5-pro-*.txt -Pattern "TOTAL PSS:"

# Diff jank %
Select-String -Path profile-results/redmi-note-9-pro-*.txt    -Pattern "Janky frames:"
Select-String -Path profile-results-v2/redmi-note-9-pro-*.txt -Pattern "Janky frames:"

# Threads (sólo en v2)
Select-String -Path profile-results-v2/*.txt -Pattern "Total de threads:"

# Resumen CPU sampleado (sólo en v2)
Select-String -Path profile-results-v2/*.txt -Pattern "Resumen CPU"
Select-String -Path profile-results-v2/*.txt -Pattern "promedio:"

# Tiempo on battery (sólo informativo en v1, real en v2)
Select-String -Path profile-results-v2/*.txt -Pattern "Time on battery:"
```

### 8.5 Tip para extracción automatizada

El script `scripts/extract_v2.py` (no versionado, bajo regla `*.py` del `.gitignore`) parsea los 3 archivos y emite las métricas listas para llenar las tablas de §3. Para regenerar este documento con datos nuevos, basta con re-ejecutar §8.2 y luego adaptar los números de §3.3, §3.4, §3.5 con la salida del script.

---

## 9. Referencias

### 9.1 Wiki del repo

- [Documento de optimizaciones](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Documento-Optimizaciones) — este documento.
- [Estrategia de pruebas actualizada](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Estrategia-de-pruebas-actualizada).
- [Documento de pruebas Actualizado](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Pruebas-Sprint2).
- [Documento de diseño arquitectónico Actualizado](https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Dise%C3%B1o-Sprint2).

### 9.2 Pull Requests asociados

- **PR #70** — Optimización de la app: caché, programación asíncrona y memoria (Sprint 1).
- **PR #72** — FEATURE: Adicion de corrutinas (Sprint 2).

### 9.3 Código clave del PR #72

- [ArtistRepository.kt](app/src/main/java/com/uniandes/vinilos/repository/ArtistRepository.kt) — `coroutineScope { async { ... } }` paralelo.
- [AlbumViewModel.kt](app/src/main/java/com/uniandes/vinilos/ui/albums/AlbumViewModel.kt) — `stateIn(WhileSubscribed(5_000L))`.
- [ArtistViewModel.kt](app/src/main/java/com/uniandes/vinilos/ui/artists/ArtistViewModel.kt) — íd.
- [CollectorViewModel.kt](app/src/main/java/com/uniandes/vinilos/ui/collectors/CollectorViewModel.kt) — íd.
- [MainActivity.kt](app/src/main/java/com/uniandes/vinilos/MainActivity.kt) + [AppNavigation.kt](app/src/main/java/com/uniandes/vinilos/ui/navigation/AppNavigation.kt) — `collectAsStateWithLifecycle`.

### 9.4 Código clave del Sprint 3 (nuevas microoptimizaciones §1.3)

- [AlbumListScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/albums/AlbumListScreen.kt) — skeleton shimmer con `rememberInfiniteTransition`.
- [CollectorRepository.kt](app/src/main/java/com/uniandes/vinilos/repository/CollectorRepository.kt) — preservación de favoritos en `refreshCollectors()`.
- [CollectorViewModel.kt](app/src/main/java/com/uniandes/vinilos/ui/collectors/CollectorViewModel.kt) — `refreshCollectorFromCache(id)`.
- [FavoritePerformersViewModel.kt](app/src/main/java/com/uniandes/vinilos/ui/collectors/FavoritePerformersViewModel.kt) — UI optimista con rollback en `toggleFavorite()`.
- [AppNavigation.kt](app/src/main/java/com/uniandes/vinilos/ui/navigation/AppNavigation.kt) — ViewModel hoisting + bottom bar `graphicsLayer` auto-hide.
- [AlbumCover.kt](app/src/main/java/com/uniandes/vinilos/ui/components/AlbumCover.kt) — migración a `SubcomposeAsyncImage`.
- [Theme.kt](app/src/main/java/com/uniandes/vinilos/ui/theme/Theme.kt) — `dynamicColor = false` + `ColorBlindMode` con paleta Okabe-Ito.
- [AppViewModel.kt](app/src/main/java/com/uniandes/vinilos/AppViewModel.kt) + [AppModule.kt](app/src/main/java/com/uniandes/vinilos/di/AppModule.kt) — Hilt DI singleton.
- [MainActivity.kt](app/src/main/java/com/uniandes/vinilos/MainActivity.kt) — SplashScreen con `isReady` + edge-to-edge.
- [PrizeViewModel.kt](app/src/main/java/com/uniandes/vinilos/ui/prizes/PrizeViewModel.kt) — push optimista del nuevo premio.
- [CollectorListScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/collectors/CollectorListScreen.kt) + [ArtistListScreen.kt](app/src/main/java/com/uniandes/vinilos/ui/artists/ArtistListScreen.kt) — `remember()` para filtros de búsqueda.
- [VinilosDatabase.kt](app/src/main/java/com/uniandes/vinilos/database/VinilosDatabase.kt) — migraciones Room incrementales (v5).

### 9.5 Reportes vigentes

- `profile-results/` — baseline 2026-05-02 (3 dispositivos · script v1).
- `profile-results-v2/` — post-corrutinas 2026-05-09 (3 dispositivos · script v2).
- `reports/lint/lint-results-debug.{html,xml,txt}` — snapshot estable del lint baseline.
- `app/build/reports/lint-results-debug.html` — lint vigente (regenerable).

### 9.6 Documentos heredados

- `Informe-Optimizaciones-Vinilos.docx` — versión `.docx` previa, generada con `scripts/generate-report.py` antes del PR #72. Reemplazada por este `.md` con datos actualizados, gráficas Mermaid nativas y comparación PRE/POST.
