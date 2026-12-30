---
title: Anthropic hapus pemeriksaan perangkat tersembunyi Claude
slug: anthropic-hapus-pemeriksaan-perangkat-claude
locale: id
translationGroupId: anthropic-removes-claude-device-check
translationStatus: reviewed
dek: Anthropic bilang uji pencegahan penipuan berjalan di Claude Desktop dari 15 sampai 27 Desember pada kurang dari 10% akun personal, mengumpulkan detail perangkat tanpa memberi tahu pengguna. Ujinya sudah mati, datanya sedang dihapus, dan memperbarui aplikasi menghapus kodenya.
format: news
topics: [AI, Anthropic, privasi]
author: hey.nous
publishedAt: 2026-12-30
updatedAt: 2026-12-30
readingMinutes: 4
cover:
  src: /assets/covers/cover-anthropic-removes-claude-device-check.jpg
  alt: Ilustrasi laptop navy dengan kaca pembesar oranye mengangkat chip kecil tersembunyi dari layarnya
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Anthropic mengonfirmasi di artikel Help Center yang diperbarui 29 Desember 2026 bahwa uji pencegahan penipuan berjalan di Claude Desktop dari 15 sampai 27 Desember, menjangkau kurang dari 10% akun Free, Pro, Max, dan Ultra.
  - Uji itu mengumpulkan detail perangkat seperti ID mesin, nomor seri perangkat keras, dan kunci chip keamanan. Anthropic bilang uji itu tidak membaca chat, dokumen, atau apa pun yang diketik, dan tidak bisa mengendalikan perangkat.
  - Akun Team, Enterprise, dan API serta Claude Code di terminal tidak pernah termasuk, tapi akun personal yang dipakai di perangkat kerja mungkin termasuk.
  - Ujinya mati untuk semua orang, data yang terkumpul sedang dihapus, dan Claude Desktop 20.3155.2 di kanal stable menghapus kode tidak aktifnya. Kode serupa di aplikasi iOS dan Android juga sudah mati.
  - Anthropic mengakui kodenya lebih luas dari yang dibutuhkan uji itu dan bisa saja memberi akses ke data yang katanya tidak mereka kumpulkan.
primarySources:
  - title: "Removing a fraud prevention test from Claude (Claude Help Center)"
    url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
    publishedAt: 2026-12-29
  - title: "Anthropic Pulls Claude 'Spyware' That Scanned User Devices (MacRumors)"
    url: https://www.macrumors.com/2026/12/29/anthropic-removes-claude-spyware/
    publishedAt: 2026-12-29
relatedSlugs: [anthropic-bantah-claude-sabotase-kerja, signal-blokir-screenshot-agen-ai]
status: published
seo:
  title: Anthropic hapus pemeriksaan perangkat Claude | hey.nous
  description: Anthropic menjalankan pemeriksaan perangkat tanpa pengumuman di Claude Desktop dari 15 sampai 27 Desember. Apa yang dikumpulkan, siapa yang termasuk, dan cara menghapus kodenya.
---

Anthropic mematikan pemeriksaan perangkat tanpa pengumuman yang berjalan di dalam Claude Desktop selama dua belas hari, dan bilang data yang terkumpul sedang dihapus.

## Apa yang terjadi

Di artikel Help Center yang diperbarui 29 Desember 2026, Anthropic mengonfirmasi bahwa ==uji pencegahan penipuan== berjalan di Claude Desktop dari 15 sampai 27 Desember. Uji itu menjangkau kurang dari 10% akun Free, Pro, Max, dan Ultra yang memakai aplikasinya. Uji itu tidak pernah berjalan di paket Team atau Enterprise, akun API, atau Claude Code di terminal, meski Anthropic mencatat akun personal yang dipakai di perangkat kerja mungkin termasuk.

