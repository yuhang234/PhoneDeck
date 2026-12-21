# 校园网 IP 直连构建（个人 fork 测试版）

本版本的「添加电脑 → 输入地址」优先通过 HTTPS/TCP 8766 获取电脑身份，不再要求 UDP 8767 或 mDNS 可用。请**同时**更新 Android APK 与 Windows 接收端；旧电脑接收端仍只能经 UDP 回退。IP 是电脑在校园网内的 IPv4 地址，不能填写校园网账号或网关地址。

## 安装

1. Windows 下载本 fork 对应的 `PhoneDeck-campus-ip-windows-x64.zip`，解压完整文件夹，管理员运行一次 `Enable-PhoneDeckLan.ps1`，启动 `PhoneDeck.ControlCenter.exe`。已有电脑端的身份数据目录请先保留，避免意外丢失原有配对。
2. Android 安装 `PhoneDeck-campus-ip-android.apk`。本 APK 使用个人 fork 独立签名，**无法覆盖**上游 beta.3 的调试签名 APK；若原手机已安装上游 APK，先卸载它，再安装本 APK。卸载会清空原配对记录。签名私钥仅保存在构建者本机，不在 Git 中。
3. 手机点「添加电脑 → 输入地址」，填写电脑的 IPv4 地址；核对手机与电脑显示的四位码一致后，在电脑点击「允许」。
4. 若依然失败，先检查电脑服务、防火墙规则和手机到电脑的 **TCP 8766** 可达性。校园网若启用终端隔离，输入 IP 与扫码都无法绕过，可改用 USB 或允许互访的网络。

## 构建与验证

- Android：`assembleRelease`、`lintDebug`、`testDebugUnitTest` 通过，46 项单元测试无失败。APK 包名 `com.codex.phonedeck`、versionCode 28，APK Signature Scheme v2 验证通过，证书 SHA-256：`8deb6a8dd9a716565297c4c74bb54d160fa2d044ad838ba996c60110dd2aab8a`。
- Windows：.NET 10 自包含 x64 接收端与托盘构建通过；181 项接收端测试通过。
- macOS：48 项接收端测试通过，但本次未制作 Mac 安装包。
- **未做校园网真实设备验收**；构建测试无法证明目标校园网允许 TCP 8766。Windows 可执行文件未进行代码签名。

下载文件 SHA-256：

```text
115efbdf3516bfa27b5f8ca96bad564ee45f389cce062c58085e1222ac0695d1  PhoneDeck-campus-ip-android.apk
2a1840e92ee4417433baacd18164d48a666e70fcf1ecf499f050420c16f8854a  PhoneDeck-campus-ip-windows-x64.zip
```
