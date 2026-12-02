# 4C 感谢卡工作流

手写模拟"4C"感谢卡 + 腾讯问卷自动预填的一条龙工具。
渲染卡面照片（手写字体模拟）→ 自动填写线上登记问卷 → 上传照片 → **人工确认后手动点提交**。

## 环境要求

- Windows + 自带 Edge 浏览器（无需下载任何浏览器）
- Python 3.9+

## 快速上手（3 条命令）

```bash
python tools/setup_env.py              # ① 自检并安装依赖（清华源失败自动回退官方）
python tools/send_card.py --register   # ② 登记发卡人信息（姓名/职级/部门，每台机器只需一次）
python tools/login.py                  # ③ 弹出窗口扫码登录问卷（只需一次，会话自动复用）
```

> **发卡人信息（users.json）不入仓库**，每台机器首次使用必须自己登记一次。
> 未登记时发卡脚本会直接报错退出，不会冒用别人的名字。

日常用：

```bash
python tools/send_card.py --interactive    # 问答式生成一张卡（无需 AI）
python tools/send_card.py spec_xxx.json    # 或用模板批量生成
```

流程：脚本自动渲染卡面 → 预填问卷 → 上传照片 → 弹出核验报告。
**提交按钮永远由你本人在 Edge 窗口里亲手点击。**

## 给 AI Agent 的接入说明

Agent 可托管整个工作流，人类只在两处出场：**扫码**（login.py）和**点提交**（最后一击）。

> **Agent 硬性协议**：clone 拉取完成后，Agent 必须**主动完成前期准备**（①setup_env 依赖自检 → ②按状态清单登记发卡人 → ③login.py 扫码），三步就绪前不得进入发卡流程；就绪后**向用户陈述简明的使用方法**（例如：以后说"给某某送一张感谢卡"即可，AI 全程代办，人只在最后点提交）。

```bash
python tools/setup_env.py              # ① 依赖安装+状态清单（可无人值守）
python tools/send_card.py --register   # ② 注册：依次输入 姓名 → 职级编号(1员工/2主管/3经理+) → 部门文字
python tools/login.py                  # ③ 登录：弹出窗口由用户扫码；成功标志 = stdout 出现 LOGGED_IN + STATE_SAVED
python tools/send_card.py spec.json --render-only  # ④ 只渲染卡面出图（秒级，不开浏览器）
python tools/send_card.py spec.json    # ⑤ 真实执行：渲染+预填+上传+核验，等用户点提交
```

- **stdout 成功标记**：`LOGGED_IN` / `STATE_SAVED`（登录）；`RENDER_ONLY`（仅出图成功）；`核验报告` 各行 `✓`；`SUBMITTED`（已提交）
- **退出码**：0 成功 / 2 需要登录（重跑 login.py）/ 3 出错（看输出）
- login.py 的二维码**每 50 秒自动刷新**（输出 `QR_REFRESHED`），10 分钟超时退出码 2，重跑即可
- 未提交草稿弹的「继续填写/重新填写」对话框由脚本**自动点「重新填写」**，无需干预
- users.json 不入库；Agent 可让用户 `--register` 或直接把 `users.template.json` 复制为 `users.json` 编辑（字段说明见模板内 `_字段`），等价于 --register
- spec 模板参考 `spec.example.json`（脱敏示例）；实际发卡用 `spec_收卡人.json`（gitignore，不入库）

### 每次送卡的交互协议（Agent 必须遵守）

所有需要用户拍板的问题，**一律用 AskUserQuestion 选项卡提问，不要纯文本追问**。标准流程：

