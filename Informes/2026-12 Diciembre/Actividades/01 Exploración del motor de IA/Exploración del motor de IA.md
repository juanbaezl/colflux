---
tipo: actividad
mes: 2026-12
estado: en curso
inicio: 2026-12-02
obligaciones: [1, 2, 3, 4, 5, 6, 7]
anexo: "Anexo1_Diagnostico.pdf"
---
# 01 · Exploración del motor de IA

## Objetivo

Dejar por escrito qué entiendo del proyecto y del componente de IA, qué dudas quedan, cómo funciona hoy el bot (código y orquestación de los agentes) y qué cambios propongo **sin romper lo que ya existe**: las mismas variables de entorno, endpoints, nombres de herramientas y tablas.

Es lo primero que pidieron [[Daniel Ubaque]] y [[Milena González]] en la [[2026-12-02 Revisión de la plataforma]]: revisar los procesos actuales antes de cambiar nada. Sirve también como material para el cuestionario del lunes 7 de diciembre.

## Entregable

**[[Documentos#Exploración del motor de IA|Exploración y diagnóstico del motor de IA]]** (el HTML está en `Equipo IA/Documentos/`), un HTML que se abre en el navegador. Obsidian no lo muestra: hay que abrirlo desde el explorador de archivos. Sigue la estructura del anexo oficial, así que impreso a PDF queda como el **Anexo 1** del informe de diciembre.

Contiene:
1. Lo que entiendo del proyecto y de mi rol.
2. La arquitectura actual (diagrama).
3. El flujo de una pregunta en `/chat`, paso a paso según el código.
4. La orquestación actual: qué componentes llaman a un modelo y cuándo.
5. Los flujos de subida de archivos y de los grupos de observación de Telegram.
6. El diagnóstico: lo que está bien y lo que falta.
7. Las dudas abiertas.
8. Las propuestas, con lo que se mantiene igual, una prioridad y un orden.

## Fuentes

- Código de `ia-functions` en `main` (commit `633e716`, 2 de diciembre de 2026), más `backend` y `frontend`.
- [[Motor de IA (ia-functions)]], [[Carga de datos y plantillas]], [[Infraestructura y proveedores de IA]] y [[Anexo 2 - Documento técnico]].
- [[2026-12-01 Reunión de inicio]], [[2026-12-01 Reunión semanal OB2]] y [[2026-12-02 Revisión de la plataforma]].

## Avance

- [x] Leer el código y armar los diagramas de los flujos actuales ✅ 2026-12-02
- [x] Primera versión del documento (v0.1) ✅ 2026-12-02
- [ ] Revisarlo con [[William Herrera]] y repartir los frentes
- [ ] Validar los diagramas con [[Daniel Ubaque]] y corregir lo que haya entendido mal
- [ ] Incorporar las respuestas del lunes 7 de diciembre (v0.2)
- [ ] Exportarlo a PDF como Anexo 1 para el informe 📅 2026-12-23

## Lo que aporta al informe

Una o dos frases por obligación (1 a 7) en [[2026-12 Diciembre/Informe|el informe de diciembre]]: análisis de proveedores, RAG, embeddings, herramientas, historial, métricas y documentación.
