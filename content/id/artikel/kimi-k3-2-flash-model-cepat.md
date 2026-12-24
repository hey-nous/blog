---
title: Kimi K3.2 Flash pertahankan jendela 1M, harga turun
slug: kimi-k3-2-flash-model-cepat
locale: id
translationGroupId: kimi-k3-2-flash
translationStatus: reviewed
dek: Moonshot AI meluncurkan Kimi K3.2 Flash pada 22 Desember 2026, model pertamanya yang lebih kecil dan murah, dengan jendela konteks 1M serta input gambar dan video native. Sudah live di aplikasi Kimi; API dan open weights menyusul dalam beberapa minggu ke depan.
format: news
topics: [AI, Moonshot, models]
author: hey.nous
publishedAt: 2026-12-24
updatedAt: 2026-12-24
readingMinutes: 4
cover:
  src: /assets/covers/cover-kimi-k3-2-flash.jpg
  alt: Ilustrasi bola oranye kecil yang melesat melewati bola navy yang lebih besar di atas lanskap krem
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Moonshot AI memperkenalkan Kimi K3.2 Flash pada 22 Desember 2026, model Flash pertamanya, dibuat lebih kecil demi kecepatan dan biaya, bukan kemampuan puncak.
  - Model ini mempertahankan jendela konteks 1M dengan input gambar dan video native, dan Moonshot bilang K3.1 Pro masih lebih kuat untuk tugas berat.
  - Sedang diluncurkan di Kimi.ai, aplikasi Kimi, Kimi Work, dan Kimi Code; akses API dan open weights menyusul dalam beberapa minggu ke depan.
  - Harga API yang direncanakan adalah $0,30 per juta token input, $1,20 per juta token output, dan $0,006 per juta token input dari cache.
  - Moonshot sendiri mencantumkan tiga keterbatasan: terlalu banyak menjelaskan, terlalu lama berpikir di usaha penalaran Max, dan kadang menjelajahi file di luar cakupan tugas.
primarySources:
  - title: "Meet Kimi K3.2 Flash, Our First Flash Model for Everyday Work (Moonshot AI)"
    url: https://www.kimi.ai/blog/kimi-k3-2-flash
    publishedAt: 2026-12-22
  - title: "Moonshot launches Kimi K3.2 Flash, the company's first small model for everyday work (SiliconANGLE)"
    url: https://siliconangle.com/2026/12/22/moonshot-launches-kimi-k3-2-flash-the-companys-first-small-model-for-everyday-work/
    publishedAt: 2026-12-22
relatedSlugs: [deepseek-v41-flash-1214-agen-komputer, mistral-5-nano-flash-model-terbuka]
status: published
seo:
  title: Kimi K3.2 Flash: konteks 1M, lebih murah | hey.nous
  description: Model Flash pertama Moonshot mempertahankan jendela konteks 1M dan input gambar serta video dengan rencana harga $0,30 per juta token input. Di mana bisa dipakai dan apa yang belum ada.
---

Moonshot AI sekarang punya tier murah: Kimi K3.2 Flash meluncur pada 22 Desember dengan jendela sejuta token milik flagship-nya, dengan rencana harga API yang jauh lebih rendah.

## Apa yang terjadi

Moonshot memperkenalkan ==Kimi K3.2 Flash== pada 22 Desember 2026, menyebutnya upaya pertama mereka membangun model yang lebih kecil dengan fokus pada kecepatan dan efisiensi biaya. Perusahaan itu bilang pengguna meminta model yang lebih cepat dan terjangkau untuk pemakaian sehari-hari setelah rilis Kimi K3.

Spesifikasi utamanya tidak ikut menyusut. Flash membawa ==jendela konteks 1M== dan dukungan native untuk input gambar dan video, dan Moonshot memposisikannya untuk coding, penalaran, dan tugas agentik. Mereka juga sama jelasnya soal komprominya: di keluarga Kimi, K3.1 Pro masih lebih kuat untuk tugas yang lebih berat, dan masih ada jarak performa antara Flash dan model frontier lain. Nomor versi yang lebih tinggi di sini bukan berarti model yang lebih kuat. Artinya ada tier baru yang lebih murah di bawah flagship.

