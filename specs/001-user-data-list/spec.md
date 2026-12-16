# Feature Specification: Lista de datos de usuarios

**Feature Branch**: `002-user-data-list`

**Created**: 2026-12-16

**Status**: Draft

**Input**: User description: "Crear una lista donde se guarden los datos de los usuarios, como nombre, apellidos, etc."

## Clarifications

### Session 2026-12-16

- Q: ¿Quién debe poder consultar y gestionar la lista de usuarios? → A: Cualquier persona con sesión iniciada en la aplicación.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Registrar usuarios (Priority: P1)

Una persona con sesión iniciada quiere registrar a un usuario con sus datos básicos de contacto para que aparezca en una lista compartida y pueda consultarse después.

**Why this priority**: Guardar y consultar los registros es el valor principal de la funcionalidad.

**Independent Test**: Se puede probar con una persona con sesión iniciada que crea un registro válido y comprueba que aparece en la lista con los datos ingresados.

**Acceptance Scenarios**:

1. **Given** que la persona tiene una sesión iniciada y está en la lista de usuarios, **When** registra un nombre, apellidos y correo electrónico válidos, **Then** el nuevo usuario aparece en la lista con esos datos.
2. **Given** que falta un dato obligatorio o el correo no tiene un formato válido, **When** intenta guardar el registro, **Then** recibe un mensaje que identifica el dato que debe corregir y el registro no se agrega.
3. **Given** que ya existe un registro con un correo electrónico, **When** intenta registrar otro usuario con ese mismo correo, **Then** el sistema rechaza el duplicado y conserva el registro original.
4. **Given** que una persona no tiene una sesión iniciada, **When** intenta consultar la lista o registrar un usuario, **Then** se le deniega el acceso y no se le muestran datos de usuarios.

---

### User Story 2 - Consultar y mantener usuarios (Priority: P2)

Una persona con sesión iniciada quiere consultar los datos de un usuario, corregirlos cuando cambien y retirar un registro que ya no deba figurar en la lista.

**Why this priority**: Mantener la lista correcta evita que se utilicen datos desactualizados y permite gestionar el ciclo de vida de los registros.

**Independent Test**: Se puede probar abriendo un registro, modificando un dato, verificando el cambio y confirmando la retirada de un registro de prueba.

**Acceptance Scenarios**:

1. **Given** que existen usuarios guardados, **When** la persona con sesión iniciada abre la lista y selecciona uno, **Then** puede consultar todos los datos guardados de ese usuario.
2. **Given** que la persona con sesión iniciada modifica un dato con un valor válido, **When** guarda el cambio, **Then** la lista muestra el valor actualizado y conserva los demás datos.
3. **Given** que la persona con sesión iniciada cambia el correo por uno que ya pertenece a otro usuario, **When** intenta guardar el cambio, **Then** el sistema rechaza el duplicado y conserva los datos anteriores.
4. **Given** que la persona con sesión iniciada solicita retirar un usuario, **When** confirma la acción, **Then** el usuario deja de aparecer en la lista.
5. **Given** que la persona con sesión iniciada solicita retirar un usuario, **When** cancela la confirmación, **Then** el registro permanece sin cambios.

---

### Edge Cases

- Dos personas pueden compartir nombre y apellidos; se distinguen mediante su correo electrónico.
- Un número de teléfono puede omitirse y mostrarse como no informado.
- Un correo repetido, incluso si cambia el uso de mayúsculas, se considera duplicado.
- Los espacios al inicio o al final de los campos no deben producir registros vacíos ni duplicados involuntarios; el correo se compara sin esos espacios y sin distinguir mayúsculas.
- Si falla la validación al editar, el registro guardado previamente permanece intacto.
- Cancelar la retirada no debe modificar ni ocultar el registro.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema MUST permitir a las personas con sesión iniciada registrar usuarios con nombre, apellidos y correo electrónico; el teléfono será opcional.
- **FR-002**: El sistema MUST validar que nombre, apellidos y correo electrónico no estén vacíos, y que el correo tenga un formato válido antes de guardar.
- **FR-003**: El sistema MUST impedir correos electrónicos duplicados al registrar o editar, ignorando mayúsculas y espacios al inicio o al final, e informar a la persona para que pueda corregir el dato.
- **FR-004**: El sistema MUST mostrar los usuarios guardados en una lista que permita consultar sus datos de contacto.
- **FR-005**: El sistema MUST permitir a las personas con sesión iniciada consultar y editar los datos de un usuario, manteniendo los valores anteriores si la edición no es válida.
- **FR-006**: El sistema MUST requerir confirmación antes de retirar un usuario de la lista; cancelar la confirmación no debe producir cambios.
- **FR-007**: El sistema MUST conservar los registros y cambios válidos para que estén disponibles al volver a consultar la lista.
- **FR-008**: El sistema MUST permitir la consulta y gestión de datos a cualquier persona con sesión iniciada, y denegar el acceso a personas sin sesión.
- **FR-009**: Cuando una operación falle, el sistema MUST explicar qué acción no se completó y qué puede hacer la persona a continuación, sin alterar los últimos datos válidos.

### Key Entities *(include if feature involves data)*

- **Usuario**: Persona incluida en la lista; tiene nombre, apellidos, correo electrónico único y teléfono opcional.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: En una prueba de uso, al menos el 95 % de las personas participantes puede registrar un usuario válido en dos minutos o menos.
- **SC-002**: El 100 % de los registros válidos guardados se muestra con sus datos correctos al volver a abrir la lista.
- **SC-003**: El 100 % de los intentos con campos obligatorios incompletos, correo inválido o correo duplicado se rechaza con un mensaje que identifica el dato que debe corregirse y sin alterar los registros existentes.
- **SC-004**: Al menos el 90 % de las personas participantes puede consultar, editar y retirar un registro de prueba sin asistencia.
- **SC-005**: Una lista de hasta 500 usuarios se presenta en tres segundos o menos desde que la persona solicita consultarla.

## Assumptions

- La funcionalidad se utiliza dentro de la aplicación existente por cualquier persona con sesión iniciada; no crea cuentas ni implementa un flujo de registro público.
- Nombre, apellidos y correo electrónico son obligatorios; el teléfono es opcional.
- El correo electrónico identifica de manera única cada registro, sin distinguir mayúsculas y minúsculas.
- La lista guarda únicamente datos básicos de contacto. Quedan fuera de alcance contraseñas, datos financieros, categorías sensibles, importación masiva y exportación.
- La retirada confirmada elimina el registro de la lista funcional; no se define aquí una política adicional de conservación.
- La aplicación ya proporciona el mecanismo de inicio de sesión que debe aplicarse a esta funcionalidad.
