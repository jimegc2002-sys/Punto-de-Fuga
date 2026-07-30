# CLAUDE.md

Contexto persistente para trabajar en este repositorio. Léelo antes de asumir nada sobre la estructura o el estado del proyecto.

## Qué es este repositorio

Es un workspace personal con una instalación de **BMAD** (agentes, skills, party mode) usada para llevar el proyecto **Punto de Fuga** desde la idea hasta el MVP. No es (todavía) un repositorio de código de aplicación — no hay `package.json`, `src/`, ni stack técnico elegido. Es fase de planning/producto.

La raíz también contiene archivos personales sin relación con el proyecto (`Carta de renuncia.zip`, `Cartaderenuncia.html`, capturas de pantalla sueltas en `~/Desktop`) — ignorarlos salvo que el usuario pida explícitamente trabajar con ellos.

## Proyecto activo: Punto de Fuga

**Qué es:** ecosistema tecnológico (Marketplace bidireccional + SaaS) para la industria de eventos (MICE) que digitaliza la selección de locaciones mediante gemelos digitales 360° geolocalizados, fichas técnicas de backstage verificadas en sitio, y una capa transaccional (contrato + firma + Escrow). Lanzamiento en Madrid, expansión prevista a capitales europeas y Latam (CDMX, Bogotá) en fases posteriores.

**Documento fuente:** [`Punto de fuga/TFM (1).pdf`](Punto%20de%20fuga/TFM%20(1).pdf) — TFM de Marketing Digital con IA (INESDI), autoras: Tatiana Hernández, Leandra Gonzalez, Luciana Valencia, Maria Isabel Carpio, Jimela Gonzalez. Es un documento de negocio (PESTEL, DAFO, CAME, análisis de competencia) con varias secciones del índice vacías (Objetivos SMART, Matriz Ansoff, Matriz VRIO, Calendario de Hitos, Plan Táctico, Tecnología de IA, Indicadores de control, Presupuesto, Conclusiones, Bibliografía) — no asumir que esa información existe en otro lado; hay que generarla.

**Modelo de negocio (dos lados):**
- **Oferta (Hosts):** propietarios de espacios, onboarding self-service tipo Airbnb, gratuito. La capa de Realidad Virtual/verificación es premium y la controla el equipo interno.
- **Demanda (Clients):** agencias/productoras MICE, modelo freemium + suscripción corporativa mensual para acceder a ficha técnica avanzada, disponibilidad real y RV.

## Decisiones de producto ya tomadas

Surgidas de la sesión de party-mode BMAD (Mary/John/Winston/Sally/Amelia) del 2026-07-30 analizando el TFM. Tratarlas como base, no reabrir sin nueva evidencia:

- **Datos de Google Maps/Places:** NO usar el scraper de Apify (`compass/crawler-google-places` u otros) para datos mostrados en producto — viola los Términos de Servicio de Google al redistribuir en un SaaS de pago. Usar la **Google Places API (New) oficial** (vía MCP wrapper tipo `domdomegg/google-maps-places-mcp` o integración directa) para la capa de "información general" (dirección, categoría, horario, foto de portada, rating), con atribución obligatoria a Google. Apify queda reservado solo para *prospección comercial interna* (sourcing de candidatos a locación), nunca en producto vivo.
- **Separación de capas de dato, estricta en UI:** "Información general" (pública, fuente Google, puede cambiar sin intervención) vs. **"Ficha Técnica — Sello de Verificación"** (dato propietario, capturado en sitio por el equipo Punto de Fuga: potencia eléctrica, accesos de carga, aforo, zonas de crew, estructura). Nunca mezclar ambas visualmente — la ficha técnica es el verdadero valor del producto y no debe leerse como "otro dato de Google".
- **MVP recortado (v0), en orden de dependencia:**
  1. Catálogo + onboarding self-service con autocompletado vía Google Places API.
  2. Ficha técnica / etiquetado de backstage (formulario estructurado, sin RV todavía).
  3. Tour 360° en navegador (WebVR universal, sin gafas) — para el piloto, capturar con Google Street View app (fotoesferas encadenadas) o iPhone Pro con LiDAR (apps: Polycam, Scaniverse, Matterport Capture) en vez de invertir en drones/cámara 360° dedicada desde el día uno.
  4. Agenda de disponibilidad (CRUD simple).
  5. **Escrow + contrato + firma digital queda fuera del MVP v0** — depende de aprobación de un proveedor de pagos regulado (Stripe Connect, Mangopay, Lemonway) y puede tardar semanas; para las primeras 5 locaciones piloto, coordinar manualmente fuera de plataforma mientras se valida demanda.
