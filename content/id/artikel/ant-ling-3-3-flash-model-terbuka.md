---
title: Ling-3.3-flash Ant terbuka dengan lisensi MIT
slug: ant-ling-3-3-flash-model-terbuka
locale: id
translationGroupId: ant-ling-3-3-flash
translationStatus: reviewed
dek: inclusionAI milik Ant Group mengunggah Ling-3.3-flash ke Hugging Face pada 24 Desember 2026, model multimodal 560B dengan 25B aktif per token dan jendela 1M token, di bawah lisensi MIT biasa. Klaim lompatan 11 poinnya perlu dibaca lebih teliti.
format: news
topics: [AI, models, open weights]
author: hey.nous
publishedAt: 2026-12-26
updatedAt: 2026-12-26
readingMinutes: 4
cover:
  src: /assets/covers/cover-ant-ling-3-3-flash-open-weights.jpg
  alt: Ilustrasi bola kisi navy berisi simpul-simpul terhubung dengan beberapa simpul oranye menyala di atas latar krem
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - inclusionAI milik Ant Group mengunggah Ling-3.3-flash ke Hugging Face pada 24 Desember 2026, dengan model card diperbarui 25 Desember, di bawah lisensi MIT.
  - Model ini punya 560B parameter total dengan 25B aktif per token, menerima input teks, gambar, dan video, dan mendukung jendela konteks 1M token.
  - inclusionAI melaporkan skor 41 di Artificial Analysis Intelligence Index v5.1.1, naik 11 poin dari Ling-3.2-flash di skala parameter yang sama, tapi angkanya laporan sendiri.
  - Beberapa suite benchmark diubah oleh timnya sendiri, dan hanya satu hasil yang tercantum dievaluasi langsung oleh Artificial Analysis.
  - Menjalankan konteks penuh butuh delapan GPU kelas 141GB, jadi ini model server, bukan model laptop.
primarySources:
  - title: "inclusionAI/Ling-3.3-flash model card (inclusionAI, Hugging Face)"
    url: https://huggingface.co/inclusionAI/Ling-3.3-flash
    publishedAt: 2026-12-25
  - title: "Ant's inclusionAI ships Ling-3.3-flash: 560B open weights, 1M context (Chip Dispatch)"
    url: https://chipdispatch.com/articles/ant-s-inclusionai-ships-ling-3-3-flash-560b-open-weights-1m-context
    publishedAt: 2026-12-25
relatedSlugs: [tencent-hy41-flash-model-terbuka, kimi-k3-2-flash-model-cepat]
status: published
seo:
  title: Ling-3.3-flash open weights lisensi MIT | hey.nous
  description: Ling-3.3-flash Ant adalah model open weights 560B dengan 25B aktif, konteks 1M, dan lisensi MIT. Klaim skornya, catatannya, dan kebutuhan hardware.
---

Ant Group diam-diam membagikan model sekelas frontier saat Natal: ==Ling-3.3-flash== bisa diunduh di bawah lisensi MIT, dengan jendela sejuta token dan input teks, gambar, dan video.

## Apa yang terjadi

inclusionAI, inisiatif artificial general intelligence milik Ant Group, mengunggah Ling-3.3-flash ke Hugging Face pada 24 Desember 2026, dengan model card diperbarui pada 25 Desember. Ini model ==mixture-of-experts== multimodal native: 560B parameter total, dengan 25B aktif untuk setiap token, di jendela konteks 1M token.

Arsitekturnya hybrid-linear dengan 72 layer, terbagi antara 63 layer KDA dan 9 layer compressed sparse attention. Router memilih 8 dari 512 routed expert per token, ditambah satu shared expert. Model card-nya menyertakan resep serving untuk SGLang dan vLLM, model draft pendamping DSpark untuk speculative decoding, dan ringkasan konten pelatihan yang publik. Mode thinking aktif secara default dan bisa dimatikan per request.