1. **选项卡收集**（5 题）：①类别四选一（合规/担当/贡献/关爱）②收卡人部门（给 4 个常用 + Other）③送卡日期（默认今天）④收卡人姓名（必填）⑤具体事件（Other 输入一句大白话）
2. **代拟文案并出图**：按"首行 14–16 字、尾行自然"规则写三段（事件写事实/作用写结果/认可一句话），写 `spec_收卡人.json` 后 `--render-only` 秒级出图（**不开浏览器**），把卡图展示给用户过目，选项卡确认（可改）
3. **真实执行（只跑一次）**：确认后运行 `python tools/send_card.py spec_收卡人.json`，读 stdout 核验报告（8 项应全 ✓；不符会在提交前拦截报错）
4. **提交**：提示用户在 Edge 窗口点提交，监听 `SUBMITTED` 标记，用 `output/success_*.png` 截图确认

人类全程只需出场两次：**确认卡** + **点提交**。

## spec.json 字段

| 字段 | 说明 |
|---|---|
| to / recipient_dept | 收卡人姓名 / 部门（问卷选项原文，如 `Quality 质量部`） |
| category | 合规 / 担当 / 贡献 / 关爱（手写卡勾选） |
| behaviour / impact | 各 ≤2 行，**每段首行 14–16 字**（铺满行宽的关键），尾行自然 |
| appreciation | 1 行 |
| date | YYYY-MM-DD，默认今天 |
| product | 文创产品，默认 背包 |
| from_name / issuer_dept / issuer_level | 缺省取本机 users.json 第一个注册用户；**未登记时脚本直接报错** |

## 常见问题

| 症状 | 处理 |
|---|---|
| 提示 NEED_LOGIN / 跳到登录页 | `python tools/login.py` 重新扫码（会话 Cookie 偶尔过期） |
| 打开问卷弹「继续填写/重新填写」 | 正常现象（上次未提交的草稿），脚本已自动点「重新填写」 |
| 扫码提示二维码已过期 | login.py 每 50 秒自动刷新新码；个别失败重跑 `python tools/login.py` 即可 |
| 提示缺字（生僻姓名） | `python tools/make_subset.py 该字` 重新生成子集字体 |
| pip 安装失败 | 脚本已自动换源；公司内网可设 `HTTPS_PROXY` 后重跑 setup_env.py |
| 非 Windows | 把脚本里 `channel="msedge"` 改为 `"chrome"`，并 `playwright install chromium` |
| 字迹/铺行要调 | `tools/render_card.py`（字号/间距/勾选坐标）与 `spec` 分行 |

## 目录说明

- `tools/render_card.py` 渲染引擎（坐标已校准：To/From/日期线、三区横线、四个勾选框）
- `tools/send_card.py` 一条龙主脚本 / `tools/login.py` 登录 / `tools/setup_env.py` 环境
- `tools/make_subset.py` 字体子集生成（GB2312 全汉字 + ASCII，缺字可补）
- `fonts/Yozai-Subset.ttf` 悠哉体精简子集（OFL 开源，可商用）
- `assets/` 卡面底图；`output/` 生成物（不入库）；`cards_log.jsonl` 提交记录

## 说明（国内访问与隐私）

- **用户数据一律不入仓库**：`users.json`（发卡人注册）、`spec_*.json` / `config_*.json`（发卡记录）、`auth_state.json` / `.edge-profile/` / `output/` / `cards_log.jsonl` 均已 gitignore
- 新机器 clone 后看到的是空模板 `users.template.json`，按上面「快速上手」登记自己的发卡人信息即可
- `assets/` 底图仅供公司内部 4C 活动使用，仓库公开无妨
- **国内克隆（推荐，Gitee 直连快）**：
  ```bash
  git clone https://gitee.com/superfly01/thank-you-card.git
  # 配了 SSH 公钥的也可以:
  git clone git@gitee.com:superfly01/thank-you-card.git
  ```
- GitHub 备用（直连慢/失败时走镜像）：
  ```bash
  git clone https://ghfast.top/https://github.com/superfly1985/thank-you-card.git
  ```
- 依赖安装默认走清华 PyPI 镜像（国内直连），失败自动回退官方源；字体子集已入库无需额外下载；若需 `playwright install chromium` 兜底，先设 `PLAYWRIGHT_DOWNLOAD_HOST=https://npmmirror.com/mirrors/playwright/`
