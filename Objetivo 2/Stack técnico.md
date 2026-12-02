---
tipo: tecnico
---
# Stack técnico

## Infraestructura y despliegue

- **Alojamiento:** en la nube, con copias de seguridad en servidores de la PUJ.
- **Repositorios:** organización de GitHub [`colflux`](https://github.com/colflux). La administra [[Daniel Ubaque]].
- **CI/CD:** GitHub Actions, con despliegue automático a los servidores institucionales.
- **Dominio:** [colflux.com](https://colflux.com).

## Modelos de IA (capa gratuita actual)

| Uso | Proveedor |
| --- | --- |
| Consulta de datos | Cerebras |
| Análisis de imágenes | GenAI (proveedor por confirmar) |

## Ingesta de datos de sensores

- No hay telemetría. Ni siquiera las torres Eddy Covariance, que son las únicas que miden 24/7, la tienen.
- Los datos se descargan a mano en campo como **CSV**.

## Por documentar

- Lenguajes y frameworks del backend y del frontend.
- Base de datos y modelo de datos unificado.
- Proveedor de nube.
- Repositorios del asistente y del bot.

Ver [[Preguntas abiertas]].

Relacionado: [[Retos técnicos]] · [[Asistente IA y bot]]
