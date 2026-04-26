## 1. Aplicación Bajo Pruebas

### 1.1. Nombre Aplicación
**VinilosApp**

### 1.2. Versión
**Versión objetivo de pruebas:** `v1.0`  
**Cobertura temporal de esta estrategia:** Sprint 1 a Sprint 3

### 1.3. Descripción
VinilosApp es una aplicación móvil Android desarrollada en Kotlin que permite a usuarios visitantes explorar un catálogo de álbumes, artistas y coleccionistas, y a usuarios coleccionistas ejecutar acciones de creación, asociación y actualización de información relacionada con vinilos, artistas, premios, músicos y colecciones personales.

Dado que se trata de un proyecto académico con duración de **3 sprints**, esta estrategia prioriza:
- la validación temprana de flujos de negocio visibles para el usuario,
- la detección rápida de regresiones entre entregas,
- la automatización gradual con **Testing Compose**,
- y la validación extremo a extremo tanto por **ejecución manual** como por **pruebas basadas en API**.

### 1.4. Funcionalidades Core
A partir de las historias de usuario, las funcionalidades núcleo del sistema son las siguientes:

**F1. Exploración de catálogo**
- Consultar catálogo de álbumes (**HU01**)
- Consultar detalle de un álbum (**HU02**)
- Consultar listado de artistas (**HU03**)
- Consultar detalle de un artista (**HU04**)
- Consultar listado de coleccionistas (**HU05**)
- Consultar detalle de un coleccionista (**HU06**)

**F2. Gestión de contenido por coleccionista**
- Crear un álbum (**HU07**)
- Asociar tracks con un álbum (**HU08**)
- Comentar un álbum (**HU09**)
- Agregar artistas favoritos (**HU10**)

**F3. Gestión de relaciones entre entidades**
- Agregar álbum a coleccionista (**HU11**)
- Agregar músicos a una banda (**HU12**)
- Crear premios (**HU13**)
- Agregar un premio a un artista (**HU14**)
- Agregar un álbum a un artista (**HU15**)

### 1.5. Diagrama de Arquitectura
Diagrama lógico de referencia para la estrategia de pruebas.  
Este diagrama representa la arquitectura mínima esperada para planear la automatización, incluso si la implementación final cambia en detalles internos.

```mermaid
flowchart LR
    U[Usuario] --> A[VinilosApp Android]
    A --> P[UI Kotlin
Activities / Fragments / Compose o XML]
    P --> VM[ViewModel / Presentación]
    VM --> R[Repositorio]
    R --> API[Cliente API REST]
    API --> B[Backend Vinilos]
    B --> DB[(Base de datos)]
    R --> C[Cache local / memoria]
    T[Testing Compose] --> P
    APIT[Pruebas API] --> API
```

### 1.6. Diagrama de Contexto
```mermaid
flowchart TB
    V[Usuario visitante] --> App[VinilosApp]
    C[Usuario coleccionista] --> App
    App --> API[API de Vinilos]
    API --> Cat[Datos de álbumes]
    API --> Art[Datos de artistas]
    API --> Col[Datos de coleccionistas]
    API --> Prem[Datos de premios]
```

### 1.7. Modelo de Datos
Modelo lógico de referencia derivado de las historias de usuario.

```mermaid
classDiagram
    class Album {
      +id: Int
      +name: String
      +cover: String
      +releaseDate: Date
      +description: String
      +genre: String
      +recordLabel: String
    }

    class Track {
      +id: Int
      +name: String
      +duration: String
    }

    class Artist {
      +id: Int
      +name: String
      +image: String
      +description: String
      +birthDate: Date
    }

    class Collector {
      +id: Int
      +name: String
      +telephone: String
      +email: String
    }

    class Comment {
      +id: Int
      +description: String
      +rating: Int
    }

    class Musician {
      +id: Int
      +name: String
      +instrument: String
    }

    class Prize {
      +id: Int
      +name: String
      +organization: String
      +description: String
    }

    Album "1" --> "*" Track : contiene
    Album "1" --> "*" Comment : recibe
    Artist "*" --> "*" Album : interpreta
    Artist "*" --> "*" Prize : recibe
    Artist "1" --> "*" Musician : banda / miembros
    Collector "*" --> "*" Album : colecciona
    Collector "*" --> "*" Artist : favoritos
```

