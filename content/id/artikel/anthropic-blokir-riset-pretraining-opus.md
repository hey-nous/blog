---
title: Anthropic akan memblokir Claude dari riset pretraining
slug: anthropic-blokir-riset-pretraining-opus
locale: id
translationGroupId: anthropic-blocks-pretraining-research-opus
translationStatus: reviewed
dek: Mulai model Opus berikutnya, Anthropic akan menolak bantuan untuk tahap pertama membangun large language model, dan sudah mengubah cara melatih model publiknya untuk memperlambat kemajuan di pekerjaan itu.
format: news
topics: [AI, Anthropic, keamanan]
author: hey.nous
publishedAt: 2026-12-21
updatedAt: 2026-12-21
readingMinutes: 4
cover:
  src: /assets/covers/cover-anthropic-blocks-pretraining-research-opus.jpg
  alt: Ilustrasi gerbang navy menutup jalur oranye bercahaya dari lapisan model bertumpuk
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Anthropic mengatakan pada 18 Desember 2026 bahwa mulai model Opus berikutnya, Claude akan memblokir riset ==pretraining==, tahap pertama membangun large language model.
  - Blokirnya mencakup data pretraining, tokenizer, arsitektur model, optimizer, dan scaling di semua ukuran model, untuk semua pengguna secara bawaan.
  - Pekerjaan yang diblokir akan ditampilkan ke pengguna dan dialihkan ke model Claude yang lebih lama, otomatis di aplikasi Anthropic dan lewat opt-in di API.
  - Anthropic menyebut sudah mengubah cara melatih model publik sejak Claude Fable 5.2, agar modelnya tidak maju jauh melampaui Claude Opus 5.5 di riset LLM.
  - Pekerjaan coding dan machine learning untuk model non-LLM tidak ditargetkan, dan model riset internal Anthropic tidak kena batas ini.
primarySources:
  - title: "Expanding our safeguards on AI research (Anthropic)"
    url: https://www.anthropic.com/news/expanding-safeguards-ai-research
    publishedAt: 2026-12-18
  - title: "Anthropic Claude Pretraining Block: What the Next Opus Will Refuse (Fresh Synapse)"
    url: https://freshsynapse.com/articles/anthropic-claude-pretraining-block-next-opus-2026-12-20/
    publishedAt: 2026-12-20
relatedSlugs: [openai-anthropic-batas-ai, anthropic-bantah-claude-sabotase-kerja]
status: published
seo:
  title: Anthropic blokir riset pretraining | hey.nous
  description: Opus berikutnya dari Anthropic akan memblokir riset pretraining LLM untuk semua pengguna. Apa yang tercakup, cara fallback-nya, dan apa yang tetap boleh.
---

Model Opus berikutnya dari Anthropic akan sengaja lebih buruk di satu pekerjaan dibanding model sebelumnya: membantu siapa pun membangun large language model.

## Apa yang terjadi

Dalam tulisan yang diterbitkan 18 Desember 2026, co-founder sekaligus Responsible Scaling Officer Sam McCandlish mengumumkan bahwa mulai model Opus berikutnya, Anthropic akan memblokir pekerjaan soal ==data pretraining LLM, tokenizer, arsitektur model, optimizer, dan scaling==, di semua ukuran model. Anthropic mulai dari sana, tulis McCandlish, karena menilai area itu membawa risiko terbesar.

Sebagian besar pekerjaan reinforcement learning dan kernel tidak akan diblokir di Opus berikutnya, meski ia memperkirakan akan ada blokir tambahan di model mendatang, mungkin termasuk reinforcement learning. Pekerjaan coding dan machine learning untuk model selain LLM, seperti model keuangan, sistem rekomendasi, atau alat pencegahan fraud, secara eksplisit tidak ditargetkan.

Blokirnya akan terlihat, dan pekerjaan yang diblokir akan dialihkan ke model Claude yang lebih lama, otomatis di aplikasi Anthropic dan sebagai opt-in untuk developer API. Blokir berlaku untuk semua pengguna secara bawaan, sebagian karena Anthropic menyebut sering tidak bisa tahu siapa di balik sebuah permintaan. Anthropic mengakui blokirnya tidak sempurna dan bisa menandai pekerjaan yang tidak dimaksudkan untuk diblokir, terutama yang terkait pelatihan LLM.

:::info Pretraining
Pretraining adalah tahap pertama membangun large language model, saat model belajar dari data dalam jumlah besar sebelum penyesuaian lanjutan. Blokir Anthropic menargetkan riset yang membuat tahap itu lebih efektif, bukan pemakaian biasa model yang sudah jadi.
:::

## Langkah kedua yang lebih senyap

Blokir itu hanya separuh kebijakannya. Sejak meluncurkan Claude Fable 5.2 pada November, Anthropic menyebut sudah membuat perubahan terarah pada cara melatih model yang dirilis ke publik, untuk memperlambat seberapa cepat tiap model baru membaik dalam mengembangkan ==metode pretraining, arsitektur AI, dan kernel==. Kedua langkah bertujuan menjaga model rilis agar tidak maju jauh melampaui Claude Opus 5.5 di area ini.

McCandlish membedakan kedua alat itu. Blokir bereaksi terhadap permintaan. Perubahan pelatihan adalah bagian dari modelnya sendiri dan bekerja dengan membatasi apa yang Claude tahu, bukan menargetkan cara ia bertindak. Dalam evaluasi internal Anthropic sendiri, Fable 5.2 setidaknya sama jujurnya dengan versi yang dilatih tanpa perubahan itu, dan berada dalam rentang noise untuk halusinasi, coding umum, dan pekerjaan machine learning tradisional. Itu klaim Anthropic, bukan hasil independen.

Argumennya bertumpu pada apa yang McCandlish sebut ==compute multiplier==: perbaikan algoritmik yang membuat model mencapai kemampuan yang sama dengan chip lebih sedikit. Ide menyebar lebih cepat daripada chip, menurutnya, dan multiplier yang dulu butuh lebih dari setahun untuk ditemukan manusia kini mungkin ditemukan model state-of-the-art dalam hitungan jam.

## Apa artinya untukmu

Kalau kamu memakai Claude untuk coding biasa, menulis, atau machine learning di luar LLM, Anthropic menyebut tidak ada di sini yang menargetkan pekerjaanmu, meski positif palsu di dekat pelatihan LLM mungkin terjadi. Kalau kamu meneliti cara LLM dibangun, Opus terbaru akan menolak bagian itu dan menyerahkanmu ke model yang lebih lama.

Pertanyaan yang lebih sulit adalah asimetrinya. Model riset internal Anthropic tidak punya batas ini. Jawaban McCandlish adalah kendali: penemuan yang dibuat internal bisa dijaga, diuji, dan diperlambat, sedangkan penemuan pelanggan tidak bisa. Ia juga menyebut Anthropic menunda pretraining run besar berikutnya setidaknya enam minggu, terutama untuk keamanan bobot model dan alignment, dan sedang menguji masa tunggu 14 hari sebelum memakai model frontier baru untuk riset kemampuan.

Yang masih belum jelas: Anthropic belum menyebut nama model Opus berikutnya atau memberi tanggal rilis, jadi tidak ada orang di luar perusahaan yang tahu kapan blokir ini mulai berlaku dalam praktik. Seberapa akurat blokirnya, dan seberapa banyak riset sah yang dialihkan ke model lama, juga belum teruji. Anthropic menyebut memperkirakan pendekatan ini tidak populer. Dari bukti di tulisannya sendiri, bagian itu mungkin benar.
