---
title: 某学习平板家长管理生态全部网络接口请求/响应速查手册（含应用商店与隐藏USB调试链路，防厂商跑路存档）
date: 2026-08-14 12:00:00
tags: [破解, 安装, 科技, 逆向, 安全]
updated: 2026-09-26 12:00:00
---

# 家长管理生态全部网络接口：请求/响应格式速查手册

> 目的：把 6.2.8 及周边应用（应用商店、系统设置）中所有网络请求的 **URL、请求参数、响应 JSON 结构** 完整存档。
> 万一厂商倒闭/服务器关闭，这份文档足够让我们自己模拟服务端、或理解设备行为、或搭建本地替代服务器。
> 本文仅用于安全研究和教育目的，请确认你拥有设备的所有权。未经授权使用本文中的技术可能违反法律，作者不对任何滥用行为负责。

---

## 〇、公共约定（所有接口通用）

### 0.1 服务器域名

| 域名 | 用途 |
|------|------|
| `http://parent-manage.readboy.com` | 主接口域（HTTP 明文！）——设备端家长管理 |
| `https://parentadmin.readboy.com` | 管理域（HTTPS，解绑/控制App上传等）——设备端家长管理 |
| `https://api-super.readboy.com` | **手机端家长助手域（家长 App，需 token）**——时间管控/允许输入密码等完整管控 |
| `https://parent-manage.readboy.com` | **同一主域的 HTTPS 变体**——应用商店（app-store 身份）调用，见第八章 |
| `http://g-apkstore.strongwind.cn` | 应用商店主域（HTTP 明文），见 8.2 |

> ⚠️ 注意：绝大多数接口是 **HTTP 明文**，只有解绑、miPush 上传等少数走 HTTPS。
> 📱 api-super 域为手机版「家长助手」（com.readboy.rbmanager）使用，详见第七章。
> 🛒 应用商店（cn.dream.android.appstore）以独立的 `app-store` 身份直接调用 parent-manage 域（HTTPS），详见第八章。

### 0.2 请求公共参数（几乎所有接口都有）

| 参数 | 含义 | 来源 |
|------|------|------|
| `signature` | MD5 签名 | `MD5(秒时间戳 + APPSECRET + MD5(APP_ID2))` |
| `imei` | 设备序列号 | `Util.getSerial()` |
| `timestamp` | 秒时间戳（10位） | `System.currentTimeMillis() / 1000` |
| `app_id` | 应用 ID | 固定 `parent-manage` |

```java
// 签名算法（Sign.smali 核心常量，已硬编码在 APK 里）
APPSECRET = "de917e0e6b4962061d66d24f6cfdb5bf0d1b9b39";
APP_ID2   = "parent-manage";
APP_KEY   = "9b332c2653ce7189da101dac5a63fd4e";

String getSign2() {
    long seconds = System.currentTimeMillis() / 1000;  // ★ 签名用【秒】(10位)
    String input = seconds + APPSECRET + MD5(APP_ID2);
    return MD5(input);  // 32 位小写
}
```

> ⚠️ **签名和 timestamp 参数都用秒（10位）**（反编译 `BaseResponseBean.getTimestamp()` 确认 = `timestamp/1000`）。早期文档曾误记为毫秒，已修正。
> ⚠️ **签名不含任何设备密钥**，纯靠硬编码的 APPSECRET。任何人反编译 APK 都能伪造签名 → 身份鉴别形同虚设。
> 📱 **api-super 域不使用此签名**，改用 getSn（见 7.1）。

### 0.3 响应公共结构（OnlineResponseBean）

大多数接口响应是统一 JSON 外壳：

```json
{
  "status": 1,
  "errno": 0,
  "errmsg": "success",
  "timestamp": "1723000000000"
}
```

| 字段 | 类型 | 含义 |
|------|------|------|
| `status` | int | 1 = 成功；0 = 业务失败（看 errno） |
| `errno` | int | 错误码（见 0.4） |
| `errmsg` | string | 错误描述 |
| `timestamp` | string | 服务器时间戳 |

> ⚠️ **例外**：`jpush/content` 不使用此外壳，它返回 `{"status":1,"data":{...}}`（**无 errno/errmsg**，配置全在 data 内）——详见 1.1。其它接口若返回 `data` 对象也直接挂在外壳同级（如 `{status, errno, errmsg, timestamp, data:{...}}`）。

### 0.4 已知错误码（errno）

| errno | 十六进制 | 含义 |
|-------|---------|------|
| 7018 | `0x1B5A` | **时间戳错误**（客户端只打日志，不重试） |
| 7214 | `0x1C2E` | RID 或列表不存在 |

### 0.5 请求方式

- Volley 系列：GET/POST 参数走 `getParams()`（POST body 或 URL query），部分走 Header
- OkHttp 系列：`okHttpPost(url, map, callback)`
- 认证头（部分接口）：`Authentication: 4G:<MD5签名>`

---

## 一、配置拉取类（云端 → 平板）

### 1.1 全量配置拉取 ★核心接口

```
POST/GET http://parent-manage.readboy.com/api/v1/jpush/content
```

**请求参数：**

| 参数 | 值 |
|------|-----|
| signature | getSign2() |
| imei | 设备序列号 |
| timestamp | 毫秒时间戳（13位，注意与签名用秒不同） |
| app_id | parent-manage |
| push_type | 推送类型 |
| get_all | **0=轮询(只返回4个版本号)；1/2/3=全量配置** |

> get_all=0（3秒轮询）→ 只返回 `applet_config_version`/`applet_rule_version`/`ask_model_version`/`forbidden_version` 4个版本号
> get_all=1/2/3（开机/网络变化/密码变化/应用更新）→ 完整配置

**响应 JSON ⚠️（实测修正：所有字段在 `data` 对象内，不在顶层！）**

```json
{
  "status": 1,
  "data": {
    "app_control": {
      "control_list": [
        {
          "Id": 428420075,
          "imei": "95eab027",
          "pack_name": "com.tencent.mm",
          "status": 1,
          "operated_at": "2026-08-01 12:00:00",
          "app_time": [],
          "temp_use": null,
          "extra": 0,
          "system_mode": 2,
          "anti_addiction": null
        }
      ]
    },
    "password": { "password": "123456", "is_long_pwd": 0 },
    "allow_input_pwd": { "status": 1 },
    "allow_pwd": { "status": 1 },
    "shutdown": { "status": 0 },
    "control_time": { "status": 0 },
    "control_answer": { "status": 0 },
    "control_bluetooth": { "status": 0 },
    "control_usb": { "status": 0 },
    "control_video": { "status": 0 },
    "control_extend": { "status": 0, "download_level": 3, "operated": 1 },
    "system_mode": { "status": 0 },
    "app_system_mode": { "status": 0 },
    "disable_mode": { "status": 0, "report_loss": 0, "mami_command": 0 },
    "download_level": { "status": 0 },
    "close_disable_mode": { "status": 0 },
    "app_store": { "status": 0 },
    "allow_hide_app": { "status": 0 },
    "allow_unknown_app": { "status": 0 },
    "anti_addiction": { "status": 0 },
    "auto_screenshot": { "status": 0 },
    "homework_video": { "status": 0 },
    "report_loss": { "status": 0 },
    "screenshot": { "status": 0 },
    "desk_induction": { "status": 0 },
    "desk_notify": { "status": 0 },
    "desk_posture": { "status": 0 },
    "eyeshield": { "status": 0 },
    "location": { "status": 0 },
    "current_usage": { "status": 0 },
    "mami_command": { "status": 0 },
    "mami_detail": { "status": 0 },
    "nsfw_app": { "status": 0 },
    "pwd_stop": { "status": 0 },
    "popup": { "status": 0 },
    "reminder": { "status": 0 },
    "reset": { "status": 0 },
    "resume_jpush": { "status": 0 },
    "temp_use": { "status": 0 },
    "to_uninstall": { "status": 0 },
    "upload_device_log": { "status": 0 },
    "upload_unlocking_time": { "status": 0 },
    "voice_limit": { "status": 0 },
    "whitelist": { "status": 0, "app_list": [], "model_whitelist": 1 },
    "applet_limit": { "status": 0 },
    "applet_apply": { "status": 0 },
    "control_uninstall": { "status": 0 },
    "rby_enable_start_app_by_password": 1,
    "rby_enable_start_machine_by_password": 1,
    "clear_password": 0,
    "is_stop_push": 0,
    "is_update_app": 0,
    "switch_list": [
      { "switch_id": 1, "switch_name": "xxx", "switch_state": 1, "switch_rule": "" }
    ],
    "applet_list": [
      { "applet_id": 1, "applet_state": 1, "applet_rule_version": 1, "applet_config_version": 1, "app_name": "" }
    ],
    "reminder_list": [
      { "id": 1, "title": "", "content": "", "start_time": "", "end_time": "", "type": 0, "status": 0 }
    ],
    "control_answer_list": [
      { "id": 1, "pack_name": "", "status": 0 }
    ],
    "control_time_list": [
      { "id": 1, "period_status": 0, "periods": [], "total_time": 0, "use_duration": 0 }
    ],
    "upload_app_list": [],
    "uninstall_list": [],
    "model_whitelist": [],
    "store_pack": [],
    "synchronize_data": 1,
    "forbidden_version": 12,
    "get_all": 1,
    "now_time": 1786955548
  }
}
```

**微信/QQ 轻应用特判**：`control_list` 中 `com.tencent.mm` / `com.tencent.mobileqq` 有独立的 status=1 时执行 `BrandBlockUtil.setBlockState` 特殊处理（微信小程序），勿遗漏。

**control_list 元素字段（实测 AppControlStatus bean）：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `Id` | int | 记录 ID |
| `imei` | string | 设备序列号 |
| `pack_name` | string | 包名 |
| `status` | int | 管控状态（见下方映射） |
| `operated_at` | string | 操作时间（⚠️ 不是 operated） |
| `app_time` | List | 应用时段限制 |
| `temp_use` | object|null | 临时使用 |
| `extra` | int | 附加 |
| `system_mode` | int | 系统模式 |
| `anti_addiction` | object|null | 防沉迷 |

**control_list 的 status → 本地 disabled_state 映射（⚠️ 实测修正：status=2 也禁用）：**

| 云端 status | 本地 disabled_state | 含义 |
|------------|-------------------|------|
| 1 | 0 | 正常（允许） |
| 0 | 1 | 禁用 |
| **2** | **1** | **禁用（删减状态，文档此前遗漏）** |

> 即：`disabled_state = (status == 1) ? 0 : 1`（status={0,2} 都禁用！）

**⚠️ 致命陷阱：空 control_list ≠ 放行！**

实测代码 `GetOnlineAppResponse2`：`if (list != null && list.size() > 0)` 才进入处理循环，**空数组 `[]` 什么都不做**，本地 `install_app_list.disabled_state` 保持不变。已禁用的应用不会自动恢复。必须显式返回包含该应用且 `status=1` 的记录才能解除禁用。

**客户端处理（覆盖本地）：**
- `control_list` → 逐项 update `install_app_list`（disabled_state/app_state/upload_state/network_app_state 全覆盖）
- `password` → update/add/delete `user_info`（**无条件覆盖本地密码**）
- `allow_input_pwd` → 写 SharedPreferences `no_allow_input_pwd` + Settings.Global `rby_enable_start_machine_by_password`
- 其余各 `xxx.status` → 对应各控制开关

