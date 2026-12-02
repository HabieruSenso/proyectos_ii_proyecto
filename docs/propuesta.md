# Nombre del proyecto
## Problema y usuarios (tres líneas)
## Funcionalidad 1 una frase ← sesiones 3–6
## Funcionalidad 2 una frase ← sesiones 9–10
## Stack y por qué lo sabemos defender
## Agente elegido cuota disponible · plan B si se agota
## Equipo nombres · revisor de la sesión 3
## Riesgos qué puede hacer que no quepa, y qué recortaríamos


Recetario de Nevera

## Problema y usuarios (tres líneas)
Mucha gente tira comida porque no sabe qué cocinar con lo que le queda en casa.
Usuarios: estudiantes y parejas jóvenes que compran poco y cocinan a diario.
Hoy buscan recetas por nombre, no por ingredientes disponibles, y eso no funciona.

## Funcionalidad 1 una frase ← sesiones 3–6
El usuario introduce los ingredientes que tiene y la app le devuelve recetas que puede cocinar con ellos.

## Funcionalidad 2 una frase ← sesiones 9–10
El usuario guarda recetas favoritas y la app genera una lista de la compra con los ingredientes que le faltan.

## Stack y por qué lo sabemos defender
React + Vite: lo hemos usado antes y se despliega en minutos.
Supabase: base de datos y autenticación sin backend propio, con plan gratuito.
API de Spoonacular: nos ahorra montar un catálogo de recetas desde cero.
Vercel: despliegue directo desde el repositorio de GitHub.

## Agente elegido cuota disponible · plan B si se agota
Claude Code, con unas 5 sesiones largas por semana de cuota del plan del equipo; la reservamos para las sesiones 3–6, las más pesadas.
Plan B: usar el chat para tareas pequeñas y repartir el trabajo de código entre las cuentas de los demás miembros.

 (frontend y diseño),  (base de datos y API),  (pruebas y documentación).


## Riesgos qué puede hacer que no quepa, y qué recortaríamos
La API externa falla o limita las llamadas: recortamos a 50 recetas fijas guardadas en caché.
La autenticación se complica: quitamos el login y guardamos los favoritos en el navegador.
La funcionalidad 2 no llega a tiempo: entregamos una lista de la compra manual, sin generarla automáticamente.
Se agota la cuota del agente: recortamos el diseño visual y priorizamos que todo funcione.