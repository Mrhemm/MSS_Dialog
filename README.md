# MSS Dialog Processing

Repositori ini berisi korpus transkrip wawancara mahasiswa FEB UGM terkait program Mandatory Soft Skill (MSS) beserta keluaran tabel terstruktur (`data/transkrip_formatted.xlsx`). README ini merangkum rancangan **Bab Metode** yang akan dipakai pada naskah akhir sekaligus catatan replikasi pemrosesan teks.

---

## 3. Metode Penelitian

### 3.1 Desain Penelitian

Penelitian ini menggunakan pendekatan kualitatif deskriptif dengan teknik analisis isi teks yang dipadukan dengan analisis teks berbasis Natural Language Processing (NLP) dan uji statistik internal. Fokus penelitian adalah menjawab pertanyaan: bagaimana mahasiswa FEB UGM memaknai nilai, keadilan, dan posisi program Mandatory Soft Skill (MSS) dalam ekosistem pengembangan soft skill yang mereka jalani, terutama dalam hubungannya dengan aktivitas lain seperti organisasi, kepanitiaan, dan magang.

Analisis NLP dan uji statistik dalam penelitian ini tidak digunakan untuk melakukan generalisasi statistik ke seluruh populasi mahasiswa FEB UGM. Statistik dipakai untuk menguji kekuatan pola di dalam korpus wawancara yang tersedia dan untuk mendukung inferensi kualitatif tentang struktur makna dan narasi yang muncul.

### 3.2 Subjek dan Teknik Sampling

Subjek penelitian adalah sekitar 20 mahasiswa aktif FEB UGM dari berbagai program studi dan angkatan yang telah mengikuti minimal satu sesi Mandatory Soft Skill. Pemilihan informan dilakukan menggunakan teknik purposive sampling dengan mempertimbangkan variasi berikut.

1. Program studi (Ilmu Ekonomi, Manajemen, Akuntansi).
2. Angkatan masuk.
3. Tingkat keterlibatan dalam kegiatan non akademik seperti organisasi, kepanitiaan, dan magang.

Teknik purposive dipilih karena tujuan penelitian adalah menggali kedalaman dan variasi pengalaman serta cara pandang mahasiswa terhadap MSS, bukan memperoleh sampel acak yang representatif secara statistik terhadap seluruh populasi.

### 3.3 Data dan Sumber Data

Data utama berupa transkrip wawancara semi terstruktur yang menggali:

1. Pemahaman responden tentang soft skill dan pengalaman mereka mengikuti MSS.
2. Penilaian terhadap desain dan pelaksanaan MSS, termasuk metode pengajaran, interaktivitas, dan relevansi materi.
3. Persepsi mengenai keadilan dan tekanan akibat status MSS sebagai program wajib, terutama ketika dikaitkan dengan syarat akademik seperti skripsi dan benturan dengan jadwal lain.
4. Cara responden memposisikan MSS dibandingkan dengan pengalaman pengembangan soft skill di organisasi, kepanitiaan, magang, lomba, dan pelatihan eksternal.
5. Pandangan responden terhadap bentuk insentif dan rekognisi yang mungkin diberikan terkait MSS maupun aktivitas lain.

Seluruh wawancara direkam dan kemudian ditranskrip. Transkrip disusun dalam format terstruktur per giliran bicara (turn level) dengan kolom sebagai berikut: (1) `interview_id`, (2) `respondent_id`, (3) `turn_no`, (4) `speaker_role` (interviewer atau respondent), (5) `speaker_label`, dan (6) `text`. Hanya baris dengan `speaker_role = respondent` yang digunakan sebagai unit analisis dalam tahap NLP dan analisis statistik.

### 3.4 Prosedur Pengumpulan Data

Wawancara semi terstruktur dilaksanakan secara tatap muka atau daring sesuai ketersediaan responden. Pewawancara menjelaskan tujuan penelitian dan memperoleh persetujuan partisipasi (informed consent), termasuk persetujuan perekaman audio. Panduan wawancara mencakup pertanyaan terbuka yang diarahkan pada empat klaster tema utama yang telah disebutkan pada bagian 3.3, namun pewawancara tetap memberikan ruang bagi responden untuk mengembangkan jawaban secara bebas sesuai pengalaman masing masing.