### 1.8. Modelo de GUI
Modelo de navegación esperado para las pruebas de interfaz.

```mermaid
flowchart TD
    I[Inicio] --> H[Home]
    H --> LA[Listado de álbumes]
    H --> LAR[Listado de artistas]
    H --> LC[Listado de coleccionistas]

    LA --> DA[Detalle de álbum]
    LAR --> DAR[Detalle de artista]
    LC --> DC[Detalle de coleccionista]

    H --> CA[Crear álbum]
    DA --> AT[Asociar tracks]
    DA --> CO[Comentar álbum]
    DC --> AC[Agregar álbum a coleccionista]
    DC --> AF[Agregar artistas favoritos]
    DAR --> AP[Agregar premio a artista]
    DAR --> AA[Agregar álbum a artista]
    H --> CP[Crear premios]
    DAR --> MB[Agregar músicos a banda]
```

---

## 2. Contexto de la estrategia de pruebas

### 2.1. Objetivos
Todos los objetivos están formulados en infinitivo, son medibles y están alineados con el horizonte de 3 sprints del proyecto.

**OBJ-01. Validar** antes del cierre de cada sprint que las historias comprometidas para la entrega pueden ejecutarse extremo a extremo sin defectos bloqueantes en los dispositivos objetivo.

**OBJ-02. Automatizar** antes del cierre de Sprint 2 un conjunto mínimo de pruebas de humo en Testing Compose para los flujos de navegación y consulta de mayor valor académico y funcional.

**OBJ-03. Verificar** en cada sprint la consistencia entre interfaz móvil y servicios backend mediante pruebas E2E basadas en API para lectura, creación y asociación de entidades.

**OBJ-04. Detectar** regresiones funcionales en menos de 24 horas posteriores a una integración importante ejecutando una suite de humo manual + automatizada.

**OBJ-05. Priorizar** el esfuerzo de pruebas con enfoque basado en riesgo, concentrando mayor cobertura en funcionalidades con dependencias múltiples, operaciones de escritura y navegación crítica.

**OBJ-06. Documentar** hallazgos, evidencia y severidad de defectos dentro del mismo sprint para facilitar corrección, re-prueba y cierre antes de cada entrega quincenal.

### 2.2. Duración de la iteración de pruebas
La estrategia cubre el ciclo completo del proyecto:

- **Duración total:** 3 sprints
- **Duración por sprint:** 2 semanas
- **Duración total estimada:** 6 semanas
- **Jornada académica planeada:** 10 horas por semana por estudiante
- **Capacidad total del equipo:** 40 horas por semana
- **Capacidad total del proyecto:** 240 horas-persona

Para efectos de pruebas, se propone dedicar aproximadamente el **40% del esfuerzo total** a actividades de aseguramiento de calidad:
- **Esfuerzo de pruebas estimado:** 96 horas-persona en todo el proyecto

**Distribución temporal propuesta**
- **Sprint 1:** cobertura base de consulta y navegación
- **Sprint 2:** ampliación a creación, comentarios y favoritos
- **Sprint 3:** relaciones avanzadas entre entidades + regresión completa

> Nota: las fechas exactas deben ajustarse al calendario real del curso.  
> La estrategia está construida para un proyecto que inició en la semana actual y tendrá entregas quincenales.

### 2.3. Presupuesto de pruebas

#### 2.3.1. Recursos Humanos
Equipo de 4 estudiantes con dedicación parcial.

