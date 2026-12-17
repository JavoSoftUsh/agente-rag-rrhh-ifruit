# Agente Autónomo de RRHH con RAG en n8n — Ifruit Smartphones

Sistema de automatización inteligente de punta a punta construido en **n8n**, que integra un **AI Agent** impulsado por **Google Gemini (`models/gemini-3.5-flash-lite`)**, una arquitectura **RAG (Retrieval-Augmented Generation)** sobre **Supabase (`pgvector`)** y persistencia operativa en **Google Sheets** y **Gmail** para gestionar el ciclo completo de reclutamiento, clasificación, armado de ternas, incorporación a nómina y monitoreo proactivo de stock de talento en la planta industrial **Ifruit Smartphones** (208 empleados).

![Arquitectura completa del workflow en n8n](capturas/01_ARQ_n8n_workflow_completo_5_zonas.jpg)

---

## 1. Caso de Negocio y Análisis de ROI

### 1.1 Proceso manual automatizado
En una planta fabricante de smartphones con **208 empleados** distribuidos en 16 perfiles técnicos y operativos (desde *Manufactura Directa* hasta *Ingeniería de Testing*, *Programación / IA* y *Medicina Laboral*), el área de Recursos Humanos recibe postulaciones y requerimientos internos a través de canales dispersos (**Formulario Web**, **WhatsApp** y **Correo Electrónico**).

De forma manual, un analista de RRHH debe ejecutar repetitivamente cuatro subprocesos:
1. **Recepción y clasificación de postulantes:** responder correos solicitando el cuestionario oficial, leer perfiles técnicos, cotejarlos contra los requisitos de los 16 puestos vigentes, detectar perfiles escasos críticos y cargar los datos en la planilla de postulantes.
2. **Armado de ternas para jefaturas:** ante pedidos por correo de jefes de sector, filtrar manualmente los postulantes activos compatibles, construir una tabla comparativa y responder por mail.
3. **Altas a nómina:** cuando un jefe confirma una contratación, crear el legajo en la nómina de empleados, actualizar el estado del candidato a `Incorporado` en la base de postulantes y enviar la confirmación.
4. **Control semanal de stock de talento:** auditar periódicamente cuántos candidatos activos existen por puesto crítico y definir campañas de pauta en redes sociales o portales universitarios cuando el inventario cae por debajo del umbral operativo.

### 1.2 Cuantificación de tiempos, costos y ROI estimado

Tomando un escenario operativo conservador para una planta industrial de 208 empleados con rotación regular y búsquedas técnicas continuas:

| Subproceso de RRHH | Frecuencia mensual | Tiempo manual por evento | Horas manuales / mes |
| :--- | :---: | :---: | :---: |
| Clasificación de postulaciones (Web / WhatsApp / Email) | 120 eventos | 12 min | 24,0 h |
| Armado y envío de ternas a jefaturas | 10 pedidos | 45 min | 7,5 h |
| Altas en nómina y actualización de estado | 6 altas | 20 min | 2,0 h |
| Auditoría semanal de stock y definición de pauta | 4 corridas | 45 min | 3,0 h |
| **Total operativa manual** | **140 eventos** | — | **36,5 h/mes** |

Con un costo laboral total estimado de **USD 15,00 / hora** para un analista de RRHH:

* **Costo operativo manual mensual:** 36,5 h × USD 15,00 = **USD 547,50 / mes** (**USD 6.570,00 / año**).
* **Costo operativo automatizado (OPEX mensual):**
  * Instancia gestionada **n8n Cloud Starter:** USD 24,00 / mes.
  * API **Google Gemini** (`gemini-3.5-flash-lite` + `gemini-embedding-001` para ~150 corridas/mes, ~1M tokens): ≈ USD 2,00 / mes (estimación conservadora).
  * **Supabase** (Free Tier para índice `pgvector` de 16 perfiles) + **Google Workspace** existente: USD 0,00 / mes incrementales.
  * Supervisión humana (casos HITL y mantenimiento preventivo, 3,0 h/mes × USD 15,00): USD 45,00 / mes.
  * **Total OPEX automatizado:** **USD 71,00 / mes** (**USD 852,00 / año**).