**⚠️ 响应外壳注意**：jpush/content 实测返回 `{"status":1,"data":{...}}`，**没有 errno/errmsg 字段**（Gson 解析多余字段忽略、缺失字段无害）。

---

### 1.2 心跳 ★确认在线（不拉配置）

```
POST http://parent-manage.readboy.com/api/v1/heart_beat
```

**请求参数：** signature + imei + timestamp + app_id + screen_off(屏幕是否关)

**响应：** 仅解析 `status==1`（在线），**不解析任何配置**。

```json
{ "status": 1, "errno": 0, "errmsg": "", "timestamp": "1723000000000" }
```

---

### 1.3 最后一条推送

```
POST http://parent-manage.readboy.com/api/v1/push/get_last_push
```

**请求参数：** signature + imei + timestamp + app_id + push_type

**响应：**

```json
{
  "status": 1, "errno": 0, "errmsg": "", "timestamp": "1723000000000",
  "data": { "push_type": 1, "content": "...", "create_time": "..." }
}
```

---

### 1.4 禁用列表（黑白名单）

```
POST http://parent-manage.readboy.com/api/v1/install/forbidden_list
```

**请求参数：** signature + imei + timestamp + app_id

**响应：**

```json
{
  "status": 1, "errno": 0, "errmsg": "", "timestamp": "1723000000000",
  "data": {
    "white_list": { "pack_names": ["com.tencent.mm", "com.tencent.qq"] },
    "cooperation_list": { "pack_names": ["com.readboy.xxx"] }
  }
}
```

---

### 1.5 激活状态查询

```
POST http://parent-manage.readboy.com/api/v1/machine/get_active_status
```

**请求参数：** signature + imei + timestamp + app_id

**响应：**

```json
{
  "status": 1, "errno": 0, "errmsg": "", "timestamp": "1723000000000",
  "data": { "activated": 1 }
}
```

---

## 二、上传类（平板 → 云端）

### 2.1 密码上传（设置/修改密码时）

```
POST http://parent-manage.readboy.com/api/v1/password/upload
```

**请求参数：** signature + imei + timestamp + app_id + password + is_long_pwd

**响应：** 标准结构 `{status, errno, errmsg, timestamp}`

### 2.2 设备信息上传

```
POST http://parent-manage.readboy.com/api/v1/machine/uploadInfo
```

**请求参数：** signature + imei + timestamp + app_id + 设备信息字段

**响应：** 标准结构

### 2.3 已安装应用列表上传

```
POST http://parent-manage.readboy.com/api/v1/install/upload_list
```

**请求参数：** signature + imei + timestamp + app_id + app 列表

**响应：** 标准结构

### 2.4 卸载应用上传

```
POST http://parent-manage.readboy.com/api/v1/uninstall/uploadApps
```

**请求参数：** signature + imei + timestamp + app_id + app 列表

**响应：** 标准结构

### 2.5 管控状态上传（本地修改 → 云端）

```
POST https://parentadmin.readboy.com/v1/appinfo/controlApp/upload
```

**请求参数：** signature + imei + timestamp + app_id + 管控状态列表（add/update/delete）

**响应：** 标准结构

### 2.6 隐藏应用上传

```
POST http://parent-manage.readboy.com/api/v1/hide_app/upload
```

**请求参数：** signature + imei + timestamp + app_id + 隐藏列表

**响应：** 标准结构

### 2.7 使用时长上传

```
POST http://parent-manage.readboy.com/api/v1/time/UploadTimeUsage
```

**请求参数：** signature + imei + timestamp + app_id + 时长数据

**响应：** 标准结构

### 2.8 定位上传

```
POST http://parent-manage.readboy.com/api/v1/location/upload
```

**请求参数：** signature + imei + timestamp + app_id + 定位数据

**响应：** 标准结构

### 2.9 设备状态上传

```
POST http://parent-manage.readboy.com/api/v1/device_status/upload
```

**请求参数：** signature + imei + timestamp + app_id + 设备状态

**响应：** 标准结构

### 2.10 密码输入错误记录上传

```
POST http://parent-manage.readboy.com/api/v1/password/correct_record
```

**请求参数：** signature + imei + timestamp + app_id + 记录

**响应：** 标准结构

### 2.11 截屏上传

```
POST http://parent-manage.readboy.com/api/v1/screenshot/upload
```

**请求参数：** signature + imei + timestamp + app_id + 截图数据

**响应：** 标准结构

---

## 三、控制类（云端 → 平板，远程指令）

### 3.1 远程关机

```
POST http://parent-manage.readboy.com/api/v1/shutdown/uploadFunc
```

**请求参数：** signature + imei + timestamp + app_id + 指令

**响应：** 标准结构

### 3.2 JPush 指令执行

```
POST http://parent-manage.readboy.com/api/v1/jpush/execute
```

**请求参数：** signature + imei + timestamp + app_id + execute_type + 指令内容

**响应：** 标准结构

### 3.3 系统模式上传/切换

```
POST http://parent-manage.readboy.com/api/v1/system_mode/upload
```

**请求参数：** signature + imei + timestamp + app_id + system_mode

**响应：** 标准结构

### 3.4 关闭禁用模式

```
POST http://parent-manage.readboy.com/api/v1/disable_mode/close
```

**请求参数：** signature + imei + timestamp + app_id

**响应：** 标准结构

### 3.5 控制 App 上传（管控应用列表）

```
POST https://parentadmin.readboy.com/v1/appinfo/controlApp/upload
```

**请求参数：** signature + imei + timestamp + app_id + 管控列表

**响应：** 标准结构

---

## 四、身份类（激活/解绑）★关键

### 4.1 设备激活（重新绑定）

```
POST http://parent-manage.readboy.com/api/v1/machine/active
```

**请求参数（全部走 HTTP Header！）：**

| Header | 值 |
|--------|-----|
| `signature` | getSign2() |
| `imei` | 设备序列号 |
| `timestamp` | 毫秒时间戳 |
| `app_id` | parent-manage |
| `active_code` | **激活码（家长端生成，唯一真人凭证）** |

**响应：**

```json
{ "status": 1, "errno": 0, "errmsg": "success", "timestamp": "1723000000000" }
```

**成功处理：** `Settings.Global("rby_pad_activate_state") = 1` → 触发全量拉取

### 4.2 设备解绑

```
POST https://parentadmin.readboy.com/v1/machine/cancel_bindings
```

**请求参数（Body）：** signature + imei + timestamp + app_id（+ uid）

**响应：**

```json
{ "status": 1, "errno": 0, "errmsg": "success", "timestamp": "1723000000000" }
```

**成功处理：** 本地全清（密码/管控/记录/商城控制等）

### 4.3 机器信息查询（含密码）

```
POST http://parent-manage.readboy.com/api/v1/machine/info
```

**请求参数：** signature + imei + timestamp + app_id

**响应：**

```json
{
  "status": 1, "errno": 0, "errmsg": "", "timestamp": "1723000000000",
  "data": { "password": "123456", "activated": 1 }
}
```

### 4.4 是否允许输入密码上传

```
POST http://parent-manage.readboy.com/api/v1/uploadAllowPwd
```

**请求参数：** signature + imei + timestamp + app_id + **allow**（1/0）

> ⚠️ 反编译 UploadAllowPwdResponse 确认：参数名是 **`allow`**（不是 `allow_pwd`！），值对应服务器 `allow_pwd` 字段（应用启动密码）。传 `allow_pwd` 服务器返回 status:1 但不生效。
> ⚠️ 注意：此接口控制的是 **allow_pwd（应用启动密码）**，不是 allow_input_pwd（开机/进入家长管理时密码框能否输入）。真正改 allow_input_pwd 的接口在 api-super 域（见 7.4）。

**响应：** 标准结构

---

## 五、功能类（其他所有接口）

| 接口 | URL | 请求参数 | 响应 |
|------|-----|---------|------|
| 下载等级查询 | `http://parent-manage.readboy.com/api/v1/controlExtend/getDownloadLevel` | 标准参数 | `{status, errno, errmsg, timestamp, data:{download_level}}`（⚠️ 2026-09 修正：字段是 `download_level`，原误记为 `level`；反编译 GetDownloadLevelResponse 确认 `optJSONObject("data").optInt("download_level")`，成功后写入本地 `control_state` 表） |
| 更新下载等级 | `http://parent-manage.readboy.com/api/v1/controlExtend/updateDownloadLevel` | 标准参数 + level | 标准结构 |
| 下载等级上传 | `http://parent-manage.readboy.com/api/v1/controlExtend/uploadFunc` | 标准参数 | 标准结构 |
| 监听器功能上传 | `http://parent-manage.readboy.com/api/v1/listener/uploadFunc` | 标准参数 | 标准结构 |
| 蓝牙控制上传 | `http://parent-manage.readboy.com/api/v1/bluetooth/upload` | 标准参数 | 标准结构 |
| USB 控制上传 | `http://parent-manage.readboy.com/api/v1/control_usb/upload` | 标准参数 | 标准结构 |
| 作业聚焦模式 | `http://parent-manage.readboy.com/api/v1/homework/focus_mode` | 标准参数 | `data:{...}` |
| 作业功能上传 | `http://parent-manage.readboy.com/api/v1/homework/uploadFunc` | 标准参数 | 标准结构 |
| 作业模型功能 | `http://parent-manage.readboy.com/api/v1/homework/modelFunc` | 标准参数 | `data:{...}` |
| 语音限制次数 | `http://parent-manage.readboy.com/api/v1/voiceLimit/getUseCount` | 标准参数 | `data:{use_count}` |
| 语音限制上传 | `http://parent-manage.readboy.com/api/v1/voiceLimit/uploadFunc` | 标准参数 | 标准结构 |
| 轻应用规则 | `http://parent-manage.readboy.com/api/v1/liteApp/getRules` | 标准参数 | `data:{...}` |
| 轻应用配置 | `http://parent-manage.readboy.com/api/v1/liteApp/getConfigs` | 标准参数 | `data:{...}` |
| 轻应用申请 | `http://parent-manage.readboy.com/api/v1/liteApp/appletApply` | 标准参数 | 标准结构 |
| 轻应用等级上传 | `http://parent-manage.readboy.com/api/v1/liteApp/uploadLevel` | 标准参数 | 标准结构 |
| 轻应用功能上传 | `http://parent-manage.readboy.com/api/v1/liteApp/uploadFunc` | 标准参数 | 标准结构 |
| 提醒已读 | `http://parent-manage.readboy.com/api/v1/reminder/read` | 标准参数 | 标准结构 |
| 弹窗记录上传 | `http://parent-manage.readboy.com/api/v1/popup/upload_record` | 标准参数 | 标准结构 |
| 弹窗状态上传 | `http://parent-manage.readboy.com/api/v1/popup/upload_state` | 标准参数 | 标准结构 |
| 辅导控制上传 | `http://parent-manage.readboy.com/api/v1/tutor_control/uploadFunc` | 标准参数 | 标准结构 |
| 提醒上传 | `http://parent-manage.readboy.com/api/v1/reminder/upload` | 标准参数 | 标准结构 |
| 重置日查询 | `http://parent-manage.readboy.com/api/v1/time/get_rest_day` | 标准参数 | `data:{...}` |
| 锁定状态上传 | `http://parent-manage.readboy.com/api/v1/time/uploadLockStatus` | 标准参数 | 标准结构 |
| 时间状态更新 | `http://parent-manage.readboy.com/api/v1/time/updateStatus` | 标准参数 | 标准结构 |
| 护眼状态更新 | `http://parent-manage.readboy.com/api/v1/eyeshield/updateStatus` | 标准参数 | 标准结构 |
| 答题控制更新 | `http://parent-manage.readboy.com/api/v1/controlAnswer/updateStatus` | 标准参数 | 标准结构 |
| AI 课程版本上传 | `http://parent-manage.readboy.com/api/v1/uploadAICourseVersion` | 标准参数 | 标准结构 |
| 设备日志上传 | `http://parent-manage.readboy.com/api/v1/uploadDeviceLog` | 标准参数 | 标准结构 |
| 统计上传 | `http://parent-manage.readboy.com/api/v1/uploadStatistics` | 标准参数 | 标准结构 |
| miPush 状态上传 | `https://parentadmin.readboy.com/v1/machine/miPushStatus/upload` | 标准参数 | 标准结构 |
| jpush 已执行 | `https://parentadmin.readboy.com/v1/jpush/executed` | 标准参数 | 标准结构 |
| 可控状态上传 | `https://parentadmin.readboy.com/v2/machine/controllableStatus/upload` | 标准参数 | 标准结构 |

