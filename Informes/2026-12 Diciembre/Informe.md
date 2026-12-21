---
tipo: informe
mes: 2026-12
periodo: "1 al 21 de diciembre de 2026"
consecutivo: 1
estado: borrador
avance_hasta: 2026-12-18
formato_destino: "Formato Informe Actividades TECNICOS.docx (carpeta FORMATOS; lo que está en rojo es lo que se cambia)"
fuente_del_formato: "Reunión con Dani del 9 de diciembre de 2026 (Contrato/2026-12-09 Revisión de documentos administrativos)"
pendientes_del_formato:
  - "Completar las filas con lo que se haga hasta el 21 de diciembre"
  - "Anexo 5 (listas de asistencia) por armar"
---

# Informe de actividades No. 1

| Campo | Valor |
| --- | --- |
| Periodo de presentación del informe | Desde 01/12/2026 hasta 21/12/2026 |
| Contrato de prestación de servicios | PUJ-08677-26 |

## 1. Datos del proyecto

| Campo | Valor |
| --- | --- |
| BPIN | 2024000100129 |
| Nombre del proyecto | Desarrollo de un Sistema Integrado de Observación y Cuantificación de Carbono en páramos y humedales en los municipios de La Chorrera, Leticia, Santiago, Calamar, San José Del Guaviare, Inírida, El Cocuy, Güicán De La Sierra, Choachí, Fómeque, La Calera, Villavicencio, Puerto Lleras, San Luis De Palenque |
| Actividad MGA asociada a sus funciones | Actividad 2.2: Creación de prototipo de plataforma Colflux (gestión de la información). Actividad 2.3: Desarrollar plataforma interactiva (uso de la información) |

## 2. Datos del contrato

| Campo | Valor |
| --- | --- |
| Contratista | Juan Carlos Baez Lizarazo |
| Objeto | Prestar servicios como Especialista Desarrollo AI - Ingeniero de Integración IA/API (TH082) |
| Valor total del contrato | $20.036.960 |
| Fecha de inicio | 01/12/2026 |
| Fecha de terminación | 30/03/2027 |
| Dependencia | Facultad de Estudios Ambientales |

## 3. Balance financiero del contrato

Rubro presupuestal: 08. Talento Humano

| Concepto | Valor |
| --- | --- |
| Valor inicial del contrato | $20.036.960 |
| Valor acumulado pagado al contratista | $0 |
| Valor a pagar en el presente periodo del informe | $5.009.240 |
| Saldo por ejecutar | $15.027.720 |

## 4. Ejecución de actividades frente a las obligaciones durante el periodo reportado

