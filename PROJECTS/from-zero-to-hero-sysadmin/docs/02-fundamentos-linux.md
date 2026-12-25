# Fase 02 — Fundamentos de administración Linux

**Estado:** en curso. Inventario básico del sistema y recursos, jerarquía FHS y navegación completados. SRV01 funciona sin escritorio y con acceso SSH confirmado previamente; su reconexión por SSH tras un arranque y la copia independiente aún quedan como seguimiento.

## Objetivos

- Distinguir kernel, espacio de usuario, shell y sistema de archivos.
- Comprender FHS, rutas, enlaces, propietarios y permisos.
- Interpretar PID, PPID, procesos, señales y servicios.
- Comprender paquetes, repositorios y dependencias.
- Consultar logs y recursos del sistema antes de realizar cambios.

## Práctica prevista

Una actividad corta y verificable por sesión: inventario del servidor; navegación y ficheros; usuarios/grupos/permisos; procesos; paquetes y logs. Trabajar con archivos de prueba, sin cambiar permisos globales ni borrar datos reales.

## Sesión 01 — Identificar el sistema

Ejecutar dentro de SRV01, mediante SSH o en su consola. Estos comandos solo consultan información:

```bash
cat /etc/os-release
uname -r
uptime
systemctl get-default
systemctl --failed
```

- `/etc/os-release`: identifica la distribución y su versión, mientras que `uname -r` identifica la versión del kernel en ejecución.
- `uptime`: muestra tiempo de actividad y carga media; no equivale al porcentaje de CPU.
- `systemctl get-default`: indica el objetivo de arranque predeterminado; `multi-user.target` es habitual en un servidor sin escritorio.
- `systemctl --failed`: consulta las unidades fallidas del gestor systemd; una lista sin fallos no garantiza por sí sola el funcionamiento de todos los servicios.

### Resultados observados (resumen anonimizado)

| Comando | Resultado | Interpretación |
| --- | --- | --- |
| `cat /etc/os-release` | Debian GNU/Linux 13 (Trixie) | Distribución instalada. |
| `uname -r` | Serie de kernel Linux 6.12, amd64 | Núcleo en ejecución; no equivale a la versión de Debian. Se omite la revisión exacta. |
| `uptime` | Arranque muy reciente; carga media 0.00 / 0.00 / 0.00 | No se observó carga significativa en ese instante. No es un porcentaje de CPU. |
| `systemctl get-default` | `multi-user.target` | Objetivo de arranque predeterminado sin escritorio gráfico. |
| `systemctl --failed` | 0 unidades fallidas | No había unidades en estado fallido en ese instante; no prueba por sí solo la disponibilidad de todos los servicios. |

**Conclusión:** inventario básico completado. Se verificaron el objetivo de arranque y la ausencia de unidades fallidas de la fase 01. Sigue pendiente confirmar SSH tras el arranque y una copia independiente.

Preguntas: ¿qué diferencia hay entre Debian y el kernel Linux? ¿Qué diferencia hay entre un servicio inactivo y uno fallido?

## Sesión 02 — Inventario de recursos

### Objetivo

Comprender qué recursos presenta el hipervisor al invitado y distinguir la memoria, los dispositivos de bloque y la capacidad del sistema de archivos. Ejecutar dentro de la VM, sin modificar nada.

```bash
nproc
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -h /
```

Durante la práctica se ejecutó df -h sin restringirlo a la raíz; ambas variantes sirven para consultar el uso, pero df -h / responde concretamente por el sistema de archivos raíz.

| Comando | Finalidad |
| --- | --- |
| nproc | Número de procesadores lógicos disponibles para el proceso. |
| free -h | Estado de RAM y swap, con unidades legibles. |
| lsblk | Jerarquía de dispositivos de bloque, particiones, volúmenes lógicos, formatos y puntos de montaje. |
| df -h / | Capacidad y ocupación del sistema de archivos que contiene la raíz. |

### Resultados (valores aproximados de la VM de prácticas)