> "标准参数" = signature + imei + timestamp + app_id（见 0.2）
> "标准结构" = `{status, errno, errmsg, timestamp}`（见 0.3）

---

## 六、模拟服务端要点（如果厂商跑路后自建）

1. **域名解析劫持**：改平板 hosts，把 `parent-manage.readboy.com` 指向自己的服务器（需 root 或系统权限）
2. **最少实现 3 个接口**：
   - `/api/v1/jpush/content`（下发配置）
   - `/api/v1/heart_beat`（回复 `{"status":1}` 保持在线）
   - `/api/v1/machine/get_active_status`（回复 `{"data":{"activated":1}}`）
3. **响应格式**：所有接口都必须返回 `{status, ...}` 外壳；**jpush/content 的配置字段必须在 `data` 对象内**，否则客户端解析失败、永不应用配置
4. **签名验证**：客户端不验证服务器响应签名（响应无签名），但**请求必须带正确签名**（signature 用硬编码密钥可算）
5. **⚠️ 空 control_list 不放行！** 见下方正确放行配置——必须显式列出每个已禁用应用并给 status=1，空列表只会什么都不做
6. **版本号机制**（jpush/content 响应里）：`forbidden_version`/`ask_model_version`/`applet_config_version` 一旦高于本地版本，会触发对应功能重传（0x29 USB状态/0x49 作业模型/0x3e 小程序配置）

**正确放行配置（必须显式列出应用并 status=1，不能靠空列表）：**

```json
{
  "status": 1,
  "data": {
    "app_control": {
      "control_list": [
        { "pack_name": "com.tencent.mm", "status": 1 },
        { "pack_name": "com.tencent.qq", "status": 1 }
      ]
    },
    "password": { "password": "", "is_long_pwd": 0 },
    "allow_input_pwd": { "status": 1 },
    "allow_pwd": { "status": 1 },
    "clear_password": 1,
    "disable_mode": { "status": 0 },
    "shutdown": { "status": 0 },
    "synchronize_data": 1,
    "get_all": 1
  }
}
```

**实测真实响应示例（imei=95eab027, 2026-08-17 抓包）：**

```json
{
  "status": 1,
  "data": {
    "applet_config_version": 17,
    "applet_rule_version": 7,
    "ask_model_version": 6,
    "forbidden_version": 12
  }
}
```

```json
{
  "status": 1,
  "data": {
    "app_control": {
      "control_list": [
        {
          "Id": 428420075,
          "imei": "95eab027",
          "pack_name": "com.tencent.mm",
          "status": 0,
          "app_time": [],
          "temp_use": null,
          "extra": 0,
          "system_mode": 2,
          "anti_addiction": null
        }
      ]
    },
    "password": {"is_long_pwd": 0, "password": "347911"},
    "allow_input_pwd": {"status": 0},
    "allow_pwd": {"status": 0},
    "control_extend": {"download_level": 3, "operated": 1, "updated_at": 1775994266},
    "control_time": {"anti_addiction": null, "control_time_list": [], "model_whitelist": 1, "time_lock_status": 0},
    "disable_mode": {"status": 0, "note": "", "report_loss": 0, "mami_command": 0},
    "forbidden_version": 12,
    "get_all": 1,
    "now_time": 1786955548,
    "whitelist": {"app_list": [], "model_whitelist": 1}
  }
}
```

> 实测：该设备 29 个已管控应用，19 个 status=0（禁用），包括微信、百度作业帮、星图、有道计算器、Adobe AIR 等。

---

## 七、手机端家长助手（家长 App）api-super 域接口 ★新发现

> 来源：`家长助手 v2.9.57 / v2.6.4`（com.readboy.rbmanager，手机端家长 App）反编译。
> 域名 `https://api-super.readboy.com/api/`，**与平板端完全不同的认证体系**。
> **关键价值**：平板端（parent-manage/parentadmin）**没有**时间管控、允许输入密码的修改接口（反编译 + 40+ 路径暴力探测均确认 404）；这两个功能**只在 api-super 域有**，且强制 token。

### 7.1 签名算法（Util.smali getSn）

```java
// 密钥常量（硬编码在 APK）
SECRET  = "2f6de49d30f32a4dbf67500b80bb7074";
PACKAGE = "com.readboy.rbmanager";

String getSn(uid8, timestamp, arg3) {
    return uid8 + timestamp
         + MD5(timestamp + SECRET + arg3)
         + PACKAGE;
}

String getUid8(int uid) { return String.format("%08d", uid); }  // 8位前补零
String getTimestamp()   { return String.valueOf(System.currentTimeMillis() / 1000); }  // 秒
```

- **已登录**：`arg3 = MD5(uid8)`（uid 为家长账号 uid）
- **登录时**：`arg3 = MD5(PACKAGE)`，`uid8 = "00000000"`

### 7.2 认证流程（token 强制）

```
GET https://api-super.readboy.com/api/mobile_login
    ?sn=getSn("00000000", ts, MD5("com.readboy.rbmanager"))
    &username=手机号
    &password=MD5(密码)          ← 账号密码登录，无需验证码
    &ua=1/android10/.../com.readboy.rbmanager/290/...   ← 登录同样带 ua（拦截器统一追加）
```

**响应**（MobileRegisterResponse）：

```json
{ "uid": "12345678", "access_token": "xxxxxx", "access_expire": 2592000, "mobile": "13x...", "registered": 1, "errno": 0 }
```

登录后所有请求带 **`sn=getSn(uid8, ts, MD5(uid8))` + `token=access_token`**。

**⚠️ 实测（2026-08）**：不带 token 请求时，签名验证通过后返回 `{"errmsg":"token无效","errno":8002}`——token 无法绕过，必须登录。签名参数名是 `sn`（不是 signature），传平板端签名返回 7001「签名不能为空」，传错 uid 返回 7003「签名无效」。

### 7.3 请求方式、请求头与 ua 参数（★完整说明）

**请求头：无任何自定义请求头！**

| 检查项 | 结论（反编译确认） |
|--------|-------------------|
| Retrofit 注解 | 全部接口只有 `@QueryMap`，**无 @Header/@Headers** |
| OkHttp 配置 | `ApiRetrofit` 只有 CommonInterceptor + 日志/缓存拦截器 + 10MB 缓存 + 超时，**零 addHeader** |
| 参数位置 | 全部在 **URL query string**（GET 和 POST 都是 query，POST body 为空） |
| Content-Type | 不强制（curl 无 header 也能通） |
| User-Agent | 常规 UA 即可，服务器不校验 |

**ua 参数（query 参数，不是请求头！）**

- `ApiRetrofit$CommonInterceptor` 自动给每个 URL 追加 `ua=<值>`（仅当 URL 不含 `ua=` 时）
- 格式（反编译 `Util.getOauthUAPro()`）：

```
1/android<系统版本>/<机型>/<包名>/<版本码>/<设备UUID>
```

- 示例：`1/android10/NB-H90/com.readboy.rbmanager/290/5c3a1b2e...`
- **跳过条件**：URL 已含 `ua=` 直接放行；URL 含 `get_last_check_device` 不追加
- **非强制**：实测不带 ua 也能收到业务响应（7001/7003/8002）——服务器不校验 ua

**完整请求示例（GET，带 ua）：**

```
GET https://api-super.readboy.com/api/parent_control/time_setting
    ?sn=000000001787625...com.readboy.rbmanager
    &token=xxxxxx
    &imei=95eab027
    &ua=1/android10/NB-H90/com.readboy.rbmanager/290/5c3a1b2e
```

**实测错误码对照**（2026-08，curl 直接请求 api-super 域）：

| 请求情况 | 响应 |
|----------|------|
| 不带 sn，或传平板端签名（signature=getSign2/getSign） | `{"errmsg":"签名不能为空","errno":7001}` |
| sn 格式错 / uid8 或 arg3 用错 | `{"errmsg":"签名无效","errno":7003}` |
| 签名正确但无/错 token | `{"errmsg":"token无效","errno":8002}` |
| 签名 + token 正确（带 ua 与否均可） | `{"errno":0,...}` |

> ⚠️ 签名验证顺序：先验 `sn`（7001/7003），通过后再验 `token`（8002）。ua 不在验证链中。

### 7.4 时间管控接口（⭐ 平板端没有）

#### 拉取时间管控配置

```
GET https://api-super.readboy.com/api/parent_control/time_setting
    ?sn=...&token=...&imei=设备序列号
```

**响应**（TimeSettingResponse）：

```json
{
  "errno": 0, "errmsg": "",
  "anti_switch": 1, "limit_switch": 1, "time_switch": 1, "extra_day": 0,
  "anti_addiction": { "use_duration": 3600, "rest_duration": 1800 },
  "data": [{
    "tid": 3462940,
    "imei": "95eab027",
    "group": "1,2,3,4,5,6,0",
    "period_status": 1,
    "periods": [{ "start": 28800, "end": 82800 }],
    "total_time": 14400,
    "status": 1
  }]
}
```

- `total_time`：每日管控总时长（**秒**，14400 = 4 小时）
- `periods[].start/end`：自当天 0 点起的**秒**（28800 = 8:00，82800 = 23:00）
- `group`：逗号分隔的星期（0 = 周日）
- `anti_addiction`：防沉迷（使用时长/休息时长，秒）

#### 设置时间管控

```
POST https://api-super.readboy.com/api/parent_control/set_time
    ?sn=...&token=...&imei=...&group=1,2,3,4,5,6,0&period_status=1
    &periods=[{"start":28800,"end":82800}]&total_time=14400
```

| 参数 | 说明 |
|------|------|
| `tid` | 已有配置 ID（修改时传，新建不传） |
| `group` | 星期（逗号分隔，0=周日） |
| `period_status` | 0/1 是否启用时间段 |
| `periods` | JSON 字符串 `[{"start":秒,"end":秒}]`（period_status=1 时传） |
| `total_time` | 每日总时长秒（启用总时长时传） |

**响应**：`{ "errno": 0, "errmsg": "", "status": 1 }`

#### 其他时间接口

| 接口 | 说明 |
|------|------|
| `GET parent_control/time_switch` | 时间管控总开关（sn+token+imei+...） |
| `GET parent_control/set_anti_addiction` | 设置防沉迷（use_duration/rest_duration） |
| `GET parent_control/delete_time_setting` | 删除时间设置 |
| `GET parent_control/today_time_setting` | 今日时间设置 |

