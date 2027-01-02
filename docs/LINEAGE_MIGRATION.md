# LineageOS Device Tree & Parts Migration Guide (AviumUI 17.2)

AviumUI 17.2 uses a **built-in, zero-LineageOS-SDK-footprint** compatibility architecture: the system image intentionally does **not** ship a `lineageos.platform` APK or standalone `org.lineageos.platform.jar` / `org.lineageos.platform.xml` shared library/feature declarations.

Instead, all common legacy-device and LineageOS device-tree capabilities—LiveDisplay, touch gestures & high polling rate, glove mode, charging control, fast charge, PowerShare, accessories, legacy hardware keys & button/keyboard backlight, RGB battery & notification LEDs, `DeviceKeyHandler`, fingerprint compatibility configs, and RRO overlays—are built directly into the `com.avium.loshalshim` APEX and minimal-invasion `frameworks/base` hooks.

---

## 1. Quick Device Tree Adaptation (`avium adapt_dt`)

After sourcing `build/envsetup.sh`:

```bash
. build/envsetup.sh
avium adapt_dt device/<vendor>/<codename>
```

`avium adapt_dt` automatically:
1. Migrates `vendor/lineage` includes to `vendor/avium` (while keeping `lineage_<device>` lunch aliases compatible).
2. Rewrites `android:targetPackage="lineageos.platform"` to `android:targetPackage="org.avium.loshalshim.res"` in RRO overlay manifests.
3. Checks common product and build flag differences.

---

## 2. RRO Overlays (No `lineageos.platform` APK Needed)

AviumUI bundles its resource-only APK (`LosHalShimRes`, package `org.avium.loshalshim.res`) directly inside the `com.avium.loshalshim` APEX (`/apex/com.avium.loshalshim/app/LosHalShimRes@*/LosHalShimRes.apk`) with transparent framework RRO aliasing:

- **Recommended**: Target `android:targetPackage="org.avium.loshalshim.res"` in device overlays (`avium adapt_dt` does this automatically).
- **Runtime fallback**: Unmodified overlays targeting `lineageos.platform` are also transparently aliased to `org.avium.loshalshim.res` by the framework.

### Built-in `config_*` Keys Supported

| Area | Supported Keys |
| :--- | :--- |
| **LiveDisplay** | `config_enableLiveDisplay`, `config_dayColorTemperature`, `config_nightColorTemperature`, `config_minColorTemperature`, `config_maxColorTemperature`, `config_outdoorAmbientLux`, `config_outdoorAmbientLuxHysteresis`, `config_defaultLiveDisplayMode`, `config_defaultAutoContrast`, `config_defaultAutoOutdoorMode`, `config_defaultColorEnhancement`, `config_defaultCABC`, `config_defaultAntiFlicker`, `config_displayModeMappings`, `config_filterDisplayModes` |
| **Charging Control & Wireless** | `config_chargingControlEnabled`, `config_defaultChargingControlMode`, `config_defaultChargingControlStartTime`, `config_defaultChargingControlTargetTime`, `config_defaultChargingControlLimit`, `config_chargingControlTimeMargin`, `config_chargingControlToggleSetAlways`, `config_chargingControlBatteryRechargeMargin`, `config_deviceSupportsWirelessCharging` |
| **Hardware Keys & Backlight** | `config_deviceHardwareKeys`, `config_deviceHardwareWakeKeys`, `config_singleStageCameraKey`, `config_deviceSupportsButtonBrightnessControl`, `config_buttonBrightnessSettingDefaultFloat`, `config_deviceSupportsKeyboardBrightnessControl`, `config_keyboardBrightnessSettingDefaultFloat` |
| **RGB LEDs** | `config_deviceLightCapabilities` (battery & notification RGB, pulsing, adjustable brightness bitmasks) |
| **DeviceKeyHandler** | `config_deviceKeyHandlerLibs`, `config_deviceKeyHandlerClasses` |
| **Fingerprint Compat** | `config_cleanupUnusedFingerprints`, `config_fingerprintPostResetRunnableForAllClients`, `config_fingerprintWakeAndUnlock`, `config_proximityCheckOnFpsUnlock` |
| **Other Device Configs** | `config_haveHigherAspectRatioScreen`, `config_restartActionsList`, `config_proximityCheckOnWake`, `config_dt2sGestureAvailable`, `config_lockScreenRotationEnabledByDefault` |

---

## 3. HAL Compatibility (AIDL-First + Automatic Legacy HIDL Fallback)

