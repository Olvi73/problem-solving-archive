# Directory Guide, Sanitization & AI-Searchability Rules

[中文](GUIDE.md) | English

This is the long-term maintenance specification for the archive. Follow it before adding any new solution so that **classification stays consistent, personal information never leaks, and AI assistants / search engines can find the entry reliably**.

---

## 1. Directory Structure & Classification

```text
.
├── README.md / README.en.md          # Overview + case index (ZH / EN)
├── GUIDE.md / GUIDE.en.md            # This specification (ZH / EN)
├── LICENSE                           # License notice
├── _template/                        # Template for new cases (README.md + README.en.md)
└── cases/                            # All solved problems, flat layout
    └── YYYY-MM-DD-<slug>/
        ├── README.md                 # Full Chinese solution (required)
        ├── README.en.md              # Full English solution (required)
        └── patches/                  # Optional: patches, snippets, minimal repro
```

**Classification rule: flat directories + metadata tags**, no nested category folders.

- Directory name: `YYYY-MM-DD-<lowercase-kebab-slug>`, using the resolution date and a slug condensed from product + symptom + key error signature, e.g. `2026-12-25-vmware-host-to-guest-dnd-xdnd-leave`.
- Logical category goes into front matter field `category`. Suggested values: `virtualization`, `embedded`, `build-toolchain`, `network`, `protocol`, `desktop-linux`, `windows`, `tooling`, `other`.
- Cross-domain issues (e.g. serial protocol debugging inside a VM) do not need to fit one folder; express them with `category` + `tags` + `products`.
- For every new case, append one row to the case index table in both root `README.md` and `README.en.md`, including bilingual titles, category, keywords and links.

### Repository Topics Policy

Repository-level Topics describe **the purpose of the whole archive**, not the product of a single case. Use only generic tags so they remain valid as cases from other domains are added:

`troubleshooting`, `knowledge-base`, `documentation`, `problem-solving`, `engineering-notes`, `bilingual`, `ai-friendly`, `debug`, `postmortem`, `tech-notes`

Specific products, versions, symptoms and exact log signatures belong in each case's `title`, `keywords`, `symptoms`, `category`, `tags` and the root case index, to be matched by full-text and code search — **not in repository Topics**.

---

## 2. Adding a New Case

1. Copy `_template/README.md` and `_template/README.en.md` into `cases/YYYY-MM-DD-<slug>/`.
2. Fill in both front matter blocks and both bodies; **write complete standalone content in both languages** with matching sections.
3. Sanitize according to Section 3 and confirm zero hits with the self-check command.
4. Verify title keywords, log signatures and retrieval structure per Section 4.
5. Update the case index in both root README files, then commit and push.

---

## 3. Sanitization Rules (Prevent Personal Information Leaks)

### 3.1 Values that MUST be replaced

| Information type | Example | Placeholder |
|---|---|---|
| Local working dir, home dir, desktop dir | Real disk paths | `<WORK_DIR>`, `<HOME_DIR>`, `<DESKTOP_DIR>` |
| Company name, internal project name, codename, build target dir | Internal identifiers | `<PROJECT_DIR>`, `<PROJECT_NAME>`, `<ORG>` |
| Test filenames, sample data names, snapshot names | Names with personal/project cues | `<TEST_FILE>`, `<SAMPLE_FILE>`, `<SNAPSHOT_NAME>` |
| IP addresses, hostnames, domains, MACs | Internal network identifiers | `<GUEST_IP>`, `<HOST_IP>`, `<HOSTNAME>` |
| Usernames, accounts, passwords, SSH keys, tokens | Credentials | `<USER>`, `<PASSWORD>`, `<TOKEN>` |
| Random staging IDs, session IDs, log paths | Random directory names | `<STAGING_ID>`, `<SESSION_ID>`, `<LOG_FILE>` |

In Markdown bodies, **always wrap placeholders in backticks** (e.g. `` `<PROJECT_DIR>` ``) so renderers do not treat them as HTML tags.

### 3.2 Never upload

- Raw debug logs, strace / ltrace / gdb / xtrace captures, system logs (they contain real paths, filenames, usernames, internal IPs).
- Desktop or window screenshots, chat or ticket screenshots (UI text reveals project information).
- Project source code, build artifacts, original configuration files, `.bash_history`, `.env`, credentials or tokens.
- Host VM logs, VM disk paths, snapshot names and locations.

