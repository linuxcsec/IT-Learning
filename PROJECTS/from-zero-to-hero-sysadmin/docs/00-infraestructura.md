# Fase 00 — Infraestructura y virtualización

**Estado:** base operativa verificada. La copia independiente del SSD y la restauración completa no están confirmadas.

## Objetivo

Preparar el hipervisor, el almacenamiento y la conectividad inicial para desplegar máquinas reproducibles, sin modificar los volúmenes existentes innecesariamente.

## 1. KVM, QEMU y libvirt

KVM permite virtualización asistida por hardware; QEMU ejecuta la máquina virtual y libvirt abstrae su gestión. Virt-manager es una interfaz gráfica opcional; el objetivo es aprender también la CLI.

Comprobaciones en el **host**:

```bash
lscpu
lsmod | grep kvm
ls -l /dev/kvm
kvm-ok
virsh --version
virt-install --version
systemctl status libvirtd --no-pager -l
sudo virsh -c qemu:///system list --all
```

En el laboratorio se verificó AMD-V y aceleración KVM. Las versiones y nombres de paquetes pueden diferir entre los dos hosts: en uno, `qemu-kvm` era un paquete virtual y fue necesario seleccionar `qemu-system-x86`. Confirmar los paquetes disponibles antes de instalar.

`qemu:///system` usa la instancia del sistema; `qemu:///session` pertenece al usuario y no muestra necesariamente las mismas VMs. Las definiciones se guardan por host. Se diagnosticó un fallo de permisos del socket y se comprobó que `newgrp libvirt` actualizaba la sesión; para la pertenencia habitual al grupo es preferible iniciar sesión de nuevo. El grupo concede acceso administrativo a libvirt: limitarlo a usuarios autorizados.

## 2. Red virtual

```bash
ip -br addr
ip route
ip link show virbr0
bridge link show master virbr0
virsh -c qemu:///system net-list --all
virsh -c qemu:///system net-info default
virsh -c qemu:///system net-dumpxml default
```

Se observó la red NAT `default`, puente `virbr0`, segmento habitual `192.168.122.0/24` y puerta de enlace `192.168.122.1`, con DHCP de libvirt. `UP` indica habilitación administrativa; `NO-CARRIER` y estado operativo `DOWN` pueden ser normales si el puente no tiene puertos activos. NAT no es equivalente a un firewall completo.

Alternativas: red aislada para prácticas de DHCP/DNS, puente hacia una red autorizada o router/firewall virtual dedicado (más adelante). Evitar dos DHCP independientes en la misma red.

## 3. Integridad del medio de instalación

Descarga de Debian 13 netinst y verificación del listado SHA-512:

```bash
sha512sum debian-13.8.0-amd64-netinst.iso
sha512sum -c --ignore-missing SHA512SUMS
gpg --verify SHA512SUMS.sign SHA512SUMS
```

El hash detecta una diferencia de contenido, pero por sí solo no autentica el origen del listado. La firma de GPG autentica el listado respecto de una clave; su huella debe contrastarse con el canal oficial de Debian. Se observó `OK` y `Good signature`; el aviso de confianza local de GPG no equivale por sí mismo a una firma incorrecta.

## 4. Almacenamiento externo

El SSD contiene un sistema ext4 existente. No se formateó. Se eligió un punto de montaje estable: `/srv/virtualization`.

```bash
lsblk -e 7 -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINTS
findmnt --mountpoint /srv/virtualization
df -h /srv/virtualization
```

Entrada de referencia de `/etc/fstab` (sustituir el UUID de ejemplo por el real de ese disco; hacer copia del fichero antes de editar):

```fstab
UUID=<UUID-DEL-SSD> /srv/virtualization ext4 defaults,nofail,x-systemd.device-timeout=15s 0 2
```

UUID identifica el sistema de archivos aunque cambie `/dev/sda`; `nofail` permite que el host continúe el arranque sin el disco. Tras editar, comprobar con `sudo findmnt --verify --verbose`, recargar systemd y montar cuando corresponda. Verificar siempre el montaje exacto antes de crear volúmenes; si el SSD no está montado, el directorio podría corresponder al disco interno.

## 5. Pool y disco virtual

El pool persistente `sysadmin-lab` de tipo directorio apunta a `/srv/virtualization/sysadmin-lab/images`. El volumen `srv01.qcow2` tiene 25 GiB de capacidad virtual. Inicialmente solo ocupaba unos 196 KiB asignados: QCOW2 puede crecer bajo demanda; su tamaño aparente no refleja por sí solo los bloques ocupados.

```bash
sudo virsh -c qemu:///system pool-list --all
sudo virsh -c qemu:///system pool-info sysadmin-lab
sudo virsh -c qemu:///system pool-dumpxml sysadmin-lab
sudo virsh -c qemu:///system vol-list sysadmin-lab
sudo virsh -c qemu:///system vol-info --pool sysadmin-lab srv01.qcow2
```

Pool activo no prueba que el SSD esté montado. No se habilita el autoarranque del pool sin considerar la disponibilidad del almacenamiento removible. Un pool no es el disco físico, ni un volumen equivale a todo el pool.

Alternativas: RAW (menor complejidad de formato), QCOW2 (asignación dinámica y capacidades de imagen), pool LVM o almacenamiento de red; comparar más adelante.

## 6. Respaldo y portabilidad

El archivo QCOW2 guarda el sistema invitado, pero las definiciones XML de máquinas, pools y redes y la configuración de montaje pertenecen al host. Exportarlas junto con un respaldo consistente de los volúmenes a otro soporte. Guardar también los elementos externos necesarios, como NVRAM si procede. Probar una restauración en un entorno separado. Un snapshot no sustituye a una copia independiente.

No ejecutar simultáneamente la misma imagen desde los dos hosts. Antes de desconectar el SSD, apagar las VMs de forma limpia y desmontar el almacenamiento. Se registró una desconexión USB y se recuperó la visibilidad del contenido después de corregir la conexión; la integridad completa no se ha verificado.

## 7. Validación y preguntas

- ¿Qué diferencias existen entre QEMU, KVM y libvirt?
- ¿Por qué una red activa puede tener el puente en estado DOWN?
- ¿Qué identifica un UUID frente a un nombre de dispositivo?
- ¿Qué perderíamos al reinstalar el host conservando solo el QCOW2?

Evidencias: red NAT activa, pool persistente visible y volumen de SRV01 reconocido. [Incidencias registradas](../troubleshooting/README.md).

## Referencias

- [Manual de virsh](https://libvirt.org/manpages/virsh.html)
- [Formato de almacenamiento de libvirt](https://libvirt.org/formatstorage.html)
- [Verificación de imágenes Debian](https://www.debian.org/CD/verify)
- Manuales locales: `man fstab`, `man findmnt`.
