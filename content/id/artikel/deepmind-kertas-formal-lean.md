---
title: Gemini 4 DeepMind ubah 28.000 makalah jadi kode Lean
slug: deepmind-kertas-formal-lean
locale: id
translationGroupId: deepmind-formal-papers
translationStatus: reviewed
dek: Google DeepMind diam-diam menerbitkan Formal Papers di GitHub: formalisasi Lean 4 dari sekitar 28.000 makalah matematika dan ilmu komputer, dibuat secara otonom oleh Gemini 4. Setiap bukti dicek mesin, tapi DeepMind memperingatkan terjemahan dari makalah ke kode masih bisa salah.
format: news
topics: [AI, riset, matematika]
author: hey.nous
publishedAt: 2026-12-09
updatedAt: 2026-12-09
readingMinutes: 4
cover:
  src: /assets/covers/cover-deepmind-formal-papers-lean.jpg
  alt: Ilustrasi editorial 3D lembut berupa tumpukan lembar makalah yang terlipat menjadi blok-blok geometris navy bercahaya di atas latar krem
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Google DeepMind diam-diam menerbitkan Formal Papers di GitHub antara 2 dan 4 Desember 2026: formalisasi Lean 4 dari sekitar 25.000 sampai 28.000 makalah matematika dan ilmu komputer, dibuat secara otonom oleh AI, tanpa posting blog atau pengumuman.
  - Hampir semua entri menyebut Gemini 4 sebagai model yang mengerjakannya, dan setiap bukti dicek oleh kernel Lean 4 tanpa langkah yang belum selesai, tapi DeepMind memperingatkan terjemahan dari makalah ke Lean masih bisa salah.
  - Sebanyak 1.109 makalah, sekitar 4 persen, membawa bagian berjudul "Refuted Key Results", tapi DeepMind menyebut catatan itu tidak boleh dibaca sebagai klaim adanya kesalahan di makalah sumber, dan sekitar seperempat makalah yang ditandai sudah punya versi arXiv yang lebih baru.
  - Jumlahnya sendiri masih bergerak: changelog DeepMind menyebut sekitar 25.000 makalah saat rilis, sementara hitungan independen pada 5 Desember menemukan 27.939, dan hitungan berikutnya menemukan lebih sedikit karena entri terus ditambah dan dihapus.
  - Tujuan yang dinyatakan adalah pustaka Lean yang bisa dipakai ulang, bukan audit terhadap literatur: pustaka bersama PaperLib berisi sekitar 85.800 file Lean untuk pekerjaan formalisasi berikutnya.
primarySources:
  - title: "Formal Papers (Google DeepMind, GitHub)"
    url: https://github.com/google-deepmind/formal-papers
    publishedAt: 2026-12-04
  - title: "DeepMind Formal Papers: 27,939 Papers in Lean 4 (i10X News)"
    url: https://i10x.ai/news/deepmind-formal-papers-lean-4-gemini-4-27939-papers-refuted-results
    publishedAt: 2026-12-05
  - title: "DeepMind quietly releases ~25,000 AI-formalised maths papers in Lean 4 (Dealroom)"
    url: https://dealroom.co/news/179197-deepmind-quietly-releases-25-000-ai-formalised-maths-papers-in-lean-4/
    publishedAt: 2026-12-06
relatedSlugs: [claude-riemann-hypothesis-proof, deepmind-ai-agents-rsa-1024]
status: published
seo:
  title: Gemini 4 ubah 28.000 makalah jadi kode Lean | hey.nous
  description: Gemini 4 menulis ulang sekitar 28.000 makalah matematika dan ilmu komputer jadi kode Lean yang dicek mesin. Buktinya terkompilasi, terjemahannya belum ditinjau, dan 1.109 makalah ditandai.
---

## Apa yang terjadi

Google DeepMind telah menerbitkan salah satu koleksi matematika yang dicek mesin terbesar sejauh ini, dan ia melakukannya tanpa posting blog. Proyek barunya, ==Formal Papers==, di GitHub berisi formalisasi ==Lean 4== dari makalah-makalah penelitian yang, menurut README proyek itu, "dihasilkan secara otonom oleh sistem AI". Repositori-repositorinya muncul antara 2 dan 4 Desember 2026, dan repositori indeksnya dibuat pada 4 Desember.

Setiap makalah menjadi proyek Lean mandiri dengan file metadatanya sendiri. Di Lean, sebuah bukti hanya terkompilasi kalau setiap langkahnya lolos pemeriksaan, jadi formalisasi mengubah klaim makalah menjadi sesuatu yang bisa diverifikasi komputer. DeepMind menyebut setiap bukti dalam koleksi ini dicek oleh kernel Lean 4 tanpa `sorry`, penanda yang dipakai Lean untuk langkah yang belum selesai. Makalah-makalah itu tersebar di 42 repositori yang diurutkan berdasarkan periode publikasi, ditambah pustaka bersama bernama ==PaperLib== yang menjadi fondasi formalisasi-formalisasi itu.

