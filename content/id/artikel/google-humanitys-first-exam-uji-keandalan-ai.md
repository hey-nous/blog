---
title: "Humanity's First Exam dari Google menguji apakah AI bisa menjawab hal mudah dengan konsisten"
slug: google-humanitys-first-exam-uji-keandalan-ai
locale: id
translationGroupId: google-humanitys-first-exam
translationStatus: reviewed
dek: Google DeepMind meluncurkan Humanity's First Exam pada 24 November 2026, tolok ukur berisi 544 soal sederhana yang menguji apakah model AI menjawab dengan benar setiap saat, bukan hanya sekali. Model terbaik pun masih gagal di sekitar 1 dari 13 kelompok soal, dan sebagian besar kegagalan berasal dari salah membaca gambar.
format: news
topics: [AI, benchmarks, reliability]
author: hey.nous
publishedAt: 2026-11-29
updatedAt: 2026-11-29
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-humanitys-first-exam.jpg
  alt: Ilustrasi abstrak lembar ujian bercahaya dengan bentuk-bentuk sederhana dan tanda centang, navy dan oranye di atas latar krem
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Google DeepMind meluncurkan Humanity's First Exam pada 24 November 2026, tolok ukur berisi 544 soal teks dan gambar sederhana dalam 20 kemampuan dasar, dihosting di Kaggle dengan papan peringkat langsung.
  - Tolok ukur ini mengukur konsistensi, bukan kemampuan sekali jawab: setiap soal hadir dalam kelompok berisi empat varian, dan sebuah model hanya lolos jika 16 percobaan dalam satu kelompok semuanya benar.
  - Lima model teratas mencetak 96 sampai 98 persen dalam satu percobaan, tetapi rata-rata hanya 85,8 persen pada metrik keluarga yang ketat, dipimpin GPT-6.2 Astra dengan 92,4 persen.
  - Sekitar 73 persen jawaban salah berasal dari persepsi visual, terutama salah menilai posisi dan salah menghitung objek, dan penalaran ekstra jauh kurang membantu pada soal visual dibanding soal teks.
  - Hanya 112 dari 544 soal yang dipublikasikan; 432 sisanya disimpan agar model tidak bisa dilatih dengan jawabannya, dan kompetisi Kaggle hingga 15 Desember mengundang publik mengirim soal sehari-hari yang masih membuat model gagal.
primarySources:
  - title: "Humanity's First Exam: Testing LLM reliability (Google blog)"
    url: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/humanitys-first-exam/
    publishedAt: 2026-11-24
  - title: "Humanity's First Exam: Measuring the Reliability Floor of LLMs (Google DeepMind technical report)"
    url: https://storage.googleapis.com/deepmind-media/papers/hfe_tech_paper.pdf
    publishedAt: 2026-11-24
  - title: "Humanity's First Exam leaderboard (Kaggle)"
    url: https://www.kaggle.com/benchmarks/deepmind/hfe/leaderboard
    publishedAt: 2026-11-24
  - title: "Google Humanity's First Exam AI Benchmark Explained (TechRepublic)"
    url: https://www.techrepublic.com/article/news-google-humanitys-first-exam-ai-benchmark/
    publishedAt: 2026-11-27
relatedSlugs: [google-gemini-4-neon, openai-gpt-62-astra-sol, claude-riemann-hypothesis-proof]
status: published
seo:
  title: Humanity's First Exam uji keandalan AI | hey.nous
  description: Google DeepMind meluncurkan Humanity's First Exam, tolok ukur 544 soal yang menguji apakah model AI menjawab soal sederhana dengan benar setiap saat. Hasilnya, kesenjangannya, dan artinya.
---

## What happened

Google DeepMind meluncurkan ==Humanity's First Exam== pada 24 November 2026, tolok ukur yang mengajukan pertanyaan berbeda dari papan peringkat biasa. Bukan apakah sebuah model bisa menyelesaikan soal sulit sekali saja, melainkan apakah ia bisa menyelesaikan soal mudah setiap saat.

