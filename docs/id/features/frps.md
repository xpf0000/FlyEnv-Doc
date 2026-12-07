---
layout: doc
titleTemplate: false
title: "Plugin server frp (frps) dan dasbor | FlyEnv"
description: "Gunakan server frp di FlyEnv untuk membagikan pratinjau situs lokal atau menerima webhook pengujian saat komputer pengembangan berada di balik router."
---

# Server frp (frps) di FlyEnv

**frp Server** menyediakan alamat yang dapat digunakan orang lain dan layanan eksternal untuk mengakses aplikasi di jaringan privat Anda. Jalankan server pada mesin yang dapat mereka jangkau, misalnya VPS dengan alamat IP publik. Di komputer pengembangan, [klien frp](/id/features/frpc) membuka koneksi keluar ke server. Server meneruskan permintaan masuk melalui koneksi ini sehingga komputer pengembangan tetap dapat berada di balik router.

## Kapan perlu menggunakan server frp?

- **Membagikan pratinjau situs lokal kepada rekan tim.** Misalnya situs Anda berjalan di `localhost:3000` pada laptop. Arahkan nama host pratinjau ke VPS, lalu petakan nama tersebut ke situs lokal di frpc. Selama situs dan terowongan berjalan, rekan Anda dapat membuka nama host itu di peramban untuk melihat perubahan terbaru.
- **Menerima webhook pengujian saat melakukan debug secara lokal.** Penyedia webhook memerlukan URL callback yang dapat dijangkau. Berikan URL HTTPS dengan nama host yang lalu lintasnya diteruskan melalui frps. Permintaan akan sampai ke kode penangan webhook di komputer Anda sehingga Anda dapat memeriksa isinya atau menghentikan eksekusi pada breakpoint.

Pasang plugin server jika Anda mengelola mesin yang menerima permintaan tersebut. Jika tim Anda sudah memiliki server frp, mintalah detail koneksinya dan cukup instal **frp Client** pada komputer pengembangan. Untuk mencoba kedua peran secara lokal, Anda dapat menjalankan kedua plugin pada komputer yang sama.

## Memasang dan menjalankan server

1. Di macOS, Windows, atau Linux, instal **frp Server** dari [Pengaturan → Pasar Plugin](/id/features/plugin-market). Buka **frp Server** di **Tunnel Jaringan**.
2. Buka **Versi** dan instal versi frps untuk platform Anda. Di **Konfigurasi**, periksa berkas `frps.toml` yang telah dibuat.
3. Jalankan versi yang sudah terpasang dari **Layanan**. Tab **Log** menampilkan pesan dari server.

[![Tab versi server frp di FlyEnv menampilkan versi yang sudah terpasang dan versi lain yang tersedia](https://oss.macphpstudy.com/image/features/plugin/frps-versions.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-versions.webp)

## Mengatur alamat dan port untuk koneksi klien

Konfigurasi baru menerima koneksi di `127.0.0.1:7000` dan menyertakan `auth.token` yang dibuat secara acak. Untuk pengujian pada komputer yang sama, masukkan alamat, port, dan token tersebut ke frpc. Untuk klien di komputer lain, atur `bindAddr` ke alamat antarmuka jaringan yang dapat dijangkau klien, lalu gunakan alamat itu sebagai `serverAddr` di klien.

Port untuk koneksi klien dan port untuk lalu lintas aplikasi memiliki fungsi berbeda. Misalnya, untuk meneruskan permintaan ke situs lokal berdasarkan nama host, aktifkan `vhostHTTPPort` atau `vhostHTTPSPort` di server, lalu masukkan nama host pada aturan proksi HTTP atau HTTPS yang sesuai di klien. TCPMUX menggunakan `tcpmuxHTTPConnectPort` untuk lalu lintas HTTP CONNECT.

Pada contoh berikut, port `17000` menerima koneksi klien, port `18080` menerima permintaan HTTP, dan port `17500` digunakan untuk mengakses dasbor.

[![Konfigurasi server frp di FlyEnv memperlihatkan port terpisah untuk koneksi klien, proksi HTTP, dan dasbor lokal](https://oss.macphpstudy.com/image/features/plugin/frps-config.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-config.webp)

## Membuka dasbor

Saat frps berjalan, klik tombol dasbor berwarna hijau di sebelah ikon folder pada tab **Layanan**. FlyEnv membuka alamat dari pengaturan `webServer` dalam konfigurasi Anda. Konfigurasi baru menggunakan `http://127.0.0.1:7500`, nama pengguna `admin`, dan kata sandi yang dibuat secara otomatis pada `webServer.password`. Gunakan kata sandi ini untuk masuk ke dasbor. Koneksi dari frpc menggunakan `auth.token` untuk autentikasi.

[![Tab layanan server frp di FlyEnv menampilkan versi yang berjalan dan tombol dasbor hijau di bilah alat](https://oss.macphpstudy.com/image/features/plugin/frps-service.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-service.webp)

Jika Anda mengatur sertifikat dan kunci TLS untuk dasbor, tombol tersebut akan membuka alamat HTTPS. Untuk memahami cara klien dan server meneruskan lalu lintas, lihat [dokumentasi konsep frp](https://gofrp.org/en/docs/concepts/).

## Memeriksa koneksi masuk

Buka **Log** untuk melihat alamat tempat frps menerima koneksi dan kapan klien mendaftarkan proksi. Pada contoh ini, server menerima klien lokal, mendaftarkan `preview-site` untuk lalu lintas HTTP, dan membuka port `18300` untuk aturan TCP bernama `preview-port`.

[![Log server frp di FlyEnv menampilkan alamat yang digunakan, koneksi klien, serta aturan pratinjau HTTP dan TCP](https://oss.macphpstudy.com/image/features/plugin/frps-log.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-log.webp)