When evidence is needed, reconstruct it as **sanitized protocol/message sequences, command templates and result criteria** (e.g. an Xdnd message table, MD5 equality, waited milliseconds).

### 3.3 Safe to keep

Open-source product names and versions (`open-vm-tools 12.3.5`, `Thunar 1.6.15`, `GTK3 3.22.30`), exact log signatures and function/message names (`XdndLeave`, `DROP_UNKNOWN`, `OnSrcDrop`), X11 window IDs, MD5/SHA checksums, timestamps, generic system paths (`/var/run/vmblock-fuse`), reproducible command templates.

### 3.4 Pre-commit self-check

```bash
# Run from repository root; add actual usernames / project names / company keywords from the session
grep -RInE '192\.168\.|10\.[0-9]+\.|/home/[A-Za-z0-9_-]+|C:\\Users\\|[A-Za-z0-9._-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}|password\s*=' .
```

Also read through the result manually: check code blocks, tables, front matter, patch headers and links for leftover real paths or names. If a patch header contains a temporary path, normalize it to `--- a/<filename>`.

---

## 4. AI-Searchability Rules

Goal: when GitHub search, web search or an AI assistant sees only an error message or symptom, it should land directly on a working fix.

### 4.1 Title formula (one Chinese, one English)

```text
<Product> <Version> <Symptom / Exact Error Signature> — <One-line Root Cause>
```

Example: `VMware open-vm-tools 12.3.5 Drag & Drop into GTK File Managers Fails (XdndLeave instead of XdndDrop) — OnSrcDrop Releases Synthetic Button Too Early`

Include product, version, symptom, exact signature and root cause in both languages.

### 4.2 YAML front matter (required)

```yaml
---
title: "<Chinese title with symptom and exact log signature>"
title_en: "<English title with symptom and exact log signature>"
date: YYYY-MM-DD
category: virtualization
products: [Product A, Product B]
versions: ["x.y.z"]
tags: [tag1, tag2]
keywords: ["exact log signature", "function_name", "ERROR_CODE", "symptom phrase"]
symptoms: ["symptom 1", "symptom 2"]
root_cause: "<One-line root cause>"
fix: "<One-line fix>"
sanitized: true
---
```

Keep **exact log signatures, function names, message names and error codes verbatim** in `keywords` and `symptoms`; these are the main literal and semantic matching anchors. Include bilingual synonyms (e.g. `禁止符号` / `forbidden cursor`).

### 4.3 Fixed section structure (mapped 1:1 across languages)

1. `TL;DR / One-line root cause`
2. `Symptoms & Searchable Log Signatures` (table: signature → meaning)
3. `Environment & Affected Versions` (open-source components and versions only)
4. `Troubleshooting Process` (isolation → ruled-out hypotheses → decisive evidence)
5. `Root Cause Analysis` (protocol / call sequence table)
6. `Fix` (code changes + reproducible commands + patch link)
7. `Verification` (criteria such as MD5 equality, zero cancellations)
8. `Scope & Maintenance Notes`

### 4.4 Bilingual parity requirement

- `README.md` and `README.en.md` must each be **complete standalone documents** with identical sections, tables, commands and patch links.
- Never put only a summary or "see Chinese version" in the English file, and never leave key details only in the English file.
- Keep titles, keywords and log signatures consistent across both versions for cross-language retrieval.

### 4.5 Writing for high recall

- Preserve machine-matchable evidence: exact error text, numbers, state transitions, sequence tables, key command output lines.
- Include a **symptom → root cause → fix** mapping table that translates user phrasing (e.g. "forbidden cursor", "copy dialog appears but no file") into log signatures and technical causes.
- Document **ruled-out hypotheses** explicitly so other AI assistants do not repeat dead ends.
- Use relative in-repo links to patches so they survive repository moves.

---

## 5. Pre-commit Checklist

- [ ] Directory name matches `YYYY-MM-DD-<slug>` and lives under `cases/`
- [ ] `README.md` and `README.en.md` are both complete with matching sections
- [ ] Both have YAML front matter with `keywords`, `symptoms`, `root_cause`, `sanitized: true`
- [ ] Titles and keywords include product, version, symptom and exact log signatures
- [ ] Self-check command returns zero hits, and manual review finds no real paths/names/credentials
- [ ] No raw logs, screenshots, source code or original config files uploaded
- [ ] Case index updated in both root README files