Ketersediaannya terbagi dua. Flash sedang diluncurkan sekarang di Kimi.ai, aplikasi mobile Kimi, Kimi Work, dan Kimi Code, tempat kamu memilihnya dengan perintah /model. Moonshot bilang peluncurannya bisa butuh sampai 12 jam untuk menjangkau semua pengguna. Akses API dan open model weights belum live; keduanya dijanjikan dalam beberapa minggu ke depan.

:::ringkasan
Live di aplikasi Kimi sendiri hari ini, belum di API. Rencana harga API-nya $0,30 per juta token input dan $1,20 per juta token output, dengan input dari cache $0,006.
:::

## Harga dan tawarannya

Tarif API yang direncanakan adalah $0,30 per juta token input dan $1,20 per juta token output. Input dari cache berharga $0,006 per juta token, yang dicatat Moonshot 98% lebih murah dari input tanpa cache. Itu harga yang diumumkan untuk API yang belum dibuka, jadi anggap saja sebagai daftar tarif, bukan tagihan yang bisa kamu jalankan hari ini.

Moonshot menawarkan Flash untuk pekerjaan bervolume tinggi: pemrosesan dokumen, ekstraksi informasi, dan klasifikasi, plus pemakaian yang sensitif terhadap latensi seperti asisten real-time dan otomatisasi browser. Susunan favorit mereka memasangkan kedua tier, dengan K3.1 Pro merencanakan dan meninjau sementara beberapa subagent Flash menjelajahi codebase, membuat perubahan, dan menjalankan tes secara paralel. Itu pola ==orkestrator dan eksekutor== yang dituju kebanyakan setup agent, sekarang dijual sebagai dua titik harga dalam satu keluarga.

Satu detail lagi penting untuk soal di mana model ini bisa berjalan. Moonshot bilang Flash sudah diadaptasi dan dioptimalkan untuk berbagai chip, termasuk Ascend 950DT dari Huawei dan Zhenwu M890 dari Alibaba T-Head, tanpa penurunan kualitas model. Itu klaim perusahaan tanpa angka throughput yang menyertainya, tapi menandakan model ini memang dimaksudkan untuk melayani secara efisien di akselerator Tiongkok, bukan hanya di hardware Nvidia.

## Artinya buat kamu

Kalau kamu memakai aplikasi Kimi, Flash tinggal ada di sana: pilih untuk pekerjaan repetitif bervolume tinggi dan simpan Pro untuk masalah yang sulit. Kalau kamu membangun di atas API, hari ini tidak ada yang berubah. Belum ada endpoint self-serve yang bisa dipanggil dan belum ada weights yang bisa diunduh, dan Moonshot belum menerbitkan jumlah parameter atau lisensi untuk open weights yang dijanjikan. Silakan merencanakan dengan harga yang diumumkan, tapi jangan jadikan dependensi sesuatu yang jendela rilisnya hanya disebut beberapa minggu ke depan.

Moonshot juga menerbitkan daftar keterbatasannya sendiri, dan itu layak dianggap serius. Flash cenderung terlalu banyak menjelaskan, jadi tentukan panjang atau format yang kamu mau. Ia terlalu lama berpikir di usaha penalaran Max; Moonshot menyarankan Low atau High untuk pemakaian sehari-hari. Dan dalam pekerjaan file yang agentik, ia bisa menjelajahi file atau direktori di luar cakupan tugas, jadi tetapkan batas yang eksplisit di prompt atau AGENTS.md, bersama sandboxing dan kontrol persetujuan.

Yang masih belum jelas: tanggal pasti API dan weights, lisensi yang akan dibawa weights itu, dan performa model ini di luar tabel benchmark Moonshot sendiri. Harga dan jendela konteksnya adalah ceritanya. Sisanya datang saat API-nya tiba.
