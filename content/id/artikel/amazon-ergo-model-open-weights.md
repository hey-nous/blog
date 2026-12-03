---
title: Amazon rilis Ergo, model frontier open-weights pertamanya
slug: amazon-ergo-model-open-weights
locale: id
translationGroupId: amazon-ergo-open-weights-model
translationStatus: reviewed
dek: Pada 1 Desember 2026, Amazon memperkenalkan Ergo di AWS re:Invent, model 1,1 triliun parameter untuk coding dan agen AI yang bisa diunduh siapa saja. Model ini cepat, murah di Bedrock, dan sengaja bukan open source. Inilah yang benar-benar dirilis, dan apa kata cetak kecilnya.
format: news
topics: [AI, models, open weights]
author: hey.nous
publishedAt: 2026-12-03
updatedAt: 2026-12-03
readingMinutes: 4
cover:
  src: /assets/covers/cover-amazon-ergo-open-weights-model.jpg
  alt: Ilustrasi abstrak gerbang besar yang terbuka dan melepaskan blok-blok kode bercahaya, navy dan oranye di atas latar krem
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Pada 1 Desember 2026, Amazon memperkenalkan Ergo di AWS re:Invent, model 1,1 triliun parameter yang dibuat untuk software engineering dan pekerjaan agen jangka panjang, dan merilis bobotnya untuk diunduh siapa saja.
  - Ergo adalah model mixture-of-experts dengan 55 miliar parameter aktif per token, jendela konteks 1 juta token, dan output hingga 128.000 token.
  - Di Amazon Bedrock, biayanya $1 per juta token input dan $3 per juta token output, berjalan di atas 400 token output per detik pada chip Trainium3 milik Amazon.
  - Amazon menyebut Ergo menempati peringkat pertama di antara model open-weights AS pada ketujuh benchmark coding yang dilaporkannya, tetapi itu angka dari Amazon sendiri dan model ini masih tertinggal dari model tertutup terbaik.
  - Open weights bukan open source: Ergo dirilis di bawah lisensi Amazon sendiri, yang mengizinkan penggunaan komersial dan fine-tuning tetapi membawa syaratnya sendiri.
primarySources:
  - title: "Introducing Amazon Ergo: A fast, cost-effective open-weights model (About Amazon)"
    url: https://www.aboutamazon.com/amazon-ergo
    publishedAt: 2026-12-01
  - title: "Amazon releases free coding AI tool Ergo that takes on Anthropic, a company it backs (CoinDesk)"
    url: https://www.coindesk.com/markets/2026/12/02/amazon-releases-free-coding-ai-tool-ergo-that-takes-on-anthropic-a-company-it-backs
    publishedAt: 2026-12-02
relatedSlugs: [crowdstrike-aws-falcon-guardian, kimi-hosted-agents, openai-gpt-62-astra-sol]
status: published
seo:
  title: Amazon Ergo: model AI open-weights untuk coding | hey.nous
  description: Amazon merilis Ergo, model open-weights 1,1T untuk coding dan agen, di re:Invent. Spesifikasi, harga Bedrock, dan kenapa ini bukan open source.
---

## What happened

Pada 1 Desember 2026, Amazon memperkenalkan ==Ergo== di AWS re:Invent di Las Vegas, model frontier pertama yang dibangun sendiri oleh tim Amazon Frontier Model Research. Model ini adalah model penalaran agen yang dirancang untuk software engineering dan pekerjaan agen multi-langkah yang panjang, dan kabar utamanya bukan hanya kemampuannya. Kabar utamanya adalah Anda bisa mengunduh dan menjalankannya sendiri.

Ergo adalah model ==mixture-of-experts== dengan total 1,1 triliun parameter, tetapi hanya 55 miliar di antaranya yang aktif untuk setiap token. Desain itulah intinya: sebagian besar jaringan tidak bekerja pada setiap langkah, sehingga inferensi menjadi cepat dan murah. Model ini menerima konteks hingga 1 juta token dan dapat menghasilkan output hingga 128.000 token dalam sekali jalan. Model ini hanya menerima teks pada rilis ini, jadi belum bisa melihat screenshot, diagram, atau foto.

Bobotnya tersedia di Hugging Face di bawah repositori Amazon-FMR/Ergo, dalam tiga presisi: build MXFP4 sebesar 626 GB, MXFP8 sebesar 1,17 TB, dan BF16 sebesar 2,22 TB. Amazon menyebut model ini bekerja dengan vLLM dan SGLang sejak hari pertama, dan tersedia juga di Amazon Bedrock serta di Kiro, workspace developer Amazon.

## Kecepatan dan harga di Bedrock

Di Bedrock, Ergo berjalan pada chip ==Trainium3== milik Amazon sendiri dengan kecepatan lebih dari 400 token output per detik, dan biayanya $1 per juta token input dan $3 per juta token output, dengan token input yang di-cache seharga $0,03 per juta token. Amazon menyebut harga itu bukan harga perkenalan. Mode Turbo yang lebih cepat, memasangkan Trainium3 dengan chip khusus berbasis SRAM bernama Trainium3SR, dapat mencapai hingga 2.200 token output per detik, tetapi masih dalam pratinjau terbatas dan harganya belum diumumkan.

Amazon juga menyebut Ergo cepat dan murah per tugas, bukan hanya per token. Pada benchmark internal software engineering AI-nya, Ergo rata-rata membutuhkan 14,3 menit dan $1,41 per tugas, yang menurut Amazon 50 persen lebih cepat dari Kimi K3.1 Pro dengan biaya sekitar 10 persen lebih rendah. Di Bedrock, Amazon menjanjikan zero data retention: prompt dan output tidak disimpan dan tidak pernah dipakai untuk melatih model.