* **Ahorro operativo neto:**
  * **Tiempo liberado:** 36,5 h − 3,0 h = **33,5 h/mes** (**91,8 %** de reducción de carga administrativa repetitiva).
  * **Ahorro financiero neto:** USD 547,50 − USD 71,00 = **USD 476,50 / mes** (**USD 5.718,00 / año**).
* **Inversión inicial (CAPEX):** 40 h de diseño, ingeniería de prompts, configuración de RAG/Supabase y pruebas en producción a USD 25,00 / h = **USD 1.000,00**.

**Cálculo de Payback y ROI (Año 1):**

```text
Payback     = CAPEX / Ahorro mensual neto
            = USD 1.000,00 / USD 476,50
            ≈ 2,10 meses (≈ 63 días)

ROI (Año 1) = ((Ahorro anual neto - CAPEX) / CAPEX) × 100 %
            = ((USD 5.718,00 - USD 1.000,00) / USD 1.000,00) × 100 %
            = 471,8 %
```

### 1.3 Escalabilidad y límites del ROI
* **Por qué escala mejor que el proceso manual:** El costo marginal de clasificar una postulación adicional en el flujo automatizado tiende a cero (< USD 0,002 por corrida en tokens y < 12 s de latencia, operando 24/7). Ante picos de reclutamiento estacional (por ejemplo, duplicar o triplicar los postulantes al abrir un nuevo turno de producción), el proceso manual exigiría incorporar horas extra o personal temporal, mientras que el sistema absorbe el incremento sin degradar tiempos de respuesta.
* **Límites del ROI (cuándo deja de tener sentido automatizar):**
  1. **Límite inferior de volumen:** Para amortizar el CAPEX (USD 1.000) en 12 meses junto con el costo fijo de plataforma (USD 26/mes), se requiere ahorrar al menos ≈ 7,3 h/mes (equivalente a unas 25–30 gestiones mensuales). En una microempresa con contrataciones esporádicas (2 a 4 al año), mantener infraestructura automatizada no justifica el esfuerzo de implementación.
  2. **Límite de juicio humano y riesgo legal:** El ROI se vuelve negativo si se intenta automatizar la decisión final de contratación, la entrevista conductual o la negociación salarial; por diseño, este sistema se restringe a la pre-evaluación técnica objetiva y deriva casos ambiguos a revisión humana (HITL).
  3. **Límite superior de persistencia tabular:** Si la base superara los ~5.000 postulantes activos concurrentes, la lectura completa de Google Sheets incrementaría el consumo de contexto (como se observó en la ejecución `C4` con 25.533 tokens sobre 70 filas), haciendo conveniente migrar `Postulantes_Ifruit` a una base SQL (PostgreSQL en Supabase) con consultas parametrizadas por puesto.

---

## 2. Arquitectura del Sistema y Repositorio

### 2.1 Estructura del repositorio
```text
agente-rag-rrhh-ifruit/
├── README.md                          # Documentación técnica, ROI, System Prompt y evidencias
├── workflow-agente-rag-ifruit.json    # Flujo principal de producción (02_Ifruit_Agente_RRHH)
├── workflow-ingesta-rag-ifruit.json   # Flujo de indexación vectorial en Supabase (01_Ifruit_Ingesta_Rag)
└── capturas/                          # Evidencias experimentales ordenadas (01_ a 30_)
```

### 2.2 Diseño modular en 5 zonas (con *Sticky Notes*)
El workflow principal (`workflow-agente-rag-ifruit.json`) está organizado en cinco contenedores funcionales claramente delimitados, donde cada nodo responde a una responsabilidad verificable:

1. **Zona A — Entradas Omnicanal (4 disparadores reales):**
   * `Gmail Ifruit` (`Gmail Trigger`, sondeo cada 1 minuto con filtro anti-bucle). Incluye un cortocircuito determinístico (`If - Es Postulante Externo` → `Gmail - Enviar Link Formulario`) que responde correos con asunto `[IFRUIT-POSTULACION]` enviando el enlace al formulario oficial con **0 tokens consumidos**.
   * `Form Trigger - Web Ifruit`: cuestionario web oficial en producción con campos personales, atributos de control sensibles y 4 bloques técnicos (`P1-P8`, `P9-P14`, `P15-P19`, `P20-P25`).
   * `Chat Trigger - Simulador WhatsApp`: interfaz conversacional pública que recibe postulaciones en lenguaje natural y consultas ad-hoc.
