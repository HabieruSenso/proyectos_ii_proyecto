# Feature Specification: Recipe Shopping Lists

**Feature Branch**: `001-recipe-shopping-list`

**Created**: 2026-12-09

**Status**: Draft

**Input**: User description: "Los usuarios pueden consultar recetas de cocina. Cada receta contiene un nombre, una descripción y una lista de ingredientes con sus cantidades y unidades. Los usuarios pueden consultar los ingredientes de cada receta y generar automáticamente una lista de la compra que incluya todos los ingredientes necesarios. Los usuarios pueden consultar sus listas y marcar los productos como comprados o pendientes. Cada lista debe estar asociada al usuario que la ha generado."

## Clarifications

### Session 2026-12-09

- Q: ¿Quién puede consultar las recetas y administrar las listas de la compra? → A: Los usuarios consultan recetas de ejemplo y gestionan sus propias listas; la administración de recetas queda fuera de alcance.

### Session 2026-12-16

- Q: ¿Confirmas que la gestión de recetas por administradores queda fuera de esta funcionalidad, se conserva FR-017 y se incluyen recetas de ejemplo? → A: Sí; se retira FR-016, se conserva FR-017 y se incluyen recetas de ejemplo.
- Q: Dado que en el repositorio no hay código de aplicación ni autenticación existente, ¿incluimos en esta funcionalidad inicio de sesión con sesión y usuarios de prueba? → A: Sí; incluir inicio de sesión con sesión y usuarios de prueba.
- Q: ¿La consulta de recetas de ejemplo debe estar disponible sin iniciar sesión, o solo después del login? → A: Las recetas son públicas; se requiere iniciar sesión para crear o consultar listas.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Consultar una receta (Priority: P1)

Un usuario consulta una receta para revisar su nombre, descripción e ingredientes con sus cantidades y unidades.

**Why this priority**: Consultar las recetas y sus ingredientes es el punto de entrada principal de la funcionalidad.

**Independent Test**: Puede probarse mostrando una receta completa y verificando que nombre, descripción e ingredientes son visibles.

**Acceptance Scenarios**:

1. **Given** existe una receta publicada y el visitante no ha iniciado sesión, **When** abre la receta, **Then** el sistema muestra su nombre, descripción y todos sus ingredientes.
2. **Given** no existe una receta con el identificador solicitado, **When** el usuario intenta abrirla, **Then** el sistema informa que la receta no está disponible.

---

### User Story 2 - Generar una lista de la compra (Priority: P1)

Un usuario genera una lista de la compra a partir de una receta y recibe todos sus ingredientes con las cantidades y unidades indicadas.

**Why this priority**: La generación automática de la lista transforma los datos de la receta en una acción útil para el usuario.

**Independent Test**: Puede probarse creando una lista desde una receta y comprobando que incluye cada ingrediente necesario.

**Acceptance Scenarios**:

1. **Given** el usuario consulta una receta con ingredientes, **When** solicita generar una lista de la compra, **Then** el sistema crea una lista asociada al usuario con un producto por cada ingrediente de la receta.
2. **Given** el usuario genera una lista, **When** consulta sus listas, **Then** puede identificar la lista recién creada y todos sus productos.

---

### User Story 3 - Gestionar el estado de compra (Priority: P2)

Un usuario consulta sus listas y marca cada producto como comprado o pendiente.

**Why this priority**: Permite llevar el progreso de la compra sin volver a crear o perder la lista.

**Independent Test**: Puede probarse cambiando el estado de un producto y verificando que el estado permanece pendiente o comprado en la consulta posterior.

**Acceptance Scenarios**:

1. **Given** existe un producto pendiente en una lista del usuario, **When** el usuario lo marca como comprado, **Then** el producto pasa a estado comprado.
2. **Given** existe un producto comprado en una lista del usuario, **When** el usuario lo marca como pendiente, **Then** el producto pasa a estado pendiente.
3. **Given** el usuario consulta una lista, **When** se muestran sus productos, **Then** cada producto indica claramente si está comprado o pendiente.

---

### Edge Cases

