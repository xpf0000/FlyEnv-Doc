---
layout: doc
titleTemplate: false
title: "frp 服务端（frps）插件与管理面板 | FlyEnv"
description: "在 FlyEnv 中运行 frp 服务端，让同事访问路由器后面的本地预览站点，或在开发机上接收并调试测试 webhook。"
---

# FlyEnv 中的 frp 服务端（frps）

**frp 服务端**为外部用户和服务提供一个可以访问你内网应用的地址。把它运行在对方能访问的机器上，例如有公网 IP 的 VPS。开发机上的 [frp 客户端](/zh/features/frpc)会主动连接服务端。外部请求通过这条连接转发到本地应用，开发机可以继续放在路由器后面。

## 什么时候需要 frp 服务端？

- **把本地预览站点分享给同事。** 假设站点运行在笔记本的 `localhost:3000`。将预览域名解析到 VPS，再在 frpc 中把这个域名映射到本地站点。只要站点和隧道都在运行，同事就能通过浏览器打开这个域名，查看你的最新改动。
- **在本地调试时接收测试 webhook。** webhook 提供方需要一个能访问的回调地址。给它一个通过 frps 转发的 HTTPS 域名和回调路径，请求就能到达本地处理程序，方便你查看请求内容或设置断点。

如果接收外部请求的主机由你管理，就在那台主机上安装服务端插件。如果团队已有 frp 服务端，向管理员获取连接信息，在开发机上安装 **frp Client** 即可。想先在本地试用，也可以在同一台电脑上运行两个插件。

## 安装并启动服务端

1. 在 macOS、Windows 或 Linux 上，从[设置 → 插件市场](/zh/features/plugin-market)安装 **frp Server**，然后打开 **网络隧道 → frp Server**。
2. 在 **版本管理** 中安装适用于当前平台的 frps 版本。打开 **配置文件**，查看自动生成的 `frps.toml`。
3. 在 **服务** 页启动已安装的版本。打开 **日志** 可以查看服务端消息。

[![FlyEnv 的 frps 版本管理页，列出已安装的版本和其他可安装的版本](https://oss.macphpstudy.com/image/features/plugin/frps-versions.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-versions.webp)

## 配置客户端连接和应用流量的监听端口

新生成的配置监听 `127.0.0.1:7000`，并包含随机生成的 `auth.token`。在同一台电脑上测试时，把该地址、端口和令牌填入 frpc。如果客户端在另一台机器上，将 `bindAddr` 设为客户端可达的网络接口地址，并在客户端的 `serverAddr` 中填写这个地址。

客户端连接和应用请求使用不同的端口。例如，要按域名将请求转发到本地网站，在服务端配置中启用 `vhostHTTPPort` 或 `vhostHTTPSPort`，再将域名添加到客户端对应的 HTTP 或 HTTPS 代理规则。TCPMUX 通过 `tcpmuxHTTPConnectPort` 接收 HTTP CONNECT 流量。

下图使用 `17000` 接收客户端连接，`18080` 接收 HTTP 请求，`17500` 提供管理面板。

[![FlyEnv 的 frps 配置文件分别设置了客户端连接、HTTP 代理和本地管理面板的监听端口](https://oss.macphpstudy.com/image/features/plugin/frps-config.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-config.webp)

## 打开管理面板

frps 启动后，点击 **服务** 页中文件夹图标旁的绿色面板按钮。FlyEnv 会打开配置文件中 `webServer` 指定的地址。新配置默认使用 `http://127.0.0.1:7500`，用户名为 `admin`，登录密码保存在自动生成的 `webServer.password` 中。frpc 连接服务端时使用另一项凭据 `auth.token`。

[![FlyEnv 的 frps 服务页显示正在运行的版本，工具栏上有绿色管理面板按钮](https://oss.macphpstudy.com/image/features/plugin/frps-service.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-service.webp)

如果为管理面板配置了 TLS 证书和私钥，该按钮会打开 HTTPS 地址。客户端和服务端的流量转发原理可参阅 [frp 官方概念文档](https://gofrp.org/zh-cn/docs/concepts/)。

## 查看传入连接

打开 **日志**，可以查看 frps 正在监听的地址，以及客户端注册代理的时间。下图中，服务端接受了本机客户端的连接，为 HTTP 流量注册了 `preview-site`，并为名为 `preview-port` 的 TCP 规则打开了 `18300` 端口。

[![FlyEnv 的 frps 日志，显示监听地址、客户端登录记录以及 HTTP 和 TCP 预览规则](https://oss.macphpstudy.com/image/features/plugin/frps-log.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-log.webp)