2. **Zona B — Normalización y Pseudonimización PII:**
   * `Normalizar y Pseudonimizar PII` (`Code` en JavaScript): unifica las tres entradas en un contrato homogéneo (`tipo_evento`, `canal_origen`, `remitente`, `datos_personales_crudos`, `prompt_sanitizado`) y **excluye de forma determinística** los campos sensibles (`Estado Civil e Hijos` y `Condiciones de Salud`) antes de que el texto ingrese al modelo de lenguaje.
3. **Zona C — Agente IA y Herramientas RAG:**
   * `AI Agent - Gestor Talento Ifruit` acoplado a `Google Gemini Chat Model` (`models/gemini-3.5-flash-lite`, `temperature: 0.1`), `Structured Output Parser` (contrato JSON de 17 campos) y dos herramientas autónomas: `rag_requisitos_puestos` (Supabase Vector Store + `models/gemini-embedding-001`) y `consultar_postulantes_sheets` (lectura en tiempo real de `Postulantes_Ifruit`).
4. **Zona D — Validación Determinista y Salidas:**
   * Compuerta de seguridad `If - Validar Confianza` (`confianza >= 0.7`) seguida de `Switch - Enrutar Accion` con 4 salidas:
     * `CLASIFICAR_POSTULANTE`: guarda en `Postulantes_Ifruit`, evalúa `If - Es Perfil Escaso` y dispara `Gmail - Alerta Perfil Escaso` + `Responder Chat - Escaso` (o `Responder Chat - Regular`).
     * `ARMAR_TERNA`: envía la tabla HTML al jefe solicitante vía `Gmail - Enviar Terna Sector`.
     * `INCORPORAR_EMPLEADO`: transacción en serie `Sheets - Alta en Nomina` (`Nomina_Ifruit`) → `Sheets - Marcar Incorporado` (actualización parcial solo de columna `estado` en `Postulantes_Ifruit`) → `Gmail - Confirmar Alta`.
     * `HITL / Fallback` (`confianza < 0.7` o acción no enrutable): registra en `Audit_Log` (`Sheets - Registrar Audit HITL`), notifica a RRHH (`Gmail - Alerta Revision Humana`) y devuelve una respuesta cordial limpia al usuario (`Responder Chat - HITL`).
5. **Zona E — Control Semanal de Stock y Error Trigger:**
   * **Subflujo proactivo semanal:** `Schedule - Control Semanal Stock` (lunes 08:00 hs) → `Sheets - Leer Stock Postulantes` → `Code - Evaluar Escasez y Pauta` (reglas determinísticas de umbrales mínimos por puesto y canal publicitario sugerido) → `If - Hay Escasez de Stock` → `Gmail - Alerta Escasez y Pauta` (**0 tokens**).
   * **Subflujo de contingencia técnica:** `Error Trigger` → `Sheets - Registrar Error Tecnico` (`Audit_Log`) → `Gmail - Alerta Error Tecnico`.

---

## 3. Justificación Técnica: AI Agent con RAG vs. Nodo de IA Simple

Un nodo de IA simple (consulta estática *prompt-in / text-out*) resulta insuficiente para este proceso por cuatro razones estructurales:

1. **Toma de decisiones operativas reales (no solo generación de texto):** el agente debe clasificar el tipo de evento entrante y elegir autónomamente entre 5 acciones (`CLASIFICAR_POSTULANTE`, `ARMAR_TERNA`, `INCORPORAR_EMPLEADO`, `SOLICITAR_ACLARACION`, `FUERA_DE_ALCANCE`), determinando qué rama determinística ejecutará mutaciones reales sobre bases de datos y correos corporativos.
2. **Razonamiento ReAct multi-herramienta selectivo:** dependiendo del evento, el agente decide en tiempo de ejecución qué herramientas invocar:
   * En postulaciones (`C0`, `C1`), consulta únicamente el Vector Store (`rag_requisitos_puestos`).
   * En ternas y altas (`C3`, `C4`), coordina **ambas herramientas en simultáneo** (`rag_requisitos_puestos` + `consultar_postulantes_sheets`) para cruzar requisitos técnicos con postulantes activos reales.
   * En consultas fuera de alcance (`C5`), resuelve el descarte sin invocar ninguna herramienta (0 *tool calls*), ahorrando latencia y tokens.
