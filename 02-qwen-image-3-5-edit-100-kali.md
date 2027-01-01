---
title: Qwen-Image-3.5 mengedit gambar yang sama 100 kali
slug: qwen-image-3-5-edit-100-kali
locale: id
translationGroupId: qwen-image-3-5
translationStatus: reviewed
dek: Model gambar baru Alibaba berjanji hanya mengubah bagian yang Anda minta, sampai lebih dari 100 putaran edit, dengan hingga 10 gambar referensi dan transparansi bawaan.
format: news
topics: [AI, pembuatan gambar, Alibaba]
author: hey.nous
publishedAt: 2027-01-01
updatedAt: 2027-01-01
readingMinutes: 4
cover:
  src: /assets/covers/cover-qwen-image-3-5.jpg
  alt: Ilustrasi editorial 3D lembut berupa satu gambar berbingkai yang diedit sedikit demi sedikit sementara sisanya tetap sama
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Alibaba memperkenalkan Qwen-Image-3.5 pada 30 Desember 2026, satu model untuk text-to-image, image-to-image, dan pengeditan multi-putaran.
  - Qwen menyebut model ini membatasi setiap perubahan pada area yang diminta dan menjaga konsistensi tingkat piksel di bagian lain selama lebih dari 100 putaran.
  - Model ini menerima hingga 10 gambar referensi dalam satu permintaan, menghasilkan transparansi RGBA bawaan, dan merender teks dalam puluhan bahasa.
  - Model ini berjalan di Alibaba Cloud Model Studio dan QwenCloud, tanpa bobot terbuka yang diumumkan; harga internasional mulai $0,012 per gambar output 1K.
primarySources:
  - title: "Qwen-Image-3.5: From Generation to the 100th Edit (Qwen Team)"
    url: https://qwen.ai/blog?id=qwen-image-3-5
    publishedAt: 2026-12-30
  - title: "Qwen-Image-3.5 explained: 100-round image editing (The Model Atlas)"
    url: https://themodelatlas.com/blog/qwen-image-3-5-explained/
    publishedAt: 2026-12-31
relatedSlugs: [google-nano-banana-3-lapisan-gambar, google-flow-lima-tools-artis]
status: published
seo:
  title: Qwen-Image-3.5: 100 edit tanpa berubah | hey.nous
  description: Qwen-Image-3.5 dari Alibaba berjanji menjaga konsistensi tingkat piksel lewat 100+ edit gambar, 10 gambar referensi, dan transparansi bawaan. Ini yang diluncurkan dan harganya.
---

Qwen-Image-3.5 dari Alibaba dibuat untuk edit setelah edit, dengan janji bagian gambar yang tidak Anda sentuh tetap persis seperti semula.

## Apa yang terjadi

Alibaba ATH memperkenalkan ==Qwen-Image-3.5== pada 30 Desember 2026, lewat tulisan peluncuran berjudul "From Generation to the 100th Edit". Satu model menangani pembuatan text-to-image, image-to-image, dan ==pengeditan multi-putaran==. Qwen menyebut model ini menghasilkan gambar lebih cepat dari pendahulunya, mengikuti instruksi lebih tepat, dan lebih baik menjaga bagian gambar yang ingin Anda pertahankan.

Klaim utamanya adalah ==pengeditan yang konsisten==. Qwen mencatat bahwa dulu, tiga sampai lima edit saja sudah cukup membuat wajah berubah atau huruf jadi buram. Model baru ini disebut membatasi perubahan pada area yang diminta, sambil menjaga konsistensi tingkat piksel di bagian lain selama lebih dari seratus putaran. Demonya memang menonjolkan itu: surat tulisan tangan yang dibangun satu karakter demi satu karakter, kalender yang berputar melewati setiap hari di 2026 dalam komposisi tetap, dan Mona Lisa yang berganti pakaian 500 kali sementara senyum dan tangan terlipatnya tetap sama.

Tiga kemampuan lain melengkapi rilis ini. Satu permintaan menerima hingga ==10 gambar referensi==, jadi orang, pakaian, aksesori, dan latar bisa masing-masing berasal dari sumber terpisah. Model ini menghasilkan gambar RGBA secara langsung, jadi aset transparan bisa langsung masuk ke poster, slide, atau game engine tanpa langkah penghapusan latar terpisah. Model ini juga merender teks dalam puluhan bahasa, termasuk Mandarin, Inggris, Jepang, Korea, Spanyol, Portugis, Jerman, Prancis, Arab, dan Hindi, dengan mode agen yang bisa mencari konteks adegan di web.

:::ringkasan
Qwen-Image-3.5 adalah satu model cloud untuk membuat dan mengedit gambar berulang kali. Jualannya adalah kestabilan: ubah satu detail berkali-kali tanpa sisa gambar ikut berubah.
:::

## Kenapa konsistensi adalah bagian tersulit

Membuat gambar pertama yang bagus sekarang adalah separuh yang mudah dari AI gambar. Pekerjaan komersial adalah revisi: ganti mantelnya, geser logonya, sesuaikan judulnya untuk pasar lain, sisanya jangan berubah. Setiap pembuatan ulang yang diam-diam menggambar ulang seluruh bingkai memaksa Anda memeriksa lagi wajah, tangan, dan teks yang sudah Anda setujui. Model yang benar-benar mengedit di tempat mengubah putaran itu jadi mirip bekerja dengan lapisan, bahkan tanpa berkas lapisan.

Itu juga alasan demo lebih penting daripada tabel benchmark di sini. Rantai edit yang panjang adalah tempat perubahan diam-diam muncul, dan Qwen memilih menunjukkan rantai 42 sampai 500 edit, bukan gambar tunggal yang paling bagus.

## Artinya untuk Anda

Kalau Anda membuat foto produk, iklan, storyboard, atau visual media sosial, ini alat praktis untuk diuji, bukan sekadar demo. Model ini sudah tersedia di Alibaba Cloud Model Studio dan QwenCloud dengan ID model qwen-image-3-5. Harga internasional yang dilaporkan saat peluncuran adalah $0,008 per gambar input, $0,012 per gambar output 1K, dan $0,024 per gambar output 2K, jadi rantai revisi panjang cukup murah untuk dijalankan dan dibandingkan dengan alur kerja Anda sekarang.

Dua catatan. Pertama, ini model cloud tertutup: tidak ada bobot terbuka yang diumumkan, jadi gambar Anda melewati cloud Alibaba. Kedua, angka 100 putaran adalah klaim Qwen dari rantai demonya sendiri. Alibaba tidak menerbitkan tabel benchmark independen bersama rilis ini, jadi anggap konsistensi itu sesuatu yang perlu Anda verifikasi pada gambar tersulit Anda sendiri, idealnya yang ada wajah dan teks kecil, sebelum membangun ulang alur kerja di sekitarnya.

Yang masih belum jelas: seberapa kuat model ini pada wajah fotorealistik dalam rantai panjang di luar demo vendor, dan apakah bobot terbuka menyusul nanti, seperti pada beberapa rilis Qwen sebelumnya. Keduanya tidak dibahas saat peluncuran.
