# Sprint Inception - Backlog de Producto

## Objetivo
Definir el backlog de producto a partir de las historias de usuario **HU01 – HU08**, incluyendo:
- Tareas asociadas a cada historia
- Estimación en puntos de historia
- Asignación por sprint de desarrollo

## Supuestos de planeación
- La estimación se realizó con **story points en escala Fibonacci**: 3, 5, 8.
- Se asume una **capacidad promedio de 8 puntos por sprint**.
- Se asume que los servicios base y el acceso al rol **coleccionista** ya existen o pueden ser simulados para las historias HU07 y HU08.
- Las historias se organizaron respetando dependencias funcionales: primero consultas, luego detalle, y después creación/actualización.

---

## Backlog general

| Id | Nombre | Resumen | Puntos | Sprint |
|---|---|---|---:|---|
| HU01 | Consultar catálogo de álbumes | Como usuario visitante quiero navegar el catálogo de álbumes para escoger los que más me interesan | 3 | Sprint 1 |
| HU02 | Consultar la información detallada de un álbum | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él | 5 | Sprint 1 |
| HU03 | Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan | 3 | Sprint 2 |
| HU04 | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él | 5 | Sprint 2 |
| HU05 | Consultar el listado de coleccionistas | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese | 3 | Sprint 3 |
| HU06 | Consultar la información detallada de un coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales | 5 | Sprint 3 |
| HU07 | Crear un álbum | Como coleccionista quiero agregar un álbum al listado | 8 | Sprint 4 |
| HU08 | Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo | 8 | Sprint 5 |

**Total de puntos del backlog: 40**

---

## Planeación por sprint

| Sprint | Historias asignadas | Total puntos | Objetivo del sprint |
|---|---|---:|---|
| Sprint 1 | HU01, HU02 | 8 | Habilitar la consulta del catálogo y el detalle de álbumes |
| Sprint 2 | HU03, HU04 | 8 | Habilitar la consulta del listado y detalle de artistas |
| Sprint 3 | HU05, HU06 | 8 | Habilitar la consulta del listado y detalle de coleccionistas |
| Sprint 4 | HU07 | 8 | Permitir la creación de nuevos álbumes |
| Sprint 5 | HU08 | 8 | Permitir la asociación de tracks a un álbum existente |

---

## Desglose de tareas por historia de usuario

### HU01 - Consultar catálogo de álbumes
**Puntos:** 3  
**Sprint:** Sprint 1

**Tareas**
1. Definir la estructura de datos requerida para listar álbumes.
2. Implementar el consumo del servicio de consulta de álbumes.
3. Construir la vista del catálogo de álbumes.
4. Implementar navegación desde el catálogo hacia el detalle del álbum.
5. Realizar pruebas funcionales de visualización y navegación.

---

### HU02 - Consultar la información detallada de un álbum
**Puntos:** 5  
**Sprint:** Sprint 1

**Tareas**
1. Definir la estructura de datos requerida para el detalle del álbum.
2. Implementar el consumo del servicio de detalle de álbum.
3. Construir la vista de detalle del álbum.
4. Mostrar los metadatos del álbum y su información asociada.
5. Validar el manejo de errores cuando el álbum no exista o falle la consulta.
6. Realizar pruebas funcionales del flujo catálogo → detalle.

---

### HU03 - Consultar el listado de artistas
**Puntos:** 3  
**Sprint:** Sprint 2

**Tareas**
1. Definir la estructura de datos requerida para listar artistas.
2. Implementar el consumo del servicio de consulta de artistas.
3. Construir la vista del listado de artistas.
4. Implementar navegación hacia el detalle del artista.
5. Realizar pruebas funcionales de visualización y navegación.

---

### HU04 - Consultar la información detallada de un artista
**Puntos:** 5  
**Sprint:** Sprint 2

**Tareas**
1. Definir la estructura de datos requerida para el detalle del artista.
2. Implementar el consumo del servicio de detalle de artista.
3. Construir la vista de detalle del artista.
4. Mostrar la información relevante del artista y sus elementos asociados.
5. Validar el manejo de errores de consulta.
6. Realizar pruebas funcionales del flujo listado → detalle.

---

### HU05 - Consultar el listado de coleccionistas
**Puntos:** 3  
**Sprint:** Sprint 3

**Tareas**
1. Definir la estructura de datos requerida para listar coleccionistas.
2. Implementar el consumo del servicio de consulta de coleccionistas.
3. Construir la vista del listado de coleccionistas.
4. Implementar navegación hacia el detalle del coleccionista.
5. Realizar pruebas funcionales de visualización y navegación.

---

### HU06 - Consultar la información detallada de un coleccionista
**Puntos:** 5  
**Sprint:** Sprint 3

**Tareas**
1. Definir la estructura de datos requerida para el detalle del coleccionista.
2. Implementar el consumo del servicio de detalle de coleccionista.
3. Construir la vista de detalle del coleccionista.
4. Mostrar gustos musicales e información asociada del coleccionista.
5. Validar el manejo de errores de consulta.
6. Realizar pruebas funcionales del flujo listado → detalle.

---

### HU07 - Crear un álbum
**Puntos:** 8  
**Sprint:** Sprint 4

**Tareas**
1. Definir los campos y reglas de negocio para la creación de álbumes.
2. Diseñar e implementar el formulario de creación de álbum.
3. Implementar validaciones de campos obligatorios y formato.
4. Implementar el consumo del servicio de creación de álbum.
5. Mostrar mensajes de confirmación o error al usuario.
6. Actualizar el catálogo para reflejar el nuevo álbum creado.
7. Realizar pruebas funcionales de creación y validaciones.

---

### HU08 - Asociar tracks con un álbum
**Puntos:** 8  
**Sprint:** Sprint 5

**Tareas**
1. Definir las reglas de negocio para asociar tracks a un álbum.
2. Diseñar e implementar la interfaz para agregar tracks a un álbum.
3. Implementar validaciones de datos de los tracks.
4. Implementar el consumo del servicio para registrar tracks asociados al álbum.
5. Refrescar la información del álbum luego de la asociación.
6. Validar mensajes de éxito y manejo de errores.
7. Realizar pruebas funcionales del flujo de asociación de tracks.

---

## Priorización del backlog

| Prioridad | Historias |
|---|---|
| Alta | HU01, HU02, HU03, HU04 |
| Media | HU05, HU06 |
| Alta | HU07, HU08 |

**Criterio de priorización:**  
Primero se priorizan las funcionalidades de consulta y navegación para habilitar la experiencia base del usuario visitante. Posteriormente se desarrollan las funcionalidades transaccionales del coleccionista, ya que dependen de la correcta visualización y administración previa del catálogo.

---