`com.avium.loshalshim` supports both modern AIDL and legacy HIDL vendor HALs out of the box—just ship the vendor HAL service and its VINTF declaration:

| Feature | AIDL Interface (Preferred) | Legacy HIDL Fallback |
| :--- | :--- | :--- |
| **LiveDisplay** | `vendor.lineage.livedisplay.*` (V1) | `vendor.lineage.livedisplay@2.0` / `@2.1::IAntiFlicker` |
| **Touch / Gestures / Polling / Glove** | `vendor.lineage.touch.*` (V1) | `vendor.lineage.touch@1.0` (all 6 interfaces) |
| **Charging Control / Fast Charge** | `vendor.lineage.health.{IChargingControl,IFastCharge}` (V2) | `vendor.lineage.fastcharge@1.0::IFastCharge` |
| **PowerShare** | `vendor.lineage.powershare.IPowerShare` (V1) | `vendor.lineage.powershare@1.0::IPowerShare` |
| **Accessories** | `vendor.lineage.accessories.*` (V1) | — |

Settings UI for these HALs is already provided by built-in `LosHalShimSettings`; device Parts apps do not need to duplicate those screens.

---

## 4. Migrating `DeviceKeyHandler`

`frameworks/base` provides `com.android.internal.os.DeviceKeyHandler` and a `PhoneWindowManager` hook (with R8 `-keep` protection):

1. Implement `com.android.internal.os.DeviceKeyHandler` with a `(Context)` constructor.
2. Register the APK path and class name via `config_deviceKeyHandlerLibs` and `config_deviceKeyHandlerClasses` in an overlay targeting `org.avium.loshalshim.res`.
3. Remove `org.lineageos.platform*` dependencies from `Android.bp` (use standard Java/AOSP file and settings APIs instead).

---

## 5. Migrating Device Parts / Doze Apps (Dropping `org.lineageos.platform`)

When porting `XiaomiParts`, `OplusExtras`, `OnePlusParts`, `MotoActions`, or `DeviceDoze`, remove `org.lineageos.platform` / `org.lineageos.platform.internal` from `Android.bp` and `<uses-library android:name="org.lineageos.platform" .../>` from `AndroidManifest.xml`, and replace SDK calls with standard AOSP/AndroidX APIs:

| Legacy LineageOS SDK Usage | AviumUI 17.2 Replacement |
| :--- | :--- |
| `libs: ["org.lineageos.platform.internal"]` / `<uses-library>` | **Remove.** Keep only device-specific features (thermal profiles, Dirac, clear speaker, DC dimming sysfs, Doze sensors). |
| `org.lineageos.internal.util.FileUtils` | Standard `java.nio.file.Files` (`readString`/`writeString`/`exists`) or a tiny local `BufferedReader`/`BufferedWriter` helper. |
| `lineageos.preference.*` (`SystemSettingSwitchPreference`, etc.) | `androidx.preference.SwitchPreferenceCompat` / `ListPreference` with a `PreferenceDataStore`, or `SettingsLibMainSwitchPreference`. |
| `lineageos.providers.LineageSettings.{System,Secure}` | Built-in `HardwareKeysHook` and `LineageLightsHook` fall back cleanly to standard `Settings.Secure` / `Settings.System` keys; device-local settings can use `Settings.Secure` or app `SharedPreferences`. |
| `lineageos.hardware.*` / `lineageos.health.*` / `lineageos.powershare.*` | **Drop duplicated UI**—already handled natively by `com.avium.loshalshim` + `LosHalShimSettings`. |
| `org.lineageos.platform.internal.R.*` | Use app-local resources or look up dynamically via `Resources.getIdentifier(name, type, "org.avium.loshalshim.res")`. |
| `org.lineageos.settings.resources` | Included in tree at `packages/resources/devicesettings` and ready to use as-is. |

---

## 6. Bring-up Checklist

- [ ] Run `avium adapt_dt <device_tree>` so overlays target `org.avium.loshalshim.res`.
- [ ] Remove `org.lineageos.platform(.internal)` references from device Parts / KeyHandler `Android.bp` and `AndroidManifest.xml`.
- [ ] Ship vendor AIDL or legacy HIDL HALs with normal VINTF declarations; `com.avium.loshalshim` binds them automatically.
- [ ] Register any `DeviceKeyHandler` via `config_deviceKeyHandlerLibs/Classes`.
- [ ] Standard `FrameworksRes` sensor overlays (`org.lineageos.sensor.udfps`, `double_tap`, `single_tap`, etc.) continue to work as-is.
