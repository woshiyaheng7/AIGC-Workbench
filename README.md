# AIGC 工作台

Windows 桌面版 AIGC 工作台源码仓库。

## 当前源码导入方式

将发布源码 ZIP 上传到仓库根目录，文件名建议保持：
`AIGC工作台-4.14.0-Windows自动构建触发版源码.zip`

上传后，GitHub Actions 会在 Windows runner 上解压源码、安装依赖并尝试构建 NSIS 安装程序。

## 构建结果

在仓库的 **Actions** 页面查看 Windows Build 工作流。成功时会上传名为 `AIGC-Workbench-Windows-Installer` 的构建产物；失败时会保留构建日志。

注意：构建成功与否以 Actions 实际运行结果为准。