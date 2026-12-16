# Fase 02 — Fundamentos de administración Linux

**Estado:** en curso. SRV01 ya funciona sin escritorio y con acceso SSH; se inicia el inventario básico. Las comprobaciones de reinicio y copia independiente de la fase 01 permanecen como seguimiento.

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

**Resultados:** pendientes de recibir la salida de SRV01. No incluir identificadores personales ni secretos en evidencias públicas.

Preguntas: ¿qué diferencia hay entre Debian y el kernel Linux? ¿Qué diferencia hay entre un servicio inactivo y uno fallido?

## Alternativas a comparar

Bash y otras shells; nano, vim o editor remoto; ps/top/htop; lectura manual de logs frente a journalctl; terminales múltiples frente a tmux (fase 04).

## Evidencias de cierre

- [ ] Explicar las salidas de las herramientas básicas.
- [ ] Diseñar permisos mínimos para un directorio de prueba.
- [ ] Identificar relaciones padre/hijo y observar un proceso de prueba.
- [ ] Localizar información útil de un servicio propio.
- [ ] Registrar dudas, errores, correcciones y comandos realmente usados.

Referencias a incorporar conforme avancemos.
