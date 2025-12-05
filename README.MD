README — RAÍZ
Plataforma Inteligente de Periodismo Sostenible
Versión: Documento Funcional + Arquitectura MVVM
Fecha: 4 diciembre 2025
––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––

INTRODUCCIÓN
Raíz es una plataforma de medios diseñada para ingestión, curaduría, generación asistida por IA, verificación factual, publicación y monetización de contenido periodístico sobre sostenibilidad en Latinoamérica.
Se basa en un patrón arquitectónico MVVM estricto que separa claramente la interfaz, la lógica de orquestación y los modelos de dominio.

VISIÓN GENERAL
Raíz busca reducir la carga operativa de crear contenido periodístico, integrando IA, RAG, ingestión de fuentes y herramientas de verificación, con una experiencia editorial completa para curadores humanos.

OBJETIVOS PRINCIPALES

Ingestar noticias automáticamente desde RSS, APIs y scraping.

Asistir a curadores con IA: resúmenes, regeneración, verificación, estilo.

Proveer flujo editorial completo: importar, editar, verificar, publicar.

Ofrecer personalización y monetización por banners y sponsors.

Mantener transparencia total del uso de IA y rastrear fuentes y prompts.

REQUERIMIENTOS FUNCIONALES
4.1 Gestión de Contenido

Crear, editar, guardar y publicar artículos.

Historial completo de versiones.

Etiquetas por categorías, regiones y tópicos.

Cargar imágenes, videos y audios.

4.2 Ingesta y Normalización

Registrar y administrar fuentes RSS y URLs.

Ingestar automáticamente y almacenar versiones crudas.

Normalizar texto y extraer el cuerpo principal.

Log de estado: éxito, error, timestamp.

4.3 IA y RAG

Generar titulares, resúmenes y variantes.

Verificar contenido usando evidencia RAG.

Guardar prompts y respuestas.

Buscar semánticamente artículos mediante embeddings.

4.4 Verificación

Comparar afirmaciones del artículo con fuentes.

Detectar contradicciones y marcar alertas.

Registrar auditoría completa.

4.5 Panel Editorial para Curadores

Vista Kanban: Importado, Borrador, Revisión, Publicado, Archivado.

Panel de edición con IA asistida: regenerar, mejorar estilo, simplificar.

Programar publicaciones.

4.6 Transcripción y Diarización

Subir audio/video.

Obtener texto con timestamps.

Dividir por hablantes.

Integrarlo como fuente para RAG.

4.7 Módulo de Auspiciantes y Banners

CRUD de sponsors y banners.

Configurar ubicaciones, fechas, prioridad.

Registrar impresiones y clics.

Métricas descargables.

4.8 Personalización y Distribución

Feeds personalizados por temas.

Publicación automática en web y otras plataformas.

Generación de newsletters.

4.9 Seguridad y Moderación

Roles: admin, editor, lector.

Filtros de contenido sensible.

Auditoría de todas las acciones.

4.10 API Pública

Endpoint de artículos, categorías, regiones y búsqueda.

REQUERIMIENTOS NO FUNCIONALES

Escalabilidad: workers para ingestión y tareas IA.

Latencia: <300 ms en lectura de artículos públicos.

Observabilidad: logs, métricas, alertas.

Ética: siempre declarar contenido asistido por IA.

Privacidad: cumplir legislación local.

ARQUITECTURA GENERAL
Basada en un patrón MVVM estricto:

Vista (View): interfaz React/Next.js.
ViewModel: orquestación de estado, validación, comunicación con repositorios.
Model: estructuras puras sin lógica.
Repositories: acceso a backend vía API.
Backend: organizado con MVVM adaptado (FastAPI + Domain Services).
Workers: ingestión, RAG, embeddings, transcripción.

DIAGRAMA ASCII DE ARQUITECTURA MVVM (TEXTO PLANO)