Skalanya adalah ceritanya. Hitungan independen atas file-file metadata pada 5 Desember menemukan 27.939 makalah dan 237.968 file Lean, dengan 27.286 entri menyebut ==Gemini 4== sebagai model yang mengerjakannya. Hampir semuanya terbitan baru: 94 persen diterbitkan pada 2020 atau setelahnya, dan karya tertua yang diformalkan berasal dari 2004, meskipun repositori untuk periode sebelumnya sudah ada. Changelog DeepMind sendiri memberi angka yang lebih bulat, sekitar 25.000 makalah saat rilis 5 Desember, dan jumlahnya sudah bergeser sejak itu karena entri terus ditambah dan dihapus. Matematika mencakup hampir separuh koleksi, dipimpin optimisasi dan kontrol, disusul ilmu komputer.

## Sisi yang perlu dicermati: bukti dicek, terjemahan belum

Judul yang menyebar di internet adalah AI DeepMind menemukan kesalahan di makalah-makalah yang diterbitkan. Datanya mendukung pernyataan yang lebih sempit. Hitungan itu menemukan 1.109 makalah, sekitar 4 persen, yang membawa bagian berjudul "Refuted Key Results". Sebuah bantahan di sini adalah bukti Lean bahwa suatu klaim yang diformalkan itu salah. Dalam satu makalah teori ergodik tahun 2024, misalnya, catatan itu mencantumkan beberapa hasil sebagai terbantahkan di batas sebuah lingkaran, sementara pernyataan terkait di dalam cakram justru terbukti.

Itu sinyal kuat bagi para penulisnya untuk diperiksa. Tapi itu belum vonis atas makalahnya, karena DeepMind sendiri memperingatkan bahwa catatan formalisasinya sering mencerminkan konvensi yang terlewat, asumsi tersembunyi, atau kesalahan terjemahan oleh AI, dan "tidak boleh dibaca sebagai klaim adanya kesalahan di makalah sumber". Setiap entri ditandai sudah ditinjau agen, dan para penulis aslinya tidak dihubungi. Pada sekitar seperempat kasus yang ditandai dan versinya bisa dibandingkan, para penulis sudah mengunggah versi arXiv yang lebih baru dari versi yang dikerjakan Gemini 4, jadi sebagian masalah yang ditandai mungkin sudah diperbaiki.

:::info Lean
Lean adalah proof assistant: bahasa pemrograman untuk menulis matematika agar komputer bisa memeriksa setiap langkahnya. Bukti yang ditulis dalam Lean bukan argumen yang dibaca dan dinilai manusia, melainkan kode yang berhasil terkompilasi sesuai teorema yang dinyatakan atau gagal. Itulah yang membuat bukti sepanjang 17 juta baris bisa dicek dalam sehari, dan juga yang membuat terjemahan dari makalah ke kode menjadi bagian yang rapuh.
:::

Ada satu kerumitan jujur lainnya. Ketika sebuah makalah mengandalkan hasil terkenal yang pembuktiannya butuh teori yang belum ada, PaperLib menyatakannya sebagai "megatheorem": deklarasi bertanda yang didukung aksioma yang terlihat, sehingga ketergantungannya tetap bisa dilacak. Hanya 27 makalah yang mengandalkan aksioma semacam itu, dan tiga di antaranya memakai megatheorem hipotesis Riemann yang mengutip bukti Lean yang diterbitkan Levent Alpöge dari Anthropic pada November. Bukti-buktinya dicek; pernyataan yang menjadi pijakannya, dalam kasus-kasus itu, diasumsikan.

## Apa artinya buat Anda

Kalau Anda seorang peneliti, kegunaan praktisnya sudah ada. Cari repositori periode yang sesuai dengan ID arXiv Anda, baca catatannya sebelum bereaksi terhadap sebuah tanda, dan periksa dulu versi arXiv mana yang diformalkan. DeepMind menyediakan templat issue untuk laporan ketidaksesuaian dan catatan penulis, dan menyebut tidak ada ekspektasi penulis meluangkan waktu meninjau formalisasi-formalisasi ini. Bagi siapa pun yang memformalkan hasil terkait, PaperLib dan modul-modul per makalah bisa menghemat pekerjaan persiapan, tapi perlakukan semuanya sebagai belum ditinjau. "Diformulasikan oleh DeepMind" berarti dicek kernel terhadap pernyataan yang ditulis AI, bukan sudah melalui peer review.

:::peringatan
Jangan mengutip 1.109 tanda itu sebagai 1.109 makalah yang terbukti salah. Tujuan yang dinyatakan DeepMind adalah membangun pustaka Lean yang bisa dipakai ulang, bukan mengaudit literatur matematika, dan README-nya meminta semua isi repositori ini diperlakukan sebagai artefak riset eksperimental. Langkah berguna berikutnya memang tidak glamor: para penulis mengonfirmasi atau mengoreksi entri mereka. Sampai saat itu, tanda-tanda itu adalah petunjuk, bukan temuan.
:::

Yang masih belum jelas: DeepMind belum mengumumkan proyek ini atau menyebut berapa komputasi yang dipakai, bagaimana makalah dipilih, atau apakah ia akan menghubungi para penulis soal hasil yang terbantahkan. Ia juga belum menyebut apakah jurnal atau arXiv akan menautkan formalisasi-formalisasi ini. Rilis ini menyusul beberapa pekan yang luar biasa bagi Lean: klaim bukti Hipotesis Riemann pada November, dan kini pustaka berisi hampir 28.000 makalah yang diubah menjadi kode yang bisa dicek oleh sistem sejenis. Pemeriksaannya nyata. Pembacaannya masih menyusul.
