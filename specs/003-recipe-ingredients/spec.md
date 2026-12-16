# Feature Specification: Recipe Ingredients

**Feature Branch**: `003-recipe-ingredients`

**Created**: 2026-12-16

**Status**: Draft

**Input**: User description: "quiero especificar los ingredientes para hacer las recetas"

## Clarifications

### Session 2026-12-16

- Q: ¿Quién puede modificar los ingredientes de una receta? → A: Los administradores y los usuarios que crearon la receta pueden añadir, editar o retirar sus ingredientes.
- Q: ¿Qué debe ocurrir si el mismo producto se añade dos veces a una receta? → A: Se permiten líneas duplicadas y las cantidades se suman automáticamente al mostrar el total del ingrediente.
- Q: ¿Qué debe ocurrir cuando dos personas editan simultáneamente los ingredientes de la misma receta? → A: Se muestra un conflicto y se exige recargar la receta antes de volver a guardar.
- Q: ¿Quién puede consultar los ingredientes de una receta? → A: Solo los usuarios autenticados pueden consultar los ingredientes.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Asociar ingredientes a una receta (Priority: P1)

Un administrador configura los ingredientes necesarios de una receta seleccionando productos del catálogo e indicando la cantidad y unidad de cada uno.

**Why this priority**: Los ingredientes son los datos centrales que describen cómo preparar una receta y permiten reutilizar el catálogo.

**Independent Test**: Puede probarse creando una receta, añadiendo varios ingredientes y comprobando que conserva cada producto con su cantidad y unidad.

**Acceptance Scenarios**:

1. **Given** existe una receta y un producto activo en el catálogo, **When** el administrador añade el producto como ingrediente con una cantidad positiva y una unidad admitida, **Then** la receta muestra el ingrediente con esos datos.
2. **Given** una receta contiene ingredientes, **When** el administrador consulta la receta, **Then** puede identificar el nombre, cantidad y unidad de cada ingrediente.
3. **Given** una receta tiene varios ingredientes, **When** se muestra el detalle de la receta, **Then** todos los ingredientes aparecen asociados a esa misma receta.

---

### User Story 2 - Mantener los ingredientes de una receta (Priority: P1)

Un administrador actualiza o elimina ingredientes de una receta antes de mantener publicada su definición final.

**Why this priority**: Permite corregir cantidades, unidades o productos sin crear una receta duplicada.

**Independent Test**: Puede probarse modificando la cantidad o unidad de un ingrediente y retirando otro, verificando que una consulta posterior refleja únicamente el estado vigente.

**Acceptance Scenarios**:

1. **Given** un ingrediente existe en una receta, **When** el administrador cambia su cantidad o unidad por valores válidos, **Then** la receta conserva los datos actualizados.
2. **Given** un ingrediente ya no forma parte de una receta, **When** el administrador lo elimina, **Then** deja de aparecer en consultas posteriores de esa receta.
3. **Given** el administrador actualiza varios ingredientes, **When** finaliza la edición, **Then** la receta muestra el conjunto completo y vigente sin modificaciones parciales ajenas.

---

### User Story 3 - Validar ingredientes incompletos o incorrectos (Priority: P2)

Un administrador recibe una indicación clara cuando un ingrediente no tiene producto, cantidad o unidad válida.

**Why this priority**: Las validaciones evitan recetas incompletas o cantidades imposibles de utilizar.

**Independent Test**: Puede probarse intentando guardar ingredientes vacíos, cantidades cero o negativas y unidades incompatibles y comprobando que no se crean datos inválidos.

**Acceptance Scenarios**:

1. **Given** el administrador intenta guardar un ingrediente sin producto, **When** confirma la operación, **Then** el sistema rechaza el dato y señala el producto como obligatorio.
2. **Given** el administrador introduce una cantidad cero o negativa, **When** confirma el ingrediente, **Then** el sistema rechaza la cantidad y conserva el estado anterior.
3. **Given** el administrador selecciona una unidad no admitida por el producto, **When** guarda el ingrediente, **Then** el sistema rechaza la unidad y muestra las opciones válidas.

---

### Edge Cases

