# Especificaciones con las tres listas

Este documento reúne las tres listas funcionales relacionadas con recetas:

1. Lista de la compra.
2. Lista de productos de cocina.
3. Lista de ingredientes de una receta.

## Lista 1: Lista de la compra

### Alcance

- Una lista pertenece al usuario que la genera.
- Se crea a partir de una receta.
- Incluye los ingredientes necesarios con cantidad y unidad.
- Permite marcar productos como comprados o pendientes.
- Solo los administradores gestionan recetas.
- Los usuarios gestionan únicamente sus propias listas.

### Trampas y casos límite

- Una receta sin ingredientes debe generar una lista vacía y comunicarlo.
- Una cantidad cero o negativa debe bloquear el producto asociado.
- Dos líneas iguales deben conservarse según la receta sin inventar productos.
- Una lista ajena no debe consultarse ni modificarse.
- Una receta inexistente o retirada debe impedir generar una nueva lista.
- El estado comprado o pendiente debe persistir en consultas posteriores.
- Una respuesta inválida de estado debe conservar el estado anterior.

### Reglas que deben mantenerse

- FR-001 a FR-017 de la especificación de listas de la compra.
- 100 % de asociación de una lista con el usuario autenticado.
- 100 % de denegación de acceso a listas ajenas.

Fuente: [Especificación de listas de la compra](../specs/001-recipe-shopping-list/spec.md)

---

## Lista 2: Productos de cocina

### Alcance

- Los administradores crean y mantienen el catálogo de productos.
- Cada producto tiene nombre único, categoría opcional y estado activo o inactivo.
- Los productos admiten unidades de medida válidas.
- Las recetas reutilizan productos existentes.
- Los productos desactivados no se eliminan ni pierden sus referencias históricas.

### Trampas y casos límite

- Un nombre duplicado exacto no puede activar dos productos.
- Las coincidencias similares deben revisarse sin combinarse automáticamente.
- Un producto inactivo no puede añadirse a una receta nueva.
- Una unidad no admitida debe rechazar la asociación.
- Una receta publicada conserva la referencia histórica a un producto desactivado.
- Cambiar el nombre de un producto no debe crear duplicados ni romper recetas existentes.
- La categoría debe ser opcional si no afecta a la creación del producto.

### Reglas que deben mantenerse

- Las cantidades deben ser mayores que cero.
- El catálogo no debe eliminar referencias históricas al desactivar.
- Solo los administradores modifican el catálogo.
- Los usuarios consumidores no modifican asociaciones globales de productos.

Fuente: [Especificación de productos de cocina](../specs/002-kitchen-products/spec.md)

---

## Lista 3: Ingredientes de una receta

### Alcance

- Una receta contiene asociaciones con productos del catálogo.
- Cada ingrediente tiene cantidad y unidad.
- Los administradores y los creadores de una receta pueden modificar sus ingredientes.
- Solo los usuarios autenticados pueden consultar ingredientes.
- Las líneas duplicadas del mismo producto se permiten y se suman al mostrar totales compatibles.

### Trampas y casos límite

- No puede guardarse un ingrediente sin producto.
- Una cantidad cero o negativa debe rechazarse.
- Una unidad incompatible con el producto debe rechazarse.
- Un producto inactivo no puede añadirse como ingrediente nuevo.
- La receta debe conservar ingredientes históricos si el producto se desactiva.
- Dos editores simultáneos deben producir un conflicto y obligar a recargar.
- Una edición fallida no debe modificar parcialmente la receta.
- Una receta sin ingredientes debe indicarse claramente.
- Un usuario no autenticado no puede leer los ingredientes.
- Un creador solo puede modificar recetas propias; un administrador puede administrar todas.

### Reglas que deben mantenerse

- FR-001 a FR-018 de la especificación de ingredientes.
- SC-002 exige rechazar productos inactivos, cantidades inválidas y unidades incompatibles.
- SC-005 exige denegar las modificaciones realizadas por usuarios consumidores.
- SC-006 exige conservar referencias históricas tras desactivar productos.

Fuente: [Especificación de ingredientes](../specs/003-recipe-ingredients/spec.md)

## Matriz rápida de permisos

| Operación | Administrador | Creador de la receta | Usuario autenticado | Usuario no autenticado |
|-----------|---------------|----------------------|---------------------|------------------------|
| Consultar receta e ingredientes | Sí | Sí | Sí | No |
| Añadir ingredientes | Sí | Solo a recetas propias | No | No |
| Editar ingredientes | Sí | Solo a recetas propias | No | No |
| Retirar ingredientes | Sí | Solo a recetas propias | No | No |
| Gestionar productos | Sí | No | No | No |
| Consultar o editar lista propia | Sí | Sí | Sí | No |
| Consultar o editar lista ajena | No | No | No | No |

## Confirmación final

Las tres listas están relacionadas, pero representan entidades distintas:

- Una **lista de la compra** es una colección personal derivada de una receta.
- Un **producto de cocina** es un elemento reutilizable del catálogo.
- Un **ingrediente de receta** es una asociación entre receta, producto, cantidad y unidad.
