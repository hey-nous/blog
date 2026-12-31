---
title: Peretas mencuri kode Gemini 4 dari Google saat Natal
slug: google-kode-gemini-4-dicuri-natal
locale: id
translationGroupId: google-gemini-4-code-stolen-christmas
translationStatus: reviewed
dek: Google bilang penyerang memakai celah yang melibatkan kredensial karyawan untuk menyalin kode Gemini 4 Hydrogen dan Carbon pada 24 dan 25 Desember. Data pengguna tidak tersentuh, kata Google, tapi mereka belum bilang apakah bobot modelnya ikut diambil.
format: news
topics: [AI, Google, keamanan]
author: hey.nous
publishedAt: 2026-12-31
updatedAt: 2026-12-31
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-gemini-4-code-stolen-christmas.jpg
  alt: Ilustrasi pintu brankas navy yang terbuka sedikit dengan cahaya oranye keluar dan dua bola model bercahaya di dalamnya
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Google mengumumkan pada 29 Desember 2026 bahwa penyerang masuk ke lingkungan pengujian cloud terpisah pada 24 dan 25 Desember dan menyalin kode dari versi Gemini 4 Hydrogen dan Gemini 4 Carbon.
  - Penyerang memanfaatkan celah yang melibatkan kredensial karyawan. Google bilang tim keamanannya sudah memblokir akses itu dan mereka bekerja dengan penegak hukum untuk mengidentifikasi penyerangnya.
  - Google bilang tidak ada tanda model diutak-atik, keterlibatan orang dalam, atau akses tanpa izin ke data pelanggan, pengguna, atau pelatihan, dan tidak ada indikasi model lain, termasuk yang belum rilis, ikut diakses.
  - Alphabet melaporkan insiden itu ke Komisi Sekuritas dan Bursa AS sebagai insiden keamanan siber material, menurut Reuters dan laporan lain soal pengajuan tersebut.
  - Baik Google maupun pengajuan itu tidak bilang berapa banyak kode yang diambil atau apakah termasuk bobot model, detail yang menurut para ahli menentukan seberapa serius pencurian ini.
primarySources:
  - title: "Unauthorized exfiltration from a testing environment (Google)"
    url: https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
    publishedAt: 2026-12-29
  - title: "What we know about the hack that hit Google's AI models (Reuters)"
    url: https://www.reuters.com/business/what-we-know-about-hack-that-hit-googles-ai-models-2026-12-30/
    publishedAt: 2026-12-30
relatedSlugs: [google-gemini-pengaman-kriptanalisis, google-gemini-helium-model-cepat]
status: published
seo:
  title: Kode Gemini 4 dicuri dari Google | hey.nous
  description: Penyerang menyalin kode Gemini 4 Hydrogen dan Carbon dari lingkungan pengujian Google pada 24 dan 25 Desember. Yang dikonfirmasi Google, dan yang belum mereka katakan.
---

Google mengonfirmasi penyerang menyalin kode dari dua model Gemini terbarunya saat Natal, dalam kejadian yang disebut para ahli sebagai pencurian pertama sejenisnya yang diumumkan dari lab AI besar.

## Apa yang terjadi

Dalam unggahan yang diterbitkan 29 Desember 2026, Google bilang pada 24 dan 25 Desember mereka mengalami ==serangan siber== ke lingkungan pengujian cloud terpisah yang menampung model Gemini. Penyerangnya, kata Google, "memanfaatkan celah yang melibatkan kredensial karyawan" untuk mendapatkan salinan kode dari versi ==Gemini 4 Hydrogen== dan ==Gemini 4 Carbon==, dua model yang mereka sebut tersedia luas.

Google bilang tim keamanannya sudah memblokir akses penyerang ke lingkungan pengujian itu. Mereka bilang ==tidak ada tanda model diutak-atik, keterlibatan orang dalam, atau akses tanpa izin ke data pelanggan, pengguna, atau pelatihan==, dan tidak ada indikasi penyerang mencapai model mereka yang lain, termasuk generasi berikutnya yang belum rilis. Produk dan operasional berjalan normal, dan Google bilang mereka bekerja dengan penegak hukum untuk mengidentifikasi penyerangnya.

