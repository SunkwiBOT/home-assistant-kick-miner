<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/kick_miner/brand/icon@2x.png" width="112" height="112" alt="Logo Kick Miner">
</p>

<h1 align="center">Kick Miner untuk Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Setiap akun Kick Miner menjadi perangkat di Home Assistant: apa yang ditontonnya, Drops dan poin channel-nya, dengan peristiwa dan aksi untuk otomasi Anda.</strong><br>
  Integrasi <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a>, yang mem-farm Kick Drops, poin channel, dan tantangan level di sebanyak apa pun akun yang Anda mau.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-kick-miner?label=release&color=53fc18" alt="Rilis terbaru"></a>
  <a href="https://github.com/SunkwiBOT/kick-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkick-alerts.com%2Fminer-downloads.json&label=Kick%20Miner%20downloads" alt="Unduhan Kick Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-53fc18?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 atau yang lebih baru"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-53fc18" alt="Lisensi MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Tambahkan repositori ke instance Home Assistant Anda"></a>
</p>

<p align="center">
  <a href="#install"><strong>Pemasangan</strong></a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/blob/main/docs/wiki/home-assistant.md">Dokumentasi</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/kick-miner">Aplikasi Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/issues/new">Laporkan bug</a>
</p>

<p align="center"><sub>
  <a href="../../README.md">English</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español&nbsp;(España)</a> ·
  <a href="README.es-419.md">Español&nbsp;(Latinoamérica)</a> ·
  <a href="README.pt.md">Português&nbsp;(Portugal)</a> ·
  <a href="README.pt-BR.md">Português&nbsp;(Brasil)</a> ·
  <a href="README.it.md">Italiano</a> ·
  <a href="README.nl.md">Nederlands</a> ·
  <a href="README.pl.md">Polski</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.uk.md">Українська</a> ·
  <a href="README.cs.md">Čeština</a> ·
  <a href="README.hu.md">Magyar</a> ·
  <a href="README.ro.md">Română</a> ·
  <a href="README.bg.md">Български</a> ·
  <a href="README.el.md">Ελληνικά</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.sv.md">Svenska</a> ·
  <a href="README.da.md">Dansk</a> ·
  <a href="README.nb.md">Norsk&nbsp;bokmål</a> ·
  <a href="README.fi.md">Suomi</a> ·
  <a href="README.zh-Hans.md">简体中文</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <strong>Bahasa&nbsp;Indonesia</strong>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="Dua akun di dasbor yang dibuat dengan kartu bawaan Home Assistant"><br>
  <sub>Dua akun di dasbor yang dibuat dengan kartu bawaan Home Assistant</sub>
</p>

## Mana yang saya perlukan?

