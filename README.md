# WMS Snippets

A shared collection of small, reusable code examples and templates for working with **OCLC WorldShare Management Services (WMS)** data, APIs, and integrations.  
These snippets are intended for quick reference and adaptation by Appalachian College Association (ACA) member libraries and IT staff.

---

## 📚 Purpose

This repository provides examples for:

- Formatting and preparing **patron data files** for OCLC SFTP upload  
- Automating **circulation** tasks and related workflows
- Creating **custom Discovery search widgets** for library websites
- Demonstrating quick fixes or prototypes that don't require a full repository

Each snippet is meant to be *standalone and lightweight*, with inline comments explaining key steps.

---

## 🗂️ Repository Structure

```
wms-snippets/
├── circulation/
│   ├── calculateExpiry.java
│   └── calculate-expiry.py
├── discovery/
│   ├── README.md          ← widget documentation
│   ├── wvb-01-standard.html
│   ├── wvb-02-custom-dblist.html
│   ├── wvb-03-custom-dblist-icons.html
│   └── wvb-db-list-edit-20260831.html   ← live-site backup
└── README.md
```

### Current Contents

- **circulation/** - Patron data preparation, expiration date formatting, and small automation tasks
- **discovery/** - Custom OCLC WorldShare Discovery search widgets with enhanced functionality. This folder has its own [README](discovery/README.md).

Additional folders (e.g., for API and metadata snippets) may be added in the future.

---

## 💻 Example: Patron Expiration Date Snippet

**Files:**
- `circulation/calculate-expiry.py`  
- `circulation/calculateExpiry.java`  

**Description:**  
Calculates a patron expiration date equal to **December 31 of the current year + 5 years**, formatted as  
`YYYY-MM-DDThh:mm:ss` for inclusion in OCLC Circulation patron load files.

Example output:
```
2030-12-31T00:00:00
```

---

## 🔍 Discovery Search Widgets

**Location:** [`discovery/`](discovery/) — documented separately in **[discovery/README.md](discovery/README.md)**

Custom HTML/JavaScript widgets for OCLC WorldShare Discovery integration, built from OCLC's Search Box Generator output.

The Discovery README is the authoritative reference for that folder and covers the standard and optional modifications, the file naming convention, usage instructions, the current widget inventory, and how ACA member libraries can request a custom widget.

---

## 🧩 Maintenance

This repository has a single maintainer on the ACA IT team, so updates are committed
directly to `main` — there is no pull request or review step to wait on.

Conventions followed here:

1. Snippets live in the most relevant subfolder (or a new one if none fits).  
2. Each snippet carries a **brief header comment** describing its purpose and usage.  
3. Filenames are descriptive and predictable (e.g., `calculateExpiry.java`, `wvb-01-standard.html`).

**Questions, corrections, or requests?** ACA member libraries and staff are welcome to
[open an issue](../../issues) or contact ACA IT directly — no GitHub account required for
the latter.

---

## 🧾 License

Unless otherwise noted, all snippets in this repository are released under the  
[MIT License](https://opensource.org/licenses/MIT), allowing reuse and adaptation with attribution.
