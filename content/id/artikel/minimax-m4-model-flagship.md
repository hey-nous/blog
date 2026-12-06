---
title: MiniMax M4: model 2,74T yang lahir dari keterbatasan chip
slug: minimax-m4-model-flagship
locale: id
translationGroupId: minimax-m4-flagship-model
translationStatus: reviewed
dek: Pada 3 Desember 2026, MiniMax meluncurkan M4, model 2,74 triliun parameter yang dirancang untuk berjalan di chip dalam negeri Tiongkok, bukan chip Nvidia. Model ini cepat, murah dipanggil, dan bobot terbukanya masih janji, bukan unduhan.
format: news
topics: [AI, models, open weights]
author: hey.nous
publishedAt: 2026-12-06
updatedAt: 2026-12-06
readingMinutes: 4
cover:
  src: /assets/covers/cover-minimax-m4-flagship-model.jpg
  alt: Ilustrasi abstrak tumpukan lapisan model bercahaya yang menjulang dari sebuah chip komputer, navy dan oranye di atas latar krem
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Pada 3 Desember 2026, MiniMax meluncurkan M4, model mixture-of-experts multimodal dengan total 2,74 triliun parameter, 66 miliar aktif per token, dan jendela konteks 1 juta token.
  - M4 dirancang untuk berjalan di chip dalam negeri Tiongkok, termasuk Huawei Ascend 950DT, memakai desain sparse attention baru bernama MSA2 yang memangkas kebutuhan memori per token.
  - Model ini sudah tersedia di API MiniMax seharga $0,80 per juta token input dan $3,10 per juta token output, tetapi bobot terbukanya belum dirilis.
  - MiniMax berjanji akan merilis bobotnya setelah evaluasi keamanan internal dan pihak ketiga, yang diharapkan selesai dalam beberapa minggu ke depan.
  - MiniMax juga mengklaim M4 berhasil membobol skema kriptografi dan menemukan kerentanan selama pengembangan, dan versi publiknya sengaja dikurangi kemampuan keamanannya. Klaim itu berasal dari MiniMax sendiri dan belum diverifikasi pihak independen.
primarySources:
  - title: "MiniMax M4: The Intelligence Frontier Under Compute Constraints (MiniMax)"
    url: https://www.minimax.io/blog/m4
    publishedAt: 2026-12-03
  - title: "MiniMax launches M4 flagship model with million-token context and domestic chip support (TechNode)"
    url: https://technode.com/2026/12/04/minimax-launches-m4-flagship-model-with-million-token-context-and-domestic-chip-support/
    publishedAt: 2026-12-04
  - title: "MiniMax-AI/MiniMax-M4 technical-report repository (GitHub)"
    url: https://github.com/MiniMax-AI/MiniMax-M4
    publishedAt: 2026-12-03
relatedSlugs: [amazon-ergo-open-weights-model, glm-5-4-loop-transformer, kimi-hosted-agents]
status: published
seo:
  title: MiniMax M4: model 2,74T dari keterbatasan chip | hey.nous
  description: MiniMax meluncurkan M4, model 2,74T yang dirancang untuk chip dalam negeri Tiongkok. Spesifikasi, harga API, dan kenapa bobotnya belum dirilis.
---

## What happened

Pada 3 Desember 2026, MiniMax memperkenalkan ==MiniMax M4==, model flagship barunya, dan menyebutnya "model paling cerdas yang pernah kami latih." Model ini adalah mixture-of-experts multimodal dengan total 2,74 triliun parameter, 66 miliar di antaranya aktif untuk setiap token, dan jendela konteks 1 juta token. Model ini ditujukan untuk pekerjaan software engineering jangka panjang, riset, computer use, dan produksi kreatif, dan MiniMax menyebutnya berada "di garis depan kecerdasan model Tiongkok maupun open-source."

M4 sudah tersedia sekarang lewat API MiniMax, langganan M Plan, dan MiniMax Code, agen coding-nya. Model ini juga muncul di hari yang sama di AI Gateway milik Vercel. Yang belum tersedia adalah model itu sendiri: bobotnya belum bisa diunduh, dan MiniMax menyebut bobot itu akan menyusul setelah evaluasi keamanan internal dan pihak ketiga, yang diharapkan selesai "dalam beberapa minggu ke depan."

