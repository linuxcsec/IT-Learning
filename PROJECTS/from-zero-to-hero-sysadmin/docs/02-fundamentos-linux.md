# Fase 02 — Fundamentos de administración Linux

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

## Sesión 04 — Permisos y propietarios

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

Observar antes y después, distinguir propietario, grupo y otros y explicar los valores numéricos 4 (lectura), 2 (escritura), 1 (ejecución). En directorios, ejecución permite atravesar la ruta; no cambiar permisos de directorios del sistema.

### Permisos básicos y propiedad: correcciones de comprensión

El usuario interpretó correctamente 640: el propietario puede leer y escribir; el grupo tiene solo lectura; otros no tienen permisos. Con 644, un usuario ordinario que pueda atravesar el directorio podrá leer un archivo de root, aunque no modificar su contenido mediante los permisos ordinarios.

Permisos en un directorio: r permite listar nombres, x atravesar la ruta y w (normalmente junto con x) crear, renombrar o eliminar entradas. Los permisos de un archivo se comprueban además de los de sus directorios padre. /root tiene 700 para proteger el directorio personal del administrador; no significa que todos los archivos del sistema pertenezcan a root o tengan 700. Por ejemplo, /etc pertenece a root y presenta 755.

El propietario de un archivo nuevo suele ser el usuario efectivo del proceso que lo crea. El grupo normalmente proviene del grupo efectivo, con excepciones como los directorios SGID. chmod modifica permisos; chown modifica la propiedad y puede modificar el grupo; chgrp modifica el grupo.

### Sticky bit: 1777

La sesión FHS mostró /tmp como drwxrwxrwt (1777). El sticky bit limita la eliminación o renombrado de entradas en directorios compartidos a su propietario, al propietario del directorio o a usuarios con los privilegios correspondientes. No impide escribir en un archivo si este permite escritura. El usuario entendió que 1777 permite el uso compartido sin eliminación indiscriminada; 700 impediría el uso por otros usuarios ordinarios.

### SGID en directorios compartidos

SGID hace que los nuevos archivos creados bajo un directorio hereden su grupo propietario; los nuevos subdirectorios también suelen heredar el bit SGID. No transmite automáticamente todos los permisos ni modifica los archivos existentes. La ventaja en un servicio de archivos es mantener una propiedad de grupo coherente.

En el laboratorio propio, dentro del directorio de prácticas:

```bash
mkdir compartido
chmod 2770 compartido
ls -ld compartido
touch compartido/informe.txt
ls -l compartido/
```

Resultados observados, sin nombres de cuentas ni marcas temporales:

| Elemento | Permisos simbólicos | Octal |
| --- | --- | --- |
| compartido | drwxrws--- | 2770 |
| informe.txt | -rw-rw-r-- | 664 |

El archivo tenía el mismo grupo que el directorio. Como también coincidía con el grupo habitual de la cuenta, la práctica no prueba por sí sola la herencia frente a un grupo distinto; sí confirma el bit SGID y la propiedad resultante. En 664, el grupo puede escribir en el archivo, pero otros usuarios no pueden atravesar el directorio 2770 por la autorización ordinaria, aunque el archivo tenga lectura para otros. Los permisos iniciales de un archivo nuevo dependen de la aplicación, la umask y, cuando corresponda, ACL predeterminadas.

El usuario efectuó chmod 770 y chmod g+s en el directorio. **Matiz de GNU chmod:** el modo numérico 770 puede preservar el SGID existente en un directorio. No se comprobó el modo del directorio entre ambas operaciones; listar los archivos interiores no muestra el modo del directorio. Para demostrar la diferencia, consultar el directorio tras retirar el bit explícitamente y restaurarlo:

```bash
chmod g-s compartido
stat -c '%A %a %n' compartido
chmod g+s compartido
stat -c '%A %a %n' compartido
```

Resultado esperado: 770 y 2770, respectivamente. No cambiar permisos de directorios del sistema.

