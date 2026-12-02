# Convenciones de esta base de conocimiento

Vault de Obsidian sobre mi trabajo en COLFLUX. Se alimenta de forma progresiva con reuniones, correos e instrucciones del equipo.

## Estructura

- `Inicio.md`: índice principal. Muestra los pendientes (plugin Tasks) y las últimas reuniones (plugin Dataview).
- `Proyecto/`: qué es COLFLUX, sus objetivos y sus aliados.
- `Objetivo 2/`: la plataforma tecnológica: productos, stack y retos.
- `Contrato/`: mi contrato, actividades y entregables.
- `Personas/`: una nota por persona con frontmatter `tipo: persona`. `Directorio.md` las lista con Dataview.
- `Reuniones/`: una nota por reunión con el nombre `AAAA-MM-DD Tema.md` y frontmatter `tipo: reunion`, `fecha` y `asistentes` (con wikilinks).
- `Recursos/`: enlaces, carpetas y accesos.
- `Informes/AAAA-MM Mes/`: el trabajo de cada mes. `Informe.md` es el informe de actividades, sin wikilinks en el cuerpo para que se convierta limpio a Word. `Cierre del mes.md` tiene las tareas de entrega y cobro. En `Actividades/NN Nombre/` va una ficha `.md` por actividad y sus entregables en HTML, que siguen la estructura del anexo oficial para imprimirse como anexos del informe. Ver `Informes/Informes.md`.
- `Pendientes.md`: tareas con el formato del plugin Tasks (`- [ ] texto 📅 AAAA-MM-DD`).
- `Preguntas abiertas.md`: dudas por resolver. Cuando una se resuelve, se pasa el dato a su nota y se marca la pregunta como respondida.

## Reglas

- Cada dato vive en **una sola nota**. Las demás notas enlazan a ella con `[[wikilinks]]`, no copian el dato.
- Cuando entra información nueva (una reunión, un correo), se crea su nota en `Reuniones/` y **además** se actualizan las notas temáticas a las que afecta.
- Si una fuente nueva contradice algo, se actualiza el dato y se deja constancia de la fuente y la fecha.
- No se guardan en este repo datos científicos, código del proyecto ni copias de los Anexos: la cláusula de confidencialidad del contrato los cubre. Aquí solo van notas propias y enlaces.
- La carpeta compartida del proyecto (SharePoint de la PUJ) está descargada en `D:\Documents\Colflux\compartido`, **fuera del vault**. Se lee desde ahí y aquí solo se resume. Nunca se copian archivos de esa carpeta al vault. Las rutas tienen tildes y pueden pasar de 260 caracteres: hay que usar PowerShell o rutas largas para leerlas.
- Todo se escribe en español de Colombia.
