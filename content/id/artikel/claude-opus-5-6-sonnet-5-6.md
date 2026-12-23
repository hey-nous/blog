---
title: Claude Opus 5.6 dan Sonnet 5.6 rilis, gratis juga dapat
slug: claude-opus-5-6-sonnet-5-6
locale: id
translationGroupId: claude-opus-5-6-sonnet-5-6
translationStatus: reviewed
dek: Anthropic meluncurkan Claude Opus 5.6 dan Sonnet 5.6 pada 21 Desember 2026 dengan harga yang sama seperti generasi 5.5, menjadikan Sonnet 5.6 model bawaan paket gratis, dan merilis keduanya dengan pengaman yang lebih ketat.
format: news
topics: [AI, Anthropic, model]
author: hey.nous
publishedAt: 2026-12-23
updatedAt: 2026-12-23
readingMinutes: 4
cover:
  src: /assets/covers/cover-claude-opus-5-6-sonnet-5-6.jpg
  alt: Ilustrasi dua bola model bercahaya, satu besar navy dan satu lebih kecil oranye, di atas lanskap krem
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Anthropic meluncurkan Claude Opus 5.6 dan Claude Sonnet 5.6 pada 21 Desember 2026 untuk coding, analisis, dan desain, dengan harga yang tidak berubah.
  - Sonnet 5.6 kini menjadi model bawaan paket gratis Claude, dan kedua model tersedia di semua paket berbayar, AWS, Google Cloud, dan Microsoft Foundry.
  - Opus 5.6 berharga $4 per juta token masukan dan $20 per juta token keluaran; Sonnet 5.6 berharga $2 dan $10.
  - Keduanya dilengkapi pengaman kuat untuk biologi, keamanan siber, dan kriptografi, dan Opus 5.6 juga memblokir riset pretraining LLM.
  - Anthropic menyebut menahan rilis umum Opus 5.6 untuk memperkuat perlindungan itu, dan mengakui pengamannya mungkin memblokir sebagian pekerjaan yang sah pada awalnya.
primarySources:
  - title: "Introducing Claude Opus 5.6 and Claude Sonnet 5.6 (Anthropic)"
    url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
    publishedAt: 2026-12-21
  - title: "Anthropic's New Claude Models Can Design 3D Objects (MacRumors)"
    url: https://www.macrumors.com/2026/12/21/anthropic-claude-opus-5-6/
    publishedAt: 2026-12-21
relatedSlugs: [openai-voyager-gpt-ada, anthropic-blokir-riset-pretraining-opus]
status: published
seo:
  title: Claude Opus 5.6 dan Sonnet 5.6 rilis | hey.nous
  description: Claude Opus 5.6 dan Sonnet 5.6 rilis dengan harga sama, Sonnet gratis sebagai bawaan, dan pengaman lebih ketat. Yang berubah dan yang perlu diawasi.
---

Model Claude terbaru Anthropic tidak berada di balik undangan: Opus 5.6 dan Sonnet 5.6 rilis untuk semua orang pada 21 Desember, dan model yang lebih murah kini gratis sebagai bawaan.

## Apa yang terjadi

Anthropic mengumumkan ==Claude Opus 5.6== dan ==Claude Sonnet 5.6== pada 21 Desember 2026, menyebut keduanya jauh lebih cerdas untuk coding, analisis, dan desain. Opus 5.6 digambarkan sebagai peningkatan besar dari Opus 5.5, lebih teliti membaca sumber secara mendalam dan memeriksa pekerjaannya, dengan kemajuan khusus pada visi dan kesadaran spasial: membangun simulasi dan visualisasi, pekerjaan web front-end, membaca grafik dan dokumen padat, menghasilkan model 3D, serta membuat gambar dan videonya sendiri dengan menulis perangkat lunak.

Sonnet 5.6 adalah model untuk pekerjaan sehari-hari. Anthropic menyebutnya jauh lebih baik dari Sonnet 5.5, lebih bisa diandalkan untuk pekerjaan bervolume tinggi, dan lebih jernih dalam percakapan sehari-hari menurut penguji awal. Kini ia menjadi ==model bawaan paket gratis== di claude.ai.

