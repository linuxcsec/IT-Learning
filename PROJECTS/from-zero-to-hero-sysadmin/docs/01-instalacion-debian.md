# Fase 01 — Despliegue de Debian 13

**Estado:** completada operacionalmente. El 16/12/2026 se confirmó que el entorno de escritorio fue eliminado y que SRV01 se administra por consola y SSH. Quedan como verificaciones de seguimiento el arranque posterior a un reinicio y la restauración de una copia independiente.

## Objetivo

Crear el primer servidor Linux (`SRV01`) y administrarlo desde consola, sin depender de un entorno de escritorio.

## 1. Especificaciones y selección del instalador

| Recurso | Configuración |
| --- | --- |
| Sistema | Debian 13 netinst amd64 |
| VM | SRV01 |
| CPU/RAM | 2 vCPU / 2 GiB |
| Disco | srv01.qcow2, 25 GiB, VirtIO |
| Red | default (NAT de libvirt), VirtIO |

El disco ya existía en el pool. Se comprobó el perfil `debian13` mediante `virt-install --osinfo list`. El instalador presenta el disco virtual como `/dev/vda`, no como el disco físico del host.

Alternativas: virt-manager para instalación interactiva; virt-install para un procedimiento documentable y repetible. No volver a crear una VM con el mismo nombre/disco sin comprobar qué existe.

## 2. Particionado con LVM

Se optó por LVM guiado: partición /boot ext4 de aproximadamente 1 GB, volumen físico que contiene el grupo SRV01-vg y volúmenes lógicos root y swap. El instalador mostraba en torno a 26.8 GB decimales (25 GiB).

El intento de introducir 80 sin el signo % se interpretó como 80 GB y fue rechazado por falta de capacidad. La configuración final utilizó el espacio disponible del grupo.

LVM separa PV (almacenamiento físico), VG (grupo de capacidad) y LV (volumen lógico). Es útil para aprender ampliaciones; usar todo el VG reduce el espacio libre inicial para nuevos LV/snapshots. En la fase de almacenamiento se estudiará crecimiento con otro disco virtual.

Comprobar **dentro de la VM**:

```bash
lsblk -f
df -h
sudo pvs
sudo vgs
sudo lvs
```

## 3. Consola y acceso administrativo

Se instaló involuntariamente KDE Plasma. El objetivo sigue siendo servidor sin DE. Durante el acceso inicial se detectó una confusión con el nombre de usuario; después se pudo iniciar sesión. Se solucionó el acceso administrativo mediante la cuenta autorizada de root y se instaló OpenSSH Server. El usuario confirmó una sesión SSH desde el host.

```bash
whoami
id
sudo -l
systemctl status ssh --no-pager
systemctl get-default
ip -br addr
```

El nombre de unidad SSH puede variar según distribución y paquete. No confundir `ss` (herramienta para consultar sockets) con `ssh` (cliente/protocolo y unidad del servidor según la instalación). Revisar si hay activación por socket antes de cambiar el puerto.

Desde el host, con el usuario y la dirección reales de la VM:

```bash
ssh usuario@IP_DE_LA_VM
scp usuario@IP_DE_LA_VM:/ruta/archivo ./archivo
```

SFTP es una alternativa interactiva; rsync una opción para sincronización incremental. Se profundizará en fase 04.

## 4. Retirar el entorno gráfico de forma controlada

Se comprobó la presencia de KDE, SDDM y X.Org. Eliminar únicamente metapaquetes no retiraba todo Plasma. Antes de purgar, se inspeccionó una simulación de APT y se propuso proteger explícitamente las dependencias de red, acceso y almacenamiento.

```bash
apt-mark showmanual
sudo apt-get -s --purge --autoremove remove task-desktop task-kde-desktop
systemctl is-active NetworkManager networking systemd-networkd
```

La última simulación ampliada incluía numerosos paquetes gráficos. Posteriormente el usuario confirmó que eliminó el escritorio y que el acceso SSH sigue funcionando. No se dispone del listado exacto de paquetes retirados ni de la salida de una comprobación posterior al reinicio. Revisar siempre el listado de paquetes que serían eliminados y conservar OpenSSH, sudo, red, LVM, kernel y arranque. Mantener acceso a la consola del hipervisor antes de cambiar el arranque por defecto o reiniciar.

Alternativa no destructiva: usar multi-user.target para evitar el arranque gráfico conservando paquetes hasta comprobar conectividad. En futuras instalaciones, desmarcar los escritorios en tasksel y elegir solo lo necesario.

## 5. Validación de cierre y seguimiento

- [x] Instalación del sistema base.
- [x] Inicio de sesión en Debian.
- [x] Servicio SSH instalado; acceso remoto confirmado por el usuario.
- [x] Retirada del escritorio y trabajo por consola confirmados por el usuario.
- [ ] Registrar el objetivo de arranque con `systemctl get-default` y comprobar servicios fallidos con `systemctl --failed`.
- [ ] Confirmar conectividad y SSH tras el próximo reinicio controlado.
- [ ] Exportar las definiciones XML del host y validar una copia independiente (seguimiento de continuidad; no se presume realizada).

El objetivo operativo de la fase está cumplido; las comprobaciones pendientes se conservan explícitamente sin impedir el inicio de actividades de lectura de la fase 02.

## Preguntas

1. ¿Por qué SSH Server y SSH Client son distintos?
2. ¿Qué ocurre si un usuario pertenece a un grupo, pero su sesión no ha actualizado esa pertenencia?
3. ¿Por qué se simula la retirada de dependencias antes de aplicar cambios?
4. ¿Qué está almacenado dentro de la VM y qué está registrado en el hipervisor?

## Referencias

- [Guía de instalación Debian 13](https://www.debian.org/releases/trixie/amd64/)
- Manuales locales: `man apt-get`, `man apt-mark`, `man systemctl`, `man ssh`, `man scp`.