**Estudiante 1 – Líder de pruebas / Automatización UI**
- Responsable de definir suite de humo en Testing Compose
- Mantener convenciones de pruebas, runners, fixtures y evidencias
- Disponibilidad estimada: 10 horas por semana

**Estudiante 2 – Responsable de pruebas API y modelos de datos**
- Diseñar pruebas basadas en API
- Preparar datos de prueba, mocks o semillas
- Validar consistencia entre respuesta API y UI
- Disponibilidad estimada: 10 horas por semana

**Estudiante 3 – Responsable de pruebas manuales E2E y usabilidad**
- Ejecutar escenarios manuales por sprint
- Validar mensajes, navegación, estados vacíos, errores y flujos alternos
- Consolidar evidencia funcional
- Disponibilidad estimada: 10 horas por semana

**Estudiante 4 – Responsable de ambientes, trazabilidad y regresión**
- Configurar emuladores/dispositivos
- Administrar matriz de cobertura HU vs prueba
- Coordinar re-pruebas, smoke de regresión y reporte final
- Disponibilidad estimada: 10 horas por semana

**Experiencia**
Se asume conocimiento básico/intermedio del equipo en:
- Kotlin y Android Studio
- consumo de APIs REST
- pruebas unitarias y uso guiado de Testing Compose
- control de versiones con Git

#### 2.3.2. Recursos Computacionales
Se asume la siguiente infraestructura mínima:

**Equipos**
- 4 computadores portátiles de desarrollo
- Android Studio instalado
- SDKs Android para API 29, 33 o superior
- Gradle y emuladores configurados

**Dispositivos / Emulación**
- Mínimo 2 emuladores Android para ejecución frecuente:
  - Emulador 1: teléfono de gama media, Android 13
  - Emulador 2: teléfono de resolución distinta, Android 14
- Recomendado: al menos 1 dispositivo físico Android para validaciones finales

**Servicios y herramientas**
- Backend de Vinilos disponible en entorno de pruebas o desarrollo
- Herramienta para inspección API: Postman, Bruno o colección equivalente
- JUnit, Testing Compose, AndroidX Test, MockWebServer
- Captura de pantalla y/o grabación para evidencias
- Repositorio Git con rama estable por sprint

**Restricciones**
- Posible ausencia de gran variedad de dispositivos físicos
- Conectividad variable entre frontend móvil y backend académico
- Datos de prueba cambiantes si varios miembros usan el mismo ambiente
- Riesgo de inestabilidad si las pruebas UI dependen de red real sin control de datos

#### 2.3.3. Recursos Económicos para la contratación de servicios/personal
Para el proyecto académico se propone un presupuesto monetario externo de **0**.  
La estrategia depende únicamente de herramientas gratuitas o ya disponibles:

- Android Studio
- Testing Compose
- JUnit
- MockWebServer
- Emuladores Android
- Postman/Bruno
- GitHub/GitLab o repositorio institucional

---

## 2.4. TNT (Técnicas, Niveles y Tipos) de pruebas

En lugar de una tabla, se presenta el catálogo TNT en formato estructurado para facilitar lectura y trazabilidad.

### TNT-01
- **Nivel:** Sistema
- **Tipo:** Funcional
- **Técnica:** Pruebas E2E manuales basadas en historias de usuario y criterios de aceptación
- **Objetivos cubiertos:** OBJ-01, OBJ-05, OBJ-06
- **Aplicación:** validación de navegación, carga de listados, apertura de detalle, creación de datos, asociaciones y comentarios
- **HU foco:** HU01 a HU15 según el sprint

### TNT-02
- **Nivel:** Sistema
- **Tipo:** Regresión funcional
- **Técnica:** Automatización UI con Testing Compose
- **Objetivos cubiertos:** OBJ-02, OBJ-04, OBJ-05
- **Aplicación:** humo de navegación, renderizado de listas, apertura de detalle, validación de campos obligatorios y confirmaciones visuales
- **HU foco inicial:** HU01, HU02, HU03, HU04, HU05, HU06
- **HU foco de ampliación:** HU07, HU09, HU10, HU11