| Recurso | Resultado | Interpretación |
| --- | --- | --- |
| CPU | 2 procesadores lógicos | Coincide con las 2 vCPU asignadas. |
| RAM | 1,9 GiB visibles; aproximadamente 301 MiB usados; 1,6 GiB disponibles | Memoria disponible suficiente para las tareas básicas en el instante de la prueba. |
| Swap | 1,3 GiB; 0 B usados | Espacio auxiliar disponible, sin uso durante la comprobación. |
| Disco virtual | 25 GiB | Capacidad que ve Debian, no el tamaño del archivo QCOW2 en el host. |
| Partición /boot | Aproximadamente 976 MiB; ext4 | Partición separada de arranque. |
| PV de LVM | Aproximadamente 24 GiB | Sustenta el grupo de volúmenes. |
| LV raíz / | 22,7 GiB (lsblk), ext4 | Dispositivo lógico que alberga la raíz. |
| LV swap | 1,3 GiB | Volumen lógico utilizado para swap. |
| Sistema de archivos raíz | 23 GiB según df; 4,5 GiB usados; 17 GiB disponibles; 22 % de ocupación | df redondea las unidades y reporta el sistema de archivos, no la capacidad del dispositivo bruto. |

### Interpretación y comprobación de conceptos

- La diferencia entre los 2 GiB asignados y los 1,9 GiB visibles es normal: parte de la memoria puede estar reservada para el sistema y los valores son redondeados.
- **free** es memoria libre en ese instante; **available** estima memoria que podría utilizarse para nuevas aplicaciones sin recurrir a swap, teniendo en cuenta parte de la caché recuperable. No es simplemente la memoria total menos la usada en cualquier circunstancia.
- El usuario distinguió correctamente que **lsblk** muestra los dispositivos y **df** muestra sistemas de archivos. Sus cifras no tienen por qué coincidir: representan capas diferentes y pueden incluir redondeos, metadatos y reservas del sistema de archivos.
- El esquema confirma el particionado LVM seleccionado en la fase 01. Para comprobar espacio libre en el VG, usar vgs, no df.
- Los valores de CPU, RAM y disco son una fotografía del momento de consulta, no una prueba de capacidad bajo carga.

### Alternativas

- `lscpu` proporciona más información de CPU que nproc.
- `cat /proc/meminfo` ofrece un inventario más detallado de memoria.
- `findmnt /` identifica el origen y tipo del sistema de archivos raíz.
- `du -h` permite estudiar el espacio ocupado por ficheros/directorios, frente a df que consulta el sistema de archivos completo.

**Estado:** sesión completada; resultados técnicos resumidos y anonimizados, sin publicar capturas originales.

## Sesión 03 — Jerarquía de directorios (FHS)

### Objetivo

Comprender cómo se organiza un sistema Linux para localizar configuraciones, aplicaciones, datos de servicios, logs y dispositivos. FHS describe convenciones de organización; no obliga a que toda aplicación almacene sus datos en el mismo sitio.

### Conceptos

| Ruta | Función |
| --- | --- |
| / | Raíz de toda la jerarquía visible; los demás sistemas de archivos se incorporan mediante montajes. |
| /root | Directorio personal de la cuenta root; no es la raíz del sistema. |
| /home | Directorios personales de usuarios ordinarios. |
| /etc | Configuración del equipo y de muchos servicios, por ejemplo /etc/fstab o /etc/ssh. |
| /var | Datos que cambian durante la operación (logs en /var/log, colas, cachés y estado persistente en /var/lib). |
| /srv | Datos de los servicios proporcionados por el sistema. En el host se eligió /srv/virtualization como ubicación administrada y estable del laboratorio; no es una ruta obligatoria para libvirt. |
| /tmp | Archivos temporales; pueden ser eliminados según la política del sistema. No almacenar allí información que deba persistir. |
| /usr | Programas, bibliotecas y otros recursos del sistema instalados. |
| /boot | Archivos necesarios para el arranque. |
| /dev | Nodos que representan dispositivos, incluidos discos virtuales. |
| /proc y /sys | Interfaces de sistemas de archivos virtuales para consultar procesos, kernel y dispositivos. |
| /run | Estado de ejecución, por lo general volátil. |
| /mnt y /media | Ubicaciones habituales de montajes temporales y medios removibles, respectivamente. |

