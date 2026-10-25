---
title: 家长管理接口手册（旧地址已拆分为多篇，此处为跳转页）
date: 2026-08-14 12:00:00
updated: 2026-10-10 12:00:00
tags: [破解, 安装, 科技, 逆向, 安全]
---

# 手册已拆分，请从索引进入

> 这篇原来是 1800 行的《家长管理生态全部网络接口速查手册》。
> 2026-10 起按主题拆成 4 篇分册 + 1 篇索引，**章节编号（〇～十二）保持不变**，
> 所以你之前收藏的「第 11.6 节」之类，在新分册里仍能对上号。

## 去向对照

| 原来的章节 | 现在在哪 |
|-----------|---------|
| 〇 公共约定（域名 / 签名 / 响应外壳 / 错误码） | [① 核心协议](/ParentManager-API-01-Core-Protocol/#〇、公共约定（所有接口通用）) |
| 一 配置拉取（`jpush/content` 等） | [① 核心协议](/ParentManager-API-01-Core-Protocol/#一、配置拉取类（云端-→-平板）) |
| 二 上传类（11 个） | [① 核心协议](/ParentManager-API-01-Core-Protocol/#二、上传类（平板-→-云端）) |
| 三 控制类（远程指令） | [① 核心协议](/ParentManager-API-01-Core-Protocol/#三、控制类（云端-→-平板，远程指令）) |
| 四 身份类（激活 / 解绑） | [① 核心协议](/ParentManager-API-01-Core-Protocol/#四、身份类（激活-解绑）★关键) |
| 五 功能类（30+ 接口） | [① 核心协议](/ParentManager-API-01-Core-Protocol/#五、功能类（其他所有接口）) |
| 六 模拟服务端要点 | [① 核心协议](/ParentManager-API-01-Core-Protocol/#六、模拟服务端要点（如果厂商跑路后自建）) |
| 七 家长助手 api-super 域 | [② 家长助手 api-super 域](/ParentManager-API-02-Parent-Assistant-ApiSuper/) |
| 八 应用商店 | [③ 应用商店与系统设置](/ParentManager-API-03-AppStore-And-Settings/) |
| 九 隐藏的 USB 调试 | [③ 应用商店与系统设置](/ParentManager-API-03-AppStore-And-Settings/) |
| 十 Settings 自身接口 | [③ 应用商店与系统设置](/ParentManager-API-03-AppStore-And-Settings/) |
| 十一 DreamUpdate OTA | [④ OTA 与系统组件](/ParentManager-API-04-OTA-And-SystemApps/) |
| 十二 personalsetting / 计算器后门 | [④ OTA 与系统组件](/ParentManager-API-04-OTA-And-SystemApps/) |

## 完整索引

- [**→ 打开索引与总览（含一句话结论、样本清单、分册导航）**](/ParentManager-API-Index/)

**免责声明**：仅用于安全研究和教育目的。请确认你拥有设备的所有权，作者不对任何滥用行为负责。