- ¿Qué sucede si una receta no tiene ingredientes? El sistema genera una lista vacía y informa claramente que no hay productos que añadir.
- ¿Qué sucede si un ingrediente tiene una cantidad cero o negativa? El sistema rechaza el dato y no genera el producto asociado.
- ¿Qué sucede si dos líneas de ingredientes representan el mismo producto? El sistema conserva una línea por cada ingrediente de la receta y evita añadir productos sin correspondencia en la receta.
- ¿Qué sucede si el usuario intenta consultar o modificar una lista de otro usuario? El sistema deniega el acceso y no revela ni modifica datos ajenos.
- ¿Qué sucede si una lista genera un estado de producto inválido? El sistema mantiene el estado anterior y solicita comprar o pendiente.
- ¿Qué sucede si una receta deja de estar disponible después de mostrarla? La generación de la lista se bloquea y se informa al usuario.
- ¿Qué sucede si un usuario proporciona credenciales inválidas? El sistema informa que no se pudo iniciar sesión y no establece una sesión autenticada.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema MUST permitir a usuarios autenticados y no autenticados consultar el nombre, la descripción y los ingredientes de una receta.
- **FR-002**: Cada receta MUST contener un nombre, una descripción y una lista de ingredientes.
- **FR-003**: Cada ingrediente de una receta MUST incluir su nombre, cantidad y unidad.
- **FR-004**: Los usuarios MUST poder consultar los ingredientes de una receta de forma independiente de la receta completa.
- **FR-005**: Los usuarios autenticados MUST poder generar una lista de la compra a partir de una receta.
- **FR-006**: La lista generada MUST incluir todos los ingredientes necesarios de la receta con su cantidad y unidad.
- **FR-007**: Cada lista de la compra MUST estar asociada al usuario que la genera.
- **FR-008**: Los usuarios MUST poder consultar únicamente sus propias listas de la compra.
- **FR-009**: Los usuarios MUST poder consultar los productos de cada una de sus listas.
- **FR-010**: Los usuarios MUST poder marcar cada producto como comprado o pendiente.
- **FR-011**: Los cambios de estado de un producto MUST persistir para consultas posteriores.
- **FR-012**: Una cantidad inválida MUST impedir crear o actualizar el dato correspondiente.
- **FR-013**: Una receta sin ingredientes MUST permitir generar una lista vacía sin impedir al usuario consultarla.
- **FR-014**: El sistema MUST denegar el acceso o modificación de una lista que no pertenezca al usuario actual.
- **FR-015**: El sistema MUST informar al usuario cuando una receta solicitada no existe o deja de estar disponible.
- **FR-017**: Los usuarios consumidores MUST no poder crear, actualizar ni eliminar recetas.
- **FR-018**: El sistema MUST incluir recetas de ejemplo disponibles para consulta y generación de listas.
- **FR-019**: Los usuarios MUST poder autenticarse con credenciales válidas y el sistema MUST establecer una sesión autenticada.
- **FR-020**: El sistema MUST proporcionar cuentas de prueba para validar la autenticación y las funciones asociadas a cada usuario.

### Key Entities *(include if feature involves data)*

- **Usuario**: Persona autenticada que genera y administra sus listas de la compra.
- **Receta**: Contenido consultable compuesto por nombre, descripción y una lista de ingredientes.
- **Ingrediente**: Producto necesario dentro de una receta, con nombre, cantidad y unidad.
- **Lista de la compra**: Colección de productos asociada al usuario que la generó y basada en una receta.
- **Producto de compra**: Elemento dentro de una lista, derivado de un ingrediente, con estado comprado o pendiente.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Al menos el 95 % de las recetas disponibles muestran nombre, descripción y lista completa de ingredientes en una única consulta.
- **SC-002**: El 100 % de las listas generadas desde una receta incluyen todos los ingredientes válidos de esa receta.
- **SC-003**: El 100 % de las listas creadas quedan asociadas al usuario autenticado que inició la generación.
- **SC-004**: Al menos el 95 % de los usuarios que generan una lista pueden consultarla y cambiar el estado de un producto a la primera tentativa.
- **SC-005**: El 100 % de los intentos de consultar o modificar una lista ajena se deniegan y no exponen datos de otros usuarios.
- **SC-006**: Los estados comprado y pendiente se mantienen visibles y consistentes en todas las consultas posteriores, con una tasa de pérdidas de estado del 0 %.

## Assumptions

- El sistema incluye recetas de ejemplo para que los usuarios puedan consultarlas y generar listas.
- Cada usuario puede generar varias listas y solo puede gestionar las listas que le pertenecen.
- Las cantidades se representan junto a su unidad original y deben ser mayores que cero.
- Si varios ingredientes de una misma receta tienen el mismo nombre y unidad, la conversión o combinación queda fuera del alcance inicial y se preservan como líneas separadas.
- La creación, actualización y eliminación de recetas y la administración global quedan fuera del alcance de esta funcionalidad.
- La funcionalidad incluye inicio de sesión con sesión y cuentas de prueba; las credenciales de prueba son ficticias.
