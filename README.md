# FRP 控制台

用一个中文网页管理 FRP 服务端、客户端和隧道。比如，家里的电脑上有一个文档站，你可以在控制台里选择这台电脑、填写端口、开启转发，再从浏览器查看连接状态。常用设置通过表单和开关完成，不用手写配置文件。

**[下载最新版](https://github.com/laofanyun/frp-console-releases/releases/latest)**　·　[查看 16 张界面截图](screenshots/README.md)　·　[反馈问题](https://github.com/laofanyun/frp-console-releases/issues)　·　[开发者 laofanyun](https://github.com/laofanyun)

![FRP 控制台运行概览，显示一台设备、服务端、客户端和三条运行中的隧道](screenshots/overview.png)

*图为 v1.2.2 的本机演示。三条隧道分别转发到示例文档站、相册和测试网站，右侧开关可以单独停止转发并保留配置。*

## 下载与启动

| 运行环境 | 成品下载 | 启动方式 |
| --- | --- | --- |
| Windows 64 位 | [下载 ZIP](https://github.com/laofanyun/frp-console-releases/releases/latest/download/FRP-Console-Windows-x64.zip) | 完整解压，双击 `启动控制台.cmd` |
| Linux x86-64 | [下载 amd64](https://github.com/laofanyun/frp-console-releases/releases/latest/download/FRP-Console-linux-amd64.tar.gz) | 解压后在程序目录运行 `./frp-console` |
| Linux ARM64 | [下载 arm64](https://github.com/laofanyun/frp-console-releases/releases/latest/download/FRP-Console-linux-arm64.tar.gz) | 适用于 ARM64 主机，解压后运行 `./frp-console` |
| Docker 离线版 | [下载 Linux amd64 镜像包](https://github.com/laofanyun/frp-console-releases/releases/latest/download/FRP-Console-Docker-amd64.zip) | 解压后按包内 README 导入并启动 |

可用 [SHA256SUMS.txt](https://github.com/laofanyun/frp-console-releases/releases/latest/download/SHA256SUMS.txt) 核对下载文件。GitHub 自动生成的 **Source code** 压缩包是说明仓库的快照，安装时请选择上表中的成品包。

在运行控制台的电脑上打开 [http://127.0.0.1:7460/](http://127.0.0.1:7460/)，首次使用时设置至少 8 位的管理员密码。这个地址用于管理，默认仅本机可用。

## 第一次使用，从哪开始？

| 你的情况 | 在控制台里怎么做 |
| --- | --- |
| 还没有网站，想先体验 | 打开 **新手指南 → 本机练习 → 一键体验**。看到「网页请求成功」就跑通了。程序会回收临时服务，不保存配置。 |
| 电脑上已有网站 | 还没有实例时，进入 **运行概览 → 本机快速创建**，填入已有服务端口。保存后，用同一台电脑访问映射端口。 |
| 有公网服务器，想从外面访问家里的服务 | 打开 **新手指南 → 连接两台设备**，按图解配对设备、关联服务端和客户端，再创建隧道。 |
| 已有可用的 FRP 服务端 | 添加客户端，在「关联服务端」选择「手动填写连接信息」，再按服务端提供的地址、端口和认证方式接入。 |

![新手指南解释服务端和客户端的分工，并显示一键体验成功](screenshots/guide.png)

### 服务端、客户端和隧道各做什么？

以访问家里的文档站为例。**服务端 frps** 运行在访客能够访问的服务器上。**客户端 frpc** 运行在家里能打开文档站的电脑或 NAS 上，主动连接服务端。**隧道** 决定访客的请求最终送到哪个应用。

| 示例端口 | 谁在用 | 填在哪里 |
| --- | --- | --- |
| `7000` | 客户端通过它连接服务端 | 服务端与客户端的「连接端口」 |
| `18080` | 访客通过它访问文档站 | TCP 隧道的「远程端口」 |
| `8080` | 电脑上原有的文档站 | 隧道的「本地端口」 |

演示图中的两端运行在同一台电脑上，所以使用 `127.0.0.1`。跨设备部署时，请按[双端接入图解](screenshots/pairing.png)填写客户端可达的服务端地址，并为远程管理准备受信任的 HTTPS 地址。服务端的端口限制不会改变系统防火墙或云安全组。只开放需要提供的服务，避免公开管理后台和私人文件。

## 常用功能

| 想做什么 | 可以用到的功能 |
| --- | --- |
| 管理不同设备 | 配对远端设备，集中查看服务端和客户端，按设备筛选、启停实例。 |
| 限制端口 | 允许指定的 TCP、UDP 单端口或范围，限制每个客户端可启用的端口映射数量。[查看设置](screenshots/server.png) |
| 创建和复制隧道 | 支持 TCP、UDP、HTTP、HTTPS、TCPMUX，以及配合私密访问端使用的 STCP、SUDP、XTCP。可按协议设置压缩、加密、限速、健康检查和负载均衡。 |
| 批量启停 | 在「隧道管理」按名称、设备或端口筛选，勾选后批量启用或停用。复制出的隧道默认停用，方便先检查映射目标。 |
| 排查连接问题 | 在「流量监控」查看托管服务端的连接数和收发流量。切换专家模式后，还能核对实际监听端口、运行日志和生效的限制。 |
| 迁移和恢复配置 | 预览并导入 TOML、YAML、JSON，新导入实例默认停用。支持脱敏导出和配置历史恢复。 |

![隧道管理中勾选三条转发规则，可以分别启停或批量操作](screenshots/tunnels.png)

<details>
<summary><strong>查看服务端端口限制和隧道配置</strong></summary>

示例允许使用 `18080–18089`，每个客户端最多启用 5 条 TCP 或 UDP 映射。「项目文档」使用其中的 `18080`，转发到本地网站的 `8080`。

![服务端设置单端口、允许范围和客户端配额](screenshots/server.png)

![配置项目文档的远程端口与本地端口](screenshots/tunnel.png)

</details>

<details>
<summary><strong>查看深色模式与流量监控</strong></summary>

![深色模式下的服务端和隧道流量统计](screenshots/traffic-dark.png)

</details>

### 手机浏览器预览

<p align="center">
  <img src="screenshots/mobile-overview.png" alt="手机布局的运行概览" width="31%">
  <img src="screenshots/mobile-guide.png" alt="手机布局的新手指南" width="31%">
  <img src="screenshots/mobile-tunnels.png" alt="手机布局的隧道管理" width="31%">
</p>

[查看完整截图与操作说明](screenshots/README.md) · [查看全部发行版](https://github.com/laofanyun/frp-console-releases/releases)

## 更新与反馈

- **控制台**　登录页或「关于与更新」可以检查新版本，无需登录 GitHub。发现新版后，下载对应平台的成品包。升级前请停机并备份数据和内核目录，先升级控制中心，再升级各设备代理。
- **FRP 内核**　到「内核中心」单独检查和管理 [fatedier/frp](https://github.com/fatedier/frp/releases) 的 frps 与 frpc 版本。
- **问题反馈**　提交 [Issue](https://github.com/laofanyun/frp-console-releases/issues) 时请附系统、版本和复现步骤，先移除密码、令牌、私人地址及完整配置。

本仓库由 [laofanyun](https://github.com/laofanyun) 维护，用于成品下载、使用说明和版本检查。