### 7.5 密码接口（⭐ 允许输入密码平板端没有）

#### 修改 / 清除家长管理密码

```
POST https://api-super.readboy.com/api/parent_control/update_password
    ?sn=...&token=...&imei=...&new_pwd=明文密码&is_long_pwd=1
```

- `new_pwd` 为**明文**（trim 后直接传，无 MD5）
- 清除密码：`new_pwd=""`（App 提示「已清除平板端家长管理密码」）
- `is_long_pwd`：1=长密码

#### 允许输入密码（⭐ 对应平板端 allow_input_pwd，设备端无此接口）

```
GET https://api-super.readboy.com/api/parent_control/change_allow_input_pwd
    ?sn=...&token=...&imei=...&allow_input_pwd=1
```

- `allow_input_pwd=1` 允许输入密码；`0` 禁止（键盘点击 Toast「根据管控策略，本机禁止输入密码」）

#### 允许启动密码（allow_pwd）

```
POST https://api-super.readboy.com/api/parent_control/update_allow_pwd
    ?sn=...&token=...&imei=...&allow_pwd=1
```

> ⚠️ **参数名对比**：手机端 api-super 域用 `allow_pwd`；平板端 parent-manage 域（uploadAllowPwd）用 `allow`（见 4.4）——两个域参数名不同！

#### 其他密码接口

| 接口 | 说明 |
|------|------|
| `GET parent_control/get_control_pwd` | 获取管控密码 |
| `GET parent_control/password_record` | 密码修改记录 |

### 7.6 设备接口

```
GET https://api-super.readboy.com/api/parent_control/device_list
    ?sn=...&token=...&new_first=1&only_power=1
```

**响应**（DeviceListResponse.DataBean 关键字段）：

```json
{
  "errno": 0, "errmsg": "",
  "data": [{
    "imei": "95eab027",
    "allow_input_pwd": 1,
    "has_allow_pwd": 1,
    "has_control_time": 1,
    "has_input_pwd": 1,
    "bluetooth_status": 1
  }]
}
```

### 7.7 与平板端差异对照

| 项目 | 平板端 parent-manage/parentadmin | 手机端 api-super |
|------|----------------------------------|------------------|
| 签名 | getSign2 / getSign（signature 参数） | getSn（sn 参数） |
| 认证 | 无 token，签名即身份 | **token 强制**（登录后 access_token） |
| 请求头 | 部分接口带 `Authentication: 4G:<MD5签名>` 认证头 | **无任何自定义请求头**，仅 query 带 ua（见 7.3） |
| 时间管控修改 | ❌ 无 | ✅ time_setting / set_time / time_switch / set_anti_addiction |
| 允许输入密码 | ❌ 无（uploadAllowPwd 实为 allow_pwd） | ✅ change_allow_input_pwd |
| 允许启动密码 | ✅ uploadAllowPwd（参数 `allow`） | ✅ update_allow_pwd（参数 `allow_pwd`） |
| 密码修改 | ✅ password/upload | ✅ update_password（new_pwd 明文） |
| 管控列表 | ✅ controlApp/upload | ✅ control_app / app_list |

---

## 八、应用商店（cn.dream.android.appstore）网络接口 ★2026-09 新增

> 来源：读书郎应用商店 APK 反编译（Retrofit + OkHttp + Gson）。
> 应用商店是安装限制体系的**客户端执行者**：家长管理负责下发策略，但实际拦截下载/安装动作的是应用商店与系统 Settings。
> 本章含两套接口：① 应用商店以独立 `app-store` 身份调用**家长管理域**的 4 个接口（与平板端家长管理同一套服务端！）；② 商店主域 g-apkstore.strongwind.cn 的 57 个接口。

### 8.1 应用商店 → 家长管理域（app-store 身份）⭐重点

**认证体系（与平板端同构但密钥不同）：**

```java
// ParentManagerUtils.smali 硬编码
app_id  = "app-store";                          // ← 不是 parent-manage！
appsec  = "c070fbad7db26253ce166a3991a3660e";   // 应用商店自己的密钥
baseUrl = "https://parent-manage.readboy.com"; // 注意 HTTPS（平板端走 http://）

String generateSignature(timestamp秒) {
    return MD5(timestamp秒 + appsec + MD5("app-store"));  // 与平板端 getSign2 同构
}
```

> ⚠️ 安全观察：服务端同时接受两套身份（parent-manage / app-store），各自密钥都硬编码在各自 APK 里，拿到任一密钥即可伪造对应身份的请求。商店请求走 HTTPS，抓包需解密。

#### 8.1.1 下载等级查询

```
GET https://parent-manage.readboy.com/api/v1/controlExtend/getDownloadLevel
    ?timestamp=<10位秒>&app_id=app-store&signature=<MD5>&imei=<设备序列号>
```

**响应（ControlStateBean，⚠️ 与第五章同一接口，但商店端解析字段更多）：**

```json
{
  "status": 1,
  "data": {
    "download_level": 3,
    "password": "123456",
    "imei": "95eab027",
    "control_store_premium": 0
  }
}
```

| 字段 | 类型 | 商店端用途 |
|------|------|-----------|
| `status` | int | 1 才使用 data；否则回退本地 provider |
| `data.download_level` | int | 下载等级 0/1/2/3（见 8.4） |
| `data.password` | string | 家长密码（8.1.2 回源用） |

#### 8.1.2 家长密码回源

```
GET https://parent-manage.readboy.com/api/v1/machine/info
    ?timestamp=<秒>&app_id=app-store&signature=<MD5>&imei=<序列号>
```

**响应：同 ControlStateBean**。商店本地 `user_info` 表查不到家长密码时用此接口回源：`data.password` 非空 → 视作「受限模式」（进入下载等级判定）；空 → 放行。

#### 8.1.3 申请解锁（向手机家长端发送下载请求）⭐平板端没有的接口

```
POST https://parent-manage.readboy.com/api/v1/install/apply
Content-Type: application/x-www-form-urlencoded
```

**FormBody 参数：**

| 参数 | 值 |
|------|-----|
| `app_id` | app-store |
| `timestamp` | 10位秒 |
| `signature` | MD5(秒+appsec+MD5(app-store)) |
| `serial` | 设备序列号 |
| `pack_name` | 被拦截的应用包名 |
| `firmware` | 机型（Constants.model） |
| `firmwareversion` | 固件版本 |
| `storeversion` | 商店自身 versionCode |
| `systemversion` | Build.VERSION.SDK_INT |

**响应：仅检查 HTTP 2xx，不解析 body**（UIHandler 0xc8/0xc9）：

- HTTP 成功 → Toast「已向手机家长端发送下载请求」（手机家长 App 收到后处理）
- 失败 → Toast「向手机家长端发送下载请求失败」

#### 8.1.4 更新包列表上报

```
POST https://parent-manage.readboy.com/api/v1/install/upload_update_list
```

**FormBody 参数：** `app_id` + `timestamp` + `signature` + `imei` + `pack_names`（包名列表字符串）。回调仅记日志，失败不重试。

### 8.2 商店主域 g-apkstore.strongwind.cn（57 个接口）

**基础配置：**

```
正式环境: http://g-apkstore.strongwind.cn   （HTTP 明文！）
测试环境: http://dreamtest.strongwind.cn:7513
```

**全局拦截器（CallManager$HeaderInterceptor，每个请求自动附加）：**

- Query 参数：`firmware`(机型)、`firmwareversion`、`storeversion`(商店版本码)、`systemversion`(SDK_INT)、`device`(机型)、`chipset`、`isParent`(是否家长模式)、`innername`(内部型号)、`hardware`(product)
- 请求头：`Authorization: Bearer <token>` + `uid: <uid>`（来自读书郎账号 provider `com.readboy.provider.UserDbSearch` 的 UserBaseInfo，未登录为空/0）+ `Accept-Encoding: gzip,deflate,sdch`

**接口清单（Q=Query参数，F=FormBody参数）：**

| 动词 | 路径 | 参数 | 用途 |
|------|------|------|------|
| GET | `/apps?query&page&size` | Q | 搜索应用 |
| GET | `/apps/{id}` / `/apps/{package}` | — | 应用详情（返回原始 JSON 字符串） |
| GET | `/apps2/{package}` | — | 应用详情（带类型） |
| GET | `/preapps2?query&page&size` | Q | 预装应用搜索 |
| GET | `/categories/v2` / `/v4` / `/v5` | — | 分类列表（三个版本） |
| GET | `/categories/{id}/apps?page&size` | Q | 分类下应用列表 |
| GET | `/categories/{id}/ranking` | — | 分类榜单 |
| GET | `/category/recommend` | — | 分类推荐 |
| GET | `/themes?firmware&page&size` | Q | 专题列表 |
| GET | `/themes/{id}/apps?page&size` | Q | 专题应用 |
| GET | `/recommends3` / `/xuefenrecommend` / `/getxuefenlist` | — | 推荐/学分推荐 |
| GET | `/searchrecommend` / `/hotsearch` / `/hotquery` | — | 搜索推荐/热门 |
| GET | `/getforbidinfo?version` | Q | **⚠️全服禁装包名列表**（见下方） |
| GET | `/getOtaAppInfo?applist` | Q | OTA 应用信息（预装/更新检查） |
| GET | `/getbetaapp?pkgname` | Q | Beta 应用 |
| GET | `/getdiffupdate?pkgname&oldhash&newhash` | Q | 差分更新包 |
| GET | `/update?pkg&version` | Q | 单应用更新检查 |
| POST | `/download` | F: appId, versionCode, device, serial, mac, type, **level** | 下载计数上报（level=当前下载等级） |
| POST | `/cwdownload` | F: appId, versionCode, device, serial, mac, type | CW 渠道下载上报 |
| POST | `/appstatus` | — | 应用状态上报 |
| GET | `/getwelcomelist` | — | 开屏欢迎页 |
| GET | `/bannersign?u_id` | Q | 签到横幅 |
| GET | `/usersign?u_id&type` / `/getsigninfo?u_id` / `/userdowncount?u_id&type` | Q | 签到/下载统计 |
| GET | `/getallvoteinfo?timestamp` / `/getvoteapp?timestamp` / `/isvoted?uid&voteId&timestamp` / `/rewardName?voteId` | Q | 投票活动 |
| POST | `/vote` / `/vote_credit` | F: appId, comment, uid, userName, voteId | 投票 |
| GET | `/getRedeems?timestamp` / `/getNewRedeem` / `/getAllRedeemCode?uid&timestamp` / `/getRedeemCode?redeemId&uid` / `/getRedeemById/{id}` | Q | 兑换码 |
| GET | `/gettradelist` | — | 交易列表 |
| POST | `/comment` / PUT `/comment/{id}` | F: appId, content, star | 评论增改 |
| GET | `/apps/{id}/comments?page&size` / `/apps/{id}/comment/{uid}` | Q | 评论查询 |
| GET | `/apps/{id}/recommend/{uid}` / `/apps/{id}/recommend2/{uid}` | — | 详情页推荐 |
| GET | `/getappvideo` / `/getallvideoinfo` / `/getVideoById/{id}` | — | 应用视频 |
| GET | `/getimagetext/{id}` | — | 图文介绍 |
| GET | `/getcwinfo` / `/getcw_detail` | Q: pkgname, ua, webua, serial, sw, sh, dpi, mac, versionname | CW 渠道信息 |

