---
title: Hy4.1 flash Tencent terbuka, murah, bisa pakai komputer
slug: tencent-hy41-flash-model-terbuka
locale: id
translationGroupId: tencent-hy41-flash
translationStatus: reviewed
dek: Tencent merilis Hy4.1 flash sebagai open weights pada 24 Desember 2026, model multimodal 220B dengan hanya 12B aktif per token, jendela konteks 1M, dan harga API yang sama dengan Hy4 flash. Catatannya ada di lisensi dan hardware.
format: news
topics: [AI, Tencent, models]
author: hey.nous
publishedAt: 2026-12-25
updatedAt: 2026-12-25
readingMinutes: 4
cover:
  src: /assets/covers/cover-tencent-hy41-flash-open-weights.jpg
  alt: Ilustrasi bola oranye kecil yang bergerak melewati kisi navy besar berisi simpul-simpul terhubung di atas latar krem
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Tencent merilis Hy4.1 flash dan build INT4 sebagai open weights pada 24 Desember 2026, di Hugging Face, ModelScope, dan AtomGit.
  - Model ini punya 220B parameter total tapi hanya sekitar 12B aktif per token, menerima input teks dan gambar, dan mendukung jendela konteks sampai 1.048.576 token.
  - Tencent melaporkan keberhasilan tugas 74,9% di OSWorld 2.1 untuk pemakaian komputer, naik 6,8 poin dari Hy4 flash, dan bilang harga hosted-nya tidak berubah dari Hy4 flash.
  - Weights-nya memakai Tencent Hy License yang custom, bukan Apache 2.0, dengan ketentuan komersial tambahan untuk bisnis model-as-a-service besar.
  - Self-hosting adalah pekerjaan server. Resep vLLM Tencent sendiri memakai tensor parallelism di 8 GPU.
primarySources:
  - title: "tencent/Hy4.1-flash model card (Tencent Hunyuan, Hugging Face)"
    url: https://huggingface.co/tencent/Hy4.1-flash
    publishedAt: 2026-12-24
  - title: "Tencent releases Hy4.1 flash: a 220B open-weight multimodal MoE (GPUJournal)"
    url: https://gpujournal.ai/story/tencent-hy4-1-flash-open-weights-dec-24
    publishedAt: 2026-12-24
relatedSlugs: [kimi-k3-2-flash-model-cepat, tencent-hy4-bisa-melihat-dan-mengoperasikan-komputer]
status: published
seo:
  title: Hy4.1 flash Tencent open weights, konteks 1M | hey.nous
  description: Hy4.1 flash adalah model open weights 220B dengan 12B aktif per token dan jendela 1M. Harga, klaim pemakaian komputer, lisensi, dan kebutuhan hardware.
---

Tier termurah Tencent baru saja jadi jauh lebih kuat di atas kertas: ==Hy4.1 flash== keluar sebagai open weights dengan jendela sejuta token, input gambar, dan kemampuan memakai komputer, dengan harga hosted yang sama seperti model yang digantikannya.

## Apa yang terjadi

Tencent merilis Hy4.1 flash dan build terkuantisasi Hy4.1 flash-INT4 sebagai ==open weights== pada 24 Desember 2026, menerbitkannya di Hugging Face, ModelScope, dan AtomGit. Tencent menyebutnya model Hy paling hemat biaya yang pernah mereka buat.

Angka utamanya perlu diurai. Model ini punya 220B parameter total, tapi hanya sekitar ==12B aktif per token==. Pembagian itu inti desainnya: backbone mixture-of-experts 155,5B di mana setiap token mengaktifkan 16 dari 512 routed expert, ditambah tabel embedding n-gram Engram 63,5B, vision encoder 0,43B, dan drafter bawaan 0,85B untuk speculative decoding. Ia menerima input teks dan gambar, menghasilkan teks, dan mendukung jendela konteks sampai 1.048.576 token.

Tencent bilang peningkatannya datang dari post-training yang diskalakan, bukan base model baru, dengan harness agen WorkBuddy dibawa masuk ke loop reinforcement learning. Perbaikan yang diklaim ada di pekerjaan pengetahuan sehari-hari seperti slide, dokumen, dan spreadsheet, di pengembangan frontend, dan di pemakaian komputer. Di OSWorld 2.1, Tencent melaporkan tingkat keberhasilan tugas 74,9%, naik 6,8 poin dari Hy4 flash. Pemakaian komputer dengan model ini tersedia di WorkBuddy, agen desktop Tencent.

:::ringkasan
Open weights, 220B total dan sekitar 12B aktif, konteks 1M, input teks dan gambar. Skor pemakaian komputer versi Tencent sendiri adalah 74,9% di OSWorld 2.1, dan harga hosted-nya tidak berubah.
:::

## Harga, lisensi, dan hardware

Tencent bilang Hy4.1 flash dihargai sama dengan Hy4 flash. Liputan independen menyebut angkanya $0,07 per juta token input dan $0,281 per juta token output, yang murah untuk model di kelas ini. Tapi perlakukan harga per token dengan hati-hati: model yang berpikir lebih lama bisa lebih mahal per tugas selesai meski tarif tokennya sama, dan itu justru angka yang tidak ditunjukkan postingan peluncuran.

Dua batas praktis lebih penting daripada tabel benchmark. Pertama, lisensi. Weights-nya dikirim di bawah ==Tencent Hy License==, lisensi custom turunan Apache 2.0 dengan ketentuan komersial tambahan. Bisnis model-as-a-service besar butuh lisensi tertulis terpisah. Itu permisif untuk kebanyakan self-hosting, tapi bukan Apache 2.0, dan siapa pun yang berencana menjual akses sebaiknya membaca klausul komersialnya sebelum membangun di atasnya.

Kedua, hardware. Open weights bukan berarti weights untuk laptop. Resep vLLM Tencent sendiri melayani build INT4 dengan tensor parallelism di 8 GPU, dan image vLLM serta SGLang siap pakai disediakan. Dukungan Transformers masih berupa pull request yang kata Tencent akan segera digabungkan. Untuk kebanyakan tim, API hosted adalah jalur realistis hari ini, dan weights-nya adalah opsi untuk organisasi dengan infrastruktur serving sungguhan.

## Artinya buat kamu

Kalau kamu sudah memakai model tier flash yang murah untuk pekerjaan bervolume tinggi, ini tes yang lurus: harga sama dengan pendahulunya, jendela jauh lebih panjang, input gambar, dan klaim keterampilan agen yang lebih kuat. Jalankan tugasmu sendiri sebelum percaya angka OSWorld-nya, karena setiap angka kualitas sejauh ini adalah versi Tencent sendiri dan belum ada evaluasi independen.

Tencent juga terbuka soal dua keterbatasan yang layak direncanakan. Koordinasi multi-aplikasi dan alur kerja profesional khusus masih, dalam kata-kata mereka, area perbaikan aktif, jadi tugas satu aplikasi seperti navigasi web, mengisi formulir, dan menata file adalah pilihan yang lebih aman. Dan base model-nya tertinggal dari Hy4 base yang lebih besar di kebanyakan tes pengetahuan di tabel Tencent sendiri, dengan disclaimer bahwa data instruksi sintetis di mid-training bisa mendistorsi skor few-shot.

Yang masih belum jelas: hasil benchmark independen, biaya nyata per tugas selesai setelah jumlah token dihitung, dan bagaimana klausul lisensi itu akan diterapkan dalam praktik. Rilisnya sendiri solid dan bisa diverifikasi. Apakah Hy4.1 flash sebagus yang dikatakan kartu modelnya adalah bagian yang masih menunggu bukti dari luar.
