# Fase 01 — Despliegue de Debian 13

> **Proyecto:** From Zero to Hero — Sysadmin  
> **Estado:** completada operacionalmente. El 16/12/2026 se confirmó que SRV01 funciona sin escritorio y con acceso por SSH.  
> **Documentación revisada:** 20/12/2026  
> **Seguimiento:** confirmación tras un reinicio controlado y prueba de copia/restauración independiente.

## Índice

1. [Objetivos y requisitos](#1-objetivos-y-requisitos)
2. [Definición de SRV01 con virt-install](#2-definición-de-srv01-con-virt-install)
3. [Instalación de Debian y particionado LVM](#3-instalación-de-debian-y-particionado-lvm)
4. [Usuarios, privilegios y acceso por consola](#4-usuarios-privilegios-y-acceso-por-consola)
5. [Administración remota mediante SSH](#5-administración-remota-mediante-ssh)
6. [Retirada del entorno gráfico](#6-retirada-del-entorno-gráfico)
7. [Operación diaria y transferencia de archivos](#7-operación-diaria-y-transferencia-de-archivos)
8. [Incidencias y diagnóstico](#8-incidencias-y-diagnóstico)
9. [Validación y repaso](#9-validación-y-repaso)
10. [Referencias oficiales](#10-referencias-oficiales)

## 1. Objetivos y requisitos

Desplegar la primera máquina Linux del laboratorio y conseguir una base administrable desde terminal. El servidor deberá proporcionar en fases posteriores servicios de red. Por ahora no necesitamos Nginx, DHCP propio, DNS propio ni un entorno gráfico.

Requisitos previos: [Fase 00 — Infraestructura](00-infraestructura.md), ISO Debian netinst verificada, KVM, SSD correctamente montado, almacenamiento y red libvirt disponibles.

| Parámetro | Configuración observada/seleccionada |
| --- | --- |
| Nombre de la VM en libvirt | SRV01 |
| Sistema invitado | Debian 13 (Trixie), amd64 |
| ISO usada | debian-13.8.0-amd64-netinst.iso |
| vCPU | 2 |
| Memoria | 2048 MiB (2 GiB) |
| Volumen existente | sysadmin-lab/srv01.qcow2 |
| Capacidad virtual | 25 GiB |
| Bus de disco | VirtIO |
| Red | default de libvirt, NAT |
| NIC | VirtIO |
| Particionado | LVM guiado, root ext4 y swap; /boot separado |
| Administración actual | Consola y SSH, sin escritorio |

**Convenciones:** los ejemplos de creación reproducen la configuración conocida, no son órdenes para volver a instalar la máquina. Los comandos de consulta se pueden utilizar sobre el laboratorio existente. Cada bloque indica dónde debe ejecutarse: host Ubuntu o VM Debian. Los marcadores `usuario`, `IP_DE_LA_VM` y rutas de archivo se sustituyen antes de ejecutar.

## 2. Definición de SRV01 con virt-install

### 2.1 Comprobaciones previas (host)

```bash
findmnt --mountpoint /srv/virtualization
sudo virsh -c qemu:///system pool-list --all
sudo virsh -c qemu:///system vol-list sysadmin-lab
sudo virsh -c qemu:///system vol-info --pool sysadmin-lab srv01.qcow2
sudo virsh -c qemu:///system net-list --all
sudo virsh -c qemu:///system list --all
virt-install --version
virt-install --osinfo list | grep -i debian
ls -lh /srv/virtualization/ISOS/debian-13.8.0-amd64-netinst.iso
```

Antes de crear una VM nueva, comprobar que el nombre aún no está registrado, que el volumen seleccionado está vacío o reservado para esa nueva VM y que el SSD realmente está montado. Si SRV01 ya existe, **no ejecutar el comando de creación ni volver a instalar Debian**: consultarlo y arrancarlo, si está apagado.

El perfil debian13 apareció en el listado osinfo del host. `--osinfo` informa al gestor del sistema que se pretende instalar; no sustituye al medio de instalación.

### 2.2 Crear la máquina (referencia para una instalación nueva)

Ejemplo reconstruido del procedimiento, con los parámetros conocidos. Usar únicamente con un volumen nuevo destinado a la instalación y tras las comprobaciones anteriores.

```bash
sudo virt-install \
  --connect qemu:///system \
  --virt-type kvm \
  --name SRV01 \
  --memory 2048 \
  --vcpus 2 \
  --osinfo debian13 \
  --disk vol=sysadmin-lab/srv01.qcow2,bus=virtio \
  --network network=default,model=virtio \
  --cdrom /srv/virtualization/ISOS/debian-13.8.0-amd64-netinst.iso \
  --graphics vnc,listen=127.0.0.1 \
  --noautoconsole --wait -1
```

| Opción | Por qué se utiliza |
| --- | --- |
| `--connect qemu:///system` | Registrar la VM en la instancia del sistema. |
| `--virt-type kvm` | Seleccionar aceleración KVM. |
| `--name SRV01` | Identificar el primer servidor del laboratorio. |
| `--memory 2048`, `--vcpus 2` | Asignación moderada de memoria y CPU. |
| `--osinfo debian13` | Perfil de SO conocido por la herramienta. |
| `--disk vol=...` | Reutilizar el volumen existente, no crear otro. VirtIO mejora la comunicación invitado/hipervisor. |
| `--network network=default,model=virtio` | Conectar una NIC virtual al NAT inicial. |
| `--cdrom ...` | Arrancar el medio de instalación verificado. |
| `--graphics vnc,listen=127.0.0.1` | Consola gráfica local del hipervisor; no expone VNC a la red exterior. |
| `--noautoconsole` | No abrir automáticamente el visor. |
| `--wait -1` | Esperar sin límite fijo a la instalación. |

Abrir otra sesión de terminal o virt-manager para acceder a la consola del instalador. Una consola virtual VNC proporciona pantalla/teclado de la VM y no requiere que Debian tenga instalado KDE u otro entorno de escritorio.

### 2.3 Alternativas

- **virt-manager:** cómodo para instalar y visualizar la consola; crea las definiciones de libvirt. Elegir el volumen existente solo si está destinado a la nueva VM.
- **virt-install:** permite describir decisiones y repetir una instalación en otro host.
- **Consola serie** (virt-install + configuración serie del instalador y huésped): alternativa para un host sin GUI. No asumir que `virsh console` mostrará el instalador o login si no se ha configurado la serie.
- **Imágenes cloud y cloud-init:** aprovisionamiento más rápido y automatizable; se estudiará cuando comprendamos la instalación manual.
- **tmux:** permite gestionar sesiones del host o del invitado por terminal; un proceso en tmux puede continuar al desconectar SSH mientras la sesión y la máquina permanezcan en ejecución.

### 2.4 Inspeccionar la VM existente

```bash
sudo virsh -c qemu:///system dominfo SRV01
sudo virsh -c qemu:///system domblklist SRV01 --details
sudo virsh -c qemu:///system domiflist SRV01
sudo virsh -c qemu:///system domstate SRV01
```

dominfo resume configuración y estado; domblklist comprueba los discos conectados; domiflist muestra las interfaces virtuales; domstate indica si está en ejecución o apagada. No publicar los identificadores MAC/UUID concretos.

## 3. Instalación de Debian y particionado LVM

### 3.1 Instalador netinst

Netinst incluye el entorno de instalación y descarga los paquetes necesarios desde repositorios. El procedimiento manual permite comprender usuarios, red, montaje y selección de software antes de automatizarlos.

Secuencia de referencia para nuevas instalaciones:

1. Arrancar la ISO desde la consola virtual y elegir el instalador.
2. Configurar idioma, teclado y ubicación coherentes con el usuario.
3. Obtener conectividad de la red virtual; el DHCP inicial es el de libvirt.
4. Definir nombre del equipo (SRV01) y cuentas propias. Usar credenciales únicas, no guardar contraseñas en Markdown.
5. Elegir únicamente el disco virtual destinado a Debian, identificable como VirtIO /dev/vda y unos 26.8 GB decimales en el instalador.
6. Particionar de acuerdo con el objetivo LVM descrito debajo. Revisar cuidadosamente el resumen antes de confirmar escritura.
7. Seleccionar repositorio y tareas de software.
8. Instalar el gestor de arranque en el disco **virtual** correspondiente, finalizar y arrancar desde el disco instalado.

No se dispone de cada selección exacta del instalador original; esta secuencia describe una reinstalación equivalente, no una captura de todos los menús históricos.

### 3.2 GB frente a GiB

El volumen de 25 GiB se mostraba como aproximadamente 26.8 GB decimales:

```text
1 GiB = 1 073 741 824 bytes
25 GiB = 26 843 545 600 bytes ≈ 26.84 GB
```

No había aparecido espacio extra. Son unidades diferentes. Por esto conviene anotar también la unidad al asignar disco y RAM.

### 3.3 ¿Qué es LVM?

LVM (Logical Volume Manager) permite administrar capacidad de bloques mediante capas lógicas sin vincular cada sistema de archivos directamente a una única partición fija. Se verá la ampliación con más detalle en la fase de almacenamiento.

```mermaid
flowchart TD
    A["QCOW2 — 25 GiB en el host"]
    B["/dev/vda — disco virtual"]
    C["/dev/vda1 — ext4 /boot (~1 GB)"]
    D["/dev/vda5 — LVM PV (~25.8 GB)"]
    E["VG SRV01-vg"]
    F["LV root (~24.4 GB) / ext4"]
    G["LV swap_1 (~1.4 GB) / swap"]
    A --> B
    B --> C
    B --> D --> E
    E --> F
    E --> G
```

El esquema representa el resumen de particionado observado en el instalador (cifras decimales aproximadas); comprobar el esquema real antes de administrar el almacenamiento.

| Capa | Significado |
| --- | --- |
| PV (Physical Volume) | Dispositivo de bloques inicializado para LVM, aquí una partición virtual. |
| VG (Volume Group) | Grupo que reúne la capacidad de uno o varios PV. |
| LV (Logical Volume) | Dispositivo lógico sobre el VG; puede contener un sistema de archivos o swap. |
| /boot | Contiene archivos de arranque, separado en el esquema observado. |
| / | Raíz del sistema de archivos del invitado. |
| swap | Espacio auxiliar para gestión de memoria virtual, no RAM física adicional. |

Se eligió particionado guiado usando LVM en lugar de particionado simple. Durante el reparto del VG, introducir `80` fue interpretado como 80 GB y excedió la capacidad de 25.8 GB. Para expresar porcentaje se debe incluir `%`; la opción max usa el espacio máximo disponible. En el resultado histórico se utilizó el espacio disponible completo.

Ventaja del diseño final: simplifica el uso inicial. Limitación: deja poco o ningún espacio libre en el VG, algo que distinguiremos del espacio libre dentro de / cuando ampliemos almacenamiento.

### 3.4 Verificación dentro de SRV01

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -h
sudo pvs
sudo vgs
sudo lvs
findmnt /
findmnt /boot
swapon --show
```

| Herramienta | Pregunta que responde |
| --- | --- |
| lsblk | ¿Qué discos, particiones y volúmenes lógicos ve el invitado? |
| df | ¿Qué capacidad libre tienen los sistemas de archivos montados? |
| pvs | ¿Qué dispositivos forman los volúmenes físicos de LVM? |
| vgs | ¿Cuánto espacio asignado y libre queda en el grupo? |
| lvs | ¿Qué volúmenes lógicos existen, cuánto ocupan? |
| findmnt | ¿Qué sistema de archivos está montado en una ruta? |
| swapon | ¿Qué espacio swap está activo? |

Estas son comprobaciones propuestas de consulta. No atribuirles resultados exactos si aún no se han registrado. El volumen físico del host, el QCOW2 y los LV del invitado son niveles diferentes; no formatear el SSD o modificar su tabla de particiones desde estos pasos.

**Alternativas:** particionado directo ext4 para una VM simple; LVM con espacio de reserva; separar /var, /srv y /home si las cargas y requisitos lo aconsejan; LVM cifrado para necesidades específicas de protección de datos, con diseño de claves y arranque. No hay un esquema universal.

### 3.5 Selección de software: servidor sin escritorio

Para futuras instalaciones, cuando tasksel ofrezca las tareas:

- Desmarcar Debian desktop environment y todos los escritorios (KDE, GNOME, Xfce, etc.).
- Seleccionar SSH server para administración remota.
- Mantener Standard system utilities para herramientas básicas habituales.
- No seleccionar otros roles aún.

En SRV01 se instaló KDE de forma involuntaria y no venía instalado el servidor SSH. Se corrigió después. No fue necesario repetir la instalación ni reformatear el disco.

## 4. Usuarios, privilegios y acceso por consola

Durante el primer acceso se confundió el nombre de usuario. La sesión de consola acabó funcionando, pero la cuenta ordinaria no disponía de sudo.

### 4.1 Conceptos

- **root:** cuenta administrativa con UID 0. Evitar trabajar habitualmente como root; limitar las operaciones privilegiadas a lo necesario.
- **sudo:** ejecuta comandos con otro usuario (normalmente root) si la política lo autoriza; no es equivalente a iniciar sesión como root.
- **su -:** abre una sesión de login de la cuenta indicada (por defecto root), si se dispone de sus credenciales legítimas.
- **/etc/sudoers:** política de sudo. Si se requiere editarla, usar visudo, que valida sintaxis; preferir los grupos de administración previstos por Debian.
- Las pertenencias a grupos que se incorporan después de iniciar sesión no siempre aparecen hasta el siguiente login.

### 4.2 Diagnóstico (invitado)

```bash
whoami
id
getent group sudo
sudo -l
```

`whoami` muestra el usuario efectivo. `id` muestra sus UID, GID y grupos. `sudo -l` consulta sus permisos. Un nombre de usuario correcto no demuestra que la contraseña o los privilegios de sudo sean correctos.

### 4.3 Configuración autorizada si falta sudo (procedimiento de referencia)

Solo en el propio servidor, si se dispone de las credenciales de administrador de root, desde la consola:

```bash
su -
apt update
apt install sudo
adduser usuario sudo
exit
```

Sustituir usuario por la cuenta administradora real. Cerrar sesión y volver a entrar, comprobar `id` y `sudo -l`. No añadir usuarios ordinarios al grupo sudo sin una necesidad de administración; no guardar contraseñas ni modificar permisos para eludir controles.

En futuras instalaciones de Debian, el comportamiento de creación de root y de autorización de sudo depende de las opciones elegidas para las cuentas. Revisar explícitamente la política y conservar acceso administrativo legítimo.

## 5. Administración remota mediante SSH

### 5.1 Arquitectura cliente-servidor

```mermaid
flowchart LR
    H["Host Ubuntu / cliente ssh"]
    N["Red NAT libvirt / virbr0"]
    V["SRV01 Debian / servidor sshd"]
    H -->|"Conexión TCP (puerto habitual 22)"| N --> V
```

SSH proporciona una sesión remota cifrada y autenticada. El cliente `ssh` inicia la conexión; el servidor OpenSSH mantiene el servicio que la recibe (sshd). No confundir SSH con `ss`, la herramienta que consulta sockets.

### 5.2 Instalar y verificar (invitado)

Si OpenSSH Server todavía no está instalado en una VM nueva:

```bash
sudo apt update
sudo apt install openssh-server
systemctl status ssh --no-pager -l
systemctl is-active ssh
systemctl is-enabled ssh
ip -br addr
ip route
sudo ss -ltnp
```

Si la unidad ssh.service existe pero no está habilitada o activa, y se desea acceso al propio lab:

```bash
sudo systemctl enable --now ssh
```

Verificar nuevamente después. Algunos sistemas pueden utilizar activación por socket (`ssh.socket`); comprobar las unidades presentes antes de cambiar configuración de puertos o arranque. Un servicio activo no demuestra por sí solo que desde otro equipo se llegue al socket.

| Comando | Interpretación |
| --- | --- |
| systemctl status ssh | Resumen, PID y últimos mensajes de la unidad. |
| systemctl is-active ssh | Estado operativo actual. |
| systemctl is-enabled ssh | Información sobre arranque o mecanismo de activación. |
| ip -br addr | Dirección de interfaces, útil para localizar el servidor. |
| ip route | Ruta por defecto y rutas a redes. |
| ss -ltnp | Sockets TCP que escuchan; -l listening, -t TCP, -n numérico, -p proceso. |

### 5.3 Conectar desde el host

Usar la dirección de la VM (no la IP del host ni la puerta de enlace virbr0). Consultarla en el invitado. También se puede comprobar la concesión del DHCP de libvirt en el host:

```bash
sudo virsh -c qemu:///system net-dhcp-leases default
```

La siguiente orden se ejecuta en el host:

```bash
ssh usuario@IP_DE_LA_VM
```

En una conexión nueva, SSH puede pedir confirmar la huella de clave del host. Compararla con la huella de la clave pública correspondiente obtenida desde la consola fiable de SRV01 antes de aceptarla. Si muestra un cambio inesperado de clave en una conexión posterior, detenerse y revisar si se reinstaló la VM, cambió la IP o existe otro problema; no borrar known_hosts como primera respuesta.

Una vez autenticado, comprobar:

```bash
whoami
hostname
cat /etc/os-release
```

Estos tres comandos se ejecutan **ya en la sesión remota**, no en el host físico. El usuario confirmó que puede acceder por SSH. No se publica la IP dinámica ni el nombre de la cuenta. No es necesario abrir puertos en el router de casa, ni exponer el servidor a Internet para este laboratorio.

La configuración detallada de claves, ssh-agent, autenticación, permisos y tmux se estudiará en la fase 04; conservar la consola del hipervisor como alternativa antes de cambiar ajustes de acceso.

## 6. Retirada del entorno gráfico

### 6.1 Por qué

Un servidor no necesita un escritorio para proporcionar SSH, servicios web o almacenamiento. El entorno de escritorio añade procesos, paquetes, consumo de recursos y mantenimiento. Sigue siendo perfectamente válido usar una consola gráfica del hipervisor cuando haya que diagnosticar el arranque.

Se detectaron KDE Plasma, SDDM y X.Org. El usuario confirmó posteriormente que el entorno de escritorio fue eliminado y que el servidor funciona sin él.

### 6.2 Inspección y simulación (invitado)

Antes de cambiar paquetes, mantener acceso por SSH y consola del hipervisor.

```bash
systemctl get-default
systemctl status display-manager --no-pager
dpkg -l | grep -E '^ii.*(kde-standard|kde-plasma-desktop|plasma-desktop|plasma-workspace|sddm|xserver-xorg)'
apt-mark showmanual | grep -E '^(task-desktop|task-kde-desktop|kde-|plasma-|sddm|xorg|xserver-xorg)'
systemctl is-active NetworkManager networking systemd-networkd
```

- `dpkg -l` lista el estado de paquetes conocidos: ii indica instalado. Un grep sin coincidencias significa que no encontró ese patrón, no que todos los paquetes gráficos hayan desaparecido.
- `apt-mark showmanual` enumera paquetes marcados como manuales, no todos los instalados.
- Los metapaquetes agrupan dependencias y retirar únicamente el metapaquete no implica que todos sus componentes desaparezcan.
- En la inspección histórica se vio NetworkManager y networking activos, systemd-networkd inactivo. No cambiar de gestor de red solo por eliminar el escritorio.

### 6.3 Alternativa sin desinstalar: arranque en modo texto

```bash
systemctl get-default
sudo systemctl set-default multi-user.target
systemctl get-default
```

En un sistema con systemd, `multi-user.target` representa el objetivo habitual multiusuario sin arranque gráfico; `graphical.target` incluye el objetivo gráfico. `set-default` cambia qué objetivo se inicia de forma predeterminada en el próximo arranque; **no elimina ningún paquete**. No usar isolate desde una sesión remota sin evaluar qué unidades dejarían de funcionar. Mantener acceso a consola antes de reiniciar.

### 6.4 Desinstalación controlada mediante APT

Este fue el procedimiento de razonamiento. Las simulaciones **no** eliminan paquetes.

```bash
sudo apt-get -s --purge --autoremove remove task-desktop task-kde-desktop
```

La simulación inicial no retiraba todo Plasma. Se amplió a los componentes gráficos instalados:

```bash
sudo apt-get -s --purge --autoremove remove \
  task-desktop task-kde-desktop kde-standard kde-plasma-desktop \
  plasma-desktop plasma-workspace sddm xserver-xorg xserver-xorg-core
```

- `-s`: simulación.
- `remove`: elimina paquetes indicados.
- `--purge`: también solicita eliminar sus archivos de configuración gestionados por APT (no elimina necesariamente archivos personales).
- `--autoremove`: incluye dependencias automáticas que ya no se necesitan.

En una simulación se propuso retirar un número elevado de paquetes. Revisar el listado completo y abortar si afecta a componentes necesarios: OpenSSH Server, sudo, red en uso, kernel, arranque, LVM u otras herramientas requeridas.

Si un paquete instalado que necesitamos figura como automático, se puede conservar marcándolo como manual: por ejemplo, tras comprobar que los paquetes de este invitado existen y son necesarios, `sudo apt-mark manual openssh-server sudo lvm2`. Verificar las herramientas de red y otras dependencias importantes de la misma manera. Repetir la simulación.

**No aplicar una purga de una lista copiada de otro equipo.** Solo si la simulación se ha revisado, hay acceso de recuperación y se ha decidido realizar el cambio, se ejecutaría el comando específico para ese sistema retirando -s; leer la confirmación de APT sin usar aceptación automática. El usuario confirmó la retirada de KDE, pero no se dispone del registro exacto de paquetes eliminados ni del comando final ejecutado. Para reconstruirlo, consultar los logs privados de APT, no asumir que la simulación coincide con la ejecución.

```bash
systemctl get-default
systemctl --failed
systemctl is-active ssh
ip -br addr
dpkg -l | grep -E '^ii.*(kde-plasma-desktop|plasma-desktop|plasma-workspace|sddm|xserver-xorg)'
```

Comprobar el próximo arranque de forma controlada, sin reiniciar durante una tarea importante. Si falla SSH, usar la consola del hipervisor para revisar red, estado y logs en lugar de volver a instalar todo.

## 7. Operación diaria y transferencia de archivos

### 7.1 Localizar y arrancar SRV01 desde el host

```bash
findmnt --mountpoint /srv/virtualization
sudo virsh -c qemu:///system pool-list --all
sudo virsh -c qemu:///system list --all
```

Si el SSD está correctamente montado, el disco disponible y la VM está apagada, arrancar con:

```bash
sudo virsh -c qemu:///system start SRV01
sudo virsh -c qemu:///system domstate SRV01
```

Cuando termine el arranque, conectar por SSH. Para detenerla de forma normal, desde el invitado usar `sudo systemctl poweroff` o desde el host solicitar `sudo virsh -c qemu:///system shutdown SRV01`. Esperar a que `domstate` informe de que está apagada antes de desmontar el almacenamiento; shutdown es una solicitud de apagado, no una garantía instantánea. Evitar virsh destroy, que equivale a cortar la alimentación y puede causar pérdida de datos.

Si no aparece en list --all, comprobar primero URI y host; la VM puede estar registrada únicamente en el otro host. La definición XML y las redes/pools deben recuperarse según [Fase 00: copias y portabilidad](00-infraestructura.md#9-copias-portabilidad-y-recuperación), sin crear un disco nuevo.

### 7.2 Copiar un archivo desde VM a host

Desde una terminal del **host**, usando la cuenta legítima de SRV01:

```bash
scp usuario@IP_DE_LA_VM:/ruta/archivo ./archivo
```

Origen antes que destino. El colon después de la dirección indica una ruta remota; `./archivo` es el destino local. Para copiar en dirección contraria, invertir origen y destino:

```bash
scp ./archivo usuario@IP_DE_LA_VM:/ruta/de/destino/
```

Si se usan rutas con espacios, entrecomillarlas apropiadamente. Utilizar solo archivos a los que la cuenta tenga acceso; no hacer archivos sensibles legibles por todos para conseguir copiarlos.

Alternativas: SFTP para una sesión interactiva de transferencia, rsync sobre SSH para sincronizar cambios y virt-manager para la consola (no para sustituir un mecanismo de copia). Si la IP cambia por DHCP, identificarla de nuevo; más adelante compararemos direcciones estáticas y reservas.

### 7.3 Múltiples sesiones

Podemos abrir dos terminales SSH para consultar logs en una y ejecutar comandos de administración en otra. tmux permite organizar ventanas y paneles dentro del invitado y desacoplar la terminal de una conexión SSH. No confundir la permanencia de una sesión tmux con que el servidor continúe funcionando después de apagarse. La instalación y uso detallado de tmux serán parte de la fase 04.

## 8. Incidencias y diagnóstico

| Síntoma | Cómo razonar | Resolución/estado |
| --- | --- | --- |
| 80 GB is too big en particionado LVM | El instalador esperaba una cantidad o porcentaje y 80 sin % representó GB. | Usar una cantidad válida; se eligió el espacio disponible. |
| Login incorrecto pese a creer que el usuario era correcto | Revisar cuenta, teclado y credenciales legítimas; evitar asumir un fallo del disco. | Acceso por consola conseguido posteriormente. |
| Usuario no pertenece a sudoers | Distinguir login válido de autorización para administrar. | Se utilizó acceso administrativo legítimo; trabajar con cuenta ordinaria para lo habitual. |
| Unit ss.service / ssh.service could not be found | ss no es el servicio SSH; ssh.service no existía aún al intentar consultarlo. | Instalar openssh-server y verificar la unidad correcta. SSH desde host confirmado. |
| KDE instalado involuntariamente (INC-006) | Revisar selección tasksel, paquetes, servicios y simulaciones. | El escritorio fue eliminado; confirmado funcionamiento sin DE y SSH. |
| Duda sobre recuperación del equipo físico | El invitado reside en QCOW2, pero libvirt mantiene definiciones locales. | Procedimiento de exportación en fase 00; falta validar copia y restauración. |

No hay confirmación de todas las salidas o de cada comando final ejecutado. Se documenta lo efectivamente observado y las comprobaciones recomendadas. Véase [registro de incidencias](../troubleshooting/README.md).

## 9. Validación y repaso

### Criterios operativos cumplidos

- [x] Debian 13 instalado en SRV01.
- [x] Disco virtual configurado mediante LVM guiado.
- [x] Login local funcional.
- [x] OpenSSH Server instalado y acceso remoto desde el host confirmado.
- [x] Retirada del escritorio y trabajo por consola confirmados el 16/12/2026.

### Seguimiento sin cerrar todavía

- [x] Registrar `systemctl get-default`: `multi-user.target`.
- [x] Revisar `systemctl --failed`: ninguna unidad fallida en la comprobación.
- [ ] Confirmar una conexión SSH desde el host tras un arranque. Se observó un tiempo de actividad muy breve en la revisión, pero no se identificó si la comprobación se realizó desde consola o SSH.
- [ ] Exportar las definiciones de libvirt y validar una copia independiente y restauración.

La fase está completada operacionalmente; estas comprobaciones permanecen visibles y el inicio de la fase 02 no las elimina.

### Preguntas de comprensión

1. ¿Por qué una ISO netinst y un servidor sin escritorio son elecciones adecuadas para este laboratorio?
2. ¿Por qué el invitado ve /dev/vda y no directamente /dev/sda del host?
3. ¿Por qué 25 GiB y 26.8 GB describen el mismo tamaño aproximado?
4. ¿Qué diferencia hay entre PV, VG y LV? ¿Qué distingue el espacio de VG del espacio libre en /?
5. ¿Por qué se recomienda administrar por sudo en vez de utilizar root habitualmente?
6. ¿Qué diferencia hay entre SSH Client, SSH Server y ss?
7. ¿Qué prueba distingue que un servicio esté activo de que un cliente pueda alcanzarlo?
8. ¿Por qué cambiar graphical.target a multi-user.target no desinstala KDE?
9. ¿Por qué hay que simular la retirada de paquetes y conservar una consola de emergencia?
10. ¿Qué perdemos al reinstalar el host conservando solamente el QCOW2?

**Siguiente fase:** [02 — Fundamentos de administración Linux](02-fundamentos-linux.md).

## 10. Referencias oficiales

- [Debian 13: guía de instalación amd64](https://www.debian.org/releases/trixie/amd64/)
- [Debian: selección de tareas del instalador](https://www.debian.org/releases/trixie/amd64/apbs04.es.html)
- [Manual de virt-install](https://manpages.debian.org/trixie/virt-install/virt-install.1.en.html)
- [libvirt: manual de virsh](https://libvirt.org/manpages/virsh.html)
- [Manuales Debian: APT](https://manpages.debian.org/trixie/apt/apt-get.8.en.html) y [apt-mark](https://manpages.debian.org/trixie/apt/apt-mark.8.en.html)
- Manuales locales: `man lvm`, `man pvs`, `man vgs`, `man lvs`, `man sudo`, `man systemctl`, `man ssh`, `man sshd`, `man scp`, `man sftp`.
