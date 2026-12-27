# astop-core-dist

AStop core-sdk 的 Maven 仓库，经 GitHub Pages 提供。内容只由 `astop-core` 的发布流程（标签 `core-v*`）写入，不要手工修改。

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google(); mavenCentral()
        maven("https://zzaolv.github.io/astop-core-dist/maven/") {
            content { includeGroup("com.zeaolv.astop") }
        }
    }
}
// app/build.gradle.kts
dependencies {
    implementation("com.zeaolv.astop:core-sdk:<版本>")
}
```

每个文件都带 `.sha256` / `.sha512` 校验和；建议用 Gradle 依赖校验固定 AAR 的 SHA-256。

## 许可

core-sdk 是闭源二进制，使用条件见 `LICENSE`。AStop-UI 的 Apache-2.0 许可不适用于它。