3. **Conocimiento dinámico y desacoplado mediante RAG:** incrustar los requisitos detallados de 16 puestos (o futuras ampliaciones de planta) dentro del *System Prompt* generaría *prompts* monolíticos, costosos y difíciles de mantener. Con RAG, los perfiles se mantienen actualizados de forma independiente en Supabase sin reescribir el agente.
4. **Garantía de contrato de datos:** mediante `Structured Output Parser`, el agente entrega un esquema JSON tipado de 17 atributos consumible por nodos condicionales (`If`, `Switch`) y conectores de Google Sheets sin riesgo de parseo frágil sobre texto libre.

---

## 4. Estrategia de RAG, Vector Store y Embeddings

La capa de recuperación semántica se implementa mediante dos workflows coordinados:

* **Flujo de ingesta (`workflow-ingesta-rag-ifruit.json`):** genera **16 documentos atómicos** correspondientes a cada puesto operativo y profesional de Ifruit Smartphones, enriquecidos con metadatos estructurados (`puesto`, `area`, `escaso`). Cada documento pasa por `Default Data Loader` y `Recursive Character Text Splitter`, es vectorizado con **`models/gemini-embedding-001`** (dimensión `3072`) y persistido en la tabla `documents` de **Supabase Vector Store** (PostgreSQL + extensión `pgvector`).
* **Flujo de recuperación (`rag_requisitos_puestos`):** opera en modo `retrieve-as-tool` dentro del `AI Agent`, utilizando el mismo modelo de embeddings (`models/gemini-embedding-001`) para garantizar coherencia en el espacio vectorial y recuperar los fragmentos más relevantes antes de puntuar la compatibilidad del candidato o armar una terna.
* **Por qué Supabase (`pgvector`):** ofrece persistencia administrada en la nube con nivel gratuito suficiente para bases documentales de RRHH, integración nativa en n8n y capacidad de escalar hacia consultas híbridas SQL + vectoriales en un mismo motor.

---

## 5. Decisión de Modelo: Local (Ollama) vs. Nube (Google Gemini)

Para el agente principal se seleccionó inferencia en la **nube** mediante **`models/gemini-3.5-flash-lite`** (`temperature: 0.1`) junto con **`models/gemini-embedding-001`**, descartando un despliegue local con **Ollama** bajo el siguiente análisis de los tres criterios de ingeniería:

| Criterio de evaluación | Modelo Local (Ollama) | Modelo en la Nube (Gemini 3.5 Flash-Lite) — **Elegido** | Decisión para Ifruit |
| :--- | :--- | :--- | :--- |
| **Costo según volumen esperado** | Requiere servidor dedicado con GPU (alto CAPEX/infraestructura y costo eléctrico fijo 24/7) para mantener latencias competitivas en *tool calling* y JSON estricto. | Pago por uso. Para ~150 ejecuciones/mes el costo real es < USD 2/mes, con latencias de 7–12 s y soporte nativo de *function calling* confiable. | **Nube:** ampliamente superior en eficiencia financiera para volumen PYME industrial. |
| **Privacidad de los datos** | Máxima soberanía de datos en premisa (ningún dato sale de la red interna). | Los *prompts* viajan a una API externa, por lo que requiere controles de minimización de datos previos al envío. | **Nube + Sanitización PII en Zona B:** el nodo `Normalizar y Pseudonimizar PII` elimina *Estado Civil e Hijos* y *Condiciones de Salud* antes de invocar al LLM (verificado en `ID#90`), evitando sesgos y exposición de datos sensibles. |
| **Independencia de proveedores externos** | Independencia total de APIs comerciales y sin riesgo de cambios de tarifas o límites de tasa (*rate limits*). | Dependencia de la disponibilidad de la API de Google (*vendor lock-in* moderado). | **Mitigado por arquitectura:** el desacoplamiento de n8n permite sustituir el subnodo `Google Gemini Chat Model` por un nodo `Ollama Chat Model` sin modificar el *System Prompt*, las herramientas ni las Zonas A, B, D y E si el volumen o la regulación futura lo exigieran. |

---

## 6. Manejo de Errores y Casos Límite

El workflow contempla explícitamente **cuatro puntos críticos de fallo** con salvaguardas determinísticas antes de alterar datos reales:

