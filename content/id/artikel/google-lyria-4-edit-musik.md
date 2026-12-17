---
title: Lyria 4 Google bisa mengedit satu bagian lagu saja
slug: google-lyria-4-edit-musik
locale: id
translationGroupId: google-lyria-4-music-editing
translationStatus: reviewed
dek: Lyria 4 merencanakan kerangka lagu bertanda waktu sebelum menghasilkan audio, membangun dari rekamanmu sendiri, dan membiarkanmu mengerjakan ulang satu bagian atau instrumen. Model ini meluncur di Flow Music, Gemini API, AI Studio, dan aplikasi Gemini untuk pelanggan Ultra.
format: news
topics: [AI, models, music, Google]
author: hey.nous
publishedAt: 2026-12-17
updatedAt: 2026-12-17
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-lyria-4-music-editing.jpg
  alt: Ilustrasi linimasa lagu dengan satu bagian bercahaya diangkat dan dikerjakan ulang
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Google memperkenalkan Lyria 4 pada 15 Desember 2026. Model ini merencanakan ==kerangka lagu bertanda waktu== sebelum menghasilkan audio, untuk lagu 45 detik sampai lima menit di 48kHz.
  - Kamu bisa mulai dari rekamanmu sendiri, lalu memakai ==pengeditan bagian== dan ==pengeditan stem== untuk mengubah satu bait atau instrumen sementara sisanya tetap.
  - Model ini meluncur di Google Flow Music, Gemini API, dan Google AI Studio, plus pratinjau awal di aplikasi Gemini untuk pelanggan Google AI Ultra yang memenuhi syarat. Pengeditan di aplikasi menyusul.
  - Gemini API mematok $0,10 per permintaan, termasuk setiap giliran edit, tanpa tier gratis. Lagu jadi yang butuh beberapa edit berarti beberapa permintaan.
  - Setiap lagu hasil generate atau edit membawa watermark ==SynthID==. Klaim kualitas Google masih klaimnya sendiri, tanpa uji dengar independen yang diterbitkan saat peluncuran.
primarySources:
  - title: "Lyria 4: Evolving music generation into co-production (Google)"
    url: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/
    publishedAt: 2026-12-15
  - title: "Lyria 4: Google Releases Music Model With Song Editing (TSN)"
    url: https://tsnmedia.org/google-lyria-4-music-model/
    publishedAt: 2026-12-16
relatedSlugs: [google-nano-banana-3-lapisan-gambar, google-flow-lima-tools-artis]
status: published
seo:
  title: Lyria 4 mengedit satu bagian lagu | hey.nous
  description: Lyria 4 dari Google merencanakan lagu sebelum generate, membangun dari rekamanmu, dan mengedit bagian atau stem tertentu. Di mana live dan berapa biayanya.
---

Model musik baru Google tidak memintamu mulai dari nol saat satu bait terasa salah. Itulah inti tawaran Lyria 4.

## Apa yang terjadi

Google memperkenalkan Lyria 4 pada 15 Desember 2026, menyebutnya kolaborator di studio, bukan kotak prompt. Model musik AI awal bekerja sekali jadi: ketik prompt, dapat klip, generate ulang semuanya kalau ada yang meleset. Lyria 4 dibangun untuk bolak-balik setelah klip pertama itu.

Mekanismenya adalah ==kerangka lagu bertanda waktu==. Sebelum menghasilkan satu nada pun, model memetakan bagian dari intro dan build-up ke bait, chorus, bridge, dan outro, lengkap dengan tempo, instrumentasi, gaya, dan lirik. Lagu berdurasi 45 detik sampai lima menit dan dirender di 48kHz. Karena rencananya tetap terstruktur, kamu bisa mengarahkannya lewat percakapan dan merevisi bagian tertentu setelah mendengarkan.

Kamu juga bisa mulai dari suaramu sendiri. Unggah ketukan drum, loop gitar, garis synth, atau take vokal, dan Lyria 4 melapis instrumen baru di sekitarnya atau membangun lagu penuh yang berjangkar pada klip itu. Melodi yang disenandungkan bisa menjadi instrumen. Google mencatat batasnya per permukaan: Gemini API saat ini hanya menerima unggahan instrumental, unggahan vokal menyusul.

