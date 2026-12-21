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

## Decisiones

- Una sola arquitectura para todas las entradas, y un solo agente de imágenes con tres instrucciones.
- Las llaves van solo en la configuración privada, una por proveedor.
- Dos planes: primero el motor, sin cambiar el comportamiento; después, los agentes por intención.
- Ningún agente gasta tokens sin mi aval.

## Resultados

- Pruebas automáticas: 1.715 pasan, 18 se omiten y ninguna falla. Las revisiones de CI y de seguridad quedaron aprobadas.
- Una corrida del banco (21 de diciembre): **60,8 % de correctas**, 0,33 USD con el juez. La línea base dio 63,1 % ([[Evaluación y medición de consumo|ficha 03]]).
- El 60,8 % es una cifra **provisional**: una sola repetición, sin segunda opinión y sin revisión mía a mano, porque todavía no he terminado lo que quiero desarrollar.
- Di por buena la corrida porque, en una comparación con un modelo simulado, el código nuevo envió los mismos mensajes que el anterior. Lo más probable es que la diferencia venga de que el modelo responde distinto en Cerebras, pero no está demostrado del todo.
- La prueba con modelos reales fue correcta: un documento, una pregunta, una imagen y una foto de grupo.

## Evidencias

- Rama `feat/arquitectura-modular` de `ia-functions` (último commit `7aa3d89`, del 21 de diciembre).
- Documento `specs/arquitectura-modular.md` de esa rama: formato del archivo, piezas disponibles, validación y manejo de llaves.
- Informe de la corrida, guardado en la máquina de Persephone, fuera de los repositorios.

La rama **no está en GitHub**, así que por ahora nadie más puede verificar estas evidencias.

## Pendiente

- [ ] Publicar la rama `feat/arquitectura-modular`: no está en GitHub ni en producción. La de la línea base sí está en GitHub, pero sin fusionar a `main`.
- [ ] Hacer el segundo plan: el filtro de tema y los agentes por intención (A1 y A2), que todavía no están hechos.
- [ ] Cuando termine el desarrollo, repetir la corrida, pedir la segunda opinión y revisar a mano los desacuerdos.

## Lo que aporta al informe

Va al informe de **enero**, no al [[2026-12 Diciembre/Informe|de diciembre]], que envié el 21 antes de terminar este trabajo. Borrador para copiar:

**Obligación 1**

> Configuración del proveedor y el modelo de cada agente del asistente en un archivo, sin cambiar el código cuando se usan piezas existentes, y con las llaves solo en la configuración privada, una por proveedor. Prueba correcta con modelos reales: un documento, una pregunta, una imagen y una foto de grupo.

**Obligación 5**

> Reorganización del asistente en una arquitectura modular, en una rama de desarrollo: un archivo describe qué agente atiende cada entrada (chat, archivos, imágenes y grupos de Telegram), con sus instrucciones, herramientas y límites. Es la base para medir el filtro de tema y los agentes por intención, que aún no están implementados.

**Obligación 6**

> Implementación, en una rama de desarrollo, del registro de tokens reales por llamada y por conversación, con alerta diaria. La evaluación puede medir cada arquitectura y registra cuál se usó.

Antes de reportar: el 60,8 % es provisional y se reemplaza por la cifra de la corrida final. El informe de diciembre solo mencionó el diseño de la medición de tokens, por eso la implementación entra en enero.

**Obligación 7**

> Documentación técnica de la arquitectura modular: formato del archivo de configuración, piezas disponibles, reglas de validación y manejo de llaves.