**⚠️ /getforbidinfo 响应与存储（服务端全局禁装名单，独立于家长管理）：**

```json
{ "version": "12", "data": ["com.xxx.a", "com.xxx.b"] }
```

- 应用商店启动时携带本地版本号请求；`data` 非空 → 清空并重建本地 `forbid_install_table`（`_id, list_version, list_value`）
- 对外暴露 provider：`content://cn.dream.android.appstore.provider.ForbidPkgProvider/forbid_install_table`（仅 query）——家长管理等其它应用可读

### 8.3 周边域名

| 域名/URL | 用途 |
|---------|------|
| `https://api.dteacher.readboy.com/credit/v2/user/credit?app_id=…` | 学分查询（Bearer token，读书郎账号） |
| `https://api.dteacher.readboy.com/credit/v2/order/create` | 创建学分订单。参数：amount/app_id/body/nonce/out_trade_id/sign_type=MD5/subject/timestamp/user_id + `sign=MD5(参数串&key=8da3932a546494577c4f3a80f308de36)` |
| `https://api-care.readboy.com/api/machine/actTime?sn=<sn>&number=…&device_id=…&t=<秒>` | 激活/活动时间查询 |
| `http://mall.readboy.com:12680/rb_g_mall/toAndroid.php?machineType=<机型>` | 商城入口 URL，写入商店自身 provider（UpdateProvider）供商城应用读取 |

### 8.4 安装管控判定全流程（点击下载按钮）⭐

```
点击下载
  │
  ├─ pkgName 以 "test." 开头 ──────────────→ 直接下载（测试后门）
  │
  └─ parentManagerDownload() → fetchParantLimit() 判定家长模式：
       │
       ├─ 结果 ≤ 0（直接下载）：
       │    -4  ignoreParentLimit（静默更新等场景）
       │    -1  Dream 机器家长模式（Settings.System dream_launcher_mode_lable==1）
       │    -2  处于家长模式（hasParentMode && isInParentMode==1）
       │    -3  本地无家长密码 且 服务器 machine/info 回源 password 为空
       │
       └─ 结果 > 0（受限，需查下载等级）：
            11  家长管理 versionCode ≥ 181225001（新版）
            12  家长管理未安装/查询异常
            13  老版家长管理 或 服务器回源到家长密码
            14  machine/info 网络失败
            │
            ↓ GET /api/v1/controlExtend/getDownloadLevel（8.1.1）
            │   失败/status≠1 → 回退本地 provider control_state.state
            ↓
       judgeParentDownload(level)：
            0 → 放行
            1 → 老版：拦分类 10/11；新版：app.levelId>1 拦
            2 → 老版：拦分类 8/9/10/11/12/13；新版：app.levelId>2 拦
            3 → 一律拦截 → showDownLoadLimitDialog 弹窗
                 └─ 弹窗内可「申请解锁」→ POST /api/v1/install/apply（8.1.3）
       放行 → download()（CW 渠道应用走 fetchCW）
```

**关键常量：**

| 常量 | 值 | 含义 |
|------|-----|------|
| 新版阈值 | versionCode ≥ **181225001** (0xacd4629) | fetchParantLimit 判定「新版家长管理」 |
| levelId 判定阈值 | versionCode ≥ **200608001** (0xbf50901) | canParentDownload 用 levelId 比较；低于则用分类 ID 判定（老版） |

> ⚠️ 两个阈值不一致（181225001 vs 200608001），推测对应家长管理不同中间版本的行为差异。
> ⚠️ 本地兜底：网络不可用时读 `content://com.readboy.parentmanager.AppContentProvider/control_state` 的 `state` 列（家长管理 GetDownloadLevelResponse 成功后写入该表）。

---

## 九、设置中隐藏的 USB 调试选项：显示条件全链路分析 ★2026-09 新增

> 来源：系统 Settings.apk（Android 10 定制）反编译。结论先行：**USB 调试选项是否显示，由家长管理的 `un_mall_app_state` 表决定**（即云端 `allow_unknown_app` 开关）。

### 9.1 标准「USB 调试」被永久隐藏

Android 原生的 `enable_adb`（「USB 调试」开关，AdbPreferenceController）在固件里被硬编码隐藏：

```java
// AdbPreferenceController 构造器（反编译原文）
public AdbPreferenceController(Context context, DevelopmentSettingsDashboardFragment fragment) {
    super(context);
    mFragment = fragment;
    setIsAvailable(false);   // ★ 永久不可见，无任何条件判断
}
```

用户在开发者选项里能看到的唯一 ADB 开关是读书郎定制项（布局 `development_settings_part.xml`，由 `DevelopmentSettingsDashboardFragmentPart` 加载）：

| key | 标题 | 摘要 |
|-----|------|------|
| `enable_usb_connect_pc` | 连接电脑设备允许ADB调试 | 授权允许USB连接电脑设备，开启ADB调试 |

### 9.2 显示条件（ReadboyUsbCnnPreferenceController）⭐核心

```java
// 构造器逻辑（反编译还原）
mUserShowEnable = isThiredAppInstallEnabledByFwq();  // 查家长管理 provider
setIsAvailable(isSystemShowEnable() && mUserShowEnable);

boolean isAvailable() { return mIsAvailable && UserManager.isAdminUser(); }

static boolean isThiredAppInstallEnabledByFwq() {
    Uri uri = Uri.parse("content://com.readboy.parentmanager.AppContentProvider/un_mall_app_state");
    int state = 0;                                    // 查询失败/空表/异常都按 0
    try (Cursor c = resolver.query(uri, null, null, null, null)) {
        if (c != null && c.getCount() > 0 && c.moveToFirst())
            state = c.getInt(c.getColumnIndex("state"));
    } catch (Exception ignored) {}
    return state == 1;                                // ★ 只有 state==1 才返回 true
}

boolean isSystemShowEnable() {
    return SystemProperties.getInt("ro.readboy.control_usb_debug", -1) != 0;  // 未设置=-1 也算 true
}
```

**USB 调试选项显示 ⟺ 同时满足：**

| # | 条件 | 说明 |
|---|------|------|
| 1 | `un_mall_app_state.state == 1` | 通过家长管理 AppContentProvider 查询；空表/未装家长管理/异常 → 一律不显示 |
| 2 | `ro.readboy.control_usb_debug ≠ 0` | 固件属性，出厂未设置（=-1）即满足；仅显式设 0 的机型才隐藏 |
| 3 | 当前是主用户（isAdminUser） | 副用户/访客不显示 |

> ⚠️ 该查询只在控制器构造时执行一次并缓存——**进入开发者选项页面的那一次**决定开关是否出现；退出重进才会重新判定。

### 9.3 与云端配置的联动链（谁写 un_mall_app_state）⭐

`un_mall_app_state.state` 的写入方（家长管理 6.2.8 GetOnlineAppResponse2 反编译）：

```java
// jpush/content 响应处理（节选还原）
if (data.has("allow_unknown_app")) {
    JSONObject obj = data.optJSONObject("allow_unknown_app");
    if (obj != null && obj.has("status")) {
        int status = obj.optInt("status");
        if (PreferencesUtils.getboolean(context, "is_prototype")) {
            mUnMallappStateHelper.update(1);        // 原型机强制允许
        } else {
            mUnMallappStateHelper.update(status);   // ★ un_mall_app_state.state = allow_unknown_app.status
        }
    }
}
```

完整链路：

```
手机家长App「允许安装未知应用」
  → 云端 allow_unknown_app.status (0/1)
  → 平板家长管理 jpush/content 同步 → un_mall_app_state.state
  → Settings 开发者选项页面查询 state==1
  → 显示/隐藏「连接电脑设备允许ADB调试」开关
```

**实测印证**（见第一章实测抓包）：该设备 `"allow_unknown_app": {"status": 0}` → state=0 → USB 调试选项不显示。

> ⚠️ 新版家长管理（6.2.8+）实测陷阱：若云端未下发 `allow_unknown_app` 配置，该表可能为空（此前逆向 ZaralynSetting 修复时确认）→ 查询无行 → state=0 → 选项永不显示，即便家长已在新版机制（install_app_list）里放行。
> 💡 用 ZaralynSetting 打开「全局安装限制」（允许）会同时 upsert `un_mall_app_state.state=1` → 退出重进开发者选项后 USB 调试开关恢复显示。

### 9.4 开关状态与写入行为

**显示状态**：`isUsbConnectPcEnabled() = Settings.Global adb_enabled==1 且 readboy_developer_enabled_adb==1`（两个都开才勾选）

**切换写入**（writeUsbCnnPcEnableSetting）：同步写 `adb_enabled` + `readboy_developer_enabled_adb` 两个 Global 设置，并 notifyChange + 发本地广播 `com.android.settingslib.development.AbstractEnableAdbController.ENABLE_ADB_STATE_CHANGED`。

**可交互条件**：仅当开发者选项页顶部总开关（SwitchBar）打开时 setEnabled(true)（isReadboyAdbEnable = isDevelopmentRootSwitchOn）；ADB 被系统关闭时（onAdbSettingChanged）自动取消勾选。

### 9.5 开发者选项页面本身的门槛

进入页面（关于平板→连点版本号 7 次，标准 AOSP 流程，需主用户）后，onResume 触发 `runCheckParentPassword(0x271a)`：

| 场景 | 行为 |
|------|------|
| 非 user 编译（userdebug/eng 固件） | 自动通过 |
| EBagPad 机型 | 拉起 `cn.dream.ebag.action.SETTING_TEACHER_CHECK` 教师验证 |
| 家长模式 / Dream 模式（dream_launcher_mode_lable==1） | 自动通过 |
| 普通模式 | 拉起 `android.readboy.parentmanager.INPUT_PASSWORD`（家长管理输密码界面）；家长管理未安装则失败 |

密码通过后 `mListContainer` 才可见——**整个开发者选项列表都藏在家长密码验证之后**。

### 9.6 USB 调试的自动管理（工厂/产线逻辑）

`AutoPreInstallFtpListApkService`（开机自动执行，同时也是产线预装 APK 下载服务，见 10.6）中的 ADB 自动治理：

```java
if (isWifiSsidExsisted()) {                     // 检测到产线专用 WiFi SSID
    if (!isUsbConnectPcEnabled())
        writeUsbCnnPcEnableSetting(context, true);   // 强制开启 USB 调试
} else if (Settings.Global.getInt("readboy_pad_now_is_in_factory", 0) == 1) {
    if (!isUsbConnectPcEnabled())
        writeUsbCnnPcEnableSetting(context, true);   // 工厂模式强制开启
} else if (isUsbConnectPcAnyOneNeedClose()) {        // adb_enabled 或 readboy_developer_enabled_adb 任一开着
    writeUsbCnnPcEnableSetting(context, false);      // 强制关闭
    SettingsCleanCachedReceiver.cleanAdbDebuggingKeys(context);  // 并清除全部 ADB 授权密钥！
}
```

> 即：普通环境下即使手动开了 USB 调试，该服务也会在后续时机**强制关闭并清除已授权电脑指纹**。

### 9.7 同款暗门：WiFi「高级选项」（_wfad_）

`WifiConfigController` 里 WiFi 配置页的「高级选项」勾选框使用同一套判定（`SettingsApp.isCheckedReadboyForAdvancedEnable("_wfad_", N)`）：

