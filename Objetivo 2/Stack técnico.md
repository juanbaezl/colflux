---
tipo: tecnico
---
# Stack técnico

## Infraestructura y despliegue

- **Alojamiento:** en la nube, con copias de seguridad en servidores de la PUJ.
- **Repositorios:** organización de GitHub [`colflux`](https://github.com/colflux). La administra [[Daniel Ubaque]].
- **CI/CD:** GitHub Actions, con despliegue automático a los servidores institucionales.
- **Dominio:** [colflux.com](https://colflux.com).
- **HTTPS:** **todavía no hay certificado SSL**; el navegador muestra el sitio como "No seguro". [[Daniel Ubaque]] confirmó que está previsto, pero falta implementarlo. Mientras tanto, la carga de datos viaja sin cifrar.
- **Ambientes:** se estaba montando la infraestructura de pruebas.
- **Servicios de nube:** se estaban definiendo con la universidad, a partir de una cotización inicial. Hay que comprarlos antes de que termine 2026. Ver [[Preguntas abiertas]].

## Frontend

- **React + Vite + Tailwind**, con componentes propios y variables CSS (según el correo de Fabio).
- El sistema de diseño se va a conectar a Tailwind con tokens. Ver [[Diseño y accesibilidad]].
- Menú del sitio: Inicio, Mapas, Datos, Wiki, Reportar, Modelo de datos, Gestión de datos, Equipo.
- La API del backend responde en la ruta `/api`.

## Modelos de IA (capa gratuita actual)

| Uso | Proveedor |
| --- | --- |
| Consulta de datos | Cerebras |
| Análisis de imágenes | "Jin" según la transcripción. Probablemente Gemini, por confirmar |

## Datos

- Carga de datos por plantillas, con mapeo y validación. Ver [[Carga de datos y plantillas]].

## Almacenamiento

- Las fotos que llegan al asistente se guardan en una base de datos de información no estructurada. Falta saber qué motor usa.

## Ingesta de datos de sensores

- No hay telemetría. Ni siquiera las torres Eddy Covariance, que son las únicas que miden 24/7, tienen un módulo satelital.
- Los datos se descargan a mano en campo como **CSV**. Los instrumentos de flujos también entregan CSV.
- La subida de torres ya funciona para el formato que se usa hoy. Otros fabricantes (LI-COR, Campbell) pueden tener formatos distintos. En el geoportal, los datos de torres se muestran promediados por día.

## Por documentar

- Lenguajes y frameworks del backend y del frontend.
- Base de datos y modelo de datos unificado.
- Proveedor de nube.
- Repositorios del asistente y del bot.

Ver [[Preguntas abiertas]].

Relacionado: [[Retos técnicos]] · [[Asistente IA y bot]]
