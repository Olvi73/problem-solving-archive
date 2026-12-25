# 文件夹目录说明、脱敏与 AI 检索规范

[English](GUIDE.en.md) | 中文

本文件是本归档库的长期维护规范。新增任何解决方案前请按本文执行，确保**分类一致、个人信息零泄露、AI 与搜索引擎可高效命中**。

---

## 1. 目录结构与分类规则

```text
.
├── README.md / README.en.md          # 总览 + 案例索引表（中 / 英）
├── GUIDE.md / GUIDE.en.md            # 本规范（中 / 英）
├── LICENSE                           # 许可说明
├── _template/                        # 新案例模板（README.md + README.en.md）
└── cases/                            # 所有已解决问题，扁平存放
    └── YYYY-MM-DD-<slug>/
        ├── README.md                 # 中文完整方案（必选）
        ├── README.en.md              # 英文完整方案（必选）
        └── patches/                  # 可选：补丁、配置片段、脱敏后的最小复现脚本
```

**分类原则：扁平目录 + 标签元数据**，不按领域建多级子目录。

- 目录名格式：`YYYY-MM-DD-<英文小写连字符 slug>`，日期为问题解决日期，slug 由「产品 + 症状 + 关键报错」浓缩而成，例如 `2026-12-25-vmware-host-to-guest-dnd-xdnd-leave`。
- 逻辑分类写在每篇 front matter 的 `category` 字段，建议取值：`virtualization`、`embedded`、`build-toolchain`、`network`、`protocol`、`desktop-linux`、`windows`、`tooling`、`other`。
- 跨领域问题（如虚拟机内的串口协议调试）不必强行归入单一目录，用 `category` + `tags` + `products` 组合表达。
- 每新增一篇，同步在根目录 `README.md` 与 `README.en.md` 的「案例索引」表追加一行，包含中英标题、分类、关键词与双语链接。

### 仓库 Topics 规范

仓库级 Topics 描述的是**整个归档库的定位**，而不是某篇案例的产品，因此只使用通用标签，避免后续新增其他领域案例时失效：

`troubleshooting`, `knowledge-base`, `documentation`, `problem-solving`, `engineering-notes`, `bilingual`, `ai-friendly`, `debug`, `postmortem`, `tech-notes`

具体产品、版本、症状与精确日志签名写在案例的 `title`、`keywords`、`symptoms`、`category`、`tags` 以及根目录案例索引表中，由全文与代码检索命中，**不放入仓库 Topics**。

---

## 2. 新增案例流程

1. 复制 `_template/README.md` 与 `_template/README.en.md` 到 `cases/YYYY-MM-DD-<slug>/`。
2. 填写两份 front matter 与正文，**中英两版都要写完整正文**，章节一一对应。
3. 按第 3 节做脱敏，并按自检命令确认敏感串命中为 0。
4. 按第 4 节核对标题关键词、日志签名与检索结构。
5. 更新根目录两个 README 的案例索引表，提交并推送。

---

## 3. 脱敏规范（防止个人信息泄露）

### 3.1 必须替换的信息

| 信息类型 | 示例 | 统一占位符 |
|---|---|---|
| 本机工作目录、用户主目录、桌面目录 | 真实磁盘路径 | `<WORK_DIR>`、`<HOME_DIR>`、`<DESKTOP_DIR>` |
| 公司名、内部项目名、产品代号、构建目标目录 | 内部工程名称 | `<PROJECT_DIR>`、`<PROJECT_NAME>`、`<ORG>` |
| 测试文件名、示例数据名、快照名 | 含个人/项目特征的文件名 | `<TEST_FILE>`、`<SAMPLE_FILE>`、`<SNAPSHOT_NAME>` |
| IP 地址、主机名、域名、MAC | 内网 IP、主机名 | `<GUEST_IP>`、`<HOST_IP>`、`<HOSTNAME>` |
| 用户名、账号、密码、SSH 密钥、Token | 登录凭据 | `<USER>`、`<PASSWORD>`、`<TOKEN>` |
| 暂存随机 ID、会话 ID、日志路径 | 随机目录名 | `<STAGING_ID>`、`<SESSION_ID>`、`<LOG_FILE>` |

占位符在 Markdown 正文中**必须用反引号包裹**（如 `` `<PROJECT_DIR>` ``），否则会被渲染器当作 HTML 标签吞掉。

### 3.2 禁止上传的内容

- 原始调试日志、strace / ltrace / gdb / xtrace 抓包、系统日志（常含真实路径、文件名、用户名、内网 IP）。
- 桌面截图、窗口截图、聊天或工单截图（含界面文字与项目信息）。
- 项目源码、构建产物、配置文件原档、`.bash_history`、`.env`、凭据或令牌。
- 宿主机虚拟机日志、虚拟机磁盘路径、快照名称与位置。

