<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TWKery - Try Out Online</title>
    <style>
        :root {
            --primary: #3498db;
            --secondary: #2980b9;
            --success: #2ecc71;
            --danger: #e74c3c;
            --warning: #f39c12;
            --light: #f8f9fa;
            --dark: #343a40;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
        }
        
        .card {
            background: white;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            padding: 30px;
            margin-bottom: 20px;
        }
        
        .btn {
            display: inline-block;
            padding: 10px 20px;
            background-color: var(--primary);
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            transition: background-color 0.3s;
        }
        
        .btn:hover {
            background-color: var(--secondary);
        }
        
        .btn-success {
            background-color: var(--success);
        }
        
        .btn-danger {
            background-color: var(--danger);
        }
        
        .btn-warning {
            background-color: var(--warning);
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: 600;
        }
        
        input[type="text"] {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
        }
        
        input[type="password"] {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
        }
        
        .timer {
            font-size: 24px;
            font-weight: bold;
            text-align: center;
            margin: 20px 0;
            color: var(--danger);
        }
        
        .question-container {
            margin-bottom: 30px;
        }
        
        .question-number {
            font-size: 18px;
            font-weight: bold;
            margin-bottom: 10px;
            color: var(--primary);
        }
        
        .question-text {
            font-size: 16px;
            margin-bottom: 20px;
        }
        
        .options {
            margin-left: 20px;
        }
        
        .option {
            margin-bottom: 10px;
            padding: 10px;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.2s;
        }
        
        .option:hover {
            background-color: #f1f1f1;
        }
        
        .option.selected {
            background-color: #e3f2fd;
            border-left: 4px solid var(--primary);
        }
        
        .navigation {
            display: flex;
            justify-content: space-between;
            margin-top: 20px;
        }
        
        .result-container {
            text-align: center;
        }
        
        .score {
            font-size: 48px;
            font-weight: bold;
            color: var(--primary);
            margin: 20px 0;
        }
        
        .stats {
            display: flex;
            justify-content: space-around;
            margin: 30px 0;
        }
        
        .stat-item {
            text-align: center;
        }
        
        .stat-value {
            font-size: 24px;
            font-weight: bold;
            margin-bottom: 5px;
        }
        
        .stat-label {
            font-size: 14px;
            color: #666;
        }
        
        .leaderboard {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        
        .leaderboard th, .leaderboard td {
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }
        
        .leaderboard th {
            background-color: var(--primary);
            color: white;
        }
        
        .leaderboard tr:nth-child(even) {
            background-color: #f2f2f2;
        }
        
        .leaderboard tr:hover {
            background-color: #e9f7fe;
        }
        
        .hidden {
            display: none;
        }
        
        .error-message {
            color: var(--danger);
            font-size: 14px;
            margin-top: 5px;
            display: none;
        }
        
        .token-hint {
            font-size: 12px;
            color: #666;
            margin-top: 5px;
        }
        
        @media (max-width: 768px) {
            .container {
                padding: 10px;
            }
            
            .card {
                padding: 20px;
            }
            
            .stats {
                flex-direction: column;
            }
            
            .stat-item {
                margin-bottom: 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Halaman Utama -->
    <div id="home-page" class="container">
        <div class="card">
            <h1 style="text-align: center; color: var(--primary); margin-bottom: 20px;">Selamat Datang, Sahabat TWKery!</h1>
            <p style="text-align: center; margin-bottom: 30px;">Siapkan diri Anda untuk mengikuti try out online yang akan menguji pengetahuan Anda tentang Tes Wawasan Kebangsaan.</p>
            
            <div class="form-group">
                <label for="token">Token Try Out</label>
                <input type="password" id="token" placeholder="Masukkan token yang diberikan oleh admin">
                <div class="token-hint">Token bersifat rahasia dan hanya diberikan oleh administrator</div>
                <div class="error-message" id="token-error">Token tidak valid! Silakan hubungi administrator.</div>
            </div>
            
            <div class="form-group">
                <label for="name">Nama Peserta</label>
                <input type="text" id="name" placeholder="Masukkan nama lengkap Anda">
                <div class="error-message" id="name-error">Nama peserta harus diisi!</div>
            </div>
            
            <button id="start-btn" class="btn" style="width: 100%;">Mulai Try Out</button>
        </div>
    </div>

    <!-- Halaman Soal -->
    <div id="quiz-page" class="container hidden">
        <div class="card">
            <div class="timer" id="timer">30:00</div>
            
            <div class="question-container">
                <div class="question-number" id="question-number">Soal 1 dari 30</div>
                <div class="question-text" id="question-text"></div>
                
                <div class="options" id="options">
                    <!-- Opsi jawaban akan diisi oleh JavaScript -->
                </div>
            </div>
            
            <div class="navigation">
                <button id="prev-btn" class="btn">Sebelumnya</button>
                <button id="next-btn" class="btn">Selanjutnya</button>
            </div>
        </div>
    </div>

    <!-- Halaman Hasil -->
    <div id="result-page" class="container hidden">
        <div class="card">
            <div class="result-container">
                <h2 style="color: var(--primary); margin-bottom: 20px;">Hasil Try Out TWK</h2>
                <p id="participant-name" style="font-size: 18px; margin-bottom: 10px;"></p>
                
                <div class="score" id="final-score">0</div>
                
                <div class="stats">
                    <div class="stat-item">
                        <div class="stat-value" id="correct-answers">0</div>
                        <div class="stat-label">Jawaban Benar</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-value" id="wrong-answers">0</div>
                        <div class="stat-label">Jawaban Salah</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-value" id="time-left">0:00</div>
                        <div class="stat-label">Waktu Tersisa</div>
                    </div>
                </div>
                
                <h3 style="margin: 30px 0 20px;">Peringkat Peserta</h3>
                <table class="leaderboard" id="leaderboard">
                    <thead>
                        <tr>
                            <th>Peringkat</th>
                            <th>Nama</th>
                            <th>Skor</th>
                            <th>Waktu</th>
                        </tr>
                    </thead>
                    <tbody id="leaderboard-body">
                        <!-- Data peringkat akan diisi oleh JavaScript -->
                    </tbody>
                </table>
                
                <div style="margin-top: 30px;">
                    <button id="restart-btn" class="btn">Mulai Lagi</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Data soal
        const questions = [
            {
                question: "Dalam proses reformasi tata hukum Indonesia usul amandemen UUD Negara RI Tahun 1945 telah disepakati tidak merubah Pembukaan karena kedudukannya sebagai Pokok Kaidah Negara Fundamental, merubah Pembukaan sama dengan membubarkan negara. Pembukaan UUD Negara RI Tahun 1945 memenuhi syarat sebagai Pokok Kaidah Negara Fundamental karena memuat antara lain ....",
                options: [
                    "wawasan kebangsaan",
                    "tujuan negara Indonesia",
                    "tatanan kehidupan sosio budaya bangsa",
                    "kebijakan negara indonesia di bidang pembangunan",
                    "sistem ketatanegaraan politik dan pertahanan keamanan"
                ],
                correctAnswer: 1 // Index jawaban benar (0-based)
            },
            {
                question: "Sikap yang dapat ditunjukkan sebagai bentuk pengamalan alinea pertama pembukaan UUD Negara RI Tahun 1945 adalah rakyat Indonesia ....",
                options: [
                    "menentang adanya penjajahan dalam segala bentuk",
                    "mendukung invasi negara maju ke negara berkembang",
                    "mendukung kemerdekaan bangsa dalam wilayah yang sama",
                    "tunduk dan taat terhadap negara yang berjasa kepada Negara Indonesia",
                    "menolak terjadinya dominasi asing ke Negara Kesatuan Republik Indonesia"
                ],
                correctAnswer: 0
            },
            {
                question: "Pancasila sebagai ideologi terbuka memuat ide-ide dan gagasan-gagasan yang bersifat dinamis dan  mampu beradabtasi dengan kondisi yang berkembang sehingga melahirkan alternatif-alternatif pemecahan masalah kemasyarakatan dan kebangsaan seperti yang diharapkan. Ide-ide tersebut tidak lain adalah nilai-nilai Pancasila yang meliputi instrumental dan praksis. Yang dimaksud dengan nilai-nilai praksis dapat kita pahami dengan keterangan di bawah ini ….",
                options: [
                    "menghormati orang lain yang sedang melaksanakan ibadah agama.",
                    "membantu mensosialisasikan program-program pemerintah kepada rakyat.",
                    "Ketuhanan Yang Maha Esa menurut dasar kemanusiaan yang adil dan beradab.",
                    "memilih pemimpin daerah/negara sebaiknya yang memiliki keyakinan/agama yang sama.",
                    "melapor kepada pihak yang berwajib jika tidak melihat langsung suatu peristiwa kerusuhan."
                ],
                correctAnswer: 0
            },
            {
                question: "Sebagai sumber nilai, Pancasila memiliki makna ....",
                options: [
                    "sumber moral bermasyarakat, berbangsa dan bernegara",
                    "nilai-nilai setiap sila mengikat masyarakat tertentu",
                    "menjadi sumber yang harus dikembangkan",
                    "nilai-nilai pancasila dapat berubah-ubah",
                    "tiap-tiap nilai di yakini kebenarannya"
                ],
                correctAnswer: 0
            },
            {
                question: "Mamajukan kesejahteraan umum merupakan salah satu tujuan nasional yang tercantum dalam Pembukaan UUD NRI Tahun 1945 akan tetapi sampai saat ini pemerintah Indonesia masih belum mampu mewujudkan secara penuh tujuan tersebut karena berbagai macam sebab dan alasan, salah satu indikator kegagalan tersebut adalah ….",
                options: [
                    "sumber daya alam yang masih melimpah tanpa terawat",
                    "bangsa Indonesia belum mampu mengelola sendiri SDA yang dimiliki",
                    "masih mahalnya biaya produksi untuk mengolah kekayaan alam Indonesia",
                    "masih tingginya angka kemiskinan di Indonesia terutama di luar pulau Jawa",
                    "sebagian besar kekayaan alam Indonesia telah habis karena salah urus"
                ],
                correctAnswer: 3
            },
            {
                question: "Tuntutan reformasi menghendaki adanya amandemen UUD NRI Tahun 1945 salah satunya adalah Pasal 5 ayat (1) yaitu Presiden memegang kekuasaan membentuk Undang Undang dengan persetujuan DPRberubah menjadiPresiden berhak mengajukan Rancangan Undang Undang kepada DPR. Konsekuensi/akibat dari amandemen pasal tersebut adalah ….",
                options: [
                    "Presiden tidak lagi memiliki kewenangan di bidang legislatif",
                    "Presiden bersama DPR berwenang menetapkan undang-undang",
                    "Presiden hanya memegang kekuasaan eksekutif sekaligus judikatif",
                    "Kekuasaan presiden dalam kenegaraan berada di bawah kekuasaan DPR",
                    "DPR dapat menolak atau membatalkan semua kebijakan-kebijakan presiden"
                ],
                correctAnswer: 1
            },
            {
                question: "Berikut ini yang merupakan salah satu kewenangan Mahkamah Agung, yaitu ....",
                options: [
                    "memberikan pertimbangan hukum kepada Presiden dalam pemberian ataupun penolakan grasi",
                    "memeriksa dan memutus perkara tingkat pertama dan terakhir yang bersifat final dan meningkat",
                    "mengeksekusi pihak–pihak yang kalah dalam berperkara di pengadilan negeri dan pengadilan tinggi",
                    "memeriksa dan memutus perselisihan hasil pemilihan Presiden/wakil Presiden secara langsung",
                    "memeriksa dan memutus perselisihan antarlembaga yang tidak dapat diganggu gugat"
                ],
                correctAnswer: 0
            },
            {
                question: "Perhatikan contoh peristiwa berikut! Hakim dalam suatu persidangan telah membuat keputusan sesuai tuntutan jaksa terhadap terdakwa yang telah menabrak beberapa orang hingga meninggal dunia dengan sanksi hukum 15 tahun penjara sesuai Pasal 338 KUHP berbunyi (Barangsiapa sengaja merampas nyawa orang lain, diancam, karena pembunuhan, dengan pidana penjara paling lama lima belas tahun). Walaupun terdakwa mengaku tidak ada unsur kesengajaan menabrak para korban. Hal ini menunjukkan hakim telah membuat keputusan ….",
                options: [
                    "tidak adil karena pengakuan terdakwa tidak sengaja",
                    "adil karena didasarkan pada ketentuan hukum yang sesuai dengan fakta",
                    "tidak sah dan tidak adil karena hanya mempertimbangkan tuntutan jaksa",
                    "perlu didukung sebagai keputusan hukum walaupun masih diragukan kebenarannya",
                    "perlu adanya peninjauan kembali karena tidak mempertimbangkan unsur kemanusiaan"
                ],
                correctAnswer: 1
            },
            {
                question: "Media masa membeberkan tindak pidana korupsi secara besar-besaran sehingga pelaku mendapatkan sanksi sosial dari pemberitaan tersebut. Hal tersebut merupakan peran media massa dalam ….",
                options: [
                    "memberikan kontrol terhadap setiap kebijakan pemerintah dalam arti luas.",
                    "merumuskan agenda publik yang selalu menjadi perhatian para politisi.",
                    "memperkuat masyarakat dan menciptakan lembaga pemerintah yang kuat.",
                    "memberikan pendidikan politik kepada seluruh masyarakat pada umumnya.",
                    "memberikan pengawasan khusus dalam bidang politik kepada para pejabat."
                ],
                correctAnswer: 0
            },
            {
                question: "Konstitusi di Indonesia dijadikan sebagai alat untuk melaksanakan nilai-nilai yang terkandung dalam Pancasila. Dilihat dari sejauh mana tanggapan masyarakat terhadap konstitusi yang dibuat oleh negara maka ada tiga nilai yang dapat dikemukakan disini, yaitu:",
                options: [
                    "nilai normatif",
                    "nilai spiritual",
                    "nilai materiel",
                    "nilai estetika",
                    "nilai religi"
                ],
                correctAnswer: 0
            },
            {
                question: "Budi merupakan anak dari keluarga kaya raya akan tetapi hal ini tidak membuatnya menjadi sombong karena budi menyadari bahwa setiap orang memiliki hak dan kewajiban yang sama. Hal diatas merupakan contoh sikap yang sesuai denganPancasila sila ....",
                options: [
                    "pertama",
                    "kedua",
                    "ketiga",
                    "keempat",
                    "kelima"
                ],
                correctAnswer: 1
            },
            {
                question: "Pelanggaran HAM yang berbentuk kejahatan seperti penganiayaan, mencemarkan nama baik atau pemukulan seharusnya tidak perlu terjadi apabila setiap orang sudah mengerti tentang HAM. Berdasarkan hal tersebut di atas, diperlukan upaya untuk memahami pentingnya penghormatan, perlindungan dan penegakan HAM, dalam rangka .…",
                options: [
                    "melindungi hak-hak minoritas warga negara",
                    "mendukung hak-hak mayoritas warga negara",
                    "menjaga keamanan dan ketertiban masyarakat",
                    "melindungi hak setiap orang didalam masyarakat",
                    "memajukan pergaulan dalam hubungan Internasional"
                ],
                correctAnswer: 3
            },
            {
                question: "Negara Indonesia sebagai negara hukum sangat menjunjung tinggi penghormatan dan penghargaan terhadap HAM. Perlindungan hukum yang mengatur tentang Hak Asasi Manusia di Indonesia tertera pada Ketetapan MPR Republik Indonesia No . . . . .",
                options: [
                    "XVI/MPRI/1998 Tentang HAM",
                    "XVII/MPRI/1998 Tentang HAM",
                    "XVII/MPRI/1999 Tentang HAM",
                    "XVIII/MPRI/1998 Tentang HAM",
                    "XVIII/MPRI/1999 Tentang HAM"
                ],
                correctAnswer: 1
            },
            {
                question: "Upaya perlindungan HAM di Indonesia salah satunya dibuktikan dengan dibentuknya pengadilan HAM. Tugas dan wewenang Pengadilan HAM adalah memeriksa dan memutus perkara Pelanggaran HAM ....",
                options: [
                    "yang dilakukan oleh negara",
                    "berat dan ringan",
                    "internasional",
                    "yang ringan",
                    "yang berat"
                ],
                correctAnswer: 4
            },
            {
                question: "Hak yang diprioritaskan dalam pengaturan hak dan kewajiban yang terdapat dalam peraturan perundang-undangan adalahhak ....",
                options: [
                    "melaksanakan kewajiban secara tegas",
                    "tata cara dalam melakukan kewajiban",
                    "pelaksanaan hak yang terorganisir",
                    "kesetaraan antara warga negara",
                    "pemberian hak yang adil"
                ],
                correctAnswer: 3
            },
            {
                question: "Kerja sama internasional antarnegara penting sebagai konsekuensi menjadi bagian dari masyarakat internasional agar ....",
                options: [
                    "terjaminnya persatuan dan persaudaraan antarnegara",
                    "terpenuhinya kebutuhan dalam negeri masing - masing",
                    "setiap negara menempatkan perwakilannya di negara lain",
                    "konflik politik yang terjadi antarnegara ini bisa di minimalisir",
                    "terjaminnya kesejahteraan para warga negaranya masing - masing"
                ],
                correctAnswer: 1
            },
            {
                question: "Metrotvnews.com, Jakarta: Hari Ulang Tahun (HUT) ke-70 Pasukan Pengamanan Presiden (Paspampres) tercoreng akibat ulah beberapa anggota. Diantaranya, seorang anggota tertangkap membawa sabu 0,35 gram dan setengah butir pil ekstasi di bandara Kualanamu, Sumatera Utara. Sedangkan dua anggota lainnya memukul Satpol PP kecamatan Tanah Abang karena salah paham tetapi kasus ini tidak segera diproses. Dengan kasus seperti itu, menggambarkan sistem hukum di Indonesia. Apakah yang dapat dilakukan untuk mengatasi masalah seperti kasus di atas?",
                options: [
                    "Hakim sebagai pemberi putusan seharusnya tidak menjadi corong undang-undang yang hanya mengikuti peraturan perundang-undangan semata tanpa memperdulikan rasa keadilan. Hakim seharusnya mengikuti perundang-undangan dengan mementingkan rasa keadilan yang seadil-adilnya.",
                    "Perlunya perbaikan moral terhadap seluruh warga negara Indonesia dan aparatur penegak hukum karena perbaikan moral merupakan langkah utama untuk mengatasi masalah penegakkan hukum sehingga mempunyai kredibilitas tinggi.",
                    "Penegak hukum seharusnya berjalan tidak semata melihat fakta, akan tetapi menimbang serta melihat latar belakang peristiwa, apa alasan yang menyebabkan terjadinya kejadian tersebut, adanya unsur kemanusiaan dan menimbang rasa keadilan dalam memberikan keputusan. Hakim diwajibkan mencari dan menemukan kebenaran materil yang menyangkut nilai-nilai keadilan yang harus diwujudkan dalam peradilan pidana.",
                    "Mencukupi kebutuhan personal, sarana dan prasarana untuk pelaksanaan penegakan hukum di Indonesia",
                    "Turut andilnya pihak-pihak terkait yaitu kepolisian, kejaksaan, dan kehakiman dalam sosialisasi hukum ke masyarakat awam yang tidak mengerti hukum itu akan sangat membantu, bahwa hukum menurut pandangan mereka adalah suatu pembelajaran untuk menuju masyarakat yang lebih tertib dan taat hukum."
                ],
                correctAnswer: 1
            },
            {
                question: "ASEAN Free Trade Area (AFTA) merupakan wujud dari kesepakatan dari negara-negara ASEAN untuk membentuk suatu kawasan perdagangan bebas dalam rangka meningkatkan daya saing ekonomi kawasan regional ASEAN dengan menjadikan ASEAN sebagai basis produksi dunia. Dari pernyataan diatas maka AFTA termasuk hukum yang berlangsung pada saat akan datang atau disebut.....",
                options: [
                    "ius constitutum",
                    "ius constituendum",
                    "hukum asasi",
                    "yurispudensi",
                    "traktat"
                ],
                correctAnswer: 1
            },
            {
                question: "Hambatan penegakan HAM di Indonesia sebenarnya bukan karena kurangnya peraturan hukum tentang HAM. Ancaman hukuman berat dalam peraturan hukum tentang HAM Indonesia tidak dapat dilaksanakan akibat ....",
                options: [
                    "belum adanya lembaga hukum penegak HAM di Indonesia",
                    "terbunuhnya aktivis HAM Munir",
                    "masih lemahnya sikap mental aparat penegak hukum",
                    "tidak adanya pressure dari masyarakat dalam masalah pelanggaran HAM",
                    "kondisigeografis Indonesia yang berbentuk kepulauan"
                ],
                correctAnswer: 2
            },
            {
                question: "Dalam pelaksanan Pilkada di DKI Jakarta diduga  ada banyak kecurangan sehubungan dengan hal tersebut. Sikap warga yang sesuai Pancasila sebagai sumber nilai adalah ....",
                options: [
                    "kehidupan bangsa Indonesia harus sesuai dengan kepribadiannya",
                    "keberhasilan dan kemajuan bangsa Indonesia diukur dengan kepribadiannya",
                    "yang menjadi sumber ukuran baik atau tidak adalah kepribadianya",
                    "masyarakat Indonesia yang maju adalah yang tinggi intelektualnya",
                    "selalu berupaya menunjukan bangsa dan negara yang baik"
                ],
                correctAnswer: 0
            },
            {
                question: "Di salah satu kelas XII terdapat berbagai macam golongan.Ada siswa yang keturunan Tiongkok,  Pakistan dan Madura. Meskipun berbeda-bedasemua siswabelajar dan bekerjasama dengan rukun.Berdasarkan Pasal 36A siswa kelas XII telah mengaplikasikan peranan ….",
                options: [
                    "Pancasila",
                    "Sumpah Pemuda",
                    "Bhinneka Tunggal Ika",
                    "Undang-undang Dasar 1945",
                    "instrumen persatuan bangasa"
                ],
                correctAnswer: 2
            },
            {
                question: "Saat ini banyak terjadi kasus pelecehan seksual,perampokan dan tindak kekerasan lain yangsangat merugikan banyak orang. Kurangnya kesadaran berbangsa dan bernegara merupakan salah satu penyebabnya. Kasus tersebut mengisyaratkan belum terealisasikannya Pancasila sebagai ....",
                options: [
                    "idologi negara",
                    "dasar negara",
                    "kepribadian bangsa",
                    "tujuan negara",
                    "pandangan hidup"
                ],
                correctAnswer: 4
            },
            {
                question: "Dalam menghadapi pengaruh negatif dari luar negeri, perlu ditanamkan semangat nasionalisme kepada seluruh bangsa indonesia, karena dengan semangat nasionalisme bangsa indonesia mampu ....",
                options: [
                    "mempertahankan nilai-nilai luhur Pancasila",
                    "menghargai bangsanya secara berlebihan",
                    "memiliki rasa lebih tinggi dari bangsa lain",
                    "menghadapi tantangan dari Negara tetangga",
                    "menumbuhkan sikap chauvinisme terhadap negaranya"
                ],
                correctAnswer: 0
            },
            {
                question: "Kesadaran berbangsa dan berbegara semakin hari semakin melemah. Hal tersebut dapat terlihat dari berbagai kasus yang terjadi baik itu dilakukan oleh para pejabat, masyarakat maupun para remaja. Remaja diera ini cenderung mengalami penurunan kesadaran dalam berbangsa dan bernegara yang terlihat dari banyaknya tawuran antar pelajar, demo yang anarkis, pemakaian narkoba, penyiksaan, pergaulan bebas, minum-minuman keras dan lain sebagainya. Padahal peran para pemuda sangat besar bagi negeri ini kedepannya karena para pemuda yang kelak akan menjalankan sistem pemerintahan di Indonesia. Berdasarkan kasus tersebut, hal yang menyebabkan menurunnya kesadaran berbangsa dan bernegara di kalangan para remaja yakni...",
                options: [
                    "terdapatnya perkawinan campuran antara WNI dengan WNA yang menghasilkan keturunan yang terpengaruh dari dua kebudayaan berbeda dan membuat sang anak lebih condong ke budaya asing daripada budaya asli Indonesia.",
                    "pemuda saat ini cenderung bersikap induvidualis dan mementingkan diri sendiri daripada kepentingan dan kebaikan bersama, serta cenderung tidak mau tahu mengenai persoalan disekitarnya sehingga melemahnya kesadaran dan kepekaan sosial.",
                    "tidakadanya dampak positif dari adanya globalisasi",
                    "adanya pertukaran pelajar yang menyebabkan pelajar Indonesia menjadi kurang menghargai nilai-nilai dasar Pancasila",
                    "diberlakukannya naturalisasi di Indonesia sehingga tercampurnya budaya asing di Indonesia"
                ],
                correctAnswer: 1
            },
            {
                question: "Citra mendapat beasiswa kuliah di Amerika Serikat. Di sana dia berinteraksi dengan budaya baru seperti menghargai waktu, berani mengemukakan pendapat, sikap hidup individualis, mengenakan pakaian ketat di depan umum dan sikap glamor. Tindakan yang sebaiknya dilakukan Citra adalah ....",
                options: [
                    "langsung menerima budaya asing",
                    "menolak masuknya budaya asing",
                    "menerima budaya asing yang sesuai",
                    "mempelajari dan mengembangkan budaya asing",
                    "menerima budaya asing yang lebih menguntungkan pribadi"
                ],
                correctAnswer: 2
            },
            {
                question: "Perbuatan yang menunjukkan penghormatan dan penghargaan atas keberagaman sangat penting dalam meminimalisasi ancaman disintegrasi bangsa. Perbuatan yang menunjukkan penghormatan dan penghargaan atas keberagaman seperti ....",
                options: [
                    "memaafkan kesalahan yang dilakukan teman berbeda agama",
                    "mematuhi segala peraturan perundang-undangan di Indonesia",
                    "tidak mengganggu orang lain yang sedang melaksanakan ibadah",
                    "memaafkan kesalahan yang diperbuat saudara sebangsa dan seagama",
                    "berusaha meningkatkan keamanan sesuai agama dan kepercayaan masing-masin"
                ],
                correctAnswer: 2
            },
            {
                question: "Pemerintahan yang demokratis pada hakikatnya adalah pemerintahan dari rakyat, oleh rakyat dan untuk rakyat. Agar terlaksananya pemerintahan yang berorientasi pada kepentingan rakyat, maka  salah satu cara yang dapat dilakukan oleh pemerintah adalah ....",
                options: [
                    "melaksanakan hanya yang menjadi program pemerintah saja",
                    "bersama masyarakat bersinergi dalam mencapai tujuan  pemerintah",
                    "tidak mendengarkan apa yang menjadi keluhan dan keinginan masyarakat",
                    "mengedepankan kerjasama demi tercapainya tujuan dan cita-cita pemerintah",
                    "melaksanakan program pro kerakyatan yang berorientasi pada kesejahteraan rakyat"
                ],
                correctAnswer: 4
            },
            {
                question: "Pak Lurah berpesan agar setiap warga desa Sukamulya dapat berpartisipasi dalam rangka menjaga persatuan dan kesatuan. Bentuk perbuatan yang mencerminkan komitmen menjaga persatuan di lingkungan masyarakat adalah ....",
                options: [
                    "Pak Jalal rajin memberikan sembako bagi warga kurang mampu",
                    "Pak Misbah rajin mengikuti kerja bakti di kampung",
                    "Pak Hasan rajin beribadah di masjid",
                    "Pak Agus rajin membersihkan selokan",
                    "Pak Soleh menjadi ketua RT"
                ],
                correctAnswer: 1
            },
            {
                question: "Tantangan dalam meningkatkan kesadaran berbangsa dan bernegara di Indonesia sangat kompleks. Upaya yang dapat dilakukan untuk meningkatkan kesadaran berbangsa dan bernegara yaitu ....",
                options: [
                    "menggunakan produk dalam negeri karena dapat menggerakkan roda perekonomian",
                    "menganggap derajat bangsanya paling unggul, sedangkan derajat bangsa lain rendah",
                    "memilih membeli barang luar negeri daripada membuat sendiri karena ongkosnya lebih mahal",
                    "mengasingkan diri dari bangsa lain dari pada bangsa lain",
                    "menggunakan produk negeri yang bermerk terkenal"
                ],
                correctAnswer: 0
            },
            {
                question: "Dengan diterapkannya otonomi daerah, pemerintah daerah diberi kewenangan untuk mengurusi daerahnya, meskipun ada beberapa kewenangan yang tetap menjadi kewenangan pemerintah pusat. Kewenangan pemerintah daerah diantara dalam bidang ....",
                options: [
                    "agama",
                    "yustisi",
                    "keamanan",
                    "moneter/fiskal",
                    "sosial budaya"
                ],
                correctAnswer: 4
            }
        ];

        // Variabel global
        const VALID_TOKEN = "ADER123"; // Token rahasia, hanya admin yang tahu
        let currentQuestion = 0;
        let userAnswers = new Array(questions.length).fill(null);
        let timer;
        let timeLeft = 30 * 60; // 30 menit dalam detik
        let participantName = "";
        
        // Data peserta untuk leaderboard (disimpan di localStorage)
        let leaderboardData = JSON.parse(localStorage.getItem('twkeryLeaderboard')) || [];

        // Elemen DOM
        const homePage = document.getElementById('home-page');
        const quizPage = document.getElementById('quiz-page');
        const resultPage = document.getElementById('result-page');
        
        const startBtn = document.getElementById('start-btn');
        const prevBtn = document.getElementById('prev-btn');
        const nextBtn = document.getElementById('next-btn');
        const restartBtn = document.getElementById('restart-btn');
        
        const tokenInput = document.getElementById('token');
        const nameInput = document.getElementById('name');
        
        const timerDisplay = document.getElementById('timer');
        const questionNumber = document.getElementById('question-number');
        const questionText = document.getElementById('question-text');
        const optionsContainer = document.getElementById('options');
        
        const participantNameDisplay = document.getElementById('participant-name');
        const finalScore = document.getElementById('final-score');
        const correctAnswersDisplay = document.getElementById('correct-answers');
        const wrongAnswersDisplay = document.getElementById('wrong-answers');
        const timeLeftDisplay = document.getElementById('time-left');
        const leaderboardBody = document.getElementById('leaderboard-body');
        
        const tokenError = document.getElementById('token-error');
        const nameError = document.getElementById('name-error');

        // Event Listeners
        startBtn.addEventListener('click', startQuiz);
        prevBtn.addEventListener('click', showPreviousQuestion);
        nextBtn.addEventListener('click', showNextQuestion);
        restartBtn.addEventListener('click', restartQuiz);

        // Fungsi untuk memulai kuis
        function startQuiz() {
            const token = tokenInput.value.trim();
            participantName = nameInput.value.trim();
            
            // Reset error messages
            tokenError.style.display = 'none';
            nameError.style.display = 'none';
            
            let hasError = false;
            
            if (!token) {
                tokenError.textContent = 'Token harus diisi!';
                tokenError.style.display = 'block';
                hasError = true;
            } else if (token !== VALID_TOKEN) {
                tokenError.textContent = 'Token tidak valid! Silakan hubungi administrator.';
                tokenError.style.display = 'block';
                hasError = true;
            }
            
            if (!participantName) {
                nameError.textContent = 'Nama peserta harus diisi!';
                nameError.style.display = 'block';
                hasError = true;
            }
            
            if (hasError) {
                return;
            }
            
            homePage.classList.add('hidden');
            quizPage.classList.remove('hidden');
            
            startTimer();
            showQuestion(currentQuestion);
        }

        // Fungsi untuk menampilkan soal
        function showQuestion(index) {
            const question = questions[index];
            
            questionNumber.textContent = `Soal ${index + 1} dari ${questions.length}`;
            questionText.textContent = question.question;
            
            optionsContainer.innerHTML = '';
            
            question.options.forEach((option, i) => {
                const optionElement = document.createElement('div');
                optionElement.className = 'option';
                if (userAnswers[index] === i) {
                    optionElement.classList.add('selected');
                }
                
                optionElement.innerHTML = `<strong>${String.fromCharCode(65 + i)}.</strong> ${option}`;
                optionElement.addEventListener('click', () => selectAnswer(i));
                
                optionsContainer.appendChild(optionElement);
            });
            
            // Atur status tombol navigasi
            prevBtn.disabled = index === 0;
            nextBtn.textContent = index === questions.length - 1 ? 'Selesai' : 'Selanjutnya';
        }

        // Fungsi untuk memilih jawaban
        function selectAnswer(answerIndex) {
            userAnswers[currentQuestion] = answerIndex;
            
            // Update tampilan opsi yang dipilih
            const options = document.querySelectorAll('.option');
            options.forEach((option, i) => {
                if (i === answerIndex) {
                    option.classList.add('selected');
                } else {
                    option.classList.remove('selected');
                }
            });
        }

        // Fungsi untuk menampilkan soal sebelumnya
        function showPreviousQuestion() {
            if (currentQuestion > 0) {
                currentQuestion--;
                showQuestion(currentQuestion);
            }
        }

        // Fungsi untuk menampilkan soal berikutnya
        function showNextQuestion() {
            if (currentQuestion < questions.length - 1) {
                currentQuestion++;
                showQuestion(currentQuestion);
            } else {
                // Jika sudah di soal terakhir, selesaikan kuis
                finishQuiz();
            }
        }

        // Fungsi untuk memulai timer
        function startTimer() {
            timer = setInterval(() => {
                timeLeft--;
                
                const minutes = Math.floor(timeLeft / 60);
                const seconds = timeLeft % 60;
                timerDisplay.textContent = `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
                
                if (timeLeft <= 0) {
                    clearInterval(timer);
                    finishQuiz();
                }
            }, 1000);
        }

        // Fungsi untuk menyelesaikan kuis
        function finishQuiz() {
            clearInterval(timer);
            
            // Hitung skor
            let correctCount = 0;
            userAnswers.forEach((answer, index) => {
                if (answer === questions[index].correctAnswer) {
                    correctCount++;
                }
            });
            
            const score = correctCount * 5;
            const wrongCount = questions.length - correctCount;
            
            // Format waktu tersisa
            const minutesLeft = Math.floor(timeLeft / 60);
            const secondsLeft = timeLeft % 60;
            const timeLeftFormatted = `${minutesLeft.toString().padStart(2, '0')}:${secondsLeft.toString().padStart(2, '0')}`;
            
            // Simpan hasil ke leaderboard
            const result = {
                name: participantName,
                score: score,
                timeLeft: timeLeft,
                timestamp: new Date().toISOString()
            };
            
            leaderboardData.push(result);
            
            // Urutkan leaderboard berdasarkan skor (tertinggi) dan waktu tersisa (tercepat)
            leaderboardData.sort((a, b) => {
                if (b.score !== a.score) {
                    return b.score - a.score;
                }
                return b.timeLeft - a.timeLeft; // Waktu tersisa lebih besar = lebih cepat selesai
            });
            
            // Simpan ke localStorage
            localStorage.setItem('twkeryLeaderboard', JSON.stringify(leaderboardData));
            
            // Tampilkan hasil
            showResults(score, correctCount, wrongCount, timeLeftFormatted);
        }

        // Fungsi untuk menampilkan hasil
        function showResults(score, correctCount, wrongCount, timeLeftFormatted) {
            quizPage.classList.add('hidden');
            resultPage.classList.remove('hidden');
            
            participantNameDisplay.textContent = participantName;
            finalScore.textContent = score;
            correctAnswersDisplay.textContent = correctCount;
            wrongAnswersDisplay.textContent = wrongCount;
            timeLeftDisplay.textContent = timeLeftFormatted;
            
            // Tampilkan leaderboard
            leaderboardBody.innerHTML = '';
            leaderboardData.forEach((participant, index) => {
                const row = document.createElement('tr');
                
                // Format waktu
                const minutes = Math.floor(participant.timeLeft / 60);
                const seconds = participant.timeLeft % 60;
                const timeFormatted = `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
                
                row.innerHTML = `
                    <td>${index + 1}</td>
                    <td>${participant.name}</td>
                    <td>${participant.score}</td>
                    <td>${timeFormatted}</td>
                `;
                
                leaderboardBody.appendChild(row);
            });
        }

        // Fungsi untuk memulai ulang kuis
        function restartQuiz() {
            currentQuestion = 0;
            userAnswers = new Array(questions.length).fill(null);
            timeLeft = 30 * 60;
            
            resultPage.classList.add('hidden');
            homePage.classList.remove('hidden');
            
            // Reset form
            tokenInput.value = '';
            nameInput.value = '';
            
            // Reset error messages
            tokenError.style.display = 'none';
            nameError.style.display = 'none';
        }
    </script>
</body>
</html>