Klaim utamanya adalah lompatannya. Di skala parameter yang sama dengan Ling-3.2-flash, inclusionAI melaporkan skor 41 di Artificial Analysis Intelligence Index v5.1.1, naik 11 poin dari 30. Mereka juga melaporkan Terminal-Bench-Science naik dari 19,1% ke 39,0%, AutomationBench-AA dari 64,4 ke 78,7, dan tingkat halusinasi di AA-Omniscience turun dari 34,7% ke 20,8%, sementara akurasi di sana hanya bergerak dari 31,8% ke 34,0%.

:::ringkasan
Open weights di bawah MIT, 560B total dan 25B aktif, konteks 1M, input teks, gambar, dan video. Angka 41 adalah angka inclusionAI sendiri, dan model card-nya sendiri menjelaskan kenapa angka itu butuh pengecekan independen.
:::

## Lisensinya bersih, skornya belum tentu

Mulai dari yang solid. Weights-nya memakai ==lisensi MIT== biasa, tanpa batas pendapatan dan tanpa klausul managed-service. Itu menonjol minggu ini: Hy4.1 flash Tencent, yang rilis sehari sebelumnya, memakai lisensi custom dengan ketentuan komersial tambahan untuk bisnis model-as-a-service besar. Ling-3.3-flash tidak meminta itu semua. Kalau kamu bisa menjalankannya, kamu bisa membangun di atasnya.

Skornya butuh lebih banyak kehati-hatian, dan inclusionAI mengatakannya sendiri di catatan evaluasi model card. Beberapa benchmark coding dan dokumen dijalankan dengan Claude Code sebagai agent harness. Timnya juga mengubah tesnya: mereka memperbaiki 32 dari 87 tugas SkillsBench dan 28 dari 108 tugas Toolathlon, menyempurnakan rubrik, memperbaiki environment, dan menambah pengaman anti-benchmark-hacking. Perubahan itu mungkin perbaikan yang adil, tapi artinya hasilnya tidak bisa dibandingkan langsung dengan run di suite aslinya. Dari hasil yang tercantum, hanya FrontierCode-AA 2.0 yang dievaluasi langsung oleh Artificial Analysis. Sisanya laporan sendiri, dan reproduksi independen belum muncul saat artikel ini ditulis.

:::peringatan
Perlakukan angka 41 sebagai klaim vendor, bukan peringkat terverifikasi. Model card-nya hanya membandingkan Ling-3.3-flash dengan pendahulunya sendiri, di suite yang sebagian diubah.
:::

## Artinya buat kamu

Buat kebanyakan pembaca, pertanyaan praktisnya adalah hardware, dan jawabannya blak-blakan. Menjalankan konteks penuh 1M token butuh delapan GPU kelas 141GB, seperti H200 atau B200, atau setup empat GPU GB300, mengikuti resep inclusionAI sendiri. Ini bukan model yang kamu jalankan di rumah. Ini model yang bisa dijalankan perusahaan dengan node GPU, atau budget cloud, tanpa meminta izin Ant atau membayar per token.

Itu tetap berarti. Model berlisensi MIT di skala ini, dengan input video dan jendela sejuta token, memberi tim opsi self-hosted yang kredibel untuk pekerjaan dokumen panjang dan multimodal, dan menekan setiap lab yang masih bersembunyi di balik lisensi custom. Ringkasan konten pelatihannya adalah nilai tambah yang lebih kecil tapi nyata buat tim yang harus menjawab pertanyaan provenans.

Yang masih belum jelas: tidak ada harga API hosted di model card-nya, jadi siapa pun yang tidak bisa self-host belum punya cara resmi untuk membeli akses. Dan sampai penguji independen menjalankan benchmark yang tidak diubah, tidak ada orang di luar Ant yang tahu seberapa banyak lompatan 11 poin itu bertahan saat bertemu harness orang lain.
