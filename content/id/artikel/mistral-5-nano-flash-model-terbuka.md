---
title: Mistral 5 Nano menjalankan model frontier di satu GPU
slug: mistral-5-nano-flash-model-terbuka
locale: id
translationGroupId: mistral-5-nano-flash-open-weights
translationStatus: reviewed
dek: Mistral merilis Mistral 5 Nano dan Flash sebagai pratinjau open-weight pada 17 Desember 2026, dilatih bersama NVIDIA. Nano muat di satu H100 atau H200, Flash membidik DeepSeek dan Qwen, dan keduanya punya pengecualian lisensi yang wajib dibaca.
format: news
topics: [AI, models, open weights, Mistral]
author: hey.nous
publishedAt: 2026-12-18
updatedAt: 2026-12-18
readingMinutes: 4
cover:
  src: /assets/covers/cover-mistral-5-nano-flash-open-weights.jpg
  alt: Ilustrasi inti model kecil bercahaya di atas satu chip GPU di samping model bertumpuk yang jauh lebih besar
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Mistral merilis pratinjau Mistral 5 Nano (95,2 miliar parameter, 6,7 miliar aktif) dan Mistral 5 Flash (422,1 miliar, 24,1 miliar aktif) pada 17 Desember 2026, dilatih bersama NVIDIA lewat Nemotron Coalition.
  - Nano dinilai bisa jalan di satu NVIDIA H100 atau H200. Flash butuh delapan H100, empat H200, atau dua GPU B200 atau B300 untuk self-hosting.
  - Mistral melaporkan Flash di 40,4 dan Nano di 35,7 pada Artificial Analysis Intelligence Index, dekat dengan DeepSeek V4.1 Flash di 40,6. Itu skor laporan pembuatnya, bukan uji independen.
  - Harga API pratinjau adalah $0,21 per juta token input dan $0,60 output untuk Flash, tepat setengahnya untuk Nano. Bobotnya ada di Hugging Face.
  - Lisensi MIT modifikasinya gratis untuk kebanyakan penggunaan, tetapi bisnis model-as-a-service dan grup berpendapatan di atas $1 miliar per tahun butuh lisensi komersial terpisah.
primarySources:
  - title: "Mistral 5. Nano and Flash (Mistral)"
    url: https://mistral.ai/news/mistral-5/
    publishedAt: 2026-12-17
  - title: "Mistral drops Mistral 5 Flash and Nano as open weights (GPUJournal)"
    url: https://gpujournal.ai/story/mistral-5-flash-nano-nemochonk-open-weights-dec-17
    publishedAt: 2026-12-17
relatedSlugs: [mistral-large-4-le-chonk, deepseek-v41-flash-1214-agen-komputer]
status: published
seo:
  title: Mistral 5 Nano dan Flash open-weight | hey.nous
  description: Mistral 5 Nano memuat model kelas frontier di satu GPU dan Flash membidik DeepSeek. Spesifikasi, harga, lisensi, dan yang masih pratinjau.
---

Model terbuka baru Mistral membawa satu klaim utama: kecerdasan kelas frontier tidak lagi butuh mesin sebesar frontier, dan yang lebih kecil dari pasangan ini jalan di satu GPU saja.

## Apa yang terjadi

Mistral mengumumkan pratinjau keluarga Mistral 5, dijuluki NemoChonks, pada 17 Desember 2026. ==Mistral 5 Nano== punya 95,2 miliar parameter dengan 6,7 miliar aktif per token. ==Mistral 5 Flash== punya 422,1 miliar dengan 24,1 miliar aktif. Keduanya model mixture-of-experts, menerima input teks dan gambar, dan membawa jendela konteks sekitar satu juta token.

Bagian yang tidak biasa adalah siapa yang membangunnya. Keduanya dilatih bersama oleh Mistral dan NVIDIA lewat Nemotron Coalition, di DSX AI Factory Platform milik NVIDIA, lalu di-post-training oleh Mistral sendiri. NVIDIA bukan lagi sekadar perusahaan yang menjual chip ke Mistral. Data dan tim pretraining-nya ada di dalam model.

Mistral bilang Flash menyamai model terbaru dari DeepSeek, GLM, dan Qwen pada ukuran yang jauh lebih kecil, dan melaporkan skor 40,4 di Artificial Analysis Intelligence Index. Nano mencetak 35,7 di indeks yang sama menurut laporan Mistral. Sebagai pembanding, tabel perbandingannya menempatkan DeepSeek V4.1 Flash 1214 di 40,6, sedikit di depan Flash.

:::peringatan
Skor itu datang dari pengumuman dan model card Mistral sendiri. Belum ada evaluasi independen yang diterbitkan saat peluncuran, dan kedua model berlabel pratinjau. Anggap peringkatnya klaim yang perlu diverifikasi, bukan hasil final.
:::

## Perangkat kerasnya adalah judulnya

Bobot Nano sekitar 63 GB dalam format 4-bit terkompresi, dan model card Mistral bilang model ini jalan di satu NVIDIA H100 atau H200. Itu tetap GPU data center, bukan kartu gaming, tetapi satu kartu, bukan satu rak. Flash ujung sebaliknya: bobot sekitar 258 GB, butuh delapan H100, empat H200, atau dua GPU B200 atau B300 yang lebih baru.

Pembagian itu strateginya. Nano untuk tim yang ingin menjalankan model mumpuni di infrastruktur sendiri, termasuk kerja pertahanan siber yang banyak disorot Mistral. Flash untuk beban coding dan agen yang lebih berat, yang biasanya membuatmu menyewa model terbuka Tiongkok yang jauh lebih besar atau membayar API tertutup.

Harganya mengikuti pembagian yang sama. Di masa pratinjau, Flash berharga $0,21 per juta token input dan $0,60 per juta token output di API Mistral, dengan input ter-cache $0,025. Nano tepat setengahnya di tiap baris. Bobotnya bisa diunduh dari Hugging Face, dan kedua model juga ada di OpenRouter serta Mistral Vibe untuk pengguna berbayar.

## Artinya buat kamu

Kalau kamu self-hosting, Nano yang pertama diuji. Model satu kartu di kelas ini mengubah hitungan deployment privat, tempat data tidak boleh keluar gedung dan node multi-GPU sebelumnya jadi tiket masuknya. Jebakan hari pertamanya ada di serving: model ini butuh fork vLLM milik Mistral sendiri, bukan vLLM upstream, jadi siapkan waktu integrasi.

Baca lisensinya sebelum membangun bisnis di atasnya. ==Mistral 5 Ecosystem Open-Weight License== adalah lisensi MIT modifikasi, gratis dipakai, diubah, dan di-deploy untuk kebanyakan orang. Tetapi kalau kamu menjalankan bisnis model-as-a-service, atau grupmu berpendapatan lebih dari $1 miliar dalam 12 bulan, kamu butuh lisensi komersial terpisah dari Mistral dulu. Menjalankan bobotnya untuk kerjamu sendiri aman. Menjual inferensinya adalah pengecualiannya.

Yang masih belum jelas: kapan pratinjau ini jadi rilis final, apa yang berubah setelah hasil red-teaming eksternal tiba awal Januari, dan apakah benchmark independen mengonfirmasi angka Mistral. Mistral juga memperingatkan modelnya bisa berhalusinasi dan lebih lemah di bahasa di luar daftar dukungannya, jadi uji dalam bahasamu sendiri sebelum memercayakannya untuk kerja produksi.
