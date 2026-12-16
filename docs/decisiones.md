# Decisiones técnicas

| Decisión | Opciones | Elegimos | Porqué |
|---|---|---|---|
| Persistencia | Relacional, documental, fichero | Relacional: PostgreSQL en Docker Compose | Usuarios, recetas, ingredientes, listas y productos están relacionados, y la constitución exige SQL. |
| Autenticación | Sesión, JWT, proveedor externo | Sesión con login por formulario | Es una sola app web y es sencillo. Cada usuario solo puede acceder a sus listas. |
| Tiempo real | Polling, WebSocket, SSE | Ninguno | Cada usuario gestiona sus propias listas; basta con actualizar la pantalla tras cada acción. |
| Despliegue | Local, contenedor, PaaS | Local, con la base de datos en Docker Compose | Es suficiente para la demo de la sesión 11. |

## Resto del stack
- **API:** Python (lo exige la constitución) con FastAPI, que facilita validar las entradas.
- **Frontend:** HTML, CSS y JavaScript sin frameworks.
- **Pruebas:** pytest y Testcontainers, con pruebas de integración por endpoint y unitarias, y cobertura mínima del 70 %.
- **Secretos:** variables de entorno.

## Origen de las decisiones
Propuestas por una IA (Claude) y pendientes de revisión por el equipo.