Perekaman audio kemudian ditranskrip secara verbatim. Transkrip yang telah diselesaikan diperiksa kembali untuk mengurangi salah dengar dan memastikan bahwa informasi penting tidak terlewat. Setelah itu, transkrip dipetakan ke dalam format tabel terstruktur seperti dijelaskan sebelumnya, sehingga setiap giliran bicara responden menjadi satu baris data.

### 3.5 Pra Pemrosesan Teks

Sebelum dianalisis, teks jawaban responden melalui beberapa tahap pra pemrosesan:

1. **Seleksi unit analisis**

   Data difilter sehingga hanya mencakup baris dengan `speaker_role = respondent`. Analisis dapat dilakukan pada dua level:

   * level giliran bicara (turn level),
   * dan level dokumen per responden (gabungan seluruh turn satu responden).

   Unit utama untuk analisis isi dan sentimen adalah segmen teks responden per turn, sedangkan untuk topic modelling dan embedding dokumen digunakan agregasi teks per responden.

2. **Normalisasi teks**

   * Seluruh teks diubah menjadi huruf kecil.
   * Tanda baca dan karakter non alfabet yang tidak relevan dibersihkan.
   * Ekspresi pengisi yang tidak informatif (seperti "eee", "kayak", "apa namanya") dapat dihapus jika mengganggu pemodelan.

3. **Tokenisasi**

   Teks dipecah menjadi token kata (unigram) dan, bila diperlukan, frasa dua atau tiga kata (bigram dan trigram), misalnya "mandatory soft skill", "time management", "wajib skripsi", "weekend kepotong".

4. **Stopword removal**

   Kata fungsi umum (seperti "dan", "yang", "itu") serta stopword tambahan yang tidak berkontribusi pada makna analitis dihapus, sehingga fokus berpindah ke istilah bermakna seperti "terpaksa", "relevan", "interaktif", "organisasi", "magang", "sertifikat", dan lain lain.

5. **Stemming atau lemmatization**

   Kata kata dikembalikan ke bentuk dasarnya untuk menghindari fragmentasi frekuensi. Contoh: "mengikuti", "ikut", "diikutin" diseragamkan menjadi "ikut"; "tertekan", "menekan" menjadi "tekan".

Pra pemrosesan dilakukan menggunakan perangkat lunak analisis teks (misalnya paket NLP bahasa Indonesia pada Python atau perangkat lunak khusus analisis teks), dan prosedurnya didokumentasikan untuk menjaga keterulangan analisis.

### 3.6 Analisis Isi dan Pengodean Tematik

Analisis isi dilakukan secara kualitatif melalui serangkaian tahap berikut:

1. **Open coding**

   Peneliti membaca korpus jawaban responden dan menandai segmen segmen teks yang relevan dengan fokus penelitian, antara lain:

   * narasi tentang nilai atau manfaat MSS (misalnya MSS dianggap memberi insight, membuka perspektif baru, atau justru terlalu generik),
   * narasi tentang keadilan atau ketidakadilan MSS (misalnya rasa terpaksa, kaitan dengan syarat skripsi, beban waktu weekend, benturan dengan kegiatan lain),
   * cara responden memposisikan MSS dalam keseluruhan ekosistem pengembangan soft skill yang mereka jalani (misalnya sebagai formalitas administratif, sebagai pelengkap, atau sebagai ruang belajar yang benar benar penting),
   * narasi tentang organisasi, kepanitiaan, magang, lomba, dan pelatihan eksternal sebagai ruang soft skill alternatif.

2. **Penyusunan codebook**

   Kode kode yang muncul kemudian disusun menjadi codebook yang memuat nama kode, definisi operasional, dan contoh kutipan. Beberapa kategori utama antara lain:

   * `NILAI_MSS_POS` dan `NILAI_MSS_NEG` untuk menangkap penilaian positif atau negatif terhadap nilai MSS,
   * `KEADILAN_MSS` untuk segmen yang secara eksplisit membahas aspek keadilan atau ketidakadilan MSS,
   * `POSISI_MSS_PUSAT`, `POSISI_MSS_PINGGIR`, dan `POSISI_MSS_FORMALITAS` untuk menggambarkan posisi MSS dalam ekosistem soft skill,
   * `ORG_SOFTSKILL` untuk segmen yang menonjolkan organisasi atau kepanitiaan sebagai sarana utama pengembangan soft skill.