### TNT-03
- **Nivel:** Integración / Sistema
- **Tipo:** E2E basada en API
- **Técnica:** ejecución de flujos extremo a extremo apoyados en llamadas API para preparar, verificar o contrastar datos
- **Objetivos cubiertos:** OBJ-01, OBJ-03, OBJ-04
- **Aplicación:** crear entidad por API, navegar en app y validar visualización; ejecutar acción en app y comprobar resultado por API
- **HU foco:** HU01 a HU15, especialmente operaciones de escritura

### TNT-04
- **Nivel:** Integración
- **Tipo:** Contrato / Consistencia de datos
- **Técnica:** validación de estructura JSON, campos obligatorios, códigos HTTP y relaciones entre entidades
- **Objetivos cubiertos:** OBJ-03, OBJ-05
- **Aplicación:** álbumes, artistas, coleccionistas, tracks, comentarios, premios y relaciones
- **HU foco:** HU01, HU02, HU03, HU04, HU05, HU06, HU07, HU08, HU13, HU14, HU15

### TNT-05
- **Nivel:** Sistema
- **Tipo:** Usabilidad básica y robustez operativa
- **Técnica:** pruebas manuales exploratorias guiadas
- **Objetivos cubiertos:** OBJ-01, OBJ-05, OBJ-06
- **Aplicación:** validación de estados vacíos, mensajes de error, navegación atrás, rotación, reintento ante red lenta, preservación de estado
- **HU foco:** todas las historias visibles para el usuario

### TNT-06
- **Nivel:** Sistema
- **Tipo:** Compatibilidad básica
- **Técnica:** ejecución de humo en al menos dos configuraciones de pantalla/API Android
- **Objetivos cubiertos:** OBJ-01, OBJ-04
- **Aplicación:** detección temprana de fallas de layout, scroll, visibilidad, densidad y tiempos de carga
- **HU foco:** HU01 a HU06 y cualquier HU entregada en el sprint

---

## 2.4.1. Estrategia específica de pruebas E2E manuales
Las pruebas E2E manuales serán la base de aceptación por sprint.  
Cada caso deberá registrar:
- precondiciones,
- datos de entrada,
- pasos,
- resultado esperado,
- resultado observado,
- evidencia,
- severidad si falla.

### Cobertura manual priorizada por sprint

**Sprint 1 – Flujos de consulta**
- HU01 Consultar catálogo de álbumes
- HU02 Consultar información detallada de un álbum
- HU03 Consultar listado de artistas
- HU04 Consultar información detallada de un artista
- HU05 Consultar listado de coleccionistas
- HU06 Consultar información detallada de coleccionista

### Escenarios ejecutados en Sprint 1

Durante el Sprint 1 se ejecutaron escenarios asociados a las siguientes historias de usuario:

- **HU01:** Consultar catálogo de álbumes
- **HU02:** Consultar información detallada de un álbum
- **HU03:** Consultar listado de artistas
- **HU04:** Consultar información detallada de un artista

Estos escenarios corresponden al alcance funcional implementado y validado durante el primer sprint.

**Sprint 2 – Operaciones de contenido**
- HU07 Crear un álbum
- HU08 Asociar tracks con un álbum
- HU09 Comentar un álbum
- HU10 Agregar artistas favoritos
- Regresión de HU01-HU06

**Sprint 3 – Relaciones avanzadas**
- HU11 Agregar álbum a coleccionista
- HU12 Agregar músicos a una banda
- HU13 Crear premios
- HU14 Agregar un premio a un artista
- HU15 Agregar un álbum a un artista
- Regresión completa HU01-HU15

