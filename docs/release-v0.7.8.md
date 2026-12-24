# 码克 v0.7.8

这一版修掉 macOS 上「双击 .md / .mh 文件，打开的不是目标文件」的问题。

## macOS 冷启动双击关联文件打开目标文件

- 现象：应用未运行时双击关联文件，码克冷启动后展示的是上次会话恢复出来的文件（或欢迎页），而不是双击的那个文件；应用已在运行时双击则正常。
- 根因：macOS 在应用启动完成（`applicationDidFinishLaunching`）之前就把「打开文件」的 Apple Event（`application:openURLs:`）送进进程，Tauri 的 `RunEvent::Opened` 因此早于 `RunEvent::Ready` / `setup` 到达。目标文件先进入待打开队列，随后 `setup` 登记启动参数（macOS 下 argv 为空）时用覆盖式写入把队列清空了，前端取件拿到空列表。
- 修复：待打开队列改为只追加不覆盖；`setup` 仅在命令行参数确实解析出文件时才登记。冷启动的 Apple Event 文件完整保留，前端挂载后立即打开并激活目标文件。
- Windows 的「打开方式」/ 单实例转发路径行为不变；新增冷启动时序的单元测试。

## 已知限制

- macOS 产物仍未做代码签名与公证，首次打开需右键「打开」绕过 Gatekeeper。
- 修复依据 macOS 启动时序与 Tauri / tao 源码并在 Rust 侧补了单测；开发机为 Windows，macOS 实机双击链路待升级后实测确认。
