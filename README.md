# Titan-QQ
2026版擎天QQ群成员提取、QQ营销利器、适用于QQ矩阵内容营销，邮件群发营销等项目，文件比较大，到我的README中获取下载地址即可。/The 2026 version of "Qingtian QQ Group Members Extraction" is a powerful tool for QQ marketing, suitable for QQ matrix content marketing, email mass marketing, and other projects. The file size is relatively large, so please refer to my README for the download link.


# QQ群成员提取器 2026

> 基于 NapCat（OneBot 11）的 QQ 群成员批量提取与导出工具，深色黑金界面，开箱即用。

一键获取群列表 → 关键词模糊筛选 → 多选群 → 导出成员。支持 Excel 多表、QQ 号 TXT、QQ 邮箱 TXT，可选择过滤群主与管理员。

文件比较大，放网盘方便大家下载。

软件下载地址1：
通过网盘分享的文件：擎天QQ群成员提取最新版
链接: https://pan.baidu.com/s/1XWMd_C2GVjmIPxqQvUrfvg?pwd=bwy5 提取码: bwy5

软件下载地址2：
『来自123云盘用户的分享』-擎天QQ群成员提取
链接：https://1812544985.share.123pan.cn/123pan/Wlx0Vv-Wqa2d?pwd=M4DE#
提取码：M4DE

更多软件都在这里：

https://52so.vip/zdjy/soft.php

包含最新版的：QQ自动加群、QQ群成员提取、邮件群发、聊天自动回复工具等。

- 官方网站：<https://www.xmziyuan.cn/>


<!-- 截图：将图片放到 docs/screenshot.png 后，取消下一行注释 -->
<!-- ![主界面](docs/screenshot.png) -->

---

## 目录

