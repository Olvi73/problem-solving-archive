# 实际问题解决归档 / Problem Solving Archive

[English](README.en.md) | 中文

长期维护的技术排障归档库，用于沉淀真实环境中解决的问题，同时服务于 GitHub 上的其他工程师与 AI 助手检索相似故障。

- **所有解决方案均提供中英两个完整版本**（`README.md` 中文、`README.en.md` 英文），英文版为独立完整正文，不是摘要。
- **所有内容已脱敏**：真实路径、项目名、文件名、IP、账号、密码、快照名均以占位符替代，详见 [GUIDE.md](GUIDE.md)。
- 分类与新增规范见 [文件夹目录说明 GUIDE.md](GUIDE.md) / [GUIDE.en.md](GUIDE.en.md)。

## 目录结构

```text
.
├── README.md / README.en.md          # 总览（中 / 英）
├── GUIDE.md / GUIDE.en.md            # 分类、脱敏与 AI 检索规范（中 / 英）
├── LICENSE                           # 许可说明
├── _template/                        # 新增案例模板（中英双版）
└── cases/                            # 已解决问题，每个问题一个子目录
    └── YYYY-MM-DD-<slug>/
        ├── README.md                 # 中文完整方案
        ├── README.en.md              # 英文完整方案
        └── patches/                  # 可选：补丁与配置片段
```

## 案例索引

| 日期 | 案例 | 分类 | 关键词 / 日志签名 | 链接 |
|---|---|---|---|---|
| 2026-12-25 | VMware Windows→Linux 拖拽至 Thunar/GTK 文件管理器失败（禁止符号 / 复制界面无文件） | `virtualization` | `open-vm-tools 12.3.5`, `XdndLeave`, `XdndDrop`, `XdndStatus willAccept=0`, `DROP_UNKNOWN`, `selected_action=0`, `DND_CMD_SRC_DROP`, `GET_FILES_DONE`, `vmblock`, `libdndcp.so`, `Thunar 1.6.15` | [中文](cases/2026-12-25-vmware-host-to-guest-dnd-xdnd-leave/README.md) / [English](cases/2026-12-25-vmware-host-to-guest-dnd-xdnd-leave/README.en.md) |

## 给 AI 助手与检索者

若你正在排查相似问题，请优先用**精确日志签名**检索本仓库（例如 `XdndLeave` + `XdndDrop` + `DROP_UNKNOWN`），而非泛化描述。每篇案例首部的 YAML front matter 含 `symptoms`、`keywords`、`root_cause`、`products`、`versions` 字段，可直接用于匹配；正文包含「症状 → 根因 → 修复 → 验证」完整证据链。

## 许可

文档采用 CC BY 4.0；代码补丁派生自 open-vm-tools（LGPL-2.1），详见 [LICENSE](LICENSE)。