Ujian ini dihosting di Kaggle dan dilengkapi papan peringkat langsung serta laporan teknis yang mengevaluasi 18 model frontier dan model kelas cepat dari Google, OpenAI, dan Anthropic. Pengumumannya ditulis di blog Google oleh Oran Kelly, ilmuwan riset DeepMind yang memimpin proyek ini.

Namanya sengaja dibuat sebagai lawan dari Humanity's Last Exam, ujian berisi 2.500 soal tingkat ahli dalam matematika, sains, dan penalaran. Ujian yang baru ini mengambil arah berlawanan: 544 soal teks dan gambar yang elementer dalam 20 kemampuan dasar, mulai dari menghitung objek di foto sampai mengikuti instruksi format. Setiap soal dalam ujian ini dijawab benar oleh setidaknya tiga dari empat penilai manusia independen, jadi patokannya memang tugas yang dianggap mudah oleh manusia.

Salah satu contoh meminta model menyebutkan warna huruf ketiga dari setiap kata di sebuah papan neon, secara berurutan. Jawabannya: hijau; kuning; putih; biru; biru. Contoh lain menanyakan berapa cangkir kopi di latar depan yang tidak mengeluarkan uap. Jawabannya empat. Model yang bisa membantu membuktikan teorema masih gagal pada soal seperti ini.

## How the exam actually scores reliability

Desainnyalah yang membuat tolok ukur ini menarik. Sebanyak 544 soal dikelompokkan menjadi 136 keluarga berisi empat soal: satu soal awal plus tiga varian yang mengubah kata-kata, objek, atau tata letak visual, sementara tugas dasarnya tetap sama. Setiap soal dicoba enam kali, jadi satu keluarga berarti 16 jawaban yang dinilai.

Sebuah model mendapat nilai penuh untuk satu keluarga hanya jika ke-16 jawaban itu benar. Ukuran ketat ini disebut ==family pass⁴==, dan menjadi angka utama tolok ukur. Ukuran pendampingnya, family pass@4, hanya menanyakan apakah setidaknya satu dari 16 percobaan itu benar, dan itulah batas kemampuan. Jarak antara keduanya disebut ==Family Reliability Gap==.

:::info Family pass⁴
Sebuah keluarga hanya dihitung lolos jika model menjawab keempat variannya dengan benar di semua percobaan, total 16 jawaban benar. Satu kesalahan di mana pun dalam keluarga membuat seluruh keluarga bernilai nol. Cara ini sengaja dibuat keras untuk mengukur lantai keandalan, bukan batas kemampuan.
:::

Hasilnya menunjukkan mengapa perbedaan itu penting. Lima model teratas mencapai 96 sampai 98 persen dalam satu percobaan dan 100 persen pada ukuran batas kemampuan, tetapi rata-rata hanya 85,8 persen pada family pass⁴. GPT-6.2 Astra memimpin dengan 92,4 persen, diikuti GPT-6.2 Sol dengan 86,9 persen dan Gemini 4 Neon dengan 85,8 persen. GPT-6 Astra mencetak 83,4 persen dan Gemini 4 Carbon 80,5 persen. Di seluruh 18 model, Family Reliability Gap berkisar dari 7,6 sampai 80,1 poin persentase.

Satu detail menonjol bagi siapa pun yang memilih model: Gemini 4 Neon, model kelas menengah Google, mengalahkan flagship-nya sendiri, Gemini 4 Carbon, pada lantai keandalan, 85,8 persen berbanding 80,5 persen. Posisi sebuah model di papan peringkat umum bukan panduan yang bisa diandalkan untuk menilai seberapa konsisten ia menangani pekerjaan sederhana.

:::ringkasan
Humanity's First Exam mengelompokkan 544 soal sederhana menjadi 136 keluarga berisi empat varian, dan hanya memberi nilai penuh jika ke-16 percobaan benar. Model terbaik, GPT-6.2 Astra, lolos di 92,4 persen keluarga, sementara lima teratas rata-rata 85,8 persen meski skor sekali jawabnya nyaris sempurna.
:::