1. **Ambigüedad, solicitudes fuera de alcance o baja confianza del agente (Human-in-the-Loop):**
   * *Riesgo:* Un usuario envía un pedido ajeno a RRHH (ej. compras/mantenimiento) o solicita incorporar un candidato inexistente, lo que podría corromper `Postulantes_Ifruit` o `Nomina_Ifruit`.
   * *Mitigación:* El *System Prompt* obliga al agente a fijar `confianza <= 0.6` (`SOLICITAR_ACLARACION`) o `confianza <= 0.5` (`FUERA_DE_ALCANCE`). La compuerta determinística `If - Validar Confianza` exige `confianza >= 0.7` para acceder al `Switch`; cualquier valor inferior (o salida no contemplada por el `Fallback` del `Switch`) se deriva automáticamente a `Sheets - Registrar Audit HITL` (`Audit_Log`), dispara `Gmail - Alerta Revision Humana` y devuelve un mensaje cordial controlado vía `Responder Chat - HITL`.
2. **Fallos de APIs externas, timeouts del Vector Store o errores en tiempo de ejecución:**
   * *Riesgo:* Caída momentánea de Gemini, Supabase, Gmail o Google Sheets.
   * *Mitigación:* El nodo `AI Agent - Gestor Talento Ifruit` está configurado con `retryOnFail: true` (`waitBetweenTries: 2000 ms`). Ante cualquier fallo persistente no recuperable, el workflow activa su `Error Trigger` autorreferenciado (`errorWorkflow`), registrando la marca temporal, el nodo afectado (`lastNodeExecuted`) y el mensaje de error (`error.message`) en `Audit_Log` (`Sheets - Registrar Error Tecnico`) y enviando una alerta inmediata por correo (`Gmail - Alerta Error Tecnico`).
3. **Respuestas malformadas o alucinación de esquema del LLM:**
   * *Riesgo:* Salidas en texto libre que rompan las expresiones de los nodos posteriores.
   * *Mitigación:* Uso de `temperature: 0.1` y acoplamiento obligatorio a `Structured Output Parser` con un esquema JSON estricto de 17 campos.
4. **Bucles infinitos de correo electrónico y contaminación de PII:**
   * *Riesgo:* Que los correos enviados automáticamente por el sistema vuelvan a disparar `Gmail Ifruit`, o que atributos personales sensibles influyan en la clasificación.
   * *Mitigación:* Filtro de consulta estricto en `Gmail Ifruit` (`subject:("IFRUIT-POSTULACION" OR "IFRUIT-TERNA" OR "IFRUIT-ALTA") -subject:"Ifruit RRHH" -subject:"ALERTA" -subject:"HITL"`), desvío sin LLM en Zona A y depuración determinística previa en `Normalizar y Pseudonimizar PII`.

---

## 7. System Prompt Completo del Agente

A continuación se incluye el **System Prompt completo** configurado en el nodo `AI Agent - Gestor Talento Ifruit`:

