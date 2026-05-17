# Reporte de Accesibilidad — Vinilos

**Versión:** 1.0
**Rama:** `feature/accessibility`
**Alcance:** Auditoría manual + mecanismos de accesibilidad + pruebas automatizadas.

---

## 1. Resumen ejecutivo

La aplicación Vinilos arrancaba con una base razonable de accesibilidad (Material 3, descripciones en botones críticos del top bar, tarjetas de selección de rol con `contentDescription`, paleta con contraste decente sobre fondo crema). Sin embargo, **no contaba con (a) un mecanismo de adaptación para usuarios con daltonismo, (b) marcado semántico de headings para navegación por TalkBack, ni (c) cobertura automatizada de chequeos a11y**.

Este informe documenta:

- Los mecanismos de accesibilidad implementados (lector de pantalla + modo daltónico).
- Las correcciones aplicadas durante la auditoría manual.
- La cobertura de pruebas automatizadas (Espresso AccessibilityChecks + aserciones semánticas de Compose).
- Las brechas conocidas y los próximos pasos.

**Estado actual:** la app cumple un buen subconjunto de WCAG 2.1 nivel AA aplicable a Android. Las pantallas principales son operables con TalkBack, ofrecen un modo daltónico activable desde el drawer y todos los elementos interactivos críticos del top bar y drawer tienen descripciones y áreas de toque conformes (≥48dp).

---

## 2. Alcance auditado

| Pantalla / componente | Estado pre-audit | Acción |
|---|---|---|
| `VinilosTopBar` | Descripciones en `Volver`/`Abrir menú` correctas; título sin `heading()` semántico | Se agregó `heading()` al título |
| `RoleSelectionScreen` | Tarjetas con `contentDescription`; título sin heading | Se agregó `heading()` al saludo |
| `AppSettingsDrawer` | Iconos con `contentDescription = null`; sin opción de daltonismo | Se agregaron descripciones por toggle + sección de modo daltónico |
| `AlbumCover` | `contentDescription` parametrizable; placeholder con icono decorativo (null) — correcto | Sin cambios (ya estaba bien) |
| Tema y paleta | Sólo paleta original (`RedAccent`) — problemática para deuteranopia/protanopia | Se añadieron `LightDaltonicColorScheme` y `DarkDaltonicColorScheme` basados en Okabe-Ito |
| `PreferencesRepository` | Persistía rol + tema oscuro | Se añadió persistencia de `ColorBlindMode` (enum) |
| `AppViewModel` | Exponía `userRole` + `isDarkTheme` | Se añadió `colorBlindMode: StateFlow<ColorBlindMode>` + setter |
| Pantallas de lista (Albums/Artists/Collectors) | Items renderizan texto + imagen; sin merge semántico explícito | Sin cambios estructurales (cubierto por Material 3 defaults) — recomendación pendiente |
| Pantalla detalle artista | `AsyncImage` con `contentDescription = performer.name` | Sin cambios (ya estaba bien) |

---

## 3. Mecanismos de accesibilidad implementados

### 3.1 Lector de pantalla (TalkBack)

Compose Material 3 ya proporciona la integración base con el árbol de accesibilidad del sistema. Las mejoras aplicadas en este PR refuerzan tres puntos:

1. **Headings semánticos** — `Modifier.semantics { heading() }` en:
   - `VinilosTopBar` (título de cada pantalla)
   - `RoleSelectionScreen` (saludo principal)
   - `AppSettingsDrawer` (título "Configuración")

   Permite que TalkBack navegue por headings (gesto rápido) y anuncie "encabezado" al posarse sobre ellos.

2. **`contentDescription` en iconos accionables** — todos los `Icon` dentro de `NavigationDrawerItem` ahora tienen descripción explícita (antes estaban en `null`, lo cual es correcto para iconos puramente decorativos pero confunde cuando el icono cambia con el estado, como el de tema claro/oscuro). Cada toggle del drawer expone una descripción que refleja la acción que ocurrirá al pulsarlo.

3. **Áreas de toque** — todos los toggles del drawer usan `NavigationDrawerItem`, que Material 3 ya garantiza ≥48dp. Los `IconButton` del top bar también: el `Icon` interno es de 20dp pero el componente envolvente asegura el mínimo.

### 3.2 Modo daltónico (alternativa de color)

Se implementó un **toggle de modo daltónico** en el drawer (junto al toggle de tema oscuro) que cambia toda la paleta a una versión basada en la paleta **Okabe-Ito (2008)**, diseñada para ser distinguible bajo deuteranopia, protanopia y tritanopia:

