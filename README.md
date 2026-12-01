<h1 align="center">Hi, I'm David Gómez Rivas 👋</h1>

<p align="center">
  <b>IT Support &amp; Systems Technician</b> · PowerShell · Python · Active Directory · Networking · Windows security<br>
  <i>Open to work: IT support / sysadmin roles, on-site or remote</i>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/david-gomez-rivas-6026501b7/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:david.gm.ri@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-Contact_me-EA4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
  <a href="https://ko-fi.com/davidgmri"><img alt="Ko-fi" src="https://img.shields.io/badge/Ko--fi-Support_my_work-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white"></a>
</p>

<p align="center"><a href="#-en-español">🇪🇸 Leer en español</a></p>

---

## 🛠️ What I build

I write the tools a small IT department actually needs: inventory, network discovery,
user lifecycle, ticketing and security auditing. Every project is **open source (MIT)**,
has **automated tests and CI**, a **versioned release** and a **live demo** you can click
right now — no install needed. All five work together as one toolkit.

**Why I built them:** each one fixes a problem I kept running into while working in IT support.

| Project | Problem it solves | What it does | Stack | Live demo |
|---|---|---|---|---|
| 🖥️ [**PCScope**](https://github.com/DavidGoRi/PCScope) | Knowing what each PC has without going desk by desk | Hardware/software inventory and health check of Windows PCs, with remote collection, change history and alerts | PowerShell · Pester · HTML | [Open demo ↗](https://davidgori.github.io/PCScope/) |
| 🌐 [**NetScope**](https://github.com/DavidGoRi/NetScope) | Unknown devices on the network and nobody sure what they are | Finds every device on the LAN, identifies it (mDNS, SSDP, NetBIOS, TLS) and flags risky open ports | Python (stdlib only) · asyncio | [Open demo ↗](https://davidgori.github.io/NetScope/) |
| 👤 [**ADFlow**](https://github.com/DavidGoRi/ADFlow) | Manual new-starter/leaver steps that get forgotten | Automated joiners/leavers in Active Directory: OUs, groups, NTFS home folders, audit trail and one-command rollback | PowerShell · AD/RSAT · Pester | [Open demo ↗](https://davidgori.github.io/ADFlow/) |
| 🎫 [**DeskScope**](https://github.com/DavidGoRi/DeskScope) | Requests lost in email and the same issues solved again and again | IT help desk with roles, ITIL-style SLAs, knowledge base, email intake, REST API and audit trail | Python · FastAPI · SQLite · Docker | [Open demo ↗](https://davidgori.github.io/DeskScope/) |
| 🛡️ [**HardenScope**](https://github.com/DavidGoRi/HardenScope) | Not knowing which PCs drifted from the security baseline | Read-only Windows hardening audit: 33 CIS-aligned checks, 0–100 score, fleet view and regressions | PowerShell · CIS Benchmarks | [Open demo ↗](https://davidgori.github.io/HardenScope/) |

```mermaid
flowchart LR
    PC[PCScope<br/>inventory] --> DS[DeskScope<br/>help desk]
    NS[NetScope<br/>network scan] --> DS
    AD[ADFlow<br/>AD joiners/leavers] --> DS
    HS[HardenScope<br/>security audit] --> DS
    PC --> HS
```

<details>
<summary><b>Other projects</b></summary>

- [**temario-sti-sermas**](https://davidgori.github.io/temario-sti-sermas/) — study site for a public IT technician exam (Spanish).
- [**gta6-wanted**](https://davidgori.github.io/gta6-wanted/) — interactive map and checklist for GTA VI (EN/ES).
- [**SpapeWT**](https://davidgori.github.io/SpapeWT/) — War Thunder news as soon as they are published, every vehicle with filters, upcoming vehicles and lineups; updates itself every 15 min with GitHub Actions.
- [**PokeTracker**](https://davidgori.github.io/PokeTracker/) and [**pokeguia**](https://davidgori.github.io/pokeguia/) — personal game trackers.

</details>

## 🧰 Skills

![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![Windows Server](https://img.shields.io/badge/Active_Directory-0078D6?style=flat-square&logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Networking](https://img.shields.io/badge/Networking-TCP%2FIP_·_DNS_·_DHCP-005571?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![HTML/JS](https://img.shields.io/badge/HTML_·_JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

- **Education:** Higher Technician in Multiplatform App Development (DAM) · Technician in Microcomputer Systems and Networks (SMR).
- **Experience:** internships in IT support/hardware (Micro Alcalá) and software development (Vortex Dimensión Digital).
- **Languages:** Spanish (native) · English (advanced).

## ☕ Support my work

If my tools save you time at work, you can [**buy me a coffee on Ko-fi**](https://ko-fi.com/davidgmri).
It is completely optional — the projects are and will stay free. A ⭐ on the repo also helps a lot!

## 🔧 Want something fixed or improved?

Email me at [david.gm.ri@gmail.com](mailto:david.gm.ri@gmail.com) and tell me **which repository** it is about
and **the bug, change or improvement** you need.

---

## 🇪🇸 En español

**Técnico de soporte IT y sistemas**, **disponible para trabajar** (presencial o remoto).
Desarrollo herramientas de código abierto para departamentos de IT: inventario de equipos
([PCScope](https://github.com/DavidGoRi/PCScope)), escaneo de red ([NetScope](https://github.com/DavidGoRi/NetScope)),
altas y bajas en Active Directory ([ADFlow](https://github.com/DavidGoRi/ADFlow)),
helpdesk con SLA ([DeskScope](https://github.com/DavidGoRi/DeskScope)) y auditoría de
bastionado de Windows ([HardenScope](https://github.com/DavidGoRi/HardenScope)).
Todos tienen tests, CI, versión publicada, documentación en español y **demo en vivo**.
Los hice para resolver los problemas que me encontraba a diario trabajando en soporte IT:
saber qué tiene cada equipo sin ir mesa por mesa, identificar dispositivos desconocidos en la red,
no olvidar pasos en las altas y bajas, no perder peticiones en el correo y detectar equipos
que se salen de la configuración de seguridad.

📩 Contacto: [LinkedIn](https://www.linkedin.com/in/david-gomez-rivas-6026501b7/) · [david.gm.ri@gmail.com](mailto:david.gm.ri@gmail.com)

🔧 ¿Quieres que arregle o mejore algo? Escríbeme a [david.gm.ri@gmail.com](mailto:david.gm.ri@gmail.com) indicando **de qué repositorio** quieres hablar y **qué fallo, cambio o mejora** quieres que haga.

☕ Si te son útiles, puedes apoyarme en [Ko-fi](https://ko-fi.com/davidgmri) (totalmente opcional).
