# Graph Report - docs-bitacora-arquitectura-modular  (2026-12-21)

## Corpus Check
- 18 files · ~13,542 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 4 file(s) not represented in the graph (top: (none) 4)

## Summary
- 108 nodes · 191 edges · 10 communities
- Extraction: 85% EXTRACTED · 15% INFERRED · 0% AMBIGUOUS · INFERRED: 29 edges (avg confidence: 0.9)
- Token cost: 97,642 input · 0 output

## Graph Freshness
- Built from commit: `13aaf4e1`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Reglas del vault
- Obligaciones y actividades
- Informe mensual
- Contrato, pago y seguridad social
- 03 · Evaluación de modelos y medición de consumo
- 04 · Comparación de la arquitectura actual con el orquestador propuesto
- Formatos e informes
- Flujo de trabajo con Persephone
- Revisión de documentos administrativos — 9 de diciembre de 2026
- 05 · Arquitectura modular del asistente

## God Nodes (most connected - your core abstractions)
1. `Actividades y entregables (perfil TH082)` - 16 edges
2. `Formatos e informes` - 15 edges
3. `Proceso mensual de pago` - 14 edges
4. `Cierre de diciembre de 2026` - 14 edges
5. `COLFLUX — Base de conocimiento` - 14 edges
6. `Informe de actividades — Diciembre de 2026` - 13 edges
7. `Contrato PUJ-08677-26` - 13 edges
8. `01 · Exploración del motor de IA` - 11 edges
9. `Informes mensuales` - 11 edges
10. `Pendientes personales` - 11 edges

## Surprising Connections (you probably didn't know these)
- `Ejecución frente a las obligaciones contractuales` --shares_data_with--> `Actividades y entregables (perfil TH082)`  [INFERRED]
  Informes/2026-12 Diciembre/Informe.md → Contrato/Actividades y entregables.md
- `Anexo 3: listas de asistencia firmadas` --implements--> `Listas de asistencia en cada reunión`  [INFERRED]
  Informes/2026-12 Diciembre/Cierre del mes.md → Contrato/Contrato PUJ-08677-26.md
- `Informe de actividades — Diciembre de 2026` --shares_data_with--> `Contrato PUJ-08677-26`  [INFERRED]
  Informes/2026-12 Diciembre/Informe.md → Contrato/Contrato PUJ-08677-26.md
- `Informes mensuales` --references--> `Anexo del informe (Anexo Técnico)`  [INFERRED]
  Informes/Informes.md → Contrato/Formatos e informes.md
- `Confidencialidad: sin datos científicos, código ni Anexos en el repo` --rationale_for--> `Cláusula de confidencialidad`  [INFERRED]
  CLAUDE.md → Contrato/Contrato PUJ-08677-26.md

## Hyperedges (group relationships)
- **Anexos del informe de diciembre** — informes_2026_12_diciembre_informe_anexos, informes_2026_12_diciembre_actividades_01_exploración_del_motor_de_ia_exploración_del_motor_de_ia_diagnostico, informes_2026_12_diciembre_actividades_02_exploración_del_proyecto_exploración_del_proyecto_documento, informes_2026_12_diciembre_cierre_del_mes_anexo3_asistencia [EXTRACTED 1.00]
- **Las 8 obligaciones contractuales del perfil TH082** — contrato_actividades_y_entregables_integracion_apis_ia, contrato_actividades_y_entregables_flujo_rag, contrato_actividades_y_entregables_embeddings_busqueda_hibrida, contrato_actividades_y_entregables_tool_calling, contrato_actividades_y_entregables_contexto_historial, contrato_actividades_y_entregables_latencia_desempeno, contrato_actividades_y_entregables_documentacion_lineamientos, contrato_actividades_y_entregables_reuniones [EXTRACTED 1.00]
- **Paquete mensual de cobro (informe, anexos, planilla y DSA)** — contrato_proceso_mensual_de_pago_paquete_4_piezas, contrato_formatos_e_informes_informe_para_equipo_tecnico, contrato_formatos_e_informes_anexo_del_informe, contrato_proceso_mensual_de_pago_planilla_seguridad_social, contrato_proceso_mensual_de_pago_dsa [EXTRACTED 1.00]

## Communities (10 total, 0 thin omitted)

### Community 0 - "Reglas del vault"
Cohesion: 0.29
Nodes (3): Convenciones de esta base de conocimiento, Cláusula de confidencialidad, Mapa de la base de conocimiento

