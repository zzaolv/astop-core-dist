# AStop core-sdk

用自己的包名、界面和签名开发 Android 客户端。应用通过 `AStopCore.client` 获取部署状态、读取应用列表、修改冻结策略，并管理用户授权、备份与扩展。守护进程和 LSPosed 探针随 AAR 打包，设备上无需预装官方 AStop。集成并公开分发 APK 的条件见[二进制许可](LICENSE)，最终用户仍需自行激活受限功能。

[快速接入](#快速接入) · [使用本地 AAR](#使用本地-aar) · [运行示例](#运行示例) · [接口速查](#接口速查) · [真机引导](#真机引导) · [发布检查](#发布检查) · [故障排查](#故障排查)

| 开发目标 | 建议路径 |
|---|---|
| 从空白工程做自己的 APK | 按下文接入 SDK，先跑通模拟数据，再处理真机部署和授权。示例使用 Android View，无需 Compose。 |
| 修改已有的 AStop 界面 | 克隆 [AStop-UI](https://github.com/zzaolv/AStop-UI)，参考 [Application 初始化](https://github.com/zzaolv/AStop-UI/blob/main/app/src/main/kotlin/com/zeaolv/astop/AStopApp.kt) 和 [客户端注入](https://github.com/zzaolv/AStop-UI/blob/main/app/src/main/kotlin/com/zeaolv/astop/data/AppContainer.kt)。 |
| 已经集成，想查某个功能 | 在[接口速查](#接口速查)里找到对应属性，再看[分页和写入示例](#读取应用与写入策略)。 |

## 快速接入

下文固定使用 `26.12.26+2aac4ac.4`。其他版本请查 [Maven 元数据](https://zzaolv.github.io/astop-core-dist/maven/com/zeaolv/astop/core-sdk/maven-metadata.xml) 的 `<latest>`。版本号中的 `+2aac4ac.4` 是版本的一部分，请保留完整字符串，避免使用动态版本。

示例工程使用 JDK 21、Gradle 9.9.3、Android Gradle Plugin 9.5.3 内置的 Kotlin 支持和 Android SDK Platform 37.2。新建含 `app` 模块的 Android 工程，在 `gradle.properties` 中启用 `android.useAndroidX=true`。已有工程保留自己的插件、模块和其他构建配置，按需合并下面的片段。

### 使用 Maven

在根目录 `settings.gradle.kts` 的依赖仓库列表中添加 GitHub Pages 地址。`google()` 和 `mavenCentral()` 用于解析 SDK 的依赖。

```kotlin
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://zzaolv.github.io/astop-core-dist/maven/") {
            content { includeGroup("com.zeaolv.astop") }
        }
    }
}

rootProject.name = "AStopDemo"
include(":app")
```

在 `app/build.gradle.kts` 中配置应用模块。已有工程如果在根项目或版本目录中指定了 Android 插件版本，子模块无需重复指定版本。

```kotlin
plugins {
    id("com.android.application") version "9.5.3"
}

android {
    namespace = "dev.example.astopdemo"
    compileSdk { version = release(37) { minorApiLevel = 2 } }
    defaultConfig {
        applicationId = "dev.example.astopdemo"
        minSdk = 31
        targetSdk = 37
        versionCode = 1
        versionName = "1.0"
    }
    buildFeatures { buildConfig = true }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
}

kotlin {
    compilerOptions { jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17) }
}

dependencies {
    implementation("com.zeaolv.astop:core-sdk:26.12.26+2aac4ac.4")
    compileOnly("io.github.libxposed:api:102.0.0")

    // 示例页面使用 ComponentActivity 和 lifecycleScope。
    implementation("androidx.activity:activity:1.13.0")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.11.1")
}
```

`compileOnly` 让编译器和 R8 识别 libxposed API，运行时由 LSPosed 提供。通过 Maven 接入时，Gradle 会读取 SDK 的依赖信息。现在可以直接跳到[运行示例](#运行示例)。

### 使用本地 AAR

已经下载 AAR 时，沿用上面的应用配置。两种方式只选一种，同一个 APK 里只引入一份 core-sdk。

1. 下载 [AAR](https://zzaolv.github.io/astop-core-dist/maven/com/zeaolv/astop/core-sdk/26.12.26+2aac4ac.4/core-sdk-26.12.26+2aac4ac.4.aar) 到 `app/libs/core-sdk-26.12.26+2aac4ac.4.aar`，用 [SHA-256](https://zzaolv.github.io/astop-core-dist/maven/com/zeaolv/astop/core-sdk/26.12.26+2aac4ac.4/core-sdk-26.12.26+2aac4ac.4.aar.sha256) 核对文件。每个版本都提供 `.sha256` 和 `.sha512`。
2. 保留 `google()` 和 `mavenCentral()`，可以省略 AStop 的 Maven 仓库。直接引用 AAR 时，需要[手动声明依赖](https://developer.android.com/studio/projects/android-library)。首次构建仍可能需要联网。
3. 在 `dependencies { ... }` 中，将上面 `implementation("com.zeaolv.astop:core-sdk:…")` 这一行替换为下面整段。保留 `compileOnly` 和示例页面的两项 AndroidX 依赖。

```kotlin
implementation(files("libs/core-sdk-26.12.26+2aac4ac.4.aar"))
implementation("androidx.compose.runtime:runtime-annotation:1.13.0")
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.11.0")
implementation("org.jetbrains.kotlin:kotlin-stdlib:2.2.10")
implementation("com.google.protobuf:protobuf-javalite:4.36.2")
implementation("org.lsposed.hiddenapibypass:hiddenapibypass:6.2")
implementation("org.luckypray:dexkit:2.3.1")
implementation("androidx.core:core-ktx:1.19.1")
implementation("androidx.work:work-runtime-ktx:2.12.0")
implementation("com.squareup.okhttp3:okhttp:5.5.1")
implementation("io.github.libxposed:service:102.0.0")
```

这份清单对应当前示例版本的 [POM](https://zzaolv.github.io/astop-core-dist/maven/com/zeaolv/astop/core-sdk/26.12.26+2aac4ac.4/core-sdk-26.12.26+2aac4ac.4.pom) 和 [Gradle 模块元数据](https://zzaolv.github.io/astop-core-dist/maven/com/zeaolv/astop/core-sdk/26.12.26+2aac4ac.4/core-sdk-26.12.26+2aac4ac.4.module)。升级本地 AAR 时同时核对依赖版本。不要将 AAR 提交到公开代码库或单独转存到其他 Maven 仓库。

## 运行示例

把下面的代码放进 `app/src/main/kotlin/dev/example/astopdemo/Demo.kt`。一个文件中包含应用入口和首页。使用其他命名空间时，同步修改 `package` 和清单中的类名。示例的 Debug 包使用模拟客户端，Release 包使用真实客户端。两种包都会包含 AAR 中的守护进程和探针。

```kotlin
package dev.example.astopdemo

import android.app.Application
import android.os.Bundle
import android.widget.TextView
import androidx.activity.ComponentActivity
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.lifecycleScope
import androidx.lifecycle.repeatOnLifecycle
import com.zeaolv.astop.sdk.*
import kotlinx.coroutines.flow.collectLatest
import kotlinx.coroutines.launch

class DemoApp : Application() {
    override fun onCreate() {
        super.onCreate()
        val options = if (BuildConfig.DEBUG) {
            CoreOptions(client = FakeCoreClient(FakeScenario.Ready))
        } else {
            CoreOptions()
        }
        AStopCore.init(this, options)
    }
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val label = TextView(this).apply { gravity = android.view.Gravity.CENTER }
        setContentView(label)
        val client = AStopCore.client
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                client.setup.state.collectLatest { state ->
                    label.text = "部署状态 $state"
                    if (state == SetupState.READY || state == SetupState.DEGRADED) {
                        try {
                            client.status.overview.collect { data ->
                                label.text = "$state · 已冻结 ${data.frozenCount} 个应用"
                            }
                        } catch (e: CoreException.LicenseRequired) {
                            label.text = "请先激活授权"
                        } catch (e: CoreException) {
                            label.text = "读取失败，检查部署状态"
                        }
                    }
                }
            }
        }
    }
}
```

对应的 `app/src/main/AndroidManifest.xml` 如下。项目已有 `Application` 或启动页时，把初始化和订阅逻辑合并到现有类，保留自己的组件声明。

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application android:name=".DemoApp" android:label="AStop Demo">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

在工程根目录执行 `./gradlew :app:assembleDebug`（Windows 用 `.\gradlew.bat :app:assembleDebug`）。将 `app/build/outputs/apk/debug/app-debug.apk` 安装到 Android 12 及以上的设备或模拟器。打开后应看到 `READY` 和已冻结应用数。模拟模式无需 root、LSPosed 或真实账号。

- `AStopCore.init()` 在每个进程首次初始化时选定客户端。先在 `Application.onCreate()` 里调用它，再读 `AStopCore.client`。重复调用不会替换客户端。
- 将 `FakeScenario.Ready` 换成 `NoRoot`、`NeedsReboot`、`Degraded`、`Unlicensed` 或 `ManyApps(120)` 可以测试不同状态。改完重新运行。测试中可以直接构造 `FakeCoreClient`，不依赖 Android 页面。
- 准备真机联调时，用 `AStopCore.init(this)` 替换示例中从 `val options` 到 `AStopCore.init(this, options)` 的代码。这个最小页面只展示状态，后续还要按[真机引导](#真机引导)提供用户操作入口。
- `-Pastop.fakeCore=true` 是 [AStop-UI 的构建参数](https://github.com/zzaolv/AStop-UI/blob/main/app/build.gradle.kts)。自己的 APK 通过 `CoreOptions.client` 注入模拟客户端。

## 接口速查

以下调用都从 `val client = AStopCore.client` 开始。在协程中调用 `suspend` 方法，用 `StateFlow.value` 读取当前值。示例通过 [`repeatOnLifecycle`](https://developer.android.com/topic/libraries/architecture/coroutines) 在页面不可见时停止收集数据，通过 `collectLatest` 在部署状态变化时取消旧订阅。

| `CoreClient` 属性 | 适用场景 | 常用成员 |
|---|---|---|
| `setup` | 判断下一步部署操作、重新检查环境 | `state`、`refresh()`、`requestRoot()`、`requestScope()` |
| `status` | 显示连接状态、能力缺失、概览和设备指标 | `core`、`overview`、`metrics` |
| `apps` | 分页列出应用、读取详情、调整单应用策略 | `list()`、`get()`、`observe()`、`setConfig()`、`timeline()` |
| `freezer` | 读取引擎状态、更新全局设置和 OOM 规则 | `engine`、`settings`、`update()`、`oomRules`、`setOomRules()` |
| `license` | 查看授权、激活、试用和找回 | `state`、`activate()`、`activateTrial()`、`recover()` |
| `account` | 云账号会话和云备份 | `session`、`login()`、`cloudBackups()`、`uploadBackup()`、`restoreBackup()` |
| `backup` | 用用户选择的文件 URI 导入或导出本地配置 | `export(uri)`、`import(uri)`、`restoreLastSnapshot()` |
| `updates` | 区分官方构建，检查更新和切换守护进程版本 | `isOfficialBuild`、`check()`、`applyDaemonUpdateNow()` |
| `extensions` | 扩展目录、安装进度、启停和扩展配置 | `installed`、`catalog()`、`install(id)`、`enable(id)`、`disable(id)` |
| `usage` | 查询会话、每日统计、排行和汇总 | `sessions()`、`daily()`、`ranking()`、`summary()` |
| `diagnostics` | 健康检查、日志、流量和诊断包 | `health()`、`logs()`、`logTail`、`netApps()`、`exportBundle(uri)` |

`extensions.install(id)` 返回安装进度流，需要在协程中收集。官方扩展的专用接口分别是 `extensions.process`、`extensions.wakechain`、`extensions.power` 和 `extensions.memory`。先检查 `extensions.installed`，为未安装、已停用或暂不可用提供对应提示。

## 真机引导

真实核心运行在 Android 12 及以上的主用户环境。设备需要 `arm64-v8a`、Linux 5.10 及以上内核和 cgroup v2 freezer，支持 Magisk、KernelSU 或 APatch 管理的 root，以及支持 libxposed API 102 的 LSPosed。集成后的 APK 本身也是 LSPosed 模块。

用 `client.setup.state` 驱动页面。把申请权限、安装模块和接管控制权放在用户确认后的按钮事件里，同一时间只执行一个引导操作。状态变化后按新状态更新界面。

| `SetupState` | 界面行为 |
|---|---|
| `CONNECTING` | 显示连接进度，必要时提供 `refresh()`。 |
| `NO_ROOT`、`ROOT_DENIED` | 提示用户检查 root 管理器，再调用 `requestRoot()`。 |
| `MODULE_MISSING`、`MODULE_OUTDATED` | 调用 `installModule()` 安装或更新开机模块。 |
| `MODULE_PENDING_REBOOT`、`DAEMON_STOPPED` | 可调用 `deployDaemon()` 启动守护进程，无需等待下次重启。 |
| `DAEMON_UPDATING` | 等待切换，或由用户选择 `client.updates.applyDaemonUpdateNow()`。 |
| `LSPOSED_MISSING` | 引导安装或启用 LSPosed、启用当前 APK 的模块，然后 `refresh()`。 |
| `SCOPE_MISSING` | 调用 `requestScope()` 申请作用域。 |
| `PROBE_PENDING_REBOOT` | 提示重启设备使探针生效。 |
| `CONTROLLER_OTHER` | 提示已有控制方，见[多客户端共存](#多客户端共存)。 |
| `SECONDARY_USER`、`UNSUPPORTED` | 提示切回主用户，或说明内核环境不满足要求。 |
| `READY`、`DEGRADED` | 进入主页面。降级时按 `client.status.core.value.missingCapabilities` 调整可用功能。 |

以下函数可以继续写在 `Demo.kt` 末尾。引导按钮只在相应步骤可执行时调用 `runSetupStep(client)`。对照 [SetupViewModel](https://github.com/zzaolv/AStop-UI/blob/main/app/src/main/kotlin/com/zeaolv/astop/ui/setup/SetupViewModel.kt) 处理加载状态和异常。

```kotlin
suspend fun runSetupStep(client: CoreClient) {
    val setup = client.setup
    when (setup.state.value) {
        SetupState.NO_ROOT, SetupState.ROOT_DENIED -> setup.requestRoot()
        SetupState.MODULE_MISSING, SetupState.MODULE_OUTDATED -> setup.installModule()
        SetupState.MODULE_PENDING_REBOOT, SetupState.DAEMON_STOPPED -> setup.deployDaemon()
        SetupState.SCOPE_MISSING -> setup.requestScope()
        else -> setup.refresh()
    }
}
```

`CoreException.FailedPrecondition.reason` 为 `root_manager_ambiguous` 或 `root_manager_unknown` 时，让用户选择 root 管理器，再调用 `client.setup.chooseRootManager(type)`。选择值为 `RootManagerType.MAGISK`、`KERNELSU` 或 `APATCH`。

## 授权与激活

`READY` 只表示部署就绪。通过 `client.license.state` 观察授权状态，`client.license.state.value.authorized` 表示当前是否已授权。用户确认后，把输入的订单号或授权码交给 SDK，按返回类型更新页面。不要在日志中记录订单号、授权码或令牌。

```kotlin
suspend fun activate(client: CoreClient, orderOrCode: String): String =
    when (val result = client.license.activate(orderOrCode)) {
        ActivationResult.Success -> "已激活"
        is ActivationResult.Rejected -> result.message ?: "激活被拒绝"
        is ActivationResult.OrderPending -> "订单待验证"
        ActivationResult.NetworkError -> "网络错误"
        ActivationResult.NeedIdentityConfirmation -> "请补充身份信息"
        is ActivationResult.PrimaryElsewhere -> "已有主设备，请选择设备角色"
        is ActivationResult.TransferCooldown -> "下次可转移时间 ${result.nextAt}"
    }
```

需要试用时调用 `client.license.activateTrial()`。用户主动找回授权时调用 `client.license.recover(force = true)`。遇到 `PrimaryElsewhere` 时根据返回的可用选项展示选择，转移主设备前让用户确认。完整流程见 [LicenseViewModels](https://github.com/zzaolv/AStop-UI/blob/main/app/src/main/kotlin/com/zeaolv/astop/ui/license/LicenseViewModels.kt)。

## 读取应用与写入策略

### 分页和详情

在协程中首次调用 `val page = loadPage(client)`。将返回的 `items` 显示在列表中，下一次把 `nextCursor` 原样传回。它为 `null` 时停止加载。切换筛选条件时清空旧列表并从第一页重新开始。默认每页 50 条，最多 200 条。

```kotlin
suspend fun loadPage(client: CoreClient, cursor: String? = null): Page<AppSummary> =
    client.apps.list(
        filter = AppFilter(includeSystem = false),
        cursor = cursor,
        limit = 50,
    )
```

点击 `page.items` 中的某一项后使用它的 `key`，它同时包含 `userId` 和 `packageName`。`client.apps.get(key)` 读取一次详情，`client.apps.observe(key)` 持续观察变化。`summary.state` 是此刻的运行状态，`config.mode` 是策略。多用户下同包名可能对应不同的 `AppKey`。

### 修改一项配置

用户保存时调用 `saveMode(client, item.key, FreezeMode.FREEZE)`，或用 `FreezeMode.EXEMPT` 设置豁免。`FREEZE` 让应用参与冻结策略，实际冻结时机由引擎决定。可以观察 `detail.summary.state` 判断是否已进入 `AppState.FROZEN`。

```kotlin
suspend fun saveMode(client: CoreClient, key: AppKey, mode: FreezeMode): String {
    return try {
        val detail = client.apps.get(key)
        if (!detail.config.editable) return "该应用的配置只读"
        val result = client.apps.setConfig(key, AppConfigPatch(mode = mode))
        if (result.clamped.isEmpty()) "已保存，版本 ${result.revision}" else "部分设置已调整，请刷新"
    } catch (e: CoreException.Conflict) {
        "配置已变化，请刷新后重新确认"
    } catch (e: CoreException.LicenseRequired) {
        "请先激活授权"
    } catch (e: CoreException.DaemonUnreachable) {
        "守护进程未连接，请回到引导页"
    }
}
```

`AppConfigPatch` 未填写的字段保持原值。`ApplyResult.revision` 是新配置版本，`clamped` 列出被调整的字段及实际值。配置冲突时应先刷新并让用户重新确认。参考 [AppDetailViewModel](https://github.com/zzaolv/AStop-UI/blob/main/app/src/main/kotlin/com/zeaolv/astop/ui/apps/AppDetailViewModel.kt)。

## 故障排查

示例只处理了部分错误。在调用协程的边界同时处理其他 `CoreException`，按子类型及 `reason` 判断，避免依赖 `message` 文案。收集 `Flow` 时也可能遇到异常。保留协程取消语义，不要吞掉 `CancellationException`。

| 表现或异常 | 处理方式 |
|---|---|
| Gradle 找不到 `core-sdk` | 检查仓库是否在 `dependencyResolutionManagement.repositories` 中，以及完整版本和 [POM](https://zzaolv.github.io/astop-core-dist/maven/com/zeaolv/astop/core-sdk/26.12.26+2aac4ac.4/core-sdk-26.12.26+2aac4ac.4.pom) 是否可访问。 |
| 出现重复类或运行时缺少类 | 确认只使用一种 SDK 引入方式。本地 AAR 对照该版本的 POM 补齐依赖，检查 `./gradlew :app:dependencies --configuration debugRuntimeClasspath`。 |
| `AStopCore.init 尚未调用` | 检查合并后的清单中 `application android:name` 是否指向初始化 SDK 的类。 |
| `UserLocked`、`SecondaryUser` | 等待用户解锁，或切回设备主用户。 |
| `DaemonUnreachable`、`PermissionDenied` | 返回引导，检查 `setup.state`、守护进程及当前控制方。 |
| `LicenseRequired` | 读取授权状态，提示激活或检查所需权益。 |
| `NotFound`、`InvalidArgument` | 刷新应用列表，或检查 `field` 指向的参数。 |
| `FailedPrecondition`、`Conflict` | 检查 `reason`，例如 `critical_app` 表示关键应用受保护。版本冲突时重新读取配置。 |
| `Busy`、`Timeout` | `Busy` 可参考 `retryAfter`。超时后先确认写操作是否生效，再决定是否重试。 |
| `ProbeUnavailable`、`UpdateRequired` | 检查模块启用状态、作用域、版本和是否需要重启。 |

排查时可调用 `client.diagnostics.health()`。日志默认使用文案键和参数，可通过 `CoreOptions.logRenderer` 提供 `LogTextRenderer`。导出或分享诊断包前请检查其中的个人信息。

## 多客户端共存

同一台设备同时只能有一个 App 控制守护进程。检测到 `CONTROLLER_OTHER` 时，先向用户说明原 App 会失去控制权。只有用户明确确认后才调用 `client.setup.takeOverController()`。

- 各 App 的配置相互独立。如需迁移，先在原 App 用 `client.backup.export(uri)` 导出配置，再在新 App 用 `client.backup.import(uri)` 导入并检查返回的 `ImportReport`。
- 提示用户在 LSPosed 中停用原 App 的模块，启用当前 APK 的模块。
- 当前控制方被卸载后，守护进程会自行清理并移除开机模块。

## 发布检查

- **身份与更新**　使用自己的 `applicationId`、应用名和签名。避免使用官方包名 `com.zeaolv.astop`，否则无法与官方 App 同时安装。`client.updates.isOfficialBuild` 为 `false` 时隐藏官方 APK 更新入口，自行提供更新渠道。
- **打包**　把 SDK 放在基础模块，确保 `base.apk` 中包含 `assets/core/arm64-v8a/astopd` 和 `astopd.sig`。保留 `META-INF/xposed/`。AAR 自带消费者混淆规则，启用 R8 后仍应检查最终 APK。
- **清单**　检查合并后的 `FileProvider` 和 `XposedProvider`，两者的 authority 应以自己的应用 ID 开头。已有 `FileProvider` 时可为自己的 Provider 声明子类以避免合并冲突。检查 `INTERNET`、`POST_NOTIFICATIONS`、`REQUEST_INSTALL_PACKAGES`、`QUERY_ALL_PACKAGES` 等权限和应用的数据说明。
- **环境**　在自有测试设备确认启动、用户授权、重启后的探针状态和配置读写。模拟客户端只验证界面和调用流程。

下载 [check-apk.sh](https://github.com/zzaolv/AStop-UI/blob/main/tools/check-apk.sh)，在已安装 Bash、Python 3、unzip 和 Android SDK Build Tools 的环境中运行。设置 `ANDROID_HOME` 或将 `aapt2` 加入 `PATH`，把命令中的 APK 路径换成实际产物。

```bash
bash check-apk.sh --require-daemon app/build/outputs/apk/release/app-release-unsigned.apk
```

示例工程未配置发布签名，`./gradlew :app:assembleRelease` 的产物名为 `app-release-unsigned.apk`。可以先检查其内容，正式分发前用自己的证书签名。脚本检查包结构和探针入口，不验证实际设备上的激活或部署。

## 升级 core-sdk

升级时修改固定版本或替换本地 AAR，重新构建并发布 APK。用户更新后，守护进程可在息屏时切换到新版。若探针需要重启，检查 `PROBE_PENDING_REBOOT` 或 `client.status.core.value.probes`。

`maven/` 由核心发布流程生成，请勿手工修改。

## 许可

core-sdk 是闭源二进制组件，适用本仓库的 [LICENSE](LICENSE)。允许将未修改的 SDK 集成到自己的 App 并公开分发 APK。不得脱离 App 单独再分发 SDK。最终用户仍需自行激活需要授权的功能。AStop-UI 的 Apache-2.0 许可适用于 UI 源码。
