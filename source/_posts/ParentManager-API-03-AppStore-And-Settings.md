---
title: 家长管理接口手册③：应用商店与系统设置（安装管控判定、隐藏 USB 调试、通知黑名单）
date: 2026-08-14 15:00:00
updated: 2026-10-10 12:00:00
tags: [破解, 安装, 科技, 逆向, 安全]
---

# ③ 应用商店（`cn.dream.android.appstore`）与系统设置（Settings.apk）

> 本分册对应原手册 **第八、九、十章**。
>
> 三条主线：
> 1. **应用商店**：它不只是"下载应用"，还会以 `app-store` 身份去调**家长管理域**的接口（这是安装管控的关键一环），
>    另有主域 `g-apkstore.strongwind.cn` 的 57 个接口、学分/商城/关怀等周边域名。
> 2. **隐藏的 USB 调试**：设置里的「USB 调试」被永久隐藏，能否显示由家长管理的 `un_mall_app_state` 表决定（= 云端 `allow_unknown_app`），
>    另有 `_wfad_` WiFi 高级选项暗门、工厂/产线逻辑。**这是"为什么开发者选项里没有 USB 调试"的完整答案。**
> 3. **Settings 自身的隐藏接口**：EWC 设备认证、屏幕/LCD 上报、SN 回源、通知黑名单、内网产线预装 API、摄像头配置、自更新；
>    以及 killapp 实锤的四张动态列表（查杀/禁通知/深度隐藏/键位）。

## 本分册导航

