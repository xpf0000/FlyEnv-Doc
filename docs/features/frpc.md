---
layout: doc
titleTemplate: false
title: 'frp Client (frpc) Plugin for Local Services | FlyEnv'
description: 'Connect a local service to an frp server with FlyEnv. Manage frpc proxy rules, switch between TOML profiles and inspect the client log.'
---

# frp Client (frpc) in FlyEnv

Use **frp Client** on a machine that can reach your local service. For example, if a preview site runs on your laptop, frpc connects to an frp server and forwards requests for the site's hostname back to the local web port. If you already have an frp server, the client is the only plugin you need on the laptop.

## Connect to your server

On macOS, Windows or Linux, open [Settings → Plugin Market](/features/plugin-market) and install **frp Client**. Open it under **Network Tunnel** in the sidebar.

[![FlyEnv Plugin Market showing separate cards for frp Client and frp Server](https://oss.macphpstudy.com/image/features/plugin/frp-market.webp)](https://oss.macphpstudy.com/image/features/plugin/frp-market.webp)

In **Version**, install the frpc release you want to run. The checkmark identifies an installed version.

[![FlyEnv frp Client Version tab showing frpc 0.72.0 installed and other available releases](https://oss.macphpstudy.com/image/features/plugin/frpc-en-versions.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-versions.webp)

In **Configuration**, set `serverAddr` and `serverPort` to the address and port of your [frp Server](/features/frps). For token authentication, enter the server's `auth.token` and save. The example below connects to a server on the same machine at port `17000`.

[![FlyEnv frp Client Configuration tab showing the server address, token placeholder and proxy rules in local-preview.toml](https://oss.macphpstudy.com/image/features/plugin/frpc-en-config.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-config.webp)

Start the installed version from **Service**.

[![FlyEnv frp Client Service tab showing version 0.72.0 running](https://oss.macphpstudy.com/image/features/plugin/frpc-en-service.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-service.webp)

## Choose how traffic reaches a local service

Open **Proxies** and select **Add proxy** to create a named rule. Enter the address and port where your local service listens. The proxy type determines what visitors connect to on the server.

[![FlyEnv frp Client proxy list showing an HTTP hostname and a TCP port mapped to the same local site](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxies.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxies.webp)

| Proxy type | What to set |
| --- | --- |
| TCP or UDP | Choose a remote port on the server to forward to the local port. |
| HTTP or HTTPS | Enter one or more hostnames. The server listens on its shared HTTP or HTTPS port and routes requests by hostname. For HTTPS in front of a local HTTP service, the form accepts a certificate and key for the `https2http` client plugin. |
| TCPMUX | Enter the hostname for an HTTP CONNECT client. The server uses its shared `tcpmuxHTTPConnectPort` to route the connection. |

In this HTTP rule, requests for `preview.example.test` go to the local site at `127.0.0.1:18401`.

[![FlyEnv frp Client proxy editor with the HTTP type, local address, port and preview hostname filled in](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxy-editor.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxy-editor.webp)

## Switch between configurations

Use **Profiles** to keep a separate TOML file for each server or project. The proxy list shows the rules in the active startup configuration. You can edit a different file at any time. When you are ready to switch, select **Use at startup** for that file.

[![FlyEnv frp Client configuration list showing local-preview.toml selected for startup and a separate team-preview.toml profile](https://oss.macphpstudy.com/image/features/plugin/frpc-en-profiles.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-profiles.webp)

Use the TOML editor for proxy types and client plugins beyond the form. If another editor changed the file on disk, FlyEnv flags the conflicting save. When you change the active configuration or one of its rules while frpc is running, FlyEnv attempts to restart the client and reports any restart error.

## Check the client connection

Open **Log** and look for `login to server success`. Each registered rule then reports `start proxy success` with its name. In this example both `preview-site` and `preview-port` started.

[![FlyEnv frp Client Log tab showing a successful server login and both preview proxies starting](https://oss.macphpstudy.com/image/features/plugin/frpc-en-log.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-log.webp)
