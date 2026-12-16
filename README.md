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

Si abres la app fuera de Claude (por ejemplo con GitHub Pages), los datos se guardan solo en ese navegador. Para usar el asistente ahí:

1. Entra a https://platform.claude.com, crea tu cuenta y agrega saldo (unos pocos dólares alcanzan para mucho uso personal).
2. En API Keys crea una clave nueva y cópiala.
3. En la app toca el engrane, pega la clave en "Asistente fuera de Claude" y toca Guardar clave.

La clave se guarda solo en ese navegador y la app la usa para hablar directo con Claude. No la compartas con nadie. Puedes borrarla desde el mismo engrane, o revocarla en platform.claude.com.

`anthropic-sdk.js` es el SDK oficial de Anthropic para JavaScript (`@anthropic-ai/sdk` 1.16.0) empaquetado para el navegador.
