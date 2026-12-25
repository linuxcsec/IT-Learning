# Roadmap — Sysadmin

Estado inicial reconstruido de las sesiones del proyecto. **Hecho** significa que existe evidencia suficiente para el objetivo indicado; **en curso** o **pendiente** no equivalen a una instalación verificada.

## Fundamentos

| Fase | Contenido | Estado |
| --- | --- | --- |
| 00 | [Infraestructura, KVM, libvirt, NAT, montaje persistente, pool, ISO y firma](docs/00-infraestructura.md) | Base operativa verificada; recuperación aún por validar |
| 01 | [Instalación Debian, LVM, consola, sudo y SSH](docs/01-instalacion-debian.md) | Completada operacionalmente: consola y SSH confirmados; reinicio y copia independiente por verificar |
| 02 | [Linux: jerarquía, ficheros, permisos, procesos, paquetes, shell y logs](docs/02-fundamentos-linux.md) | En curso: inventario y navegación FHS completados; permisos y propietarios en curso |
| 03 | Redes: TCP/IP, subnetting, encaminamiento, ARP, TCP/UDP, NAT, DNS en cliente y diagnóstico por capas | Pendiente |
| 04 | Administración remota: SSH, claves, ssh-agent, SCP/SFTP, rsync y tmux; consola de emergencia | Pendiente |
| 05 | systemd: unidades, servicios, sockets, timers, dependencias, journal y verificación | Pendiente |

## Servicios e infraestructura

| Fase | Contenido | Estado |
| --- | --- | --- |
| 06 | DHCP: DORA, leases, pools, exclusiones, opciones, reservas y Kea; evitar DHCP no coordinados | Pendiente |
| 07 | DNS: resolución, caché, autoridad, zonas directas/inversas, DNSSEC, BIND/Unbound y reenvío | Pendiente |
| 08 | Tiempo: NTP, Chrony, fuentes, stratum, clientes, desfase y dependencias de TLS/Kerberos | Pendiente |
| 09 | Web: Nginx y Apache, virtual hosts, códigos HTTP, TLS, certificados y validación | Pendiente |
| 10 | Almacenamiento: particiones, ext4, LVM, crecimiento, snapshots, RAID y capacidad | Pendiente |
| 11 | Archivos: Samba/SMB, NFS, usuarios, grupos, ACL y permisos efectivos en ambas capas | Pendiente |
| 12 | Bases de datos: MariaDB/PostgreSQL, roles, consultas, respaldo y restauración | Pendiente |
| 13 | Correo: SMTP/IMAP, DNS asociado y laboratorio local sin exposición pública | Pendiente |
| 14 | Hardening y PKI: mínimo privilegio, actualizaciones, firewall, TLS, CA interna, gestión de certificados | Pendiente |
| 15 | Automatización: Bash/Python, Git, Ansible, idempotencia y validaciones | Pendiente |
| 16 | Contenedores: Podman/Docker, imágenes, redes, volúmenes y Compose | Pendiente |
| 17 | Observabilidad: métricas, alertas, logs centralizados, salud de servicios y capacidad | Pendiente |
| 18 | Continuidad: copias 3-2-1, exportaciones libvirt, RPO/RTO y simulación de restauración | Pendiente |

## Integración y arquitectura

| Fase | Contenido | Estado |
| --- | --- | --- |
| 19 | Windows Server: AD DS, DNS interno/SRV, Kerberos, OU, grupos, GPO, clientes, Samba/Winbind y SSO | Pendiente |
| 20 | Red avanzada: OPNsense, WAN/LAN, VLAN, enrutamiento, firewall por zonas, NAT, IDS/IPS y acceso privado autorizado | Pendiente |
| 21 | DevOps e infraestructura como código: CI/CD, entornos, despliegues y nociones de nube | Pendiente |
| 22 | Proyecto final: diseñar una pequeña infraestructura, desplegar servicios, verificar seguridad, monitorizar y restaurar | Pendiente |

## Criterios de cierre

1. Explicar el propósito con palabras propias.
2. Obtener evidencias de funcionamiento en el lab.
3. Probar qué ocurre ante un fallo controlado, sin poner datos reales en riesgo.
4. Recoger alternativas y justificar la escogida.
5. Revisar el Markdown y registrar el commit.

El orden puede ajustarse: copias, seguridad y buenas prácticas se aplican desde el principio aunque se profundice en fases dedicadas. NTP y DNS deben estar operativos antes de la integración con AD. El DHCP propio se probará en un segmento aislado sin competir con el de libvirt o el de la red doméstica.