```java
boolean isCheckedReadboyForAdvancedEnable(String key, int times) {
    if (!Build.IS_USER) return true;                    // 非量产固件直接放行
    if (isThiredAppInstallEnabledByFwq()) return true;  // ★ 同样看 un_mall_app_state.state==1
    // 后门1：本机蓝牙名称 = key + 密码
    String bt = BluetoothAdapter.getDefaultAdapter().getName();
    if (bt.contains(key)) {
        String tail = bt.substring(bt.indexOf(key) + key.length());
        if (isCheckComplexPwdCorrect(tail)) return true;                  // 固定复杂密码（基于日期列表校验）
        if (lunar.getShortLunarNumbersAndMd5().equals(tail)) return true; // 当日农历动态 MD5 密码
    }
    // 后门2：扫描周围 WiFi，SSID = key + 密码 同样放行（售后远程救砖用）
    for (ScanResult wifi : wm.getScanResults()) { ...同上逻辑... }
    return false;
}
```

> 售后逻辑：把平板蓝牙改名（或让平板靠近一个名为 `_wfad_<密码>` 的 WiFi 热点）即可临时解禁高级选项；密码随农历日期变化。

### 9.8 结论速查表

**「连接电脑设备允许ADB调试」开关什么时候显示？**

| 环节 | 条件 |
|------|------|
| 进入开发者选项 | 主用户 + 连点版本号 7 次 |
| 看到选项列表 | 家长密码验证通过（或处于家长/Dream 模式、非量产固件） |
| **看到 USB 调试开关** | **`un_mall_app_state.state==1`**（云端 `allow_unknown_app.status=1`）且 `ro.readboy.control_usb_debug≠0` 且主用户 |
| 开关可点击 | 开发者选项顶部总开关已打开 |
| 开关保持开启 | 非产线 WiFi、非工厂模式（否则会被自动关闭并清授权） |

**让开关显示的可行途径：**

1. 手机家长端打开「允许安装未知应用」（allow_unknown_app=1）→ 云端同步后 state=1
2. 用 ZaralynSetting「全局安装限制」设为允许（会 upsert un_mall_app_state=1）→ 退出重进开发者选项
3. 直接用 root/adb 写 `content://com.readboy.parentmanager.AppContentProvider/un_mall_app_state`（state=1）

---

## 十、系统设置（Settings.apk）自身的网络接口 ★2026-09 补充

> 回答一个常见疑问：Settings 不只是调本地 provider——它内置了 **8 个网络接口**，覆盖售后产线、设备认证、通知黑名单、自更新等场景。
> 域名清单：`api-care.readboy.com`、`c25-screen-stat.readboy.com`、`app-notice-blacklist.readboy.com`、`img.readboy.com`、`g-apkstore.strongwind.cn`、内网 `192.168.16.247`。

### 10.1 EWC 设备认证体系（api-care / c25 域公共参数）⭐

Settings 里有一套独立的「EWC」认证体系（SettingsEwcCommonUtils），用于售后/产线相关接口，与家长管理、应用商店的签名都不同：

```java
// 反编译还原（SettingsEwcCommonUtils）
String AUTH_KEY = "8df5bce4b208be84b5c76a6a00364467";  // 硬编码密钥

// 公共 query 参数（四个接口通用）：
//   number    = 屏幕序列号（DSI/MIPI 读取的 LCD SN，read_dsi_mipi_rw）
//   sn        = SettingsEwcCommonUtils.getDeviceSN() 签名（见下）
//   device_id = Build.getSerial()
//   t         = 秒时间戳

// deviceInfo = model/"/" + deviceId + "/" + appId + "/" + versionCode（'/' 分隔）
String getDeviceSN(context, t, number) {
    return MD5(deviceInfo + number + t);   // 缓存 60 秒（checkAuthToken 节流）
}
```

### 10.2 屏幕/LCD 信息上报（开机）

```
GET https://c25-screen-stat.readboy.com/api/screenState?number=%s&sn=%s&device_id=%s&t=%s
```

- 触发：`SettingsBootCompletedReceiver.writeLcdInfoToFtpTask`（开机广播）
- 上报内容：LCD 序列号、读写 DSI/MIPI 寄存器值（write_dsi_mipi_rw / read_dsi_mipi_rw）
- 方法名带「Ftp」是历史遗留（早年写 FTP，后改 HTTP POST/GET）

### 10.3 设备 SN/barcode 回源（关于平板页）

```
GET https://api-care.readboy.com/api/machine/info?number=%s&sn=%s&device_id=%s&t=%s
```

- 触发：`DeviceInfoSettings$MyUpdateDeviceSnInfoTask`（进入「关于平板」，节流间隔内不重复请求）
- 响应（readDeviceSN_InfoFromFWQ 解析）：

```json
{ "code": 0, "msg": "ok", "data": { "barcode": "R50XXXXXX..." } }
```

- `data.barcode` 写入 `Settings.Global readboy_pad_device_serial_number`（关于平板页显示的 SN 来源；也供应用商店等读取）
- 同域 `api-care.readboy.com/api/machine/actTime` 见 8.3（应用商店在用）

### 10.4 AI 学习房间检查

```
GET https://api-care.readboy.com/api/ai_learn_room/check?number=%s&sn=%s&device_id=%s&t=%s
```

- 触发：`PowerOffKeeperService`（常驻服务）

### 10.5 通知黑名单（版本化拉取）⭐

```
GET https://app-notice-blacklist.readboy.com/blacklist/<本地版本号>?prop=true
```

**这不是单纯的"黑名单"，而是一份多用途云端应用管控配置**，由 `PowerOffKeeperService` 随机延迟轮询拉取（同名下载逻辑也存在于独立系统应用 com.readboy.killapp，两份各存各的）。

**响应（版本化 JSON）：**

```json
{
  "code": 0,
  "data": {
    "latest_version": 12,
    "data": {
      "4": ["com.xxx.a", "com.xxx.b"],
      "Prop": [
        {
          "pkg_name": "com.xxx",
          "models_and10": ["NB-H90"],
          "delay": { },
          "content": ""
        }
      ]
    }
  }
}
```

**存储：** `data.latest_version > 本地 fwq_cfg_version` 才更新；内容存 SharedPreferences（`fwq_cfg_data/fwq_cfg_version/fwq_cfg_md5/fwq_cfg_last_update_time`）。

**两个已实锤的用途：**

1. **深度休眠隐藏应用（键 `"4"`，Settings 消费）**：`AppInfoDashboardFragment.setActivityDisplayByComponentName` —— 隐藏应用时若包名在 `"4"` 列表中，除了 disable 桌面入口 Activity 隐藏图标，还连带 `setServiceEnabledByPkgName` + `setReceiversEnabledByPkgName` **禁用该包全部 Service 和广播接收器** → 应用完全休眠：不跑后台、收不到广播、发不出通知。开机时 `SettingsBootCompletedReceiver` 逐一恢复隐藏状态。
2. **后台查杀与禁通知（键 `"1"`/`"2"`/`"3"`，com.readboy.killapp 消费）**：`FwqConfigureIntentService.refreshSystemFilterList` 解析：

| 键 | 存入 | 实际动作（已实锤） |
|----|------|--------------------|
| `"1"` | `MyApplication.mSystemClosedNotifycationAppPkgNames` | `resetAllNeedCloseNotifycationApp()` 遍历桌面全部应用，命中列表的包调 `INotificationManager.setNotificationsEnabledForPackage(pkg, uid, false)` → **系统级禁用该应用全部通知**（设置里显示"已关闭"） |
| `"2"` | `DetectOverCpuFrequencyService.killApp` | `needKill()` 判定：不在强制白名单/用户白名单/最近启动者名单 → `ActivityManager.killBackgroundProcesses()` + **`forceStopPackage()` 强杀** |
| `"3"` | `DetectOverCpuFrequencyService.mForceThridWhiteListPkgNameAll` | 强制免杀白名单（云端下发，用户不可见不可改，优先级最高） |
| `"4"` | Settings 消费（见上） | 深度休眠隐藏 |
| `Prop` | 数组 | 按包名+安卓版本（`models_and7`~`models_and12`）+机型过滤，返回 `{code, delay, content}` —— 查杀延迟/提示文案策略，供 killapp 白名单弹窗等消费 |

3. **跨应用共享配置**：`SettingsSharedContentProvider`（authority `com.android.settings_rby_shared_data`，call 方法分发）：
   - `com.readboy.killapp_shareddata` → 返回整个 fwq_cfg_data JSON
   - `checkDelayTimeInFwqCfgByPackageName(Bundle)` → 入参 `reqPkgName`+`filterPkgNames`+`reqMdExtraName`，在 `Prop` 数组里过滤（与上表 Prop 同逻辑）
   - 另有 `helpRemoveTaskFromRecentAppList`（从最近任务移除）、`helpAddPowerSaveWhitelistApp`（加入省电白名单）等供 killapp 反向调用的辅助接口

**跨应用读取机制：** `AppInfoDashboardFragment.getKillappSharedPreferencesData()` 用 `createPackageContext("com.readboy.killapp")` 直接读 killapp 的 SharedPreferences（同 system uid 才可行）。killapp 自己也独立拉取同一 URL 存一份（FwqConfigureIntentService，带同一套 MD5 版本化更新判断）；Settings 下载的那份在 Settings 内反而无人读内容（仅版本号用于更新判断），疑似 copy-paste 冗余。

> ⚠️ killapp 侧确认：该配置是**云端可随时增删的免杀/强杀/禁通知/深度隐藏四张动态列表**，无需发版即可改变任意应用的查杀策略。

### 10.6 内网产线预装 API（192.168.16.247）⚠️

```
GET http://192.168.16.247/V3/index.php?s=/ApiTool/ApiApps/apps.html&authKey=<authKey>&model=<MODEL>
GET http://192.168.16.247/V3/index.php?s=/ApiTool/ApiDeviceType/getModelLauncherConfig.html&authKey=...&model=...
GET http://192.168.16.247/V3/index.php?s=/ApiTool/ApiEnvCheck/getCurEnv.html&...
```

- 触发：`AutoPreInstallFtpListApkService`（开机服务，即 9.6 那个 ADB 治理服务——产线预装+ADB 管理一体）
- **内网 IP，量产设备不可达**，仅产线/售后内网有效；失败静默忽略
- authKey 算法（密钥硬编码）：

```java
String APP_ID = "apps", SECRET = "M4S8tUB8OBBvIUN7";
String getAuthKey() {
    String t = String.valueOf(System.currentTimeMillis() / 1000);
    return APP_ID + "-" + t + "-" + MD5(APP_ID + "-" + t + "-" + SECRET);
}
```

- 预装列表响应字段：`download_url`、`zip_url`、`install_path`（自动下载 APK/zip 并安装）；launcher 配置控制桌面预置
- model 参数会去掉 `Readboy_` 前缀与空格

### 10.7 摄像头配置下发

```
GET http://img.readboy.com/config/pad/c20/camera_config.json
```

- 触发：`SettingsCameraConfigureIntentService`（需 SD 卡 mounted）
- 下载后写入 `/sdcard/.readboy/CameraFix/camerafixinfo_2.xml`（摄像头产测/修复参数）

### 10.8 Settings 自更新检查（嵌入 com.readboy.store 包）

```
GET http://g-apkstore.strongwind.cn/update?firmware=<机型>&firmwareversion=<固件版本>
    &storeversion=<版本码>&systemversion=<SDK>&device=<机型>&pkg=<包名>
```

- 实现：`com.readboy.store.AppUpdate.CheckHelper/ReCheckUpdate`（Apache HttpClient，内嵌了商店更新模块的精简版）
- 响应（UpdateInfoBean，Gson）：