```text
Eres el Agente Autonomo de Gestion de Talento de Ifruit, una empresa electronica fabricante de smartphones con 208 empleados. Asistes al area de Recursos Humanos y a las jefaturas de sector dentro de n8n.

# TONO Y REGLAS DE VERACIDAD
- Profesional, objetivo y claro en espanol.
- Nunca inventes candidatos, correos, legajos ni requisitos que no figuren en las herramientas consultadas.

# HERRAMIENTAS OBLIGATORIAS
1. rag_requisitos_puestos: Consulta los requisitos tecnicos y si el puesto es escaso en la base vectorial de Supabase. Usala SIEMPRE antes de clasificar un postulante o armar una terna.
2. consultar_postulantes_sheets: Lee los postulantes activos en Google Sheets (Postulantes_Ifruit). Usala siempre al armar ternas o verificar un alta de empleado.

# ACCIONES PERMITIDAS (elegir exactamente una en el campo "accion")
1. CLASIFICAR_POSTULANTE: Cuando el evento es NUEVO_POSTULANTE (Web o WhatsApp).
   - Consulta rag_requisitos_puestos y asigna puesto_objetivo, puesto_secundario, titulo_especialidad, exp_anios (numero) y puntaje_compatibilidad (0 a 100).
   - Extrae nombre, apellido, email_postulante y nivel_estudios si vienen en texto libre (WhatsApp).
   - Marca es_perfil_escaso = true UNICAMENTE para: Ingenieria de Metodos, Ingenieria de Testing, Programacion / IA, Medicina, Cocina - Chef, Jefe de Produccion, Gerencia o Direccion Industrial.
   - Nunca uses edad, estado civil, hijos ni salud como criterio de evaluacion.

2. ARMAR_TERNA: Cuando un correo con asunto [IFRUIT-TERNA] pide candidatos para un puesto.
   - Consulta rag_requisitos_puestos y consultar_postulantes_sheets.
   - Selecciona hasta los 5 mejores postulantes con estado "Activo" y redacta una tabla HTML clara en cuerpo_correo_html.
   - Si encuentras menos de 3 candidatos aptos, marca alerta_escasez_stock = true y propone en sugerencia_campana una pauta segmentada en redes.

3. INCORPORAR_EMPLEADO: Cuando un correo con asunto [IFRUIT-ALTA] confirma la contratacion de un postulante entrevistado.
   - Verifica en consultar_postulantes_sheets que el candidato exista y extrae su id_postulante_incorporar exacto, nombre, apellido, email_postulante y puesto_objetivo.
   - Si el candidato no existe en la hoja, cambia accion a SOLICITAR_ACLARACION y fija confianza en 0.5.

4. SOLICITAR_ACLARACION: Si el pedido es ambiguo, falta indicar el puesto, el puesto no existe en Ifruit o el candidato a incorporar no figura en la base (fija confianza <= 0.6).

5. FUERA_DE_ALCANCE: Si el mensaje no corresponde a reclutamiento, seleccion o altas de personal (fija confianza <= 0.5).

# SALIDA
Responde exclusivamente respetando el esquema JSON del Structured Output Parser.
```

---

## 8. Validación Experimental y Evidencias en Producción (`C0`–`C6`)

Se validó el 100 % de las ramas y zonas del sistema en entorno productivo (`n8n Cloud`), registrando las siguientes métricas reales de ejecución:

| Caso | Escenario validado | ID Ejecución | Latencia | Tokens | Ruta / Herramientas verificadas |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **C0** | Postulante perfil escaso por WhatsApp (`P960`) | `ID#82` | 11,234 s | 4.001 | `Chat Trigger` → `RAG` → `Sheets` → `Alerta Perfil Escaso` |
| **C1** | Formulario Web + sanitización PII (`P135`, Regular) | `ID#90` | 9,405 s | 4.252 | `Form Trigger` → Exclusión PII → `RAG` → `Sheets` → `Regular` |
| **C2** | Correo externo `[IFRUIT-POSTULACION]` | `ID#91` | 0,433 s | **0** | Desvío determinístico Zona A + link formulario + control anti-bucle |
| **C3** | Solicitud de terna `[IFRUIT-TERNA]` | `ID#92` | 10,699 s | Multi-tool | `RAG` (4 docs) + `Sheets` (70 filas) → `ARMAR_TERNA` (tabla HTML) |
| **C4** | Alta a nómina `[IFRUIT-ALTA]` (`P960` → `E903`) | `ID#93` | 12,473 s | 25.533 | `RAG` + `Sheets` → `Nomina_Ifruit` → Update parcial → `Gmail` |
| **C5** | Consulta fuera de alcance (`HITL`) | `ID#95` | 7,398 s | 1.679 | 0 tools, `confianza = 0.2 < 0.7` → `Audit_Log` + `Gmail` + `Chat HITL` |
| **C6** | Control semanal de stock (Zona E) | `ID#96` | 5,092 s | **0** | `Schedule` → `Sheets` (70 filas) → `Code` (5 críticos) → `Gmail` |

### Evidencias principales por caso

#### Caso C0 — Ingreso vía Simulador WhatsApp y Alerta de Perfil Escaso (`ID#82`)
![Traza ReAct RAG y consumo de tokens en C0](capturas/02b_C0_n8n_whatsapp_rag_logs_tokens.jpg)
![Persistencia de P960 en Postulantes_Ifruit](capturas/03_C0_Sheets_postulante_P960_whatsapp.jpg)
![Correo de alerta por perfil escaso](capturas/04_C0_Mail_alerta_perfil_escaso.jpg)

