<p align="center">
  <img src="custom_components/kaadas/brand/icon.png" width="104" alt="凯迪仕门锁图标">
</p>

<h1 align="center">凯迪仕门锁 · Home Assistant</h1>

<p align="center">
  <strong>简体中文</strong> · <a href="README_EN.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/版本-v2.1.4-2563eb?style=flat" alt="版本 v2.1.4">
  <img src="https://img.shields.io/badge/集成域-kaadas-0891b2?style=flat" alt="集成域 kaadas">
  <img src="https://img.shields.io/badge/接入方式-云端轮询-16a34a?style=flat" alt="云端轮询">
  <a href="https://github.com/mr-chhome/kaadas/issues"><img src="https://img.shields.io/badge/反馈问题-GitHub_Issues-4b5563?style=flat" alt="反馈问题"></a>
  <a href="https://github.com/mr-chhome"><img src="https://raw.githubusercontent.com/mr-chhome/image/main/Copyright%20%C2%A9%20-CHe-orange.svg" alt="CHe"></a>
</p>

<p align="center">
  <a href="https://github.com/mr-chhome/kaadas/archive/refs/heads/main.zip">下载最新源码</a> ·
  <a href="#-安装方法">安装方法</a> ·
  <a href="#-快速上手">快速上手</a> ·
  <a href="#-成员匹配表">成员匹配表</a> ·
  <a href="#-轮询和报警">轮询和报警</a> ·
  <a href="#-诊断与常见问题">常见问题</a>
</p>

---

在 Home Assistant 中查看每把凯迪仕门锁的开锁记录、匹配家庭成员，并为锁体异常、门铃和访客设置自动化。

> [!IMPORTANT]
> 这是非官方集成，需要联网及有权查看目标 Wi-Fi 门锁的凯迪仕账号。集成通过云端轮询读取记录，不支持远程开锁或上锁。布防和撤防仅控制 HA 侧报警。

## ✨ 设备与功能

先在凯迪仕 App 中确认当前账号能看到目标 Wi-Fi 门锁。集成按账号返回的设备清单和实际数据创建实体。共享账号可见的功能取决于授权范围。

| 场景 | 可以查看或设置的内容 |
| --- | --- |
| 多把门锁 | 一个账号选择多台设备，各自设置名称、成员表和报警参数 |
| 开关门记录 | 最近操作、上次成功开锁方式、开锁时间、来源和今日统计 |
| 家庭成员 | 匹配云端昵称、区分内门把手、按成员控制反馈和通知 |
| 设备信息 | 电量、低电量、在线状态、固件、锁态和门磁等已上报字段 |
| 访客与门铃 | 有对应记录时提供访客动态、按铃事件及可用的抓拍图片 |
| 异常预警 | 最近预警、标题、分类、时间、处理建议和本地异常监控面板 |

型号识别覆盖 K70 Pro Max、P30 Pro Max，以及 Q20、Q20 VP、Q20F、Q20F Pro、Q20F Pro V2 等。型号识别不代表每款硬件均已实测。固件、账号权限和历史记录会影响实体数量。

**如何判断锁态**　「门锁总体状态（记录推断）」来自最近可识别的操作记录。「设备上报锁态（快照）」来自设备信息，可能有延迟。两者都不能保证反映此刻的物理状态。

## 🔧 安装方法

> [!NOTE]
> **Home Assistant 2026.11 起，官方已内置 Marketplace（商店）并取代 HACS。**
> HACS 无法再安装到 2026.11 及以上版本；此前用 HACS 装过的用户，升级后 Marketplace 会自动接管，无需重装。

### 方式一：Marketplace（Home Assistant 2026.11 及以上，推荐）