```json
{
  "appName": "", "pkgName": "", "version": 0, "versionName": "",
  "file": "<APK 下载地址>", "hash": "", "isForce": 0, "isAppForce": 0,
  "title": "", "content": "<更新说明>", "errorcode": 0
}
```

- 命中更新 → `DownloadService` 直接下载 APK（也可校验 hash）；与商店自身更新共用同一后端 `/update` 接口

### 10.9 其他

| URL | 说明 |
|-----|------|
| `https://www.readboy.com/simpleServicePoint` | 「服务网点」页 WebView 地址（Intent extra `url` 传给浏览器，非直接请求） |
| `https://www.google.com` | 仅 Guava 库内部常量，无实际请求 |

### 10.10 与其它端的认证对比

| 端 | 参数 | 签名 | 密钥 |
|----|------|------|------|
| 平板家长管理 | signature | MD5(秒+APPSECRET+MD5(APP_ID2)) | de917e0e6b49…（0.2 节） |
| 应用商店→家长域 | signature | MD5(秒+appsec+MD5("app-store")) | c070fbad7db2…（8.1 节） |
| 手机家长助手 | sn | uid8+ts+MD5(ts+SECRET+arg3)+包名 | 2f6de49d30f3…（7.1 节） |
| **Settings EWC** | **sn** | **MD5(deviceInfo+number+秒时间戳)** | **8df5bce4b208…（10.1 节）** |
| 产线预装 | authKey | apps-秒-MD5(apps-秒-SECRET) | M4S8tUB8OBBvIUN7（10.6 节） |

> ⚠️ 安全观察：四套独立认证体系的密钥全部硬编码在 APK 中，且 EWC 体系的签名输入完全由客户端自报（deviceInfo+number+t），无服务器下发 nonce，重放窗口由 60 秒客户端缓存无意间缩小。

---

## 十一、系统更新 DreamUpdate（com.dream.ota.update）：完整刷机包/增量包获取方法 ★2026-09 新增

> 来源：DreamUpdate.apk 反编译 **+ 2026-09-26 对 `ota.readboy.com` 的实测验证**。⚠️ **整个 OTA 体系无任何鉴权/签名/token**，HTTP 明文，任何人 POST 设备参数即可拿到对应机型的刷机包直链。（管理后台在 `http://ota.readboy.com/index.php?s=/Admin/Public/login`，机型库即在那套「安装包管理系统」里；未做任何越权访问。）

### 11.1 检查更新接口（核心）

```
POST http://ota.readboy.com/update.php
Content-Type: application/x-www-form-urlencoded
```

**请求参数（Form，无签名；顺序与官方 `CheckingTask.sendPost()` 一致）：**

| # | 参数 | 取值来源 | 说明 |
|---|------|---------|------|
| 1 | `updating_apk_version` | OTA 应用版本名 | |
| 2 | `model` | `ro.product.model` | ★**匹配键** |
| 3 | `brand` | `ro.product.brand` | 不参与匹配 |
| 4 | `name` | `ro.product.name` | 不参与匹配（实测改掉也能命中） |
| 5 | `device` | `ro.product.device` | 不参与匹配 |
| 6 | `board` | `ro.product.board` | ★**匹配键** |
| 7 | `mac` | `WifiManager.connectionInfo.macAddress` | 不参与匹配 |
| 8 | `firmware` | `ro.product.firmware` | 取不到即空串 |
| 9 | `android` | `ro.build.version.release` | ★**匹配键** |
| 10 | `time` | `ro.build.date.utc` | |
| 11 | `builder` | `ro.build.user` | |
| 12 | `fingerprint` | `ro.build.fingerprint` | ⚠️ 实测**既不参与机型匹配，也不决定增量/完整包** |
| 13 | `display` | `ro.fota.version` | ★**必填**：当前固件版本号；空值直接回 `no firmware version param` |
| 14 | `hard` | `ro.build.version.hard` | 原值，取不到即空串（不要拿 `Build.HARDWARE` 顶替） |
| 15 | `serial` | `Build.getSerial()` | 不参与匹配 |
| 16 | `chipset` | `ro.build.chipset` | ★★**匹配键**；空或 `unknown` → 归一为空串 |
| 17 | `id` | `Preferences.getID()` | ⚠️ **恒为 1000**（见下） |
| 18 | `debug` | 通道 0/1/2 | ⚠️ **通道是这个参数，不是 `id`** |
| 19 | `is_log` | 固定 `1` | |
| 20 | `ip` | `NetworkProber.getLocalIpAddress()` | 本机局域网 IP |
| 21~23 | `uid` / `username` / `realname` | 读书郎账号 | 未登录时为空串 |

**三个最容易写错的点（更正）：**

1. **`id` 不是通道号**。`Preferences.getID()` 实现：`getInt("ID", 1001)` → 若为 1001 则算一个随机数写回 → **但最终无条件 `return 1000`**（smali：`const/16 v0, 0x3e8 / return v0`）。所以官方每次发的都是 `id=1000`。
2. **通道由 `debug` 承载**：默认 `"0"`；`CardManager.isPublicBetaTest()` → `"2"`（公测）；`CardManager.isTest(ctx)` → `"1"`（测试）。
   实测同一机型：`debug=0` → `update found`；`debug=1/2` → `no update available`（两个测试通道库里没有该包）。
3. **`chipset` 取自 `ro.build.chipset`**（`/sys/devices/soc0/soc_id` 只用于三个机型的后缀特判）：
   - `Readboy_C12` + soc_id `294` → `chipset += "_MSM8937"`
   - `Readboy_G500X` + soc_id `295` → `chipset += "_APQ8037"`
   - `Readboy_V100` + soc_id `313` → `chipset += "_msm8940"`

**测试卡模式（`CardManager.isTest`）**会把参数整体伪造成一组固定值（工厂测试卡走测试通道），可直接照抄复现：
`model=Readboy_G90`、`board=msm8916`、`android=4.4.4`、`display=G90_20160611`、`chipset=AllWinner_8916_G90_01`、`debug=1`。

**响应（实测真实结构）：**

```json
{
  "status": "update found",
  "url": "http://ota.readboy.com/ConfigXml/<model>_<chipset>/<model>_<chipset>_<旧版本>_<新版本>.xml",
  "data": {
    "command": "update_with_inc_ota",
    "force": false,
    "packageUrl": "http://appdata.readboy.com/otauploads/<model>_<chipset>/<日期>/<旧版本>-<新版本>.zip",
    "md5": "8ca3ec48092fa0597cad9e685cc7160c",
    "size": "18515180",
    "name": "G90_20160611_20160630",
    "version": "G90_20160630",
    "time": "2016-08-11 14:48:25",
    "description": "更新说明",
    "id": "75",
    "province": null,
    "ip": "119.125.110.243",
    "start_install": "",
    "end_install": ""
  }
}
```

`status` 共四种（实测）：

| status | 含义 |
|--------|------|
| `update found` | 命中，含 `url`（ConfigXml 地址）+ `data.packageUrl`（直链） |
| `model not found` | 机型库四元组 `(model, board, android, chipset)` 未匹配（见 11.6） |
| `no update available` | 机型匹配成功，但按当前 `display` 没有可下发的包 |
| `no firmware version param` | `display` 为空 |

> 客户端兼容两种形态：`data.packageUrl` 直用；若没有 `data`（老服务端）则只回 `{"url": "..."}`，需再下载 XML 解析：

```xml
<root command="update_with_inc_ota" name="固件名" force="true">
  <url>http://.../ota.zip</url>
  <md5>...</md5>
  <description>更新说明</description>
  <country>...</country>
  <size>1000000000</size>
  <version>1.2.3</version>
</root>
```

> ⚠️ `command` 必须 = `update_with_inc_ota`（增量通道）。另外 `ConfigXml` 路径本身就泄露了**服务端规范机型名 = `<model>_<chipset>`**（如 `Readboy_G90_AllWinner_8916_G90_01`）。

### 11.2 下载与安装链路

```
update.php 响应 → CheckInfo{version, md5, url, description, size, forceupdate}
  → 存 Preferences（download_URL/md5/download_size/package_descriptor/force_update）
  → DownloadTask 读 URL → downloader 包多线程下载（TaskManager.createDownloadTask，分片 Range）
  → 下载到 /sdcard/ota.zip（DOWNLOAD_PATH = Environment.getExternalStorageDirectory()/ota.zip）
  → md5 校验（checkFileValid）
  → 安装（二选一）：
     ① A/B 无缝升级：zip 内含 payload.bin + payload_properties.txt（UpdateParser 解析偏移/大小）
        → UpdateEngine.applyPayload(payloadUrl, offset, size, headers)
     ② Recovery 升级：拷贝到 /cache/update.zip → RecoverySystem.installPackage() 重启刷机
```

### 11.3 ⭐获取完整刷机包/增量包的方法（可直接复现）

1. **标准获取**：用真机参数 POST `update.php`（无鉴权），从响应 `data.packageUrl` 拿到直链（HTTP 明文，`appdata.readboy.com` 实为阿里云 OSS 桶 `appmall.oss-cn-shenzhen`），同一响应还给出 `ConfigXml` 配置文件地址。
2. **⚠️ 更正（2026-09-26 实测）**：原稿“传一个服务端不认识的 `fingerprint` 可强制回退下发完整包”**不成立**。
   实测把 `fingerprint` 换成 `forge_full_package`、甚至换成任意字符串，服务端响应**完全一致**，仍是增量包（`G90-20160611-20160630.zip`，18.5MB，`command=update_with_inc_ota`）。
   👉 **包类型由服务端机型库条目决定，客户端无法用参数干预。**
3. **能拿到哪个包完全取决于 `display`（当前版本号）**——实测同一机型：

   | 请求 `display` | 服务端回应 |
   |----------------|-----------|
   | `G90_20160611`（真实当前版本） | `G90-20160611-20160630.zip`（Version = G90_20160630） |
   | `G90_20160630` | `G90-20160630-20160714.zip`（Version = G90_20160714） |
   | `G90_19700101` / `zzz`（库里不存在） | `no update available` |
   | `""`（空） | `no firmware version param` |

   即：**只能拿到“你当前版本 → 服务端记录的下一个版本”这一步增量包**。想要全量包，除非机型库里存在以该版本为基线的全量条目（G90 库里全是增量）。
4. **通道**：`debug=1`（测试）/ `debug=2`（公测）若库里有包即可拿到未推送固件（G90 实测这两个通道返回 `no update available`）。
5. **“必定命中”的样例**：直接照拄 11.1 末尾那组 G90 测试卡参数（服务端确定存在该机型）。
6. **本地刷机**（不依赖服务器）：DreamUpdate 支持从 TF 卡/外置 SD/USB 存储（`UpdaterInfo.recovery_sdcard/recovery_extsd/recovery_usb`）读取升级包；DownloadActivity 扫描存储**根目录的 ota.zip**（“根目录未发现ota.zip文件”）→ 把任意官方 zip 改名 ota.zip 放根目录即可本地升级（还能绕过服务器检查）。

### 11.4 辅助接口

| 接口 | 用途 |
|------|------|
| `GET http://ota.readboy.com/adddown.php?id=<id>` | 下载计数上报（data.id） |
| `GET http://ota.readboy.com/space.php?model=..&display=..&android=..&board=..` | 设备分区/空间统计（fetchSpace，启动时上报）。⚠️ 函数签名里还有第 5 个 `chipset` 参数，但拼接 URL 时**只用 4 个**（model/display/android/board）；缺 `model` 回 `no model param`，缺 `display` 回 `no firmware version param` |