Alasannya, kata Anthropic, adalah lonjakan penyalahgunaan akun: akun palsu dibuat dalam jumlah besar lalu dijual lagi ke orang yang diblokir atau tinggal di wilayah yang tidak didukung Claude. Uji itu dimaksudkan untuk mengenali akun di balik aktivitas tersebut. Yang dikumpulkan berbeda-beda tergantung perangkat, tapi termasuk ID mesin, nomor seri perangkat keras, dan kunci publik dari chip keamanan komputer, di samping detail perangkat keras dan sistem yang dilaporkan peneliti yang membongkar modulnya. Anthropic bilang uji itu ==tidak membaca chat, dokumen, atau apa pun yang diketik==, dan pemeriksaannya tidak bisa mengendalikan perangkat.

Pengguna tidak diberi tahu sebelumnya. Modul itu, bernama ==Umber Finch== di dalam aplikasi, muncul ke permukaan ketika peneliti menerbitkan hasil bongkarannya pada 26 Desember, dan staf Anthropic mengonfirmasi ujinya pada 27 Desember setelah kabarnya menyebar di internet. Penilaian Anthropic sendiri atas kodenya blak-blakan: kode itu "lebih luas dari yang dibutuhkan uji ini, dan bisa saja memberi akses ke data yang tidak kami kumpulkan." Perusahaan itu bilang akan mencari cara untuk lebih transparan soal uji serupa di masa depan.

:::ringkasan
15 sampai 27 Desember, kurang dari 10% akun personal Claude Desktop, detail perangkat dikumpulkan, tidak ada chat yang dibaca menurut Anthropic. Ujinya mati, datanya sedang dihapus, dan memperbarui aplikasi menghapus kodenya.
:::

## Perbaikannya, dan soal ponsel

Ujinya dimatikan untuk semua pengguna. Untuk menghapus kode tidak aktifnya, perbarui Claude Desktop: versi 20.3155.2 di kanal stable, 20.9373.0 atau lebih tinggi di kanal latest, atau 19.39161.8 atau lebih tinggi di kanal staggered. Aplikasinya memperbarui diri sendiri kecuali kamu memakai Linux atau organisasimu yang mengelola pembaruan. Anthropic juga bilang aplikasi iOS dan Android mereka menyertakan kode terkait uji serupa; itu juga sudah mati, data terkaitnya sedang dihapus, dan pembaruan aplikasi mendatang akan menghapus kodenya.

Satu detail penting kalau kamu mau memeriksa sendiri: menemukan berkas bernama Umber Finch di komputermu bukan bukti pemeriksaannya berjalan. Anthropic bilang aplikasi membuat berkas itu ketika meminta izin ke server mereka, sebelum mengumpulkan apa pun.

## Artinya buat kamu

Kalau kamu memakai Claude Desktop dengan paket personal, langkah praktisnya sederhana: perbarui aplikasinya dan pastikan versimu 20.3155.2 atau lebih baru. Kamu tidak perlu meminta penghapusan; Anthropic bilang mereka menghapus data yang terkumpul kecuali bila hukum mewajibkan menyimpannya. Kalau kamu hanya memakai Claude Code di terminal, atau akun Team atau Enterprise, Anthropic bilang kamu tidak pernah masuk uji itu.

Bagian yang lebih sulit adalah kepercayaan, dan ini sebenarnya bukan soal pencegahan penipuan. Menangkap penjual ulang akun adalah tujuan yang sah, dan sinyal perangkat adalah alat yang normal untuk itu. Masalahnya adalah urutannya: modul terenkripsi dikirim diam-diam, peneliti luar menemukannya, dan baru setelah itu penjelasannya datang. MacRumors mencatat ini kedua kalinya tahun ini pelacak Anthropic tanpa pengumuman yang menyasar penyalahgunaan akun ditemukan orang luar lalu dihapus.

Yang masih belum jelas: Anthropic tidak memberi cara untuk memeriksa apakah akunmu sendiri termasuk yang kurang dari 10% itu, dan belum bilang persis berapa akun jumlahnya. Mereka juga belum bilang kapan kode ponselnya benar-benar keluar dari aplikasi iOS dan Android, hanya bahwa pembaruan mendatang akan menghapusnya. Dan janji untuk lebih transparan lain kali, untuk sekarang, baru sebatas janji.
