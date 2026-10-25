---
title: 家长管理生态接口手册 · 索引与总览（防厂商跑路存档）
date: 2026-08-14 12:00:00
updated: 2026-10-10 12:00:00
tags: [破解, 安装, 科技, 逆向, 安全]
---

# 家长管理生态全部网络接口：索引与总览

> **为什么拆成多篇**：整套材料覆盖 7 个应用（家长管理 6.2.8、家长助手、应用商店、系统设置、killapp、DreamUpdate、personalsetting）、
> 数百个接口与若干整机行为链。原先挤在一篇 1800 行的长文里，检索困难；现按「协议层 → 业务域 → 应用」拆为 4 篇分册，
> **章节编号沿用原稿的 〇～十二**，所以你在任何地方看到「见 11.6」都能直接对号入座。
>
> **本系列的目标**：万一厂商倒闭 / 服务器关闭，这份材料要足够让人**自建服务端**、理解设备行为、或做本地替代实现。
> 因此每篇都尽量做到「不看原始 APK 也能复现结论」——关键证据（smali 片段、常量、字段名、类路径、行号、抓包样本）都内联在正文里。

## 分册索引

| # | 分册 | 覆盖章节 | 内容 |
|---|------|---------|------|
| ① | [核心协议：签名、配置拉取、上传、控制、身份](/ParentManager-API-01-Core-Protocol/) | 〇 一 二 三 四 五 六 | 公共约定（域名/签名/响应外壳/错误码）、jpush/content 全量配置、11 个上传接口、5 个远程控制接口、激活/解绑身份链、功能类 30+ 接口、以及**自建服务端要点** |
| ② | [家长助手（手机端）api-super 域](/ParentManager-API-02-Parent-Assistant-ApiSuper/) | 七 | 与平板端**完全不同**的一套认证（getSn + token），时间管控/密码/设备接口，以及两端差异对照 |
| ③ | [应用商店与系统设置](/ParentManager-API-03-AppStore-And-Settings/) | 八 九 十 | 应用商店的 app-store 身份接口 + g-apkstore 57 接口 + 安装管控判定全流程；Settings 隐藏的 USB 调试显示条件全链路、通知黑名单、EWC 认证、内网产线 API |
| ④ | [系统更新 OTA 与系统组件](/ParentManager-API-04-OTA-And-SystemApps/) | 十一 十二 附录 | DreamUpdate 完整刷机包/增量包获取（四元组匹配规则）、personalsetting 30+ 域名清单与 native 签名、计算器后门 |

## 方法篇

- **[逆向复现指南](/Reverse-Engineering-Reproduction-Guide/)**：怎么反编译、怎么按类全限定名定位代码、怎么核对常量与行号、抓包怎么抓、smali 字节码怎么看。**本文档所有结论都能用它独立验证。**

## 一句话结论（先看这个）

1. **平板端全部接口无 token/会话**，身份 = `MD5(秒时间戳 + APPSECRET + MD5("parent-manage"))`，密钥硬编码在 APK 里 → **任何人可伪造**。
2. **`jpush/content` 的配置全在响应 `data` 对象内**（不是顶层），且**返回空 `control_list` 不等于放行**——设备对空数组不做任何处理。
3. **手机端家长助手是另一套体系**（`api-super` 域，getSn 签名 + 强制 token），能力和平板端**不对等**：时间管控、允许输入密码等只有手机端能给。
4. **应用商店安装管控是"下载等级 + 已安装列表 + 云端 control_list"三方判定**，改单一处会被下一次全量拉取覆盖。
5. **USB 调试选项被永久隐藏**，是否显示由家长管理的 `un_mall_app_state` 表（对应云端 `allow_unknown_app`）决定，另有 `_wfad_` WiFi 高级选项暗门。
6. **OTA（`ota.readboy.com/update.php`）完全无鉴权**，HTTP 明文；机型库按 `(model, board, android, chipset)` **四元组精确匹配**，`id` 恒为 1000、通道由 `debug` 承载。

## 分析基准（原始样本，仅作溯源，正文不依赖这些文件）

| 样本 | 版本 | 覆盖内容 |
|------|------|---------|
| `家长管理_v6.2.8.apk`（`com.readboy.parentmanager`） | 6.2.8 / versionCode 2101200172 | 分册 ①（平板端全部接口）+ 解绑/配置机制专文 |
| 家长助手 `com.readboy.rbmanager` | 2.9.57 / 2.6.4 | 分册 ②（api-super 域） |
| 应用商店 `cn.dream.android.appstore` | — | 分册 ③ 第八章 |
| 系统设置 Settings.apk | Android 10 定制 | 分册 ③ 第九、十章 |
| killapp `com.readboy.killapp` | — | 分册 ③ 第十章（键位语义） |
| DreamUpdate `com.dream.ota.update` | 2.1.0 | 分册 ④ 第十一章 |
| personalsetting `com.readboy.personalsetting` | 16k smali | 分册 ④ 第十二章 |
| 计算器 `com.dream.calculator` | — | 分册 ④ 附录（后门） |