### 11.5 备注

- 请求头无任何认证，参数空格转 %20，响应 UTF-8。
- `OtaUpgradeUtils.checkIncVersion(fingerprint, product)`（校验本机 FINGERPRINT+DEVICE/PRODUCT 是否匹配升级包基线）在本 APK 内**无调用者**（死代码）——包类型选择完全在服务端完成。
- 下载用系统 DownloadManager（XML）+ 自研多线程下载器（zip 本体）双套实现。

### 11.6 服务端机型库匹配规则（实测逆向）★关键

机型库的查找键是 **四元组 `(model, board, android, chipset)`，必须精确相等**，其余参数一概不看。
用 App 自己内置的 G90 参数做对照实验（服务端确定存在该机型）：

| 实验 | 结果 |
|------|------|
| `Readboy_G90` + board=msm8916 + android=4.4.4 + chipset=**AllWinner_8916_G90_01** | ✅ `update found`（返回包地址） |
| `chipset=foobar_chipset`（乱值） | ❌ `model not found` |
| `chipset=`（空） | ❌ `model not found` |
| 仅改 `board=msm8998` | ❌ `model not found` |
| 仅改 `android=9` | ❌ `model not found` |
| 仅改 `name`/`device`=msm8998 | ✅ 仍命中（→ 不参与匹配） |
| 改 `display`=`202308161825`、`serial`、`mac`、`id`、`fingerprint`、`hard` | ✅ 均仍命中（→ 不参与匹配） |

补充观察：

- `chipset` 字符串的官方格式为 `<方案商>_<SoC编码>_<机型>_<版本>`（G90 的是 `AllWinner_8916_G90_01`），例如对 Qualcomm msm8998 机型就有可能是 `Qualcomm_8998_XXX_01`；但这个值**只能从设备自身的 `ro.build.chipset` 取得**，库内无通配/模糊匹配（`model=Readboy_C1%` / `Readboy_` 均回 `model not found`）。
- 机型库无法枚举：`http://ota.readboy.com/ConfigXml/` 返回 **403**（目录存在但禁列目录，单文件 **200**，不存在的路径 **404**）；OSS 桶 `appdata.readboy.com` 的 `ListObjects` 被策略拒绝（`AccessDenied`）；`index.php` 是 ThinkPHP 后台登录页。因此实际查询应当**直接用设备自身属性**发请求。
- 为什么之前“拿不到包”：旧实现把 `chipset` 填成了 `soc_id`（如 `292`）且把通道号发到了 `id`；`chipset` 一错，无论其它参数多正确都只会得到 `model not found`。
- 本项目的公开实现（Kotlin/MD3，带自动参数探测）：`github.com/OTFiles/ZaralynOTA`。

---

## 十二、个人设置 personalsetting（com.readboy.personalsetting）API 清单 ★2026-09 新增

> 来源：com.readboy.personalsetting base.apk 反编译（16139 smali，平板上最大的系统应用之一）。
> 它是读书郎账号/个人中心入口，聚合了 30+ 域名的服务。

### 12.1 ⚠️ 签名体系：native 库加固（与前述全部应用不同）

个人中心的 sn 签名不在 Java 层，而在 **librbEncrypt.so**（ForeignAuth JNI）：

```java
// com.readboy.foreignauth.ForeignAuth（JNI，签名算法在 native 层）
static native String getSn1(String, String, String);
static native String getSn2(String, String, String, String);
... getSn3~getSn7 ...
static native String getSnKey0~getSnKey5(...);
static native String getEncryptedCode1(String);
static native String getSerial(Context, String);   // 设备序列号
static native String getWifiMAC/getBluetoothMAC(Context);
```

静态提取不出算法——需逆向 librbEncrypt.so。这是读书郎唯一见到 native 签名的应用。

**Java 层可见的明文密钥（PersonalApi 域名→密钥映射）：**

| 域名/包名 | 密钥 |
|----------|------|
| `aide.readboy.com` | `2aeb3869d9b8ed736d6c572b08db1851`（另有字串密钥 `KD3@b!12#409489Ld98_e3>[#`） |
| `api-tutor.readboy.com` | `17b67d0cc116dadb931a8d20a9ba22b8` |
| `com.readboy.personalsetting` | `ded7b710c6014e78da2055037d1bf7ab` |
| `com.beiens.personalsetting` | `aac1038b13833f47ae685ff3d92f1c5f`（北恩版本包名） |
| `com.zq.personalsetting` | `b0621475eb15be8d580d85753392bc3e`（中启版本包名） |
| `parentsadmin` | `9b332c2653ce7189da101dac5a63fd4e`（★与手机家长助手 APP_KEY 相同，见 7.1） |

公共请求头：`User-Agent`、`Device`、`Serial-Number`、`Version-Code: 250904001`、`Version-Name: 4.3.801`；app_id = `ac_android_common_1.0`。

> ⚠️ 同一套代码多品牌发行（readboy/being/beiens/zq），各品牌独立密钥。

### 12.2 自有域名接口清单

| 域名 | 路径/说明 |
|------|----------|
| `api-speech-eval.readboy.com` | 口语评测 15 个接口（三套版本并存）：`distributeContent`/`getConfigureParams`/`getJoinTimes`/`setJoinTimes`/`submitEvaluationResult` + 同名 `2`/`3` 版后缀，均 `?sn=` 签名 |
| `api-wakeupword.readboy.com` | 唤醒词采集：`/audio-collect?version=`、`/collect-guard?version=` |
| `upload-pen-posture.readboy.com` | 点读笔坐姿/图像数据上传 |
| `api.video.readboy.com` | 视频服务：`/videoSts?`（STS 授权）、`:8000` 端口直连 |
| `api.log.readboy.com` | `/logStsAuth?`（阿里云日志 STS 授权，配合 `/logstores/`、`/shards/lb`） |
| `stat.readboy.com` | `/api/events?` 统计事件上报 |
| `contres.readboy.com` | 服务配置 |
| `ai-learn-admin.readboy.com` | AI 自习室：`/ai_learn/tp/v1/auth`、`/ai_learn/tp/v1/student_beans`（测试域 ai-learn-admin-test） |
| `api-tutor.readboy.com/api` | 辅导服务（EasyHttp/Retrofit） |
| `api.dteacher.readboy.com` | 学分/会员：`/credit`、`/credit/v2/user/credit`、`/credit/v2/order/create`、`/v1/order`、`/v1/order/notify`、`/v1/member`、`/v1/member/panel`、`/v1/redeem_cards`、`/v2/user/credit`（测试域 api.dteacher-test）；另有 `room.dteacher.readboy.com`、`dt1.readboy.com`、`/room/`、`/schedule`、`/subjectInfo` |
| `account.readboy.com` / `api-account.readboy.com` / `user.readboy.com` / `third-auth.readboy.com` | 账号体系：`/mobile/register|login|verify|verify2|resetpwd|bind|rebind|unregister`、`/member/login|login2|chpwd|status|status2|scan/login`、`/submember/add|list|remove|reorder|login`、`/face/login|bind|device`、`/profile/get|edit`、`/upload/avatar`、`/userInfo`、`/token/check`、`/v1/auth/token`、`/badwords/check`、`/warranty/check|check_standby`、`/tablet/prototype/login`、`/machine/record`、`/bean/record`、`/money/record`、`/ebag/register|check` |
| `api-super.readboy.com/api` | 家长助手域复用（签名同 7.1，见上表 parentsadmin） |
| `parent-manage.readboy.com` | `/api/v1/machine/info`、`/api/v1/password/upload`（与家长管理同域同接口） |
| `parentadmin.readboy.com` | `/v1/machine/user/login` |
| `api-care.readboy.com` / `api2-care.readboy.com` | 关怀服务（与 Settings 同域，见第十章） |
| `cont.readboy.com:8085` | `/schoolPicUploadCallback?sn=`（校园照片上传回调） |
| `admin-aide.readboy.com` | `/apk/download`（辅导端 APK 下发） |
| `api-quanjie.readboy.com` | 全解服务：`/qj/recommend/book`（荐书） |
| `annualreport.readboy.com` | 年度学习报告 |
| `img.readboy.com/avatar/` | 头像静态资源；另有 `res.readboy.com`、`static-file.readboy.com`、`apps.readboy.com/static_page/*`（隐私协议/用户协议页） |
| `padcounter.strongwind.cn:7240` | `/v1/machine`、`/v1/machine/2`（平板计数） |
| `rbxuexiquan.strongwind.cn:7060` | `/v1/user`（学习圈） |
| `g-apkstore.strongwind.cn` | 应用商店域复用（见第八章） |

**第三方服务（仅列主域）：** 百度地图 SDK（api.map.baidu.com）、阿里云 OSS/播放器、讯飞语音（iss.openspeech.cn、log.iflytek.com）、腾讯 Bugly（astat.bugly）、华为 GRS（grs.dbankcloud.*）、浙江省政务接口（mapi.zjzwfw.gov.cn）、okzm.cn（第三方管控）、bemall.dream.cn、120.25.104.199:8082（room/study/join|change、user/login/register 学习房间测试服）、192.168.20.*（内网测试环境残留）。

### 12.3 权限/行为注意点

- 应用内置 **root 检测**（遍历 `/system/bin/su`、`/system/xbin/su`、`/sbin/su`、`/data/local/su` 等路径）。
- 集成人脸识别引擎（libSeetaFace*，SeetaFace600 系列）——`/face/login`、`/face/bind` 接口配套。
- 点读笔绑定/数据上报（`/scan_pen/*`：add/get/quit_pen_bind、send_scan_data、get_device_bind）。

---

### 附：计算器后门（com.dream.calculator）

计算器输入特定算式结果触发隐藏入口（MainActivity$2，TextUtils.equals 精确匹配）：

| 输入 | 动作 |
|------|------|
| `ee0760ee` | 跳转工程测试模式：优先 `com.sim.cit/com.sim.cit.MainList`（CIT 主列表）；未安装则回退 `com.mediatek.factorymode.FactoryMode`（MTK 工厂模式） |

> 一个纯本地跳转后门，无网络、无数据回传（全应用唯一 URL 是 schemas 命名空间常量）。此为厂商/售后调试入口，非安全后门。

---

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

**分析基准**：
- 家长管理_v6.2.8.apk（反编译于 cache/decompiled）——平板端全部接口
- 家长助手_v2.9.57.apk / v2.6.4.apk（com.readboy.rbmanager）——第七章 api-super 域接口
- 应用商店.apk（cn.dream.android.appstore，反编译于 cache/decompiled2/appstore）——第八章
- Settings.apk（系统设置，反编译于 cache/decompiled2/settings）——第九、十章
- kill.apk（com.readboy.killapp，反编译于 cache/decompiled2/killapp）——第十章键位语义
- DreamUpdate.apk（com.dream.ota.update v2.1.0，反编译于 cache/decompiled2/dreamupdate）——第十一章（2026-09-26 追加对 `ota.readboy.com` 的实测验证，修正了 `id`/`chipset`/`fingerprint` 三处误记）
- com.readboy.personalsetting base.apk（反编译于 cache/decompiled2/personalsetting）——第十二章
- com.dream.calculator base.apk（反编译于 cache/decompiled2/calculator）——附录计算器后门
- 2026-08 / 09 / 09-26
