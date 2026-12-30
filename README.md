# FRP 控制台

本仓库仅用于分发编译好的程序、发布通知和更新检查。支持 Windows x64、Linux amd64、Linux arm64 和 Docker amd64。由 [laofanyun](https://github.com/laofanyun) 维护。

请到 [Releases](https://github.com/laofanyun/frp-console-releases/releases) 查看实际发布的安装包。只有发行附件里标注平台名称的压缩包可以直接安装。GitHub 自动生成的仓库快照仅包含发布说明和版本信息。

## 使用方法

- Windows 解压整个目录，双击「启动控制台.cmd」。
- Linux 解压对应架构的压缩包，在解压目录运行 `./frp-console`。
- Docker 请使用 Linux amd64 离线包并按包内 README 启动。

默认管理地址是 [本机控制台](http://127.0.0.1:7460/)。首次启动需在本机设置管理员密码，最短 8 位。先在「新手指南」中体验真实的本机转发。更新前请停止服务并备份完整的数据与内核目录。

「关于与更新」检查本控制台版本，「内核中心」单独检查 [FRP 官方内核](https://github.com/fatedier/frp/releases)。[反馈问题](https://github.com/laofanyun/frp-console-releases/issues) 前请移除密码、令牌、私有配置和个人信息。