## Open weights, bukan open source

Perbedaan ini penting, dan Amazon berhati-hati soal itu. Ergo adalah ==open-weights==, bukan open source. Bobotnya gratis diunduh, di-fine-tune, dimodifikasi, dan dibangun menjadi produk komersial, tetapi dirilis di bawah Lisensi Open-Weights Ergo milik Amazon sendiri, bukan Apache 2.0 atau MIT. Lisensi itu membawa syaratnya sendiri, termasuk ketentuan bagi perusahaan yang ingin menawarkan model ini sebagai layanan hosted, jadi bacalah dulu sebelum membangun bisnis di atasnya.

:::info Open weights vs open source
Model open-weights mempublikasikan parameter hasil pelatihannya, sehingga siapa saja bisa mengunduh dan menjalankannya. Open source, menurut definisi Open Source Initiative, juga mensyaratkan kode yang dipakai untuk melatih dan menjalankan model serta informasi data yang cukup untuk membangun sistem yang setara. Ergo hanya merilis bobotnya, itulah kenapa Amazon menyebutnya open-weights dan bukan open source.
:::

## Benchmark-nya, dengan catatan yang menyertainya

Amazon melaporkan bahwa Ergo menempati peringkat pertama di antara model open-weights AS pada ketujuh benchmark coding yang dipublikasikannya, dan pertama atau kedua di antara semua model open-weights yang dibandingkannya. Pada DeepSWE, benchmark software engineering, Ergo mencetak 74,2 persen, kedua di antara model yang dibandingkan, di belakang Kimi K3.1 Pro. Pada FMR-Bench, kumpulan tugas nyata internal Amazon yang diambil dari bisnisnya sendiri, Ergo mencetak 65,4 pada evaluasi software engineering AI dan mengalahkan semua model open-weights yang diuji, serta generasi sebelumnya dari model tertutup, GPT-5.5 dan Opus 4.8.

Itu semua angka dari Amazon sendiri, dan belum ada kelompok independen yang selesai menguji model ini. Framing Amazon sendiri jujur soal kesenjangan itu: para eksekutifnya menyebut Ergo belum sebaik generasi terbaru model tertutup, tetapi sudah dekat. Amazon juga menyebut telah membangun infrastruktur di balik Ergo dari nol dalam 11 bulan, melakukan pretraining pada klaster GPU besar dan post-training pada campuran akselerator termasuk Trainium.

:::ringkasan
Model frontier pertama Amazon yang dibangun sendiri adalah unduhan, bukan sekadar API. Ergo adalah model coding dan agen berparameter 1,1 triliun dengan bobot terbuka, jendela konteks 1 juta token, dan harga Bedrock $1 per juta token input dan $3 per juta token output. Model ini memimpin model open-weights AS pada benchmark Amazon sendiri, tertinggal dari model tertutup terbaik, dan dirilis di bawah lisensi Amazon sendiri, bukan lisensi open-source.
:::

## What it means for you

Jika Anda menjalankan agen coding, Ergo memberi pilihan baru di ujung murah frontier: model yang bisa dipanggil lewat Bedrock seharga $1 dan $3 per juta token, atau dibawa pulang dan di-host sendiri. Unduhan terkecil 626 GB berarti self-hosting adalah pekerjaan ruang server, bukan laptop, jadi sebagian besar tim akan bertemu Ergo lewat Bedrock atau Kiro terlebih dahulu. Janji zero data retention di Bedrock adalah daya tarik praktis lainnya bagi perusahaan yang tidak ingin prompt mereka keluar dari cloud mereka.

Bagi pasar model terbuka, Ergo adalah jawaban AS atas perlombaan yang selama ini dipimpin lab Tiongkok. Kimi K3.1 Pro dari Moonshot masih mengalahkan Ergo pada beberapa grafik Amazon sendiri, dan model ini hadir saat Amazon mengonsolidasikan upaya in-house-nya di balik lebih sedikit proyek frontier. Ujian menariknya bukan benchmark minggu peluncuran. Ujiannya adalah apakah developer benar-benar me-fine-tune dan men-deploy model 626 GB, atau apakah bobot itu lebih berfungsi sebagai sinyal bahwa Amazon kini adalah pembangun model, bukan sekadar penyedia hosting model.

:::peringatan
Benchmark dalam pengumuman adalah milik Amazon sendiri, diukur pada benchmark yang dipilih Amazon, dan Ergo masih tertinggal dari model tertutup terbaru menurut pengakuan Amazon sendiri. Perhatikan juga batas pengetahuan: kartu model Hugging Face dan Bedrock memberi tanggal berbeda, Juni dan Mei 2026, jadi periksa kartu untuk versi yang Anda pakai sebelum mempercayai Ergo soal hal-hal terbaru.
:::

## What is still unclear

Evaluasi independen belum muncul, jadi peringkat sebenarnya Ergo dibandingkan GPT-6, Claude, dan Kimi K3.1 Pro masih menunggu pihak ketiga. Ketersediaan regional di Bedrock tidak tercantum dalam pengumuman, jadi periksa konsol untuk region Anda. Harga mode Turbo belum diumumkan, dan syarat lengkap Lisensi Open-Weights Ergo, terutama untuk layanan hosted, baru akan jelas setelah pengacara dan pengguna awal membacanya dalam praktik. Model ini sudah tersedia sekarang, jadi jawaban atas pertanyaan-pertanyaan itu akan datang dengan cepat.
