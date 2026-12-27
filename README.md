# astop-core-dist

AStop core-sdk 的 Maven 仓库，经 GitHub Pages 提供。

core-sdk 是一个 AAR，包含 AStop 的守护进程、LSPosed 探针、授权与扩展管理。接入后只需要写界面，就能做出自己的 AStop App，并可以公开分发，条件见 [许可](#许可)。完整示例见 [AStop-UI](https://github.com/zzaolv/AStop-UI)。

## 要求

| 项目 | 要求 |
|---|---|
| 设备 | Android 12 及以上，arm64-v8a，内核 5.10 及以上且支持 cgroup v2 freezer |
| 环境 | root（Magisk、KernelSU 或 APatch），支持 libxposed API 102 的 LSPosed |
| 构建 | `minSdk` 31 及以上，`compileSdk` 37.2 及以上，Kotlin 2.2 及以上 |

## 接入

### 1. 添加仓库与依赖

最新版本号见 [maven-metadata.xml](https://zzaolv.github.io/astop-core-dist/maven/com/zeaolv/astop/core-sdk/maven-metadata.xml) 的 `<latest>`，形如 `26.12.26+2aac4ac.4`，`+` 后面的部分也要写。请写固定版本，不要用 `+` 或 `latest.release` 之类的动态版本。

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://zzaolv.github.io/astop-core-dist/maven/") {
            content { includeGroup("com.zeaolv.astop") }
        }
    }
}
```

```kotlin
// app/build.gradle.kts
android {
    compileSdk { version = release(37) { minorApiLevel = 2 } }
    defaultConfig { minSdk = 31 }
}

dependencies {
    implementation("com.zeaolv.astop:core-sdk:<版本>")
    // 由 LSPosed 在运行时提供，只让 R8 认识这些类型，不打进 APK
    compileOnly("io.github.libxposed:api:102.0.0")
}
```

权限、`FileProvider`、LSPosed 模块声明和混淆规则都随 AAR 自动合并，不需要另外配置。装好的 App 本身就是 LSPosed 模块。

### 2. 初始化

在 `Application.onCreate` 最前面调用，并在清单的 `android:name` 登记这个类：

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        AStopCore.init(this)
    }
}
```

之后所有功能都从 `AStopCore.client` 取得。挂起函数可以在主线程调用。

没有 root 环境时，可以用假数据开发界面：

```kotlin
AStopCore.init(this, CoreOptions(client = FakeCoreClient(FakeScenario.Ready)))
```

### 3. 引导用户完成部署

观察 `client.setup.state`，按状态显示页面，用户点按钮后调用对应的方法：