- `DaltonicBlue (#0072B2)` — primary (reemplaza `RedAccent`, la peor hue para CVD rojo-verde)
- `DaltonicVermillion (#D55E00)` — secondary (acento cálido con alto contraste)
- `DaltonicSkyBlue (#56B4E9)` — tertiary y primary en modo oscuro
- `DaltonicOrange (#E69F00)` — secondary en modo oscuro
- `DaltonicError (#CC79A7)` — error (reddish-purple, claramente distinguible del primary aún en CVD)

El enum `ColorBlindMode { NONE, DEUTERANOPIA, PROTANOPIA, TRITANOPIA }` se persiste en DataStore vía `PreferencesRepository`. El toggle actual alterna entre `NONE` y `DEUTERANOPIA`; el modelo deja espacio para diferenciar paletas por subtipo en una iteración futura (hoy las tres no-NONE comparten la misma paleta Okabe-Ito).

**Flujo:** `MainActivity` recolecta `appViewModel.colorBlindMode` y lo pasa a `VinilosTheme(colorBlindMode = …)`. El theme aplica `LightDaltonicColorScheme`/`DarkDaltonicColorScheme` cuando `mode != NONE`, combinándose con la preferencia de tema oscuro.

---

## 4. Cobertura WCAG 2.1 (criterios aplicables a Android nativo)

| Criterio | Nivel | Estado | Evidencia |
|---|---|---|---|
| 1.1.1 Contenido no textual | A | ✅ | `contentDescription` en imágenes (`AlbumCover`, `AsyncImage` en detalle artista) y en iconos accionables del drawer; iconos decorativos con `null` |
| 1.3.1 Información y relaciones | A | ✅ | Headings semánticos en títulos; `OutlinedTextField` con `label` para formularios; `mergeDescendants` implícito en Material 3 cards |
| 1.4.3 Contraste mínimo (texto normal) | AA | ⚠️ Verificado en paleta default y daltónica; falta auditoría exhaustiva con herramienta externa | Theme cuida `onBackground`/`onPrimary` vs background/primary |
| 1.4.4 Tamaño de texto | AA | ✅ | Tipografía en `sp`, respeta `fontScale` del sistema |
| 1.4.11 Contraste no-texto | AA | ⚠️ | Iconos de bottom bar y CTAs ≥3:1 en ambas paletas; iconos decorativos (gradientes) no aplican |
| 2.1.1 Teclado | A | ✅ | Compose enruta TAB/D-pad por defecto |
| 2.4.3 Orden de foco | A | ✅ | Orden visual sigue layout vertical estándar |
| 2.4.6 Encabezados y etiquetas | AA | ✅ | Headings añadidos en este PR; labels en formularios |
| 2.5.3 Etiqueta en nombre | A | ✅ | El texto visible del botón coincide con su accesibilidad name |
| 2.5.5 Tamaño del objetivo (Target size) | AAA | ✅ | Componentes interactivos ≥48dp por defecto en Material 3|
| 3.3.2 Etiquetas o instrucciones | A | ✅ | Formularios (`CreateAlbumScreen`, `PrizeAssociateScreen` en otra rama) con labels y placeholders |
| 4.1.2 Nombre, rol, valor | A | ✅ | `semantics { heading() }`, `Modifier.semantics { contentDescription = … }`, `selected` en `NavigationDrawerItem` |

**Leyenda:** ✅ cumple — ⚠️ cumple con observaciones / pendiente verificación exhaustiva.

---

## 5. Pruebas automatizadas

Tres archivos nuevos. Resultados de la última ejecución incluidos al final de la sección.

### 5.1 JVM unit — `AppViewModelAccessibilityTest`

Cinco casos cubren la preferencia de modo daltónico end-to-end en la capa de presentación:
- Inicia en `NONE`.
- Persiste cada subtipo (`DEUTERANOPIA`, `PROTANOPIA`, `TRITANOPIA`).
- Puede regresar a `NONE`.

Sin necesidad de device. Reutiliza `FakePreferencesRepository` (extendido en este PR para implementar el contrato nuevo del `IPreferencesRepository`).

### 5.2 Instrumentado — `AppSettingsDrawerAccessibilityTest`

Cuatro casos que validan el drawer:
- Toggle de tema expone `contentDescription` esperada y es clickeable.
- Toggle daltónico expone label "Activar modo daltónico" cuando está apagado y es clickeable.
- Cuando ya está activo, el label se invierte a "Desactivar modo daltónico".
- Acción de rol expone descripción semántica diferenciada por rol.

