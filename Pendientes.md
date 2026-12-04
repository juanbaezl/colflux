---
tipo: seguimiento
---
# Pendientes

Las tareas usan el formato del plugin Tasks: `📅` es la fecha límite y `⏫` marca prioridad alta. [[Inicio]] las muestra ordenadas por fecha.

## Arranque (diciembre 2026)

- [x] Reunión técnica de seguimiento con el equipo 📅 2026-12-02 ✅ 2026-12-02 → [[2026-12-02 Revisión de la plataforma]]
- [x] Leer la parte del Anexo 2 sobre herramientas de IA y llevar dudas concretas a la reunión técnica 📅 2026-12-02 ✅ 2026-12-02
- [ ] **Armar el cuestionario de dudas para la reunión del lunes**, como hizo el equipo de diseño. Listo en [[2026-12-07 Cuestionario técnico]], con 25 preguntas ([[2026-12-02 Revisión de la plataforma#Acuerdos y logística]]) 📅 2026-12-07 ⏫
- [ ] Leer la [[Exploración del proyecto]] y elegir qué preguntas candidatas (sección 14) se llevan y a quién. Ya pasaron cinco al cuestionario (21 a 25); faltan por decidir la 3 (2.4.3 y 2.4.4) y la 6 (archivos duplicados) 📅 2026-12-07
- [ ] Reunirme con [[William Herrera]] para repartir los frentes y preparar las dudas, quizá el viernes 📅 2026-12-04
- [ ] Pedirle a [[Daniel Ubaque]] las **recomendaciones de seguridad de la DTI** y su **anexo con el flujo de pruebas del modelo** 📅 2026-12-04
- [ ] Revisar a fondo los procesos actuales del motor de IA y proponer mejoras, qué reutilizar y qué cambiar. Es lo primero que pidió Dani ([[Motor de IA (ia-functions)]])
- [ ] Hacer el **diagrama de flujo del orquestador**: detectar el tipo de entrada, filtrar el tema, clasificar y pasar a agentes especializados, con un auditor. Incluir el costo en tokens de cada paso ([[Motor de IA (ia-functions)#Propuesta de orquestador (2 de diciembre de 2026)]])
- [ ] Proponer la **evaluación automática**: un banco de preguntas versionado y un modelo como juez que califique a Cerebras. Para Whisper: transcripciones de referencia y extracción automática de los términos que falla. Documentarlo para la wiki
- [ ] Probar en el asistente, como anónimo, si muestra la lista de archivos subidos y la ubicación del dispositivo. Usar una foto mía, subida con sesión de reportador, para no tocar datos de otras personas ([[Hallazgos de seguridad y calidad]], hallazgo 7)
- [ ] Armar el conjunto de audios de referencia para evaluar Whisper (lo actual frente a `hotwords`, glosario por sitio, baja confianza y un modelo más grande) ([[Motor de IA (ia-functions)#Transcripción con Whisper]])
- [ ] Proponer una política de retención para `messages` y un vencimiento para `pending_confirmations` (actividades 5 y 7) ([[Motor de IA (ia-functions)#Lo que falta (verificado en el código)]])
- [ ] Proponer la CI en los PR: pruebas, Bandit y revisión con criterios OWASP ([[Arquitectura y repositorios#Flujo de trabajo con Git]])
- [ ] Revisar Graphify, CodeGraph y CocoIndex, que recomendó William para gastar menos tokens al programar con agentes
- [ ] Proponer la arquitectura de máquinas para el segundo prototipo (frontend, backend, IA y GPU), dentro de los créditos autorizados ([[Infraestructura y proveedores de IA#Infraestructura actual y próxima fase]])
- [ ] Aceptar la invitación a la organización `colflux` en GitHub, antes de que expire, y revisar los repositorios y los flujos de GitHub Actions ([[Recursos y accesos#GitHub]]) 📅 2026-12-09 ⏫
- [x] Revisar el **Anexo 2** (documento técnico general) y anotar dudas técnicas en [[Preguntas abiertas]] 📅 2026-12-15 ✅ 2026-12-02 → [[Anexo 2 - Documento técnico]]
- [x] ~~Pedirle a [[Milena González]] el Anexo 5~~: era el Anexo 2 ✅ 2026-12-02
- [x] Registrarme en [colflux.com](https://colflux.com) y probar el asistente. Llevar preguntas puntuales a la reunión técnica ([[Asistente IA y bot]]) 📅 2026-12-02 ✅ 2026-12-02 → no tiene barreras de tema
- [ ] Proponer una herramienta o un enfoque para el ETL de archivos semiestructurados. El equipo pidió ayuda explícitamente ([[Retos técnicos#1. Estandarización y ETL de datos semiestructurados]])
- [ ] Investigar qué tan legal es que el bot tome la última ubicación registrada del dispositivo. Es una idea de [[William Herrera]], que me preguntó si yo sabía algo del tema ([[Retos técnicos#3. Geolocalización, privacidad y marco legal]])
- [ ] Evaluar opciones técnicas y legales para capturar la ubicación y los metadatos (EXIF, marca de tiempo) en cada tipo de entrada: fotos, audios, archivos y texto ([[Retos técnicos#3. Geolocalización, privacidad y marco legal]])
- [ ] Pedir la diapositiva con los sitios de trabajo de cada aliado ([[Aliados]])
- [ ] Revisar el mapeo manual en "Gestión de datos" antes de proponer el ETL. Los conjuntos de RENARE ya están en la carpeta compartida ([[Carga de datos y plantillas#Los conjuntos "fácil" y "difícil"]])
- [ ] Preguntarle a [[Viviana Bautista]] cómo funcionan las capas de la carga (pendiente → promovido, "bronce") y el modelo de datos ([[Carga de datos y plantillas]])
- [ ] Responder el ejercicio de fotos de Telegram (dos grupos más, cuatro fotos) ([[Asistente IA y bot#Monitoreo participativo (con el Objetivo 3)]])
- [ ] Confirmar que Milena me agregó al grupo de WhatsApp del Objetivo 2
- [x] Probar el chat en `https://colflux.com` con la consola del navegador abierta ([[Motor de IA (ia-functions)#Hallazgos de riesgo]]) 📅 2026-12-03 ✅ 2026-12-03 → no falla en producción
- [ ] Clonar `backend`, `ia-functions` y `frontend`, y levantarlos en local con la guía de la wiki ([[Arquitectura y repositorios#Desarrollo local]])
- [x] Leer el código de `ia-functions`, `backend` y `frontend` ✅ 2026-12-02
- [ ] Reportar en privado a [[Daniel Ubaque]] y [[Viviana Bautista]] los hallazgos de seguridad 1 a 7 ([[Hallazgos de seguridad y calidad]]) 📅 2026-12-04 ⏫
- [x] Confirmar qué `EMBEDDING_MODEL` y qué `LLM_PROVIDER` corren en producción ✅ 2026-12-02 → e5 multilingüe y Cerebras ([[Motor de IA (ia-functions)]])
- [ ] Diseñar la búsqueda híbrida (pgvector + texto en español de PostgreSQL) y un índice vectorial, siguiendo el formato de las specs del repo (actividad 3) ([[Motor de IA (ia-functions)#RAG y embeddings]])
- [ ] Proponer que el historial del chat se derive del token verificado y no del `usuario` que manda el cliente (actividades 5 y 7) ([[Hallazgos de seguridad y calidad]])
- [ ] Proponer métricas agregadas de tokens y latencia, a partir de las trazas que ya existen. Es la base del informe periódico de desempeño del contrato (actividad 6) ([[Motor de IA (ia-functions)#Costo por llamada (tokens)]])
- [ ] Hablar con [[Milena González]] sobre el choque entre el roadmap (WhatsApp en 2027) y mi contrato (hasta marzo de 2027) ([[Catálogo de funcionalidades y roadmap]])
- [x] Descargar de la carpeta `Formatos` los modelos de plan de trabajo e informe mensual ✅ 2026-12-02 → [[Formatos e informes]]
- [ ] Armar mi plan de trabajo con el `Modelo plan de trabajo.xlsx`, usando mis subactividades del plan del Objetivo 2 ([[Plan de trabajo OE2#Mis subactividades dentro del contrato (1 de diciembre de 2026 a 30 de marzo de 2027)]])
- Cierre y cobro de diciembre (informe el 24, planilla el 29, paquete el 30): las tareas están en [[2026-12 Diciembre/Cierre del mes|Cierre del mes]].
- [ ] Verificar que el RUT y la certificación bancaria estén vigentes ([[Proceso mensual de pago#Reglas para no tener devoluciones]])
- [ ] Confirmar con [[Liana Padilla]] o [[César Melo]] qué planilla va en el primer cobro (diciembre o noviembre) y si recibo DSA o debo emitir factura electrónica ([[Preguntas abiertas]])
- [ ] Aclarar con [[Milena González]] el alcance de las subactividades 2.4.3 y 2.4.4 (LICOR 7810 y hardware) ([[Plan de trabajo OE2]])
- [ ] Usar las transcripciones, los glosarios y el diccionario del sprint de mayo como conjunto de evaluación de embeddings y búsqueda híbrida ([[Plan de trabajo OE2#Sprint de mayo de 2026 (Scrum)]])
- [ ] Empezar el borrador de los lineamientos éticos a partir de las brechas identificadas ([[Insumos para lineamientos éticos]])

## Recurrentes

- Reunión semanal del Objetivo 2, los martes de 11:30 a. m. a 1:00 p. m., con los avances de la semana ([[Objetivo 2#Ritmo de trabajo]]).
- Firmar la lista de asistencia en cada reunión ([[Contrato PUJ-08677-26#Cláusulas críticas]]).
- **Día 25:** informe en Word al equipo técnico. **Día 30, antes de las 11:30 a. m.:** paquete en PDF al equipo administrativo. Si el día no es hábil, la entrega se adelanta al día hábil anterior ([[Proceso mensual de pago]]).
