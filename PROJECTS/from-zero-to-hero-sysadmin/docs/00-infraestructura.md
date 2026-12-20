# Fase 00 — Infraestructura y virtualización

> **Proyecto:** From Zero to Hero — Sysadmin  
> **Estado:** base operativa verificada. La copia independiente del SSD y una restauración de prueba siguen pendientes de confirmar.  
> **Documentación revisada:** 20/12/2026  
> **Entorno:** hosts Ubuntu y laboratorio propio QEMU/KVM.

## Índice

1. [Objetivos y alcance](#1-objetivos-y-alcance)
2. [Inventario del host](#2-inventario-del-host)
3. [Virtualización: KVM, QEMU y libvirt](#3-virtualización-kvm-qemu-y-libvirt)
4. [Red virtual inicial](#4-red-virtual-inicial)
5. [Integridad y autenticidad de la ISO](#5-integridad-y-autenticidad-de-la-iso)
6. [Almacenamiento físico y montaje persistente](#6-almacenamiento-físico-y-montaje-persistente)
7. [Pool de almacenamiento y volumen QCOW2](#7-pool-de-almacenamiento-y-volumen-qcow2)
8. [Diagnóstico de incidencias](#8-diagnóstico-de-incidencias)
9. [Copias, portabilidad y recuperación](#9-copias-portabilidad-y-recuperación)
10. [Validación y repaso](#10-validación-y-repaso)
11. [Referencias oficiales](#11-referencias-oficiales)

## 1. Objetivos y alcance

Preparar el hipervisor, almacenamiento y conectividad inicial para desplegar máquinas virtuales (VM) reproducibles. La finalidad no es solo crear una VM: debemos saber dónde vive, por qué tiene red, cómo diagnosticar problemas y qué debemos conservar para recuperarla.

**Convenciones de esta guía:**

- **Host:** equipo físico Ubuntu que ejecuta QEMU/KVM.
- **Guest o invitado:** sistema operativo dentro de la VM (Debian en SRV01).
- Los comandos de esta fase se ejecutan en el **host**.
- Los bloques de creación y restauración son procedimientos de referencia para una instalación nueva; no deben repetirse sobre recursos que ya existen.
- Los datos de identificación del equipo, UUID reales, direcciones personales y contraseñas no se publican.
- Una prueba pendiente nunca se contabiliza como completada.

### Arquitectura inicial

```mermaid
flowchart TD
    I["Red exterior del host"]
    H["Host Ubuntu / QEMU-KVM + libvirt"]
    B["virbr0 / red default NAT 192.168.122.0/24"]
    S["SRV01 / Debian 13"]
    D["SSD externo ext4"]
    M["/srv/virtualization"]
    P["Pool sysadmin-lab/images"]
    V["srv01.qcow2 — 25 GiB"]
    I --- H
    H --- B
    B --- S
    H --- D --> M --> P --> V
    V --- S
```

El segundo cliente y las redes aisladas para DHCP/DNS son futuras ampliaciones. El puente NAT inicial no es una infraestructura empresarial completa.

## 2. Inventario del host

Antes de instalar, comprobar recursos y compatibilidad:

```bash
cat /etc/os-release
hostnamectl
lscpu
free -h
lsblk -e 7
df -h
```

| Comando | Qué aporta |
| --- | --- |
| `cat /etc/os-release` | Distribución y versión: importa al elegir paquetes y documentación. |
| `hostnamectl` | Datos del sistema y del kernel. No publicar los identificadores que pueda mostrar. |
| `lscpu` | Arquitectura, núcleos, hilos y características de virtualización. |
| `free -h` | RAM, swap y memoria disponible; available es más útil que free para estimar margen. |
| `lsblk -e 7` | Dispositivos de bloque; excluye los loop habituales de Snap. |
| `df -h` | Espacio de sistemas de archivos montados, no capacidad de todos los discos. |

**Inventario observado:** se trabajó con dos hosts Ubuntu de versiones diferentes (24.04 LTS en un equipo y 26.04 LTS en otro). Un equipo dispone de Ryzen 5 5600X con 6 núcleos / 12 hilos lógicos, AMD-V y unos 15 GiB de RAM visibles. El SSD externo ext4 tiene aproximadamente 954 GiB nominales según lsblk. No aplicar sin comprobar configuraciones específicas de un equipo al otro.

## 3. Virtualización: KVM, QEMU y libvirt

### 3.1 Conceptos

| Componente | Función |
| --- | --- |
| Virtualización asistida por hardware (AMD-V / Intel VT-x) | Extensiones de CPU para ejecutar invitados eficientemente. |
| KVM | Infraestructura en el kernel Linux para acceder a la aceleración de hardware. |
| QEMU | Ejecuta y emula la máquina virtual y su hardware; utiliza KVM para acelerar cuando es compatible. |
| libvirt | API y servicios que administran máquinas, redes y almacenamiento. |
| virsh | Cliente de línea de comandos de libvirt. |
| virt-install | Genera la definición de una VM e inicia su instalación. |
| virt-manager | Interfaz gráfica para gestionar VMs y acceder a su consola virtual. |

La GUI del **hipervisor** es independiente de instalar un entorno de escritorio en el **invitado**.

### 3.2 Comprobar KVM

```bash
lscpu
lsmod | grep kvm
ls -l /dev/kvm
kvm-ok
```

Se observó `kvm_amd`, `kvm` y la existencia de `/dev/kvm`. La prueba `kvm-ok` confirmó que se puede utilizar aceleración KVM. Si faltase, comprobar primero soporte de hardware, firmware y módulos; no asumir que es un fallo de QEMU.

### 3.3 Instalar paquetes en Ubuntu (referencia)

Si aún no se han instalado:

```bash
sudo apt update
apt-cache policy qemu-system-x86 libvirt-daemon-system libvirt-clients
sudo apt install qemu-system-x86 libvirt-daemon-system libvirt-clients virtinst virt-manager cpu-checker
```

- `apt-cache policy` consulta las versiones disponibles y su candidato.
- `qemu-system-x86`: emulador/virtualizador x86.
- `libvirt-daemon-system` y `libvirt-clients`: servicio y clientes de gestión.
- `virtinst`: herramientas como virt-install.
- `virt-manager`: alternativa gráfica opcional.
- `cpu-checker`: contiene kvm-ok.

En una versión de Ubuntu, `qemu-kvm` era un paquete virtual sin candidato único. Se resolvió seleccionando el proveedor concreto `qemu-system-x86`. Confirmar nombres y dependencias con APT en cada host.

```bash
virsh --version
virt-install --version
virt-manager --version
systemctl status libvirtd --no-pager -l
sudo virsh -c qemu:///system list --all
```

### 3.4 Servicios, procesos y activación mediante socket

Un PID identifica un proceso; PPID identifica el PID de su padre. Un servicio systemd administra uno o varios procesos y puede iniciarse cuando alguien solicita acceso a un socket.

```bash
systemctl status libvirtd.socket --no-pager
systemctl is-active libvirtd
sudo journalctl -u libvirtd -b -n 30 --no-pager
```

- `-u`: filtra por unidad;
- `-b`: limita al arranque actual;
- `-n 30`: últimas 30 entradas.
- `--no-pager`: imprime sin programa paginador.

Un daemon con activación por socket puede quedar inactivo sin que exista un fallo. El estado `failed` es diferente de `inactive`. En el laboratorio se observaron líneas de error de inicialización de QEMU: un código de salida exitoso del proceso no basta para concluir que QEMU quedó funcional. La prueba decisiva fue consultar VMs con virsh y revisar los logs. Algunas instalaciones modernas emplean daemons modulares como virtqemud y virtnetworkd; verificar las unidades existentes en lugar de habilitar servicios indiscriminadamente.

### 3.5 Acceso sin sudo: grupos y sesión

```bash
sudo virsh -c qemu:///system list --all
virsh -c qemu:///system list --all
ls -l /var/run/libvirt/libvirt-sock
id
getent group libvirt
```

Se observó el socket con propietario root, grupo libvirt y permiso de escritura para el grupo. La cuenta aparecía en `getent group libvirt`, pero el grupo no aparecía en `id` sin usuario: la sesión todavía usaba sus grupos anteriores.

Si corresponde conceder permisos de administración del hipervisor a una cuenta propia:

```bash
sudo adduser "$USER" libvirt
newgrp libvirt
id
virsh -c qemu:///system list --all
```

`newgrp` inicia otra shell con el grupo elegido; salir y volver a iniciar sesión es la opción habitual para actualizar todas las aplicaciones. El grupo libvirt concede privilegios importantes sobre las VMs y el host: no añadir usuarios innecesarios ni hacer el socket escribible por cualquiera.

| URI | Significado |
| --- | --- |
| `qemu:///system` | Instancia del sistema: VMs, redes y pools compartidos por administradores autorizados. |
| `qemu:///session` | Instancia del usuario: configuración y recursos propios; no necesariamente ve lo registrado en system. |

Una lista vacía con cabecera significa que la consulta funcionó, pero no hay dominios definidos en esa instancia.

**Alternativas:** VirtualBox o VMware para determinados escenarios, Hyper-V en Windows, QEMU directo o virt-manager. Elegimos libvirt por su integración con Linux y por permitir administrar por CLI con definiciones XML reproducibles.

## 4. Red virtual inicial

### 4.1 Inspección

```bash
ip -br addr
ip route
ip link show virbr0
bridge link show master virbr0
sudo virsh -c qemu:///system net-list --all
sudo virsh -c qemu:///system net-info default
sudo virsh -c qemu:///system net-dumpxml default
```

| Elemento | Valor observado |
| --- | --- |
| Red virtual de libvirt | default |
| Modo | NAT |
| Bridge (switch virtual) | virbr0 |
| Subred | 192.168.122.0/24 |
| IP del host en el bridge | 192.168.122.1 |
| DHCP | 192.168.122.2–192.168.122.254; red inicial de laboratorio |
| Estado | red activa y persistente, autostart habilitado |

El DHCP de esta red es gestionado por libvirt utilizando dnsmasq: el futuro servidor DHCP del laboratorio deberá trabajar en otro segmento, sin disputar estas concesiones.

### 4.2 Interpretación

- Un bridge conecta interfaces de capa 2. Una VM activa puede conectar una interfaz TAP virtual a él.
- `UP` entre los flags de ip link describe que la interfaz está habilitada administrativamente. `NO-CARRIER` y `state DOWN` indican ausencia de enlace operativo en el caso observado.
- El bridge estaba vacío: `bridge link show master virbr0` no mostraba puertos. No era necesario levantarlo a la fuerza.
- Una ruta `default via ... dev ...` selecciona la puerta de enlace para destinos sin ruta más específica; no es la única ruta del host.
- NAT traduce direcciones para permitir que las VMs salgan hacia otras redes a través del host. No equivale por sí mismo a un firewall ni implica publicar servicios a Internet.
- La red virtual activa y una interfaz sin carrier no son estados contradictorios.

### 4.3 Alternativas

| Modo | Cuándo usarlo |
| --- | --- |
| NAT | Inicio del proyecto: conectividad saliente y acceso desde el host a la red virtual. |
| Red aislada | Pruebas independientes de DHCP, DNS o servicios sin salida directa. |
| Bridge hacia LAN | Integración deliberada en una red autorizada; cada VM se comporta como otro equipo de esa red. |
| Router/firewall virtual | Laboratorio posterior con zonas, segmentación y reglas explícitas. |

**Decisión:** conservar NAT de libvirt para SRV01; aprender las demás topologías en las fases de redes.

## 5. Integridad y autenticidad de la ISO

### 5.1 Qué verificamos

Se descargó `debian-13.8.0-amd64-netinst.iso` y los ficheros `SHA512SUMS` y `SHA512SUMS.sign` de la misma versión. Para futuras instalaciones, usar el medio oficial apropiado: no mezclar checksums de versiones distintas.

Un hash de contenido sirve para detectar cambios; una firma criptográfica permite comprobar que el listado fue firmado por la clave esperada. Un tercero podría modificar una ISO **y** su listado de hashes: por eso se verifica también la firma.

```bash
printf 'Hola' | sha512sum
printf 'hola' | sha512sum
```

En la práctica, el cambio de mayúscula produjo hashes totalmente diferentes. SHA-512 genera 512 bits, normalmente mostrados como 128 caracteres hexadecimales. No es cifrado y no se utiliza para recuperar el texto original.

### 5.2 Verificar los tres ficheros

Trabajar en el directorio que contiene la ISO y sus sumas:

```bash
sha512sum debian-13.8.0-amd64-netinst.iso
grep -F 'debian-13.8.0-amd64-netinst.iso' SHA512SUMS
sha512sum -c --ignore-missing SHA512SUMS
gpg --verify SHA512SUMS.sign SHA512SUMS
```

`-c` compara hashes con el listado; `--ignore-missing` evita que falten otras ISOs que también están listadas. Confirmar expresamente que aparece la ISO elegida con resultado `OK` y no limitarse al código de salida.

Si GPG responde `No public key`, todavía no puede verificar la firma. Obtener la huella de la clave de firma de imágenes desde [Debian](https://www.debian.org/CD/verify), no confiar únicamente en el ID que muestra la firma. En la sesión histórica se utilizó el keyserver de Debian y se contrastó la huella.

Procedimiento de referencia con la huella oficial que corresponda a esa imagen:

```bash
gpg --keyserver keyring.debian.org --recv-keys HUELLA_OFICIAL_COMPLETA
gpg --fingerprint HUELLA_OFICIAL_COMPLETA
gpg --verify SHA512SUMS.sign SHA512SUMS
```

Sustituir el texto HUELLA_OFICIAL_COMPLETA, nunca copiar una huella no comprobada. El resultado histórico fue `Good signature` y checksum `OK`. El aviso de que la clave no tiene una certificación local de confianza no invalida por sí solo la operación criptográfica: todavía debe verificarse por otro canal que corresponde a Debian. No marcar una clave como de confianza simplemente para eliminar un aviso. Si la firma, huella o hash no coinciden, no instalar la imagen.

## 6. Almacenamiento físico y montaje persistente

### 6.1 Distinguir disco y sistema de archivos

El SSD externo ya contenía ext4 y datos. **No se formateó.** El sistema gráfico lo montaba inicialmente en una ruta dependiente de la sesión, como /run/media; para libvirt se eligió una ruta estable y administrada por el host: `/srv/virtualization`.

```bash
lsblk -e 7 -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINTS
findmnt --mountpoint /srv/virtualization
df -h
```

`/dev/sda` fue el nombre observado, pero puede cambiar al desconectar o conectar discos. El UUID del sistema de archivos permite referenciarlo sin depender del orden de detección. Verificar tamaño, tipo y contenido antes de montar. No ejecutar mkfs, wipefs ni comandos de particionado para solucionar un problema de montaje.

### 6.2 Configurar /etc/fstab

Procedimiento de referencia para otro host que todavía no tenga el montaje:

1. Identificar el UUID real con lsblk y comprobar si el SSD ya está montado. Cerrar aplicaciones y apagar VMs que lo estén usando; desmontar de forma limpia si es necesario cambiar la ubicación.
2. Crear el punto de montaje y respaldar fstab antes de editar:

```bash
sudo mkdir -p /srv/virtualization
sudo cp -a /etc/fstab "/etc/fstab.bak.$(date +%Y%m%d-%H%M%S)"
sudoedit /etc/fstab
```

3. Añadir la entrada una sola vez (cambiar el UUID de ejemplo por el real):

```fstab
UUID=<UUID-DEL-SSD> /srv/virtualization ext4 defaults,nofail,x-systemd.device-timeout=15s 0 2
```

| Campo | Función |
| --- | --- |
| UUID | Fuente: identificador estable del sistema de archivos. |
| /srv/virtualization | Punto de montaje. |
| ext4 | Tipo de sistema de archivos. |
| defaults | Opciones habituales de montaje. |
| nofail | El sistema puede arrancar si el SSD no está disponible. |
| x-systemd.device-timeout=15s | Tiempo máximo configurado para esperar que aparezca el dispositivo. |
| 0 | No usar el mecanismo histórico dump para esta entrada. |
| 2 | Orden de comprobación del sistema de archivos no raíz. |

4. Validar sintaxis antes de montar y revisar los avisos:
   
```bash
sudo findmnt --verify --verbose
sudo systemctl daemon-reload
sudo mount /srv/virtualization
findmnt --mountpoint /srv/virtualization
df -h /srv/virtualization
ls -lah /srv/virtualization
```

En el laboratorio, una errata `UID=` en lugar de `UUID=` impedía la validación. Al corregirla, se pudo montar el dispositivo. Si findmnt no muestra el punto exacto, **detenerse**: que el directorio exista o df muestre una capacidad no demuestra que sea el SSD; df podría estar mostrando el disco interno.

La unidad generada por systemd para esta ruta es `srv-virtualization.mount`. Se puede consultar con:

```bash
systemctl status srv-virtualization.mount --no-pager -l
sudo journalctl -b -u srv-virtualization.mount --no-pager
```

### 6.3 Uso cotidiano y alternativas

Después de arrancar o reconectar el SSD, comprobar `findmnt --mountpoint /srv/virtualization`; si no está montado, montar mediante la entrada fstab y volver a comprobar. Evitar montajes paralelos por el escritorio si no son necesarios. Para acceder mediante un gestor de archivos o VirtualBox, navegar a /srv/virtualization; eso no convierte automáticamente una VM de KVM en una de VirtualBox ni hace intercambiables sus configuraciones.

Alternativas: montaje manual, montaje automático del escritorio, unidades .mount/.automount de systemd, almacenamiento interno o compartido. Elegimos fstab por simplicidad y ruta estable; el disco es removible, por lo que su disponibilidad se verifica antes de cada operación de libvirt.

## 7. Pool de almacenamiento y volumen QCOW2

### 7.1 Conceptos y estructura

| Nivel | En este laboratorio |
| --- | --- |
| Dispositivo físico | SSD externo |
| Sistema de archivos | ext4 |
| Punto de montaje | /srv/virtualization |
| Pool de tipo dir | sysadmin-lab, directorio /srv/virtualization/sysadmin-lab/images |
| Volumen virtual | srv01.qcow2, 25 GiB virtuales |
| Disco visible por la VM | /dev/vda al usar VirtIO |

```text
/srv/virtualization/
├── ISOS/
│   └── debian-13.8.0-amd64-netinst.iso
└── sysadmin-lab/
    └── images/
        └── srv01.qcow2
```

Un pool de tipo dir referencia un directorio con almacenamiento administrado por libvirt; no reserva por sí mismo toda la capacidad física.

### 7.2 Definir y activar (solo instalación nueva)

Primero comprobar el estado, el montaje y la ausencia del pool o volumen. **No crear otro disco con el mismo nombre sobre una VM existente.**

```bash
findmnt --mountpoint /srv/virtualization
sudo virsh -c qemu:///system pool-list --all
sudo virsh -c qemu:///system list --all
```

Si el SSD está montado en la ruta y el pool todavía no existe:

```bash
sudo mkdir -p /srv/virtualization/sysadmin-lab/images
sudo virsh -c qemu:///system pool-define-as \
  sysadmin-lab dir --target /srv/virtualization/sysadmin-lab/images
sudo virsh -c qemu:///system pool-start sysadmin-lab
sudo virsh -c qemu:///system pool-info sysadmin-lab
sudo virsh -c qemu:///system vol-list sysadmin-lab
```

Definir crea la configuración persistente; iniciar activa el pool. Si ya está activo, no repetir pool-start. La respuesta `storage pool is already active` no significa que se hayan perdido los datos. No se habilitó el autoarranque del pool al utilizar un SSD removible.

Solo si el volumen no existe y se quiere crear un disco **nuevo y vacío**:

```bash
sudo virsh -c qemu:///system vol-create-as sysadmin-lab srv01.qcow2 25G --format qcow2
```

### 7.3 Comprobar sin alterar

```bash
sudo virsh -c qemu:///system pool-dumpxml sysadmin-lab
sudo virsh -c qemu:///system pool-refresh sysadmin-lab
sudo virsh -c qemu:///system vol-list sysadmin-lab
sudo virsh -c qemu:///system vol-info --pool sysadmin-lab srv01.qcow2
sudo du -h /srv/virtualization/sysadmin-lab/images/srv01.qcow2
sudo ls -lh /srv/virtualization/sysadmin-lab/images/srv01.qcow2
```

pool-refresh vuelve a consultar el contenido del pool; no crea los archivos que falten. El volumen recién creado mostraba capacidad virtual de 25 GiB, unos 193 KiB de tamaño aparente y 196 KiB asignados. No son resultados actuales: aumentarán con la escritura del invitado.

QCOW2 admite asignación a demanda y metadatos de imagen. El invitado ve todo el disco virtual, mientras el archivo anfitrión puede crecer durante su uso; por eso también se vigila el espacio libre real del SSD. RAW es un formato más simple; los archivos raw también pueden ser dispersos. Otros pools incluyen LVM o almacenamiento de red.

## 8. Diagnóstico de incidencias

| Incidencia | Evidencia y razonamiento | Acción / resultado |
| --- | --- | --- |
| INC-001: qemu-kvm sin candidato | APT indicaba paquete virtual y proveedores posibles. | Seleccionar qemu-system-x86; comprobar versiones y KVM. |
| INC-002: libvirtd no inicializa QEMU | Logs: la cuenta de servicio libvirt-qemu no se encontraba; posteriormente getent/id sí la mostraban. | Se verificó la cuenta y el daemon arrancó; no se conoce con certeza la causa inicial. |
| INC-003: Permission denied sin sudo | Socket root:libvirt; getent mostraba la cuenta, id no incluía el grupo de la nueva configuración. | newgrp libvirt permitió consultar; iniciar sesión de nuevo para el acceso habitual. |
| INC-004: fstab inválido | findmnt detectó una etiqueta de fuente incorrecta. | Cambiar UID por UUID, verificar y montar. |
| INC-005: pool activo y contenido ausente | lsblk veía el SSD pero findmnt no mostraba el montaje; el journal registró desmontaje y desconexiones USB. | Cambio de cable/conexión, comprobación de visibilidad y montaje funcional. Integridad y estabilidad a largo plazo pendientes. |

### Caso práctico: el SSD desaparece tras desconectarlo

No concluir que los ficheros se borraron solo porque el punto de montaje está vacío. El directorio en el disco interno queda visible cuando el SSD se desmonta.

Diagnóstico de lectura:

```bash
lsblk -e 7 -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINTS
findmnt --mountpoint /srv/virtualization
sudo journalctl -k -b -n 80 --no-pager
sudo journalctl -b -u srv-virtualization.mount --no-pager
lsusb -t
```

Se observaron eventos USB disconnect y fallos de lectura de capacidad durante la reconexión. Eso apunta a un problema de conexión/dispositivo, pero no permite afirmar que el propio SSD esté averiado.

En aquella incidencia, se creó un punto temporal /mnt/ssd-recovery y se inspeccionó ext4 en modo de solo lectura y sin cargar el journal (`ro,noload`). Se confirmaron los directorios. Este modo es útil en recuperación porque evita reproducir el journal, pero puede mostrar un estado inconsistente; **no constituye una reparación ni una certificación de integridad**. No realizar reparaciones sobre un disco montado, y priorizar una copia de datos si hay errores persistentes.

Antes de desconectar: apagar las VMs limpiamente, cerrar cualquier aplicación que use el disco, desmontarlo sin forzar y comprobar que ya no aparece montado. Si los errores de E/S persisten, dejar de usarlo para datos importantes y diagnosticar con el almacenamiento fuera de servicio.

Registro completo: [troubleshooting](../troubleshooting/README.md).

## 9. Copias, portabilidad y recuperación

### 9.1 Qué se pierde si reinstalamos el host

| Elemento | Dónde vive | Conservar |
| --- | --- | --- |
| Debian, usuarios, paquetes y datos de SRV01 | Dentro de srv01.qcow2 | Copia consistente e independiente del disco y cualquier imagen de respaldo de la que dependa. |
| Definición de VM (CPU, RAM, NIC, discos) | Configuración local de libvirt | XML de dominio. |
| Pool y red virtual | Configuración local de libvirt | XML de pool y red. |
| Montaje estable | /etc/fstab de cada host | Entrada de montaje privada, ajustada al equipo. |
| Firmware UEFI / NVRAM, TPM virtual, snapshots externos u otros elementos si se usan | Archivos adicionales | Inventario y respaldo de componentes realmente utilizados. |

Si se reinstala Ubuntu conservando únicamente el SSD, puede conservarse Debian, pero el nuevo libvirt no necesariamente conocerá la VM. No confundir definición con disco.

### 9.2 Exportar configuración (pendiente de comprobar)

Exportar en una carpeta **privada** del host; después copiarla al medio de respaldo. No publicar XML completos en GitHub: pueden incluir identificadores, direcciones y rutas personales.

```bash
umask 077
backup_dir=$(mktemp -d "$HOME/sysadmin-config.XXXXXX")
sudo virsh -c qemu:///system dumpxml --inactive SRV01 > "$backup_dir/SRV01.xml"
sudo virsh -c qemu:///system pool-dumpxml --inactive sysadmin-lab > "$backup_dir/sysadmin-lab.xml"
sudo virsh -c qemu:///system net-dumpxml --inactive default > "$backup_dir/default.xml"
grep -F '/srv/virtualization' /etc/fstab > "$backup_dir/fstab-ssd.txt"
ls -lh "$backup_dir"
```

Verificar códigos de salida, que los XML no estén vacíos y que los nombres y rutas sean correctos. La variable backup_dir indica la carpeta recién creada.

Para respaldar el disco virtual, apagar SRV01 de forma limpia, comprobar su estado con `virsh domstate` y verificar el montaje. Con la VM parada, consultar si la imagen tiene archivos base o cadenas de dependencia (`qemu-img info --backing-chain`). Copiar los datos y componentes necesarios a **otro dispositivo físico**, con suficiente espacio, preservando todos los archivos de los que dependa la imagen. Si se usan snapshots externos u otros dispositivos, no basta copiar un único QCOW2. La copia debe validarse mediante una restauración de prueba. Un snapshot en el mismo SSD no es un backup independiente.

### 9.3 Restaurar en otro host (esquema, no ejecutado)

1. Instalar el stack KVM/libvirt compatible y comprobar KVM.
2. Montar el almacenamiento por UUID en la ruta prevista y verificar sus datos.
3. Revisar los XML privados: rutas, nombres, redes, puentes y firmware disponibles. No sobrescribir una red default o dominio ya existente.
4. Si el pool no existe, importarlo mediante `virsh -c qemu:///system pool-define archivo-pool.xml` y activarlo después de confirmar el montaje. Si existe, comprobarlo y refrescarlo.
5. Si falta la red, importarla con `virsh -c qemu:///system net-define archivo-red.xml` y arrancarla, comprobando que no solape redes existentes.
6. Comprobar que hay disco y dependencias correctas; registrar la VM con `virsh -c qemu:///system define archivo-dominio.xml`. Si ya existe, revisar antes de modificar. Comprobar configuración y arrancar en entorno de prueba.
7. Validar arranque, integridad de los datos, conectividad y SSH dentro del invitado.

No arrancar la misma imagen desde los dos hosts a la vez. Ante un fallo, no recrear ni formatear el volumen para intentar que aparezca. El objetivo es preservar y recuperar, no reparar a ciegas.

## 10. Validación y repaso

- [x] Soporte de virtualización y KVM comprobado.
- [x] libvirt accesible por virsh.
- [x] Acceso con pertenencia de grupo actualizada (en el host probado).
- [x] NAT default y bridge identificados.
- [x] ISO: SHA-512 y firma GPG comprobados en la sesión.
- [x] Montaje ext4 estable configurado y operativo al último comprobar.
- [x] Pool persistente y volumen srv01.qcow2 reconocidos.
- [ ] Copia independiente verificada de datos, XML y elementos adicionales.
- [ ] Prueba completa de restauración y estabilidad del SSD a largo plazo.

### Preguntas de comprensión

1. ¿Por qué KVM, QEMU y libvirt no son lo mismo?
2. ¿Por qué virsh puede funcionar con sudo pero no como usuario normal?
3. ¿Por qué un bridge habilitado puede tener estado operativo DOWN?
4. ¿Qué diferencia hay entre verificar un hash y verificar una firma?
5. ¿Por qué UUID es preferible a /dev/sda para un montaje persistente?
6. ¿Qué diferencia hay entre pool, volumen y disco físico?
7. ¿Por qué un QCOW2 de 25 GiB puede ocupar inicialmente apenas unos KiB?
8. ¿Qué elementos se deben recuperar si se reinstala el host?

**Siguiente fase:** [01 — Despliegue de Debian 13](01-instalacion-debian.md).

## 11. Referencias oficiales

- [Ubuntu: virtualización QEMU](https://ubuntu.com/server/docs/virtualization-qemu/)
- [Ubuntu: virtualización libvirt](https://ubuntu.com/server/docs/virtualization-libvirt/)
- [libvirt: manual de virsh](https://libvirt.org/manpages/virsh.html)
- [libvirt: formato de almacenamiento](https://libvirt.org/formatstorage.html)
- [Debian: autenticidad de imágenes](https://www.debian.org/CD/verify)
- [systemd.mount(5): opciones de montaje](https://manpages.debian.org/trixie/systemd/systemd.mount.5.en.html)
- Manuales del sistema instalado: `man fstab`, `man findmnt`, `man lsblk`, `man gpg`, `man virsh`.
