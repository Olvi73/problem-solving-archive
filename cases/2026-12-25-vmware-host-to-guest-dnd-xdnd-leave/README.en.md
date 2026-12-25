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

[中文](README.md) | English

> Sanitization note: all real paths, project directory names, test filenames, staging IDs, snapshot names and environment accounts have been replaced with placeholders. See [GUIDE.en.md](../../GUIDE.en.md). Only open-source component versions, exact log signatures and reproducible command structures are retained.

## 1. TL;DR / One-line Root Cause

`dndcp` in `open-vm-tools 12.3.5` has two timing defects on host→guest drag and drop:

1. **Forbidden cursor**: Thunar / PCManFM calls `gdk_drag_status(0)` (`XdndStatus willAccept=0`) on the first `drag_motion` before it has the URI. `OnMoveMouse` reports `selected_action=0` as `DROP_UNKNOWN` to the host, which shows the forbidden cursor and sends `DND_CMD_SRC_CANCEL`.
2. **Transfer completes but no file appears**: dndcp's URI is backed by vmblock, so the target only sends `willAccept=1` after `DND_CMD_GET_FILES_DONE` unblocks the read. `OnSrcDrop` releases the synthetic mouse button immediately on `DND_CMD_SRC_DROP`, while the cached `XdndStatus` is still `willAccept=0`. GTK's drag source therefore emits **`XdndLeave` instead of `XdndDrop`**, and the file manager never enters `drag_data_received` or the copy job.

**Fix**: filter transient `DROP_UNKNOWN` during active transfer and delay the synthetic button release until the target accepts (`selected_action != 0`). Patch: [`patches/open-vm-tools-12.3.5-dndcp-fix.patch`](patches/open-vm-tools-12.3.5-dndcp-fix.patch).

## 2. Symptoms & Searchable Log Signatures

| Exact log signature | Meaning |
|---|---|
| `selected_action 0x0` / `effect 0x80000000` / `DROP_UNKNOWN` | Transient rejection on first motion, surfaced to host as forbidden cursor |
| `DND_CMD_SRC_CANCEL` | Host cancelled because of `DROP_UNKNOWN` |
| `DND_CMD_SRC_DROP` + `DND_CMD_GET_FILES_DONE` with no file in target | Host wrote the staging file completely, but `XdndDrop` was never delivered |
| `XdndStatus willAccept=0` → `XdndLeave` (no `XdndDrop`) → late `willAccept=1` | Decisive X11 protocol evidence |
| `OnGtkDragDataGet: providing uriList [file:///var/run/vmblock-fuse/blockdir/...` | vmblock-backed URI; target read blocks until `GET_FILES_DONE` |
| Works on desktop, fails into Thunar/PCManFM window | xfdesktop accepts on first frame; GTK file managers accept asynchronously |

**Symptom → Root Cause → Fix Map**

| Observable symptom | Log signature | Root cause and fix |
|---|---|---|
| Red forbidden cursor during drag | `selected_action=0`, `DROP_UNKNOWN` | Filter transient rejection in `OnMoveMouse` |
| Copy progress dialog appears but target directory stays empty | `XdndLeave`, no `XdndDrop`, late `willAccept=1` | Delay button release in `OnSrcDrop` until target accepts |

## 3. Environment & Affected Versions

- Guest: Ubuntu 18.04 / Xubuntu 18.04, XFCE 4.12, Thunar 1.6.15 (GTK3 3.22.30)
- `open-vm-tools 12.3.5.46049 (build-22544099)`, plugin `/usr/lib/x86_64-linux-gnu/open-vm-tools/plugins/vmusr/libdndcp.so`
- Already working: copy/paste, VM → Windows drag, Windows → desktop → desktop into Thunar
- Failing: Windows → Thunar / PCManFM file manager window direct drag

## 4. Troubleshooting Process

### 4.1 Isolation tests

| Step | Result | Conclusion |
|---|---|---|
| Guest→guest drag between two Thunar windows into target dir (37B file) | Success; strace shows full `openat/read/write` | Thunar/GIO local copy works |
| Windows → desktop, then desktop → Thunar (380B file) | Success; MD5 matches source | Host transfer, HGFS staging and vmblock work |
| Direct drag into PCManFM | Same failure; gdb breakpoints show one `drag-data-get` during motion and an action reply, but never `XdndDrop` | Not Thunar-specific; failure is in Xdnd drop delivery |

### 4.2 Ruled-out hypotheses

1. `OnGtkDragLeave` calling `drag_finish` on a mismatched drag context ends Xdnd early — adding a guard removed the forbidden cursor but direct drag still failed, and caused duplicate data requests at the top-left corner; reverted.
2. Thunar shortcuts pane only adds a bookmark — tree pane and main file area blank space failed identically; ruled out.
3. Permissions, vmblock mount, target directory writability — all verified healthy; ruled out.

### 4.3 Decisive evidence: X11 protocol capture

An X11 proxy (`xtrace -k -d :0 -D :99`) routed both vmusr and the target file manager through `:99` to record the full Xdnd exchange (timestamps are Unix epoch seconds):

