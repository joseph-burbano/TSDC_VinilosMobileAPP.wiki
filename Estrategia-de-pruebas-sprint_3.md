# Resumen de pruebas Sprint 3 — Vinilos Mobile App

## 1. Contexto

Durante el Sprint 3 se ejecutaron pruebas de reconocimiento sobre la aplicación **Vinilos Mobile App**, desarrollada para Android con Kotlin y Jetpack Compose. Estas pruebas se enmarcan dentro de la estrategia general de calidad del proyecto, especialmente en los niveles de pruebas de sistema, pruebas instrumentadas, compatibilidad, robustez y exploración de la interfaz.

El objetivo principal de estas pruebas no fue validar exhaustivamente cada regla funcional de negocio, sino reconocer el comportamiento general de la aplicación mientras se navega por sus pantallas, formularios y flujos principales. Por esta razón, el oráculo usado para estas pruebas se centra en la estabilidad: la aplicación no debe cerrarse inesperadamente, no debe presentar bloqueos, no debe generar errores críticos ni impedir la navegación básica.

## 2. Relación con la estrategia de pruebas

La estrategia de pruebas del proyecto define una pirámide adaptada a Android que incluye pruebas JVM, pruebas instrumentadas con Compose Test, pruebas E2E con Kraken/Appium/UIAutomator2, pruebas de compatibilidad, perfilamiento y pruebas exploratorias de robustez.

Dentro de ese marco, las pruebas del Sprint 3 se relacionan principalmente con los siguientes enfoques:

- **Pruebas de reconocimiento aleatorias:** ejecutadas mediante Android Monkey, generando eventos pseudoaleatorios sobre la interfaz de la aplicación.
- **Pruebas de reconocimiento sistemáticas o guiadas:** ejecutadas mediante Firebase Test Lab Robo Test, explorando automáticamente la interfaz en diferentes configuraciones de dispositivos.
- **Pruebas instrumentadas:** asociadas a historias de usuario específicas y ejecutadas sobre componentes/pantallas de la aplicación usando el entorno instrumentado de Android.

Es importante aclarar que las pruebas de reconocimiento no sustituyen las pruebas funcionales con aserciones específicas por historia de usuario. Su valor principal está en detectar fallos de estabilidad, navegación, compatibilidad visual y comportamiento inesperado durante la exploración de la aplicación.

## 3. Pruebas de reconocimiento aleatorias — Android Monkey

Para la exploración aleatoria se usó **Android Monkey** sobre el paquete `com.uniandes.vinilos`.

La ejecución se realizó sobre un emulador **Google Pixel 3**, con Android API 34, arquitectura `x86_64`, resolución de 1080 x 2400 px y 4 GB de RAM asignada.

El comando ejecutado fue:

```bash
adb shell monkey -p com.uniandes.vinilos -v 500
```

Los datos principales de la ejecución fueron:

- APK probado: `app-debug.apk`.
- Tipo de build: Debug.
- Total de eventos generados: 500.
- Semilla pseudoaleatoria: `1779377121358`.
- Duración total: 7.604 segundos.
- Eventos inyectados: 500.
- Eventos procesados: 499.
- Eventos descartados: 1 evento de tipo key.
- Resultado final: `OK`.
- Crashes detectados: 0.
- ANR detectados: 0.
- Excepciones fatales detectadas: 0.

La distribución de eventos incluyó toques aleatorios, gestos de movimiento, navegación, teclas del sistema, lanzamiento de activities y eventos misceláneos. La tasa de éxito reportada fue de 99.8%, considerando que el evento descartado corresponde a una restricción esperada del entorno y no a un fallo propio de la aplicación.

Desde el punto de vista del Sprint 3, esta prueba permitió observar que la aplicación soportó una secuencia intensiva de entradas inesperadas sin cerrarse, congelarse ni presentar errores críticos.

## 4. Pruebas de reconocimiento sistemáticas o guiadas — Firebase Test Lab Robo Test

Además de Monkey, se ejecutaron pruebas de reconocimiento en la nube mediante **Firebase Test Lab Robo Test**. A diferencia de Monkey, esta exploración no se basa únicamente en eventos aleatorios, sino que Robo Test analiza la interfaz y navega de forma automatizada por los elementos disponibles.

La ejecución se realizó sobre el mismo APK debug y cubrió varias configuraciones de dispositivos.

Configuraciones y datos generales reportados:

- Proyecto Firebase: Vinilos-Mobile.
- APK probado: `app-debug.apk`.
- Package: `com.uniandes.vinilos`.
- Dispositivos/configuraciones ejecutadas: 6.
- APIs cubiertas: Android API 30 y API 34.
- Variantes de pantalla: teléfonos y tablets.
- Tiempo total aproximado de ejecución: 1.800 segundos.
- Total aproximado de acciones en Firebase Test Lab: 606.
- Crashes reportados: 0.
- ANR reportados: 0.

En el caso específico del dispositivo **Pixel 5 Redfin, API 30**, se reportaron:

- 106 eventos ejecutados.
- 106 eventos exitosos.
- 0 eventos fallidos.
- 30 pantallas distintas visitadas.
- 25 o más capturas generadas.
- Duración total: 304.7 segundos.
- 0 crashes.
- 0 ANR.

Las acciones realizadas por Robo Test incluyeron lanzamiento de la app, taps, swipes, entradas de texto, navegación hacia atrás, uso del botón Home y esperas controladas. También se recopilaron evidencias como `actions.json`, logs, métricas de rendimiento, screenshots y video de ejecución.