- ¿Qué sucede si una receta aún no tiene ingredientes? El sistema muestra que no existen ingredientes y permite continuar su configuración.
- ¿Qué sucede si se desactiva un producto ya usado por una receta? La receta conserva el ingrediente histórico y no permite añadirlo a nuevas recetas.
- ¿Qué sucede si dos líneas usan el mismo producto en una receta? El sistema permite ambas líneas y muestra su suma automática por unidad, sin generar cantidades por unidad incompatibles.
- ¿Qué sucede si se elimina un ingrediente durante una edición fallida? El sistema conserva el contenido anterior hasta confirmar la operación completa.
- ¿Qué sucede si dos administradores o creadores modifican la misma receta a la vez? El sistema detecta el conflicto, impide sobrescribir la versión anterior y exige recargar antes de guardar.
- ¿Qué sucede si la unidad o cantidad se modifica después de publicar la receta? La receta publicada muestra los datos actualizados únicamente cuando los cambios se confirman.
- ¿Qué sucede si el usuario consulta una receta que no existe? El sistema informa que la receta no está disponible.
- ¿Qué sucede si un usuario no autenticado intenta consultar ingredientes? El sistema exige iniciar sesión y no muestra contenido protegido.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Los administradores MUST poder seleccionar productos activos del catálogo como ingredientes de una receta.
- **FR-002**: Cada ingrediente MUST estar asociado a una única receta y a un producto del catálogo.
- **FR-003**: Cada ingrediente MUST incluir una cantidad mayor que cero.
- **FR-004**: Cada ingrediente MUST incluir una unidad admitida por el producto seleccionado.
- **FR-005**: Los usuarios autenticados autorizados MUST poder consultar todos los ingredientes de una receta con nombre, cantidad y unidad.
- **FR-006**: Los administradores MUST poder añadir ingredientes a una receta.
- **FR-007**: Los administradores MUST poder modificar la cantidad o unidad de un ingrediente existente.
- **FR-008**: Los administradores MUST poder retirar un ingrediente de una receta.
- **FR-009**: El sistema MUST impedir guardar ingredientes sin producto, sin cantidad positiva o sin unidad válida.
- **FR-010**: El sistema MUST impedir asociar como nuevo ingrediente un producto que esté inactivo en el catálogo.
- **FR-011**: Una receta sin ingredientes MUST poder mostrarse claramente como incompleta o sin ingredientes configurados.
- **FR-012**: Los cambios confirmados en ingredientes MUST mantenerse visibles en consultas posteriores.
- **FR-013**: Los cambios fallidos o incompletos MUST no modificar parcialmente los ingredientes guardados.
- **FR-014**: Las referencias históricas MUST mantenerse cuando un producto usado como ingrediente se desactiva.
- **FR-015**: Solo los administradores autorizados y los usuarios que crearon la receta MUST poder añadir, actualizar o retirar sus ingredientes.
- **FR-016**: Los usuarios consumidores MUST no poder modificar los ingredientes de una receta.
- **FR-017**: Las líneas duplicadas del mismo producto MUST mantenerse como entradas independientes y MUST sumarse automáticamente al mostrar el total por unidad compatible.
- **FR-018**: Si una edición usa una versión anterior a la última confirmada de la receta, el sistema MUST rechazar el guardado y MUST solicitar recargar antes de reintentar.

### Key Entities *(include if feature involves data)*

- **Receta**: Contenido que agrupa nombre, descripción y lista de ingredientes.
- **Ingrediente de receta**: Asociación entre una receta y un producto, con cantidad y unidad.
- **Producto**: Elemento del catálogo reutilizable como ingrediente.
- **Unidad de medida**: Forma válida de expresar la cantidad de un ingrediente.
- **Usuario administrador**: Persona autorizada para configurar los ingredientes de una receta.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Al menos el 95 % de las recetas disponibles muestran todos sus ingredientes con nombre, cantidad y unidad en una única consulta.
- **SC-002**: El 100 % de las asociaciones nuevas rechazan productos inactivos, cantidades menores o iguales a cero y unidades no admitidas.
- **SC-003**: Al menos el 95 % de los administradores pueden completar la configuración de cinco ingredientes en menos de cinco minutos.
- **SC-004**: El 100 % de los cambios confirmados en ingredientes permanecen visibles en consultas posteriores.
- **SC-005**: El 100 % de los intentos de modificar ingredientes por usuarios consumidores se deniegan.
- **SC-006**: El 100 % de las recetas existentes conservan sus referencias históricas si un producto asociado se desactiva.
- **SC-007**: Al menos el 90 % de los usuarios identifican sin ayuda la cantidad y unidad necesarias de cada ingrediente en su primera consulta.

## Assumptions

- Existe un catálogo de productos activo y en uso para reutilizar los ingredientes.
- Las cantidades se expresan como números positivos junto con una unidad admitida por el producto.
- Las recetas se pueden configurar aunque todavía no tengan ingredientes, pero esa condición debe indicarse claramente.
- Los nombres de los ingredientes provienen de los productos del catálogo y no se crean como texto libre.
- La autenticación y los roles distinguen administradores de usuarios consumidores.
- Los productos desactivados conservan las asociaciones históricas de las recetas existentes.