3. **Coding korpus**

   Setiap segmen teks responden dikode sesuai codebook. Hasil coding diekspor dalam bentuk matriks dokumen per kode yang memuat informasi apakah suatu kode muncul dalam segmen atau dokumen tertentu. Matriks ini menjadi dasar analisis tematik dan tabulasi frekuensi.

### 3.7 Analisis Teks Berbasis NLP dan Statistik

Untuk memperkuat temuan kualitatif dan memeriksa konsistensi pola di dalam korpus, penelitian ini menggunakan beberapa teknik NLP dan analisis statistik internal sebagai berikut.

#### 3.7.1 Analisis frekuensi dan tf idf

Pertama, dilakukan perhitungan frekuensi kemunculan kata dan frasa kunci di seluruh korpus jawaban responden. Selanjutnya, digunakan skema Term Frequency Inverse Document Frequency (tf idf) untuk mengidentifikasi kata dan frasa yang paling khas di dalam dokumen tertentu atau dalam kelompok segmen tertentu, misalnya segmen yang membahas MSS dibandingkan segmen yang membahas organisasi atau proker.

Hasil analisis frekuensi dan tf idf digunakan untuk:

1. Mengidentifikasi istilah istilah yang dominan ketika responden berbicara tentang nilai dan keadilan MSS.
2. Melihat istilah apa yang paling sering muncul ketika responden berbicara tentang organisasi, kepanitiaan, dan magang sebagai ruang pengembangan soft skill.

#### 3.7.2 Analisis sentimen segmen MSS vs organisasi

Untuk menguji apakah narasi tentang MSS cenderung memiliki muatan emosional yang berbeda dibandingkan narasi tentang organisasi atau proker, dilakukan analisis sentimen berbasis kamus dan uji perbedaan skor.

1. **Penyusunan kamus sentimen**

   Disusun kamus sentimen bahasa Indonesia yang membedakan kata dengan konotasi positif (misalnya "bermanfaat", "menarik", "membantu", "inspiratif") dan negatif (misalnya "membosankan", "capek", "terpaksa", "ngantuk", "ribet"). Kamus ini dapat ditambah dengan kategori khusus yang relevan dengan konteks keadilan, seperti kata kata "wajib", "ancaman", "dipaksa", "takut".

2. **Skor sentimen per segmen**

   Untuk setiap segmen teks responden dihitung skor sentimen sederhana, misalnya:

   * skor sentimen = (jumlah token positif − jumlah token negatif) dibagi dengan jumlah token relevan dalam segmen, atau
   * rasio kata positif terhadap total kata bermakna.

3. **Pengelompokan segmen**

   Segmen diklasifikasikan ke dalam dua kelompok tema utama berdasarkan coding:

   * segmen bertema MSS, yaitu segmen yang dikode dengan kategori seperti `NILAI_MSS_*`, `KEADILAN_MSS`, atau kategori lain yang jelas membahas MSS secara langsung,
   * segmen bertema organisasi atau proker, yaitu segmen yang dikode dengan kategori seperti `ORG_SOFTSKILL` atau kategori lain yang membahas organisasi, kepanitiaan, dan magang sebagai ruang soft skill.

4. **Uji perbedaan skor sentimen**

   Distribusi skor sentimen pada segmen bertema MSS dibandingkan dengan segmen bertema organisasi atau proker.

   * Jika distribusi skor mendekati normal, digunakan uji t dua sampel independen untuk membandingkan rata rata skor sentimen antara kedua kelompok.
   * Jika distribusi jauh dari normal atau ukuran sampel per kelompok sangat berbeda, digunakan uji non parametrik seperti uji Mann Whitney.

   Uji ini dilakukan semata mata untuk menilai apakah, dalam korpus wawancara yang dianalisis, narasi tentang MSS secara sistematis lebih positif atau lebih negatif dibanding narasi tentang organisasi atau proker. Hasil uji tidak dimaknai sebagai generalisasi statistik ke populasi mahasiswa, tetapi sebagai bukti tambahan bahwa perbedaan pola narasi yang ditemukan secara kualitatif juga tercermin secara konsisten dalam pola skor sentimen di korpus.