| Aplikasi | Integrasi |
|---|---|
| Menjalankan Kick Miner di mesin Home Assistant. Memerlukan Home Assistant OS. | Menampilkan dan mengontrol Kick Miner di Home Assistant, di mana pun ia berjalan: di aplikasi, Docker, NAS, atau komputer lain. |
| [![Aplikasi Kick Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integrasi Kick Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration) |

Keduanya bekerja bersama: aplikasi menjalankan Kick Miner, dan integrasi membawa akun-akunnya ke dasbor dan otomasi Anda.

## Yang Anda dapatkan

| Fitur | Di Home Assistant |
|---|---|
| **Satu perangkat per akun** | Status, channel yang ditonton dan kategorinya, poin channel, kampanye Drops beserta progresnya, kampanye berikutnya |
| **Drops** | Berapa yang diklaim hari ini, menunggu diklaim, atau menunggu akun ditautkan |
| **Channel dan level** | Poin dari channel yang Anda pilih, level akun, dan streak hariannya |
| **Sakelar dan tombol** | Menjeda, melanjutkan, dan memuat ulang akun, serta mengklaim Drops-nya |
| **Peristiwa** | Drops diklaim, kampanye selesai, level tercapai, prediksi menang atau kalah, akun keluar…: sebagai entitas peristiwa dan sebagai pemicu perangkat |
| **Aksi** | `kick_miner.pause`, `kick_miner.resume`, `kick_miner.refresh`, `kick_miner.claim_drops` |
| **Masalah** | Satu sensor per akun dengan penyebabnya, dan perbaikan saat akun harus masuk lagi |
| **Kick Miner** | Berapa akun yang sedang farming, dan entitas pembaruan dengan catatan rilis. Aplikasi Kick Miner diperbarui oleh Home Assistant sendiri |
| **Bilah samping** | Dengan integrasinya, bilah samping menampilkan ikon Kick Miner sendiri |

Setiap entitas, peristiwa, dan aksi dijelaskan dalam [dokumentasi Kick Miner](https://github.com/SunkwiBOT/kick-miner/blob/main/docs/HOME-ASSISTANT.md) (dalam bahasa Inggris).

### Contoh

Notifikasi untuk setiap Drop yang diklaim. Ganti `notify.mobile_app_phone` dengan aksi ponsel Anda.

```yaml
alias: Drops diklaim
triggers:
  - trigger: event
    event_type: kick_miner_event
    event_data:
      type: drop_claimed
actions:
  - action: notify.mobile_app_phone
    data:
      message: "{{ trigger.event.data.account }}: {{ trigger.event.data.drop_name }}"
```

## Persyaratan

Home Assistant 2026.10 atau yang lebih baru, dan Kick Miner 1.0.0 atau yang lebih baru yang berjalan di tempat yang dapat dijangkau Home Assistant: aplikasi Home Assistant-nya, Docker, server, atau aplikasi desktop dengan **Pengaturan aplikasi › Keamanan & proxy › API lokal › Dapat dijangkau dari** disetel ke **Jaringan lokal**.

Layar integrasinya sendiri tersedia dalam bahasa Inggris dan Prancis.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Pemasangan

1. Di **Pengaturan › Marketplace**, pilih **Tambahkan dari tautan** lalu masukkan `https://github.com/SunkwiBOT/home-assistant-kick-miner`. Sebelum Home Assistant 2026.11, ini ada di **HACS › ⋮ › Repositori khusus**, dengan jenis **Integrasi**.
2. Buka **Kick Miner** lalu pasang. Dengan HACS, setelah itu mulai ulang Home Assistant.
3. Di Kick Miner, buka **Pengaturan aplikasi › Keamanan & proxy › API lokal** lalu buat token: **Hanya baca** untuk sensor dan peristiwa, **Kontrol** untuk sakelar, tombol, dan aksi juga.
4. Di jendela yang terbuka di Home Assistant, masukkan alamat Kick Miner dan token ini. Jika tidak ada yang terbuka, buka **Pengaturan › Perangkat & layanan**, pilih **Tambahkan integrasi**, lalu **Kick Miner**.

Tanpa Marketplace, salin `custom_components/kick_miner` dari [rilis terbaru](https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest) ke folder `custom_components` di konfigurasi Home Assistant Anda, lalu mulai ulang Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Beralih dari repositori Kick Miner

Integrasi yang dipasang dari `SunkwiBOT/kick-miner` tetap berfungsi, tetapi Home Assistant menawarkan pembaruannya, dan meminta mulai ulang, pada setiap rilis Kick Miner. Jika dipasang dari sini, itu hanya terjadi saat integrasinya sendiri berubah.

Hanya berkas integrasi yang diganti. Perangkat, entitas, nama, otomasi, dasbor, dan riwayat Anda tetap ada, selama Anda **tidak menghapus Kick Miner dari Perangkat & layanan** dan tidak menerima **Hapus dan copot instalasi**.

<details>
<summary><strong>Dengan Home Assistant 2026.11 atau yang lebih baru</strong></summary>

1. Hapus folder `custom_components/kick_miner` di konfigurasi Home Assistant Anda, misalnya dengan aplikasi Samba share, Studio Code Server, atau Terminal & SSH (aplikasi File editor hanya menghapus folder kosong).
2. Mulai ulang Home Assistant. Sampai langkah 5, Kick Miner ditampilkan sebagai belum dimuat, entitasnya tidak tersedia, dan Home Assistant mungkin melaporkan otomasi yang menggunakannya: biarkan semuanya apa adanya.
3. Di **Pengaturan › Marketplace › ⋮ › Repositori khusus**, hapus `SunkwiBOT/kick-miner`.
4. Pilih **Tambahkan dari tautan**, masukkan `https://github.com/SunkwiBOT/home-assistant-kick-miner`, lalu buka **Kick Miner** di Marketplace dan pasang. Tutup jendela “Connect a Kick Miner” yang terbuka: milik Anda masih ada.
5. Mulai ulang Home Assistant sekali lagi.

</details>

<details>
<summary><strong>Dengan HACS, sebelum Home Assistant 2026.11</strong></summary>

1. Di **HACS**, buka **Kick Miner** lalu pilih **⋮ › Hapus**. HACS memberi tahu bahwa integrasi sudah dikonfigurasi: pilih **Abaikan**, lalu **Hapus**.
2. Di **HACS › ⋮ › Repositori khusus**, hapus `SunkwiBOT/kick-miner` dan tambahkan `https://github.com/SunkwiBOT/home-assistant-kick-miner`, jenis **Integrasi**.
3. Buka **Kick Miner** lalu pilih **Unduh**.
4. Mulai ulang Home Assistant.

</details>

## Versi

Versi terdiri dari tahun, bulan, dan nomor, seperti `2026.12.0`. Versi ini tidak mengikuti versi Kick Miner: perbarui masing-masing kapan pun Anda mau. Versi baru hanya terbit saat integrasinya berubah.

## Laporkan masalah

Integrasi ini dikembangkan bersama Kick Miner: laporkan masalah atau usulkan perubahan di [issue-nya](https://github.com/SunkwiBOT/kick-miner/issues).

## Lisensi

[MIT](../../LICENSE)
