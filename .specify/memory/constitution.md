<!--
Sync Impact Report
Version change: unversioned scaffold -> 1.0.0
Modified principles: initial constitution; the prior document contained only placeholders
Added sections: Additional Constraints; Development Workflow
Removed sections: none
Follow-up TODOs: confirm the original ratification date
-->

# Proyectos II Constitution

## Core Principles

### I. Stack Tecnológico Explícito
La API se implementará en Python; el frontend, en Java estándar sin frameworks; y la
base de datos utilizará SQL para esquemas y consultas. La arquitectura concreta del
frontend queda pendiente de definición. Las nuevas dependencias o tecnologías que
cambien estas capas requieren una enmienda a esta constitución.

### II. Pruebas de Integración por Endpoint
Todo endpoint nuevo MUST incluir pruebas de integración que verifiquen al menos su
flujo exitoso y el manejo de entradas inválidas. Los cambios en endpoints existentes
MUST mantener o actualizar sus pruebas de integración para reflejar el contrato vigente.
Estas pruebas complementan, y no sustituyen, las pruebas unitarias.

### III. Cobertura Mínima del 70 %
La cobertura de pruebas del proyecto MUST ser igual o superior al 70 %, medida con la
herramienta y el alcance configurados para el proyecto. La validación automatizada MUST
fallar si no se alcanza el umbral; los informes de cobertura MUST permitir reproducir
la medición.

### IV. Gestión Segura de Secretos
Está prohibido incluir secretos reales o credenciales hardcodeados en el código,
configuración versionada, pruebas o registros. Los secretos necesarios en ejecución
MUST suministrarse mediante configuración externa segura; los ejemplos y pruebas usarán
valores ficticios.

### V. Commits Convencionales
Los mensajes de commit MUST seguir Conventional Commits con el formato
`<tipo>[ámbito opcional]: <descripción>`. Cada mensaje MUST usar un tipo que describa
su propósito y una descripción clara y concisa.

## Additional Constraints

- Python es el lenguaje de la API; Java estándar sin frameworks es el lenguaje del
  frontend; SQL es el lenguaje de la base de datos.
- El frontend MUST mantenerse en Java estándar sin frameworks. Cualquier cambio de
  arquitectura o incorporación de frameworks en esa capa requiere una decisión
  documentada y una enmienda constitucional.
- Los contratos entre la API y el frontend, y entre la API y la base de datos, MUST
  mantenerse coherentes con las pruebas automatizadas.

## Development Workflow

- Cada cambio que añada un endpoint MUST incluir sus pruebas de integración en el mismo
  cambio.
- Antes de integrar cambios, MUST ejecutarse las pruebas pertinentes y verificarse que
  la cobertura alcance el mínimo del 70 %.
- La revisión MUST comprobar el cumplimiento del stack, la ausencia de secretos y el
  formato Conventional Commits.
- Si una regla de esta constitución no se puede satisfacer, el cambio MUST documentar
  la excepción y obtener aprobación antes de integrarse.

## Governance

Esta constitución prevalece sobre prácticas locales incompatibles. Para enmendarla,
el cambio MUST incluir su motivación, una evaluación del impacto en el código y las
pruebas, aprobación de los responsables del proyecto y la actualización de la versión,
la fecha de última enmienda y este informe de impacto. Los cambios incompatibles o la
eliminación de principios requieren un incremento MAJOR; la incorporación o ampliación
material de principios requiere MINOR; las aclaraciones sin cambio semántico requieren
PATCH.

Toda revisión de cambios MUST comprobar el cumplimiento de los principios y estándares
de esta constitución. Las excepciones MUST estar justificadas y aprobadas; no pueden
reducir de forma implícita el umbral de cobertura ni omitir pruebas de integración
requeridas.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): fecha original desconocida; confirmar con responsables | **Last Amended**: 2026-12-02