Kedua model tersedia di semua paket dan permukaan Claude berbayar, serta lewat Amazon Web Services, Google Cloud, dan Microsoft Foundry. Pengembang bisa memakainya di Claude Platform sebagai claude-opus-5-6 dan claude-sonnet-5-6. Harganya tidak berubah: Opus 5.6 $4 per juta token masukan dan $20 per juta token keluaran, Sonnet 5.6 $2 dan $10. Keduanya juga mulai tersedia di Claude Duet, agen proaktif Anthropic, dan kemampuan spasialnya menggerakkan Claude 3D Builds, jenis artefak baru tempat kamu mendeskripsikan sebuah objek dan Claude membangun model 3D yang bisa disempurnakan dan diekspor untuk dibuat atau dicetak 3D.

Selama liburan, Anthropic menaikkan batas penggunaan hingga 2x untuk paket Pro, Max, Ultra, Team, dan Enterprise berbasis kursi yang memenuhi syarat, dari 21 Desember sampai 3 Januari pukul 16.00 PT, untuk akun yang dibuat sebelum 21 Desember pukul 10.00 PT.

:::ringkasan
Harga sama, akses lebih luas. Paket gratis mendapat Sonnet 5.6 sebagai bawaan, paket berbayar mendapat kedua model, dan pengembang tetap memakai tabel harga 5.5.
:::

## Lebih kuat, dengan rem yang lebih ketat

Separuh lain dari peluncuran ini adalah pengaman. Anthropic menyebut menahan rilis umum Opus 5.6 untuk memperkuat perlindungan di area berisiko tinggi. Klasifier pada kedua model mencakup biologi, keamanan siber, dan kriptografi, dan dalam kebanyakan kasus mengalihkan permintaan yang terflag ke model yang lebih lama sambil memberi tahu pengguna. Opus 5.6 menambah klasifier yang memblokir riset ==pretraining LLM==, mencakup data pretraining, tokenizer, arsitektur, optimizer, dan scaling. Anthropic memperkirakan itu terpicu pada kurang dari 0,1% sesi. Sonnet 5.6 tidak punya klasifier itu.

Anthropic terbuka soal tarik-menariknya: pengaman saat ini konservatif dan mungkin mencegah sebagian pengguna melakukan pekerjaan yang berharga. Perusahaan itu menyebut lebih memilih mulai terlalu ketat lalu mempersempitnya seiring turunnya false positive. Soal biologi, Anthropic menyebut Opus 5.6 tanpa pengaman memenuhi ambang CB-2, artinya ia bisa menyediakan keahlian langka yang dibutuhkan tim dengan sumber daya besar untuk membangun senjata kimia atau biologi baru. Permintaan biologi yang terblokir di Opus 5.6 dialihkan ke Opus 5, dan di Sonnet 5.6 ke Sonnet 5.5.

Tabel benchmark itu milik Anthropic sendiri, pada pengaturan usaha tertinggi tiap model kecuali dicatat lain. Pada AA Intelligence Index v5.1 di tabel itu, Opus 5.6 mendapat skor 65 dan Sonnet 5.6 skor 59, berbanding 61 untuk GPT-6.3 Astra dan 59 untuk Gemini 4 Neon. Perlakukan angka itu sebagai laporan vendor, bukan verifikasi independen.

:::peringatan
Thinking selalu menyala untuk kedua model 5.6 di API, dan permintaan yang mematikannya mengembalikan error. Jika integrasimu mematikan thinking, uji dulu sebelum mengganti string model.
:::

## Artinya untukmu

Jika kamu memakai Claude gratis, kamu sudah mendapat peningkatannya: Sonnet 5.6 adalah bawaanmu, tidak perlu tindakan apa pun. Jika kamu berlangganan, kedua model sudah ada di aplikasi sekarang, dan kenaikan batas liburan berjalan sampai 3 Januari. Jika kamu membangun di atas API, tabel harganya tidak berubah, tetapi periksa dua hal sebelum bermigrasi: perilaku thinking yang selalu menyala, dan apakah beban kerjamu menyentuh area yang diamankan, tempat permintaan bisa mendarat di model lama dengan pemberitahuan.

Yang masih belum jelas: seberapa sering klasifier baru itu salah tembak pada pekerjaan biasa di biologi, matematika, dan keamanan, dan seberapa cepat Anthropic mempersempitnya. Anthropic berjanji bekerja cepat soal false positive, tetapi belum menerbitkan jadwalnya. Artefak 3D Builds juga baru, jadi seberapa bagus model ekspornya di luar demo Anthropic masih pertanyaan terbuka.