Alphabet, induk Google, juga melaporkan insiden itu ke Komisi Sekuritas dan Bursa AS di bawah aturan insiden keamanan siber material, lapor Reuters pada 30 Desember. Pengajuan itu penting karena perusahaan tidak mengajukannya untuk peretasan biasa. Itu menandakan Alphabet menilai insidennya material, meski mereka tidak memberi perkiraan biaya.

:::ringkasan
24 dan 25 Desember, lingkungan pengujian terpisah, celah kredensial karyawan, dan kode yang disalin dari Gemini 4 Hydrogen dan Carbon. Google bilang data pengguna, pelanggan, atau pelatihan tidak diakses, dan penyerangnya kini sudah dikunci di luar.
:::

## Kenapa detail yang hilang itu penting

Kata yang terus dipakai Google adalah "kode", dan mereka tidak bilang lebih dari itu. Reuters mengutip Juan Andres Guerrero-Saade dari SentinelOne yang menjelaskan bedanya dengan gamblang: kalau yang dicuri adalah perangkat lunak yang menjalankan model terlatih, pencuriannya tidak terlalu mengkhawatirkan. Kalau termasuk ==bobot model==, angka hasil pelatihan yang menentukan perilaku model, tingkat kekhawatirannya sama sekali berbeda. Dengan bobot, penyerang berpotensi menjalankan salinan penuh sebuah model, melatih ulangnya dengan murah untuk menghapus penolakannya, menjualnya, membocorkannya, atau mempelajarinya untuk mencari celah.

Itu spekulasi soal kemungkinan, bukan temuan. Google tidak bilang bobotnya diambil, dan tidak bilang bobotnya tidak diambil. Mereka juga belum bilang berapa banyak kode yang keluar, versi mana yang terlibat, kapan serangannya terdeteksi, atau siapa penyerangnya. Isaac Evans dari Semgrep bilang ke Reuters ini pencurian kode pertama yang diketahui publik dari perusahaan AI terkemuka, dan menyarankan Google mungkin memang lebih baik dari pesaingnya dalam mendeteksi kebocoran semacam itu.

Waktunya memberi konteks tanpa membuktikan kaitan. Pengumuman Google datang dua hari setelah Mistral melaporkan insiden keamanan yang memengaruhi lingkungan pengujiannya sendiri, dan Reuters bilang mereka tidak bisa menentukan apakah keduanya terkait. Google sendiri bilang mereka melihat sejumlah upaya mengakses, mendistilasi, atau mengeluarkan kode model dari Google dan perusahaan AI lain, dan menunjuk Secure AI Framework serta langkah anti-distilasi mereka sebagai lawannya.

## Artinya buat kamu

Kalau kamu memakai Gemini, pernyataan Google menenangkan di titik yang langsung menyentuhmu: tidak ada tanda data, chat, atau akunmu diakses, dan tidak ada yang diutak-atik dari model yang kamu pakai. Tidak ada kata sandi yang perlu diganti dan tidak ada pengaturan yang perlu dicek berdasarkan yang diumumkan Google.

Pelajaran yang lebih luas adalah soal di mana nilai AI kini berada. Model frontier mahal dilatih dan, tampaknya, cukup berharga untuk dicuri di minggu liburan lewat satu kredensial karyawan. Buat perusahaan yang membangun di atas Gemini, pertanyaan praktisnya bukan panik, melainkan apakah lingkungan pengujian dan kredensial mereka sendiri terpisah dari produksi seperti kata Google lingkungan ini terpisah.

Yang masih belum jelas adalah hampir semua yang bisa mengukur kerusakannya: apakah bobot ikut termasuk, seberapa lengkap kode yang disalin, siapa pelakunya, dan apakah insiden Mistral terkait. Sampai Google atau penyidik bilang lebih banyak, cerita yang terkonfirmasi adalah peretasan nyata dengan pengumuman yang dibatasi hati-hati, dan batas itulah tempat ketidakpastiannya berada.
