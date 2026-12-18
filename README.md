
</div>

<table width="100%" cellpadding="12" cellspacing="0" border="0">
<tr>
<td width="58%" valign="top" align="left">

<h1>🐔 Smart Chicken Coop</h1>

<p><strong>
An intelligent chicken coop monitoring and management
system powered by Raspberry Pi.
</strong></p>

<p>
The project aims to create a local IoT system
that enables chicken coop monitoring and provides
access to its features through a custom web application.
</p>

</td>

<td width="42%" valign="top" align="right">

<img
src="docs/assets/images/smart-chicken-coop-hero.png"
alt="Smart Chicken Coop"
width="100%"
style="display: block; margin-top: 48px;">

</td>
</tr>
</table>

<h2>🎯 Project Goal</h2>

To build an intelligent chicken coop with a custom user interface, a local server, and the ability to expand the system in the future.

<h2>🏗️ System Architecture</h2>

The system is built around a Raspberry Pi 3B+, which acts as the local application server.

The system operates within the home LAN and does not require cloud infrastructure.

<h2>💡 Key Principles</h2>

- Local-first architecture
- No cloud dependency
- Custom web-based user interface
- Responsive design for mobile and desktop
- Modular and scalable architecture

---

## 🌐 Network Infrastructure

```mermaid
flowchart TB
    subgraph LAN["Home Network - LAN"]
        ROUTER["Home Router<br/>Switch + Wi-Fi Access Point"]

        subgraph SERVER["Server Layer"]
            RPI["Raspberry Pi 3B+<br/>1 GB RAM<br/>Smart Coop Server"]
        end

        CAMERA["IP Camera"]

        subgraph CLIENTS["User Devices"]
            PC["Home PC"]
            PHONE["Phone / Tablet"]
        end

        ROUTER <-->|"Ethernet"| RPI
        ROUTER <-->|"Ethernet or Wi-Fi"| CAMERA
        ROUTER <-->|"Wi-Fi"| PC
        ROUTER <-->|"Wi-Fi"| PHONE

        PC -->|"HTTP / HTTPS<br/>smartcoop.local"| RPI
        PHONE -->|"HTTP / HTTPS<br/>smartcoop.local"| RPI

        RPI -->|"RTSP / ONVIF<br/>Video Stream"| CAMERA
    end

    INTERNET["Internet<br/>(Optional)"]
    ROUTER -.-> INTERNET

    classDef server fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef network fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef client fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef camera fill:#f3e8ff,stroke:#9333ea,color:#581c87

    class RPI server
    class ROUTER network
    class PC,PHONE client
    class CAMERA camera
```

---

## 📚 Documentation

**Status:** 🚧 Documentation structure is in place, but the content has not been added yet.

| Section | Description |
|---|---|
| [Project Overview](docs/01-project/project-overview.md) | Project introduction |
| [Project Goals](docs/01-project/project-goals.md) | Goals and assumptions |
| [System Architecture](docs/02-architecture/system-architecture.md) | Overall system design |
| [Network Architecture](docs/02-architecture/network-architecture.md) | Network infrastructure |
| [Technology Stack](docs/04-technology/technology-stack.md) | Technologies and tools |
| [Roadmap](docs/01-project/roadmap.md) | Planned development stages |

---

## 🚧 Project Status

**Current stage:** Concept & Architecture

The project is currently in the planning and system architecture phase. Hardware implementation and software development will follow in later stages.

---