### Práctica (invitado)

```bash
pwd
ls /
ls -ld / /root /home /etc /var /srv /tmp /usr
cd /etc
pwd
cd ..
pwd
cd ~
pwd
```

- pwd informa de la ubicación actual; ls / muestra las entradas de la raíz.
- ls -ld consulta la entrada del directorio en sí, no sus contenidos. Con -l informa de tipo, permisos, propietario, grupo y otros metadatos.
- Una ruta absoluta empieza en /, y una relativa se interpreta desde el directorio actual. El componente . se refiere al propio directorio, .. al padre y ~ se expande en la shell al directorio personal del usuario.

### Resultados observados (anonimizados)

El listado de la raíz de Debian incluyó las rutas esperadas: bin, boot, dev, etc, home, lib, lib64, lost+found, media, mnt, opt, proc, root, run, sbin, srv, sys, tmp, usr y var, además de entradas relacionadas con el kernel y el initramfs. La prueba de navegación confirmó que cd /etc lleva a /etc, cd .. vuelve a / y cd ~ lleva al directorio personal; se omite el nombre concreto de la cuenta.

| Directorios consultados | Modo simbólico observado | Modo octal | Interpretación |
| --- | --- | --- | --- |
| /, /etc, /home, /srv, /usr, /var | drwxr-xr-x | 755 | Propietario con lectura, escritura y acceso; grupo y otros con lectura y acceso. |
| /root | drwx------ | 700 | Acceso reservado al propietario según sus permisos ordinarios. |
| /tmp | drwxrwxrwt | 1777 | Lectura, escritura y acceso para todos, con sticky bit que limita la eliminación o renombrado de entradas por otros usuarios. |

Los directorios consultados pertenecían a root:root. El primer carácter d indica directorio; los permisos se estudiarán en la sesión siguiente. No se modificaron archivos del sistema ni permisos.

### Revisión de comprensión

1. Correcto: / es la raíz de la jerarquía; /root es el directorio personal de root.
2. Los logs suelen consultarse en /var/log y la configuración en /etc. Responder únicamente /var identifica la parte de los registros, no la de la configuración. Algunos servicios registran en el journal de systemd.
3. Correcto: /tmp no garantiza persistencia. /srv está destinado a datos de servicios; se eligió una ruta estable bajo /srv en el host para organizar el laboratorio, con el montaje persistente configurado en la fase 00.

**Alternativa de consulta:** man 7 hier. Referencias: [FHS 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html) y [hier(7), Debian](https://manpages.debian.org/trixie/manpages/hier.7.en.html).

**Estado:** sesión completada.

## Sesión 04 — Permisos y propietarios (en curso)

### Práctica inicial: interpretar y cambiar permisos de archivos propios

Crear un directorio de prueba dentro del directorio personal, sin sudo. Si el directorio y el archivo ya existen, elegir nombres nuevos para no modificar trabajo anterior.

```bash
mkdir -p ~/sysadmin-lab/permisos
cd ~/sysadmin-lab/permisos
touch practica.txt
ls -ld .
ls -l practica.txt
chmod 640 practica.txt
ls -l practica.txt
stat -c '%A %a %n' practica.txt
```

Observar antes y después, distinguir propietario, grupo y otros y explicar los valores numéricos 4 (lectura), 2 (escritura), 1 (ejecución). En directorios, ejecución permite atravesar la ruta; no cambiar permisos de directorios del sistema. Resultados pendientes.

## Alternativas a comparar

Bash y otras shells; nano, vim o editor remoto; ps/top/htop; lectura manual de logs frente a journalctl; terminales múltiples frente a tmux (fase 04).

## Evidencias de cierre

- [ ] Explicar las salidas de las herramientas básicas.
- [ ] Diseñar permisos mínimos para un directorio de prueba.
- [ ] Identificar relaciones padre/hijo y observar un proceso de prueba.
- [ ] Localizar información útil de un servicio propio.
- [ ] Registrar dudas, errores, correcciones y comandos realmente usados.

Referencias a incorporar conforme avancemos.