#### 3.7.3 Analisis co occurrence dan uji asosiasi mandatory dengan kata tekanan

Untuk menjawab aspek keadilan MSS, khususnya bagaimana responden mengaitkan status "mandatory" dengan pengalaman tekanan, dilakukan analisis co occurrence kata dan uji asosiasi sebagai berikut.

1. **Matriks co occurrence bigram**

   Dari korpus token yang telah diproses, dibentuk bigram (pasangan dua kata berurutan) untuk seluruh segmen jawaban responden. Kemudian dihitung frekuensi kemunculan bigram yang melibatkan kata "mandatory" dan kata kata yang merepresentasikan tekanan, misalnya "wajib", "skripsi", "takut", "terpaksa", "ancaman".

   Misalnya, bigram seperti "mandatory skripsi", "mandatory wajib", "mandatory terpaksa" dicatat frekuensinya.

2. **Tabel kontingensi dan uji chi square**

   Untuk menguji apakah kata "mandatory" lebih sering muncul dalam konteks kata tekanan daripada yang diharapkan secara acak, disusun tabel kontingensi yang membedakan:

   * bigram yang mengandung "mandatory" dan kata tekanan,
   * bigram yang mengandung "mandatory" namun tidak diikuti kata tekanan,
   * bigram lain yang mengandung kata tekanan tanpa "mandatory",
   * bigram lain yang tidak mengandung "mandatory" maupun kata tekanan.

   Berdasarkan tabel ini dilakukan uji chi square untuk menguji hipotesis nol bahwa tidak ada asosiasi khusus antara kemunculan "mandatory" dan kata tekanan di dalam korpus. Nilai chi square yang tinggi dan p value yang rendah menunjukkan bahwa "mandatory" secara signifikan lebih sering berpasangan dengan kata tekanan dibandingkan yang diharapkan jika kemunculan kata kata ini independen.

3. **Uji permutasi pada level bigram**

   Sebagai alternatif yang lebih fleksibel, dapat dilakukan uji permutasi. Dalam uji ini:

   * urutan token diacak berkali kali (misalnya seribu kali) untuk mensimulasikan kondisi di mana kata kata muncul secara acak,
   * pada setiap pengacakan dihitung kembali frekuensi bigram antara "mandatory" dan kata kata tekanan,
   * distribusi frekuensi hasil permutasi digunakan sebagai distribusi acuan, dan frekuensi co occurrence aktual dibandingkan dengan distribusi acuan tersebut.

   Jika frekuensi aktual jauh lebih tinggi daripada hampir semua nilai dalam distribusi permutasi, maka dapat disimpulkan bahwa asosiasi "mandatory" dengan kata tekanan tidak terjadi secara kebetulan tetapi merupakan pola bahasa yang konsisten dalam narasi responden.

Seperti pada uji sentimen, uji chi square dan uji permutasi ini diinterpretasikan sebagai uji terhadap struktur dan pola bahasa di dalam korpus, bukan sebagai inferensi statistik ke populasi mahasiswa secara luas.

#### 3.7.4 Analisis topik dan pemetaan posisi MSS dalam ekosistem soft skill

Sebagai pelengkap, dilakukan analisis topik (topic modelling) pada gabungan teks per responden untuk mengidentifikasi tema laten yang muncul tanpa dipaksakan oleh peneliti. Model topik sederhana, misalnya Latent Dirichlet Allocation (LDA), digunakan untuk menghasilkan beberapa topik utama yang merepresentasikan:

1. narasi MSS sebagai kewajiban administratif,
2. narasi MSS sebagai sumber insight dan pengetahuan baru,
3. narasi tentang beban waktu dan benturan dengan aktivitas lain,
4. narasi tentang organisasi dan kepanitiaan sebagai ruang soft skill utama.

