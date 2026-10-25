---
title: 家长管理接口手册④：系统更新 OTA 与系统组件（刷机包获取、personalsetting、计算器后门）
date: 2026-08-14 16:00:00
updated: 2026-10-10 12:00:00
tags: [破解, 安装, 科技, 逆向, 安全]
---

# ④ 系统更新 DreamUpdate（OTA）与系统组件

> 本分册对应原手册 **第十一、十二章与附录**。
>
> **第十一章是全套材料里最"可直接用"的一章**：`ota.readboy.com/update.php` **无任何鉴权/签名/token**，HTTP 明文，
> 任何人 POST 一组设备参数就能拿到对应机型的刷机包直链。本章已用真实服务器逐项验证，
> 并纠正了早期三处误记（`id` 不是通道、`chipset` 不是 soc_id、伪造 fingerprint 不能强制完整包）。
>
> 配套的可运行实现见 GitHub 项目 **ZaralynOTA**（`com.readboy.otadownloader`），它把本章结论做成了 App：
> 自动探测参数 → 查包 → 下载，并支持「参数尝试」批量试版本号。

## 本分册导航

- [十一、DreamUpdate OTA](#十一系统更新-dreamupdatecomdreamotaupdate完整刷机包增量包获取方法-2026-09-新增)
  - [11.1 检查更新接口（核心）](#111-检查更新接口核心)
  - [11.3 获取完整刷机包/增量包的方法](#113-获取完整刷机包增量包的方法可直接复现)
  - [11.6 服务端机型库匹配规则（实测逆向）](#116-服务端机型库匹配规则实测逆向关键)
- [十二、personalsetting API 清单](#十二个人设置-personalsettingcomreadboypersonalsettingapi-清单-2026-09-新增)
- [附：计算器后门](#附计算器后门comdreamcalculator)

---

### 十一、系统更新 DreamUpdate（com.dream.ota.update）：完整刷机包/增量包获取方法 ★2026-09 新增

> 来源：DreamUpdate.apk 反编译 **+ 2026-09-26 对 `ota.readboy.com` 的实测验证**。⚠️ **整个 OTA 体系无任何鉴权/签名/token**，HTTP 明文，任何人 POST 设备参数即可拿到对应机型的刷机包直链。（管理后台在 `http://ota.readboy.com/index.php?s=/Admin/Public/login`，机型库即在那套「安装包管理系统」里；未做任何越权访问。）

#### 11.1 检查更新接口（核心）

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

#### 11.2 下载与安装链路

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

#### 11.3 ⭐获取完整刷机包/增量包的方法（可直接复现）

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

#### 11.4 辅助接口

| 接口 | 用途 |
|------|------|
| `GET http://ota.readboy.com/adddown.php?id=<id>` | 下载计数上报（data.id） |
| `GET http://ota.readboy.com/space.php?model=..&display=..&android=..&board=..` | 设备分区/空间统计（fetchSpace，启动时上报）。⚠️ 函数签名里还有第 5 个 `chipset` 参数，但拼接 URL 时**只用 4 个**（model/display/android/board）；缺 `model` 回 `no model param`，缺 `display` 回 `no firmware version param` |

#### 11.5 备注

- 请求头无任何认证，参数空格转 %20，响应 UTF-8。
- `OtaUpgradeUtils.checkIncVersion(fingerprint, product)`（校验本机 FINGERPRINT+DEVICE/PRODUCT 是否匹配升级包基线）在本 APK 内**无调用者**（死代码）——包类型选择完全在服务端完成。
- 下载用系统 DownloadManager（XML）+ 自研多线程下载器（zip 本体）双套实现。

#### 11.6 服务端机型库匹配规则（实测逆向）★关键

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

**实测样本二：读书郎 C18（Android 9 / msm8998）** —— 说明「匹配成功」和「有包可下」是两件事：

设备真实属性（`getprop` 全量快照）：

| 属性 | 值 |
|------|-----|
| `ro.product.model` | `Readboy_C18` |
| `ro.product.brand` | `readboy` |
| `ro.product.name` / `device` / `board` | `msm8998` |
| `ro.build.version.release` | `9` |
| **`ro.build.chipset`** | **`QCOM_8998_android9_C18`** |
| `ro.build.display.id` | `202308161825` |
| `ro.build.version.soft` | `C18_202308161825` |
| `ro.boot.soc_id` | `292`（★**不能**拿来当 chipset） |
| `ro.build.fingerprint` | `readboy/msm8998/msm8998:9/PKQ1.190908.001/202308161825:user/release-keys` |

用上面四元组 `(Readboy_C18, msm8998, 9, QCOM_8998_android9_C18)` 请求，服务端返回 **`{"status":"already latest"}`**：

- ✅ **匹配成功**（若 chipset 错会回 `model not found`）——证明 `chipset` 取 `ro.build.chipset` 是对的；
- ❌ 但 C18 **没有任何可下发的新包**。换更早的 `display`（逐天递减试了 `20230815`/`14`/`13`/`12`）全部回 **`no update available`**（= 该版本无基线包）；
- ❌ 直接探目录 `http://ota.readboy.com/ConfigXml/Readboy_C18_QCOM_8998_android9_C18/` → **404**（= 服务端**从未上传**过该机型的 ConfigXml）；对照组 G90 的目录 → **403**（= 目录存在、仅禁列目录）。

> **结论**：C18 的固件只能走厂商售后/产线渠道，OTA 接口这条路已确认无包。`already latest` / `no update available` 都是服务端的**定论**，继续换参数探测没有意义——只有 `model not found` 才说明参数不对。
- 本项目的公开实现（Kotlin/MD3，带自动参数探测）：`github.com/OTFiles/ZaralynOTA`。

---

---

### 十二、个人设置 personalsetting（com.readboy.personalsetting）API 清单 ★2026-09 新增

> 来源：com.readboy.personalsetting base.apk 反编译（16139 smali，平板上最大的系统应用之一）。
> 它是读书郎账号/个人中心入口，聚合了 30+ 域名的服务。

#### 12.1 ⚠️ 签名体系：native 库加固（与前述全部应用不同）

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
| `parentsadmin` | `9b332c2653ce7189da101dac5a63fd4e`（★与手机家长助手 APP_KEY 相同，见 [7.1](/ParentManager-API-02-Parent-Assistant-ApiSuper/#7-1-签名算法（Util-类的-getSn）)） |

公共请求头：`User-Agent`、`Device`、`Serial-Number`、`Version-Code: 250904001`、`Version-Name: 4.3.801`；app_id = `ac_android_common_1.0`。

> ⚠️ 同一套代码多品牌发行（readboy/being/beiens/zq），各品牌独立密钥。

#### 12.2 自有域名接口清单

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
| `api-care.readboy.com` / `api2-care.readboy.com` | 关怀服务（与 Settings 同域，见[第十章](/ParentManager-API-03-AppStore-And-Settings/)） |
| `cont.readboy.com:8085` | `/schoolPicUploadCallback?sn=`（校园照片上传回调） |
| `admin-aide.readboy.com` | `/apk/download`（辅导端 APK 下发） |
| `api-quanjie.readboy.com` | 全解服务：`/qj/recommend/book`（荐书） |
| `annualreport.readboy.com` | 年度学习报告 |
| `img.readboy.com/avatar/` | 头像静态资源；另有 `res.readboy.com`、`static-file.readboy.com`、`apps.readboy.com/static_page/*`（隐私协议/用户协议页） |
| `padcounter.strongwind.cn:7240` | `/v1/machine`、`/v1/machine/2`（平板计数） |
| `rbxuexiquan.strongwind.cn:7060` | `/v1/user`（学习圈） |
| `g-apkstore.strongwind.cn` | 应用商店域复用（见[第八章](/ParentManager-API-03-AppStore-And-Settings/)） |

**第三方服务（仅列主域）：** 百度地图 SDK（api.map.baidu.com）、阿里云 OSS/播放器、讯飞语音（iss.openspeech.cn、log.iflytek.com）、腾讯 Bugly（astat.bugly）、华为 GRS（grs.dbankcloud.*）、浙江省政务接口（mapi.zjzwfw.gov.cn）、okzm.cn（第三方管控）、bemall.dream.cn、120.25.104.199:8082（room/study/join|change、user/login/register 学习房间测试服）、192.168.20.*（内网测试环境残留）。

#### 12.3 权限/行为注意点

- 应用内置 **root 检测**（遍历 `/system/bin/su`、`/system/xbin/su`、`/sbin/su`、`/data/local/su` 等路径）。
- 集成人脸识别引擎（libSeetaFace*，SeetaFace600 系列）——`/face/login`、`/face/bind` 接口配套。
- 点读笔绑定/数据上报（`/scan_pen/*`：add/get/quit_pen_bind、send_scan_data、get_device_bind）。

---

#### 附：计算器后门（com.dream.calculator）

计算器输入特定算式结果触发隐藏入口（MainActivity$2，TextUtils.equals 精确匹配）：

| 输入 | 动作 |
|------|------|
| `ee0760ee` | 跳转工程测试模式：优先 `com.sim.cit/com.sim.cit.MainList`（CIT 主列表）；未安装则回退 `com.mediatek.factorymode.FactoryMode`（MTK 工厂模式） |

> 一个纯本地跳转后门，无网络、无数据回传（全应用唯一 URL 是 schemas 命名空间常量）。此为厂商/售后调试入口，非安全后门。

---

---

## 如何复现本文结论

本文所有 smali 行号 / 类名 / 常量 / 抓包结论都可以独立验证。完整的反编译、定位类与常量、字节码阅读、抓包方法见 → **[逆向复现指南](/Reverse-Engineering-Reproduction-Guide/)**。

## 本分册要点速查

| 项 | 结论 |
|----|------|
| OTA 鉴权 | **无**。HTTP 明文，POST 即可 |
| 匹配键 | `(model, board, android, chipset)` **四元组精确匹配** |
| `id` | 恒 `1000`（不是通道！） |
| 通道 | 由 `debug` 承载：0 正式 / 1 测试 / 2 公测 |
| `chipset` | 取 `ro.build.chipset`（不是 `/sys/devices/soc0/soc_id`） |
| `display` | **必填**，决定能拿到哪个增量包 |
| 目录探测 | `ConfigXml/<model>_<chipset>/` → 403=目录存在、404=从未上传 |
| personalsetting | 签名走 **native 库**（与全系列其它应用不同） |
| 计算器后门 | 输入 `ee0760ee` → CIT/MTK 工厂模式 |

## 相关分册

- [索引与总览](/ParentManager-API-Index/) · [① 核心协议](/ParentManager-API-01-Core-Protocol/) · [② 家长助手 api-super 域](/ParentManager-API-02-Parent-Assistant-ApiSuper/) · [③ 应用商店与系统设置](/ParentManager-API-03-AppStore-And-Settings/) · [④ OTA 与系统组件](/ParentManager-API-04-OTA-And-SystemApps/)

- [ZaralynOTA 项目](https://github.com/OTFiles/ZaralynOTA)（本章结论的可运行实现）

**免责声明**：仅用于安全研究和教育目的。请确认你拥有设备的所有权，作者不对任何滥用行为负责。
