# LineageOS 设备树与应用迁移指南（AviumUI 17.2）

AviumUI 17.2 采用 **内置化、零 LineageOS SDK 残留** 的兼容架构：系统镜像内**不提供** `lineageos.platform` APK，也**不安装**独立的 `org.lineageos.platform.jar` / `org.lineageos.platform.xml` 共享库与特性声明，避免在系统分区暴露 LineageOS 特征文件。

所有面向老设备与 LineageOS 设备树的通用能力（LiveDisplay、触控手势与高采样、手套模式、充电控制、快充、反向无线充、外设、硬件按键/按键背光、RGB 电池与通知呼吸灯、`DeviceKeyHandler`、指纹兼容、RRO 资源覆盖）均已直接内置在 `com.avium.loshalshim` APEX 与最小侵入的 `frameworks/base` Hook 中。

---

## 1. 快速迁移设备树（推荐优先使用 `avium adapt_dt`）

初始化环境后运行内置迁移脚本：

```bash
. build/envsetup.sh
avium adapt_dt device/<vendor>/<codename>
```

脚本会自动完成：
1. 将 `vendor/lineage` 引用转换为 `vendor/avium`（并保留 `lineage_<device>` 兼容别名）。
2. 将 RRO Overlay 清单中的 `android:targetPackage="lineageos.platform"` 重写为 `android:targetPackage="org.avium.loshalshim.res"`。
3. 检查常见产物名与构建变量差异。

---

## 2. RRO Overlay 资源覆盖（无需 `lineageos.platform` APK）

AviumUI 将兼容资源 APK（`LosHalShimRes`，包名 `org.avium.loshalshim.res`）直接内置在 `com.avium.loshalshim` APEX 内部（`/apex/com.avium.loshalshim/app/LosHalShimRes@*/LosHalShimRes.apk`），并在框架层提供透明 RRO 别名支持：

- **推荐写法**：在设备树 Overlay 的 `AndroidManifest.xml` 中将 `android:targetPackage` 指向 `org.avium.loshalshim.res`（`avium adapt_dt` 会自动改写）。
- **兼容保底**：未修改的旧 Overlay（`android:targetPackage="lineageos.platform"`）在运行时也会由框架透明重定向至 `org.avium.loshalshim.res`。

### 已内置支持的常用 `config_*` 键

| 分类 | 支持的键名 |
| :--- | :--- |
| **LiveDisplay** | `config_enableLiveDisplay`, `config_dayColorTemperature`, `config_nightColorTemperature`, `config_minColorTemperature`, `config_maxColorTemperature`, `config_outdoorAmbientLux`, `config_outdoorAmbientLuxHysteresis`, `config_defaultLiveDisplayMode`, `config_defaultAutoContrast`, `config_defaultAutoOutdoorMode`, `config_defaultColorEnhancement`, `config_defaultCABC`, `config_defaultAntiFlicker`, `config_displayModeMappings`, `config_filterDisplayModes` |
| **充电控制 / 无线充** | `config_chargingControlEnabled`, `config_defaultChargingControlMode`, `config_defaultChargingControlStartTime`, `config_defaultChargingControlTargetTime`, `config_defaultChargingControlLimit`, `config_chargingControlTimeMargin`, `config_chargingControlToggleSetAlways`, `config_chargingControlBatteryRechargeMargin`, `config_deviceSupportsWirelessCharging` |
| **硬件按键 / 按键背光** | `config_deviceHardwareKeys`, `config_deviceHardwareWakeKeys`, `config_singleStageCameraKey`, `config_deviceSupportsButtonBrightnessControl`, `config_buttonBrightnessSettingDefaultFloat`, `config_deviceSupportsKeyboardBrightnessControl`, `config_keyboardBrightnessSettingDefaultFloat` |
| **RGB 呼吸灯** | `config_deviceLightCapabilities`（支持电池灯与通知灯 RGB、脉冲、亮度调节能力位） |
| **按键拦截（KeyHandler）** | `config_deviceKeyHandlerLibs`, `config_deviceKeyHandlerClasses` |
| **指纹兼容** | `config_cleanupUnusedFingerprints`, `config_fingerprintPostResetRunnableForAllClients`, `config_fingerprintWakeAndUnlock`, `config_proximityCheckOnFpsUnlock` |
| **其他设备属性** | `config_haveHigherAspectRatioScreen`, `config_restartActionsList`, `config_proximityCheckOnWake`, `config_dt2sGestureAvailable`, `config_lockScreenRotationEnabledByDefault` |

---

## 3. HAL 兼容（AIDL 优先 + 老设备 HIDL 自动回退）

`com.avium.loshalshim` 已同时内置 AIDL 客户端与老设备 HIDL 自动回退桥接，设备树只需按原有方式提供 Vendor HAL 服务和 VINTF 声明，**无需**编写额外封装层：

| 功能 | AIDL 接口（优先） | HIDL 自动回退（老设备） |
| :--- | :--- | :--- |
| **LiveDisplay** | `vendor.lineage.livedisplay.*` (V1) | `vendor.lineage.livedisplay@2.0` / `@2.1::IAntiFlicker` |
| **触控 / 手势 / 高采样 / 手套** | `vendor.lineage.touch.*` (V1) | `vendor.lineage.touch@1.0`（全部 6 个接口） |
| **充电控制 / 快充** | `vendor.lineage.health.{IChargingControl,IFastCharge}` (V2) | `vendor.lineage.fastcharge@1.0::IFastCharge` |
| **反向无线充电** | `vendor.lineage.powershare.IPowerShare` (V1) | `vendor.lineage.powershare@1.0::IPowerShare` |
| **外设扩展** | `vendor.lineage.accessories.*` (V1) | — |

