# IBM ILMT & Db2 Migration & Upgrade Strategy Advisor (v2.0)

An interactive, enterprise-grade decision and planning advisor for **IBM License Metric Tool (ILMT)** and **IBM Db2 / HCL BigFix** upgrades, migrations, and lifecycle management. Built following IBM Carbon Design System principles with embedded offline assets.

---

## 🌟 Key Capabilities

- **Deployment Topologies Supported:**
  - Single Server (All-in-One: ILMT Server + BigFix + Db2 on 1 host)
  - Distributed 2-Tier (ILMT + BigFix on Host A, Db2 on Host B)
  - Distributed 2a (ILMT + Db2 on Host A, BigFix on external host)
  - Distributed 3-Tier (ILMT, BigFix, and Db2 on dedicated separate hosts)
  - Multi-BigFix Server Topology (Single ILMT server connected to multiple BigFix data sources)
  - Disconnected Scanner Only (Air-gapped / isolated environments without BigFix)
  - Hybrid Deployments (BigFix Agent-based + Disconnected Scanners combined)

- **Upgrade vs. Migration Decision Matrix:**
  - Dynamic evaluation of **In-Place Upgrade** vs **Side-by-Side Migration** based on OS version, database compatibility, and ILMT jump paths.
  - Identification of breaking architectural thresholds (e.g. Db2 11.5 to Db2 12.1.3, RHEL 7/8 to RHEL 9/10, Windows Server 2012/2016 to 2022/2025).

- **End-to-End Execution Roadmap & Order of Operations:**
  - Phase 1: Pre-requisites, Health Checks & System Validation
  - Phase 2: Full Backup & Snapshot (ILMT, BigFix, Db2 instance/database)
  - Phase 3: Database Engine Upgrade (Db2 fix packs / version jumps)
  - Phase 4: BigFix Platform Components (Server, Relay, Clients)
  - Phase 5: ILMT Application Server & VM Manager Tool Upgrade
  - Phase 6: Software Catalog & Scanner Distribution
  - Phase 7: Post-Upgrade Verification, Import & Reconciliation

- **Comprehensive Compatibility Matrix:**
  - Linux: RHEL 8.x / 9.x / 10.x, SLES 12 / 15, Ubuntu, Debian
  - Windows: Windows Server 2016, 2019, 2022, 2025
  - UNIX: IBM AIX 7.1 / 7.2 / 7.3, Solaris 10 / 11, HP-UX, IBM i (OS/400)
  - Database: IBM Db2 11.5 Standard/Advanced, Db2 12.1.3, MS SQL Server 2016-2022

- **Zero-Dependency & Offline Ready:**
  - Completely self-contained single-file web application with embedded IBM Plex Sans & Mono fonts and Carbon v11 styles.
  - Print & PDF export ready for change advisory board (CAB) submission.

---

## 📂 Repository Contents

| File | Description |
| :--- | :--- |
| `index.html` | Entry point for GitHub Pages and web hosting (v2.0). |
| `ilmt_upgrade_advisor_v2.0.html` | Standalone full-featured advisor tool (v2.0). |
| `REPOSITORY_INFO.md` | Repository metadata, direct raw URLs, and SHA-256 checksums. |
| `README.md` | Complete documentation and usage guide. |

---

## 🚀 Quick Start

1. **Clone or Download the Repository:**
   ```bash
   git clone https://github.ibm.com/leepl/ILMT_DB2_upgradeadvisor.git
   cd ILMT_DB2_upgradeadvisor
   ```

2. **Launch the Advisor:**
   Open `index.html` or `ilmt_upgrade_advisor_v2.0.html` in any web browser (Chrome, Firefox, Edge, Safari). No web server or internet connection required.

---

## 📋 Usage Instructions

1. **Define Environment Profile:**
   - Select your current deployment topology.
   - Choose your current ILMT version and target version.
   - Select your operating system and database engine (IBM Db2 or MS SQL Server).
2. **Generate Strategy:**
   - Click **Evaluate Upgrade Strategy**.
   - Review the recommended migration path, compatibility matrix, and prerequisite checklist.
3. **Export Documentation:**
   - Click **Export PDF / Print** to save or print the tailored step-by-step roadmap for your implementation team.

---

## 📄 License

Internal IBM / Distributed for enterprise ILMT & Db2 lifecycle management.
