# Registro de incidencias — Sysadmin

| ID | Síntoma | Diagnóstico / acción | Estado |
| --- | --- | --- | --- |
| INC-001 | qemu-kvm sin candidato de instalación | Paquete virtual en uno de los hosts; selección de paquete proveedor QEMU x86 | Resuelta operacionalmente |
| INC-002 | libvirtd no inicializaba QEMU | Los logs mostraron una cuenta de servicio no encontrada. La cuenta estaba disponible al verificarla; el daemon arrancó posteriormente | Resuelta operacionalmente; causa exacta no confirmada |
| INC-003 | virsh sin sudo: Permission denied | El grupo libvirt figuraba en la base de grupos pero no en la sesión; newgrp permitió el acceso | Resuelta |
| INC-004 | Error de validación de fstab | Literal UID en lugar de UUID; montaje comprobado después de corregirlo | Resuelta |
| INC-005 | Pool activo pero SSD no montado | findmnt y journal confirmaron ausencia de montaje; hubo desconexiones USB y errores de E/S. Tras intervención y cambio de cable, contenido visible y montaje operativo | Cerrada operacionalmente a petición del usuario; respaldo y estabilidad a largo plazo sin confirmar |
| INC-006 | Instalación de Debian con entorno gráfico no deseado | Se detectaron paquetes KDE/SDDM/X.Org; se simuló su retirada y el usuario confirmó entorno sin escritorio y acceso SSH operativo | Resuelta operacionalmente; comprobación tras reinicio pendiente |

Las incidencias INC-001 a INC-005 forman parte de [Fase 00](../docs/00-infraestructura.md) e INC-006 de [Fase 01](../docs/01-instalacion-debian.md).

## Plantilla

- ID, fecha, entorno y síntoma.
- Expectativa frente a comportamiento observado.
- Evidencias sanitizadas y comandos de diagnóstico.
- Hipótesis, pruebas y causa (confirmada o no).
- Solución, comprobación, prevención y tarea pendiente.

No sustituir evidencia por suposiciones ni publicar logs completos con datos personales o credenciales.
