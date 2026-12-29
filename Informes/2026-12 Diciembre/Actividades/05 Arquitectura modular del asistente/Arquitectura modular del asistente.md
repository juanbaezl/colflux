---
tipo: actividad
mes: 2026-12
estado: en curso
inicio: 2026-12-21
obligaciones: [1, 5, 6, 7]
---
# 05 · Arquitectura modular del asistente

## Objetivo

Poder cambiar la arquitectura del asistente, o el modelo de cada agente, en un archivo de configuración, y medir cada variante con la evaluación de la [[Evaluación y medición de consumo|ficha 03]]. Con eso podré comparar después las arquitecturas de la [[Comparación de arquitecturas|ficha 04]].

## Qué se hizo

21 de diciembre de 2026:

- Trabajé el plan de Persephone «Arquitectura modular del asistente (motor configurable por YAML)», del proyecto `ia-functions-colflux`, en la rama `feat/arquitectura-modular`, que parte de `feat/linea-base-bot`.
- Todo el asistente (chat, archivos, imágenes y grupos de Telegram) quedó descrito en un archivo YAML. La arquitectura y el modelo de cada agente se cambian ahí, sin tocar código, siempre que se usen piezas que ya existen.
- La evaluación puede medir cada arquitectura y deja registrado cuál se usó.

22 de diciembre de 2026:

- Hice el segundo plan: el filtro de tema y los agentes por intención, con JEV como clasificador. Medido, dio menos que la línea base, así que lo dejé en pausa.
- Lo reemplacé por `un-agente`: un solo agente que consulta y responde, con las herramientas que corresponden a los temas de la pregunta.
- El bot dejó de leer las secciones internas de la wiki.

28 de diciembre de 2026:

- Revisé los errores de `un-agente` y los corregí con reglas generales, sobre todo en el código.
- Puse al día el banco y la copia de los datos, y corregí la regla que castigaba búsquedas que el modelo no había pedido.
- Acorté las instrucciones para gastar menos tokens.
- Decidí que el bot responda solo con sus fuentes, y corregí las fallas que quedaban. En el ensayo inventó menos (de 11 afirmaciones a 3), con una nota parecida. Lo comprobé con el modelo real en una corrida completa: 78,4 %.
- Leí a ciegas 21 respuestas para saber qué tan estricto es el juez con la claridad.

