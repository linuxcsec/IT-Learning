# Diagramas y topología

Representación simplificada del estado inicial (no es el diseño final):

```mermaid
flowchart TD
    H["Host Ubuntu / KVM + libvirt"]
    B["Red NAT default / virbr0"]
    S["SRV01 / Debian 13"]
    D["SSD ext4 / pool sysadmin-lab"]
    H --> B --> S
    H --> D
    D --> S
```

La VM cliente, el segmento aislado y un router/firewall independiente se incorporarán más adelante. Registrar versiones de la topología y diferenciar lo observado de lo proyectado.