Topik yang dihasilkan diinterpretasikan dengan cara menghubungkan kata kunci utama dalam setiap topik dan contoh kutipan responden yang memiliki proporsi topik tersebut tinggi. Analisis ini membantu memetakan secara lebih sistematis posisi MSS dalam keseluruhan ekosistem pengembangan soft skill yang dialami mahasiswa.

### 3.8 Validitas, Reliabilitas, dan Batas Inferensi

Validitas dalam penelitian ini dijaga melalui beberapa cara. Pertama, dengan triangulasi teknik, yaitu menggabungkan pembacaan kualitatif mendalam, coding tematik, dan analisis statistik internal terhadap teks. Kedua, dengan menyediakan contoh kutipan yang representatif untuk setiap tema utama sehingga pembaca dapat menilai sendiri kesesuaian antara interpretasi peneliti dengan data.

Reliabilitas coding ditingkatkan dengan penyusunan codebook yang jelas dan konsisten. Bila memungkinkan, sebagian data dikode ulang oleh peneliti yang sama pada waktu berbeda atau oleh pembaca kedua untuk memeriksa konsistensi pemberian kode.

Terkait inferensi, penelitian ini secara eksplisit tidak melakukan generalisasi statistik ke populasi seluruh mahasiswa FEB UGM karena ukuran sampel yang terbatas dan penggunaan teknik purposive sampling. Uji statistik yang digunakan bersifat internal, yaitu untuk menguji kekuatan dan konsistensi pola di dalam korpus teks yang dianalisis. Inferensi yang dibangun bersifat analitik dan konseptual, yaitu penarikan kesimpulan mengenai cara mahasiswa memaknai nilai, keadilan, dan posisi program Mandatory Soft Skill berdasarkan pola tema, pola bahasa, dan asosiasi kata yang muncul secara konsisten di dalam data wawancara.

**Catatan tentang data repositori**: Transkrip wawancara mentah dalam format `.docx` tersedia di folder `Transkrip/`. Data yang telah diproses dan diformat sesuai spesifikasi pada bagian 3.3 tersedia dalam file `data/transkrip_formatted.xlsx`. File Excel ini memuat seluruh giliran bicara (baik interviewer maupun respondent) dengan kolom yang telah disebutkan sebelumnya. Untuk analisis sesuai metodologi di atas, filter data sehingga hanya mencakup baris dengan `speaker_role = respondent`.

---

## Replikasi Pemrosesan Transkrip

### Menggunakan Jupyter Notebook (Direkomendasikan)

1. **Persiapan lingkungan dengan Conda (direkomendasikan)**
   ```bash
   cd /Users/athamawardi/Desktop/MSS_Dialog
   conda env create -f environment.yml
   conda activate mss-dialog
   jupyter notebook process_transkrip.ipynb
   ```

2. **Atau menggunakan pip dan virtual environment**
   ```bash
   cd /Users/athamawardi/Desktop/MSS_Dialog
   python3 -m venv .venv
   source .venv/bin/activate  # atau `.venv\Scripts\activate` di Windows
   pip install -r requirements.txt
   jupyter notebook process_transkrip.ipynb
   ```

3. **Menjalankan notebook**
   - Buka file `process_transkrip.ipynb` di Jupyter Notebook
   - Jalankan semua cell secara berurutan (Cell → Run All)
   - Notebook akan:
     - Membaca seluruh file `.docx` di folder `Transkrip/`
     - Memecah paragraf menjadi kalimat dan mendeteksi pembicara (INT vs RESP)
     - Memberi label `turn_no`, `speaker_role`, `speaker_label`, dan prefix `INT:` / `RESP:`
     - Mengekspor tabel ke `data/transkrip_formatted.xlsx`

4. **Output**
   - File Excel siap pakai dengan 6 kolom: `interview_id`, `respondent_id`, `turn_no`, `speaker_role`, `speaker_label`, `text`
   - Gunakan filter `speaker_role = respondent` sebelum memasuki pipeline analisis pada Bab 3.5–3.7