### Casos E2E manuales mínimos propuestos
**M-01.** Navegar listado de álbumes y abrir detalle de un álbum  
**M-02.** Navegar listado de artistas y abrir detalle de un artista  
**M-03.** Navegar listado de coleccionistas y abrir detalle de un coleccionista  
**M-04.** Crear un álbum con datos válidos  
**M-05.** Intentar crear un álbum con datos faltantes y validar mensajes  
**M-06.** Asociar tracks a un álbum existente  
**M-07.** Crear comentario sobre álbum y verificar persistencia  
**M-08.** Agregar artistas favoritos a un coleccionista  
**M-09.** Agregar un álbum a un coleccionista  
**M-10.** Crear premio y luego asignarlo a artista  
**M-11.** Agregar álbum a un artista  
**M-12.** Validar navegación atrás, recarga y preservación visual básica  
**M-13.** Validar comportamiento ante red lenta o error de backend  
**M-14.** Validar listas vacías o ausencia de información opcional  
**M-15.** Validar regresión de rutas principales tras cada integración

---

## 2.4.2. Estrategia específica de pruebas E2E basadas en API
Estas pruebas no reemplazan Testing Compose ni las manuales.  
Su objetivo es validar la consistencia extremo a extremo entre backend y app, y reducir la fragilidad de pruebas exclusivamente visuales.

### Patrones de prueba API + App
**Patrón A. Preparación por API + validación en app**
1. Crear o consultar datos con API
2. Abrir app
3. Navegar a la pantalla correspondiente
4. Verificar que la UI refleja los datos obtenidos

**Patrón B. Acción en app + verificación por API**
1. Ejecutar acción en la app
2. Consultar API
3. Verificar que la entidad o relación quedó persistida correctamente

**Patrón C. Verificación cruzada de consistencia**
1. Leer recurso por API
2. Comparar nombre, cantidad, detalle o asociación contra lo visible en UI
3. Reportar discrepancias de mapeo o serialización

### Casos API-based mínimos propuestos
**A-01.** Consultar álbumes por API y verificar que el listado mostrado coincide en cantidad y nombres clave  
**A-02.** Consultar detalle de álbum por API y verificar campos visibles en la app  
**A-03.** Consultar artistas por API y contrastar listado visible  
**A-04.** Consultar coleccionistas por API y contrastar detalle visible  
**A-05.** Crear álbum por la app y confirmar existencia por API  
**A-06.** Crear comentario por la app y confirmar existencia por API  
**A-07.** Agregar track por la app y confirmar asociación por API  
**A-08.** Crear premio por la app y confirmar persistencia por API  
**A-09.** Asociar premio a artista por la app y confirmar relación por API  
**A-10.** Agregar álbum a artista por la app y verificar asociación por API  
**A-11.** Agregar álbum a coleccionista por la app y verificar relación por API  
**A-12.** Agregar artista favorito por la app y verificar relación por API

### Datos a validar en pruebas API
- códigos HTTP esperados
- tiempos de respuesta aceptables para entorno académico
- campos obligatorios no nulos
- consistencia de IDs
- consistencia entre relaciones
- mensajes de error para peticiones inválidas
- comportamiento ante duplicados si la API aplica reglas de negocio

---

## 2.4.3. Estrategia de automatización con Testing Compose
La automatización se implementará en forma incremental.  
No se recomienda automatizar toda la aplicación desde el inicio porque:
- el proyecto es corto,
- el backend puede cambiar entre sprints,
- y las pruebas UI son más costosas de mantener que las pruebas API.

### Criterios para elegir qué automatizar
Se automatiza primero lo que cumpla una o más de estas condiciones:
- flujo crítico y repetitivo,
- navegación estable,
- alto valor de regresión,
- bajo costo de mantenimiento,
- dependencia razonablemente controlable.

### Suite Testing Compose propuesta por sprint
**Sprint 1**
- E-01 Abrir app y cargar home
- E-02 Navegar a listado de álbumes y abrir detalle
- E-03 Navegar a listado de artistas y abrir detalle
- E-04 Navegar a listado de coleccionistas y abrir detalle

