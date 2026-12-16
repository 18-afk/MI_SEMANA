# Mi semana

Planificador semanal personal con asistente, diseño estilo liquid glass.

- Vista de la semana por días, eventos, tareas con prioridad, hábitos con racha y bloques fijos.
- Asistente que agenda eventos, acomoda tareas en huecos libres y planifica el día.
- Manda tus eventos al Calendario del iPhone con aviso antes de cada uno (botón "Enviar al Calendario", en la versión de GitHub).
- Micrófono para dictarle al asistente (se escribe solo lo que dices).
- Notificaciones antes de cada evento y pantalla de Ajustes (horario del día, avisos, bloques fijos, clave del asistente).
- Se instala en el inicio del iPhone: en Safari, Compartir > Agregar a inicio.
- Funciona en el navegador de iPhone, iPad, Android y computadora.

## Cómo se usa

La versión completa vive como artifact en Claude: ahí se guardan los datos en tu cuenta y funciona el asistente.

Si abres la app fuera de Claude (por ejemplo con GitHub Pages), los datos se guardan solo en ese navegador y el asistente funciona gratis, sin clave: entiende lo que le escribes en español, por ejemplo:

- "cantar el 12 de enero a las 8 de la mañana"
- "gimnasio 3 veces esta semana a las 7 am"
- "¿qué tengo mañana?", "¿qué tengo libre hoy?"
- "tarea estudiar inglés prioridad alta 2 horas"
- "cancela dentista", "ya hice gimnasio", "planifica mi día", "mueve lo pendiente"

Escribe "ayuda" en el asistente para ver todos los ejemplos.

Opcional: en Ajustes puedes pegar una clave de API de Anthropic para que entienda pedidos más complejos (su uso se cobra en platform.claude.com).

`anthropic-sdk.js` es el SDK oficial de Anthropic para JavaScript (`@anthropic-ai/sdk` 1.16.0) empaquetado para el navegador.
