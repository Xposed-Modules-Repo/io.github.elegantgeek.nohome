# NoHome

让第三方桌面（launcher）在自己的进程里认为**自己就是系统默认桌面**，从此不再弹「设为默认桌面」「欢迎回来，请选择主屏幕应用」这类提示。

不写死包名，不碰 `system_server`，不修改系统真实默认桌面——按 Home 仍然打开你系统里真正设置的那个桌面。

> 典型场景：你用 Niagara / Lawnchair / Nova 当日常桌面，但系统每次回桌面都弹一次默认应用选择框；而系统设置里真正被设为默认的又是另一个桌面，来回切很烦。

## 特性

- **通用**：一个模块覆盖所有桌面，运行时用当前进程包名自检，不维护包名白名单。
- **只影响桌面**：进程内找不到自己的 HOME Activity 就直接 no-op，普通 App 即使被误勾选也不会被伪造。
- **覆盖多条默认桌面判定路径**：`RoleManager` 角色查询、`ApplicationPackageManager` 的 `resolve*` / `queryIntentActivities*` / `getHomeActivities`，含 API 33+ 的 `ResolveInfoFlags` 重载与 `*AsUser` 变体。
- **LSPosed 推荐作用域**：Manifest 声明 `xposedscope` 指向资源数组，内置主流桌面（含 AOSP / Pixel / 各 ROM / 第三方）包名，LSPosed 会置顶标「Recommended」。内置 84 个包名。
- **小**：R8 压缩 + v1 签名，APK 约 10.5 KB。

## 安装与用法（LSPosed / root）

1. 下载并安装 `nohome-1.0.3.apk`（见 Releases）。
2. 在 LSPosed 里启用模块。作用域里勾选要伪装的桌面——已内置主流桌面的推荐勾选，选你的桌面即可，多桌面可多选。
3. 强制停止该桌面，再重新打开。

这是 legacy 模块（`assets/xposed_init` + `xposedminversion=82`），没有 `staticScope`：作用域由你选，模块只在你选中的进程里加载，再用运行时自检确认「这个进程真的是桌面」才动手。

### 免 root（LSPatch）

也可通过 LSPatch 给目标桌面 APK 打补丁加载模块。**补丁包签名变了，必须先卸载原桌面再装，会清掉该桌面的布局和图标排列，先备份。** 每个目标桌面要单独打补丁，没有一个免 root 包能同时覆盖多个桌面。

## 推荐作用域

内置 84 个包名：AOSP / 类原生 5、国产 ROM 19（小米/POCO、华为、荣耀、OPPO、一加、realme、vivo/iQOO、魅族、中兴/努比亚、传音、联想、TCL、金立、锤子）、海外厂商 7（三星、索尼、LG、华硕、Nothing、摩托罗拉、诺基亚）、第三方桌面 53（Nova、Niagara、Lawnchair、Smart、Kvaesitso、Neo、Total、Apex、ADW、Evie、KISS、AIO、Microsoft、GO、TSF、Solo、APUS、Holo、Atom、CM、Next、Ratio、Before、Stario、Hyperion、Action、Pear、Yandex、Shade、OpenLauncher 等）。

推荐项在作用域列表里置顶并标「Recommended」；如果你**从未保存过**这个模块的作用域，会预填进待勾选列表；保存过就只高亮，不会覆盖你的选择。

## 兼容性

- 最低 Android 8.0（API 26）；`targetSdk 29`、v1-only 签名（为最小体积做的取舍，不影响 LSPosed / LSPatch 加载；不适合上 Google Play）。
- 已在 OnePlus 13 / Android 17 / LSPosed 2.2.2 上验证模块加载与桌面识别；不同 OEM、不同桌面可能走私有判定路径，弹窗还在就带日志反馈。
- 隐藏 API（`getHomeActivities`、`*AsUser`）在部分 ROM 上可能装不上 Hook，日志里会有 `hook ... failed`，主路径（`resolveActivity` / `queryIntentActivities`）不受影响。

## 校验

- APK 10,737 B，versionCode 4 / versionName 1.0.3，v1 签名、zipalign、非 debuggable、无权限、无导出组件、无 native 代码。
- SHA-256：`ce91cb12bdeb7970ed6deba93cec06ab04a4ca8d2ac1bd4b82af8e6ac47f9891`
- 连续两次构建哈希一致；构建可复现（固定时间戳、R8 压缩，同输入同 SHA-256）。

## 安全

- 不申请权限、不联网、没有导出组件、没有 native 代码。
- 不进入 `system_server`，只在自己被加载的进程里改包管理器返回值。

## 声明

`stubs/` 下的 Xposed API 声明来自 Xposed / LSPosed 项目，遵循 Apache-2.0。模块本身仅供个人在自有设备上使用；伪造默认桌面状态可能违反某些桌面或 ROM 的使用条款，请自行判断。
