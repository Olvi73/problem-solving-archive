---
title: "VMware open-vm-tools 12.3.5 Windows→Linux 拖拽至 Thunar/GTK 文件管理器失败（XdndLeave 代替 XdndDrop）— OnSrcDrop 过早释放合成按键"
title_en: "VMware open-vm-tools 12.3.5 Windows to Linux Drag & Drop into Thunar/GTK File Managers Fails (XdndLeave instead of XdndDrop) — OnSrcDrop Releases Synthetic Button Too Early"
date: 2026-12-25
category: virtualization
products: [VMware Workstation, open-vm-tools, Ubuntu 18.04, Xubuntu 18.04, Thunar, PCManFM]
versions: ["open-vm-tools 12.3.5.46049", "Thunar 1.6.15", "GTK3 3.22.30", "XFCE 4.12"]
tags: [vmware, drag-and-drop, xdnd, gtk3, vmblock, libdndcp, thunar, ubuntu]
keywords: ["XdndLeave", "XdndDrop", "XdndStatus willAccept=0", "gdk_drag_status", "gtk_drag_get_data", "selected_action=0", "DROP_UNKNOWN", "DND_CMD_SRC_CANCEL", "DND_CMD_SRC_DROP", "DND_CMD_GET_FILES_DONE", "OnSrcDrop", "OnMoveMouse", "OnGtkDragDataGet", "vmblock", "libdndcp.so", "forbidden cursor", "red prohibition icon", "禁止符号", "复制界面但没有文件", "drag and drop no file copied"]
symptoms: ["拖到 Thunar/PCManFM 窗口出现红色禁止符号并取消", "弹出复制进度界面但目标目录无文件", "文件只出现在 VMware 暂存目录", "拖到桌面正常但直拖文件管理器窗口失败"]
root_cause: "目标 GTK 文件管理器首次 drag_motion 回 XdndStatus willAccept=0，异步 URI 请求被 vmblock 阻塞至 GET_FILES_DONE 才回 willAccept=1；dndcp 的 OnSrcDrop 收到 SRC_DROP 即释放合成按键，GTK 据缓存的 willAccept=0 发出 XdndLeave 而非 XdndDrop"
fix: "在 OnMoveMouse 过滤传输期瞬态 DROP_UNKNOWN，并在 OnSrcDrop 延迟释放合成按键直到目标 selected_action 非零（20ms 轮询，2000ms 超时兜底）"
sanitized: true
---

[English](README.en.md) | 中文

> 脱敏声明：真实路径、项目目录名、测试文件名、暂存 ID、快照名与环境账号均已替换为占位符，详见 [GUIDE.md](../../GUIDE.md)。仅保留开源组件版本、精确日志签名与可复现命令结构。

## 1. TL;DR / 一句话根因

`open-vm-tools 12.3.5` 的 `dndcp` 在 host→guest 拖拽中存在两处时序缺陷：

1. **禁止符号**：Thunar / PCManFM 首次 `drag_motion` 尚未拿到 URI，先回 `gdk_drag_status(0)`（`XdndStatus willAccept=0`），`OnMoveMouse` 将 `selected_action=0` 作为 `DROP_UNKNOWN` 回传 host，host 显示禁止符号并发送 `DND_CMD_SRC_CANCEL`。
2. **传了却不落地**：dndcp 提供的 URI 位于 vmblock 上，目标读到 `DND_CMD_GET_FILES_DONE` 解除阻塞后才回 `willAccept=1`；而 `OnSrcDrop` 收到 `DND_CMD_SRC_DROP` 立即释放合成鼠标键，GTK 按当时缓存的 `willAccept=0` 发出 **`XdndLeave` 而不是 `XdndDrop`**，文件管理器从未进入 `drag_data_received` 与复制流程。

**修复**：过滤传输期瞬态 `DROP_UNKNOWN`，并将合成按键释放延迟到目标接受（`selected_action != 0`）之后再执行。补丁：[`patches/open-vm-tools-12.3.5-dndcp-fix.patch`](patches/open-vm-tools-12.3.5-dndcp-fix.patch)。

## 2. 症状与可检索日志签名

