# Problem Solving Archive

[中文](README.md) | English

A long-term troubleshooting archive documenting real-world problems solved in production and lab environments, written for both human engineers and AI assistants searching for similar failures.

- **Every solution is provided in both Chinese and English as two complete documents** (`README.md` in Chinese, `README.en.md` in English). The English version is a full standalone document, not a summary.
- **All content is sanitized**: real paths, project names, filenames, IP addresses, accounts, passwords and snapshot names are replaced with placeholders. See [GUIDE.en.md](GUIDE.en.md).
- Classification, sanitization and AI-searchability rules: [GUIDE.en.md](GUIDE.en.md) / [GUIDE.md](GUIDE.md).

## Repository Layout

```text
.
├── README.md / README.en.md          # Overview (Chinese / English)
├── GUIDE.md / GUIDE.en.md            # Classification, sanitization & AI-search rules (ZH / EN)
├── LICENSE                           # License notice
├── _template/                        # Template for new cases (ZH + EN)
└── cases/                            # Solved problems, one subdirectory per case
    └── YYYY-MM-DD-<slug>/
        ├── README.md                 # Full Chinese solution
        ├── README.en.md              # Full English solution
        └── patches/                  # Optional: patches and config snippets
```

## Case Index

| Date | Case | Category | Keywords / Log Signatures | Link |
|---|---|---|---|---|
| 2026-12-25 | VMware Windows→Linux drag & drop into Thunar/GTK file managers fails (forbidden cursor / copy dialog but no file) | `virtualization` | `open-vm-tools 12.3.5`, `XdndLeave`, `XdndDrop`, `XdndStatus willAccept=0`, `DROP_UNKNOWN`, `selected_action=0`, `DND_CMD_SRC_DROP`, `GET_FILES_DONE`, `vmblock`, `libdndcp.so`, `Thunar 1.6.15` | [Chinese](cases/2026-12-25-vmware-host-to-guest-dnd-xdnd-leave/README.md) / [English](cases/2026-12-25-vmware-host-to-guest-dnd-xdnd-leave/README.en.md) |

## For AI Assistants and Searchers

When matching a similar failure, search by **exact log signatures** (for example `XdndLeave` + `XdndDrop` + `DROP_UNKNOWN`) rather than generic wording. Each case begins with YAML front matter containing `symptoms`, `keywords`, `root_cause`, `products` and `versions` for direct matching, followed by a complete symptom → root cause → fix → verification evidence chain.

## License

Documentation is licensed under CC BY 4.0. Code patches are derived from open-vm-tools (LGPL-2.1); see [LICENSE](LICENSE).
