---
title: Grok 5 masuk beta, dekat di belakang Claude dan GPT
slug: grok-5-beta-akses-terbatas
locale: id
translationGroupId: grok-5-beta
translationStatus: reviewed
dek: SpaceX Super Intelligence membuka Grok 5 dalam beta terbatas pada 31 Desember, dengan skor independen 60 yang menempatkannya tepat di belakang model Claude dan GPT terbaik.
format: news
topics: [AI, Grok, SpaceXSI]
author: hey.nous
publishedAt: 2027-01-02
updatedAt: 2027-01-02
readingMinutes: 4
cover:
  src: /assets/covers/cover-grok-5-beta.jpg
  alt: Ilustrasi editorial 3D lembut berupa pita cahaya melingkar besar yang naik menuju siluet roket kecil
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - SpaceX Super Intelligence meluncurkan Grok 5 dalam beta pada 31 Desember 2026, untuk coding, rekayasa, dan pekerjaan pengetahuan.
  - Artificial Analysis memberi skor 60 pada Intelligence Index, naik dari 34 untuk Grok 4.7 dan di belakang Claude Opus 5.6 dengan 65 serta GPT-6.3 Astra dengan 61.
  - Perusahaan menyebut Grok 5 sebagai looped transformer 1,8 triliun parameter yang dilatih pada 100 triliun token di 220.000 GPU NVIDIA dalam 11 hari.
  - Akses melalui pendaftaran, dengan harga API $2 per juta token input dan $6 per juta token output, setengah harga selama beta. Tanggal rilis umum belum diberikan.
primarySources:
  - title: "Introducing Grok 5 (SpaceX Super Intelligence)"
    url: https://spacexsi.com/news/grok-5
    publishedAt: 2026-12-31
  - title: "Grok 5 Enters Limited Beta for Enterprise Teams (TSN)"
    url: https://tsnmedia.org/grok-5-beta-launch/
    publishedAt: 2027-01-01
relatedSlugs: [claude-opus-5-6-sonnet-5-6, openai-gpt-63-astra]
status: published
seo:
  title: Beta Grok 5 skor 60, dekat frontier | hey.nous
  description: Grok 5 dibuka dalam beta terbatas pada 31 Desember. Skornya 60 pada indeks Artificial Analysis, dekat di belakang Claude Opus 5.6 dan GPT-6.3 Astra, dengan tarif API setengah harga.
---

Grok 5 akhirnya tiba, tetapi hanya sebagai ==beta tertutup==, dan skor independen terbaiknya masih menempatkannya mengejar Anthropic dan OpenAI.

## Apa yang terjadi

SpaceX Super Intelligence, perusahaan yang sebelumnya dikenal sebagai xAI, meluncurkan ==Grok 5== dalam beta pada 31 Desember 2026. Model ini diarahkan untuk coding, rekayasa, dan pekerjaan pengetahuan, termasuk desain chip, perangkat lunak penerbangan, dan simulasi kendaraan. Akses melalui pendaftaran, pelanggan enterprise diminta menghubungi tim akun mereka, dan tanggal rilis umum belum diumumkan.

Angka utamanya datang dari luar perusahaan. Artificial Analysis memberi Grok 5 skor ==60 pada Intelligence Index==, naik tajam dari 34 untuk Grok 4.7. Skor itu masih tertinggal dari Claude Opus 5.6 dengan 65 dan GPT-6.3 Astra dengan 61 pada tabel perbandingan yang diterbitkan SpaceX, dengan Claude Fable 5.2 juga dilaporkan di depan dengan 62.

Klaim SpaceX sendiri melangkah lebih jauh. Perusahaan menyebut Grok 5 melampaui semua model yang tersedia publik pada benchmark rekayasa dunia nyata SpaceX dan Tesla, mencetak rekor pada tes TeslaBench dengan 85,3 persen, dan jauh lebih murah per tugas dibanding pesaing pada beberapa tes pekerjaan pengetahuan. Tugas rekayasa itu bersifat internal, sehingga pembaca tidak bisa menjalankannya ulang. Perlakukan itu sebagai hasil vendor, terpisah dari skor indeks independen.

Di balik layar, perusahaan menggambarkan ==looped transformer 1,8 triliun parameter== yang dilatih pada 100 triliun token. Ini model pertama pada stack pelatihan C++ baru, dijalankan di 220.000 GPU NVIDIA dalam 11 hari, dan dilayani mesin inferensi internal baru. Model card keselamatan yang terperinci masih akan menyusul.

:::ringkasan
Grok 5 adalah lompatan nyata dari Grok 4.7 dan dekat dengan frontier, tetapi belum menjadi pemimpin pada skor independen yang dikutip peluncurannya sendiri, dan kebanyakan orang belum bisa menggunakannya.
:::

## Kenapa selisih ini penting

Selama setahun frontier adalah balapan dua kuda pada kebanyakan peringkat publik. Model ketiga dalam jarak satu poin dari GPT-6.3 Astra mengubah meja negosiasi bagi pembeli API, bahkan dalam beta, karena harga adalah sisi terkuat Grok 5. Harga daftarnya $2 per juta token input dan $6 per juta token output, dengan input tercache $0,20, dan beta memotong harga API menjadi setengah sambil menaikkan batas penggunaan. Konteks panjang 1 juta token dijanjikan setelah beta dengan harga tiga kali tarif standar.

Kombinasi itu, kualitas dekat frontier dengan harga daftar lebih rendah, adalah titik tekan sebenarnya. Model ini tidak perlu mengalahkan Opus 5.6 secara langsung untuk memaksa pesaing menjawab soal biaya per tugas selesai, metrik yang memang dipilih SpaceX untuk disorot.

## Artinya untuk Anda

Jika Anda membangun dengan API, daftarlah untuk beta dan uji pada tugas coding atau dokumen tersulit Anda, bandingkan biaya per hasil berhasil, bukan hanya harga per token. Dokumentasi pengembang mencantumkan model ini sebagai grok-5-beta dengan jendela konteks 576.000 token, terbatas untuk tim enterprise terpilih selama beta, jadi akses tidak dijamin.

Jika Anda hanya memakai chatbot, tidak ada yang berubah hari ini. Belum ada rilis umum, belum ada perubahan langganan yang diumumkan, dan belum ada konsensus hands-on independen. Tunggu model card dan akses yang lebih luas sebelum memindahkan alur kerja berdasarkan grafik peluncuran.

Yang masih belum jelas: kapan Grok 5 dibuka untuk semua orang, bagaimana performanya di luar tes rekayasa SpaceX dan Tesla sendiri, dan apa kata model card mendatang soal keselamatan. Tidak satu pun terjawab saat peluncuran.