Cada test corre bajo `AccessibilityChecks.enable().setRunChecksFromRootView(true)` — todos los `performClick()` invocan automáticamente el set de reglas de Google accessibility-test-framework (tamaño de touch target, contentDescription duplicado, contraste, etc).

### 5.3 Instrumentado — `TopBarAndRoleAccessibilityTest`

Seis casos que validan el top bar y la pantalla de selección de rol:
- Título del top bar es un heading semántico.
- Botón "Volver" expone su `contentDescription` y es clickeable.
- Botón "Abrir menú" expone su `contentDescription`.
- Chip de rol aparece cuando `userRole != null`.
- Título de bienvenida en `RoleSelectionScreen` es un heading.
- Tarjetas de "Visitante" y "Coleccionista" exponen `contentDescription` para TalkBack.

### 5.4 Cómo correrlos

```bash
./gradlew testDebugUnitTest                                     # JVM, sin device
./gradlew connectedDebugAndroidTest                             # Instrumentados, necesitan device/emulador
./gradlew connectedDebugAndroidTest \
  "-Pandroid.testInstrumentationRunnerArguments.package=com.uniandes.vinilos.ui.accessibility"
```

### 5.5 Resultados de ejecución

**Ejecutado:** 2026-05-17 02:00 UTC
**Host JVM:** Windows 11 (DESKTOP-S0T5P9F)
**Device instrumentado:** Pixel 8 Pro AVD, Android 14
**Resultado global:** ✅ **15/15 verde** (0 failures, 0 errors, 0 skipped)

#### JVM — `AppViewModelAccessibilityTest`

| # | Test case | Resultado | Tiempo |
|---|---|---|---|
| 1 | `colorBlindMode inicia en NONE` | ✅ pass | 0.001 s |
| 2 | `setColorBlindMode persiste DEUTERANOPIA` | ✅ pass | 0.002 s |
| 3 | `setColorBlindMode persiste PROTANOPIA` | ✅ pass | 0.001 s |
| 4 | `setColorBlindMode persiste TRITANOPIA` | ✅ pass | 0.002 s |
| 5 | `setColorBlindMode puede regresar a NONE` | ✅ pass | 0.101 s |

**Subtotal:** 5/5 pass · 0.109 s

#### Instrumentado — `AppSettingsDrawerAccessibilityTest` (Pixel 8 Pro AVD - Android 14)

| # | Test case | Resultado | Tiempo |
|---|---|---|---|
| 1 | `theme_toggle_expone_descripcion_y_es_clickeable` | ✅ pass | 1.193 s |
| 2 | `toggle_daltonismo_es_visible_y_clickeable` | ✅ pass | 1.748 s |
| 3 | `toggle_daltonismo_invierte_label_cuando_esta_activo` | ✅ pass | 1.020 s |
| 4 | `accion_de_rol_expone_descripcion_diferenciada_por_rol` | ✅ pass | 3.996 s |

**Subtotal:** 4/4 pass · 7.957 s

#### Instrumentado — `TopBarAndRoleAccessibilityTest` (Pixel 8 Pro AVD - Android 14)

| # | Test case | Resultado | Tiempo |
|---|---|---|---|
| 1 | `topBar_titulo_es_un_heading_para_TalkBack` | ✅ pass | 1.058 s |
| 2 | `topBar_boton_back_expone_descripcion_Volver_y_es_clickeable` | ✅ pass | 1.101 s |
| 3 | `topBar_boton_menu_expone_descripcion_Abrir_menu` | ✅ pass | 1.154 s |
| 4 | `topBar_muestra_chip_de_rol_cuando_userRole_no_es_null` | ✅ pass | 1.144 s |
| 5 | `roleSelection_titulo_es_heading` | ✅ pass | 1.440 s |
| 6 | `roleSelection_tarjetas_tienen_descripcion_para_TalkBack` | ✅ pass | 1.051 s |

**Subtotal:** 6/6 pass · 6.948 s

#### Cobertura agregada

| Nivel | Suite | Tests | Pass | Fail | Tiempo |
|---|---|---:|---:|---:|---:|
| JVM | `AppViewModelAccessibilityTest` | 5 | 5 | 0 | 0.11 s |
| Instrumentado | `AppSettingsDrawerAccessibilityTest` | 4 | 4 | 0 | 7.96 s |
| Instrumentado | `TopBarAndRoleAccessibilityTest` | 6 | 6 | 0 | 6.95 s |
| **Total** |  | **15** | **15** | **0** | **15.02 s** |

Reportes HTML:
- JVM: `app/build/reports/tests/testDebugUnitTest/index.html`
- Instrumentados: `app/build/reports/androidTests/connected/debug/index.html`