Estas pruebas permiten sustentar que la aplicación fue explorada en distintos tamaños de pantalla, versiones de Android y configuraciones de hardware, sin evidenciar cierres inesperados ni bloqueos durante la navegación automatizada.

## 5. Consolidado de pruebas de reconocimiento del Sprint 3

En conjunto, las pruebas de reconocimiento del Sprint 3 reportan el siguiente balance:

- Eventos de Android Monkey: 500.
- Acciones aproximadas de Firebase Test Lab: 606.
- Total consolidado de eventos/acciones: 1.106.
- Configuraciones probadas: 7, contando el emulador local y las configuraciones de Firebase Test Lab.
- APIs cubiertas: 30 y 34.
- Variantes de pantalla cubiertas: 5.
- Crashes detectados: 0.
- ANR detectados: 0.
- Resultado general: satisfactorio para reconocimiento, estabilidad y robustez básica.

Con base en estos resultados, se concluye que la aplicación se comportó de forma estable durante la exploración aleatoria y guiada. No se identificaron fallos bloqueantes que impidieran continuar usando la aplicación durante las ejecuciones reportadas.

## 6. Alcance real del oráculo de prueba

El oráculo de estas pruebas fue de estabilidad y reconocimiento, no de validación funcional profunda.

Por tanto, los resultados permiten afirmar que:

- La aplicación no se cerró inesperadamente durante las ejecuciones.
- No se reportaron ANR.
- La navegación básica respondió correctamente ante eventos automáticos.
- Los formularios, listas, navegación hacia atrás y scrolls pudieron ser ejercitados por las herramientas.
- La aplicación pudo ejecutarse en diferentes resoluciones y versiones de Android.

Sin embargo, estos resultados no significan necesariamente que todas las reglas funcionales de cada historia de usuario hayan sido validadas con aserciones específicas. Para esa validación se deben considerar las pruebas instrumentadas, pruebas unitarias, pruebas de contrato y pruebas E2E definidas en la estrategia de pruebas.

## 7. Historias de usuario con pruebas instrumentadas

Tomando como base la lista de historias de usuario suministrada para el proyecto, las historias que cuentan con pruebas instrumentadas en el alcance indicado son:

### HU01 — Consultar catálogo de álbumes

Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan.

### HU02 — Consultar la información detallada de un álbum

Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él.

### HU03 — Consultar el listado de artistas

Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesa.

### HU04 — Consultar la información detallada de un artista

Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él.

### HU05 — Consultar listado de coleccionistas

Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese.

### HU06 — Consultar la información detallada de coleccionista

Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales.

### HU07 — Crear un álbum

Como coleccionista quiero agregar un álbum al listado.

### HU08 — Asociar tracks con un álbum

Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo.

### HU10 — Agregar artistas favoritos

Como coleccionista quiero agregar mis artistas favoritos para que los demás usuarios conozcan mis gustos musicales.

### HU13 — Crear premios

Como coleccionista quiero crear nuevos premios para poder asociarlos a los artistas.

## 8. Diferencia entre pruebas de reconocimiento y pruebas instrumentadas

Las pruebas de reconocimiento del Sprint 3 buscan explorar la aplicación y observar su estabilidad ante interacciones automáticas. Android Monkey aporta una exploración pseudoaleatoria de estrés, mientras que Firebase Robo Test aporta una exploración guiada por la estructura de la interfaz y ejecutada en múltiples dispositivos.

Las pruebas instrumentadas, en cambio, están más cerca de la validación funcional de pantallas o componentes específicos. Estas pruebas sí pueden verificar estados de UI, textos, navegación interna, carga de datos, formularios y respuestas esperadas de componentes concretos.

Por eso, ambos enfoques son complementarios:

- Las pruebas de reconocimiento ayudan a descubrir fallos inesperados de estabilidad, navegación o compatibilidad.
- Las pruebas instrumentadas ayudan a comprobar comportamientos esperados en historias de usuario específicas.
- Las pruebas E2E y de contrato complementan la validación integrando navegación completa, backend y reglas funcionales.

## 9. Conclusión

Para el Sprint 3, se puede concluir que se ejecutaron pruebas de reconocimiento aleatorias y sistemáticas sobre la aplicación Android/Kotlin. Las pruebas aleatorias fueron realizadas con Android Monkey, mientras que las pruebas sistemáticas o guiadas fueron realizadas con Firebase Test Lab Robo Test.

Los resultados consolidados muestran una ejecución estable: más de mil eventos o acciones ejecutadas, siete configuraciones probadas, cobertura sobre APIs 30 y 34, múltiples tamaños de pantalla, cero crashes y cero ANR reportados.

Adicionalmente, se consolidó que las historias de usuario con pruebas instrumentadas dentro de la lista suministrada son HU01, HU02, HU03, HU04, HU05, HU06, HU07, HU08, HU10 y HU13.

En términos de calidad, el Sprint 3 presenta una base adecuada de robustez y reconocimiento automatizado, complementada con pruebas instrumentadas sobre las historias priorizadas. La recomendación para siguientes iteraciones es mantener estas pruebas como smoke/regresión exploratoria y fortalecer los oráculos funcionales con aserciones explícitas por historia de usuario.

## 10. Fuentes consultadas

- Estrategia de pruebas actualizada: https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Estrategia-de-pruebas-actualizada
- Página Sprint 3: https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Sprint_3
- Informe pruebas de reconocimiento: https://github.com/joseph-burbano/TSDC_VinilosMobileAPP/wiki/Informe-pruebas-de-reconocimento
- Imagen suministrada en la conversación con la lista de historias de usuario.