[![在 Marketplace 中打开](https://raw.githubusercontent.com/mr-chhome/image/main/hacs.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=mr-chhome&repository=kaadas&category=integration)

1. 进入 **设置 > Marketplace**（仅管理员可见），首次打开需确认社区内容安全提示
2. 点右上角「⋮」> 「通过链接添加仓库」，填入：`https://github.com/mr-chhome/kaadas`
   （或在 Marketplace 搜索框直接搜索 "凯迪仕门锁"）
3. 点击「安装」。部分版本需重启 Home Assistant 后生效（界面会提示）
4. 进入 **设置 > 设备与服务**，点「添加集成」，搜索并选择 `凯迪仕门锁`

### 方式二：HACS（Home Assistant 2026.10 及更早版本）

1. 打开 HACS > 集成 > 三个点 > 自定义存储库
2. 添加仓库地址 `https://github.com/mr-chhome/kaadas`，类型选择 "集成"
3. 搜索 "凯迪仕门锁" 并安装
4. 安装完成后重启 Home Assistant
5. 进入设置 > 集成，点击添加集成，搜索并选择 `凯迪仕门锁`

### 方式三：手动安装（任意版本均可用）

1. 从 [GitHub 主分支](https://github.com/mr-chhome/kaadas/archive/refs/heads/main.zip) 下载集成压缩包
2. 解压后把 `kaadas` 文件夹放入 Home Assistant 配置目录的 `custom_components/` 下，确认路径为 `/config/custom_components/kaadas/manifest.json`（避免多套一层目录）
3. 重启 Home Assistant
4. 进入 设置 > 设备与服务，添加集成，搜索 "凯迪仕门锁"

<details>
<summary>升级与回退</summary>

升级前请备份 Home Assistant 配置。手动安装时，解压后找到仓库内的 `custom_components/kaadas`，将旧组件目录移到配置目录外备份，再复制新目录。确认最终路径为 `/config/custom_components/kaadas/manifest.json`。保留已有集成条目和成员表，重启后检查版本和实体状态。

如果升级后无法加载，请保留错误日志，恢复备份的组件和相应配置后重启。排查期间不要删除原集成条目。

</details>

## 🚀 快速上手

1. 在凯迪仕 App 中确认账号能看到门锁及历史记录。
2. 在 HA 选择「账号登录」，按提示完成验证。也可选择「使用已有会话」，填写本人已授权的会话信息。验证失败时重新输入令牌。
3. 勾选门锁。识别码末五位可区分同名设备，取消勾选会将该设备从集成移除。
4. 打开集成条目的「配置」，多锁用户先选择门锁。核对最近操作和预警时间，再设置成员及通知。

> [!TIP]
> 切换手机 App 账号不会同步切换 HA 会话。「重新登录原账号」只恢复原账号。通常无需填写独立接口请求头，确需覆盖时请先区分账号共享和单锁设置并完成检测。

## 👥 成员匹配表

先在「内门把手识别」中核对室内把手的云端昵称，默认值为 `编号106`，可按实际记录修改。再打开「成员匹配表」，用云端记录里的成员昵称作为匹配值，另填希望在 HA 中显示的名字。优先使用精确匹配，避免多名成员匹配同一条记录。

例如，某人的云端昵称为「编号008」，显示名称可填「家人甲」。为该成员开启反馈后，可用对应实体配置自动化。成员反馈开关不改变门锁总体状态。

如果页面提示「已保存，集成暂未加载成功」，请稍后重新加载集成，无需重复保存。若其他窗口已更新成员，请刷新列表后再编辑。

## ⏱️ 轮询和报警

| 设置 | 默认值 | 配置位置 |
| --- | ---: | --- |
| 设备信息 | 600 秒 | 设备列表刷新频率，账号共用 |
| 操作记录 | 5 秒 | 刷新频率与时区 |
| 访客记录 | 10 秒 | 刷新频率与时区，自动模式会调整间隔 |
| 预警记录 | 5 秒 | 刷新频率与时区 |
| 报警持续时间 | 60 秒 | 预警、低电量与抓拍 |
| 报警有效时间 | 600 秒 | 预警、低电量与抓拍 |

布防时，读到符合条件的新预警即触发。有效时间限制记录的年龄，实际响应速度还取决于云端更新和网络延迟。首次加载或重载只建立历史基准。撤防期间只记录，重新布防不会补发。

同一把锁按时间和事件编号去重，缺少编号时结合内容判断。同秒不同编号可分别产生通知。连续报警从最新一次触发起重新计时，重复轮询不会延长报警。查看「最近预警」了解原文，`advice` 属性提供可识别的建议。

默认时区为 `Asia/Shanghai`。普通预警持久通知和抓拍默认开启，抓拍默认旋转 90°。低电量阈值为 20%，低电量通知默认关闭。

> [!WARNING]
> 本地保存失败时，集成在内存中保留待处理批次并重试。持续写入失败时请先检查 HA 存储。重启或重载可能丢失尚未保存的记录。云端缺失的记录、超过有效期或超出三页补拉范围的报警也可能无法通知。

## 🏠 HomeKit 和自动化

如需在 Apple 家庭使用报警功能，将「本地异常监控」面板纳入现有 HomeKit Bridge，并在 HA 中确认已外出布防。集成不修改桥接清单。连续报警期间面板保持触发，Apple 家庭可能只提醒一次。逐条详情可查看 HA 持久通知。

中文界面显示「上锁」「锁体异常」，自动化仍使用 `lock`、`jam` 等原始值。以下示例可粘贴到单条 HA 自动化的 YAML 编辑器，为账号下所有锁的锁体异常创建提醒。若已开启集成的普通预警持久通知，启用本例会额外产生一条提醒。

```yaml
alias: 门锁异常提醒
triggers:
  - trigger: event
    event_type: menji_warning
    event_data:
      kind: jam
actions:
  - action: persistent_notification.create
    data:
      title: 门锁异常
      message: "{{ trigger.event.data.text_content }}"
mode: queued
```

多锁时可在 `event_data` 下添加 `device_key`，取值来自该锁实际的事件数据。开启旧事件兼容时，避免同时订阅多个来源处理同一报警。

## 🔍 诊断与常见问题

诊断和事件实体默认隐藏，仍可用于自动化。在 HA 实体列表筛选本集成并显示隐藏实体。

| 现象 | 检查方法 |
| --- | --- |
| 最近预警有内容，异常预警事件显示未知 | 历史记录可以显示，但首次同步不会触发新事件。检查布防状态、报警处理结果和有效时间。 |
| 共享账号看不到预警 | 先对照 App 预警历史，再进入「名称与连接设置 → 接口运行状态与检测」，检测「异常预警」。空列表和访问被拒绝应分开排查。 |
| 活动里没有每次刷新时间 | 正常轮询不再更新这两个诊断实体的主状态。查看「设备信息读取时间」的 `last_success` 和「最近未触发原因」的 `skip_reason`。 |
| 仍显示上次异常 | 主状态保留最近一次问题。查看 `current_issue` 判断当前是否仍有异常，`last_issue_at` 为上次异常时间。 |
| 没有门铃或抓拍 | 确认门锁具备该能力、当前账号有权限且已收到对应记录，并检查访客轮询和抓拍开关。 |

## 🔒 隐私与反馈

HA 配置和备份可能包含登录会话、成员信息和门锁记录，请妥善保管。反馈问题请提供 HA 版本、集成版本、门锁型号、账号角色、复现步骤和脱敏错误信息。请勿公开手机号、令牌、序列号、成员昵称、家庭照片或完整备份。

## 🤝 维护与致谢

项目维护者为 **CH.e**。项目地址为 [mr-chhome/kaadas](https://github.com/mr-chhome/kaadas)。

感谢 Hassbian 的 @starxxxw 提供思路，感谢 [MF-142/kaadas](https://github.com/MF-142/kaadas) 提供早期代码底稿，感谢 [Hassbian 社区教程](https://bbs.hassbian.com/thread-24121-1-1.html) 分享接入思路。

Copyright © 2026 CH.e。第三方贡献及相关品牌标识的权利归各自权利人所有。
