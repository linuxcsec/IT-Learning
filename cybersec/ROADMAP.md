# Roadmap — Cybersecurity

Itinerario paralelo a Sysadmin. Ninguna fase se considera realizada únicamente por tener notas anteriores: se incorporarán evidencias verificadas conforme avance el proyecto.

| Fase | Contenido | Estado |
| --- | --- | --- |
| 00 | [Fundamentos, ética, autorización, límites del laboratorio y protección de datos](docs/00-fundamentos-y-alcance.md) | Preparación |
| 01 | Conceptos de seguridad: confidencialidad, integridad, disponibilidad, amenazas, riesgo y controles | Pendiente |
| 02 | Redes para seguridad: protocolos, segmentación, firewall, DNS, DHCP y observación de tráfico propio | Pendiente |
| 03 | Linux y Windows defensivos: permisos, actualización, servicios necesarios, configuración segura e inventario | Pendiente |
| 04 | Identidad y acceso: autenticación, MFA, mínimo privilegio, separación de roles, auditoría de permisos | Pendiente |
| 05 | Criptografía aplicada: hash, firma, cifrado, TLS, PKI y gestión segura de claves | Pendiente |
| 06 | Seguridad de aplicaciones web: HTTP, sesiones, validación, privacidad, desarrollo seguro y prevención de errores | Pendiente |
| 07 | Gestión de vulnerabilidades: inventario propio, avisos de seguridad, impacto, priorización y remediación | Pendiente |
| 08 | Análisis de registros y tráfico: Wireshark/TShark en capturas autorizadas, eventos del sistema y contexto | Pendiente |
| 09 | Detección y monitorización defensiva: conceptos SIEM/IDS/IPS, alertas, falsas alarmas y correlación | Pendiente |
| 10 | Respuesta a incidentes: identificación, contención, recuperación, comunicación y lecciones aprendidas | Pendiente |
| 11 | Seguridad de infraestructura: copias, resiliencia, configuración de servicios y revisión de arquitectura | Pendiente |
| 12 | Seguridad en entornos corporativos: AD, GPO, roles, seguridad de endpoints y auditoría | Pendiente |
| 13 | Seguridad en contenedores y nube: configuración, identidades, aislamiento, inventario y logs | Pendiente |
| 14 | Proyecto final: diseñar controles para un entorno propio, verificar su funcionamiento y documentar un incidente simulado | Pendiente |

## Dependencias con Sysadmin

- Antes de tráfico/logs: conocer redes, Linux, servicios y tiempo sincronizado.
- Antes de identidad corporativa: estudiar DNS, NTP, usuarios/grupos y AD.
- Antes de detección: comprender el funcionamiento normal del servicio.
- Antes de respuesta: preparar respaldo, evidencias, alcance y procedimiento de recuperación.

## Criterios de cierre

Explicar el concepto, reconocer cuándo es relevante, demostrar un control defensivo con datos seguros, valorar sus limitaciones, registrar el resultado y proponer mejoras. Las fases nuevas se desarrollarán de una en una; los Markdown se crearán cuando se trabajen.
