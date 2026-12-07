---
layout: doc
titleTemplate: false
title: "frp 客户端（frpc）插件：通过隧道访问本地服务 | FlyEnv"
description: "使用 FlyEnv 将本地服务连接到 frp 服务端，管理 frpc 代理规则，切换 TOML 配置文件，并通过日志确认连接状态。"
---

# FlyEnv 中的 frp 客户端（frpc）

在能访问本地服务的机器上运行 **frp 客户端**。例如，预览站点运行在你的笔记本电脑上，frpc 就可以连接到 frp 服务端，把发往预览域名的请求转到笔记本上的 Web 端口。如果已有可用的 frp 服务端，笔记本上只需安装客户端插件。

## 连接到服务端

在 macOS、Windows 或 Linux 上，从[设置 → 插件市场](/zh/features/plugin-market)安装 **frp Client**，然后在侧边栏的 **网络隧道** 下打开它。

[![FlyEnv 插件市场分别列出 frp 客户端和 frp 服务端的安装卡片](https://oss.macphpstudy.com/image/features/plugin/frp-market.webp)](https://oss.macphpstudy.com/image/features/plugin/frp-market.webp)

在 **版本管理** 中安装需要的 frpc 版本。版本旁的对勾表示已经安装。

[![FlyEnv 的 frpc 版本管理页，0.72.0 已安装，下方列出其他可用版本](https://oss.macphpstudy.com/image/features/plugin/frpc-en-versions.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-versions.webp)

打开 **配置文件**，将 `serverAddr` 和 `serverPort` 设为 [frp 服务端](/zh/features/frps)的地址和端口。如果使用令牌认证，填入服务端的 `auth.token` 并保存。下图中的客户端连接到本机的 `17000` 端口。

[![FlyEnv 中打开的 local-preview.toml，包含服务端地址、令牌占位符和代理规则](https://oss.macphpstudy.com/image/features/plugin/frpc-en-config.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-config.webp)

在 **服务** 页启动已安装的版本。

[![FlyEnv 的 frpc 服务页显示 0.72.0 正在运行](https://oss.macphpstudy.com/image/features/plugin/frpc-en-service.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-service.webp)

## 选择本地服务的访问方式

打开 **代理**，点击 **添加代理**，为规则命名，再填入本地服务监听的地址和端口。代理类型决定访问者通过服务端的哪个入口连接。

[![FlyEnv 的 frpc 代理列表，一个 HTTP 域名和一个 TCP 端口指向同一本地站点](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxies.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxies.webp)

| 代理类型 | 配置方法 |
| --- | --- |
| TCP 或 UDP | 指定服务端的远程端口，访问该端口的流量会转发到本地端口。 |
| HTTP 或 HTTPS | 填写一个或多个域名。服务端在共享的 HTTP 或 HTTPS 端口上接收请求，再按域名转发。如果要通过 HTTPS 访问本地 HTTP 服务，可在表单中为 `https2http` 客户端插件填写证书和私钥。 |
| TCPMUX | 填写 HTTP CONNECT 客户端使用的域名。服务端通过共享的 `tcpmuxHTTPConnectPort` 接收连接，再按域名转发。 |

下图的 HTTP 规则将发往 `preview.example.test` 的请求转发到本地站点 `127.0.0.1:18401`。

[![FlyEnv 的 frpc 代理编辑窗口，已选中 HTTP 类型并填写本地地址、端口和预览域名](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxy-editor.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxy-editor.webp)

## 切换配置文件

在 **配置列表** 中，可以为不同的服务端或项目分别保存 TOML 文件。代理列表显示当前启动配置中的规则。你可以随时编辑其他文件，准备切换时，选中目标文件并点击 **设为启动**。

[![FlyEnv 的 frpc 配置列表，local-preview.toml 已设为启动配置，另有一份 team-preview.toml](https://oss.macphpstudy.com/image/features/plugin/frpc-en-profiles.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-profiles.webp)

如果需要使用表单中未列出的代理类型或客户端插件，可以直接编辑 TOML。如果文件已被其他编辑器修改，FlyEnv 会在保存时提示冲突。在 frpc 运行期间修改当前启动配置或其中的代理规则，FlyEnv 会尝试重启客户端，并在重启失败时显示错误。

## 确认客户端连接成功

打开 **日志**，查找 `login to server success`。代理注册成功后，会输出 `start proxy success` 和对应的规则名称。下图中的 `preview-site` 和 `preview-port` 均已启动。

[![FlyEnv 的 frpc 日志，显示已成功登录服务端并启动两条预览代理规则](https://oss.macphpstudy.com/image/features/plugin/frpc-en-log.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-log.webp)
