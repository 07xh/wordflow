<div align="center">
  <h1>词序 · WordFlow</h1>
  <p><strong>离线优先、无联网权限的 Android 通知栏背词应用</strong></p>
  <p>
    <a href="SIGNING_SETUP.md">固定签名说明</a> ·
    <a href="SOURCE_LAYOUT.md">源码结构</a> ·
    <a href="https://github.com/07xh/wordflow/actions/workflows/build.yml">构建产物</a> ·
    <a href="https://github.com/07xh/wordflow/issues">问题反馈</a>
  </p>
  <p>
    <a href="https://github.com/07xh/wordflow/actions/workflows/build.yml">
      <img src="https://github.com/07xh/wordflow/actions/workflows/build.yml/badge.svg" alt="WordFlow Android APK" />
    </a>
    <img src="https://img.shields.io/badge/Version-0.5.3-6d54d8.svg" alt="Version: 0.5.3" />
    <img src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026--35)-3ddc84.svg" alt="Android: API 26-35" />
    <img src="https://img.shields.io/badge/Java-17-ed8b00.svg" alt="Java: 17" />
    <img src="https://img.shields.io/badge/Network-Offline%20Only-2ea44f.svg" alt="Offline Only" />
  </p>
</div>

---

## 项目简介

**词序（WordFlow）** 是一款自用、离线优先的 Android 通知背词应用（`dev.wordflow.app`，当前版本 `v0.5.3`）。应用采用纯原生 Android Java 实现，不依赖云端账号、不申请联网权限，通过前台服务与通知栏快捷操作在日常使用中轻量复习词汇。

> 本项目通过独立实现复现 FluidWords 的可观察行为，不包含其 APK 的原始代码或资源。

---

## 核心特性

- **本地 SQLite 词库管理**：支持词条的添加、修改、搜索与删除，支持 **TXT / CSV 导入**与 **CSV 导出**（内置 `sample_words.txt` 示例词表）。
- **通知栏交互背词**：前台服务驱动通知卡片，提供**不会 / 记住 / 下一词**三个快捷操作，内置旧通知令牌保护（`CardActionGuard`）防止过期点击误操作。
- **灵活轮换与展示模式**：
  - 排程策略：顺序、随机、难词优先，支持 **10–300 秒** 轮换间隔。
  - 展示模式：英文、中文、英中同时、先英文后显示中文四种模式，首页可直接查看当前词条与快速切换。
  - 复习算法：内置简化间隔复习（`WordReview`），**不宣称实现 FSRS**。
- **完整 JSON 备份与高可靠恢复（v0.5.0–v0.5.3）**：
  - 支持包含词条、学习记录、复习排程与偏好设置的完整 JSON 备份 / 恢复，带 **SHA-256 完整性校验**（向下兼容 v0.5.0 无校验码旧备份）。
  - 选中备份文件后先展示词条与进度统计，经二次明确确认后才执行覆盖；覆盖前在应用本机私有目录自动生成原始数据的原子安全副本，支持撤销上一次恢复。
  - 恢复前写入独立原子待处理日志（`RestoreCoordinator` / `RestoreSafetyStore`），待 SQLite 数据与 `SharedPreferences` 均写入成功后才清理日志；若中途遭遇进程终止或断电，下次启动将优先执行自动回滚，未完成回滚前锁定正常界面以防止混合状态写入。
  - 恢复期间拦截开始学习与重复恢复操作，降低并发误写风险。

---

## 技术架构与目录结构

```mermaid
flowchart LR
    UI["MainActivity<br/>(词库管理 / 备份恢复 / 首页)"]
    SVC["WordService<br/>(前台服务 · 通知卡片轮换)"]
    GUARD["CardActionGuard &<br/>CardPresentation"]
    REV["WordReview<br/>(简化间隔复习)"]
    DB["WordStore (SQLite) &<br/>WordPrefs (SharedPreferences)"]
    REC["WordBackup &<br/>RestoreCoordinator / SafetyStore"]

    UI <--> DB
    UI <--> SVC
    UI <--> REC
    SVC --> GUARD
    SVC --> REV
    SVC <--> DB
    REC <-->|"原子事务 + 回滚日志"| DB
```

