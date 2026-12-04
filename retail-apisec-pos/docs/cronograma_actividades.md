# Cronograma de Actividades y Avance del Proyecto

* **Materia:** TC5029 - Proyecto de ciberseguridad empresarial
* **Proyecto Final:** Marco de Seguridad para protección de Integraciones API REST en Cadenas de Tiendas de Conveniencia (`retail-apisec-pos`)
* **Alumno:** Luis Manuel Mendoza Cruz (`A01797418@tec.mx`)
* **Fecha de Cierre:** 04 de diciembre de 2026
* **Avance Global Acumulado:** **100%** (13/13 semanas completadas y validadas)

---

## 1. Desglose Semanal de Fases y Actividades

| Semana | Fecha Inicio | Fecha Fin | Fase del Proyecto | Actividad Principal y Entregable | Avance Planeado | Avance Real | Estatus (Semáforo) |
| :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: |
| **S01** | 07-Sep-2026 | 11-Sep-2026 | **Fase 1: Elicitación y Alcance** | Definición del problema, alcance Zero Trust e identificación de actores y activos críticos en tiendas de conveniencia. | 100% | 100% | 🟢 Completado |
| **S02** | 14-Sep-2026 | 18-Sep-2026 | **Fase 1: Requerimientos IEEE 830** | Especificación formal SRS (`SRS_final.md`), casos de uso PlantUML (`use_cases.puml`) y bitácora técnica de validación (`revision_SRS.md`). | 100% | 100% | 🟢 Completado |
| **S03** | 21-Sep-2026 | 25-Sep-2026 | **Fase 1: Threat Modeling & Baseline** | Mapeo de vectores MITRE ATT&CK (`matriz_mitre.md`, `mitre_layer.json`), arquitectura base Flask As-Is y entrega inicial en GitHub. *(Corte de evaluación)* | 100% | 100% | 🟢 Completado |
| **S04** | 28-Sep-2026 | 02-Oct-2026 | **Fase 2: Arquitectura Base As-Is** | Despliegue de endpoints de caja vulnerables en puerto `5000` (SQLite no parametrizado, sin tipado de datos ni rate limiting). | 100% | 100% | 🟢 Completado |
| **S05** | 05-Oct-2026 | 09-Oct-2026 | **Fase 2: Arquitectura Protegida To-Be** | Inicialización del entorno FastAPI en puerto `8000`, definición de contratos OpenAPI y pipeline criptográfico JWT HS256. | 100% | 100% | 🟢 Completado |
| **S06** | 12-Oct-2026 | 16-Oct-2026 | **Fase 3: Controles Antifraude** | Implementación de esquemas DTO estrictos en Pydantic (`extra="forbid"`) para mitigación de Mass Assignment y parámetros de descuento. | 100% | 100% | 🟢 Completado |
| **S07** | 19-Oct-2026 | 23-Oct-2026 | **Fase 3: Aislamiento Multi-Tenant & SQLi** | Controles RBAC basados en scopes JWT, validación estricta de `store_id` (anti-BOLA) y consultas parametrizadas. | 100% | 100% | 🟢 Completado |
| **S08** | 26-Oct-2026 | 30-Oct-2026 | **Fase 4: Módulo PCI-DSS y Pagos** | Tokenización de transacciones con tarjeta bancaria (`tok_live_...`), aislamiento de PAN (`4152-XXXX-XXXX-5678`) y eliminación de persistencia de CVV. | 100% | 100% | 🟢 Completado |
| **S09** | 02-Nov-2026 | 06-Nov-2026 | **Fase 4: Protección PII y Antidopaje DoS** | Enmascaramiento irreversible de números telefónicos en recargas (`55-****-5678`) y middleware de limitación de tasa (10 req/s con `HTTP 429`). | 100% | 100% | 🟢 Completado |
| **S10** | 09-Nov-2026 | 13-Nov-2026 | **Fase 4: Autorización Funcional BFLA & MFA** | Módulo de reembolsos y arqueo restringido al rol Supervisor (`sales:supervisor_override`), políticas NIST SP 800-63B y segundo factor TOTP Google Authenticator (RFC 6238) con QR dinámico. | 100% | 100% | 🟢 Completado |
| **S11** | 16-Nov-2026 | 20-Nov-2026 | **Fase 5: Observabilidad y Telemetría** | Middleware de inyección de `X-Correlation-ID` (UUIDv4) y construcción del Dashboard forense `API Sec Inspector` con métricas de latencia P95 y eventos bloqueados. | 100% | 100% | 🟢 Completado |
| **S12** | 23-Nov-2026 | 27-Nov-2026 | **Fase 5: Automatización de Pruebas** | Suite integral en `pytest` (`test_api_security.py`) con **15/15 pruebas aprobadas** validando cada criterio Given-When-Then, claims `"amr": ["pwd", "otp"]` y vectores MITRE. | 100% | 100% | 🟢 Completado |
| **S13** | 30-Nov-2026 | 04-Dic-2026 | **Fase 6: Memoria Técnica y Defensa** | Consolidación de documentación final, cierre de repositorio al 100%, presentación ejecutiva de defensa y demostración técnica ante el jurado evaluador. | 100% | 100% | 🟢 Completado |

---

## 2. Diagrama de Gantt de Ejecución Final

```mermaid
gantt
    title Cronograma de Ejecución Final - APISec Retail (TC5029)
    dateFormat  YYYY-MM-DD
    section Fase 1: Diseño y Threat Modeling
    S01 Elicitación y Alcance Zero Trust       :done, s01, 2026-09-07, 5d
    S02 Requerimientos IEEE 830 y UML          :done, s02, 2026-09-14, 5d
    S03 Matriz MITRE ATT&CK y Baseline         :done, s03, 2026-09-21, 5d
    section Fase 2: Arquitectura Dual
    S04 Escenario Vulnerable As-Is (Flask)     :done, s04, 2026-09-28, 5d
    S05 Escenario Seguro To-Be (FastAPI)       :done, s05, 2026-10-05, 5d
    section Fase 3: Controles Core OWASP API
    S06 DTOs Pydantic y Anti-Mass Assignment   :done, s06, 2026-10-12, 5d
    S07 Aislamiento Multi-Tenant BOLA y SQLi   :done, s07, 2026-10-19, 5d
    section Fase 4: Cumplimiento IAM y PCI
    S08 Tokenización PCI-DSS sin CVV           :done, s08, 2026-10-26, 5d
    S09 Ofuscación PII y Rate Limiting 429     :done, s09, 2026-11-02, 5d
    S10 Control BFLA, NIST IAM y MFA TOTP QR   :done, s10, 2026-11-09, 5d
    section Fase 5: Observabilidad y QA
    S11 X-Correlation-ID y API Sec Inspector   :done, s11, 2026-11-16, 5d
    S12 Suite Automatizada Pytest (15/15)      :done, s12, 2026-11-23, 5d
    section Fase 6: Cierre y Defensa
    S13 Memoria Técnica y Defensa Jurado       :done, s13, 2026-11-30, 5d