## Dirancang untuk chip dalam negeri

Cerita teknisnya adalah inti peluncuran ini. MiniMax menyebut merancang M4 agar berjalan efisien di berbagai keluarga chip, dan menyebut Huawei Ascend 950DT serta T-Head Zhenwu M890 SuperNode di antara chip yang dipakai. Alasannya jelas: memori high-bandwidth langka bagi lab Tiongkok, sehingga model ini harus dibentuk mengikuti keterbatasan itu, bukan mengikuti perangkat keras Nvidia.

Pusatnya adalah mekanisme attention baru, ==MSA2== (MiniMax Sparse Attention 2), yang dipakai di seluruh 68 lapisan attention M4. MiniMax menyebut MSA2 memangkas kebutuhan KV cache per token hingga empat kali lipat dibanding versi sebelumnya, sementara throughput prefill naik 4,48 kali dan throughput decoding naik 8 kali. Sistem pendampingnya, MFlashKV, memindahkan sebagian besar KV cache ke SSD saat decoding, dan hanya menyimpan blok yang sedang aktif beserta indeksnya di memori.

Perusahaan menerjemahkan itu ke dalam perbandingan yang mencolok: pada kecepatan 100 token per detik per pengguna, M4 di Huawei 950DT menghasilkan throughput tiga kali lipat Kimi K3.1 yang berjalan di GB300, chip tercanggih Nvidia, padahal 950DT hanya punya setengah kapasitas memori GB300 dan 13 persen komputasinya. Itu adalah perbandingan MiniMax sendiri, memakai data benchmark Kimi yang dikutipnya dari SemiAnalysis, bukan pengujian independen.

MiniMax juga menyebut versi awal M4 ikut membantu membangun M4 sendiri, mengambil bagian dalam penyusunan data reinforcement learning, pekerjaan infrastruktur, dan pemantauan, dengan porsi sekitar 15 persen dari total komputasi riset. Pada Posttrain Bench v1.2, pengujian kemampuan post-training, M4 mencetak 38,2, yang menurut MiniMax terus mendekati model frontier tertutup.

## API sekarang, bobot menyusul

Memanggil M4 seharga $0,80 per juta token input dan $3,10 per juta token output, dengan input yang di-cache seharga $0,05 per juta token. MiniMax menyebut itu harga paling kompetitif di antara model flagship. Penalaran selalu aktif, dengan pengaturan upaya yang lebih rendah untuk menukar sebagian penalaran dengan latensi yang lebih kecil.

Soal open-weights, pengumumannya menjadi hati-hati. Catatan rilis MiniMax menyebut M4 sebagai "New Open-Weight Flagship," dan halaman mitra menggambarkannya sebagai model open-weight, tetapi repositori GitHub yang diterbitkan bersama peluncuran hanya berisi laporan teknis 78 halaman dan kalimat "We will release the weights soon." Sampai berkas dan lisensinya benar-benar muncul, "open-weight" menggambarkan niat, bukan unduhan. Syarat lisensi untuk bobot yang akan datang belum dipublikasikan, dan MiniMax belum menyebut apakah ada negara yang dikecualikan, seperti yang pernah terjadi pada lisensi model sebelumnya.

:::info Mixture-of-experts, dalam satu paragraf
Model mixture-of-experts membagi jaringannya menjadi banyak sub-jaringan spesialis dan hanya mengaktifkan beberapa di antaranya untuk setiap token. M4 punya total 2,74 triliun parameter tetapi hanya menyalakan 66 miliar per token, sehingga sebagian besar model tidak bekerja pada setiap langkah. Begitulah cara model yang sangat besar bisa tetap cepat dan murah dijalankan, dan kenapa angka parameter aktif lebih penting daripada angka total saat membandingkan biaya.
:::

## Benchmark-nya, dengan catatan yang menyertainya

