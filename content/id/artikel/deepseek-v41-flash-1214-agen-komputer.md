---
title: Model termurah DeepSeek kini bisa memakai komputermu
slug: deepseek-v41-flash-1214-agen-komputer
locale: id
translationGroupId: deepseek-v41-flash-1214
translationStatus: reviewed
dek: DeepSeek-V4.1-Flash-1214 menggantikan model Flash lama pada 14 Desember tanpa perubahan harga, menambah panggilan tool paralel dan computer use. Lonjakan benchmark-nya adalah angka DeepSeek sendiri, dan versi lama sudah hilang dari API.
format: news
topics: [AI, models, agents, DeepSeek]
author: hey.nous
publishedAt: 2026-12-16
updatedAt: 2026-12-16
readingMinutes: 4
cover:
  src: /assets/covers/cover-deepseek-v41-flash-1214.jpg
  alt: Ilustrasi bola bercahaya kecil mengoperasikan desktop dengan jejak tool paralel
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - DeepSeek merilis V4.1-Flash-1214 pada 14 Desember 2026 di web, aplikasi, dan API. Nama API tetap deepseek-flash dan harga tidak berubah, jadi aplikasi yang sudah ada otomatis berganti model.
  - Perubahan utamanya adalah ==panggilan tool paralel==, yang kata DeepSeek memangkas waktu tugas, dan ==computer use== yang jauh lebih kuat untuk tugas panjang di harness seperti DeepSeek Harness, Codex, Claude Code, dan OpenCode.
  - Tabel DeepSeek sendiri menaruh Terminal-Bench 4.1 di 61,1, naik dari 39,2 pada build Oktober, dan OSWorld V2.1 di 83,3 pada subset offline. Ini angka vendor, belum terverifikasi independen.
  - Bobot model diterbitkan di Hugging Face dan ModelScope dengan lisensi MIT, dan DeepSeek mengatakan model ini dilatih bersama di GPU NVIDIA dan Ascend 950DT.
  - Tidak ada rollback API ke build Oktober. Kalau prompt kamu lebih enak sebelumnya, bobot lama masih bisa diunduh, tetapi nama hosted kini melayani 1214.
primarySources:
  - title: "DeepSeek API Change Log: DeepSeek-V4.1-Flash-1214 Update (DeepSeek)"
    url: https://api-docs.deepseek.com/updates/
    publishedAt: 2026-12-14
  - title: "DeepSeek V4.1-Flash-1214: what's new in the December update (Faradot)"
    url: http://faradot.com/en/news/deepseek-v4-1-flash-1214-update/
    publishedAt: 2026-12-15
relatedSlugs: [openai-skydive-kendalikan-mac, gemini-bisa-mengendalikan-mac]
status: published
seo:
  title: DeepSeek Flash belajar computer use | hey.nous
  description: DeepSeek V4.1-Flash-1214 menambah panggilan tool paralel dan computer use dengan harga sama. Apa yang berubah dan apa yang belum terverifikasi.
---

DeepSeek diam-diam mengganti model di balik API termurahnya pada 14 Desember, dan build baru ini bisa mengoperasikan komputermu.

## Apa yang terjadi

Changelog DeepSeek mengatakan V4.1 Flash telah diperbarui ke ==DeepSeek-V4.1-Flash-1214== dan kini live di web, aplikasi, dan API. Cara pemanggilan dan harga tetap sama. Kamu tetap memanggil `deepseek-flash`, dan nama itu kini melayani bobot baru.

Ini build V4.1 Flash ketiga dalam tiga bulan, setelah rilis September dan pembaruan 1017 pada Oktober. Ini bukan generasi baru. Arsitekturnya sama, dengan bobot terlatih baru di atasnya.

Dua perubahan memimpin pengumuman ini. Pertama, ==panggilan tool paralel==: alih-alih meminta satu tool, menunggu, lalu meminta berikutnya, model bisa meminta beberapa aksi independen dalam satu giliran. DeepSeek mengatakan total panjang output mirip sebelumnya, tetapi lebih sedikit menunggu memangkas waktu tugas secara tajam. Mereka tidak menerbitkan tabel waktu yang bersih, jadi anggap klaim kecepatannya sebagai arah, bukan ukuran untuk beban kerjamu.

Kedua, ==computer use==. Dengan harness agen, izin, dan instruksi yang jelas, DeepSeek mengatakan model bisa bekerja di latar belakang, membaca layar, dan menjalankan serangkaian operasi. Fitur ini didukung di DeepSeek Harness, Codex, Claude Code, dan OpenCode, dengan backend seperti DSH CUA, Trycua, dan Codex CUA. Liputan atas panduan DeepSeek mencatat batasnya: macOS 14 atau lebih baru dan Windows 11 x64, tanpa WSL, mati secara default di DeepSeek Harness, dan hanya aplikasi yang kamu setujui.

:::peringatan
Skor benchmark di sini adalah angka DeepSeek sendiri. Terminal-Bench 4.1 melonjak dari 39,2 ke 61,1 dan OSWorld V2.1 mencapai 83,3 pada subset offline 82 tugas, tetapi reproduksi independen masih tipis per 15 Desember.
:::

DeepSeek juga mengatakan pembangunan proyek membaik, termasuk pemodelan 3D dan merekonstruksi adegan dinamis dari video, plus keterampilan yang dibutuhkan untuk self-training model seperti menulis kernel. Bagian terakhir itu pernyataan arah, bukan bukti model ini memperbaiki penerusnya sendiri. Bukti yang ditawarkan adalah benchmark internal dan video demo.

Satu kalimat penting melampaui skor. DeepSeek mengatakan model ini dilatih bersama di GPU NVIDIA dan Ascend 950DT, menyebut perangkat keras Amerika dan Huawei dalam kalimat yang sama. Bobotnya juga diterbitkan di Hugging Face dan ModelScope dengan lisensi MIT.

## Artinya untukmu

Kalau kamu memakai aplikasi atau situs DeepSeek, tidak ada yang perlu dilakukan. Kamu sudah memakai 1214.

Kalau kamu membangun di atas API-nya, kamu juga sudah memakainya, direncanakan atau tidak. Itu tukarannya. Tanpa migrasi, tanpa perubahan harga, dan tanpa tombol rollback yang sopan. Bobot lama Oktober masih bisa diunduh, tetapi tidak ada nama API hosted yang tetap di 1017. Uji lagi prompt agenmu, terutama yang bergantung pada pemakaian tool satu langkah hati-hati. Panggilan paralel lebih cepat saat aksinya benar-benar independen, dan lebih berantakan saat tidak.

Untuk computer use, setujui hanya aplikasi yang dibutuhkan tugas. Selama berjalan, model menerima gambar jendela yang dioperasikannya, termasuk semua yang terlihat di dalamnya. Mulai dari tugas desktop berisiko rendah yang bisa kamu tonton, bukan akun kerja utamamu.

Yang masih belum jelas: bagaimana kinerja 1214 di luar pilihan harness DeepSeek, seberapa lebih cepat panggilan paralel pada tugas nyata, dan apakah peningkatan computer use bertahan di perangkat lunak yang berantakan dan sudah login. DeepSeek sendiri mengatakan model ini masih tertinggal dari model tertutup terdepan di benchmark. Taruhan menariknya berbeda: model murah berbobot terbuka yang menyelesaikan pekerjaan agen lebih cepat, dengan harga yang sama seperti kemarin.