需要保留证据时，只摘录**已脱敏的关键报文时序、命令模板和结果判据**（如 Xdnd 报文表、MD5 一致性、等待耗时），用文字重建证据链。

### 3.3 可以保留的信息

开源软件名称与版本号（如 `open-vm-tools 12.3.5`、`Thunar 1.6.15`、`GTK3 3.22.30`）、精确日志签名与函数/消息名（如 `XdndLeave`、`DROP_UNKNOWN`、`OnSrcDrop`）、X11 窗口 ID、MD5/SHA 校验值、时间戳、通用系统路径（如 `/var/run/vmblock-fuse`）、可复现命令模板。

### 3.4 提交前自检

```bash
# 在仓库根目录执行通用规则扫描；并按本次环境补充真实用户名/项目名/公司名的关键字
grep -RInE '192\.168\.|10\.[0-9]+\.|/home/[A-Za-z0-9_-]+|C:\\Users\\|[A-Za-z0-9._-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}|password\s*=' .
```

同时人工通读一遍：检查代码块、表格、front matter、补丁文件头与链接中是否残留真实路径或名称。补丁文件头如含临时路径，改为 `--- a/<文件名>`。

---

## 4. AI 检索友好化规范

目标是让 GitHub 搜索、搜索引擎与 AI 助手在只看到报错日志或现象时，就能直接命中本仓库并拿到可执行的修复方案。

### 4.1 标题公式（中英各一）

```text
<产品或平台> <版本> <症状 / 精确报错签名> — <根因一句话>
```

示例：`VMware open-vm-tools 12.3.5 拖拽至 GTK 文件管理器失败（XdndLeave 代替 XdndDrop）— OnSrcDrop 过早释放合成按键`

英文标题同样包含产品、版本、症状、精确报错签名与根因，不省略版本号。

### 4.2 YAML front matter（必填）

```yaml
---
title: "<中文标题，含症状与报错签名>"
title_en: "<English title with symptom and exact log signature>"
date: YYYY-MM-DD
category: virtualization
products: [Product A, Product B]
versions: ["x.y.z"]
tags: [tag1, tag2]
keywords: ["exact log signature", "function_name", "ERROR_CODE", "中文症状词"]
symptoms: ["现象1", "现象2"]
root_cause: "<一句话根因>"
fix: "<一句话修复>"
sanitized: true
---
```

`keywords` 与 `symptoms` 中**原样保留精确日志签名、函数名、消息名与错误码**，这是 AI 语义与字面检索的主要命中点；同时并列中英同义词（如 `禁止符号` / `forbidden cursor`）。

### 4.3 固定章节结构（中英一一对应）

1. `TL;DR / 一句话根因`
2. `症状与可检索日志签名`（表格列出签名 → 含义）
3. `环境与适用版本`（仅开源组件与版本）
4. `排查过程`（隔离验证 → 排除项 → 决定性证据）
5. `根因分析`（含协议/调用时序表）
6. `修复方法`（改动点 + 可复现命令 + 补丁链接）
7. `验证结果`（结果判据，如 MD5 一致、零取消）
8. `适用范围与维护注意事项`

### 4.4 双版本一致性要求

- `README.md` 与 `README.en.md` 必须**各自独立完整**，包含相同的章节、表格、命令与补丁链接。
- 英文版不得只放摘要或「see Chinese version」；中文版也不得把关键细节只留在英文版。
- 案例标题、关键词、日志签名两版保持一致，便于跨语言检索。

### 4.5 提高命中率的写法

- 保留可机器匹配的判据：精确报错文本、数值、状态机转换、时序表、命令输出关键行。
- 用「症状 → 根因 → 修复」映射表把用户口述现象（如「拖动出现禁止符号」「弹了复制界面但没文件」）映射到日志签名与技术根因。
- 明确写出**已排除的假设**，避免其他 AI 重复走弯路。
- 链接到补丁时使用仓库内相对路径，保证迁移后仍可用。

---

## 5. 提交前检查清单

- [ ] 目录名符合 `YYYY-MM-DD-<slug>`，案例位于 `cases/` 下
- [ ] `README.md` 与 `README.en.md` 均为完整正文，章节一一对应
- [ ] 两版均有 YAML front matter，含 `keywords`、`symptoms`、`root_cause`、`sanitized: true`
- [ ] 标题与关键词含产品、版本、症状与精确日志签名
- [ ] 脱敏自检命令命中数为 0，且人工通读无真实路径/名称/凭据
- [ ] 未上传原始日志、截图、源码、配置文件原档
- [ ] 根目录两版 README 的案例索引表已更新
