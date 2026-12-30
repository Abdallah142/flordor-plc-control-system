# flordor-plc-control-system
Automated perfume liquid-dispensing &amp; recipe control system — Siemens S7-1200 (TIA Portal), Node-RED Master Control API, MySQL, and Web Dashboard.

# FlorDor — PLC & Automated Liquid-Dispensing Control System

> **Unified Industrial Control Hub** for the FlorDor perfume liquid-dispensing line: integrating **Siemens S7-1200 (TIA Portal)**, **Node-RED Master Control REST API**, **MySQL (`perfumes`)**, and the **FlorDor Control Website**.

![Status](https://img.shields.io/badge/Status-In%20Development%20%7C%20Pending%20Site%20Test-EAB308?style=flat-square) ![PLC](https://img.shields.io/badge/PLC-Siemens%20S7--1200-009999?style=flat-square&logo=siemens) ![Software](https://img.shields.io/badge/Software-TIA%20Portal-00646E?style=flat-square) ![Node-RED](https://img.shields.io/badge/Backend-Node--RED-8F0000?style=flat-square&logo=nodered) ![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

> **Important Project Status Note:** This repository documents the complete target architecture, control logic, database structure, and API contracts designed for FlorDor. **The system is not yet 100% finalized or tested on the live production line.** All timing, dosing, scanner, and weight integration parameters must undergo full on-site commissioning and validation before production release.

---

## Table of Contents

 1. [System Architecture & Communication Flow](#1-system-architecture--communication-flow)
 2. [How to Install & Run Node-RED](#2-how-to-install--run-node-red)
 3. [Siemens PLC Software & Hardware Details](#3-siemens-plc-software--hardware-details)
 4. [PLC I/O & Data Block Mapping (DB3)](#4-plc-io--data-block-mapping-db3)
 5. [How the Website Talks to Node-RED (REST API)](#5-how-the-website-talks-to-node-red-rest-api)
 6. [How the MySQL Database Works (`perfumes`)](#6-how-the-mysql-database-works-perfumes)
 7. [Timing, Waiting Periods & Dosing Logic](#7-timing-waiting-periods--dosing-logic)
 8. [Repository Structure](#8-repository-structure)
 9. [Current Limitations & Handover Checklist](#9-current-limitations--handover-checklist)
10. [Author & Handover Information](#10-author--handover-information)

---

## 1. System Architecture & Communication Flow

The goal of this repository is to replace the legacy undocumented flow (`887` scattered nodes with duplicate `s7comm` and MySQL configs) with a **single master control architecture** that any engineer can read, maintain, and extend.

```text
┌──────────────────────────────────────────────────────────┐
│                 FlorDor Control Website                  │
│   (Monitoring, Recipes, Users/RBAC, Manual/Auto Control) │
└────────────────────────────┬─────────────────────────────┘
                             │  HTTP REST API (JSON)
                             ▼
┌──────────────────────────────────────────────────────────┐
│                 Node-RED Master Control                  │
│     (Unified Flow: /api/flordor/io, /recipe, /state)     │
└─────────────┬──────────────────────────────┬─────────────┘
              │                              │
   S7comm (TCP/IP Port 102)        SQL Queries (TCP 3306)
              ▼                              ▼
┌───────────────────────────┐  ┌───────────────────────────┐
│     Siemens S7-1200       │  │   MySQL Database Server   │
│   (TIA Portal Program)    │  │    Database: `perfumes`   │
│  14 Pumps/Valves + DB3    │  │ users, recipes, summary,  │
│  Auto / Manual / Washing  │  │           logs            │
└───────────────────────────┘  └───────────────────────────┘
```

### Who Talks to Whom?

* **Website ↔ Node-RED:** The website **never** talks directly to the PLC or MySQL. It sends `GET` and `POST` JSON requests to Node-RED (`http://<server-ip>:1880/api/flordor/*`).
* **Node-RED ↔ PLC:** Node-RED uses a **single** `s7comm` connection to read/write Memory bits (`M`), Outputs (`Q`), and Recipe Data Block (`DB3`).
* **Node-RED ↔ MySQL:** Node-RED handles user authentication, recipe lookup, password updates, and logging via a **single** MySQL connection (`FregDB`).

---

## 2. How to Install & Run Node-RED

### Prerequisites

* **Node.js** (LTS version recommended, v18 or v20+)
* **npm** (included with Node.js)

### Step-by-Step Installation

1. **Install Node-RED globally:**

   ```bash
   npm install -g --unsafe-perm node-red
   ```
2. **Navigate to the Node-RED user directory:**
   * **Windows:** `C:\Users\<YourUser>\.node-red`
   * **Linux / Raspberry Pi:** `~/.node-red`
3. **Install the required industrial nodes:**

   ```bash
   npm install node-red-contrib-s7comm node-red-node-mysql
   ```
4. **Start Node-RED:**

   ```bash
   node-red
   ```
5. **Open the Editor:** Open your browser and go to: `http://localhost:1880`
6. **Import the Clean Master Flow:**
   * Click **Menu (≡) → Import → Select a file to import**
   * Choose `node-red/flows.json`
   * Configure your single `s7comm` connection (`192.168.0.1`, Port `102`, Rack `0`, Slot `1`) and MySQL connection (`perfumes`).
   * Click **Deploy**.

> **Security Rule:** Never commit `flows_cred.json` or plain-text database passwords to GitHub. Always configure credentials locally after cloning.

---

## 3. Siemens PLC Software & Hardware Details

* **Hardware Controller:** Siemens **SIMATIC S7-1200**
* **Engineering Software:** Siemens **TIA Portal** (Totally Integrated Automation Portal)
* **Protocol:** **S7 Communication (S7comm)** over Ethernet (PROFINET)
* **Default IP / Port:** `192.168.0.1` / Port `102` (Rack `0`, Slot `1`)
* **Operating Modes:**
  * **Automatic Mode:** Executes up to 20 sequential recipe steps from `DB3`.
  * **Manual Mode:** Individual control of each pump and valve from the Control Website.
  * **Washing Mode:** Dedicated flushing sequence (`M0.4`).
  * **Emergency Stop (`M1.0`):** Immediately halts active dosing outputs.

---

## 4. PLC I/O & Data Block Mapping (DB3)

### Digital Outputs (`Q`) — Pumps & Valves (14 Outputs)

| Address | Tag Name | API Target Key | Description |
| :--- | :--- | :--- | :--- |
| `Q0.0` | `water pump` | `water_pump` | Water supply pump |
| `Q0.1` | `fifth valve` | `fifth_valve` | Fifth line valve |
| `Q0.2` | `cohol 96% pump` | `alcohol_96_pump` | Alcohol 96% pump |
| `Q0.3` | `cohol 99% pump` | `alcohol_99_pump` | Alcohol 99% pump |
| `Q0.4` | `oil pump` | `oil_pump` | Fragrance oil pump |
| `Q0.5` | `oil valve` | `oil_valve` | Fragrance oil valve |
| `Q1.0` – `Q1.7` | `chem 1..8 pump` | `chem_1_pump` .. `chem_8_pump` | Chemical dosing pumps 1 to 8 |

### System Memory Bits (`M`)

| Address | Tag Name | Purpose |
| :--- | :--- | :--- |
| `M0.0` | `sys run` | System running indicator |
| `M0.1` | `start` | Start recipe execution |
| `M0.2` | `stop` | Stop execution |
| `M0.3` | `recipe checked` | Barcode / recipe validation confirmed |
| `M0.4` | `washing mode` | Activate washing cycle |
| `M0.5` | `recipe done` | Recipe cycle completed flag |
| `M0.6` | `consumption` | Consumption tracking trigger |
| `M1.0` | `emergency` | Software emergency stop bit |
| `M1.1` | `reset` | Reset alarms and session state |

### Recipe Data Block (`DB3`)

`DB3` stores up to **20 sequential recipe steps**. Each step occupies **10 bytes**:

* **Offset `base + 0` (`INT`):** Ingredient ID (`i1..i20`) — mapped from `1` (Water) to `12` (Chem 8)
* **Offset `base + 2` (`DINT`):** Target Quantity (`q1..q20`)
* **Offset `base + 6` (`DINT`):** Stop / Delay Time (`s1..s20`)
* **Offset `200` (`INT`):** Total active `step count`

---

## 5. How the Website Talks to Node-RED (REST API)

Base URL: `http://<NODE_RED_HOST>:1880`

| Method | Endpoint | Purpose | Example Payload |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/flordor/state` | Returns selected recipe, active barcodes, and current I/O states | — |
| `POST` | `/api/flordor/io` | Toggle any pump, valve, or system bit | `{"target":"oil_pump","value":true}` |
| `POST` | `/api/flordor/recipe` | Expand and write up to 20 recipe steps directly to `DB3` | `{"code":"RCP-1","steps":[{"ingredient":"OIL","quantity":50,"stopTime":2}]}` |
| `POST` | `/api/flordor/db` | Safe query wrapper for MySQL (`list_recipes`, `get_recipe`, `update_password`) | `{"op":"list_recipes"}` |

### JavaScript Client SDK Example

```javascript
const NODE_RED_BASE = "http://localhost:1880";

export async function toggleOutput(target, value) {
  const res = await fetch(`${NODE_RED_BASE}/api/flordor/io`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ target, value }),
  });
  return res.json();
}
```

---

## 6. How the MySQL Database Works (`perfumes`)

The database name **must** be lowercase (`perfumes`) to prevent case-sensitivity errors on Linux servers.

* **`users`:** Stores operator and admin accounts, roles, and password hashes. *(Note: `LOWER()` must NOT be applied to passwords.)*
* **`recipes`:** Stores recipe codes, linked oil barcodes, step order, ingredient names, quantities, and stop times.
* **`summary`:** Records completed production batches and consumption metrics.
* **`logs`:** Audit trail for alarms, barcode mismatches, and operator actions.

> **Security Rule:** All SQL queries in Node-RED must use parameterized queries or strict escaping to prevent SQL Injection.

---

## 7. Timing, Waiting Periods & Dosing Logic

Because the current hardware relies on high-pressure pumps with solenoid valves (without verified closed-loop weight or flow feedback yet):

* **Valve/Pump Sequencing Delay:** To reduce water hammer and dripping, the solenoid valve should open briefly *before* the pump starts, and the pump should stop briefly *before* the valve closes.
* **Step Stop Time (`s1..s20`):** Each recipe step in `DB3` includes a configurable settling/stop time before moving to the next ingredient.
* **Dosing Accuracy Warning (1L vs 16L):** Calculating liters solely by **seconds (time-based dosing)** is **not accurate** across varying tank levels, liquid viscosities (Water vs Alcohol vs Oil), and valve wear.
  * **Short-term mitigation:** Calibrate a lookup curve (1L, 5L, 16L) with `Trim` factors per ingredient.
  * **Recommended permanent solution:** Install a **Load Cell** or **Pulse Flow Meter** connected directly to the PLC so the PLC stops the pump at the exact measured weight/volume (two-stage fast/slow dosing).

---

## 8. Repository Structure

```text
flordor-plc-control-system/
├── plc/                   # Siemens TIA Portal project files & DB3 exports
├── node-red/              # Clean flows.json (Master Control API) & package.json
├── database/              # MySQL schema.sql for `perfumes` (no sensitive data)
├── web/                   # FlorDor Control Website (Frontend + Client SDK)
├── docs/                  # Network diagram, I/O list, O&M manual, fault reports
├── .env.example           # Template for PLC IP and DB credentials
├── .gitignore             # Excludes node_modules, .env, and flows_cred.json
└── README.md              # This documentation
```

---

## 9. Current Limitations & Handover Checklist

Before running on the live production line, the handover engineer must complete and verify:

* \[ \] **Hardware Verification:** Test all 14 pumps and solenoid valves individually in Manual Mode (check for pump failure and valve leakage).
* \[ \] **Barcode Scanner Integration:** Confirm Node-RED properly receives and parses scanner input before enabling recipe auto-lock.
* \[ \] **Weight / Flow Calibration:** Verify whether a Load Cell or Flow Meter is connected; otherwise complete the 1L–16L time calibration table.
* \[ \] **End-to-End Test:** Run 3 consecutive test cycles with water/approved test fluid before live perfume production.
* \[ \] **Backup & Rollback:** Keep a full offline backup of the previous TIA Portal program, legacy `flows.json`, and MySQL dump.

---

## 10. Author & Handover Information

**Abdallah** — PLC Software Engineer\
GitHub: `@Abdallah142`\
*Prepared for **FlorDor** — All architecture, code, and documentation are structured for seamless handover and future engineering maintenance.*
