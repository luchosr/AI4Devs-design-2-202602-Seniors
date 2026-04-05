# Tickets de Trabajo — ATS/LTI
**Épica:** E1 — Captación y Registro de Candidatos  
**User Story:** US-01 — Aplicación a oferta desde career page  
**Versión:** 1.0 | **Fecha:** 2026-04-05  
**Historia:** Como candidato, quiero completar mi aplicación a una oferta de trabajo a través de la career page de la empresa, para postularme en menos de 5 minutos sin necesidad de crear una cuenta.

---

## Resumen del backlog de US-01

| Ticket | Título | Tipo | SP | Prioridad | Depende de |
|--------|--------|------|----|-----------|------------|
| [TK-001](#tk-001) | Migración DB: entidades Candidate, Application y JobPosting | Chore | 3 | 🔴 Critical | — |
| [TK-002](#tk-002) | API: endpoint POST /candidates con validaciones | Feature | 5 | 🔴 Critical | TK-001 |
| [TK-003](#tk-003) | API: lógica de deduplicación de candidatos por email | Feature | 3 | 🟠 High | TK-002 |
| [TK-004](#tk-004) | API: servicio de email de confirmación de aplicación | Feature | 3 | 🟠 High | TK-002 |
| [TK-005](#tk-005) | Frontend: componente del formulario de aplicación (UI) | Feature | 5 | 🔴 Critical | TK-001 |
| [TK-006](#tk-006) | Frontend: validaciones client-side del formulario | Feature | 2 | 🟠 High | TK-005 |
| [TK-007](#tk-007) | Frontend: integración del formulario con la API | Feature | 3 | 🟠 High | TK-002, TK-005 |
| [TK-008](#tk-008) | Tests unitarios: candidateService y lógica de deduplicación | Test | 2 | 🟠 High | TK-003 |
| [TK-009](#tk-009) | Tests de integración: endpoint POST /candidates | Test | 3 | 🟠 High | TK-004 |
| [TK-010](#tk-010) | Tests E2E: flujo completo de aplicación a oferta | Test | 5 | 🟡 Medium | TK-007 |
| **TOTAL** | | | **34 SP** | | |

**Escala de Story Points (Fibonacci):** 1 · 2 · 3 · 5 · 8 · 13  
**Velocidad de referencia:** 30–40 SP/sprint (2 semanas)  
**Estimación de entrega:** 1 sprint

---

## Definition of Done (aplica a todos los tickets)

- [ ] El código ha sido revisado por al menos 1 peer (pull request aprobado)
- [ ] Los tests del ticket pasan en CI sin flakiness
- [ ] No se introducen regresiones en tickets anteriores (suite completa en verde)
- [ ] El endpoint o componente está documentado en el OpenAPI spec o en el Storybook
- [ ] No hay vulnerabilidades de seguridad detectadas (OWASP Top 10 verificado para el scope del ticket)
- [ ] El código sigue las convenciones del proyecto (TypeScript strict, ESLint, Prettier)

---

## Tickets

---

### TK-001

**Tipo:** Chore — Migración de base de datos  
**Título:** Migración DB: entidades Candidate, Application y JobPosting  
**Prioridad:** 🔴 Critical  
**Story Points:** 3  
**Depende de:** —  
**Bloquea:** TK-002, TK-005  
**Rol sugerido:** Backend Engineer

#### Descripción

Crear las migraciones de Prisma para las tres entidades núcleo de US-01. Sin este esquema no puede ejecutarse ningún ticket del backlog de la US.

Las entidades a crear son:

**Candidate**
```prisma
model Candidate {
  id          String   @id @default(uuid())
  firstName   String   @db.VarChar(100)
  lastName    String   @db.VarChar(100)
  email       String   @unique @db.VarChar(255)
  phone       String?  @db.VarChar(20)
  createdAt   DateTime @default(now())
  applications Application[]
}
```

**JobPosting**
```prisma
model JobPosting {
  id          String   @id @default(uuid())
  title       String   @db.VarChar(200)
  description String
  status      String   @default("open")  // open | closed | draft
  postedDate  DateTime @default(now())
  applications Application[]
}
```

**Application**
```prisma
model Application {
  id            String   @id @default(uuid())
  candidateId   String
  jobPostingId  String
  status        String   @default("received") // received | reviewing | shortlisted | rejected
  source        String?  @db.VarChar(255)
  appliedOn     DateTime @default(now())
  candidate     Candidate   @relation(fields: [candidateId], references: [id])
  jobPosting    JobPosting  @relation(fields: [jobPostingId], references: [id])

  @@unique([candidateId, jobPostingId])  // Constraint de deduplicación
}
```

#### Criterios de aceptación

```gherkin
Scenario: Migración ejecutada sin errores
  Given que el entorno de base de datos PostgreSQL está disponible
  When se ejecuta "npx prisma migrate dev --name create_candidate_application_jobposting"
  Then la migración se completa con código de salida 0
  And las tres tablas existen en la base de datos con los campos correctos
  And el constraint UNIQUE en Application(candidateId, jobPostingId) está activo

Scenario: Rollback de la migración es posible
  Given que la migración TK-001 ha sido aplicada
  When se ejecuta el rollback de la migración
  Then las tres tablas desaparecen sin dejar datos huérfanos
  And el estado de la base de datos es idéntico al anterior a la migración

Scenario: Seed de datos de prueba funciona tras la migración
  Given que la migración ha sido aplicada
  When se ejecuta "npx prisma db seed"
  Then se insertan al menos 1 JobPosting en estado "open", 2 Candidates y 2 Applications
  And todos los registros son recuperables con Prisma Client sin errores
```

#### Notas técnicas
- Añadir índice en `Application.jobPostingId` para optimizar las queries de listado por posición
- Añadir índice en `Candidate.email` aunque sea UNIQUE (el constraint ya crea el índice en PostgreSQL)
- El campo `status` de JobPosting y Application se implementará como `String` en v1; migrar a `enum` en v2 si se detecta inconsistencia

---

### TK-002

**Tipo:** Feature — Backend  
**Título:** API: endpoint POST /candidates con validaciones de entrada  
**Prioridad:** 🔴 Critical  
**Story Points:** 5  
**Depende de:** TK-001  
**Bloquea:** TK-003, TK-004, TK-007  
**Rol sugerido:** Backend Engineer

#### Descripción

Implementar el endpoint `POST /candidates` siguiendo la arquitectura DDD del proyecto (presentation → application → domain → infrastructure). El endpoint recibe los datos del formulario de aplicación, los valida, crea los registros de `Candidate` y `Application` en base de datos y retorna el `applicationId`.

**Contrato del endpoint:**

```
POST /candidates
Content-Type: application/json
Authorization: no requerida (endpoint público)

Request body:
{
  "firstName": "Ana",
  "lastName": "García",
  "email": "ana@email.com",
  "phone": "+34612345678",       // opcional
  "jobPostingId": "pos-001",
  "cvFileUrl": "s3://bucket/cv/ana.pdf",  // opcional en este ticket; se enlaza desde TK de upload
  "source": "linkedin"           // opcional, capturado por el frontend
}

Response 201:
{
  "applicationId": "uuid-generado",
  "candidateId": "uuid-generado",
  "status": "received"
}
```

**Reglas de validación a implementar:**
- `firstName`, `lastName`: obligatorios, solo letras y espacios, máx. 100 chars
- `email`: obligatorio, formato RFC 5322, máx. 255 chars
- `phone`: opcional, formato E.164 (`+34XXXXXXXXX`), máx. 20 chars
- `jobPostingId`: obligatorio, UUID válido, debe existir en DB con `status = "open"`

#### Criterios de aceptación

```gherkin
Scenario: [Happy Path] Candidato nuevo aplica a posición abierta
  Given que "pos-001" existe con status "open"
  And no existe ningún Candidate con email "ana@email.com"
  When se llama a POST /candidates con payload válido
  Then la respuesta es HTTP 201
  And el body contiene "applicationId" y "candidateId" en formato UUID
  And en base de datos existe un Candidate con email "ana@email.com"
  And existe un Application con status "received" vinculando ese Candidate a "pos-001"

Scenario: [Error] Email con formato inválido es rechazado
  Given que el payload contiene "email": "no-es-un-email"
  When se llama a POST /candidates
  Then la respuesta es HTTP 400
  And el body contiene "errors": [{ "field": "email", "message": "Formato de email inválido" }]
  And no se crea ningún registro en base de datos

Scenario: [Error] jobPostingId apunta a posición cerrada
  Given que "pos-closed" existe con status "closed"
  When se llama a POST /candidates con "jobPostingId": "pos-closed"
  Then la respuesta es HTTP 422
  And el body contiene "message": "La posición no está disponible para nuevas aplicaciones"

Scenario: [Error] jobPostingId no existe en base de datos
  Given que "pos-inexistente" no existe en la tabla JobPosting
  When se llama a POST /candidates con ese jobPostingId
  Then la respuesta es HTTP 404
  And el body contiene "message": "Posición no encontrada"

Scenario: [Edge Case] Nombre con caracteres especiales válidos (ej. acentos, ñ)
  Given que el payload contiene "firstName": "José María", "lastName": "Muñoz-Pérez"
  When se llama a POST /candidates
  Then la respuesta es HTTP 201
  And el Candidate se almacena con el nombre exacto sin transformaciones ni escapes
```

#### Notas técnicas
- Usar `express-validator` para las validaciones de entrada; no duplicar la lógica en el controlador
- La creación de Candidate y Application debe ejecutarse en una **transacción** de Prisma para garantizar atomicidad
- El endpoint es público (no requiere JWT) porque los candidatos son usuarios externos
- Añadir rate limiting: máximo 5 requests por IP en 1 minuto para prevenir spam

---

### TK-003

**Tipo:** Feature — Backend  
**Título:** API: lógica de deduplicación de candidatos por email y posición  
**Prioridad:** 🟠 High  
**Story Points:** 3  
**Depende de:** TK-002  
**Bloquea:** TK-008  
**Rol sugerido:** Backend Engineer

#### Descripción

Implementar en `candidateService` la lógica de deduplicación con dos casos:

1. **Candidato ya existe (mismo email), posición nueva:** reutilizar el Candidate existente y crear una nueva Application
2. **Candidato ya existe + ya aplicó a la misma posición:** bloquear la aplicación y retornar el error descriptivo con el enlace de actualización de CV

La detección se apoya en el constraint `UNIQUE(candidateId, jobPostingId)` de la tabla Application, pero la lógica de negocio debe detectarlo antes para dar un mensaje de error útil (no un error crudo de base de datos).

#### Criterios de aceptación

```gherkin
Scenario: [Happy Path] Candidato existente aplica a una nueva posición
  Given que existe un Candidate con email "ana@email.com" (candidateId "cand-001")
  And "cand-001" NO tiene Application para "pos-002"
  When se llama a POST /candidates con email "ana@email.com" y jobPostingId "pos-002"
  Then la respuesta es HTTP 201
  And NO se crea un nuevo Candidate (sigue existiendo solo "cand-001")
  And se crea una nueva Application vinculando "cand-001" con "pos-002"

Scenario: [Error] Candidato intenta aplicar dos veces a la misma posición
  Given que "cand-001" ya tiene una Application activa para "pos-001"
  When se llama a POST /candidates con el mismo email y jobPostingId "pos-001"
  Then la respuesta es HTTP 409
  And el body contiene "message": "Ya tienes una aplicación activa para esta posición"
  And el body contiene "updateCvUrl": "/applications/{applicationId}/update-cv"
  And no se crea ningún registro duplicado en base de datos

Scenario: [Edge Case] Email enviado con distinto casing (ej. "ANA@Email.COM")
  Given que existe un Candidate con email "ana@email.com" (en minúsculas)
  When se llama a POST /candidates con email "ANA@Email.COM"
  Then el sistema normaliza el email a minúsculas antes de la búsqueda
  And detecta al Candidate existente y reutiliza "cand-001"
  And no se crea un Candidate duplicado con el email en mayúsculas
```

#### Notas técnicas
- Normalizar el email a lowercase en el service layer antes de cualquier operación de lectura o escritura
- La búsqueda de candidato existente debe ejecutarse en la misma transacción que el INSERT de Application para evitar race conditions
- El mensaje de error de duplicado no debe exponer el `candidateId` interno por seguridad

---

### TK-004

**Tipo:** Feature — Backend  
**Título:** API: servicio de email de confirmación de aplicación  
**Prioridad:** 🟠 High  
**Story Points:** 3  
**Depende de:** TK-002  
**Bloquea:** TK-009  
**Rol sugerido:** Backend Engineer

#### Descripción

Implementar el servicio de notificación por email que envía al candidato una confirmación tras registrar su aplicación exitosamente. El email debe:
- Enviarse de forma **asíncrona** (no bloquear la respuesta HTTP 201)
- Usar una **cola de mensajes** o al menos un proceso async con reintentos (máximo 3 intentos con backoff)
- Usar un **template HTML** de marca con los datos de la posición

**Datos del email:**
- Para: `candidate.email`
- Asunto: `Tu aplicación a [JobPosting.title] ha sido recibida`
- Cuerpo: nombre del candidato, nombre de la posición, fecha de aplicación, mensaje de próximos pasos

**Proveedor de email:** AWS SES (según arquitectura del PRD). En entorno de test usar Mailtrap o nodemailer con SMTP sandbox.

#### Criterios de aceptación

```gherkin
Scenario: [Happy Path] Email enviado tras aplicación exitosa
  Given que POST /candidates ha retornado HTTP 201 para "ana@email.com"
  When el servicio de email procesa el evento de nueva aplicación
  Then el email llega a "ana@email.com" en menos de 2 minutos
  And el asunto contiene el título de la posición aplicada
  And el cuerpo contiene el nombre "Ana" y la fecha de la aplicación
  And el email tiene formato HTML con el branding de la empresa

Scenario: [Error] Fallo del proveedor de email no bloquea la respuesta HTTP
  Given que AWS SES retorna un error 503 al intentar enviar el email
  When el servicio intenta el envío
  Then el reintento se ejecuta hasta 3 veces con backoff exponencial (1s, 2s, 4s)
  And si los 3 intentos fallan, el error se registra en los logs del sistema
  And la respuesta HTTP 201 ya fue enviada al candidato antes de que ocurriera el fallo
  And no se pierde la Application creada en base de datos

Scenario: [Edge Case] Email a dirección válida pero con dominio inexistente
  Given que el candidato aplica con email "ana@dominio-que-no-existe-xyzabc.com"
  When el proveedor de email retorna un bounce "Invalid domain"
  Then el bounce se registra en los logs con el applicationId y el tipo de error
  And la Application sigue existiendo en base de datos con status "received"
  And el recruiter puede ver en el perfil del candidato el badge "Email no entregado"
```

#### Notas técnicas
- Usar `nodemailer` con SES transport en producción; `nodemailer-mock` en tests
- El envío de email debe dispararse mediante un evento interno (EventEmitter o cola) después de que la transacción de base de datos haya hecho commit
- Almacenar el estado del email en un campo `emailStatus: "pending" | "sent" | "bounced"` en la tabla Application para trazabilidad
- El template HTML debe estar en un archivo `.hbs` o `.mjml` separado del código de lógica

---

### TK-005

**Tipo:** Feature — Frontend  
**Título:** Frontend: componente del formulario de aplicación (UI/UX)  
**Prioridad:** 🔴 Critical  
**Story Points:** 5  
**Depende de:** TK-001 (schema conocido), TK-017-career-page (contexto de ruta)  
**Bloquea:** TK-006, TK-007  
**Rol sugerido:** Frontend Engineer

#### Descripción

Crear el componente React `ApplicationForm` que renderiza el formulario de aplicación a una oferta. El componente debe ser accesible, mobile-first y no requerir autenticación.

**Campos del formulario:**

| Campo | Tipo | Obligatorio | Notas |
|-------|------|-------------|-------|
| Nombre | text | ✅ | Placeholder: "Tu nombre" |
| Apellidos | text | ✅ | |
| Email | email | ✅ | |
| Teléfono | tel | ❌ | Formato sugerido: +34 XXX XXX XXX |
| CV | file | ✅ | Acepta PDF y DOCX, máx. 10MB. Ver TK de upload |
| Checkbox GDPR | checkbox | ✅ | "Acepto la política de privacidad" con enlace |

**Estados del componente:**
- `idle` — formulario en blanco listo para completar
- `validating` — validación client-side activa tras primer intento de envío
- `loading` — llamada a la API en curso (botón deshabilitado con spinner)
- `success` — aplicación enviada (pantalla de confirmación en su lugar)
- `error` — error de la API (mensaje visible, formulario editable)
- `duplicate` — email ya aplicó a esta posición (mensaje + enlace actualizar CV)

#### Criterios de aceptación

```gherkin
Scenario: [Happy Path] Formulario renderizado con todos los campos y accesible
  Given que el candidato accede a la ruta /positions/pos-001/apply
  When la página carga completamente
  Then ve 6 campos: Nombre, Apellidos, Email, Teléfono, CV y checkbox GDPR
  And el botón "Enviar aplicación" está visible y habilitado
  And todos los campos tienen atributo "aria-label" o "label" asociado (accesibilidad WCAG 2.1 AA)
  And el formulario es navegable completamente con el teclado (Tab + Enter)

Scenario: [Happy Path] Estado de éxito reemplaza el formulario tras envío
  Given que el candidato ha completado todos los campos válidos
  When el envío es exitoso (API retorna 201)
  Then el formulario es reemplazado por una pantalla de confirmación
  And la pantalla muestra "Tu aplicación ha sido enviada. Revisa tu email."
  And hay un enlace "Ver otras posiciones" que lleva al listado de la career page

Scenario: [Error] Botón deshabilitado y campos conservados tras error de API
  Given que el candidato completa el formulario y lo envía
  When la API retorna un error HTTP 500
  Then aparece un mensaje de error en la parte superior del formulario: "Algo salió mal. Inténtalo de nuevo."
  And todos los campos conservan los valores introducidos por el candidato
  And el botón "Enviar aplicación" vuelve a estar habilitado

Scenario: [Edge Case] Formulario en viewport móvil (375px de ancho)
  Given que el candidato accede desde un móvil con viewport de 375px
  When renderiza el formulario
  Then todos los campos son visibles sin scroll horizontal
  And el botón "Enviar aplicación" tiene altura mínima de 44px (touch target)
  And el campo de upload de archivo es funcional desde el explorador de archivos del móvil
```

#### Notas técnicas
- Usar `react-hook-form` para la gestión del estado del formulario (evitar re-renders innecesarios)
- El componente no gestiona el upload del CV directamente; recibe el `fileUrl` desde el componente `FileUploader` (TK-002 del epic de upload)
- El checkbox de GDPR debe ser un campo controlado; su no-marcado bloquea el envío
- Añadir `loading` skeleton para el título y descripción de la posición (que se cargan de la API)

---

### TK-006

**Tipo:** Feature — Frontend  
**Título:** Frontend: validaciones client-side del formulario de aplicación  
**Prioridad:** 🟠 High  
**Story Points:** 2  
**Depende de:** TK-005  
**Bloquea:** TK-007  
**Rol sugerido:** Frontend Engineer

#### Descripción

Implementar las reglas de validación client-side en el componente `ApplicationForm` usando `react-hook-form` con validadores síncronos. El objetivo es dar feedback inmediato al candidato sin esperar respuestas de la API.

**Reglas de validación por campo:**

| Campo | Regla | Mensaje de error |
|-------|-------|-----------------|
| Nombre | Obligatorio, solo letras/espacios/acentos, máx. 100 chars | "El nombre es obligatorio" / "Solo se permiten letras y espacios" |
| Apellidos | Igual que Nombre | Igual |
| Email | Obligatorio, formato RFC 5322 | "El email es obligatorio" / "Introduce un email válido" |
| Teléfono | Opcional, si relleno: formato E.164 | "Formato de teléfono inválido. Ejemplo: +34612345678" |
| CV | Obligatorio, PDF o DOCX, máx. 10MB | "El CV es obligatorio" / "Solo PDF y DOCX (máx. 10MB)" |
| GDPR | Debe estar marcado | "Debes aceptar la política de privacidad para continuar" |

**Comportamiento de validación:**
- Los errores se muestran solo **después del primer intento de envío** (modo `onSubmit`), luego pasan a modo `onChange` para los campos con error

#### Criterios de aceptación

```gherkin
Scenario: [Happy Path] Errores inline mostrados tras intento de envío con campos vacíos
  Given que el candidato hace clic en "Enviar aplicación" sin rellenar ningún campo
  When se activa la validación client-side
  Then aparece un error inline debajo de cada campo obligatorio vacío
  And el foco se mueve automáticamente al primer campo con error
  And no se realiza ninguna llamada HTTP a la API

Scenario: [Error] Campo email con formato inválido muestra error en tiempo real
  Given que el candidato ha intentado enviar el formulario una vez (errores activos)
  When escribe "ana@" en el campo email
  Then el error "Introduce un email válido" aparece en tiempo real sin necesidad de re-enviar
  And cuando completa "ana@email.com" el error desaparece inmediatamente

Scenario: [Edge Case] Teléfono con espacios es validado correctamente
  Given que el candidato introduce "+34 612 345 678" (con espacios) en el campo teléfono
  When el campo pierde el foco
  Then el valor se normaliza a "+34612345678" (espacios eliminados) antes de la validación
  And si el formato normalizado es válido, no se muestra error
```

#### Notas técnicas
- La normalización del teléfono (quitar espacios, guiones) debe ejecutarse en el evento `onBlur` del campo, no en el `onChange`
- Los mensajes de error deben ser anunciados por lectores de pantalla (`aria-live="polite"` en el contenedor de errores)
- Las validaciones client-side NO reemplazan a las server-side (TK-002); son una capa adicional de UX

---

### TK-007

**Tipo:** Feature — Frontend + Integración  
**Título:** Frontend: integración del formulario con la API de candidatos  
**Prioridad:** 🟠 High  
**Story Points:** 3  
**Depende de:** TK-002, TK-005, TK-006  
**Bloquea:** TK-010  
**Rol sugerido:** Frontend Engineer

#### Descripción

Conectar el componente `ApplicationForm` con el endpoint `POST /candidates` del backend. Gestionar todos los estados de respuesta de la API y traducirlos a experiencias de usuario apropiadas. Incluye la gestión del estado de duplicado (HTTP 409) con el flujo de "Actualizar CV".

**Flujo de integración:**
1. `onSubmit` del formulario → validaciones client-side (TK-006)
2. Si válido → llamar a `POST /candidates` con los datos del formulario
3. Según la respuesta:
   - **201** → mostrar pantalla de éxito
   - **409** → mostrar mensaje de duplicado + enlace "Actualizar CV"
   - **422** → mostrar "La posición ya no está disponible"
   - **4xx otro** → mostrar los errores de campo del body de la API
   - **5xx** → mostrar mensaje genérico de error + opción de reintentar

#### Criterios de aceptación

```gherkin
Scenario: [Happy Path] Envío exitoso — transición a pantalla de confirmación
  Given que el formulario tiene datos válidos y el CV ha sido subido
  When el candidato hace clic en "Enviar aplicación"
  Then el botón muestra un spinner y el texto "Enviando..." durante la llamada
  And al recibir HTTP 201, el formulario se sustituye por la pantalla de confirmación
  And la pantalla muestra el email del candidato ("Hemos enviado confirmación a ana@email.com")

Scenario: [Error] Respuesta 409 — aplicación duplicada con enlace de actualización
  Given que el candidato ya aplicó a esta posición anteriormente
  When el formulario es enviado y la API retorna HTTP 409
  Then el botón vuelve a su estado normal
  And aparece el mensaje de alerta: "Ya tienes una aplicación activa para esta posición"
  And hay un enlace "Actualizar mi CV" que navega al flujo de reemplazo del CV

Scenario: [Edge Case] Timeout de la API tras 15 segundos de espera
  Given que el candidato ha enviado el formulario
  When la API no responde en 15 segundos (timeout del cliente)
  Then el botón vuelve a su estado normal
  And aparece el mensaje: "La conexión tardó demasiado. Verifica tu conexión e inténtalo de nuevo."
  And todos los datos del formulario se conservan
  And la petición abortada no deja ningún registro parcial en base de datos (verificado por el backend)
```

#### Notas técnicas
- Usar `axios` con un interceptor de timeout configurado a 15 segundos para este endpoint
- No reutilizar el mismo `axios` instance configurado para endpoints autenticados (este endpoint es público)
- El estado `loading` debe bloquear el botón de envío para prevenir dobles submissions
- El `applicationId` de la respuesta 201 debe almacenarse en el estado del componente para el enlace de "Actualizar CV"

---

### TK-008

**Tipo:** Test — Unitario  
**Título:** Tests unitarios: candidateService y lógica de deduplicación  
**Prioridad:** 🟠 High  
**Story Points:** 2  
**Depende de:** TK-003  
**Bloquea:** —  
**Rol sugerido:** Backend Engineer / QA Engineer

#### Descripción

Escribir tests unitarios para las funciones del `candidateService` cubriendo la lógica de negocio de creación de candidatos y deduplicación. Los tests deben ser aislados (sin base de datos real) usando mocks de Prisma Client.

**Funciones a testear:**
- `createCandidate(data)` — creación con candidato nuevo
- `findOrCreateCandidate(email, data)` — lógica de deduplicación
- `createApplication(candidateId, jobPostingId)` — creación de Application
- `normalizeEmail(email)` — normalización a lowercase

#### Criterios de aceptación

```gherkin
Scenario: [Happy Path] createCandidate retorna el candidato creado
  Given que el mock de Prisma retorna el candidato creado con UUID
  When se llama a candidateService.createCandidate con datos válidos
  Then el resultado contiene "id", "email" y "createdAt"
  And prisma.candidate.create fue llamado exactamente una vez con los datos normalizados

Scenario: [Error] findOrCreateCandidate detecta duplicado y retorna candidato existente
  Given que el mock de Prisma retorna un Candidate existente para el email
  When se llama a findOrCreateCandidate con ese email
  Then se retorna el Candidate existente sin llamar a prisma.candidate.create
  And prisma.candidate.findUnique fue llamado con email en minúsculas

Scenario: [Edge Case] normalizeEmail convierte a minúsculas y elimina espacios
  Given los inputs: "  ANA@Email.COM  ", "RECRUITER@EMPRESA.COM", "test@test.com"
  When se llama a normalizeEmail para cada uno
  Then los resultados son respectivamente: "ana@email.com", "recruiter@empresa.com", "test@test.com"
  And ningún resultado contiene caracteres en mayúsculas ni espacios
```

#### Notas técnicas
- Usar `jest` con `jest-mock-extended` para mockear el Prisma Client
- Cobertura mínima objetivo: 90% de líneas en `candidateService.ts`
- Los tests deben ejecutarse sin conexión a base de datos ni a servicios externos
- Añadir tests para los casos límite de `firstName`/`lastName` con caracteres Unicode

---

### TK-009

**Tipo:** Test — Integración  
**Título:** Tests de integración: endpoint POST /candidates con base de datos real  
**Prioridad:** 🟠 High  
**Story Points:** 3  
**Depende de:** TK-004  
**Bloquea:** TK-010  
**Rol sugerido:** Backend Engineer / QA Engineer

#### Descripción

Escribir tests de integración que prueben el endpoint `POST /candidates` contra una base de datos PostgreSQL real (en contenedor Docker). Los tests verifican el comportamiento completo de la capa de persistencia, validaciones y respuestas HTTP.

El email de confirmación debe estar mockeado (no enviar emails reales en CI).

**Suite de tests a cubrir:**

| # | Caso | HTTP esperado |
|---|------|---------------|
| 1 | Candidato nuevo, posición abierta, todos los campos | 201 |
| 2 | Candidato existente, nueva posición | 201 (reutiliza Candidate) |
| 3 | Email duplicado en misma posición | 409 |
| 4 | Email con formato inválido | 400 |
| 5 | jobPostingId de posición cerrada | 422 |
| 6 | jobPostingId inexistente | 404 |
| 7 | Payload vacío | 400 |
| 8 | Nombre con caracteres Unicode válidos (ñ, acentos) | 201 |
| 9 | Teléfono con formato inválido | 400 |
| 10 | Rate limiting: 6ª petición desde misma IP en 1 min | 429 |

#### Criterios de aceptación

```gherkin
Scenario: [Happy Path] Test de integración crea Candidate y Application en la DB
  Given que la base de datos de test está limpia y "pos-001" existe con status "open"
  When se llama a POST /candidates con payload válido via supertest
  Then la respuesta es HTTP 201 con applicationId y candidateId válidos
  And en la base de datos existe exactamente 1 Candidate con el email enviado
  And existe exactamente 1 Application con status "received" para ese Candidate y posición

Scenario: [Error] Test de integración verifica que no quedan registros parciales en error
  Given que la base de datos de test está limpia
  When se llama a POST /candidates con email inválido
  Then la respuesta es HTTP 400
  And la tabla Candidate sigue vacía (0 registros creados)
  And la tabla Application sigue vacía (0 registros creados)

Scenario: [Edge Case] Test de rate limiting bloquea la 6ª petición
  Given que se han enviado 5 peticiones válidas desde la IP "127.0.0.1" en menos de 60 segundos
  When se envía una 6ª petición desde la misma IP
  Then la respuesta es HTTP 429
  And el header "Retry-After" indica el tiempo de espera en segundos
```

#### Notas técnicas
- Usar `supertest` para las peticiones HTTP sobre la app Express
- Configurar una base de datos PostgreSQL de test aislada via `docker-compose.test.yml`
- Limpiar las tablas relevantes en `beforeEach` para garantizar aislamiento entre tests
- El servicio de email debe mockearse con `jest.mock('./emailService')` para evitar envíos reales
- Los tests deben poder ejecutarse con `npm run test:integration` sin configuración adicional

---

### TK-010

**Tipo:** Test — E2E  
**Título:** Tests E2E: flujo completo de aplicación a oferta desde la career page  
**Prioridad:** 🟡 Medium  
**Story Points:** 5  
**Depende de:** TK-007  
**Bloquea:** —  
**Rol sugerido:** QA Engineer / Frontend Engineer

#### Descripción

Implementar tests End-to-End con Playwright que simulen el comportamiento real de un candidato aplicando a una oferta desde la career page, incluyendo los flujos feliz, de error y el caso límite de duplicado.

Los tests E2E se ejecutan contra el entorno de staging (o un entorno de test levantado con `docker-compose`) con los servicios reales de backend y base de datos, pero con el proveedor de email mockeado.

**Flujos a cubrir con Playwright:**

#### Criterios de aceptación

```gherkin
Scenario: [Happy Path] Candidato completa el flujo de aplicación de extremo a extremo
  Given que Playwright navega a "/career-page/lti-corp"
  And hace clic en la posición "Senior Backend Engineer"
  When rellena todos los campos del formulario: nombre, apellidos, email, teléfono y CV (archivo PDF de test)
  And marca el checkbox de GDPR
  And hace clic en "Enviar aplicación"
  Then la pantalla de confirmación es visible con el texto "Tu aplicación ha sido enviada"
  And en la base de datos existe el Candidate y la Application correspondientes
  And el tiempo total desde cargar el formulario hasta ver la confirmación es inferior a 30 segundos

Scenario: [Error] Playwright verifica los mensajes de error en el formulario
  Given que Playwright navega al formulario de aplicación
  When hace clic en "Enviar aplicación" sin rellenar ningún campo
  Then son visibles al menos 3 mensajes de error inline (nombre, email, CV)
  And la URL no cambia (el formulario no navega)
  And el foco del teclado está en el primer campo con error

Scenario: [Edge Case] Playwright verifica el flujo de candidato duplicado
  Given que existe una Application previa para el email "duplicado@email.com" en "pos-001"
  When Playwright completa el formulario con ese email y hace clic en enviar
  Then aparece el mensaje "Ya tienes una aplicación activa para esta posición"
  And el enlace "Actualizar mi CV" es visible y clicable
  And no se crea ningún registro nuevo en base de datos (verificado por API interna de test)
```

#### Notas técnicas
- Usar **Playwright** (no Cypress) por su soporte nativo multi-browser y mejor manejo de timeouts de red
- Los archivos de CV para los tests deben estar en `/tests/fixtures/` como PDFs de contenido mínimo (<100KB)
- Configurar `page.route()` de Playwright para interceptar las peticiones de email y evitar envíos reales
- Los tests E2E deben ser independientes del orden de ejecución (no depender del estado dejado por otros tests)
- Ejecutar en los 3 motores de Playwright: Chromium, Firefox, WebKit
- Añadir screenshots automáticos en caso de fallo (`screenshot: 'only-on-failure'`)

---

## Orden de implementación recomendado

```
Sprint 1 — Semana 1 (primera mitad):
  TK-001 (Migración DB)        → 3 SP  — día 1-2
  TK-005 (Formulario UI)       → 5 SP  — día 1-3 (en paralelo con TK-001)
  TK-006 (Validaciones)        → 2 SP  — día 3 (tras TK-005)

Sprint 1 — Semana 1 (segunda mitad):
  TK-002 (POST /candidates)    → 5 SP  — día 4-5
  TK-003 (Deduplicación)       → 3 SP  — día 5

Sprint 1 — Semana 2 (primera mitad):
  TK-004 (Email confirmación)  → 3 SP  — día 6
  TK-007 (Integración UI-API)  → 3 SP  — día 6-7

Sprint 1 — Semana 2 (segunda mitad):
  TK-008 (Tests unitarios)     → 2 SP  — día 8
  TK-009 (Tests integración)   → 3 SP  — día 8-9
  TK-010 (Tests E2E)           → 5 SP  — día 9-10

Total: 34 SP en 2 semanas (1 sprint)
```

```
Dependencias (DAG de tickets):

TK-001 ──► TK-002 ──► TK-003 ──► TK-008
                  │
                  └──► TK-004 ──► TK-009 ──► TK-010
                                                 ▲
TK-001 ──► TK-005 ──► TK-006 ──► TK-007 ────────┘
```