Fuente: [chmod(1), manual de Debian](https://manpages.debian.org/trixie/coreutils/chmod.1.en.html).

### SUID

¿Cómo puede una cuenta ordinaria cambiar su propia contraseña sin tener permiso para editar directamente la base de credenciales del sistema?

En Linux, al ejecutar un binario con SUID (Set User ID, valor octal 4000), el proceso normalmente adopta como UID efectivo el del propietario del ejecutable. El UID real sigue identificando al usuario que lo inició en esta práctica. La shell desde la que se lanzó conserva su identidad. El sistema puede impedir el cambio de identidad, por ejemplo, en un montaje con la opción `nosuid`.

Un ejemplo habitual es `/usr/bin/passwd`. Cuando pertenece a root y se aplica SUID, el programa puede realizar operaciones privilegiadas. La lógica de passwd y la política de autenticación controlan qué cambios están permitidos. Un usuario ordinario solo puede cambiar su propia contraseña.

#### Práctica de lectura en SRV01

Desde la cuenta normal, consultar los metadatos de dos ejecutables. Estos comandos no ejecutan passwd ni modifican permisos.

```bash
stat -c '%A %a %U %n' /usr/bin/passwd /usr/bin/ls
```

Como alternativa, usar `ls -l /usr/bin/passwd /usr/bin/ls`. Con stat se ven juntos el modo simbólico, el octal, el propietario y la ruta.

| Ejemplo orientativo | Modo | Interpretación |
| --- | --- | --- |
| `-rwsr-xr-x` | 4755 | La s en el bloque del propietario indica SUID y ejecución para el propietario. |
| `-rwxr-xr-x` | 755 | El binario tiene permiso de ejecución y carece de SUID. |
| `drwxrws---` | 2770 | La s en el bloque del grupo indica SGID. En el directorio de prácticas determina el grupo de las nuevas entradas. |

Identificar qué ejecutable tiene SUID y explicar por qué dos binarios del mismo propietario pueden ejecutarse con identidades efectivas distintas. No modificar los binarios.

Referencias de Debian: [execve(2)](https://manpages.debian.org/trixie/manpages-dev/execve.2.en.html), [passwd(1)](https://manpages.debian.org/trixie/passwd/passwd.1.en.html) y [credentials(7)](https://manpages.debian.org/trixie/manpages/credentials.7.en.html).

#### Repaso de identidad efectiva

Si un binario con modo `4755` pertenece a la cuenta ficticia `contabilidad` y el sistema aplica SUID, su proceso adquiere el UID efectivo de esa cuenta. El usuario real sigue siendo quien lo lanzó. El bit SUID por sí solo no concede privilegios de root.

### umask y permisos iniciales

¿Por qué apareció `informe.txt` con modo `664` dentro de un directorio con SGID? El SGID de ese directorio explica qué grupo reciben las nuevas entradas. Para entender su modo inicial hay que examinar los permisos que pidió el programa al crear cada entrada y qué permisos descartó la máscara del proceso.

En ausencia de una ACL predeterminada en el directorio padre, la máscara elimina los bits que tenga marcados de los permisos solicitados. Solo puede quitar permisos. El cálculo es una operación sobre bits (`modo solicitado & ~umask`). Los archivos existentes conservan su modo al cambiar la máscara.

| Creación habitual | Permisos solicitados | Máscara de ejemplo | Resultado |
| --- | --- | --- | --- |
| Archivo nuevo con `touch` | `666` | `0002` | `664` (rw-rw-r--) |
| Directorio nuevo con `mkdir` | `777` | `0002` | `775` (rwxrwxr-x), sin contar bits especiales |

El último 2 de la máscara retira la escritura a otros. El modo observado en el archivo es compatible con esa máscara, pero no permite reconstruirla con certeza.

#### Práctica de consulta en la VM

```bash
umask
umask -S
stat -c '%A %a %n' ~/sysadmin-lab/permisos/compartido/informe.txt
```

La primera consulta muestra la máscara de la shell actual en octal. La segunda muestra los permisos que deja pasar en formato simbólico. La última consulta comprueba el modo actual del archivo. Ninguna cambia los permisos.

Referencia de Debian [umask(2)](https://manpages.debian.org/trixie/manpages-dev/umask.2.en.html).

#### Ejemplos de máscaras de creación

En un directorio sin ACL predeterminada, con los modos habituales de creación, se obtienen estos permisos.

| Máscara | Archivo nuevo solicitado con `666` | Directorio nuevo solicitado con `777` |
| --- | --- | --- |
| `0022` | `644` (rw-r--r--) | `755` (rwxr-xr-x) |
| `0077` | `600` (rw-------) | `700` (rwx------) |

La máscara `0077` excluye los permisos de grupo y otros en las nuevas creaciones. Los archivos que ya existían conservan sus permisos. Estos ejemplos ilustran la regla y no presuponen qué máscara utiliza la sesión de SRV01.

#### Práctica de cierre de umask en SRV01

El objetivo es reproducir el modo `664` observado en `informe.txt` y comprobar si el mismo archivo cambia al ajustar la máscara. Ejecutar el bloque completo con Bash, sin sudo. El directorio de prueba debe ser nuevo para que `touch` cree los archivos desde cero.

```bash
umask
(
  cd ~/sysadmin-lab/permisos || exit 1
  mkdir prueba-umask || exit 1
  cd prueba-umask || exit 1

  umask 0002
  touch equipo.txt
  stat -c '%a %A %n' equipo.txt

  umask 0077
  touch privado.txt
  mkdir borradores
  stat -c '%a %A %n' equipo.txt privado.txt borradores
)
umask
```

Los paréntesis crean una subshell. Al finalizar, la terminal conserva su directorio y máscara originales. Los archivos creados permanecen en el disco. Si falla la preparación, `|| exit 1` detiene la subshell. Para repetir la práctica, elegir otro nombre de directorio en ambas líneas que usan `prueba-umask`.

**Cómo interpretar la salida**

Comparar las dos lecturas de `equipo.txt`. Con los permisos habituales de creación, sin ACL predeterminadas ni bits especiales heredados, se espera `664` en ambas. Al crear con `0077`, se espera `600` para `privado.txt` y `700` para `borradores`. El permiso de ejecución en el directorio permite atravesarlo. Al crear un archivo nuevo, `touch` solicita normalmente `666`, mientras que `mkdir` solicita `777` para un directorio. La máscara `0077` deja intactos los permisos solicitados para el propietario. La extensión del nombre es irrelevante. Por ejemplo, `touch privado` y `touch privado.txt` solicitan los mismos permisos al crear archivos nuevos.

La primera y la última consulta de `umask` deberían coincidir. Los modos previstos sirven de referencia para interpretar la salida de la VM. Que una máscara reproduzca un modo observado anteriormente no demuestra cuál se usó en aquella sesión.

Referencia adicional [Bash en Debian, agrupación de órdenes y subshells](https://manpages.debian.org/trixie/bash/bash.1.en.html).

## Sesión 05 — Usuarios y grupos

### Consultar los grupos de la sesión

En la práctica de SGID, el directorio compartido y el usuario tenían el mismo grupo. Por eso, ver ese grupo en el informe también sería compatible con la creación habitual de un archivo. Para distinguir los dos casos interesa usar un grupo de departamento diferente del grupo efectivo de la sesión.

El departamento ficticio se llamará `lab-soporte`. Antes de crearlo, comprobar si el sistema ya conoce ese nombre. Ejecutar en SRV01 con el usuario habitual, sin `sudo`.

```bash
id -gn
id -Gn
getent group lab-soporte
echo $?
```

| Comando | Qué permite comprobar |
| --- | --- |
| `id -gn` | El nombre del grupo efectivo, que al iniciar sesión normalmente coincide con el grupo principal de la cuenta. |
| `id -Gn` | Los nombres de todos los grupos de la sesión, incluidos los suplementarios. |
| `getent group lab-soporte` | Si el sistema reconoce el nombre del grupo a través de sus fuentes de datos configuradas. |
| `echo $?` | El código de salida del último comando. Ejecutarlo justo después de `getent`. |

Si aparece una entrada y el código es `0`, el grupo ya existe. Si la consulta no muestra ninguna entrada y devuelve `2`, el sistema no encontró ese nombre. Ante otro código, revisar el mensaje antes de continuar.

Consultar `/etc/group` directamente sirve para examinar los grupos locales. Con `getent` también se pueden consultar otras fuentes de identidad configuradas en el sistema. Que un grupo exista y que forme parte de la sesión actual son dos cuestiones distintas.

Referencias de Debian · [id(1)](https://manpages.debian.org/trixie/coreutils/id.1.en.html) y [getent(1)](https://manpages.debian.org/trixie/manpages/getent.1.en.html).

### Crear el grupo de soporte

En la consulta inicial de SRV01, el grupo efectivo figuraba en la lista de grupos de la sesión. La búsqueda de `lab-soporte` devolvió `2`, por lo que el sistema no encontró ese nombre.

Para una colaboración temporal conviene conservar el grupo principal y elegir un grupo suplementario con los permisos mínimos necesarios. Por ejemplo, si el técnico solo necesita consultar informes, revisar el grupo propietario y los permisos de la carpeta y de los informes con `ls -ld` y `ls -l`. Darle acceso a todo el departamento podría permitirle modificar documentos ajenos a su tarea. Planificar también cuándo retirar la pertenencia al grupo y renovar las sesiones afectadas.

En Debian, crear el grupo local una sola vez si la consulta previa confirma que el nombre está libre.

```bash
sudo addgroup lab-soporte
```

Si la cuenta carece de permisos para usar `sudo`, entrar con `su -` en la VM, ejecutar `addgroup lab-soporte` como administrador y volver a la cuenta habitual con `exit`.

Desde la cuenta habitual, comparar el registro del grupo con los grupos de la sesión.

```bash
getent group lab-soporte
echo $?
id -Gn
```

Una salida de ejemplo sería `lab-soporte:x:1001:`. El tercer campo es el identificador numérico del grupo (GID), que Debian asigna automáticamente y puede variar. El último campo vacío indica que no hay miembros enumerados explícitamente en esa entrada. Las cuentas que tienen el grupo como principal pueden no figurar ahí.

Tras crear el grupo se espera que `getent` devuelva `0`. La creación por sí sola no incorpora al usuario que ejecutó la orden. Por eso es normal que `lab-soporte` siga sin aparecer en `id -Gn`.

Referencias de Debian · [addgroup(8)](https://manpages.debian.org/trixie/adduser/addgroup.8.en.html) y [group(5)](https://manpages.debian.org/trixie/manpages/group.5.en.html).

### Relacionar un archivo con su grupo

En SRV01, Debian asignó el GID `1001` a `lab-soporte`. El grupo no apareció en `id -Gn` después del alta. La orden `addgroup lab-soporte` crea el grupo sin añadir miembros. Usar `sudo` permite ejecutar la orden con privilegios de administración. Ejecutarla directamente como `root` tendría el mismo resultado para la pertenencia al grupo.

El inodo de un archivo guarda el GID del grupo propietario. Herramientas como `stat` pueden consultar qué nombre corresponde a ese número. Si un archivo pertenece al GID `1001`, se pueden distinguir tres casos.

| Operación hipotética | Qué ocurre con el archivo |
| --- | --- |
| Renombrar el grupo y conservar el GID | El archivo sigue asociado al mismo grupo y las consultas por nombre muestran el nombre nuevo. |
| Eliminar el grupo | El archivo conserva el GID. Si el sistema ya no encuentra ese número, `ls -l` muestra el número en lugar del nombre. |
| Reutilizar ese GID para otro grupo | A los miembros del nuevo grupo se les podrían aplicar los permisos de grupo del archivo antiguo. Conviene revisar la propiedad de los archivos antes de reutilizar un GID. |

Para comprobar la relación entre nombres y números, consultar el grupo de soporte por las dos vías y examinar el informe de la práctica de SGID. Ejecutar sin `sudo`.

```bash
getent group lab-soporte
getent group 1001
stat -c 'Archivo=%n Grupo=%G GID=%g' ~/sysadmin-lab/permisos/compartido/informe.txt
```

Las dos primeras consultas deberían devolver la misma entrada en esta VM. En la tercera, `%G` muestra el nombre del grupo del archivo y `%g` su número. El informe se creó antes de dar de alta a soporte. Crear el grupo no modifica el GID del informe. Para averiguar el nombre asociado al número que muestra `stat`, repetir la segunda consulta con ese número.

Referencias de Debian · [inode(7)](https://manpages.debian.org/trixie/manpages/inode.7.en.html), [stat(1)](https://manpages.debian.org/trixie/coreutils/stat.1.en.html), [groupmod(8)](https://manpages.debian.org/trixie/passwd/groupmod.8.en.html) y [groupdel(8)](https://manpages.debian.org/trixie/passwd/groupdel.8.en.html).

### Reutilización de un UID

En SRV01, las consultas por `lab-soporte` y por `1001` devolvieron la misma entrada. Para comparar las dos formas de representar al propietario y al grupo del informe, ejecutar desde la cuenta habitual.

```bash
ls -l ~/sysadmin-lab/permisos/compartido/informe.txt
ls -ln ~/sysadmin-lab/permisos/compartido/informe.txt
```

La opción `-n` muestra el UID y el GID en las columnas de propietario y grupo. Los permisos y la propiedad del archivo permanecen intactos.

Si un archivo con modo `600` conserva el UID `1005` después de eliminar la cuenta, una nueva cuenta con ese UID será reconocida como propietaria. Podrá leer y modificar el archivo si puede recorrer la ruta y los demás controles de acceso lo permiten. Reutilizar el UID por sí solo no restaura los grupos suplementarios ni el puesto de la persona anterior.

### Primera cuenta de soporte

Usar la cuenta ficticia `lab-ana` para comprobar dónde se registra el grupo principal. Antes de crearla, consultar si ya existe en SRV01.

```bash
getent passwd lab-ana
echo $?
ls -ld /home/lab-ana
```

Continuar solo si el código es `2` y el directorio `/home/lab-ana` no existe. Si la cuenta o el directorio ya existen, revisar su origen antes de reutilizarlos.

```bash
sudo adduser --ingroup lab-soporte --disabled-password --comment "Soporte" lab-ana
```

Si la cuenta habitual carece de acceso a `sudo`, ejecutar `su -`, repetir la orden de alta sin `sudo` y volver con `exit`.

- `--ingroup lab-soporte` establece el grupo principal al crear la cuenta.
- `--disabled-password` omite la configuración de una contraseña. Otros métodos de autenticación, como una clave SSH autorizada, podrían permitir iniciar sesión.
- `--comment "Soporte"` añade una descripción ficticia.

Consultar los datos de la cuenta sin abrir una sesión como ella.

```bash
id lab-ana
getent passwd lab-ana
getent group lab-soporte
```

Comparar el GID de `id` con el cuarto campo de la entrada de la cuenta y el tercer campo de la entrada del grupo. En esta VM se espera `1001` en los tres lugares. La pertenencia principal se registra en la cuenta. Por eso el último campo de la entrada del grupo puede seguir vacío.

Referencias de Debian · [ls(1)](https://manpages.debian.org/trixie/coreutils/ls.1.en.html) y [adduser(8)](https://manpages.debian.org/trixie/adduser/adduser.8.en.html).

### Cómo identifica Linux el grupo principal de Ana

En SRV01, `lab-ana` recibió el UID `1001` y el GID principal `1001`. Los números coinciden por dos motivos independientes. El UID `1000` ya estaba ocupado y `adduser` eligió el primer UID libre del intervalo configurado. El GID ya pertenecía a `lab-soporte`, elegido con `--ingroup`.

Para consultar solo los campos relevantes de las dos entradas locales, ejecutar sin `sudo`.

```bash
grep '^lab-ana:' /etc/passwd | cut -d: -f1,3,4
grep '^lab-soporte:' /etc/group | cut -d: -f1,3,4
```

`grep` selecciona la línea que empieza por el nombre exacto seguido de dos puntos. `cut` usa ese separador y conserva los campos 1, 3 y 4. El significado de cada posición depende del archivo.

| Archivo | Campo 1 | Campo 3 | Campo 4 |
| --- | --- | --- | --- |
| `/etc/passwd` | Cuenta | UID | GID principal |
| `/etc/group` | Grupo | GID | Miembros explícitos |

La relación se obtiene comparando el **campo 4 de la cuenta** con el **campo 3 del grupo**. Ana no aparecía en la lista de miembros explícitos de `lab-soporte`. Su cuenta ya indica que ese es su grupo principal. Otra persona del departamento podría tener UID `1002` y el mismo GID principal `1001`.

#### Permisos del directorio personal

En la práctica se identificaron la propietaria `lab-ana`, el grupo `lab-soporte` y los permisos `rwx` de la propietaria. Para averiguar qué pueden hacer los demás miembros del departamento, consultar el modo completo.

```bash
stat -c '%A %a %U %G %n' /home/lab-ana
```

En `%A`, después del indicador de tipo, se leen tres bloques de permisos en orden de propietario, grupo y otros. `%a` indica el modo en octal. Por ejemplo, con `700` el grupo tiene `---` y con `750` tiene `r-x`. En este último caso, los permisos del grupo permiten listar y recorrer el directorio, aunque la lectura de cada archivo depende también de sus propios permisos.

Referencias de Debian · [passwd(5)](https://manpages.debian.org/trixie/passwd/passwd.5.en.html), [group(5)](https://manpages.debian.org/trixie/manpages/group.5.en.html) y [stat(1)](https://manpages.debian.org/trixie/coreutils/stat.1.en.html).

### Comprobar el modo 700 con dos cuentas de soporte

En SRV01 se obtuvo `lab-ana:/home/lab-ana` al consultar la cuenta y `lab-soporte:1001` al consultar el grupo. Estas órdenes reproducen la selección de campos.

```bash
grep '^lab-ana:' /etc/passwd | cut -d: -f1,6
grep '^lab-soporte:' /etc/group | cut -d: -f1,3
stat -c '%A %a %n' /home/lab-ana
```

`cut` escribe una vez cada campo seleccionado, en el orden de entrada. Por eso `-f1,1,6` y `-f1,6` dieron el mismo resultado. El modo observado fue `drwx------` (`700`). Ana tiene `rwx`. Tanto el grupo `lab-soporte` como los demás usuarios tienen `---`.

#### Dar de alta a Pedro

El objetivo es comparar dos cuentas con UID distintos y el mismo grupo principal. Antes del alta, comprobar que el nombre y la ruta están libres.

```bash
getent passwd lab-pedro
echo $?
ls -ld /home/lab-pedro
```

Continuar solo si `getent` devuelve `2` y `ls` indica que la ruta no existe. Ejecutar el alta una sola vez. Si falla, revisar el mensaje antes de continuar.

```bash
sudo adduser --ingroup lab-soporte --disabled-password --comment "Soporte" lab-pedro
```

#### Comparar dos consultas con la identidad de Pedro

```bash
id lab-ana
sudo -u lab-pedro id
sudo -u lab-pedro ls -ld /home/lab-ana
sudo -u lab-pedro ls -A /home/lab-ana
```

La opción `-u lab-pedro` ejecuta la orden como Pedro. Si se administra la VM desde una consola de `root` mediante `su -`, ejecutar el alta sin `sudo` y sustituir `sudo -u lab-pedro` por `runuser -u lab-pedro --` en las tres consultas.

Con permiso de paso por `/home`, Pedro debería poder consultar los metadatos de la entrada `lab-ana` con `ls -ld`. La segunda consulta intenta enumerar el contenido del directorio. Con modo `700`, Pedro carece del permiso de lectura necesario y se espera una denegación. Compartir el GID principal no concede acceso por sí solo. Mantener el modo original durante la prueba.

#### Distinguir el UID del GID antes de compartir documentos

El UID observado de Pedro fue `1002`. Para comparar los grupos principales de ambas cuentas sin cambiar de usuario, consultar los campos de nombre, UID y GID en ese orden.

```bash
getent passwd lab-ana lab-pedro | cut -d: -f1,3,4
getent group lab-soporte | cut -d: -f1,3
```

En la primera salida, comparar el último número de cada línea con el GID de `lab-soporte`. Si las dos cuentas se crearon con `--ingroup lab-soporte`, ambas deberían terminar en `1001`. Si el GID de Pedro difiere, consultar `id lab-pedro` para averiguar si soporte figura entre sus grupos suplementarios antes de cambiar nada.

| Consulta como Pedro | Qué se consulta | Permiso relevante |
| --- | --- | --- |
| `ls -ld /home/lab-ana` | Metadatos del propio directorio, como permisos, propietario y grupo | Paso (`x`) por los directorios anteriores de la ruta |
| `ls -A /home/lab-ana` | Nombres del contenido, incluidos los ocultos salvo `.` y `..` | Lectura (`r`) del directorio de Ana para enumerar los nombres |
| `ls -A /home/lab-pedro` | Nombres del contenido del directorio de Pedro | Lectura del propio directorio |

La opción `-d` hace que `ls` muestre el directorio en sí. La opción `-l` añade detalles. Incluso sin `-A`, un `ls /home/lab-ana` intenta listar el contenido y necesita permiso de lectura.

Para aplicar el principio de mínimo privilegio, se propone mantener privados los directorios personales y reservar `/srv/lab-soporte` para los documentos de trabajo. Antes de crear el recurso, conviene identificar qué cuentas tienen acceso al grupo y qué permisos necesita el equipo sobre los archivos nuevos.

Referencias de Debian · [cut(1)](https://manpages.debian.org/trixie/coreutils/cut.1.en.html), [ls(1)](https://manpages.debian.org/trixie/coreutils/ls.1.en.html) y [sudo(8)](https://manpages.debian.org/trixie/sudo/sudo.8.en.html).

## Alternativas a comparar

Bash y otras shells; nano, vim o editor remoto; ps/top/htop; lectura manual de logs frente a journalctl; terminales múltiples frente a tmux (fase 04).