| Time | Direction | Message | Key field |
|---|---|---|---|
| 1798183326.017 | vmusr → target | `XdndEnter` | source `0x0300000c`, target `0x03200003`, version 5, targets include `text/uri-list` |
| 1798183326.017 | vmusr → target | `XdndPosition` | action `XdndActionCopy` |
| 1798183326.021 | target → vmusr | **`XdndStatus`** | **`willAccept = 0`** (async URI request pending) |
| 1798183326.021 | target → vmusr | `ConvertSelection` | `XdndSelection` / `text/uri-list` |
| 1798183326.022 | vmusr → target | `SelectionNotify` | `file://<VMBLOCK_DIR>/<STAGING_ID>/<TEST_FILE>` |
| 1798183326.753 | host → guest | `DND_CMD_SRC_DROP` | host releases mouse |
| 1798183326.762 | vmusr → target | **`XdndLeave`** | **no `XdndDrop`** |
| 1798183326.837 | host → guest | `DND_CMD_GET_FILES_DONE` | host wrote 380B; dndcp `RemoveBlock()` |
| 1798183326.839 | target → vmusr | `XdndStatus` | `willAccept = 1` (77 ms late) |

## 5. Root Cause Analysis

The failure is the combination of GTK file managers' asynchronous DnD sequence and VMware's vmblock blocking mechanism:

1. Thunar / PCManFM first calls `gdk_drag_status(context, 0, time)` in `drag_motion` before drop data is available, then issues `gtk_drag_get_data()` for `text/uri-list`.
2. dndcp's URI points into `/var/run/vmblock-fuse/blockdir/<id>/<file>`. Until the host finishes writing and reports `DND_CMD_GET_FILES_DONE`, vmblock blocks the target's read; `OnGetFilesDone()` then calls `RemoveBlock()`. Therefore `willAccept=1` arrives after `DND_CMD_SRC_DROP`.
3. `OnSrcDrop()` calls `SendFakeXEvents()` to release the synthetic button immediately upon `SRC_DROP`. GTK's drag source sees the cached `willAccept=0` and sends `XdndLeave` instead of `XdndDrop`.

Dropping onto the desktop works because xfdesktop returns `willAccept=1` on the first `drag_motion`, so GTK emits `XdndDrop` when the button is released.

## 6. Fix

Three changes in `services/plugins/dndcp/dndUIX11.cpp` and `dndGuestBase/dndUIX11.h`:

1. **Filter transient rejection in `OnMoveMouse`**: while a host→guest file transfer is in progress and `effect == DROP_UNKNOWN`, do not call `SourceUpdateFeedback(DROP_UNKNOWN)`, eliminating the forbidden cursor and spurious cancellation.
2. **Delay synthetic button release in `OnSrcDrop`**: if `gdk_drag_context_get_selected_action(mDragCtx) == 0` during an active transfer, start a 20 ms polling timer (`CheckPendingDrop` → `CompleteSrcDrop`) and release the button only when `selected_action != 0` or a 2000 ms timeout fallback fires; `ResetUI()` disposes of the timer.
3. **Stop detection-window stealing at drop time**: remove `OnUpdateDetWnd(true, mOrigin...)` from `OnSrcDrop()` so the detection window is not raised and the pointer is not warped to `(2,2)`; `OnGtkDragLeave` skips `drag_finish` while an HG drag is active.

Build and install:

```bash
cd <SRC_TREE>/services/plugins/dndcp
make -j2 libdndcp.la GLIB_CFLAGS='-I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include'
sudo install -m 0755 .libs/libdndcp.so <VMUSR_PLUGIN_DIR>/libdndcp.so
DISPLAY=:0 setsid bash /tmp/fix-dnd   # restart vmusr user agent
```

Patch: [`patches/open-vm-tools-12.3.5-dndcp-fix.patch`](patches/open-vm-tools-12.3.5-dndcp-fix.patch). Fixed library SHA-256: `ecd9411bd683dab57d619966e7e97d6c874f0caa97dc31bc1d95b53e10f2c355`.

## 7. Verification

| Run | Target window | Waited for target acceptance | Result |
|---|---|---|---|
| 1 | PCManFM | 62 ms, action `0x4` (COPY) | Success, 380B |
| 2 | PCManFM | 62 ms, action `0x4` (COPY) | Success, 380B |
| 3 | Thunar (`<PROJECT_NAME>`) | 82 ms, action `0x4` (COPY) | Success, 380B |

All three copies of `<PROJECT_DIR>/<TEST_FILE>` had MD5 `dcafba02fc0d32f4400703b8ffcc5d6e`, identical to the Windows source `<WORK_DIR>\<TEST_FILE>`. Logs confirmed `OnSrcDrop: waiting for target XdndStatus accept` and `CheckPendingDrop: releasing pending drop, action 0x4`, with zero `SRC_CANCEL` and no forbidden cursor.

## 8. Scope & Maintenance Notes

- Applies to host→guest drags using vmblock-backed staging URIs, especially GTK3 file managers (Thunar, PCManFM) that reply `XdndStatus willAccept=0` first and accept asynchronously.
- The 2000 ms timeout fallback prevents the drag from hanging if the target never accepts; behavior falls back to the original on timeout.
- Re-apply the patch if an open-vm-tools upgrade overwrites `libdndcp.so`.
- For debugging, temporarily set `vmusr.level = debug` under `[logging]` in `/etc/vmware-tools/tools.conf`, then restore the original configuration and delete logs afterwards to avoid leaking real paths.
