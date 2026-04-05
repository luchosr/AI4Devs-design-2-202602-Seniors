# User Stories — ATS/LTI
**Versión:** 2.0  
**Fecha:** 2026-04-05  
**Fuente:** PRD-LR.md v1.0  
**Metodología:** INVEST + BDD (Gherkin — Given/When/Then)  

> **Convención de escenarios:** cada historia incluye exactamente tres escenarios:
> - `[Happy Path]` — flujo nominal que el sistema debe soportar
> - `[Error]` — fallo predecible que el sistema debe manejar con gracia
> - `[Edge Case]` — caso límite que un QA experimentado identificaría

---

## Índice

1. [Épicas del Producto](#1-épicas-del-producto)
2. [Epic E0 — Autenticación y Control de Acceso](#epic-e0--autenticación-y-control-de-acceso)
3. [Epic E1 — Captación y Registro de Candidatos](#epic-e1--captación-y-registro-de-candidatos)
4. [Epic E2 — Screening y Ranking con IA](#epic-e2--screening-y-ranking-con-ia)
5. [Epic E3 — Gestión del Pipeline de Selección](#epic-e3--gestión-del-pipeline-de-selección)
6. [Epic E4 — Entrevistas y Colaboración](#epic-e4--entrevistas-y-colaboración)
7. [Epic E5 — Publicación de Ofertas y Career Page](#epic-e5--publicación-de-ofertas-y-career-page)
8. [Epic E6 — Analytics y Cumplimiento GDPR](#epic-e6--analytics-y-cumplimiento-gdpr)
9. [User Story Map](#9-user-story-map)

---

## 1. Épicas del Producto

| ID | Épica | Objetivo de negocio | Release |
|----|-------|---------------------|---------|
| E0 | Autenticación y Control de Acceso | Base segura para todas las funcionalidades | R1 |
| E1 | Captación y Registro de Candidatos | Reducir fricción en el proceso de aplicación | R1 |
| E2 | Screening y Ranking con IA | Automatizar ≥80% del cribado inicial | R1 |
| E3 | Gestión del Pipeline de Selección | Visibilidad total del pipeline en tiempo real | R2 |
| E4 | Entrevistas y Colaboración | Centralizar coordinación y feedback | R2 |
| E5 | Publicación de Ofertas y Career Page | Maximizar visibilidad de las ofertas | R2 |
| E6 | Analytics y Cumplimiento GDPR | Decisiones basadas en datos + compliance | R3 |

---

## Epic E0 — Autenticación y Control de Acceso

> Proporcionar una capa de autenticación y autorización segura que soporte múltiples roles de usuario, garantizando que cada persona solo accede a lo que le corresponde.

---

### US-A1 — Login con credenciales corporativas

**Historia:**  
Como **usuario del sistema** (recruiter, hiring manager, admin), quiero iniciar sesión con mi email y contraseña, para acceder a las funciones del ATS de forma segura.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Autenticación de usuarios

  Background:
    Given que existe un usuario registrado con email "recruiter@empresa.com"
    And su contraseña es "P@ssw0rd2026"
    And el usuario tiene el rol "recruiter"

  Scenario: [Happy Path] Login exitoso con credenciales válidas
    Given que el usuario accede a la pantalla de login
    When envía email "recruiter@empresa.com" y contraseña "P@ssw0rd2026" al endpoint POST /auth/login
    Then recibe una respuesta HTTP 200
    And el cuerpo contiene un campo "accessToken" con un JWT válido
    And el cuerpo contiene un campo "refreshToken"
    And el payload del JWT incluye "userId", "role": "recruiter" y "exp" mayor que el timestamp actual

  Scenario: [Error] Login fallido por contraseña incorrecta
    Given que el usuario accede a la pantalla de login
    When envía email "recruiter@empresa.com" y contraseña "incorrecta" al endpoint POST /auth/login
    Then recibe una respuesta HTTP 401
    And el cuerpo contiene "message": "Credenciales inválidas"
    And no se incluye ningún campo "accessToken" ni "refreshToken" en la respuesta

  Scenario: [Edge Case] Cuenta bloqueada tras 5 intentos fallidos consecutivos
    Given que el usuario ha fallado el login 4 veces consecutivas
    When envía credenciales incorrectas por quinta vez
    Then recibe una respuesta HTTP 423
    And el cuerpo contiene "message": "Cuenta temporalmente bloqueada"
    And el cuerpo contiene "retryAfterSeconds": 900
    And un sexto intento inmediato también devuelve HTTP 423 sin reiniciar el contador
```

**Complejidad:** S  
**Evaluación INVEST:**
- **I:** No depende de otras historias; es el punto de entrada del sistema. ✅
- **N:** El número de intentos (5) y el tiempo de bloqueo (15 min) son negociables. ✅
- **V:** Sin login, ningún usuario puede acceder al sistema. ✅
- **E:** Patrón estándar JWT + rate limiting. Estimación directa. ✅
- **S:** Un endpoint, una pantalla de login, lógica de bloqueo. ✅
- **T:** Los 3 escenarios son automatizables con tests de integración. ✅

---

### US-A2 — Control de acceso por roles (RBAC)

**Historia:**  
Como **administrador**, quiero que cada usuario solo pueda acceder a las funciones correspondientes a su rol, para proteger la información sensible de candidatos y garantizar la seguridad del sistema.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Control de acceso basado en roles

  Background:
    Given que existe un usuario con rol "interviewer" y JWT válido
    And existe un usuario con rol "recruiter" y JWT válido
    And existe el endpoint DELETE /candidates/:id/data restringido a rol "admin"
    And existe el endpoint GET /positions/:id/candidates accesible a "recruiter" y superiores

  Scenario: [Happy Path] Recruiter accede a recurso permitido para su rol
    Given que el recruiter tiene un JWT válido en la cabecera Authorization
    When realiza GET /positions/abc-123/candidates
    Then recibe una respuesta HTTP 200
    And el cuerpo contiene un array de candidatos con sus scores de IA
    And el JWT es validado sin errores en el middleware de autenticación

  Scenario: [Error] Interviewer intenta acceder a recurso restringido
    Given que el interviewer tiene un JWT válido con rol "interviewer"
    When realiza DELETE /candidates/xyz-456/data
    Then recibe una respuesta HTTP 403
    And el cuerpo contiene "message": "Permisos insuficientes"
    And la operación de borrado no se ejecuta en base de datos

  Scenario: [Edge Case] Token manipulado para escalar privilegios
    Given que un usuario con rol "interviewer" modifica manualmente el payload del JWT para poner "role": "admin"
    When envía una petición con ese token manipulado a DELETE /candidates/:id/data
    Then recibe una respuesta HTTP 401
    And el cuerpo contiene "message": "Token inválido — firma no verificada"
    And se registra un evento de seguridad en el audit log con tipo "tampered_token"
```

**Complejidad:** S  
**Evaluación INVEST:**
- **I:** Depende de US-A1 (necesita JWT), pero el middleware RBAC es independiente. ✅
- **N:** La matriz de permisos por rol es negociable con el equipo legal/producto. ✅
- **V:** Protege datos de candidatos y garantiza compliance GDPR. ✅
- **E:** Middleware estándar sobre firma JWT. Implementación bien conocida. ✅
- **S:** Un middleware + tabla de permisos por endpoint. ✅
- **T:** Cada combinación rol/endpoint es un test automatizable. ✅

---

### US-A3 — Renovación automática de sesión

**Historia:**  
Como **recruiter**, quiero que mi sesión se renueve automáticamente mientras estoy trabajando, para no perder mi contexto de trabajo por una expiración inesperada del token.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Renovación automática de sesión

  Background:
    Given que el recruiter tiene un accessToken expirado
    And tiene un refreshToken válido emitido hace 6 días (válido por 30 días)

  Scenario: [Happy Path] Renovación exitosa con refresh token válido
    Given que el cliente detecta un error HTTP 401 en una petición protegida
    When el cliente llama automáticamente a POST /auth/refresh con el refreshToken
    Then recibe una respuesta HTTP 200
    And el cuerpo contiene un nuevo "accessToken" con expiración de 1 hora
    And el cuerpo contiene un nuevo "refreshToken" (el anterior queda invalidado)
    And la petición original se reintenta automáticamente con el nuevo accessToken

  Scenario: [Error] Refresh token expirado obliga a reautenticación
    Given que el refreshToken también ha expirado (emitido hace más de 30 días)
    When el cliente llama a POST /auth/refresh con ese refreshToken
    Then recibe una respuesta HTTP 401
    And el cuerpo contiene "message": "Sesión expirada, inicia sesión de nuevo"
    And el cliente elimina ambos tokens del almacenamiento local
    And redirige al usuario a la pantalla de login conservando la URL de retorno

  Scenario: [Edge Case] Dos peticiones simultáneas de refresh con el mismo token
    Given que el cliente tiene un accessToken expirado
    And dos componentes del frontend intentan renovar la sesión al mismo tiempo
    When ambos llaman a POST /auth/refresh con el mismo refreshToken en paralelo
    Then solo uno de los dos recibe HTTP 200 con tokens nuevos
    And el segundo recibe HTTP 401 porque el token ya fue rotado por la primera llamada
    And el cliente implementa un mecanismo de cola para evitar llamadas duplicadas de refresh
```

**Complejidad:** S  
**Evaluación INVEST:**
- **I:** Independiente del RBAC; extiende la capa de autenticación de US-A1. ✅
- **N:** La duración del accessToken (1h) y refreshToken (30 días) son negociables. ✅
- **V:** Mejora significativamente la UX del recruiter en sesiones largas. ✅
- **E:** Patrón de refresh token con rotación es bien conocido y estimable. ✅
- **S:** Dos endpoints + lógica de rotación + interceptor en el cliente. ✅
- **T:** El edge case de concurrencia es testable con pruebas de race condition. ✅

---

## Epic E1 — Captación y Registro de Candidatos

> Permitir que los candidatos apliquen a ofertas de trabajo de forma fluida y que el sistema capture, valide y estructure su información automáticamente, eliminando la entrada manual de datos para los recruiters.

---

### US-01 — Aplicación a oferta desde career page

**Historia:**  
Como **candidato**, quiero completar mi aplicación a una oferta de trabajo a través de la career page de la empresa, para postularme en menos de 5 minutos sin necesidad de crear una cuenta.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Aplicación a oferta de trabajo

  Background:
    Given que existe una posición con id "pos-001" y estado "open"
    And la career page de la empresa es accesible públicamente en /careers

  Scenario: [Happy Path] Candidato envía aplicación completa exitosamente
    Given que el candidato accede al formulario de la posición "pos-001"
    And rellena nombre "Ana García", email "ana@email.com", teléfono "+34612345678"
    And adjunta un CV en formato PDF de 2MB
    When hace clic en "Enviar aplicación"
    Then se crea un registro Application con estado "received" en base de datos
    And se crea un registro Candidate vinculado con el email "ana@email.com"
    And el candidato recibe un email de confirmación en menos de 2 minutos
    And la respuesta HTTP es 201 con el applicationId generado

  Scenario: [Error] Formulario rechazado por campos obligatorios vacíos
    Given que el candidato accede al formulario de la posición "pos-001"
    And rellena solo el nombre, dejando email y CV sin completar
    When hace clic en "Enviar aplicación"
    Then el formulario muestra errores inline en los campos "email" y "CV"
    And no se realiza ninguna llamada al endpoint POST /candidates
    And el nombre ya introducido se conserva en el formulario

  Scenario: [Edge Case] Candidato aplica a la misma posición con el mismo email dos veces
    Given que el candidato con email "ana@email.com" ya tiene una Application activa para "pos-001"
    When intenta enviar una nueva aplicación para la misma posición con el mismo email
    Then recibe el mensaje "Ya tienes una aplicación activa para esta posición"
    And no se crea un segundo registro Application ni un segundo Candidate
    And se le ofrece el enlace "Actualizar mi CV" que permite reemplazar el archivo existente
```

**Complejidad:** M  
**Evaluación INVEST:**
- **I:** No depende de otras historias de E1; es el punto de entrada del candidato. ✅
- **N:** Los campos obligatorios y la lógica de duplicados son negociables. ✅
- **V:** Flujo más crítico del producto — sin candidatos no hay proceso de selección. ✅
- **E:** Formulario React + endpoint REST + email. Estimación directa. ✅
- **S:** Un formulario, un endpoint, un email trigger. ✅
- **T:** Los 3 escenarios son automatizables con Cypress o Playwright. ✅

---

### US-02 — Carga y validación de CV

**Historia:**  
Como **candidato**, quiero subir mi CV en formato PDF o DOCX, para que el sistema pueda procesarlo y extraer mi información automáticamente.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Carga de CV del candidato

  Background:
    Given que el endpoint de upload es POST /upload
    And el almacenamiento de archivos es un bucket S3 configurado

  Scenario: [Happy Path] Upload exitoso de CV en PDF dentro del límite
    Given que el candidato tiene un archivo "cv_ana.pdf" de 3MB
    When lo adjunta en el formulario y envía la petición POST /upload
    Then recibe una respuesta HTTP 200
    And el cuerpo contiene "fileUrl" con una URL válida de S3
    And el cuerpo contiene "fileKey" con el identificador único del archivo
    And el archivo es accesible en la URL devuelta

  Scenario: [Error] Rechazo de archivo con formato no soportado
    Given que el candidato tiene un archivo "foto_perfil.png"
    When lo adjunta e intenta subirlo via POST /upload
    Then recibe una respuesta HTTP 400
    And el cuerpo contiene "message": "Formato no soportado. Se aceptan PDF y DOCX únicamente"
    And el archivo no es almacenado en S3

  Scenario: [Edge Case] CV en PDF protegido con contraseña
    Given que el candidato tiene un archivo "cv_protegido.pdf" de 2MB protegido con contraseña
    When lo sube exitosamente via POST /upload (el upload en sí tiene éxito)
    Then el archivo se almacena en S3 y se retorna HTTP 200 con fileUrl
    But el microservicio de parsing marca el resultado como parse_status "failed"
    And el campo "parseError" contiene "El archivo PDF está protegido con contraseña"
    And el recruiter ve el perfil del candidato con el aviso "CV no procesable — revisar manualmente"
```

**Complejidad:** S  
**Evaluación INVEST:**
- **I:** Puede desarrollarse y probarse de forma aislada con un endpoint dedicado. ✅
- **N:** Los formatos aceptados y el límite de tamaño (10MB) son negociables. ✅
- **V:** Sin CV procesable no hay datos para el ranking de IA. ✅
- **E:** Multer + S3 SDK + validaciones de tipo/tamaño. Estimación directa. ✅
- **S:** Un endpoint con validaciones bien acotadas. ✅
- **T:** Los 3 escenarios son verificables con archivos de prueba reales. ✅

---

### US-03 — Parsing automático de CV con IA

**Historia:**  
Como **candidato**, quiero que el sistema extraiga automáticamente mis datos del CV, para no tener que volver a escribir mi historial profesional y académico manualmente.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Parsing automático de CV mediante IA

  Background:
    Given que existe una Application con id "app-001" en estado "received"
    And el CV asociado está en S3 con fileUrl válida
    And el microservicio de parsing está disponible en POST /ai/parse-resume

  Scenario: [Happy Path] Parsing exitoso actualiza el perfil del candidato
    Given que el CV contiene experiencia laboral, educación y lista de skills
    When el sistema llama asincrónicamente a POST /ai/parse-resume con { fileUrl, applicationId: "app-001" }
    Then el microservicio retorna HTTP 200 con un JSON estructurado
    And el JSON contiene "skills" con al menos un elemento
    And el JSON contiene "workExperience" con al menos una entrada
    And el JSON contiene "education" con al menos una entrada
    And el perfil del Candidate se actualiza con esos datos en base de datos
    And el campo "parse_status" del Application cambia a "completed"
    And el proceso completo tarda menos de 10 segundos

  Scenario: [Error] Fallo de la API de IA no bloquea la aplicación del candidato
    Given que la API de IA retorna un error 503 al intentar parsear el CV
    When el microservicio recibe el error tras 3 reintentos con backoff exponencial
    Then el campo "parse_status" del Application se marca como "failed"
    And el campo "parseError" contiene la descripción del error recibido
    And la Application permanece en estado "received" y visible para el recruiter
    And el recruiter recibe una notificación en el sistema: "CV de candidato X requiere revisión manual"

  Scenario: [Edge Case] CV redactado en un idioma no estándar (ej. árabe o japonés)
    Given que el candidato sube un CV completamente en japonés
    When el microservicio de parsing lo procesa con la API de IA
    Then el campo "parse_status" se marca como "completed" si la IA extrae al menos nombre y email
    And los campos de experiencia y skills se rellenan en el idioma original sin traducir
    And el campo "parseLanguage" del Resume se registra como "ja" (código ISO 639-1)
    And el recruiter puede ver el CV original para validar los datos extraídos
```

**Complejidad:** L  
**Evaluación INVEST:**
- **I:** El microservicio es invocado asincrónicamente; no bloquea el flujo de US-01/02. ✅
- **N:** El nivel de detalle extraído (solo skills vs. experiencia completa) es negociable. ✅
- **V:** Elimina la carga manual de datos; núcleo del diferencial competitivo de IA. ✅
- **E:** Requiere spike de 1 día para evaluar la API de IA con CVs de distintos formatos. ⚠️
- **S:** Grande — candidata a dividirse en "parsing básico" y "parsing enriquecido". ⚠️
- **T:** Los 3 escenarios son testables con un conjunto de CVs de prueba. ✅

---

### US-04 — Screening conversacional con chatbot

**Historia:**  
Como **candidato**, quiero responder preguntas de un chatbot de IA durante mi aplicación, para demostrar mi fit con la posición antes de que un humano revise mi candidatura.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Screening conversacional con chatbot de IA

  Background:
    Given que existe una posición "Senior Backend Engineer" con requisitos definidos
    And el candidato tiene una Application activa vinculada a esa posición
    And el chatbot está disponible en POST /ai/chat

  Scenario: [Happy Path] Sesión de chatbot completada genera ScreeningResult
    Given que el candidato inicia una sesión de chatbot con { candidateId, jobPostingId }
    And el chatbot formula 6 preguntas técnicas relevantes al puesto
    When el candidato responde todas las preguntas y llama a POST /ai/chat/complete con sessionId
    Then se crea un ScreeningResult vinculado a la Application con los resultados de la sesión
    And el transcript completo queda almacenado en ChatSession con formato [{ role, content, timestamp }]
    And el recruiter puede acceder al resumen estructurado de la conversación
    And el campo "chat_status" de la ChatSession es "completed"

  Scenario: [Error] Chatbot no responde — timeout de la API de IA
    Given que el candidato ha enviado un mensaje al chatbot
    When la API de IA no responde en 10 segundos
    Then el sistema retorna al candidato el mensaje "El asistente no está disponible temporalmente"
    And la ChatSession permanece activa con el transcript parcial guardado
    And el candidato puede retomar la conversación sin perder las respuestas ya enviadas

  Scenario: [Edge Case] Candidato abandona la sesión a mitad de conversación
    Given que el candidato ha respondido 3 de 6 preguntas del chatbot
    When no envía ningún mensaje durante más de 30 minutos (timeout de inactividad)
    Then la ChatSession cambia su estado a "expired"
    And el transcript parcial (3 preguntas respondidas) se conserva en base de datos
    And si el candidato intenta enviar un nuevo mensaje, recibe "Tu sesión expiró. Inicia una nueva conversación."
    And NO se genera un ScreeningResult a partir de una sesión incompleta
```

**Complejidad:** L  
**Evaluación INVEST:**
- **I:** El chatbot es un microservicio independiente; puede desplegarse sin el ranking. ✅
- **N:** El número de preguntas (5-8) y el criterio de finalización son negociables. ✅
- **V:** Mejora la calidad del cribado y el NPS del candidato (objetivo O3 del PRD). ✅
- **E:** Requiere spike para evaluar latencia real del chatbot con streaming. ⚠️
- **S:** Grande — candidata a dividirse en "chatbot básico" y "generación de ScreeningResult". ⚠️
- **T:** Los 3 escenarios son testables con sesiones simuladas. ✅

---

### US-05 — Generación automática de perfil de candidato

**Historia:**  
Como **recruiter**, quiero que cada nueva aplicación genere automáticamente un perfil estructurado del candidato, para poder iniciar la evaluación de inmediato sin trabajo manual.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Generación automática de perfil de candidato

  Background:
    Given que el endpoint de candidatos es POST /candidates
    And el sistema tiene configurado el flujo de deduplicación por email

  Scenario: [Happy Path] Nueva aplicación crea perfil de candidato automáticamente
    Given que no existe ningún Candidate con email "nuevo@email.com" en el sistema
    When se recibe una aplicación completa para la posición "pos-001" con ese email
    Then se crea un nuevo registro Candidate con los datos del formulario
    And se crea un registro Application con status "received" vinculado al Candidate y al JobPosting
    And el candidato aparece en el Kanban de "pos-001" en la primera columna del flujo
    And el campo "parse_status" de la Application es "pending" hasta que el microservicio de parsing concluya

  Scenario: [Error] Fallo en base de datos durante la creación del perfil
    Given que la base de datos retorna un error de conexión durante el INSERT de Candidate
    When el sistema intenta crear el perfil
    Then el endpoint retorna HTTP 500 con "message": "Error interno. Tu aplicación no fue procesada."
    And no quedan registros parciales de Candidate ni Application en base de datos (rollback transaccional)
    And el candidato ve un mensaje de error con la opción "Reintentar"

  Scenario: [Edge Case] Dos aplicaciones simultáneas con el mismo email llegan al mismo tiempo
    Given que dos peticiones POST /candidates con email "concurrent@email.com" llegan con menos de 100ms de diferencia
    And ambas son para la misma posición "pos-001"
    When ambas peticiones son procesadas por el servidor
    Then solo se crea un único registro Candidate con ese email (constraint UNIQUE en base de datos)
    And solo se crea una Application para esa posición
    And la segunda petición recibe HTTP 409 con "message": "Aplicación duplicada detectada"
```

**Complejidad:** S  
**Evaluación INVEST:**
- **I:** Depende del endpoint de aplicación (US-01) pero la lógica de perfil es separada. ✅
- **N:** Los campos del perfil inicial y la lógica de deduplicación son negociables. ✅
- **V:** Elimina el trabajo manual del recruiter de crear fichas de candidatos. ✅
- **E:** Lógica de base de datos con transacciones y constraint UNIQUE. ✅
- **S:** Lógica acotada en el servicio de candidatos. ✅
- **T:** El edge case de concurrencia es testable con tests de carga simultánea. ✅

---

## Epic E2 — Screening y Ranking con IA

> Reducir el tiempo de cribado inicial automatizando la evaluación y puntuación de candidatos, permitiendo que los recruiters se centren en los perfiles de mayor calidad.

---

### US-06 — Ranking automático de candidatos por IA

**Historia:**  
Como **recruiter**, quiero que la IA puntúe y ordene automáticamente los candidatos según su adecuación a los requisitos de la oferta, para centrarme en los mejores perfiles sin revisar todos los CVs.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Ranking automático de candidatos mediante IA

  Background:
    Given que la posición "pos-001" tiene 20 candidatos con parse_status "completed"
    And el endpoint de ranking es POST /ai/rank-candidates

  Scenario: [Happy Path] Ranking generado y persistido correctamente
    Given que el recruiter lanza el ranking manualmente para "pos-001"
    When el sistema llama a POST /ai/rank-candidates con { jobPostingId: "pos-001" }
    Then se crean o actualizan 20 registros ScreeningResult en base de datos
    And cada registro contiene "ai_score" (float entre 0.0 y 100.0) y "ai_comments" no vacío
    And GET /positions/pos-001/candidates retorna los candidatos ordenados de mayor a menor score
    And el proceso completo tarda menos de 30 segundos para 20 candidatos

  Scenario: [Error] Fallo parcial de la API de IA a mitad del batch
    Given que el ranking se está procesando para 20 candidatos
    When la API de IA falla al procesar los candidatos del 11 al 20 por un error 503
    Then los 10 primeros ScreeningResult ya calculados se persisten en base de datos
    And los 10 fallidos se marcan con "score_status": "failed" para reintento posterior
    And el recruiter ve en la UI "10 candidatos rankeados — 10 pendientes de procesar"
    And puede lanzar el reintento selectivo con un clic

  Scenario: [Edge Case] Ranking ejecutado sobre candidatos con parse_status "failed"
    Given que 5 de los 20 candidatos tienen parse_status "failed" (CV no parseado)
    When se lanza el proceso de ranking para "pos-001"
    Then el ranking solo procesa los 15 candidatos con parse_status "completed"
    And los 5 candidatos sin parsear tienen ScreeningResult con ai_score null
    And en la UI aparecen con la etiqueta "Sin score — CV no procesado" al final del Kanban
    And el recruiter puede marcarlos para revisión manual sin afectar el ranking del resto
```

**Complejidad:** L  
**Evaluación INVEST:**
- **I:** El microservicio de ranking consume perfiles ya parseados; es independiente. ✅
- **N:** El umbral de activación automática y el prompt de scoring son negociables. ✅
- **V:** Objetivo O2 del PRD: automatizar ≥80% del cribado. ✅
- **E:** Requiere spike para evaluar la API de IA con volúmenes de 500+ candidatos. ⚠️
- **S:** Grande — puede dividirse en "ranking básico (manual)" y "ranking automático por umbral". ⚠️
- **T:** Testable con datasets de candidatos con CVs variados. ✅

---

### US-07 — Explicabilidad del score de IA

**Historia:**  
Como **recruiter**, quiero ver los comentarios que explican el score de IA de cada candidato, para poder validar o rechazar la recomendación con criterio propio.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Explicabilidad del score de ranking de IA

  Background:
    Given que el candidato "cand-001" tiene un ScreeningResult con ai_score 72.5
    And el ScreeningResult tiene ai_comments con contenido no vacío

  Scenario: [Happy Path] Score y justificación visibles en el perfil del candidato
    Given que el recruiter accede al perfil del candidato "cand-001"
    When la página carga los datos del ScreeningResult
    Then ve el score "72.5 / 100" con la etiqueta de color verde (≥70)
    And ve el texto de ai_comments explicando los puntos fuertes y débiles
    And el texto menciona al menos un requisito de la oferta que el candidato cumple
    And ve la fecha y hora en que fue generado el último ranking

  Scenario: [Error] Candidato avanzado manualmente sin score de IA disponible
    Given que el recruiter decide avanzar al candidato "cand-002" (ai_score null) a la etapa "Phone Screen"
    When arrastra la tarjeta del candidato a la columna "Phone Screen"
    Then el sistema permite el movimiento y actualiza la Application en base de datos
    And registra en el audit log { actorId, action: "manual_advance", reason: "no_ai_score", timestamp }
    And en el perfil del candidato aparece el badge "Avance manual" junto al campo de score

  Scenario: [Edge Case] Score generado a partir de un CV parcialmente parseado
    Given que el candidato "cand-003" tiene parse_status "completed" pero solo se extrajeron nombre y email (sin skills ni experiencia)
    When el ranking se ejecuta e incluye a "cand-003"
    Then el ScreeningResult de "cand-003" tiene ai_score calculado basándose en los datos disponibles
    And ai_comments contiene la advertencia "Score calculado con información limitada del CV"
    And en la UI aparece un icono de advertencia junto al score indicando "Datos de perfil incompletos"
```

**Complejidad:** S  
**Evaluación INVEST:**
- **I:** Depende de US-06 (el score debe existir), pero la presentación es una historia separada. ✅
- **N:** El formato y extensión máxima de los comentarios son negociables. ✅
- **V:** Construye confianza en el sistema de IA; crítico para la adopción por parte del recruiter. ✅
- **E:** Principalmente presentación de datos ya generados + badge de color. ✅
- **S:** Ajustes en la UI del perfil + campo comments + audit log entry. ✅
- **T:** Verificable con tests de componente y tests de integración de la API. ✅

---

### US-08 — Vista de shortlist para Hiring Manager

**Historia:**  
Como **hiring manager**, quiero ver la lista priorizada de candidatos shortlisted para mis posiciones abiertas, para prepararme para las entrevistas sin necesidad de leer todos los CVs.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Vista de shortlist para Hiring Manager

  Background:
    Given que existe un usuario con rol "hiring_manager" asignado a la posición "Data Scientist"
    And esa posición tiene 5 candidatos en etapa "shortlisted" con scores distintos
    And existe otra posición "Backend Engineer" asignada a un HM diferente

  Scenario: [Happy Path] HM ve solo sus posiciones con candidatos ordenados por score
    Given que el hiring manager accede a su dashboard
    When carga la vista de posiciones asignadas
    Then ve únicamente la posición "Data Scientist", no "Backend Engineer"
    And dentro de esa posición los candidatos aparecen ordenados de mayor a menor ai_score
    And cada fila muestra: nombre, score (con color), skills clave y fecha de aplicación
    And no ve el Kanban completo — solo los candidatos en etapa "shortlisted"

  Scenario: [Error] HM intenta acceder a posición de otro hiring manager
    Given que el hiring manager conoce el id de la posición "Backend Engineer"
    When accede directamente a GET /positions/backend-eng-id/candidates con su JWT
    Then recibe una respuesta HTTP 403
    And el cuerpo contiene "message": "No tienes asignación a esta posición"
    And no se retorna ningún dato de los candidatos de esa posición

  Scenario: [Edge Case] Todos los candidatos de la posición tienen el mismo score (100.0)
    Given que el ranking asignó ai_score 100.0 a los 5 candidatos shortlisted (empate total)
    When el HM carga la vista de shortlist
    Then los candidatos se muestran ordenados por fecha de aplicación ascendente (más antiguo primero) como criterio de desempate
    And en la cabecera aparece la nota "Orden por fecha de aplicación (scores igualados)"
    And el HM puede reordenar manualmente la lista sin alterar los datos en base de datos
```

**Complejidad:** M  
**Evaluación INVEST:**
- **I:** La vista del HM es independiente del Kanban del recruiter. ✅
- **N:** Qué campos se muestran en la lista y los filtros disponibles son negociables. ✅
- **V:** Acelera la preparación de entrevistas y reduce reuniones de pre-briefing. ✅
- **E:** Vista filtrada con RBAC aplicado y ordenación. ✅
- **S:** Una vista + RBAC + lógica de ordenación. ✅
- **T:** Testable con usuarios de diferentes roles y datos de prueba con scores variados. ✅

---

## Epic E3 — Gestión del Pipeline de Selección

> Proporcionar al recruiter una visión en tiempo real del estado de todos los candidatos a través de un tablero Kanban interactivo y configurable.

---

### US-09 — Vista Kanban del pipeline de candidatos

**Historia:**  
Como **recruiter**, quiero ver todos los candidatos de una posición organizados en un tablero Kanban por etapa de entrevista, para tener visibilidad instantánea del estado del pipeline.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Kanban del pipeline de candidatos

  Background:
    Given que la posición "pos-001" tiene un InterviewFlow con 4 etapas: "CV Review", "Phone Screen", "Technical", "Offer"
    And hay 50 candidatos distribuidos entre las 4 etapas

  Scenario: [Happy Path] Kanban carga correctamente con candidatos en sus columnas
    Given que el recruiter accede a la URL /positions/pos-001/pipeline
    When la página termina de cargar
    Then ve 4 columnas con los nombres correctos en el orden definido por InterviewStep.order
    And cada candidato aparece en la columna correspondiente a su Application.current_stage
    And cada tarjeta muestra: nombre, ai_score con color (verde ≥70, amarillo 40-69, rojo <40) y fecha de aplicación
    And el tiempo de carga total (LCP) es inferior a 2.5 segundos con 50 candidatos

  Scenario: [Error] La API de candidatos retorna error — el Kanban muestra estado de error
    Given que el endpoint GET /positions/pos-001/candidates retorna HTTP 500
    When el Kanban intenta cargar los datos
    Then no se muestra una pantalla en blanco ni un crash de React
    And aparece un mensaje "No se pudo cargar el pipeline. Reintentar" con un botón de reintento
    And el botón de reintento vuelve a llamar al endpoint sin recargar la página completa

  Scenario: [Edge Case] Posición con 0 candidatos muestra empty state útil
    Given que la posición "pos-002" existe pero no tiene ninguna Application asociada
    When el recruiter accede al Kanban de "pos-002"
    Then ve las 4 columnas vacías con un empty state en cada una
    And el empty state incluye el mensaje "No hay candidatos en esta etapa"
    And aparece un botón de acción prominente "Publicar oferta" que redirige al flujo de distribución
```

**Complejidad:** M  
**Evaluación INVEST:**
- **I:** El Kanban puede desarrollarse con datos mockeados antes de tener el ranking. ✅
- **N:** El diseño de las tarjetas y la paleta de colores son negociables. ✅
- **V:** Es la pantalla más usada por el recruiter; impacto directo en productividad diaria. ✅
- **E:** Componente React de Kanban alimentado por la API. ✅
- **S:** Una pantalla con variantes desktop/mobile/error/empty. ✅
- **T:** Testable con Cypress y tests de rendimiento con Lighthouse. ✅

---

### US-10 — Mover candidatos entre etapas (drag & drop)

**Historia:**  
Como **recruiter**, quiero arrastrar y soltar tarjetas de candidatos entre columnas del Kanban, para actualizar su etapa en el proceso sin interrumpir mi flujo de trabajo.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Actualización de etapa de candidato mediante drag & drop

  Background:
    Given que el recruiter está en el Kanban de "pos-001"
    And el candidato "cand-001" está en la etapa "CV Review"
    And el endpoint de actualización es PUT /candidates/cand-001/stage

  Scenario: [Happy Path] Candidato movido a nueva etapa con actualización optimista
    Given que el recruiter arrastra la tarjeta de "cand-001"
    When la suelta en la columna "Phone Screen"
    Then la tarjeta aparece en "Phone Screen" inmediatamente (actualización optimista)
    And el sistema llama a PUT /candidates/cand-001/stage con body { stageId: "phone-screen-id" }
    And la API retorna HTTP 200 confirmando la actualización
    And se registra en el audit log { actorId, candidateId, fromStage, toStage, timestamp }

  Scenario: [Error] API retorna error — rollback visual de la tarjeta
    Given que el recruiter ha arrastrado "cand-001" a "Phone Screen"
    When la API retorna HTTP 500
    Then la tarjeta vuelve automáticamente a la columna "CV Review"
    And aparece un toast de error: "No se pudo actualizar la etapa. Inténtalo de nuevo."
    And el estado en base de datos no ha cambiado (permanece en "CV Review")

  Scenario: [Edge Case] Drop fuera de cualquier columna válida
    Given que el recruiter arrastra una tarjeta de candidato
    When la suelta fuera del área de cualquier columna (ej. en el header de la página)
    Then la tarjeta vuelve a su posición original con una animación de retorno
    And no se realiza ninguna llamada al endpoint PUT /candidates/:id/stage
    And no se muestra ningún mensaje de error (el comportamiento es silencioso y esperado)
```

**Complejidad:** M  
**Evaluación INVEST:**
- **I:** Interacción propia con lógica de API y rollback independiente del renderizado del Kanban. ✅
- **N:** La librería de DnD (dnd-kit, react-beautiful-dnd) y la animación son negociables. ✅
- **V:** Reduce de 5 clics a 1 gesto la actualización de estado. ✅
- **E:** Lógica de DnD + llamada API + rollback optimista. Patrón conocido. ✅
- **S:** Una interacción con lógica de API, rollback y audit log. ✅
- **T:** Testable con tests de integración de componentes que simulan drag events. ✅

---

### US-11 — Filtros avanzados en el pipeline

**Historia:**  
Como **recruiter**, quiero filtrar candidatos en el Kanban por score de IA, fecha de aplicación y estado, para encontrar rápidamente los perfiles que necesito revisar.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Filtros avanzados en el Kanban de candidatos

  Background:
    Given que el Kanban de "pos-001" tiene 80 candidatos con scores entre 20 y 98
    And las fechas de aplicación van del 2026-01-01 al 2026-04-05

  Scenario: [Happy Path] Filtro por score reduce los candidatos visibles
    Given que el recruiter activa el filtro "Score mínimo: 70"
    When el filtro es aplicado
    Then solo se muestran candidatos con ai_score ≥ 70 en todas las columnas
    And los contadores de cada columna se actualizan para reflejar el filtro
    And la URL se actualiza con el parámetro ?minScore=70 para que el estado sea compartible

  Scenario: [Error] Combinación de filtros que no retorna resultados
    Given que el recruiter aplica "Score mínimo: 90" y "Fecha: últimas 48 horas"
    When no hay candidatos que cumplan ambas condiciones
    Then cada columna muestra el empty state: "No hay candidatos que coincidan con los filtros"
    And aparece un botón "Limpiar filtros" prominente
    And NO se produce un error de JavaScript ni una pantalla en blanco

  Scenario: [Edge Case] Filtros activos persisten al navegar fuera y volver al Kanban
    Given que el recruiter ha aplicado filtros "Score mínimo: 70" y "Fecha: últimos 7 días"
    When navega al perfil de un candidato y luego pulsa "Atrás" para volver al Kanban
    Then los filtros siguen activos (recuperados desde los query params de la URL)
    And el Kanban muestra los mismos candidatos filtrados sin necesidad de reaplicarlos
```

**Complejidad:** S  
**Evaluación INVEST:**
- **I:** Los filtros son una mejora sobre el Kanban (US-09) pero independientes del DnD (US-10). ✅
- **N:** Los criterios de filtrado disponibles se priorizan con feedback real de recruiters. ✅
- **V:** Esencial para pipelines grandes (>50 candidatos); evita scroll infinito. ✅
- **E:** Estado de filtros en React + query params + filtrado en la query de la API. ✅
- **S:** Un componente de filtros con lógica de estado y URL. ✅
- **T:** Testable con datasets de prueba con variedad de scores y fechas. ✅

---

### US-12 — Configuración de flujos de entrevista personalizados

**Historia:**  
Como **recruiter**, quiero definir las etapas del proceso de selección para cada oferta de trabajo, para que el pipeline refleje exactamente nuestro proceso interno.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Configuración de flujos de entrevista por posición

  Background:
    Given que existe la posición "pos-003" sin InterviewFlow asignado
    And el sistema tiene un flujo por defecto: "Applied → Phone Screen → Interview → Offer"

  Scenario: [Happy Path] Recruiter crea un flujo personalizado con etapas ordenadas
    Given que el recruiter accede a la configuración de la posición "pos-003"
    When define el flujo "CV Review → Technical Test → HR Interview → Final Interview" y guarda
    Then se crea un InterviewFlow con 4 InterviewSteps en el orden definido
    And el Kanban de "pos-003" muestra exactamente esas 4 columnas en ese orden
    And cualquier candidato que aplique a "pos-003" empieza en "CV Review"

  Scenario: [Error] Intento de eliminar etapa con candidatos activos
    Given que la etapa "Technical Test" de "pos-003" tiene 3 candidatos asignados
    When el recruiter intenta eliminar esa etapa del flujo
    Then el sistema retorna un error con "message": "No puedes eliminar una etapa con candidatos activos"
    And la etapa permanece en el flujo sin cambios
    And se sugiere al recruiter mover los candidatos a otra etapa antes de eliminarla

  Scenario: [Edge Case] Posición creada sin configurar flujo utiliza el flujo por defecto
    Given que el recruiter crea la posición "pos-004" sin pasar por el configurador de flujos
    When el primer candidato aplica a "pos-004"
    Then el sistema asigna automáticamente el flujo por defecto a "pos-004"
    And el Kanban muestra las 4 columnas del flujo por defecto
    And el recruiter ve un banner: "Estás usando el flujo de entrevistas por defecto. Puedes personalizarlo en configuración."
```

**Complejidad:** M  
**Evaluación INVEST:**
- **I:** La configuración del flujo es independiente del Kanban como visualización. ✅
- **N:** El flujo por defecto y el número máximo de etapas por flujo son negociables. ✅
- **V:** Adapta el producto a los procesos reales de cada SME cliente. ✅
- **E:** CRUD de InterviewFlow + InterviewStep con ordenación y validaciones. ✅
- **S:** Un formulario de configuración + lógica de guardado + asignación de default. ✅
- **T:** Testable con configuraciones de flujos múltiples y candidatos en distintas etapas. ✅

---

## Epic E4 — Entrevistas y Colaboración

> Centralizar la coordinación de entrevistas y la recogida de feedback en el ATS, eliminando el uso de herramientas externas y agilizando la toma de decisiones.

---

### US-13 — Programar entrevistas con sincronización de calendario

**Historia:**  
Como **recruiter**, quiero programar entrevistas directamente desde el ATS y que se sincronicen automáticamente con Google Calendar, para eliminar la coordinación manual por email.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Programación de entrevistas con sincronización de calendario

  Background:
    Given que el recruiter tiene su Google Calendar conectado via OAuth2
    And el candidato "cand-001" está en etapa "shortlisted" en la posición "pos-001"
    And el entrevistador "interviewer-001" tiene su calendario también conectado

  Scenario: [Happy Path] Entrevista programada y sincronizada en ambos calendarios
    Given que el recruiter completa el formulario con fecha "2026-04-15 10:00", modo "video" y entrevistador "interviewer-001"
    When hace clic en "Confirmar entrevista"
    Then se crea un registro Interview en base de datos con estado "scheduled"
    And se crea un evento en el Google Calendar del recruiter y del entrevistador en menos de 5 segundos
    And el candidato recibe un email con: fecha, hora, modo "video" y enlace de videoconferencia
    And el email llega en menos de 2 minutos desde la confirmación

  Scenario: [Error] Fallo en la API de Google Calendar — entrevista creada sin evento
    Given que la API de Google Calendar retorna HTTP 503 durante la sincronización
    When el sistema intenta crear el evento en el calendario
    Then el registro Interview se crea en base de datos con estado "scheduled" (no se bloquea)
    And el campo "calendarSync" queda como "failed"
    And el recruiter recibe la notificación: "Entrevista guardada pero no sincronizada con calendario. Reintenta la sincronización."
    And hay un botón "Sincronizar ahora" visible en el detalle de la entrevista

  Scenario: [Edge Case] Entrevistador no tiene acceso al calendario conectado en el momento de la programación
    Given que "interviewer-001" no ha autorizado la integración con Google Calendar
    When el recruiter programa una entrevista asignándole como entrevistador
    Then el Interview se crea en base de datos correctamente
    And el evento de calendario solo se crea para el recruiter (no para el entrevistador)
    And "interviewer-001" recibe un email alternativo con todos los detalles de la entrevista
    And aparece un aviso al recruiter: "El entrevistador no tiene calendario conectado — notificado por email"
```

**Complejidad:** L  
**Evaluación INVEST:**
- **I:** La integración de calendario es independiente del formulario de programación. ✅
- **N:** Los calendarios soportados (Google vs. Outlook) y el template del email son negociables. ✅
- **V:** Elimina 30% del tiempo de coordinación manual del recruiter. ✅
- **E:** OAuth2 + Google Calendar API + email. Estimable con spike de 1 día. ✅
- **S:** Puede dividirse en "crear entrevista" y "sincronizar calendario". ⚠️
- **T:** Testable con cuentas de Google sandbox en CI. ✅

---

### US-14 — Enviar feedback estructurado de entrevista

**Historia:**  
Como **hiring manager o entrevistador**, quiero registrar mi evaluación de un candidato dentro del ATS con un score y comentarios, para que el recruiter centralice toda la información de decisión.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Registro de feedback de entrevista

  Background:
    Given que existe la entrevista "int-001" con estado "scheduled"
    And el entrevistador "interviewer-001" está asignado a "int-001"
    And el endpoint de feedback es POST /interviews/int-001/feedback

  Scenario: [Happy Path] Feedback registrado correctamente por el entrevistador asignado
    Given que el entrevistador "interviewer-001" accede al formulario de feedback de "int-001"
    When envía { score: 4, comments: "Buen dominio técnico, comunicación clara" }
    Then se crea un registro Feedback vinculado a "int-001" y a "interviewer-001"
    And la respuesta HTTP es 201 con el feedbackId generado
    And el recruiter recibe una notificación "Nuevo feedback disponible para candidato X"

  Scenario: [Error] Score fuera del rango permitido rechazado
    Given que el entrevistador intenta enviar feedback con score 0
    When llama a POST /interviews/int-001/feedback con { score: 0, comments: "..." }
    Then recibe HTTP 400
    And el cuerpo contiene "message": "El score debe ser un entero entre 1 y 5"
    And ningún registro Feedback es creado en base de datos

  Scenario: [Edge Case] Entrevistador intenta enviar feedback para una entrevista cancelada
    Given que la entrevista "int-002" fue cancelada y tiene estado "cancelled"
    When el entrevistador llama a POST /interviews/int-002/feedback
    Then recibe HTTP 422
    And el cuerpo contiene "message": "No se puede registrar feedback para una entrevista cancelada"
    And el registro Feedback no se crea
    And en la UI el formulario de feedback no es accesible para entrevistas en estado "cancelled"
```

**Complejidad:** S  
**Evaluación INVEST:**
- **I:** El formulario de feedback es independiente de la programación (US-13). ✅
- **N:** La escala de valoración (1-5 vs. 1-10) y los campos de evaluación son negociables. ✅
- **V:** Centraliza la información de decisión; elimina el feedback disperso por email. ✅
- **E:** Un endpoint + validaciones + notificación. Estimación directa. ✅
- **S:** Un formulario con validaciones y un endpoint. ✅
- **T:** Los 3 escenarios son automatizables con tests de integración. ✅

---

### US-15 — Vista consolidada de feedback para decisión de contratación

**Historia:**  
Como **recruiter**, quiero ver el feedback consolidado de todos los entrevistadores sobre un candidato, para tomar una decisión informada de contratación sin buscar información dispersa.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Vista consolidada de feedback de entrevistas

  Background:
    Given que el candidato "cand-001" ha pasado 3 rondas de entrevistas
    And "interviewer-001" envió feedback con score 4
    And "interviewer-002" envió feedback con score 3
    And "interviewer-003" no ha enviado feedback aún

  Scenario: [Happy Path] Panel de feedback muestra todos los evaluadores y el score promedio
    Given que el recruiter accede al perfil del candidato "cand-001"
    When visualiza la sección "Feedback de entrevistas"
    Then ve una fila por cada entrevistador asignado a las entrevistas del candidato
    And las filas de "interviewer-001" e "interviewer-002" muestran su score y comentarios
    And la fila de "interviewer-003" muestra estado "Pendiente"
    And al final del panel aparece "Score promedio: 3.5 / 5" calculado solo sobre los feedbacks recibidos

  Scenario: [Error] Recruiter intenta ver feedback cuando ningún entrevistador ha respondido
    Given que todos los entrevistadores del candidato "cand-002" tienen feedback en estado "Pendiente"
    When el recruiter accede al panel de feedback de "cand-002"
    Then ve el panel con todas las filas en estado "Pendiente"
    And aparece el mensaje informativo "Aún no hay feedback disponible para este candidato"
    And hay un botón "Enviar recordatorio a todos" visible y funcional

  Scenario: [Edge Case] Entrevistador con rol "interviewer" accede al perfil de un candidato que no es el suyo
    Given que "interviewer-001" está asignado a las entrevistas de "cand-001" pero no de "cand-002"
    When accede al perfil de "cand-002"
    Then ve la información básica del candidato (nombre, posición aplicada)
    But no ve el panel de feedback de otros entrevistadores
    And no ve el score promedio calculado a partir de otros evaluadores
    And el panel muestra "No tienes entrevistas asignadas para este candidato"
```

**Complejidad:** M  
**Evaluación INVEST:**
- **I:** Depende de US-14 (el feedback debe existir) pero la presentación consolidada es separada. ✅
- **N:** Las métricas mostradas (promedio, mediana, distribución por score) son negociables. ✅
- **V:** Acelera la decisión final de contratación; reduce reuniones de debriefing. ✅
- **E:** Agregación de datos de Feedback + lógica de RBAC en la presentación. ✅
- **S:** Una sección del perfil del candidato con cálculo de promedio y RBAC. ✅
- **T:** Testable con múltiples entrevistadores, feedbacks parciales y roles distintos. ✅

---

## Epic E5 — Publicación de Ofertas y Career Page

> Maximizar la visibilidad de las ofertas de trabajo con el mínimo esfuerzo del recruiter, y proporcionar una career page de marca propia que atraiga candidatos pasivos.

---

### US-16 — Crear y publicar oferta de trabajo

**Historia:**  
Como **recruiter**, quiero crear una oferta de trabajo con todos sus detalles y publicarla en múltiples job boards con un solo clic, para maximizar el alcance sin multiplicar el tiempo invertido.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Creación y publicación de oferta de trabajo en múltiples canales

  Background:
    Given que los adaptadores de LinkedIn, Indeed y Glassdoor están configurados
    And el recruiter tiene una oferta "job-001" en estado "open" con título, descripción y requisitos completos

  Scenario: [Happy Path] Publicación simultánea exitosa en todos los boards
    Given que el recruiter hace clic en "Publicar en todos los canales" para "job-001"
    When el sistema ejecuta los 3 adaptadores en paralelo
    Then recibe un resumen con el resultado por board: LinkedIn ✅, Indeed ✅, Glassdoor ✅
    And cada board retorna un externalId que se almacena en la base de datos para seguimiento
    And el proceso completo tarda menos de 30 segundos

  Scenario: [Error] Un board falla — los otros no se ven afectados
    Given que el adaptador de Glassdoor retorna HTTP 503 durante la publicación
    When el sistema ejecuta los 3 adaptadores en paralelo (fan-out)
    Then LinkedIn e Indeed reciben la oferta y retornan HTTP 200
    And Glassdoor aparece en el resumen como "Error — Reintentar"
    And la oferta "job-001" queda publicada en 2 de 3 boards
    And el recruiter puede reintentar la publicación en Glassdoor individualmente sin reenviar a los otros

  Scenario: [Edge Case] Intento de publicar oferta en estado "draft"
    Given que la oferta "job-002" tiene estado "draft" (aún no revisada)
    When el recruiter intenta publicarla haciendo clic en "Publicar"
    Then el botón "Publicar en todos los canales" está deshabilitado en la UI
    And si la petición llega directamente a la API (bypass de UI), retorna HTTP 422
    And el cuerpo contiene "message": "La oferta debe estar en estado 'open' para ser distribuida"
    And el sistema sugiere el paso "Revisar y aprobar oferta" con un enlace al flujo de aprobación
```

**Complejidad:** L  
**Evaluación INVEST:**
- **I:** El patrón de adaptador hace que cada board sea independiente entre sí. ✅
- **N:** Los boards soportados en v1 y el timeout por adaptador son negociables. ✅
- **V:** Objetivo O4 del PRD: distribución multi-board en 1 acción. ✅
- **E:** Requiere spike para evaluar las APIs de cada job board (rate limits, formatos). ⚠️
- **S:** Grande — puede lanzarse con 1 board y añadir adaptadores iterativamente. ⚠️
- **T:** Testable con mocks de las APIs de job boards en CI. ✅

---

### US-17 — Career page de marca propia

**Historia:**  
Como **recruiter**, quiero crear y personalizar una career page con el branding de mi empresa, para atraer candidatos orgánicamente y proyectar una imagen profesional.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Career page pública con branding de empresa

  Background:
    Given que la empresa "LTI Corp" tiene slug "lti-corp" configurado
    And tiene 3 posiciones en estado "open" y 2 en estado "closed"
    And la career page pública está en GET /career-page/lti-corp

  Scenario: [Happy Path] Career page pública muestra solo posiciones activas
    Given que un candidato accede a la URL /career-page/lti-corp sin autenticación
    When la página carga
    Then ve exactamente 3 posiciones (las que tienen status "open"), no las 2 "closed"
    And las posiciones están ordenadas por fecha de publicación descendente (más reciente primero)
    And cada posición tiene un botón "Aplicar" que lleva al formulario de aplicación
    And la página carga en menos de 2 segundos en una conexión 4G (medido con Lighthouse)

  Scenario: [Error] Career page de empresa inexistente retorna 404 con página amigable
    Given que no existe ninguna empresa con slug "empresa-inexistente"
    When un candidato accede a /career-page/empresa-inexistente
    Then recibe una página 404 con el mensaje "Esta página no existe o la empresa no tiene career page activa"
    And la página no expone información de otras empresas ni errores técnicos internos

  Scenario: [Edge Case] Career page de empresa sin ninguna posición abierta
    Given que la empresa "LTI Corp" tiene todas sus posiciones en estado "closed"
    When un candidato accede a /career-page/lti-corp
    Then la página carga sin errores mostrando el branding de la empresa
    And aparece el mensaje "En este momento no tenemos posiciones abiertas. ¡Vuelve pronto!"
    And hay un formulario de suscripción para recibir alertas cuando haya nuevas posiciones (campo email)
```

**Complejidad:** M  
**Evaluación INVEST:**
- **I:** La career page es una funcionalidad pública independiente del pipeline interno. ✅
- **N:** El nivel de personalización (fuentes, layout, secciones adicionales) es negociable. ✅
- **V:** Canal de captación orgánica; refuerza employer branding sin coste adicional. ✅
- **E:** Página React pública + endpoint de configuración + S3 para assets. ✅
- **S:** Una página pública + un formulario de configuración de branding. ✅
- **T:** Testable con Lighthouse para performance, accesibilidad y SEO básico. ✅

---

### US-18 — Tracking de fuente de candidatos

**Historia:**  
Como **recruiter**, quiero saber desde qué canal llegó cada candidato, para medir la efectividad de cada fuente y optimizar el gasto en adquisición de talento.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Tracking automático de fuente de candidatos

  Background:
    Given que el sistema captura parámetros UTM de la URL de entrada del candidato
    And el campo "source" existe en el modelo Application

  Scenario: [Happy Path] Fuente registrada automáticamente desde enlace de LinkedIn
    Given que el candidato accede a la oferta desde el enlace "https://careers.lti.com/pos-001?utm_source=linkedin&utm_medium=job_post"
    When completa y envía su aplicación
    Then el campo Application.source se registra como "linkedin"
    And el campo Application.utm_medium se registra como "job_post"
    And el recruiter puede ver "LinkedIn" como fuente en el perfil del candidato

  Scenario: [Error] Parámetros UTM con valores malformados no rompen el formulario
    Given que el candidato accede con UTM malformados: "?utm_source=<script>alert(1)</script>"
    When el sistema intenta capturar los parámetros UTM
    Then los parámetros son sanitizados y el campo source se almacena como cadena escapada o como "unknown"
    And el formulario de aplicación funciona correctamente sin ningún XSS
    And no se producen errores en consola ni en el servidor

  Scenario: [Edge Case] UTM con valor extremadamente largo (>500 caracteres)
    Given que el candidato llega con un parámetro utm_source de 600 caracteres de longitud
    When el sistema intenta guardar el valor en base de datos
    Then el valor es truncado a 255 caracteres antes del INSERT
    And la aplicación se procesa con normalidad
    And en el audit log se registra un aviso "utm_source truncado por longitud excesiva"
```

**Complejidad:** S  
**Evaluación INVEST:**
- **I:** El tracking UTM es independiente del formulario principal; se añade sin modificarlo. ✅
- **N:** Los parámetros UTM capturados y el modelo de fuentes predefinidas son negociables. ✅
- **V:** Optimiza el ROI de los canales de captación con datos reales. ✅
- **E:** Captura de query params en el frontend + campo en DB + truncado. ✅
- **S:** Un campo adicional en Application + lógica de captura en el cliente. ✅
- **T:** El edge case de XSS es verificable con tests de seguridad automatizados. ✅

---

## Epic E6 — Analytics y Cumplimiento GDPR

> Proporcionar a los recruiters datos accionables sobre su proceso de selección y garantizar el cumplimiento de la normativa de protección de datos desde el primer día.

---

### US-19 — Dashboard de métricas de reclutamiento

**Historia:**  
Como **recruiter**, quiero ver las métricas clave de mi proceso de selección en un dashboard, para identificar cuellos de botella y tomar decisiones de mejora basadas en datos.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Dashboard de métricas de reclutamiento

  Background:
    Given que el recruiter tiene al menos 30 días de actividad en el sistema
    And existen datos de aplicaciones, movimientos de pipeline y contrataciones

  Scenario: [Happy Path] Dashboard carga métricas clave del período seleccionado
    Given que el recruiter selecciona el período "Últimos 30 días"
    When el dashboard carga los datos
    Then ve el "Tiempo medio hasta shortlist" en días con una tendencia (+/- respecto al mes anterior)
    And ve el "Embudo de conversión" con el porcentaje de paso entre cada etapa
    And ve el "Número de contrataciones" en el período
    And todas las métricas cargan en menos de 2 segundos

  Scenario: [Error] Período seleccionado sin datos — dashboard muestra empty state amigable
    Given que el recruiter selecciona el período "Últimos 7 días" y no hay actividad en ese rango
    When el dashboard intenta cargar los datos
    Then no se producen errores de JavaScript ni pantallas en blanco
    And cada sección de métrica muestra "Sin datos para este período" con una ilustración
    And aparece la sugerencia "Amplía el rango de fechas para ver resultados"

  Scenario: [Edge Case] Dashboard filtrado por posición que fue archivada
    Given que el recruiter filtra el dashboard por la posición "pos-archived" que fue cerrada hace 6 meses
    When los datos son cargados
    Then el dashboard muestra las métricas históricas de esa posición correctamente
    And aparece un badge "Posición cerrada" junto al nombre del filtro
    And los datos históricos de posiciones cerradas siguen siendo accesibles para análisis retrospectivo
```

**Complejidad:** M  
**Evaluación INVEST:**
- **I:** El dashboard consume datos ya existentes en base de datos; sin dependencias de lógica de negocio nueva. ✅
- **N:** Las métricas prioritarias en la v1 son negociables con recruiters reales. ✅
- **V:** Objetivo O1 del PRD: medir el baseline de time-to-shortlist para reducirlo un 60%. ✅
- **E:** Queries de agregación en PostgreSQL + componentes de chart (Recharts). ✅
- **S:** Puede dividirse en "métricas de tiempo" y "métricas de conversión de embudo". ⚠️
- **T:** Testable con datasets de prueba con fechas y estados conocidos. ✅

---

### US-20 — Solicitud de eliminación de datos (GDPR)

**Historia:**  
Como **candidato**, quiero solicitar la eliminación de mis datos personales del sistema, para ejercer mi derecho al olvido según el RGPD.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Eliminación de datos personales (Derecho al olvido — GDPR)

  Background:
    Given que el candidato "cand-001" tiene nombre "Ana García", email "ana@email.com", teléfono "+34612345678"
    And tiene un CV almacenado en S3 en "s3://bucket/cvs/cand-001.pdf"
    And el endpoint de borrado es DELETE /candidates/cand-001/data (restringido a rol "admin")

  Scenario: [Happy Path] Anonimización exitosa de datos PII y borrado de S3
    Given que el admin recibe una solicitud de borrado y llama a DELETE /candidates/cand-001/data
    When el sistema procesa la petición
    Then los campos nombre, email y teléfono del Candidate se reemplazan por "[REDACTED]"
    And el archivo CV es eliminado de S3 en menos de 5 minutos
    And el registro Candidate permanece en base de datos (preserva integridad de estadísticas históricas)
    And se crea una entrada en AuditLog con { action: "data_deletion", actorId, candidateId, timestamp }

  Scenario: [Error] Borrado rechazado para usuario sin rol "admin"
    Given que un recruiter intenta llamar a DELETE /candidates/cand-001/data
    When el middleware de RBAC evalúa la petición
    Then recibe HTTP 403
    And el cuerpo contiene "message": "Solo los administradores pueden ejecutar eliminaciones de datos"
    And ningún campo del candidato es modificado en base de datos

  Scenario: [Edge Case] Candidato con entrevistas programadas futuras solicita borrado
    Given que "cand-001" tiene una entrevista programada para mañana (estado "scheduled")
    When el admin ejecuta DELETE /candidates/cand-001/data
    Then el sistema cancela automáticamente todas las entrevistas futuras del candidato
    And envía un email de cancelación al entrevistador asignado indicando que el candidato se ha retirado
    And procede con la anonimización de los datos PII del candidato
    And en el Interview cancelado queda registrado { cancelReason: "candidate_data_deletion" }
```

**Complejidad:** M  
**Evaluación INVEST:**
- **I:** La funcionalidad de borrado es independiente; solo requiere permisos de admin. ✅
- **N:** El SLA de respuesta a solicitudes GDPR (72h) y el proceso de notificación son negociables con legal. ✅
- **V:** Objetivo O5 del PRD: GDPR compliance desde el día 1. Evita sanciones de hasta €20M. ✅
- **E:** Anonimización en DB + delete S3 + audit log + cancelación de entrevistas. Estimable. ✅
- **S:** Un endpoint con lógica acotada y side effects bien definidos. ✅
- **T:** Verificable comparando el estado de los campos antes y después de la operación. ✅

---

### US-21 — Exportación de datos personales (portabilidad GDPR)

**Historia:**  
Como **candidato**, quiero descargar todos los datos que el sistema tiene sobre mí, para ejercer mi derecho de portabilidad de datos según el RGPD.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Exportación de datos personales (Portabilidad — GDPR)

  Background:
    Given que el candidato "cand-001" tiene perfil completo con 2 aplicaciones, 1 ChatSession y 3 ScreeningResults
    And el endpoint de exportación es GET /candidates/cand-001/export

  Scenario: [Happy Path] Exportación completa en JSON con todos los datos del candidato
    Given que el admin o el propio candidato autenticado llama a GET /candidates/cand-001/export
    When el sistema genera el archivo de exportación
    Then retorna HTTP 200 con Content-Type "application/json"
    And el JSON contiene secciones: "profile", "applications", "screeningResults", "chatTranscripts"
    And todos los campos de datos personales están incluidos con sus valores actuales
    And el archivo se genera en menos de 5 segundos

  Scenario: [Error] Recruiter sin permisos intenta exportar datos de otro candidato
    Given que el recruiter "rec-001" llama a GET /candidates/cand-002/export
    When el middleware de autorización evalúa la petición
    Then recibe HTTP 403
    And el cuerpo contiene "message": "No tienes permisos para exportar datos de este candidato"
    And no se genera ningún archivo ni se expone ningún dato de "cand-002"

  Scenario: [Edge Case] Candidato con múltiples aplicaciones a diferentes empresas en la misma instancia
    Given que "cand-001" tiene aplicaciones a "Empresa A" (pos-001) y "Empresa B" (pos-002)
    When el admin ejecuta la exportación
    Then el JSON incluye las aplicaciones a ambas empresas en el array "applications"
    And cada aplicación incluye el nombre de la posición y la empresa correspondiente
    And los ScreeningResults de ambas aplicaciones están incluidos correctamente referenciados
```

**Complejidad:** S  
**Evaluación INVEST:**
- **I:** Independiente de US-20; son derechos GDPR distintos (Art. 17 vs. Art. 20). ✅
- **N:** El formato de exportación (JSON vs. CSV) y las secciones incluidas son negociables. ✅
- **V:** Cumplimiento del Artículo 20 del RGPD; evita reclamaciones ante la AEPD. ✅
- **E:** Query completa del candidato + serialización a JSON. Directamente estimable. ✅
- **S:** Un endpoint de exportación con una query comprehensiva. ✅
- **T:** Testable comparando el contenido del export con los datos en base de datos. ✅

---

### US-22 — Retención automática y anonimización programada

**Historia:**  
Como **oficial de cumplimiento**, quiero que el sistema anonimice automáticamente los datos de candidatos inactivos tras 24 meses, para garantizar el cumplimiento de la política de retención sin intervención manual.

**Criterios de aceptación (Gherkin):**

```gherkin
Feature: Retención automática y anonimización programada de datos

  Background:
    Given que el cron job de retención se ejecuta diariamente a las 02:00 UTC
    And el período de retención configurado es 24 meses de inactividad
    And "inactividad" se define como: sin nuevas Applications, movimientos de etapa ni ChatSessions

  Scenario: [Happy Path] Candidatos inactivos anonimizados correctamente por el cron job
    Given que el candidato "cand-old" no ha tenido actividad desde hace 25 meses
    When el cron job de retención ejecuta
    Then los campos PII de "cand-old" son anonimizados (nombre, email, teléfono → "[REDACTED]")
    And los CVs son eliminados de S3
    And se genera una entrada en AuditLog con { action: "auto_retention", candidateId, processedAt }
    And el informe del cron incluye el total de candidatos procesados en esa ejecución

  Scenario: [Error] Candidato con actividad reciente no es anonimizado
    Given que "cand-active" tiene una entrevista programada hace 10 días (última actividad reciente)
    When el cron job de retención ejecuta
    Then "cand-active" NO es incluido en el batch de anonimización
    And sus datos permanecen intactos en base de datos
    And el contador de 24 meses se reinicia desde la fecha de su última actividad

  Scenario: [Edge Case] Candidato que actualiza su perfil el mismo día que el cron job ejecuta
    Given que "cand-edge" no ha tenido actividad en 23 meses y 29 días
    And actualiza su CV a las 01:55 UTC (5 minutos antes del cron de las 02:00)
    When el cron job ejecuta a las 02:00 UTC
    Then "cand-edge" NO es anonimizado porque su última actividad fue hace menos de 24 meses
    And el sistema calcula la inactividad en base a la marca de tiempo exacta, no solo la fecha
    And en el próximo ciclo diario el contador refleja la actividad del día actual
```

**Complejidad:** M  
**Evaluación INVEST:**
- **I:** El cron job es un proceso de background independiente que no afecta el flujo principal. ✅
- **N:** El período de 24 meses puede configurarse, previa validación legal. ✅
- **V:** Evita sanciones GDPR de hasta €20M o el 4% de la facturación global anual. ✅
- **E:** Cron job + query de candidatos inactivos + anonimización + audit log. ✅
- **S:** Un job con lógica de selección acotada y side effects bien definidos. ✅
- **T:** Testable manipulando timestamps de última actividad en el entorno de test. ✅

---

## 9. User Story Map

> Organiza las 25 historias por actividad del usuario (eje horizontal) y prioridad de entrega (eje vertical). Las historias de la misma fila forman el **"walking skeleton"** de cada release.

```
╔══════════════════════════════════════════════════════════════════════════════════════════════════════════════╗
║                                    USER STORY MAP — ATS/LTI                                                  ║
╠════════════════╦═══════════════════╦══════════════════╦════════════════╦════════════╦════════════════════════╣
║  ACTIVIDAD     ║  ACCESO Y         ║  CAPTACIÓN DE    ║  EVALUACIÓN    ║  GESTIÓN   ║  VISIBILIDAD Y         ║
║  (backbone)    ║  SEGURIDAD        ║  CANDIDATOS      ║  CON IA        ║  PIPELINE  ║  COMPLIANCE            ║
╠════════════════╬═══════════════════╬══════════════════╬════════════════╬════════════╬════════════════════════╣
║                ║  US-A1            ║  US-01           ║  US-06         ║  US-09     ║  US-16                 ║
║  RELEASE 1     ║  Login            ║  Aplicar a       ║  Ranking IA    ║  Kanban    ║  Crear y publicar      ║
║  (MVP)         ║                   ║  oferta          ║                ║  pipeline  ║  oferta                ║
║                ╠═══════════════════╬══════════════════╬════════════════╬════════════╬════════════════════════╣
║                ║  US-A2            ║  US-02           ║  US-07         ║  US-10     ║  US-17                 ║
║                ║  RBAC             ║  Subir CV        ║  Score         ║  Drag &    ║  Career page           ║
║                ║                   ║                  ║  explicable    ║  drop      ║                        ║
║                ╠═══════════════════╬══════════════════╬════════════════╬════════════╬════════════════════════╣
║                ║  US-A3            ║  US-03           ║  US-08         ║  US-11     ║  US-20                 ║
║                ║  Renovar          ║  Parsing IA      ║  Vista HM      ║  Filtros   ║  GDPR borrado          ║
║                ║  sesión           ║  de CV           ║  shortlist     ║  avanzados ║                        ║
╠════════════════╬═══════════════════╬══════════════════╬════════════════╬════════════╬════════════════════════╣
║                ║                   ║  US-04           ║                ║  US-12     ║  US-13                 ║
║  RELEASE 2     ║                   ║  Chatbot         ║                ║  Flujos    ║  Programar             ║
║  (Completo)    ║                   ║  screening       ║                ║  custom    ║  entrevistas           ║
║                ╠═══════════════════╬══════════════════╬════════════════╬════════════╬════════════════════════╣
║                ║                   ║  US-05           ║                ║            ║  US-14                 ║
║                ║                   ║  Perfil auto-    ║                ║            ║  Feedback              ║
║                ║                   ║  generado        ║                ║            ║  entrevista            ║
║                ╠═══════════════════╬══════════════════╬════════════════╬════════════╬════════════════════════╣
║                ║                   ║                  ║                ║            ║  US-15                 ║
║                ║                   ║                  ║                ║            ║  Vista feedback        ║
║                ║                   ║                  ║                ║            ║  consolidado           ║
╠════════════════╬═══════════════════╬══════════════════╬════════════════╬════════════╬════════════════════════╣
║                ║                   ║                  ║                ║            ║  US-19                 ║
║  RELEASE 3     ║                   ║                  ║                ║            ║  Dashboard             ║
║  (Madurez)     ║                   ║                  ║                ║            ║  analytics             ║
║                ╠═══════════════════╬══════════════════╬════════════════╬════════════╬════════════════════════╣
║                ║                   ║                  ║                ║            ║  US-18                 ║
║                ║                   ║                  ║                ║            ║  Tracking              ║
║                ║                   ║                  ║                ║            ║  fuente UTM            ║
║                ╠═══════════════════╬══════════════════╬════════════════╬════════════╬════════════════════════╣
║                ║                   ║                  ║                ║            ║  US-21                 ║
║                ║                   ║                  ║                ║            ║  Portabilidad          ║
║                ║                   ║                  ║                ║            ║  GDPR                  ║
║                ╠═══════════════════╬══════════════════╬════════════════╬════════════╬════════════════════════╣
║                ║                   ║                  ║                ║            ║  US-22                 ║
║                ║                   ║                  ║                ║            ║  Retención             ║
║                ║                   ║                  ║                ║            ║  automática            ║
╚════════════════╩═══════════════════╩══════════════════╩════════════════╩════════════╩════════════════════════╝
```

### Leyenda de releases

| Release | Objetivo | Historias | Valor entregado |
|---------|----------|-----------|-----------------|
| **R1 — MVP** | Flujo extremo a extremo funcional | US-A1, A2, A3, US-01, 02, 03, US-06, 07, 08, US-09, 10, 11, US-16, 17, 20 | Candidato aplica → IA rankea → recruiter gestiona el pipeline |
| **R2 — Completo** | Automatización total + colaboración | US-04, 05, US-12, US-13, 14, 15 | Chatbot, programación de entrevistas y feedback centralizado |
| **R3 — Madurez** | Datos e inteligencia | US-18, 19, US-21, 22 | Decisiones basadas en datos + GDPR completamente automatizado |

---

### Resumen del backlog por complejidad

| Épica | Stories | S | M | L | Release |
|-------|---------|---|---|---|---------|
| E0 — Autenticación | 3 | 3 | 0 | 0 | R1 |
| E1 — Captación | 5 | 1 | 1 | 3 | R1/R2 |
| E2 — Screening IA | 3 | 1 | 1 | 1 | R1 |
| E3 — Pipeline | 4 | 1 | 3 | 0 | R1/R2 |
| E4 — Entrevistas | 3 | 1 | 1 | 1 | R2 |
| E5 — Publicación | 3 | 1 | 1 | 1 | R1/R2/R3 |
| E6 — Analytics/GDPR | 4 | 1 | 3 | 0 | R3 |
| **TOTAL** | **25** | **9** | **10** | **6** | |
