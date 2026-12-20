---
title: Gemini Helium Google menggantikan Hydrogen sebulan kemudian
slug: google-gemini-helium-model-cepat
locale: id
translationGroupId: google-gemini-helium
translationStatus: reviewed
dek: Gemini Helium adalah model cepat baru Google untuk pekerjaan volume tinggi dan subagent paralel. Model ini menyamai skor tertinggi Hydrogen dengan token output jauh lebih sedikit, di harga API yang sama, dan sedang meluncur sekarang.
format: news
topics: [AI, models, Google]
author: hey.nous
publishedAt: 2026-12-20
updatedAt: 2026-12-20
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-gemini-helium.jpg
  alt: Ilustrasi bola oranye besar naik cepat di atas bola-bola navy kecil yang terhubung jejak cahaya
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Google memperkenalkan ==Gemini Helium== pada 18 Desember 2026, sedikit lebih dari sebulan setelah Hydrogen, dan memposisikannya sebagai pengganti yang lebih cepat dan efisien.
  - Pada pengaturan thinking bawaan, Google menyebut Helium menyamai skor kecerdasan tertinggi Hydrogen sambil memakai ==token output lebih dari 40% lebih sedikit==.
  - Harga API tidak berubah di $1,50 per juta token input dan $7,50 per juta token output, dengan jendela konteks 1 juta token.
  - Helium meluncur di Gemini API, AI Studio, Antigravity, Gemini for business, dan aplikasi Gemini, tempat model ini menjadi bawaan untuk agen Gemini baru.
  - Sebagian besar angka performa sejauh ini berasal dari uji Google sendiri dan benchmark pilihannya. Hasil independen masih tipis.
primarySources:
  - title: "Gemini Helium: fast AI for high-volume workloads (Google)"
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
    publishedAt: 2026-12-18
  - title: "Google announces Gemini Helium to replace Hydrogen (9to5Google)"
    url: https://9to5google.com/2026/12/18/gemini-helium/
    publishedAt: 2026-12-18
relatedSlugs: [google-gemini-4-hydrogen-agen-cepat, google-gemini-4-neon-model-tengah]
status: published
seo:
  title: Gemini Helium menggantikan Hydrogen | hey.nous
  description: Gemini Helium dari Google menyamai Hydrogen dengan token output lebih dari 40% lebih sedikit di harga sama. Di mana live, siapa yang dapat, dan apa yang belum terbukti.
---

Google mengganti model Gemini cepatnya setelah baru sebulan, dan tawarannya sederhana: sama pintarnya, jauh lebih hemat bicara.

## Apa yang terjadi

Google memperkenalkan Gemini Helium pada 18 Desember 2026, menyebutnya model untuk ==pekerjaan volume tinggi==, ==subagent paralel==, dan tugas harian yang kompleks. Model ini meneruskan Gemini Hydrogen, yang meluncur sedikit lebih dari sebulan sebelumnya. Google juga melepas nomor generasi dari namanya, jadi yang ini cukup Helium, bukan Gemini 4 Helium.

Klaim utamanya adalah efisiensi. Pada pengaturan thinking bawaan, Helium menyamai skor kecerdasan tertinggi Hydrogen sambil memakai token output lebih dari 40% lebih sedikit, menurut Google. Di Artificial Analysis Intelligence Index v5.1, skornya 55 pada level thinking xhigh, naik dari 50 untuk Hydrogen. Dalam uji coding langsung internal Google, estimasi biaya turun 20% sampai 30% pada thinking medium, dan giliran coding selesai sampai dua kali lebih cepat pada xhigh.

Google juga menyebut Helium lebih disiplin. Dalam evaluasi internalnya, model ini memangkas aksi yang tidak diminta lebih dari separuh dibanding Hydrogen, mengurangi pembacaan file berulang sebesar 54%, dan developer membatalkan atau mengembalikan editnya 40% lebih jarang. Di AutomationBench v1.5 dari Zapier, yang menguji alur kerja bisnis multi-langkah, Helium mencetak 52,0%, di atas 44% milik Hydrogen yang dilaporkan 9to5Google.

:::info Subagent
Subagent adalah model pembantu yang lebih kecil yang dikirim model besar untuk mengerjakan satu tugas terbatas, seperti mencari file atau memperbaiki satu bug, sementara model utama merencanakan dan mengoordinasikan. Helium dibangun untuk menjalankan banyak tugas seperti itu secara paralel.
:::

## Di mana bisa dipakai, dan berapa biayanya

Helium meluncur secara global di Gemini API, Google AI Studio, Google Antigravity, dan Gemini for business. Di aplikasi Gemini, model ini meluncur untuk pelanggan Google AI Pro dan Ultra, dengan pengguna gratis bisa menjangkaunya lewat pilihan model Auto, menurut 9to5Google. Model ini juga datang ke AI Mode di Google Search dan aplikasi Google Workspace untuk pelanggan Pro dan Ultra, dan menjadi model bawaan untuk agen Gemini baru.

Harga API sama seperti Hydrogen: $1,50 per juta token input dan $7,50 per juta token output, dengan jendela konteks 1 juta token. Google juga mengembalikan level thinking minimal untuk developer, ditujukan untuk routing yang sensitif latensi dan pekerjaan labeling di mana jawaban cepat dan murah lebih penting daripada penalaran dalam.

## Apa artinya buat kamu

Kalau kamu membayar Gemini per token, angka yang menarik bukan harga daftarnya, yang tidak bergerak. Angkanya adalah jumlah token output. Token output lima kali lebih mahal daripada token input di harga ini, jadi model yang mencapai hasil sama sambil menulis lebih dari 40% lebih sedikit bisa memangkas tagihan nyata meski label harganya tetap. Itu hanya berlaku kalau penghematannya muncul di beban kerjamu sendiri, jadi layak diuji sebelum kamu memindahkan rute produksi.

Kalau kamu memakai aplikasi Gemini, mungkin kamu tidak perlu melakukan apa pun. Helium datang lewat peluncuran dan pilihan Auto, dan agennya kini berjalan di atas model ini secara bawaan. Harapkan balasan lebih cepat untuk tugas multi-langkah, bukan kepribadian yang terasa berbeda.

Sinyal yang lebih besar adalah temponya. Hydrogen menjadi model cepat selama sekitar lima minggu. Google kini memperlakukan tier kecepatannya seperti rilis bergulir, yang bagus untuk kemampuan dan merepotkan bagi siapa pun yang mengunci prompt, eval, atau anggaran ke satu nama model. Siapkan rute cadangan dan jalankan ulang pemeriksaanmu sendiri saat bawaan berubah di bawahmu.

Yang masih belum jelas: Google belum menyebut kapan Hydrogen akan dipensiunkan dari API, atau kapan pengguna gratis mendapat Helium di AI Mode. Sebagian besar angka performa berasal dari uji internal Google atau benchmark yang dipilih Google untuk ditonjolkan, jadi perlakukan klaim efisiensinya sebagai menjanjikan, bukan terbukti, sampai pengujian independen menyusul.
