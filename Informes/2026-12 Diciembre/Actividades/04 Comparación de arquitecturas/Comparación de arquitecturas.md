---
tipo: actividad
mes: 2026-12
estado: en curso
inicio: 2026-12-07
obligaciones: [4, 5, 6, 7]
---
# 04 · Comparación de la arquitectura actual con el orquestador propuesto

## Objetivo

Decidir con datos si el orquestador que propusimos con [[William Herrera]] (filtro de tema, intención y agentes especializados) es mejor que la arquitectura actual de [[Daniel Ubaque]]. Hay que medir si acierta más, cuesta menos o responde más rápido, y cuánto aporta cada pieza por separado.

Es la primera aplicación del flujo de la actividad 03 ([[Evaluación y medición de consumo]]). Al 21 de diciembre ya tengo medida la línea base A0 y la base modular lista para medir A1 y A2. El filtro de tema (A1) y los agentes por intención (A2) todavía los tengo que construir; la arquitectura de hoy reproduce el bot actual.

## Planteamiento

1. **Revisar el código actual** y describir las dos arquitecturas con lo que hace cada pieza. La actual ya hace por código varias cosas que pedía la propuesta: respuestas fijas, diccionario anticipado y un enrutador que declara 3 herramientas.
2. **Comparar pieza por pieza** y anotar qué debería cambiar en precisión, costo y latencia, con los riesgos de la propuesta: error en cascada, preguntas mixtas, rechazos falsos.
3. **Diseñar la corrida por partes**, siempre con el mismo modelo, banco y datos:
   - A0: línea base;
   - A1: filtro de tema;
   - A2: agentes por intención;
   - A3: barrido de modelos.
4. **Acordar con el equipo la regla de decisión antes de correr**: precisión que no baje, ninguna categoría que pierda más de 5 puntos, rechazos falsos de máximo 2 % y un juez calibrado al 85 %.
5. **Correr y escribir el informe** con la gráfica de precisión frente a costo. Esto queda para cuando haya entorno, banco y llaves.

## Entregable

**[[Documentos#Comparación de arquitecturas|Comparación de arquitecturas]]**: el HTML está en `Equipo IA/Documentos/`. La versión 0.1 tiene el diseño de la comparación; cuando haya corridas, se le suman los resultados. El **Anexo 3** del informe de diciembre sale de ahí: [[Anexo3_Arquitectura.docx]].

## Fuentes

- Código de `ia-functions` en `main` (commit `633e716`): `agent_orchestrator.py`, `tool_router.py`, `bienvenida.py` y `routes.py`, y la spec `capacidad-y-precision.md`.
- [[Motor de IA (ia-functions)#Propuesta de orquestador (2 de diciembre de 2026)]] y [[Motor de IA (ia-functions)#Costo por llamada (tokens)]].
- [[2026-12-07 Dudas COLFLUX]] (sección 8).

## Hallazgos

- El prompt del sistema pasó de unos 538 tokens a unos 1.100, una estimación por los 4.314 caracteres que tiene hoy. La cifra de 941 tokens fijos por llamada ya no vale, así que hay que medir con el conteo real.
- Desde la segunda vuelta, el orquestador actual declara las 11 herramientas (5 del servidor MCP y 6 locales). Ahí es donde la propuesta debería ahorrar más.
- Con los planes gratuitos, las corridas completas (unas 3.500 llamadas más el revisor, con el banco de 118 preguntas) tardarían unas 12 horas. Hace falta el acceso con crédito.
- **Línea base (15 de diciembre):** las preguntas mixtas son lo que peor responde el bot actual (12,5 %), y la entrada es el 93 % del costo. Son justo los dos puntos que ataca la propuesta.
- La batería que compartió Dani ([[Batería de pruebas del asistente]]) tiene una sola pregunta mixta y ninguna válida que parezca fuera de tema: justo lo que más importa para comparar las dos arquitecturas. Ya quedó completada en [[Banco de evaluación]]: 8 mixtas, 10 en el límite y 8 más fuera de tema, entre 63 nuevas.

## Avance

- [x] Revisar el código y escribir la comparación y el diseño de la evaluación (v0.1) ✅ 2026-12-07
- [x] Presentarlo en la reunión de todo el equipo y acordar la regla de decisión: todos aprobaron, sin cambios ([[2026-12-09 Reunión semanal del equipo]]) 📅 2026-12-09 ✅ 2026-12-09
- [x] Decidir dónde vive el banco (en `ia-functions`: los datos son públicos) y quién calibra el revisor (William y yo, con Opus por API) ✅ 2026-12-09
- [x] Resolver con el equipo la copia de los datos del backend y el acceso a Cerebras: primero datos de demostración, luego la copia real; Cerebras entre el 9 y el 10; el código en una rama nueva de `ia-functions` ✅ 2026-12-09
- [x] Dejar lista la base para medir A1 y A2: la arquitectura se describe en un archivo YAML y la evaluación mide cada arquitectura y deja registrada la que usó. Está en la rama local `feat/arquitectura-modular` de `ia-functions`, sin publicar. Detalle en [[Arquitectura modular del asistente]] ✅ 2026-12-21
- [ ] Integrar el orquestador propuesto en la rama nueva: faltan el filtro de tema (A1) y los agentes por intención (A2), que todavía no están hechos
- [x] Correr A0, la línea base ([[Motor de IA (ia-functions)#Línea base A0 (diciembre de 2026)]]) ✅ 2026-12-15
- [ ] Correr A1 a A3 contra la línea base (A1 y A2 dependen de las dos piezas de arriba)
- [ ] Sumar los resultados al documento (v0.2)

## Lo que aporta al informe

- **Obligación 4 (tool calling):** análisis del enrutador y de los subconjuntos de herramientas por agente.
- **Obligación 5 (contexto e historial):** prompts por agente, historial y confirmaciones en el orquestador.
- **Obligación 6 (desempeño):** diseño de la medición de precisión, costo y latencia.
- **Obligación 7 (documentación):** el documento de comparación.
