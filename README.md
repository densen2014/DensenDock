# DensenDock

**DensenDock 是《从零构建 MAUI 通用 H5 壳》的配套开源项目。** 它让已有的 H5 页面通过 JavaScript 调用扫码、设备信息、朗读、提醒和打印等原生能力。例如，销售页面可以接收 Android PDA 的扫码输入，再通过网络打印机输出小票。具体能力取决于平台和设备。

你可以跟着教程逐章学习，也可以安装免费的 Android APK 体验完整示例。项目的下一步是把应用免费发布到 Google Play 和 App Store，长期目标是提供可嵌入其他 .NET MAUI 应用的 SDK 和可选的企业服务。

[下载最新版 Android APK](https://github.com/densen2014/DensenDock/releases/latest/download/DensenDock.apk) · [全部版本](https://github.com/densen2014/DensenDock/releases) · [博客园专栏《从零构建 MAUI 通用 H5 壳》](https://www.cnblogs.com/densen2014/collections/45894) · [仓库内课程总序](docs/blog/00-foreword.md) · [功能与网页对接指南](docs/integration-guide.md)

## 当前进度（2026-12-29）

**第 1 至 16 章和发布准备工作已全部合入 `main`。** 想运行完整示例或继续开发，直接使用主线即可。

| 模块 | 当前状态 |
| --- | --- |
| H5 与设备对接 | [网页 SDK](web/shell-sdk) 和[内置演示](web/demo)已集成。可按平台体验扫码、朗读、提醒及网络和蓝牙打印。 |
| 综合销售演示 | [第 16 章](docs/blog/16-device-extensions.md)串起扫码录入、商品、标签和小票流程。 |
| 启动体验 | 已保存的远程首页直接显示。等待满 20 秒才出现设置入口，网页继续加载。导航结束后恢复折叠工具栏。 |
| 构建与验证 | 支持商店版和课程版。核心库与网页测试通过，首个签名 APK [v1.0.0](https://github.com/densen2014/DensenDock/releases/tag/v1.0.0) 已在 GitHub Releases 发布。 |

**下一步**是验证真机冷启动和慢网恢复，按设备型号测试 PDA 扫码与打印，并完成原生桥来源限制和商店身份配置。目前尚未提交商店审核。

**安全提示**：原生桥当前不限制网页来源。请只加载可信内容并优先使用 HTTPS，避免不可信页面或跨站脚本调用设备能力。

## 发展路线

[跟踪进度与参与讨论 · Issue #17](https://github.com/densen2014/DensenDock/issues/17)

### 1. 开源教程与示例（已发布，持续维护）

保留各章的代码快照，让读者能对照文章复现当时的实现。`main` 提供完整应用、网页 SDK 和综合销售演示。后续会补充扫码与打印的实操步骤，并标明教程与主线的差异。

### 2. 免费应用上架（下一阶段）

优先为原生桥增加可信来源限制和按能力授权，完善隐私说明。用真机验证首页配置、扫码、慢网恢复和打印，公布设备兼容清单。完成这些准备后，计划在 Google Play 和 App Store 免费提供应用，并配套在线演示和网页接入示例。

### 3. 可嵌入的 MAUI SDK 与商业扩展（长期规划）

目标是让开发者在现有 MAUI 项目中引用 NuGet 包，就能嵌入 H5 页面并调用所需的设备能力。先用独立示例应用验证接入和升级流程，再确定包的边界与版本策略。以下包名为暂定方案，尚未发布。

| 拟议组件 | 用途 |
| --- | --- |
| `DensenDock.Core` | 共享协议、配置与权限模型 |
| `DensenDock.Maui` | 可嵌入的 H5 容器和导航控件 |
| `DensenDock.Bridge` | JavaScript 与原生代码通信、来源校验和授权 |
| `DensenDock.Scanner` | 相机扫码、键盘式扫码枪和 PDA 适配 |
| `DensenDock.Printing` | ESC/POS、网络及蓝牙打印 |
| `DensenDock.Enterprise` | 可选的企业设备管理与集中配置 |

#### 开源与商业服务

基础容器、网页 SDK、通用扫码和打印能力计划继续开源。企业品牌定制、专用工业设备适配、远程管理和长期技术支持是可选的商业方向。现有代码的[开源许可](#许可证)保持不变。

## 获取代码

已有本地仓库时，先保存自己的修改，再更新主线。

```powershell
git switch main
git pull --ff-only origin main
```

跟着博客逐章学习时，可切换到 `course/v2/chapter-01` 至 `course/v2/chapter-16` 对应的历史版本。例如，查看第 13 章的网页 SDK 和设备桥集成后，再回到主线。

```powershell
git fetch origin
git switch --detach origin/course/v2/chapter-13
# 查看示例后返回主线
git switch main
```

原工程的完整开发快照保存在 [MauiH5Shell 归档](https://github.com/densen2014/MauiH5Shell/tree/archive/pre-course-20261209)。

## 构建

项目目标为 .NET 11。`global.json` 选择 .NET 11.0.100 或更新的 .NET 11 功能区段；
不会自动选择 .NET 12。构建 MAUI 应用还需要所选 SDK 的对应 MAUI 工作负载，
以及目标平台的开发工具。iOS 和 Mac Catalyst 的本机编译需要 macOS 和 Xcode。
Android 编译目标为 API 37，最低运行版本为 API 24；iOS 最低运行版本为 15.0，
Mac Catalyst 最低运行版本为 17.0。
Apple 平台应使用与所安装的 .NET Apple 工作负载匹配的 Xcode；目前验证到的
27.2.11039 工作负载需要 Xcode 27.2。商店要求和验证范围见[第二篇](docs/blog/02-create-maui-project.md)。

```powershell
dotnet workload restore .\src\MauiH5Shell.App\MauiH5Shell.App.csproj
dotnet build .\src\MauiH5Shell.App\MauiH5Shell.App.csproj -f net11.0-windows10.0.19041.0
dotnet build .\src\MauiH5Shell.App\MauiH5Shell.App.csproj -f net11.0-android37.0
dotnet test .\tests\MauiH5Shell.Core.Tests\MauiH5Shell.Core.Tests.csproj
node --test .\web\shell-sdk\shell-sdk.test.mjs
node --test .\web\demo\pos-model.test.mjs
node --test .\samples\demo-site\server.test.mjs
```

本机预览网页可运行 `node .\samples\demo-site\server.mjs`，然后打开
`http://127.0.0.1:8080/demo/index.html`；按 Ctrl+C 停止。该服务器仅用于本机开发，
不是生产服务；其他设备的 `127.0.0.1` 指向设备自身，无法通过它访问开发机。

默认构建商店版 `DensenDock`（`es.densen.densendock`）；增加 `-p:AppVariant=Course` 构建课程版 `DensenDock Course`（`es.densen.densendock.course`）。两版的构建和安装身份说明见[对接指南](docs/integration-guide.md#应用版本与构建)。GitHub Releases 的 Android APK 使用独立签名。Windows 商店身份尚未配置，商店发布尚未提交。

## 发布 Android APK

从仓库右侧的 [Releases](https://github.com/densen2014/DensenDock/releases) 下载 `DensenDock.apk`，支持 Android 7.0 及以上。可用同一版本的 `DensenDock.apk.sha256` 核对下载文件。

维护者在 [Actions → Publish DensenDock APK](https://github.com/densen2014/DensenDock/actions/workflows/publish-apk.yml) 选择 **Run workflow**，使用 `main` 分支并输入递增的三段版本号（例如 `1.0.1`，不带 `v`）。工作流运行核心库和网页测试，构建默认的 Store 版，用运行编号作为 Android 版本码。签名校验通过后，工作流创建对应的 Git 标签和 Release，上传 APK 和校验文件，再回读验证。此操作不提交 Google Play。

签名任务使用 `android-release` 环境的 `ANDROID_KEYSTORE_BASE64` 和 `ANDROID_STORE_PASSWORD`，密钥别名为 `densendock`。后续更新须保留同一签名密钥，密钥和密码均不得提交到仓库。

## 许可证

本项目采用 [MIT](LICENSE-MIT) 或 [Apache-2.0](LICENSE-APACHE) 双许可（`MIT OR Apache-2.0`），可任选其一；商业使用免费且无需申请。请遵守所选许可证并单独核查第三方依赖许可。