```text
wordflow/
├── app/
│   ├── build.gradle                            # Android 应用配置（minSdk 26 / targetSdk 35 / Java 17）
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml             # 仅声明通知与前台服务权限，禁用自动云备份
│       │   ├── assets/sample_words.txt         # 示例词库
│       │   ├── java/dev/wordflow/app/          # 核心源码（MainActivity/WordService/WordStore/WordBackup/RestoreCoordinator 等）
│       │   └── res/                            # 图标与样式资源
│       └── test/java/dev/wordflow/app/         # JUnit + Robolectric 单元测试与数据库/中断恢复集成测试
├── scripts/
│   ├── verify_source.sh                        # 源码检查与 CLI 离线测试入口
│   ├── test_parser.sh                          # 解析器测试脚本
│   └── *CliTest.java / SyntaxCheck.java        # 轻量离线自检程序
├── .github/workflows/build.yml                 # CI 检查、测试、Debug APK 与可选固定签名 Release 构建
├── SIGNING_CERT_SHA256.txt                     # 长期固定签名证书 SHA-256 指纹（不含私钥）
├── SIGNING_SETUP.md                            # 固定签名 Secret 配置与迁移说明
├── SOURCE_LAYOUT.md                            # 源码目录说明
├── build.gradle / settings.gradle / gradle.properties
└── README.md
```

---

## 快速开始与构建

### 环境要求

- **JDK**：17（Temurin）
- **Gradle**：8.9
- **Android SDK**：`platforms;android-35` 与 `build-tools;35.0.0`（支持 Android 8.0+ / `minSdk 26`）

### 本地检查、测试与打包

```bash
# 1. 执行源码检查与离线脚本测试
bash scripts/verify_source.sh

# 2. 运行 JUnit / Robolectric 单元测试并构建 Debug APK
gradle --no-daemon --stacktrace :app:testDebugUnitTest :app:assembleDebug
```

构建产物位于 `app/build/outputs/apk/debug/app-debug.apk`。

> 测试覆盖说明：CI 中使用 Robolectric 对真实 `SQLiteOpenHelper`、原子安全副本、导入中途失败事务回滚、全量导出完整性以及进程中断恢复流程进行验证。

### CI 自动构建与固定签名

- 推送至 `main` 或发起 PR 时，[`.github/workflows/build.yml`](.github/workflows/build.yml) 会自动执行源码检查、单元测试并上传 `WordFlow-debug-apk`。
- 如需生成可长期覆盖升级的固定签名 Release APK，需在仓库 Actions Secrets 中配置 `WORDFLOW_SIGNING_BUNDLE`；CI 会校验签名证书 SHA-256 与 [`SIGNING_CERT_SHA256.txt`](SIGNING_CERT_SHA256.txt) 一致后才发布产物。详见 [`SIGNING_SETUP.md`](SIGNING_SETUP.md)。

---

## 隐私、安全与使用注意事项

- **完全离线**：`AndroidManifest.xml` 仅申请 `POST_NOTIFICATIONS`、`FOREGROUND_SERVICE` 与 `FOREGROUND_SERVICE_SPECIAL_USE`，无 `INTERNET` 权限，且配置 `android:allowBackup="false"`，所有词库与学习记录仅留存本机。
- **数据备份提醒**：
  - 恢复时的本地安全副本仅保存在应用私有存储空间中，**卸载应用会随之丢失**；请定期导出完整 JSON 备份并保存到可靠位置。
  - CSV 导出仅包含词条本身，不包含复习历史；升级或跨签名迁移前请使用 JSON 完整备份。
  - 未配置固定签名 Secret 时，不同次 CI 构建出的 Debug APK 签名可能不同，无法直接覆盖升级。
- **真机验收边界**：当前 Robolectric 测试运行在 JVM 模拟环境中，尚未完成 Android 16 真机完整适配验收及低电量/强制停止实机验证；Android 官方 Live Updates 与 OPPO / 星河岛尚未接入，普通通知不保证上岛。

---

## 相关文档

- [`SIGNING_SETUP.md`](SIGNING_SETUP.md) — 长期固定签名 Secret 配置、证书校验与旧版迁移注意事项
- [`SOURCE_LAYOUT.md`](SOURCE_LAYOUT.md) — 源码目录结构说明
- [`SIGNING_CERT_SHA256.txt`](SIGNING_CERT_SHA256.txt) — 固定签名公钥证书 SHA-256 指纹
- [`.github/workflows/build.yml`](.github/workflows/build.yml) — GitHub Actions 测试与 APK 构建工作流
