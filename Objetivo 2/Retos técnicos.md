---
tipo: tecnico
---
# Retos técnicos abiertos

## 1. Estandarización y ETL de datos semiestructurados

Cada aliado e investigador genera archivos CSV con columnas y estructuras distintas. Hacen falta módulos ETL robustos que lleven cualquier formato al modelo de datos unificado.

Origen del problema: [[Contexto científico#Objetivo 1 — Investigación y campo]].

## 2. Ingesta multiformato y validación

Hay que procesar y validar la calidad de entradas no estructuradas antes de guardarlas o mostrarlas en el [[Geoportal]]:

- audios,
- fotos,
- texto libre,
- archivos.

Afecta directamente al [[Asistente IA y bot]].

## 3. Geolocalización, privacidad y marco legal

Hay que definir cómo se captura la ubicación. Opciones:

- coordenadas exactas o metadatos EXIF de las fotos (más verificables);
- reporte manual por vereda, municipio o páramo (más privado).

La decisión no puede exponer la privacidad ni la seguridad de los habitantes. Además, debe estar alineada con los consentimientos informados que revisa el equipo jurídico.

Tarea relacionada: ver [[Pendientes]].