以上能力均已自带内置设置界面（`LosHalShimSettings`）和系统服务，设备树的 `Parts` 应用**无需重复实现** LiveDisplay、高触控采样率、手套模式、息屏手势、充电控制、快充或反向无线充电页面。

---

## 4. 迁移 `DeviceKeyHandler`（三段式开关 / 厂商自定义按键）

`frameworks/base` 已内置标准 `com.android.internal.os.DeviceKeyHandler` 接口及 `PhoneWindowManager` Hook（含 R8 `-keep` 保护）：

1. 实现 `com.android.internal.os.DeviceKeyHandler`（构造函数接收 `Context`）：
   ```java
   public class KeyHandler implements DeviceKeyHandler {
       public KeyHandler(Context context) { ... }
       @Override
       public KeyEvent handleKeyEvent(KeyEvent event) { ... }
   }
   ```
2. 在 RRO Overlay（目标 `org.avium.loshalshim.res`）中配置：
   ```xml
   <string-array name="config_deviceKeyHandlerLibs" translatable="false">
       <item>/system_ext/priv-app/KeyHandler/KeyHandler.apk</item>
   </string-array>
   <string-array name="config_deviceKeyHandlerClasses" translatable="false">
       <item>org.lineageos.settings.device.KeyHandler</item>
   </string-array>
   ```
3. 从 `KeyHandler` 的 `Android.bp` 中移除 `org.lineageos.platform` / `org.lineageos.platform.internal` 依赖（见第 5 节替换对照表）。

---

## 5. 迁移设备专属 Parts / Doze 应用（移除 `org.lineageos.platform` 依赖）

当移植 `XiaomiParts`、`OplusExtras`、`OnePlusParts`、`MotoActions`、`DeviceDoze` 等应用时，直接删除 `Android.bp` 中的 `org.lineageos.platform` / `org.lineageos.platform.internal` 以及 `AndroidManifest.xml` 中的 `<uses-library android:name="org.lineageos.platform" .../>`，并按以下对照表替换为原生 AOSP / AndroidX API：

| 原 LineageOS SDK 用法 | AviumUI 17.2 推荐替代方式 |
| :--- | :--- |
| `libs: ["org.lineageos.platform.internal"]` / `<uses-library android:name="org.lineageos.platform"/>` | **直接移除**；仅保留设备独有功能（如散热调度、Dirac、清灰、DC 调光 sysfs、Doze 传感器）。 |
| `org.lineageos.internal.util.FileUtils` | 使用标准 `java.nio.file.Files`（`Files.readString` / `Files.writeString` / `Files.exists`）或应用内置 20 行工具类。 |
| `lineageos.preference.*`（`SystemSettingSwitchPreference` / `SecureSettingListPreference` 等） | 使用 `androidx.preference.SwitchPreferenceCompat` / `ListPreference` 配合 `PreferenceDataStore`，或使用 `SettingsLibMainSwitchPreference`。 |
| `lineageos.providers.LineageSettings.{System,Secure}` | 硬件按键/按键背光/RGB 呼吸灯 Hook 支持读取标准 `Settings.Secure` / `Settings.System` 对应键值；设备应用私有配置直接使用 `Settings.Secure` 或应用 `SharedPreferences`。 |
| `lineageos.hardware.{LineageHardwareManager,LiveDisplayManager}` / `lineageos.health.HealthInterface` / `lineageos.powershare.PowerShareManager` | **直接删除重复页面**，统一交由内置 `com.avium.loshalshim` + `LosHalShimSettings` 接管；若需自定义 sysfs 节点则由应用直接读写。 |
| `org.lineageos.platform.internal.R.*` | 改为使用设备应用自有资源，或通过 `context.getResources().getIdentifier(name, type, "org.avium.loshalshim.res")` 动态读取。 |
| `org.lineageos.settings.resources` | 树内已保留 `packages/resources/devicesettings`，可继续直接使用。 |

### 示例：极简 `FileUtils` 替换

```java
public final class SysfsUtils {
    private SysfsUtils() {}

    public static String readOneLine(String path) {
        try (BufferedReader br = new BufferedReader(new FileReader(path))) {
            return br.readLine();
        } catch (IOException e) {
            return null;
        }
    }

    public static boolean writeLine(String path, String value) {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter(path))) {
            bw.write(value);
            return true;
        } catch (IOException e) {
            return false;
        }
    }
}
```

---

## 6. 迁移自检清单

- [ ] 已执行 `avium adapt_dt <device_tree>`，所有 Overlay 的 `targetPackage` 已指向 `org.avium.loshalshim.res`（或依赖框架透明别名）。
- [ ] 设备树和 Parts 应用的 `Android.bp` / `AndroidManifest.xml` 中**不再引用** `org.lineageos.platform(.internal)`。
- [ ] 老设备 Vendor HAL（AIDL 或 HIDL）已正确声明在设备 VINTF manifest 中，由 `com.avium.loshalshim` 自动接管。
- [ ] `KeyHandler`（如有）已实现 `com.android.internal.os.DeviceKeyHandler` 并通过 `config_deviceKeyHandlerLibs/Classes` 注册。
- [ ] 若设备树保留 `org.lineageos.sensor.*` 自定义传感器（如息屏指纹、双击亮屏），只需按常规配置 `FrameworksRes` Overlay 即可，无需额外 SDK。
