# Integración de la experiencia anterior: lab1

Se revisaron los siete Markdown originales de lab1 (proyecto y fases 0–5). Aquel laboratorio utilizaba VMware, OPNsense, Ubuntu Server y Windows Server. Los resultados históricos no acreditan que los servicios estén desplegados en SRV01. La versión original permanece en el historial del repositorio; no se conserva una segunda copia del proyecto en el árbol actual.

## Mapa de transferencia

| Documento anterior | Conceptos transferidos | Destino actual |
| --- | --- | --- |
| Resumen del proyecto | Diseño por roles, plan IP, LAN/WAN, dependencias, arquitectura mixta y despliegue integrado | Roadmap 03, 19–22 |
| Fase 0 | NAT/host-only, asociación de interfaces por MAC, gateway, planificación de subredes | 00, 03, 20 |
| Fase 1 | Kea DHCP, opciones de gateway y DNS, Unbound, DNSSEC, comprobación por capas, DHCP competidores | 06, 07 |
| Fase 2 | Direccionamiento estable, reservas, SSH por clave, ssh-agent, activación por socket | 03, 04, 05, 06 |
| Fase 3 | Nginx, virtual host, HTTPS/TLS, HSTS, Chrony/NTP, Samba, permisos de dos capas | 08, 09, 11, 14 |
| Fase 4 | AD DS, OU, grupos, DNS del dominio, reenvío, Kerberos, sincronización, GPO | 08, 07, 19 |
| Fase 5 | Clientes, unión al dominio, unidad de red, verificación GPO, integración Samba/AD y SSO, seguridad perimetral | 11, 19, 20 |

## Lecciones conservadas

- Cuando un cliente tiene una IP pero no salida, comprobar máscara, ruta por defecto y conectividad IP antes de diagnosticar DNS.
- Si una concesión no encaja en el pool esperado, revisar la configuración efectiva y qué servicios gestionan esa red. El caso histórico registró dos servicios DHCP independientes que competían.
- Correlacionar interfaces virtuales por MAC y rol; no confiar solo en el orden de los adaptadores.
- La resolución interna del dominio y la sincronización de tiempo deben funcionar antes de probar Kerberos y GPO.
- En SMB, la autorización del recurso compartido y los permisos del sistema de archivos deben permitir el acceso. Probar con usuarios separados y una matriz de lectura/escritura.
- La unión al dominio no implica que todas las aplicaciones compartan credenciales: la integración Samba/AD quedó como trabajo futuro en lab1.
- Al modificar una configuración, verificar los servicios afectados y conservar una vía de recuperación. No reiniciar servicios indiscriminadamente.

## Puntos a revisar antes de implementar

- El esquema antiguo contiene planes IP distintos y una posible duplicidad en la puerta de enlace; diseñar un direccionamiento consistente antes de desplegar.
- La reserva DHCP y la IP estática son opciones válidas según requisitos, no una regla universal de que DHCP solo sirva a clientes. Evitar solapamientos y comprobar después de reiniciar.
- No asumir que todas las distribuciones activan OpenSSH de la misma manera ni que un socket IPv6 excluye siempre IPv4; consultar configuración efectiva.
- Diseñar un nombre de dominio de laboratorio adecuado, evitando conflictos de resolución con .local.
- Para miembros de AD, planificar resolución DNS mediante servidores capaces de resolver la zona de AD y configurar reenvío para nombres externos; no configurar un resolutor público como sustituto de DNS del dominio.
- Examinar compatibilidad y estado de soporte de las ediciones Windows antes del despliegue.
- Un certificado autofirmado no establece confianza automáticamente; considerar SAN, CA interna, gestión de claves y expiración. Activar HSTS solo después de asegurar HTTPS fiable.
- Revisar propiedad y permisos mínimos del contenido web y de Samba. Evitar permisos recursivos indiscriminados.
- En GPO, probar con una OU de laboratorio; evaluar políticas de autenticación actuales y no publicar secretos. El material antiguo contenía una contraseña en texto claro: no se traslada. Si sigue vigente o fue reutilizada, debe cambiarse; borrar un archivo no elimina sus versiones del historial de Git.
- La protección perimetral, IDS/IPS, CA interna y monitorización figuraban como siguientes pasos; no se marcan como desplegados.

## Adaptación al proyecto actual

El primer servidor se construye con Debian 13 y KVM/libvirt. Los conocimientos de VMware, Ubuntu, FreeBSD/OPNsense y Windows se incorporan como alternativas y laboratorios de integración, no como configuraciones para copiar sin verificar. La prioridad es comprender, reproducir y comprobar cada fase.
