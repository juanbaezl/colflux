# Convenciones de esta base de conocimiento

Vault de Obsidian sobre mi trabajo en COLFLUX. Se alimenta de forma progresiva con reuniones, correos e instrucciones del equipo.

## Dos repositorios en un mismo vault

- **`Equipo IA/`** es un repositorio git **aparte, compartido con William Herrera** (`juanbaezl/colflux-ia`, privado). Tiene todo lo del proyecto y del frente de IA. Sus convenciones están en `Equipo IA/CLAUDE.md`: se escribe en tercera persona ("Juan revisó"), y **sus notas no pueden enlazar a notas de fuera de esa carpeta**, porque William no las tiene.
- **El resto del vault** es este repositorio privado (`juanbaezl/colflux`): contrato, informes, cobro y tareas personales. Estas notas sí pueden enlazar a las de `Equipo IA/`. Este repo ignora `Equipo IA/` en el `.gitignore`.
- Cada cambio se commitea en el repo que corresponde. En `Equipo IA/` se hace `git pull` antes de `push`, porque William también escribe.

## Estructura (repo privado)

- `Inicio.md`: índice principal. Muestra los pendientes (plugin Tasks) y las últimas reuniones (plugin Dataview, desde `Equipo IA/Reuniones`).
- `Contrato/`: mi contrato, actividades y entregables, proceso de pago, formatos, `Pendientes personales.md` y `Preguntas del contrato.md`.
- `Informes/AAAA-MM Mes/`: el trabajo de cada mes. `Informe.md` es el informe de actividades, sin wikilinks en el cuerpo para que se convierta limpio a Word. `Cierre del mes.md` tiene las tareas de entrega y cobro. En `Actividades/NN Nombre/` va una ficha `.md` por actividad; sus entregables HTML viven en `Equipo IA/Documentos/` y la ficha los enlaza con un wikilink a `Documentos#Título`. Ver `Informes/Informes.md`.

## Estructura (repo compartido, `Equipo IA/`)

`Proyecto/`, `Objetivo 2/`, `Personas/`, `Reuniones/`, `Documentos/`, `Recursos/`, `Pendientes.md` (tareas del frente) y `Preguntas abiertas.md` (dudas técnicas y del proyecto). El detalle está en `Equipo IA/CLAUDE.md`.

## Reglas

- Cada dato vive en **una sola nota**. Las demás notas enlazan a ella con wikilinks, no copian el dato.
- Cuando entra información nueva (una reunión, un correo), se crea su nota en `Equipo IA/Reuniones/` y **además** se actualizan las notas temáticas a las que afecta.
- Si una fuente nueva contradice algo, se actualiza el dato y se deja constancia de la fuente y la fecha.
- Lo personal (contrato, pagos, seguridad social, informes, opiniones sobre personas) **nunca** va a `Equipo IA/`.
- No se guardan en ningún repo datos científicos, código del proyecto ni copias de los Anexos: la cláusula de confidencialidad del contrato los cubre. Solo van notas propias y enlaces.
- La carpeta compartida del proyecto (SharePoint de la PUJ) está descargada en `D:\Documents\Colflux\compartido`, **fuera del vault**. Se lee desde ahí y aquí solo se resume. Nunca se copian archivos de esa carpeta al vault. Las rutas tienen tildes y pueden pasar de 260 caracteres: hay que usar PowerShell o rutas largas para leerlas.
- Los archivos se guardan en UTF-8 sin BOM (Obsidian no lee el frontmatter si tiene BOM).
- Todo se escribe en español de Colombia.
