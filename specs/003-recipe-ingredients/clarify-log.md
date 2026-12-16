# Clarification Log: Recipe Ingredients

**Feature**: [Recipe Ingredients](spec.md)

**Date**: 2026-12-16

**Focus**: Permissions and edge cases

## Questions and Answers

1. **Question:** ¿Quién puede modificar los ingredientes de una receta?

   **Answer:** Los administradores y los usuarios que crearon la receta pueden añadir, editar o retirar sus ingredientes.

2. **Question:** ¿Qué debe ocurrir si el mismo producto se añade dos veces a una receta?

   **Answer:** Se permiten líneas duplicadas y las cantidades se suman automáticamente al mostrar el total del ingrediente.

3. **Question:** ¿Qué debe ocurrir cuando dos personas editan simultáneamente los ingredientes de la misma receta?

   **Answer:** Se muestra un conflicto y se exige recargar la receta antes de volver a guardar.

4. **Question:** ¿Quién puede consultar los ingredientes de una receta?

   **Answer:** Solo los usuarios autenticados pueden consultar los ingredientes.

## Spec Updates

- Permisos actualizados en los escenarios de usuario y en los requisitos funcionales.
- Comportamiento de líneas duplicadas definido en Edge Cases y FR-017.
- Protección contra sobrescrituras simultáneas definida en Edge Cases y FR-018.
- Acceso a consultas limitado a usuarios autenticados en Edge Cases y FR-005.