> 本文档**内联了全部关键证据**（smali 片段、常量、字段名、类全限定名、行号、真实抓包 JSON）。
> 即使上面这些 APK 与反编译目录全部删除，正文仍可独立复现每一条结论。

## 更新日志

>  **2026-08 修正版**：根据真实抓包 + 逆向对照修正了 jpush/content 响应结构（字段在 `data` 内）、control_list 字段名、status=2 映射、签名秒/毫秒单位、空 control_list 陷阱等关键差异。

>  **2026-09 增补版**：反编译**应用商店**（cn.dream.android.appstore）与**系统设置**（Settings.apk）后新增：
> - **第八章**：应用商店全部网络接口（含它以 `app-store` 身份调用家长管理域的 4 个接口、g-apkstore 商店主域 57 个接口、学分/商城/关怀等周边域名），以及完整的「下载等级管控判定流程」
> - **第九章**：设置中隐藏的 USB 调试选项显示条件全链路分析（`un_mall_app_state` ↔ 云端 `allow_unknown_app` 联动、工厂模式自动开启、`_wfad_` WiFi 高级选项暗门）
> - **第十章**：Settings 自身的 8 个隐藏网络接口（EWC 设备认证体系、屏幕/LCD 上报、SN 回源、通知黑名单、内网产线预装 API、摄像头配置、自更新）+ killapp 实锤的查杀/禁通知/深度隐藏四张动态列表
> - **第十一章**：系统更新 DreamUpdate 完整 OTA 链路（完整刷机包/增量包的获取方法，⚠️无鉴权）
> - **第十二章**：个人设置 personalsetting 的 30+ 域名 API 清单（含 native 签名库说明）；另附计算器后门 `ee0760ee`
> - 修正 5 章下载等级响应字段名为 `download_level`（原误记为 `level`）

>  **2026-09-26 重要更正（第十一章 OTA 参数）**：对着 `ota.readboy.com` 实测后确认，原稿有三处关键错误——
> ① `id` **不是**通道号（官方 `Preferences.getID()` 恒返回 **1000**），通道由 **`debug`** 承载（0 正式 / 1 测试 / 2 公测）；
> ② `chipset` 取自 **`ro.build.chipset`**，不是 `/sys/devices/soc0/soc_id`；
> ③ “伪造 `fingerprint` 可强制下发完整包” **实测不成立**——包类型完全由服务端机型库条目决定。
> 同时补上服务端机型库的**四元组匹配规则** `(model, board, android, chipset)`、真实的四态 `status` 响应结构、
> `display` 必填、`ConfigXml` 规范名与 OSS 直链规律。详见 11.1 / 11.3 / 11.6。

---

**免责声明**：本文仅用于安全研究和教育目的。请确认你拥有设备的所有权。未经授权使用本文中的技术可能违反法律，作者不对任何滥用行为负责。



>  **2026-10-10 重构**：全文按主题拆为 4 篇分册 + 本索引页（章节编号 〇～十二 不变）。
>  同时修正两处与 smali 不符的记载：① 请求参数 `timestamp` 统一为 **10 位秒**（原文 1.1 处误写 13 位毫秒）；
>  ② 错误码 `0x1B5A` = **7002**（`ERROR_TIME`，原文误写 7018）。并把所有「反编译于 cache/xxx」的本地路径
>  改为「类全限定名 + 方法签名 + apktool 复现步骤」，保证删除 APK 与反编译目录后文档仍可自证。

---

## 相关文章

- [解绑、重新绑定与云端配置拉取机制详解](/Unbinding-Rebinding-and-Cloud-Config-Pull-Mechanism/)
- [ParentManager 白名单 SQL 注入漏洞分析](/Analysis-of-Software-Installation-Restrictions-on-Learning-Machines/)
- [ZaralynControl 使用指南](/ZaralynControl-User-Guide/)
- [ZaralynSetting 新版家长管理兼容性修复](/ZaralynSettings-New-ParentManager-Compatibility-Fix/)

---

**免责声明**：本系列仅用于安全研究和教育目的。请确认你拥有设备的所有权。未经授权使用其中的技术可能违反法律，作者不对任何滥用行为负责。
