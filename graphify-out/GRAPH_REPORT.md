# Graph Report - colflux  (2026-12-07)

## Corpus Check
- 14 files · ~7,351 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 3)

## Summary
- 75 nodes · 155 edges · 10 communities
- Extraction: 81% EXTRACTED · 19% INFERRED · 0% AMBIGUOUS · INFERRED: 29 edges (avg confidence: 0.9)
- Token cost: 97,642 input · 0 output

## Graph Freshness
- Built from commit: `a4dba086`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Reglas del vault
- Obligaciones y actividades
- Informe mensual
- Contrato, pago y seguridad social
- Anexos y listas de asistencia
- Formatos y biblioteca
- Contrato PUJ-08677-26
- Pendientes y cierre
- 03 · Evaluación de modelos y medición de consumo
- Proceso mensual de pago

## God Nodes (most connected - your core abstractions)
1. `Actividades y entregables (perfil TH082)` - 16 edges
2. `COLFLUX — Base de conocimiento` - 14 edges
3. `Formatos e informes` - 14 edges
4. `Contrato PUJ-08677-26` - 13 edges
5. `Proceso mensual de pago` - 13 edges
6. `Cierre de diciembre de 2026` - 13 edges
7. `Informe de actividades — Diciembre de 2026` - 12 edges
8. `01 · Exploración del motor de IA` - 11 edges
9. `Informes mensuales` - 11 edges
10. `Preguntas del contrato` - 11 edges

## Surprising Connections (you probably didn't know these)
- `Ejecución frente a las obligaciones contractuales` --shares_data_with--> `Actividades y entregables (perfil TH082)`  [INFERRED]
  Informes/2026-12 Diciembre/Informe.md → Contrato/Actividades y entregables.md
- `Cierre de diciembre de 2026` --conceptually_related_to--> `¿Qué actividad MGA va en el informe (2.2, 2.3)?`  [INFERRED]
  Informes/2026-12 Diciembre/Cierre del mes.md → Contrato/Preguntas del contrato.md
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
Cohesion: 0.40
Nodes (10): Obligación 5: Contexto e historial, Obligación 7: Documentación y lineamientos éticos, Obligación 3: Embeddings y búsqueda híbrida, Obligación 2: Flujo RAG, Obligación 1: Integración con APIs de IA, Obligación 6: Latencia y desempeño, Actividades y entregables (perfil TH082), Obligación 4: Tool calling (+2 more)

### Community 2 - "Informe mensual"
Cohesion: 0.27
Nodes (9): Entregables formales, Modelo "Informe para equipo técnico", ¿Qué actividad MGA va en el informe (2.2, 2.3)?, Balance financiero (08. Talento Humano), Ejecución frente a las obligaciones contractuales, Informe de actividades — Diciembre de 2026, Conversión a Word con pandoc, Informes mensuales (+1 more)

### Community 3 - "Contrato, pago y seguridad social"
Cohesion: 0.29
Nodes (7): Requisitos para cada pago, Seguridad social (IBC 40 %, ARL riesgo 3), ¿DSA o factura electrónica?, DSA (documento soporte), El paquete: 4 piezas, Planilla de seguridad social (PAGADO, IBC visible), Seguridad social: cálculo del IBC y aportes

### Community 4 - "Anexos y listas de asistencia"
Cohesion: 0.29
Nodes (8): Obligación 8: Reuniones, Listas de asistencia en cada reunión, Acta de reunión y lista de asistencia, Anexo del informe (Anexo Técnico), Exploración y diagnóstico del motor de IA (Anexo 1), Exploración del proyecto COLFLUX (Anexo 2), Anexo 3: listas de asistencia firmadas, Anexos del informe de diciembre

### Community 5 - "Formatos y biblioteca"
Cohesion: 0.40
Nodes (5): Biblioteca para contratistas, Formatos de consentimiento, Formatos e informes, Modelo plan de trabajo, Armar mi plan de trabajo

### Community 6 - "Contrato PUJ-08677-26"
Cohesion: 0.33
Nodes (7): Duración de 4 meses, no 6, Contrato PUJ-08677-26, Cláusula de propiedad intelectual, Choque entre el roadmap (WhatsApp en 2027) y el contrato, Alcance de 2.4.3 y 2.4.4 (LICOR 7810 y hardware), Preguntas del contrato, Contradicciones que hay que aclarar

### Community 7 - "Pendientes y cierre"
Cohesion: 0.60
Nodes (5): Pendientes personales, Cierre de diciembre de 2026, COLFLUX — Base de conocimiento, Pendientes (consulta Tasks), Últimas reuniones (consulta Dataview)

### Community 8 - "03 · Evaluación de modelos y medición de consumo"
Cohesion: 0.18
Nodes (10): 03 · Evaluación de modelos y medición de consumo, 1. Evaluación con banco de preguntas y modelo juez, 2. Medición propia de tokens y costo, 3. Prometheus y Grafana livianos, Avance, Entregable, Fuentes, Lo que aporta al informe (+2 more)

### Community 9 - "Proceso mensual de pago"
Cohesion: 0.50
Nodes (4): Las dos fechas de cada mes (día 25 y día 30), Proceso mensual de pago, Reglas para no tener devoluciones, Fechas de diciembre (24 y 30)

## Knowledge Gaps
- **5 isolated node(s):** `Últimas reuniones (consulta Dataview)`, `Balance financiero (08. Talento Humano)`, `Cómo está organizada la carpeta de informes`, `Cláusula de propiedad intelectual`, `Reglas para no tener devoluciones`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 15 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Actividades y entregables (perfil TH082)` connect `Obligaciones y actividades` to `Informe mensual`, `Anexos y listas de asistencia`, `Formatos y biblioteca`, `Contrato PUJ-08677-26`, `Pendientes y cierre`, `03 · Evaluación de modelos y medición de consumo`?**
  _High betweenness centrality (0.259) - this node is a cross-community bridge._
- **What connects `Últimas reuniones (consulta Dataview)`, `Balance financiero (08. Talento Humano)`, `Cómo está organizada la carpeta de informes` to the rest of the system?**
  _5 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Informe de actividades — Diciembre de 2026` connect `Informe mensual` to `Obligaciones y actividades`, `Anexos y listas de asistencia`, `Contrato PUJ-08677-26`, `Pendientes y cierre`, `03 · Evaluación de modelos y medición de consumo`?**
  _High betweenness centrality (0.189) - this node is a cross-community bridge._