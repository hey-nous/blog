---
title: OpenAI dan Anthropic sama-sama minta batas untuk AI
slug: openai-anthropic-batas-ai
locale: id
translationGroupId: openai-anthropic-ai-limits
translationStatus: reviewed
dek: Pada 30 November 2026, OpenAI dan Anthropic menerbitkan seruan di hari yang sama untuk memperlambat perlombaan AI terdepan. OpenAI mengusulkan batas kemampuan bersama yang diukur dengan perplexity; CEO Anthropic Dario Amodei menguraikan undang-undang lima poin dan menunda model berikutnya setidaknya enam minggu. Inilah yang sebenarnya diminta masing-masing pihak, dan apa yang masih hilang.
format: news
topics: [AI, safety, policy]
author: hey.nous
publishedAt: 2026-12-01
updatedAt: 2026-12-01
readingMinutes: 4
cover:
  src: /assets/covers/cover-openai-anthropic-ai-limits.jpg
  alt: Ilustrasi abstrak dua tangan yang menahan bola bercahaya di antara keduanya, navy dan oranye di atas latar krem
  width: 2048
  height: 1152
  caption: Ilustrasi editorial.
  credit: Hey Nous
keyTakeaways:
  - Pada 30 November 2026, OpenAI dan Anthropic menerbitkan proposal di hari yang sama untuk membatasi seberapa cepat AI terdepan berkembang, hanya berselang beberapa jam dan tanpa saling menyebut.
  - OpenAI, yang ditandatangani Sam Altman dan Greg Brockman, mengusulkan dua prinsip: batas yang berkembang atas seberapa pintar superintelligence dibanding manusia, dan bukti pengaman sebelum melewati setiap ambang kemampuan, yang diukur dengan perplexity.
  - CEO Anthropic Dario Amodei menguraikan lima prinsip untuk undang-undang AI terdepan, termasuk pengujian wajib yang berwenang memblokir model, evaluator yang tertanam, dan masa tunggu 60 hingga 90 hari sebelum model baru boleh membantu membangun penerusnya.
  - Anthropic menunda pretraining model terdepan berikutnya setidaknya enam minggu, dari November ke Januari, untuk meningkatkan keamanan bobot model dan alignment, serta memindahkan puluhan insinyur kemampuan ke pekerjaan keamanan, dengan lebih dari 100 lagi yang kini menyusul.
  - Kedua proposal tidak menyebut angka ambang pertama, penegak aturan, maupun jadwal, dan keduanya bukan undang-undang. Ujian berikutnya adalah apakah lab rival, pembuat undang-undang, atau keduanya mengambilnya.
primarySources:
  - title: "People must remain in control of the future (OpenAI)"
    url: https://openai.com/index/people-must-remain-in-control-of-the-future/
    publishedAt: 2026-11-30
  - title: "We Must Pace the Frontier, Part 2 (Dario Amodei)"
    url: https://darioamodei.com/post/we-must-pace-the-frontier-part-2
    publishedAt: 2026-11-30
  - title: "OpenAI leaders urge mutual guardrails so humans 'remain in control of the future' (Washington Examiner)"
    url: https://www.washingtonexaminer.com/policy/technology/4818109/openai-leaders-guardrails-humanity-control-future/
    publishedAt: 2026-11-30
relatedSlugs: [anthropic-denies-claude-sabotage, anthropic-ipo-priced-83-largest-ever, openai-gpt-62-astra-sol]
status: published
seo:
  title: OpenAI dan Anthropic minta batas AI | hey.nous
  description: Di hari yang sama, OpenAI mengusulkan batas bersama untuk superintelligence dan Anthropic menunda model berikutnya enam minggu. Proposalnya, penundanya, dan yang masih hilang.
---

## What happened

Pada 30 November 2026, dua lab AI terkemuka menerbitkan seruan di hari yang sama untuk mengerem perlombaan AI terdepan. CEO Anthropic Dario Amodei merilis esai di pagi hari yang mengusulkan undang-undang lima poin untuk AI terdepan dan mengungkapkan bahwa Anthropic telah menunda pelatihan model berikutnya setidaknya enam minggu. Beberapa jam kemudian, tepat di ulang tahun keempat ChatGPT, CEO OpenAI Sam Altman dan presiden Greg Brockman menerbitkan postingan yang lebih pendek yang mengusulkan batas industri bersama atas seberapa pintar superintelligence boleh menjadi dibanding manusia.

Kedua postingan tidak menyebut satu sama lain. Keduanya berpijak pada gagasan yang sama, yang diterbitkan delapan hari sebelumnya oleh kepala ilmuwan OpenAI Jakub Pachocki: bahwa perplexity, ukuran seberapa baik sebuah model memprediksi kata berikutnya, bisa menjadi tolok ukur kemampuan bersama. Amodei secara eksplisit memuji ukuran perplexity OpenAI dalam esainya, menyebutnya satu langkah menuju tolok ukur kemampuan.