| `SetupState` | 处理 |
|---|---|
| `CONNECTING` | 等待 |
| `NO_ROOT`、`ROOT_DENIED` | `requestRoot()` |
| `MODULE_MISSING`、`MODULE_OUTDATED` | `installModule()`，安装开机模块 |
| `MODULE_PENDING_REBOOT`、`DAEMON_STOPPED` | `deployDaemon()`，不必等重启 |
| `DAEMON_UPDATING` | 等待，或调用 `client.updates.applyDaemonUpdateNow()` 立即切换 |
| `LSPOSED_MISSING` | 提示安装 LSPosed 并启用本 App 的模块，再调用 `refresh()` |
| `SCOPE_MISSING` | `requestScope()` |
| `PROBE_PENDING_REBOOT` | 提示重启设备 |
| `CONTROLLER_OTHER` | 见 [与其他 AStop App 共存](#与其他-astop-app-共存) |
| `SECONDARY_USER`、`UNSUPPORTED` | 说明不支持：只能在主用户使用，或内核不满足要求 |
| `READY`、`DEGRADED` | 进入主界面；`DEGRADED` 缺少的能力见 `client.status.core` 的 `missingCapabilities` |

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

引导方法失败时抛 `CoreException.FailedPrecondition`，`reason` 是机器可读的原因，如 `module_install_failed`、`scope_denied`。识别不出 root 管理器时，原因是 `root_manager_ambiguous` 或 `root_manager_unknown`，让用户选择后调用 `chooseRootManager()`。

### 4. 激活授权

核心功能需要 AStop 授权，由最终用户自己激活。未授权时冻结引擎不运行，读取应用列表、修改配置等调用会抛 `CoreException.LicenseRequired`。

```kotlin
suspend fun activate(client: CoreClient, orderOrCode: String): String =
    when (val result = client.license.activate(orderOrCode)) {
        ActivationResult.Success -> "已激活"
        is ActivationResult.Rejected -> result.message ?: "激活被拒绝"
        is ActivationResult.OrderPending -> "订单待验证"
        ActivationResult.NetworkError -> "网络错误"
        else -> "需要进一步确认"
    }
```

当前授权状态见 `client.license.state`，试用用 `activateTrial()`，换机后找回用 `recover(force = true)`。

### 5. 读取状态与修改配置

```kotlin
suspend fun freezeApp(client: CoreClient, packageName: String) {
    try {
        // 列表按游标分页
        var cursor: String? = null
        do {
            val page = client.apps.list(AppFilter(includeSystem = false), cursor)
            page.items.forEach { println("${it.key.packageName} ${it.state}") }
            cursor = page.nextCursor
        } while (cursor != null)

        // 补丁里只写要改的字段
        client.apps.setConfig(
            AppKey(userId = 0, packageName = packageName),
            AppConfigPatch(mode = FreezeMode.FREEZE, networkWake = NetworkWake.KEEP_PUSH),
        )
    } catch (e: CoreException.LicenseRequired) {
        println("需要授权")
    } catch (e: CoreException.DaemonUnreachable) {
        println("守护进程未连接，回到引导页")
    }
}

// 实时数据，停止收集后自动退订
suspend fun watchOverview(client: CoreClient) {
    client.status.overview.collect { println("已冻结 ${it.frozenCount} 个应用") }
}
```

`CoreClient` 的其他入口：

| 入口 | 内容 |
|---|---|
| `freezer` | 冻结引擎的全局设置、OOM 规则、引擎状态 |
| `extensions` | 扩展的目录、安装、启停，以及官方扩展的专用接口 |
| `usage` | 使用时长统计 |
| `account`、`backup` | 云账号与云备份、本地备份 |
| `diagnostics` | 日志、健康检查、诊断包 |

错误都是 `CoreException` 的子类，请按类型处理，不要解析 `message`。日志默认只输出文案键，要显示自己的文案，在 `CoreOptions.logRenderer` 传入 `LogTextRenderer`。

## 发布你的 App

- 使用自己的 `applicationId`、应用名和签名。用官方包名 `com.zeaolv.astop` 会与官方 App 冲突，无法同时安装。
- core-sdk 只能放在 base 模块，守护进程要能从 `base.apk` 读到。
- 打包配置不要排除 `META-INF/xposed/`，否则 LSPosed 识别不到模块。
- 自己也要用 `FileProvider` 时，请声明一个子类，避免与 core-sdk 的同名组件合并冲突。
- 合并后的清单会包含 `INTERNET`、`POST_NOTIFICATIONS`、`REQUEST_INSTALL_PACKAGES`、`QUERY_ALL_PACKAGES` 权限。
- 官方在线更新只对官方 App 有效，`client.updates.isOfficialBuild` 为 `false` 时不要显示更新入口，安装包更新由你自己提供。

发布前可以用 AStop-UI 的 [check-apk.sh](https://github.com/zzaolv/AStop-UI/blob/main/tools/check-apk.sh) 检查安装包是否完整：

```bash
./check-apk.sh --require-daemon app-release.apk
```

## 升级 core-sdk

改版本号后重新发布 App 即可。用户更新 App 后，守护进程会在息屏时自动切换到新版；探针有变化时需要重启设备，此时引导状态为 `PROBE_PENDING_REBOOT`，或在 `client.status.core` 的 `probes` 里显示。

## 与其他 AStop App 共存

一台设备同一时间只由一个 App 控制守护进程。已有另一个 App（包括官方 App）时，状态为 `CONTROLLER_OTHER`。先征得用户同意，再调用 `client.setup.takeOverController()` 接管，原来的 App 随即失去控制权。

- 配置保存在各 App 自己的数据里，接管后不会带过来。需要保留时，先在原 App 导出备份，再用 `client.backup.import()` 导入。
- 请提示用户在 LSPosed 里停用另一个 App 的模块。
- 当前控制守护进程的 App 被卸载后，守护进程会自行清理，并移除开机模块。

## 校验

每个文件都带 `.sha256` / `.sha512` 校验和，建议用 Gradle 依赖校验固定 AAR 的 SHA-256。

`maven/` 只由 `astop-core` 的发布流程（标签 `core-v*`）写入，不要手工修改。

## 许可

core-sdk 是闭源二进制，不适用 AStop-UI 的 Apache-2.0 许可。可以免费打包进自己的 App 并公开分发，但不能单独再分发、修改或反编译 core-sdk，完整条款见 [LICENSE](LICENSE)。