Pada benchmark, laporan MiniMax sendiri menempatkan M4 di puncak kelompok open-weight, dan indeks independen Artificial Analysis edisi 4 Desember memberi M4 skor 47, sejajar dengan Kimi K3.1 Pro sebagai model open-weight teratas. MiniMax sendiri jujur soal kesenjangan ke frontier tertutup, menulis bahwa "kesenjangan yang substansial tetap ada dibandingkan model luar negeri terbaik." Perlakukan M4 sebagai opsi open-weight terkuat pada pengujian sejauh ini, bukan sebagai tandingan model proprietary terbaik.

Peluncuran ini juga disertai sebuah demonstrasi: MiniMax memberi M4 waktu 24 jam dan direktori kosong, lalu memintanya membangun browser desktop grafis dari nol, tanpa Chromium, WebKit, atau engine apa pun yang sudah ada. Lewat lebih dari 4.000 pemanggilan tool, model ini menulis 120.000 baris Rust, termasuk engine JavaScript sepanjang 32.000 baris, dan browser hasilnya mencetak 100 dari 100 pada tes kompatibilitas Acid3. Itu demonstrasi, bukan benchmark, tetapi menunjukkan jenis pekerjaan agen jangka panjang yang menjadi sasaran M4.

:::ringkasan
MiniMax M4 adalah model 2,74 triliun parameter yang dirancang untuk berjalan di chip dalam negeri Tiongkok, memakai desain sparse attention baru untuk menyiasati memori high-bandwidth yang langka. Model ini sudah tersedia di API MiniMax seharga $0,80 per juta token input dan $3,10 per juta token output, dan memimpin kelompok open-weight pada benchmark yang dilaporkan sejauh ini. Bobotnya sendiri belum dirilis, dan MiniMax berharap merilisnya dalam beberapa minggu setelah evaluasi keamanan.
:::

## What it means for you

Jika Anda membangun dengan model, M4 adalah flagship murah yang baru untuk dipanggil: $0,80 dan $3,10 per juta token lebih murah dari sebagian besar harga frontier, dan jendela konteks 1 juta token cocok untuk sesi coding panjang dan pekerjaan agen. Model ini juga ada di AI Gateway Vercel, jadi Anda bisa mencobanya tanpa akun MiniMax. Tetapi jika Anda menunggu untuk mengunduh dan men-host-nya sendiri, belum ada yang berubah hari ini. Bobotnya adalah janji dengan horizon beberapa minggu, dan lisensinya belum diketahui.

Bagi perlombaan model terbuka, M4 adalah cerita open-weights besar kedua dalam seminggu, setelah Ergo dari Amazon pada 1 Desember, dan menunjukkan pusat gravitasi yang bergeser: rekayasa paling menarik dalam peluncuran ini bukan jumlah parameternya, melainkan upaya membuat model frontier berjalan baik di perangkat keras non-Nvidia. Saham MiniMax yang tercatat di Hong Kong naik sekitar 17 persen sehari setelah pengumuman, yang menunjukkan pasar membacanya dengan cara yang sama.

:::peringatan
Jangan perlakukan M4 sebagai model open-weight dulu. Bobotnya belum dipublikasikan, lisensinya belum dipublikasikan, dan label "open-weight" pada catatan rilis serta halaman mitra mendahului repositori yang sebenarnya. Selain itu, klaim keamanan siber dalam tulisan MiniMax adalah penjelasan perusahaan sendiri, bukan temuan yang terverifikasi, dan versi publik M4 sengaja dikurangi kemampuan keamanan sibernya, jadi jangan menguji pekerjaan keamanan ofensif terhadap API publik dan berharap mendapatkan model yang lengkap.
:::

## What is still unclear

Pertanyaan terbukanya sempit dan konkret: kapan bobot itu benar-benar muncul, dengan lisensi apa, dan apakah ada negara yang dikecualikan. MiniMax juga menyebut akan menawarkan edisi Cyber M4 yang terpisah kepada lembaga riset keamanan yang memenuhi syarat, tanpa tanggal dan tanpa proses akses yang dipublikasikan. Evaluasi independen di luar skor indeks pertama belum muncul, jadi peringkat sebenarnya M4 dibandingkan GPT-6, Claude, dan Kimi K3.1 Pro masih menunggu pihak ketiga. Model ini sudah tersedia sekarang lewat API, jadi jawaban atas pertanyaan-pertanyaan itu akan datang dengan cepat.