| Obligación contractual | Descripción de actividades realizadas | Medio de verificación | Anexos entrega |
| --- | --- | --- | --- |
| 1. Configurar y mantener la integración con las interfaces de programación de servicios de inteligencia artificial generativa, comerciales y de código abierto. | Revisión de la integración actual del motor de IA con los proveedores de modelos de lenguaje: Cerebras como principal, Groq de respaldo con conmutación automática, y Gemini para el análisis de imágenes. Identificación de los límites de capacidad de las capas gratuitas. Definición, con el equipo, de los proveedores para las pruebas: Cerebras, con el crédito del proyecto, para el modelo evaluado, y un modelo independiente como revisor automático de las respuestas. Integración de los dos servicios en el flujo de evaluación y primera corrida completa con ellos. | Documentos de diagnóstico, de evaluación y de comparación de arquitecturas | Anexo 1. Diagnóstico del motor de IA. Anexo 2. Evaluación del asistente y consumo de tokens. Anexo 3. Comparación de arquitecturas |
| 2. Desarrollar el flujo de generación aumentada por recuperación que conecta el asistente con las bases de datos del proyecto. | Análisis del flujo RAG actual: fuentes (wiki del proyecto, diccionario de campo y archivos subidos), fragmentación, sincronización diaria de la wiki, recuperación y parámetros de producción. Propuesta de indexar solo las secciones públicas de la wiki. | Documento de diagnóstico | Anexo 1. Diagnóstico del motor de IA |
| 3. Implementar la generación de representaciones vectoriales (embeddings) y la búsqueda híbrida sobre la información del proyecto, con modelos multilingües adecuados a los diversos términos usados en las comunidades. | Confirmación del modelo de embeddings en producción (multilingual-e5). Identificación de la ausencia de búsqueda híbrida y de índice vectorial, y propuesta de implementación. Inclusión en el banco de evaluación de preguntas con el lenguaje de las comunidades (sin tildes, abreviaturas, términos locales). | Documentos de diagnóstico y de evaluación | Anexo 1. Diagnóstico del motor de IA. Anexo 2. Evaluación del asistente y consumo de tokens |
| 4. Desarrollar y mantener las herramientas que permiten al asistente consultar en tiempo real los datos de mediciones, sitios y variables ambientales a través de los servicios del backend. | Inventario de las 11 herramientas del asistente (5 que consultan el backend y 6 locales) y de su selección por similitud. Anotación de la herramienta esperada para cada pregunta del banco de evaluación. Identificación de las herramientas de mapeo de columnas con IA que están pendientes de integrar. Evaluación del asistente en las preguntas que consultan datos y herramientas: 73,7 % y 71,4 % de precisión. | Documentos de diagnóstico, de evaluación y de comparación de arquitecturas | Anexo 1. Diagnóstico del motor de IA. Anexo 2. Evaluación del asistente y consumo de tokens. Anexo 3. Comparación de arquitecturas |
| 5. Implementar mecanismos de manejo de contexto, historial de conversación y selección de herramientas, controlando el tamaño de las solicitudes enviadas a los modelos. | Análisis del manejo del historial (ventana de 6 turnos, 30 minutos y 6.000 caracteres) y de la selección de herramientas. Medición del tamaño de las solicitudes: el mensaje de sistema creció a unos 1.100 tokens y desde el segundo turno se declaran todas las herramientas. Medición con el conteo real del proveedor: 9.560 tokens de entrada y 360 de salida por pregunta en promedio, con la entrada como el 93 % del costo. Propuesta de un orquestador con filtro de tema y agentes especializados por intención para reducir el tamaño de cada solicitud. | Documentos de evaluación y de comparación de arquitecturas | Anexo 2. Evaluación del asistente y consumo de tokens. Anexo 3. Comparación de arquitecturas |
| 6. Optimizar latencia y desempeño de las llamadas a servicios de inteligencia artificial, mediante el monitoreo del consumo de tokens, los tiempos de respuesta y las trazas de ejecución. | Revisión de las trazas existentes y del costo por llamada. Diseño de la medición propia de tokens y costo por conversación, con tablero de monitoreo. Diseño del flujo de evaluación de modelos y configuraciones: banco de 118 preguntas con criterios de calificación, revisor automático contrastado con una segunda revisión, corridas comparativas y regla de decisión. El equipo lo aprobó el 9 de diciembre. Implementación del flujo en una rama de desarrollo y ejecución de la línea base del asistente actual (339 respuestas): 63,1 % de precisión sobre 102 preguntas, costo de USD 1,23 y tiempo de respuesta de máximo 1,3 segundos en la mitad de los casos y de máximo 8,8 segundos en el 95 %. El revisor automático coincidió en el 91,2 % con la segunda revisión, hecha con otro modelo. Clasificación de las 38 preguntas con fallas en 8 causas y presentación de los resultados al equipo el 15 de diciembre. | Documentos de evaluación y de comparación de arquitecturas, y presentaciones al equipo | Anexo 2. Evaluación del asistente y consumo de tokens. Anexo 3. Comparación de arquitecturas |
| 7. Documentar la arquitectura de integración de inteligencia artificial e interfaces de programación, incluyendo ejemplos de uso, configuración y lineamientos éticos y técnicos para el uso de inteligencia artificial en el proyecto, incluyendo la protección de datos personales y la validación previa con comunidades. | Elaboración del documento de exploración y diagnóstico del componente de IA, con diagramas de la arquitectura y de los flujos actuales, dudas abiertas y propuestas de cambio. Elaboración del documento de exploración del proyecto: contexto científico, objetivos, fuentes de datos y su recorrido hasta la plataforma, y condiciones de uso de los datos (Parques Nacionales, comunidades, datos personales). Elaboración del documento de comparación entre la arquitectura actual y la propuesta, con el diseño de su evaluación. Identificación de insumos para los lineamientos éticos, como mostrar la zona del reporte y no la ubicación exacta de quien registra. Elaboración del plan de trabajo de las actividades 2.2 y 2.3 para los próximos meses. | Documentos de diagnóstico y de comparación de arquitecturas, y plan de trabajo | Anexo 1. Diagnóstico del motor de IA. Anexo 3. Comparación de arquitecturas. Anexo 4. Plan de trabajo |
| 8. Asistir a reuniones de equipo, mesas de trabajo, comités y otros espacios de encuentro con integrantes del objetivo 2 y las diferentes instituciones y organizaciones que hacen parte del proyecto cuando sea requerido. | Asistencia a las reuniones de introducción del proyecto, donde se explicaron sus componentes: bienvenida y reunión semanal del Objetivo 2 (1 de diciembre), revisión técnica de la plataforma (2 de diciembre), reunión de trabajo del frente de IA (4 de diciembre), reunión de dudas técnicas (7 de diciembre), reunión semanal de todo el equipo, con la presentación de la comparación de arquitecturas y del flujo de evaluación, revisión de los documentos administrativos (9 de diciembre), reunión de trabajo del frente de IA (14 de diciembre), reunión semanal del Objetivo 2, con la presentación de los resultados de la línea base (15 de diciembre), reunión de seguimiento del frente de IA (17 de diciembre) y reunión presencial de balance de 2026 y planeación de 2027 (18 de diciembre). | Listas de asistencia | Anexo 5. Listas de asistencia |

## 5. Anexos

| Anexo | Nombre del archivo | Descripción |
| --- | --- | --- |
| 1 | Anexo1_Diagnostico.pdf | Exploración y diagnóstico del componente de inteligencia artificial |
| 2 | Anexo2_Evaluacion.pdf | Evaluación del asistente: precisión, causas de las fallas, consumo de tokens, costo y tiempo de respuesta |
| 3 | Anexo3_Arquitectura.pdf | Comparación de la arquitectura actual del asistente con la propuesta, y diseño de su evaluación |
| 4 | Anexo4_PlanTrabajo.pdf | Plan de trabajo de las actividades 2.2 y 2.3 |
| 5 | Anexo5_Asistencia.pdf | Listas de asistencia de las reuniones del periodo, ordenadas por fecha |

## 6. Firmas

| Contratista | Investigador principal |
| --- | --- |
| Juan Carlos Baez Lizarazo | Juan Carlos Benavides |
