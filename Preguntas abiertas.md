---
tipo: seguimiento
---
# Preguntas abiertas

Son dudas detectadas al armar la base. Cuando una se resuelve, el dato pasa a su nota y la pregunta se tacha aquí, indicando de dónde salió la respuesta.

## Técnicas

- ~~¿Qué modelo se usa para analizar imágenes, y qué `LLM_PROVIDER` está activo?~~ Gemini Flash para las imágenes; Cerebras como principal y Groq de respaldo (lo dijo Dani en la [[2026-12-02 Revisión de la plataforma]]).
- ¿Cuánto se autorizó el 1 de diciembre para el segundo prototipo, y en qué máquinas se va a gastar? ¿Dos o tres? ¿Alguna con GPU? ([[Infraestructura y proveedores de IA#Infraestructura actual y próxima fase]])
- ¿Qué dicen exactamente las recomendaciones de seguridad de la DTI? ¿Cuándo es la revisión de vulnerabilidades? ([[Infraestructura y proveedores de IA#Infraestructura actual y próxima fase]])
- ¿Qué modelo de Whisper corre en producción? El código dice `small` y Dani dijo "el más básico" ([[Motor de IA (ia-functions)#Bot de Telegram y grupos de observación]]).
- ¿Quiénes son el diseñador y la programadora que entraron al frontend hace un mes? ¿Son [[Fabio Rodríguez]] y otra persona? ([[2026-12-02 Revisión de la plataforma]])
- ~~¿Dónde se guarda la información no estructurada (fotos)?~~ Los archivos del chat van a un bucket de Lightsail, y los documentos indexados a Postgres + pgvector ([[Motor de IA (ia-functions)]]).
- ¿Por qué se apagó Insights IA el 20 de septiembre de 2026 (commit `7acfa13`)? ¿Fue por costo, por estabilidad o por calidad? Condiciona qué proveedor usar ([[Catálogo de funcionalidades y roadmap]]).
- El roadmap deja WhatsApp y la IA ampliada para abril–septiembre de 2027, pero mi contrato termina el 30 de marzo de 2027. ¿Qué se adelanta? ([[Catálogo de funcionalidades y roadmap]])
- ¿El chat falla de verdad en `https://colflux.com` por la ruta `http:/ia`? Hay que confirmarlo en el navegador ([[Motor de IA (ia-functions)#Hallazgos de riesgo]]).
- ~~¿Se puede cambiar el modelo de embeddings por uno multilingüe?~~ El código ya soporta `multilingual-e5-base` y reindexa solo (spec `embeddings-espanol.md`). ~~¿Cuál `EMBEDDING_MODEL` corre en producción?~~ `multilingual-e5`, con fragmentos de unos 900 caracteres (Dani, [[2026-12-02 Revisión de la plataforma]]).
- ¿Qué valor tiene `VITE_API_URL` en el `.env` del servidor? El valor `http:/ia` no está en el repo; parece un error de tipeo ([[Hallazgos de seguridad y calidad]]).
- ¿Ya se cargó en producción el diccionario de campo v2, el que tiene reglas cuantitativas? ([[Motor de IA (ia-functions)]])
- ¿Dónde está la batería de pruebas `pruebas-ia/bateria.py`? ¿Se puede versionar como pruebas automáticas? Dani dice que la evaluación ha sido manual y no está documentada; va a compartir un anexo con el flujo ([[Motor de IA (ia-functions)]]).
- **¿Es intencional que el asistente le muestre a cualquiera lo que otros suben?** Hoy cualquier persona, incluso sin sesión en la web o por Telegram, puede:
  - pedir la lista de **todos** los archivos subidos;
  - ver la **ubicación desde donde se subió cada uno**, incluidas las coordenadas del dispositivo con su precisión en metros.

  Además del tema de privacidad, listar todo sin filtro puede generar carga innecesaria en el servidor y gastar tokens. Si no es intencional: ¿se limita la lista a quien subió el archivo o a reportadores, se quitan del índice las coordenadas del dispositivo y se pagina la lista? ([[Motor de IA (ia-functions)#Subida de archivos desde el chat]])
- **¿Cuánto tiempo se deben guardar las conversaciones del chat?** Hoy `messages` guarda el texto completo de cada turno para siempre, sin forma de pedir que se borre. ¿Se define un plazo (por ejemplo, 90 días) o se anonimiza después de un tiempo? Hay que decidirlo con el equipo de ética y con jurídica ([[Motor de IA (ia-functions)#Lo que falta (verificado en el código)]], [[Insumos para lineamientos éticos]]).
- ¿Quién debe revisar una carga mapeada por IA antes de importarla? Hoy nadie asigna `validado_por` ([[Carga de datos y plantillas#Qué dice el código (2 de diciembre de 2026)]]).
- ¿Las mediciones que se dictan por chat (tabla `mediciones_chat`, estado `pendiente_etl`) cómo y cuándo pasan a la plataforma? Falta un endpoint de escritura con campo de origen en el backend ([[Backend y frontend (código)]]).
- ¿El hilo de la importación del ETL y el bug de `hoja` vacía en `ia-carga` con Excel ya se probaron de punta a punta? ([[Hallazgos de seguridad y calidad]])
- ¿Se reproyectan los sitios que vienen en EPSG 4686 o 4674? Hoy se guardan como 4326 ([[Backend y frontend (código)]]).
- ¿Cuál es la unidad canónica de cada gas? Sin esa decisión, el geoportal promedia unidades distintas ([[Motor de IA (ia-functions)]]).
- ~~¿Quiénes son "los chicos" con los que se trabajó la estructura de datos la mañana del 1 de diciembre?~~ Probablemente el frente de datos: [[Andrea Chaparro]] y [[Jenny Díaz]] presentaron sus pruebas de carga en la [[2026-12-01 Reunión semanal OB2]].
- ~~¿Qué stack tiene el backend?~~ Django + DRF + PostGIS en AWS Lightsail ([[Stack técnico]], según la wiki).
- ~~¿En qué repositorios están el asistente y el bot de Telegram?~~ Los dos en [`ia-functions`](https://github.com/colflux/ia-functions) ([[Motor de IA (ia-functions)]]).
- ~~¿Ya existe un modelo de datos unificado?~~ Sí: hay entidades y plantillas por metodología. Ver [[Carga de datos y plantillas]] ([[2026-12-01 Reunión semanal OB2]]).
- ~~¿La carga usa capas tipo medallion?~~ Es una propuesta escrita en la wiki (bronce, plata, oro), todavía no decidida. Sigue abierto qué se implementó de verdad en `/etl/upload-bronce` y en la "promoción" (preguntarle a [[Viviana Bautista]]) ([[Carga de datos y plantillas]]).
- ~~¿Qué es la plantilla "MOM"?~~ Materia orgánica muerta (wiki).
- ~~¿Qué es RENARE?~~ El Registro Nacional de Reducción de Emisiones de GEI. El conjunto "fácil" recomendado es "Recuperación de suelos degradados" (34 fincas) ([[Carga de datos y plantillas#RENARE y datos externos]]). Falta confirmar cuál es el "difícil".
- ~~¿Qué servicios de nube se decidió comprar el 1 de diciembre?~~ Se autorizaron créditos de AWS para el segundo prototipo, para crear entre una y tres máquinas. **Sigue abierto:** si va a haber GPU propia o LLM por API; la DTI también pidió decidirlo ([[Infraestructura y proveedores de IA#Infraestructura actual y próxima fase]]).
- ~~¿Qué proveedor de WhatsApp?~~ El Anexo 2 define la API oficial de WhatsApp Business de Meta a través de un proveedor autorizado (Twilio, Vonage o 360dialog) ([[Anexo 2 - Documento técnico]]). **Sigue abierto:** cuál de ellos y de qué rubro sale el costo.
- El Anexo 2 planeaba Google Cloud, Prometheus y Grafana, Redis y WhatsApp. Hoy hay AWS Lightsail, sin monitoreo ni Redis, y Telegram. ¿Hay que justificar esas diferencias en el documento técnico de la actividad 2.2? ([[Anexo 2 - Documento técnico#Lo planeado frente a lo que existe]])
- ¿Qué nombre y qué tono va a tener el asistente? Quedó pendiente en la reunión con comunicaciones del 24 de septiembre ([[Infraestructura y proveedores de IA]]).
- ¿Hay presupuesto para pasar de las capas gratuitas a APIs de pago? Dani dijo que un gasto así, por ejemplo USD 20 al mes en tokens, se aprueba más rápido si está documentado con métricas ([[2026-12-02 Revisión de la plataforma]]).
- ~~¿Hay restricciones para usar herramientas abiertas o gratuitas?~~ No. Depende de lo que defina la arquitectura (Milena, [[2026-12-02 Revisión de la plataforma]]).

## Contrato y administración

- ¿Por qué el contrato quedó por 4 meses y no por 6? ¿Está prevista una prórroga? ([[Contrato PUJ-08677-26]])
- ¿Con qué frecuencia van los informes de desempeño y consumo de tokens, y en qué fechas los demás entregables? ([[Actividades y entregables]])
- ~~¿Cuándo se entrega el informe?~~ Según la biblioteca para contratistas: en Word el día 25 y el paquete en PDF el día 30 ([[Proceso mensual de pago]]). Eso choca con los "primeros 5 días calendario del mes siguiente" del Anexo 2, que parece ser la fecha de reporte del proyecto ante el SGR, no la del contratista. Conviene confirmarlo.
- Las fuentes de la biblioteca se contradicen en tres cosas: la hora del paquete (11:30 a. m. o 12:00 m.), el plazo de la factura electrónica (5.º o 10.º día hábil) y **qué planilla va en cada paquete** ("del mes en curso" o la del mes anterior). Para el **primer cobro (diciembre)** importa sobre todo la planilla ([[Proceso mensual de pago#Contradicciones que hay que aclarar]]).
- ¿Recibo DSA cada mes, o tengo que emitir factura electrónica? Depende de si soy facturador electrónico ([[Proceso mensual de pago]]).
- ¿Qué "actividad MGA asociada" va en mi informe mensual? ¿La 2.2, la 2.3, o las dos? ([[Formatos e informes]])
- El plan de trabajo me asigna la integración del analizador LICOR 7810 y el prototipo de hardware (2.4.3 y 2.4.4) dentro de mi contrato. ¿Cuál es el alcance real? ([[Plan de trabajo OE2]])
- ~~¿Dónde está el **Anexo 5**?~~ No existe como documento aparte: era el [[Anexo 2 - Documento técnico|Anexo 2]] (aclarado el 2 de diciembre de 2026).

## Personas y aliados

- ¿Cuál es el correo de [[Juan Carlos Benavides]]?
- ~~¿Cuáles son los apellidos de Paola y Fabio?~~ Lozano y Rodríguez, según los nombres en Teams. Faltan sus correos.
- ~~¿Quiénes componen el frente de Datos?~~ [[Andrea Chaparro]] y [[Jenny Díaz]]. ¿Martín también? ([[2026-12-01 Reunión semanal OB2]])
- ¿Quiénes son **Gerald, Alejo, Jonas, Edna, María y Juliana**, que se mencionaron en la reunión semanal? Ver [[Directorio#Otras personas mencionadas]]. (Martín ya está identificado: [[Martín Otálora]].)
- El plan de trabajo tiene los perfiles "Coordinador de integración IA" y "Experto en interfaz IA / UX conversacional". ¿Alguno es [[William Herrera]]? ¿Quién ocupa el otro? ([[Plan de trabajo OE2]])
- ~~En la reunión semanal, ¿quién preguntó por el certificado SSL?~~ Fue [[William Herrera]] (confirmado por mí).
- ¿Cuál es el nombre exacto de "la corporación del medio ambiente"? En la reunión no se dijo "CDA"; eso venía del resumen consolidado. ¿En qué zonas trabaja cada aliado? ([[Aliados]])