## Anthropic: undang-undang, dan penundaan yang sudah diberlakukan sendiri

Esai Amodei, "We Must Pace the Frontier, Part 2," adalah kelanjutan dari esainya pada September dengan nama yang sama. Esai itu menguraikan lima prinsip yang ia ingin tertulis dalam undang-undang, dan hanya berlaku untuk perusahaan yang berada di atau dekat garis terdepan:

1. **Penilaian risiko** setiap kali sebuah perusahaan memulai pelatihan atau penggunaan internal model terdepan baru, bukan hanya saat merilisnya ke publik, disertai pengungkapan publik atas insiden serius.
2. **Pengujian dan audit wajib** oleh lembaga pemerintah atau pihak ketiga berlisensi, mencakup biologi, keamanan siber, dan hilangnya kendali, dengan wewenang memblokir peluncuran atau bahkan pelatihan internal yang menghadirkan risiko tak dapat diterima.
3. **Evaluator yang tertanam** dengan akses kira-kira setara karyawan, agar pihak luar bisa memverifikasi bahwa praktik keamanan perusahaan benar-benar berjalan seperti yang diklaim. Amodei membandingkannya dengan pengawasan bank.
4. **Batas kecepatan atas recursive self-improvement**, dalam bentuk masa tunggu, mungkin 60 hingga 90 hari pada awalnya, selama itu model yang jauh lebih mampu tidak boleh dipakai untuk meningkatkan model masa depan.
5. **Mengatur laju garis terdepan**, di mana lembaga yang qualified menetapkan ambang kemampuan dan memblokir pelatihan atau penggunaan model yang melewatinya tanpa peningkatan keamanan yang sepadan.

:::info Recursive self-improvement
Recursive self-improvement, atau RSI, adalah proses memakai model AI untuk meningkatkan generasi model AI berikutnya. Amodei memperlakukannya sebagai spektrum, bukan saklar: lab sudah memakai model untuk pekerjaan internal yang biasa, seperti menulis kode penyaring data, tetapi ujung jauhnya adalah model yang secara otonom membangun penerusnya, yang lalu membangun penerusnya lagi, tanpa manusia di dalam lingkaran. Masa tunggu yang ia usulkan dimaksudkan untuk menjaga manusia tetap berada di lingkaran itu.
:::

Amodei memasangkan proposal itu dengan langkah-langkah yang menurutnya sudah diambil Anthropic secara sukarela. Yang terbesar adalah penundaan: pretraining model terdepan berikutnya diundur setidaknya enam minggu, dari November ke Januari, "primarily in order to give us time to improve the security guarding its model weights and the quality of its alignment." Ia menekankan penundaan itu bersifat proaktif, bukan disebabkan insiden keamanan apa pun, dan mengatakan Anthropic akan memperpanjangnya jika belum puas dengan kemajuan keamanan pada Januari.

Esai itu merinci apa yang dibeli oleh waktu penundaan itu: puluhan karyawan teknis dipindahkan dari tim kemampuan ke pekerjaan alignment, keamanan, pemantauan, dan pengaman, dengan lebih dari 100 lagi yang kini menyusul; klaster komputasi yang sangat terbatas untuk model-model paling sensitif; dan lebih dari 18.000 masalah keamanan yang ditemukan dan diperbaiki di sistem internal Anthropic. Anthropic juga menjalankan masa tunggu eksperimental selama 14 hari: selama dua minggu setelah melatih setiap model terdepan, model itu tidak akan dipakai untuk riset yang bertujuan meningkatkan kemampuan model masa depan. Itu jauh lebih pendek dari masa 60 hingga 90 hari yang Amodei usulkan untuk undang-undang, dan ia menyajikannya sebagai eksperimen, bukan komitmen.

## OpenAI: dua prinsip dan satu tolok ukur

Postingan OpenAI, "People must remain in control of the future," sekitar 570 kata dan menempuh jalur berbeda menuju tujuan yang sama. Postingan itu mengusulkan dua prinsip untuk membentuk standar bersama. Pertama, "there should be evolving limits on how smart superintelligence becomes relative to people," karena bahkan AI yang selaras sempurna namun jauh melampaui pemahaman manusia "may also be beyond our control." Kedua, "progress beyond successive capability thresholds should require demonstrating that sufficient safeguards are in place."

