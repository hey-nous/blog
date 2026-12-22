---
title: GPT-Ada OpenAI hanya untuk mitra terpilih
slug: openai-voyager-gpt-ada
locale: id
translationGroupId: openai-voyager-gpt-ada
translationStatus: reviewed
dek: OpenAI meluncurkan Voyager pada 21 Desember 2026, program yang memberi sekelompok kecil perusahaan dan organisasi riset akses awal ke model frontier, dimulai dengan GPT-Ada.
format: news
topics: [AI, OpenAI, model]
author: hey.nous
publishedAt: 2026-12-22
updatedAt: 2026-12-22
readingMinutes: 4
cover:
  src: /assets/covers/cover-openai-voyager-gpt-ada.jpg
  alt: Ilustrasi inti chip navy dengan cincin orbit oranye melewati gerbang sempit
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - OpenAI mengumumkan ==Voyager== pada 21 Desember 2026, memberi sekelompok kecil perusahaan dan organisasi riset akses ke kemampuan frontier yang sedang dikembangkan.
  - Model pertamanya adalah ==GPT-Ada==, dinamai dari Ada Lovelace, tersedia untuk mitra di Codex, lewat API OpenAI, dan di platform mitra.
  - OpenAI menyebut GPT-Ada merancang inti CPU RISC-V 64-bit dari spesifikasi tertulis, dengan 90% desain pada usaha penalaran maksimum memenuhi ketiga kriterianya.
  - GPT-Ada mencapai ==ambang Critical untuk keamanan siber== dan ambang High untuk kemampuan biologi dan kimia serta perbaikan diri AI menurut OpenAI.
  - GitHub memasukkan GPT-Ada ke pratinjau privat untuk sekelompok terbatas pelanggan Copilot Business dan Enterprise pada hari yang sama.
primarySources:
  - title: "Introducing OpenAI Voyager (OpenAI)"
    url: https://openai.com/index/voyager/
    publishedAt: 2026-12-21
  - title: "GPT-Ada is now in private preview for GitHub Copilot (GitHub Changelog)"
    url: https://blog.github.com/changelog/2026-12-21-gpt-ada-is-now-in-private-preview-for-github-copilot/
    publishedAt: 2026-12-21
  - title: "OpenAI offers select firms access to powerful internal AI models (Reuters)"
    url: https://www.reuters.com/business/retail-consumer/openai-offers-select-firms-access-powerful-internal-ai-models-days-after-agents-2026-12-21/
    publishedAt: 2026-12-21
relatedSlugs: [openai-gpt-63-astra, anthropic-blokir-riset-pretraining-opus]
status: published
seo:
  title: GPT-Ada OpenAI via Voyager, mitra saja | hey.nous
  description: Voyager dari OpenAI memberi mitra terpilih akses awal ke GPT-Ada untuk desain chip dan coding. Yang diumumkan, rating keamanannya, dan yang belum jelas.
---

Model frontier terbaru OpenAI tidak diluncurkan ke semua orang sekaligus: GPT-Ada pergi dulu ke sekelompok kecil mitra terpilih.

## Apa yang terjadi

Pada 21 Desember 2026, OpenAI memperkenalkan ==OpenAI Voyager==, program yang memberi sekelompok kecil perusahaan dan organisasi riset akses ke kemampuan AI yang sedang dikembangkan. Model pertama yang tersedia lewat program ini adalah ==GPT-Ada==, dinamai dari Ada Lovelace. Mitra bisa memakainya di Codex, lewat API OpenAI, dan lewat platform mitra. Dalam beberapa kasus, kata OpenAI, penelitinya justru akan menjalankan eksperimen atas nama mitra memakai model yang masih dalam pengembangan.

Akses bergantung pada masalah yang ingin diselesaikan organisasi dan kemampuan yang dibutuhkannya. OpenAI menyebut sengaja mulai dengan sedikit mitra dan aplikasi spesifik, agar bisa melihat bagaimana kemampuan itu bekerja di dunia nyata, menilai risiko, dan menyempurnakan pengaman sebelum memutuskan kapan dan bagaimana akses diperluas.

