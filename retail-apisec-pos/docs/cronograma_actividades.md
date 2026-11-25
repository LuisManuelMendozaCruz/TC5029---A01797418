# Cronograma de Actividades y Avance del Proyecto

* **Materia:** TC5029 - Proyecto de ciberseguridad empresarial
* **Proyecto Final:** Marco de Seguridad para protección de Integraciones API REST en Cadenas de Tiendas de Conveniencia (`retail-apisec-pos`)
* **Alumno:** Luis Manuel Mendoza Cruz (`A01797418@tec.mx`)
* **Estado Global del Proyecto:** 100% Completado y Validado

---

## 1. Matriz de Seguimiento por Fase

| Fase / Entregable | Descripción Técnica | Evidencia en Repositorio | Estado | Avance |
| :--- | :--- | :--- | :---: | :---: |
| **Fase 1: Levantamiento y Diseño (SRS)** | Definición de arquitectura dual (`As-Is` vs. `To-Be`), matriz de amenazas OWASP API Top 10, requerimientos funcionales/no funcionales (`RF-01` a `RF-08`, `RNF-01` a `RNF-04`). | `docs/SRS_final.md`<br>`docs/revision_SRS.md` | Completado | **100%** |
| **Fase 2: Entorno Legado (`As-Is`)** | Implementación de terminal POS vulnerable en Flask (puerto `5000`) con exposición deliberada a SQLi, BOLA, Mass Assignment, BFLA y datos sin ofuscar. | `as-is/app.py` | Completado | **100%** |
| **Fase 3: Arquitectura Zero Trust (`To-Be`)** | Desarrollo de API blindada en FastAPI (puerto `8000`) con JWT + Scopes RBAC, aislamiento multi-tenant, DTOs estrictos (`extra="forbid"`), tokenización PCI-DSS y ofuscación PII. | `to-be/app.py`<br>`to-be/schemas/transaction_dto.py`<br>`to-be/middleware/*` | Completado | **100%** |
| **Fase 4: Autenticación Multifactor (MFA TOTP)** | Integración de segundo factor RFC 6238 (Google Authenticator) con semillas Base32 de 32 caracteres, claim `"amr": ["pwd", "otp"]`, enrolamiento QR y alta dinámica NIST. | `to-be/app.py` (`/api/v1/auth/login`, `/api/v1/auth/mfa/qr`, `/api/v1/users`) | Completado | **100%** |
| **Fase 5: Observabilidad y Telemetría Forense** | Trazabilidad distribuida mediante `X-Correlation-ID` (UUIDv4), limitación de tasa Anti-DoS (`HTTP 429`) y consola en vivo *API Sec Inspector*. | `to-be/middleware/correlation_middleware.py`<br>`to-be/middleware/rate_limit_middleware.py` | Completado | **100%** |
| **Fase 6: Validación Automatizada y Comparativa** | Ejecución exitosa de la suite de 15 pruebas automatizadas en `pytest` cubriendo cada criterio de aceptación (`RF` y `RNF`), más validación cruzada en vivo (`5000` vs `8000`). | `to-be/tests/test_api_security.py` (`15 passed`) | Completado | **100%** |

---

## 2. Resumen de Verificación Final

* **Suite Automatizada (`pytest -v`):** 15/15 casos de prueba aprobados (`RF-01-AC-1` a `RNF-04-AC-1`).
* **Identidad y Control de Acceso:** Políticas NIST SP 800-63B (vigencia 90 días, complejidad de contraseña) y MFA TOTP operativo para perfiles administrativos y operativos.
* **Cierre Documental:** Repositorio sincronizado con código fuente, pruebas automatizadas, dependencias y memoria técnica actualizada al 24 de noviembre de 2026.