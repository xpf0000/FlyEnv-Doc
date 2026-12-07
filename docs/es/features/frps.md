---
layout: doc
titleTemplate: false
title: "Servidor frp (frps) y panel de administración | FlyEnv"
description: "Usa el servidor frp en FlyEnv para compartir un sitio local o recibir webhooks de prueba cuando tu equipo de desarrollo está detrás de un router."
---

# Servidor frp (frps) en FlyEnv

**frp Server** ofrece a otras personas y servicios externos una dirección para acceder a una aplicación que se ejecuta en tu red privada. Instálalo en una máquina a la que puedan conectarse, como un VPS con una IP pública. El [cliente frp](/es/features/frpc) de tu equipo de desarrollo abre una conexión saliente al servidor. El servidor reenvía las peticiones por esa conexión aunque el equipo esté detrás de un router.

## ¿Cuándo conviene usar un servidor frp?

- **Compartir un sitio local con un compañero.** Si el sitio se ejecuta en `localhost:3000` en tu portátil, apunta un dominio de prueba al VPS y asígnalo al sitio local en frpc. Tu compañero podrá abrir el dominio en su navegador y ver los últimos cambios mientras el sitio y el túnel estén activos.
- **Recibir un webhook de prueba durante la depuración local.** El proveedor del webhook necesita una URL de callback accesible. Facilítale una URL HTTPS de un dominio cuyo tráfico pase por frps. La petición llegará a tu aplicación local, donde podrás examinar su contenido o detener la ejecución en un punto de interrupción.

Instala el complemento de servidor si administras el equipo que recibe esas peticiones. Si tu equipo de trabajo ya dispone de un servidor frp, pide los datos de conexión e instala solo **frp Client** en tu máquina de desarrollo. Para probar ambos componentes en local, puedes ejecutarlos en el mismo equipo.

## Instalar e iniciar el servidor

1. En macOS, Windows o Linux, instala **frp Server** desde [Configuraciones → Mercado de plugins](/es/features/plugin-market). En **Túnel de red**, abre **frp Server**.
2. En **Versión**, instala una versión de frps para tu plataforma. Abre **Configuración** para revisar el archivo `frps.toml` generado.
3. Inicia la versión instalada desde **Servicio**. En **Registro** puedes consultar los mensajes del servidor.

[![Pestaña de versiones de frps en FlyEnv con una versión instalada y otras disponibles para instalar](https://oss.macphpstudy.com/image/features/plugin/frps-versions.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-versions.webp)

## Configurar la escucha de conexiones de clientes

La configuración inicial escucha en `127.0.0.1:7000` e incluye un `auth.token` generado al azar. Para una prueba en el mismo equipo, introduce esa dirección, puerto y token en frpc. Si el cliente está en otro equipo, asigna a `bindAddr` la dirección de una interfaz accesible para él y usa esa dirección como `serverAddr` en el cliente.

El puerto de conexión de los clientes y los puertos que reciben tráfico de las aplicaciones tienen funciones distintas. Por ejemplo, para dirigir las peticiones a un sitio local según el dominio, habilita `vhostHTTPPort` o `vhostHTTPSPort` en el servidor y añade el dominio a la regla HTTP o HTTPS correspondiente del cliente. TCPMUX usa `tcpmuxHTTPConnectPort` para el tráfico HTTP CONNECT.

En el ejemplo, el puerto `17000` recibe las conexiones de los clientes, el `18080` recibe peticiones HTTP y el `17500` da acceso al panel.

[![Configuración de frps en FlyEnv con puertos distintos para las conexiones de clientes, el proxy HTTP y el panel local](https://oss.macphpstudy.com/image/features/plugin/frps-config.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-config.webp)

## Abrir el panel de administración

Con frps en ejecución, pulsa el botón verde del panel junto al icono de carpeta en **Servicio**. FlyEnv abre la dirección indicada en los ajustes de `webServer`. La configuración inicial usa `http://127.0.0.1:7500`, el usuario `admin` y una contraseña generada en `webServer.password` para iniciar sesión en el panel. Las conexiones de frpc se autentican con el valor independiente de `auth.token`.

[![Pestaña de servicio de frps en FlyEnv con la versión en ejecución y el botón verde del panel en la barra de herramientas](https://oss.macphpstudy.com/image/features/plugin/frps-service.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-service.webp)

Si configuras un certificado TLS y una clave para el panel, el botón abre la dirección HTTPS. Puedes consultar cómo dirigen el tráfico los clientes y servidores en la [documentación de conceptos de frp](https://gofrp.org/en/docs/concepts/).

## Comprobar las conexiones entrantes

Abre **Registro** para ver en qué direcciones escucha frps y cuándo registra un proxy un cliente. En el ejemplo, el servidor acepta una conexión local, registra `preview-site` para el tráfico HTTP y abre el puerto `18300` para la regla TCP llamada `preview-port`.

[![Registro de frps en FlyEnv con las direcciones de escucha, la conexión de un cliente y las reglas de prueba HTTP y TCP](https://oss.macphpstudy.com/image/features/plugin/frps-log.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-log.webp)
