---
title: Model AI menemukan celah pada kriptografi internet
slug: openai-anthropic-kelemahan-kriptografi
locale: id
translationGroupId: openai-anthropic-crypto-weaknesses
translationStatus: reviewed
dek: Pada 5 Desember 2026, OpenAI dan Anthropic mengatakan model mereka yang belum dirilis secara terpisah menemukan kelemahan pada sebagian kriptografi yang melindungi internet. Menurut mereka kelemahan itu sudah lama ada, tidak menyentuh standar post-quantum NIST, dan bukan ancaman langsung, tetapi mereka tidak menyebut algoritma yang terdampak atau mempublikasikan cara menemukannya.
format: news
topics: [AI, security, cryptography]
author: hey.nous
publishedAt: 2026-12-07
updatedAt: 2026-12-07
readingMinutes: 4
cover:
  src: /assets/covers/cover-openai-anthropic-crypto-weaknesses.jpg
  alt: Ilustrasi abstrak gembok retak yang terurai menjadi fragmen geometris, navy dan oranye di atas latar krem
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Pada 5 Desember 2026, OpenAI dan Anthropic menerbitkan pernyataan bersama yang mengatakan para peneliti di kedua perusahaan secara terpisah menemukan kelemahan pada sebagian kriptografi yang melindungi internet saat menguji model yang belum dirilis.
  - Menurut kedua perusahaan, kelemahan itu ada pada matematika yang mendasarinya dan sudah selalu ada, tidak memengaruhi standar kriptografi post-quantum NIST, dan bukan ancaman langsung bagi publik.
  - Kedua perusahaan melaporkan temuan itu kepada pemerintah AS, yang merujuk pada penemuan tersebut dalam pengumumannya pada 2 Desember yang mendesak percepatan migrasi ke kriptografi post-quantum.
  - Pernyataan itu tidak menyebut algoritma yang terdampak, tidak mempublikasikan metode, dan tidak memberi lini masa penemuan yang pasti. Kedua perusahaan mengatakan telah membatasi akses ke temuan itu dan memperketat keamanan di sekitar model-model paling mampunya.
  - Kedua perusahaan memajukan migrasi mereka sendiri ke kriptografi post-quantum, dari beberapa tahun lagi menjadi paruh pertama 2027, dengan sistem kritis selesai lebih dulu.
primarySources:
  - title: "Joint statement from Anthropic and OpenAI on recent advances in cryptography (Anthropic)"
    url: https://www.anthropic.com/news/joint-statement-cryptography
    publishedAt: 2026-12-05
  - title: "OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat' (TechCrunch)"
    url: https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/
    publishedAt: 2026-12-05
  - title: "OpenAI and Anthropic confirm their models found weaknesses in the internet's encryption (Engadget)"
    url: https://www.engadget.com/2337128/openai-and-anthropic-confirm-their-models-found-weaknesses-in-the-internets-encryption/
    publishedAt: 2026-12-05
relatedSlugs: [openai-anthropic-ai-limits, deepmind-ai-agents-rsa-1024, anthropic-denies-claude-sabotage]
status: published
seo:
  title: Model AI temukan celah kriptografi internet | hey.nous
  description: OpenAI dan Anthropic mengatakan model yang belum dirilis menemukan kelemahan kriptografi internet. Isi pernyataan 5 Desember, dan yang tidak dikatakan.
---

## What happened

Pada 5 Desember 2026, OpenAI dan Anthropic menerbitkan pernyataan bersama berisi kalimat yang sudah ditunggu dunia keamanan internet selama berhari-hari: "In recent months, while testing unreleased models, researchers at Anthropic and OpenAI separately found weaknesses in some of the cryptography that protects the internet."

Pernyataan itu singkat, dan kata-kata terpentingnya justru yang membatasinya. Kelemahan itu, kata kedua perusahaan, "are in the underlying mathematics and have always existed." Mereka menambahkan tiga penenang dalam napas yang sama: temuan itu "do not affect NIST's post-quantum standards and they aren't an immediate threat to the public."

Kedua lab mengatakan mereka segera melaporkan kelemahan itu kepada pemerintah AS dan sejak itu bekerja sama erat dengannya, termasuk soal apa yang diungkapkan dan kapan. Pemerintah, menurut pernyataan itu, merujuk pada penemuan tersebut dalam pengumumannya pada 2 Desember, ketika Office of the National Cyber Director, NSA, dan CISA mendesak operator sistem keamanan nasional untuk mempercepat migrasi ke ==kriptografi post-quantum==.