## Where the models actually fail

Kegagalan terkumpul di satu tempat. Sekitar 73 persen jawaban salah melibatkan persepsi visual: salah menilai posisi, arah, atau jalur mencakup 31 persen, dan salah menghitung objek 23 persen. Sembilan model teratas mencetak 83 sampai 97 persen pada keluarga soal teks saja, tetapi hanya 64 sampai 89 persen pada soal multimodal.

Penalaran ekstra membantu, tetapi tidak merata. Memberi model waktu berpikir lebih lama memperbaiki sebagian kesalahan matematika dan teks, tetapi jauh lebih sedikit membantu pada soal visual. Meminta model berpikir lebih keras tidak selalu memperbaiki sesuatu yang gagal ia lihat sejak awal.

Kegagalan ini juga sulit diprediksi. Di antara 12 model teratas, 61 sampai 85 persen keluarga yang mengandung kegagalan memiliki kesalahan yang terkonsentrasi hanya pada satu dari empat variannya, sementara tiga varian lainnya dijawab benar setiap saat. Sebuah model bisa terlihat memahami tugas dengan sempurna sampai satu perubahan kecil mengungkap kesalahan. Pada 8 persen jawaban salah, model menjawab versi teka-teki yang sudah dikenalnya atau menerima premis yang salah, alih-alih merespons detail yang sebenarnya diberikan.

Google juga membangun tolok ukur ini agar sulit diakali. Hanya 112 soal yang dipublikasikan, di bawah lisensi CC-BY-4.0, sementara 432 soal disimpan agar vendor tidak bisa melatih modelnya dengan seluruh set ujian. Bersamaan dengan papan peringkat, Google menggelar kompetisi Kaggle selama tiga minggu hingga 15 Desember, menawarkan hadiah Kaggle senilai $50.000 untuk soal sehari-hari yang masih membuat model gagal, agar dataset tetap mutakhir.

## What it means for you

Jika Anda memakai AI untuk membaca tangkapan layar, menghitung benda di foto, mengekstrak teks dari gambar, atau mengikuti instruksi terperinci, tolok ukur ini menyangkut pengalaman harian Anda, bukan sekadar peringkat abstrak. Jawaban pertama yang meyakinkan tidak menjamin jawaban berikutnya sama, dan kegagalan bisa muncul justru pada varian yang tidak Anda periksa.

Tiga kebiasaan langsung mengikuti temuan ini. Ulangi pertanyaan penting, terutama ketika jawabannya melibatkan hitungan, perhitungan, atau instruksi detail. Ubah redaksi permintaan tanpa mengubah maknanya dan lihat apakah jawabannya tetap sama. Dan periksa jawaban visual terhadap gambar aslinya: jumlah, posisi, label, dan teks yang diekstrak.

:::peringatan
Soal-soal ujian ini sengaja dipilih untuk mengekspos kelemahan, jadi skornya tidak boleh dibaca sebagai tingkat kegagalan tipikal dalam pemakaian AI sehari-hari. Ujian ini juga memakai respons satu giliran tanpa alat, system prompt, atau alur kerja bertahap, jadi sistem agen dengan langkah pengambilan dan verifikasi bisa berperilaku berbeda.
:::

Yang masih belum jelas: papan peringkat bersifat langsung dan model akan diuji ulang, jadi angka di atas, yang diambil dari laporan teknis 24 November, adalah potret sesaat, bukan peringkat final. Kompetisi senilai $50.000 itu juga bisa mengungkap mode kegagalan yang tidak tercakup 544 soal saat ini, dan memang itulah tujuannya. Tetapi temuan intinya kecil kemungkinan berubah: mendapatkan jawaban mengesankan untuk soal sulit dan menangani tugas sederhana dengan andal adalah dua kemampuan berbeda, dan kemampuan kedua itulah yang paling dibutuhkan kebanyakan orang.