Lalu pengeditannya. ==Pengeditan bagian== mengerjakan ulang satu jendela, misalnya menulis ulang lirik satu bait, sementara sisa lagu tidak berubah. ==Pengeditan stem== mengekstrak, menukar, atau mengorkestrasi ulang instrumen tertentu, dan satu lagu penuh bisa berganti genre, misalnya dari Island Pop menjadi R&B. Lyria 4 juga bisa menerjemahkan lirik antar bahasa termasuk Inggris, Spanyol, Prancis, Italia, Portugis, dan Jepang sambil menjaga timbre dan melodi penyanyinya. Bahasa Indonesia tidak ada di daftar itu.

:::info Stem
Stem adalah satu lapisan lagu yang terisolasi, misalnya hanya drum, hanya bass, atau hanya vokal. Mengedit stem berarti mengubah satu lapisan tanpa menyentuh yang lain.
:::

## Di mana bisa dipakai, dan berapa biayanya

Lyria 4 meluncur di Google Flow Music, tempat kamu bisa mengedit stem dan bagian lalu mengekspor ke alur kerja DAW, plus Gemini API dan Google AI Studio. Di aplikasi Gemini, ini pratinjau awal untuk pelanggan Google AI Ultra yang memenuhi syarat, dengan kemampuan edit dan akses lebih luas dijanjikan dalam beberapa bulan ke depan. Model ini juga menuju Dream Track YouTube, meluncur sekarang di Shorts dan segera di Studio, dan dalam pratinjau privat di Gemini for business lewat API.

Untuk developer, liputan atas catatan rilis Gemini API menaruh Lyria 4 di $0,10 per permintaan pada tier berbayar, tanpa tier gratis, dan setiap giliran edit dihitung satu permintaan. Jadi harga utamanya adalah biaya satu generate atau satu edit, bukan biaya lagu jadi yang kamu iterasi lima kali.

Setiap lagu hasil generate atau edit membawa watermark audio ==SynthID== yang tidak terdengar dan bisa dicek di aplikasi Gemini atau portal deteksi Google. Soal pelatihan, Google mengatakan memakai materi yang YouTube dan Google berhak gunakan menurut ketentuannya, perjanjian mitra, dan hukum yang berlaku. Itu klaim soal hak, bukan daftar data pelatihan yang diterbitkan.

:::peringatan
Klaim kualitas suara Google adalah klaim Google sendiri. Tidak ada uji dengar independen yang diterbitkan bersama peluncuran, dan Google sendiri mendaftar batas yang masih membaik: sentuhan sangat pendek di dalam mix padat, penyesuaian mixing halus, perubahan birama yang rumit, dan pelafalan lirik di beberapa bahasa.
:::

## Artinya untukmu

Kalau kamu membuat musik, perubahan bergunanya adalah biaya iterasi dalam waktu, bukan hanya uang. Menjaga chorus yang kamu sukai sambil mengganti baitnya menghilangkan rasa mesin slot dari model-model sebelumnya. Mulai dari riff atau senandungmu sendiri juga berarti model menghias idemu, bukan mengarang yang generik.

Kalau kamu hanya memakai aplikasi Gemini, tahan ekspektasi dulu. Pelanggan Ultra mendapat musikalitas yang ditingkatkan dan unggahan audio lebih dulu, tetapi pengeditan yang membuat Lyria 4 menarik tiba belakangan. Flow Music adalah tempat alur kerja penuhnya hidup hari ini.

Yang masih belum jelas: sebagus apa hasil editnya di luar demo Google, kapan pengeditan dan akses lebih luas tiba di aplikasi Gemini, dan apakah terjemahan lirik meluas melampaui enam bahasa yang disebut. Arahnya, bagaimanapun, cocok dengan yang sudah dilakukan model gambar tahun ini. Generate sedang menjadi edit, dan musik baru saja mendapat versinya.
