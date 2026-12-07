---
layout: doc
titleTemplate: false
title: "Plugin klien frp (frpc) untuk layanan lokal | FlyEnv"
description: "Hubungkan layanan lokal ke server frp melalui FlyEnv. Kelola aturan proksi frpc, beralih antarprofil TOML, dan periksa koneksi melalui log klien."
---

# Klien frp (frpc) di FlyEnv

Jalankan **frp Client** pada komputer yang dapat menjangkau layanan lokal Anda. Misalnya, jika situs pratinjau berjalan di laptop, frpc akan terhubung ke server frp dan meneruskan permintaan untuk nama host situs tersebut ke port web di laptop. Jika sudah tersedia server frp, Anda cukup memasang plugin klien di laptop.

## Menghubungkan klien ke server

Di macOS, Windows, atau Linux, buka [Pengaturan → Pasar Plugin](/id/features/plugin-market) dan instal **frp Client**. Buka modulnya dari **Tunnel Jaringan** di bilah samping.

[![Pasar Plugin FlyEnv menampilkan kartu terpisah untuk frp Client dan frp Server](https://oss.macphpstudy.com/image/features/plugin/frp-market.webp)](https://oss.macphpstudy.com/image/features/plugin/frp-market.webp)

Di tab **Versi**, instal versi frpc yang ingin Anda jalankan. Tanda centang menunjukkan versi yang sudah terpasang.

[![Tab versi klien frp di FlyEnv menampilkan frpc 0.72.0 yang sudah terpasang dan daftar versi lain yang tersedia](https://oss.macphpstudy.com/image/features/plugin/frpc-en-versions.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-versions.webp)

Di **Konfigurasi**, isi `serverAddr` dan `serverPort` dengan alamat dan port [server frp](/id/features/frps). Jika menggunakan autentikasi token, masukkan nilai `auth.token` dari server, lalu simpan. Pada contoh berikut, klien terhubung ke server di komputer yang sama melalui port `17000`.

[![Konfigurasi klien frp di FlyEnv memperlihatkan alamat server, penanda tempat untuk token, dan aturan proksi dalam local-preview.toml](https://oss.macphpstudy.com/image/features/plugin/frpc-en-config.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-config.webp)

Jalankan versi yang sudah terpasang dari tab **Layanan**.

[![Tab layanan klien frp di FlyEnv menampilkan versi 0.72.0 yang sedang berjalan](https://oss.macphpstudy.com/image/features/plugin/frpc-en-service.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-service.webp)

## Memilih cara mengakses layanan lokal

Buka **Proxies** dan pilih **Add proxy**. Beri nama aturan, lalu masukkan alamat dan port tempat layanan lokal menerima koneksi. Jenis proksi menentukan alamat atau port yang akan diakses pengunjung pada server.

[![Daftar proksi frpc di FlyEnv menampilkan nama host HTTP dan port TCP yang mengarah ke situs lokal yang sama](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxies.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxies.webp)

| Jenis proksi | Pengaturan |
| --- | --- |
| TCP atau UDP | Pilih port di server untuk meneruskan lalu lintas ke port lokal. |
| HTTP atau HTTPS | Masukkan satu atau beberapa nama host. Server menerima permintaan pada port HTTP atau HTTPS bersama, lalu meneruskannya sesuai nama host. Agar layanan HTTP lokal dapat diakses melalui HTTPS, masukkan sertifikat dan kunci untuk plugin klien `https2http` pada formulir. |
| TCPMUX | Masukkan nama host yang digunakan klien HTTP CONNECT. Server menerima koneksi pada port bersama `tcpmuxHTTPConnectPort` dan meneruskannya sesuai nama host. |

Aturan HTTP berikut meneruskan permintaan untuk `preview.example.test` ke situs lokal di `127.0.0.1:18401`.

[![Editor proksi frpc di FlyEnv dengan jenis HTTP, alamat lokal, port, dan nama host pratinjau yang sudah diisi](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxy-editor.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxy-editor.webp)

## Beralih konfigurasi

Gunakan **Profiles** untuk menyimpan berkas TOML terpisah bagi setiap server atau proyek. Daftar proksi menampilkan aturan dari konfigurasi yang dipilih untuk memulai klien. Anda dapat menyunting berkas lain kapan saja. Untuk beralih, pilih **Use at startup** pada berkas yang diinginkan.

[![Daftar profil frpc di FlyEnv dengan local-preview.toml terpilih untuk memulai klien dan profil terpisah bernama team-preview.toml](https://oss.macphpstudy.com/image/features/plugin/frpc-en-profiles.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-profiles.webp)

Gunakan editor TOML untuk jenis proksi dan plugin klien yang tidak tercantum pada formulir. Jika editor lain telah mengubah berkas di disk, FlyEnv memberi tahu Anda tentang konflik saat menyimpan. Jika konfigurasi aktif atau salah satu aturannya diubah saat frpc berjalan, FlyEnv mencoba memulai ulang klien dan menampilkan pesan kesalahan jika gagal.

## Memeriksa koneksi klien

Buka **Log** dan cari `login to server success`. Setiap aturan yang berhasil didaftarkan menampilkan `start proxy success` beserta namanya. Pada contoh ini, `preview-site` dan `preview-port` sudah berjalan.

[![Log klien frp di FlyEnv menunjukkan koneksi ke server berhasil dan kedua proksi pratinjau sudah berjalan](https://oss.macphpstudy.com/image/features/plugin/frpc-en-log.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-log.webp)