### Community 1 - "Obligaciones y actividades"
Cohesion: 0.25
Nodes (14): Obligación 5: Contexto e historial, Obligación 7: Documentación y lineamientos éticos, Obligación 3: Embeddings y búsqueda híbrida, Obligación 2: Flujo RAG, Obligación 1: Integración con APIs de IA, Obligación 6: Latencia y desempeño, Actividades y entregables (perfil TH082), Obligación 8: Reuniones (+6 more)

### Community 2 - "Informe mensual"
Cohesion: 0.24
Nodes (8): Entregables formales, Modelo "Informe para equipo técnico", Balance financiero (08. Talento Humano), Ejecución frente a las obligaciones contractuales, Informe de actividades — Diciembre de 2026, Conversión a Word con pandoc, Informes mensuales, Cómo está organizada la carpeta de informes

### Community 3 - "Contrato, pago y seguridad social"
Cohesion: 0.20
Nodes (11): Requisitos para cada pago, Seguridad social (IBC 40 %, ARL riesgo 3), Anexo del informe (Anexo Técnico), DSA (documento soporte), El paquete: 4 piezas, Planilla de seguridad social (PAGADO, IBC visible), Seguridad social: cálculo del IBC y aportes, Exploración y diagnóstico del motor de IA (Anexo 1) (+3 more)

### Community 4 - "03 · Evaluación de modelos y medición de consumo"
Cohesion: 0.18
Nodes (11): 03 · Evaluación de modelos y medición de consumo, 1. Evaluación con banco de preguntas y modelo juez, 2. Medición propia de tokens y costo, 3. Prometheus y Grafana livianos, Avance, Entregable, Fuentes, Lo que aporta al informe (+3 more)

### Community 5 - "04 · Comparación de la arquitectura actual con el orquestador propuesto"
Cohesion: 0.25
Nodes (8): 04 · Comparación de la arquitectura actual con el orquestador propuesto, Avance, Entregable, Fuentes, Hallazgos, Lo que aporta al informe, Objetivo, Planteamiento

### Community 6 - "Formatos e informes"
Cohesion: 0.19
Nodes (22): Duración de 4 meses, no 6, Contrato PUJ-08677-26, Cláusula de propiedad intelectual, Biblioteca para contratistas, Formatos e informes, Modelo plan de trabajo, Armar mi plan de trabajo, Choque entre el roadmap (WhatsApp en 2027) y el contrato (+14 more)

### Community 7 - "Flujo de trabajo con Persephone"
Cohesion: 0.33
Nodes (5): Agentes de COLFLUX, Cómo se trabaja, Flujo de trabajo con Persephone, Proyectos, Reglas que no cambian

### Community 8 - "Revisión de documentos administrativos — 9 de diciembre de 2026"
Cohesion: 0.29
Nodes (7): El informe de actividades, Envío y cobro, Listas de asistencia, Los anexos, Otros, Plan de trabajo, Revisión de documentos administrativos — 9 de diciembre de 2026

### Community 9 - "05 · Arquitectura modular del asistente"
Cohesion: 0.25
Nodes (8): 05 · Arquitectura modular del asistente, Decisiones, Evidencias, Lo que aporta al informe, Objetivo, Pendiente, Qué se hizo, Resultados

## Knowledge Gaps
- **5 isolated node(s):** `Balance financiero (08. Talento Humano)`, `Cómo está organizada la carpeta de informes`, `Cláusula de propiedad intelectual`, `Reglas para no tener devoluciones`, `Últimas reuniones (consulta Dataview)`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 41 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Informe de actividades — Diciembre de 2026` connect `Informe mensual` to `Obligaciones y actividades`, `Contrato, pago y seguridad social`, `Formatos e informes`?**
  _High betweenness centrality (0.273) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Cierre de diciembre de 2026` (e.g. with `¿Qué actividad MGA va en el informe (2.2, 2.3)?` and `Pendientes (consulta Tasks)`) actually correct?**
  _`Cierre de diciembre de 2026` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Balance financiero (08. Talento Humano)`, `Cómo está organizada la carpeta de informes`, `Cláusula de propiedad intelectual` to the rest of the system?**
  _5 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Actividades y entregables (perfil TH082)` connect `Obligaciones y actividades` to `Informe mensual`, `Formatos e informes`?**
  _High betweenness centrality (0.200) - this node is a cross-community bridge._
- **Why does `03 · Evaluación de modelos y medición de consumo` connect `03 · Evaluación de modelos y medición de consumo` to `Informe mensual`?**
  _High betweenness centrality (0.167) - this node is a cross-community bridge._