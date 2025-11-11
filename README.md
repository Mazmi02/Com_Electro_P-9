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


  {
    "en": "Apa Itu Teorema Millman?",
    "id": "Menyederhanakan Sumber Paralel."
  },
  {
    "en": "Apa Itu Teorema Tellegen?",
    "id": "Total Daya Sesaat Rangkaian Adalah Nol."
  },
  {
    "en": "Apa Itu Teorema Resiprositas (Reciprocity)?",
    "id": "Rasio Respons Eksitasi Tetap."
  },
  {
    "en": "Apa Syarat Rangkaian Linear?",
    "id": "Memenuhi Superposisi Dan Homogenitas."
  },
  {
    "en": "Apa Prinsip Homogenitas?",
    "id": "Output Sebanding Skala Input."
  },
  {
    "en": "Apa Prinsip Dualitas Rangkaian?",
    "id": "Hubungan Timbal Balik Konsep Rangkaian."
  },
  {
    "en": "Apa Dual Dari Loop (Simpal)?",
    "id": "Simpul (Node)."
  },
  {
    "en": "Apa Dual Dari Rangkaian Seri?",
    "id": "Rangkaian Paralel."
  },
  {
    "en": "Apa Dual Dari Hambatan (Resistance)?",
    "id": "Konduktansi (Conductance)."
  },
  {
    "en": "Apa Dual Dari Kapasitansi (Capacitance)?",
    "id": "Induktansi (Inductance)."
  },
  {
    "en": "Apa Bunyi Hukum Lenz?",
    "id": "Arus Induksi Melawan Perubahan Penyebabnya."
  },
  {
    "en": "Apa Itu Arus Perpindahan (Displacement Current)?",
    "id": "Arus Akibat Perubahan Medan Listrik."
  },
  {
    "en": "Siapa Penemu Arus Perpindahan?",
    "id": "James Clerk Maxwell."
  },
  {
    "en": "Apa Itu Persamaan Kontinuitas (Continuity)?",
    "id": "Hukum Kekekalan Muatan."
  },
  {
    "en": "Apa Itu Mode TEM (Transverse Electro-Magnetic)?",
    "id": "Medan E Dan H Tegak Lurus Arah Rambat."
  },
  {
    "en": "Apa Itu Mode TE (Transverse Electric)?",
    "id": "Medan E Tegak Lurus Arah Rambat."
  },
  {
    "en": "Apa Itu Mode TM (Transverse Magnetic)?",
    "id": "Medan H Tegak Lurus Arah Rambat."
  },
  {
    "en": "Frekuensi Cut-Off Pemandu Gelombang?",
    "id": "Frekuensi Minimum Rambatan Modus."
  },
  {
    "en": "Apa Itu Deteksi Lintasan Nol (ZCD)?",
    "id": "Mendeteksi Sinyal AC Melintasi Nol."
  },
  {
    "en": "Fungsi Deteksi Lintasan Nol (ZCD)?",
    "id": "Sinkronisasi Pemicu (Contoh: TRIAC)."
  },
  {
    "en": "Apa Itu Kontrol Sudut Fasa (Phase Angle)?",
    "id": "Metode Kontrol Daya AC (Dimmer)."
  },
  {
    "en": "Apa Itu Soft Starter (Motor)?",
    "id": "Pengasut Motor (Mengurangi Arus Start)."
  },
  {
    "en": "Apa Itu Pengereman (Braking) Regeneratif?",
    "id": "Motor Menjadi Generator (Kembalikan Daya)."
  },
  {
    "en": "Apa Itu Pengereman (Braking) Dinamis?",
    "id": "Energi Pengereman Dibuang Ke Resistor."
  },
  {
    "en": "Apa Itu Pengereman (Braking) Plugging (Sumbat)?",
    "id": "Membalik Fasa Motor (Pengereman Cepat)."
  },
  {
    "en": "Apa Itu Pemanasan Induksi (Induction Heating)?",
    "id": "Pemanasan Logam Menggunakan Arus Eddy."
  },
  {
    "en": "Apa Itu Shunt (Shunt Resistor) Amperemeter?",
    "id": "Resistor Paralel (Memperbesar Batas Ukur Arus)."
  },
  {
    "en": "Apa Itu Resistor Pengali (Multiplier) Voltmeter?",
    "id": "Resistor Seri (Memperbesar Batas Ukur Tegangan)."
  },
  {
    "en": "Apa Itu Gerakan D'Arsonval?",
    "id": "Prinsip Dasar Meter Analog (PMMC)."
  },
  {
    "en": "Apa Kepanjangan PMMC (Permanent Magnet Moving Coil)?",
    "id": "Permanent Magnet Moving Coil."
  },
  {
    "en": "Apa Itu Elektrodinamometer (Electrodynamometer)?",
    "id": "Prinsip Dasar Wattmeter Analog."
  },
  {
    "en": "Apa Itu Jembatan (Bridge) Wien?",
    "id": "Mengukur Frekuensi (Dasar Osilator)."
  },
  {
    "en": "Apa Itu Jembatan (Bridge) Anderson?",
    "id": "Modifikasi Jembatan Maxwell (Induktansi)."
  },
  {
    "en": "Apa Itu Konverter Arus Ke Tegangan (I-V)?",
    "id": "Penguat Transimpedansi."
  },
  {
    "en": "Apa Itu Konverter Tegangan Ke Arus (V-I)?",
    "id": "Penguat Transkonduktansi."
  },
  {
    "en": "Apa Itu Beban Elektronik (Electronic Load)?",
    "id": "Alat Uji Catu Daya (Beban Variabel)."
  },
  {
    "en": "Apa Itu Kapasitansi Stray (Sasar)?",
    "id": "Kapasitansi Parasitik Tak Diinginkan."
  },
  {
    "en": "Apa Itu Diagram Waktu (Timing Diagram)?",
    "id": "Grafik Visual Sinyal Digital."
  },
  {
    "en": "Apa Itu Glitch (Kutu) Logika?",
    "id": "Pulsa Sinyal Palsu Sesaat."
  },
  {
    "en": "Apa Itu Rangkaian Logika Sinkron?",
    "id": "Operasi Dikontrol Sinyal Clock."
  },
  {
    "en": "Apa Itu Rangkaian Logika Asinkron?",
    "id": "Operasi Berdasar Perubahan Input."
  },
  {
    "en": "Apa Itu Desain Ulang Waktu (Retiming)?",
    "id": "Optimasi Waktu (Pemindahan Register)."
  },
  {
    "en": "Apa Itu Penahan Bus (Bus Holder)?",
    "id": "Menjaga Nilai Logika Bus (Mencegah Float)."
  },
  {
    "en": "Apa Itu Bus Multiplexed (Ter-Multipleks)?",
    "id": "Jalur Bus Berbagi (Alamat Dan Data)."
  },
  {
    "en": "Apa Itu Operasi Atomik (Atomic Operation)?",
    "id": "Operasi Tunggal Tak Terinterupsi."
  },
  {
    "en": "Apa Itu Endian Besar (Big Endian)?",
    "id": "Byte Paling Signifikan Disimpan Dulu."
  },
  {
    "en": "Apa Itu Endian Kecil (Little Endian)?",
    "id": "Byte Paling Tidak Signifikan Disimpan Dulu."
  },
  {
    "en": "Apa Itu Bit Paling Signifikan (MSB)?",
    "id": "Most Significant Bit (Nilai Tertinggi)."
  },
  {
    "en": "Apa Itu Bit Paling Tidak Signifikan (LSB)?",
    "id": "Least Significant Bit (Nilai Terendah)."
  },
  {
    "en": "Apa Itu Word (Kata) Komputasi?",
    "id": "Ukuran Data Alami Prosesor."
  },
  {
    "en": "Apa Itu Register Bendera (Flag Register)?",
    "id": "Menyimpan Status Hasil Operasi ALU."
  },
  {
    "en": "Apa Itu Bendera Nol (Zero Flag) (ZF)?",
    "id": "Hasil Operasi Adalah Nol."
  },
  {
    "en": "Apa Itu Bendera Bawaan (Carry Flag) (CF)?",
    "id": "Operasi Menghasilkan Simpanan (Carry Out)."
  },
  {
    "en": "Apa Itu Bendera Overflow (Overflow Flag) (OF)?",
    "id": "Hasil Melampaui Batas (Bilangan Bertanda)."
  },
  {
    "en": "Apa Itu Bendera Tanda (Sign Flag) (SF)?",
    "id": "Hasil Operasi Negatif (MSB=1)."
  },
  {
    "en": "Apa Itu Koil Penjatuh (Trip Coil)?",
    "id": "Elektromagnet Pemicu Pembukaan CB (Circuit Breaker)."
  },
  {
    "en": "Apa Itu Relai Arus Lebih Sesaat (Instantaneous)?",
    "id": "Trip Instan Tanpa Tunda Waktu."
  },
  {
    "en": "Apa Itu Relai Arus Lebih Tunda Waktu?",
    "id": "Trip Setelah Waktu Tunda Tertentu."
  },
  {
    "en": "Apa Kepanjangan IDMT (Inverse Definite Minimum Time)?",
    "id": "Inverse Definite Minimum Time."
  },
  {
    "en": "Apa Prinsip Kurva IDMT (Inverse Definite Minimum Time)?",
    "id": "Semakin Besar Arus Semakin Cepat Trip."
  },
  {
    "en": "Apa Itu Relai Tegangan Kurang (UVR)?",
    "id": "Bekerja Saat Tegangan Turun Dibawah Batas."
  },
  {
    "en": "Apa Itu Relai Tegangan Lebih (OVR)?",
    "id": "Bekerja Saat Tegangan Naik Diatas Batas."
  },
  {
    "en": "Apa Itu Relai Frekuensi (Frequency Relay)?",
    "id": "Melindungi Generator Dari Deviasi Frekuensi."
  },
  {
    "en": "Apa Itu Relai Daya Balik (Reverse Power)?",
    "id": "Mendeteksi Aliran Daya Terbalik."
  },
  {
    "en": "Apa Itu Pembangkitan Terpusat (Centralized)?",
    "id": "Pembangkit Skala Besar Jauh Dari Beban."
  },
  {
    "en": "Apa Itu Pembangkitan Tersebar (Distributed)?",
    "id": "Pembangkit Skala Kecil Dekat Beban."
  },
  {
    "en": "Apa Itu Jaringan Listrik Otonom (Off-Grid)?",
    "id": "Sistem Terisolasi Tanpa Jaringan Utama."
  },
  {
    "en": "Apa Itu Jaringan Listrik Terhubung (On-Grid)?",
    "id": "Sistem Terhubung Ke Jaringan Utama (PLN)."
  },
  {
    "en": "Apa Itu Jaringan Listrik Hibrida (Hybrid)?",
    "id": "Sistem Gabungan Berbagai Sumber Energi."
  },
  {
    "en": "Apa Itu Kabel Bawah Tanah (Underground Cable)?",
    "id": "Instalasi Kabel Di Bawah Permukaan Tanah."
  },
  {
    "en": "Apa Itu Kabel Bawah Laut (Submarine Cable)?",
    "id": "Instalasi Kabel Di Dasar Laut."
  },
  {
    "en": "Apa Itu Pelindung (Armour) Kabel?",
    "id": "Lapisan Logam Pelindung Mekanis."
  },
  {
    "en": "Apa Itu Selubung (Sheath) Kabel?",
    "id": "Lapisan Pelindung Luar (Isolasi Cuaca)."
  },
  {
    "en": "Apa Itu Sambungan Kabel (Cable Jointing)?",
    "id": "Proses Penyambungan Dua Kabel."
  },
  {
    "en": "Apa Itu Terminasi (Termination) Kabel?",
    "id": "Persiapan Ujung Kabel Untuk Koneksi."
  },
  {
    "en": "Apa Itu Kelenjar (Gland) Kabel?",
    "id": "Alat Penyambung Kabel Ke Panel Box."
  },
  {
    "en": "Apa Itu Baki (Tray) Kabel?",
    "id": "Struktur Penopang Jalur Instalasi Kabel."
  },
  {
    "en": "Apa Itu Tangga (Ladder) Kabel?",
    "id": "Baki Kabel Bentuk Tangga (Beban Berat)."
  },
  {
    "en": "Apa Itu Saluran (Duct) Kabel?",
    "id": "Pipa Pelindung Kabel (Konduit)."
  },
  {
    "en": "Apa Itu Ampacity (KHA - Kuat Hantar Arus)?",
    "id": "Kapasitas Arus Maksimum Konduktor."
  },
  {
    "en": "Apa Faktor Penentu Ampacity (KHA)?",
    "id": "Ukuran, Isolasi, Suhu, Cara Pemasangan."
  },
  {
    "en": "Apa Itu Kode IP (Ingress Protection)?",
    "id": "Rating Perlindungan Cangkang (Debu Air)."
  },
  {
    "en": "Arti Digit Pertama Kode IP?",
    "id": "Perlindungan Benda Padat (Debu)."
  },
  {
    "en": "Arti Digit Kedua Kode IP?",
    "id": "Perlindungan Benda Cair (Air)."
  },
  {
    "en": "Apa Arti IP65?",
    "id": "Tahan Debu Total, Tahan Semprotan Air."
  },
  {
    "en": "Apa Arti IP68?",
    "id": "Tahan Debu Total, Tahan Terendam Air."
  },
  {
    "en": "Apa Itu Penguat Umpan Balik Arus (CFA)?",
    "id": "Op-Amp Kecepatan Sangat Tinggi."
  },
  {
    "en": "Apa Itu Penguat Umpan Balik Tegangan (VFA)?",
    "id": "Op-Amp Tradisional (Umum)."
  },
  {
    "en": "Apa Itu Tegangan Rel-Ke-Rel (Rail-to-Rail)?",
    "id": "Op-Amp Output Mencapai Tegangan Catu Daya."
  },
  {
    "en": "Apa Itu Op-Amp Presisi (Precision)?",
    "id": "Op-Amp Tegangan Offset Sangat Rendah."
  },
  {
    "en": "Apa Itu Resistor Shunt (Arus)?",
    "id": "Resistor Nilai Sangat Rendah (Ukur Arus)."
  },
  {
    "en": "Apa Itu Sensor Arus Efek Hall?",
    "id": "Sensor Arus Non-Kontak (Terisolasi)."
  },
  {
    "en": "Apa Itu Penguat Indera Arus (Current Sense)?",
    "id": "Penguat Diferensial Pengukur Arus Shunt."
  },
  {
    "en": "Apa Itu Penginderaan Sisi Tinggi (High-Side)?",
    "id": "Mengukur Arus Antara Catu Daya Beban."
  },
  {
    "en": "Apa Itu Penginderaan Sisi Rendah (Low-Side)?",
    "id": "Mengukur Arus Antara Beban Ground."
  },
  {
    "en": "Keuntungan Penginderaan Sisi Tinggi?",
    "id": "Dapat Mendeteksi Hubung Singkat Beban."
  },
  {
    "en": "Keuntungan Penginderaan Sisi Rendah?",
    "id": "Rangkaian Penguat Lebih Sederhana."
  },
  {
    "en": "Apa Itu File Gerber?",
    "id": "Format File Standar Manufaktur PCB."
  },
  {
    "en": "Apa Itu File Bor (Drill File)?",
    "id": "Data Lokasi Ukuran Lubang Bor PCB."
  },
  {
    "en": "Apa Kepanjangan DRC (Design Rule Check)?",
    "id": "Design Rule Check (Pemeriksaan Aturan Desain)."
  },
  {
    "en": "Apa Kepanjangan ERC (Electrical Rule Check)?",
    "id": "Electrical Rule Check (Pemeriksaan Aturan Listrik)."
  },
  {
    "en": "Apa Itu Jejak (Footprint) PCB?",
    "id": "Pola Kaki Komponen Pada PCB."
  },
  {
    "en": "Apa Itu Netlist (Daftar Jaring)?",
    "id": "Daftar Koneksi Antar Komponen."
  },
  {
    "en": "Apa Kepanjangan BOM (Bill of Materials)?",
    "id": "Bill of Materials (Daftar Kebutuhan Komponen)."
  },
  {
    "en": "Apa Itu Tuangan Tembaga (Copper Pour)?",
    "id": "Area Tembaga Solid (Biasanya Ground)."
  },
  {
    "en": "Apa Itu Pelega Termal (Thermal Relief)?",
    "id": "Pola Sambungan Pad Ke Bidang Tembaga."
  },
  {
    "en": "Apa Itu Panelisasi (Panelization) PCB?",
    "id": "Menggabungkan Beberapa Papan PCB."
  },
  {
    "en": "Apa Itu V-Score (Skor V)?",
    "id": "Alur Potongan Pemisah Panel PCB."
  },
  {
    "en": "Apa Itu Gigitan Tikus (Mouse Bites)?",
    "id": "Lubang Bor Pemisah Panel PCB."
  },
  {
    "en": "Apa Kriteria Kestabilan (Stability) Routh-Hurwitz?",
    "id": "Metode Analisis Kestabilan Sistem."
  },
  {
    "en": "Apa Itu Array Routh (Routh Array)?",
    "id": "Tabel Perhitungan Kestabilan Routh."
  },
  {
    "en": "Apa Tanda Sistem Stabil (Routh)?",
    "id": "Tidak Ada Perubahan Tanda Kolom Pertama."
  },
  {
    "en": "Apa Itu Nilai Eigen (Eigenvalue) Sistem?",
    "id": "Akar Persamaan Karakteristik Sistem."
  },
  {
    "en": "Kapan Sistem Stabil (Nilai Eigen)?",
    "id": "Semua Bagian Real Nilai Eigen Negatif."
  },
  {
    "en": "Apa Arti Kutub (Pole) Sisi Kiri (LHP)?",
    "id": "Sistem Stabil."
  },
  {
    "en": "Apa Arti Kutub (Pole) Sisi Kanan (RHP)?",
    "id": "Sistem Tidak Stabil."
  },
  {
    "en": "Apa Arti Kutub (Pole) Sumbu Imajiner?",
    "id": "Sistem Stabil Marginal (Osilasi)."
  },
  {
    "en": "Apa Itu Persamaan Karakteristik Sistem?",
    "id": "Penyebut Fungsi Alih Loop Tertutup."
  },
  {
    "en": "Apa Itu Waktu Naik (Rise Time) (Tr)?",
    "id": "Waktu Respon Dari 10% Hingga 90%."
  },
  {
    "en": "Apa Itu Waktu Tunda (Delay Time) (Td)?",
    "id": "Waktu Respon Mencapai 50% Nilai Akhir."
  },
  {
    "en": "Apa Itu Waktu Tunak (Settling Time) (Ts)?",
    "id": "Waktu Respon Masuk Batas Toleransi."
  },
  {
    "en": "Apa Itu Waktu Puncak (Peak Time) (Tp)?",
    "id": "Waktu Mencapai Puncak Osilasi Pertama."
  },
  {
    "en": "Apa Itu Lewatan Puncak (Percent Overshoot) (%OS)?",
    "id": "Persentase Puncak Melebihi Nilai Akhir."
  },
  {
    "en": "Apa Itu Teori Informasi (Information Theory)?",
    "id": "Studi Kuantifikasi Informasi."
  },
  {
    "en": "Siapa Bapak Teori Informasi?",
    "id": "Claude Shannon."
  },
  {
    "en": "Apa Itu Kapasitas Saluran (Channel Capacity)?",
    "id": "Batas Laju Data Maksimum Saluran."
  },
  {
    "en": "Apa Itu Teorema Shannon-Hartley?",
    "id": "Rumus Kapasitas Saluran Dengan Noise."
  },
  {
    "en": "Apa Kepanjangan FEC (Forward Error Correction)?",
    "id": "Forward Error Correction."
  },
  {
    "en": "Apa Fungsi FEC (Forward Error Correction)?",
    "id": "Penerima Memperbaiki Error Tanpa Transmisi Ulang."
  },
  {
    "en": "Apa Kepanjangan EDC (Error Detection Code)?",
    "id": "Error Detection Code."
  },
  {
    "en": "Apa Fungsi EDC (Error Detection Code)?",
    "id": "Hanya Mendeteksi Adanya Error."
  },
  {
    "en": "Apa Kepanjangan CRC (Cyclic Redundancy Check)?",
    "id": "Cyclic Redundancy Check."
  },
  {
    "en": "Apa Itu Kode Hamming (Hamming Code)?",
    "id": "Kode FEC (Forward Error Correction) Pengoreksi Satu Bit."
  },
  {
    "en": "Apa Itu Interlasi (Interleaving)?",
    "id": "Teknik Mengatasi Error Beruntun (Burst Error)."
  },
  {
    "en": "Apa Itu Ethernet 10Base-T?",
    "id": "Ethernet 10 Mbps Kabel UTP."
  },
  {
    "en": "Apa Itu Ethernet 100Base-TX?",
    "id": "Ethernet 100 Mbps (Fast Ethernet) UTP."
  },
  {
    "en": "Apa Itu Ethernet 1000Base-T?",
    "id": "Ethernet 1 Gbps (Gigabit) UTP."
  },
  {
    "en": "Apa Kepanjangan PHY (Physical Layer)?",
    "id": "Physical Layer (Chip Transceiver Ethernet)."
  },
  {
    "en": "Apa Kepanjangan MAC (Media Access Control)?",
    "id": "Media Access Control (Alamat Fisik)."
  },
  {
    "en": "Apa Itu Negosiasi-Otomatis (Auto-Negotiation) Ethernet?",
    "id": "Penentuan Kecepatan Dupleks Otomatis."
  },
  {
    "en": "Apa Itu Kabel Silang (Crossover Cable)?",
    "id": "Koneksi Perangkat Sejenis (PC Ke PC)."
  },
  {
    "en": "Apa Itu Kabel Lurus (Straight-Through Cable)?",
    "id": "Koneksi Perangkat Berbeda (PC Ke Switch)."
  },
  {
    "en": "Apa Kepanjangan PoE (Power over Ethernet)?",
    "id": "Power over Ethernet."
  },
  {
    "en": "Apa Fungsi PoE (Power over Ethernet)?",
    "id": "Daya Listrik Melalui Kabel Ethernet."
  },
  {
    "en": "Apa Fungsi IC (Integrated Circuit) 7400?",
    "id": "Empat Gerbang NAND 2-Input."
  },
  {
    "en": "Apa Fungsi IC (Integrated Circuit) 7402?",
    "id": "Empat Gerbang NOR 2-Input."
  },
  {
    "en": "Apa Fungsi IC (Integrated Circuit) 7404?",
    "id": "Enam Gerbang NOT (Inverter)."
  },
  {
    "en": "Apa Fungsi IC (Integrated Circuit) 7408?",
    "id": "Empat Gerbang AND 2-Input."
  },
  {
    "en": "Apa Fungsi IC (Integrated Circuit) 7432?",
    "id": "Empat Gerbang OR 2-Input."
  },
  {
    "en": "Apa Fungsi IC (Integrated Circuit) 7486?",
    "id": "Empat Gerbang XOR 2-Input."
  },
  {
    "en": "Apa Fungsi IC (Integrated Circuit) 7474?",
    "id": "Dua D Flip-Flop (Tepi Positif)."
  },
  {
    "en": "Apa Fungsi IC (Integrated Circuit) 74138?",
    "id": "Decoder (Pengurai Sandi) 3-Ke-8."
  },
  {
    "en": "Apa Fungsi IC (Integrated Circuit) 74151?",
    "id": "Multiplexer (Pemilih Data) 8-Ke-1."
  },
  {
    "en": "Apa Fungsi IC (Integrated Circuit) 74595?",
    "id": "Register Geser 8-Bit (SIPO)."
  },
  {
    "en": "Apa Fungsi IC (Integrated Circuit) 7447?",
    "id": "Decoder BCD Ke Seven-Segment."
  },
  {
    "en": "Apa Kepanjangan LOTO (Lockout Tagout)?",
    "id": "Lockout / Tagout (Kunci / Label)."
  },
  {
    "en": "Apa Tujuan LOTO (Lockout Tagout)?",
    "id": "Pencegahan Pelepasan Energi Berbahaya."
  },
  {
    "en": "Apa Itu Alat Pengunci (Lockout Device)?",
    "id": "Alat Pengunci Sumber Energi (Mati)."
  },
  {
    "en": "Apa Itu Alat Pelabelan (Tagout Device)?",
    "id": "Label Peringatan (Jangan Dioperasikan)."
  },
  {
    "en": "Apa Itu Pekerja Resmi (Authorized Employee)?",
    "id": "Personel Terlatih Pelaksana LOTO."
  },
  {
    "en": "Apa Itu Pekerja Terdampak (Affected Employee)?",
    "id": "Personel Bekerja Di Area LOTO."
  },
  {
    "en": "Apa Itu Keadaan Energi Nol (ZES)?",
    "id": "Kondisi Aman (Semua Energi Dihilangkan)."
  },
  {
    "en": "Apa Itu Energi Tersimpan (Stored Energy)?",
    "id": "Energi Sisa (Kapasitor, Pegas, Hidrolik)."
  },
  {
    "en": "Mengapa Emas (Gold) Dipakai Di Konektor?",
    "id": "Tahan Korosi, Konduktor Baik."
  },
  {
    "en": "Mengapa Perak (Silver) Jarang Dipakai Kabel?",
    "id": "Sangat Mahal Dan Mudah Oksidasi."
  },
  {
    "en": "Apa Itu Kuningan (Brass)?",
    "id": "Paduan Tembaga (Cu) Dan Seng (Zn)."
  },
  {
    "en": "Apa Itu Perunggu (Bronze)?",
    "id": "Paduan Tembaga (Cu) Dan Timah (Sn)."
  },
  {
    "en": "Apa Itu Konstantan (Constantan)?",
    "id": "Paduan Tembaga-Nikel (Hambatan Stabil)."
  },
  {
    "en": "Aplikasi Konstantan (Constantan)?",
    "id": "Termokopel, Resistor Shunt Presisi."
  },
  {
    "en": "Apa Itu Nikrom (Nichrome)?",
    "id": "Paduan Nikel-Kromium."
  },
  {
    "en": "Aplikasi Nikrom (Nichrome)?",
    "id": "Elemen Pemanas (Heater Listrik)."
  },
  {
    "en": "Apa Kepanjangan PVC (Polyvinyl Chloride)?",
    "id": "Polyvinyl Chloride (Isolasi Kabel Umum)."
  },
  {
    "en": "Apa Kepanjangan PTFE (Polytetrafluoroethylene)?",
    "id": "Polytetrafluoroethylene (Teflon)."
  },
  {
    "en": "Apa Itu Kapton (Poliimida)?",
    "id": "Isolator Film Fleksibel Tahan Panas."
  },
  {
    "en": "Apa Kepanjangan XLPE (Cross-Linked Polyethylene)?",
    "id": "Cross-Linked Polyethylene."
  },
  {
    "en": "Aplikasi Isolasi XLPE (Cross-Linked Polyethylene)?",
    "id": "Kabel Daya Tegangan Menengah Tinggi."
  },
  {
    "en": "Apa Itu Porselen (Porcelain)?",
    "id": "Bahan Keramik (Isolator Tegangan Tinggi)."
  },
  {
    "en": "Apa Itu Resin Epoksi (Epoxy Resin)?",
    "id": "Bahan Dasar Papan PCB (FR-4)."
  },
  {
    "en": "Apa Itu Sumber Arus (Current Source) Ideal?",
    "id": "Memberi Arus Konstan, Hambatan Internal Tak Terhingga."
  },
  {
    "en": "Apa Itu Sumber Tegangan (Voltage Source) Ideal?",
    "id": "Memberi Tegangan Konstan, Hambatan Internal Nol."
  },
  {
    "en": "Apa Itu Tegangan Offset Input Op-Amp?",
    "id": "Error Tegangan Input Internal."
  },
  {
    "en": "Apa Itu Arus Bias Input Op-Amp?",
    "id": "Arus DC (Kecil) Mengalir Ke Input."
  },
  {
    "en": "Apa Itu Slew Rate Op-Amp?",
    "id": "Laju Perubahan Tegangan Output Maksimum."
  },
  {
    "en": "Apa Satuan Slew Rate?",
    "id": "Volt Per Mikrosekon (V/µs)."
  },
  {
    "en": "Apa Itu Penyearah Presisi (Precision Rectifier)?",
    "id": "Rangkaian Penyearah Op-Amp (Tanpa Volt Drop)."
  },
  {
    "en": "Apa Itu Penguat Logaritmik (Log Amplifier)?",
    "id": "Output Sebanding Logaritma Input."
  },
  {
    "en": "Apa Itu Penguat Anti-Logaritmik?",
    "id": "Output Sebanding Eksponensial Input."
  },
  {
    "en": "Apa Itu Pemicu Schmitt (Schmitt Trigger)?",
    "id": "Komparator Dengan Dua Ambang Batas."
  },
  {
    "en": "Fungsi Histeresis Pemicu Schmitt?",
    "id": "Imunitas Noise, Mencegah Getaran."
  },
  {
    "en": "Apa Itu Multivibrator Astabil (Astable)?",
    "id": "Osilator (Tanpa Keadaan Stabil)."
  },
  {
    "en": "Apa Itu Multivibrator Monostabil (Monostable)?",
    "id": "Satu Keadaan Stabil (Timer)."
  },
  {
    "en": "Apa Itu Multivibrator Bistabil (Bistable)?",
    "id": "Dua Keadaan Stabil (Flip-Flop)."
  },
  {
    "en": "Apa Itu Power Factor Correction (PFC)?",
    "id": "Perbaikan Faktor Daya."
  },
  {
    "en": "Mengapa PFC (Power Factor Correction) Penting?",
    "id": "Mengurangi Arus, Efisiensi Jaringan."
  },
  {
    "en": "Apa Itu PFC (Power Factor Correction) Pasif?",
    "id": "Menggunakan Kapasitor Atau Induktor."
  },
  {
    "en": "Apa Itu PFC (Power Factor Correction) Aktif?",
    "id": "Menggunakan Elektronika Daya (SMPS)."
  },
  {
    "en": "Topologi PFC (Power Factor Correction) Aktif Paling Umum?",
    "id": "Konverter Boost."
  },
  {
    "en": "Apa Itu Mode Konduksi Kontinu (CCM)?",
    "id": "Arus Induktor Tidak Pernah Nol."
  },
  {
    "en": "Apa Itu Mode Konduksi Diskonntinu (DCM)?",
    "id": "Arus Induktor Mencapai Nol."
  },
  {
    "en": "Apa Itu Mode Konduksi Kritis (CrM)?",
    "id": "Mode Batas Antara CCM DCM."
  },
  {
    "en": "Keuntungan PFC (Power Factor Correction) Aktif?",
    "id": "Faktor Daya Mendekati Satu."
  },
  {
    "en": "Apa Kepanjangan HVDC (High Voltage Direct Current)?",
    "id": "Transmisi DC (Direct Current) Tegangan Tinggi."
  },
  {
    "en": "Keuntungan Transmisi HVDC (High Voltage Direct Current)?",
    "id": "Rugi Rendah, Jarak Sangat Jauh."
  },
  {
    "en": "Kapan HVDC (High Voltage Direct Current) Digunakan?",
    "id": "Kabel Bawah Laut, Interkoneksi Asinkron."
  },
  {
    "en": "Apa Itu Stasiun Konverter HVDC (High Voltage Direct Current)?",
    "id": "Mengubah AC Ke DC Dan Sebaliknya."
  },
  {
    "en": "Apa Itu LCC (Line Commutated Converter) HVDC?",
    "id": "Konverter Berbasis Thyristor."
  },
  {
    "en": "Apa Itu VSC (Voltage Source Converter) HVDC?",
    "id": "Konverter Berbasis Transistor (IGBT)."
  },
  {
    "en": "Keuntungan VSC (Voltage Source Converter) HVDC?",
    "id": "Kontrol Daya Reaktif, Black Start."
  },
  {
    "en": "Apa Itu HVDC (High Voltage Direct Current) Monopolar?",
    "id": "Satu Konduktor (Tanah Kembali)."
  },
  {
    "en": "Apa Itu HVDC (High Voltage Direct Current) Bipolar?",
    "id": "Dua Konduktor (Positif Negatif)."
  },
  {
    "en": "Apa Itu HVDC (High Voltage Direct Current) Back-to-Back?",
    "id": "Stasiun Konverter Tanpa Saluran Transmisi."
  },
  {
    "en": "Fungsi HVDC (High Voltage Direct Current) Back-to-Back?",
    "id": "Menghubungkan Dua Jaringan AC Asinkron."
  },
  {
    "en": "Apa Itu Plot Bode (Bode Plot)?",
    "id": "Grafik Respon Frekuensi (Gain Fasa)."
  },
  {
    "en": "Apa Itu Plot Gain (Bode)?",
    "id": "Grafik Logaritmik Gain (dB) Vs Frekuensi."
  },
  {
    "en": "Apa Itu Plot Fasa (Bode)?",
    "id": "Grafik Sudut Fasa Vs Frekuensi."
  },
  {
    "en": "Apa Itu Gain Margin (GM)?",
    "id": "Batas Kestabilan Gain (dB)."
  },
  {
    "en": "Apa Itu Phase Margin (PM)?",
    "id": "Batas Kestabilan Fasa (Derajat)."
  },
  {
    "en": "Kapan Sistem Stabil (Bode Plot)?",
    "id": "GM (Gain Margin) Dan PM (Phase Margin) Positif."
  },
  {
    "en": "Apa Itu Plot Nyquist (Nyquist Plot)?",
    "id": "Plot Domain Frekuensi (Polar)."
  },
  {
    "en": "Apa Itu Kriteria Kestabilan Nyquist?",
    "id": "Menentukan Kestabilan Loop Tertutup."
  },
  {
    "en": "Apa Itu Titik (-1, j0)?",
    "id": "Titik Kritis Kestabilan Nyquist."
  },
  {
    "en": "Apa Itu Penguat (Amplifier) Umpan Balik Negatif?",
    "id": "Menstabilkan Gain, Mengurangi Distorsi."
  },
  {
    "en": "Apa Itu Penguat (Amplifier) Umpan Balik Positif?",
    "id": "Menyebabkan Osilasi (Osilator)."
  },
  {
    "en": "Apa Kepanjangan HEMT (High Electron Mobility Transistor)?",
    "id": "High Electron Mobility Transistor."
  },
  {
    "en": "Keunggulan HEMT (High Electron Mobility Transistor)?",
    "id": "Frekuensi Sangat Tinggi (Noise Rendah)."
  },
  {
    "en": "Apa Itu 2DEG (Two-Dimensional Electron Gas)?",
    "id": "Kanal Konduksi Pada HEMT (High Electron Mobility Transistor)."
  },
  {
    "en": "Apa Kepanjangan FinFET (Fin Field Effect Transistor)?",
    "id": "Fin Field Effect Transistor."
  },
  {
    "en": "Mengapa FinFET (Fin Field Effect Transistor) Digunakan?",
    "id": "Mengurangi Arus Bocor (Ukuran Kecil)."
  },
  {
    "en": "Apa Itu Gerbang (Gate) Tiga Dimensi FinFET?",
    "id": "Mengontrol Kanal Dari Tiga Sisi."
  },
  {
    "en": "Apa Kepanjangan TFET (Tunnel Field Effect Transistor)?",
    "id": "Tunnel Field Effect Transistor."
  },
  {
    "en": "Apa Itu Quantum Tunneling (Terowongan Kuantum)?",
    "id": "Fenomena Dasar Operasi TFET (Tunnel FET)."
  },
  {
    "en": "Apa Itu Dioda Esaki?",
    "id": "Nama Lain Dioda Terowongan (Tunnel)."
  },
  {
    "en": "Apa Itu Waveguide (Pemandu Gelombang)?",
    "id": "Struktur Pemandu Gelombang Elektromagnetik."
  },
  {
    "en": "Apa Itu Pemandu Gelombang Persegi (Rectangular)?",
    "id": "Pipa Logam Kotak (Microwave)."
  },
  {
    "en": "Apa Itu Pemandu Gelombang Silinder (Circular)?",
    "id": "Pipa Logam Bulat (Microwave)."
  },
  {
    "en": "Apa Itu Resonator Rongga (Cavity Resonator)?",
    "id": "Pemandu Gelombang Resonansi Frekuensi."
  },
  {
    "en": "Apa Itu Directional Coupler (Penyanding Arah)?",
    "id": "Mengambil Sampel Sinyal (Satu Arah)."
  },
  {
    "en": "Apa Itu Magic-T (Hybrid Tee)?",
    "id": "Pemandu Gelombang Hibrida (Empat Port)."
  },
  {
    "en": "Apa Itu Atenuator (Attenuator) RF (Radio Frequency)?",
    "id": "Komponen Pelemah Sinyal RF (Radio Frequency)."
  },
  {
    "en": "Apa Itu Beban (Load) RF (Radio Frequency) (Terminasi)?",
    "id": "Menyerap Daya RF (Radio Frequency) (Impedansi 50 Ohm)."
  },
  {
    "en": "Apa Itu Klystron?",
    "id": "Tabung Vakum Penguat Microwave Daya Tinggi."
  },
  {
    "en": "Apa Itu Magnetron?",
    "id": "Tabung Vakum Osilator Microwave Daya Tinggi."
  },
  {
    "en": "Aplikasi Magnetron?",
    "id": "Oven Microwave, Radar."
  },
  {
    "en": "Apa Kepanjangan GPIB (General Purpose Interface Bus)?",
    "id": "General Purpose Interface Bus."
  },
  {
    "en": "Nama Lain GPIB (General Purpose Interface Bus)?",
    "id": "IEEE-488."
  },
  {
    "en": "Apa Kepanjangan VXI (VME Extensions for Instrumentation)?",
    "id": "VME Extensions for Instrumentation."
  },
  {
    "en": "Apa Kepanjangan PXI (PCI Extensions for Instrumentation)?",
    "id": "PCI Extensions for Instrumentation."
  },
  {
    "en": "Apa Kepanjangan LXI (LAN Extensions for Instrumentation)?",
    "id": "LAN Extensions for Instrumentation."
  },
  {
    "en": "Apa Basis LXI (LAN Extensions for Instrumentation)?",
    "id": "Standar Ethernet (LAN)."
  },
  {
    "en": "Apa Itu Data Logger (Pencatat Data)?",
    "id": "Alat Perekam Data Otomatis."
  },
  {
    "en": "Apa Itu Penganalisis Protokol (Protocol Analyzer)?",
    "id": "Alat Uji Debugging Protokol Komunikasi."
  },
  {
    "en": "Apa Itu Entitas (Entity) VHDL?",
    "id": "Mendefinisikan Port (Input Output) Desain."
  },
  {
    "en": "Apa Itu Arsitektur (Architecture) VHDL?",
    "id": "Mendefinisikan Fungsionalitas Internal Desain."
  },
  {
    "en": "Apa Itu Proses (Process) VHDL?",
    "id": "Blok Kode Sekuensial (Sensitif Sinyal)."
  },
  {
    "en": "Apa Itu Modul (Module) Verilog?",
    "id": "Blok Desain Dasar Verilog."
  },
  {
    "en": "Apa Itu Sinyal (Signal) VHDL?",
    "id": "Saluran (Wire) Internal Penghubung."
  },
  {
    "en": "Apa Itu Variabel (Variable) VHDL?",
    "id": "Penyimpanan Sementara Dalam Proses."
  },
  {
    "en": "Apa Itu Pemodelan Perilaku (Behavioral)?",
    "id": "Deskripsi Fungsionalitas (Level Tinggi)."
  },
  {
    "en": "Apa Itu Pemodelan Struktural (Structural)?",
    "id": "Deskripsi Interkoneksi Komponen."
  },
  {
    "en": "Apa Itu Pemodelan Aliran Data (Dataflow)?",
    "id": "Deskripsi Aliran Data (Persamaan Logika)."
  },
  {
    "en": "Apa Itu Testbench (Bangku Uji)?",
    "id": "Kode Simulasi Verifikasi Desain."
  },
  {
    "en": "Apa Itu Stabilitas Sudut Rotor (Rotor Angle)?",
    "id": "Kemampuan Generator Tetap Sinkron."
  },
  {
    "en": "Apa Itu Persamaan Ayunan (Swing Equation)?",
    "id": "Model Matematis Dinamika Rotor."
  },
  {
    "en": "Apa Itu Konstanta Inersia (H)?",
    "id": "Ukuran Energi Kinetik Tersimpan Rotor."
  },
  {
    "en": "Apa Itu Waktu Pembersihan Gangguan (CCT)?",
    "id": "Waktu Maksimum Gangguan (Tetap Stabil)."
  },
  {
    "en": "Apa Itu Stabilitas Transien (Transient Stability)?",
    "id": "Stabilitas Akibat Gangguan Besar."
  },
  {
    "en": "Apa Itu Stabilitas Dinamis (Dynamic Stability)?",
    "id": "Stabilitas Akibat Gangguan Kecil (Osilasi)."
  },
  {
    "en": "Apa Itu Osilasi Daya (Power Oscillation)?",
    "id": "Ayunan Daya Antar Generator."
  },
  {
    "en": "Apa Kepanjangan PSS (Power System Stabilizer)?",
    "id": "Power System Stabilizer."
  },
  {
    "en": "Fungsi PSS (Power System Stabilizer)?",
    "id": "Meredam Osilasi Daya (Lewat Eksitasi)."
  },
  {
    "en": "Apa Kepanjangan FACTS (Flexible AC Transmission Systems)?",
    "id": "Flexible AC Transmission Systems."
  },
  {
    "en": "Apa Kepanjangan SVC (Static VAR Compensator)?",
    "id": "Static VAR Compensator."
  },
  {
    "en": "Apa Kepanjangan STATCOM (Static Synchronous Compensator)?",
    "id": "Static Synchronous Compensator."
  },
  {
    "en": "Perbedaan SVC (Static VAR Compensator) Dan STATCOM (Static Synchronous Compensator)?",
    "id": "STATCOM (Static Synchronous Compensator) (VSC), SVC (Static VAR Compensator) (Thyristor)."
  },
  {
    "en": "Apa Kepanjangan SSSC (Static Synchronous Series Compensator)?",
    "id": "Static Synchronous Series Compensator."
  },
  {
    "en": "Apa Kepanjangan UPFC (Unified Power Flow Controller)?",
    "id": "Unified Power Flow Controller."
  },
  {
    "en": "Apa Fungsi UPFC (Unified Power Flow Controller)?",
    "id": "Kontrol Aliran Daya Paling Lengkap."
  },
  {
    "en": "Apa Itu Arus Let-Through (Let-Through Current)?",
    "id": "Arus Puncak Yang Lolos Sekring."
  },
  {
    "en": "Apa Itu Energi Let-Through (I²t)?",
    "id": "Ukuran Energi Gangguan Yang Lolos."
  },
  {
    "en": "Apa Itu Kapasitas Pemutusan (Breaking Capacity)?",
    "id": "Arus Gangguan Maksimum (Aman Putus)."
  },
  {
    "en": "Apa Itu Kategori Pengukuran (CAT Rating)?",
    "id": "Rating Keamanan Alat Ukur (CAT I-IV)."
  },
  {
    "en": "Apa Itu CAT (Category) IV?",
    "id": "Rating Tertinggi (Sumber Jaringan Luar)."
  },
  {
    "en": "Apa Itu CAT (Category) III?",
    "id": "Instalasi Gedung (Panel Distribusi)."
  },
  {
    "en": "Apa Itu CAT (Category) II?",
    "id": "Stop Kontak Dinding (Beban Rumah Tangga)."
  },
  {
    "en": "Apa Itu CAT (Category) I?",
    "id": "Elektronika Daya Rendah (Terproteksi)."
  },
  {
    "en": "Apa Itu Loop Kalibrasi (Calibration Loop)?",
    "id": "Proses Verifikasi Akurasi Alat Ukur."
  },
  {
    "en": "Apa Itu Standar Primer (Primary Standard)?",
    "id": "Referensi Kalibrasi Akurasi Tertinggi."
  },
  {
    "en": "Apa Itu Ketertelusuran (Traceability) Kalibrasi?",
    "id": "Hubungan Ke Standar Nasional Internasional."
  },
  {
    "en": "Apa Itu Ketidakpastian (Uncertainty) Pengukuran?",
    "id": "Rentang Keraguan Nilai Hasil Ukur."
  },
  {
    "en": "Apa Itu Koil Bipot (Bifilar Winding)?",
    "id": "Lilitan Non-Induktif (Resistor Kawat)."
  },
  {
    "en": "Apa Itu Koil Ayrton (Ayrton Shunt)?",
    "id": "Shunt Amperemeter Multi-Batas Ukur."
  },
  {
    "en": "Apa Itu Efek Kedekatan (Proximity Effect)?",
    "id": "Distribusi Arus Akibat Konduktor Berdekatan."
  },
  {
    "en": "Apa Itu Kurva Bak Mandi (Bathtub Curve)?",
    "id": "Model Grafis Tingkat Kegagalan Produk."
  },
  {
    "en": "Tiga Fase Kurva Bak Mandi (Bathtub Curve)?",
    "id": "Awal, Berguna, Aus (Infant, Useful, Wear-out)."
  },
  {
    "en": "Apa Itu Fase Kegagalan Awal (Infant Mortality)?",
    "id": "Tingkat Kegagalan Tinggi Di Awal."
  },
  {
    "en": "Apa Itu Fase Kehidupan Berguna (Useful Life)?",
    "id": "Tingkat Kegagalan Rendah Konstan."
  },
  {
    "en": "Apa Itu Fase Aus (Wear-Out)?",
    "id": "Tingkat Kegagalan Naik (Usia Tua)."
  },
  {
    "en": "Apa Itu Laju Kegagalan (Failure Rate)?",
    "id": "Frekuensi Kegagalan Komponen."
  },
  {
    "en": "Apa Simbol Laju Kegagalan?",
    "id": "Lambda (λ)."
  },
  {
    "en": "Apa Kepanjangan FMEA (Failure Mode and Effects Analysis)?",
    "id": "Analisis Mode Efek Kegagalan."
  },
  {
    "en": "Apa Tujuan FMEA (Failure Mode and Effects Analysis)?",
    "id": "Identifikasi Potensi Kegagalan Desain."
  },
  {
    "en": "Apa Kepanjangan RPN (Risk Priority Number)?",
    "id": "Nomor Prioritas Risiko."
  },
  {
    "en": "Rumus RPN (Risk Priority Number)?",
    "id": "Severity Kali Occurrence Kali Detection."
  },
  {
    "en": "Apa Itu Ballast Elektronik?",
    "id": "Ballast Lampu (Frekuensi Tinggi)."
  },
  {
    "en": "Apa Itu Ballast Magnetik?",
    "id": "Ballast Lampu (Inti Besi 50/60 Hz)."
  },
  {
    "en": "Keuntungan Ballast Elektronik?",
    "id": "Efisien, Ringan, Tanpa Kedip."
  },
  {
    "en": "Kekurangan Ballast Magnetik?",
    "id": "Berat, Panas, Berdengung, Kedip."
  },
  {
    "en": "Apa Kepanjangan LPS (Low Pressure Sodium) Lamp?",
    "id": "Lampu Sodium Tekanan Rendah."
  },
  {
    "en": "Apa Warna Lampu LPS (Low Pressure Sodium)?",
    "id": "Kuning Monokromatik."
  },
  {
    "en": "Apa Kepanjangan HPS (High Pressure Sodium) Lamp?",
    "id": "Lampu Sodium Tekanan Tinggi."
  },
  {
    "en": "Apa Warna Lampu HPS (High Pressure Sodium)?",
    "id": "Kuning Oranye."
  },
  {
    "en": "Apa Itu Lampu Halida Logam (Metal Halide)?",
    "id": "Lampu HID (High Intensity Discharge) Cahaya Putih."
  },
  {
    "en": "Aplikasi Lampu Halida Logam?",
    "id": "Stadion, Proyektor, Lampu Sorot."
  },
  {
    "en": "Apa Itu Lampu Uap Merkuri?",
    "id": "Lampu HID (High Intensity Discharge) Cahaya Biru-Putih."
  },
  {
    "en": "Apa Itu Ignitor (Penyulut) Lampu HID?",
    "id": "Pembangkit Pulsa Tegangan Tinggi Awal."
  },
  {
    "en": "Apa Kepanjangan LVDS (Low Voltage Differential Signaling)?",
    "id": "Pensinyalan Diferensial Tegangan Rendah."
  },
  {
    "en": "Keunggulan LVDS (Low Voltage Differential Signaling)?",
    "id": "Cepat, Noise Rendah, Daya Rendah."
  },
  {
    "en": "Apa Kepanjangan ECL (Emitter-Coupled Logic)?",
    "id": "Emitter-Coupled Logic."
  },
  {
    "en": "Keunggulan ECL (Emitter-Coupled Logic)?",
    "id": "Logika Sangat Cepat."
  },
  {
    "en": "Kelemahan ECL (Emitter-Coupled Logic)?",
    "id": "Konsumsi Daya Sangat Tinggi."
  },
  {
    "en": "Apa Kepanjangan PECL (Positive Emitter-Coupled Logic)?",
    "id": "Positive Emitter-Coupled Logic."
  },
  {
    "en": "Apa Kepanjangan CML (Current Mode Logic)?",
    "id": "Current Mode Logic."
  },
  {
    "en": "Apa Itu Crosstalk (Silang Bicara)?",
    "id": "Interferensi Antar Jalur Sinyal Berdekatan."
  },
  {
    "en": "Apa Kepanjangan NEXT (Near-End Crosstalk)?",
    "id": "Crosstalk (Silang Bicara) Di Ujung Pengirim."
  },
  {
    "en": "Apa Kepanjangan FEXT (Far-End Crosstalk)?",
    "id": "Crosstalk (Silang Bicara) Di Ujung Penerima."
  },
  {
    "en": "Apa Itu Proses Oksidasi (Fabrikasi)?",
    "id": "Menumbuhkan Lapisan Silikon Dioksida (SiO2)."
  },
  {
    "en": "Apa Fungsi Silikon Dioksida (SiO2)?",
    "id": "Isolator Gerbang (Gate) Masker Doping."
  },
  {
    "en": "Apa Kepanjangan CVD (Chemical Vapor Deposition)?",
    "id": "Deposisi Uap Kimia."
  },
  {
    "en": "Apa Kepanjangan PVD (Physical Vapor Deposition)?",
    "id": "Deposisi Uap Fisik."
  },
  {
    "en": "Apa Itu Sputtering (PVD)?",
    "id": "Deposisi Target Menggunakan Bombardir Ion."
  },
  {
    "en": "Apa Itu Etsa Basah (Wet Etching)?",
    "id": "Penghilangan Lapisan Menggunakan Cairan Kimia."
  },
  {
    "en": "Apa Itu Etsa Kering (Dry Etching)?",
    "id": "Penghilangan Lapisan Menggunakan Plasma Gas."
  },
  {
    "en": "Apa Kepanjangan RIE (Reactive Ion Etching)?",
    "id": "Reactive Ion Etching."
  },
  {
    "en": "Apa Itu Etsa Isotropik?",
    "id": "Mengikis Ke Segala Arah Sama Rata."
  },
  {
    "en": "Apa Itu Etsa Anisotropik?",
    "id": "Mengikis Satu Arah (Vertikal)."
  },
  {
    "en": "Apa Itu Photoresist (Resis Foto)?",
    "id": "Material Peka Cahaya (Litografi)."
  },
  {
    "en": "Apa Itu Resis Positif?",
    "id": "Area Terekspos Cahaya Larut."
  },
  {
    "en": "Apa Itu Resis Negatif?",
    "id": "Area Terekspos Cahaya Mengeras."
  },
  {
    "en": "Apa Itu Stepper (Litografi)?",
    "id": "Proyektor Pola Rangkaian Ke Wafer."
  },
  {
    "en": "Apa Itu Hukum Moore (Moore's Law)?",
    "id": "Jumlah Transistor Berlipat Ganda Periodik."
  },
  {
    "en": "Apa Kepanjangan CMP (Chemical Mechanical Polishing)?",
    "id": "Pemolesan Mekanis Kimiawi."
  },
  {
    "en": "Apa Fungsi CMP (Chemical Mechanical Polishing)?",
    "id": "Meratakan Permukaan Wafer."
  },
  {
    "en": "Apa Itu Doping Difusi?",
    "id": "Doping Menggunakan Panas Tinggi."
  },
  {
    "en": "Apa Itu Komutasi Elektronik (BLDC)?",
    "id": "Pergantian Arus Lilitan (Non-Mekanis)."
  },
  {
    "en": "Sensor Posisi Motor BLDC (Brushless DC)?",
    "id": "Sensor Efek Hall."
  },
  {
    "en": "Apa Itu Kontrol BLDC (Brushless DC) Sensorless?",
    "id": "Menggunakan GGL (Gaya Gerak Listrik) Balik."
  },
  {
    "en": "Apa Kepanjangan SRM (Switched Reluctance Motor)?",
    "id": "Switched Reluctance Motor."
  },
  {
    "en": "Prinsip Kerja SRM (Switched Reluctance Motor)?",
    "id": "Torsi Akibat Reluktansi Minimum."
  },
  {
    "en": "Keunggulan SRM (Switched Reluctance Motor)?",
    "id": "Sangat Kokoh, Tanpa Magnet."
  },
  {
    "en": "Kelemahan SRM (Switched Reluctance Motor)?",
    "id": "Riak Torsi Tinggi, Bising."
  },
  {
    "en": "Apa Itu Torsi (Torque) Motor?",
    "id": "Gaya Putar Yang Dihasilkan Motor."
  },
  {
    "en": "Apa Satuan Torsi (Torque)?",
    "id": "Newton-Meter (N.m)."
  },
  {
    "en": "Apa Itu Kurva Torsi-Kecepatan?",
    "id": "Grafik Karakteristik Kinerja Motor."
  },
  {
    "en": "Apa Itu Torsi Awal (Starting Torque)?",
    "id": "Torsi Motor Pada Kecepatan Nol."
  },
  {
    "en": "Nama Lain Torsi Awal?",
    "id": "Torsi Rotor Terkunci (Locked Rotor)."
  },
  {
    "en": "Apa Itu Torsi Puncak (Breakdown Torque)?",
    "id": "Torsi Maksimum Yang Dihasilkan Motor."
  },
  {
    "en": "Apa Itu Torsi Beban Penuh (Full-Load Torque)?",
    "id": "Torsi Pada Rating Daya Beban Penuh."
  },
  {
    "en": "Apa Itu Kelas Tugas (Duty Cycle) Motor?",
    "id": "Pola Operasi Beban Motor."
  },
  {
    "en": "Apa Itu Kelas S1 (Continuous Duty)?",
    "id": "Beban Konstan Terus Menerus."
  },
  {
    "en": "Apa Itu Kelas S2 (Short-Time Duty)?",
    "id": "Operasi Waktu Singkat (Lalu Mati)."
  },
  {
    "en": "Apa Itu Kelas S3 (Intermittent Periodic Duty)?",
    "id": "Operasi Periodik (Hidup Mati Bergantian)."
  },
  {
    "en": "Apa Itu Jendela (Windowing) Persegi?",
    "id": "Tidak Ada Pembobotan (Sinyal Asli)."
  },
  {
    "en": "Apa Itu Jendela (Windowing) Hamming?",
    "id": "Jendela Pembobotan Tapered (Cosinus)."
  },
  {
    "en": "Apa Itu Jendela (Windowing) Hanning?",
    "id": "Jendela Mirip Hamming (Ujung Nol)."
  },
  {
    "en": "Apa Itu Jendela (Windowing) Blackman?",
    "id": "Jendela Lonceng (Side Lobe Rendah)."
  },
  {
    "en": "Apa Itu Kebocoran Spektral (Spectral Leakage)?",
    "id": "Penyebaran Energi Frekuensi (FFT)."
  },
  {
    "en": "Penyebab Kebocoran Spektral (Spectral Leakage)?",
    "id": "Sinyal Tidak Periodik Dalam Jendela."
  },
  {
    "en": "Apa Itu Rugi Skalop (Scalloping Loss)?",
    "id": "Penurunan Amplitudo Puncak (FFT)."
  },
  {
    "en": "Apa Itu Distorsi Intermodulasi (IMD)?",
    "id": "Interaksi Dua Sinyal (Frekuensi Baru)."
  },
  {
    "en": "Apa Kepanjangan TIM (Transient Intermodulation Distortion)?",
    "id": "Transient Intermodulation Distortion."
  },
  {
    "en": "Apa Kepanjangan DIM (Dynamic Intermodulation Distortion)?",
    "id": "Dynamic Intermodulation Distortion."
  },
  {
    "en": "Apa Itu Slew-Induced Distortion (SID)?",
    "id": "Distorsi Akibat Slew Rate Terbatas."
  },
  {
    "en": "Apa Itu Distorsi Harmonisa Total (THD)?",
    "id": "Rasio Total Harmonisa Terhadap Fundamental."
  },
  {
    "en": "Apa Kepanjangan THD+N (THD Plus Noise)?",
    "id": "Total Harmonic Distortion Plus Noise."
  },
  {
    "en": "Apa Kepanjangan SINAD (Signal-to-Noise and Distortion)?",
    "id": "Signal-to-Noise and Distortion Ratio."
  },
  {
    "en": "Apa Itu Noise Shaping (Pembentukan Noise)?",
    "id": "Memindahkan Energi Noise Kuantisasi."
  },
  {
    "en": "Dimana Noise Shaping (Pembentukan Noise) Digunakan?",
    "id": "ADC (Analog to Digital Converter) DAC (Digital to Analog Converter) Sigma-Delta."
  },
  {
    "en": "Apa Itu Dithering (Dither)?",
    "id": "Penambahan Noise Acak Level Rendah."
  },
  {
    "en": "Tujuan Dithering (Dither)?",
    "id": "Mengurangi Error Kuantisasi."
  },
  {
    "en": "Apa Itu Oversampling (Pencuplikan Berlebih)?",
    "id": "Sampling Jauh Di Atas Frekuensi Nyquist."
  },
  {
    "en": "Keuntungan Oversampling (Pencuplikan Berlebih)?",
    "id": "Meningkatkan SNR (Signal-to-Noise Ratio), Filter Sederhana."
  },
  {
    "en": "Apa Itu Filter Desimasi (Decimation Filter)?",
    "id": "Filter LPF (Low Pass Filter) Sebelum Downsampling."
  },
  {
    "en": "Apa Itu Filter Interpolasi (Interpolation Filter)?",
    "id": "Filter LPF (Low Pass Filter) Setelah Upsampling."
  },
  {
    "en": "Apa Itu Konvolusi (Convolution) Linear?",
    "id": "Operasi Matematis Dasar Filter FIR (Finite Impulse Response)."
  },
  {
    "en": "Apa Itu Konvolusi (Convolution) Sirkular?",
    "id": "Konvolusi Akibat Perkalian DFT (Discrete Fourier Transform)."
  },
  {
    "en": "Apa Itu Zero-Padding (Pengisi Nol)?",
    "id": "Menambahkan Sampel Nol Di Akhir Sinyal."
  },
  {
    "en": "Apa Itu Efek Gibbs (Gibbs Phenomenon)?",
    "id": "Osilasi Riap (Ripple) Pada Filter Ideal."
  },
  {
    "en": "Apa Itu Sistem Invariansi Pergeseran (Shift-Invariant)?",
    "id": "Sistem (Invariansi Waktu) Versi Diskret."
  },
  {
    "en": "Apa Kepanjangan SPICE (Simulator Program Integrated Circuit Emphasis)?",
    "id": "Simulator Program Integrated Circuit Emphasis."
  },
  {
    "en": "Siapa Pengembang Awal SPICE?",
    "id": "Universitas California, Berkeley."
  },
  {
    "en": "Apa Itu Netlist (SPICE)?",
    "id": "Deskripsi Tekstual Rangkaian."
  },
  {
    "en": "Apa Itu Analisis Titik Operasi (.OP)?",
    "id": "Analisis Perhitungan Titik Diam DC."
  },
  {
    "en": "Apa Itu Analisis Sapuan DC (.DC)?",
    "id": "Analisis Respon Terhadap Variasi DC."
  },
  {
    "en": "Apa Itu Analisis Transien (.TRAN)?",
    "id": "Analisis Respon Domain Waktu."
  },
  {
    "en": "Apa Itu Analisis AC (.AC)?",
    "id": "Analisis Respon Domain Frekuensi."
  },
  {
    "en": "Apa Itu Analisis Fourier (.FOUR)?",
    "id": "Menganalisis Komponen Harmonisa Sinyal."
  },
  {
    "en": "Apa Itu Analisis Noise (.NOISE)?",
    "id": "Menganalisis Kepadatan Spektral Noise."
  },
  {
    "en": "Apa Itu Analisis Monte Carlo (.MC)?",
    "id": "Analisis Statistik Variasi Toleransi."
  },
  {
    "en": "Apa Itu Analisis Kasus Terburuk (Worst-Case)?",
    "id": "Analisis Pada Batas Toleransi Ekstrem."
  },
  {
    "en": "Apa Itu Analisis Suhu (.TEMP)?",
    "id": "Analisis Performa Rangkaian Terhadap Suhu."
  },
  {
    "en": "Apa Itu Analisis Fungsi Alih (.TF)?",
    "id": "Menghitung Fungsi Transfer (Input Output)."
  },
  {
    "en": "Apa Itu Model Komponen (SPICE)?",
    "id": "Model Matematika Perilaku Komponen."
  },
  {
    "en": "Apa Itu Node (Simpul) 0 (SPICE)?",
    "id": "Simpul Referensi (Ground)."
  },
  {
    "en": "Apa Itu Superkonduktivitas?",
    "id": "Fenomena Hambatan Listrik Nol."
  },
  {
    "en": "Apa Itu Suhu Kritis (Tc)?",
    "id": "Suhu Transisi Menjadi Superkonduktor."
  },
  {
    "en": "Apa Itu Medan Magnet Kritis (Hc)?",
    "id": "Medan Magnet Perusak Superkonduktivitas."
  },
  {
    "en": "Apa Itu Arus Kritis (Jc)?",
    "id": "Kepadatan Arus Perusak Superkonduktivitas."
  },
  {
    "en": "Apa Itu Efek Meissner (Meissner Effect)?",
    "id": "Penolakan Sempurna Medan Magnet."
  },
  {
    "en": "Apa Itu Superkonduktor Tipe I?",
    "id": "Transisi Tajam (Satu Medan Kritis)."
  },
  {
    "en": "Contoh Superkonduktor Tipe I?",
    "id": "Merkuri, Timbal, Aluminium."
  },
  {
    "en": "Apa Itu Superkonduktor Tipe II?",
    "id": "Dua Medan Kritis (Hc1, Hc2)."
  },
  {
    "en": "Contoh Superkonduktor Tipe II?",
    "id": "Keramik (YBCO), Paduan (NbTi)."
  },
  {
    "en": "Apa Itu Keadaan Vortex (Vortex State)?",
    "id": "Penetrasi Sebagian Fluks Magnetik."
  },
  {
    "en": "Apa Kepanjangan HTS (High Temperature Superconductor)?",
    "id": "Superkonduktor Suhu Tinggi."
  },
  {
    "en": "Apa Kepanjangan LTS (Low Temperature Superconductor)?",
    "id": "Superkonduktor Suhu Rendah."
  },
  {
    "en": "Apa Itu Fluks Kuantum (Flux Quantum)?",
    "id": "Satuan Terkecil Fluks Magnetik."
  },
  {
    "en": "Apa Kepanjangan SQUID (Superconducting Quantum Interference Device)?",
    "id": "Superconducting Quantum Interference Device."
  },
  {
    "en": "Apa Aplikasi SQUID (Superconducting Quantum Interference Device)?",
    "id": "Sensor Magnetik Sangat Sensitif."
  },
  {
    "en": "Apa Itu Smith Chart?",
    "id": "Diagram Grafis Analisis Impedansi RF."
  },
  {
    "en": "Siapa Penemu Smith Chart?",
    "id": "Phillip Hagar Smith."
  },
  {
    "en": "Apa Titik Pusat Smith Chart?",
    "id": "Impedansi Tercocok (Normalized 1.0)."
  },
  {
    "en": "Apa Sumbu Horizontal Smith Chart?",
    "id": "Garis Resistansi Murni (Reaktansi Nol)."
  },
  {
    "en": "Bagian Atas Smith Chart (Reaktansi Apa)?",
    "id": "Reaktansi Induktif (Positif, +jX)."
  },
  {
    "en": "Bagian Bawah Smith Chart (Reaktansi Apa)?",
    "id": "Reaktansi Kapasitif (Negatif, -jX)."
  },
  {
    "en": "Apa Lingkaran Resistansi Konstan?",
    "id": "Lingkaran Konsentris (Pusat Di Kanan)."
  },
  {
    "en": "Apa Lengkungan Reaktansi Konstan?",
    "id": "Lengkungan Dari Tepi Luar."
  },
  {
    "en": "Apa Titik Paling Kanan Smith Chart?",
    "id": "Impedansi Tak Terhingga (Open Circuit)."
  },
  {
    "en": "Apa Titik Paling Kiri Smith Chart?",
    "id": "Impedansi Nol (Short Circuit)."
  },
  {
    "en": "Apa Itu Normalisasi (Normalization) Smith Chart?",
    "id": "Membagi Impedansi Dengan Impedansi Sistem."
  },
  {
    "en": "Apa Itu Lingkaran SWR (Standing Wave Ratio) Konstan?",
    "id": "Lingkaran Berpusat Di Titik 1.0."
  },
  {
    "en": "Apa Itu Admittance Chart (Y-Chart)?",
    "id": "Smith Chart Diputar 180 Derajat."
  },
  {
    "en": "Apa Itu Penyesuaian (Matching) Stub?",
    "id": "Teknik Penyesuaian Impedansi (Smith Chart)."
  },
  {
    "en": "Apa Itu Koefisien Pantulan (Reflection Coefficient)?",
    "id": "Rasio Gelombang Pantul Terhadap Datang."
  },
  {
    "en": "Apa Satuan dBm (Desibel Miliwatt)?",
    "id": "Level Daya Relatif 1 Miliwatt."
  },
  {
    "en": "Apa Satuan dBW (Desibel Watt)?",
    "id": "Level Daya Relatif 1 Watt."
  },
  {
    "en": "Apa Satuan dBV (Desibel Volt)?",
    "id": "Level Tegangan Relatif 1 Volt RMS."
  },
  {
    "en": "Apa Satuan dBu (Desibel Unloaded)?",
    "id": "Level Tegangan Relatif 0.775 Volt RMS."
  },
  {
    "en": "Apa Satuan dBFS (Desibel Full-Scale)?",
    "id": "Level Amplitudo Relatif Skala Penuh Digital."
  },
  {
    "en": "Apa Satuan dBi (Desibel Isotropik)?",
    "id": "Gain Antena Relatif Antena Isotropik."
  },
  {
    "en": "Apa Satuan dBd (Desibel Dipole)?",
    "id": "Gain Antena Relatif Antena Dipole."
  },
  {
    "en": "Apa Itu Satuan Phon (Loudness)?",
    "id": "Ukuran Kenyaringan Suara Subjektif."
  },
  {
    "en": "Apa Itu Satuan Sone (Loudness)?",
    "id": "Ukuran Persepsi Linear Kenyaringan Suara."
  },
  {
    "en": "1 Sone Berapa Phon?",
    "id": "Empat Puluh Phon (Pada 1 KHz)."
  },
  {
    "en": "Apa Itu Kurva Fletcher-Munson?",
    "id": "Kontur Kenyaringan Sama Pendengaran Manusia."
  },
  {
    "en": "Apa Itu Noise Bobot A (A-Weighting)?",
    "id": "Filter Penimbang (Mirip Pendengaran Manusia)."
  },
  {
    "en": "Apa Satuan Kebisingan (Noise) dBA?",
    "id": "Desibel Menggunakan Filter A-Weighting."
  },
  {
    "en": "Apa Itu Impedansi Akustik?",
    "id": "Hambatan Medium Terhadap Gelombang Suara."
  },
  {
    "en": "Apa Itu Level Audio Profesional (Line Level)?",
    "id": "Plus Empat dBu (+4 dBu)."
  },
  {
    "en": "Apa Itu Level Audio Konsumen (Line Level)?",
    "id": "Minus Sepuluh dBV (-10 dBV)."
  },
  {
    "en": "Apa Itu Start Bit (Komunikasi Asinkron)?",
    "id": "Sinyal Awal Transmisi Data (Logika 0)."
  },
  {
    "en": "Apa Itu Stop Bit (Komunikasi Asinkron)?",
    "id": "Sinyal Akhir Transmisi Data (Logika 1)."
  },
  {
    "en": "Apa Itu Keadaan Idle (Idle State) UART?",
    "id": "Kondisi Saluran Siaga (Logika Tinggi)."
  },
  {
    "en": "Apa Itu Framing Error (Kesalahan Pembingkaian)?",
    "id": "Stop Bit Tidak Terdeteksi Benar."
  },
  {
    "en": "Apa Itu Overrun Error (Kesalahan Penimpaan)?",
    "id": "Data Baru Tiba Sebelum Buffer Dibaca."
  },
  {
    "en": "Apa Itu Parity Error (Kesalahan Paritas)?",
    "id": "Jumlah Bit 1 Tidak Sesuai Paritas."
  },
  {
    "en": "Apa Itu Kode NRZ (Non-Return-to-Zero)?",
    "id": "Level Sinyal Konstan Selama Durasi Bit."
  },
  {
    "en": "Apa Itu Kode RZ (Return-to-Zero)?",
    "id": "Sinyal Kembali Ke Nol Tengah Bit."
  },
  {
    "en": "Apa Kepanjangan AMI (Alternate Mark Inversion)?",
    "id": "Alternate Mark Inversion (Kode Bipolar)."
  },
  {
    "en": "Apa Itu Inter-Symbol Interference (ISI)?",
    "id": "Distorsi Simbol Akibat Saluran."
  },
  {
    "en": "Apa Itu Efisiensi Spektral (Spectral Efficiency)?",
    "id": "Kapasitas Data Per Bandwidth (Bit/s/Hz)."
  },
  {
    "en": "Apa Itu Slot Optik (Optical Slot) Sensor?",
    "id": "Sensor Objek Pemutus Jalur Cahaya."
  },
  {
    "en": "Apa Itu Sensor Optik Reflektif?",
    "id": "Sensor Deteksi Objek (Pantulan Cahaya)."
  },
  {
    "en": "Apa Kepanjangan POF (Plastic Optical Fiber)?",
    "id": "Serat Optik Berbahan Plastik."
  },
  {
    "en": "Keunggulan POF (Plastic Optical Fiber)?",
    "id": "Murah, Fleksibel, Mudah Disambung."
  },
  {
    "en": "Apa Itu Penyambungan Fusi (Fusion Splicing)?",
    "id": "Penyambungan Serat Optik (Dilelehkan)."
  },
  {
    "en": "Apa Itu Konektor LC (Lucent Connector)?",
    "id": "Konektor Serat Optik Kecil (Umum)."
  },
  {
    "en": "Apa Itu Konektor SC (Subscriber Connector)?",
    "id": "Konektor Serat Optik Tipe Dorong-Tarik."
  },
  {
    "en": "Apa Itu Konektor ST (Straight Tip)?",
    "id": "Konektor Serat Optik Tipe Bayonet."
  },
  {
    "en": "Apa Kepanjangan OTDR (Optical Time Domain Reflectometer)?",
    "id": "Optical Time Domain Reflectometer."
  },
  {
    "en": "Apa Fungsi OTDR (Optical Time Domain Reflectometer)?",
    "id": "Menganalisis Integritas Jalur Serat Optik."
  },
  {
    "en": "Apa Kepanjangan WDM (Wavelength Division Multiplexing)?",
    "id": "Wavelength Division Multiplexing."
  },
  {
    "en": "Apa Fungsi WDM (Wavelength Division Multiplexing)?",
    "id": "Mengirim Banyak Sinyal (Panjang Gelombang Beda)."
  },
  {
    "en": "Apa Kepanjangan CWDM (Coarse WDM)?",
    "id": "Coarse Wavelength Division Multiplexing."
  },
  {
    "en": "Apa Kepanjangan DWDM (Dense WDM)?",
    "id": "Dense Wavelength Division Multiplexing."
  },
  {
    "en": "Apa Kepanjangan EDFA (Erbium Doped Fiber Amplifier)?",
    "id": "Erbium Doped Fiber Amplifier."
  },
  {
    "en": "Apa Fungsi EDFA (Erbium Doped Fiber Amplifier)?",
    "id": "Penguat Sinyal Optik Langsung."
  },
  {
    "en": "Apa Itu Jendela Transmisi (Transmission Window)?",
    "id": "Rentang Panjang Gelombang Atenuasi Rendah."
  },
  {
    "en": "Apa Itu Atenuasi Hamburan Rayleigh (Rayleigh Scattering)?",
    "id": "Hamburan Cahaya (Rugi Utama Serat)."
  },
  {
    "en": "Apa Itu Rugi Penyerapan (Absorption Loss)?",
    "id": "Penyerapan Energi Cahaya Oleh Material."
  },
  {
    "en": "Apa Itu Kestabilan BIBO (Bounded-Input Bounded-Output)?",
    "id": "Input Terbatas Hasilkan Output Terbatas."
  },
  {
    "en": "Kapan Sistem Dikatakan Stabil Asimtotik?",
    "id": "Respon Kembali Ke Nol (Tanpa Input)."
  },
  {
    "en": "Kapan Sistem Dikatakan Stabil Marginal?",
    "id": "Output Osilasi Konstan (Tidak Meredam)."
  },
  {
    "en": "Lokasi Kutub (Pole) Sistem Stabil Asimtotik?",
    "id": "Sisi Kiri Bidang-S (LHP)."
  },
  {
    "en": "Lokasi Kutub (Pole) Sistem Stabil Marginal?",
    "id": "Tepat Di Sumbu Imajiner (jω)."
  },
  {
    "en": "Lokasi Kutub (Pole) Sistem Tidak Stabil?",
    "id": "Sisi Kanan Bidang-S (RHP)."
  },
  {
    "en": "Apa Kepanjangan VSI (Voltage Source Inverter)?",
    "id": "Voltage Source Inverter."
  },
  {
    "en": "Apa Ciri VSI (Voltage Source Inverter)?",
    "id": "Input Sumber Tegangan DC (Direct Current) Kaku."
  },
  {
    "en": "Apa Kepanjangan CSI (Current Source Inverter)?",
    "id": "Current Source Inverter."
  },
  {
    "en": "Apa Ciri CSI (Current Source Inverter)?",
    "id": "Input Sumber Arus DC (Direct Current) Kaku."
  },
  {
    "en": "Apa Itu Inverter Jembatan-Penuh (Full-Bridge)?",
    "id": "Empat Saklar Elektronik."
  },
  {
    "en": "Apa Itu Inverter Jembatan-Setengah (Half-Bridge)?",
    "id": "Dua Saklar, Catu Daya Terpisah."
  },
  {
    "en": "Apa Kepanjangan SVM (Space Vector Modulation)?",
    "id": "Space Vector Modulation."
  },
  {
    "en": "Keuntungan SVM (Space Vector Modulation)?",
    "id": "Pemanfaatan Bus DC (Direct Current) Lebih Baik."
  },
  {
    "en": "Apa Itu Inverter Multi-Level (Multilevel Inverter)?",
    "id": "Inverter Output Bentuk Tangga (Multistep)."
  },
  {
    "en": "Keuntungan Inverter Multi-Level?",
    "id": "Distorsi (THD) Rendah, Tegangan Tinggi."
  },
  {
    "en": "Apa Tipe Inverter NPC (Neutral Point Clamped)?",
    "id": "Inverter Multi-Level (Penjepit Titik Netral)."
  },
  {
    "en": "Apa Tipe Inverter Cascaded H-Bridge (CHB)?",
    "id": "Inverter Multi-Level (Jembatan H Bertingkat)."
  },
  {
    "en": "Apa Tipe Inverter Flying Capacitor (FC)?",
    "id": "Inverter Multi-Level (Kapasitor Terbang)."
  },
  {
    "en": "Apa Itu Inverter Square Wave (Gelombang Kotak)?",
    "id": "Inverter Sederhana (Harmonisa Tinggi)."
  },
  {
    "en": "Apa Itu Inverter Modified Sine Wave (MSW)?",
    "id": "Gelombang Kotak Tiga Level."
  },
  {
    "en": "Apa Itu Hirarki Memori (Memory Hierarchy)?",
    "id": "Tingkatan Memori (Cepat Ke Lambat)."
  },
  {
    "en": "Urutan Hirarki Memori (Paling Cepat)?",
    "id": "Register, Cache, RAM, Penyimpanan."
  },
  {
    "en": "Apa Itu Prinsip Lokalitas (Locality of Reference)?",
    "id": "Pola Akses Memori CPU (Central Processing Unit)."
  },
  {
    "en": "Apa Itu Lokalitas Temporal (Temporal Locality)?",
    "id": "Akses Data Yang Sama Berulang Kali."
  },
  {
    "en": "Apa Itu Lokalitas Spasial (Spatial Locality)?",
    "id": "Akses Data Yang Berdekatan Lokasinya."
  },
  {
    "en": "Apa Itu Cache Hit (Trefo Cache)?",
    "id": "Data Yang Dicari Ada Di Cache."
  },
  {
    "en": "Apa Itu Cache Miss (Gagal Cache)?",
    "id": "Data Dicari Tidak Ada Di Cache."
  },
  {
    "en": "Apa Itu Cache Mapping (Pemetaan Cache)?",
    "id": "Cara RAM (Random Access Memory) Dipetakan Ke Cache."
  },
  {
    "en": "Apa Itu Pemetaan Langsung (Direct Mapping)?",
    "id": "Satu Alamat RAM (Random Access Memory) Ke Satu Lokasi Cache."
  },
  {
    "en": "Apa Itu Pemetaan Asosiatif Penuh (Fully Associative)?",
    "id": "RAM (Random Access Memory) Ke Lokasi Cache Mana Saja."
  },
  {
    "en": "Apa Itu Pemetaan Set Asosiatif (Set-Associative)?",
    "id": "Gabungan Langsung Dan Asosiatif."
  },
  {
    "en": "Apa Itu Kebijakan Penulisan (Write Policy) Cache?",
    "id": "Cara Menulis Data Baru Ke Cache."
  },
  {
    "en": "Apa Itu Write-Through (Tulis Tembus)?",
    "id": "Tulis Ke Cache Dan RAM (Random Access Memory) Bersamaan."
  },
  {
    "en": "Apa Itu Write-Back (Tulis Balik)?",
    "id": "Tulis Ke RAM (Random Access Memory) Hanya Saat Cache Dikeluarkan."
  },
  {
    "en": "Apa Itu Dirty Bit (Bit Kotor)?",
    "id": "Penanda Blok Cache Telah Diubah."
  },
  {
    "en": "Apa Itu Representasi Bilangan Sign-Magnitude?",
    "id": "Satu Bit Tanda, Sisa Magnitudo."
  },
  {
    "en": "Kelemahan Sign-Magnitude?",
    "id": "Ada Dua Representasi Nol (+0, -0)."
  },
  {
    "en": "Apa Itu Representasi Komplemen Satu (1's Complement)?",
    "id": "Inversi (NOT) Semua Bit Bilangan Positif."
  },
  {
    "en": "Apa Itu Representasi Komplemen Dua (2's Complement)?",
    "id": "Komplemen Satu Ditambah Satu."
  },
  {
    "en": "Representasi Apa Yang Umum Bilangan Bertanda?",
    "id": "Komplemen Dua (2's Complement)."
  },
  {
    "en": "Keunggulan Komplemen Dua (2's Complement)?",
    "id": "Operasi Aritmatika Lebih Sederhana."
  },
  {
    "en": "Apa Itu Arithmetic Shift Right (Geser Kanan)?",
    "id": "Membagi Dua (Mempertahankan Bit Tanda)."
  },
  {
    "en": "Apa Itu Arithmetic Shift Left (Geser Kiri)?",
    "id": "Mengalikan Dua."
  },
  {
    "en": "Apa Itu Logical Shift (Geser Logika)?",
    "id": "Mengisi Bit Kosong Dengan Nol."
  },
  {
    "en": "Apa Itu Rotate (Putar) Bit?",
    "id": "Bit Keluar Masuk Kembali Ke Ujung Lain."
  },
  {
    "en": "Apa Itu Carry (Simpanan) Penjumlahan Biner?",
    "id": "Kelebihan Hasil Penjumlahan Bit."
  },
  {
    "en": "Apa Itu Borrow (Pinjaman) Pengurangan Biner?",
    "id": "Meminjam Nilai Dari Bit Kiri."
  },
  {
    "en": "Apa Itu Overflow (Limpahan) Aritmatika?",
    "id": "Hasil Melebihi Batas Representasi Bit."
  },
  {
    "en": "Kapan Overflow (Limpahan) Terdeteksi (Komplemen 2)?",
    "id": "Carry-In Dan Carry-Out MSB (Most Significant Bit) Berbeda."
  },
  {
    "en": "Apa Itu Akurasi DMM (Digital Multimeter)?",
    "id": "Kedekatan Pengukuran Nilai Sebenarnya."
  },
  {
    "en": "Apa Itu Presisi DMM (Digital Multimeter)?",
    "id": "Keterulangan Pengukuran (Repeatability)."
  },
  {
    "en": "Apa Itu Resolusi DMM (Digital Multimeter)?",
    "id": "Digit Terkecil Yang Ditampilkan."
  },
  {
    "en": "Apa Itu Counts (Hitungan) DMM (Digital Multimeter)?",
    "id": "Jumlah Maksimum Tampilan (Contoh: 2000)."
  },
  {
    "en": "Apa Itu DMM (Digital Multimeter) 3.5 Digit?",
    "id": "Tampilan (0-1999)."
  },
  {
    "en": "Apa Itu DMM (Digital Multimeter) 4.5 Digit?",
    "id": "Tampilan (0-19999)."
  },
  {
    "en": "Apa Itu True RMS (Root Mean Square)?",
    "id": "Pengukuran RMS (Root Mean Square) Akurat Sinyal Non-Sinusoidal."
  },
  {
    "en": "Mengapa True RMS (Root Mean Square) Penting?",
    "id": "Mengukur Akurat Inverter Atau SMPS (Switch Mode Power Supply)."
  },
  {
    "en": "Apa Itu Mode Relatif (Relative Mode) DMM?",
    "id": "Mengurangi Nilai Referensi (Offset Nol)."
  },
  {
    "en": "Apa Itu Mode Min/Max DMM (Digital Multimeter)?",
    "id": "Merekam Nilai Minimum Dan Maksimum."
  },
  {
    "en": "Apa Itu Mode Peak Hold (Tahan Puncak)?",
    "id": "Merekam Puncak Sinyal Transien Cepat."
  },
  {
    "en": "Apa Itu Auto-Ranging (Rentang Otomatis)?",
    "id": "Pemilihan Batas Ukur Otomatis."
  },
  {
    "en": "Apa Itu Manual Ranging (Rentang Manual)?",
    "id": "Pemilihan Batas Ukur Manual."
  },
  {
    "en": "Apa Itu Impedansi Input Voltmeter?",
    "id": "Idealnya Tak Terhingga (Beban Rendah)."
  },
  {
    "en": "Apa Itu Beban (Loading) Voltmeter?",
    "id": "Voltmeter Mengganggu Rangkaian Diukur."
  },
  {
    "en": "Apa Itu Impedansi Internal Amperemeter?",
    "id": "Idealnya Nol Ohm."
  },
  {
    "en": "Apa Itu Zona Proteksi (Zone of Protection)?",
    "id": "Area Jangkauan Perlindungan Relai."
  },
  {
    "en": "Apa Itu Proteksi Utama (Main Protection)?",
    "id": "Proteksi Lini Pertama (Cepat)."
  },
  {
    "en": "Apa Itu Proteksi Cadangan (Backup Protection)?",
    "id": "Proteksi Lini Kedua (Jika Utama Gagal)."
  },
  {
    "en": "Apa Itu Proteksi Tumpuan (Unit Protection)?",
    "id": "Proteksi Hanya Area Spesifik (Diferensial)."
  },
  {
    "en": "Apa Itu Proteksi Non-Tumpuan (Non-Unit Protection)?",
    "id": "Proteksi Berbasis Waktu Arus (Overcurrent)."
  },
  {
    "en": "Apa Itu Relai Arah (Directional Relay)?",
    "id": "Bekerja Berdasar Arah Aliran Gangguan."
  },
  {
    "en": "Apa Itu Relai Impedansi (Impedance Relay)?",
    "id": "Mengukur Impedansi Saluran (Proteksi Jarak)."
  },
  {
    "en": "Apa Itu Relai Mho (Mho Relay)?",
    "id": "Tipe Relai Jarak (Karakteristik Lingkaran)."
  },
  {
    "en": "Apa Itu Relai Reaktansi (Reactance Relay)?",
    "id": "Tipe Relai Jarak (Hanya Ukur Reaktansi)."
  },
  {
    "en": "Apa Itu Arus Fasa (Phase Current) (3-Fasa)?",
    "id": "Arus Mengalir Pada Lilitan Beban."
  },
  {
    "en": "Apa Itu Arus Jala-Jala (Line Current) (3-Fasa)?",
    "id": "Arus Mengalir Pada Saluran Transmisi."
  },
  {
    "en": "Hubungan Arus (Beban Bintang/Y)?",
    "id": "Arus Jala-Jala Sama Dengan Arus Fasa."
  },
  {
    "en": "Hubungan Tegangan (Beban Bintang/Y)?",
    "id": "Tegangan Jala-Jala = Akar 3 Tegangan Fasa."
  },
  {
    "en": "Hubungan Tegangan (Beban Delta/Δ)?",
    "id": "Tegangan Jala-Jala Sama Dengan Tegangan Fasa."
  },
  {
    "en": "Hubungan Arus (Beban Delta/Δ)?",
    "id": "Arus Jala-Jala = Akar 3 Arus Fasa."
  },
  {
    "en": "Apa Itu Titik Netral (Neutral Point)?",
    "id": "Titik Temu Sambungan Bintang (Y)."
  },
  {
    "en": "Apa Itu Pembumian Netral (Neutral Grounding)?",
    "id": "Menghubungkan Titik Netral Ke Tanah."
  },
  {
    "en": "Apa Itu Daya Tiga Fasa Seimbang?",
    "id": "Total Daya Sesaat Konstan."
  },
  {
    "en": "Rumus Daya Aktif Tiga Fasa (P)?",
    "id": "Akar 3 * VL * IL * Cos(θ)."
  },
  {
    "en": "Rumus Daya Reaktif Tiga Fasa (Q)?",
    "id": "Akar 3 * VL * IL * Sin(θ)."
  },
  {
    "en": "Rumus Daya Semu Tiga Fasa (S)?",
    "id": "Akar 3 * VL * IL."
  },
  {
    "en": "Apa Itu Metode Dua Wattmeter (Beban Seimbang)?",
    "id": "Mengukur Total Daya Tiga Fasa."
  },
  {
    "en": "Apa Itu Faktor Puncak (Crest Factor) Sinusoida?",
    "id": "Satu Koma Empat Satu Empat (Akar 2)."
  },
  {
    "en": "Apa Itu Faktor Puncak (Crest Factor) Gelombang Kotak?",
    "id": "Satu (1)."
  },
  {
    "en": "Apa Itu Siklus Kerja (Duty Cycle) 50%?",
    "id": "Waktu ON Sama Dengan Waktu OFF."
  },
  {
    "en": "Apa Itu Tegangan Tembus (Breakdown Voltage)?",
    "id": "Tegangan Maksimum Isolator (Sebelum Gagal)."
  },
  {
    "en": "Apa Itu Medan Seragam (Uniform Field)?",
    "id": "Medan Listrik Sama Di Semua Titik."
  },
  {
    "en": "Apa Itu Medan Non-Seragam (Non-Uniform Field)?",
    "id": "Medan Listrik Berbeda (Tepi Tajam)."
  },
  {
    "en": "Apa Itu Integritas Sinyal (Signal Integrity)?",
    "id": "Kualitas Sinyal Listrik (Distorsi)."
  },
  {
    "en": "Apa Itu Refleksi (Reflection) Sinyal?",
    "id": "Sinyal Memantul Akibat Mismatch."
  },
  {
    "en": "Penyebab Refleksi (Reflection) Sinyal?",
    "id": "Ketidakcocokan Impedansi."
  },
  {
    "en": "Apa Itu Rungging (Ringing) Sinyal?",
    "id": "Osilasi Sinyal (Refleksi Berulang)."
  },
  {
    "en": "Apa Itu Overshoot Sinyal?",
    "id": "Sinyal Melebihi Level Tegangan Target."
  },
  {
    "en": "Apa Itu Undershoot Sinyal?",
    "id": "Sinyal Turun Dibawah Level Target."
  },
  {
    "en": "Apa Itu Terminasi (Termination) Saluran Transmisi?",
    "id": "Mencocokkan Impedansi (Mencegah Refleksi)."
  },
  {
    "en": "Apa Itu Terminasi Seri (Series Termination)?",
    "id": "Resistor Seri Dekat Sumber."
  },
  {
    "en": "Apa Itu Terminasi Paralel (Parallel Termination)?",
    "id": "Resistor Paralel Dekat Beban."
  },
  {
    "en": "Apa Itu Terminasi Thevenin (Thevenin Termination)?",
    "id": "Pembagi Tegangan (Ke VCC GND)."
  },
  {
    "en": "Apa Itu Terminasi AC (AC Termination)?",
    "id": "Terminasi Paralel Dengan Kapasitor Seri."
  },
  {
    "en": "Apa Itu Ground Bounce (Pantulan Ground)?",
    "id": "Fluktuasi Tegangan Referensi Ground."
  },
  {
    "en": "Penyebab Ground Bounce (Pantulan Ground)?",
    "id": "Induktansi Jalur Ground (Cepat Switching)."
  },
  {
    "en": "Apa Itu VCC (Voltage Common Collector) Sag (Layu VCC)?",
    "id": "Fluktuasi Tegangan Jalur Catu Daya."
  },
  {
    "en": "Fungsi Kapasitor Decoupling (Pelepas)?",
    "id": "Menyediakan Energi Transien Lokal."
  },
  {
    "en": "Apa Kepanjangan PDN (Power Distribution Network)?",
    "id": "Power Distribution Network (Jaringan Distribusi Daya)."
  },
  {
    "en": "Apa Impedansi PDN (Power Distribution Network) Ideal?",
    "id": "Sangat Rendah (Nol Ohm)."
  },
  {
    "en": "Apa Itu Reaktor Saturabel (Saturable Reactor)?",
    "id": "Induktor Terkendali Arus DC (Direct Current)."
  },
  {
    "en": "Prinsip Kerja Reaktor Saturabel?",
    "id": "Mengontrol Impedansi AC (Arus DC)."
  },
  {
    "en": "Apa Itu Penguat Magnetik (Magnetic Amplifier)?",
    "id": "Penguat Daya Menggunakan Reaktor Saturabel."
  },
  {
    "en": "Aplikasi Penguat Magnetik?",
    "id": "Kontrol Daya Kokoh (Tahan Radiasi)."
  },
  {
    "en": "Apa Itu Sistem Audio 70-Volt (70V)?",
    "id": "Sistem Distribusi Audio Tegangan Tinggi."
  },
  {
    "en": "Keuntungan Sistem Audio 70-Volt (70V)?",
    "id": "Kabel Panjang, Rugi Rendah, Paralel."
  },
  {
    "en": "Trafo Apa Di Sisi Penguat (70V)?",
    "id": "Trafo Step-Up."
  },
  {
    "en": "Trafo Apa Di Sisi Speaker (70V)?",
    "id": "Trafo Step-Down."
  },
  {
    "en": "Apa Itu Tap (Sadapan) Trafo Speaker?",
    "id": "Mengatur Level Daya (Watt) Speaker."
  },
  {
    "en": "Apa Itu Sistem Audio Impedansi Rendah?",
    "id": "Empat Atau Delapan Ohm (Umum)."
  },
  {
    "en": "Apa Itu Damping Factor (Faktor Redaman) Penguat?",
    "id": "Kemampuan Kontrol Gerakan Speaker."
  },
  {
    "en": "Apa Kepanjangan BTL (Bridge-Tied-Load)?",
    "id": "Bridge-Tied-Load (Mode Jembatan)."
  },
  {
    "en": "Keuntungan Mode BTL (Bridge-Tied-Load)?",
    "id": "Empat Kali Lipat Daya (Teoritis)."
  },
  {
    "en": "Apa Itu Korosi Galvanis (Galvanic Corrosion)?",
    "id": "Korosi Dua Logam Berbeda."
  },
  {
    "en": "Syarat Korosi Galvanis?",
    "id": "Dua Logam Beda, Elektrolit."
  },
  {
    "en": "Apa Itu Deret Galvanis (Galvanic Series)?",
    "id": "Urutan Potensial Logam (Aktivitas)."
  },
  {
    "en": "Logam Mana Menjadi Anoda (Korosi)?",
    "id": "Logam Kurang Mulia (Lebih Aktif)."
  },
  {
    "en": "Logam Mana Menjadi Katoda (Korosi)?",
    "id": "Logam Lebih Mulia (Kurang Aktif)."
  },
  {
    "en": "Apa Itu Anoda Korban (Sacrificial Anode)?",
    "id": "Logam Sengaja Dikorbankan (Melindungi)."
  },
  {
    "en": "Contoh Anoda Korban?",
    "id": "Seng (Zn), Aluminium (Al), Magnesium (Mg)."
  },
  {
    "en": "Apa Itu Proteksi Katodik (Cathodic Protection)?",
    "id": "Mencegah Korosi (Struktur Jadi Katoda)."
  },
  {
    "en": "Apa Itu Elektrolisis (Electrolysis)?",
    "id": "Penguraian Senyawa Akibat Arus Listrik."
  },
  {
    "en": "Apa Bunyi Hukum Faraday Elektrolisis?",
    "id": "Massa Endapan Sebanding Muatan."
  },
  {
    "en": "Kapan Metastabilitas (Metastability) Terjadi?",
    "id": "Pelanggaran Waktu Setup Atau Hold."
  },
  {
    "en": "Apa Itu Sinkroniser (Synchronizer) Dua Flip-Flop?",
    "id": "Rangkaian Pengaman Lintasan Domain Clock."
  },
  {
    "en": "Fungsi Sinkroniser Dua Flip-Flop?",
    "id": "Mengurangi Probabilitas Kegagalan Metastabil."
  },
  {
    "en": "Apa Kepanjangan MTBF (Mean Time Between Failures) Metastabilitas?",
    "id": "Waktu Rata-Rata Kegagalan Metastabil."
  },
  {
    "en": "Apa Itu Lintasan Domain Clock (CDC)?",
    "id": "Sinyal Melintas Antar Clock Berbeda."
  },
  {
    "en": "Apa Kepanjangan CDC (Clock Domain Crossing)?",
    "id": "Clock Domain Crossing."
  },
  {
    "en": "Masalah Utama CDC (Clock Domain Crossing)?",
    "id": "Metastabilitas, Kehilangan Data."
  },
  {
    "en": "Apa Itu FIFO (First-In First-Out) Asinkron?",
    "id": "Memori Buffer Antara Dua Clock."
  },
  {
    "en": "Fungsi FIFO (First-In First-Out) Asinkron?",
    "id": "Menjembatani Dua Domain Clock Berbeda."
  },
  {
    "en": "Apa Itu Penjabat Tangan (Handshaking)?",
    "id": "Protokol Sinyal Kontrol (Req/Ack)."
  },
  {
    "en": "Apa Itu Sinyal Permintaan (Request/REQ)?",
    "id": "Sinyal Data Siap (Pengirim)."
  },
  {
    "en": "Apa Itu Sinyal Pengakuan (Acknowledge/ACK)?",
    "id": "Sinyal Data Diterima (Penerima)."
  },
  {
    "en": "Apa Itu Detektor Fasa (Phase Detector)?",
    "id": "Rangkaian Pembanding Fasa Dua Sinyal."
  },
  {
    "en": "Fungsi Detektor Fasa?",
    "id": "Menghasilkan Sinyal Error (Perbedaan Fasa)."
  },
  {
    "en": "Komponen Utama PLL (Phase Locked Loop)?",
    "id": "Detektor Fasa, LPF (Low Pass Filter), VCO (Voltage Controlled Oscillator)."
  },
  {
    "en": "Apa Itu Penguncian (Lock) PLL (Phase Locked Loop)?",
    "id": "Kondisi Fasa Frekuensi Sinkron."
  },
  {
    "en": "Apa Itu Rentang Tangkap (Capture Range) PLL?",
    "id": "Rentang Frekuensi (Bisa Mulai Mengunci)."
  },
  {
    "en": "Apa Itu Rentang Kunci (Lock Range) PLL?",
    "id": "Rentang Frekuensi (Tetap Terkunci)."
  },
  {
    "en": "Apa Itu Sintesiser Frekuensi (Frequency Synthesizer)?",
    "id": "Pembangkit Frekuensi Presisi Terprogram."
  },
  {
    "en": "Prinsip Sintesiser Frekuensi (Frequency Synthesizer)?",
    "id": "PLL (Phase Locked Loop) Dengan Pembagi Frekuensi."
  },
  {
    "en": "Apa Itu Pembagi (Divider) Frekuensi?",
    "id": "Rangkaian Logika Pembagi Sinyal Clock."
  },
  {
    "en": "Apa Itu Rangkaian Prescaler (Pembagi Awal)?",
    "id": "Pembagi Frekuensi Kecepatan Tinggi (Awal)."
  },
  {
    "en": "Apa Itu Pembagi (Divider) N-Pecahan?",
    "id": "Pembagi Frekuensi (Rasio Non-Integer)."
  },
  {
    "en": "Apa Itu Phase Noise (Derau Fasa)?",
    "id": "Fluktuasi Fasa Jangka Pendek (Jitter)."
  },
  {
    "en": "Apa Itu Jitter (Getaran) Sinyal Clock?",
    "id": "Variasi Waktu Tepi Clock Ideal."
  },
  {
    "en": "Dampak Jitter (Getaran) Clock?",
    "id": "Kesalahan Waktu, Penurunan Kualitas Sinyal."
  },
  {
    "en": "Apa Itu Bilangan Titik Tetap (Fixed-Point)?",
    "id": "Representasi Bilangan (Posisi Koma Tetap)."
  },
  {
    "en": "Apa Itu Bilangan Titik Mengambang (Floating-Point)?",
    "id": "Representasi Bilangan (Posisi Koma Mengambang)."
  },
  {
    "en": "Struktur Bilangan Floating-Point?",
    "id": "Tanda (Sign), Eksponen (Exponent), Mantisa (Mantissa)."
  },
  {
    "en": "Apa Kepanjangan IEEE 754?",
    "id": "Standar Format Bilangan Floating-Point."
  },
  {
    "en": "Apa Itu Presisi Tunggal (Single Precision)?",
    "id": "Format Floating-Point 32-Bit."
  },
  {
    "en": "Apa Itu Presisi Ganda (Double Precision)?",
    "id": "Format Floating-Point 64-Bit."
  },
  {
    "en": "Apa Itu Underflow (Aritmatika)?",
    "id": "Hasil Terlalu Kecil (Mendekati Nol)."
  },
  {
    "en": "Apa Itu Normalisasi (Normalization) Floating-Point?",
    "id": "Menjaga Mantisa Dalam Rentang Standar."
  },
  {
    "en": "Apa Itu NaN (Not a Number)?",
    "id": "Hasil Operasi Aritmatika Tidak Valid."
  },
  {
    "en": "Apa Itu Tak Terhingga (Infinity) Floating-Point?",
    "id": "Hasil Melebihi Batas Maksimum."
  },
  {
    "en": "Apa Itu Gerbang Transmisi (Transmission Gate)?",
    "id": "Saklar Analog CMOS (Complementary Metal Oxide Semiconductor)."
  },
  {
    "en": "Struktur Gerbang Transmisi (Transmission Gate)?",
    "id": "PMOS (Positive Metal Oxide Semiconductor) Dan NMOS (Negative Metal Oxide Semiconductor) Paralel."
  },
  {
    "en": "Apa Itu Logika Dinamis (Dynamic Logic)?",
    "id": "Logika Digital Menggunakan Penyimpanan Muatan."
  },
  {
    "en": "Kelemahan Logika Dinamis (Dynamic Logic)?",
    "id": "Perlu Clock, Muatan Bocor."
  },
  {
    "en": "Apa Itu Logika Domino (Domino Logic)?",
    "id": "Tipe Logika Dinamis Kecepatan Tinggi."
  },
  {
    "en": "Apa Itu Logika Zipper (Ritsleting) CMOS?",
    "id": "Logika Dinamis (Variasi Logika Domino)."
  },
  {
    "en": "Apa Itu Arus Sub-Ambang (Subthreshold Current)?",
    "id": "Arus Bocor Transistor (Saat OFF)."
  },
  {
    "en": "Apa Itu Arus Bocor Gerbang (Gate Leakage)?",
    "id": "Arus Bocor Melalui Isolator Gerbang."
  },
  {
    "en": "Apa Itu Disipasi Daya Statis?",
    "id": "Konsumsi Daya Saat Rangkaian Diam (Idle)."
  },
  {
    "en": "Apa Itu Disipasi Daya Dinamis?",
    "id": "Konsumsi Daya Saat Rangkaian Beralih."
  },
  {
    "en": "Penyebab Utama Disipasi Daya Dinamis?",
    "id": "Pengisian Pengosongan Kapasitansi Parasitik."
  },
  {
    "en": "Apa Itu Penyekalaan Tegangan (Voltage Scaling)?",
    "id": "Menurunkan Tegangan (Hemat Daya)."
  },
  {
    "en": "Apa Itu Penjagaan Clock (Clock Gating)?",
    "id": "Mematikan Clock Modul Tidak Aktif."
  },
  {
    "en": "Apa Itu Penyekalaan Frekuensi (Frequency Scaling)?",
    "id": "Menurunkan Frekuensi Clock (Hemat Daya)."
  },
  {
    "en": "Apa Kepanjangan DVFS (Dynamic Voltage Frequency Scaling)?",
    "id": "Dynamic Voltage Frequency Scaling."
  },
  {
    "en": "Apa Itu Mode Tidur (Sleep Mode)?",
    "id": "Mode Operasi Daya Sangat Rendah."
  },
  {
    "en": "Apa Itu Efek Saluran Pendek (Short-Channel Effect)?",
    "id": "Efek Negatif Pengecilan Skala Transistor."
  },
  {
    "en": "Apa Kepanjangan DIBL (Drain-Induced Barrier Lowering)?",
    "id": "Drain-Induced Barrier Lowering."
  },
  {
    "en": "Apa Itu Hot Carrier Injection (HCI)?",
    "id": "Injeksi Elektron Panas (Degradasi Gerbang)."
  },
  {
    "en": "Apa Itu Latch-Up (Efek Latch-Up) CMOS?",
    "id": "Struktur Parasitik SCR (Silicon Controlled Rectifier) Aktif."
  },
  {
    "en": "Akibat Latch-Up CMOS (Complementary Metal Oxide Semiconductor)?",
    "id": "Hubung Singkat Catu Daya (Kerusakan)."
  },
  {
    "en": "Cara Mencegah Latch-Up?",
    "id": "Guard Ring, Tata Letak Cermat."
  },
  {
    "en": "Apa Itu UPS (Uninterruptible Power Supply) Tipe Offline?",
    "id": "Catu Daya Cadangan (Standby)."
  },
  {
    "en": "Apa Itu UPS (Uninterruptible Power Supply) Tipe Line-Interactive?",
    "id": "UPS (Uninterruptible Power Supply) Dengan AVR (Automatic Voltage Regulator)."
  },
  {
    "en": "Apa Itu UPS (Uninterruptible Power Supply) Tipe Online (Konversi Ganda)?",
    "id": "Daya Selalu Dari Inverter."
  },
  {
    "en": "UPS (Uninterruptible Power Supply) Tipe Apa Waktu Transfer Nol?",
    "id": "Online (Konversi Ganda)."
  },
  {
    "en": "Apa Itu Waktu Transfer (Transfer Time) UPS?",
    "id": "Waktu Pindah Ke Mode Baterai."
  },
  {
    "en": "Apa Fungsi AVR (Automatic Voltage Regulator) UPS?",
    "id": "Menstabilkan Tegangan Jala-Jala Masuk."
  },
  {
    "en": "Apa Itu Pengereman Arus Eddy (Eddy Current)?",
    "id": "Pengereman Elektromagnetik Non-Kontak."
  },
  {
    "en": "Apa Itu Levitasi Magnetik (Maglev)?",
    "id": "Mengambang Menggunakan Medan Magnet."
  },
  {
    "en": "Apa Itu Suspensi Elektrodinamik (EDS)?",
    "id": "Maglev (Magnetic Levitation) Tolakan (Superkonduktor)."
  },
  {
    "en": "Apa Itu Suspensi Elektromagnetik (EMS)?",
    "id": "Maglev (Magnetic Levitation) Tarikan (Elektromagnet Terkontrol)."
  },
  {
    "en": "Apa Itu Rugi Histeresis (Hysteresis Loss) Magnetik?",
    "id": "Energi Hilang (Panas) Akibat Magnetisasi Ulang."
  },
  {
    "en": "Apa Itu Protokol Modbus?",
    "id": "Protokol Komunikasi Serial Industri."
  },
  {
    "en": "Apa Mode Modbus RTU (Remote Terminal Unit)?",
    "id": "Mode Biner (Kompak, Cepat)."
  },
  {
    "en": "Apa Mode Modbus ASCII (American Standard Code)?",
    "id": "Mode Teks (Mudah Dibaca Manusia)."
  },
  {
    "en": "Apa Itu Modbus TCP/IP (Transmission Control Protocol)?",
    "id": "Modbus Melalui Jaringan Ethernet."
  },
  {
    "en": "Apa Itu Modbus Master (Klien)?",
    "id": "Perangkat Yang Memulai Permintaan."
  },
  {
    "en": "Apa Itu Modbus Slave (Server)?",
    "id": "Perangkat Yang Merespon Permintaan."
  },
  {
    "en": "Apa Itu Holding Register (Modbus)?",
    "id": "Area Memori Baca/Tulis (Read/Write)."
  },
  {
    "en": "Apa Itu Input Register (Modbus)?",
    "id": "Area Memori Hanya Baca (Read-Only)."
  },
  {
    "en": "Apa Itu Coil (Modbus)?",
    "id": "Output Digital (Status On/Off)."
  },
  {
    "en": "Apa Itu Discrete Input (Modbus)?",
    "id": "Input Digital (Status On/Off)."
  },
  {
    "en": "Apa Itu Profibus (Process Field Bus)?",
    "id": "Standar Fieldbus Otomasi (Siemens)."
  },
  {
    "en": "Apa Itu Profibus DP (Decentralized Periphery)?",
    "id": "Profibus Cepat (Otomasi Pabrik)."
  },
  {
    "en": "Apa Itu Profibus PA (Process Automation)?",
    "id": "Profibus (Otomasi Proses) (Aman Intrinsik)."
  },
  {
    "en": "Apa Itu Profinet (Process Field Net)?",
    "id": "Standar Industrial Ethernet (Profibus)."
  },
  {
    "en": "Apa Itu Protokol HART (Highway Addressable Remote Transducer)?",
    "id": "Digital Di Atas Sinyal 4-20mA."
  },
  {
    "en": "Apa Itu Siklus Scan PLC (Programmable Logic Controller)?",
    "id": "Baca Input, Eksekusi, Tulis Output."
  },
  {
    "en": "Apa Itu Waktu Scan PLC (Programmable Logic Controller)?",
    "id": "Waktu Menyelesaikan Satu Siklus Scan."
  },
  {
    "en": "Apa Itu Modul Input Digital PLC?",
    "id": "Menerima Sinyal Diskret (On/Off)."
  },
  {
    "en": "Apa Itu Modul Output Digital PLC?",
    "id": "Mengirim Sinyal Diskret (On/Off)."
  },
  {
    "en": "Apa Itu Modul Input Analog PLC?",
    "id": "Menerima Sinyal Kontinu (Volt/Arus)."
  },
  {
    "en": "Apa Itu Modul Output Analog PLC?",
    "id": "Mengirim Sinyal Kontinu (Volt/Arus)."
  },
  {
    "en": "Apa Itu Loop Arus (Current Loop) 4-20mA?",
    "id": "Standar Sinyal Analog Industri."
  },
  {
    "en": "Mengapa Menggunakan 4-20mA (Bukan 0-20mA)?",
    "id": "Mendeteksi Kabel Putus (Nilai 0mA)."
  },
  {
    "en": "Apa Itu Output Sinking (NPN)?",
    "id": "Modul Menyediakan Jalur Ke Ground (0V)."
  },
  {
    "en": "Apa Itu Output Sourcing (PNP)?",
    "id": "Modul Menyediakan Sumber Tegangan (+V)."
  },
  {
    "en": "Apa Itu Logika Tangga (Ladder Logic)?",
    "id": "Bahasa Pemrograman Grafis PLC (Programmable Logic Controller)."
  },
  {
    "en": "Apa Itu Rung (Anak Tangga) Ladder Logic?",
    "id": "Satu Baris Logika Horizontal."
  },
  {
    "en": "Apa Itu Relai (Relay) Internal PLC?",
    "id": "Bit Memori Internal (Penanda)."
  },
  {
    "en": "Apa Itu Timer (Pewaktu) Ladder Logic?",
    "id": "Fungsi Penunda Waktu (TON, TOF)."
  },
  {
    "en": "Apa Itu Counter (Pencacah) Ladder Logic?",
    "id": "Fungsi Penghitung Pulsa (CTU, CTD)."
  },
  {
    "en": "Apa Itu Rangkaian Latch (Pengunci) Ladder?",
    "id": "Kontak Penahan (Self-Holding Contact)."
  },
  {
    "en": "Apa Kepanjangan SCADA (Supervisory Control And Data Acquisition)?",
    "id": "Supervisory Control And Data Acquisition."
  },
  {
    "en": "Apa Kepanjangan HMI (Human Machine Interface)?",
    "id": "Human Machine Interface."
  },
  {
    "en": "Apa Kepanjangan RTU (Remote Terminal Unit)?",
    "id": "Remote Terminal Unit (Akuisisi Data Jauh)."
  },
  {
    "en": "Apa Itu Library (Pustaka) VHDL?",
    "id": "Kumpulan Paket (Package) Terkompilasi."
  },
  {
    "en": "Apa Isi Pustaka IEEE (Institute of Electrical Engineers) VHDL?",
    "id": "Paket Standar Industri (Std_Logic_1164)."
  },
  {
    "en": "Apa Itu Tipe Data STD_LOGIC?",
    "id": "Tipe Data Standar 9-Level (U, X, 0, 1, Z...)."
  },
  {
    "en": "Apa Arti Nilai 'U' (STD_LOGIC)?",
    "id": "Uninitialized (Belum Diinisialisasi)."
  },
  {
    "en": "Apa Arti Nilai 'X' (STD_LOGIC)?",
    "id": "Unknown (Konflik Atau Tidak Diketahui)."
  },
  {
    "en": "Apa Arti Nilai 'Z' (STD_LOGIC)?",
    "id": "High Impedance (Impedansi Tinggi)."
  },
  {
    "en": "Apa Itu Generic (VHDL)?",
    "id": "Parameter Konfigurasi Untuk Entitas."
  },
  {
    "en": "Apa Itu Port (VHDL)?",
    "id": "Antarmuka Input/Output Entitas."
  },
  {
    "en": "Apa Itu Pernyataan Konkuren (Concurrent)?",
    "id": "Pernyataan Dieksekusi Secara Paralel."
  },
  {
    "en": "Apa Itu Pernyataan Sekuensial (Sequential)?",
    "id": "Pernyataan Dieksekusi Berurutan (Dalam Proses)."
  },
  {
    "en": "Apa Itu Sensitivity List (Daftar Sensitivitas)?",
    "id": "Daftar Sinyal Pemicu Eksekusi Proses."
  },
  {
    "en": "Apa Fungsi 'rising_edge(clk)' (VHDL)?",
    "id": "Mendeteksi Transisi Tepi Naik Clock."
  },
  {
    "en": "Apa Itu Modul (Module) Verilog?",
    "id": "Blok Bangunan Dasar Desain Verilog."
  },
  {
    "en": "Apa Tipe Data 'wire' (Verilog)?",
    "id": "Jaring (Koneksi Fisik Antar Komponen)."
  },
  {
    "en": "Apa Tipe Data 'reg' (Verilog)?",
    "id": "Register (Variabel Penyimpan Nilai)."
  },
  {
    "en": "Apa Itu Blok 'always' (Verilog)?",
    "id": "Blok Kode (Sekuensial Atau Kombinasional)."
  },
  {
    "en": "Apa Arti '@(posedge clk)' (Verilog)?",
    "id": "Pemicu Tepi Positif (Naik) Clock."
  },
  {
    "en": "Apa Arti '@(*)' (Verilog)?",
    "id": "Pemicu Perubahan Sinyal Apapun (Kombinasional)."
  },
  {
    "en": "Apa Itu Blocking Assignment (=) (Verilog)?",
    "id": "Eksekusi Sekuensial (Memblokir Baris Berikutnya)."
  },
  {
    "en": "Apa Itu Non-Blocking Assignment (<=) (Verilog)?",
    "id": "Eksekusi Paralel (Penjadwalan Pembaruan)."
  },
  {
    "en": "Kapan Menggunakan Non-Blocking (<=)?",
    "id": "Rangkaian Sekuensial (Flip-Flop)."
  },
  {
    "en": "Kapan Menggunakan Blocking (=)?",
    "id": "Rangkaian Kombinasional (Dalam Always)."
  },
  {
    "en": "Apa Itu Parameter (Verilog)?",
    "id": "Konstanta Yang Dapat Dikonfigurasi."
  },
  {
    "en": "Apa Itu Blok 'initial' (Verilog)?",
    "id": "Eksekusi Satu Kali Di Awal Simulasi."
  },
  {
    "en": "Apa Itu Blok 'generate' (Verilog)?",
    "id": "Membuat Instansiasi Hardware Berulang."
  },
  {
    "en": "Apa Itu Elektromagnet?",
    "id": "Magnet Dihasilkan Aliran Arus Listrik."
  },
  {
    "en": "Apa Itu Reostat (Rheostat)?",
    "id": "Resistor Variabel Pengatur Arus."
  },
  {
    "en": "Perbedaan Potensiometer Dan Reostat?",
    "id": "Potensiometer (3 Kaki), Reostat (2 Kaki)."
  },
  {
    "en": "Apa Itu Trimpot (Trimmer Potentiometer)?",
    "id": "Potensiometer Kecil Untuk Kalibrasi PCB (Printed Circuit Board)."
  },
  {
    "en": "Apa Itu Potensiometer Multi-Putaran (Multiturn)?",
    "id": "Potensiometer Presisi (Banyak Putaran)."
  },
  {
    "en": "Apa Itu Taper Linear Potensiometer?",
    "id": "Perubahan Hambatan Proporsional Linear."
  },
  {
    "en": "Apa Itu Taper Logaritmik (Audio) Potensiometer?",
    "id": "Perubahan Hambatan Logaritmik (Kontrol Volume)."
  },
  {
    "en": "Apa Kepanjangan VDR (Voltage Dependent Resistor)?",
    "id": "Voltage Dependent Resistor (Varistor)."
  },
  {
    "en": "Apa Fungsi Varistor (VDR)?",
    "id": "Melindungi Rangkaian Dari Lonjakan Tegangan."
  },
  {
    "en": "Apa Itu Magnetoresistor?",
    "id": "Hambatan Berubah Akibat Medan Magnet."
  },
  {
    "en": "Apa Itu Sel Fotokonduktif (LDR)?",
    "id": "Hambatan Berubah Akibat Intensitas Cahaya."
  },
  {
    "en": "Apa Itu Torsi Cogging (Cogging Torque)?",
    "id": "Torsi Getar Motor Akibat Magnet Permanen."
  },
  {
    "en": "Apa Itu Torsi Riak (Torque Ripple)?",
    "id": "Fluktuasi Torsi Motor Saat Berputar."
  },
  {
    "en": "Apa Itu Aktuator Linear (Linear Actuator)?",
    "id": "Perangkat Penggerak Gerakan Lurus."
  },
  {
    "en": "Apa Itu Aktuator Rotary (Rotary Actuator)?",
    "id": "Perangkat Penggerak Gerakan Putar."
  },
  {
    "en": "Apa Itu Aktuator Piezoelektrik?",
    "id": "Penggerak Presisi Tinggi (Efek Piezo)."
  },
  {
    "en": "Apa Itu Aktuator Termal (Thermal Actuator)?",
    "id": "Penggerak Berbasis Pemuaian Panas."
  },
  {
    "en": "Apa Itu Kelas Tugas (Duty Rating) S1 Motor?",
    "id": "Operasi Berkelanjutan (Continuous Duty)."
  },
  {
    "en": "Apa Itu Kelas Tugas (Duty Rating) S2 Motor?",
    "id": "Operasi Waktu Singkat (Short-Time Duty)."
  },
  {
    "en": "Apa Itu Kelas Tugas (Duty Rating) S3 Motor?",
    "id": "Operasi Intermiten Periodik."
  },
  {
    "en": "Apa Itu Windowing (Jendela) Persegi?",
    "id": "Tidak Ada Pembobotan Sinyal."
  },
  {
    "en": "Apa Itu Windowing (Jendela) Hamming?",
    "id": "Jendela Pembobotan Tapered (Cosinus)."
  },
  {
    "en": "Apa Itu Windowing (Jendela) Hanning?",
    "id": "Jendela Mirip Hamming (Ujung Nol)."
  },
  {
    "en": "Apa Itu Windowing (Jendela) Blackman?",
    "id": "Jendela Lonceng (Side Lobe Rendah)."
  },
  {
    "en": "Apa Itu Kebocoran Spektral (Spectral Leakage)?",
    "id": "Penyebaran Energi Frekuensi (Analisis FFT)."
  },
  {
    "en": "Apa Itu Efek Gibbs (Gibbs Phenomenon)?",
    "id": "Osilasi Riap (Ripple) Filter Ideal."
  },
  {
    "en": "Apa Itu Zero-Padding (Pengisi Nol) FFT?",
    "id": "Menambah Resolusi Tampilan Frekuensi."
  },
  {
    "en": "Apa Itu Elektroplating (Electroplating)?",
    "id": "Proses Pelapisan Logam Dengan Listrik."
  },
  {
    "en": "Apa Itu Sel Galvanik (Galvanic Cell)?",
    "id": "Reaksi Kimia Hasilkan Listrik (Baterai)."
  },
  {
    "en": "Apa Itu Sel Elektrolitik (Electrolytic Cell)?",
    "id": "Listrik Memicu Reaksi Kimia (Elektrolisis)."
  },
  {
    "en": "Apa Anoda Dalam Sel Galvanik?",
    "id": "Elektroda Negatif (Tempat Oksidasi)."
  },
  {
    "en": "Apa Katoda Dalam Sel Galvanik?",
    "id": "Elektroda Positif (Tempat Reduksi)."
  },
  {
    "en": "Apa Anoda Dalam Sel Elektrolitik?",
    "id": "Elektroda Positif (Tempat Oksidasi)."
  },
  {
    "en": "Apa Katoda Dalam Sel Elektrolitik?",
    "id": "Elektroda Negatif (Tempat Reduksi)."
  },
  {
    "en": "Apa Itu Elektrolit (Electrolyte)?",
    "id": "Cairan Konduktif Ionik."
  },
  {
    "en": "Apa Itu Jembatan Garam (Salt Bridge)?",
    "id": "Penyeimbang Muatan Ion Antar Setengah Sel."
  },
  {
    "en": "Apa Itu Potensial Elektroda Standar?",
    "id": "Tegangan Setengah Sel Relatif Hidrogen."
  },
  {
    "en": "Apa Itu Sel Bahan Bakar (Fuel Cell)?",
    "id": "Reaksi Kimia Kontinu Hasilkan Listrik."
  },
  {
    "en": "Apa Kepanjangan PEMFC (Proton Exchange Membrane Fuel Cell)?",
    "id": "Proton Exchange Membrane Fuel Cell."
  },
  {
    "en": "Apa Kepanjangan SOFC (Solid Oxide Fuel Cell)?",
    "id": "Solid Oxide Fuel Cell."
  },
  {
    "en": "Apa Itu Jalur Mikrostrip (Microstrip Line)?",
    "id": "Saluran Transmisi PCB (Printed Circuit Board) (Satu Ground)."
  },
  {
    "en": "Apa Itu Jalur Strip (Stripline)?",
    "id": "Saluran Transmisi PCB (Printed Circuit Board) (Dua Ground)."
  },
  {
    "en": "Apa Keuntungan Jalur Strip (Stripline)?",
    "id": "Terlindung Penuh (Isolasi EMI (Electromagnetic Interference) Baik)."
  },
  {
    "en": "Apa Itu Antena Tanduk (Horn Antenna)?",
    "id": "Pemandu Gelombang Dilebarkan (Gain Tinggi)."
  },
  {
    "en": "Aplikasi Antena Tanduk (Horn Antenna)?",
    "id": "Radar, Microwave, Pengukuran RF (Radio Frequency)."
  },
  {
    "en": "Apa Itu Antena Lensa (Lens Antenna)?",
    "id": "Menggunakan Lensa Dielektrik Memfokuskan Sinyal."
  },
  {
    "en": "Apa Itu Radome (Radome)?",
    "id": "Penutup Pelindung Antena (Transparan RF)."
  },
  {
    "en": "Apa Itu Register Geser (Shift Register) SIPO?",
    "id": "Serial-In, Parallel-Out."
  },
  {
    "en": "Apa Itu Register Geser (Shift Register) PISO?",
    "id": "Parallel-In, Serial-Out."
  },
  {
    "en": "Apa Itu Register Geser (Shift Register) SISO?",
    "id": "Serial-In, Serial-Out (Penunda)."
  },
  {
    "en": "Apa Itu Register Geser (Shift Register) PIPO?",
    "id": "Parallel-In, Parallel-Out (Buffer)."
  },
  {
    "en": "Apa Itu Pencacah Cincin (Ring Counter)?",
    "id": "Register Geser Output Terhubung Input."
  },
  {
    "en": "Apa Itu Pencacah Johnson (Johnson Counter)?",
    "id": "Ring Counter Output Inversi Terhubung Input."
  },
  {
    "en": "Apa Itu Pengkodean One-Hot (One-Hot Encoding)?",
    "id": "Satu Bit Aktif (Logika 1) Sekali Waktu."
  },
  {
    "en": "Apa Itu Efek Pockels (Pockels Effect)?",
    "id": "Indeks Bias Proporsional Medan Listrik."
  },
  {
    "en": "Apa Itu Efek Kerr (Kerr Effect) Elektro-Optik?",
    "id": "Indeks Bias Proporsional Kuadrat Medan Listrik."
  },
  {
    "en": "Apa Itu Modulator Pockels Cell?",
    "id": "Modulator Cahaya Berbasis Efek Pockels."
  },
  {
    "en": "Apa Itu Kristal Cair (Liquid Crystal)?",
    "id": "Material Fasa Antara Cair Padat."
  },
  {
    "en": "Prinsip Kerja LCD (Liquid Crystal Display)?",
    "id": "Mengontrol Polarisasi Cahaya Medan Listrik."
  },
  {
    "en": "Apa Kepanjangan PMT (Photomultiplier Tube)?",
    "id": "Photomultiplier Tube (Tabung Pelipat Ganda Foton)."
  },
  {
    "en": "Apa Fungsi PMT (Photomultiplier Tube)?",
    "id": "Sensor Deteksi Cahaya Sangat Lemah."
  },
  {
    "en": "Apa Itu Dinoda (Dynode) PMT?",
    "id": "Elektroda Internal Pengganda Elektron."
  },
  {
    "en": "Apa Itu Efek Fotolistrik?",
    "id": "Pelepasan Elektron Akibat Foton."
  },
  {
    "en": "Apa Itu Fotokatoda (Photocathode)?",
    "id": "Permukaan Pemancar Elektron (Efek Fotolistrik)."
  },
  {
    "en": "Apa Itu Konverter Matriks (Matrix Converter)?",
    "id": "Konverter AC (Alternating Current) Ke AC (Alternating Current) Langsung."
  },
  {
    "en": "Keuntungan Konverter Matriks (Matrix Converter)?",
    "id": "Tanpa Kapasitor DC (Direct Current) Link (Kompak)."
  },
  {
    "en": "Apa Itu Konverter Z-Source (Z-Source Converter)?",
    "id": "Konverter DC-DC (Direct Current) (Bisa Buck/Boost)."
  },
  {
    "en": "Apa Ciri Konverter Z-Source (Z-Source Converter)?",
    "id": "Jaringan Impedansi (LC) Unik."
  },
  {
    "en": "Apa Itu Inverter Resonansi (Resonant Inverter)?",
    "id": "Inverter Menggunakan Resonansi LC (Inductor-Capacitor)."
  },
  {
    "en": "Tujuan Inverter Resonansi (Resonant Inverter)?",
    "id": "Mencapai Switching Lunak (ZVS (Zero Voltage Switching)/ZCS (Zero Current Switching))."
  },
  {
    "en": "Apa Itu Kesalahan (Error) Linearitas (Linearity Error)?",
    "id": "Deviasi Maksimum Dari Garis Lurus."
  },
  {
    "en": "Apa Itu Kesalahan (Error) Histeresis (Hysteresis Error)?",
    "id": "Perbedaan Output (Input Naik Vs Turun)."
  },
  {
    "en": "Apa Itu Kesalahan (Error) Titik Nol (Zero Offset)?",
    "id": "Output Ada Saat Input Seharusnya Nol."
  },
  {
    "en": "Apa Itu Kesalahan (Error) Span (Gain Error)?",
    "id": "Perbedaan Kemiringan (Slope) Kurva Ideal."
  },
  {
    "en": "Apa Itu Waktu Pemulihan (Recovery Time) Sensor?",
    "id": "Waktu Sensor Kembali Normal (Setelah Jenuh)."
  },
  {
    "en": "Apa Itu Sinyal Analog Standar Tegangan?",
    "id": "Nol Hingga Sepuluh Volt (0-10V)."
  },
  {
    "en": "Apa Itu Sinyal Analog Standar Arus?",
    "id": "Empat Hingga Dua Puluh Miliampere (4-20mA)."
  },
  {
    "en": "Keuntungan Sinyal Arus 4-20mA?",
    "id": "Kebal Noise, Deteksi Kabel Putus."
  },
  {
    "en": "Apa Itu Resistor Shunt (Sinyal 4-20mA)?",
    "id": "Mengubah Sinyal Arus Ke Tegangan."
  },
  {
    "en": "Apa Itu Isolator Loop (Loop Isolator) 4-20mA?",
    "id": "Mengisolasi Rangkaian (Mencegah Ground Loop)."
  },
  {
    "en": "Apa Itu Sistem Dua Kabel (2-Wire)?",
    "id": "Sensor Mendapat Daya Dari Loop Arus."
  },
  {
    "en": "Apa Itu Sistem Tiga Kabel (3-Wire)?",
    "id": "Daya Terpisah, Sinyal Common Ground."
  },
  {
    "en": "Apa Itu Sistem Empat Kabel (4-Wire)?",
    "id": "Daya Terpisah, Sinyal Terisolasi Penuh."
  },
  {
    "en": "Apa Itu Pembumian Reaktor (Reactor Grounding)?",
    "id": "Netral Ke Tanah Lewat Reaktor (Induktor)."
  },
  {
    "en": "Apa Itu Pembumian Resistor (Resistor Grounding)?",
    "id": "Netral Ke Tanah Lewat Resistor."
  },
  {
    "en": "Apa Itu Sistem Impedansi Tinggi (Grounding)?",
    "id": "Membatasi Arus Gangguan Sangat Rendah."
  },
  {
    "en": "Apa Itu Sistem Impedansi Rendah (Grounding)?",
    "id": "Membatasi Arus Gangguan (Ratusan Ampere)."
  },
  {
    "en": "Apa Itu Sistem Solid (Solidly Grounded)?",
    "id": "Netral Langsung Ke Tanah (Impedansi Nol)."
  },
  {
    "en": "Apa Itu Sistem Tak Ditanahkan (Ungrounded)?",
    "id": "Netral Terisolasi (Kopling Kapasitif)."
  },
  {
    "en": "Kelemahan Sistem Tak Ditanahkan (Ungrounded)?",
    "id": "Sulit Deteksi Gangguan, Tegangan Lebih Transien."
  },
  {
    "en": "Apa Itu Tegangan Lebih Transien (Transient Overvoltage)?",
    "id": "Lonjakan Tegangan Sesaat (Switching, Petir)."
  },
  {
    "en": "Apa Itu Mode Kegagalan (Failure Mode) Hubung Singkat?",
    "id": "Komponen Gagal Menjadi Hubung Singkat."
  },
  {
    "en": "Apa Itu Mode Kegagalan (Failure Mode) Rangkaian Terbuka?",
    "id": "Komponen Gagal Menjadi Rangkaian Terbuka."
  },
  {
    "en": "Mode Gagal Umum Kapasitor Elco?",
    "id": "Hubung Singkat Atau Kering (ESR (Equivalent Series Resistance) Tinggi)."
  },
  {
    "en": "Apa Itu Mode Kegagalan (Failure Mode) Dioda?",
    "id": "Hubung Singkat (Short Circuit)."
  },
  {
    "en": "Apa Itu Mode Kegagalan (Failure Mode) Resistor?",
    "id": "Rangkaian Terbuka (Open Circuit)."
  },
  {
    "en": "Apa Itu Mode Gagal Sekring (Fuse)?",
    "id": "Selalu Rangkaian Terbuka (Open Circuit)."
  },
  {
    "en": "Apa Itu Bilangan Biner (Binary)?",
    "id": "Sistem Bilangan Basis Dua (0, 1)."
  },
  {
    "en": "Apa Itu Bilangan Oktal (Octal)?",
    "id": "Sistem Bilangan Basis Delapan (0-7)."
  },
  {
    "en": "Apa Itu Bilangan Desimal (Decimal)?",
    "id": "Sistem Bilangan Basis Sepuluh (0-9)."
  },
  {
    "en": "Apa Itu Bilangan Heksadesimal (Hexadecimal)?",
    "id": "Sistem Bilangan Basis Enam Belas (0-9, A-F)."
  },
  {
    "en": "Apa Kepanjangan BCD (Binary Coded Decimal)?",
    "id": "Binary Coded Decimal."
  },
  {
    "en": "Bagaimana Representasi BCD (Binary Coded Decimal)?",
    "id": "Empat Bit Biner Per Digit Desimal."
  },
  {
    "en": "Apa Itu Kode Gray (Gray Code)?",
    "id": "Hanya Satu Bit Berubah Tiap Langkah."
  },
  {
    "en": "Keuntungan Kode Gray (Gray Code)?",
    "id": "Mengurangi Error Transisi (Encoder)."
  },
  {
    "en": "Apa Itu Kode ASCII (American Standard Code)?",
    "id": "Kode Standar Representasi Karakter Teks."
  },
  {
    "en": "Berapa Bit Kode ASCII (American Standard Code) Standar?",
    "id": "Tujuh Bit."
  },
  {
    "en": "Apa Itu Unicode (Unicode)?",
    "id": "Standar Pengkodean Karakter Global."
  },
  {
    "en": "Apa Itu UTF-8 (Unicode Transformation Format)?",
    "id": "Pengkodean Unicode (Panjang Variabel)."
  },
  {
    "en": "Apa Itu Encoder (Penyandi) Digital?",
    "id": "Mengubah Input Aktif Menjadi Kode Biner."
  },
  {
    "en": "Apa Itu Decoder (Pengurai Sandi) Digital?",
    "id": "Mengubah Kode Biner Menjadi Output Aktif."
  },
  {
    "en": "Apa Itu Multiplexer (MUX)?",
    "id": "Memilih Satu Input Ke Satu Output."
  },
  {
    "en": "Apa Itu Demultiplexer (DEMUX)?",
    "id": "Mengarahkan Satu Input Ke Banyak Output."
  },
  {
    "en": "Apa Itu Saluran Pemilih (Select Lines)?",
    "id": "Input Kontrol Pemilih MUX (Multiplexer) DEMUX (Demultiplexer)."
  },
  {
    "en": "Apa Itu Saklar Analog (Analog Switch)?",
    "id": "IC (Integrated Circuit) MUX (Multiplexer) DEMUX (Demultiplexer) Untuk Sinyal Analog."
  },
  {
    "en": "Apa Itu Kapasitor Bulk (Bulk Capacitor)?",
    "id": "Kapasitor Penyimpan Energi (Ripple Rendah)."
  },
  {
    "en": "Apa Itu Kapasitor Bypass (Bypass Capacitor)?",
    "id": "Kapasitor Filter Noise (Frekuensi Tinggi)."
  },
  {
    "en": "Di Mana Kapasitor Bypass Dipasang?",
    "id": "Sedekat Mungkin Pin VCC (Voltage Common Collector) IC (Integrated Circuit)."
  },
  {
    "en": "Apa Itu Kapasitor Kopling (Coupling Capacitor)?",
    "id": "Melewatkan AC (Alternating Current), Memblokir DC (Direct Current)."
  },
  {
    "en": "Apa Itu Kapasitor Decoupling (Decoupling Capacitor)?",
    "id": "Nama Lain Kapasitor Bypass."
  },
  {
    "en": "Apa Itu Induktor RF (Radio Frequency) Choke (Sumbat)?",
    "id": "Memblokir Sinyal RF (Radio Frequency), Melewatkan DC (Direct Current)."
  },
  {
    "en": "Apa Itu Ferrite Bead (Manik Ferit)?",
    "id": "Filter Supresi Noise Frekuensi Tinggi."
  },
  {
    "en": "Apa Itu Impedansi Terkendali (Controlled Impedance)?",
    "id": "Impedansi Jalur PCB (Printed Circuit Board) Presisi."
  },
  {
    "en": "Mengapa Impedansi Terkendali Penting?",
    "id": "Mencegah Refleksi Sinyal Frekuensi Tinggi."
  },
  {
    "en": "Apa Itu Pasangan Diferensial (Differential Pair)?",
    "id": "Dua Jalur Sinyal (Fasa Berlawanan)."
  },
  {
    "en": "Keuntungan Pasangan Diferensial (Differential Pair)?",
    "id": "Sangat Kebal Terhadap Noise (EMI)."
  },
  {
    "en": "Apa Itu PCB (Printed Circuit Board) Stack-Up (Tumpukan)?",
    "id": "Susunan Lapisan Konduktor Dielektrik PCB."
  },
  {
    "en": "Apa Itu Microvia (Via Mikro)?",
    "id": "Via (Lubang Tembus) Diameter Sangat Kecil (Laser)."
  },
  {
    "en": "Apa Itu Via-in-Pad (Via Dalam Pad)?",
    "id": "Via (Lubang Tembus) Di Dalam Pad SMT (Surface Mount Technology)."
  },
  {
    "en": "Apa Itu Aspect Ratio (Rasio Aspek) Via?",
    "id": "Rasio Kedalaman Lubang Terhadap Diameter."
  },
  {
    "en": "Apa Itu Kapasitansi Parasitik Via?",
    "id": "Kapasitansi Tak Diinginkan Akibat Via."
  },
  {
    "en": "Apa Itu Induktansi Parasitik Via?",
    "id": "Induktansi Tak Diinginkan Akibat Via."
  },
  {
    "en": "Apa Itu Pentanahan (Grounding) Titik Tunggal?",
    "id": "Semua Ground Terhubung Satu Titik Fisik."
  },
  {
    "en": "Kapan Pentanahan (Grounding) Titik Tunggal Digunakan?",
    "id": "Sistem Frekuensi Rendah (Audio)."
  },
  {
    "en": "Apa Itu Pentanahan (Grounding) Multi-Titik?",
    "id": "Ground Terhubung Di Banyak Titik."
  },
  {
    "en": "Kapan Pentanahan (Grounding) Multi-Titik Digunakan?",
    "id": "Sistem Frekuensi Tinggi (RF)."
  },
  {
    "en": "Apa Itu Pentanahan (Grounding) Hibrida (Hybrid)?",
    "id": "Gabungan Titik Tunggal Dan Multi-Titik."
  },
  {
    "en": "Apa Itu Pentanahan (Grounding) Sasis (Chassis)?",
    "id": "Koneksi Ground Rangkaian Ke Casing Logam."
  },
  {
    "en": "Apa Itu Grounding (Pentanahan) Tipe Bintang (Star)?",
    "id": "Pentanahan Titik Tunggal (Bentuk Bintang)."
  },
  {
    "en": "Apa Itu Loop Referensi (Reference Loop) Sinyal?",
    "id": "Jalur Lengkap Sinyal Dan Ground Kembali."
  },
  {
    "en": "Mengapa Area Loop Referensi Harus Kecil?",
    "id": "Mengurangi Induktansi (Radiasi EMI (Electromagnetic Interference))."
  },
  {
    "en": "Apa Itu Kapasitor Decoupling (Decoupling Capacitor)?",
    "id": "Menyediakan Arus Transien Lokal (Bypass)."
  },
  {
    "en": "Apa Itu Metode Penyetelan (Tuning) Ziegler-Nichols?",
    "id": "Metode Empiris Penyetelan PID (Proportional Integral Derivative)."
  },
  {
    "en": "Apa Metode Loop Terbuka (Open-Loop) ZN?",
    "id": "Respon Kurva-S (Reaksi Proses)."
  },
  {
    "en": "Apa Metode Loop Tertutup (Closed-Loop) ZN?",
    "id": "Osilasi Berkelanjutan (Gain Ultimate)."
  },
  {
    "en": "Apa Itu Gain Ultimate (Ku)?",
    "id": "Gain (Penguatan) Menyebabkan Osilasi Stabil."
  },
  {
    "en": "Apa Itu Periode Ultimate (Pu)?",
    "id": "Periode Osilasi Pada Gain (Penguatan) Ultimate."
  },
  {
    "en": "Rumus Kp (Kontrol P) Metode Loop Tertutup?",
    "id": "Kp = 0.5 * Ku."
  },
  {
    "en": "Rumus Kp (Kontrol PI) Metode Loop Tertutup?",
    "id": "Kp = 0.45 * Ku."
  },
  {
    "en": "Rumus Ti (Kontrol PI) Metode Loop Tertutup?",
    "id": "Ti = Pu / 1.2."
  },
  {
    "en": "Rumus Kp (Kontrol PID) Metode Loop Tertutup?",
    "id": "Kp = 0.6 * Ku."
  },
  {
    "en": "Rumus Ti (Kontrol PID) Metode Loop Tertutup?",
    "id": "Ti = Pu / 2.0."
  },
  {
    "en": "Rumus Td (Kontrol PID) Metode Loop Tertutup?",
    "id": "Td = Pu / 8.0."
  },
  {
    "en": "Apa Kepanjangan TDMA (Time Division Multiple Access)?",
    "id": "Time Division Multiple Access."
  },
  {
    "en": "Apa Prinsip TDMA (Time Division Multiple Access)?",
    "id": "Membagi Akses Saluran Berdasar Slot Waktu."
  },
  {
    "en": "Apa Kepanjangan FDMA (Frequency Division Multiple Access)?",
    "id": "Frequency Division Multiple Access."
  },
  {
    "en": "Apa Prinsip FDMA (Frequency Division Multiple Access)?",
    "id": "Membagi Akses Saluran Berdasar Pita Frekuensi."
  },
  {
    "en": "Apa Kepanjangan CDMA (Code Division Multiple Access)?",
    "id": "Code Division Multiple Access."
  },
  {
    "en": "Apa Prinsip CDMA (Code Division Multiple Access)?",
    "id": "Menggunakan Kode Unik (Spread Spectrum)."
  },
  {
    "en": "Apa Itu Kode Walsh (Walsh Code)?",
    "id": "Kode Ortogonal (Digunakan CDMA (Code Division Multiple Access))."
  },
  {
    "en": "Apa Itu Faktor Penyebaran (Spreading Factor) CDMA?",
    "id": "Rasio Laju Chip Terhadap Laju Data."
  },
  {
    "en": "Apa Kepanjangan OFDM (Orthogonal Frequency Division Multiplexing)?",
    "id": "Orthogonal Frequency Division Multiplexing."
  },
  {
    "en": "Apa Prinsip OFDM (Orthogonal Frequency Division Multiplexing)?",
    "id": "Banyak Sub-Carrier (Pembawa) Ortogonal."
  },
  {
    "en": "Keuntungan OFDM (Orthogonal Frequency Division Multiplexing)?",
    "id": "Efisien Spektral, Tahan Multipath."
  },
  {
    "en": "Apa Itu Interval Penjaga (Guard Interval) OFDM?",
    "id": "Jeda Waktu Antar Simbol."
  },
  {
    "en": "Apa Itu Awalan Siklik (Cyclic Prefix)?",
    "id": "Salinan Akhir Simbol (Di Awal Interval Penjaga)."
  },
  {
    "en": "Fungsi Awalan Siklik (Cyclic Prefix)?",
    "id": "Mengatasi Inter-Symbol Interference (ISI)."
  },
  {
    "en": "Apa Kepanjangan OFDMA (Orthogonal Frequency Division Multiple Access)?",
    "id": "Orthogonal Frequency Division Multiple Access."
  },
  {
    "en": "Prinsip OFDMA (Orthogonal Frequency Division Multiple Access)?",
    "id": "OFDM (Orthogonal Frequency Division Multiplexing) Multi-Pengguna."
  },
  {
    "en": "Apa Itu Dupleks (Duplexing)?",
    "id": "Metode Komunikasi Dua Arah."
  },
  {
    "en": "Apa Kepanjangan FDD (Frequency Division Duplex)?",
    "id": "Dupleks Pembagian Frekuensi (Kirim Terima Beda F)."
  },
  {
    "en": "Apa Kepanjangan TDD (Time Division Duplex)?",
    "id": "Dupleks Pembagian Waktu (Kirim Terima Beda Waktu)."
  },
  {
    "en": "Apa Itu Batas Waktu Setup (Setup Time)?",
    "id": "Data Stabil Sebelum Tepi Clock."
  },
  {
    "en": "Apa Itu Batas Waktu Hold (Hold Time)?",
    "id": "Data Stabil Setelah Tepi Clock."
  },
  {
    "en": "Apa Pelanggaran Setup (Setup Violation)?",
    "id": "Data Berubah Terlalu Dekat Sebelum Clock."
  },
  {
    "en": "Apa Pelanggaran Hold (Hold Violation)?",
    "id": "Data Berubah Terlalu Cepat Setelah Clock."
  },
  {
    "en": "Akibat Pelanggaran Setup/Hold?",
    "id": "Metastabilitas (Keluaran Tidak Jelas)."
  },
  {
    "en": "Apa Itu Clock Skew (Kemiringan Clock)?",
    "id": "Perbedaan Waktu Tiba Clock (Beda Jalur)."
  },
  {
    "en": "Apa Itu Clock Jitter (Getaran Clock)?",
    "id": "Variasi Periode Clock (Satu Jalur)."
  },
  {
    "en": "Apa Itu Tunda Propagasi (Propagation Delay)?",
    "id": "Waktu Sinyal Lewati Gerbang (Tpd)."
  },
  {
    "en": "Apa Tunda Kontaminasi (Contamination Delay)?",
    "id": "Waktu Minimum Sinyal Lewati Gerbang (Tcd)."
  },
  {
    "en": "Apa Itu Analisis Jalur Kritis (Critical Path)?",
    "id": "Jalur Tunda Propagasi Terpanjang."
  },
  {
    "en": "Apa Itu Frekuensi Operasi Maksimum (Fmax)?",
    "id": "Ditentukan Oleh Jalur Kritis."
  },
  {
    "en": "Apa Itu Batas (Slack) Setup?",
    "id": "Selisih Waktu Tiba Data (Setup)."
  },
  {
    "en": "Apa Itu Batas (Slack) Hold?",
    "id": "Selisih Waktu Tiba Data (Hold)."
  },
  {
    "en": "Apa Kepanjangan PZT (Lead Zirconate Titanate)?",
    "id": "Lead Zirconate Titanate."
  },
  {
    "en": "Apa Sifat Utama PZT (Lead Zirconate Titanate)?",
    "id": "Material Piezoelektrik Kuat."
  },
  {
    "en": "Apa Itu Barium Titanat (BaTiO3)?",
    "id": "Material Piezoelektrik (Bebas Timbal)."
  },
  {
    "en": "Apa Itu Kuarsa (Quartz) (SiO2)?",
    "id": "Kristal Piezoelektrik Sangat Stabil."
  },
  {
    "en": "Aplikasi Kuarsa (Quartz)?",
    "id": "Osilator Kristal (Penentu Waktu)."
  },
  {
    "en": "Apa Kepanjangan PVDF (Polyvinylidene Fluoride)?",
    "id": "Polivinilidena Fluorida (Polimer Fleksibel Piezoelektrik)."
  },
  {
    "en": "Apa Itu Bahan Piroelektrik?",
    "id": "Hasilkan Listrik Akibat Perubahan Suhu."
  },
  {
    "en": "Aplikasi Bahan Piroelektrik?",
    "id": "Sensor Gerak (PIR (Passive Infrared))."
  },
  {
    "en": "Apa Itu Bahan Ferroelektrik?",
    "id": "Polarisasi Listrik Spontan (Bisa Dibalik)."
  },
  {
    "en": "Apa Itu Histeresis Ferroelektrik?",
    "id": "Kurva Polarisasi Vs Medan Listrik."
  },
  {
    "en": "Aplikasi Bahan Ferroelektrik?",
    "id": "FRAM (Ferroelectric RAM), Kapasitor Presisi."
  },
  {
    "en": "Apa Kepanjangan FRAM (Ferroelectric RAM)?",
    "id": "Ferroelectric Random Access Memory."
  },
  {
    "en": "Apa Itu Efek Triboelektrik?",
    "id": "Listrik Statis Akibat Gesekan."
  },
  {
    "en": "Apa Itu Noise Johnson-Nyquist?",
    "id": "Noise Termal (Gerakan Elektron)."
  },
  {
    "en": "Noise Termal Bergantung Pada Apa?",
    "id": "Suhu Dan Bandwidth."
  },
  {
    "en": "Apa Itu Noise Tembakan (Shot Noise)?",
    "id": "Noise Akibat Aliran Arus Diskret."
  },
  {
    "en": "Noise Tembakan Bergantung Pada Apa?",
    "id": "Arus DC (Direct Current) Rata-Rata."
  },
  {
    "en": "Apa Itu Noise Kedipan (Flicker Noise) (1/f)?",
    "id": "Noise Frekuensi Rendah."
  },
  {
    "en": "Apa Itu Noise Fasa (Phase Noise)?",
    "id": "Jitter (Getaran) Sinyal Domain Frekuensi."
  },
  {
    "en": "Apa Itu Angka Noise (Noise Figure) (NF)?",
    "id": "Ukuran Degradasi SNR (Signal-to-Noise Ratio) Perangkat."
  },
  {
    "en": "Apa Itu Suhu Noise (Noise Temperature)?",
    "id": "Representasi Daya Noise (Kelvin)."
  },
  {
    "en": "Apa Kepanjangan ENOB (Effective Number of Bits)?",
    "id": "Effective Number of Bits."
  },
  {
    "en": "Apa Arti ENOB (Effective Number of Bits) ADC?",
    "id": "Resolusi Aktual ADC (Analog to Digital Converter) (Termasuk Noise)."
  },
  {
    "en": "Apa Kepanjangan SINAD (Signal-to-Noise and Distortion)?",
    "id": "Signal-to-Noise and Distortion Ratio."
  },
  {
    "en": "Apa Kepanjangan SFDR (Spurious Free Dynamic Range)?",
    "id": "Spurious Free Dynamic Range."
  },
  {
    "en": "Apa Arti SFDR (Spurious Free Dynamic Range)?",
    "id": "Rasio Sinyal Ke Harmonisa Palsu Terkuat."
  },
  {
    "en": "Apa Itu Efek Seebeck (Seebeck Effect)?",
    "id": "Beda Suhu Hasilkan Tegangan Listrik."
  },
  {
    "en": "Apa Efek Dasar Termokopel?",
    "id": "Efek Seebeck (Seebeck Effect)."
  },
  {
    "en": "Apa Itu Efek Peltier (Peltier Effect)?",
    "id": "Arus Listrik Hasilkan Transfer Panas."
  },
  {
    "en": "Apa Efek Dasar Pendingin Termoelektrik?",
    "id": "Efek Peltier (Peltier Effect)."
  },
  {
    "en": "Apa Itu Efek Thomson (Thomson Effect)?",
    "id": "Arus Listrik Lewati Konduktor (Beda Suhu)."
  },
  {
    "en": "Apa Kepanjangan MPPT (Maximum Power Point Tracking)?",
    "id": "Maximum Power Point Tracking."
  },
  {
    "en": "Apa Tujuan MPPT (Maximum Power Point Tracking)?",
    "id": "Memaksimalkan Panen Daya Panel Surya."
  },
  {
    "en": "Apa Itu Titik Daya Maksimum (MPP)?",
    "id": "Titik Operasi (V I) Daya Output Maksimal."
  },
  {
    "en": "Mengapa MPP (Maximum Power Point) Panel Surya Berubah?",
    "id": "Akibat Iradiansi Dan Suhu Berubah."
  },
  {
    "en": "Apa Itu Algoritma P&O (Perturb and Observe)?",
    "id": "Algoritma MPPT (Perturbasi Dan Observasi)."
  },
  {
    "en": "Apa Itu Algoritma Incremental Conductance (IC)?",
    "id": "Algoritma MPPT (Konduktansi Inkremental)."
  },
  {
    "en": "Apa Itu Kurva P-V (Daya-Tegangan) Panel Surya?",
    "id": "Grafik Karakteristik Daya Terhadap Tegangan."
  },
  {
    "en": "Apa Itu Kurva I-V (Arus-Tegangan) Panel Surya?",
    "id": "Grafik Karakteristik Arus Terhadap Tegangan."
  },
  {
    "en": "Apa Itu Tegangan Rangkaian Terbuka (Voc)?",
    "id": "Tegangan Panel Surya Tanpa Beban."
  },
  {
    "en": "Apa Itu Arus Hubung Singkat (Isc)?",
    "id": "Arus Panel Surya (Hubung Singkat)."
  },
  {
    "en": "Apa Itu Faktor Isi (Fill Factor) (FF)?",
    "id": "Ukuran Kualitas Kinerja Sel Surya."
  },
  {
    "en": "Rumus Faktor Isi (Fill Factor) (FF)?",
    "id": "Pmax Dibagi (Voc Kali Isc)."
  },
  {
    "en": "Efek Suhu Naik Pada Voc (Tegangan Rangkaian Terbuka)?",
    "id": "Tegangan Voc (Tegangan Rangkaian Terbuka) Turun."
  },
  {
    "en": "Efek Iradiansi Naik Pada Isc (Arus Hubung Singkat)?",
    "id": "Arus Isc (Arus Hubung Singkat) Naik Linear."
  },
  {
    "en": "Apa Itu Dioda Bypass (Panel Surya)?",
    "id": "Melindungi Sel Surya Dari Bayangan."
  },
  {
    "en": "Apa Itu Dioda Blokir (Blocking Diode)?",
    "id": "Mencegah Arus Balik Ke Panel (Malam)."
  },
  {
    "en": "Apa Itu Solar Charge Controller (SCC)?",
    "id": "Pengatur Pengisian Baterai Panel Surya."
  },
  {
    "en": "Apa Tipe SCC (Solar Charge Controller) PWM (Pulse Width Modulation)?",
    "id": "Kontroler Pengisian Tipe PWM (Pulse Width Modulation)."
  },
  {
    "en": "Apa Tipe SCC (Solar Charge Controller) MPPT (Maximum Power Point Tracking)?",
    "id": "Kontroler Pengisian (Sudah Termasuk MPPT)."
  },
  {
    "en": "Mana Lebih Efisien (PWM/MPPT)?",
    "id": "Kontroler MPPT (Maximum Power Point Tracking)."
  },
  {
    "en": "Apa Itu Bahaya (Hazard) Pipelining?",
    "id": "Kondisi Mencegah Eksekusi Instruksi Berikutnya."
  },
  {
    "en": "Apa Tiga Jenis Bahaya (Hazard) Pipelining?",
    "id": "Struktural, Data, Dan Kontrol."
  },
  {
    "en": "Apa Itu Bahaya (Hazard) Struktural?",
    "id": "Dua Instruksi Butuh Sumber Daya Sama."
  },
  {
    "en": "Apa Itu Bahaya (Hazard) Data?",
    "id": "Instruksi Bergantung Hasil Instruksi Sebelumnya."
  },
  {
    "en": "Apa Itu Bahaya (Hazard) Kontrol (Cabang)?",
    "id": "Instruksi Percabangan (Branch) (Aliran Berubah)."
  },
  {
    "en": "Apa Kepanjangan RAW (Read After Write)?",
    "id": "Read After Write (Dependensi Data Sebenarnya)."
  },
  {
    "en": "Apa Kepanjangan WAR (Write After Read)?",
    "id": "Write After Read (Anti-Dependensi)."
  },
  {
    "en": "Apa Kepanjangan WAW (Write After Write)?",
    "id": "Write After Write (Dependensi Output)."
  },
  {
    "en": "Apa Solusi Bahaya (Hazard) Struktural?",
    "id": "Duplikasi Sumber Daya (Hardware)."
  },
  {
    "en": "Apa Itu Stalling (Stall) Pipelining?",
    "id": "Menghentikan Pipelining (Memasukkan Gelembung)."
  },
  {
    "en": "Apa Itu Gelembung (Bubble) Pipelining?",
    "id": "Instruksi NOP (No Operation) (Mengisi Jeda)."
  },
  {
    "en": "Apa Itu Penerusan (Forwarding) Data?",
    "id": "Mengirim Hasil ALU (Arithmetic Logic Unit) Langsung Ke Input."
  },
  {
    "en": "Apa Nama Lain Penerusan (Forwarding)?",
    "id": "Bypassing (Pintasan)."
  },
  {
    "en": "Apa Itu Penamaan Ulang Register (Register Renaming)?",
    "id": "Solusi Bahaya (Hazard) WAW (Write After Write) Dan WAR (Write After Read)."
  },
  {
    "en": "Apa Itu Prediksi Cabang (Branch Prediction)?",
    "id": "Solusi Bahaya (Hazard) Kontrol."
  },
  {
    "en": "Apa Itu Prediksi Cabang (Branch) Statis?",
    "id": "Prediksi Cabang (Selalu Diambil/Tidak)."
  },
  {
    "en": "Apa Itu Prediksi Cabang (Branch) Dinamis?",
    "id": "Prediksi Berdasar Riwayat Eksekusi."
  },
  {
    "en": "Apa Itu Penalti Cabang (Branch Penalty)?",
    "id": "Siklus Clock Hilang Akibat Salah Prediksi."
  },
  {
    "en": "Apa Itu Slot Tunda Cabang (Branch Delay Slot)?",
    "id": "Instruksi Setelah Cabang (Selalu Dieksekusi)."
  },
  {
    "en": "Apa Itu Eksekusi Spekulatif (Speculative Execution)?",
    "id": "Eksekusi Instruksi (Sebelum Prediksi Pasti)."
  },
  {
    "en": "Ada Berapa Persamaan Maxwell?",
    "id": "Empat Persamaan Fundamental."
  },
  {
    "en": "Apa Hukum Gauss Listrik (Bentuk Diferensial)?",
    "id": "Divergensi D = Kerapatan Muatan (Rho)."
  },
  {
    "en": "Apa Hukum Gauss Magnetisme (Bentuk Diferensial)?",
    "id": "Divergensi B = Nol."
  },
  {
    "en": "Apa Arti Divergensi B = Nol?",
    "id": "Monopol Magnetik Tidak Ada."
  },
  {
    "en": "Apa Hukum Faraday (Bentuk Diferensial)?",
    "id": "Curl E = - (Perubahan B Waktu)."
  },
  {
    "en": "Apa Hukum Ampere-Maxwell (Bentuk Diferensial)?",
    "id": "Curl H = J + (Perubahan D Waktu)."
  },
  {
    "en": "Apa Simbol Divergensi (Divergence)?",
    "id": "Operator Del Titik (∇ ⋅ )."
  },
  {
    "en": "Apa Simbol Curl (Putaran)?",
    "id": "Operator Del Silang (∇ × )."
  },
  {
    "en": "Apa Simbol Kerapatan Arus Konduksi (J)?",
    "id": "J (Kerapatan Arus)."
  },
  {
    "en": "Apa Simbol Kerapatan Muatan Volume (ρv)?",
    "id": "Rho-v (Muatan Per Volume)."
  },
  {
    "en": "Apa Itu Kondisi Batas (Boundary) Konduktor Sempurna (PEC)?",
    "id": "Medan E Tangensial = Nol."
  },
  {
    "en": "Apa Itu Persamaan Gelombang (Wave Equation)?",
    "id": "Turunan Dari Persamaan Maxwell."
  },
  {
    "en": "Apa Itu Vektor Poynting (Poynting Vector) (S)?",
    "id": "Vektor Aliran Daya Elektromagnetik."
  },
  {
    "en": "Apa Rumus Vektor Poynting (S)?",
    "id": "S = E Silang H (E × H)."
  },
  {
    "en": "Apa Satuan Vektor Poynting (S)?",
    "id": "Watt Per Meter Persegi (W/m²)."
  },
  {
    "en": "Apa Itu Mode Kuasi-Statis (Quasi-Static)?",
    "id": "Medan Berubah Lambat (Panjang Gelombang Besar)."
  },
  {
    "en": "Apa Itu Biosensor?",
    "id": "Alat Analisis Biologis (Sinyal Listrik)."
  },
  {
    "en": "Apa Itu Elemen Bioreseptor?",
    "id": "Komponen Biologis Pendeteksi (Enzim)."
  },
  {
    "en": "Apa Itu Transduser (Biosensor)?",
    "id": "Mengubah Respon Biologis Ke Sinyal Ukur."
  },
  {
    "en": "Apa Itu Biosensor Amperometrik?",
    "id": "Mengukur Arus Hasil Reaksi Biokimia."
  },
  {
    "en": "Contoh Biosensor Amperometrik?",
    "id": "Sensor Glukosa Darah."
  },
  {
    "en": "Apa Itu Biosensor Potensiometrik?",
    "id": "Mengukur Potensial (Tegangan) Reaksi."
  },
  {
    "en": "Apa Kepanjangan ISFET (Ion-Sensitive Field Effect Transistor)?",
    "id": "Ion-Sensitive Field Effect Transistor."
  },
  {
    "en": "Apa Itu Sinyal EKG (Elektrokardiogram)?",
    "id": "Sinyal Listrik Aktivitas Jantung."
  },
  {
    "en": "Apa Itu Sinyal EEG (Elektroensefalogram)?",
    "id": "Sinyal Listrik Aktivitas Otak."
  },
  {
    "en": "Apa Itu Sinyal EMG (Elektromiogram)?",
    "id": "Sinyal Listrik Aktivitas Otot."
  },
  {
    "en": "Apa Itu Elektroda (Biosinyal)?",
    "id": "Transduser Konduktif (Tubuh Ke Sirkuit)."
  },
  {
    "en": "Apa Itu Elektroda Ag/AgCl (Perak/Perak Klorida)?",
    "id": "Elektroda Referensi Umum Biosinyal."
  },
  {
    "en": "Apa Itu Impedansi Kulit (Skin Impedance)?",
    "id": "Hambatan Listrik Permukaan Kulit."
  },
  {
    "en": "Mengapa CMRR (Common Mode Rejection Ratio) Tinggi Penting (Biosinyal)?",
    "id": "Menolak Noise Common-Mode (50/60 Hz)."
  },
  {
    "en": "Apa Itu Filter Notch (Biosinyal)?",
    "id": "Menghilangkan Interferensi Jala-Jala (50/60 Hz)."
  },
  {
    "en": "Apa Itu Keamanan Listrik Medis?",
    "id": "Proteksi Pasien Staf (Arus Bocor)."
  },
  {
    "en": "Apa Itu Makrosyok (Macroshock)?",
    "id": "Sengatan Arus Masuk Melalui Kulit."
  },
  {
    "en": "Apa Itu Mikrosyok (Microshock)?",
    "id": "Sengatan Arus Masuk Langsung Jantung."
  },
  {
    "en": "Batas Arus Aman Mikrosyok (Microshock)?",
    "id": "Sangat Rendah (Mikroampere)."
  },
  {
    "en": "Apa Itu Peralatan Medis Tipe CF (Cardiac Float)?",
    "id": "Proteksi Tertinggi (Kontak Langsung Jantung)."
  },
  {
    "en": "Apa Itu Peralatan Medis Tipe BF (Body Float)?",
    "id": "Proteksi Kontak Tubuh (Non-Jantung)."
  },
  {
    "en": "Apa Itu Peralatan Medis Tipe B (Body)?",
    "id": "Proteksi Paling Dasar (Kurang Ketat)."
  },
  {
    "en": "Apa Itu Arus Fibrilasi Ventrikel?",
    "id": "Arus Penyebab Jantung Bergetar (Fatal)."
  },
  {
    "en": "Apa Itu Isolasi Fungsional (Functional Insulation)?",
    "id": "Isolasi Agar Rangkaian Bekerja."
  },
  {
    "en": "Apa Itu Isolasi Dasar (Basic Insulation)?",
    "id": "Isolasi Dasar Pencegah Sengatan."
  },
  {
    "en": "Apa Itu Isolasi Ganda (Double Insulation)?",
    "id": "Isolasi Dasar Ditambah Isolasi Tambahan."
  },
  {
    "en": "Apa Itu Isolasi Tambahan (Supplementary Insulation)?",
    "id": "Isolasi Cadangan (Jika Dasar Gagal)."
  },
  {
    "en": "Apa Itu Isolasi Diperkuat (Reinforced Insulation)?",
    "id": "Satu Isolasi Setara Isolasi Ganda."
  },
  {
    "en": "Apa Itu Sistem Tenaga Radial?",
    "id": "Distribusi Satu Arah (Sederhana)."
  },
  {
    "en": "Apa Itu Sistem Tenaga Cincin (Ring)?",
    "id": "Distribusi Loop Tertutup (Lebih Andal)."
  },
  {
    "en": "Apa Itu Penutup Balik Otomatis (Recloser)?",
    "id": "CB (Circuit Breaker) Menutup Otomatis (Gangguan Temporer)."
  },
  {
    "en": "Apa Itu Sekering (Fuse) Pelepas (Drop-Out)?",
    "id": "Sekring (Fuse) Jaringan Distribusi (Terbuka Fisik)."
  },
  {
    "en": "Apa Itu Lightning Arrester (Penangkal Petir)?",
    "id": "Pelindung Jaringan Dari Surja Petir."
  },
  {
    "en": "Apa Itu Tegangan Tembus (Breakdown) Udara?",
    "id": "Sekitar 30 KV (Kilovolt) Per CM (Centimeter) (Kering)."
  },
  {
    "en": "Apa Itu Jarak Euclidean (Euclidean Distance)?",
    "id": "Jarak Lurus Antar Titik Konstelasi."
  },
  {
    "en": "Apa Itu Kode Bipolar (Bipolar Coding)?",
    "id": "Representasi Logika (+V, -V, 0V)."
  },
  {
    "en": "Apa Itu Kode Manchester Diferensial?",
    "id": "Transisi (Tengah Bit) = 0, Tanpa Transisi = 1."
  },
  {
    "en": "Apa Itu Diagram Voronoi (Voronoi Diagram)?",
    "id": "Pembagian Area Deteksi Simbol Konstelasi."
  },
  {
    "en": "Apa Itu Resistansi Spreading (Penyebaran)?",
    "id": "Hambatan Material Semikonduktor (Bulk)."
  },
  {
    "en": "Apa Itu Kontak Ohm (Ohmic Contact)?",
    "id": "Sambungan Logam-Semikonduktor Hambatan Rendah."
  },
  {
    "en": "Apa Itu Kontak Schottky (Schottky Contact)?",
    "id": "Sambungan Logam-Semikonduktor (Menyearahkan)."
  },
  {
    "en": "Apa Satuan SI (Sistem Internasional) Untuk Muatan?",
    "id": "Coulomb (C)."
  },
  {
    "en": "Apa Satuan SI (Sistem Internasional) Untuk Tegangan?",
    "id": "Volt (V)."
  },
  {
    "en": "Apa Satuan SI (Sistem Internasional) Untuk Arus?",
    "id": "Ampere (A)."
  },
  {
    "en": "Apa Satuan SI (Sistem Internasional) Untuk Daya?",
    "id": "Watt (W)."
  },
  {
    "en": "Apa Satuan SI (Sistem Internasional) Untuk Energi?",
    "id": "Joule (J)."
  },
  {
    "en": "Apa Satuan SI (Sistem Internasional) Untuk Hambatan?",
    "id": "Ohm (Ω)."
  },
  {
    "en": "Apa Satuan SI (Sistem Internasional) Untuk Kapasitansi?",
    "id": "Farad (F)."
  },
  {
    "en": "Apa Satuan SI (Sistem Internasional) Untuk Induktansi?",
    "id": "Henry (H)."
  },
  {
    "en": "Apa Satuan SI (Sistem Internasional) Untuk Frekuensi?",
    "id": "Hertz (Hz)."
  },
  {
    "en": "Apa Satuan SI (Sistem Internasional) Untuk Fluks Magnetik?",
    "id": "Weber (Wb)."
  },
  {
    "en": "Apa Satuan SI (Sistem Internasional) Untuk Kerapatan Fluks Magnetik?",
    "id": "Tesla (T)."
  },
  {
    "en": "Apa Satuan SI (Sistem Internasional) Untuk Konduktansi?",
    "id": "Siemens (S)."
  },
  {
    "en": "Satu Coulomb Setara Muatan Apa?",
    "id": "Muatan Elektron (e) Kali Jumlahnya."
  },
  {
    "en": "Berapa Nilai Muatan Elementer (e)?",
    "id": "1.602 x 10 Pangkat -19 Coulomb."
  },
  {
    "en": "Satu Volt Didefinisikan Sebagai Apa?",
    "id": "Satu Joule Per Coulomb (J/C)."
  },
  {
    "en": "Satu Ampere Didefinisikan Sebagai Apa?",
    "id": "Satu Coulomb Per Detik (C/s)."
  },
  {
    "en": "Satu Watt Didefinisikan Sebagai Apa?",
    "id": "Satu Joule Per Detik (J/s)."
  },
  {
    "en": "Satu Ohm Didefinisikan Sebagai Apa?",
    "id": "Satu Volt Per Ampere (V/A)."
  },
  {
    "en": "Satu Farad Didefinisikan Sebagai Apa?",
    "id": "Satu Coulomb Per Volt (C/V)."
  },
  {
    "en": "Satu Henry Didefinisikan Sebagai Apa?",
    "id": "Satu Volt-Detik Per Ampere (V·s/A)."
  },
  {
    "en": "Apa Itu Simbol Skematik Resistor?",
    "id": "Garis Zig-Zag Atau Kotak."
  },
  {
    "en": "Apa Simbol Skematik Kapasitor Non-Polar?",
    "id": "Dua Garis Paralel Sejajar."
  },
  {
    "en": "Apa Simbol Skematik Kapasitor Polar (Elco)?",
    "id": "Garis Lurus Dan Garis Lengkung (+)."
  },
  {
    "en": "Apa Simbol Skematik Induktor?",
    "id": "Garis Melingkar (Kumparan)."
  },
  {
    "en": "Apa Simbol Skematik Sumber Tegangan DC (Direct Current)?",
    "id": "Garis Panjang Pendek (+/-)."
  },
  {
    "en": "Apa Simbol Skematik Sumber Tegangan AC (Alternating Current)?",
    "id": "Lingkaran Dengan Gelombang Sinus."
  },
  {
    "en": "Apa Simbol Skematik Sumber Arus?",
    "id": "Lingkaran Dengan Panah."
  },
  {
    "en": "Apa Simbol Skematik Dioda?",
    "id": "Segitiga Dengan Garis Penghalang."
  },
  {
    "en": "Apa Simbol Skematik LED (Light Emitting Diode)?",
    "id": "Simbol Dioda Dengan Panah Cahaya Keluar."
  },
  {
    "en": "Apa Simbol Skematik Dioda Zener?",
    "id": "Simbol Dioda Garis Z (Zig-Zag)."
  },
  {
    "en": "Apa Simbol Skematik Transistor BJT (Bipolar Junction Transistor) NPN?",
    "id": "Basis, Kolektor, Panah Emitor Keluar."
  },
  {
    "en": "Apa Simbol Skematik Transistor BJT (Bipolar Junction Transistor) PNP?",
    "id": "Basis, Kolektor, Panah Emitor Masuk."
  },
  {
    "en": "Apa Simbol Skematik MOSFET (Metal Oxide Semiconductor FET) N-Channel?",
    "id": "Gate, Drain, Panah Source Masuk."
  },
  {
    "en": "Apa Simbol Skematik MOSFET (Metal Oxide Semiconductor FET) P-Channel?",
    "id": "Gate, Drain, Panah Source Keluar."
  },
  {
    "en": "Apa Simbol Skematik Transformator (Trafo)?",
    "id": "Dua Kumparan Induktor (Garis Paralel)."
  },
  {
    "en": "Apa Simbol Skematik Saklar SPST (Single Pole Single Throw)?",
    "id": "Dua Terminal Saklar Sederhana."
  },
  {
    "en": "Apa Simbol Skematik Saklar SPDT (Single Pole Double Throw)?",
    "id": "Satu Input, Dua Output Pilihan."
  },
  {
    "en": "Apa Simbol Skematik Gerbang AND?",
    "id": "Bentuk D (Lurus Kiri, Lengkung Kanan)."
  },
  {
    "en": "Apa Simbol Skematik Gerbang OR?",
    "id": "Bentuk Bulan Sabit (Lengkung Kiri Kanan)."
  },
  {
    "en": "Apa Simbol Skematik Gerbang NOT (Inverter)?",
    "id": "Segitiga Dengan Lingkaran Kecil."
  },
  {
    "en": "Apa Simbol Skematik Gerbang NAND?",
    "id": "Gerbang AND (Bentuk D) Lingkaran Kecil."
  },
  {
    "en": "Apa Simbol Skematik Gerbang NOR?",
    "id": "Gerbang OR (Bentuk Sabit) Lingkaran Kecil."
  },
  {
    "en": "Apa Simbol Skematik Gerbang XOR (Exclusive OR)?",
    "id": "Gerbang OR (Bentuk Sabit) Garis Ganda Kiri."
  },
  {
    "en": "Apa Simbol Skematik Op-Amp (Operational Amplifier)?",
    "id": "Segitiga (Dua Input, Satu Output)."
  },
  {
    "en": "Apa Simbol Skematik Ground (Pentanahan) Bumi?",
    "id": "Tiga Garis Horizontal Mengerucut."
  },
  {
    "en": "Apa Simbol Skematik Ground (Pentanahan) Sasis?",
    "id": "Segitiga Kosong (Rangka Logam)."
  },
  {
    "en": "Apa Simbol Skematik Ground (Pentanahan) Digital?",
    "id": "Segitiga Garis (Ground (Pentanahan) Bersih)."
  },
  {
    "en": "Apa Simbol Skematik Sekring (Fuse)?",
    "id": "Kotak (Garis Lewat) Atau Zig-Zag (Lama)."
  },
  {
    "en": "Apa Simbol Skematik Speaker (Loudspeaker)?",
    "id": "Kotak (Bentuk Speaker)."
  },
  {
    "en": "Apa Simbol Skematik Mikrofon (Microphone)?",
    "id": "Lingkaran (Garis Datar, Bentuk Mikrofon)."
  },
  {
    "en": "Apa Itu Analisis FMEA (Failure Mode and Effects Analysis)?",
    "id": "Analisis Mode Kegagalan Efeknya."
  },
  {
    "en": "Apa Kepanjangan FMECA (Failure Mode, Effects, and Criticality Analysis)?",
    "id": "Failure Mode, Effects, Criticality Analysis."
  },
  {
    "en": "Apa Itu Analisis FTA (Fault Tree Analysis)?",
    "id": "Analisis Pohon Kesalahan."
  },
  {
    "en": "Pendekatan FTA (Fault Tree Analysis) (Top-Down/Bottom-Up)?",
    "id": "Top-Down (Dari Kegagalan Puncak)."
  },
  {
    "en": "Pendekatan FMEA (Failure Mode and Effects Analysis) (Top-Down/Bottom-Up)?",
    "id": "Bottom-Up (Dari Komponen)."
  },
  {
    "en": "Apa Itu Batas Kepercayaan (Confidence Level)?",
    "id": "Tingkat Keyakinan Statistik."
  },
  {
    "en": "Apa Itu Distribusi Weibull (Weibull Distribution)?",
    "id": "Distribusi Statistik Analisis Keandalan."
  },
  {
    "en": "Apa Itu Distribusi Eksponensial (Kegagalan)?",
    "id": "Model Laju Kegagalan Konstan."
  },
  {
    "en": "Apa Itu Faktor Percepatan (Acceleration Factor)?",
    "id": "Rasio Peningkatan Laju Kegagalan Uji."
  },
  {
    "en": "Apa Itu Model Arrhenius?",
    "id": "Model Kegagalan Terkait Suhu."
  },
  {
    "en": "Apa Itu Uji HALT (Highly Accelerated Life Test)?",
    "id": "Uji Umur Dipercepat (Mencari Titik Rusak)."
  },
  {
    "en": "Apa Itu Uji HASS (Highly Accelerated Stress Screen)?",
    "id": "Uji Saring Stres Dipercepat (Produksi)."
  },
  {
    "en": "Apa Itu Derating (Penurunan Rating) Komponen?",
    "id": "Operasi Komponen Dibawah Rating Maksimal."
  },
  {
    "en": "Tujuan Derating (Penurunan Rating)?",
    "id": "Meningkatkan Keandalan Umur Komponen."
  },
  {
    "en": "Apa Itu Elektromigrasi (Electromigration)?",
    "id": "Pergerakan Logam Konduktor Akibat Arus."
  },
  {
    "en": "Dampak Elektromigrasi (Electromigration)?",
    "id": "Kegagalan Sirkuit (Jalur Terbuka)."
  },
  {
    "en": "Apa Itu Dendrite (Dendrit) Listrik?",
    "id": "Pertumbuhan Struktur Logam (Hubung Singkat)."
  },
  {
    "en": "Apa Itu Whiskering (Kumis) Timah?",
    "id": "Pertumbuhan Filamen Timah (Hubung Singkat)."
  },
  {
    "en": "Apa Kepanjangan ESD (Electrostatic Discharge)?",
    "id": "Pelepasan Muatan Listrik Statis."
  },
  {
    "en": "Apa Itu Model HBM (Human Body Model) ESD?",
    "id": "Model ESD (Electrostatic Discharge) Dari Tubuh Manusia."
  },
  {
    "en": "Apa Itu Model MM (Machine Model) ESD?",
    "id": "Model ESD (Electrostatic Discharge) Dari Mesin (Logam)."
  },
  {
    "en": "Apa Itu Model CDM (Charged Device Model) ESD?",
    "id": "Model ESD (Electrostatic Discharge) Perangkat Terisi Muatan."
  },
  {
    "en": "Apa Itu Dioda TVS (Transient Voltage Suppressor)?",
    "id": "Dioda Pelindung Lonjakan Tegangan Transien."
  },
  {
    "en": "Apa Itu Varistor MOV (Metal Oxide Varistor)?",
    "id": "Resistor Variabel Pelindung Lonjakan Tegangan."
  },
  {
    "en": "Apa Itu GDT (Gas Discharge Tube)?",
    "id": "Tabung Gas Pelindung Surja Tinggi."
  },
  {
    "en": "Apa Itu Crowbar Circuit (Rangkaian Linggis)?",
    "id": "Proteksi Hubung Singkat Paksa (SCR)."
  },
  {
    "en": "Apa Itu Clamping Circuit (Rangkaian Penjepit)?",
    "id": "Proteksi Pembatas Level Tegangan."
  },
  {
    "en": "Perbedaan Crowbar Dan Clamping?",
    "id": "Crowbar (Short), Clamping (Batas)."
  },
  {
    "en": "Apa Itu Polyfuse (Sekring PTC)?",
    "id": "Sekring Resetable (Hambatan Naik Suhu)."
  },
  {
    "en": "Apa Itu Tegangan Tahan (Withstand Voltage)?",
    "id": "Tegangan Maksimum Uji Isolasi."
  },
  {
    "en": "Apa Itu Logika IIL (Integrated Injection Logic)?",
    "id": "Logika Bipolar Kepadatan Tinggi (Kuno)."
  },
  {
    "en": "Apa Itu Logika DTL (Diode-Transistor Logic)?",
    "id": "Logika (Dioda Input, Transistor Output)."
  },
  {
    "en": "Apa Itu Logika RTL (Resistor-Transistor Logic)?",
    "id": "Logika (Resistor Input, Transistor Output)."
  },
  {
    "en": "Apa Itu Logika HTL (High Threshold Logic)?",
    "id": "Logika (Tahan Noise Tinggi) Industri."
  },
  {
    "en": "Apa Itu Gerbang Logika Dinamis?",
    "id": "Logika (Menyimpan Data Kapasitor Sesaat)."
  },
  {
    "en": "Apa Itu Logika NML (NMOS Logic)?",
    "id": "Logika Berbasis Transistor NMOS (Negative Metal Oxide Semiconductor) Saja."
  },
  {
    "en": "Apa Itu Logika PMOS (PMOS Logic)?",
    "id": "Logika Berbasis Transistor PMOS (Positive Metal Oxide Semiconductor) Saja."
  },
  {
    "en": "Apa Itu Logika BiCMOS (Bipolar-CMOS)?",
    "id": "Gabungan Kecepatan Bipolar Daya Rendah CMOS (Complementary Metal Oxide Semiconductor)."
  },
  {
    "en": "Apa Itu Logika Tiga Keadaan (Tri-State)?",
    "id": "Output (Tinggi, Rendah, Impedansi Tinggi)."
  },
  {
    "en": "Apa Itu Gerbang (Gate) Array?",
    "id": "IC (Integrated Circuit) Semikustom (Gerbang Dasar)."
  },
  {
    "en": "Apa Kepanjangan ASIC (Application Specific Integrated Circuit)?",
    "id": "Application Specific Integrated Circuit."
  },
  {
    "en": "Apa Itu ASIC (Application Specific Integrated Circuit) Full-Custom?",
    "id": "Desain IC (Integrated Circuit) Penuh (Semua Lapisan)."
  },
  {
    "en": "Apa Itu ASIC (Application Specific Integrated Circuit) Standard-Cell?",
    "id": "Desain IC (Integrated Circuit) Blok Logika Standar."
  },
  {
    "en": "Apa Itu ASIC (Application Specific Integrated Circuit) Gate-Array?",
    "id": "Desain IC (Integrated Circuit) Interkoneksi Lapisan Atas."
  },
  {
    "en": "Apa Kepanjangan SoC (System on a Chip)?",
    "id": "System on a Chip."
  },
  {
    "en": "Apa Isi SoC (System on a Chip)?",
    "id": "CPU (Central Processing Unit), Memori, Periferal (Satu Chip)."
  },
  {
    "en": "Apa Kepanjangan SiP (System in a Package)?",
    "id": "System in a Package."
  },
  {
    "en": "Apa Itu SiP (System in a Package)?",
    "id": "Gabungan Beberapa Die (Chip) Satu Kemasan."
  },
  {
    "en": "Apa Itu Finite State Machine (FSM)?",
    "id": "Model Komputasi Abstrak (State Berhingga)."
  },
  {
    "en": "Apa Itu State (Keadaan) FSM (Finite State Machine)?",
    "id": "Kondisi Operasi Sistem Saat Tertentu."
  },
  {
    "en": "Apa Itu Transisi (Transition) FSM (Finite State Machine)?",
    "id": "Perpindahan Antar State (Akibat Input)."
  },
  {
    "en": "Bagaimana Output Moore Machine Ditentukan?",
    "id": "Hanya Berdasarkan State Saat Ini."
  },
  {
    "en": "Bagaimana Output Mealy Machine Ditentukan?",
    "id": "Berdasarkan State Saat Ini Dan Input."
  },
  {
    "en": "Mana Yang Berpotensi Glitch (Kutu) Output?",
    "id": "Mealy Machine (Asinkron Input)."
  },
  {
    "en": "Apa Itu State Assignment (Penetapan Keadaan)?",
    "id": "Pemberian Kode Biner Unik Setiap State."
  },
  {
    "en": "Apa Itu State Minimization (Minimisasi Keadaan)?",
    "id": "Mengurangi Jumlah State (Fungsi Setara)."
  },
  {
    "en": "Apa Itu Filter Harmonisa (Harmonic Filter)?",
    "id": "Rangkaian Peredam Frekuensi Harmonisa."
  },
  {
    "en": "Apa Itu Filter Harmonisa Pasif?",
    "id": "Filter (RLC (Resistor-Inductor-Capacitor)) Menyesuaikan Frekuensi Harmonisa."
  },
  {
    "en": "Apa Itu Filter Harmonisa Aktif (AHF)?",
    "id": "Inverter Pembatal Arus Harmonisa."
  },
  {
    "en": "Apa Itu Filter Harmonisa Hibrida?",
    "id": "Gabungan Filter Pasif Dan Aktif."
  },
  {
    "en": "Apa Itu Trafo K-Factor (K-Rated)?",
    "id": "Trafo Tahan Panas Beban Harmonisa."
  },
  {
    "en": "Apa Itu Trafo Zigzag (Zigzag Transformer)?",
    "id": "Menekan Harmonisa Urutan Nol (Netral)."
  },
  {
    "en": "Apa Kepanjangan DVR (Dynamic Voltage Restorer)?",
    "id": "Dynamic Voltage Restorer."
  },
  {
    "en": "Apa Fungsi DVR (Dynamic Voltage Restorer)?",
    "id": "Injeksi Tegangan (Koreksi Sag Swell)."
  },
  {
    "en": "Apa Kepanjangan D-STATCOM (Distribution STATCOM)?",
    "id": "Distribution Static Synchronous Compensator."
  },
  {
    "en": "Apa Fungsi D-STATCOM (Distribution STATCOM)?",
    "id": "Kompensasi Daya Reaktif (Kualitas Daya)."
  },
  {
    "en": "Apa Kepanjangan UPQC (Unified Power Quality Conditioner)?",
    "id": "Unified Power Quality Conditioner."
  },
  {
    "en": "Apa Fungsi UPQC (Unified Power Quality Conditioner)?",
    "id": "Kompensasi Seri Shunt (Lengkap)."
  },
  {
    "en": "Apa Itu Vektor Keadaan (State Vector) (x)?",
    "id": "Kumpulan Variabel Keadaan Sistem."
  },
  {
    "en": "Apa Itu Vektor Input (Input Vector) (u)?",
    "id": "Kumpulan Sinyal Input Kontrol."
  },
  {
    "en": "Apa Itu Vektor Output (Output Vector) (y)?",
    "id": "Kumpulan Sinyal Output Sistem."
  },
  {
    "en": "Apa Itu Matriks Keadaan (State Matrix) (A)?",
    "id": "Matriks Dinamika Internal Sistem."
  },
  {
    "en": "Apa Itu Matriks Input (Input Matrix) (B)?",
    "id": "Matriks Hubungan Input Ke Keadaan."
  },
  {
    "en": "Apa Itu Matriks Output (Output Matrix) (C)?",
    "id": "Matriks Hubungan Keadaan Ke Output."
  },
  {
    "en": "Apa Itu Matriks Umpan (Feedthrough Matrix) (D)?",
    "id": "Matriks Hubungan Langsung Input Output."
  },
  {
    "en": "Apa Itu Persamaan Keadaan (State Equation)?",
    "id": "Persamaan Diferensial (x dot = Ax + Bu)."
  },
  {
    "en": "Apa Itu Persamaan Output (Output Equation)?",
    "id": "Persamaan Output (y = Cx + Du)."
  },
  {
    "en": "Apa Itu Observator (Observer) Luenberger?",
    "id": "Estimator Keadaan Berbasis Model Penuh."
  },
  {
    "en": "Apa Itu Filter Kalman (Kalman Filter)?",
    "id": "Estimator Keadaan Optimal (Stokastik/Noise)."
  },
  {
    "en": "Apa Itu Penempatan Kutub (Pole Placement)?",
    "id": "Desain Kontrol (Menentukan Lokasi Kutub)."
  },
  {
    "en": "Apa Kepanjangan LQR (Linear Quadratic Regulator)?",
    "id": "Linear Quadratic Regulator."
  },
  {
    "en": "Apa Tujuan Kontrol LQR (Linear Quadratic Regulator)?",
    "id": "Kontrol Optimal (Minimasi Fungsi Biaya)."
  },
  {
    "en": "Apa Itu Fungsi Biaya (Cost Function)?",
    "id": "Fungsi Optimasi (Error Dan Upaya Kontrol)."
  },
  {
    "en": "Apa Itu Matriks Keterkendalian (Controllability Matrix)?",
    "id": "Matriks Uji Keterkendalian Sistem."
  },
  {
    "en": "Apa Itu Matriks Keteramatan (Observability Matrix)?",
    "id": "Matriks Uji Keteramatan Sistem."
  },
  {
    "en": "Apa Kepanjangan BAW (Bulk Acoustic Wave) Filter?",
    "id": "Bulk Acoustic Wave Filter."
  },
  {
    "en": "Kapan Filter BAW (Bulk Acoustic Wave) Digunakan?",
    "id": "Aplikasi RF (Radio Frequency) (Frekuensi Sangat Tinggi)."
  },
  {
    "en": "Apa Itu Referensi Celah Pita (Bandgap Reference)?",
    "id": "Sumber Referensi Tegangan Stabil Suhu."
  },
  {
    "en": "Apa Itu Sel (Cell) Brokaw?",
    "id": "Desain Sirkuit Referensi Celah Pita."
  },
  {
    "en": "Apa Itu Pembatas Arus (Current Limiting)?",
    "id": "Sirkuit Proteksi Arus Output Berlebih."
  },
  {
    "en": "Apa Itu Pembatas Arus Lipat Balik (Foldback)?",
    "id": "Arus Output Turun Saat Hubung Singkat."
  },
  {
    "en": "Apa Kepanjangan OVP (Overvoltage Protection)?",
    "id": "Overvoltage Protection (Proteksi Tegangan Lebih)."
  },
  {
    "en": "Apa Kepanjangan UVLO (Undervoltage Lockout)?",
    "id": "Undervoltage Lockout."
  },
  {
    "en": "Fungsi UVLO (Undervoltage Lockout)?",
    "id": "Mematikan Sirkuit (Tegangan Input Rendah)."
  },
  {
    "en": "Apa Itu Sirkuit Soft-Start (Awal Lunak)?",
    "id": "Menaikkan Tegangan Output Bertahap."
  },
  {
    "en": "Apa Fungsi Soft-Start (Awal Lunak)?",
    "id": "Membatasi Arus Inrush (Lonjakan Arus)."
  },
  {
    "en": "Apa Itu Pompa Muatan (Charge Pump)?",
    "id": "Konverter DC-DC (Direct Current) Kapasitif (Tanpa Induktor)."
  },
  {
    "en": "Topologi Pompa Muatan (Charge Pump) Populer?",
    "id": "Pompa Muatan Dickson."
  },
  {
    "en": "Apa Itu Medan-Dekat (Near-Field) Antena?",
    "id": "Area Energi Reaktif Dekat Antena."
  },
  {
    "en": "Apa Itu Medan-Jauh (Far-Field) Antena?",
    "id": "Area Radiasi (Pancaran) Antena."
  },
  {
    "en": "Apa Itu Zona Transisi (Fresnel Region)?",
    "id": "Area Antara Medan Dekat Jauh."
  },
  {
    "en": "Apa Kepanjangan EIRP (Effective Isotropic Radiated Power)?",
    "id": "Effective Isotropic Radiated Power."
  },
  {
    "en": "Apa Arti EIRP (Effective Isotropic Radiated Power)?",
    "id": "Total Daya Pancar Efektif."
  },
  {
    "en": "Apa Itu Apertur (Aperture) Efektif Antena?",
    "id": "Area Efektif Antena Menangkap Daya."
  },
  {
    "en": "Apa Itu Level Lobi Samping (SLL)?",
    "id": "Rasio Perbandingan Lobi Utama Samping."
  },
  {
    "en": "Apa Itu Polarisasi Linear (Linear Polarization)?",
    "id": "Osilasi Medan Listrik Satu Bidang."
  },
  {
    "en": "Apa Itu Polarisasi Sirkular (Circular Polarization)?",
    "id": "Osilasi Medan Listrik Berputar."
  },
  {
    "en": "Apa Kepanjangan RHCP (Right Hand Circular Polarization)?",
    "id": "Polarisasi Sirkular Putar Kanan."
  },
  {
    "en": "Apa Kepanjangan LHCP (Left Hand Circular Polarization)?",
    "id": "Polarisasi Sirkular Putar Kiri."
  },
  {
    "en": "Apa Itu Rasio Aksial (Axial Ratio) (AR)?",
    "id": "Ukuran Kualitas Polarisasi Sirkular."
  },
  {
    "en": "Apa Itu Rugi Mismatch Polarisasi?",
    "id": "Rugi Akibat Beda Polarisasi Antena."
  },
  {
    "en": "Apa Itu Larik Antena (Antenna Array)?",
    "id": "Kumpulan Elemen Antena Bekerja Sama."
  },
  {
    "en": "Apa Itu Larik Bertahap (Phased Array)?",
    "id": "Larik Antena (Arah Sinar Terkontrol Fasa)."
  },
  {
    "en": "Apa Itu Pembentukan Sinar (Beamforming)?",
    "id": "Mengatur Fasa Arah Pancaran Sinyal."
  },
  {
    "en": "Apa Itu Dipol Setengah Gelombang (Half-Wave Dipole)?",
    "id": "Panjang Antena Setengah Panjang Gelombang."
  },
  {
    "en": "Apa Itu Monopol Seperempat Gelombang (Quarter-Wave Monopole)?",
    "id": "Panjang Antena Seperempat Panjang Gelombang."
  },
  {
    "en": "Fungsi Bidang Tanah (Ground Plane) Antena?",
    "id": "Reflektor (Cermin) Untuk Monopol."
  },
  {
    "en": "Apa Impedansi Input Dipol Setengah Gelombang?",
    "id": "Tujuh Puluh Tiga Ohm (73 Ohm)."
  },
  {
    "en": "Apa Impedansi Input Monopol Seperempat Gelombang?",
    "id": "Tiga Puluh Enam Koma Lima Ohm."
  },
  {
    "en": "Apa Itu Impedansi Diferensial (Differential Impedance)?",
    "id": "Impedansi Jalur Pasangan Diferensial."
  },
  {
    "en": "Apa Itu Impedansi Mode-Common (Common-Mode)?",
    "id": "Impedansi Jalur (Mode Common)."
  },
  {
    "en": "Apa Itu Pencocokan Panjang (Length Matching)?",
    "id": "Membuat Panjang Jalur Diferensial Sama."
  },
  {
    "en": "Mengapa Perlu Pencocokan Panjang (Length Matching)?",
    "id": "Mencegah Skew (Kemiringan) Waktu Tiba."
  },
  {
    "en": "Apa Itu Jalur Serpentin (Serpentine Trace)?",
    "id": "Jalur Berkelok (Menambah Panjang Tunda)."
  },
  {
    "en": "Apa Itu Jalur Pelindung (Guard Trace)?",
    "id": "Jalur Ground (Pentanahan) Pelindung Sinyal Sensitif."
  },
  {
    "en": "Apa Itu Via (Lubang Tembus) Penjahit (Stitching Via)?",
    "id": "Via (Lubang Tembus) Penghubung Bidang Ground (Pentanahan)."
  },
  {
    "en": "Fungsi Via (Lubang Tembus) Penjahit (Stitching Via)?",
    "id": "Menyediakan Jalur Balik Arus Impedansi Rendah."
  },
  {
    "en": "Apa Itu Titik Uji (Test Point)?",
    "id": "Pad (Bantalan) PCB (Printed Circuit Board) Akses Probe Pengujian."
  },
  {
    "en": "Apa Itu Tanda Fidusia (Fiducial Mark)?",
    "id": "Tanda Acuan Optik Mesin Perakitan."
  },
  {
    "en": "Kapan Jembatan (Bridge) Dikatakan Seimbang?",
    "id": "Saat Tegangan Output (Galvanometer) Nol."
  },
  {
    "en": "Kapan Jembatan (Bridge) Tak Seimbang Digunakan?",
    "id": "Pengukuran Sensor (Output Proporsional)."
  },
  {
    "en": "Apa Itu Konfigurasi Seperempat Jembatan (Quarter-Bridge)?",
    "id": "Satu Elemen Sensor Variabel."
  },
  {
    "en": "Apa Itu Konfigurasi Setengah Jembatan (Half-Bridge)?",
    "id": "Dua Elemen Sensor Variabel."
  },
  {
    "en": "Apa Itu Konfigurasi Jembatan Penuh (Full-Bridge)?",
    "id": "Empat Elemen Sensor Variabel."
  },
  {
    "en": "Keuntungan Konfigurasi Jembatan Penuh?",
    "id": "Sensitivitas Maksimal, Kompensasi Suhu."
  },
  {
    "en": "Apa Itu Photoplotter (Fotoplotter)?",
    "id": "Mesin Pencetak Film (Masker) PCB (Printed Circuit Board)."
  },
  {
    "en": "Apa Itu Solder Eutektik (Eutectic Solder)?",
    "id": "Paduan Meleleh Solid Pada Satu Suhu."
  },
  {
    "en": "Komposisi Solder Bertimbal (Leaded) Eutektik?",
    "id": "63% Timah (Sn), 37% Timbal (Pb)."
  },
  {
    "en": "Apa Kepanjangan SAC (Solder Bebas Timbal)?",
    "id": "Tin (Sn), Silver (Ag), Copper (Cu)."
  },
  {
    "en": "Apa Itu Solder Paste (Pasta Solder)?",
    "id": "Campuran Bola Solder Dan Fluks."
  },
  {
    "en": "Apa Itu Cold Solder Joint (Solder Dingin)?",
    "id": "Sambungan Solder Buruk (Tidak Matang)."
  },
  {
    "en": "Apa Itu Half-Subtractor (Pengurang Setengah)?",
    "id": "Mengurangkan Dua Bit (Tanpa Borrow)."
  },
  {
    "en": "Apa Output Half-Subtractor?",
    "id": "Difference (Beda) Dan Borrow (Pinjaman)."
  },
  {
    "en": "Apa Itu Full-Subtractor (Pengurang Penuh)?",
    "id": "Mengurangkan Tiga Bit (Dengan Borrow In)."
  },
  {
    "en": "Apa Itu Binary Multiplier (Pengali Biner)?",
    "id": "Rangkaian Pengali Dua Bilangan Biner."
  },
  {
    "en": "Apa Itu Array Multiplier (Pengali Array)?",
    "id": "Pengali Kombinasional (Gerbang AND Adder)."
  },
  {
    "en": "Apa Itu Booth's Algorithm (Algoritma Booth)?",
    "id": "Algoritma Pengali Bilangan Bertanda."
  },
  {
    "en": "Apa Itu Binary Divider (Pembagi Biner)?",
    "id": "Rangkaian Pembagi Dua Bilangan Biner."
  },
  {
    "en": "Apa Itu Rangkaian Comparator (Pembanding)?",
    "id": "Membandingkan Magnitudo Dua Bilangan Biner."
  },
  {
    "en": "Apa Itu Rangkaian Arithmetic Logic Unit (ALU)?",
    "id": "Unit Aritmatika Dan Logika CPU."
  },
  {
    "en": "Apa Itu Shifter (Penggeser) Logika?",
    "id": "Menggeser Bit Kiri Kanan (Isi Nol)."
  },
  {
    "en": "Apa Itu Shifter (Penggeser) Aritmatika?",
    "id": "Menggeser (Mempertahankan Bit Tanda)."
  },
  {
    "en": "Apa Itu Barrel Shifter (Penggeser Barel)?",
    "id": "Menggeser Multi-Bit Satu Siklus Clock."
  },
  {
    "en": "Apa Itu Floating Point Unit (FPU)?",
    "id": "Unit Perhitungan Bilangan Titik Mengambang."
  },
  {
    "en": "Apa Itu Differential Pair Routing (Perutean)?",
    "id": "Merutekan Dua Jalur Berdampingan Presisi."
  },
  {
    "en": "Mengapa Perlu Differential Pair Routing (Perutean)?",
    "id": "Menjaga Impedansi, Mengurangi Noise."
  },
  {
    "en": "Apa Itu Length Matching (Pencocokan Panjang) PCB?",
    "id": "Memastikan Jalur Sinyal Sama Panjang."
  },
  {
    "en": "Mengapa Perlu Length Matching (Pencocokan Panjang)?",
    "id": "Mencegah Skew (Kemiringan) Waktu Tiba Sinyal."
  },
  {
    "en": "Apa Itu Serpentine Trace (Jalur Serpentin)?",
    "id": "Jalur Berkelok (Menambah Panjang Tunda)."
  },
  {
    "en": "Apa Itu Crosstalk (Silang Bicara) NEXT (Near-End)?",
    "id": "Interferensi Di Ujung Pengirim."
  },
  {
    "en": "Apa Itu Crosstalk (Silang Bicara) FEXT (Far-End)?",
    "id": "Interferensi Di Ujung Penerima."
  },
  {
    "en": "Bagaimana Mengurangi Crosstalk (Silang Bicara) PCB?",
    "id": "Jarak Jalur, Jalur Ground Pelindung."
  },
  {
    "en": "Apa Itu Guard Trace (Jalur Pelindung)?",
    "id": "Jalur Ground (Pentanahan) Pelindung Sinyal Analog."
  },
  {
    "en": "Apa Itu Stitching Via (Via Penjahit)?",
    "id": "Menghubungkan Bidang Ground (Pentanahan) (Impedansi Rendah)."
  },
  {
    "en": "Apa Itu Thieving (Pencurian Tembaga) PCB?",
    "id": "Pola Tembaga Tambahan (Penyeimbang Plating)."
  },
  {
    "en": "Apa Itu Solder Mask Dam (Bendungan Masker)?",
    "id": "Area Solder Mask Antar Pin IC."
  },
  {
    "en": "Apa Itu Tombstoning (Batu Nisan) (SMD)?",
    "id": "Komponen SMD (Surface Mount Device) Berdiri Saat Solder Reflow."
  },
  {
    "en": "Apa Itu Solder Bridging (Jembatan Solder)?",
    "id": "Hubung Singkat Antar Pad (Bantalan) Akibat Solder."
  },
  {
    "en": "Apa Itu Solder Ball (Bola Solder)?",
    "id": "Bola Solder Liar Akibat Reflow."
  },
  {
    "en": "Apa Itu Annular Ring (Cincin Anular)?",
    "id": "Area Tembaga Sekeliling Lubang Bor."
  },
  {
    "en": "Apa Itu Material Substrat FR-4?",
    "id": "Fiberglass (Serat Kaca) Diresin Epoksi."
  },
  {
    "en": "Apa Itu Material Substrat CEM-1 (Composite)?",
    "id": "Kertas Epoksi (Inti) Fiberglass (Luar)."
  },
  {
    "en": "Apa Itu Material Substrat Rogers (Rogers)?",
    "id": "Material RF (Radio Frequency) (Rugi Rendah)."
  },
  {
    "en": "Apa Itu Material Substrat Fleksibel (Polyimide)?",
    "id": "PCB (Printed Circuit Board) Fleksibel (Kapton)."
  },
  {
    "en": "Apa Itu Konverter Resonansi (Resonant Converter)?",
    "id": "Konverter Switching Lunak (Gunakan Resonansi)."
  },
  {
    "en": "Apa Kepanjangan ZVS (Zero Voltage Switching)?",
    "id": "Zero Voltage Switching (Saklar Tegangan Nol)."
  },
  {
    "en": "Apa Kepanjangan ZCS (Zero Current Switching)?",
    "id": "Zero Current Switching (Saklar Arus Nol)."
  },
  {
    "en": "Keuntungan Switching Lunak (Soft Switching)?",
    "id": "Rugi Switching Rendah, EMI (Electromagnetic Interference) Rendah."
  },
  {
    "en": "Apa Itu Konverter LLC (Inductor-Inductor-Capacitor)?",
    "id": "Topologi Resonansi Efisiensi Tinggi."
  },
  {
    "en": "Apa Itu Rangkaian Tangki (Tank Circuit) Resonansi?",
    "id": "Jaringan LC (Inductor-Capacitor) Penyebab Resonansi."
  },
  {
    "en": "Apa Itu Quasi-Resonant Converter (QRC)?",
    "id": "Konverter Resonansi (Frekuensi Variabel)."
  },
  {
    "en": "Apa Standar IEEE (Institute of Electrical Engineers) 802.3?",
    "id": "Standar Jaringan Ethernet."
  },
  {
    "en": "Apa Standar IEEE (Institute of Electrical Engineers) 802.11?",
    "id": "Standar Jaringan WLAN (Wireless LAN) (Wi-Fi)."
  },
  {
    "en": "Apa Standar IEEE (Institute of Electrical Engineers) 802.15.1?",
    "id": "Standar Jaringan WPAN (Wireless Personal Area Network) (Bluetooth)."
  },
  {
    "en": "Apa Standar IEEE (Institute of Electrical Engineers) 802.15.4?",
    "id": "Standar Jaringan WPAN (Wireless Personal Area Network) (Zigbee)."
  },
  {
    "en": "Apa Standar IEEE (Institute of Electrical Engineers) 1394?",
    "id": "Standar Antarmuka Serial (FireWire)."
  },
  {
    "en": "Apa Standar IEEE (Institute of Electrical Engineers) 488?",
    "id": "Standar Bus Instrumentasi (GPIB)."
  },
  {
    "en": "Apa Standar IEEE (Institute of Electrical Engineers) 1149.1?",
    "id": "Standar Uji Boundary-Scan (JTAG)."
  },
  {
    "en": "Apa Standar IEEE (Institute of Electrical Engineers) 1541?",
    "id": "Standar Awalan Biner (Kibi, Mebi)."
  },
  {
    "en": "Apa Standar IEEE (Institute of Electrical Engineers) C37.20.1?",
    "id": "Standar Switchgear Logam Tegangan Rendah."
  },
  {
    "en": "Apa Standar IEEE (Institute of Electrical Engineers) 1584?",
    "id": "Panduan Perhitungan Bahaya Arc-Flash."
  },
  {
    "en": "Apa Standar IEEE (Institute of Electrical Engineers) 519?",
    "id": "Standar Batasan Harmonisa Jaringan."
  },
  {
    "en": "Apa Itu Sensor Magnetostriktif (Magnetostrictive)?",
    "id": "Mengukur Posisi Berbasis Efek Magnetostriktif."
  },
  {
    "en": "Apa Itu Sensor Serat Optik (Fiber Optic)?",
    "id": "Mengukur (Suhu Tekanan) Berbasis Cahaya."
  },
  {
    "en": "Apa Kepanjangan FBG (Fiber Bragg Grating)?",
    "id": "Fiber Bragg Grating."
  },
  {
    "en": "Aplikasi FBG (Fiber Bragg Grating)?",
    "id": "Sensor Regangan Suhu Serat Optik."
  },
  {
    "en": "Apa Itu Giroskop (Gyroscope) Serat Optik (FOG)?",
    "id": "Sensor Rotasi Berbasis Efek Sagnac."
  },
  {
    "en": "Apa Itu Efek Sagnac (Sagnac Effect)?",
    "id": "Pergeseran Fasa Cahaya Akibat Rotasi."
  },
  {
    "en": "Apa Itu Giroskop (Gyroscope) MEMS (Micro-Electro-Mechanical Systems)?",
    "id": "Sensor Rotasi Berbasis Getaran Massa."
  },
  {
    "en": "Apa Itu Giroskop (Gyroscope) Cincin Laser (Ring Laser)?",
    "id": "Sensor Rotasi Presisi (Efek Sagnac)."
  },
  {
    "en": "Apa Itu Sensor Pirometer (Pyrometer)?",
    "id": "Sensor Suhu Non-Kontak (Radiasi Inframerah)."
  },
  {
    "en": "Apa Itu Sensor Kamera Termal (Thermal Camera)?",
    "id": "Pencitraan Berbasis Radiasi Inframerah."
  },
  {
    "en": "Apa Itu Bolometer (Bolometer)?",
    "id": "Elemen Sensor Radiasi (Hambatan Berubah)."
  },
  {
    "en": "Apa Itu Sensor Efek Wiegand (Wiegand Effect)?",
    "id": "Sensor Magnetik (Hasilkan Pulsa Energi)."
  },
  {
    "en": "Apa Itu Sensor Ionisasi (Ionization Sensor)?",
    "id": "Sensor Deteksi Asap (Radioaktif)."
  },
  {
    "en": "Apa Itu Sensor Fotoelektrik (Photoelectric Sensor)?",
    "id": "Sensor Deteksi Asap (Optik)."
  },
  {
    "en": "Apa Itu Manometer (Manometer)?",
    "id": "Alat Ukur Tekanan Fluida (Perbedaan Kolom)."
  },
  {
    "en": "Apa Itu Rangkaian Snubber Disipatif (Dissipative)?",
    "id": "Rangkaian Snubber RC (Membuang Panas)."
  },
  {
    "en": "Apa Itu Rangkaian Snubber Non-Disipatif?",
    "id": "Snubber (Mengembalikan Energi Ke Sumber)."
  },
  {
    "en": "Apa Itu Penyearah Sinkron (Synchronous Rectifier)?",
    "id": "Penyearah (Mengganti Dioda Dengan MOSFET)."
  },
  {
    "en": "Keuntungan Penyearah Sinkron (Synchronous Rectifier)?",
    "id": "Efisiensi Tinggi (RDS(on) Rendah)."
  },
  {
    "en": "Kapan Penyearah Sinkron (Synchronous Rectifier) Digunakan?",
    "id": "Catu Daya Tegangan Rendah Arus Tinggi."
  },
  {
    "en": "Apa Itu Kontrol Mode Arus (Current Mode)?",
    "id": "Kontrol SMPS (Loop Arus Internal)."
  },
  {
    "en": "Apa Itu Kontrol Mode Tegangan (Voltage Mode)?",
    "id": "Kontrol SMPS (Hanya Loop Tegangan)."
  },
  {
    "en": "Keuntungan Kontrol Mode Arus (Current Mode)?",
    "id": "Respon Cepat, Proteksi Arus Instan."
  },
  {
    "en": "Apa Itu Kompensasi Lereng (Slope Compensation)?",
    "id": "Diperlukan Kontrol Mode Arus (Duty > 50%)."
  },
  {
    "en": "Apa Itu Transformator Planar (Planar Transformer)?",
    "id": "Trafo Desain Datar (Jalur PCB)."
  },
  {
    "en": "Keuntungan Transformator Planar (Planar Transformer)?",
    "id": "Profil Rendah, Konsistensi Manufaktur Baik."
  },
  {
    "en": "Apa Itu Motor Fasa Tunggal (Single Phase)?",
    "id": "Motor AC (Satu Lilitan Fasa)."
  },
  {
    "en": "Mengapa Motor Fasa Tunggal (Single Phase) Butuh Bantuan Start?",
    "id": "Tidak Ada Medan Putar Awal."
  },
  {
    "en": "Apa Itu Lilitan Bantu (Auxiliary Winding)?",
    "id": "Lilitan Tambahan (Beda Fasa Start)."
  },
  {
    "en": "Apa Itu Saklar Sentrifugal (Centrifugal Switch)?",
    "id": "Memutus Lilitan Bantu (Mencapai Kecepatan)."
  },
  {
    "en": "Apa Itu Motor Kapasitor Start (Capacitor Start)?",
    "id": "Kapasitor Seri Lilitan Bantu (Torsi Tinggi)."
  },
  {
    "en": "Apa Itu Motor Kapasitor Run (Capacitor Run)?",
    "id": "Kapasitor Permanen (Perbaikan Faktor Daya)."
  },
  {
    "en": "Apa Itu Motor Kapasitor Start-Run?",
    "id": "Dua Kapasitor (Start Dan Run)."
  },
  {
    "en": "Apa Itu Motor Shaded Pole (Kutub Bayangan)?",
    "id": "Motor Fasa Tunggal (Medan Putar Cincin Tembaga)."
  },
  {
    "en": "Karakteristik Motor Shaded Pole (Kutub Bayangan)?",
    "id": "Torsi Rendah, Murah, Efisiensi Rendah."
  },
  {
    "en": "Apa Itu Rugi Inti (Core Loss) Trafo?",
    "id": "Rugi Histeresis Dan Arus Eddy."
  },
  {
    "en": "Apa Itu Rugi Tembaga (Copper Loss) Trafo?",
    "id": "Rugi I²R (I Kuadrat R) Akibat Hambatan Lilitan."
  },
  {
    "en": "Rugi Inti (Core Loss) Bergantung Pada Apa?",
    "id": "Tegangan Dan Frekuensi (Konstan)."
  },
  {
    "en": "Rugi Tembaga (Copper Loss) Bergantung Pada Apa?",
    "id": "Arus Beban (Bervariasi)."
  },
  {
    "en": "Apa Itu Uji Hubung Singkat (Short Circuit Test)?",
    "id": "Mengukur Rugi Tembaga (Beban Penuh)."
  },
  {
    "en": "Apa Itu Uji Rangkaian Terbuka (Open Circuit Test)?",
    "id": "Mengukur Rugi Inti (Tanpa Beban)."
  },
  {
    "en": "Apa Itu Efisiensi Trafo (Transformer)?",
    "id": "Rasio Daya Output Terhadap Daya Input."
  },
  {
    "en": "Apa Itu Regulasi Tegangan (Voltage Regulation) Trafo?",
    "id": "Perbedaan Tegangan (Tanpa Beban Ke Beban Penuh)."
  },
  {
    "en": "Apa Itu Trafo Tipe Kering (Dry Type)?",
    "id": "Trafo Pendingin Udara (Tanpa Minyak)."
  },
  {
    "en": "Apa Itu Trafo Tipe Minyak (Oil Type)?",
    "id": "Trafo Pendingin Isolasi Minyak."
  },
  {
    "en": "Apa Itu Bushing (Bushing) Trafo?",
    "id": "Isolator Penyangga Terminal Tegangan Tinggi."
  },
  {
    "en": "Apa Itu Tap Changer (Pengubah Tap) Trafo?",
    "id": "Mengubah Rasio Lilitan (Tegangan Output)."
  },
  {
    "en": "Apa Kepanjangan OLTC (On-Load Tap Changer)?",
    "id": "On-Load Tap Changer (Berbeban)."
  },
  {
    "en": "Apa Kepanjangan DETC (De-Energized Tap Changer)?",
    "id": "De-Energized Tap Changer (Mati)."
  },
  {
    "en": "Apa Itu Fotometri (Photometry)?",
    "id": "Ilmu Pengukuran Intensitas Cahaya."
  },
  {
    "en": "Apa Itu Fluks Cahaya (Luminous Flux)?",
    "id": "Total Daya Cahaya Yang Dirasakan Mata."
  },
  {
    "en": "Apa Satuan Fluks Cahaya (Luminous Flux)?",
    "id": "Lumen (lm)."
  },
  {
    "en": "Apa Itu Intensitas Cahaya (Luminous Intensity)?",
    "id": "Fluks Cahaya Per Satuan Sudut Ruang."
  },
  {
    "en": "Apa Satuan Intensitas Cahaya (Luminous Intensity)?",
    "id": "Candela (cd)."
  },
  {
    "en": "Apa Itu Iluminansi (Illuminance)?",
    "id": "Fluks Cahaya Jatuh Pada Permukaan."
  },
  {
    "en": "Apa Satuan Iluminansi (Illuminance)?",
    "id": "Lux (lx)."
  },
  {
    "en": "Satu Lux (lx) Setara Dengan Apa?",
    "id": "Satu Lumen Per Meter Persegi."
  },
  {
    "en": "Apa Itu Luminansi (Luminance)?",
    "id": "Kecerahan Cahaya Yang Dipantulkan Permukaan."
  },
  {
    "en": "Apa Satuan Luminansi (Luminance)?",
    "id": "Candela Per Meter Persegi (cd/m²)."
  },
  {
    "en": "Apa Itu Sudut Ruang (Solid Angle)?",
    "id": "Sudut Tiga Dimensi (Kerucut)."
  },
  {
    "en": "Apa Satuan Sudut Ruang (Solid Angle)?",
    "id": "Steradian (sr)."
  },
  {
    "en": "Apa Itu Hukum Kvadrat Terbalik (Cahaya)?",
    "id": "Iluminansi Berbanding Terbalik Kvadrat Jarak."
  },
  {
    "en": "Apa Itu Hukum Kosinus Lambert (Lambert's Law)?",
    "id": "Iluminansi Proporsional Kosinus Sudut."
  },
  {
    "en": "Apa Itu Pemanasan Resistansi (Resistance Heating)?",
    "id": "Pemanasan Akibat Arus Lewati Resistor."
  },
  {
    "en": "Apa Rumus Daya Pemanasan Resistansi?",
    "id": "P = I Kuadrat R (P=I²R)."
  },
  {
    "en": "Contoh Pemanasan Resistansi Langsung?",
    "id": "Setrika Listrik, Pemanas Air."
  },
  {
    "en": "Contoh Pemanasan Resistansi Tidak Langsung?",
    "id": "Tungku Resistansi (Bahan Dipanaskan Radiasi)."
  },
  {
    "en": "Apa Itu Pemanasan Induksi (Induction Heating)?",
    "id": "Pemanasan Logam Akibat Arus Eddy."
  },
  {
    "en": "Material Apa Dipanaskan Pemanas Induksi?",
    "id": "Material Konduktif (Logam Besi)."
  },
  {
    "en": "Aplikasi Pemanasan Induksi?",
    "id": "Kompor Induksi, Peleburan Logam."
  },
  {
    "en": "Apa Itu Pemanasan Dielektrik (Dielectric Heating)?",
    "id": "Pemanasan Isolator Akibat Medan Listrik AC."
  },
  {
    "en": "Material Apa Dipanaskan Pemanas Dielektrik?",
    "id": "Material Isolator (Plastik, Kayu)."
  },
  {
    "en": "Aplikasi Pemanasan Dielektrik?",
    "id": "Oven Microwave, Pengeringan Kayu."
  },
  {
    "en": "Apa Itu Pemanasan Busur Api (Arc Heating)?",
    "id": "Pemanasan Suhu Tinggi Dari Busur Api."
  },
  {
    "en": "Aplikasi Pemanasan Busur Api (Arc Heating)?",
    "id": "Tungku Peleburan Baja, Pengelasan."
  },
  {
    "en": "Apa Itu Pemanasan Inframerah (Infrared Heating)?",
    "id": "Transfer Panas Melalui Radiasi Inframerah."
  },
  {
    "en": "Apa Itu Pemanasan Berkas Elektron (Electron Beam)?",
    "id": "Pemanasan Energi Kinetik Elektron."
  },
  {
    "en": "Apa Itu Las Resistansi (Resistance Welding)?",
    "id": "Pengelasan Menggunakan Panas Resistansi (Spot)."
  },
  {
    "en": "Apa Itu Belitan (Winding) Jangkar (Armature)?",
    "id": "Lilitan Tempat GGL (Gaya Gerak Listrik) Diinduksikan."
  },
  {
    "en": "Apa Itu Belitan (Winding) Medan (Field)?",
    "id": "Lilitan Penghasil Fluks Magnet Utama."
  },
  {
    "en": "Apa Itu Belitan (Winding) Lap (Lap Winding)?",
    "id": "Lilitan Arus Tinggi Tegangan Rendah."
  },
  {
    "en": "Berapa Jalur Paralel Belitan (Winding) Lap?",
    "id": "Sama Dengan Jumlah Kutub (P)."
  },
  {
    "en": "Apa Itu Belitan (Winding) Gelombang (Wave Winding)?",
    "id": "Lilitan Tegangan Tinggi Arus Rendah."
  },
  {
    "en": "Berapa Jalur Paralel Belitan (Winding) Gelombang?",
    "id": "Selalu Dua Jalur Paralel."
  },
  {
    "en": "Apa Itu Komutator (Commutator) Motor DC (Direct Current)?",
    "id": "Penyearah Mekanis (Mengubah AC (Alternating Current) Ke DC (Direct Current))."
  },
  {
    "en": "Apa Bahan Segmen Komutator (Commutator)?",
    "id": "Tembaga Keras (Hard-Drawn Copper)."
  },
  {
    "en": "Apa Bahan Isolator Antar Segmen Komutator?",
    "id": "Mika (Mica)."
  },
  {
    "en": "Apa Bahan Sikat (Brush) Motor DC (Direct Current)?",
    "id": "Karbon (Grafit)."
  },
  {
    "en": "Apa Itu Reaksi Jangkar (Armature Reaction)?",
    "id": "Efek Medan Jangkar Terhadap Medan Utama."
  },
  {
    "en": "Apa Akibat Reaksi Jangkar?",
    "id": "Distorsi Fluks, Pergeseran Bidang Netral."
  },
  {
    "en": "Apa Itu Bidang Netral Geometris (GNA)?",
    "id": "Sumbu Geometris Antar Kutub Utama."
  },
  {
    "en": "Apa Itu Bidang Netral Magnetis (MNA)?",
    "id": "Sumbu Titik GGL (Gaya Gerak Listrik) Induksi Nol."
  },
  {
    "en": "Apa Itu Interpole (Kutub Bantu)?",
    "id": "Kutub Kecil Peredam Reaksi Jangkar."
  },
  {
    "en": "Apa Itu Lilitan Kompensasi (Compensating Winding)?",
    "id": "Lilitan Stator (Melawan Fluks Jangkar)."
  },
  {
    "en": "Apa Itu Percikan Api (Sparking) Komutator?",
    "id": "Akibat Komutasi Yang Buruk."
  },
  {
    "en": "Apa Itu Lilitan Amortisseur (Damper Winding)?",
    "id": "Batang Tembaga Meredam Osilasi (Motor Sinkron)."
  },
  {
    "en": "Apa Itu Slip Ring (Cincin Geser)?",
    "id": "Menyalurkan Arus Ke Bagian Berputar."
  },
  {
    "en": "Motor Apa Yang Menggunakan Slip Ring (Cincin Geser)?",
    "id": "Motor Induksi Rotor Lilit."
  },
  {
    "en": "Apa Itu Motor Kutub Belah (Split-Phase)?",
    "id": "Motor 1-Fasa (Lilitan Bantu Resistif)."
  },
  {
    "en": "Apa Itu Saklar Sentrifugal (Centrifugal Switch)?",
    "id": "Memutus Lilitan Bantu (Setelah Start)."
  },
  {
    "en": "Apa Itu Motor Kapasitor Start (Capacitor-Start)?",
    "id": "Motor 1-Fasa (Kapasitor Start Torsi Tinggi)."
  },
  {
    "en": "Apa Itu Motor Kapasitor Permanen (PSC)?",
    "id": "Motor 1-Fasa (Kapasitor Tetap Terhubung)."
  },
  {
    "en": "Apa Itu Motor Kapasitor Start-Run?",
    "id": "Motor 1-Fasa (Dua Kapasitor)."
  },
  {
    "en": "Apa Itu Motor Shaded Pole (Kutub Bayangan)?",
    "id": "Motor 1-Fasa Torsi Rendah (Kipas)."
  },
  {
    "en": "Apa Itu Motor Universal?",
    "id": "Dapat Beroperasi AC (Alternating Current) Atau DC (Direct Current)."
  },
  {
    "en": "Aplikasi Motor Universal?",
    "id": "Bor Tangan, Blender, Vacuum Cleaner."
  },
  {
    "en": "Apa Itu Motor Reluktansi (Reluctance Motor)?",
    "id": "Motor Sinkron (Torsi Reluktansi)."
  },
  {
    "en": "Apa Itu Motor Histeresis (Hysteresis Motor)?",
    "id": "Motor Sinkron (Rotor Histeresis Magnetik)."
  },
  {
    "en": "Apa Itu Elektrolit (Electrolyte)?",
    "id": "Cairan Konduktif (Mengandung Ion)."
  },
  {
    "en": "Apa Itu Baterai Sel Kering (Dry Cell)?",
    "id": "Baterai (Elektrolit Pasta)."
  },
  {
    "en": "Apa Itu Baterai Sel Basah (Wet Cell)?",
    "id": "Baterai (Elektrolit Cair)."
  },
  {
    "en": "Apa Itu Berat Jenis (Specific Gravity) Aki?",
    "id": "Ukuran Kepadatan (Kandungan Asam Sulfat)."
  },
  {
    "en": "Alat Ukur Berat Jenis (Specific Gravity) Aki?",
    "id": "Hidrometer (Hydrometer)."
  },
  {
    "en": "Apa Itu Sulfasi (Sulfation) Baterai Aki?",
    "id": "Kristalisasi Timbal Sulfat (PbSO4)."
  },
  {
    "en": "Apa Itu Pengisian Tetes (Trickle Charge)?",
    "id": "Pengisian Arus Kecil Konstan."
  },
  {
    "en": "Apa Itu Pengisian Apung (Float Charge)?",
    "id": "Menjaga Baterai Penuh (Tegangan Konstan)."
  },
  {
    "en": "Apa Itu Pengisian Ekualisasi (Equalization Charge)?",
    "id": "Overcharge Terkontrol (Menyeimbangkan Sel)."
  },
  {
    "en": "Apa Itu Efek Memori (Memory Effect)?",
    "id": "Penurunan Kapasitas Baterai (NiCd, NiMH)."
  },
  {
    "en": "Apa Kepanjangan CCA (Cold Cranking Amps)?",
    "id": "Arus Start (Dingin) Baterai."
  },
  {
    "en": "Apa Kepanjangan CA (Cranking Amps)?",
    "id": "Arus Start (Suhu Normal)."
  },
  {
    "en": "Apa Kepanjangan DoD (Depth of Discharge)?",
    "id": "Depth of Discharge (Kedalaman Pengosongan)."
  },
  {
    "en": "Apa Kepanjangan SoC (State of Charge)?",
    "id": "State of Charge (Tingkat Keterisian)."
  },
  {
    "en": "Apa Kepanjangan SoH (State of Health)?",
    "id": "State of Health (Kesehatan Baterai)."
  },
  {
    "en": "Apa Itu Baterai VRLA (Valve Regulated Lead Acid)?",
    "id": "Aki Kering (Katup Pengatur Tekanan)."
  },
  {
    "en": "Apa Tipe Baterai AGM (Absorbent Glass Mat)?",
    "id": "Tipe VRLA (Elektrolit Diserap Fiberglass)."
  },
  {
    "en": "Apa Tipe Baterai Gel (Gel Cell)?",
    "id": "Tipe VRLA (Elektrolit Berbentuk Gel)."
  },
  {
    "en": "Apa Itu Baterai Deep Cycle (Siklus Dalam)?",
    "id": "Tahan Pengosongan Muatan Dalam Berulang."
  },
  {
    "en": "Apa Itu Baterai Starting (Starter)?",
    "id": "Menyuplai Arus Tinggi Sesaat (Starter)."
  },
  {
    "en": "Apa Itu Pelepasan Gas (Gassing) Baterai?",
    "id": "Produksi Hidrogen Oksigen (Saat Pengisian)."
  },
  {
    "en": "Apa Itu Baterai Lithium-Polymer (Li-Po)?",
    "id": "Baterai Li-Ion (Elektrolit Polimer)."
  },
  {
    "en": "Apa Kepanjangan LFP (Lithium Iron Phosphate)?",
    "id": "Lithium Iron Phosphate (Baterai Li-Ion)."
  },
  {
    "en": "Keunggulan LFP (Lithium Iron Phosphate)?",
    "id": "Aman, Siklus Hidup Panjang."
  },
  {
    "en": "Apa Kepanjangan NMC (Lithium Nickel Manganese Cobalt Oxide)?",
    "id": "Lithium Nickel Manganese Cobalt Oxide."
  },
  {
    "en": "Keunggulan NMC (Lithium Nickel Manganese Cobalt Oxide)?",
    "id": "Kepadatan Energi Tinggi."
  },
  {
    "en": "Apa Itu Baterai Udara-Logam (Metal-Air)?",
    "id": "Katoda Menggunakan Oksigen Udara."
  },
  {
    "en": "Apa Itu Superkapasitor (Ultracapacitor)?",
    "id": "Penyimpan Energi (Kepadatan Daya Tinggi)."
  },
  {
    "en": "Perbedaan Kapasitor Dan Baterai?",
    "id": "Baterai (Energi), Kapasitor (Daya)."
  },
  {
    "en": "Apa Itu Efisiensi Coulomb (Coulombic Efficiency)?",
    "id": "Rasio Muatan Keluar Masuk (Siklus)."
  },
  {
    "en": "Apa Itu Densitas Energi (Energy Density)?",
    "id": "Energi Per Satuan Berat (Wh/kg)."
  },
  {
    "en": "Apa Itu Densitas Daya (Power Density)?",
    "id": "Daya Per Satuan Berat (W/kg)."
  },
  {
    "en": "Apa Itu Efek Tendang (Kicking) Dioda?",
    "id": "Lonjakan Tegangan (Induktor Diputus)."
  },
  {
    "en": "Apa Itu Resistansi Spreading (Semikonduktor)?",
    "id": "Resistansi Intrinsik Material Bulk."
  },
  {
    "en": "Apa Itu Kontak Ohm (Ohmic Contact)?",
    "id": "Sambungan Logam-Semikonduktor (Hambatan Rendah)."
  },
  {
    "en": "Apa Itu Penghalang Schottky (Schottky Barrier)?",
    "id": "Sambungan Logam-Semikonduktor (Penyearah)."
  },
  {
    "en": "Apa Itu Efek Avalanche (Longsoran)?",
    "id": "Perkalian Pembawa Muatan (Medan Kuat)."
  },
  {
    "en": "Apa Itu Efek Zener (Zener Effect)?",
    "id": "Tembus (Breakdown) Akibat Terowongan Kuantum."
  },
  {
    "en": "Apa Itu Efek Tembok Awal (Early Effect)?",
    "id": "Modulasi Lebar Basis Efektif (BJT)."
  },
  {
    "en": "Apa Itu Topologi Jaringan (Network Topology)?",
    "id": "Susunan Fisik Atau Logika Jaringan."
  },
  {
    "en": "Apa Itu Topologi Bus (Bus Topology)?",
    "id": "Satu Kabel Utama (Backbone) Terpusat."
  },
  {
    "en": "Apa Itu Topologi Cincin (Ring Topology)?",
    "id": "Perangkat Terhubung Dalam Loop Tertutup."
  },
  {
    "en": "Apa Itu Topologi Bintang (Star Topology)?",
    "id": "Perangkat Terhubung Ke Hub Pusat."
  },
  {
    "en": "Apa Itu Topologi Jala (Mesh Topology)?",
    "id": "Setiap Perangkat Saling Terhubung."
  },
  {
    "en": "Keuntungan Topologi Jala (Mesh Topology) Penuh?",
    "id": "Redundansi Sangat Tinggi (Andal)."
  },
  {
    "en": "Kelemahan Topologi Bus (Bus Topology)?",
    "id": "Satu Kabel Gagal, Jaringan Gagal."
  },
  {
    "en": "Topologi Paling Umum (LAN (Local Area Network))?",
    "id": "Topologi Bintang (Star Topology)."
  },
  {
    "en": "Apa Itu Sinyal Token (Token Ring)?",
    "id": "Sinyal Izin Transmisi Data."
  },
  {
    "en": "Apa Itu Koordinasi Isolasi (Insulation Coordination)?",
    "id": "Korelasi Kekuatan Isolasi Peralatan."
  },
  {
    "en": "Apa Kepanjangan BIL (Basic Insulation Level)?",
    "id": "Basic Insulation Level."
  },
  {
    "en": "Apa Itu BIL (Basic Insulation Level)?",
    "id": "Level Isolasi Tahan Impuls Petir."
  },
  {
    "en": "Apa Kepanjangan SIL (Switching Insulation Level)?",
    "id": "Switching Insulation Level."
  },
  {
    "en": "Apa Itu SIL (Switching Insulation Level)?",
    "id": "Level Isolasi Tahan Impuls Switching."
  },
  {
    "en": "Apa Itu Jarak Rambat (Creepage Distance)?",
    "id": "Jarak Terpendek Sepanjang Permukaan Isolator."
  },
  {
    "en": "Apa Itu Jarak Bebas (Clearance Distance)?",
    "id": "Jarak Terpendek Melalui Udara."
  },
  {
    "en": "Mengapa Jarak Rambat (Creepage Distance) Penting?",
    "id": "Mencegah Flashover Akibat Polusi."
  },
  {
    "en": "Apa Kepanjangan CAD (Computer-Aided Design)?",
    "id": "Computer-Aided Design."
  },
  {
    "en": "Apa Kepanjangan EDA (Electronic Design Automation)?",
    "id": "Electronic Design Automation."
  },
  {
    "en": "Apa Itu Penangkapan Skematik (Schematic Capture)?",
    "id": "Proses Menggambar Skematik Digital."
  },
  {
    "en": "Apa Itu Tata Letak (Layout) PCB (Printed Circuit Board)?",
    "id": "Desain Fisik Penempatan Komponen Jalur."
  },
  {
    "en": "Apa Itu Autorouter (Perute Otomatis)?",
    "id": "Perangkat Lunak Pembuat Jalur Otomatis."
  },
  {
    "en": "Apa Kepanjangan DRC (Design Rule Check)?",
    "id": "Design Rule Check."
  },
  {
    "en": "Fungsi DRC (Design Rule Check)?",
    "id": "Memeriksa Desain Sesuai Aturan Pabrik."
  },
  {
    "en": "Apa Itu File Gerber?",
    "id": "Format Standar Industri Manufaktur PCB."
  },
  {
    "en": "Apa Itu File Bor (Drill File) (NC Drill)?",
    "id": "Data Koordinat Ukuran Lubang Bor."
  },
  {
    "en": "Apa Itu Reset Asinkron (Asynchronous Reset)?",
    "id": "Reset Bekerja Tanpa Menunggu Clock."
  },
  {
    "en": "Apa Itu Reset Sinkron (Synchronous Reset)?",
    "id": "Reset Bekerja Sesuai Tepi Clock."
  },
  {
    "en": "Keuntungan Reset Sinkron (Synchronous Reset)?",
    "id": "Desain Sepenuhnya Sinkron (Stabil)."
  },
  {
    "en": "Kelemahan Reset Sinkron (Synchronous Reset)?",
    "id": "Membutuhkan Sinyal Clock Aktif."
  },
  {
    "en": "Kelemahan Reset Asinkron (Asynchronous Reset)?",
    "id": "Rentan Glitch (Kutu) Noise."
  },
  {
    "en": "Apa Itu Logika Lem (Glue Logic)?",
    "id": "Gerbang Logika Sederhana Penghubung Blok."
  },
  {
    "en": "Apa Itu Register Pipa (Pipeline Register)?",
    "id": "Register Antar Tahapan Pipelining."
  },
  {
    "en": "Apa Itu Kesalahan (Error) Pemuatan (Loading Error)?",
    "id": "Alat Ukur Mengganggu Rangkaian Diukur."
  },
  {
    "en": "Kapan Kesalahan (Error) Pemuatan Voltmeter Terjadi?",
    "id": "Resistansi Voltmeter Terlalu Rendah."
  },
  {
    "en": "Kapan Kesalahan (Error) Pemuatan Amperemeter Terjadi?",
    "id": "Resistansi Amperemeter Terlalu Tinggi."
  },
  {
    "en": "Apa Itu Kesalahan (Error) Paralaks (Parallax Error)?",
    "id": "Kesalahan Baca Akibat Sudut Pandang."
  },
  {
    "en": "Apa Itu Kesalahan (Error) Sistematis?",
    "id": "Kesalahan Konsisten (Offset Kalibrasi)."
  },
  {
    "en": "Apa Itu Kesalahan (Error) Acak (Random Error)?",
    "id": "Kesalahan Tak Terduga (Noise Lingkungan)."
  },
  {
    "en": "Apa Itu Kesalahan (Error) Nol (Zero Error)?",
    "id": "Alat Ukur Tidak Menunjuk Nol (Awal)."
  },
  {
    "en": "Apa Itu Kesalahan (Error) Rentang (Span Error)?",
    "id": "Kesalahan Kemiringan (Slope) Pengukuran."
  },
  {
    "en": "Apa Itu Histeresis (Hysteresis) Pengukuran?",
    "id": "Pembacaan Berbeda (Input Naik Vs Turun)."
  },
  {
    "en": "Apa Itu Kapasitansi Miller (Miller Capacitance)?",
    "id": "Kapasitansi Internal (Input Ke Output)."
  },
  {
    "en": "Nama Kapasitansi Miller (Miller Capacitance) (MOSFET (Metal Oxide Semiconductor FET))?",
    "id": "Kapasitansi Gate-Drain (Cgd)."
  },
  {
    "en": "Apa Itu Dataran Miller (Miller Plateau)?",
    "id": "Tegangan Gate (Gerbang) Datar Saat Switching."
  },
  {
    "en": "Akibat Dataran Miller (Miller Plateau)?",
    "id": "Memperlambat Waktu Switching Transistor."
  },
  {
    "en": "Apa Itu Muatan Gerbang (Gate Charge) (Qg)?",
    "id": "Total Muatan Mengisi Gerbang (Gate)."
  },
  {
    "en": "Mengapa Muatan Gerbang (Qg) Penting?",
    "id": "Menentukan Kebutuhan Arus Driver."
  },
  {
    "en": "Apa Itu Waktu Pemulihan Balik (Trr)?",
    "id": "Waktu Pemulihan Dioda (Reverse Recovery)."
  },
  {
    "en": "Dampak Waktu Pemulihan Balik (Trr)?",
    "id": "Kerugian Switching (Panas)."
  },
  {
    "en": "Apa Itu Dioda Bodi (Body Diode) MOSFET?",
    "id": "Dioda Parasitik Internal (Drain-Source)."
  },
  {
    "en": "Apa Itu Energi Avalanche (EAS)?",
    "id": "Energi Maksimum Ditahan Saat Breakdown."
  },
  {
    "en": "Apa Itu SOA (Safe Operating Area) Maju (Forward Bias)?",
    "id": "Batas Aman Saat Transistor ON."
  },
  {
    "en": "Apa Itu SOA (Safe Operating Area) Mundur (Reverse Bias)?",
    "id": "Batas Aman Saat Transistor OFF."
  },
  {
    "en": "Apa Itu Proteksi Desaturasi (Desaturation)?",
    "id": "Proteksi Hubung Singkat IGBT (Insulated Gate Bipolar Transistor)."
  },
  {
    "en": "Apa Itu Kelvin Source (Sumber Kelvin)?",
    "id": "Koneksi Pin Source (Sumber) Terpisah (Driver)."
  },
  {
    "en": "Tujuan Kelvin Source (Sumber Kelvin)?",
    "id": "Mengurangi Induktansi Parasitik Jalur Kontrol."
  },
  {
    "en": "Apa Itu Sinyal Single-Ended (Ujung Tunggal)?",
    "id": "Sinyal Diukur Relatif Terhadap Ground."
  },
  {
    "en": "Contoh Sinyal Single-Ended (Ujung Tunggal)?",
    "id": "UART (Universal Asynchronous Receiver-Transmitter), I2C (Inter-Integrated Circuit), SPI (Serial Peripheral Interface)."
  },
  {
    "en": "Apa Itu Sinyal Diferensial (Differential)?",
    "id": "Sinyal Diukur (Selisih Dua Kabel)."
  },
  {
    "en": "Contoh Sinyal Diferensial (Differential)?",
    "id": "RS485, CAN (Controller Area Network), Ethernet, USB (Universal Serial Bus)."
  },
  {
    "en": "Keuntungan Sinyal Diferensial (Differential)?",
    "id": "Sangat Tahan Noise (Mode Common)."
  },
  {
    "en": "Apa Itu Terminasi Bus (Bus Termination)?",
    "id": "Resistor Di Ujung Saluran Transmisi."
  },
  {
    "en": "Tujuan Terminasi Bus (Bus Termination)?",
    "id": "Mencegah Pantulan Sinyal (Refleksi)."
  },
  {
    "en": "Nilai Resistor Terminasi (Umum)?",
    "id": "Seratus Dua Puluh Ohm (120 Ω)."
  },
  {
    "en": "Apa Itu Resistor Pull-Up I2C (Inter-Integrated Circuit)?",
    "id": "Menjaga Jalur Bus Logika Tinggi (Idle)."
  },
  {
    "en": "Mengapa I2C (Inter-Integrated Circuit) Perlu Pull-Up?",
    "id": "Menggunakan Output Tipe Open-Drain."
  },
  {
    "en": "Apa Itu Arbitrasi (Arbitration) Bus?",
    "id": "Proses Penentuan Master Pengguna Bus."
  },
  {
    "en": "Bus Apa Mendukung Multi-Master?",
    "id": "I2C (Inter-Integrated Circuit), CAN (Controller Area Network)."
  },
  {
    "en": "Apa Itu Collision Detection (Deteksi Tabrakan)?",
    "id": "Deteksi Dua Perangkat Transmisi Bersamaan."
  },
  {
    "en": "Apa Itu Fotometri (Photometry)?",
    "id": "Ilmu Pengukuran Cahaya (Persepsi Manusia)."
  },
  {
    "en": "Apa Itu Radiometri (Radiometry)?",
    "id": "Ilmu Pengukuran Energi Elektromagnetik Total."
  },
  {
    "en": "Apa Fluks Cahaya (Luminous Flux)?",
    "id": "Total Daya Cahaya (Tampak Mata)."
  },
  {
    "en": "Apa Satuan Fluks Cahaya?",
    "id": "Lumen (lm)."
  },
  {
    "en": "Apa Fluks Radiasi (Radiant Flux)?",
    "id": "Total Daya Radiasi (Semua Gelombang)."
  },
  {
    "en": "Apa Satuan Fluks Radiasi?",
    "id": "Watt (W)."
  },
  {
    "en": "Apa Efisiensi Cahaya (Luminous Efficacy)?",
    "id": "Ukuran Efisiensi (Lumen Per Watt)."
  },
  {
    "en": "Apa Intensitas Cahaya (Luminous Intensity)?",
    "id": "Daya Cahaya Per Sudut Ruang."
  },
  {
    "en": "Apa Satuan Intensitas Cahaya?",
    "id": "Candela (cd)."
  },
  {
    "en": "Apa Iluminansi (Illuminance)?",
    "id": "Fluks Cahaya Jatuh Pada Permukaan."
  },
  {
    "en": "Apa Satuan Iluminansi (Illuminance)?",
    "id": "Lux (lx) (Lumen Per Meter Persegi)."
  },
  {
    "en": "Apa Luminansi (Luminance)?",
    "id": "Kecerahan Permukaan (Cahaya Pantul)."
  },
  {
    "en": "Apa Satuan Luminansi (Luminance)?",
    "id": "Candela Per Meter Persegi (cd/m²)."
  },
  {
    "en": "Apa Itu Saturasi (Saturation) Warna?",
    "id": "Kemurnian Atau Intensitas Warna."
  },
  {
    "en": "Apa Itu Rona (Hue) Warna?",
    "id": "Atribut Warna (Merah, Hijau, Biru)."
  },
  {
    "en": "Apa Itu Model Warna RGB (Red Green Blue)?",
    "id": "Model Aditif (Cahaya)."
  },
  {
    "en": "Apa Itu Model Warna CMY (Cyan Magenta Yellow)?",
    "id": "Model Subtraktif (Pigmen, Cetak)."
  },
  {
    "en": "Apa Itu Model Warna HSV (Hue Saturation Value)?",
    "id": "Model Warna Intuitif Manusia."
  },
  {
    "en": "Apa Itu Diagram Kromatisitas (Chromaticity Diagram) CIE?",
    "id": "Peta Representasi Warna (Gamut)."
  },
  {
    "en": "Apa Itu Indeks Rendering Warna (CRI)?",
    "id": "Akurasi Sumber Cahaya Tampilkan Warna."
  },
  {
    "en": "Apa Kepanjangan CCT (Correlated Color Temperature)?",
    "id": "Correlated Color Temperature (Suhu Warna)."
  },
  {
    "en": "Apa Satuan CCT (Correlated Color Temperature)?",
    "id": "Kelvin (K)."
  },
  {
    "en": "Apa Itu Warna Hangat (Warm White)?",
    "id": "CCT (Correlated Color Temperature) Rendah (Kekuningan)."
  },
  {
    "en": "Apa Itu Warna Dingin (Cool White)?",
    "id": "CCT (Correlated Color Temperature) Tinggi (Kebiruan)."
  },
  {
    "en": "Apa Itu Radiator Benda Hitam (Black Body)?",
    "id": "Objek Ideal (Pemancar Panas Sempurna)."
  },
  {
    "en": "Apa Itu Hukum Stefan-Boltzmann?",
    "id": "Daya Radiasi Total (Proporsional T Pangkat 4)."
  },
  {
    "en": "Apa Itu Hukum Pergeseran Wien (Wien's Law)?",
    "id": "Panjang Gelombang Puncak (Bergeser Suhu)."
  },
  {
    "en": "Apa Itu Elektrifikasi (Electrification) Perkeretaapian?",
    "id": "Penyediaan Tenaga Listrik Untuk Kereta."
  },
  {
    "en": "Apa Kepanjangan LAA (Listrik Aliran Atas)?",
    "id": "Listrik Aliran Atas."
  },
  {
    "en": "Apa Nama Lain LAA (Listrik Aliran Atas)?",
    "id": "Overhead Line (OHL) Atau Katenari (Catenary)."
  },
  {
    "en": "Apa Itu Pantograf (Pantograph)?",
    "id": "Kontak Pengambil Arus Di Atap Kereta."
  },
  {
    "en": "Apa Itu Kawat Kontak (Contact Wire)?",
    "id": "Kabel Bawah LAA (Listrik Aliran Atas) (Disentuh Pantograf)."
  },
  {
    "en": "Apa Itu Kawat Kurir (Messenger/Catenary Wire)?",
    "id": "Kabel Penyangga Utama LAA (Listrik Aliran Atas)."
  },
  {
    "en": "Apa Itu Dropper (Penitis)?",
    "id": "Kawat Penghubung Kawat Kurir Dan Kontak."
  },
  {
    "en": "Apa Itu Sistem Rel Ketiga (Third Rail)?",
    "id": "Sumber Listrik Di Samping Rel."
  },
  {
    "en": "Apa Alat Pengambil Arus Rel Ketiga?",
    "id": "Sepatu Kontak (Contact Shoe)."
  },
  {
    "en": "Tegangan LAA (Listrik Aliran Atas) KRL (Kereta Rel Listrik) Indonesia?",
    "id": "Seribu Lima Ratus Volt DC (Direct Current)."
  },
  {
    "en": "Tegangan LAA (Listrik Aliran Atas) Kereta Cepat?",
    "id": "Dua Puluh Lima Kilo Volt AC (Alternating Current)."
  },
  {
    "en": "Apa Itu Gardu Traksi (Traction Substation)?",
    "id": "Gardu Induk Pemasok Listrik Kereta."
  },
  {
    "en": "Apa Itu Sirkuit Rel (Track Circuit)?",
    "id": "Sistem Deteksi Keberadaan Kereta (Rel)."
  },
  {
    "en": "Apa Kepanjangan ATP (Automatic Train Protection)?",
    "id": "Automatic Train Protection."
  },
  {
    "en": "Apa Fungsi ATP (Automatic Train Protection)?",
    "id": "Mencegah Kecelakaan (Pengereman Otomatis)."
  },
  {
    "en": "Apa Kepanjangan ATO (Automatic Train Operation)?",
    "id": "Automatic Train Operation."
  },
  {
    "en": "Apa Fungsi ATO (Automatic Train Operation)?",
    "id": "Operasi Kereta Otomatis (Masinis Mengawasi)."
  },
  {
    "en": "Apa Itu Balise (Balise)?",
    "id": "Transponder Data Di Antara Rel."
  },
  {
    "en": "Apa Kepanjangan BEV (Battery Electric Vehicle)?",
    "id": "Battery Electric Vehicle."
  },
  {
    "en": "Apa Kepanjangan PHEV (Plug-in Hybrid Electric Vehicle)?",
    "id": "Plug-in Hybrid Electric Vehicle."
  },
  {
    "en": "Apa Kepanjangan FCEV (Fuel Cell Electric Vehicle)?",
    "id": "Fuel Cell Electric Vehicle."
  },
  {
    "en": "Apa Itu On-Board Charger (OBC)?",
    "id": "Pengisi Daya Internal Mobil (AC (Alternating Current) Ke DC (Direct Current))."
  },
  {
    "en": "Apa Itu Pengisian (Charging) Level 1?",
    "id": "Pengisian AC (Alternating Current) Lambat (Stop Kontak Rumah)."
  },
  {
    "en": "Apa Itu Pengisian (Charging) Level 2?",
    "id": "Pengisian AC (Alternating Current) Sedang (Daya Lebih Tinggi)."
  },
  {
    "en": "Apa Itu Pengisian (Charging) Level 3?",
    "id": "Pengisian Cepat DC (Direct Current) (DC (Direct Current) Fast Charging)."
  },
  {
    "en": "Apa Kepanjangan CCS (Combined Charging System)?",
    "id": "Combined Charging System."
  },
  {
    "en": "Apa Itu Konektor Tipe 1 (J1772)?",
    "id": "Standar Konektor AC (Alternating Current) (Amerika/Jepang)."
  },
  {
    "en": "Apa Itu Konektor Tipe 2 (Mennekes)?",
    "id": "Standar Konektor AC (Alternating Current) (Eropa)."
  },
  {
    "en": "Apa Itu Konektor CHAdeMO (Charge de Move)?",
    "id": "Standar Konektor DC (Direct Current) (Jepang)."
  },
  {
    "en": "Apa Kepanjangan V2G (Vehicle-to-Grid)?",
    "id": "Vehicle-to-Grid (Mobil Ke Jaringan)."
  },
  {
    "en": "Apa Kepanjangan V2L (Vehicle-to-Load)?",
    "id": "Vehicle-to-Load (Mobil Ke Beban)."
  },
  {
    "en": "Apa Itu Penyeimbangan Sel (Cell Balancing) Pasif?",
    "id": "Membuang Energi Berlebih (Resistor)."
  },
  {
    "en": "Apa Itu Penyeimbangan Sel (Cell Balancing) Aktif?",
    "id": "Memindahkan Energi Antar Sel."
  },
  {
    "en": "Apa Itu Inverter Traksi (Traction Inverter)?",
    "id": "Kontroler Motor Listrik (Penggerak)."
  },
  {
    "en": "Apa Itu Transformasi-Z (Z-Transform)?",
    "id": "Analisis Sistem Waktu Diskret (Digital)."
  },
  {
    "en": "Apa Itu Bidang-Z (Z-Plane)?",
    "id": "Bidang Kompleks Representasi Domain-Z."
  },
  {
    "en": "Apa Itu Lingkaran Satuan (Unit Circle)?",
    "id": "Lingkaran Jari-Jari Satu (Bidang-Z)."
  },
  {
    "en": "Kapan Sistem Diskret Stabil?",
    "id": "Semua Kutub (Pole) Di Dalam Lingkaran Satuan."
  },
  {
    "en": "Kapan Sistem Diskret Tidak Stabil?",
    "id": "Kutub (Pole) Di Luar Lingkaran Satuan."
  },
  {
    "en": "Kapan Sistem Diskret Marginal Stabil?",
    "id": "Kutub (Pole) Tepat Di Lingkaran Satuan."
  },
  {
    "en": "Apa Itu Kutub (Pole) Domain-Z?",
    "id": "Akar Penyebut Fungsi Alih (H(z))."
  },
  {
    "en": "Apa Itu Nol (Zero) Domain-Z?",
    "id": "Akar Pembilang Fungsi Alih (H(z))."
  },
  {
    "en": "Apa Itu Persamaan Beda (Difference Equation)?",
    "id": "Representasi Matematis Filter Digital."
  },
  {
    "en": "Apa Itu Kuantisasi Koefisien (Coefficient Quantization)?",
    "id": "Pembulatan Nilai Koefisien Filter."
  },
  {
    "en": "Apa Itu Filter CIC (Cascaded Integrator-Comb)?",
    "id": "Filter Desimasi Interpolasi Efisien."
  },
  {
    "en": "Apa Itu Filter Rata-Rata Bergerak (Moving Average)?",
    "id": "Filter FIR (Finite Impulse Response) Sederhana (LPF (Low Pass Filter))."
  },
  {
    "en": "Apa Itu Orde (Order) Filter Digital?",
    "id": "Jumlah Tundaan Memori Filter."
  },
  {
    "en": "Apa Itu Filter Lattice (Kisi)?",
    "id": "Struktur Implementasi Filter Digital."
  },
  {
    "en": "Apa Itu Bilangan Kompleks (Complex Number)?",
    "id": "Bilangan Bentuk (a + jb)."
  },
  {
    "en": "Mengapa Teknik Elektro Pakai Simbol 'j'?",
    "id": "Simbol 'i' Sudah Dipakai Arus Listrik."
  },
  {
    "en": "Apa Itu Konjugasi Kompleks (Complex Conjugate)?",
    "id": "Mengubah Tanda Bagian Imajiner (jb)."
  },
  {
    "en": "Apa Itu Bentuk Polar (Phasor)?",
    "id": "Bentuk Magnitudo Dan Sudut Fasa."
  },
  {
    "en": "Apa Itu Rumus Euler (Euler's Formula)?",
    "id": "Menghubungkan Eksponensial Kompleks Sinusoid."
  },
  {
    "en": "Apa Itu Konektor D-Sub (D-Subminiature)?",
    "id": "Konektor Bentuk Perisai D."
  },
  {
    "en": "Apa Itu Konektor DE-9 (D-Sub 9-Pin)?",
    "id": "Konektor Umum Port Serial RS-232."
  },
  {
    "en": "Apa Itu Konektor DB-25 (D-Sub 25-Pin)?",
    "id": "Konektor Umum Port Paralel (LPT)."
  },
  {
    "en": "Apa Itu Konektor Centronics (Centronics)?",
    "id": "Konektor Port Paralel Sisi Printer."
  },
  {
    "en": "Apa Itu Konektor DIN (Deutsches Institut für Normung)?",
    "id": "Konektor Standar Bundar (Jerman)."
  },
  {
    "en": "Apa Itu Konektor Mini-DIN (Mini-DIN)?",
    "id": "Konektor DIN (Deutsches Institut für Normung) Ukuran Kecil."
  },
  {
    "en": "Contoh Penggunaan Konektor Mini-DIN (Mini-DIN)?",
    "id": "S-Video, Port PS/2."
  },
  {
    "en": "Apa Itu Konektor PS/2 (Personal System 2)?",
    "id": "Konektor Keyboard Mouse Kuno (Mini-DIN 6)."
  },
  {
    "en": "Apa Itu Konektor S-Video (Separated Video)?",
    "id": "Konektor Video (Luma Kroma Terpisah)."
  },
  {
    "en": "Apa Itu Konektor RCA (Radio Corporation of America)?",
    "id": "Konektor Audio Video Analog (Phono)."
  },
  {
    "en": "Apa Itu Konektor F (F Connector)?",
    "id": "Konektor Koaksial Antena TV."
  },
  {
    "en": "Apa Itu Konektor BNC (Bayonet Neill-Concelman)?",
    "id": "Konektor Koaksial Tipe Kunci Bayonet."
  },
  {
    "en": "Apa Itu Konektor TNC (Threaded Neill-Concelman)?",
    "id": "Konektor BNC (Bayonet Neill-Concelman) Versi Ulir (Drat)."
  },
  {
    "en": "Apa Itu Konektor SMA (SubMiniature Version A)?",
    "id": "Konektor Koaksial RF (Radio Frequency) Ulir Kecil."
  },
  {
    "en": "Apa Itu Konektor TRS (Tip-Ring-Sleeve)?",
    "id": "Konektor Jack Audio (Stereo Seimbang)."
  },
  {
    "en": "Apa Itu Konektor TS (Tip-Sleeve)?",
    "id": "Konektor Jack Audio (Mono Tidak Seimbang)."
  },
  {
    "en": "Apa Itu Konektor TRRS (Tip-Ring-Ring-Sleeve)?",
    "id": "Konektor Jack Audio (Headset Mikrofon)."
  },
  {
    "en": "Apa Itu Konektor XLR (XLR Connector)?",
    "id": "Konektor Audio Seimbang Profesional (3-Pin)."
  },
  {
    "en": "Apa Itu Konektor Speakon (Speakon)?",
    "id": "Konektor Speaker Profesional (Daya Tinggi)."
  },
  {
    "en": "Apa Itu Konektor Pisang (Banana Connector)?",
    "id": "Konektor Uji Laboratorium (Test Lead)."
  },
  {
    "en": "Apa Itu Konektor Sekop (Spade Connector)?",
    "id": "Konektor Terminal (Bentuk Garpu)."
  },
  {
    "en": "Apa Itu Konektor Cincin (Ring Connector)?",
    "id": "Konektor Terminal (Bentuk Cincin Baut)."
  },
  {
    "en": "Apa Kepanjangan IDC (Insulation Displacement Connector)?",
    "id": "Insulation Displacement Connector."
  },
  {
    "en": "Prinsip Kerja Konektor IDC (Insulation Displacement Connector)?",
    "id": "Menjepit Kabel (Tanpa Mengupas Isolasi)."
  },
  {
    "en": "Contoh Konektor IDC (Insulation Displacement Connector)?",
    "id": "Konektor Kabel Pita (Ribbon Cable)."
  },
  {
    "en": "Apa Itu Konektor JST (Japan Solderless Terminal)?",
    "id": "Konektor PCB (Printed Circuit Board) Umum (Kecil)."
  },
  {
    "en": "Apa Itu Konektor Molex (Molex)?",
    "id": "Konektor Catu Daya Internal PC (Personal Computer)."
  },
  {
    "en": "Apa Kepanjangan M.2 (M-Dot-Two)?",
    "id": "Next Generation Form Factor (NGFF)."
  },
  {
    "en": "Fungsi Konektor M.2 (M-Dot-Two)?",
    "id": "Konektor SSD (Solid State Drive) Kartu Ekspansi Internal."
  },
  {
    "en": "Apa Kepanjangan SATA (Serial AT Attachment)?",
    "id": "Serial AT Attachment."
  },
  {
    "en": "Fungsi Konektor SATA (Serial AT Attachment)?",
    "id": "Konektor Hard Drive (HDD (Hard Disk Drive)) SSD (Solid State Drive)."
  },
  {
    "en": "Apa Kepanjangan PATA (Parallel AT Attachment)?",
    "id": "Parallel AT Attachment."
  },
  {
    "en": "Nama Lain Konektor PATA (Parallel AT Attachment)?",
    "id": "Konektor IDE (Integrated Drive Electronics)."
  },
  {
    "en": "Apa Kepanjangan SCART (Syndicat des Constructeurs d'Appareils)?",
    "id": "Konektor Audio Video Analog Eropa (21-Pin)."
  },
  {
    "en": "Apa Kepanjangan USB (Universal Serial Bus)?",
    "id": "Universal Serial Bus."
  },
  {
    "en": "Apa Itu USB (Universal Serial Bus) Tipe-A?",
    "id": "Konektor USB (Universal Serial Bus) Standar (Persegi Panjang)."
  },
  {
    "en": "Apa Itu USB (Universal Serial Bus) Tipe-B?",
    "id": "Konektor USB (Universal Serial Bus) Periferal (Kotak)."
  },
  {
    "en": "Apa Itu USB (Universal Serial Bus) Tipe-C?",
    "id": "Konektor USB (Universal Serial Bus) Oval (Reversibel)."
  },
  {
    "en": "Apa Itu USB (Universal Serial Bus) Micro-B?",
    "id": "Konektor USB (Universal Serial Bus) Umum Ponsel Lama."
  },
  {
    "en": "Apa Itu USB (Universal Serial Bus) Mini-B?",
    "id": "Konektor USB (Universal Serial Bus) Kamera Digital Lama."
  },
  {
    "en": "Apa Kepanjangan USB-PD (Universal Serial Bus Power Delivery)?",
    "id": "USB (Universal Serial Bus) Power Delivery (Pengisian Cepat)."
  },
  {
    "en": "Apa Itu Model OSI (Open Systems Interconnection)?",
    "id": "Model Konseptual Jaringan (Tujuh Lapisan)."
  },
  {
    "en": "Sebutkan Lapisan Pertama (L1) OSI?",
    "id": "Lapisan Fisik (Physical Layer)."
  },
  {
    "en": "Sebutkan Lapisan Kedua (L2) OSI?",
    "id": "Lapisan Tautan Data (Data Link Layer)."
  },
  {
    "en": "Sebutkan Lapisan Ketiga (L3) OSI?",
    "id": "Lapisan Jaringan (Network Layer)."
  },
  {
    "en": "Sebutkan Lapisan Keempat (L4) OSI?",
    "id": "Lapisan Transportasi (Transport Layer)."
  },
  {
    "en": "Sebutkan Lapisan Kelima (L5) OSI?",
    "id": "Lapisan Sesi (Session Layer)."
  },
  {
    "en": "Sebutkan Lapisan Keenam (L6) OSI?",
    "id": "Lapisan Presentasi (Presentation Layer)."
  },
  {
    "en": "Sebutkan Lapisan Ketujuh (L7) OSI?",
    "id": "Lapisan Aplikasi (Application Layer)."
  },
  {
    "en": "Fungsi Lapisan Fisik (Physical Layer)?",
    "id": "Transmisi Bit Mentah (Kabel, Sinyal)."
  },
  {
    "en": "Fungsi Lapisan Tautan Data (Data Link)?",
    "id": "Pengalamatan Fisik (MAC), Deteksi Error."
  },
  {
    "en": "Fungsi Lapisan Jaringan (Network Layer)?",
    "id": "Perutean (Routing) Pengalamatan Logis (IP)."
  },
  {
    "en": "Fungsi Lapisan Transportasi (Transport Layer)?",
    "id": "Koneksi Ujung-Ke-Ujung (TCP/UDP)."
  },
  {
    "en": "Apa Kepanjangan TCP (Transmission Control Protocol)?",
    "id": "Transmission Control Protocol (Andal)."
  },
  {
    "en": "Apa Kepanjangan UDP (User Datagram Protocol)?",
    "id": "User Datagram Protocol (Cepat)."
  },
  {
    "en": "Apa Itu Model TCP/IP (Transmission Control Protocol)?",
    "id": "Model Praktis Jaringan (Empat Lapisan)."
  },
  {
    "en": "Apa Itu Alamat MAC (Media Access Control)?",
    "id": "Alamat Fisik Unik Perangkat Keras."
  },
  {
    "en": "Apa Itu Alamat IP (Internet Protocol)?",
    "id": "Alamat Logis Perangkat Jaringan."
  },
  {
    "en": "Apa Itu Subnet Mask?",
    "id": "Menentukan Porsi Jaringan Alamat IP."
  },
  {
    "en": "Apa Itu Gateway (Gerbang) Default?",
    "id": "Router (Perute) Pintu Keluar Jaringan Lokal."
  },
  {
    "en": "Apa Kepanjangan DNS (Domain Name System)?",
    "id": "Domain Name System."
  },
  {
    "en": "Fungsi DNS (Domain Name System)?",
    "id": "Menerjemahkan Nama Domain Ke Alamat IP."
  },
  {
    "en": "Apa Kepanjangan DHCP (Dynamic Host Configuration Protocol)?",
    "id": "Dynamic Host Configuration Protocol."
  },
  {
    "en": "Fungsi DHCP (Dynamic Host Configuration Protocol)?",
    "id": "Memberikan Alamat IP Otomatis."
  },
  {
    "en": "Apa Itu Port (Protokol Transportasi)?",
    "id": "Nomor Identifikasi Layanan Aplikasi."
  },
  {
    "en": "Apa Itu Soket (Socket) Jaringan?",
    "id": "Kombinasi Alamat IP Dan Nomor Port."
  },
  {
    "en": "Apa Itu Ping (Perintah Ping)?",
    "id": "Alat Uji Konektivitas Jaringan (ICMP)."
  },
  {
    "en": "Apa Kepanjangan ICMP (Internet Control Message Protocol)?",
    "id": "Internet Control Message Protocol."
  },
  {
    "en": "Apa Itu Traceroute (Tracert)?",
    "id": "Alat Pelacak Rute (Lompatan) Jaringan."
  },
  {
    "en": "Apa Itu Hub (Jaringan)?",
    "id": "Perangkat L1 (Menyiarkan Sinyal Ke Semua)."
  },
  {
    "en": "Apa Itu Switch (Jaringan)?",
    "id": "Perangkat L2 (Meneruskan Berdasar MAC)."
  },
  {
    "en": "Apa Itu Router (Perute)?",
    "id": "Perangkat L3 (Menghubungkan Jaringan Berbeda)."
  },
  {
    "en": "Apa Itu Firewall (Jaringan)?",
    "id": "Perangkat Keamanan (Filter Lalu Lintas)."
  },
  {
    "en": "Apa Kepanjangan LAN (Local Area Network)?",
    "id": "Local Area Network (Jaringan Area Lokal)."
  },
  {
    "en": "Apa Kepanjangan WAN (Wide Area Network)?",
    "id": "Wide Area Network (Jaringan Area Luas)."
  },
  {
    "en": "Apa Kepanjangan MAN (Metropolitan Area Network)?",
    "id": "Metropolitan Area Network (Jaringan Area Kota)."
  },
  {
    "en": "Apa Kepanjangan WLAN (Wireless Local Area Network)?",
    "id": "Wireless Local Area Network (Wi-Fi)."
  },
  {
    "en": "Apa Kepanjangan VPN (Virtual Private Network)?",
    "id": "Virtual Private Network."
  },
  {
    "en": "Apa Itu Enkapsulasi (Encapsulation) Data?",
    "id": "Proses Penambahan Header Lapisan OSI."
  },
  {
    "en": "Apa Itu Dekapsulasi (Decapsulation) Data?",
    "id": "Proses Pelepasan Header Lapisan OSI."
  },
  {
    "en": "Apa Nama Data Unit (PDU) L4?",
    "id": "Segmen (TCP (Transmission Control Protocol)) Atau Datagram (UDP (User Datagram Protocol))."
  },
  {
    "en": "Apa Nama Data Unit (PDU) L3?",
    "id": "Paket (Packet)."
  },
  {
    "en": "Apa Nama Data Unit (PDU) L2?",
    "id": "Frame (Bingkai)."
  },
  {
    "en": "Apa Nama Data Unit (PDU) L1?",
    "id": "Bit (Bit)."
  },
  {
    "en": "Apa Itu Bentuk Gelombang Sinusoidal Murni?",
    "id": "Gelombang AC (Alternating Current) Ideal Tanpa Distorsi."
  },
  {
    "en": "Apa Itu Gelombang Non-Sinusoidal?",
    "id": "Gelombang AC (Alternating Current) (Tergabung Harmonisa)."
  },
  {
    "en": "Contoh Gelombang Non-Sinusoidal?",
    "id": "Kotak, Segitiga, Gigi Gergaji."
  },
  {
    "en": "Apa Itu Deret Fourier (Fourier Series)?",
    "id": "Dekomposisi Sinyal Periodik Ke Sinusoid."
  },
  {
    "en": "Apa Itu Frekuensi Fundamental (Dasar)?",
    "id": "Frekuensi Terendah (Komponen Utama)."
  },
  {
    "en": "Apa Itu Harmonisa (Harmonics)?",
    "id": "Komponen Frekuensi Kelipatan Fundamental."
  },
  {
    "en": "Apa Itu Harmonisa Orde Ketiga?",
    "id": "Frekuensi Tiga Kali Lipat Fundamental."
  },
  {
    "en": "Apa Itu Distorsi Harmonisa Total (THD)?",
    "id": "Ukuran Distorsi Bentuk Gelombang."
  },
  {
    "en": "Penyebab Utama Harmonisa Jaringan Listrik?",
    "id": "Beban Non-Linear (SMPS (Switch Mode Power Supply), Penyearah)."
  },
  {
    "en": "Masalah Akibat Harmonisa?",
    "id": "Overheating Netral, Kesalahan Ukur."
  },
  {
    "en": "Apa Itu Harmonisa Urutan Positif (1, 4, 7)?",
    "id": "Medan Putar Searah Fundamental."
  },
  {
    "en": "Apa Itu Harmonisa Urutan Negatif (2, 5, 8)?",
    "id": "Medan Putar Berlawanan (Panas Motor)."
  },
  {
    "en": "Apa Itu Harmonisa Urutan Nol (3, 6, 9)?",
    "id": "Sefasa (Menumpuk Di Netral)."
  },
  {
    "en": "Apa Itu Resonansi Harmonisa?",
    "id": "Resonansi Jaringan (Induktansi Kapasitansi)."
  },
  {
    "en": "Apa Itu Filter Harmonisa Pasif?",
    "id": "Filter RLC (Resistor-Inductor-Capacitor) (Menjebak Frekuensi)."
  },
  {
    "en": "Apa Itu Filter Harmonisa Aktif?",
    "id": "Elektronika Daya (Injeksi Arus Lawan)."
  },
  {
    "en": "Apa Itu Trafo K-Factor (K-Rated)?",
    "id": "Trafo Dirancang Tahan Panas Harmonisa."
  },
  {
    "en": "Apa Itu Trafo Pemisah (Isolation Transformer)?",
    "id": "Isolasi Galvatis Antar Sisi."
  },
  {
    "en": "Apa Itu Trafo Delta-Wye (Δ-Y)?",
    "id": "Konfigurasi Belitan Trafo Tiga Fasa."
  },
  {
    "en": "Fungsi Trafo Delta-Wye (Harmonisa)?",
    "id": "Menjebak Harmonisa Urutan Nol (Sisi Delta)."
  },
  {
    "en": "Apa Itu Trafo Zigzag (Zigzag)?",
    "id": "Trafo Pentanahan (Menyediakan Netral)."
  },
  {
    "en": "Apa Itu Arus Triplen (Triplen Harmonics)?",
    "id": "Harmonisa Kelipatan Tiga (3, 9, 15)."
  },
  {
    "en": "Apa Itu Efek Kulit (Skin Effect)?",
    "id": "Arus AC (Alternating Current) Mengalir Di Permukaan Konduktor."
  },
  {
    "en": "Dampak Efek Kulit (Skin Effect)?",
    "id": "Hambatan Efektif AC (Alternating Current) Meningkat."
  },
  {
    "en": "Apa Itu Efek Kedekatan (Proximity Effect)?",
    "id": "Distribusi Arus Akibat Konduktor Berdekatan."
  },
  {
    "en": "Apa Itu Kabel Litz (Litz Wire)?",
    "id": "Kabel Serabut Terisolasi (Mengurangi Efek Kulit)."
  },
  {
    "en": "Apa Itu Transduser (Transducer)?",
    "id": "Pengubah Satu Bentuk Energi Ke Bentuk Lain."
  },
  {
    "en": "Apa Itu Sensor (Sensor)?",
    "id": "Perangkat Pendeteksi Perubahan Fisik."
  },
  {
    "en": "Apa Itu Aktuator (Actuator)?",
    "id": "Perangkat Penghasil Gerakan (Mekanis)."
  },
  {
    "en": "Apa Itu Sensor Aktif?",
    "id": "Sensor Membutuhkan Sumber Daya Eksternal."
  },
  {
    "en": "Apa Itu Sensor Pasif?",
    "id": "Sensor Menghasilkan Sinyal (Tanpa Daya Luar)."
  },
  {
    "en": "Contoh Sensor Pasif?",
    "id": "Termokopel, Piezoelektrik, Sel Surya."
  },
  {
    "en": "Contoh Sensor Aktif?",
    "id": "RTD (Resistance Temperature Detector), Strain Gauge, LDR (Light Dependent Resistor)."
  },
  {
    "en": "Apa Itu Rentang (Range) Sensor?",
    "id": "Batas Minimum Maksimum Pengukuran."
  },
  {
    "en": "Apa Itu Span (Rentang Ukur) Sensor?",
    "id": "Perbedaan Nilai Maksimum Minimum."
  },
  {
    "en": "Apa Itu Akurasi (Accuracy) Sensor?",
    "id": "Kedekatan Nilai Ukur Nilai Sebenarnya."
  },
  {
    "en": "Apa Itu Presisi (Precision) Sensor?",
    "id": "Kemampuan Reproduksi Hasil Ukur (Repeatability)."
  },
  {
    "en": "Apa Itu Resolusi (Resolution) Sensor?",
    "id": "Perubahan Terkecil Yang Dapat Dideteksi."
  },
  {
    "en": "Apa Itu Sensitivitas (Sensitivity) Sensor?",
    "id": "Rasio Perubahan Output Terhadap Input."
  },
  {
    "en": "Apa Itu Linearitas (Linearity) Sensor?",
    "id": "Kesesuaian Kurva Sensor Garis Lurus."
  },
  {
    "en": "Apa Itu Histeresis (Hysteresis) Sensor?",
    "id": "Perbedaan Output (Input Naik Vs Turun)."
  },
  {
    "en": "Apa Itu Waktu Respon (Response Time) Sensor?",
    "id": "Waktu Sensor Merespon Perubahan Input."
  },
  {
    "en": "Apa Itu Drift (Pergeseran) Sensor?",
    "id": "Perubahan Output Perlahan (Input Konstan)."
  },
  {
    "en": "Apa Itu Pengkondisian Sinyal (Signal Conditioning)?",
    "id": "Proses Pengolahan Sinyal Sensor."
  },
  {
    "en": "Apa Fungsi Pengkondisian Sinyal?",
    "id": "Penguatan, Filtrasi, Linearisasi, Isolasi."
  },
  {
    "en": "Apa Itu Penguat Instrumentasi (In-Amp)?",
    "id": "Penguat Diferensial Presisi Tinggi."
  },
  {
    "en": "Karakteristik Penguat Instrumentasi (In-Amp)?",
    "id": "CMRR (Common Mode Rejection Ratio) Tinggi, Impedansi Input Tinggi."
  },
  {
    "en": "Apa Itu Filter Anti-Aliasing?",
    "id": "Filter LPF (Low Pass Filter) Sebelum ADC (Analog to Digital Converter)."
  },
  {
    "en": "Apa Itu Linearisasi (Linearization)?",
    "id": "Membuat Respon Sensor Menjadi Linear."
  },
  {
    "en": "Apa Itu Kompensasi Sambungan Dingin (CJC)?",
    "id": "Koreksi Suhu Referensi Termokopel."
  },
  {
    "en": "Apa Itu Sensor Jembatan Wheatstone?",
    "id": "Sensor Resistif (Strain Gauge, RTD (Resistance Temperature Detector))."
  },
  {
    "en": "Apa Itu Kalibrasi (Calibration) Sensor?",
    "id": "Menyesuaikan Sensor Sesuai Standar Akurat."
  },
  {
    "en": "Apa Itu Kalibrasi Satu Titik (One-Point)?",
    "id": "Kalibrasi (Menggeser Offset Nol)."
  },
  {
    "en": "Apa Itu Kalibrasi Dua Titik (Two-Point)?",
    "id": "Kalibrasi (Mengatur Offset Dan Span)."
  },
  {
    "en": "Apa Itu Sensor Cerdas (Smart Sensor)?",
    "id": "Sensor (Pemrosesan Sinyal Internal)."
  },
  {
    "en": "Apa Itu Sensor Nirkabel (Wireless Sensor)?",
    "id": "Sensor (Transmisi Data Nirkabel)."
  },
  {
    "en": "Apa Kepanjangan WSN (Wireless Sensor Network)?",
    "id": "Wireless Sensor Network."
  },
  {
    "en": "Apa Kepanjangan IoT (Internet of Things)?",
    "id": "Internet of Things."
  },
  {
    "en": "Apa Tiga Komponen Utama IoT (Internet of Things)?",
    "id": "Sensor, Jaringan, Platform Cloud."
  },
  {
    "en": "Apa Kepanjangan IIoT (Industrial IoT)?",
    "id": "Industrial Internet of Things."
  },
  {
    "en": "Apa Kepanjangan MQTT (Message Queuing Telemetry Transport)?",
    "id": "Message Queuing Telemetry Transport."
  },
  {
    "en": "Apa Model Komunikasi MQTT (Message Queuing Telemetry Transport)?",
    "id": "Publikasi/Langganan (Publish/Subscribe)."
  },
  {
    "en": "Apa Itu Broker (Broker) MQTT (Message Queuing Telemetry Transport)?",
    "id": "Server Pusat Pengatur Pesan MQTT."
  },
  {
    "en": "Apa Itu Topik (Topic) MQTT (Message Queuing Telemetry Transport)?",
    "id": "Label Alamat Pesan (Hierarkis)."
  },
  {
    "en": "Apa Itu Kualitas Layanan (QoS) 0 MQTT?",
    "id": "At Most Once (Maksimal Sekali Kirim)."
  },
  {
    "en": "Apa Itu Kualitas Layanan (QoS) 1 MQTT?",
    "id": "At Least Once (Minimal Sekali Kirim)."
  },
  {
    "en": "Apa Itu Kualitas Layanan (QoS) 2 MQTT?",
    "id": "Exactly Once (Tepat Sekali Kirim)."
  },
  {
    "en": "Apa Kepanjangan CoAP (Constrained Application Protocol)?",
    "id": "Constrained Application Protocol."
  },
  {
    "en": "Apa Protokol Transportasi CoAP (Constrained Application Protocol)?",
    "id": "UDP (User Datagram Protocol) (Ringan)."
  },
  {
    "en": "Apa Kepanjangan LwM2M (Lightweight M2M)?",
    "id": "Lightweight Machine-to-Machine."
  },
  {
    "en": "Apa Kepanjangan LoRa (Long Range)?",
    "id": "Teknologi Modulasi RF (Radio Frequency) Jarak Jauh."
  },
  {
    "en": "Apa Kepanjangan LoRaWAN (Long Range Wide Area Network)?",
    "id": "Protokol Jaringan IoT (Internet of Things) (LoRa (Long Range))."
  },
  {
    "en": "Apa Itu Gateway (Gerbang) LoRaWAN (Long Range Wide Area Network)?",
    "id": "Jembatan Perangkat LoRa (Long Range) Ke Cloud."
  },
  {
    "en": "Apa Itu Sigfox (Sigfox)?",
    "id": "Teknologi Jaringan IoT (Internet of Things) Pita Sempit."
  },
  {
    "en": "Apa Kepanjangan NB-IoT (Narrowband IoT)?",
    "id": "Narrowband IoT (Internet of Things) (Berbasis Seluler)."
  },
  {
    "en": "Apa Itu BLE (Bluetooth Low Energy)?",
    "id": "Varian Bluetooth (Daya Sangat Rendah)."
  },
  {
    "en": "Apa Itu Zigbee (Zigbee)?",
    "id": "Protokol Jaringan Mesh (Daya Rendah)."
  },
  {
    "en": "Apa Itu Antena Cerdas (Smart Antenna)?",
    "id": "Antena Dengan Pemrosesan Sinyal Internal."
  },
  {
    "en": "Apa Itu Pembentukan Sinar (Beamforming)?",
    "id": "Mengarahkan Sinyal Antena Secara Elektronik."
  },
  {
    "en": "Apa Itu Larik Antena (Antenna Array)?",
    "id": "Kumpulan Elemen Antena Bekerja Sama."
  },
  {
    "en": "Apa Itu Larik Bertahap (Phased Array)?",
    "id": "Larik (Arah Sinar Dikontrol Fasa)."
  },
  {
    "en": "Apa Kepanjangan MIMO (Multiple-Input Multiple-Output)?",
    "id": "Multiple-Input Multiple-Output."
  },
  {
    "en": "Keuntungan MIMO (Multiple-Input Multiple-Output)?",
    "id": "Meningkatkan Throughput (Kapasitas Data)."
  },
  {
    "en": "Apa Kepanjangan SISO (Single-Input Single-Output)?",
    "id": "Single-Input Single-Output."
  },
  {
    "en": "Apa Kepanjangan SIMO (Single-Input Multiple-Output)?",
    "id": "Single-Input Multiple-Output."
  },
  {
    "en": "Apa Kepanjangan MISO (Multiple-Input Single-Output)?",
    "id": "Multiple-Input Single-Output."
  },
  {
    "en": "Apa Itu Keanekaragaman (Diversity) Spasial?",
    "id": "Menggunakan Antena Terpisah Ruang."
  },
  {
    "en": "Apa Itu Keanekaragaman (Diversity) Polarisasi?",
    "id": "Menggunakan Antena Polarisasi Berbeda."
  },
  {
    "en": "Apa Itu Keanekaragaman (Diversity) Frekuensi?",
    "id": "Mengirim Sinyal Frekuensi Berbeda."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 50?",
    "id": "Proteksi Arus Lebih Sesaat (Instantaneous)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 51?",
    "id": "Proteksi Arus Lebih Tunda Waktu (Time Overcurrent)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 87?",
    "id": "Relai Diferensial (Differential)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 21?",
    "id": "Relai Jarak (Distance)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 25?",
    "id": "Relai Sinkronisasi (Synchronizing)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 27?",
    "id": "Relai Tegangan Kurang (Undervoltage)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 59?",
    "id": "Relai Tegangan Lebih (Overvoltage)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 32?",
    "id": "Relai Daya Balik (Reverse Power)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 40?",
    "id": "Relai Hilang Eksitasi (Loss of Field)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 46?",
    "id": "Relai Arus Fasa Terbalik (Urutan Negatif)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 49?",
    "id": "Relai Termal Motor (Thermal Overload)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 50N?",
    "id": "Arus Lebih Sesaat (Tanah)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 51N?",
    "id": "Arus Lebih Tunda Waktu (Tanah)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 64?",
    "id": "Proteksi Gangguan Tanah (Ground Fault)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 67?",
    "id": "Relai Arus Lebih Berarah (Directional)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 79?",
    "id": "Relai Penutup Balik Otomatis (Reclosing)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 81?",
    "id": "Relai Frekuensi (Frequency)."
  },
  {
    "en": "Apa Itu Kode ANSI (American National Standards Institute) 86?",
    "id": "Relai Pengunci (Lockout Relay)."
  },
  {
    "en": "Apa Itu Parameter Denavit-Hartenberg (DH)?",
    "id": "Metode Standar Representasi Geometri Robot."
  },
  {
    "en": "Empat Parameter Denavit-Hartenberg (DH)?",
    "id": "Theta, D, A, Alpha."
  },
  {
    "en": "Apa Itu Matriks Transformasi Homogen?",
    "id": "Matriks 4x4 (Rotasi Dan Translasi)."
  },
  {
    "en": "Apa Itu Ruang Sendi (Joint Space) Robot?",
    "id": "Koordinat Berdasar Sudut Sendi."
  },
  {
    "en": "Apa Itu Ruang Kartesian (Cartesian Space) Robot?",
    "id": "Koordinat Berdasar Posisi (X, Y, Z)."
  },
  {
    "en": "Kinematika Maju (Forward Kinematics) Mengubah Apa?",
    "id": "Ruang Sendi Ke Ruang Kartesian."
  },
  {
    "en": "Kinematika Balik (Inverse Kinematics) Mengubah Apa?",
    "id": "Ruang Kartesian Ke Ruang Sendi."
  },
  {
    "en": "Apa Itu Singularitas (Singularity) Robot?",
    "id": "Konfigurasi Hilangnya Derajat Kebebasan."
  },
  {
    "en": "Apa Itu Matriks Jacobian (Robotika)?",
    "id": "Matriks Hubungan Kecepatan Sendi Kartesian."
  },
  {
    "en": "Apa Itu Dinamika (Dynamics) Robot?",
    "id": "Studi Gerakan Robot (Gaya Torsi)."
  },
  {
    "en": "Apa Itu Rumus Euler-Lagrange (Robotika)?",
    "id": "Metode Penurunan Model Dinamika."
  },
  {
    "en": "Apa Itu End-Effector (Efektor Akhir) Robot?",
    "id": "Alat Kerja Di Ujung Lengan Robot."
  },
  {
    "en": "Apa Itu Gripper (Penjepit) Robot?",
    "id": "End-Effector (Efektor Akhir) Tipe Penjepit."
  },
  {
    "en": "Apa Itu Diagram Konstelasi (Constellation Diagram)?",
    "id": "Plot Simbol Modulasi Digital (Bidang I-Q)."
  },
  {
    "en": "Apa Itu Sumbu-I (In-Phase)?",
    "id": "Komponen Sumbu Horizontal (Real)."
  },
  {
    "en": "Apa Itu Sumbu-Q (Quadrature)?",
    "id": "Komponen Sumbu Vertikal (Imajiner)."
  },
  {
    "en": "Konstelasi (Constellation) 4-QAM (Quadrature Amplitude Modulation) Sama Dengan Apa?",
    "id": "QPSK (Quadrature Phase Shift Keying)."
  },
  {
    "en": "Berapa Bit Per Simbol 16-QAM (Quadrature Amplitude Modulation)?",
    "id": "Empat Bit Per Simbol."
  },
  {
    "en": "Berapa Bit Per Simbol 64-QAM (Quadrature Amplitude Modulation)?",
    "id": "Enam Bit Per Simbol."
  },
  {
    "en": "Apa Itu Interferensi Antar-Simbol (ISI)?",
    "id": "Simbol Tumpang Tindih (Distorsi Saluran)."
  },
  {
    "en": "Apa Itu Diagram Mata (Eye Diagram)?",
    "id": "Tampilan Sinyal Digital (Uji Kualitas)."
  },
  {
    "en": "Apa Arti Bukaan Mata (Eye Opening) Lebar?",
    "id": "Kualitas Sinyal Baik (Margin Noise Tinggi)."
  },
  {
    "en": "Apa Arti Penutupan Mata (Eye Closing)?",
    "id": "Distorsi Sinyal Tinggi (ISI (Inter-Symbol Interference))."
  },
  {
    "en": "Apa Itu Jitter (Getaran) Diagram Mata?",
    "id": "Variasi Persilangan Sumbu Nol (Timing)."
  },
  {
    "en": "Apa Itu Filter Raised-Cosine (Kosinus Timbul)?",
    "id": "Filter Pembentuk Pulsa (Minimasi ISI (Inter-Symbol Interference))."
  },
  {
    "en": "Apa Itu Faktor Roll-Off (Roll-Off Factor)?",
    "id": "Ukuran Kelebihan Bandwidth (Filter Raised-Cosine)."
  },
  {
    "en": "Apa Itu Equalizer (Penyeimbang) Adaptif?",
    "id": "Filter Penyesuai (Kompensasi Distorsi Saluran)."
  },
  {
    "en": "Apa Kepanjangan EVM (Error Vector Magnitude)?",
    "id": "Error Vector Magnitude."
  },
  {
    "en": "Apa Arti EVM (Error Vector Magnitude)?",
    "id": "Ukuran Akurasi Modulasi Digital."
  },
  {
    "en": "Apa Kepanjangan BER (Bit Error Rate)?",
    "id": "Bit Error Rate (Rasio Kesalahan Bit)."
  },
  {
    "en": "Apa Kepanjangan C/N (Carrier-to-Noise Ratio)?",
    "id": "Carrier-to-Noise Ratio (Rasio Pembawa-Derau)."
  },
  {
    "en": "Apa Kepanjangan Eb/N0 (Energy per Bit to Noise Density)?",
    "id": "Energy Per Bit To Noise Density."
  },
  {
    "en": "Apa Itu Batas Shannon (Shannon Limit)?",
    "id": "Batas Kapasitas Saluran Teoritis."
  },
  {
    "en": "Apa Itu Kode Hamming (Hamming Code)?",
    "id": "Kode Linear Deteksi Koreksi Error."
  },
  {
    "en": "Apa Itu Kode Reed-Solomon (Reed-Solomon Code)?",
    "id": "Kode Koreksi Error (Burst Error)."
  },
  {
    "en": "Apa Itu Kode Konvolusi (Convolutional Code)?",
    "id": "Kode Koreksi Error (Berdasar State)."
  },
  {
    "en": "Apa Itu Algoritma Viterbi (Viterbi Algorithm)?",
    "id": "Algoritma Dekoding Kode Konvolusi."
  },
  {
    "en": "Apa Kepanjangan LDPC (Low-Density Parity-Check)?",
    "id": "Low-Density Parity-Check Code (FEC (Forward Error Correction))."
  },
  {
    "en": "Apa Itu Kode Turbo (Turbo Code)?",
    "id": "Kode FEC (Forward Error Correction) (Mendekati Batas Shannon)."
  },
  {
    "en": "Apa Itu Interleaver (Pengacak)?",
    "id": "Mengubah Urutan Bit (Melawan Burst Error)."
  },
  {
    "en": "Apa Itu Puncturing (Melubangi) Kode?",
    "id": "Menghapus Bit (Menaikkan Laju Kode)."
  },
  {
    "en": "Apa Itu Laju Kode (Code Rate)?",
    "id": "Rasio Bit Informasi Terhadap Total Bit."
  },
  {
    "en": "Apa Itu Gain (Penguatan) Pengkodean (Coding Gain)?",
    "id": "Peningkatan Kinerja (Akibat FEC (Forward Error Correction))."
  }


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