**Sprint 2**
- E-05 Crear álbum con datos válidos
- E-06 Validar campos obligatorios al crear álbum
- E-07 Comentar álbum
- E-08 Agregar artista favorito

**Sprint 3**
- E-09 Agregar álbum a coleccionista
- E-10 Crear premio
- E-11 Agregar premio a artista
- E-12 Agregar álbum a artista

### Buenas prácticas de automatización
- usar Page Object o Screen Object cuando el proyecto lo permita
- evitar `Thread.sleep`; preferir sincronización con Idling Resources si aplica
- desacoplar datos fijos de los test
- reiniciar estado o sembrar datos antes de cada suite importante
- ejecutar la suite de humo en cada integración relevante
- registrar capturas automáticas en fallos

---

## 2.4.4. Criterios de entrada y salida por sprint

### Criterios de entrada
- build instalable disponible
- historias del sprint definidas y priorizadas
- acceso a backend o ambiente de prueba
- datos mínimos de prueba identificados
- emulador o dispositivo configurado
- criterios de aceptación entendidos por el equipo

### Criterios de salida
- 100% de historias comprometidas con al menos una validación funcional
- suite de humo ejecutada
- defectos bloqueantes cerrados o explícitamente aceptados por el equipo
- evidencia consolidada por cada HU probada
- regresión ejecutada sobre historias ya entregadas
- reporte final de resultados preparado para la entrega académica

### Severidad sugerida
- **Bloqueante:** impide completar la historia o abrir la app
- **Alta:** flujo principal falla pero existe acceso parcial
- **Media:** falla en flujo alterno, mensajes o persistencia secundaria
- **Baja:** defecto visual menor o inconsistencia no crítica

---

## 2.5. Distribución de Esfuerzo

### 2.5.1. Patrón de distribución propuesto
Se propone una distribución **basada en riesgo** y **alineada con una pirámide de pruebas adaptada a móvil**:

- **45%** pruebas E2E basadas en API y consistencia de datos
- **30%** pruebas UI automatizadas con Testing Compose
- **25%** pruebas E2E manuales y exploratorias

### Justificación
Este patrón evita un anti-patrón común en aplicaciones móviles: depender demasiado de pruebas UI frágiles.  
La app se validará desde tres frentes:
1. **API** para asegurar datos y relaciones,
2. **Testing Compose** para humo/regresión de interfaz,
3. **Manual** para aceptación real, usabilidad y hallazgos no previstos.

---

## 2.5.2. Planeación por sprint

### Sprint 1 – Fundaciones de calidad
**Objetivo del sprint**
Probar la navegación y consulta de información base de la app.

**Historias foco**
HU01, HU02, HU03, HU04, HU05, HU06

**Actividades**
- definir matriz HU vs casos
- preparar datos de consulta
- ejecutar E2E manual de lectura
- automatizar humo inicial en Testing Compose
- validar consistencia de listados y detalles con API
- establecer formato de evidencias y reporte de defectos

**Esfuerzo sugerido**
- 14 h pruebas manuales
- 10 h automatización Testing Compose
- 8 h pruebas API
- 8 h ambientes, evidencia y gestión
- **Total sprint:** 40 horas

### Sprint 2 – Escritura y actualización de contenido
**Objetivo del sprint**
Probar operaciones de creación, comentarios, favoritos y asociaciones simples.

**Historias foco**
HU07, HU08, HU09, HU10 + regresión HU01-HU06

**Actividades**
- diseñar casos positivos y negativos de creación
- ampliar smoke de Testing Compose
- validar persistencia por API
- ejecutar regresión de navegación y detalle
- revisar mensajes de error y validaciones de formulario

**Esfuerzo sugerido**
- 10 h pruebas manuales
- 12 h automatización Testing Compose
- 12 h pruebas API
- 6 h retrabajo, re-prueba y reporte
- **Total sprint:** 40 horas

