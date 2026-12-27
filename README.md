# gs-sdk-ios

GS iOS SDK SPM Releases

## 接入 1.0.2

在 Xcode 选择 **File → Add Package Dependencies**，填写下方仓库地址，将依赖规则设为 **Exact Version**，输入 `1.0.2`，再给应用目标勾选所需产品。

```text
https://github.com/AwesomeGameStudio/gs-sdk-ios.git
```

也可以将以下声明分别加入宿主 `Package.swift` 的包依赖和目标依赖。

```swift
.package(url: "https://github.com/AwesomeGameStudio/gs-sdk-ios.git", exact: "1.0.2")
```

```swift
.product(name: "GSCore", package: "gs-sdk-ios")
```

在 Swift 中读取实际链接版本。

```swift
import GSCore

print(SdkRuntime.sdkVersion)
```

最低 iOS 15。包含 iPhone/iPad 真机和 Apple 芯片 Mac 上的 iOS 模拟器两种 arm64 切片。未包含 Intel 模拟器切片。使用 Xcode 27.3、Swift 6.4.4 构建并验证，清单采用 Swift tools 6.2。请使用已验证的工具链和依赖组合。其他编译器版本需要自行验证。

## 按需选择产品

| 用途 | SwiftPM 产品 |
|---|---|
| 核心业务与协议 | `GSCore` |
| 存储与日志 | `GSStorageSQLite`、`GSLogFile`、`GSLogConsole` |
| 网络 | `GSNetwork`、`GSNetworkWebSocket` |
| 系统信息与隐私 | `GSInfoApple`、`GSSystemApple`、`GSPrivacyATT`、`GSPrivacyUMP` |
| Apple 服务 | `GSSignInApple`、`GSCloudSaveCloudKit`、`GSGameServicesGameCenter`、`GSIapAppStore` |
| 广告 | `GSAdsAdMob`、`GSAdsMax`、`GSAdsLevelPlay` |
| Firebase | `GSFirebaseAnalytics`、`GSFirebaseRemoteConfig`、`GSFirebaseAuth`、`GSFirebaseFirestore`、`GSFirebaseCrashlytics`、`GSFirebasePerformance` |
| 引擎桥接 | `GSBridge` |

- 适配和桥接会自动链接同版本的 GSCore 及所需上游依赖。直接使用 Core API 时也可勾选 GSCore。使用 Firestore 会引入 FirebaseAuth，应用需要 SDK 账号适配时再选 GSFirebaseAuth。
- 只接 MAX 时勾选 `GSAdsMax` 即可。SwiftPM 通过 [AppLovin 官方清单](https://github.com/AppLovin/AppLovin-MAX-Swift-Package/blob/2e3247db5e93f46ec32adc0892f455cd460868d9/Package.swift) 下载并校验 AppLovinSDK 13.7.1。项目提供 MAX SDK Key，聚合的其他广告网络按需添加相应适配。
- 每个产品对应一个 [Release 二进制压缩包](https://github.com/AwesomeGameStudio/gs-sdk-ios/releases/tag/1.0.2)。SwiftPM 通过 [Package.swift](https://github.com/AwesomeGameStudio/gs-sdk-ios/blob/1.0.2/Package.swift) 的 SHA-256 自动校验下载。Sources 只用于声明传递依赖。解析时可能预下载其他包，实际链接以目标选择为准。升级时移除重复引入的旧库。
- 在链接 Firebase、广告或 UMP 的目标保留 `OTHER_LDFLAGS = $(inherited) -ObjC`。核对 [验证所用的第三方锁](https://github.com/AwesomeGameStudio/gs-sdk-ios/blob/1.0.2/Dependencies.resolved) 中的版本、来源和 revision，保留宿主自己的 Package.resolved。第三方许可和接入要求见对应上游仓库。上游 Swift 库可能不保证跨版本二进制兼容。
- 项目负责签名、Capabilities、厂商应用 ID、配置文件、隐私授权、采集和测量开关。请在应用启动前配置相应 Info.plist，按所选能力核对隐私报告、数据收集和追踪声明。GSLogFile 只使用应用私有的独占目录。需要 Crashlytics 时另行配置宿主 dSYM 上传。
- 选配产品只决定构建依赖。运行时还需按业务条件完成装配、初始化和授权。发布验证覆盖原生构建、链接与模拟器本地操作，真实服务、签名设备和应用上架由项目另验。

## 通过适配包调用平台服务

- `GSFirebaseAnalytics` 提供 `AdapterFirebaseAnalytics.configureAnalyticsOnly(allowed:)`。配置匹配的 GoogleService-Info.plist，启动前关闭自动采集，检查历史设置。传入当前分析许可，此入口拒绝三项广告用途。撤回传 `false`，不要把配置结果当作许可。
- `GSAdsMax` 的 `AdapterAdsMax.isTestModeEnabled` 仅读取状态。`GSAdsAdMob` 的 `AdapterAdsAdMob.withPersonalizationDisabled` 使用 GS 的受众类型。按各自条件核实受众、应用配置与 UMP。
- `GSGameServicesGameCenter` 的系统成就和排行榜列表要求已认证的 Game Center 玩家与当前前台窗口。通过 `GameServicesModule` 提交 `.openPage`，传入点击时的玩家代次。成功只确认已向 GameKit 提交请求。

内部共享目标 `GSFirebaseBootstrap` 由需要的 Firebase 产品自动链接，不单独选配。