El detalle técnico está en [[Motor de IA (ia-functions)#Un solo agente (28 de diciembre de 2026)]].

## Decisiones

- Una sola arquitectura para todas las entradas, y un solo agente de imágenes con tres instrucciones.
- Las llaves van solo en la configuración privada, una por proveedor.
- Dos planes: primero el motor, sin cambiar el comportamiento; después, los agentes por intención.
- Ningún agente gasta tokens sin mi aval.
- Un solo agente en lugar de varios (22 de diciembre).
- Los arreglos deben ser generales, no a la medida del banco, y se comparan antes y después con todo el banco (28 de diciembre).
- Si preguntan por un nombre, el bot responde por todo el lugar (28 de diciembre).
- No hago una segunda corrida por ahora. Quedan cinco fallas con arreglo propuesto, que todavía no he aprobado (29 de diciembre).

## Resultados

**Al 28 de diciembre:** `un-agente` va en **78,4 % de correctas**, frente al 63,1 % de la línea base, y usa 41 % menos tokens de entrada por pregunta. Todas las corridas y cómo leerlas: [[Banco de evaluación#Avance de las corridas]].

- También es **provisional**: es una sola repetición. El juez y la segunda opinión coinciden en 89,2 %, sobre la meta de 85 %. Parte de la subida viene de corregir el banco y la regla de medición, no del bot.
- Frente a la corrida anterior (77,5 %) la nota casi no cambió: inventa menos, pero dice más veces «no encontré» cuando sí hay información.
- Pruebas automáticas: 3.906 pasan, 26 se omiten y ninguna falla.

**Al 21 de diciembre**, solo con el motor nuevo:

- Pruebas automáticas: 1.715 pasan, 18 se omiten y ninguna falla. Además, pasó por chequeos automáticos y de seguridad.
- Una corrida del banco (21 de diciembre): **60,8 % de correctas**, 0,33 USD con el juez. La línea base dio 63,1 % ([[Evaluación y medición de consumo|ficha 03]]).
- El 60,8 % es una cifra **provisional**: una sola repetición, sin segunda opinión y sin revisión mía a mano, porque todavía no he terminado lo que quiero desarrollar.
- Di por buena la corrida porque, en una comparación con un modelo simulado, el código nuevo envió los mismos mensajes que el anterior. Lo más probable es que la diferencia venga de que el modelo responde distinto en Cerebras, pero no está demostrado del todo.
- La prueba con modelos reales fue correcta: un documento, una pregunta, una imagen y una foto de grupo.

## Evidencias

- Rama `feat/arquitectura-modular` de `ia-functions` (último commit `b6330b5`). Los cambios del 28 de diciembre **no tienen commit**: están solo en mi equipo.
- Documento `specs/arquitectura-modular.md` de esa rama: formato del archivo, piezas disponibles, validación y manejo de llaves.
- Informe de la corrida del 21, guardado en la máquina de Persephone, fuera de los repositorios.
- Resultados e informes de las corridas del 21 al 28 de diciembre, en `evaluacion/resultados/` de mi equipo; git ignora esa carpeta.

La rama **no está en GitHub**, así que por ahora nadie más puede verificar estas evidencias.

## Pendiente

- [ ] Hacer commit de los cambios del 28 de diciembre
- [ ] Publicar la rama `feat/arquitectura-modular`: no está en GitHub ni en producción. La de la línea base sí está en GitHub, pero sin fusionar a `main`.
- [x] Hacer el segundo plan: el filtro de tema y los agentes por intención (A1 y A2) ✅ 2026-12-22 → dio 43,1 % y quedó en pausa; lo reemplaza `un-agente`
- [x] Decidir si el bot responde con conocimiento general o solo con sus fuentes ✅ 2026-12-28 → solo con sus fuentes
- [x] Comprobar con el modelo real los arreglos del 28 de diciembre ✅ 2026-12-28 → 78,4 %
- [ ] Decidir si hago los cinco arreglos propuestos: [[Motor de IA (ia-functions)#Un solo agente (28 de diciembre de 2026)]]
- [ ] Cuando termine el desarrollo, repetir la corrida, pedir la segunda opinión y revisar a mano los desacuerdos.

## Lo que aporta al informe

Va al informe de **enero**, no al [[2026-12 Diciembre/Informe|de diciembre]], que envié el 21 antes de terminar este trabajo. Borrador para copiar:

**Obligación 1**

> Configuración del proveedor y el modelo de cada agente del asistente en un archivo, sin cambiar el código cuando se usan piezas existentes, y con las llaves solo en la configuración privada, una por proveedor. Prueba correcta con modelos reales: un documento, una pregunta, una imagen y una foto de grupo.

**Obligación 5**

> Reorganización del asistente en una arquitectura modular, en una rama de desarrollo: un archivo describe qué agente atiende cada entrada (chat, archivos, imágenes y grupos de Telegram), con sus instrucciones, herramientas y límites. Sobre esa base se implementaron y compararon un filtro de tema, una variante con agentes por intención y otra con un solo agente, que fue la de mejor resultado.

**Obligación 6**

> Implementación, en una rama de desarrollo, del registro de tokens reales por llamada y por conversación, con alerta diaria. La evaluación puede medir cada arquitectura y registra cuál se usó. En la última corrida, la variante de un solo agente dio 78,4 % de respuestas correctas, frente a 63,1 % de la línea base, con 41 % menos tokens de entrada por pregunta.

Antes de reportar: el 78,4 % es provisional y se reemplaza por la cifra de la corrida final. El informe de diciembre solo mencionó el diseño de la medición de tokens, por eso la implementación entra en enero.

**Obligación 7**

> Documentación técnica de la arquitectura modular: formato del archivo de configuración, piezas disponibles, reglas de validación y manejo de llaves.