- **Clasificación automática de espacio** (pequeño/mediano/grande) a partir de aforo + superficie + altura de techo, completada por el propietario en el registro — determina qué campos técnicos son obligatorios/opcionales en la visita de verificación (formulario progresivo).
- **North Star metric provisional del MVP:** reducción del número de visitas físicas previas a la firma, por evento gestionado en la plataforma (falta definir el umbral numérico).

## Decisiones pendientes

**Bloqueantes — resolver antes de escribir el plan de trabajo v1** (detalle completo en el historial de la sesión de party-mode):
- Las 5 locaciones icónicas candidatas al Sello de Verificación gratuito (nombre y contacto real).
- Agencias/productoras beta a contactar en paralelo (resuelve el cold-start del marketplace).
- Métrica de éxito del MVP con umbral numérico concreto.
- Alcance geográfico exacto de la fase 1 (Madrid capital vs. Comunidad de Madrid).
- Roles del equipo fundador por frente (captura técnica, ventas/BD, producto/tech).
- Presupuesto disponible y horizonte de runway.
- Asesoría legal sobre modelo de comisión + retención de fondos (licencia de entidad de pago vs. proveedor licenciado).
- Proceso de consentimiento RGPD para personas captadas en los tours 360°.
- Modelo de captura de las primeras locaciones: equipo propio certificado vs. operador de drones subcontratado.
- Presupuesto de llamadas a Google Places API.

**Diferibles — se integran como hitos dentro del plan de trabajo, no bloquean el arranque:** pricing definitivo (SaaS + comisión), proveedor de Escrow/pagos, aseguradora partner para "PuntoCover", stack del visor 360° (spike técnico corto), hosting de assets pesados, expansión a Latam.

## Artefactos generados (mockups, prototipos de UI)

Ambos son HTML autocontenido (sin dependencias externas), pensados como referencia visual/funcional para el equipo de producto y desarrollo — no son la implementación final.

- **[Ficha técnica de locación](design-artifacts/E-Development/ficha-tecnica-punto-de-fuga.html)** — mockup de solo lectura, separa el bloque "información pública (Google)" del bloque "Ficha Técnica — Sello de Verificación Punto de Fuga". Usa una locación ficticia ("Nave Delta 12") como ejemplo.
- **[Formulario de captura](design-artifacts/E-Development/formulario-captura-punto-de-fuga.html)** — prototipo interactivo en 2 pasos: registro self-service del propietario (con clasificación automática pequeño/mediano/grande) + verificación técnica in situ del equipo (con campos progresivos según tamaño del espacio). El modelo de datos implícito en estos dos formularios es la base para el futuro esquema de la tabla `locaciones`.

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `Punto de fuga/` | Documento fuente del TFM (PDF). |
| `_bmad/` | Instalación de BMAD (agentes, módulos, config). No editar salvo customización explícita — `_bmad/custom/*.toml` es el lugar correcto para overrides. |
| `_bmad_output/` | Salida de los workflows BMAD: `planning-artifacts/`, `implementation-artifacts/`, `test-artifacts/`. Vacío por ahora. |
| `design-artifacts/` | Estructura de fases WDS (A-Product-Brief, B-Trigger-Map, C-UX-Scenarios, D-Design-System, E-Development). Vacío — el trabajo de diseño formal todavía no arrancó. |
| `docs/` | Vacío — reservado como `project_knowledge` en la config de BMM. |
| `.claude/` | Skills y agentes instalados de Claude Code / BMAD. |

## Configuración y convenciones

- **Idioma:** todas las comunicaciones y documentos, en Español (`communication_language` / `document_output_language` en `_bmad/core/config.yaml`).
- **Usuario configurado en BMAD:** `Jimen_Contreras`. Nota: `project_name` en `_bmad/core/config.yaml` y `_bmad/bmm/config.yaml` todavía dice `ContentCall` — es un residuo del instalador, el proyecto real en curso es **Punto de Fuga**; actualizar ese campo si se retoma el flujo formal de BMM (PRD, arquitectura).
- **GitHub:** el código de este workspace ya está en `https://github.com/jimegc2002-sys/Punto-de-Fuga` (repo público), remote `origin`. Hay un remote viejo guardado como `primer-repo-git-old`.
- **Party mode:** la sala por defecto para este proyecto usa Mary (Analyst 📊), John (PM 📋), Winston (Architect 🏗️), Sally (UX Designer 🎨) y Amelia (Dev 💻) — cubre negocio, producto, arquitectura, UX e implementación. Invocar con `/bmad-party-mode` cuando se necesite una discusión multi-perspectiva.
