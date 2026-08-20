---
title: 家长管理 6.2.8 全部网络接口请求/响应速查手册（防厂商跑路存档）
date: 2026-08-14 12:00:00
tags: [破解, 安装, 科技, 逆向, 安全]
---

# 家长管理 6.2.8 全部网络接口：请求/响应格式速查手册（防厂商跑路存档）

> 目的：把 6.2.8 中所有网络请求的 **URL、请求参数、响应 JSON 结构** 完整存档。
> 万一厂商倒闭/服务器关闭，这份文档足够让我们自己模拟服务端、或理解设备行为、或搭建本地替代服务器。
> 来源：`家长管理_v6.2.8.apk` 反编译逐行提取，全部为实测代码，非推测。

> 🔄 **2026-08 修正版**：根据真实抓包 + 逆向对照修正了 jpush/content 响应结构（字段在 `data` 内）、control_list 字段名、status=2 映射、签名秒/毫秒单位、空 control_list 陷阱等关键差异。

---

## 〇、公共约定（所有接口通用）

### 0.1 服务器域名

| 域名 | 用途 |
|------|------|
| `http://parent-manage.readboy.com` | 主接口域（HTTP 明文！） |
| `https://parentadmin.readboy.com` | 管理域（HTTPS，解绑/控制App上传等） |

> ⚠️ 注意：绝大多数接口是 **HTTP 明文**，只有解绑、miPush 上传等少数走 HTTPS。

### 0.2 请求公共参数（几乎所有接口都有）

| 参数 | 含义 | 来源 |
|------|------|------|
| `signature` | MD5 签名 | `MD5(秒时间戳 + APPSECRET + MD5(APP_ID2))` |
| `imei` | 设备序列号 | `Util.getSerial()` |
| `timestamp` | 毫秒时间戳 | `System.currentTimeMillis()` |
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

> ⚠️ **签名用秒（10位），而 timestamp 请求参数传毫秒（13位）**。两者单位不同，不要搞混！
> 注意：**签名不含任何设备密钥**，纯靠硬编码的 APPSECRET。任何人反编译 APK 都能伪造签名 → 身份鉴别形同虚设。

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

**请求参数：** signature + imei + timestamp + app_id + allow_pwd

**响应：** 标准结构

---

## 五、功能类（其他所有接口）

| 接口 | URL | 请求参数 | 响应 |
|------|-----|---------|------|
| 下载等级查询 | `http://parent-manage.readboy.com/api/v1/controlExtend/getDownloadLevel` | 标准参数 | `{status, errno, errmsg, timestamp, data:{level}}` |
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

**免责声明**：本文仅用于安全研究和教育目的。请确认你拥有设备的所有权。未经授权使用本文中的技术可能违反法律，作者不对任何滥用行为负责。

**分析基准**：家长管理_v6.2.8.apk（反编译于 cache/decompiled），2026-08