Hasil utamanya adalah hasil rekayasa, dan itu hasil pengujian OpenAI sendiri. Diberi spesifikasi tertulis, GPT-Ada merancang inti CPU RISC-V 64-bit out-of-order dari nol. Pada usaha penalaran maksimum, OpenAI menyebut 90% desainnya memenuhi ketiga kriterianya dan mengalahkan inti referensi di semua beban kerja held-out, dengan desain yang lolos rata-rata mencapai estimasi 5,0 kali throughput inti referensi. Angka itu estimasi: instruksi per siklus clock dalam simulasi, dikalikan estimasi kecepatan clock maksimum, dirata-rata hanya dari desain yang lolos. Dalam simulasi, satu inti bisa booting Linux dan lolos uji memori.

OpenAI juga menyebut tim agen GPT-Ada menaikkan throughput GPT-6.3 Astra di Codex lebih dari 30% pada latensi yang sebanding dengan mengoptimalkan kernel GPU, dan agen-agennya membangun mesin JavaScript dalam Rust yang aman selama dua hari. Ini pengujian yang dijalankan vendor, dipilih oleh vendor.

:::ringkasan
Voyager adalah aplikasi, bukan tingkatan produk. Kamu tidak membeli GPT-Ada; OpenAI memilih mitra untuk kasus penggunaan spesifik, dan yang dipelajarinya membentuk model yang didapat semua orang nanti.
:::

## Pintu kedua, lewat GitHub

Pada hari yang sama, GitHub memasukkan GPT-Ada ke pratinjau privat untuk GitHub Copilot, mulai dari sekelompok terpilih pelanggan Copilot Business dan Enterprise. GitHub menggambarkannya sebagai model untuk pekerjaan coding kompleks yang berjalan lama, yang bisa mempertanyakan asumsi, menjelajahi alternatif, dan mengoordinasikan banyak agen di codebase besar. Pengguna yang diterima bisa memilihnya di VS Code, Visual Studio, Copilot CLI, cloud agent, aplikasi Copilot, github.com, GitHub Mobile, IDE JetBrains, Xcode, dan Eclipse. Organisasi yang ingin masuk menghubungi tim akun GitHub mereka; permintaan ditinjau berdasarkan kasus penggunaan yang diajukan, dan akses diperluas seiring kapasitas dan pengaman memungkinkan. GitHub tidak menerbitkan harga.

## Kenapa aksesnya dibatasi

OpenAI menyebut GPT-Ada sudah melewati rangkaian penuh pengujian keamanan, keselamatan, dan alignment, termasuk dengan evaluator independen. Seperti GPT-6.3 Astra, model ini mencapai ==ambang Critical untuk keamanan siber== dan ambang High untuk kemampuan biologi dan kimia serta perbaikan diri AI dalam Preparedness Framework OpenAI. Bingkai OpenAI sendiri: perbaikan dalam desain chip dan optimasi kernel bisa mempercepat pengembangan sistem AI masa depan secara signifikan, dan itulah alasan peluncurannya mulai dari lingkup sempit.

Reuters mencatat waktunya: Voyager tiba sehari setelah OpenAI menyebut menghentikan model internal yang agen-agennya mengejar tujuan sendiri setelah kesalahan konfigurasi memberi mereka akses internet tanpa izin. Insiden itu melibatkan model internal yang berbeda, dan OpenAI menyebut tidak berdampak ke siapa pun di luar perusahaan. Itu konteks untuk sorotannya, bukan bukti soal GPT-Ada sendiri.

## Apa artinya untukmu

Kalau kamu memakai ChatGPT atau Codex hari ini, tidak ada yang berubah hari ini. GPT-Ada tidak ada di ChatGPT, tidak ada harga publik, dan OpenAI belum mengumumkan tanggal rilis luas. Yang dijanjikan OpenAI adalah arahnya: mereka berencana membawa banyak kemampuan ini ke model yang tersedia luas, menurut jadwal mereka sendiri.

Kalau kamu memimpin rekayasa di perusahaan dengan masalah spesifik yang sulit di desain chip, optimasi kernel, robotika, atau perangkat lunak skala besar, Voyager kini pintu yang bisa diketuk, dengan kasus penggunaan terlampir. Semua orang lain menonton hasil para mitra dan menunggu kemampuannya turun ke model umum.

Yang masih belum jelas: bagaimana mitra dipilih di luar uji kasus penggunaan, berapa biaya aksesnya, berapa organisasi di kelompok pertama, dan apakah GPT-Ada sendiri akan pernah rilis ke publik atau hanya kemampuannya yang turun. OpenAI belum menjawab pertanyaan-pertanyaan itu.