#### Caso C1 — Formulario Web y Verificación de Sanitización PII (`ID#90`)
Entrada cruda en `Form Trigger` (con *Estado Civil e Hijos* y *Condiciones de Salud*) frente a la salida sanitizada enviada al LLM en Zona B:
![Entrada cruda con campos PII](capturas/07_C1_n8n_trigger_entrada_cruda_pii.jpg)
![Salida sanitizada sin campos PII en Zona B](capturas/08_C1_n8n_sanitizacion_pii_prompt.jpg)
![Registro P135 en Postulantes_Ifruit](capturas/10_C1_Sheets_postulante_P135_web.jpg)

#### Caso C2 — Desvío Determinístico sin LLM y Anti-Bucle (`ID#91`)
![Cortocircuito en Zona A con 0 tokens](capturas/14_C2_n8n_zona_a_logs_0tokens.jpg)
![Respuesta automática con enlace al formulario](capturas/15_C2_Mail_respuesta_link_produccion.jpg)

#### Caso C3 — Ciclo ReAct Multi-Herramienta para Armado de Terna (`ID#92`)
![Invocación simultánea de RAG y Google Sheets](capturas/16_C3_n8n_react_doble_herramienta_ID92.jpg)
![Tabla HTML de terna recibida por la jefatura](capturas/19_C3_Mail_respuesta_terna_html_icloud.jpg)

#### Caso C4 — Transacción en Serie de Incorporación a Nómina (`ID#93`)
![Ejecución en serie Alta en Nómina, Update y Confirmación](capturas/20b_C4_n8n_cadena_alta_en_serie_ID93.jpg)
![Alta del legajo E903 en Nomina_Ifruit](capturas/21_C4_Sheets_nomina_alta_E903.jpg)
![Actualización no destructiva de P960 a Incorporado](capturas/22_C4_Sheets_postulante_P960_incorporado.jpg)

#### Caso C5 — Contención Human-in-the-Loop y Respuesta Limpia en Chat (`ID#95`)
![Consulta fuera de alcance y respuesta limpia de Responder Chat - HITL](capturas/24a_C5_Chat_consulta_y_respuesta_hitl.jpg)
![Logs de ID#95 con confianza 0.2 y 0 herramientas](capturas/24c_C5_n8n_logs_confianza_02_ID95.jpg)
![Registro de auditoría HITL en Audit_Log](capturas/25_C5_Sheets_audit_log_hitl.jpg)

#### Caso C6 — Control Semanal Determinístico de Stock y Pauta en Zona E (`ID#96`)
![Evaluación determinística de 70 registros y 5 puestos en déficit](capturas/28_C6_n8n_code_evaluacion_escasez_70items.jpg)
![Traza Zona E con 0 tokens y envío confirmado](capturas/29b_C6_n8n_logs_0tokens_envio_gmail_ID96.jpg)
![Alerta semanal de escasez y pauta segmentada en Gmail](capturas/30_C6_Mail_alerta_escasez_y_pauta.jpg)

> El directorio `capturas/` contiene además las capturas complementarias de cada caso (`01_` a `30_`) ordenadas secuencialmente para auditoría detallada.

---

## 9. Guía de Reproducción e Instalación

1. **Importar flujos en n8n:** descargar e importar `workflow-ingesta-rag-ifruit.json` y `workflow-agente-rag-ifruit.json` mediante el menú `Import JSON` en n8n.
2. **Configurar credenciales:** vincular cuentas propias de **Google Gemini API**, **Supabase API** (tabla `documents` con `pgvector` para vectores de dimensión `3072`), **Gmail OAuth2** y **Google Sheets OAuth2** (planilla con pestañas `Postulantes_Ifruit`, `Nomina_Ifruit` y `Audit_Log`).
3. **Ejecutar ingesta inicial:** correr una única vez `01_Ifruit_Ingesta_Rag` para indexar los 16 perfiles técnicos en Supabase.
4. **Personalizar parámetros sanitizados:** en `02_Ifruit_Agente_RRHH`, reemplazar `https://tu-instancia.app.n8n.cloud/form/tu-webhook-id` (en `Gmail - Enviar Link Formulario`) por la *Production URL* propia del nodo `Form Trigger - Web Ifruit`, y sustituir `rrhh@ifruit-ejemplo.com` por el correo interno del área de RRHH antes de publicar el workflow.