- [功能特性](#功能特性)
- [系统要求](#系统要求)
- [快速开始](#快速开始)
- [使用流程](#使用流程)
- [导出格式说明](#导出格式说明)
- [授权说明](#授权说明)
- [常见问题](#常见问题)
- [项目结构](#项目结构)
- [更新日志](#更新日志)
- [免责声明](#免责声明)

---

## 功能特性

| 能力 | 说明 |
| --- | --- |
| 配置自动发现 | 自动定位 NapCat 配置目录，实时读取接口端口与 Token，无需手填 |
| 一键启动 NapCat | 支持扫码登录；登录成功后可自动等待连接 |
| 首次运行自动化 | 检测到登录成功但 HTTP 服务未启用时，自动写入配置并重启 NapCat 使配置生效 |
| 群列表获取 | 一次拉取全部群（群号、群名称、人数） |
| 关键词筛选 | 输入关键词实时模糊匹配群名，也支持匹配群号 |
| 多选导出 | 勾选任意多个群批量导出 |
| 多种导出格式 | Excel 多表、QQ 号 TXT、QQ 邮箱 TXT |
| 过滤群主/管理员 | TXT 导出时可选排除群主与管理员 |
| 多账号管理 | 不关闭主界面即可断开连接、切换账号、删除指定账号记录 |
| 授权管理 | 设备码一键复制、卡密激活、在线授权状态展示 |
| 单文件分发 | PyInstaller 单文件打包，图标已内嵌 |

---

## 系统要求

- Windows 10 / 11（64 位）
- 手机 QQ（用于扫码登录）
- 发布包内已附带 NapCat，无需单独安装
- **安装路径必须为纯英文**，例如 `D:\QQExporter\`

> NapCat 启动器对中文路径兼容性较差，放在含中文的目录下可能报 `Error Code: 2`。

---

## 快速开始

1. 下载发布包并解压到**纯英文路径**
2. 双击 `QQ群成员提取器2026.exe`
3. 程序自动拉起 NapCat，在弹出的窗口用手机 QQ **扫码登录**
4. 登录成功后程序自动完成 HTTP 服务配置、连接与群列表拉取
5. 输入关键词筛选群 → 勾选目标群 → 选择导出格式 → 开始导出

除扫码登录外，无需任何手动配置。

发布包结构：

```text
QQExporter/
├── 擎天QQ群成员提取.exe          # 主程序
└── NapCat.Shell.Windows.OneKey/    # NapCat 运行时（与 exe 同级，勿改名或移动）
```

---

## 使用流程

```text
启动程序
  └─ 自动校验授权
       └─ 自动启动 NapCat（扫码登录）
            └─ 自动配置 HTTP 服务并重启生效
                 └─ 自动连接并拉取群列表
                      ├─ 关键词筛选群名
                      ├─ 勾选目标群（支持全选 / 清空）
                      └─ 选择导出项 → 开始导出
```

导出结果默认保存在软件目录下的 `output\` 文件夹。

### 换号登录

1. 点击「切换账号」并确认
2. 程序自动断开连接、关闭本机 QQ/NapCat 进程
3. 约 1 秒后自动拉起扫码窗口
4. 扫码登录新账号，后续流程自动完成

全程无需关闭主界面。

---

## 导出格式说明

| 选项 | 输出 | 说明 |
| --- | --- | --- |
| 导出全部信息 | `.xlsx` | 每个群一个工作表，附「汇总」页；含 QQ 号、昵称、群名片、性别、年龄、群角色、等级、入群时间、最后发言、专属头衔 |
| 导出 QQ 号 | `.txt` | 一行一个 QQ 号，可选「合并去重」或「按群分文件」 |
| 导出 QQ 邮箱 | `.txt` | 一行一个 `QQ号@qq.com`，输出方式同上 |

两种 TXT 均可勾选「**过滤群主和管理员**」，勾选后导出结果将排除群主与管理员。

> Excel 表头采用黑底金字样式；导出过程对非法字符、异常时间戳、超长群名等情况做了兼容处理。

---

## 授权说明

本软件采用在线授权机制。

- 首次运行会自动创建试用授权
- 正式授权：在授权栏点击「**复制设备ID**」，将设备 ID 发送给管理员获取卡密
- 点击「**激活**」输入卡密即可完成绑定，激活成功后自动刷新授权状态
- 授权状态每 **30 分钟**自动校验一次，也可随时点击「刷新」手动校验

未授权时，导出类功能（获取群列表、全选、清空、输出目录、开始导出）不可用；连接管理类功能（启动、断开、切换账号、Token 刷新等）仍可正常使用，便于换号与排查问题。

设备 ID 格式示例（每台机器唯一）：

```text
QTTQ_xxxxxxxxxx_xxxxxxxx_XXXXXXXX
```

---

## 常见问题

<details>
<summary><b>NapCat 控制台停在「配置加载」不再输出</b></summary>

这不是卡死。日志显示 QQ 已登录成功、OneBot11 适配器已加载，但配置中还没有启用的 HTTP 服务，因此 3000 端口不会监听。

新版程序会自动检测并写入 HTTP 配置、重启 NapCat 使其生效。若仍停住，点击界面上的「自动配置 HTTP」，按提示重启 NapCat。
</details>

<details>
<summary><b>提示 Error Code: 2 或无法启动 NapCat</b></summary>

通常是路径问题。请确认软件解压在**纯英文路径**下，且 `NapCat` 文件夹与 exe 处于同一级目录。
</details>

<details>
<summary><b>提示端口被占用 / 连接失败</b></summary>

NapCat 默认使用 `127.0.0.1:3000`。请关闭占用该端口的程序，或在授权栏点击「刷新 Token」重新读取配置后重试。
</details>

<details>
<summary><b>授权显示未授权</b></summary>

1. 确认网络可正常访问授权服务（可先用浏览器访问授权站点）
2. 点击授权栏「刷新」重新校验
3. 若使用代理/VPN，请尝试关闭后重试
4. 设备 ID 复制后发送给管理员，确认已在后台绑定
</details>

<details>
<summary><b>杀毒软件报毒</b></summary>

PyInstaller 单文件打包的程序常被误判。请将 exe 加入信任区/白名单，或向杀毒软件提交误报。
</details>

<details>
<summary><b>如何删除某个账号的登录记录</b></summary>

点击「删除账号」按钮，可多选要清除的账号记录。删除前会自动备份到 NapCat 配置目录下的 `_account_backup`，**不会删除 QQ 聊天数据**。

删除后需重启 NapCat 生效。
</details>

---

## 项目结构

```text
.
├── gui.py                  # 主界面（tkinter）
├── napcat_client.py        # OneBot 11 HTTP 客户端
├── auth_manager.py         # 授权客户端
├── crypto_utils.py         # 授权数据加解密
├── auth_status_web.py      # 本地授权状态页
├── auth_selftest.py        # 授权连通性自检脚本
├── core/
│   ├── exporter.py         # Excel / TXT 导出实现
│   └── napcat_config.py    # NapCat 配置发现与 HTTP 服务配置
├── list_groups.py          # 命令行：列出群
├── export_members.py       # 命令行：按群号导出
├── config.json             # 命令行配置
├── tb.ico                  # 程序图标
└── README.md
```

主要依赖：`tkinter`、`requests`、`openpyxl`、`cryptography`。

---

## 更新日志

### V5.1.3

- 新增首次运行全自动化：自动启动 NapCat、自动配置 HTTP 服务并重启生效、自动连接拉群
- 修复首次登录后 HTTP 服务为空导致连接等待超时的问题
- 修复连接状态显示、断开连接与切换账号在授权异常时不可用的问题
- 连接管理功能与导出功能门控分离
- 移除本地授权日志文件
- 支持单文件打包，配置与数据统一落在软件目录

---

## 免责声明

1. 本工具**非腾讯官方产品**，与腾讯公司无任何关联。运行时依赖第三方框架 NapCat（OneBot 11 实现），使用第三方框架存在账号风控风险，请自行评估。
2. 本工具仅供**个人学习研究与自身数据整理**使用。请仅导出您**本人有权查看**的群成员信息。
3. **严禁**将本工具或其导出数据用于骚扰、垃圾营销、隐私倒卖、诈骗等任何违法违规用途。
4. 使用本工具产生的一切后果（包括但不限于账号异常、数据泄露、法律责任）由使用者自行承担。
5. 请遵守腾讯 QQ 用户协议及相关法律法规。若不同意以上条款，请勿使用本工具。

---

<p align="center">官方网站：<a href="https://www.xmziyuan.cn/">www.xmziyuan.cn</a></p>