### Sprint 3 – Relaciones complejas y cierre
**Objetivo del sprint**
Probar relaciones avanzadas y ejecutar regresión completa antes de la entrega final.

**Historias foco**
HU11, HU12, HU13, HU14, HU15 + regresión total

**Actividades**
- validar relaciones entre entidades
- probar operaciones encadenadas
- ampliar automatización a flujos finales
- consolidar evidencia final
- ejecutar regresión completa manual + Testing Compose + API
- cerrar defectos críticos y preparar reporte final

**Esfuerzo sugerido**
- 8 h pruebas manuales
- 10 h automatización Testing Compose
- 14 h pruebas API
- 8 h consolidación, métricas y cierre
- **Total sprint:** 40 horas

---

## 2.5.3. Distribución de trabajo entre los 4 estudiantes

### Estudiante 1
- Diseñar framework base de Testing Compose
- Implementar smoke suite
- Mantener runners y utilidades comunes
- Apoyar regresión automatizada

### Estudiante 2
- Preparar colección API
- Diseñar validaciones de contrato
- Ejecutar verificación cruzada app/API
- Gestionar datos semilla o mocks

### Estudiante 3
- Diseñar y ejecutar casos manuales E2E
- Documentar evidencia
- Validar usabilidad, mensajes y comportamiento visible
- Ejecutar exploratorias por sprint

### Estudiante 4
- Preparar emuladores/dispositivo
- Mantener trazabilidad HU-caso-defecto
- Consolidar reporte de avance
- Coordinar re-pruebas y criterios de salida

### Actividades que sí requieren trabajo grupal
- definición de historias comprometidas del sprint
- revisión de criterios de aceptación
- triage de defectos bloqueantes y de alta severidad
- decisión de salida de sprint
- demo interna previa a entrega

### Actividades que pueden hacerse de forma independiente
- automatización Testing Compose
- ejecución de colección API
- ejecución de casos manuales ya definidos
- captura de evidencia
- actualización de matriz de cobertura
- consolidación de resultados parciales

---

## 2.5.4. Cronograma resumido de 6 semanas

### Semana 1
- revisar historias del Sprint 1
- definir ambiente y datos
- diseñar casos de prueba HU01-HU06
- automatizar primeros flujos de humo

### Semana 2
- ejecutar pruebas Sprint 1
- corregir defectos
- re-probar
- entregar evidencia de Sprint 1

### Semana 3
- diseñar y preparar pruebas HU07-HU10
- ampliar colección API
- ampliar suite Testing Compose

### Semana 4
- ejecutar pruebas Sprint 2
- validar persistencia y mensajes de error
- re-probar y cerrar defectos del sprint
- entregar evidencia de Sprint 2

### Semana 5
- diseñar pruebas HU11-HU15
- preparar relaciones y datos complejos
- ampliar regresión final

### Semana 6
- ejecutar regresión total
- consolidar resultados finales
- documentar defectos residuales
- preparar entrega final de calidad del proyecto

---

## 2.5.5. Métricas mínimas a reportar
Para cada sprint se recomienda reportar al menos:

- número de casos planeados
- número de casos ejecutados
- porcentaje de casos aprobados
- defectos por severidad
- defectos reabiertos
- historias cubiertas por pruebas manuales
- historias cubiertas por Testing Compose
- historias cubiertas por pruebas API
- tiempo de ejecución de la suite de humo
- porcentaje de regresión pasada antes de entrega

---

## 2.5.6. Riesgos de pruebas y mitigaciones

### Riesgo R1. Backend inestable o no disponible
**Mitigación:** priorizar pruebas con datos ya existentes, usar mocks cuando sea viable y separar claramente fallas de app vs fallas de servicio.

### Riesgo R2. Datos de prueba contaminados por varios integrantes
**Mitigación:** definir prefijos únicos por estudiante, ambientes semilla y limpieza controlada de datos.

