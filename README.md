<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


    { "en": "Apa Kepanjangan Dari MOSFET?", "id": "Metal-Oxide-Semiconductor Field-Effect Transistor." },
    { "en": "Sebutkan Tiga Terminal Utama MOSFET?", "id": "Gate, Drain, Dan Source." },
    { "en": "Apa Fungsi Dari Terminal Gate?", "id": "Mengontrol Aliran Arus Listrik." },
    { "en": "Apa Bahan Semikonduktor Utama MOSFET?", "id": "Silikon Adalah Bahan Utamanya." },
    { "en": "Sebutkan Dua Jenis Utama MOSFET?", "id": "Tipe N-Channel Dan P-Channel." },
    { "en": "Apa Fungsi Lapisan Oksida Tipis?", "id": "Sebagai Isolator Antara Gerbang." },
    { "en": "Daerah Operasi Apa Saat Arus Maksimal?", "id": "Daerah Jenuh Atau Saturasi." },
    { "en": "Apa Yang Dimaksud Dengan Tegangan Ambang?", "id": "Tegangan Minimum Untuk Menghidupkan Transistor." },
    { "en": "Apa Aplikasi Umum Dari MOSFET?", "id": "Sebagai Saklar Elektronik Dan Penguat." },
    { "en": "Apa Keuntungan Utama Dari MOSFET?", "id": "Konsumsi Daya Yang Sangat Rendah." },
    { "en": "Apa Nama Lain Dari Daerah Cut-Off?", "id": "Daerah Mati Atau Tidak Aktif." },
    { "en": "Apa Yang Terjadi Di Daerah Linier?", "id": "Arus Drain Sebanding Dengan Tegangan." },
    { "en": "Bagaimana Cara Kerja Mode Peningkatan (Enhancement)?", "id": "Saluran Terbentuk Dengan Memberi Tegangan." },
    { "en": "Bagaimana Cara Kerja Mode Penipisan (Depletion)?", "id": "Saluran Sudah Ada Tanpa Tegangan." },
    { "en": "Apa Fungsi Dari Substrat Atau Body?", "id": "Sebagai Terminal Keempat Pada MOSFET." },
    { "en": "Apa Itu Efek Medan (Field-Effect)?", "id": "Pengendalian Arus Dengan Medan Listrik." },
    { "en": "Mengapa MOSFET Sangat Populer Digunakan?", "id": "Karena Efisiensi Dan Ukurannya Kecil." },
    { "en": "Apa Yang Dimaksud Dengan Arus Drain?", "id": "Arus Yang Mengalir Dari Drain." },
    { "en": "Apa Satuan Dari Tegangan Ambang?", "id": "Satuan Tegangan Adalah Volt (V)." },
    { "en": "Apa Perbedaan N-Channel Dan P-Channel?", "id": "Jenis Pembawa Muatan Yang Berbeda." },
    { "en": "Pembawa Muatan Apa Pada N-Channel?", "id": "Elektron Adalah Pembawa Muatan Mayoritas." },
    { "en": "Pembawa Muatan Apa Pada P-Channel?", "id": "Hole Adalah Pembawa Muatan Mayoritas." },
    { "en": "Apa Simbol Skematik Untuk N-Channel MOSFET?", "id": "Panah Menunjuk Ke Dalam Saluran." },
    { "en": "Apa Simbol Skematik Untuk P-Channel MOSFET?", "id": "Panah Menunjuk Ke Luar Saluran." },
    { "en": "Apa Fungsi MOSFET Dalam Rangkaian Digital?", "id": "Sebagai Gerbang Logika Dasar (Inverter)." },
    { "en": "Apa Itu Resistansi Keadaan-ON (On-State Resistance)?", "id": "Resistansi Rendah Saat MOSFET Aktif." },
    { "en": "Apa Itu Kapasitansi Gate-Source (Cgs)?", "id": "Kapasitansi Antara Terminal Gate-Source." },
    { "en": "Apa Itu Kapasitansi Gate-Drain (Cgd)?", "id": "Kapasitansi Antara Terminal Gate-Drain." },
    { "en": "Apa Yang Menyebabkan Kerusakan Pada MOSFET?", "id": "Tegangan Berlebih Dan Panas Berlebih." },
    { "en": "Apa Itu Efek Saluran Pendek (Short-Channel)?", "id": "Perilaku Berubah Pada Skala Kecil." },
    { "en": "Bagaimana MOSFET Mengontrol Arus Yang Besar?", "id": "Dengan Menggunakan Sinyal Tegangan Kecil." },
    { "en": "Apa Yang Dimaksud Dengan Inversi Muatan?", "id": "Pembentukan Saluran Konduktif Di Bawah." },
    { "en": "Apa Bahan Isolator Pada Gerbang MOSFET?", "id": "Silikon Dioksida (SiO2) Yang Tipis." },
    { "en": "Apa Kegunaan MOSFET Dalam Power Supply?", "id": "Untuk Regulasi Tegangan Dan Switching." },
    { "en": "Apa Itu Daerah Trioda Pada MOSFET?", "id": "Sama Dengan Daerah Operasi Linier." },
    { "en": "Apa Yang Terjadi Saat Vgs Nol?", "id": "MOSFET Dalam Kondisi Mati (Cut-Off)." },
    { "en": "Kapan MOSFET Bertindak Seperti Resistor Variabel?", "id": "Saat Beroperasi Di Daerah Linier." },
    { "en": "Apa Yang Terjadi Saat Vds Meningkat?", "id": "Arus Drain Akan Mencapai Saturasi." },
    { "en": "Apa Fungsi Dioda Body Pada MOSFET?", "id": "Melindungi Dari Tegangan Balik (Reverse)." },
    { "en": "Apa Itu Arus Bocor (Leakage Current)?", "id": "Arus Kecil Saat MOSFET Mati." },
    { "en": "Apa Pengaruh Suhu Terhadap Kinerja MOSFET?", "id": "Mempengaruhi Tegangan Ambang Dan Resistansi." },
    { "en": "Apa Itu Modulasi Panjang Saluran (Channel-Length)?", "id": "Perubahan Panjang Saluran Efektif." },
    { "en": "Mengapa MOSFET Memerlukan Penanganan Khusus?", "id": "Rentan Terhadap Pelepasan Listrik Statis." },
    { "en": "Apa Itu Gerbang Terapung (Floating Gate)?", "id": "Digunakan Dalam Memori Flash (EEPROM)." },
    { "en": "Apa Yang Dimaksud Dengan Arus Saturasi?", "id": "Arus Drain Konstan Dan Maksimal." },
    { "en": "Apa Itu Transkonduktansi (Gm) Pada MOSFET?", "id": "Ukuran Penguatan Arus Terhadap Tegangan." },
    { "en": "Bagaimana Cara Menguji MOSFET Sederhana?", "id": "Menggunakan Multimeter Digital Dengan Mode." },
    { "en": "Apa Itu Peringkat Tegangan Drain-Source (Vdss)?", "id": "Tegangan Maksimum Antara Drain-Source." },
    { "en": "Apa Itu Peringkat Arus Drain Kontinu?", "id": "Arus Maksimum Yang Dapat Dilewatkan." },
    { "en": "Apa Kepanjangan Dari IGBT?", "id": "Insulated-Gate Bipolar Transistor." },
    { "en": "Apa Perbedaan MOSFET Dengan BJT?", "id": "MOSFET Dikontrol Tegangan, BJT Arus." },
    { "en": "Apa Yang Dimaksud Dengan Impedansi Input?", "id": "Resistansi Sangat Tinggi Pada Gerbang." },
    { "en": "Apa Fungsi Heatsink Pada MOSFET Daya?", "id": "Untuk Menghilangkan Panas Yang Dihasilkan." },
    { "en": "Sebutkan Satu Contoh Penggunaan MOSFET?", "id": "Pengontrol Kecepatan Motor DC." },
    { "en": "Apa Itu Waktu Tunda Penyalaan (Turn-On)?", "id": "Waktu Yang Dibutuhkan Untuk Menyala." },
    { "en": "Apa Itu Waktu Tunda Pemadaman (Turn-Off)?", "id": "Waktu Yang Dibutuhkan Untuk Mati." },
    { "en": "Bagaimana Cara Mengaktifkan N-Channel MOSFET?", "id": "Memberi Tegangan Positif Pada Gate." },
    { "en": "Bagaimana Cara Mengaktifkan P-Channel MOSFET?", "id": "Memberi Tegangan Negatif Pada Gate." },
    { "en": "Apa Itu Miller Plateau Dalam Switching?", "id": "Dataran Tegangan Selama Transisi Switching." },
    { "en": "Apa Fungsi Sirkuit Driver Gerbang?", "id": "Memberikan Sinyal Penggerak Yang Cepat." },
    { "en": "Apa Yang Dimaksud Dengan Safe Operating Area?", "id": "Batas Operasi Aman Untuk MOSFET." },
    { "en": "Apa Itu Breakdown Avalanche Pada MOSFET?", "id": "Kerusakan Akibat Tegangan Balik Berlebih." },
    { "en": "Sebutkan Satu Kerugian Menggunakan MOSFET?", "id": "Rentan Terhadap Kerusakan Oleh ESD." },
    { "en": "Apa Itu Efek Suhu Pada RDS(on)?", "id": "RDS(on) Meningkat Seiring Dengan Suhu." },
    { "en": "Apa Itu Teknologi Trench MOSFET?", "id": "Struktur Gerbang Berbentuk Parit Vertikal." },
    { "en": "Apa Keuntungan Teknologi Trench MOSFET?", "id": "Resistansi ON Yang Sangat Rendah." },
    { "en": "Apa Itu Hot Carrier Injection (HCI)?", "id": "Degradasi Perangkat Akibat Elektron Panas." },
    { "en": "Apa Pengaruh Tegangan Body Terhadap Vt?", "id": "Tegangan Ambang Dapat Berubah." },
    { "en": "Apa Yang Dimaksud Dengan Subthreshold Swing?", "id": "Ukuran Efisiensi Switching MOSFET." },
    { "en": "Apa Itu Kecepatan Switching Maksimum?", "id": "Frekuensi Tertinggi MOSFET Dapat Bekerja." },
    { "en": "Mengapa MOSFET Digunakan Dalam Inverter?", "id": "Karena Kemampuan Switching Cepatnya." },
    { "en": "Apa Itu Disipasi Daya Pada MOSFET?", "id": "Energi Yang Hilang Sebagai Panas." },
    { "en": "Apa Itu Resistansi Termal (Thermal Resistance)?", "id": "Ukuran Seberapa Baik Panas Dihilangkan." },
    { "en": "Apa Itu Efek DIBL (Drain-Induced Barrier Lowering)?", "id": "Penurunan Penghalang Potensial Oleh Drain." },
    { "en": "Apa Itu Gerbang Logika CMOS?", "id": "Menggunakan Pasangan MOSFET N-Channel & P-Channel." },
    { "en": "Apa Keuntungan Utama Dari Logika CMOS?", "id": "Konsumsi Daya Statis Sangat Rendah." },
    { "en": "Apa Fungsi Kapasitor Bypass Pada MOSFET?", "id": "Menstabilkan Tegangan Suplai Lokal." },
    { "en": "Apa Itu Gate Charge (Qg)?", "id": "Muatan Yang Dibutuhkan Untuk Mengaktifkan." },
    { "en": "Bagaimana Cara Menghitung Disipasi Daya Konduksi?", "id": "I^2 * RDS(on) * Duty Cycle." },
    { "en": "Apa Itu Disipasi Daya Switching?", "id": "Kerugian Energi Selama Transisi ON-OFF." },
    { "en": "Apa Itu Sirkuit Snubber Pada MOSFET?", "id": "Mengurangi Lonjakan Tegangan Saat Switching." },
    { "en": "Apa Yang Dimaksud Dengan Skalabilitas MOSFET?", "id": "Kemampuan Untuk Dibuat Lebih Kecil." },
    { "en": "Apa Hukum Moore Terkait Transistor?", "id": "Jumlah Transistor Berlipat Ganda Periodik." },
    { "en": "Apa Itu Teknologi FinFET?", "id": "Struktur Transistor Tiga Dimensi Modern." },
    { "en": "Apa Keuntungan Utama Dari FinFET?", "id": "Kontrol Gerbang Yang Lebih Baik." },
    { "en": "Apa Itu Resistansi Kontak Pada MOSFET?", "id": "Resistansi Di Antara Logam-Semikonduktor." },
    { "en": "Apa Itu Doping Dalam Semikonduktor?", "id": "Menambahkan Ketidakmurnian Untuk Mengubah Sifat." },
    { "en": "Apa Tipe Doping Untuk Source/Drain N-Channel?", "id": "Doping Tipe-N (Donor Elektron)." },
    { "en": "Apa Tipe Doping Untuk Source/Drain P-Channel?", "id": "Doping Tipe-P (Akseptor Elektron)." },
    { "en": "Apa Itu Daerah Deplesi (Depletion Region)?", "id": "Daerah Kehabisan Pembawa Muatan Bebas." },
    { "en": "Apa Peran Medan Listrik Di Gerbang?", "id": "Membentuk Atau Menghilangkan Saluran Konduktif." },
    { "en": "Kapan MOSFET Bertindak Sebagai Saklar Terbuka?", "id": "Saat Berada Di Daerah Cut-Off." },
    { "en": "Kapan MOSFET Bertindak Sebagai Saklar Tertutup?", "id": "Saat Berada Di Daerah Saturasi." },
    { "en": "Apa Itu Efek Tubuh (Body Effect)?", "id": "Perubahan Vt Karena Tegangan Substrat." },
    { "en": "Apa Itu Arus Sub-Ambang (Subthreshold Current)?", "id": "Arus Bocor Di Bawah Tegangan." },
    { "en": "Apa Itu Tegangan Pinch-Off Dalam MOSFET?", "id": "Tegangan Saat Saluran Mulai Menjepit." },
    { "en": "Apa Yang Terjadi Setelah Titik Pinch-Off?", "id": "Arus Drain Menjadi Jenuh (Saturasi)." },
    { "en": "Apa Itu Mobilitas Pembawa Muatan?", "id": "Kemudahan Pembawa Muatan Bergerak." },
    { "en": "Apa Itu Kurva Karakteristik Transfer MOSFET?", "id": "Grafik Arus Drain Versus Tegangan Gate." },
    { "en": "Apa Itu Kurva Karakteristik Output MOSFET?", "id": "Grafik Arus Drain Versus Tegangan Drain." },
    { "en": "Mengapa Gerbang MOSFET Harus Dilindungi ESD?", "id": "Karena Lapisan Oksidanya Sangat Tipis." },
    { "en": "Apa Kepanjangan Dari JFET?", "id": "Junction Field-Effect Transistor." },
    { "en": "Apa Perbedaan Utama MOSFET Dan JFET?", "id": "MOSFET Memiliki Gerbang Yang Terisolasi." },
    { "en": "Apa Itu Konfigurasi Common-Source Pada MOSFET?", "id": "Terminal Source Digunakan Bersama (Common)." },
    { "en": "Apa Karakteristik Penguat Common-Source?", "id": "Penguatan Tegangan Tinggi Dan Terbalik." },
    { "en": "Apa Nama Lain Untuk Common-Drain?", "id": "Pengikut Source Atau Source Follower." },
    { "en": "Apa Karakteristik Penguat Common-Drain?", "id": "Penguatan Tegangan Kurang Dari Satu." },
    { "en": "Apa Itu Konfigurasi Common-Gate Pada MOSFET?", "id": "Terminal Gerbang Digunakan Bersama (Common)." },
    { "en": "Apa Aplikasi Dari Konfigurasi Common-Gate?", "id": "Sebagai Penyangga Arus (Current Buffer)." },
    { "en": "Apa Yang Dimaksud Dengan Fotolitografi?", "id": "Proses Pencetakan Pola Rangkaian Terpadu." },
    { "en": "Apa Fungsi Dari Proses Implantasi Ion?", "id": "Memasukkan Impuritas Untuk Doping Semikonduktor." },
    { "en": "Sebutkan Satu Jenis Kemasan MOSFET Daya?", "id": "Kemasan TO-220 Atau TO-247." },
    { "en": "Apa Itu Efek Miller Pada MOSFET?", "id": "Peningkatan Kapasitansi Input Saat Switching." },
    { "en": "Apa Akibat Dari Efek Miller?", "id": "Memperlambat Kecepatan Proses Switching." },
    { "en": "Apa Itu MOSFET Mode Penipisan (Depletion)?", "id": "Saluran Sudah Ada Tanpa Tegangan." },
    { "en": "Apa Itu MOSFET Mode Peningkatan (Enhancement)?", "id": "Saluran Terbentuk Dengan Adanya Tegangan." },
    { "en": "Jenis Mode Apa Yang Paling Umum?", "id": "Mode Peningkatan (Enhancement) Lebih Umum." },
    { "en": "Bagaimana Cara Mematikan MOSFET Mode Penipisan?", "id": "Memberikan Tegangan Negatif Pada Gerbang." },
    { "en": "Apa Itu Beban Aktif Dalam Rangkaian?", "id": "Menggunakan Transistor Lain Sebagai Beban." },
    { "en": "Apa Keuntungan Menggunakan Beban Aktif?", "id": "Mendapatkan Penguatan Yang Lebih Tinggi." },
    { "en": "Apa Itu Cermin Arus (Current Mirror)?", "id": "Rangkaian Untuk Menyalin Arus Listrik." },
    { "en": "Apa Yang Dimaksud Dengan Matching Transistor?", "id": "Menggunakan Dua Transistor Dengan Karakteristik." },
    { "en": "Apa Itu Tegangan Tembus (Breakdown Voltage)?", "id": "Tegangan Maksimum Sebelum Perangkat Rusak." },
    { "en": "Apa Simbol Untuk Tegangan Tembus Drain-Source?", "id": "Simbolnya Adalah BVDSS Atau V(BR)DSS." },
    { "en": "Apa Itu Resistansi Drain-Source Saat ON?", "id": "Resistansi Rendah Antara Drain-Source." },
    { "en": "Apa Simbol Untuk Resistansi Drain-Source ON?", "id": "Simbolnya Adalah RDS(on)." },
    { "en": "Apa Pengaruh Suhu Terhadap Tegangan Ambang?", "id": "Tegangan Ambang Menurun Dengan Suhu." },
    { "en": "Apa Itu Kapasitansi Input (Ciss)?", "id": "Total Kapasitansi Pada Terminal Input." },
    { "en": "Apa Itu Kapasitansi Output (Coss)?", "id": "Total Kapasitansi Pada Terminal Output." },
    { "en": "Apa Itu Kapasitansi Transfer Balik (Crss)?", "id": "Kapasitansi Antara Drain Dan Gate." },
    { "en": "Apa Itu Muatan Gerbang Total (Qg)?", "id": "Total Muatan Untuk Mengisi Gerbang." },
    { "en": "Apa Satuan Dari Muatan Gerbang (Qg)?", "id": "Satuannya Adalah Coulomb (Biasanya NanoCoulomb)." },
    { "en": "Apa Itu Waktu Naik (Rise Time)?", "id": "Waktu Arus Naik Dari 10%." },
    { "en": "Apa Itu Waktu Turun (Fall Time)?", "id": "Waktu Arus Turun Dari 90%." },
    { "en": "Bagaimana Cara Mengurangi Kerugian Switching?", "id": "Dengan Mempercepat Waktu Transisi." },
    { "en": "Apa Itu Kerugian Konduksi Pada MOSFET?", "id": "Disipasi Daya Karena RDS(on)." },
    { "en": "Apa Itu Fenomena Latch-Up Pada CMOS?", "id": "Terbentuknya Hubungan Singkat Arus Tinggi." },
    { "en": "Bagaimana Mencegah Terjadinya Latch-Up?", "id": "Dengan Desain Layout Sirkuit Cermat." },
    { "en": "Apa Itu Dioda Zener Pelindung Gerbang?", "id": "Melindungi Gerbang Dari Tegangan Berlebih." },
    { "en": "Apa Itu Vertical Double-Diffused MOSFET (VDMOS)?", "id": "Struktur Vertikal Untuk Daya Tinggi." },
    { "en": "Apa Keuntungan Utama Dari Struktur VDMOS?", "id": "Kemampuan Tegangan Dan Arus Tinggi." },
    { "en": "Apa Itu Lateral Diffused MOSFET (LDMOS)?", "id": "Struktur Lateral Untuk Frekuensi Tinggi." },
    { "en": "Apa Aplikasi Utama Dari LDMOS?", "id": "Penguat Daya Frekuensi Radio (RF)." },
    { "en": "Apa Itu Silikon Karbida (SiC) MOSFET?", "id": "MOSFET Berbahan Semikonduktor Celah Lebar." },
    { "en": "Apa Keuntungan MOSFET Berbahan Silikon Karbida?", "id": "Tegangan Tembus Dan Suhu Tinggi." },
    { "en": "Apa Itu Galium Nitrida (GaN) HEMT?", "id": "Transistor Cepat Alternatif Untuk MOSFET." },
    { "en": "Bagaimana Cara Memparalelkan Beberapa MOSFET?", "id": "Dengan Menambahkan Resistor Gerbang Individual." },
    { "en": "Mengapa Perlu Resistor Gerbang Saat Paralel?", "id": "Untuk Mencegah Osilasi Parasitik." },
    { "en": "Apa Itu Sirkuit Bootstrap Pada Driver?", "id": "Menaikkan Tegangan Penggerak Gerbang Atas." },
    { "en": "Apa Itu Penggerak Gerbang Sisi-Tinggi (High-Side)?", "id": "Driver Untuk MOSFET Yang Terhubung." },
    { "en": "Apa Itu Penggerak Gerbang Sisi-Rendah (Low-Side)?", "id": "Driver Untuk MOSFET Yang Terhubung." },
    { "en": "Apa Fungsi Rangkaian H-Bridge?", "id": "Mengontrol Arah Putaran Motor Listrik." },
    { "en": "Berapa MOSFET Yang Dibutuhkan H-Bridge?", "id": "Membutuhkan Empat Buah MOSFET." },
    { "en": "Apa Itu Dead Time Pada H-Bridge?", "id": "Waktu Jeda Mencegah Hubungan Singkat." },
    { "en": "Apa Itu Modulasi Lebar Pulsa (PWM)?", "id": "Teknik Mengontrol Daya Dengan Sinyal." },
    { "en": "Bagaimana PWM Mengontrol Kecepatan Motor?", "id": "Dengan Mengubah Siklus Kerja Sinyal." },
    { "en": "Apa Itu Kapasitor D-S Parasitik?", "id": "Kapasitansi Yang Ada Antara Drain-Source." },
    { "en": "Apa Itu Induktansi Source Parasitik?", "id": "Induktansi Liar Pada Kaki Source." },
    { "en": "Apa Akibat Induktansi Source Parasitik?", "id": "Menyebabkan Ringing Saat Proses Switching." },
    { "en": "Apa Itu Noise Figure Pada MOSFET?", "id": "Ukuran Derau Internal Yang Ditambahkan." },
    { "en": "Apa Itu Linearitas Dari Sebuah Penguat?", "id": "Kemampuan Menguatkan Sinyal Tanpa Distorsi." },
    { "en": "Apa Itu Titik Kompresi 1-dB?", "id": "Ukuran Batas Linearitas Penguat." },
    { "en": "Apa Itu Penguat Kelas A?", "id": "Transistor Aktif Selama Satu Siklus." },
    { "en": "Apa Itu Penguat Kelas B?", "id": "Transistor Aktif Selama Setengah Siklus." },
    { "en": "Apa Itu Penguat Kelas AB?", "id": "Kompromi Antara Kelas A Dan B." },
    { "en": "Apa Itu Penguat Kelas D?", "id": "Menggunakan MOSFET Sebagai Saklar Efisien." },
    { "en": "Mengapa Penguat Kelas D Sangat Efisien?", "id": "Karena MOSFET Beroperasi Sebagai Saklar." },
    { "en": "Apa Itu Efek Kulit (Skin Effect)?", "id": "Arus Mengalir Di Permukaan Konduktor." },
    { "en": "Apa Itu Proses Annealing Dalam Fabrikasi?", "id": "Proses Pemanasan Untuk Memperbaiki Kristal." },
    { "en": "Apa Itu Gerbang Polisilikon Pada MOSFET?", "id": "Material Gerbang Yang Umum Digunakan." },
    { "en": "Apa Itu Self-Aligned Gate Process?", "id": "Proses Untuk Mengurangi Kapasitansi Parasitik." },
    { "en": "Apa Itu MOSFET Gerbang Ganda (Dual-Gate)?", "id": "MOSFET Dengan Dua Terminal Gerbang." },
    { "en": "Apa Aplikasi MOSFET Gerbang Ganda?", "id": "Digunakan Dalam Mixer Dan Penguat RF." },
    { "en": "Apa Itu Tegangan Saturasi Drain (VDS,sat)?", "id": "Tegangan VDS Saat Arus Menjadi." },
    { "en": "Bagaimana Hubungan VDS,sat Dengan VGS?", "id": "VDS,sat Sama Dengan VGS - Vt." },
    { "en": "Apa Itu Pemodelan SPICE Untuk MOSFET?", "id": "Simulasi Komputer Perilaku Rangkaian MOSFET." },
    { "en": "Apa Itu Level Model SPICE?", "id": "Tingkat Kompleksitas Dan Akurasi Model." },
    { "en": "Apa Itu Ketidakcocokan (Mismatch) Pada MOSFET?", "id": "Variasi Karakteristik Antar Perangkat Identik." },
    { "en": "Apa Penyebab Ketidakcocokan Pada MOSFET?", "id": "Ketidaksempurnaan Dalam Proses Fabrikasi." },
    { "en": "Apa Itu Radiasi Pengion (Ionizing Radiation)?", "id": "Dapat Merusak Struktur Kristal MOSFET." },
    { "en": "Apa Itu Efek SEE (Single Event Effect)?", "id": "Kesalahan Akibat Partikel Energi Tinggi." },
    { "en": "Apa Itu MOSFET Tahan Radiasi (Rad-Hard)?", "id": "Dirancang Untuk Bertahan Di Lingkungan." },
    { "en": "Apa Aplikasi MOSFET Tahan Radiasi?", "id": "Digunakan Dalam Satelit Dan Antariksa." },
    { "en": "Apa Itu Disipasi Daya Diam (Quiescent)?", "id": "Konsumsi Daya Saat Tidak Ada." },
    { "en": "Apa Itu Bandul Suhu (Thermal Runaway)?", "id": "Peningkatan Suhu Menyebabkan Kenaikan Arus." },
    { "en": "Apakah MOSFET Rentan Terhadap Bandul Suhu?", "id": "Tidak, BJT Lebih Rentan." },
    { "en": "Mengapa MOSFET Tidak Rentan Bandul Suhu?", "id": "RDS(on) Meningkat Seiring Dengan Suhu." },
    { "en": "Apa Itu Koefisien Suhu Positif?", "id": "Resistansi Meningkat Seiring Kenaikan Suhu." },
    { "en": "Apa Itu Penguat Diferensial (Differential Amplifier)?", "id": "Menguatkan Selisih Dua Sinyal Input." },
    { "en": "Apa Peran MOSFET Dalam Penguat Diferensial?", "id": "Sebagai Pasangan Input Yang Cocok." },
    { "en": "Apa Itu Sumber Arus Konstan?", "id": "Menyediakan Arus Stabil Terlepas Beban." },
    { "en": "Bagaimana MOSFET Membuat Sumber Arus Konstan?", "id": "Dengan Beroperasi Di Daerah Saturasi." },
    { "en": "Apa Itu Saklar Analog Menggunakan MOSFET?", "id": "MOSFET Berfungsi Melewatkan Sinyal Analog." },
    { "en": "Kapan MOSFET Bagus Sebagai Saklar Analog?", "id": "Saat Beroperasi Di Daerah Linier." },
    { "en": "Bagaimana Susunan MOSFET Pada Gerbang Inverter CMOS?", "id": "Satu NMOS Dan Satu PMOS." },
    { "en": "Apa Fungsi NMOS Dalam Inverter CMOS?", "id": "Sebagai Jaringan Tarik-Turun (Pull-Down)." },
    { "en": "Apa Fungsi PMOS Dalam Inverter CMOS?", "id": "Sebagai Jaringan Tarik-Naik (Pull-Up)." },
    { "en": "Bagaimana Susunan MOSFET Pada Gerbang NOR CMOS?", "id": "Dua NMOS Paralel, Dua PMOS Seri." },
    { "en": "Bagaimana Susunan MOSFET Pada Gerbang NAND CMOS?", "id": "Dua NMOS Seri, Dua PMOS Paralel." },
    { "en": "Apa Itu Logika Pass-Transistor?", "id": "Menggunakan MOSFET Untuk Melewatkan Sinyal Logika." },
    { "en": "Apa Kerugian Dari Logika Pass-Transistor?", "id": "Degradasi Level Tegangan Logika." },
    { "en": "Apa Itu Gerbang Transmisi (Transmission Gate)?", "id": "Saklar Elektronik Dua Arah Sempurna." },
    { "en": "Bagaimana Gerbang Transmisi Dibuat?", "id": "Dengan Menghubungkan NMOS Dan PMOS Paralel." },
    { "en": "Kapan MOSFET Dapat Berperilaku Seperti Kapasitor?", "id": "Saat Beroperasi Di Daerah Akumulasi." },
    { "en": "Apa Nama Kapasitor Yang Terbentuk?", "id": "Dikenal Sebagai Kapasitor MOS (MOSCAP)." },
    { "en": "Sebutkan Tiga Daerah Operasi Kapasitor MOS?", "id": "Akumulasi, Deplesi, Dan Inversi." },
    { "en": "Apa Itu Tegangan Flat-Band (Pita Datar)?", "id": "Tegangan Saat Tidak Ada Pembengkokan Pita." },
    { "en": "Apa Itu Plot C-V Pada MOSCAP?", "id": "Grafik Kapasitansi Versus Tegangan Gerbang." },
    { "en": "Apa Itu Kecepatan Saturasi (Velocity Saturation)?", "id": "Kecepatan Maksimum Pembawa Muatan Bergerak." },
    { "en": "Apa Akibat Dari Kecepatan Saturasi?", "id": "Membatasi Kenaikan Arus Drain." },
    { "en": "Apa Itu Efek Gerbang Pendek (Short-Gate)?", "id": "Efek Dua Dimensi Pada Gerbang." },
    { "en": "Apa Itu Temperatur Sambungan (Junction Temperature)?", "id": "Suhu Internal Inti Semikonduktor MOSFET." },
    { "en": "Apa Simbol Untuk Temperatur Sambungan?", "id": "Simbol Yang Digunakan Adalah Tj." },
    { "en": "Apa Itu Resistansi Termal Junction-to-Case?", "id": "Ukuran Transfer Panas Ke Kemasan." },
    { "en": "Apa Simbol Untuk Resistansi Termal J-C?", "id": "Simbolnya Adalah RthJC Atau RθJC." },
    { "en": "Apa Itu Penjepitan Tegangan (Voltage Clamping)?", "id": "Membatasi Tegangan Pada Level Tertentu." },
    { "en": "Apa Peran MOSFET Dalam Konverter Buck?", "id": "Sebagai Saklar Utama Penurun Tegangan." },
    { "en": "Apa Peran MOSFET Dalam Konverter Boost?", "id": "Sebagai Saklar Utama Penaik Tegangan." },
    { "en": "Apa Itu Dioda Sinkron (Synchronous Rectifier)?", "id": "MOSFET Menggantikan Dioda Untuk Efisiensi." },
    { "en": "Mengapa Menggunakan MOSFET Sebagai Dioda Sinkron?", "id": "Karena RDS(on) Lebih Rendah." },
    { "en": "Apa Itu Zero Voltage Switching (ZVS)?", "id": "Teknik Switching Saat Tegangan Nol." },
    { "en": "Apa Keuntungan Utama Dari ZVS?", "id": "Mengurangi Kerugian Daya Saat Switching." },
    { "en": "Apa Itu Zero Current switching (ZCS)?", "id": "Teknik Switching Saat Arus Nol." },
    { "en": "Apa Itu Efek Avalanche Pada MOSFET?", "id": "Arus Besar Akibat Medan Listrik." },
    { "en": "Apa Itu Energi Avalanche (Avalanche Energy)?", "id": "Energi Maksimum Yang Dapat Diserap." },
    { "en": "Apa Simbol Untuk Energi Avalanche?", "id": "Simbolnya Adalah EAS Atau EAR." },
    { "en": "Bagaimana Cara Mengukur Arus Drain?", "id": "Dengan Resistor Pengindera Arus (Shunt)." },
    { "en": "Apa Itu Dioda Flyback Atau Freewheeling?", "id": "Melindungi Saklar Dari Lonjakan Induktif." },
    { "en": "Dapatkah Dioda Body MOSFET Berfungsi Freewheeling?", "id": "Ya, Tetapi Seringkali Kinerjanya Lambat." },
    { "en": "Apa Itu Waktu Pemulihan Balik (Reverse Recovery)?", "id": "Waktu Dioda Berhenti Menghantarkan Mundur." },
    { "en": "Apa Simbol Untuk Waktu Pemulihan Balik?", "id": "Simbol Yang Digunakan Adalah Trr." },
    { "en": "Apa Dampak Trr Yang Buruk?", "id": "Meningkatkan Kerugian Daya Dan Panas." },
    { "en": "Apa Itu Muatan Pemulihan Balik (Qrr)?", "id": "Total Muatan Selama Pemulihan Balik." },
    { "en": "Apa Itu Soft Recovery Pada Dioda?", "id": "Transisi Pemulihan Balik Yang Halus." },
    { "en": "Apa Itu Ringing Pada Bentuk Gelombang?", "id": "Osilasi Yang Tidak Diinginkan." },
    { "en": "Apa Penyebab Utama Ringing Switching?", "id": "Induktansi Dan Kapasitansi Parasitik." },
    { "en": "Apa Itu Manik Ferit (Ferrite Bead)?", "id": "Komponen Untuk Menekan Noise Frekuensi." },
    { "en": "Di Mana Manik Ferit Ditempatkan?", "id": "Secara Seri Dengan Kaki Gerbang." },
    { "en": "Apa Itu Resistansi Gerbang (Gate Resistance)?", "id": "Resistansi Internal Pada Material Gerbang." },
    { "en": "Apa Fungsi Resistor Eksternal Pada Gerbang?", "id": "Mengontrol Kecepatan Switching Dan Ringing." },
    { "en": "Apa Itu Efek dV/dt Pada MOSFET?", "id": "Penyalaan Palsu Akibat Perubahan Tegangan." },
    { "en": "Apa Penyebab Kegagalan Akibat dV/dt?", "id": "Pengisian Kapasitor Miller Secara Cepat." },
    { "en": "Apa Itu Efek dI/dt Pada MOSFET?", "id": "Tegangan Jatuh Akibat Perubahan Arus." },
    { "en": "Apa Itu Induktansi Keliling (Stray Inductance)?", "id": "Induktansi Tak Diinginkan Pada Layout." },
    { "en": "Bagaimana Cara Meminimalkan Induktansi Keliling?", "id": "Dengan Membuat Jalur PCB Pendek." },
    { "en": "Apa Itu Ground Bounce Dalam Rangkaian?", "id": "Fluktuasi Tegangan Pada Jalur Ground." },
    { "en": "Apa Itu Kapasitor Dekopling Atau Bypass?", "id": "Menstabilkan Tegangan Catu Daya Lokal." },
    { "en": "Di Mana Kapasitor Dekopling Ditempatkan?", "id": "Sedekat Mungkin Dengan Kaki Perangkat." },
    { "en": "Apa Itu Peringkat Arus Pulsed Drain?", "id": "Arus Maksimum Dalam Pulsa Singkat." },
    { "en": "Apa Simbol Untuk Arus Pulsed Drain?", "id": "Simbol Yang Digunakan Adalah IDM." },
    { "en": "Apa Itu Kurva SOA (Safe Operating Area)?", "id": "Grafik Batas Operasi Aman Perangkat." },
    { "en": "Apa Saja Sumbu Pada Kurva SOA?", "id": "Sumbu Vertikal Arus, Sumbu Horizontal." },
    { "en": "Apa Itu Batas RDS(on) Pada SOA?", "id": "Area Yang Dibatasi Oleh Resistansi." },
    { "en": "Apa Itu Batas Daya Pada SOA?", "id": "Area Yang Dibatasi Oleh Disipasi." },
    { "en": "Apa Itu Batas Tegangan Pada SOA?", "id": "Area Yang Dibatasi Tegangan Tembus." },
    { "en": "Apa Itu Derating (Penurunan Peringkat)?", "id": "Mengurangi Peringkat Maksimum Pada Suhu." },
    { "en": "Apa Itu Keandalan (Reliability) Perangkat Semikonduktor?", "id": "Probabilitas Perangkat Berfungsi Dengan Baik." },
    { "en": "Apa Itu Kegagalan Infant Mortality?", "id": "Kegagalan Dini Akibat Cacat Produksi." },
    { "en": "Apa Itu Kegagalan Wear-Out?", "id": "Kegagalan Di Akhir Masa Pakai." },
    { "en": "Apa Itu Elektromigrasi Dalam Interkoneksi?", "id": "Perpindahan Ion Logam Akibat Arus." },
    { "en": "Apa Akibat Dari Elektromigrasi?", "id": "Dapat Menyebabkan Hubungan Terbuka." },
    { "en": "Apa Itu Time-Dependent Dielectric Breakdown (TDDB)?", "id": "Kegagalan Isolator Gerbang Seiring Waktu." },
    { "en": "Apa Penyebab Utama Kegagalan TDDB?", "id": "Medan Listrik Tinggi Terus-Menerus." },
    { "en": "Apa Itu Negative-Bias Temperature Instability (NBTI)?", "id": "Degradasi PMOS Akibat Tegangan Negatif." },
    { "en": "Apa Itu Pengujian Burn-In?", "id": "Mengoperasikan Perangkat Pada Suhu Tinggi." },
    { "en": "Apa Tujuan Dari Pengujian Burn-In?", "id": "Menghilangkan Perangkat Dengan Kegagalan Dini." },
    { "en": "Apa Itu Model EKV Untuk MOSFET?", "id": "Model Transistor Untuk Desain Analog." },
    { "en": "Apa Itu Parameter BSIM Untuk MOSFET?", "id": "Model Standar Industri Untuk Simulasi." },
    { "en": "Apa Itu Resistansi Lembaran (Sheet Resistance)?", "id": "Resistansi Lapisan Konduktif Tipis Seragam." },
    { "en": "Apa Satuan Dari Resistansi Lembaran?", "id": "Satuannya Adalah Ohm Per Kotak." },
    { "en": "Apa Itu Resonansi Parasitik Dalam Rangkaian?", "id": "Osilasi Akibat Induktor Dan Kapasitor." },
    { "en": "Apa Itu Sirkuit Terpadu (Integrated Circuit)?", "id": "Kumpulan Komponen Elektronik Dalam Cip." },
    { "en": "Apa Peran MOSFET Dalam Memori DRAM?", "id": "Sebagai Saklar Untuk Mengakses Kapasitor." },
    { "en": "Apa Peran MOSFET Dalam Sensor Gambar?", "id": "Sebagai Penguat Sinyal Untuk Tiap." },
    { "en": "Apa Itu Gerbang Logika Dinamis?", "id": "Menggunakan Kapasitansi Untuk Menyimpan Keadaan." },
    { "en": "Apa Kerugian Dari Logika Dinamis?", "id": "Membutuhkan Sinyal Detak (Clock) Terus-Menerus." },
    { "en": "Apa Itu Sirkuit Penggeser Level (Level-Shifter)?", "id": "Mengubah Sinyal Dari Satu Domain." },
    { "en": "Apa Itu Schmitt Trigger Menggunakan MOSFET?", "id": "Sirkuit Dengan Histeresis Untuk Sinyal." },
    { "en": "Apa Fungsi Dari Histeresis?", "id": "Meningkatkan Imunitas Terhadap Derau (Noise)." },
    { "en": "Apa Itu Osilator Cincin (Ring Oscillator)?", "id": "Rantai Inverter Ganjil Untuk Membangkitkan." },
    { "en": "Apa Itu Sel Memori SRAM?", "id": "Menggunakan Flip-Flop Yang Terbuat MOSFET." },
    { "en": "Berapa Transistor Dalam Sel SRAM Klasik?", "id": "Membutuhkan Enam Buah Transistor (6T)." },
    { "en": "Apa Itu Resistansi Negatif Diferensial?", "id": "Fenomena Arus Menurun Saat Tegangan." },
    { "en": "Apa Itu Efek Terowongan Kuantum (Quantum-Tunneling)?", "id": "Elektron Menembus Lapisan Oksida Tipis." },
    { "en": "Apa Akibat Dari Efek Terowongan Kuantum?", "id": "Meningkatkan Arus Bocor Pada Gerbang." },
    { "en": "Apa Itu Teknologi Silicon-On-Insulator (SOI)?", "id": "Lapisan Silikon Di Atas Isolator." },
    { "en": "Apa Keuntungan Utama Teknologi SOI?", "id": "Mengurangi Kapasitansi Parasitik Dan Latch-Up." },
    { "en": "Apa Itu Fully Depleted SOI (FD-SOI)?", "id": "Varian Teknologi SOI Kinerja Tinggi." },
    { "en": "Apa Itu High-K Dielectric Material?", "id": "Material Isolator Dengan Konstanta Tinggi." },
    { "en": "Mengapa Menggunakan High-K Dielectric?", "id": "Untuk Mengurangi Arus Bocor Gerbang." },
    { "en": "Apa Itu Gerbang Logam (Metal Gate)?", "id": "Pengganti Gerbang Polisilikon Tradisional." },
    { "en": "Apa Itu Derau Termal (Thermal Noise)?", "id": "Derau Akibat Agitasi Termal Elektron." },
    { "en": "Apa Nama Lain Dari Derau Termal?", "id": "Dikenal Juga Sebagai Derau Johnson-Nyquist." },
    { "en": "Apa Itu Derau Kedip (Flicker Noise)?", "id": "Derau Frekuensi Rendah Pada Perangkat." },
    { "en": "Apa Nama Lain Dari Derau Kedip?", "id": "Dikenal Juga Sebagai Derau 1/f." },
    { "en": "Apa Itu Derau Tembakan (Shot Noise)?", "id": "Derau Akibat Sifat Diskrit Muatan." },
    { "en": "Apa Itu Teknik Layout Common-Centroid?", "id": "Teknik Untuk Mencocokkan Perangkat Secara Tepat." },
    { "en": "Apa Tujuan Utama Layout Common-Centroid?", "id": "Untuk Meminimalkan Efek Gradien Proses." },
    { "en": "Apa Itu Cincin Pelindung (Guard Ring)?", "id": "Struktur Untuk Mengisolasi Derau Substrat." },
    { "en": "Bagaimana Cincin Pelindung Mengisolasi Derau?", "id": "Dengan Menyerap Pembawa Muatan Liar." },
    { "en": "Apa Itu Well Proximity Effect?", "id": "Perubahan Karakteristik Akibat Kedekatan Well." },
    { "en": "Apa Itu Aturan Desain (Design Rules)?", "id": "Aturan Geometris Dalam Desain Layout." },
    { "en": "Apa Itu Pemeriksaan Aturan Desain (DRC)?", "id": "Proses Verifikasi Kepatuhan Terhadap Aturan." },
    { "en": "Apa Itu Layout Versus Schematic (LVS)?", "id": "Proses Verifikasi Kesesuaian Layout-Skematik." },
    { "en": "Apa Itu Logika Pseudo-NMOS?", "id": "Menggunakan PMOS Sebagai Beban Tarik-Naik." },
    { "en": "Apa Kerugian Utama Logika Pseudo-NMOS?", "id": "Memiliki Disipasi Daya Statis Tinggi." },
    { "en": "Apa Itu Logika Dinamis Domino?", "id": "Jenis Logika Berkecepatan Sangat Tinggi." },
    { "en": "Apa Itu Tahap Pra-Pengisian (Precharge)?", "id": "Tahap Awal Dalam Operasi Logika." },
    { "en": "Apa Itu Tahap Evaluasi (Evaluation)?", "id": "Tahap Kedua Dalam Operasi Logika." },
    { "en": "Apa Masalah Kaskade Pada Logika Domino?", "id": "Tidak Dapat Langsung Menggerakkan Gerbang." },
    { "en": "Apa Itu Logika Zipper CMOS?", "id": "Solusi Untuk Masalah Kaskade Logika." },
    { "en": "Apa Itu Penguat Kebisingan Rendah (LNA)?", "id": "Penguat Pertama Dalam Rantai Penerima." },
    { "en": "Apa Peran MOSFET Dalam LNA?", "id": "Sebagai Perangkat Penguat Utama." },
    { "en": "Apa Itu Mixer Dalam Penerima RF?", "id": "Mengubah Sinyal Dari Satu Frekuensi." },
    { "en": "Apa Itu Osilator Terkendali Tegangan (VCO)?", "id": "Membangkitkan Frekuensi Yang Dapat Diatur." },
    { "en": "Apa Itu Dioda Varaktor Berbasis MOSFET?", "id": "MOSFET Yang Dikonfigurasi Sebagai Kapasitor." },
    { "en": "Apa Itu Proses Deposisi Uap Kimia?", "id": "Proses Penambahan Lapisan Tipis Material." },
    { "en": "Apa Itu Proses Sputtering?", "id": "Teknik Deposisi Fisik Untuk Lapisan." },
    { "en": "Apa Itu Proses Etsa Plasma?", "id": "Menggunakan Plasma Untuk Menghilangkan Material." },
    { "en": "Apa Itu Etsa Anisotropik?", "id": "Etsa Yang Terjadi Dalam Satu." },
    { "en": "Apa Itu Etsa Isotropik?", "id": "Etsa Yang Terjadi Sama Rata." },
    { "en": "Apa Itu Planarisasi Mekanis-Kimia (CMP)?", "id": "Proses Untuk Meratakan Permukaan Wafer." },
    { "en": "Apa Itu Wafer Silikon?", "id": "Bahan Dasar Untuk Membuat Sirkuit." },
    { "en": "Apa Itu Die Dalam Fabrikasi?", "id": "Sebuah Cip Tunggal Pada Wafer." },
    { "en": "Apa Itu Proses Dicing?", "id": "Proses Memotong Wafer Menjadi Die." },
    { "en": "Apa Itu Proses Wire Bonding?", "id": "Menghubungkan Die Ke Kaki Kemasan." },
    { "en": "Apa Material Kawat Untuk Wire Bonding?", "id": "Biasanya Terbuat Dari Emas Atau." },
    { "en": "Apa Itu Kemasan Flip-Chip?", "id": "Metode Pemasangan Die Langsung Ke." },
    { "en": "Apa Itu Bantalan Termal (Thermal Pad)?", "id": "Bagian Bawah Kemasan Untuk Pendinginan." },
    { "en": "Apa Fungsi Bantalan Termal?", "id": "Mentransfer Panas Dari Die Ke." },
    { "en": "Apa Itu Induktansi Kaki Kemasan?", "id": "Induktansi Parasitik Pada Kaki Komponen." },
    { "en": "Apa Itu Kegagalan Delaminasi Pada Kemasan?", "id": "Pemisahan Lapisan Dalam Struktur Kemasan." },
    { "en": "Apa Itu Pengujian X-Ray Untuk IC?", "id": "Melihat Cacat Internal Tanpa Merusak." },
    { "en": "Apa Itu Yield Dalam Produksi Semikonduktor?", "id": "Persentase Cip Yang Berfungsi Baik." },
    { "en": "Apa Itu Variasi Proses (Process Variation)?", "id": "Perbedaan Karakteristik Antar Cip Dan." },
    { "en": "Apa Itu Sudut Proses (Process Corner)?", "id": "Simulasi Pada Kondisi Proses Ekstrem." },
    { "en": "Apa Contoh Sudut Proses?", "id": "Cepat (Fast), Lambat (Slow), Tipikal." },
    { "en": "Apa Itu Analisis Monte Carlo?", "id": "Simulasi Statistik Untuk Melihat Efek." },
    { "en": "Apa Itu Umpan Balik (Feedback) Negatif?", "id": "Teknik Menstabilkan Kinerja Sebuah Penguat." },
    { "en": "Apa Pengaruh Umpan Balik Negatif?", "id": "Mengurangi Penguatan Tetapi Meningkatkan Stabilitas." },
    { "en": "Apa Itu Margin Fasa (Phase Margin)?", "id": "Ukuran Stabilitas Sistem Umpan Balik." },
    { "en": "Apa Itu Margin Penguatan (Gain Margin)?", "id": "Ukuran Lain Stabilitas Sistem Umpan." },
    { "en": "Apa Itu Frekuensi Transisi (Ft)?", "id": "Frekuensi Saat Penguatan Arus Satu." },
    { "en": "Apa Itu Frekuensi Osilasi Maksimum (Fmax)?", "id": "Frekuensi Maksimum Perangkat Memberi Penguatan." },
    { "en": "Apa Itu Titik Bias (Bias Point)?", "id": "Titik Operasi DC Tanpa Sinyal." },
    { "en": "Apa Itu Garis Beban (Load Line)?", "id": "Grafik Hubungan Arus-Tegangan Komponen." },
    { "en": "Apa Itu Titik-Q (Quiescent Point)?", "id": "Nama Lain Dari Titik Bias." },
    { "en": "Apa Itu Penguat Cascode?", "id": "Kombinasi Common-Source Dan Common-Gate." },
    { "en": "Apa Keuntungan Utama Penguat Cascode?", "id": "Penguatan Tinggi Dan Bandwidth Lebar." },
    { "en": "Apa Itu Penguat Darlington?", "id": "Konfigurasi Untuk Penguatan Arus Sangat." },
    { "en": "Apakah Konfigurasi Darlington Umum Untuk MOSFET?", "id": "Tidak, Lebih Umum Untuk Transistor." },
    { "en": "Apa Itu Power Supply Rejection Ratio?", "id": "Kemampuan Menolak Derau Dari Catu." },
    { "en": "Apa Simbol Untuk PSRR?", "id": "PSRR Atau K_SVR." },
    { "en": "Apa Itu Common-Mode Rejection Ratio?", "id": "Kemampuan Menolak Sinyal Yang Sama." },
    { "en": "Apa Simbol Untuk CMRR?", "id": "CMRR." },
    { "en": "Apa Itu Penguat Operasional (Op-Amp)?", "id": "Penguat Diferensial Penguatan Sangat Tinggi." },
    { "en": "Apa Tahap Input Pada Op-Amp CMOS?", "id": "Biasanya Menggunakan Pasangan Diferensial MOSFET." },
    { "en": "Apa Itu Slew Rate Pada Op-Amp?", "id": "Laju Perubahan Tegangan Output Maksimum." },
    { "en": "Apa Itu Gain-Bandwidth Product (GBP)?", "id": "Hasil Kali Penguatan Dan Bandwidth." },
    { "en": "Apa Itu Tegangan Offset Input?", "id": "Tegangan DC Kecil Di Input." },
    { "en": "Apa Itu Arus Bias Input?", "id": "Arus DC Kecil Mengalir Ke." },
    { "en": "Mengapa Arus Bias Input MOSFET Rendah?", "id": "Karena Gerbangnya Terisolasi Secara DC." },
    { "en": "Apa Itu Penguat Transimpedansi (TIA)?", "id": "Mengubah Sinyal Input Arus Ke." },
    { "en": "Apa Aplikasi Utama TIA?", "id": "Penerima Optik Untuk Fotodioda." },
    { "en": "Apa Itu Multiplexer Analog?", "id": "Memilih Satu Dari Banyak Sinyal." },
    { "en": "Bagaimana MOSFET Digunakan Dalam Multiplexer Analog?", "id": "Sebagai Saklar Untuk Memilih Saluran." },
    { "en": "Apa Itu Rangkaian Sample-And-Hold?", "id": "Mengambil Sampel Sinyal Dan Menahannya." },
    { "en": "Apa Peran MOSFET Dalam Sample-And-Hold?", "id": "Sebagai Saklar Pengambil Sampel Cepat." },
    { "en": "Apa Itu Konverter Digital-ke-Analog (DAC)?", "id": "Mengubah Sinyal Digital Menjadi Analog." },
    { "en": "Apa Itu Konverter Analog-ke-Digital (ADC)?", "id": "Mengubah Sinyal Analog Menjadi Digital." },
    { "en": "Apa Itu Resistansi Saluran (Channel Resistance)?", "id": "Resistansi Saluran Konduktif Yang Terbentuk." },
    { "en": "Apa Itu Atomic Layer Deposition (ALD)?", "id": "Teknik Deposisi Presisi Tinggi Satu." },
    { "en": "Apa Keuntungan Utama Dari ALD?", "id": "Kontrol Ketebalan Lapisan Sangat Akurat." },
    { "en": "Apa Itu Strained Silicon Technology?", "id": "Meregangkan Kisi Silikon Untuk Kinerja." },
    { "en": "Apa Manfaat Dari Strained Silicon?", "id": "Meningkatkan Mobilitas Pembawa Muatan." },
    { "en": "Apa Itu Dioda Schottky?", "id": "Sambungan Antara Logam Dan Semikonduktor." },
    { "en": "Apa Keuntungan Dioda Schottky?", "id": "Tegangan Maju Rendah Dan Switching." },
    { "en": "Apa Itu Kontak Ohmik (Ohmic Contact)?", "id": "Sambungan Logam-Semikonduktor Resistansi Rendah." },
    { "en": "Apa Itu Efek Kirk?", "id": "Perluasan Daerah Basis Pada BJT." },
    { "en": "Apa Itu Waktu Transit Base?", "id": "Waktu Pembawa Muatan Melintasi Basis." },
    { "en": "Apa Itu Perbandingan Figure of Merit?", "id": "Metrik Untuk Membandingkan Kinerja Perangkat." },
    { "en": "Apa Itu Pengujian Wafer (Wafer Probing)?", "id": "Pengujian Cip Saat Masih Di." },
    { "en": "Apa Itu Kartu Probe (Probe Card)?", "id": "Alat Dengan Jarum Untuk Menghubungi." },
    { "en": "Apa Itu Analisis Kegagalan (Failure Analysis)?", "id": "Proses Investigasi Penyebab Kegagalan Perangkat." },
    { "en": "Apa Itu Focused Ion Beam (FIB)?", "id": "Alat Untuk Mengedit Dan Menganalisis." },
    { "en": "Apa Itu Scanning Electron Microscope (SEM)?", "id": "Mikroskop Untuk Melihat Permukaan Detail." },
    { "en": "Apa Itu Model Hybrid-Pi Untuk Transistor?", "id": "Model Sinyal Kecil Untuk Analisis AC." },
    { "en": "Komponen Apa Yang Mendominasi Model Hybrid-Pi?", "id": "Kapasitor Antar Terminal Dan Sumber Arus." },
    { "en": "Apa Itu Distorsi Harmonik (Harmonic Distortion)?", "id": "Munculnya Frekuensi Kelipatan Sinyal Asli." },
    { "en": "Apa Itu Distorsi Intermodulasi (Intermodulation Distortion)?", "id": "Munculnya Frekuensi Penjumlahan Dan Pengurangan." },
    { "en": "Apa Itu Titik Intersep Orde Ketiga?", "id": "Ukuran Linearitas Perangkat Frekuensi Tinggi." },
    { "en": "Apa Simbol Untuk Titik Intersep Ini?", "id": "Simbolnya Adalah IIP3 Atau OIP3." },
    { "en": "Apa Itu Kemasan DPAK Untuk MOSFET?", "id": "Kemasan Pemasangan Permukaan Untuk Daya." },
    { "en": "Apa Kepanjangan Dari Kemasan DPAK?", "id": "Decawatt Package Atau TO-252." },
    { "en": "Apa Itu Kemasan SOIC-8?", "id": "Kemasan Sirkuit Terpadu Delapan Kaki." },
    { "en": "Apa Itu Thermal Via Dalam PCB?", "id": "Lubang Tembaga Untuk Mentransfer Panas." },
    { "en": "Apa Fungsi Thermal Via Di Bawah MOSFET?", "id": "Membantu Mendinginkan Perangkat Ke Lapisan." },
    { "en": "Apa Itu Efek Suhu Kriogenik?", "id": "Perilaku Perangkat Pada Suhu Sangat." },
    { "en": "Bagaimana Kinerja MOSFET Pada Suhu Kriogenik?", "id": "Mobilitas Meningkat Dan Resistansi Menurun." },
    { "en": "Apa Itu Diagram Pita Energi (Band)?", "id": "Diagram Level Energi Elektron Semikonduktor." },
    { "en": "Apa Itu Pita Valensi (Valence Band)?", "id": "Pita Energi Terluar Yang Terisi." },
    { "en": "Apa Itu Pita Konduksi (Conduction Band)?", "id": "Pita Energi Tempat Elektron Bebas." },
    { "en": "Apa Itu Celah Pita (Band Gap)?", "id": "Energi Pemisah Antara Pita Valensi." },
    { "en": "Apa Itu Tingkat Energi Fermi?", "id": "Level Energi Dengan Probabilitas Setengah." },
    { "en": "Apa Itu Semikonduktor Intrinsik?", "id": "Semikonduktor Murni Tanpa Doping." },
    { "en": "Apa Itu Semikonduktor Ekstrinsik?", "id": "Semikonduktor Dengan Penambahan Doping." },
    { "en": "Apa Kepanjangan Uji Reliabilitas HTOL?", "id": "High Temperature Operating Life Test." },
    { "en": "Apa Tujuan Utama Dari Uji HTOL?", "id": "Mempercepat Mekanisme Kegagalan Terkait Suhu." },
    { "en": "Apa Kepanjangan Uji Reliabilitas HAST?", "id": "Highly Accelerated Stress Test." },
    { "en": "Apa Kondisi Pengujian Dalam HAST?", "id": "Suhu, Kelembaban, Dan Tekanan Tinggi." },
    { "en": "Apa Itu Driver Gerbang Terisolasi (Isolated)?", "id": "Driver Dengan Isolasi Galvanik." },
    { "en": "Mengapa Isolasi Galvanik Diperlukan?", "id": "Untuk Keamanan Dan Memisahkan Sinyal." },
    { "en": "Apa Teknologi Yang Digunakan Untuk Isolasi?", "id": "Optik (Optocoupler), Kapasitif, Atau Induktif." },
    { "en": "Apa Itu Penguat Kelas E?", "id": "Penguat Switching Efisiensi Sangat Tinggi." },
    { "en": "Apa Aplikasi Utama Penguat Kelas E?", "id": "Pemancar Frekuensi Radio (RF)." },
    { "en": "Apa Itu Penguat Kelas F?", "id": "Penguat Switching Yang Dimaksimalkan Harmoniknya." },
    { "en": "Bagaimana Cara Mengukur RDS(on) Akurat?", "id": "Menggunakan Metode Penginderaan Empat Titik." },
    { "en": "Apa Itu Tegangan Saturasi Gerbang Miller?", "id": "Tegangan Dataran Miller Saat Switching." },
    { "en": "Apa Itu Efek Dioda Zener Terbalik?", "id": "Tembus Balik Pada Sambungan PN." },
    { "en": "Apa Itu Resistansi Spreading Dalam MOSFET?", "id": "Resistansi Akibat Penyebaran Arus." },
    { "en": "Apa Itu Wilayah JFET Pada MOSFET?", "id": "Area Antara Dua Daerah Difusi." },
    { "en": "Apa Itu Arus Puncak Pemulihan Balik?", "id": "Arus Balik Maksimum Selama Trr." },
    { "en": "Apa Simbol Untuk Arus Puncak Ini?", "id": "Simbolnya Adalah I_RRM." },
    { "en": "Apa Itu Faktor Kelembutan (Softness Factor)?", "id": "Rasio Waktu Turun Arus Balik." },
    { "en": "Apa Itu Tegangan Kaki Gerbang (Footprint)?", "id": "Pola Tembaga Di PCB Untuk." },
    { "en": "Apa Itu Proses Solder Reflow?", "id": "Proses Pemanasan Untuk Melelehkan Pasta." },
    { "en": "Apa Itu Void Dalam Sambungan Solder?", "id": "Rongga Udara Yang Terperangkap." },
    { "en": "Apa Dampak Void Pada Sambungan Solder?", "id": "Meningkatkan Resistansi Termal Dan Listrik." },
    { "en": "Apa Itu Koefisien Suhu Nol (ZTC)?", "id": "Titik Bias Arus Tidak Berubah." },
    { "en": "Apa Kegunaan Titik ZTC?", "id": "Penting Untuk Desain Paralelisasi Perangkat." },
    { "en": "Apa Itu Keluar Batas SOA Sekunder?", "id": "Kegagalan Akibat Instabilitas Termal Lokal." },
    { "en": "Apa Itu Model Termal RC Untuk MOSFET?", "id": "Model Rangkaian Untuk Mensimulasikan Panas." },
    { "en": "Apa Itu Impedansi Termal Transien?", "id": "Respons Termal Terhadap Pulsa Daya." },
    { "en": "Apa Yang Direpresentasikan Kurva Impedansi Termal?", "id": "Kenaikan Suhu Versus Durasi Pulsa." },
    { "en": "Apa Itu Parameter Kekasaran Antarmuka (Interface Roughness)?", "id": "Mempengaruhi Hamburan Pembawa Muatan." },
    { "en": "Apa Itu Hamburan Fonon (Phonon Scattering)?", "id": "Interaksi Pembawa Muatan Dengan Getaran." },
    { "en": "Apa Itu Hamburan Ion Pengotor?", "id": "Interaksi Pembawa Dengan Atom Dopant." },
    { "en": "Bagaimana Suhu Mempengaruhi Hamburan Fonon?", "id": "Hamburan Fonon Meningkat Dengan Suhu." },
    { "en": "Apa Itu Kedalaman Penipisan Maksimum?", "id": "Lebar Maksimum Daerah Deplesi." },
    { "en": "Apa Itu Potensial Permukaan (Surface Potential)?", "id": "Potensial Elektrostatik Di Permukaan Semikonduktor." },
    { "en": "Apa Itu Sambungan Logam-Semikonduktor Schottky?", "id": "Sambungan Yang Membentuk Dioda Schottky." },
    { "en": "Apa Itu Kontak Logam-Semikonduktor Ohmik?", "id": "Sambungan Resistansi Rendah Untuk Kontak." },
    { "en": "Apa Itu Fungsi Kerja (Work Function)?", "id": "Energi Minimum Melepas Elektron Dari." },
    { "en": "Apa Perbedaan Fungsi Kerja Logam-Semikonduktor?", "id": "Menentukan Sifat Sambungan Yang Terbentuk." },
    { "en": "Apa Itu Afinitas Elektron (Electron Affinity)?", "id": "Energi Yang Dilepaskan Saat Elektron." },
    { "en": "Apa Itu Efek Medan Terinduksi Drain?", "id": "Tegangan Drain Mempengaruhi Daerah Saluran." },
    { "en": "Apa Itu Punchthrough Dalam MOSFET?", "id": "Daerah Deplesi Drain-Source Menyatu." },
    { "en": "Apa Akibat Dari Punchthrough?", "id": "Kehilangan Kontrol Gerbang Atas Arus." },
    { "en": "Apa Itu Epitaksi Dalam Fabrikasi?", "id": "Proses Penumbuhan Lapisan Kristal Tunggal." },
    { "en": "Apa Itu Wafer Level Chip Scale Package?", "id": "Kemasan Berukuran Sama Dengan Cip." },
    { "en": "Apa Keuntungan Utama Dari WLCSP?", "id": "Ukuran Sangat Kecil Dan Kinerja." },
    { "en": "Apa Itu Underfill Dalam Kemasan Flip-Chip?", "id": "Epoksi Untuk Memperkuat Sambungan Solder." },
    { "en": "Apa Itu Ball Grid Array (BGA)?", "id": "Jenis Kemasan Dengan Bola Solder." },
    { "en": "Apa Itu Resistansi ON Dinamis?", "id": "Peningkatan RDS(on) Sementara Setelah Switching." },
    { "en": "Apa Penyebab Resistansi ON Dinamis?", "id": "Penangkapan Muatan Dalam Struktur GaN." },
    { "en": "Apa Itu Pengukuran Kelvin Empat Kawat?", "id": "Teknik Untuk Mengukur Resistansi Rendah." },
    { "en": "Apa Itu Phase-Locked Loop (PLL)?", "id": "Sistem Umpan Balik Untuk Sinkronisasi." },
    { "en": "Apa Peran MOSFET Dalam Charge Pump?", "id": "Sebagai Saklar Dalam Sirkuit Charge." },
    { "en": "Apa Itu Arus Gelap (Dark Current)?", "id": "Arus Pada Sensor Gambar Tanpa." },
    { "en": "Apa Itu Piksel Aktif (Active Pixel Sensor)?", "id": "Sensor Gambar Dengan Penguat MOSFET." },
    { "en": "Apa Itu Noise Reset kTC/C?", "id": "Derau Termal Akibat Penyetelan Ulang." },
    { "en": "Apa Itu Correlated Double Sampling (CDS)?", "id": "Teknik Mengurangi Derau Pada Sensor." },
    { "en": "Apa Itu Memori Flash Tipe NOR?", "id": "Sel Memori Terhubung Paralel." },
    { "en": "Apa Itu Memori Flash Tipe NAND?", "id": "Sel Memori Terhubung Secara Seri." },
    { "en": "Apa Itu Operasi Hapus (Erase) Flash?", "id": "Menggunakan Efek Terowongan Fowler-Nordheim." },
    { "en": "Apa Itu Operasi Program (Program) Flash?", "id": "Menggunakan Injeksi Elektron Hot-Carrier." },
    { "en": "Apa Itu Siklus Tahan (Endurance) Memori?", "id": "Jumlah Siklus Tulis-Hapus Maksimum." },
    { "en": "Apa Itu Retensi Data (Data Retention)?", "id": "Lama Waktu Memori Dapat Menyimpan." },
    { "en": "Apa Itu Gangguan Baca (Read Disturb)?", "id": "Operasi Baca Mengganggu Sel Tetangga." },
    { "en": "Apa Itu Gangguan Program (Program Disturb)?", "id": "Operasi Program Mengganggu Sel Tetangga." },
    { "en": "Apa Itu Wear Leveling Pada SSD?", "id": "Teknik Mendistribusikan Penulisan Secara Merata." },
    { "en": "Apa Itu Sel Multi-Level (MLC) Flash?", "id": "Menyimpan Lebih Dari Satu Bit." },
    { "en": "Apa Itu Sel Triple-Level (TLC) Flash?", "id": "Menyimpan Tiga Bit Data Per." },
    { "en": "Apa Itu Sel Quad-Level (QLC) Flash?", "id": "Menyimpan Empat Bit Data Per." },
    { "en": "Apa Keuntungan Utama Sel Multi-Level?", "id": "Kepadatan Penyimpanan Data Lebih Tinggi." },
    { "en": "Apa Kerugian Utama Sel Multi-Level?", "id": "Daya Tahan Dan Kecepatan Lebih." },
    { "en": "Apa Itu Sel Memori Tipe Floating-Gate?", "id": "Menggunakan Gerbang Terapung Untuk Menyimpan." },
    { "en": "Apa Itu Sel Memori Tipe Charge-Trap?", "id": "Menggunakan Lapisan Nitrida Untuk Menjebak." },
    { "en": "Apa Itu Magnetoresistive RAM (MRAM)?", "id": "Memori Non-Volatile Menggunakan Efek Magnetik." },
    { "en": "Apa Itu Ferroelectric RAM (FeRAM)?", "id": "Memori Non-Volatile Berbasis Material Feroelektrik." },
    { "en": "Apa Itu Resistive RAM (ReRAM)?", "id": "Memori Non-Volatile Berbasis Perubahan Resistansi." },
    { "en": "Apa Itu Skala Dennard (Dennard Scaling)?", "id": "Prinsip Penskalaan Konstan Untuk MOSFET." },
    { "en": "Apa Tujuan Utama Dari Skala Dennard?", "id": "Menjaga Kepadatan Daya Tetap Konstan." },
    { "en": "Apa Yang Terjadi Saat Skala Dennard Berakhir?", "id": "Arus Bocor Mulai Mendominasi Disipasi." },
    { "en": "Apa Itu Transistor Kawat Nano (Nanowire)?", "id": "Transistor Dengan Saluran Berbentuk Kawat." },
    { "en": "Apa Kepanjangan Dari GAAFET?", "id": "Gate-All-Around Field-Effect Transistor." },
    { "en": "Apa Keuntungan Utama Struktur GAAFET?", "id": "Kontrol Gerbang Paling Baik (Elektrostatik)." },
    { "en": "Apa Itu Efek Dosis Total Pengion?", "id": "Kerusakan Akibat Akumulasi Muatan Radiasi." },
    { "en": "Apa Simbol Untuk Dosis Total Pengion?", "id": "Simbol Yang Digunakan Adalah TID." },
    { "en": "Apa Itu Kerusakan Perpindahan (Displacement Damage)?", "id": "Kerusakan Kisi Kristal Akibat Radiasi." },
    { "en": "Apa Itu Sel Gilbert (Gilbert Cell)?", "id": "Sirkuit Mixer Empat-Kuadran Aktif." },
    { "en": "Apa Fungsi Utama Dari Sel Gilbert?", "id": "Sebagai Pencampur (Mixer) Atau Pengali." },
    { "en": "Apa Itu Penguat Transkonduktansi Operasional (OTA)?", "id": "Penguat Dengan Output Arus Terkendali." },
    { "en": "Apa Kepanjangan Dari ISFET?", "id": "Ion-Sensitive Field-Effect Transistor." },
    { "en": "Apa Aplikasi Utama Dari ISFET?", "id": "Sebagai Sensor Kimia Atau pH." },
    { "en": "Bagaimana Cara Kerja ISFET?", "id": "Mengukur Konsentrasi Ion Dalam Larutan." },
    { "en": "Apa Itu Teknologi Super Junction MOSFET?", "id": "Struktur Multi-Pilar Untuk Tegangan Tinggi." },
    { "en": "Apa Keuntungan Utama Super Junction MOSFET?", "id": "Resistansi ON Sangat Rendah." },
    { "en": "Apa Itu Termografi Kristal Cair (LCT)?", "id": "Teknik Analisis Kegagalan Menggunakan Kristal." },
    { "en": "Apa Itu Emisi Foton (Photon Emission)?", "id": "Mendeteksi Cahaya Lemah Dari Titik." },
    { "en": "Apa Itu Pembawa Muatan Mayoritas?", "id": "Jenis Pembawa Muatan Yang Dominan." },
    { "en": "Apa Itu Pembawa Muatan Minoritas?", "id": "Jenis Pembawa Muatan Yang Kurang." },
    { "en": "Apa Itu Waktu Hidup Pembawa Minoritas?", "id": "Waktu Rata-Rata Sebelum Terjadi Rekombinasi." },
    { "en": "Apa Itu Proses Rekombinasi Elektron-Lubang?", "id": "Elektron Dan Lubang Bergabung Kembali." },
    { "en": "Apa Itu Stres Mekanis Pada Kemasan?", "id": "Tekanan Akibat Perbedaan Koefisien Muai." },
    { "en": "Apa Itu Siklus Termal (Thermal Cycling)?", "id": "Pengujian Dengan Perubahan Suhu Berulang." },
    { "en": "Apa Tujuan Pengujian Siklus Termal?", "id": "Menguji Ketahanan Sambungan Solder." },
    { "en": "Apa Itu Parameter Level Dalam SPICE?", "id": "Menentukan Persamaan Model MOSFET Yang." },
    { "en": "Apa Itu Parameter VTO Dalam SPICE?", "id": "Parameter Untuk Tegangan Ambang Nol-Bias." },
    { "en": "Apa Itu Parameter KP Dalam SPICE?", "id": "Parameter Proses Transkonduktansi." },
    { "en": "Apa Itu Parameter LAMBDA Dalam SPICE?", "id": "Parameter Untuk Modulasi Panjang Saluran." },
    { "en": "Apa Itu Parameter TOX Dalam SPICE?", "id": "Parameter Untuk Ketebalan Oksida Gerbang." },
    { "en": "Apa Itu Efek Gradien Dalam Layout?", "id": "Variasi Sifat Transistor Akibat Posisi." },
    { "en": "Apa Itu Doping Retrograde?", "id": "Profil Doping Dengan Konsentrasi Puncak." },
    { "en": "Apa Tujuan Dari Doping Retrograde?", "id": "Untuk Menekan Efek Saluran Pendek." },
    { "en": "Apa Itu Efek Halo (Halo Effect)?", "id": "Doping Kantong Untuk Mengontrol Tegangan." },
    { "en": "Apa Itu MOSFET Tidak Simetris (Asymmetric)?", "id": "MOSFET Dengan Sifat Source-Drain Berbeda." },
    { "en": "Apa Itu Penguat Logaritmik?", "id": "Penguat Dengan Output Proporsional Logaritma." },
    { "en": "Apa Itu Penguat Anti-Logaritmik?", "id": "Penguat Dengan Output Eksponensial Terhadap." },
    { "en": "Bagaimana MOSFET Bekerja Di Daerah Sub-Ambang?", "id": "Arus Memiliki Hubungan Eksponensial." },
    { "en": "Apa Aplikasi Operasi Sub-Ambang?", "id": "Rangkaian Daya Ultra Rendah." },
    { "en": "Apa Itu Faktor Kemiringan Sub-Ambang?", "id": "Ukuran Perubahan Arus Di Daerah." },
    { "en": "Apa Satuan Faktor Kemiringan Sub-Ambang?", "id": "MiliVolt Per Dekade (mV/decade)." },
    { "en": "Apa Batas Teoritis Faktor Kemiringan?", "id": "Sekitar 60 mV/decade Pada Suhu." },
    { "en": "Apa Itu Transistor Terowongan (Tunnel FET)?", "id": "Transistor Yang Bekerja Berdasarkan Terowongan." },
    { "en": "Apa Keuntungan Potensial Dari TFET?", "id": "Kemiringan Sub-Ambang Yang Sangat Curam." },
    { "en": "Apa Itu Pemrosesan Termal Cepat (RTP)?", "id": "Proses Pemanasan Cepat Dalam Fabrikasi." },
    { "en": "Apa Tujuan Dari Proses RTP?", "id": "Mengaktifkan Dopant Tanpa Difusi Berlebih." },
    { "en": "Apa Itu Silisida (Silicide)?", "id": "Senyawa Silikon Dan Logam Refraktori." },
    { "en": "Apa Fungsi Lapisan Silisida?", "id": "Mengurangi Resistansi Gerbang Dan Source/Drain." },
    { "en": "Apa Itu Proses Salicide?", "id": "Proses Pembentukan Silisida Yang Sejajar." },
    { "en": "Apa Kepanjangan Dari Salicide?", "id": "Self-Aligned Silicide." },
    { "en": "Apa Itu Dielektrik Celah-Rendah (Low-k)?", "id": "Material Isolator Antara Kabel Interkoneksi." },
    { "en": "Apa Tujuan Menggunakan Dielektrik Low-k?", "id": "Mengurangi Kapasitansi Parasitik Dan Penundaan." },
    { "en": "Apa Itu Interkoneksi Tembaga (Copper)?", "id": "Menggantikan Aluminium Untuk Kabel Cip." },
    { "en": "Mengapa Menggunakan Tembaga Untuk Interkoneksi?", "id": "Karena Resistivitas Lebih Rendah." },
    { "en": "Apa Itu Proses Damascene?", "id": "Teknik Untuk Membuat Interkoneksi Tembaga." },
    { "en": "Apa Itu Lapisan Penghalang (Barrier Layer)?", "id": "Mencegah Difusi Tembaga Ke Silikon." },
    { "en": "Apa Itu Efek Pemuatan (Loading Effect)?", "id": "Laju Etsa Bergantung Pada Kepadatan." },
    { "en": "Apa Itu Umpan Balik Arus?", "id": "Teknik Umpan Balik Menggunakan Sinyal." },
    { "en": "Apa Itu Resistansi Output Diferensial?", "id": "Resistansi Dilihat Antara Dua Output." },
    { "en": "Apa Itu Resistansi Output Common-Mode?", "id": "Resistansi Dilihat Saat Kedua Output." },
    { "en": "Apa Itu Level Shifter?", "id": "Rangkaian Untuk Mengubah Level Tegangan." },
    { "en": "Apa Itu Pengganda Muatan (Charge Pump)?", "id": "Sirkuit Menaikkan Tegangan Tanpa Induktor." },
    { "en": "Apa Itu Kapasitor Terbang (Flying Capacitor)?", "id": "Kapasitor Dalam Sirkuit Pengganda Muatan." },
    { "en": "Apa Itu Bandgap Reference?", "id": "Sirkuit Menghasilkan Tegangan Referensi Stabil." },
    { "en": "Bagaimana Stabilitas Tegangan Bandgap Reference?", "id": "Sangat Stabil Terhadap Perubahan Suhu." },
    { "en": "Apa Itu Efek Early?", "id": "Efek Modulasi Lebar Basis BJT." },
    { "en": "Apa Analogi Efek Early Pada MOSFET?", "id": "Modulasi Panjang Saluran (Channel Length)." },
    { "en": "Apa Itu Konstanta Waktu Rangkaian?", "id": "Ukuran Kecepatan Respons Rangkaian RC." },
    { "en": "Apa Itu Penundaan Propagasi (Propagation Delay)?", "id": "Waktu Sinyal Merambat Melalui Gerbang." },
    { "en": "Apa Itu Kipas-Masuk (Fan-In) Gerbang Logika?", "id": "Jumlah Input Ke Gerbang Logika." },
    { "en": "Apa Itu Kipas-Keluar (Fan-Out) Gerbang Logika?", "id": "Jumlah Gerbang Yang Digerakkan Output." },
    { "en": "Apa Itu Margin Derau (Noise Margin)?", "id": "Jumlah Derau Yang Dapat Ditoleransi." },
    { "en": "Apa Itu Tegangan Input Rendah Maksimum?", "id": "Simbolnya Adalah V_IL." },
    { "en": "Apa Itu Tegangan Input Tinggi Minimum?", "id": "Simbolnya Adalah V_IH." },
    { "en": "Apa Itu Tegangan Output Rendah Maksimum?", "id": "Simbolnya Adalah V_OL." },
    { "en": "Apa Itu Tegangan Output Tinggi Minimum?", "id": "Simbolnya Adalah V_OH." },
    { "en": "Bagaimana Margin Derau Rendah Dihitung?", "id": "V_IL Dikurangi V_OL." },
    { "en": "Bagaimana Margin Derau Tinggi Dihitung?", "id": "V_OH Dikurangi V_IH." },
    { "en": "Apa Itu Kondisi Balapan (Race Condition)?", "id": "Hasil Bergantung Pada Urutan Kejadian." },
    { "en": "Apa Itu Bahaya Statis (Static Hazard)?", "id": "Kemungkinan Glitch Sesaat Pada Output." },
    { "en": "Apa Itu Bahaya Dinamis (Dynamic Hazard)?", "id": "Kemungkinan Output Berubah Beberapa Kali." },
    { "en": "Apa Itu Decoupling Gerbang?", "id": "Mengurangi Interferensi Antar Blok Sirkuit." },
    { "en": "Apa Itu Penguat Terdistribusi (Distributed Amplifier)?", "id": "Teknik Untuk Mencapai Bandwidth Ultra-Lebar." },
    { "en": "Apa Itu Garis Transmisi (Transmission Line)?", "id": "Struktur Untuk Memandu Gelombang Elektromagnetik." },
    { "en": "Kapan Efek Garis Transmisi Penting?", "id": "Saat Panjang Interkoneksi Sebanding Panjang." },
    { "en": "Apa Itu Impedansi Karakteristik?", "id": "Impedansi Garis Transmisi Tak Terhingga." },
    { "en": "Apa Itu Pencocokan Impedansi (Impedance Matching)?", "id": "Membuat Impedansi Beban Sama Sumber." },
    { "en": "Apa Tujuan Pencocokan Impedansi?", "id": "Untuk Transfer Daya Maksimal." },
    { "en": "Apa Itu Parameter-S (S-Parameters)?", "id": "Metrik Untuk Mengkarakterisasi Jaringan RF." },
    { "en": "Apa Arti Parameter S11?", "id": "Koefisien Pantulan Port Input." },
    { "en": "Apa Arti Parameter S21?", "id": "Penguatan (Gain) Maju Jaringan." },
    { "en": "Apa Arti Parameter S12?", "id": "Isolasi Mundur (Reverse Isolation)." },
    { "en": "Apa Arti Parameter S22?", "id": "Koefisien Pantulan Port Output." },
    { "en": "Apa Itu Grafik Smith (Smith Chart)?", "id": "Alat Grafis Untuk Analisis RF." },
    { "en": "Apa Itu Kalibrasi Dalam Pengukuran?", "id": "Proses Mengoreksi Kesalahan Sistematis Alat." },
    { "en": "Apa Itu Graphene Field-Effect Transistor (GFET)?", "id": "Transistor Menggunakan Graphene Sebagai Saluran." },
    { "en": "Apa Keuntungan Potensial Dari GFET?", "id": "Mobilitas Pembawa Muatan Sangat Tinggi." },
    { "en": "Apa Itu Carbon Nanotube FET (CNTFET)?", "id": "Menggunakan Nanotube Karbon Sebagai Saluran." },
    { "en": "Apa Kepanjangan Dari MEMS?", "id": "Micro-Electro-Mechanical Systems." },
    { "en": "Bagaimana MOSFET Mengontrol Perangkat MEMS?", "id": "Sebagai Saklar Atau Penguat Sinyal." },
    { "en": "Apa Itu Komputasi Neuromorfik?", "id": "Komputasi Yang Terinspirasi Otak Manusia." },
    { "en": "Apa Itu Transistor Sinaptik?", "id": "Transistor Yang Meniru Fungsi Sinapsis." },
    { "en": "Apa Itu Efek Kuantum Konfinemen?", "id": "Sifat Elektron Berubah Dalam Ruang." },
    { "en": "Kapan Efek Kuantum Konfinemen Terjadi?", "id": "Saat Dimensi Perangkat Sangat Kecil." },
    { "en": "Apa Kepanjangan Dari TCAD?", "id": "Technology Computer-Aided Design." },
    { "en": "Apa Fungsi Utama Dari TCAD?", "id": "Mensimulasikan Proses Fabrikasi Dan Perangkat." },
    { "en": "Apa Itu Simulator Proses Dalam TCAD?", "id": "Memodelkan Langkah Fabrikasi Seperti Doping." },
    { "en": "Apa Itu Simulator Perangkat Dalam TCAD?", "id": "Memodelkan Perilaku Listrik Struktur Transistor." },
    { "en": "Apa Itu Silikon Fotonik (Silicon Photonics)?", "id": "Mengintegrasikan Komponen Optik Dengan Cip." },
    { "en": "Apa Itu Modulator Optik Berbasis MOSFET?", "id": "Mengubah Sinyal Listrik Menjadi Sinyal." },
    { "en": "Apa Itu Stres Migrasi (Stress Migration)?", "id": "Pergerakan Atom Logam Akibat Stres." },
    { "en": "Apa Itu Elektronik Fleksibel (Flexible Electronics)?", "id": "Sirkuit Elektronik Dibangun Di Substrat." },
    { "en": "Apa Itu Transistor Film Tipis (TFT)?", "id": "Transistor Yang Digunakan Dalam Layar." },
    { "en": "Apa Material Semikonduktor Umum Untuk TFT?", "id": "Silikon Amorf Atau Polisilikon." },
    { "en": "Apa Itu Indium Gallium Zinc Oxide?", "id": "Material Semikonduktor Transparan Untuk TFT." },
    { "en": "Apa Itu Elektronik Transparan (Transparent Electronics)?", "id": "Sirkuit Elektronik Yang Tembus Pandang." },
    { "en": "Apa Itu Spintronik (Spintronics)?", "id": "Elektronik Yang Memanfaatkan Spin Elektron." },
    { "en": "Apa Itu Spin-FET?", "id": "Transistor Yang Mengontrol Arus Spin." },
    { "en": "Apa Itu Bio-FET (Bio-FET)?", "id": "FET Yang Digunakan Untuk Mendeteksi." },
    { "en": "Bagaimana Bio-FET Mendeteksi Molekul Biologis?", "id": "Dengan Mengukur Perubahan Muatan Permukaan." },
    { "en": "Apa Aplikasi Bio-FET?", "id": "Pengurutan DNA Dan Diagnostik Medis." },
    { "en": "Apa Itu Ambang Batas Sub-Ambang Terdegradasi?", "id": "Peningkatan Arus Bocor Seiring Waktu." },
    { "en": "Apa Itu Tegangan Tembus Dioda Body?", "id": "Tegangan Balik Maksimum Dioda Internal." },
    { "en": "Apa Itu Efek Kedekatan (Proximity Effect)?", "id": "Karakteristik Dipengaruhi Oleh Struktur Tetangga." },
    { "en": "Apa Itu Efek Kedekatan Optik?", "id": "Distorsi Pola Akibat Difraksi Cahaya." },
    { "en": "Apa Itu Koreksi Kedekatan Optik (OPC)?", "id": "Mengubah Desain Masker Untuk Mengkompensasi." },
    { "en": "Apa Itu Masker Pergeseran Fasa (PSM)?", "id": "Teknik Untuk Meningkatkan Resolusi Litografi." },
    { "en": "Apa Itu Litografi Imersi?", "id": "Menggunakan Cairan Antara Lensa Dan." },
    { "en": "Apa Tujuan Litografi Imersi?", "id": "Untuk Mencetak Fitur Yang Lebih." },
    { "en": "Apa Itu Litografi Ultraviolet Ekstrem (EUV)?", "id": "Menggunakan Cahaya Panjang Gelombang Sangat." },
    { "en": "Apa Itu Efek Pematangan (Annealing Effect)?", "id": "Perbaikan Kerusakan Kristal Dengan Pemanasan." },
    { "en": "Apa Itu Difusi Dalam Semikonduktor?", "id": "Pergerakan Atom Pengotor Akibat Suhu." },
    { "en": "Apa Itu Hukum Difusi Fick?", "id": "Persamaan Matematika Yang Menggambarkan Difusi." },
    { "en": "Apa Itu Kelarutan Padat (Solid Solubility)?", "id": "Konsentrasi Maksimum Pengotor Dalam Kristal." },
    { "en": "Apa Itu Gettering Dalam Fabrikasi?", "id": "Proses Menghilangkan Kontaminasi Yang Tidak." },
    { "en": "Apa Itu Yield Excursion?", "id": "Penyimpangan Hasil Produksi Dari Norma." },
    { "en": "Apa Itu Analisis Akar Masalah (RCA)?", "id": "Proses Menemukan Penyebab Utama Kegagalan." },
    { "en": "Apa Itu Diagram Tulang Ikan (Ishikawa)?", "id": "Alat Visual Untuk Analisis Akar." },
    { "en": "Apa Itu Statistik Kontrol Proses (SPC)?", "id": "Menggunakan Metode Statistik Memantau Proses." },
    { "en": "Apa Itu Batas Kontrol Atas (UCL)?", "id": "Batas Atas Variasi Proses Normal." },
    { "en": "Apa Itu Batas Kontrol Bawah (LCL)?", "id": "Batas Bawah Variasi Proses Normal." },
    { "en": "Apa Itu Indeks Kemampuan Proses (Cpk)?", "id": "Ukuran Seberapa Baik Proses Menghasilkan." },
    { "en": "Apa Itu Desain Untuk Manufaktur (DFM)?", "id": "Mendesain Produk Agar Mudah Diproduksi." },
    { "en": "Apa Itu Desain Untuk Pengujian (DFT)?", "id": "Mendesain Sirkuit Agar Mudah Diuji." },
    { "en": "Apa Itu Rantai Pemindaian (Scan Chain)?", "id": "Teknik DFT Untuk Menguji Gerbang." },
    { "en": "Apa Itu JTAG (Joint Test Action Group)?", "id": "Standar Untuk Menguji Papan Sirkuit." },
    { "en": "Apa Itu Built-In Self-Test (BIST)?", "id": "Sirkuit Yang Mampu Menguji Dirinya." },
    { "en": "Apa Itu Mesin Keadaan Terbatas (FSM)?", "id": "Model Komputasi Untuk Mendesain Sirkuit." },
    { "en": "Apa Itu Verilog Dan VHDL?", "id": "Bahasa Deskripsi Perangkat Keras (HDL)." },
    { "en": "Apa Itu Sintesis Dalam Desain IC?", "id": "Proses Menerjemahkan Kode HDL Ke." },
    { "en": "Apa Itu Penempatan Dan Perutean (P&R)?", "id": "Proses Menempatkan Dan Menghubungkan Sel." },
    { "en": "Apa Itu Analisis Waktu Statis (STA)?", "id": "Menganalisis Waktu Penundaan Sirkuit Digital." },
    { "en": "Apa Itu Jalur Kritis (Critical Path)?", "id": "Jalur Penundaan Terpanjang Dalam Sirkuit." },
    { "en": "Apa Itu Pelanggaran Setup Time?", "id": "Data Berubah Terlalu Dekat Detak." },
    { "en": "Apa Itu Pelanggaran Hold Time?", "id": "Data Berubah Terlalu Cepat Setelah." },
    { "en": "Apa Itu Kemiringan Detak (Clock Skew)?", "id": "Perbedaan Waktu Tiba Sinyal Detak." },
    { "en": "Apa Itu Jitter Detak (Clock Jitter)?", "id": "Variasi Waktu Tepi Sinyal Detak." },
    { "en": "Apa Itu Pohon Detak (Clock Tree)?", "id": "Jaringan Distribusi Sinyal Detak." },
    { "en": "Apa Itu Gerbang Berdetak (Clock Gating)?", "id": "Teknik Menghemat Daya Dengan Mematikan." },
    { "en": "Apa Itu Penskalaan Tegangan Dinamis?", "id": "Mengubah Tegangan Operasi Sesuai Beban." },
    { "en": "Apa Itu Penskalaan Frekuensi Dinamis?", "id": "Mengubah Frekuensi Operasi Sesuai Beban." },
    { "en": "Apa Kepanjangan DVFS?", "id": "Dynamic Voltage and Frequency Scaling." },
    { "en": "Apa Itu Arus Rush-In (Inrush Current)?", "id": "Arus Puncak Saat Sirkuit Dinyalakan." },
    { "en": "Apa Itu Urutan Daya (Power Sequencing)?", "id": "Menyalakan Catu Daya Dalam Urutan." },
    { "en": "Apa Itu Brown-Out Detection?", "id": "Mendeteksi Saat Tegangan Catu Turun." },
    { "en": "Apa Itu Rangkaian Power-On Reset (POR)?", "id": "Membangkitkan Sinyal Reset Saat Dinyalakan." },
    { "en": "Apa Itu Resistansi Negatif Pada Dioda?", "id": "Contohnya Adalah Dioda Terowongan (Tunnel)." },
    { "en": "Apa Itu Multiplikator Frekuensi?", "id": "Rangkaian Yang Menghasilkan Kelipatan Frekuensi." },
    { "en": "Apa Itu Pembagi Frekuensi (Prescaler)?", "id": "Rangkaian Yang Membagi Frekuensi Input." },
    { "en": "Apa Itu Detektor Fasa (Phase Detector)?", "id": "Membandingkan Fasa Dua Sinyal Input." },
    { "en": "Apa Itu Filter Loop Dalam PLL?", "id": "Filter Lolos-Rendah Untuk Menstabilkan Loop." },
    { "en": "Apa Itu Rentang Kunci (Lock Range)?", "id": "Rentang Frekuensi Dimana PLL Tetap." },
    { "en": "Apa Itu Rentang Tangkap (Capture Range)?", "id": "Rentang Frekuensi Dimana PLL Dapat." },
    { "en": "Apa Itu Derau Fasa (Phase Noise)?", "id": "Fluktuasi Acak Fasa Sinyal Osilator." },
    { "en": "Apa Itu Dithering Dalam ADC/DAC?", "id": "Menambahkan Derau Untuk Meningkatkan Kinerja." },
    { "en": "Apa Itu Efek Piezoelektrik?", "id": "Material Menghasilkan Tegangan Saat Ditekan." },
    { "en": "Apa Itu Efek Piroelektrik?", "id": "Material Menghasilkan Tegangan Akibat Suhu." },
    { "en": "Apa Itu Efek Seebeck?", "id": "Tegangan Timbul Akibat Perbedaan Suhu." },
    { "en": "Apa Itu Efek Peltier?", "id": "Transfer Panas Akibat Arus Listrik." },
    { "en": "Apa Itu Termokopel (Thermocouple)?", "id": "Sensor Suhu Berdasarkan Efek Seebeck." },
    { "en": "Apa Itu Sel Surya (Solar Cell)?", "id": "Perangkat Mengubah Cahaya Menjadi Listrik." },
    { "en": "Apa Itu Efek Fotovoltaik?", "id": "Pembangkitan Tegangan Akibat Penyerapan Cahaya." },
    { "en": "Apa Itu Dioda Pemancar Cahaya (LED)?", "id": "Mengubah Listrik Menjadi Cahaya." },
    { "en": "Apa Itu Dioda Foto (Photodiode)?", "id": "Sensor Cahaya Yang Menghasilkan Arus." },
    { "en": "Apa Itu Transistor Foto (Phototransistor)?", "id": "Transistor Yang Diaktifkan Oleh Cahaya." },
    { "en": "Apa Itu Opto-Isolator Atau Optocoupler?", "id": "Mengisolasi Sirkuit Menggunakan Cahaya." },
    { "en": "Apa Itu Penguat Umpan Balik Arus (CFA)?", "id": "Jenis Penguat Dengan Bandwidth Lebar." },
    { "en": "Apa Itu Noise Figure (NF)?", "id": "Ukuran Degradasi Sinyal-ke-Derau." },
    { "en": "Apa Itu Suhu Derau (Noise Temperature)?", "id": "Ukuran Derau Dinyatakan Dalam Kelvin." },
    { "en": "Apa Itu Penguat Cascode Lipat (Folded)?", "id": "Topologi Cascode Menggunakan Transistor Tipe Berlawanan." },
    { "en": "Apa Keuntungan Penguat Cascode Lipat?", "id": "Rentang Tegangan Input Common-Mode Lebar." },
    { "en": "Apa Itu Penguat Cascode Teleskopik?", "id": "Topologi Cascode Dengan Tumpukan Transistor." },
    { "en": "Apa Kerugian Penguat Cascode Teleskopik?", "id": "Rentang Tegangan Ayunan Output Terbatas." },
    { "en": "Apa Itu Pembentukan Derau (Noise Shaping)?", "id": "Teknik Memindahkan Derau Ke Frekuensi." },
    { "en": "Di Mana Pembentukan Derau Digunakan?", "id": "Dalam Konverter Data Delta-Sigma." },
    { "en": "Apa Itu Lingkaran Stabilitas (Stability Circles)?", "id": "Grafik Smith Untuk Menganalisis Stabilitas." },
    { "en": "Apa Itu Penguatan Daya Transduser (Gt)?", "id": "Rasio Daya Ke Beban Terhadap." },
    { "en": "Apa Itu Penguatan Daya Tersedia (Ga)?", "id": "Rasio Daya Tersedia Dari Perangkat." },
    { "en": "Apa Itu Penguatan Daya Operasi (Gp)?", "id": "Rasio Daya Ke Beban Terhadap." },
    { "en": "Apa Itu Pertumbuhan Kembali Spektral?", "id": "Pelebaran Spektrum Sinyal Akibat Non-Linearitas." },
    { "en": "Apa Perbedaan Switching Keras Dan Lunak?", "id": "Switching Lunak Mengurangi Tumpang Tindih." },
    { "en": "Apa Itu Konverter Flyback?", "id": "Konverter DC-DC Terisolasi Menggunakan Induktor." },
    { "en": "Apa Itu Konverter Cuk?", "id": "Konverter DC-DC Dengan Transfer Energi." },
    { "en": "Apa Itu Konverter SEPIC?", "id": "Konverter Tegangan Output Bisa Lebih." },
    { "en": "Apa Itu Degradasi Mobilitas Medan Tinggi?", "id": "Penurunan Mobilitas Akibat Medan Listrik." },
    { "en": "Apa Itu Sumur Kuantum (Quantum Well)?", "id": "Struktur Tipis Yang Mengurung Pembawa." },
    { "en": "Apa Kepanjangan Dari 2DEG?", "id": "Two-Dimensional Electron Gas." },
    { "en": "Di Mana 2DEG Ditemukan?", "id": "Pada Antarmuka Heterostruktur Seperti GaN." },
    { "en": "Apa Itu Erosi Bubur (Slurry Erosion)?", "id": "Masalah Dalam Proses Planarisasi Mekanis-Kimia." },
    { "en": "Apa Itu Binning Cip?", "id": "Mengelompokkan Cip Berdasarkan Kinerja Setelah." },
    { "en": "Apa Tujuan Dari Binning?", "id": "Menjual Cip Dengan Kecepatan Berbeda." },
    { "en": "Apa Kepanjangan Model ESD HBM?", "id": "Human Body Model." },
    { "en": "Apa Kepanjangan Model ESD CDM?", "id": "Charged Device Model." },
    { "en": "Apa Pemicu Latch-Up Yang Umum?", "id": "Lonjakan Tegangan Atau Arus Berlebih." },
    { "en": "Apa Itu Dekapsulasi Asam (Acid Decapsulation)?", "id": "Menggunakan Asam Untuk Membuka Kemasan." },
    { "en": "Apa Itu Logika Berasio (Ratioed Logic)?", "id": "Logika Dimana Ukuran Transistor Menentukan." },
    { "en": "Apa Masalah Berbagi Muatan (Charge Sharing)?", "id": "Redistribusi Muatan Antar Node Internal." },
    { "en": "Apa Akibat Berbagi Muatan?", "id": "Dapat Menyebabkan Kesalahan Level Logika." },
    { "en": "Apa Itu Sirkuit Penjaga (Keeper Circuit)?", "id": "Transistor Lemah Untuk Mempertahankan Keadaan." },
    { "en": "Apa Itu Integritas Sinyal (Signal Integrity)?", "id": "Kualitas Sinyal Listrik Dalam Sirkuit." },
    { "en": "Apa Itu Crosstalk Atau Bicara Silang?", "id": "Gangguan Antara Sinyal Yang Berdekatan." },
    { "en": "Apa Kepanjangan EMI Dan EMC?", "id": "Electromagnetic Interference dan Electromagnetic Compatibility." },
    { "en": "Apa Sumber EMI Dari MOSFET?", "id": "Switching Cepat Menghasilkan Harmonik Frekuensi." },
    { "en": "Apa Itu Perisai Faraday (Faraday Shield)?", "id": "Wadah Konduktif Untuk Memblokir Medan." },
    { "en": "Apa Itu Arus Mode-Umum (Common-Mode)?", "id": "Arus Derau Mengalir Searah." },
    { "en": "Apa Itu Arus Mode-Diferensial (Differential-Mode)?", "id": "Arus Sinyal Normal Mengalir Berlawanan." },
    { "en": "Apa Itu T choked Mode-Umum?", "id": "Induktor Untuk Menekan Derau Mode-Umum." },
    { "en": "Apa Itu Kapasitor Y?", "id": "Kapasitor Untuk Menekan Derau Mode-Umum." },
    { "en": "Apa Itu Kapasitor X?", "id": "Kapasitor Untuk Menekan Derau Mode-Diferensial." },
    { "en": "Apa Itu Hamburan Balistik (Ballistic Transport)?", "id": "Elektron Bergerak Tanpa Mengalami Hamburan." },
    { "en": "Kapan Hamburan Balistik Terjadi?", "id": "Dalam Saluran Perangkat Yang Sangat." },
    { "en": "Apa Itu Fonon (Phonon)?", "id": "Kuantum Getaran Dalam Kisi Kristal." },
    { "en": "Apa Itu Hamburan Antar-Lembah (Intervalley Scattering)?", "id": "Elektron Berpindah Antar Lembah Konduksi." },
    { "en": "Apa Itu Tegangan Saturasi Efektif?", "id": "Tegangan Drain Saat Kecepatan Saturasi." },
    { "en": "Apa Itu Resistansi Parasitik Source/Drain?", "id": "Resistansi Seri Pada Daerah Source/Drain." },
    { "en": "Apa Itu Metrologi Dalam Fabrikasi?", "id": "Ilmu Dan Teknik Pengukuran Dimensi." },
    { "en": "Apa Itu Elipsometri (Ellipsometry)?", "id": "Teknik Optik Mengukur Ketebalan Film." },
    { "en": "Apa Itu Mikroskop Gaya Atom (AFM)?", "id": "Mikroskop Resolusi Sangat Tinggi." },
    { "en": "Apa Itu Difraksi Sinar-X (XRD)?", "id": "Teknik Menganalisis Struktur Kristal Material." },
    { "en": "Apa Itu Spektroskopi Massa Ion Sekunder?", "id": "Teknik Menganalisis Komposisi Elemen Permukaan." },
    { "en": "Apa Itu Epitaksi Berkas Molekul (MBE)?", "id": "Teknik Penumbuhan Kristal Presisi Tinggi." },
    { "en": "Apa Itu Transistor Mobilitas Elektron Tinggi?", "id": "Transistor Menggunakan Struktur Heterojunction." },
    { "en": "Apa Kepanjangan Dari HEMT?", "id": "High Electron Mobility Transistor." },
    { "en": "Apa Itu Doping Modulasi?", "id": "Doping Jauh Dari Saluran Konduksi." },
    { "en": "Apa Tujuan Doping Modulasi?", "id": "Mengurangi Hamburan Ion Dan Meningkatkan." },
    { "en": "Apa Itu pHEMT?", "id": "Pseudomorphic High Electron Mobility Transistor." },
    { "en": "Apa Itu mHEMT?", "id": "Metamorphic High Electron Mobility Transistor." },
    { "en": "Apa Itu Efek Fotokonduktif?", "id": "Peningkatan Konduktivitas Akibat Penyerapan Cahaya." },
    { "en": "Apa Itu Efek Termoelektrik?", "id": "Konversi Langsung Panas Menjadi Listrik." },
    { "en": "Apa Itu Koefisien Seebeck?", "id": "Ukuran Besarnya Tegangan Termoelektrik." },
    { "en": "Apa Itu Figure of Merit Termoelektrik?", "id": "Ukuran Efisiensi Material Termoelektrik." },
    { "en": "Apa Simbol Figure of Merit Ini?", "id": "Simbol Yang Digunakan Adalah ZT." },
    { "en": "Apa Itu Pendingin Termoelektrik (TEC)?", "id": "Perangkat Berbasis Efek Peltier." },
    { "en": "Apa Itu Efek Hall?", "id": "Timbulnya Tegangan Melintang Akibat Medan." },
    { "en": "Apa Aplikasi Dari Efek Hall?", "id": "Sensor Medan Magnet Dan Arus." },
    { "en": "Apa Itu Efek Hall Kuantum?", "id": "Versi Mekanika Kuantum Dari Efek." },
    { "en": "Apa Itu Pemodelan Kompak (Compact Modeling)?", "id": "Membuat Model Perangkat Untuk Simulator." },
    { "en": "Apa Itu Verilog-A?", "id": "Bahasa Untuk Mendeskripsikan Model Perangkat." },
    { "en": "Apa Itu Ekstraksi Parameter?", "id": "Proses Mendapatkan Nilai Parameter Model." },
    { "en": "Apa Itu Arus Eddy?", "id": "Arus Sirkular Dalam Konduktor." },
    { "en": "Apa Itu Efek Proksimitas Konduktor?", "id": "Distribusi Arus Terganggu Konduktor Dekat." },
    { "en": "Apa Itu Antena Dalam Desain IC?", "id": "Logam Panjang Yang Mengumpulkan Muatan." },
    { "en": "Apa Itu Aturan Antena (Antenna Rules)?", "id": "Aturan Desain Mencegah Kerusakan Gerbang." },
    { "en": "Bagaimana Cara Memperbaiki Pelanggaran Antena?", "id": "Dengan Menambahkan Dioda Jumper Atau." },
    { "en": "Apa Itu Pengisian Slot (Slotting)?", "id": "Membuat Lubang Pada Lapisan Logam." },
    { "en": "Apa Tujuan Dari Pengisian Slot?", "id": "Untuk Mengurangi Stres Mekanis Logam." },
    { "en": "Apa Itu Pengisian Dummy (Dummy Fill)?", "id": "Menambahkan Pola Logam Untuk Kepadatan." },
    { "en": "Mengapa Kepadatan Pola Penting?", "id": "Untuk Keberhasilan Proses Planarisasi Mekanis-Kimia." },
    { "en": "Apa Itu Reticle?", "id": "Nama Lain Untuk Masker Fotolitografi." },
    { "en": "Apa Itu Pellicle?", "id": "Membran Tipis Melindungi Masker Debu." },
    { "en": "Apa Itu Stepper Dalam Litografi?", "id": "Mesin Yang Mengekspos Wafer." },
    { "en": "Apa Itu Field-Programmable Gate Array (FPGA)?", "id": "Sirkuit Terpadu Dapat Diprogram Ulang." },
    { "en": "Apa Elemen Dasar Dalam FPGA?", "id": "Blok Logika, Interkoneksi, Dan I/O." },
    { "en": "Apa Itu Tabel Pencarian (LUT)?", "id": "Memori Kecil Untuk Mengimplementasikan Fungsi." },
    { "en": "Apa Itu Application-Specific Integrated Circuit (ASIC)?", "id": "Sirkuit Terpadu Untuk Aplikasi Spesifik." },
    { "en": "Apa Perbedaan FPGA Dan ASIC?", "id": "ASIC Lebih Cepat Dan Efisien." },
    { "en": "Apa Itu System-on-a-Chip (SoC)?", "id": "Mengintegrasikan Seluruh Sistem Dalam Satu." },
    { "en": "Apa Itu Kekasaran Tepi Garis?", "id": "Variasi Lebar Garis Hasil Litografi." },
    { "en": "Apa Itu Resist Foto (Photoresist)?", "id": "Bahan Peka Cahaya Untuk Litografi." },
    { "en": "Apa Itu Resist Positif?", "id": "Area Yang Terkena Cahaya Dihilangkan." },
    { "en": "Apa Itu Resist Negatif?", "id": "Area Yang Terkena Cahaya Tersisa." },
    { "en": "Apa Itu Paparan (Exposure)?", "id": "Proses Menyinari Resist Dengan Cahaya." },
    { "en": "Apa Itu Pengembang (Developer)?", "id": "Cairan Kimia Menghilangkan Bagian Resist." },
    { "en": "Apa Itu Hard Bake?", "id": "Memanaskan Resist Setelah Pengembangan." },
    { "en": "Apa Itu Dioda Terkendali Silikon (SCR)?", "id": "Perangkat Semikonduktor Empat Lapis Thyristor." },
    { "en": "Apa Itu TRIAC (Triode for Alternating Current)?", "id": "Saklar AC Dua Arah." },
    { "en": "Apa Itu DIAC (Diode for Alternating Current)?", "id": "Saklar Pemicu Untuk TRIAC." },
    { "en": "Apa Itu Tegangan Tembus Maju (Forward)?", "id": "Tegangan Saat Perangkat Thyristor Menyala." },
    { "en": "Apa Itu Arus Penahan (Holding Current)?", "id": "Arus Minimum Untuk Menjaga Keadaan." },
    { "en": "Apa Itu Arus Pengunci (Latching Current)?", "id": "Arus Minimum Untuk Mengunci Keadaan." },
    { "en": "Bagaimana Cara Mematikan Sebuah SCR?", "id": "Dengan Mengurangi Arus Di Bawah." },
    { "en": "Apa Itu Pemicuan Gerbang (Gate Triggering)?", "id": "Cara Paling Umum Menyalakan SCR." },
    { "en": "Apa Itu Sirkuit Komutasi (Commutation Circuit)?", "id": "Sirkuit Untuk Mematikan Paksa Thyristor." },
    { "en": "Apa Itu Komputasi Kuantum (Quantum Computing)?", "id": "Menggunakan Prinsip Mekanika Kuantum." },
    { "en": "Apa Itu Qubit (Quantum Bit)?", "id": "Unit Dasar Informasi Komputasi Kuantum." },
    { "en": "Bagaimana Transistor Berperan Dalam Komputasi Kuantum?", "id": "Untuk Mengontrol Dan Membaca Qubit." },
    { "en": "Apa Itu Titik Kuantum (Quantum Dot)?", "id": "Nanokristal Semikonduktor Yang Mengurung Elektron." },
    { "en": "Apa Itu Dekokherensi Kuantum (Quantum Decoherence)?", "id": "Hilangnya Sifat Kuantum Akibat Lingkungan." },
    { "en": "Apa Itu Penapis Kalman (Kalman Filter)?", "id": "Algoritma Untuk Mengestimasi Keadaan Sistem." },
    { "en": "Apa Itu Transformasi Fourier Cepat (FFT)?", "id": "Algoritma Efisien Menghitung Transformasi Fourier." },
    { "en": "Apa Kegunaan FFT Dalam Elektronik?", "id": "Untuk Menganalisis Spektrum Frekuensi Sinyal." },
    { "en": "Apa Itu Filter Digital?", "id": "Filter Yang Diimplementasikan Secara Algoritmik." },
    { "en": "Apa Itu Filter Respons Impuls Terbatas?", "id": "Finite Impulse Response (FIR) Filter." },
    { "en": "Apa Itu Filter Respons Impuls Tak-Terbatas?", "id": "Infinite Impulse Response (IIR) Filter." },
    { "en": "Apa Itu Prosesor Sinyal Digital (DSP)?", "id": "Mikroprosesor Khusus Untuk Pemrosesan Sinyal." },
    { "en": "Apa Itu Efek Girator-Kapasitor?", "id": "Mensimulasikan Induktor Menggunakan Kapasitor Dan." },
    { "en": "Apa Itu Konverter Impedansi Negatif?", "id": "Sirkuit Yang Menghasilkan Impedansi Negatif." },
    { "en": "Apa Itu Osilator Relaksasi?", "id": "Osilator Non-Linear Berdasarkan Pengisian Kapasitor." },
    { "en": "Apa Contoh Osilator Relaksasi?", "id": "Multivibrator Astabil Menggunakan Op-Amp." },
    { "en": "Apa Itu Osilator Pergeseran Fasa (Phase-Shift)?", "id": "Osilator Menggunakan Jaringan RC." },
    { "en": "Apa Itu Osilator Jembatan Wien?", "id": "Osilator Yang Menghasilkan Gelombang Sinus." },
    { "en": "Apa Itu Osilator Colpitts?", "id": "Osilator LC Menggunakan Pembagi Kapasitif." },
    { "en": "Apa Itu Osilator Hartley?", "id": "Osilator LC Menggunakan Pembagi Induktif." },
    { "en": "Apa Itu Osilator Kristal?", "id": "Osilator Sangat Stabil Menggunakan Resonator." },
    { "en": "Apa Itu Faktor-Q Resonator?", "id": "Ukuran Kualitas Atau Selektivitas Resonator." },
    { "en": "Apa Itu Kriteria Barkhausen Untuk Osilasi?", "id": "Syarat Loop Gain Satu Fasa." },
    { "en": "Apa Itu Pengganda Frekuensi?", "id": "Rangkaian Menghasilkan Frekuensi Kelipatan Input." },
    { "en": "Apa Itu Sirkuit Penjepit (Clamping Circuit)?", "id": "Menggeser Level DC Sinyal AC." },
    { "en": "Apa Nama Lain Sirkuit Penjepit?", "id": "Disebut Juga DC Restorer." },
    { "en": "Apa Itu Sirkuit Pemotong (Clipping Circuit)?", "id": "Memotong Bagian Sinyal Di Atas." },
    { "en": "Apa Nama Lain Sirkuit Pemotong?", "id": "Disebut Juga Limiter Atau Slicer." },
    { "en": "Apa Itu Penyearah Setengah Gelombang?", "id": "Hanya Melewatkan Setengah Siklus AC." },
    { "en": "Apa Itu Penyearah Gelombang Penuh?", "id": "Melewatkan Dan Membalik Setengah Siklus." },
    { "en": "Apa Itu Penyearah Jembatan (Bridge Rectifier)?", "id": "Menggunakan Empat Dioda Untuk Penyearahan." },
    { "en": "Apa Itu Kapasitor Penghalus (Smoothing Capacitor)?", "id": "Mengurangi Riak (Ripple) Tegangan DC." },
    { "en": "Apa Itu Riak Tegangan (Voltage Ripple)?", "id": "Variasi AC Kecil Pada Output." },
    { "en": "Apa Itu Regulator Tegangan?", "id": "Menjaga Tegangan Output Tetap Konstan." },
    { "en": "Apa Itu Regulator Linear?", "id": "Menggunakan Transistor Di Daerah Linear." },
    { "en": "Apa Kerugian Utama Regulator Linear?", "id": "Efisiensi Rendah Karena Disipasi Panas." },
    { "en": "Apa Itu Regulator Switching?", "id": "Menggunakan Transistor Sebagai Saklar Cepat." },
    { "en": "Apa Keuntungan Utama Regulator Switching?", "id": "Efisiensi Yang Sangat Tinggi." },
    { "en": "Apa Itu Regulator Low-Dropout (LDO)?", "id": "Regulator Linear Dengan Tegangan Jatuh." },
    { "en": "Apa Itu Sistem Tertanam (Embedded System)?", "id": "Sistem Komputer Khusus Dalam Perangkat." },
    { "en": "Apa Itu Mikrokontroler (Microcontroller)?", "id": "Cip Mengandung CPU, Memori, Dan." },
    { "en": "Apa Itu Register Dalam CPU?", "id": "Lokasi Penyimpanan Internal Berkecepatan Tinggi." },
    { "en": "Apa Itu Unit Logika Aritmatika (ALU)?", "id": "Melakukan Operasi Aritmatika Dan Logika." },
    { "en": "Apa Itu Memori Akses Acak (RAM)?", "id": "Memori Volatile Untuk Data Sementara." },
    { "en": "Apa Itu Memori Hanya Baca (ROM)?", "id": "Memori Non-Volatile Untuk Menyimpan Firmware." },
    { "en": "Apa Itu Antarmuka Komunikasi Serial?", "id": "Contohnya Adalah UART, SPI, I2C." },
    { "en": "Apa Itu Antarmuka Komunikasi Paralel?", "id": "Mengirimkan Beberapa Bit Data Sekaligus." },
    { "en": "Apa Itu Pengatur Waktu (Timer) Mikrokontroler?", "id": "Menghitung Interval Waktu Atau Membangkitkan." },
    { "en": "Apa Itu Interupsi (Interrupt)?", "id": "Sinyal Yang Menghentikan Proses Utama." },
    { "en": "Apa Itu Direct Memory Access (DMA)?", "id": "Transfer Data Langsung Tanpa Melibatkan." },
    { "en": "Apa Itu Watchdog Timer (WDT)?", "id": "Merestart Sistem Jika Terjadi Hang." },
    { "en": "Apa Itu Pemrograman In-Circuit?", "id": "Memprogram Perangkat Saat Terpasang Rangkaian." },
    { "en": "Apa Itu Debugger?", "id": "Alat Membantu Menemukan Kesalahan Program." },
    { "en": "Apa Itu Sistem Operasi Real-Time (RTOS)?", "id": "Sistem Operasi Dengan Batas Waktu." },
    { "en": "Apa Itu Penjadwalan (Scheduling) Dalam RTOS?", "id": "Proses Mengatur Eksekusi Tugas-Tugas." },
    { "en": "Apa Itu Mutex (Mutual Exclusion)?", "id": "Mekanisme Sinkronisasi Mencegah Akses Bersamaan." },
    { "en": "Apa Itu Semaphore?", "id": "Variabel Untuk Mengontrol Akses Sumber." },
    { "en": "Apa Itu Bus I2C?", "id": "Bus Komunikasi Dua Kawat Sinkron." },
    { "en": "Apa Itu Bus SPI?", "id": "Bus Komunikasi Empat Kawat Sinkron." },
    { "en": "Apa Itu Bus CAN?", "id": "Bus Komunikasi Kuat Untuk Otomotif." },
    { "en": "Apa Itu Ethernet?", "id": "Standar Teknologi Jaringan Komputer Kabel." },
    { "en": "Apa Itu Wi-Fi?", "id": "Teknologi Jaringan Nirkabel Lokal." },
    { "en": "Apa Itu Bluetooth?", "id": "Standar Komunikasi Nirkabel Jarak Pendek." },
    { "en": "Apa Itu Zigbee?", "id": "Protokol Jaringan Nirkabel Daya Rendah." },
    { "en": "Apa Itu RFID (Radio-Frequency Identification)?", "id": "Menggunakan Gelombang Radio Mengidentifikasi Objek." },
    { "en": "Apa Itu Near-Field Communication (NFC)?", "id": "Komunikasi Jarak Sangat Dekat." },
    { "en": "Apa Itu Global Positioning System (GPS)?", "id": "Sistem Navigasi Berbasis Satelit." },
    { "en": "Apa Itu Akselerometer?", "id": "Sensor Yang Mengukur Percepatan." },
    { "en": "Apa Itu Giroskop?", "id": "Sensor Yang Mengukur Orientasi Kecepatan." },
    { "en": "Apa Itu Magnetometer?", "id": "Sensor Yang Mengukur Medan Magnet." },
    { "en": "Apa Itu Inertial Measurement Unit (IMU)?", "id": "Menggabungkan Akselerometer, Giroskop, Dan Magnetometer." },
    { "en": "Apa Itu Sensor Tekanan?", "id": "Mengukur Tekanan Gas Atau Cairan." },
    { "en": "Apa Itu Sensor Kelembaban?", "id": "Mengukur Kadar Uap Air Udara." },
    { "en": "Apa Itu Termistor?", "id": "Resistor Yang Nilainya Berubah Suhu." },
    { "en": "Apa Itu Resistance Temperature Detector (RTD)?", "id": "Sensor Suhu Berbasis Resistansi Logam." },
    { "en": "Apa Itu Strain Gauge?", "id": "Sensor Mengukur Regangan Mekanis Objek." },
    { "en": "Apa Itu Load Cell?", "id": "Sensor Untuk Mengukur Gaya Berat." },
    { "en": "Apa Itu Aktuator?", "id": "Komponen Yang Menggerakkan Mekanisme." },
    { "en": "Apa Itu Motor DC?", "id": "Motor Listrik Menggunakan Arus Searah." },
    { "en": "Apa Itu Motor Stepper?", "id": "Motor Yang Bergerak Dalam Langkah." },
    { "en": "Apa Itu Motor Servo?", "id": "Motor Dengan Sistem Umpan Balik." },
    { "en": "Apa Itu Solenoid?", "id": "Aktuator Elektromagnetik Menghasilkan Gerakan Linear." },
    { "en": "Apa Itu Relay?", "id": "Saklar Elektromekanis Dikendalikan Secara Listrik." },
    { "en": "Apa Itu Solid State Relay (SSR)?", "id": "Relay Menggunakan Komponen Semikonduktor." },
    { "en": "Apa Itu Optik Terpadu (Integrated Optics)?", "id": "Membuat Komponen Optik Pada Substrat." },
    { "en": "Apa Itu Pandu Gelombang Optik (Waveguide)?", "id": "Struktur Yang Memandu Perambatan Cahaya." },
    { "en": "Apa Itu Metode Pertumbuhan Czochralski?", "id": "Proses Penarikan Kristal Dari Lelehan." },
    { "en": "Apa Itu Ingot Silikon?", "id": "Kristal Silikon Tunggal Berbentuk Silinder." },
    { "en": "Apa Itu Orientasi Kristal Wafer?", "id": "Arah Bidang Atom Dalam Kristal." },
    { "en": "Orientasi Apa Yang Umum Untuk CMOS?", "id": "Orientasi Kristal Miller Indeks <100>." },
    { "en": "Apa Itu Cacat Dislokasi (Dislocation)?", "id": "Ketidaksempurnaan Garis Dalam Kisi Kristal." },
    { "en": "Apa Itu Cacat Tumpukan (Stacking Fault)?", "id": "Kesalahan Urutan Penumpukan Bidang Atom." },
    { "en": "Apa Itu Kapasitansi Kuantum?", "id": "Kapasitansi Akibat Kepadatan Keadaan Elektronik." },
    { "en": "Apa Itu Konduktansi Balistik?", "id": "Konduktansi Terkuantisasi Tanpa Hamburan." },
    { "en": "Apa Itu Stabilisasi Chopper (Chopper Stabilization)?", "id": "Teknik Mengurangi Offset Penguat." },
    { "en": "Bagaimana Stabilisasi Chopper Bekerja?", "id": "Memodulasi Sinyal Ke Frekuensi Tinggi." },
    { "en": "Apa Itu Pencocokan Elemen Dinamis (DEM)?", "id": "Teknik Mengurangi Kesalahan Pencocokan Komponen." },
    { "en": "Apa Aplikasi Utama Dari DEM?", "id": "Dalam Konverter Data Resolusi Tinggi." },
    { "en": "Apa Itu Koneksi Kelvin?", "id": "Metode Penginderaan Empat Titik." },
    { "en": "Mengapa Koneksi Kelvin Penting Untuk Driver?", "id": "Mengurangi Efek Induktansi Source Parasitik." },
    { "en": "Apa Itu Ketahanan (Ruggedness) MOSFET?", "id": "Kemampuan Bertahan Di Luar SOA." },
    { "en": "Apa Itu Efek Spirito?", "id": "Instabilitas Termal Pada Super Junction." },
    { "en": "Apa Itu System-in-Package (SiP)?", "id": "Beberapa Cip Dirakit Dalam Satu." },
    { "en": "Apa Perbedaan SiP Dan SoC?", "id": "SoC Mengintegrasikan Fungsi Dalam Satu." },
    { "en": "Apa Itu Integrasi IC Tiga Dimensi?", "id": "Menumpuk Beberapa Cip Secara Vertikal." },
    { "en": "Apa Itu Through-Silicon Via (TSV)?", "id": "Koneksi Listrik Vertikal Melalui Wafer." },
    { "en": "Apa Itu Negative-Capacitance FET (NCFET)?", "id": "FET Menggunakan Material Feroelektrik." },
    { "en": "Apa Keuntungan Potensial Dari NCFET?", "id": "Kemiringan Sub-Ambang Di Bawah 60mV/dec." },
    { "en": "Siapa Penemu Pertama Kali MOSFET?", "id": "Mohamed Atalla Dan Dawon Kahng." },
    { "en": "Kapan MOSFET Pertama Kali Didemonstrasikan?", "id": "Pada Tahun 1960 Di Bell." },
    { "en": "Apa Itu Hukum Kedua Moore?", "id": "Biaya Pabrik Semikonduktor Berlipat Ganda." },
    { "en": "Apa Itu Penganalisis Jaringan Vektor (VNA)?", "id": "Mengukur Parameter-S Perangkat Frekuensi Tinggi." },
    { "en": "Apa Itu Penganalisis Spektrum (Spectrum Analyzer)?", "id": "Mengukur Kekuatan Sinyal Versus Frekuensi." },
    { "en": "Apa Itu Meter LCR?", "id": "Mengukur Induktansi, Kapasitansi, Dan Resistansi." },
    { "en": "Apa Itu Kurva Gummel?", "id": "Plot Arus Kolektor Dan Basis." },
    { "en": "Apa Itu Plot Gummel-Poon?", "id": "Model Transistor Bipolar Yang Disempurnakan." },
    { "en": "Apa Itu Doping Saturasi Diri (Self-Saturating)?", "id": "Efek Yang Membatasi Konsentrasi Dopant." },
    { "en": "Apa Itu Difusi Tergantung Konsentrasi?", "id": "Koefisien Difusi Berubah Dengan Konsentrasi." },
    { "en": "Apa Itu Segregasi Pengotor (Impurity Segregation)?", "id": "Kecenderungan Pengotor Terkumpul Di Antarmuka." },
    { "en": "Apa Itu Efek Emitter-Push?", "id": "Peningkatan Difusi Basis Akibat Emitter." },
    { "en": "Apa Itu Model Hidrodinamik?", "id": "Model Transport Pembawa Termasuk Energi." },
    { "en": "Apa Itu Solusi Persamaan Poisson?", "id": "Menghitung Potensial Listrik Dari Distribusi." },
    { "en": "Apa Itu Persamaan Kontinuitas Arus?", "id": "Menjelaskan Konservasi Muatan Listrik." },
    { "en": "Apa Itu Kondisi Batas Dirichlet?", "id": "Menetapkan Nilai Variabel Di Batas." },
    { "en": "Apa Itu Kondisi Batas Neumann?", "id": "Menetapkan Turunan Variabel Di Batas." },
    { "en": "Apa Itu Metode Elemen Hingga (FEM)?", "id": "Metode Numerik Menyelesaikan Persamaan Diferensial." },
    { "en": "Apa Itu Metode Volume Hingga (FVM)?", "id": "Metode Numerik Lainnya Untuk Persamaan." },
    { "en": "Apa Itu Jala (Mesh) Dalam Simulasi?", "id": "Diskritisasi Domain Geometri Menjadi Elemen." },
    { "en": "Apa Itu Penyempurnaan Jala (Mesh Refinement)?", "id": "Meningkatkan Resolusi Jala Di Area." },
    { "en": "Apa Itu Fisika Benda Padat?", "id": "Studi Sifat Fisik Material Padat." },
    { "en": "Apa Itu Kisi Bravais?", "id": "Susunan Titik Periodik Dalam Ruang." },
    { "en": "Apa Itu Sel Satuan (Unit Cell)?", "id": "Blok Bangunan Terkecil Dari Kristal." },
    { "en": "Apa Itu Ruang Timbal Balik (Reciprocal Space)?", "id": "Domain Fourier Dari Kisi Kristal." },
    { "en": "Apa Itu Zona Brillouin?", "id": "Sel Satuan Primitif Di Ruang." },
    { "en": "Apa Itu Teorema Bloch?", "id": "Menjelaskan Fungsi Gelombang Elektron Kristal." },
    { "en": "Apa Itu Massa Efektif Elektron?", "id": "Massa Semu Elektron Dalam Kristal." },
    { "en": "Apa Itu Statistik Fermi-Dirac?", "id": "Menjelaskan Distribusi Energi Elektron Fermion." },
    { "en": "Apa Itu Statistik Bose-Einstein?", "id": "Menjelaskan Distribusi Energi Partikel Boson." },
    { "en": "Apa Itu Fermion Dan Boson?", "id": "Dua Kelas Fundamental Partikel Kuantum." },
    { "en": "Apa Itu Prinsip Pengecualian Pauli?", "id": "Dua Fermion Identik Tidak Bisa." },
    { "en": "Apa Itu Pasangan Cooper?", "id": "Pasangan Elektron Yang Menyebabkan Superkonduktivitas." },
    { "en": "Apa Itu Efek Meissner?", "id": "Pengusiran Medan Magnet Dari Superkonduktor." },
    { "en": "Apa Itu SQUID (Superconducting Quantum Interference Device)?", "id": "Sensor Medan Magnet Sangat Sensitif." },
    { "en": "Apa Itu Transistor Elektron Tunggal (SET)?", "id": "Transistor Mengontrol Aliran Elektron Tunggal." },
    { "en": "Apa Itu Blokade Coulomb?", "id": "Penekanan Aliran Arus Akibat Muatan." },
    { "en": "Apa Itu Pulau Coulomb?", "id": "Struktur Konduktif Kecil Dalam SET." },
    { "en": "Apa Itu Resistansi Kontak Kuantum?", "id": "Resistansi Fundamental Sebesar h/2e^2." },
    { "en": "Apa Itu Amplifier Terkunci Fasa (Lock-In)?", "id": "Instrumen Mengukur Sinyal AC Kecil." },
    { "en": "Apa Prinsip Kerja Lock-In Amplifier?", "id": "Menggunakan Deteksi Sinkron Atau Homodyne." },
    { "en": "Apa Itu Sumber Arus Howland?", "id": "Sirkuit Sumber Arus Terkendali Tegangan." },
    { "en": "Apa Itu Konverter Tegangan-ke-Frekuensi (VFC)?", "id": "Menghasilkan Frekuensi Proporsional Tegangan Input." },
    { "en": "Apa Itu Konverter Frekuensi-ke-Tegangan (FVC)?", "id": "Menghasilkan Tegangan Proporsional Frekuensi Input." },
    { "en": "Apa Itu Detektor Puncak (Peak Detector)?", "id": "Sirkuit Menangkap Dan Menahan Nilai." },
    { "en": "Apa Itu Atenuator?", "id": "Rangkaian Untuk Mengurangi Amplitudo Sinyal." },
    { "en": "Apa Itu Desibel (dB)?", "id": "Satuan Logaritmik Untuk Rasio Daya." },
    { "en": "Apa Itu dBm?", "id": "Daya Dinyatakan Dalam Desibel Relatif." },
    { "en": "Apa Itu Kebisingan Putih (White Noise)?", "id": "Derau Dengan Kepadatan Spektral Datar." },
    { "en": "Apa Itu Kebisingan Merah Jambu (Pink Noise)?", "id": "Kepadatan Spektral Berkurang 3dB Per." },
    { "en": "Apa Itu Kebisingan Coklat (Brownian Noise)?", "id": "Kepadatan Spektral Berkurang 6dB Per." },
    { "en": "Apa Itu Filter Anti-Aliasing?", "id": "Filter Lolos-Rendah Sebelum Proses Sampling." },
    { "en": "Apa Itu Teorema Sampling Nyquist-Shannon?", "id": "Frekuensi Sampling Harus Dua Kali." },
    { "en": "Apa Itu Aliasing?", "id": "Frekuensi Tinggi Muncul Sebagai Rendah." },
    { "en": "Apa Itu Kuantisasi Dalam ADC?", "id": "Proses Memetakan Nilai Kontinu Ke." },
    { "en": "Apa Itu Kesalahan Kuantisasi?", "id": "Perbedaan Antara Sinyal Asli Dan." },
    { "en": "Apa Itu Jumlah Bit Efektif (ENOB)?", "id": "Ukuran Kinerja Dinamis ADC Nyata." },
    { "en": "Apa Itu Sinyal-ke-Derau dan Distorsi (SINAD)?", "id": "Rasio Daya Sinyal Total Derau." },
    { "en": "Apa Itu Rentang Dinamis Bebas Spurious?", "id": "Rasio Sinyal Terhadap Harmonik Terbesar." },
    { "en": "Apa Itu ADC Tipe Flash?", "id": "ADC Paralel Berkecepatan Sangat Tinggi." },
    { "en": "Apa Itu ADC Tipe SAR?", "id": "Successive Approximation Register ADC." },
    { "en": "Apa Itu ADC Tipe Delta-Sigma?", "id": "ADC Resolusi Sangat Tinggi." },
    { "en": "Apa Itu ADC Tipe Pipa (Pipelined)?", "id": "ADC Kecepatan Tinggi Dengan Laten." },
    { "en": "Apa Itu DAC R-2R Ladder?", "id": "DAC Menggunakan Jaringan Resistor Presisi." },
    { "en": "Apa Itu DAC String?", "id": "DAC Menggunakan Rantai Resistor Pembagi." },
    { "en": "Apa Itu Glitch Pada DAC?", "id": "Lonjakan Energi Sesaat Saat Transisi." },
    { "en": "Apa Itu Monotonisitas DAC?", "id": "Output Selalu Meningkat Dengan Input." },
    { "en": "Apa Itu Linearitas Diferensial (DNL)?", "id": "Ukuran Kesalahan Antara Langkah-Langkah Berurutan." },
    { "en": "Apa Itu Linearitas Integral (INL)?", "id": "Ukuran Penyimpangan Dari Garis Lurus." },
    { "en": "Apa Itu Termometer Coding Dalam DAC?", "id": "Representasi Input Untuk Mengurangi Glitch." },
    { "en": "Apa Itu Penguat Isolasi?", "id": "Penguat Dengan Penghalang Isolasi Galvanik." },
    { "en": "Apa Itu Efek Termoakustik?", "id": "Produksi Gelombang Suara Dari Panas." },
    { "en": "Apa Itu Transistor Kontak Titik?", "id": "Jenis Transistor Pertama Yang Diciptakan." },
    { "en": "Siapa Penemu Transistor Kontak Titik?", "id": "John Bardeen Dan Walter Brattain." },
    { "en": "Apa Itu Transistor Sambungan Tumbuh?", "id": "Jenis Awal Transistor Bipolar Junction." },
    { "en": "Apa Itu Material TMD?", "id": "Transition Metal Dichalcogenides (Contoh: MoS2)." },
    { "en": "Apa Keuntungan FET Berbasis TMD?", "id": "Memiliki Celah Pita Langsung (Direct)." },
    { "en": "Apa Itu Perovskit Dalam Elektronik?", "id": "Material Untuk Sel Surya Efisiensi." },
    { "en": "Apa Itu Konverter Kapasitansi-ke-Digital (CDC)?", "id": "Mengukur Kapasitansi Dan Mengubahnya Digital." },
    { "en": "Apa Itu Elektronik Kriogenik?", "id": "Elektronik Yang Beroperasi Suhu Ekstrem." },
    { "en": "Apa Fungsi Datar Wafer (Wafer Flat)?", "id": "Penanda Orientasi Kristal Pada Wafer." },
    { "en": "Apa Itu Kelas Ruang Bersih?", "id": "Standar Jumlah Partikel Di Udara." },
    { "en": "Apa Itu Elipsometri Spektroskopik?", "id": "Mengukur Sifat Optik Pada Berbagai." },
    { "en": "Apa Itu Binning Model SPICE?", "id": "Model Berbeda Untuk Variasi Proses." },
    { "en": "Apa Itu Penundaan Jalur (Path Delay)?", "id": "Total Waktu Sinyal Melintasi Jalur." },
    { "en": "Apa Itu Desain Untuk Hasil (DFY)?", "id": "Mendesain Untuk Memaksimalkan Hasil Produksi." },
    { "en": "Apa Itu Standar AEC-Q101?", "id": "Standar Kualifikasi Komponen Otomotif Diskrit." },
    { "en": "Apa Itu Pengerasan Radiasi Dengan Desain?", "id": "Teknik Layout Membuat Sirkuit Tahan." },
    { "en": "Apa Itu Efek Aharonov-Bohm?", "id": "Fenomena Kuantum Elektron Dipengaruhi Medan." },
    { "en": "Apa Itu Osilasi Bloch?", "id": "Osilasi Elektron Dalam Kisi Periodik." },
    { "en": "Apa Itu Kristal Wigner?", "id": "Fasa Padat Elektronik Pada Kepadatan." },
    { "en": "Apa Itu Kuantisasi Landau?", "id": "Kuantisasi Orbit Siklotron Dalam Medan." },
    { "en": "Apa Itu Kaca Spin (Spin Glass)?", "id": "Material Magnetik Dengan Gangguan Dan." },
    { "en": "Apa Itu Efek Kondo?", "id": "Hamburan Elektron Oleh Pengotor Magnetik." },
    { "en": "Apa Itu Cairan Luttinger?", "id": "Model Teoritis Interaksi Elektron Satu." },
    { "en": "Apa Itu Polaron?", "id": "Kuasi-Partikel Dari Elektron Dan Distorsi." },
    { "en": "Apa Itu Eksiton?", "id": "Keadaan Terikat Elektron Dan Lubang." },
    { "en": "Apa Itu Plasmon?", "id": "Kuantum Osilasi Plasma Elektron." },
    { "en": "Apa Itu Magnon?", "id": "Kuantum Eksitasi Gelombang Spin." },
    { "en": "Apa Itu Resistivitas Van der Pauw?", "id": "Metode Mengukur Resistivitas Sampel Tipis." },
    { "en": "Apa Itu Pengukuran Empat Titik Kollinear?", "id": "Metode Lain Mengukur Resistivitas." },
    { "en": "Apa Itu Efek Peltier Anisotropik?", "id": "Efek Peltier Bergantung Arah Kristal." },
    { "en": "Apa Itu Sel Bahan Bakar (Fuel Cell)?", "id": "Mengubah Energi Kimia Menjadi Listrik." },
    { "en": "Apa Itu Superkapasitor Atau Ultrakapasitor?", "id": "Kapasitor Dengan Kepadatan Energi Tinggi." },
    { "en": "Apa Itu Kapasitansi Lapisan Ganda Listrik?", "id": "Mekanisme Penyimpanan Muatan Superkapasitor." },
    { "en": "Apa Itu Pseudokapasitansi?", "id": "Penyimpanan Muatan Melalui Reaksi Redoks." },
    { "en": "Apa Itu Siklus Voltametri?", "id": "Teknik Elektrokimia Mengkarakterisasi Material." },
    { "en": "Apa Itu Spektroskopi Impedansi Elektrokimia (EIS)?", "id": "Mengukur Respons Impedansi Sistem." },
    { "en": "Apa Itu Plot Nyquist?", "id": "Grafik Bagian Imajiner Versus Riil." },
    { "en": "Apa Itu Plot Bode?", "id": "Grafik Magnitude Dan Fasa Versus." },
    { "en": "Apa Itu Koherensi Spasial?", "id": "Korelasi Fasa Gelombang Di Ruang." },
    { "en": "Apa Itu Koherensi Temporal?", "id": "Korelasi Fasa Gelombang Di Waktu." },
    { "en": "Apa Itu Hukum Difraksi Bragg?", "id": "Menjelaskan Pantulan Sinar-X Oleh Kristal." },
    { "en": "Apa Itu Mikroskop Terowongan Pemindaian (STM)?", "id": "Menggambarkan Permukaan Pada Skala Atom." },
    { "en": "Apa Prinsip Kerja STM?", "id": "Mengukur Arus Terowongan Kuantum." },
    { "en": "Apa Itu Epitaksi Fasa Uap Logam-Organik?", "id": "Teknik Penumbuhan Kristal Menggunakan Prekursor." },
    { "en": "Apa Kepanjangan MOCVD?", "id": "Metal-Organic Chemical Vapor Deposition." },
    { "en": "Apa Itu Wafer Reklaim (Reclaimed Wafer)?", "id": "Wafer Bekas Yang Diproses Ulang." },
    { "en": "Apa Itu Dopant Amfoterik?", "id": "Dopant Bertindak Donor Atau Akseptor." },
    { "en": "Apa Contoh Dopant Amfoterik?", "id": "Silikon Dalam Galium Arsenida (GaAs)." },
    { "en": "Apa Itu Semikonduktor Celah Pita Tak-Langsung?", "id": "Minimum Pita Konduksi Tidak Sejajar." },
    { "en": "Apa Akibat Celah Pita Tak-Langsung?", "id": "Efisiensi Emisi Cahaya Sangat Rendah." },
    { "en": "Apa Itu Rekombinasi Auger?", "id": "Energi Rekombinasi Diberikan Elektron Ketiga." },
    { "en": "Apa Itu Rekombinasi Shockley-Read-Hall (SRH)?", "id": "Rekombinasi Melalui Cacat Dalam Celah." },
    { "en": "Apa Itu Level Perangkap (Trap Level)?", "id": "Tingkat Energi Dalam Celah Pita." },
    { "en": "Apa Itu Pusat Rekombinasi?", "id": "Cacat Yang Memfasilitasi Proses Rekombinasi." },
    { "en": "Apa Itu Waktu Tunda Pengumpulan Muatan?", "id": "Waktu Diperlukan Membersihkan Muatan." },
    { "en": "Apa Itu Efek Gunn?", "id": "Terbentuknya Osilasi Arus Frekuensi Tinggi." },
    { "en": "Di Material Apa Efek Gunn Terjadi?", "id": "Pada Material Seperti Galium Arsenida." },
    { "en": "Apa Itu Dioda Gunn?", "id": "Osilator Gelombang Mikro Berbasis Efek." },
    { "en": "Apa Itu Dioda IMPATT?", "id": "Dioda Pembangkit Gelombang Mikro Lainnya." },
    { "en": "Apa Itu Dioda TRAPATT?", "id": "Dioda Gelombang Mikro Daya Tinggi." },
    { "en": "Apa Itu Dioda PIN?", "id": "Dioda Dengan Lapisan Intrinsik Lebar." },
    { "en": "Apa Aplikasi Dioda PIN?", "id": "Sebagai Saklar RF Dan Fotodetektor." },
    { "en": "Apa Itu Step Recovery Diode?", "id": "Dioda Untuk Aplikasi Pengganda Frekuensi." },
    { "en": "Apa Itu Efek Akusto-Optik?", "id": "Interaksi Antara Gelombang Suara Cahaya." },
    { "en": "Apa Itu Modulator Akusto-Optik?", "id": "Mengontrol Sinar Laser Menggunakan Suara." },
    { "en": "Apa Itu Efek Elektro-Optik?", "id": "Perubahan Sifat Optik Akibat Medan." },
    { "en": "Apa Itu Sel Pockels?", "id": "Modulator Elektro-Optik Menggunakan Efek Pockels." },
    { "en": "Apa Itu Sel Kerr?", "id": "Modulator Elektro-Optik Menggunakan Efek Kerr." },
    { "en": "Apa Itu Efek Faraday?", "id": "Rotasi Polarisasi Cahaya Medan Magnet." },
    { "en": "Apa Itu Isolator Faraday?", "id": "Komponen Optik Melewatkan Cahaya Satu." },
    { "en": "Apa Itu Efek Fotorefraktif?", "id": "Perubahan Indeks Bias Akibat Cahaya." },
    { "en": "Apa Itu Holografi?", "id": "Teknik Merekam Dan Merekonstruksi Gelombang." },
    { "en": "Apa Itu Metamaterial?", "id": "Material Buatan Dengan Sifat Unik." },
    { "en": "Apa Contoh Sifat Metamaterial?", "id": "Indeks Bias Negatif." },
    { "en": "Apa Itu Jubah Gaib (Invisibility Cloak)?", "id": "Aplikasi Potensial Dari Metamaterial." },
    { "en": "Apa Itu Fotonik Kristal?", "id": "Struktur Periodik Yang Mengontrol Cahaya." },
    { "en": "Apa Itu Efek Casimir?", "id": "Gaya Tarik Antara Objek Dekat." },
    { "en": "Apa Itu Kekosongan Kuantum?", "id": "Keadaan Energi Terendah Fluktuasi Kuantum." },
    { "en": "Apa Itu Energi Titik Nol?", "id": "Energi Sisa Pada Suhu Nol." },
    { "en": "Apa Itu Radiasi Hawking?", "id": "Radiasi Termal Dari Lubang Hitam." },
    { "en": "Apa Itu Prinsip Ketidakpastian Heisenberg?", "id": "Batasan Fundamental Akurasi Pengukuran Kuantum." },
    { "en": "Apa Itu Keterikatan Kuantum (Entanglement)?", "id": "Korelasi Aneh Antara Partikel Kuantum." },
    { "en": "Apa Itu Teleportasi Kuantum?", "id": "Transfer Keadaan Kuantum Jarak Jauh." },
    { "en": "Apa Itu Algoritma Shor?", "id": "Algoritma Kuantum Untuk Faktorisasi Prima." },
    { "en": "Apa Itu Algoritma Grover?", "id": "Algoritma Kuantum Untuk Pencarian Database." },
    { "en": "Apa Itu Kriptografi Kuantum?", "id": "Menggunakan Prinsip Kuantum Keamanan Komunikasi." },
    { "en": "Apa Itu Distribusi Kunci Kuantum (QKD)?", "id": "Metode Berbagi Kunci Enkripsi Aman." },
    { "en": "Apa Itu Hukum Wiedemann-Franz?", "id": "Menghubungkan Konduktivitas Listrik Termal Logam." },
    { "en": "Apa Itu Angka Lorentz?", "id": "Konstanta Dalam Hukum Wiedemann-Franz." },
    { "en": "Apa Itu Persamaan Boltzmann Transport?", "id": "Mendeskripsikan Perilaku Statistik Sistem." },
    { "en": "Apa Itu Waktu Relaksasi Momentum?", "id": "Waktu Rata-Rata Antara Peristiwa Hamburan." },
    { "en": "Apa Itu Jalur Bebas Rata-Rata?", "id": "Jarak Rata-Rata Partikel Antar Hamburan." },
    { "en": "Apa Itu Permukaan Fermi?", "id": "Permukaan Energi Konstan Di Ruang." },
    { "en": "Apa Itu Teori Pita Energi?", "id": "Menjelaskan Perilaku Elektron Dalam Padatan." },
    { "en": "Apa Itu Model Elektron Hampir Bebas?", "id": "Model Sederhana Struktur Pita Elektronik." },
    { "en": "Apa Itu Model Ikatan Kuat?", "id": "Model Lain Struktur Pita Elektronik." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
