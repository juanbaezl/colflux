---
tipo: producto
estado: prototipo
---
# Asistente IA y bot de mensajería

Es el centro de mi rol. Ver [[Actividades y entregables]].

## Qué hace hoy

- Consulta datos de la plataforma ([[Geoportal]]).
- Descarga información.
- Recibe fotos de ecosistemas. Tiene un filtro básico de relevancia: por ejemplo, rechaza fotos que no son de paisaje o de carbono.
- Registra reportes manuales de temperatura o carbono, con ubicación.

## Canales

- **Actual:** prototipo en **Telegram**, porque es gratuito.
- **Meta:** migrar a **WhatsApp**, que se usa mucho más en los territorios.

## Modelos en uso (capa gratuita)

- **Cerebras:** consulta de datos.
- **GenAI:** análisis de imágenes. Falta confirmar qué proveedor es (ver [[Preguntas abiertas]]).

Más detalle en [[Stack técnico]].

## Monitoreo participativo (con el Objetivo 3)

1. Se envían fotos de sitios donde ya hay torres o sensores.
2. Las comunidades describen el lugar con su propio vocabulario: neblina, lluvia, inundación, etc.
3. La meta es entrenar modelos que asocien **descripción cualitativa + fotos + datos satelitales** con las **mediciones cuantitativas de carbono**.
4. Con esos modelos se busca estimar datos en ecosistemas que no tienen sensores fijos.

Ver [[Contexto científico#Objetivo 3 — Componente social y apropiación]].

## Retos que lo afectan

- [[Retos técnicos#2. Ingesta multiformato y validación]]
- [[Retos técnicos#3. Geolocalización, privacidad y marco legal]]

## Especificación

Las especificaciones del bot y de la IA están en el **Anexo 5** (ver [[Recursos y accesos#Carpeta compartida (SharePoint PUJ)]]). Está pendiente revisarlo: ver [[Pendientes]].