### Riesgo R3. Fragilidad de pruebas Testing Compose por asincronía
**Mitigación:** usar sincronización controlada, limitar automatización a humo/regresión estable y evitar esperas fijas.

### Riesgo R4. Poco tiempo al final de cada sprint
**Mitigación:** ejecutar pruebas desde la primera semana, no dejar regresión para el último día y cerrar alcance por prioridad.

### Riesgo R5. Cobertura superficial de HU complejas
**Mitigación:** exigir para cada HU entregada al menos un caso positivo, un caso negativo o alterno, y una evidencia verificable.

---

## 3. Criterio de cobertura propuesto por historia de usuario

### Sprint 1
- **HU01:** 1 prueba manual + 1 validación API + 1 prueba Testing Compose
- **HU02:** 1 prueba manual + 1 validación API + 1 prueba Testing Compose
- **HU03:** 1 prueba manual + 1 validación API + 1 prueba Testing Compose
- **HU04:** 1 prueba manual + 1 validación API + 1 prueba Testing Compose
- **HU05:** 1 prueba manual + 1 validación API + 1 prueba Testing Compose
- **HU06:** 1 prueba manual + 1 validación API + 1 prueba Testing Compose

### Sprint 2
- **HU07:** 1 caso positivo + 1 caso negativo + 1 verificación API + automatización si el flujo está estable
- **HU08:** 1 caso positivo + 1 verificación API
- **HU09:** 1 caso positivo + 1 verificación API + automatización recomendada
- **HU10:** 1 caso positivo + 1 verificación API + humo de regresión

### Sprint 3
- **HU11:** 1 caso positivo + 1 verificación API + regresión
- **HU12:** 1 caso positivo + 1 verificación API
- **HU13:** 1 caso positivo + 1 caso negativo + 1 verificación API
- **HU14:** 1 caso positivo + 1 verificación API + regresión
- **HU15:** 1 caso positivo + 1 verificación API + automatización si el tiempo alcanza

---

## 4. Herramientas propuestas

- **Android Studio** para desarrollo y ejecución de pruebas
- **Testing Compose** para automatización UI
- **JUnit4 / AndroidX Test** para soporte de ejecución
- **MockWebServer** para pruebas controladas cuando sea necesario desacoplar la red
- **Postman o Bruno** para validación API
- **Git** para control de versiones
- **Gestor de incidencias simple**: tablero del curso, Issues o documento compartido
- **Documento de evidencias**: capturas, videos cortos y resultados por sprint

---

## 5. Entregables de pruebas por sprint

### Entregable Sprint 1
- estrategia de pruebas aprobada
- matriz HU vs casos
- primeros casos manuales
- suite smoke Testing Compose base
- colección API inicial
- reporte de defectos y evidencias

### Entregable Sprint 2
- ampliación de casos
- cobertura de creación/comentarios/favoritos
- regresión Sprint 1
- reporte de métricas intermedias
- evidencias actualizadas

### Entregable Sprint 3
- cobertura de relaciones avanzadas
- regresión completa
- consolidado de defectos
- métricas finales
- conclusión de calidad del producto

---

## 6. Conclusión
La estrategia propuesta busca ser **realista para un equipo académico de 4 estudiantes**, pero al mismo tiempo lo suficientemente **robusta** para detectar defectos funcionales, inconsistencias entre interfaz y backend, y regresiones entre entregas quincenales.

El enfoque recomendado combina:
- **pruebas E2E manuales** para aceptación y hallazgos visibles,
- **pruebas E2E basadas en API** para verificar persistencia y consistencia,
- y **automatización con Testing Compose** para asegurar humo y regresión estable en Android.

Con este esquema, el equipo puede repartir trabajo de forma paralela, generar evidencia clara por sprint y llegar al cierre del proyecto con una base objetiva de calidad.

---
