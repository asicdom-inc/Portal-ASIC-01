# ASIC-01 · Portal de Profesionales y Consultores

Portal institucional de **ASICDOM Connect** para ingenieros, arquitectos, consultores, especialistas, supervisores, inspectores, auditores, evaluadores, docentes y otros profesionales que desean registrarse, acreditar competencias, formarse y conectar con oportunidades de empleo, consultoría, licitaciones y proyectos.

- **Código de portal:** ASIC-01
- **Ecosistema:** ASICDOM Connect (8 portales: ASIC-01 a ASIC-08)
- **URL de acceso (login):** https://asicdom-acceso.vercel.app/
- **URL del portal:** _(definir en despliegue, ej. https://(https://asicdom-acceso.vercel.app/?portal=ASIC-01))_
- **Back Office Central:** https://asicdom-backoffice.vercel.app/
- **Proyecto Supabase:** `qabbnjbdxngepbgtdvor.supabase.co`
- **Cuenta PayPal receptora:** `ejemplo@email.com`
- **Sitio web principal:** asicdom.vercel.app
- **Portal profesionales y consultores:** https://asicdom.vercel.app/?portal=profesionales
- **Portal Instrumental gubernamental:**https://asicdom.vercel.app/?portal=profesionales
- **Portal ONG y Fundaciones:**https://asicdom.vercel.app/?portal=profesionales
- **Portal Empresas:**https://asicdom.vercel.app/?portal=profesionales
- **Portal Asociaciones y colegios:**https://asicdom.vercel.app/?portal=profesionales
- **Portal Organismos internacionales:**https://asicdom.vercel.app/?portal=profesionales
- **Portal Asicdom Institucional:**https://asicdom.vercel.app/?portal=profesionales
- **Portal Comites y Comisiones:**https://asicdom.vercel.app/?portal=profesionales

---

## 1. Propósito

ASIC-01 es el punto de entrada del talento profesional al ecosistema ASICDOM. Permite que un profesional:

1. Se registre y complete su perfil y currículum.
2. Acredite identidad, título, exequátur, colegiatura y buena conducta mediante evidencias documentales.
3. Identifique sus necesidades de formación e inscriba en cursos, diplomados y programas.
4. Se vincule con oportunidades de empleo, consultoría y licitaciones nacionales e internacionales.
5. Participe en equipos multidisciplinarios coordinados por directivas de comités y agencias internacionales.
6. Avance en su **ruta profesional**: Profesional → Consultor → Supervisor → Auditor.
7. Radique solicitudes formales a los comités y órganos de ASICDOM.
8. Acceda a la bolsa de trabajos freelance y remotos.
9. Gestione pagos de PIN de pliegos, tasas de postulación y cursos vía PayPal.

---

## 2. Usuarios objetivo

- Ingenieros, arquitectos, consultores, especialistas, evaluadores y docentes.
- Profesionales nacionales y extranjeros (con homologación MLA cuando aplique).
- Consultores independientes y firmas unipersonales.
- Profesionales que representan una empresa u ONG (coordinación con ASIC-02/03/04).
- Egresados y profesionales junior que inician su ruta hacia Consultor, Supervisor o Auditor.

---

## 3. Módulos del portal

| Módulo | Descripción |
|---|---|
| **Mi Panel** | Dashboard con métricas: matching, postulaciones, solicitudes, nivel y ruta profesional. |
| **Mi Perfil y Currículum** | Datos personales, nacionalidad, cédula/pasaporte, profesión, escalafón, años de experiencia, código de colegio profesional, código DU/Exequátur, especialidades, resumen. |
| **Evidencias y Documentos** | Carga de cédula, pasaporte, comprobante de ciudadanía, título, exequátur, colegiatura, carta de buena conducta y CV. Estado: Verificado / Pendiente / En revisión. |
| **Ruta Profesional** | Progreso hacia Consultor, Supervisor y Auditor con requisitos, barra de avance y pagos asociados. |
| **Licitaciones y Matching** | Oportunidades nacionales e internacionales con % de compatibilidad, filtros por ámbito, tipo, texto y orden. Botones para postular y comprar PIN. |
| **Bolsa Freelance / Remoto** | Proyectos cortos y consultorías remotas con filtros por modalidad y habilidad. |
| **Formación y Certificación** | Catálogo de cursos, diplomados y programas (FIDIC, Plantel Seguro, Hospital Seguro, Empresa Segura, Auditor EDA, Documentos Técnicos). |
| **Directivas y Agencias** | Grupos multidisciplinarios coordinados por directivas de comités (CID, Comité 28, CEMID, EDA) y misiones internacionales (BID, BM, CAF, OMCI). |
| **Solicitudes a Comités** | Formulario dinámico según el comité destino (CID, EDA, CEMID, Comité 28, Protección al Emprendedor, Tratados MLA). |
| **Mis Pagos** | Historial de pagos y pagos pendientes vía PayPal. |
| **Biblioteca Normativa** | Estatutos, directivas, resoluciones y reglamentos descargables. |
| **Asistente virtual** | Chatbot que responde dónde encontrar documentos, licitaciones, pagos, equipos, ruta, comités y salir. |
| **Salir (Logout)** | Cierre de sesión y redirección a `asicdom-acceso.vercel.app`. |

---

## 4. Ruta Profesional

| Nivel | Requisitos | Órgano verificador |
|---|---|---|
| **Profesional** | Registro, título, cédula, colegiatura. | CID |
| **Consultor** | Curso de Licitaciones FIDIC + 2 años de experiencia + licencia vigente. | CID / Comité 28 |
| **Supervisor** | Insignia CEMID + 3 proyectos supervisados + examen técnico. | CEMID |
| **Auditor** | Certificación EDA + 5 auditorías + aprobación Comité 28. | EDA / Comité 28 |

---

## 5. Evidencias documentales del perfil

El profesional debe poder cargar y mantener actualizadas las siguientes evidencias:

| Evidencia | Obligatoria | Órgano que valida |
|---|---|---|
| Cédula de identidad (frente y reverso) | Sí (nacionales) | CID |
| Pasaporte | Sí (extranjeros) | CID / Tratados MLA |
| Comprobante de ciudadanía / residencia | Según caso | CID / Tratados MLA |
| Título universitario | Sí | CID |
| Código DU / Exequátur | Sí | CID |
| Certificado de colegio profesional (CODIA u otro) | Sí | CID |
| Carta de buena conducta | Sí | CID |
| Currículum vitae actualizado | Sí | CID |
| Certificaciones técnicas (FIDIC, EDA, CEMID) | Opcional | Comité 28 / EDA / CEMID |

Estados posibles: `Verificado`, `Pendiente`, `En revisión`, `Rechazado (con observaciones)`.

---

## 6. Licitaciones y Matching

- **Ámbitos:** Nacional e Internacional.
- **Tipos:** Licitación, Concurso, Consultoría, Empleo, Convocatoria.
- **Filtros:** texto libre (título/entidad), ámbito, tipo, orden (mayor match o próximo cierre).
- **Score de compatibilidad:** calculado contra especialidades, años de experiencia, escalafón y ubicación.
- **Acciones por oportunidad:**
  - `Postular` (con pago de tasa si aplica).
  - `Comprar PIN` del pliego (si aplica).
  - `Ver detalles` del pliego y TdR.
- **Expediente público:** cronología, Q&A y adendas visibles para el profesional.

---

## 7. Bolsa Freelance / Remoto

- Proyectos cortos, consultorías remotas y asistencias técnicas.
- Filtros por modalidad (Remoto, Híbrido, Presencial) y habilidad.
- Tarifas por hora, por día o monto fijo.
- Botón `Aplicar` que registra la postulación y notifica al cliente/entidad.

---

## 8. Formación y Certificación

- Catálogo de cursos, diplomados y programas.
- Identificación de necesidades de formación según brecha de habilidades del perfil.
- Inscripción con pago PayPal.
- Certificaciones alineadas a la ruta profesional (FIDIC, Plantel Seguro, Auditor EDA, Documentos Técnicos).
- Integración con plataforma de formación (Lovable / SSO).

---

## 9. Directivas y Agencias (Equipos multidisciplinarios)

Grupos coordinados por directivas de comités y agencias internacionales:

- **Nacionales:** CID, Comité 28, CEMID, EDA.
- **Internacionales:** Misión BID, Misión Banco Mundial, Misión CAF, Oficina Tratados MLA (OMCI).

Cada grupo muestra su mandato, enfoque y un botón `Solicitar unirme` que registra la solicitud y notifica al comité/agencia.

---

## 10. Solicitudes a Comités

Formulario simplificado y dinámico según el comité destino:

| Comité | Servicios que puede solicitar el profesional |
|---|---|
| **CID** | Licencia de ejercicio, ascenso de escalafón, código de firma, verificación de título. |
| **EDA** | Licencia Comercial, certificación de empresa, auditoría de calidad. |
| **CEMID** | Insignia Seguro (Plantel, Hospital, Playa, Empresa), inspección de riesgo. |
| **Comité 28** | Revisión de pliegos, TdR y cláusulas FIDIC. |
| **Protección al Emprendedor** | Denuncia por plagio o mala práctica, objeción ONAPI. |
| **Tratados MLA** | Homologación de título extranjero, reválida, movilidad. |
| **Suprema Corte (OMCI)** | Apelación deontológica, defensa, proceso sancionador. |

Cada solicitud genera un registro en `professional_requests` con `target_organ`, `request_type`, `payload`, `status` y trazabilidad en `audit`.

---

## 11. Integración con el Back Office y Supabase

- **Proyecto Supabase:** `qabbnjbdxngepbgtdvor.supabase.co`
- **Tablas principales:**
  - `professionals` (perfil, escalafón, especialidades, verificación, licencia, firma)
  - `organizations` (si representa empresa/ONG)
  - `opportunities` (licitaciones, concursos, consultorías, empleos)
  - `applications` (postulaciones, puntaje, estado, terna)
  - `dossiers` (pliegos/TdR con PIN)
  - `training` (cursos y programas)
  - `documents` (normativa)
  - `committees` (comités y órganos)
  - `audit` (trazabilidad)
  - `professional_requests` (solicitudes a comités — tabla propuesta)
  - `notifications` (retroalimentación desde ASIC-02 y otros portales)
  - `qna` (preguntas a licitaciones — lectura y envío)
- **Autenticación:** sesión emitida por `asicdom-acceso.vercel.app` con rol `professional`.
- **Realtime (opcional):** suscripción a `notifications` y `applications` para actualización instantánea.

### Flujo de retroalimentación con otros portales