:::ringkasan
Dua lab rival, menguji model-model terpisah yang belum dirilis, secara independen menemukan kelemahan pada kriptografi yang dipakai hari ini. Mereka memberi tahu pemerintah AS lebih dulu, dan pemerintah menunjuk penemuan itu dalam seruannya pada 2 Desember untuk bergerak lebih cepat ke standar post-quantum. Menurut lab, kelemahannya sudah lama ada dan bukan ancaman langsung, tetapi mereka tidak menyebut algoritma yang terdampak.
:::

## Pekan yang mengarah ke sini

Pernyataan 5 Desember adalah publikasi terakhir dari beberapa publikasi dalam enam hari, dan urutannya penting. Pada 30 November, Anthropic menerbitkan empat makalah teoretis tentang kriptografi lattice, beserta formalisasi Lean atas hasilnya. Pernyataan 5 Desember mengatakan temuan baru itu tidak berkaitan dengan makalah-makalah tersebut.

Pada 2 Desember, lembaga-lembaga pemerintah mengeluarkan imbauannya, dan sembilan perusahaan teknologi besar, Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, dan Oracle, menerbitkan pernyataan terpisah yang mendukung panduan untuk memprioritaskan peralihan ke kriptografi post-quantum. Baik imbauan pemerintah maupun pernyataan industri itu tidak menyebut adanya penemuan saat itu.

Pernyataan 5 Desember mengisi celah itu, dan hanya celah itu. Pernyataan itu tidak menyebut algoritma, tidak menjelaskan metode, dan tidak memberi lini masa pasti kapan kelemahan itu ditemukan. Kedua perusahaan mengatakan mereka telah "restricted access to these findings, tightened security around our most capable models, and are not publishing our methods or exact discovery timelines." Mereka juga meningkatkan pengaman di sekitar model komersial dan internal mereka agar tidak membantu mengembangkan serangan baru terhadap kriptografi yang dipakai luas.

Alasan yang mereka kemukakan adalah menemukan kelemahan lebih awal memberi waktu bagi para pembela untuk bertindak. "This is best practice in cryptography: systems earn trust by surviving repeated attempts to break them," kata pernyataan itu, mengutip kriptografer peraih Turing Award Shafi Goldwasser: memperlambat riset yang sah tidak akan mencegah musuh membuat penemuan serupa.

## What it means for you

Jika Anda menjalankan sistem atau mengirim perangkat lunak, pesan praktisnya sama dengan yang disampaikan pemerintah pada 2 Desember: beralihlah ke kriptografi post-quantum lebih cepat dari rencana. Kedua lab itu melakukannya sendiri, dengan jadwal yang agresif. Keduanya mengatakan mereka "aggressively bringing forward the migration of our own systems from several years out to the first half of 2027, with critical systems finishing migration earlier."

Tidak ada dalam pernyataan itu yang menyuruh Anda mengganti kata sandi, memutar kunci hari ini, atau berhenti memakai produk tertentu. Penilaian kedua lab sendiri adalah tidak ada ancaman langsung bagi publik, dan standar baru NIST memakai prinsip matematika berbeda yang, menurut pernyataan itu, tidak memiliki kelemahan yang sama.

Temuan yang seharusnya membuat tim keamanan waspada adalah kemandiriannya. Dua tim terpisah, menguji ==model yang belum dirilis== yang terpisah, sampai pada kelas masalah yang sama. Itulah detail yang mengubah ini dari hasil satu lab menjadi bukti bahwa sistem AI kini mampu menemukan kelemahan pada matematika di balik kriptografi yang dipakai luas, dan kemampuan itu tidak hanya dimiliki satu perusahaan.

:::peringatan
Tidak ada algoritma yang disebut. Spekulasi daring sejak 5 Desember sudah menempelkan nama pada kelemahan itu, termasuk kurva eliptik tertentu, tetapi tidak satu pun muncul dalam pernyataan itu, imbauan pemerintah, atau publikasi resmi mana pun. Perlakukan setiap algoritma yang disebut sebagai dugaan yang belum terkonfirmasi sampai ada lab atau lembaga yang mengatakannya. Pernyataan itu juga tidak menyebut P = BQP, dan tidak ada yang dipublikasikan yang mengklaim hasil tersebut.
:::

Yang masih belum jelas: algoritma mana yang terdampak, seberapa parah kelemahan itu dalam praktik, kapan tepatnya kelemahan itu ditemukan, dan apakah ada lab lain yang menemukan hal yang sama. Kedua perusahaan memilih untuk tidak menjawab pertanyaan-pertanyaan itu, dan mereka mengatakan pembatasan itu disengaja, agar detailnya tidak bisa dipakai ulang. Sampai migrasi ke standar post-quantum berjalan lebih jauh, ringkasan yang jujur adalah yang disampaikan kedua lab: sesuatu yang nyata ditemukan, ini bukan keadaan darurat, dan jam untuk mengganti kriptografi lama baru saja berdetak lebih cepat.