| 日志签名 / 报错原文 | 含义 |
|---|---|
| `selected_action 0x0` / `effect 0x80000000` / `DROP_UNKNOWN` | Thunar 首次 motion 的瞬态拒绝，被回传 host 变成禁止符号 |
| `DND_CMD_SRC_CANCEL` | host 因 `DROP_UNKNOWN` 取消拖拽 |
| `DND_CMD_SRC_DROP` + `DND_CMD_GET_FILES_DONE` 但目标目录无文件 | host 已完整写入暂存文件，但 `XdndDrop` 未投递 |
| `XdndStatus willAccept=0` → `XdndLeave`（无 `XdndDrop`）→ 迟到 `willAccept=1` | 决定性 X11 协议证据 |
| `OnGtkDragDataGet: providing uriList [file:///var/run/vmblock-fuse/blockdir/...` | vmblock 支撑的 URI，目标读取阻塞至 `GET_FILES_DONE` |
| 拖到桌面成功、拖进 Thunar/PCManFM 失败 | xfdesktop 第一帧即回 `willAccept=1`，GTK 文件管理器为异步接受 |

**症状 → 根因 → 修复映射**

| 用户可观察现象 | 对应日志签名 | 根因与修复 |
|---|---|---|
| 拖动时出现红色禁止符号 | `selected_action=0`、`DROP_UNKNOWN` | `OnMoveMouse` 过滤传输中瞬态拒绝 |
| 出现复制进度界面但目标目录无文件 | `XdndLeave`、无 `XdndDrop`、迟到 `willAccept=1` | `OnSrcDrop` 延迟释放按键至目标接受 |

## 3. 环境与适用版本

- Guest：Ubuntu 18.04 / Xubuntu 18.04，XFCE 4.12，Thunar 1.6.15（GTK3 3.22.30）
- `open-vm-tools 12.3.5.46049 (build-22544099)`，插件 `/usr/lib/x86_64-linux-gnu/open-vm-tools/plugins/vmusr/libdndcp.so`
- 已正常：复制粘贴、VM → Windows 拖拽、Windows → 桌面 → 桌面拖进 Thunar
- 故障：Windows → Thunar / PCManFM 文件管理器窗口直拖

## 4. 排查过程

### 4.1 隔离验证（缩小故障范围）

| 步骤 | 结果 | 结论 |
|---|---|---|
| VM 内两个 Thunar 窗口间本地拖拽（37B 文件）到目标目录 | 成功，strace 见完整 `openat/read/write` | Thunar/GIO 本地复制正常 |
| Windows → VM 桌面，再从桌面拖进 Thunar（380B 文件） | 成功，MD5 与源文件一致 | 宿主传输、HGFS 写暂存、vmblock 正常 |
| 换用 PCManFM 直拖 | 同样失败；gdb 断点显示 motion 阶段收到一次 `drag-data-get` 并回送 action，但从未收到 `XdndDrop` | 非 Thunar 独有，故障在 Xdnd drop 投递 |

### 4.2 排除的错误假设

1. `OnGtkDragLeave` 对不匹配 drag context 调用 `drag_finish` 提前终止 Xdnd —— 加入保护后禁止符号消失但直拖仍不落地，且引入左上角重复请求数据的副作用，已回退。
2. Thunar 快捷方式侧栏只加书签不复制文件 —— 树形侧栏、主文件区空白同样失败，排除。
3. 权限、vmblock 挂载、目标目录可写性 —— 均实测正常，排除。

### 4.3 决定性证据：X11 协议抓取

用 `xtrace -k -d :0 -D :99` 建立 X11 代理，让 vmusr 与目标文件管理器均连到 `:99`，记录完整 Xdnd 报文（时间为 Unix epoch 秒）：

| 时间 | 方向 | 报文 | 关键字段 |
|---|---|---|---|
| 1798183326.017 | vmusr → 目标 | `XdndEnter` | source `0x0300000c`，target `0x03200003`，version 5，targets 含 `text/uri-list` |
| 1798183326.017 | vmusr → 目标 | `XdndPosition` | action `XdndActionCopy` |
| 1798183326.021 | 目标 → vmusr | **`XdndStatus`** | **`willAccept = 0`**（异步 URI 请求未就绪） |
| 1798183326.021 | 目标 → vmusr | `ConvertSelection` | `XdndSelection` / `text/uri-list` |
| 1798183326.022 | vmusr → 目标 | `SelectionNotify` | `file://<VMBLOCK_DIR>/<STAGING_ID>/<TEST_FILE>` |
| 1798183326.753 | host → guest | `DND_CMD_SRC_DROP` | host 释放鼠标 |
| 1798183326.762 | vmusr → 目标 | **`XdndLeave`** | **没有 `XdndDrop`** |
| 1798183326.837 | host → guest | `DND_CMD_GET_FILES_DONE` | host 写完 380B，dndcp `RemoveBlock()` |
| 1798183326.839 | 目标 → vmusr | `XdndStatus` | `willAccept = 1`（迟到 77ms） |

## 5. 根因分析

故障由 GTK 文件管理器异步 DnD 时序与 VMware vmblock 阻塞机制叠加造成：

