# Home-Lab | Enterprise Infrastructure & Cybersecurity

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Linux](https://img.shields.io/badge/Linux-Server-FCC624?logo=linux&logoColor=black)
![Proxmox](https://img.shields.io/badge/Proxmox-VE-E57000?logo=proxmox&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker&logoColor=white)
![AI](https://img.shields.io/badge/AI-Local%20Inference-7559C8)

## 01 · Descripción

Home-Lab es un proyecto personal de diseño, implementación y administración de infraestructura informática, orientado a reproducir a pequeña escala los entornos tecnológicos del sector empresarial.

Como estudiante de Administración de Sistemas Informáticos en Red (ASIR), mi objetivo es trasladar los conocimientos adquiridos durante mi formación a un entorno real de experimentación, profundizando en redes, virtualización, seguridad, automatización y desarrollo de soluciones basadas en inteligencia artificial local.

El laboratorio evolucionará progresivamente hacia una infraestructura privada, segmentada, monitorizada y automatizada, utilizando principalmente hardware disponible y tecnologías de código abierto.

> **Estado:** fase de planificación e inventario. La arquitectura, los servicios y las tecnologías descritos a continuación representan objetivos de implementación, no servicios actualmente operativos.

## 02 · Objetivos

- Diseñar y administrar una red segmentada mediante VLANs y políticas de acceso.
- Implementar virtualización con Proxmox VE y contenedores Linux.
- Administrar servidores, usuarios, permisos y servicios de red.
- Configurar firewalls, VPN, sistemas de detección y monitorización.
- Desplegar aplicaciones distribuidas y experimentar con clústeres.
- Automatizar configuraciones y despliegues mediante herramientas DevOps.
- Ejecutar modelos de IA local y desarrollar agentes especializados.
- Desarrollar proyectos aplicables a necesidades empresariales reales.
- Documentar configuraciones, incidencias, pruebas y resultados reproducibles.

## 03 · Infraestructura física

| Equipo | Hardware | Función prevista |
| --- | --- | --- |
| Workstation | Ryzen 5 7600X, 32 GB DDR5, RX 9070 16 GB | Desarrollo, administración e inferencia de IA |
| PVE-01 | Portátil secundario, 16 GB RAM | Hipervisor Proxmox VE, VMs y LXC |
| SRV-01 | ThinkPad T440p, i7-4712MQ, 16 GB RAM, SSD 512 GB | Servidor Linux, Docker, datos y automatización |
| SW-01 | TP-Link TL-SG608E, 8 puertos Gigabit (previsto) | Segmentación de capa 2 mediante 802.1Q |
| GW-01 | OPNsense (ubicación por determinar) | Routing, firewall, DHCP y VPN |
| ISP-Router | Livebox | Acceso a Internet de la red doméstica |

## 04 · Arquitectura de red

La infraestructura del laboratorio estará separada de la red doméstica para evitar interferencias con los servicios familiares y el sistema de alarma.

```mermaid
flowchart TD
    WAN((Internet)) --> ISP[Livebox]
    ISP --> HOME[Red doméstica]
    ISP --> ALARM[Sistema de alarma]
    ISP --> FW[OPNsense - Gateway del laboratorio]
    FW -->|Trunk 802.1Q| SW[Switch gestionable]
    SW --> PC[Workstation]
    SW -->|Trunk VLAN| PVE[Portátil - Proxmox VE]
    SW --> SRV[ThinkPad - Linux Server]
    PVE --> VM[Máquinas virtuales y LXC]
    SRV --> CT[Servicios Docker]
    PC -. API privada de IA .-> SRV
```

### Segmentación lógica

| VLAN | Nombre | Subred | Gateway previsto | Finalidad |
| --- | --- | --- | --- | --- |
| 10 | MGMT | 10.10.10.0/24 | 10.10.10.1 | Administración |
| 20 | USERS | 10.10.20.0/24 | 10.10.20.1 | Equipos cliente |
| 30 | SERVERS | 10.10.30.0/24 | 10.10.30.1 | Servicios internos |
| 40 | LAB | 10.10.40.0/24 | 10.10.40.1 | Experimentación y pentesting autorizado |
| 50 | DMZ | 10.10.50.0/24 | 10.10.50.1 | Servicios aislados |
| 60 | AI | 10.10.60.0/24 | 10.10.60.1 | Servicios de inteligencia artificial |
| 70 | BACKUP | 10.10.70.0/24 | 10.10.70.1 | Copias de seguridad |

Inicialmente se implementarán las VLAN 10, 20 y 30. El resto se incorporará según las necesidades del proyecto.

El switch realizará la segmentación de capa 2; el enrutamiento entre VLANs y las políticas de acceso corresponderán al firewall. La topología WAN/LAN definitiva dependerá de las interfaces físicas disponibles. Las VLANs por sí solas no sustituyen un firewall.

## 05 · Stack tecnológico

| Área | Tecnologías previstas |
| --- | --- |
| Networking | 802.1Q, TCP/IP, DHCP, DNS, Wireshark |
| Virtualización | Proxmox VE, KVM, LXC |
| Sistemas | Debian, Ubuntu Server, Windows Server |
| Seguridad | OPNsense, WireGuard, Suricata, Wazuh |
| Contenedores | Docker, Docker Compose |
| Orquestación | Docker Swarm o K3s |
| Servicios | Nginx, PostgreSQL, AdGuard Home |
| Observabilidad | Prometheus, Grafana, Uptime Kuma |
| Automatización | Python, Bash, PowerShell, Ansible, n8n |
| DevOps | Git, GitHub Actions, OpenTofu |
| Inteligencia artificial | Ollama o llama.cpp, FastAPI, LangGraph, pgvector |
| Backups | Restic y almacenamiento externo |

Las tecnologías se incorporarán de forma incremental, evitando desplegar servicios sin una finalidad concreta.

## 06 · Roadmap

### Fase 1 — Networking

- [ ] Inventariar dispositivos, interfaces y direccionamiento actual.
- [ ] Identificar la función de los routers domésticos.
- [ ] Configurar VLANs, puertos access, trunks y PVID.
- [ ] Verificar aislamiento y conectividad mediante pruebas de red.
- [ ] Implementar routing inter-VLAN, DHCP y DNS.
- [ ] Documentar topología física y lógica.

### Fase 2 — Virtualización

- [ ] Realizar backup del portátil secundario.
- [ ] Instalar Proxmox VE.
- [ ] Configurar bridges y VLAN-aware networking.
- [ ] Desplegar máquinas Linux y Windows Server.
- [ ] Crear contenedores LXC.
- [ ] Probar snapshots, backups y restauraciones.

### Fase 3 — Servidor Linux

- [ ] Realizar backup del ThinkPad e instalar Debian o Ubuntu Server.
- [ ] Configurar SSH mediante claves, usuarios y permisos.
- [ ] Instalar Docker y Docker Compose.
- [ ] Desplegar base de datos, DNS y proxy inverso.
- [ ] Configurar monitorización y copias de seguridad.

### Fase 4 — Seguridad

- [ ] Desplegar OPNsense y definir reglas de mínimo privilegio.
- [ ] Aislar el entorno de pentesting de las redes doméstica y de gestión.
- [ ] Configurar VPN para administración remota.
- [ ] Experimentar con IDS/IPS y centralización de logs.
- [ ] Validar las políticas mediante pruebas autorizadas.

### Fase 5 — Infraestructura distribuida

- [ ] Levantar varios nodos Linux virtuales.
- [ ] Desplegar aplicaciones replicadas.
- [ ] Implementar balanceo de carga.
- [ ] Simular fallos de nodos y recuperación de servicios.
- [ ] Experimentar con Docker Swarm o K3s.

### Fase 6 — Automatización y DevOps

- [ ] Automatizar configuraciones con Ansible.
- [ ] Versionar configuraciones de infraestructura.
- [ ] Crear pipelines CI/CD.
- [ ] Gestionar secretos fuera del repositorio.

### Fase 7 — Inteligencia artificial local

- [ ] Comprobar compatibilidad de GPU y backend de inferencia.
- [ ] Ejecutar modelos locales cuantizados.
- [ ] Configurar una API privada de inferencia.
- [ ] Desarrollar agentes con herramientas y permisos limitados.
- [ ] Implementar RAG y consultas a bases de datos.
- [ ] Integrar agentes en procesos empresariales.

## 07 · Arquitectura de IA local

```mermaid
flowchart LR
    USER[Usuario] --> APP[Aplicación / API]
    subgraph SRV[ThinkPad - Orquestación]
        APP --> AGENT[Agentes Python / n8n]
        AGENT --> DB[(PostgreSQL)]
        AGENT --> RAG[(pgvector / RAG)]
    end
    subgraph PC[Workstation - Inferencia]
        LLM[Motor LLM local]
        LLM --- GPU[RX 9070 - 16 GB VRAM]
    end
    AGENT <-->|API privada| LLM
```

El PC principal realizará la inferencia de modelos, mientras que el ThinkPad alojará la lógica de negocio, los agentes y las bases de datos. Los agentes comenzarán con acceso de solo lectura y aprobación humana para acciones que modifiquen sistemas o datos.

## 08 · Proyectos empresariales

| Proyecto | Descripción | Estado |
| --- | --- | --- |
| Enterprise Lab | Infraestructura de una PYME con Active Directory, GPO, DNS y permisos | Planificado |
| NOC Lab | Monitorización centralizada de disponibilidad y rendimiento | Planificado |
| SOC Lab | Detección de eventos de seguridad y análisis de registros | Planificado |
| Private Cloud | Despliegue de aplicaciones, nodos y automatización CI/CD | Planificado |
| Retail Intelligence | Gestión de stock, ventas, márgenes y recomendaciones de pedidos | Planificado |
| AI SysAdmin | Agente local para analizar métricas, logs y proponer soluciones | Planificado |

## 09 · Estructura del repositorio

```text
Home-Lab/
├── README.md
├── docs/
│   ├── architecture/
│   ├── networking/
│   ├── virtualization/
│   ├── systems/
│   └── security/
├── infrastructure/
│   ├── proxmox/
│   ├── ansible/
│   ├── opentofu/
│   └── docker/
├── services/
│   ├── monitoring/
│   ├── databases/
│   ├── dns/
│   └── reverse-proxy/
├── ai/
│   ├── agents/
│   ├── rag/
│   └── workflows/
├── projects/
├── scripts/
├── .gitignore
└── .env.example
```

Estructura objetivo; los directorios se crearán conforme avance la implementación.

## 10 · Seguridad y limitaciones

- No publicar credenciales, claves privadas, datos comerciales ni configuraciones sensibles.
- No exponer interfaces administrativas directamente a Internet.
- Realizar prácticas ofensivas exclusivamente en sistemas propios o autorizados.
- Verificar las restauraciones antes de considerar un backup válido.
- Mantener la red familiar independiente del laboratorio.
- Ajustar las cargas virtualizadas a la memoria y almacenamiento disponibles.
- Los nodos virtuales de un mismo host permiten simular fallos, pero no garantizan alta disponibilidad física.
- La compatibilidad de la GPU con el software de IA y la disponibilidad del switch y de las interfaces de red están pendientes de validación.

## 11 · Documentación y metodología

Cada implementación incluirá su objetivo, requisitos, arquitectura, configuración, pruebas de funcionamiento, incidencias y conclusiones. Se priorizarán procedimientos reproducibles y evidencias verificables frente a una simple recopilación de herramientas instaladas.

## 12 · Referencias

- [Proxmox VE](https://pve.proxmox.com/wiki/Main_Page)
- [OPNsense](https://docs.opnsense.org/)
- [Docker](https://docs.docker.com/)
- [Ansible](https://docs.ansible.com/)
- [K3s](https://docs.k3s.io/)
- [Wazuh](https://documentation.wazuh.com/)
- [Ollama](https://github.com/ollama/ollama)
- [LangGraph](https://github.com/langchain-ai/langgraph)

## Autor

**Marko Leguizamón** — Estudiante de ASIR, interesado en administración de sistemas, redes, ciberseguridad e inteligencia artificial.

GitHub: [@markoLegui](https://github.com/markoLegui)

---

*Proyecto personal de aprendizaje continuo. Infraestructura en desarrollo.*
