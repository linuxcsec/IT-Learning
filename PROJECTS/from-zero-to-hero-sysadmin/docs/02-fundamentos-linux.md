# Fase 02 — Fundamentos de administración Linux

**Estado:** en curso. Inventario básico del sistema y recursos completado. SRV01 funciona sin escritorio y con acceso SSH confirmado previamente; su reconexión por SSH tras un arranque y la copia independiente aún quedan como seguimiento.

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

## Próxima sesión — Jerarquía de directorios (FHS)

Pendiente. Se estudiarán rutas absolutas y relativas, propósito de /etc, /var, /home, /srv y /tmp y navegación segura desde consola.

## Alternativas a comparar

Bash y otras shells; nano, vim o editor remoto; ps/top/htop; lectura manual de logs frente a journalctl; terminales múltiples frente a tmux (fase 04).

## Evidencias de cierre

- [ ] Explicar las salidas de las herramientas básicas.
- [ ] Diseñar permisos mínimos para un directorio de prueba.
- [ ] Identificar relaciones padre/hijo y observar un proceso de prueba.
- [ ] Localizar información útil de un servicio propio.
- [ ] Registrar dudas, errores, correcciones y comandos realmente usados.

Referencias a incorporar conforme avancemos.
