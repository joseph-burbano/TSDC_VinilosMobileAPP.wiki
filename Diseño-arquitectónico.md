[Enlace Documento Word](https://uniandes-my.sharepoint.com/:w:/g/personal/j_burbanov_uniandes_edu_co/IQAS8z6BW_e2TYUqVJHXFo9tAfrgya3B9RwCboRWXHGKHEs?e=mRoLQX)

> [!TIP]
> Para mejor visibilidad: click derecho en el diagrama → **Abrir imagen en nueva pestaña**

Este documento describe la arquitectura de la aplicación móvil Android para el catálogo de álbumes en vinilo, artistas y coleccionistas. Cubre las Historias de Usuario implementadas en el sprint actual:

| HU   | Descripción                                                          | Estado       |
|------|----------------------------------------------------------------------|--------------|
| HU01 | Como usuario visitante, navegar el catálogo de álbumes               | Implementada |
| HU02 | Como usuario visitante, ver el detalle de un álbum                   | Implementada |
| HU03 | Como usuario visitante, navegar el listado de artistas               | Implementada |
| HU04 | Como usuario visitante, ver el detalle de un artista con sus álbumes | Implementada |

# 1. Estilo arquitectónico

La aplicación sigue el patrón MVVM (Model–View–ViewModel) con organización por feature, complementado con un patrón Repository que aplica caché local cache-first (Room → API REST como fallback). La inyección de dependencias se hace de manera explícita mediante un ViewModelProvider.Factory por ViewModel — sin Hilt/Koin — para mantener la cadena de dependencias visible y los tests independientes.

**Principios rectores:**

- Unidirectional Data Flow: la UI observa StateFlow\<UiState\> y reacciona; los eventos de usuario disparan métodos del ViewModel que mutan el state.

- Single source of truth: Room es la fuente de verdad local; la API solo refresca el caché.

- Separación por capas: ninguna capa conoce las internas de la siguiente; los modelos se mapean explícitamente entre fronteras (DTO/Entity/Model).

- Testabilidad por construcción: cada ViewModel y Repository acepta sus dependencias por constructor, lo que permite mockear con MockK sin frameworks pesados.

# 2. Diagrama de paquetes

Estructura por feature dentro del namespace raíz com.uniandes.vinilos:

<img width="3972" height="454" alt="image1" src="https://github.com/user-attachments/assets/dfb8cb7e-170c-4df9-9bdb-432af895e4cb" />

*Figura 1 — Diagrama de paquetes*

Justificación de la organización por feature: cada HU se concentra en su propia carpeta dentro de ui/, lo que minimiza el riesgo de conflictos cuando varios miembros del equipo trabajan en paralelo y facilita localizar el código que implementa una historia de usuario.

# 3. Diagrama de componentes

Capas lógicas y sus dependencias unidireccionales:

<img width="449" height="1066" alt="image2" src="https://github.com/user-attachments/assets/0b8ee9e8-82f0-4e11-a859-7dc1dfcea154" />

*Figura 2 — Diagrama de componentes*

## 3.1 Flujo cache-first del Repository

Estrategia común a HU01/HU02 y HU03/HU04. La pantalla solicita datos al ViewModel; el Repository devuelve caché si existe, o consulta el API y persiste el resultado en Room. La operación refresh() borra el caché y vuelve a llamar al API.

<img width="976" height="704" alt="image3" src="https://github.com/user-attachments/assets/9e968983-2a8c-4571-ac15-71fd08b16f10" />

*Figura 3 — Diagrama de secuencia: flujo cache-first*

# 4. Diagramas de clases por historia de usuario

## 4.1 HU01 — Listado de álbumes y HU02 — Detalle de álbum

Ambas HU comparten el AlbumViewModel (activity-scoped desde MainActivity) para evitar dos cargas separadas del catálogo. La pantalla de detalle resuelve el álbum llamando a findById(albumId) sobre el VM ya cargado.

<img width="2244" height="666" alt="image4" src="https://github.com/user-attachments/assets/4aefe440-aa7a-4d57-9fbc-a6c082f4e614" />

*Figura 4 — Diagrama de clases: álbumes (HU01 + HU02)*

## 4.2 HU03 — Listado de artistas y HU04 — Detalle de artista

Misma estructura que para álbumes, sustituyendo Album por Performer. La pantalla de detalle (ArtistDetailScreen) consume findPerformerById(id) del ArtistViewModel.

<img width="2450" height="438" alt="image5" src="https://github.com/user-attachments/assets/58276273-df73-4286-af20-b50fa2f96eb5" />

*Figura 5 — Diagrama de clases: artistas (HU03 + HU04)*

## 4.3 Persistencia y red — clases compartidas

Componentes transversales que sirven a todas las HU.

<img width="1341" height="534" alt="image6" src="https://github.com/user-attachments/assets/481d9984-0d64-4601-9285-40874ca58594" />

*Figura 6 — Diagrama de clases: persistencia y red*

# 5. Trazabilidad HU ↔ código

Mapeo de cada Historia de Usuario a los archivos concretos que la implementan:

| HU   | Pantalla(s)                      | ViewModel               | Repository       | Persistencia                            | Endpoint REST               |
|------|----------------------------------|-------------------------|------------------|-----------------------------------------|-----------------------------|
| HU01 | ui/albums/AlbumListScreen.kt     | AlbumViewModel          | AlbumRepository  | AlbumDao + AlbumEntity                  | GET /albums                 |
| HU02 | ui/albums/AlbumDetailScreen.kt   | AlbumViewModel (reusa)  | (reusa)          | (reusa caché de HU01)                   | (consume catálogo HU01)     |
| HU03 | ui/artists/ArtistListScreen.kt   | ArtistViewModel         | ArtistRepository | PerformerDao + PerformerEntity          | GET /musicians + GET /bands |
| HU04 | ui/artists/ArtistDetailScreen.kt | ArtistViewModel (reusa) | (reusa)          | Migración v1→v2 añade performers.albums | (consume catálogo HU03)     |

**Cobertura de pruebas por HU:**

| HU   | JVM (MockK + MockWebServer)                                                 | Compose Test                          | Kraken (E2E)                       |
|------|-----------------------------------------------------------------------------|---------------------------------------|------------------------------------|
| HU01 | AlbumRepositoryTest (8), AlbumViewModelTest (6), VinilosApiContractTest (3) | AlbumListScreenInstrumentedTest (5)   | album_list.feature, navbar.feature |
| HU02 | AlbumViewModelDetailTest (3 — findById)                                     | AlbumDetailScreenInstrumentedTest (5) | album_detail.feature               |
| HU03 | ArtistRepositoryTest                                                        | ArtistListScreenTest                  | artist_list.feature                |
| HU04 | (JVM via repo y VM compartidos)                                             | ArtistDetailScreenTest                | artist_detail.feature              |

# 6. Decisiones arquitectónicas relevantes

| Decisión                                                      | Justificación                                                                                                                         |
|---------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| MVVM + Repository en lugar de MVI o Redux                     | Curva de aprendizaje baja; alineado con la guía oficial de Android Architecture Components y suficiente para el alcance del proyecto. |
| Inyección manual con ViewModelProvider.Factory (no Hilt/Koin) | Mantiene la cadena de dependencias explícita; los tests inyectan mocks por constructor; simplifica el setup.                          |
| VM activity-scoped compartido entre lista y detalle           | Evita una segunda llamada al API al abrir el detalle; mantiene una única fuente de verdad del catálogo en memoria.                    |
| Cache-first (Room → API)                                      | Permite navegación offline tras la primera carga; reduce latencia percibida; refresh explícito limpia y vuelve a cargar.              |
| Mapeo DTO→Entity→Model en fronteras                           | Aísla cambios del backend; permite ciclos de vida distintos por capa (ej. truncado de releaseDate al año en repo).                    |
| Migración Room versionada (v1→v2)                             | Permite agregar performers.albums sin perder datos; sustituye fallbackToDestructiveMigration.                                         |
| TestTags + ContentDescription para selectores E2E             | testTag para Compose Tests; contentDescription para Appium/UIAutomator2 (no son intercambiables).                                     |
| Tres niveles de pruebas: JVM → Instrumentadas → E2E           | Pirámide clásica de testing: validación rápida en JVM, comportamiento UI en Compose, flujo completo en Kraken.                        |

# 7. Diagrama de despliegue (contexto de ejecución)

Configuración de red según el entorno donde corra la app: emulador Android Studio usa el alias 10.0.2.2 al host; dispositivo físico requiere adb reverse tcp:3000 tcp:3000 (aplicado automáticamente en installDebug y por kraken/run.sh).

<img width="887" height="431" alt="image7" src="https://github.com/user-attachments/assets/743f899d-d9ca-4bd6-a1af-9b16fd62c311" />

*Figura 7 — Diagrama de despliegue*

# Anexo — convenciones de nombres

- Modelos de dominio (com.uniandes.vinilos.model.\*): Album, Performer, Track, Collector, Comment. Nombres en singular, sin sufijo.

- Entities Room (database.entities.\*): \<Modelo\>Entity (AlbumEntity, PerformerEntity).

- DAOs (database.dao.\*): \<Modelo\>Dao (AlbumDao, PerformerDao).

- DTOs (network.dto.\*): solo cuando el shape JSON difiere del modelo de dominio. (Eliminado para HU01 tras unificar Album con el contrato del backend.)

- ViewModels (ui.\<feature\>.\<Feature\>ViewModel): AlbumViewModel, ArtistViewModel.

- Screens (ui.\<feature\>.\<Feature\>Screen): composable principal por pantalla.

- TestTags: nombres semánticos en snake_case (album_list, album_item\_\<id\>, album_detail_back).

# Versiones modificables de los Diagramas 

## Diagrama de Clases

<img width="1904" height="2797" alt="image" src="https://github.com/user-attachments/assets/c58af021-3225-4023-bd17-3da40b23fe04" />

[_vinculo para modificar_](https://mermaid.ai/live/edit#pako:eNrlWW1P2zoU_itRPtFdimgLZUQTUgtMq1QYogzpXlWa3MRtLRI7cpwyhuC378Rp09QvTSj3TpNuv9Daz7HPy3OOj82z67MAu57rhyhJLgiacRSNqQOfgHDsC8KoM7wd03yMoggnMfKxE4FY6Dznw9lHLuD0wkkalYezz18kcAZUKIPZWs5IcEJnyozPFpibpzgOMUrwBRIW2QAnPiex1NsImGHKsW1xn_FgiCZgmQp4US2948h_eK-lQcqRUVVtuxvMp4xH4Jd3bkkiNNvVdxPCxdzue59jaY0RoVl0zsIQCMbebZEATsRzRi3TOEIkrKNOFGEq6ilT6aksrHS2KWn3wBuyJuYEsu-CpZMQK1OJQCJNalCJk5-47m44IpUxfdHLQ4AEmkCiWirEJRVEPP0v6kSRuP-OzX9M-so4XiCmGTTDoheGew1nSBLxWgr3qw7sPw2CvdwDjTIzVKNpgrlcFWWYRF-6ofkixAJLPerEptoOJYyvVg3jFTAxC-6m6T2hJGTJhSGt5CpoGY29RhEYNZVLtgKqbLpu-GqfPZ9RgX9AcBQFtqh6heI4s15VUTCp2R7O86AUvaXOGj6fzWOeQ7aRRLDCptUeiu9LVtv2Kry0hjbUZerUP4rFI-MPevlb-rEXE9VBnz4R8DWfgvjZmYmLGfM30urVgtKzSgdepQnxCaKJRnBTmiIa1AIWJ1qBLka2oTcULkZN5QnnHNIpoeZDEMgG7Y6VBAZyh31HyNZNzjfyP1vofJ1HcoT5Ak7eXoBioTdhzX5vdPn92-3QWFmbcyHi85Bk7cXXhy_FD1Vn4MSaHnVYxnHMEgKuerKcs7dGgNQpgJJnLhVNmyL_BRU5nnKczGssuVP83xH4HhegS4UH7WW00ouFaHVmTQkNNjxpq2NLb9Zb2s6rlHxfHrRmWt0T_HilXgCl0SVGKgQ0HVhZswox_Ryyx9dS4LXDNRkyFGT99BreZww6PKpCMeeMl2B5OqqoEJZbMW47H6sCYeKejahvpmhV95W5bAS7YaqfJXCdAc8juCVoh8miiN5mMBUYo3IaShUo9Dml8i2gsiHEAm5bOyhVcsKu6vbRNkUtNJdJbuK5nKhHdKVQ2Bovje3rpPwtjC9XBcP0FePYlg5bROvUJkttfT9_N4OkE1jO12ewhO9M4SLQVTSu0HoXHvtF46VTuWio3u7vrXtStCCz_PnqWb8EENoDAxamKy-j57JEbr3x9JkQLLpGi4HAka4vpmmkRuB-cP33cHOoN-x_u7ocKYO3d4PRnTJ4c_n1Zni5RSGb59AkyYq20PjAWWq7an9hkfp6U1R003jOSXWmSCLjhFFmgwv2OOcPUmO3NXadD80mfPsA3_InT8_JLoXQv2Idywrs6jnNgybVJxMFmyEK6Ppp03PkFSjmoHrAnHh1B1g_FebbGHaRbx-rbcp461ZTtGAcCnZSIZPrnFkN8z6wHSkCOQDwys1FB5S6hbUmqufy57m133K8-gDQbJ4p7bsJobenxbPNwcGZfpneeBDJEMar7-qGb1yiPKlJ5xDzlSrTt9wvl_QtNeG63SaE2ndrvbzFOSaYRad1a1CopLYAapNWAJXar3dOVqTSlUicsf3QTtg11Limvr0Ju1HWM1QuYJncKOHuvjvjJHA9wVO874LbI5T9dGVBHbtijqEmuh58DfAUpaEYu2P6AmIxov8wFq0koazO5q43RWECv9I4gJNk-Y-rAoJpgPk5S6lwvc6RXML1nt0frtdqdQ7ardOTo9Oj48Pux053331yvWb7tHvQPu2cdNvtw5PDTqt9_LLv_pS7tg467e4RCLSOjz8en3a7nZdfwJP_0Q)

## Diagrama de Paquetes
<img width="987" height="3030" alt="image" src="https://github.com/user-attachments/assets/d3d7f9c2-0748-4ec7-99a1-0616ad1c324d" />

[_vinculo para modificar_](https://mermaid.ai/live/edit#pako:eNqVVdFyojAU_ZVOnq2jVO2Wh50JQkdmRRmIzmxxH1JMa6aQMCHYtZ3-exPQFdA6XZ7IOSf3nnu5V99BzNcEmOBZ4GxzhewVu1JPXjxWwMKNVqCgK_CnIloknFoLLywlXZw8FmneUOoHTsMIampKcxnGghDWVth7hU0kpsl5zdKrNEtKXj1lOakJCFufdxcgN0QHe0IqA2f8BUoBS_JrhwGyD6JLJgOkbZay__E5nk8rjzFPEhJLLk5tjlUbxwf6rNGvok_mnlOF3_CUnASehNFE4d8ON4PLKhrDW_qMJeXsJKYHIw9TBmNJt1TuWqw1cyOLS8nTGd66kqQtPhwH0bftoIlzKE9uyJn6dHNV47ho4WjiRUjfaOO__QjtMnIud_nS2pDA8ecqvyAZz6n6NruGAxhUYxv8oxskCvbjcsKfSzVzkMrEiHzl4qWRZhbCaFbhIRFbGhO4xpkk9aKh70ZLymjCc5jRC2lsS2VZY4kfcd7s51JR-xD2nq8nsOF8v8iY13Bf4z4RT1ykRDQ56FQ3HCabg-I7xysnpAd9NWBZRkR-oQ5vbjt6sVK9hs2vMrWqtDUMBb8iJHD80jAR3B9t1Ag1VNPjOtYJDyk8TQmTdRQexe28fvAQ-YK-kQuVLJBb_kJI2qxjPJ-FOh_LJWYyrzH3dnSPX4j-SqdxF-7V9fXPcnIbQNmwCtFciamZayG21QJq15T6K0jXUCG2ddSAjvrnoWtgSlGQDlBdTrE-gnetXYH9TpvqdU2ecJHIFVixD3Utw-yB8_RwU_DieQPMJ5zk6lRkan6JTbHq31GiWkDEmBdMAtMYDMsYwHwHf9XR6HcHA6N30_8x6t0M-8NRB-yAed0fjLrGyFDY7fDudjQcGR8d8Fbm7Xd7GugP7gY9w7hRh49PzUMgUg)

## Diagrama de Componentes
<img width="1314" height="1060" alt="image" src="https://github.com/user-attachments/assets/f006578b-b76e-4b9f-b3da-f969448e5c25" />

[_vinculo para modificar_](https://editor.plantuml.com/uml/bPLHRzem4CVV-HGMVTaqLQoKhhGFKqFY53eWMPBsTN8J5omI6zccg9hwtUVO2KqJqsgFb_lb_x_S7SUDa8ZBNP43Zw0LHmLoMR5b55E9nPy7GadEXBFTzdfYG-WMAG9CKBfPSRQZcSjoni5-JIHkv1tEsTwaJeRkERputaxwZCeFWMHDqWt5Ge1X8vNMfO6_FT0fumIE_P7lbHd6CypV6m3GDNrjQ5EMORki3_qhUDcMzS-ltBFXfx8SfnBHLNv4MvKyzY_QscTmF1fTVQfDr8pu4qgFQ_zlEtgw2tsFY2qJH99d1XoQSKQoFa02E4il2cQUibFllmsZloC3b3_k2g6f-vapdzmlObtLEyufeJaHCauvnjHepcChvc69IDu4FJluGF1-eShE3VMmKDIhfK0kbV6XmYYPnOcjH8srQuoIhhS6M-PHSim-PNckLe7nkW8tc7VTtPfg5U3g9bbarwp0bU0qMC2kubG13Q6fJOTZFMt6NpGJmJ0uChleFUb4zgvqi2Ios58izunlDBA4ITToQO0OysUIOYT3MxNl1eyT3R_z0lg7KqMCPpZJX2B1wUdFAjObc1sF62k0XoHwHCAqq9iS-MeFiMe3dQ0DXCgVyGBp6WeDf9tKRXjplHLgWPkHsYaJLakZ7bUnoHx2n3mmaL87ro15wHgVFX4kP2CNpbJg2SjqhSvEmIGpGYORsjzCZhvxk0RbOS4q0rM7mPSb5l8k1jz0o8HSSIo-wY-VEEulkFHq4niTYc2SbFeLeumwNRvLqszU41YUVO0Chgjp1CDXPnn1t9OwjqeLEq5IWcXDZQpK8w9PJLnOYTRl6eO_Fi4QrLz-L7t93IHNlQ-LntgjwlsjUX__dfkrkoqFVTbTFUpRSdnrD37JdIP9EBYBWsMlTwFcgVxp_m40)
