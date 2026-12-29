---
tipo: actividad
mes: 2026-12
estado: en curso
inicio: 2026-12-07
obligaciones: [1, 6, 7]
---
# 03 · Evaluación de modelos y medición de consumo

## Objetivo

Poder **justificar con datos** cada cambio que haga en el motor de IA y cada modelo que se elija frente a otro: cuánto acierta, cuánto cuesta y cuánto se demora. Es mi primera tarea de la semana, según la [[2026-12-07 Dudas COLFLUX]]: graficar **precisión frente a costo** de todos los modelos de los que se consigan llaves, para sustentar ante la universidad qué modelo comprar y cuántos tokens.

Además cubre dos recomendaciones de la DTI (monitorear el consumo de tokens y tener tableros de uso de IA) y el riesgo de desempeño de la IA del documento técnico ([[Infraestructura y proveedores de IA#Recomendaciones de la DTI]]).

## Planteamiento

Son tres piezas que se alimentan entre sí. La decisión técnica completa está en las notas del frente; aquí va cómo la voy a ejecutar.

### 1. Evaluación con banco de preguntas y modelo juez

Detalle en [[Motor de IA (ia-functions)#Evaluación con banco de preguntas y modelo juez]].

1. **Banco de preguntas versionado.** Parto de la batería de 55 preguntas que compartió [[Daniel Ubaque]] ([[Batería de pruebas del asistente]]). Cada pregunta lleva la respuesta esperada (o los puntos que debe tener), su tipo (proyecto, datos, herramienta, fuera de alcance) y la fuente. Lo que se cambie del banco queda versionado, para que dos corridas sean comparables.
2. **Corridas por configuración.** Una configuración es modelo + prompt + parámetros de recuperación. Cada corrida guarda, por pregunta: la respuesta, los tokens reales, el costo y la latencia.
3. **Modelo juez.** Califica cada respuesta con una rúbrica fija (correcta, fiel a las fuentes, completa, sin inventar). Para confiar en el juez, primero lo **calibro contra una muestra calificada a mano**; si no coincide lo suficiente, ajusto la rúbrica antes de usarlo. Al final la muestra no la calificó una persona: la calificó Claude como segunda opinión.
4. **Línea base.** La primera corrida es el **bot actual**. Contra ella se mide todo lo demás, incluido el flujo del orquestador con auditor fuera de línea que preparé con [[William Herrera]].
5. **Resultado.** Una gráfica de precisión frente a costo (y latencia) por configuración, y una tabla con el veredicto: el más preciso al menor costo, sin perder calidad.

Queda fuera, por ahora, la evaluación de imagen y video, que usan los modelos más pesados: primero hay que definir bien esos flujos.

### 2. Medición propia de tokens y costo

Detalle en [[Motor de IA (ia-functions)#Medición propia de tokens y costo]].

- Tomar los tokens **reales** que devuelve cada proveedor (`usage`), en lugar de la estimación por caracteres que hace hoy el código.
- Guardar cada llamada en una tabla: conversación, componente que llamó al modelo, modelo, tokens de entrada y salida, costo y latencia.
- Los **precios** van en configuración, no en el código, para cambiarlos sin desplegar.
- Al cerrar cada chat, sumar el consumo y el costo de la conversación y dejarlo visible para el equipo (no para el usuario final).
- Una alerta cuando el gasto del día pase un umbral configurable.
- Es la misma medición que usan las corridas de evaluación, así los números del laboratorio y los de producción salen de la misma fuente.

### 3. Prometheus y Grafana livianos

Detalle en [[Infraestructura y proveedores de IA#Monitoreo: Prometheus y Grafana frente a Langfuse]].

- Prometheus para la infraestructura (servicios arriba, latencia, errores) y Grafana para los tableros.
- Grafana lee también la tabla de tokens, así el consumo de IA queda en el mismo tablero sin sumar Langfuse.
- Se prueba primero en el servidor de pruebas de William, sin tocar producción.

## Entregable

- **Informe de línea base**: el bot actual medido en precisión, costo y latencia, con la gráfica y la recomendación de modelo. Va como **Anexo 2** del informe de diciembre: [[Anexo2_Evaluacion.docx]]. No incluye la gráfica ni la recomendación de modelo, que salen de la corrida A3.
- **La medición de tokens funcionando**: está en la rama `feat/linea-base-bot` de `ia-functions`, sin fusionar a `main`. El tablero (Grafana) sigue pendiente.
- Aporta al entregable del contrato "Informes de desempeño, consumo de tokens y optimizaciones" ([[Actividades y entregables]]).

## Fuentes

- [[2026-12-07 Dudas COLFLUX]] (sección 8, flujo de evaluación) y [[2026-12-04 Integración con William]] (diagrama del orquestador).
- [[Motor de IA (ia-functions)#Costo por llamada (tokens)]]: lo que hace hoy el código.
- [[Infraestructura y proveedores de IA#Recomendaciones de la DTI]].

## Resultados de la línea base

Corridas del 11 de diciembre y calificación final del 14. La presentación al equipo fue el 15. Fuente de las fechas: mi mensaje del 21 de diciembre y los resultados guardados de las corridas.

Banco de 118 preguntas (102 calificadas), 3 repeticiones, `gpt-oss-120b` en Cerebras y juez JEV.

| Medida | Resultado |
|---|---|
| Correctas | 63,1 % (entre 62,7 % y 63,7 % en las tres repeticiones) |
| Correctas y parciales | 78,8 % |
| Tiempo de respuesta, mediana | 1,3 s |
| Tiempo de respuesta, 95 % de los casos | menos de 8,8 s |
| Costo de las tres repeticiones, con el juez | 1,41 USD |
| Concordancia del juez con la segunda opinión | 91,2 % (93 de 102); meta 85 %, cumplida |

El informe de diciembre y el Anexo 2 dicen 1,23 USD porque cuentan solo el asistente, sin el juez.

Detalle en [[Motor de IA (ia-functions)#Línea base A0 (diciembre de 2026)]] y en el Anexo 2 ([[Anexo2_Evaluacion.docx]]). Lo que sigue: [[Arquitectura modular del asistente]].

## Avance

- [x] Definir el planteamiento: medición propia, evaluación con banco y juez, Prometheus y Grafana sin Langfuse ✅ 2026-12-07
- [x] Presentar el flujo de evaluación y el diagrama en la reunión de todo el equipo: todos lo aprobaron ([[2026-12-09 Reunión semanal del equipo]]) 📅 2026-12-09 ✅ 2026-12-09
- [x] Recibir de Dani el banco de preguntas y las pruebas: batería de 55 preguntas en 15 categorías ([[Batería de pruebas del asistente]]) ✅ 2026-12-09
- [x] Recibir de Dani el acceso a Cerebras (quedó para el 9 o el 10 de diciembre) 📅 2026-12-10 ✅ 2026-12-15
- [x] Armar la primera versión del banco a partir de la batería, completando lo que le falta, y la rúbrica del revisor: 118 preguntas ([[Banco de evaluación]]) ✅ 2026-12-09
- [x] Calibrar el juez: coincide en el 91,2 % con la segunda opinión de Claude, que calificó la muestra (no fue una persona). Los desacuerdos entre el juez y Claude en las corridas del 11 al 14 los revisé yo a mano ✅ 2026-12-15
- [x] Comprobar el juez con respuestas nuevas, porque se ajustó con las mismas con que se midió ✅ 2026-12-28 → coincide con Claude Opus en el 89,2 %, el 81,2 % y el 89,2 % en tres corridas: cumplió la meta de 85 % en dos. En claridad, el juez y yo no siempre coincidimos: [[Banco de evaluación#Qué tan estricto es el juez con la claridad]]
- [x] Poner al día el banco y la copia de los datos de la plataforma ([[Banco de evaluación#Cambios del 28 de diciembre de 2026]]) ✅ 2026-12-28
- [x] Revisar a mano los 19 desacuerdos de la corrida del 77,5 % ✅ 2026-12-28 → [[Banco de evaluación#Revisión de los 19 desacuerdos]]
- [ ] Revisar los 11 desacuerdos de la última corrida → [[Banco de evaluación#Desacuerdos de la última corrida]]
- [ ] Repetir tres veces la corrida de `un-agente`, con segunda opinión ([[Arquitectura modular del asistente]])
- [x] Primera corrida: línea base con el bot actual, corridas del 11 y calificación final del 14 📅 2026-12-11 ✅ 2026-12-15 → 63,1 % ([[#Resultados de la línea base]])
- [x] Presentar los resultados al equipo ([[2026-12-15 Reunión semanal del equipo]]) ✅ 2026-12-15
- [ ] Auditar con William las 118 preguntas y las causas de las fallas 📅 2026-12-18
- [ ] Correr los demás modelos con llave y armar la gráfica de precisión frente a costo
- [x] Implementar la medición real de tokens y costo por conversación: registro de tokens reales por llamada y por conversación, con alerta cuando el gasto del día pasa un umbral configurable (commit `a5aa89c`). Está en la rama `feat/linea-base-bot` de `ia-functions`, publicada en GitHub, sin fusionar a `main`: no está en producción ✅ 2026-12-21
- [ ] Fusionar `feat/linea-base-bot` a `main`
- [ ] Montar Prometheus y Grafana en el servidor de pruebas, con el tablero de consumo
- [x] Escribir el informe de línea base: hay una versión como artefacto de Claude, con las respuestas completas, y el borrador del Anexo 2 en Word ✅ 2026-12-17

## Lo que aporta al informe

En [[2026-12 Diciembre/Informe|el informe de diciembre]]:
- **Obligación 1 (APIs de IA):** comparación de proveedores y modelos con datos de precisión y costo.
- **Obligación 6 (latencia y desempeño):** medición real de tokens, tiempos y costo; tableros de monitoreo.
- **Obligación 7 (documentación):** el informe de línea base y la metodología de evaluación.
