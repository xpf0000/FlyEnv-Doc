---
layout: doc
titleTemplate: false
title: 'frp Server (frps) Plugin and Dashboard | FlyEnv'
description: 'Use frp Server in FlyEnv to share a local preview or receive test webhooks when your development machine is behind a router.'
---

# frp Server (frps) in FlyEnv

**frp Server** gives people and external services an address they can use to reach an app running on your private network. Run it on a machine they can reach, such as a VPS with a public IP address. On your development machine, [frp Client](/features/frpc) opens an outbound connection to that server. The server forwards incoming requests through this connection, so your development machine can stay behind its router.

## When would I use an frp server?

- **Share a local preview with a teammate.** Your site runs at `localhost:3000` on your laptop. Point a preview hostname at your VPS and map that hostname to the local site in frpc. Your teammate can open the hostname in a browser and see your latest changes while the site and tunnel are running.
- **Receive a test webhook while debugging locally.** A webhook provider needs a callback URL it can reach. Give it an HTTPS URL on a hostname routed through frps. The request reaches your local handler, where you can inspect the payload or pause at a breakpoint.

Install the server plugin when you manage the host that receives those requests. If your team already runs an frp server, ask for its connection details and install only **frp Client** on your development machine. To try both roles locally, you can run both plugins on the same computer.

## Install and start the server

1. Install **frp Server** from [Settings → Plugin Market](/features/plugin-market) on macOS, Windows or Linux. Open **Network Tunnel → frp Server**.
2. Open **Version** to install an frps release for your platform. Open **Configuration** to review the generated `frps.toml`.
3. Start the installed version from **Service**. The **Log** tab shows server messages.

[![FlyEnv frp Server Version tab showing an installed release and other releases available to install](https://oss.macphpstudy.com/image/features/plugin/frps-versions.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-versions.webp)

## Configure the client listener

A new configuration listens on `127.0.0.1:7000` and includes a randomly generated `auth.token`. For a same-machine test, enter that address, port and token in frpc. For a client on another machine, set `bindAddr` to an interface it can reach and use that address as the client's `serverAddr`.

The client connection port and the ports that receive application traffic serve different purposes. For example, to route requests by hostname to a local website, enable `vhostHTTPPort` or `vhostHTTPSPort` in the server configuration and add the hostname to the client's HTTP or HTTPS proxy rule. TCPMUX uses `tcpmuxHTTPConnectPort` for HTTP CONNECT traffic.

The local preview below uses port `17000` for client connections, `18080` for HTTP requests and `17500` for the dashboard.

[![FlyEnv frp Server Configuration tab showing the client listener, HTTP proxy listener and local dashboard on separate ports](https://oss.macphpstudy.com/image/features/plugin/frps-config.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-config.webp)

## Open the dashboard

Once frps is running, click the green dashboard button beside the folder icon in **Service**. FlyEnv opens the address from the `webServer` settings in your configuration. A new configuration uses `http://127.0.0.1:7500`, the username `admin` and a generated `webServer.password`. This password signs you into the dashboard. The separate `auth.token` authenticates frpc connections.

[![FlyEnv frp Server Service tab showing the running version and the green dashboard button in the toolbar](https://oss.macphpstudy.com/image/features/plugin/frps-service.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-service.webp)

If you configure a dashboard TLS certificate and key, the button opens the HTTPS address. For more on how clients and servers route traffic, see the [upstream frp concepts](https://gofrp.org/en/docs/concepts/).

## Check incoming connections

Open **Log** to see which addresses frps is listening on and when a client registers a proxy. Here the server accepts a local client, registers `preview-site` for HTTP traffic and opens port `18300` for the TCP rule named `preview-port`.

[![FlyEnv frp Server Log tab showing its listeners, a client login and the HTTP and TCP preview rules](https://oss.macphpstudy.com/image/features/plugin/frps-log.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-log.webp)
