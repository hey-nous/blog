---
title: Google blokir Gemini dari membobol enkripsi
slug: google-gemini-pengaman-kriptanalisis
locale: id
translationGroupId: google-gemini-cryptanalysis-safeguards
translationStatus: reviewed
dek: Google DeepMind mengumumkan pada 27 Desember 2026 bahwa pengaman mulai digulirkan di Gemini Carbon dan Neon untuk menghentikan model dipakai membobol kriptografi yang dipakai luas, sementara kerja defensif dan post-quantum tetap diizinkan.
format: news
topics: [AI, security, Google]
author: hey.nous
publishedAt: 2026-12-28
updatedAt: 2026-12-28
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-gemini-cryptanalysis-safeguards.jpg
  alt: Ilustrasi gembok navy yang dilindungi cincin pagar oranye di atas latar krem
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Google DeepMind mengumumkan pada 27 Desember 2026 bahwa pengaman kriptanalisis khusus mulai digulirkan di model Gemini terbarunya, saat ini Carbon dan Neon.
  - Pagarnya menyasar pembobolan skema kriptografi yang dipakai luas, pelemahan asumsi kesulitan yang jadi fondasi kriptografi, dan penyempitan celah kelas kompleksitas yang berdampak ke kriptografi.
  - Google akan memperbarui Generative AI Prohibited Use Policy untuk menyatakan eksplisit bahwa memakai modelnya untuk mengurangi keamanan kriptografi yang dipakai luas itu dilarang.
  - Kerja defensif tetap diizinkan, termasuk memindahkan kode ke kriptografi post-quantum, tinjauan keamanan, studi buku teks, dan membuat atau memeriksa bukti matematis.
  - DeepMind memperkirakan filternya hanya menyentuh sejumlah kecil permintaan yang sangat spesifik, dan mengakui filter itu kadang bisa menolak permintaan yang seharusnya tidak ditolak.
primarySources:
  - title: "Dedicated cryptanalysis safeguards for Gemini (Google DeepMind)"
    url: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
    publishedAt: 2026-12-27
  - title: "Google rolls out Gemini safeguards to curb cryptography risks (Reuters)"
    url: https://www.reuters.com/legal/litigation/google-rolls-out-gemini-safeguards-curb-cryptography-risks-2026-12-27/
    publishedAt: 2026-12-27
relatedSlugs: [openai-anthropic-kelemahan-kriptografi, google-gemini-4-carbon-keamanan-siber]
status: published
seo:
  title: Google blokir Gemini membobol enkripsi | hey.nous
  description: DeepMind menggulirkan pengaman kriptanalisis di Gemini Carbon dan Neon. Apa yang diblokir, apa yang tetap boleh, dan apa yang belum jelas.
---

Google menarik garis tegas di dalam Gemini: modelnya boleh membantumu mempertahankan enkripsi, tapi akan menolak membantu membobol kriptografi yang menopang internet.

## Apa yang terjadi

Google DeepMind mengumumkan pada 27 Desember 2026 bahwa mereka mulai menggulirkan ==pengaman kriptanalisis== di model Gemini terbarunya, saat ini ==Carbon dan Neon==. Kriptanalisis adalah bidang yang mempelajari serangan terhadap skema kriptografi, dan alasan DeepMind blak-blakan: kemajuan terbaru menunjukkan sebagian skema yang dipakai luas ternyata tidak seaman yang dikira terhadap penyerang yang memakai AI atau komputer kuantum, dan AI mempercepat risiko itu.

Pengamannya mencakup tiga jenis permintaan: membobol skema kriptografi yang dipakai luas, melemahkan ==asumsi kesulitan== yang jadi fondasi kriptografi, dan mengurangi celah antar kelas kompleksitas komputasi dengan cara yang berdampak ke kriptografi. Bersamaan dengan itu, Google bilang akan memperbarui ==Generative AI Prohibited Use Policy== agar eksplisit menyatakan bahwa memakai modelnya untuk mengurangi keamanan kriptografi yang dipakai luas itu dilarang. Reuters, yang melaporkan pengumuman yang sama, mencatat Google tidak menyebutkan sanksi apa pun bagi pengguna yang melanggar kebijakan itu.

:::ringkasan
Tiga jenis permintaan kini masuk cakupan penolakan di Carbon dan Neon: membobol skema yang dipakai luas, melemahkan asumsi kesulitan, dan menyempitkan celah kelas kompleksitas yang berdampak ke kriptografi. Pembaruan kebijakan akan menulis larangan yang sama secara resmi.
:::

## Latar belakang Desember ini

Ini tidak datang tiba-tiba. DeepMind menunjuk advis 2 Desember dari National Security Agency, Cybersecurity and Infrastructure Security Agency, dan Office of the National Cyber Director yang mendesak migrasi yang dipercepat ke enkripsi post-quantum. Google bilang mereka bergabung dengan tujuh lab AI dan perusahaan internet lain dalam janji mendukung transisi itu, dan pengaman ini lahir setelah diskusi panjang dengan para defender dan keterlibatan pemerintah AS.

Baca urutannya baik-baik. Advis itu meminta defender bergerak lebih cepat. Jawaban Google menambahkan separuh lainnya: perlambat penggunaan ofensif modelnya sendiri selagi migrasi itu berjalan. Polanya sama seperti yang sudah diterapkan lab-lab untuk serangan siber dan penyalahgunaan CBRN, kini diperluas ke matematika di bawah enkripsi itu sendiri.

:::info Apa itu asumsi kesulitan?
Kriptografi bertumpu pada masalah yang diyakini terlalu sulit dipecahkan dalam praktik, misalnya memfaktorkan bilangan yang sangat besar. Asumsi kesulitan adalah keyakinan itu, dinyatakan secara formal. Melemahkannya berarti menunjukkan masalahnya lebih mudah dari yang diasumsikan defender, yang diam-diam bisa meruntuhkan setiap sistem yang dibangun di atasnya.
:::

## Artinya buat kamu

Kalau kamu membangun atau mengamankan perangkat lunak, berita praktisnya adalah apa yang tetap diizinkan. DeepMind bilang defender tetap bisa memakai Gemini untuk memindahkan kode ke ==kriptografi post-quantum==, mengamankan perangkat lunak dengan library kriptografi, menjalankan tinjauan keamanan, menulis ulang bagian sistem agar lebih aman, dan melakukan operasi keamanan defensif. Penggunaan akademik juga dikecualikan: studi edukasional dan buku teks tentang algoritma kriptografi dan kriptanalisis tetap jalan, begitu juga bantuan membuat dan memeriksa bukti matematis.

Buat semua orang lain, sinyalnya soal arah perjalanan. Lab besar kini memperlakukan riset matematika tertentu sebagai risiko dual-use yang butuh penolakan di level model, bukan cuma syarat layanan. DeepMind memperkirakan pagarnya hanya menyentuh sejumlah kecil permintaan yang sangat spesifik, tapi juga mengakui pagar berbasis AI untuk kerja dual-use kadang bisa menghasilkan penolakan yang tidak perlu, dan bilang mereka terus menyempurnakannya untuk mengurangi false positive.

Yang masih belum jelas: kapan bunyi kebijakannya benar-benar berlaku, karena Google tidak memberi tanggal; apakah pengamannya meluas melampaui Carbon dan Neon ke model Gemini lain; dan seberapa sering riset keamanan yang sah ikut tertolak dalam praktik. Pengumuman dan penggulirannya terkonfirmasi. Seberapa bersih garis itu bertahan adalah bagian yang belum bisa diklaim siapa pun.
