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

<img width="1904" height="2698" alt="image" src="https://github.com/user-attachments/assets/4e029289-7521-45cf-8dcd-a5b1ac9764b0" />

[_vinculo para modificar_](https://mermaid.ai/live/edit#pako:eNrlWW1P4zgQ_itRPtE9iugbhWqF1AKrrdSyiLJId6q0chO3tUjsyHHKsgh--06cNk390gS4O510_ULreWzPyzPjsXl2PeZjt-d6AYrjS4IWHIVT6sDHJxx7gjDqjG6nNBujKMRxhDzshDAtcJ6z4fQjF3D6wSwJi8Pp5w_iO0MqlMF0LWciOKELReKxFeZmEccBRjG-RMIy18exx0kk9TYCFphybFvcY9wfoRlYpgJeVEvvOPIePmqpn3BkVFXb7gbzOeMh-OWDW5IQLd7ruxnhYmn3vcextMaI0Cy6YEEABGMftkgAJ6IloxYxDhEJqqgThpiKasqUeioNK13szrR74A1ZE3EC2XfJklmAFVEskEjiClTi5BeuuhsOSWlMX_Ty4COBZpColgpxRQURT_-LOpEn7t9j838mfWUcLxHTDFpg0Q-Cg5ozIrF4LYT7VQcOnob-QeaBWpEZqtE0xlyuilJMrC9d03wRYIGlHlViU26HEsZXq4bRBhibJ75P03tCScDiS0NayVXQOhoHtTwwaioXbAVU0XTd8M0-Bx6jAv-E4CgK7FF1jKIotV5VUTCp2QHO8qAQvbXOGj6TZjHPIPtIIlhu02YPxfcFq2175V7aQmvqMlXqH8XikfEHvfyt_diPiOqgz58J-JrPYfr5uYmLKfN30urVgtKzSgeOk5h4BNFYI7gpTRH1KwHzEy1H5yP70DsK56Om8oQzDumUUPPB92WDdscKE4Zyh0NHyNZNymvZnz10vs4iOcF8BSdv30eR0Juw-qA_ufrx_XZkrKz1pRDRRUDS9uLbw9f8h6ozcGJLjyos4zhiMQFXPVnO2VsjQOrkQ8kzl4q6TZF_gooczzmOlxWWfFf8PxD4PhegS4kH7WW01Iv51PLMWjup2gw7XRLyY31-mtlyT_DjWL3XSVsKRFN4ZTqH0h4UQvUlYI-vhXhqZ2Y8YshP2-QtfMAYNG5UhWLOGS_AsixTUQEstyHSfpop0jmhfilTbfx7M_PKmqrUZRPYDVP9iIBbCngeQfOvnRGrPHq7wVRgjEoxVCBQ6EtC5RW_tM_DAi5R71Cq4IT3qjtA-xS10FzmronnUlCN6Er-2_opje3bpPxXGF-sCgbxmHFsSwfzVEsl_Dgtd32v81LKS4hpjreX9x16yPN-4u0G7N2TohVZZK83z3oPTGgfDFiZbnyMXshSstfnAyYEC6_RaihwqOuLaRKqrr4fXv852h3qjwbfx1cTZfD2bji5UwZvrr7djK72KGTzHJrFaXETWuA5S2w3za8sVB8v8spnGs_KjyrJWakIdgJuD2b26DJ1G1PX-VSvw7dP8C171us56cUHejSsY1mO3TwZ9aAR88hMwaaIHLp9vus5ss2PONjkMyfa9Lnb57BsG8Mu8n6_2aaIt241RyvGoXrFJXMynVOrQe4BpZEyIQMAXunOdUDh6Nxqonoue4La-i3Dq5fcev1caVFNCL0Fy58mjo7O9QvjzqU_RRivd5tbrHGJolCbnUHM14ZU32JPWNC30GjqdpsQam-p9asW55hgFp2252Suknoeqh1LDlTqvN5GWJHKES1xxrNYO5e2UGXNnXqcorIJFuFO7XUP3QUnvtsTPMGHLrgyROlPV1bCqSuWGIqZ24OvPuIPU3dKX2BOhOhfjIWbaVAMF0u3N0dBDL-SyIf6v_5vSw7B1Mf8giVUuL3OaUOu4fae3Z9ur97onh11T4-bjWb7uNlqt7qdQ_cJxpud9lHzrNXtdtsnndPmcevl0P0l920ctZon7W77rNVqNI9POiedl9-KUZ7q)

## Diagrama de Paquetes
<img width="987" height="3030" alt="image" src="https://github.com/user-attachments/assets/36c4ba68-cc99-4ad4-b88b-47c51ec40f7d" />


[_vinculo para modificar_](https://mermaid.ai/live/edit#pako:eNqVVdFuokAU_ZVmnq0pCLrlYZNBaCQrSABNtrgPU5zWSWGGDINd2_TfO4CugLbp8gTnnHvPvXfu6BtI2AYDAzxxlG-vImtNr-RTlA8NsHTiNSjJGvxpiB4J5-bSDWvJEKUPZVZ0lNUD52EMK2pOChEmHGPaV1gHhYUFIullzcptNCuCX1xZctoSYLq5XF0QOWF0LI8LWcCF-gKpgDX5eYVBVPnXov8pYLqYN-YJS1OcCMbP_adyPtMjfbGCz7LPFq7dpN-yDJ8lnoXxTOLfTufBVZONoh15QoIwepbThbGLCIWJIDsi9j3W9JzYZEKwzEM7R-Csx4fTIP52OdHMPrYntvhCf9Vw5eAY7-HRzI2jKqKP__bjaJ_jS971S2_1A9tfSH-Oc1YQeTb7TgUwaPYx-Ed3yCg4rMsZf8nKsyPpRLF4Yfy5Y-OFMPYaPMR8RxIMNygXuN009J14RShJWQFz8oWNZUqXDRLoARXdea4kdUhhHfi2gQUXhxuKWAv3K9zH_JHxDPMuB-0mwqaiuyi-fQo5I13oywXLc8yLL_pwF5ZdXaysuobdU5mbjW0Li4JfccRR8twpIrg7ldEi5FLNT9exTbiRxLMMU9FG4Unc9_WD-9jn5BV_0ckycupfCEG6fUwXXlj50UIgKooWc2fFd-gZV6d0nnfpXF1f_6w3twPUA2uQiqsxuXM9xDJ7QCtMqj-Dqh4axDJPGjCQfylkAwzBSzwAcsoZqj7BW6Vdg8OdNuTrBj-iMhVrsKbvMixH9J6x7BjJWfm0BcYjSgv5VeZyf7FFkJzfSSJHgPmUlVQAQ1PVOgcw3sBfYKhjffhD0VVlfDPWNH2kDMBeojdDZXKraaORfjua6O8D8FpbKkNVV0YjVb8Z65qqaJPJ-wdCVROq)

## Diagrama de Componentes
<img width="1115" height="1060" alt="image" src="https://github.com/user-attachments/assets/4dd098d3-428c-4373-9482-6e44375971cc" />

[_vinculo para modificar_](https://editor.plantuml.com/uml/bPLHRzem4CVV-HGMVTaqLQoKhhGFKqFY53eWMPBsTN8J5omI6zccg9hwtUVO2KqJqsgFb_lb_x_S7SUDa8ZBNP43Zw0LHmLoMR5b55E9nPy7GadEXBFTzdfYG-WMAG9CKBfPSRQZcSjoni5-JIHkv1tEsTwaJeRkERputaxwZCeFWMHDqWt5Ge1X8vNMfO6_FT0fumIE_P7lbHd6CypV6m3GDNrjQ5EMORki3_qhUDcMzS-ltBFXfx8SfnBHLNv4MvKyzY_QscTmF1fTVQfDr8pu4qgFQ_zlEtgw2tsFY2qJH99d1XoQSKQoFa02E4il2cQUibFllmsZloC3b3_k2g6f-vapdzmlObtLEyufeJaHCauvnjHepcChvc69IDu4FJluGF1-eShE3VMmKDIhfK0kbV6XmYYPnOcjH8srQuoIhhS6M-PHSim-PNckLe7nkW8tc7VTtPfg5U3g9bbarwp0bU0qMC2kubG13Q6fJOTZFMt6NpGJmJ0uChleFUb4zgvqi2Ios58izunlDBA4ITToQO0OysUIOYT3MxNl1eyT3R_z0lg7KqMCPpZJX2B1wUdFAjObc1sF62k0XoHwHCAqq9iS-MeFiMe3dQ0DXCgVyGBp6WeDf9tKRXjplHLgWPkHsYaJLakZ7bUnoHx2n3mmaL87ro15wHgVFX4kP2CNpbJg2SjqhSvEmIGpGYORsjzCZhvxk0RbOS4q0rM7mPSb5l8k1jz0o8HSSIo-wY-VEEulkFHq4niTYc2SbFeLeumwNRvLqszU41YUVO0Chgjp1CDXPnn1t9OwjqeLEq5IWcXDZQpK8w9PJLnOYTRl6eO_Fi4QrLz-L7t93IHNlQ-LntgjwlsjUX__dfkrkoqFVTbTFUpRSdnrD37JdIP9EBYBWsMlTwFcgVxp_m40)
