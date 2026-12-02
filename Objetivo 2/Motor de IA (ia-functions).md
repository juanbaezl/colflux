---
tipo: tecnico
repo: https://github.com/colflux/ia-functions
---
# Motor de IA (ia-functions)

Es el servicio que hay detrás del [[Asistente IA y bot]] y **la pieza central de mi contrato** ([[Actividades y entregables]]). Repositorio público: [github.com/colflux/ia-functions](https://github.com/colflux/ia-functions).

> [!info] Fuentes
> README y `.env.example` del repo, wiki del equipo (páginas F08, F54, F55, F56 y F63, revisadas en octubre-noviembre de 2026) y pruebas a los endpoints de producción el 2 de diciembre de 2026. No he leído el código todavía; ver [[Pendientes]].

## Arquitectura

- **API:** FastAPI, con **arquitectura hexagonal**:
  - `app/domain/`: puertos y servicios (RAG, registro de herramientas, orquestador del agente), sin dependencias de frameworks;
  - `app/adapters/`: las implementaciones concretas (LLM, embeddings, base vectorial, herramientas, persistencia);
  - `app/bootstrap/container.py`: elige qué adaptador usar según el `.env`.
- **Agente:** `agent_orchestrator.py`. Hace **tool-calling**, y la lista `AUTH_REQUIRED_TOOLS` marca las herramientas que exigen sesión y confirmación del usuario antes de escribir.
- **RAG:** `rag_service.py` y `chunking.py`, con **Postgres + pgvector** (tabla `document_chunks`, colecciones `documents` y `dictionary`). Recupera `RETRIEVAL_TOP_K=4` fragmentos por consulta.
- **Embeddings:** `sentence-transformers/all-MiniLM-L6-v2`, un modelo local y gratuito. ⚠️ **Está entrenado sobre todo en inglés.** Esto choca con mi actividad 3, que pide embeddings multilingües adaptados a los términos locales.
- **Servidor MCP** (`mcp_server/`): es un servicio aparte que expone los datos del backend Django como herramientas. Si no está disponible, el agente sigue funcionando solo con RAG.
- **Archivos:** lo que se sube desde el chat va a un **bucket de Lightsail** (`POST /documentos`).
- Hay un ambiente de **"laboratorio"** que guarda sus archivos con el prefijo `lab/`.

## Proveedores de LLM

Se cambian sin tocar código, con la variable `LLM_PROVIDER`. Se pueden configurar proveedores de respaldo en orden con `LLM_RESPALDO`.

| Proveedor | Modelo configurado | Nota |
| --- | --- | --- |
| Groq | `openai/gpt-oss-120b` | Proveedor por defecto (capa gratuita) |
| Cerebras | `gpt-oss-120b` | Capa gratuita de unas 5 peticiones por minuto. Es el que se mencionó en la reunión de bienvenida |
| Gemini | `gemini-3.5-flash-lite` | Probablemente es el "Jin" que se usa para imágenes |
| Anthropic | `claude-sonnet-5` | |
| Ollama | `llama3.1` | Local, sin costo |

Falta saber cuál está activo en producción. Ver [[Preguntas abiertas]].

## Endpoints

| Endpoint | Para qué sirve |
| --- | --- |
| `POST /chat`, `GET /chat/historial` | Conversación con el agente |
| `POST /ingest` | Indexar documentos en el RAG |
| `GET /bienvenida` | Mensaje de bienvenida del chat |
| `POST /documentos`, `GET /documentos/descargar`, `GET /documentos/imagen` | Subir y descargar archivos desde el chat |
| `GET /descargas/excel` | Descargas en Excel |
| `GET /health` | Verificación de estado |

En producción responde bajo **`https://colflux.com/ia/...`**. El 2 de diciembre de 2026, `health` respondía `ok`.

## Herramientas del agente (MCP)

| Herramienta | Qué hace | Estado |
| --- | --- | --- |
| `listar_sitios` (`sitios.py`) | Sitios de monitoreo, leídos de `/api/geo/sitios/` | ✅ Funciona |
| `mediciones.py` | Promedio, mínimo y máximo de CO₂, CH₄ y N₂O por sitio, leídos de `/api/geo/resumen/` y `/api/geo/series/` | ✅ Funciona |
| `buscar_documentos`, `buscar_diccionario` | Búsqueda semántica en el RAG | ✅ Funciona |
| `proponer_mapeo_columnas` / `confirmar_mapeo_columnas` (`carga_ia.py`) | **Mapeo de columnas de Excel o CSV asistido por IA**, con confirmación humana | ✅ Funciona. Es la base del ETL inteligente |
| `proponer_guardar_medicion` / `confirmar_medicion` (`mediciones_chat.py`) | Guardar mediciones dictadas por chat | ⛔ Responde `NO_DISPONIBLE`, porque el backend no tiene endpoint de escritura ni campo de origen |

El patrón **proponer → confirmar** ya está probado en `carga_ia.py`. Es el que se debe reutilizar para cualquier escritura que haga la IA.

## Bot de Telegram (`telegram_bot/`)

- Módulos: `bot.py`, `asistente.py`, `telegram.py`, `transcriptor.py` (**transcribe audios**), `alertas.py`, `grupos.py`, `registro_grupos.py` y `glosario_campo.txt`.
- Usuario del bot: [@COLFLUXBOT](https://t.me/COLFLUXBOT).

## Lo que falta

Según la wiki y lo que verifiqué:

- **WhatsApp:** no hay integración con Meta ni con Twilio en ningún repo (F54, F40).
- **OCR de PDFs y narrativas libres** (F55). La transcripción de audio sí existe en el bot de Telegram, aunque la wiki dice que no.
- **Observaciones cualitativas:** convertir una frase del chat en un registro estructurado (F63). Hay un diseño propuesto, pero falta el modelo `ObservacionCualitativa` y su endpoint en el backend.
- **Diccionario de campo inverso:** traduce, por ejemplo, "olor a huevo podrido" en "CH₄ ≥ 0,0735 µmol/m²/s". Existe en el prototipo como un CSV, pero no está conectado al chat (F59 y F61).
- **Consentimiento y Habeas Data** (Ley 1581 de 2012): no existe nada en el código (F58).
- **Recomendación proactiva de contenido** (F56).
- El chat no sabe qué está viendo el usuario en el mapa. Tampoco cubre biomasa, stock de carbono, GPP ni cobertura (F08).
- "Insights IA" del frontend es un texto fijo. La función de IA de Insights **se apagó el 20 de septiembre de 2026** (commit `7acfa13`) y no se sabe por qué.

## Hallazgos en producción (2 de diciembre de 2026)

> [!bug] Probable falla del chat en HTTPS
> El frontend compilado llama al chat en `http:/ia/chat` (con una sola barra). Sobre `http://` el navegador lo resuelve como ruta interna y funciona. Sobre **`https://colflux.com`**, que ahora redirige todo a HTTPS, lo interpreta como el servidor `http://ia/chat` y además lo bloquea por contenido mixto. **Hay que confirmarlo en el navegador** (consola, al usar el chat) y avisarle a [[Daniel Ubaque]]. La solución sería compilar el frontend con `VITE_API_URL=/ia`, una ruta relativa sin esquema.

## Cómo encaja con mis actividades

| Actividad del contrato | Punto de partida en el código |
| --- | --- |
| 1. Integración con APIs de IA | Adaptadores de LLM con respaldo (`LLM_PROVIDER`, `LLM_RESPALDO`) |
| 2. Flujo RAG | `rag_service.py` + pgvector |
| 3. Embeddings y búsqueda híbrida | Hoy solo hay búsqueda semántica con MiniLM (inglés). **Falta un modelo multilingüe y una búsqueda híbrida** (léxica + semántica) |
| 4. Tool calling | Servidor MCP (`sitios`, `mediciones`, `carga_ia`) |
| 5. Contexto e historial | `/chat/historial` y el orquestador |
| 6. Latencia y tokens | Por medir. No vi nada de observabilidad |
| 7. Lineamientos éticos | F58 está vacío, y F54 y F63 tienen pendiente el consentimiento |

Relacionado: [[Arquitectura y repositorios]] · [[Catálogo de funcionalidades y roadmap]] · [[Carga de datos y plantillas]]