1. Thunar / PCManFM 在 `drag_motion` 尚未取得 drop 数据时先调用 `gdk_drag_status(context, 0, time)`，随后发起 `gtk_drag_get_data()` 请求 `text/uri-list`。
2. dndcp 给出的 URI 指向 `/var/run/vmblock-fuse/blockdir/<id>/<file>`，在 host 写完文件并回报 `DND_CMD_GET_FILES_DONE` 前，vmblock 阻塞目标读取；`OnGetFilesDone()` 才调用 `RemoveBlock()`。因此 `willAccept=1` 晚于 `DND_CMD_SRC_DROP`。
3. `OnSrcDrop()` 收到 `SRC_DROP` 后立即调用 `SendFakeXEvents()` 释放合成按键，GTK drag source 依据缓存的 `willAccept=0` 发送 `XdndLeave` 而非 `XdndDrop`。

拖到桌面成功的原因：xfdesktop 在首帧 `drag_motion` 即回 `willAccept=1`，按键释放时 GTK 正常发出 `XdndDrop`。

## 6. 修复方法

修改 `services/plugins/dndcp/dndUIX11.cpp` 与 `dndGuestBase/dndUIX11.h`，共三处：

1. **`OnMoveMouse` 过滤瞬态拒绝**：host→guest 文件传输进行中若 `effect == DROP_UNKNOWN`，不向 host 回传 `SourceUpdateFeedback(DROP_UNKNOWN)`，消除禁止符号与误取消。
2. **`OnSrcDrop` 延迟释放合成按键**：若当前 `gdk_drag_context_get_selected_action(mDragCtx) == 0` 且仍在文件传输中，挂起 20ms 定时器轮询 `selected_action`；收到目标接受（`action != 0`）或 2000ms 超时兜底后再调用 `SendFakeXEvents()` 释放按键并隐藏检测窗口（`CheckPendingDrop` → `CompleteSrcDrop`）；`ResetUI()` 清理定时器。
3. **去掉 drop 时的检测窗口抢占**：`OnSrcDrop()` 不再调用 `OnUpdateDetWnd(true, mOrigin...)`，避免检测窗口显示/提升并把指针拉到 `(2,2)` 抢走 Xdnd 目标；`OnGtkDragLeave` 在活跃 HG 拖拽期间跳过 `drag_finish`。

编译与安装：

```bash
cd <SRC_TREE>/services/plugins/dndcp
make -j2 libdndcp.la GLIB_CFLAGS='-I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include'
sudo install -m 0755 .libs/libdndcp.so <VMUSR_PLUGIN_DIR>/libdndcp.so
DISPLAY=:0 setsid bash /tmp/fix-dnd   # 重启 vmusr 用户态代理
```

补丁：[`patches/open-vm-tools-12.3.5-dndcp-fix.patch`](patches/open-vm-tools-12.3.5-dndcp-fix.patch)。修复版库 SHA-256：`ecd9411bd683dab57d619966e7e97d6c874f0caa97dc31bc1d95b53e10f2c355`。

## 7. 验证结果

| 轮次 | 目标窗口 | 等待目标接受 | 结果 |
|---|---|---|---|
| 1 | PCManFM | 62ms，action `0x4` (COPY) | 成功，380B |
| 2 | PCManFM | 62ms，action `0x4` (COPY) | 成功，380B |
| 3 | Thunar（`<PROJECT_NAME>`） | 82ms，action `0x4` (COPY) | 成功，380B |

三次落地文件 `<PROJECT_DIR>/<TEST_FILE>` 的 MD5 均为 `dcafba02fc0d32f4400703b8ffcc5d6e`，与 Windows 源文件 `<WORK_DIR>\<TEST_FILE>` 完全一致。日志命中 `OnSrcDrop: waiting for target XdndStatus accept`、`CheckPendingDrop: releasing pending drop, action 0x4`，零次 `SRC_CANCEL`，禁止符号消失。

## 8. 适用范围与维护注意事项

- 适用于使用 vmblock 暂存 URI 的 host→guest 拖拽，尤其是 GTK3 文件管理器（Thunar、PCManFM 等）出现 `XdndStatus willAccept=0` 后异步接受的场景。
- 2000ms 超时兜底保证目标永不接受时不会挂死拖拽；目标在超时内未就绪则退回原行为。
- 若日后 open-vm-tools 升级覆盖 `libdndcp.so`，需重新应用本补丁。
- 调试时可临时在 `/etc/vmware-tools/tools.conf` 启用 `[logging]` 的 `vmusr.level = debug`，排障后恢复原配置并清理日志（避免泄露真实路径）。
