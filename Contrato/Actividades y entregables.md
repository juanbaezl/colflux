---
tipo: contrato
---
# Actividades y entregables (perfil TH082)

Estas son las obligaciones del [[Contrato PUJ-08677-26]]. Casi todo gira alrededor del [[Asistente IA y bot]].

> [!tip] Punto de partida
> El código que ya existe para cada actividad está en [[Motor de IA (ia-functions)#Cómo encaja con las líneas de trabajo de IA]].
> Las subactividades oficiales con fechas están en [[Plan de trabajo OE2]]. El formato del informe está en [[Formatos e informes]] y la base de los lineamientos éticos en [[Insumos para lineamientos éticos]].

## Actividades específicas

1. **Integración con APIs de IA.** Configurar y mantener la integración con servicios de IA generativa, tanto comerciales como de código abierto. Estado actual: [[Motor de IA (ia-functions)#Proveedores de LLM y capacidad]].
2. **Flujo RAG.** Desarrollar la generación aumentada por recuperación que conecta el asistente con las bases de datos del proyecto. Fuentes candidatas: datos del [[Geoportal]] y [[Wiki COLFLUX]].
3. **Embeddings y búsqueda híbrida.** Usar modelos multilingües adaptados a los términos locales de las comunidades. Se conecta con el [[Asistente IA y bot#Monitoreo participativo (con el Objetivo 3)]].
4. **Tool calling.** Desarrollar y mantener herramientas para que el asistente consulte en tiempo real mediciones, sitios y variables ambientales a través del backend.
5. **Contexto e historial.** Implementar el manejo de contexto, el historial de conversación y la selección de herramientas, controlando el tamaño de las solicitudes.
6. **Latencia y desempeño.** Monitorear el consumo de tokens, los tiempos de respuesta y las trazas de ejecución, y optimizar a partir de eso.
7. **Documentación y lineamientos.**
   - Documentar la arquitectura de integración IA/API, con ejemplos de uso y configuración.
   - Redactar lineamientos éticos y técnicos: protección de datos personales y validación previa con las comunidades. Ver [[Retos técnicos#3. Geolocalización, privacidad y marco legal]].
8. **Reuniones.** Participar en las reuniones semanales del [[Objetivo 2]], las mesas de trabajo y los comités con [[Aliados]].

## Entregables formales

| Entregable | Frecuencia conocida |
| --- | --- |
| Informe de actividades + cronograma, con listas de asistencia | Mensual |
| Integración estable y documentada con los servicios de IA seleccionados | — |
| Informes de desempeño, consumo de tokens y optimizaciones | Periódica |
| Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX | — |
| Guías técnicas de mantenimiento y evolución del componente IA/API | — |

> [!question] Por confirmar
> No se sabe la fecha de entrega de los demás entregables ni la frecuencia exacta de los informes "periódicos". Ver [[Preguntas abiertas]].