---

## 6. Métricas before/after

| Aspecto | Antes | Después |
|---|---|---|
| Pantallas con `heading()` semántico | 0 | 3 (`VinilosTopBar`, `RoleSelectionScreen`, drawer) |
| Iconos accionables con `contentDescription` en el drawer | 0/3 | 3/3 |
| Modos de color disponibles | 2 (claro/oscuro) | 4 combinaciones (claro/oscuro × normal/daltónico) |
| Subtipos de daltonismo soportados en el modelo | 0 | 3 (deuteranopia, protanopia, tritanopia) |
| Tests de accesibilidad | 0 | 15 (5 JVM + 10 instrumentados) |
| Dependencia `espresso-accessibility` | ausente | añadida |

---

## 7. Brechas conocidas y recomendaciones

Las siguientes mejoras quedan fuera del alcance de este PR pero están identificadas:

1. **Live regions en banners de error.** Las pantallas con manejo de errores (`AlbumListScreen`, `ArtistListScreen`, formularios) muestran un banner cuando el flow `error` se llena. TalkBack no lo anuncia automáticamente porque el texto no está marcado como `liveRegion = LiveRegionMode.Polite`. **Recomendación:** wrappar los banners en un composable `AccessibleErrorBanner` con `Modifier.semantics { liveRegion = LiveRegionMode.Polite }` y migrar las pantallas.

2. **Merge semántico en cards de lista.** Cada item de lista (`AlbumCard`, `ArtistCard`, `CollectorCard`) emite múltiples nodos semánticos (imagen + título + subtítulo). TalkBack los lee uno por uno. **Recomendación:** envolver cada card en `Modifier.semantics(mergeDescendants = true) { contentDescription = "Álbum X, género Y, lanzado Z" }`.

3. **Sub-paletas por subtipo de daltonismo.** Hoy las tres opciones (deuteranopia/protanopia/tritanopia) comparten la paleta Okabe-Ito. Si se quiere optimizar por subtipo, definir tres `lightDaltonic*` y elegir según `colorBlindMode`. El enum y la persistencia ya soportan esto.

4. **Auditoría de contraste con herramienta externa.** Las paletas (default y daltónica) deberían validarse con [Color Contrast Analyzer](https://www.tpgi.com/color-contrast-checker/) o el plugin de Material Theme Builder para confirmar AAA donde se pueda.

5. **Soporte a tipografía dinámica.** Verificar manualmente con el sistema en `fontScale = 1.3` que los textos no se cortan en los tres tamaños de detalle (artista/álbum/coleccionista).

6. **Compose AccessibilityValidation API.** Cuando esta API salga de experimental, sustituir la integración Espresso por la API nativa de Compose.

7. **Pruebas Kraken (BDD) para el toggle daltónico.** Un escenario E2E que abra el drawer, active el modo y verifique que sigue navegable. Hoy queda cubierto por los tests instrumentados.

---

## 8. Cómo verificar manualmente

1. **TalkBack** — Activar TalkBack en el dispositivo (Configuración → Accesibilidad → TalkBack), abrir Vinilos. Verificar que:
   - El título de cada pantalla se anuncia como "encabezado".
   - El botón hamburguesa lee "Abrir menú".
   - Los items del drawer leen la acción que harán (no sólo el ícono).
2. **Modo daltónico** — Abrir el drawer → "Activar modo daltónico". La paleta cambia de rojo a azul. Reabrir el drawer → opción ahora dice "Desactivar modo daltónico".
3. **Touch targets** — Activar en Opciones de desarrollador → "Mostrar límites de toque". Verificar que ningún botón crítico es <48dp.
4. **Color contrast** — Activar el simulador de daltonismo de Android (Configuración → Accesibilidad → Texto y pantalla → Corrección de color). Comparar la app en modo normal vs daltónico bajo simulación de deuteranopia.

---

## 9. Mantenimiento

Cuando se añadan nuevas pantallas:

- Cualquier título principal debería usar `Modifier.semantics { heading() }`.
- Cualquier `Icon` que sea **el único** elemento interactivo (sin texto al lado) **debe** llevar `contentDescription`.
- Si el icono va dentro de un `IconButton` u otro componente accionable con texto visible, el icono debe ir con `contentDescription = null` para evitar lectura duplicada.
- Cualquier nuevo color debe verificarse en `LightDaltonicColorScheme` / `DarkDaltonicColorScheme` también, no sólo en la paleta default.
- Los banners de error deben usar el patrón `liveRegion = LiveRegionMode.Polite` (ver recomendación #1).
