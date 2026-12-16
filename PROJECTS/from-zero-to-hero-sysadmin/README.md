# From Zero to Hero — Sysadmin

Proyecto de aprendizaje a largo plazo para construir, desde cero y sin prisas, un entorno realista de administración de sistemas y redes.

## Punto de partida

- Hosts Ubuntu (24.04 LTS en un equipo y 26.04 LTS en otro, según las comprobaciones realizadas).
- QEMU/KVM y libvirt, gestionados con `virsh`, `virt-install` y opcionalmente virt-manager.
- Almacenamiento externo ext4 montado en `/srv/virtualization`.
- Primera VM: `SRV01`, Debian 13, 2 vCPU, 2 GiB de RAM y disco QCOW2 de 25 GiB con LVM.
- Red NAT inicial de libvirt; todavía no es la arquitectura definitiva.
- Segunda máquina cliente y redes segregadas: planificadas, no desplegadas.

## Documentación

- [Roadmap y estado de las fases](ROADMAP.md)
- [Fase 00 — Infraestructura y virtualización](docs/00-infraestructura.md)
- [Fase 01 — Despliegue de Debian](docs/01-instalacion-debian.md)
- [Fase 02 — Fundamentos Linux (preparación)](docs/02-fundamentos-linux.md)
- [Conceptos rescatados de lab1](docs/migracion-lab1.md)
- [Plantilla de fase](docs/PLANTILLA-FASE.md)
- [Incidencias](troubleshooting/README.md)
- [Configuraciones](configs/README.md) · [Scripts](scripts/README.md) · [Diagramas](diagrams/README.md)

## Forma de trabajar

Cada avance incluye objetivo, explicación, alternativas, comandos y pruebas, preguntas de comprensión y referencias. Los archivos de las fases futuras se incorporarán conforme se desarrollen; el roadmap no acredita su ejecución. Las configuraciones de ejemplo se separan de los resultados observados.

Se usa un laboratorio propio, aislado cuando corresponda; no se publican credenciales ni datos de los equipos personales. Los cambios de red y almacenamiento requieren comprobación previa y un mecanismo de recuperación.

Para las competencias de seguridad, véase también el [itinerario Cybersecurity](../../cybersec/README.md).