–––––––––––––––––––––––––––––––––––––––––––––
CLIENTE (WEB)
|
v
+--------------------------------------------+
| VIEW (UI) |
| - Página pública |
| - Panel curador |
| - Editor asistido |
+-----------------------+--------------------+
|
v
+--------------------------------------------+
| VIEWMODEL (LÓGICA UI) |
| - useArticlesViewModel |
| - useAuthViewModel |
| - useSourcesViewModel |
| - useAdsViewModel |
| |
| Responsabilidades: |
| * Orquestar estado |
| * Validar datos |
| * Llamar repositorios |
| * Transformar modelos |
+-----------------------+--------------------+
|
v
+--------------------------------------------+
| MODEL (Interfaces y Tipos) |
| ArticleModel, UserModel, BannerModel |
| (Sin lógica. Datos puros.) |
+-----------------------+--------------------+
|
v
+--------------------------------------------+
| REPOSITORIES (CAPA DE DATOS) |
| - articleRepository |
| - authRepository |
| - adsRepository |
| |
| (fetch API REST → JSON → Model) |
+-----------------------+--------------------+
|
HTTP / HTTPS REST API
|
v

–––––––––––––––––––––––––––––––––––––––––––––
BACKEND (MVVM ADAPTADO)
|
v
+--------------------------------------------+
| FASTAPI ENDPOINTS (VIEW API) |
+-----------------------+--------------------+
|
v
+--------------------------------------------+
| VIEWMODELS BACKEND (ORQUESTADORES) |
| - Validación de inputs |
| - Coordinan casos de uso |
+-----------------------+--------------------+
|
v
+--------------------------------------------+
| DOMAIN MODELS (SQLModel) |
+-----------------------+--------------------+
|
v
+--------------------------------------------+
| DOMAIN SERVICES (NEGOCIO) |
| ingestionService |
| scraperService |
| llmService |
| ragService |
| adsService |
| authService |
+-----------------------+--------------------+
|
v
+--------------------------------------------+
| DATA REPOSITORIES (DB) |
| SQLite / PostgreSQL |
| FAISS / Vector Store |
+--------------------------------------------+

–––––––––––––––––––––––––––––––––––––––––––––
WORKERS Y TAREAS ASÍNCRONAS
|
+-----------+-----------+
| |
v v
[Worker Ingesta] [Worker IA/RAG]
RSS, scraping Embeddings, auditoría
normalización resúmenes, clasificación

        |
        v


[Worker Audio]
Transcripción
Diarización
–––––––––––––––––––––––––––––––––––––––––––––

FLUJO COMPLETO MVVM (TEXTO)

Usuario
→ View
→ ViewModel
→ Repository
→ Backend Endpoint
→ Backend ViewModel
→ Domain Services
→ Repositorio DB / VectorStore
→ Backend ViewModel
→ API Response
→ Repository
→ ViewModel
→ View

ESTRUCTURA GENERAL DEL PROYECTO
Cliente (Next.js/React):

app/views

app/viewmodels

app/model

app/data (repositories)

Backend (FastAPI):

app/main.py

app/models.py

app/services

app/repositories

app/viewmodels (orquestadores)

Infraestructura:

DB

VectorStore

Workers

ROADMAP
Fase 1: Ingesta RSS, login, CRUD editorial básico.
Fase 2: Editor asistido, control de versiones, Kanban completo.
Fase 3: RAG, embeddings, verificación factual.
Fase 4: Transcripción y diarización.
Fase 5: Banners, métricas, personalización.
Fase 6: Observabilidad, seguridad avanzada, escalado.

MÉTRICAS PRINCIPALES

Tiempo de ingestión.

Porcentaje de artículos validados.

Click-through rate en anuncios.

Precisión de verificación.

Engagement por usuario.

CONSIDERACIONES ÉTICAS

Transparencia total en uso de IA.

Mantener trazabilidad de fuentes.

Respetar privacidad y legislación vigente.

––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––
FIN DEL README