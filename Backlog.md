# Sprint Inception - Backlog de Producto

## Objetivo
Definir el backlog de producto con base en las historias de usuario **HU01 – HU08**, incluyendo:

- tareas asociadas a cada historia
- estimación en puntos
- asignación a los 3 sprints de desarrollo
- estructura para su gestión en GitHub mediante milestones, labels, project board e issues

## Supuestos de planeación

- Se usa estimación en **story points** con escala Fibonacci: **3, 5, 8**
- La planificación se distribuye en **3 sprints**
- Se prioriza primero la consulta de información, luego el detalle y finalmente las funcionalidades transaccionales
- Se usará **GitHub Issues** para crear una tarea por issue, **GitHub Milestones** para agrupar por sprint y **GitHub Projects** para gestionar el tablero

---

## Backlog general

| Id | Nombre | Resumen | Puntos | Prioridad | Sprint |
|---|---|---|---:|---|---|
| HU01 | Consultar catálogo de álbumes | Como usuario visitante quiero navegar el catálogo de álbumes para escoger los que más me interesan | 3 | Alta | Sprint 1 |
| HU02 | Consultar la información detallada de un álbum | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él | 5 | Alta | Sprint 1 |
| HU03 | Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan | 3 | Alta | Sprint 1 |
| HU04 | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él | 5 | Alta | Sprint 2 |
| HU05 | Consultar el listado de coleccionistas | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese | 3 | Media | Sprint 2 |
| HU06 | Consultar la información detallada de un coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales | 5 | Media | Sprint 2 |
| HU07 | Crear un álbum | Como coleccionista quiero agregar un álbum al listado | 8 | Alta | Sprint 3 |
| HU08 | Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo | 5 | Alta | Sprint 3 |

**Total puntos del backlog: 37**

---

## Planeación por sprint

| Sprint | Historias asignadas | Total puntos | Objetivo |
|---|---|---:|---|
| Sprint 1 | HU01, HU02, HU03 | 11 | Habilitar la navegación base del catálogo y la consulta de artistas |
| Sprint 2 | HU04, HU05, HU06 | 13 | Completar la consulta detallada de artistas y coleccionistas |
| Sprint 3 | HU07, HU08 | 13 | Implementar funcionalidades transaccionales para creación y actualización del catálogo |

---

## Tareas por historia de usuario

### HU01 - Consultar catálogo de álbumes
**Puntos:** 3  
**Sprint:** Sprint 1

**Tareas**
1. Diseñar la vista de catálogo de álbumes  
2. Implementar consumo del servicio de listado de álbumes  
3. Implementar interfaz de catálogo en frontend  
4. Integrar vista y servicio de listado  
5. Ejecutar pruebas funcionales de consulta de catálogo  

---

### HU02 - Consultar la información detallada de un álbum
**Puntos:** 5  
**Sprint:** Sprint 1

**Tareas**
1. Diseñar la vista de detalle de álbum  
2. Implementar consumo del servicio de detalle de álbum  
3. Implementar interfaz de detalle de álbum  
4. Integrar navegación catálogo → detalle  
5. Ejecutar pruebas funcionales de detalle de álbum  

---

### HU03 - Consultar el listado de artistas
**Puntos:** 3  
**Sprint:** Sprint 1

**Tareas**
1. Diseñar la vista de listado de artistas  
2. Implementar consumo del servicio de listado de artistas  
3. Implementar interfaz de listado de artistas  
4. Integrar vista y servicio de artistas  
5. Ejecutar pruebas funcionales del listado de artistas  

---

### HU04 - Consultar la información detallada de un artista
**Puntos:** 5  
**Sprint:** Sprint 2

**Tareas**
1. Diseñar la vista de detalle de artista  
2. Implementar consumo del servicio de detalle de artista  
3. Implementar interfaz de detalle de artista  
4. Integrar navegación listado → detalle de artista  
5. Ejecutar pruebas funcionales del detalle de artista  

---

### HU05 - Consultar el listado de coleccionistas
**Puntos:** 3  
**Sprint:** Sprint 2

**Tareas**
1. Diseñar la vista de listado de coleccionistas  
2. Implementar consumo del servicio de listado de coleccionistas  
3. Implementar interfaz de listado de coleccionistas  
4. Integrar vista y servicio de coleccionistas  
5. Ejecutar pruebas funcionales del listado de coleccionistas  

---

### HU06 - Consultar la información detallada de un coleccionista
**Puntos:** 5  
**Sprint:** Sprint 2

**Tareas**
1. Diseñar la vista de detalle de coleccionista  
2. Implementar consumo del servicio de detalle de coleccionista  
3. Implementar interfaz de detalle de coleccionista  
4. Integrar navegación listado → detalle de coleccionista  
5. Ejecutar pruebas funcionales del detalle de coleccionista  

---

### HU07 - Crear un álbum
**Puntos:** 8  
**Sprint:** Sprint 3

**Tareas**
1. Diseñar formulario de creación de álbum  
2. Implementar validaciones y reglas de negocio  
3. Implementar consumo del servicio para crear álbum  
4. Integrar formulario con backend y actualización de catálogo  
5. Ejecutar pruebas funcionales de creación de álbum  

---

### HU08 - Asociar tracks con un álbum
**Puntos:** 5  
**Sprint:** Sprint 3

**Tareas**
1. Diseñar interfaz para asociar tracks  
2. Implementar validaciones y reglas de negocio de tracks  
3. Implementar consumo del servicio para asociar tracks  
4. Integrar asociación de tracks con detalle de álbum  
5. Ejecutar pruebas funcionales de asociación de tracks  

---

## Priorización del backlog

| Prioridad | Historias |
|---|---|
| Alta | HU01, HU02, HU03, HU04, HU07, HU08 |
| Media | HU05, HU06 |

**Criterio de priorización:**  
Primero se priorizan las funcionalidades de consulta y navegación para habilitar la experiencia base del usuario visitante. Posteriormente se desarrollan las funcionalidades transaccionales del coleccionista, ya que dependen de la correcta visualización y administración previa del catálogo.

---

## Gestión en GitHub

### Milestones
Se crearán los siguientes milestones en el repositorio:

- **Sprint 1**
- **Sprint 2**
- **Sprint 3**

### Labels
Se utilizarán etiquetas para clasificar los issues por historia de usuario, tipo de trabajo y prioridad.

**Por historia de usuario**
- `HU01`
- `HU02`
- `HU03`
- `HU04`
- `HU05`
- `HU06`
- `HU07`
- `HU08`

**Por tipo de trabajo**
- `diseno`
- `frontend`
- `backend`
- `integracion`
- `testing`
- `documentacion`

**Por prioridad**
- `prioridad-alta`
- `prioridad-media`
- `prioridad-baja`

### Tablero del proyecto
El tablero del proyecto en GitHub Projects tendrá como mínimo las siguientes columnas:

- **ToDo**
- **Diseño**
- **Implementación**
- **Integración**
- **Pruebas**
- **Done**

### Issues
Se creará un issue por cada tarea identificada en el backlog.  
Cada issue deberá contar con:

- título de la tarea
- historia de usuario asociada
- milestone correspondiente
- labels correspondientes
- responsable asignado
- ubicación inicial en la columna **ToDo** del tablero

---