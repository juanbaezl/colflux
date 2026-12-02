---
tipo: tecnico
fuente: "OBJETIVO 2/Plataforma/Infraestructura (carpeta compartida)"
revisado: 2026-12-02
---
# Infraestructura y proveedores de IA

Son los análisis que hizo el equipo para decidir qué nube y qué servicios de IA comprar. Probablemente fueron la base de la reunión del 1 de diciembre de 2026 con la universidad ([[2026-12-01 Reunión semanal OB2]]). La infraestructura actual está en [[Arquitectura y repositorios]].

## Comparación de nubes (`COLFLUX proveedores cloud.docx`)

**Arquitectura de referencia:**
- almacenamiento crudo y no estructurado;
- PostgreSQL con PostGIS;
- una VM para el ETL;
- **dos VMs con GPU**: una para tareas y LLM, y otra para el chatbot;
- frontend y DNS.

| Proveedor | Total mensual estimado (precios de lista, 24/7) |
| --- | --- |
| AWS | USD 1.051 – 1.326 |
| GCP | USD 1.173 |
| Azure | USD 1.058 – 1.168 |

- **Las dos GPU son unos USD 760 de cada mes**, cerca del 65 % del total.
- La conclusión del documento es que los tres cuestan casi lo mismo, y que la diferencia la hacen los descuentos, los créditos académicos y el uso programado de las GPU.
- 💡 **Esto se cruza con mi actividad 1:** si los LLM se consumen por API (Bedrock, Groq, Cerebras o Gemini) en lugar de una GPU propia, ese costo cambia por completo. Hoy el asistente no usa GPU propia ([[Motor de IA (ia-functions)#Proveedores de LLM y capacidad]]).

## Amazon Bedrock (`Amazon Bedrock.docx`)

Es la evaluación de Bedrock como servicio de IA administrado y sin servidores en AWS:
- **102 modelos de 17 proveedores** bajo una misma API (`Converse`): Claude, Llama, Mistral, Nova, GPT, DeepSeek, Gemma, etc.;
- **embeddings** multilingües (Cohere Embed v3, Titan) y **reordenamiento de resultados** (Cohere Rerank);
- bases de conocimiento para RAG, Guardrails, caché de prompts, enrutamiento de peticiones, modo batch y agentes (AgentCore);
- **privacidad:** no guarda los datos ni los usa para entrenar;
- **ejemplo de costo:** 10.000 consultas al mes cuestan unos USD 1,50 con Ministral 3B y unos USD 12,50 con Mistral Large 3.

**Por qué importa:** encaja con la infraestructura en AWS y resolvería el problema de capacidad de las capas gratuitas, a un costo bajo. Habría que medir la latencia de las regiones de EE. UU. y la calidad en español.

## Modelos abiertos y herramientas (`IA.docx`)

- **Modelos para correr localmente:**
  - **Qwen3 8B**, recomendado por su español;
  - Llama 3.3 8B;
  - Mistral 7B;
  - DeepSeek R1 8B (con razonamiento);
  - Gemma 3 27B (requiere 24 GB de VRAM).
- **Herramientas:** Ollama, LM Studio, AnythingLLM, LlamaIndex, LangChain o código propio. `ia-functions` **escogió código propio** con soporte para Ollama.

## Decisiones pendientes

- **¿Qué se compró o se va a comprar?** ¿Qué nube, con GPU o no, y con Bedrock o no? Ver [[Preguntas abiertas]].
- **¿Qué proveedor de LLM queda como principal** cuando se pase a un plan de pago?

Relacionado: [[Stack técnico]] · [[Anexo 2 - Documento técnico#Lo planeado frente a lo que existe]]