- [八、应用商店接口](#八应用商店cndreamandroidappstore网络接口-2026-09-新增)：app-store 身份调家长管理域 / 主域 57 接口 / 周边域名 / **安装管控判定全流程**
- [九、隐藏的 USB 调试](#九设置中隐藏的-usb-调试选项显示条件全链路分析-2026-09-新增)：永久隐藏原因 / 显示条件 / 与云端联动 / 自动管理 / `_wfad_` 暗门
- [十、Settings 自身接口](#十系统设置settingsapk自身的网络接口-2026-09-补充)：EWC 认证 / LCD 上报 / SN 回源 / 通知黑名单 / 产线 API / 自更新

---

### 八、应用商店（cn.dream.android.appstore）网络接口 ★2026-09 新增

> 来源：读书郎应用商店 APK 反编译（Retrofit + OkHttp + Gson）。
> 应用商店是安装限制体系的**客户端执行者**：家长管理负责下发策略，但实际拦截下载/安装动作的是应用商店与系统 Settings。
> 本章含两套接口：① 应用商店以独立 `app-store` 身份调用**家长管理域**的 4 个接口（与平板端家长管理同一套服务端！）；② 商店主域 g-apkstore.strongwind.cn 的 57 个接口。

#### 8.1 应用商店 → 家长管理域（app-store 身份）⭐重点

**认证体系（与平板端同构但密钥不同）：**

```java
// com.dream.android.appstore.utils.ParentManagerUtils 硬编码
app_id  = "app-store";                          // ← 不是 parent-manage！
appsec  = "c070fbad7db26253ce166a3991a3660e";   // 应用商店自己的密钥
baseUrl = "https://parent-manage.readboy.com"; // 注意 HTTPS（平板端走 http://）

String generateSignature(timestamp秒) {
    return MD5(timestamp秒 + appsec + MD5("app-store"));  // 与平板端 getSign2 同构
}
```

> ⚠️ 安全观察：服务端同时接受两套身份（parent-manage / app-store），各自密钥都硬编码在各自 APK 里，拿到任一密钥即可伪造对应身份的请求。商店请求走 HTTPS，抓包需解密。

##### 8.1.1 下载等级查询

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

##### 8.1.2 家长密码回源

```
GET https://parent-manage.readboy.com/api/v1/machine/info
    ?timestamp=<秒>&app_id=app-store&signature=<MD5>&imei=<序列号>
```

**响应：同 ControlStateBean**。商店本地 `user_info` 表查不到家长密码时用此接口回源：`data.password` 非空 → 视作「受限模式」（进入下载等级判定）；空 → 放行。

##### 8.1.3 申请解锁（向手机家长端发送下载请求）⭐平板端没有的接口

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

##### 8.1.4 更新包列表上报

```
POST https://parent-manage.readboy.com/api/v1/install/upload_update_list
```

**FormBody 参数：** `app_id` + `timestamp` + `signature` + `imei` + `pack_names`（包名列表字符串）。回调仅记日志，失败不重试。

#### 8.2 商店主域 g-apkstore.strongwind.cn（57 个接口）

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

#### 8.3 周边域名

| 域名/URL | 用途 |
|---------|------|
| `https://api.dteacher.readboy.com/credit/v2/user/credit?app_id=…` | 学分查询（Bearer token，读书郎账号） |
| `https://api.dteacher.readboy.com/credit/v2/order/create` | 创建学分订单。参数：amount/app_id/body/nonce/out_trade_id/sign_type=MD5/subject/timestamp/user_id + `sign=MD5(参数串&key=8da3932a546494577c4f3a80f308de36)` |
| `https://api-care.readboy.com/api/machine/actTime?sn=<sn>&number=…&device_id=…&t=<秒>` | 激活/活动时间查询 |
| `http://mall.readboy.com:12680/rb_g_mall/toAndroid.php?machineType=<机型>` | 商城入口 URL，写入商店自身 provider（UpdateProvider）供商城应用读取 |

#### 8.4 安装管控判定全流程（点击下载按钮）⭐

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

---

### 九、设置中隐藏的 USB 调试选项：显示条件全链路分析 ★2026-09 新增

> 来源：系统 Settings.apk（Android 10 定制）反编译。结论先行：**USB 调试选项是否显示，由家长管理的 `un_mall_app_state` 表决定**（即云端 `allow_unknown_app` 开关）。

#### 9.1 标准「USB 调试」被永久隐藏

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

#### 9.2 显示条件（ReadboyUsbCnnPreferenceController）⭐核心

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

#### 9.3 与云端配置的联动链（谁写 un_mall_app_state）⭐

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

#### 9.4 开关状态与写入行为

**显示状态**：`isUsbConnectPcEnabled() = Settings.Global adb_enabled==1 且 readboy_developer_enabled_adb==1`（两个都开才勾选）

**切换写入**（writeUsbCnnPcEnableSetting）：同步写 `adb_enabled` + `readboy_developer_enabled_adb` 两个 Global 设置，并 notifyChange + 发本地广播 `com.android.settingslib.development.AbstractEnableAdbController.ENABLE_ADB_STATE_CHANGED`。

**可交互条件**：仅当开发者选项页顶部总开关（SwitchBar）打开时 setEnabled(true)（isReadboyAdbEnable = isDevelopmentRootSwitchOn）；ADB 被系统关闭时（onAdbSettingChanged）自动取消勾选。

#### 9.5 开发者选项页面本身的门槛

进入页面（关于平板→连点版本号 7 次，标准 AOSP 流程，需主用户）后，onResume 触发 `runCheckParentPassword(0x271a)`：

| 场景 | 行为 |
|------|------|
| 非 user 编译（userdebug/eng 固件） | 自动通过 |
| EBagPad 机型 | 拉起 `cn.dream.ebag.action.SETTING_TEACHER_CHECK` 教师验证 |
| 家长模式 / Dream 模式（dream_launcher_mode_lable==1） | 自动通过 |
| 普通模式 | 拉起 `android.readboy.parentmanager.INPUT_PASSWORD`（家长管理输密码界面）；家长管理未安装则失败 |

密码通过后 `mListContainer` 才可见——**整个开发者选项列表都藏在家长密码验证之后**。

#### 9.6 USB 调试的自动管理（工厂/产线逻辑）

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

#### 9.7 同款暗门：WiFi「高级选项」（_wfad_）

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

#### 9.8 结论速查表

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

---

### 十、系统设置（Settings.apk）自身的网络接口 ★2026-09 补充

> 回答一个常见疑问：Settings 不只是调本地 provider——它内置了 **8 个网络接口**，覆盖售后产线、设备认证、通知黑名单、自更新等场景。
> 域名清单：`api-care.readboy.com`、`c25-screen-stat.readboy.com`、`app-notice-blacklist.readboy.com`、`img.readboy.com`、`g-apkstore.strongwind.cn`、内网 `192.168.16.247`。

#### 10.1 EWC 设备认证体系（api-care / c25 域公共参数）⭐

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

#### 10.2 屏幕/LCD 信息上报（开机）

```
GET https://c25-screen-stat.readboy.com/api/screenState?number=%s&sn=%s&device_id=%s&t=%s
```

- 触发：`SettingsBootCompletedReceiver.writeLcdInfoToFtpTask`（开机广播）
- 上报内容：LCD 序列号、读写 DSI/MIPI 寄存器值（write_dsi_mipi_rw / read_dsi_mipi_rw）
- 方法名带「Ftp」是历史遗留（早年写 FTP，后改 HTTP POST/GET）

#### 10.3 设备 SN/barcode 回源（关于平板页）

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

#### 10.4 AI 学习房间检查

```
GET https://api-care.readboy.com/api/ai_learn_room/check?number=%s&sn=%s&device_id=%s&t=%s
```

- 触发：`PowerOffKeeperService`（常驻服务）

#### 10.5 通知黑名单（版本化拉取）⭐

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

#### 10.6 内网产线预装 API（192.168.16.247）⚠️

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

#### 10.7 摄像头配置下发

```
GET http://img.readboy.com/config/pad/c20/camera_config.json
```

- 触发：`SettingsCameraConfigureIntentService`（需 SD 卡 mounted）
- 下载后写入 `/sdcard/.readboy/CameraFix/camerafixinfo_2.xml`（摄像头产测/修复参数）

#### 10.8 Settings 自更新检查（嵌入 com.readboy.store 包）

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

#### 10.9 其他

| URL | 说明 |
|-----|------|
| `https://www.readboy.com/simpleServicePoint` | 「服务网点」页 WebView 地址（Intent extra `url` 传给浏览器，非直接请求） |
| `https://www.google.com` | 仅 Guava 库内部常量，无实际请求 |

#### 10.10 与其它端的认证对比

| 端 | 参数 | 签名 | 密钥 |
|----|------|------|------|
| 平板家长管理 | signature | MD5(秒+APPSECRET+MD5(APP_ID2)) | de917e0e6b49…（0.2 节） |
| 应用商店→家长域 | signature | MD5(秒+appsec+MD5("app-store")) | c070fbad7db2…（8.1 节） |
| 手机家长助手 | sn | uid8+ts+MD5(ts+SECRET+arg3)+包名 | 2f6de49d30f3…（7.1 节） |
| **Settings EWC** | **sn** | **MD5(deviceInfo+number+秒时间戳)** | **8df5bce4b208…（10.1 节）** |
| 产线预装 | authKey | apps-秒-MD5(apps-秒-SECRET) | M4S8tUB8OBBvIUN7（10.6 节） |

> ⚠️ 安全观察：四套独立认证体系的密钥全部硬编码在 APK 中，且 EWC 体系的签名输入完全由客户端自报（deviceInfo+number+t），无服务器下发 nonce，重放窗口由 60 秒客户端缓存无意间缩小。

---

---

## 如何复现本文结论

本文所有 smali 行号 / 类名 / 常量 / 抓包结论都可以独立验证。完整的反编译、定位类与常量、字节码阅读、抓包方法见 → **[逆向复现指南](/Reverse-Engineering-Reproduction-Guide/)**。

## 相关分册

- [索引与总览](/ParentManager-API-Index/) · [① 核心协议](/ParentManager-API-01-Core-Protocol/) · [② 家长助手 api-super 域](/ParentManager-API-02-Parent-Assistant-ApiSuper/) · [③ 应用商店与系统设置](/ParentManager-API-03-AppStore-And-Settings/) · [④ OTA 与系统组件](/ParentManager-API-04-OTA-And-SystemApps/)

- [ParentManager 白名单 SQL 注入漏洞分析](/Analysis-of-Software-Installation-Restrictions-on-Learning-Machines/)（install_app_list 表结构）
- [ZaralynSetting 新版家长管理兼容性修复](/ZaralynSettings-New-ParentManager-Compatibility-Fix/)（表迁移实测）

**免责声明**：仅用于安全研究和教育目的。请确认你拥有设备的所有权，作者不对任何滥用行为负责。
