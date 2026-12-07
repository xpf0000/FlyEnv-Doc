---
layout: doc
titleTemplate: false
title: "Cliente frp (frpc) para servicios locales | FlyEnv"
description: "Conecta un servicio local a un servidor frp desde FlyEnv. Gestiona reglas de proxy, cambia de perfil TOML y comprueba la conexión en el registro de frpc."
---

# Cliente frp (frpc) en FlyEnv

Instala **frp Client** en un equipo que tenga acceso al servicio local. Por ejemplo, si tienes un sitio de prueba en tu portátil, frpc se conecta a un servidor frp y reenvía al puerto web del portátil las peticiones dirigidas al dominio de prueba. Si ya tienes un servidor frp, basta con instalar el cliente en el portátil.

## Conectarse al servidor

En macOS, Windows o Linux, abre [Configuraciones → Mercado de plugins](/es/features/plugin-market) e instala **frp Client**. Abre el módulo desde **Túnel de red** de la barra lateral.

[![Catálogo de complementos de FlyEnv con fichas independientes para frp Client y frp Server](https://oss.macphpstudy.com/image/features/plugin/frp-market.webp)](https://oss.macphpstudy.com/image/features/plugin/frp-market.webp)

En la pestaña **Versión**, instala la versión de frpc que quieras ejecutar. Una marca de verificación indica que la versión está instalada.

[![Pestaña de versiones de frpc en FlyEnv con la versión 0.72.0 instalada y otras versiones disponibles](https://oss.macphpstudy.com/image/features/plugin/frpc-en-versions.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-versions.webp)

En **Configuración**, introduce la dirección y el puerto del [servidor frp](/es/features/frps) en `serverAddr` y `serverPort`. Si usas autenticación por token, copia el valor de `auth.token` del servidor y guarda los cambios. En este ejemplo, el cliente se conecta al puerto `17000` del mismo equipo.

[![Configuración de frpc en FlyEnv con la dirección del servidor, un marcador para el token y las reglas de proxy en local-preview.toml](https://oss.macphpstudy.com/image/features/plugin/frpc-en-config.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-config.webp)

Inicia la versión instalada desde **Servicio**.

[![Pestaña de servicio de frpc en FlyEnv con la versión 0.72.0 en ejecución](https://oss.macphpstudy.com/image/features/plugin/frpc-en-service.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-service.webp)

## Elegir cómo se accede al servicio local

Abre **Proxies**, selecciona **Add proxy** y asigna un nombre a la regla. Introduce la dirección y el puerto en los que escucha el servicio local. El tipo de proxy determina a qué dirección o puerto del servidor se conectan los visitantes.

[![Lista de proxies de frpc en FlyEnv con un dominio HTTP y un puerto TCP que apuntan al mismo sitio local](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxies.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxies.webp)

| Tipo de proxy | Qué configurar |
| --- | --- |
| TCP o UDP | Elige el puerto remoto del servidor desde el que se reenviará el tráfico al puerto local. |
| HTTP o HTTPS | Introduce uno o varios nombres de host. El servidor escucha en el puerto HTTP o HTTPS compartido y dirige las peticiones según el nombre de host. Para ofrecer acceso HTTPS a un servicio HTTP local, introduce en el formulario el certificado y la clave del complemento de cliente `https2http`. |
| TCPMUX | Introduce el nombre de host que utilizará el cliente HTTP CONNECT. El servidor recibe la conexión en el puerto compartido `tcpmuxHTTPConnectPort` y la dirige según ese nombre. |

En esta regla HTTP, las peticiones a `preview.example.test` llegan al sitio local en `127.0.0.1:18401`.

[![Editor de proxies de frpc en FlyEnv con el tipo HTTP, la dirección local, el puerto y el dominio de prueba](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxy-editor.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxy-editor.webp)

## Cambiar de configuración

En **Profiles** puedes guardar un archivo TOML por servidor o proyecto. La lista de proxies muestra las reglas del archivo seleccionado para el arranque. Puedes editar otro archivo en cualquier momento. Cuando quieras cambiar de perfil, selecciona **Use at startup** en ese archivo.

[![Perfiles de frpc en FlyEnv con local-preview.toml seleccionado para el arranque y un segundo archivo llamado team-preview.toml](https://oss.macphpstudy.com/image/features/plugin/frpc-en-profiles.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-profiles.webp)

Usa el editor TOML para configurar tipos de proxy o complementos de cliente que no aparezcan en el formulario. Si otro editor ha modificado el archivo en disco, FlyEnv señala el conflicto al guardar. Si cambias la configuración activa o alguna de sus reglas mientras frpc está en ejecución, FlyEnv intenta reiniciar el cliente y muestra cualquier error de reinicio.

## Comprobar la conexión del cliente

Abre **Registro** y busca `login to server success`. Por cada regla registrada aparece `start proxy success` junto a su nombre. En el ejemplo se han iniciado tanto `preview-site` como `preview-port`.

[![Registro de frpc en FlyEnv con la conexión al servidor y el inicio de los dos proxies de prueba](https://oss.macphpstudy.com/image/features/plugin/frpc-en-log.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-log.webp)