Tolok ukur yang dinominasikan OpenAI adalah ==perplexity==, yang disebutnya "our closest approximation of model IQ." Dipakai bersama evaluasi lain, OpenAI berpendapat perplexity menawarkan dasar paling menjanjikan untuk ambang kemampuan bersama. Karena model menjadi semakin sulit dipantau seiring makin mampunya mereka, OpenAI mengatakan kriteria untuk melewati ambang pertama harus berfokus pada ==monitorability==: apakah manusia masih bisa melihat dan memeriksa apa yang dilakukan sebuah model. Untuk mendukung gagasan itu, OpenAI menerbitkan perkembangan perplexity-nya sendiri dari waktu ke waktu, meski informasi itu sensitif secara kompetitif.

OpenAI juga mengungkapkan jedanya sendiri. Pada September, perusahaan itu menghentikan pelatihan dan evaluasi model-model paling mampunya untuk melakukan pekerjaan keamanan, "at a real competitive cost to OpenAI." Postingan itu berargumen bahwa mengambil keputusan seperti itu tanpa mengetahui apakah lab rival memegang standar yang sebanding adalah alasan mengapa standar bersama dibutuhkan. Altman menyebut proposal itu "a high-level idea" di X, dan menambahkan bahwa "the details will matter a lot."

Postingan itu ditutup dengan kalimat yang kini akan menjadi tolok ukur setiap lab: "We would rather never build superintelligence than build it in a way that surrenders humanity's control over its own future. This is a commitment every frontier lab should be willing to make."

## Hari yang sama, permintaan yang berbeda

Kedua proposal sepakat soal bahan bangunannya, ambang kemampuan, tolok ukur perplexity, monitorability, dan jeda sukarela, tetapi meminta hal yang berbeda. OpenAI menginginkan standar industri bersama dan menyerahkan pertanyaan tersulit, seberapa jauh superintelligence boleh melampaui kecerdasan manusia, kepada "society." Amodei menginginkan undang-undang dengan kekuatan pemblokiran, evaluator yang tertanam, dan masa tunggu, dan mengatakan tidak ada yang boleh mempercayai regulasi mandiri oleh perusahaan teknologi besar sebagai solusi lengkap, karena "all it takes is the defection of one company to put the public at risk."

Waktunya tidak terbatas pada kedua lab itu. Di hari yang sama di Inggris, Perdana Menteri Andy Burnham membacakan surat pengarahan dari UK AI Security Institute yang memperingatkan bahwa kemampuan terdepan bisa berkembang lebih cepat dari kemampuan untuk mengawasi dan mengendalikannya, dan mengumumkan komite kabinet AI khusus. Google, di sisi lain, tidak mengeluarkan pernyataan sebanding hari itu, meski model-model Gemini 4-nya mencetak rekor penggunaan.

:::peringatan
Kedua postingan bukan undang-undang, perjanjian, atau komitmen yang mengikat. Proposal OpenAI tidak menyebut angka ambang pertama, jadwal, maupun penegak aturan. Lima prinsip Amodei adalah kerangka undang-undang yang belum ada, dan masa tunggu 14 hari Anthropic sendiri secara eksplisit adalah eksperimen yang bisa berubah. Perlakukan keduanya sebagai tawaran pembuka, bukan aturan yang sudah berlaku.
:::

## What it means for you

Jika Anda memakai model-model ini, tidak ada yang berubah hari ini. Tidak ada model yang ditarik, tidak ada kemampuan yang dihapus, dan penundaan Anthropic menyangkut model yang bahkan belum mulai dilatih, bukan Claude yang Anda pakai sekarang. Dampak praktisnya, jika salah satu proposal mendapat dukungan, baru akan terasa nanti: peluncuran model paling mampu yang lebih lambat, pengujian pra-rilis yang lebih banyak, dan mungkin skor kemampuan publik yang bisa Anda bandingkan antar lab.

Sinyal yang lebih langsung menyangkut lab-lab itu sendiri. Kedua perusahaan kini tercatat mengatakan perlombaan ini membutuhkan batas kecepatan bersama, dan keduanya mengungkapkan sudah memperlambat diri sendiri, Anthropic selama enam minggu, OpenAI lewat jeda pada September yang sebelumnya tidak diungkap. Itu membuat keduanya sulit berargumen nanti bahwa kehati-hatian mustahil, dan pertanyaan itu kini dilempar ke seluruh industri: Google, xAI, Meta, dan Microsoft belum menjawab.

Yang masih belum jelas: apakah ada lab rival yang bergabung dengan tolok ukur perplexity bersama, apakah Kongres mengambil kerangka Amodei atau membiarkannya sebagai esai, dan berapa sebenarnya angka ambang kemampuan pertama itu. Sampai salah satu dari itu bergerak, 30 November tetap menjadi hari proposal, bukan hari batas.
