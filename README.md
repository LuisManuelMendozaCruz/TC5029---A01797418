---

### 2. Actualizar `README.md` de la raíz con el estatus de cierre al 100%

Abre `C:\Users\elmej\TC5029---A01797418\README.md` y agrega/actualiza la sección de **Estado Final de Implementación y Validación** (conservando tu tabla de Matriz MITRE ATT&CK que ya aparece en tu captura)[cite: 14, 15]:

```markdown
# TC5029 - Proyecto de ciberseguridad empresarial

* **Alumno:** Luis Manuel Mendoza Cruz
* **Matrícula:** A01797418
* **Proyecto Final:** Marco de Seguridad para protección de Integraciones API REST en Cadenas de Tiendas de Conveniencia
* **Estado de Entrega (04-Dic-2026):** 🟢 **100% Completado y Validado (`15/15` pruebas automatizadas aprobadas)**

---

## Estructura del Repositorio y Entregables

* `retail-apisec-pos/`: Implementación del caso de estudio de Punto de Venta (POS) para tienda de conveniencia con evaluación de vulnerabilidades OWASP API Security Top 10 y arquitectura de mitigación Zero Trust (Dual As-Is vs To-Be).
  * `/as-is`: Microservicio legado vulnerable (Flask / SQLite — Puerto `5000`).
  * `/to-be`: API protegida Zero Trust (FastAPI / Pydantic / JWT + MFA TOTP Google Authenticator — Puerto `8000`) y suite de pruebas automatizadas (`/tests/test_api_security.py`).
  * `/docs`:
    * `SRS_final.md`: Especificación de Requerimientos de Software bajo la norma IEEE 830 (`RF-01` a `RF-08`, `RNF-01` a `RNF-04`).
    * `matriz_mitre.md`: Matriz visual representativa de amenazas MITRE ATT&CK (Enterprise Matrix).
    * `mitre_layer.json`: Capa importable en MITRE ATT&CK Navigator.
    * `cronograma_actividades.md`: Plan de trabajo de 13 semanas concluido al **100%** con semáforos en verde y gráfica de Gantt.
    * `use_cases.puml`: Diagrama de casos de uso en PlantUML (`Cajero`, `Supervisor` y `Administrador`).
    * `revision_SRS.md`: Bitácora técnica de validación y trazabilidad de pruebas.
* `deploy_tc5029.ps1.md`: Guía de despliegue, configuración MFA TOTP y ejecución de pruebas automatizadas.
* `diagrama_uml.png`: Diagrama renderizado de casos de uso y controles de seguridad.

---

## Matriz Representativa MITRE ATT&CK (Resumen de TTPs Evaluados)

| Táctica MITRE | ID Técnico | Nombre Técnico | Score | Amenaza en Retail POS (As-Is) | Mitigación Zero Trust (To-Be) | Estado |
| :--- | :---: | :--- | :---: | :--- | :--- | :---: |
| **Reconnaissance** | `T1592` | Gather Victim Host Info | 🟡 7 | Recolección de números telefónicos en recargas (*PII Harvesting*) | Enmascaramiento irreversible (`55-****-1234`) | 🟢 Mitigado |
| **Initial Access** | `T1190` | Exploit Public-Facing App | 🔴 9 | Inyección SQL (SQLi) en catálogo para robar credenciales | Sentencias preparadas y validación estricta DTO | 🟢 Mitigado |
| **Credential Access** | `T1110.001` | Brute Force: Password Guessing | 🟠 8 | Ataque de diccionario contra `/api/v1/auth/login` | Rate Limiting (5 intentos / 30s), bloqueo temporal y MFA TOTP RFC 6238 | 🟢 Mitigado |
| **Privilege Escalation** | `T1078.004` | Valid Accounts (BOLA) | 🔴 9 | Acceso a transacciones y arqueos de otra sucursal (`store_id`) | Autorización a nivel de objeto cruzando JWT vs URL | 🟢 Mitigado |
| **Privilege Escalation** | `T1068` | Exploitation for Privilege (BFLA) | 🟠 8 | Cajero ejecuta cancelaciones y reembolsos no autorizados | Restricción estricta al scope `sales:supervisor_override` | 🟢 Mitigado |
| **Defense Evasion** | `T1565.001` | Data Manipulation (Mass Assignment) | 🔴 9 | Inyección de descuento no autorizado (`"discount_pct": 100`) | Esquemas Pydantic estrictos con `extra="forbid"` | 🟢 Mitigado |
| **Collection** | `T1005` | Data from Local System (PCI) | 🔴 9 | Almacenamiento en claro de tarjetas bancarias y CVV | Tokenización (`tok_live_...`), máscara PAN y prohibición de CVV | 🟢 Mitigado |
| **Impact** | `T1499.002` | Endpoint Denial of Service (DoS) | 🟠 8 | Ráfagas de peticiones que congelan la terminal de cobro | Algoritmo Token Bucket a 10 req/s con `HTTP 429` | 🟢 Mitigado |

---

## Evidencia de Verificación Final

* **Pruebas Automatizadas (`pytest -v`):** `15 passed` (`RF-01-AC-1` a `RNF-04-AC-1`), incluyendo validación criptográfica de segundo factor TOTP (`pyotp`), generación dinámica de códigos QR para enrolamiento MFA y verificación de esquema PCI-DSS sin columna `cvv`.
* **Observabilidad Forense:** Trazabilidad distribuida mediante cabecera `X-Correlation-ID` (UUIDv4) y métricas en tiempo real en el panel `API Sec Inspector`.
