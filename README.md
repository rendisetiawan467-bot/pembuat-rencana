# pembuat-rencana
pembuat RPM
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Generator RPM - Rancangan Pembelajaran Mendalam</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#3b82f6',
                        secondary: '#64748b',
                        success: '#10b981',
                        warning: '#f59e0b',
                        danger: '#ef4444',
                        info: '#06b6d4'
                    },
                    animation: {
                        'fade-in': 'fadeIn 0.5s ease-in-out',
                        'slide-up': 'slideUp 0.5s ease-out',
                        'bounce-slow': 'bounce 2s infinite',
                    },
                    keyframes: {
                        fadeIn: {
                            '0%': { opacity: '0' },
                            '100%': { opacity: '1' },
                        },
                        slideUp: {
                            '0%': { transform: 'translateY(20px)', opacity: '0' },
                            '100%': { transform: 'translateY(0)', opacity: '1' },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; }
        .glass-effect {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
        }
        .gradient-bg {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        .card-hover {
            transition: all 0.3s ease;
        }
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .input-focus:focus {
            box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
        }
        .step-active {
            background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
            color: white;
        }
        .step-completed {
            background: #10b981;
            color: white;
        }
        .print-area {
            background: white;
            box-shadow: 0 0 20px rgba(0,0,0,0.1);
        }
        @media print {
            .no-print { display: none !important; }
            .print-area { box-shadow: none; margin: 0; padding: 20px; }
            body { background: white; }
        }
    </style>
</head>
<body class="bg-gray-50 min-h-screen">

    <!-- Header -->
    <header class="gradient-bg text-white shadow-lg sticky top-0 z-50">
        <div class="container mx-auto px-4 py-4">
            <div class="flex items-center justify-between">
                <div class="flex items-center space-x-3">
                    <div class="bg-white/20 p-2 rounded-lg">
                        <i class="fas fa-graduation-cap text-2xl"></i>
                    </div>
                    <div>
                        <h1 class="text-2xl font-bold">Generator RPM</h1>
                        <p class="text-sm opacity-90">Rancangan Pembelajaran Mendalam</p>
                    </div>
                </div>
                <div class="hidden md:flex items-center space-x-4 text-sm">
                    <span class="bg-white/20 px-3 py-1 rounded-full">
                        <i class="fas fa-check-circle mr-1"></i> Kurikulum Merdeka
                    </span>
                    <span class="bg-white/20 px-3 py-1 rounded-full">
                        <i class="fas fa-book mr-1"></i> CP Terbaru
                    </span>
                </div>
            </div>
        </div>
    </header>

    <!-- Main Content -->
    <main class="container mx-auto px-4 py-8">
        
        <!-- Progress Steps -->
        <div class="mb-8 no-print">
            <div class="flex items-center justify-center">
                <div class="flex items-center space-x-2 md:space-x-4">
                    <div id="step1-indicator" class="step-active w-10 h-10 rounded-full flex items-center justify-center font-bold transition-all">1</div>
                    <div class="w-12 md:w-24 h-1 bg-gray-300 rounded">
                        <div id="progress1" class="h-full bg-blue-500 rounded transition-all duration-500" style="width: 0%"></div>
                    </div>
                    <div id="step2-indicator" class="bg-gray-300 w-10 h-10 rounded-full flex items-center justify-center font-bold transition-all">2</div>
                    <div class="w-12 md:w-24 h-1 bg-gray-300 rounded">
                        <div id="progress2" class="h-full bg-blue-500 rounded transition-all duration-500" style="width: 0%"></div>
                    </div>
                    <div id="step3-indicator" class="bg-gray-300 w-10 h-10 rounded-full flex items-center justify-center font-bold transition-all">3</div>
                    <div class="w-12 md:w-24 h-1 bg-gray-300 rounded">
                        <div id="progress3" class="h-full bg-blue-500 rounded transition-all duration-500" style="width: 0%"></div>
                    </div>
                    <div id="step4-indicator" class="bg-gray-300 w-10 h-10 rounded-full flex items-center justify-center font-bold transition-all">4</div>
                </div>
            </div>
            <div class="flex justify-center mt-2 text-xs md:text-sm text-gray-600 space-x-8 md:space-x-16">
                <span>Identitas</span>
                <span>CP & Tujuan</span>
                <span>Kegiatan</span>
                <span>Hasil</span>
            </div>
        </div>

        <!-- Step 1: Identitas Pembelajaran -->
        <div id="step1" class="animate-fade-in">
            <div class="max-w-4xl mx-auto bg-white rounded-2xl shadow-xl p-6 md:p-8">
                <h2 class="text-2xl font-bold text-gray-800 mb-6 flex items-center">
                    <span class="bg-blue-100 text-blue-600 w-8 h-8 rounded-full flex items-center justify-center text-sm mr-3">1</span>
                    Identitas Pembelajaran
                </h2>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <!-- Jenjang Pendidikan -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Jenjang Pendidikan <span class="text-red-500">*</span></label>
                        <select id="jenjang" onchange="updateMataPelajaran()" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus bg-white">
                            <option value="">Pilih Jenjang</option>
                            <option value="paud">PAUD/TK</option>
                            <option value="sd">SD/MI</option>
                            <option value="smp">SMP/MTs</option>
                            <option value="sma">SMA/MA</option>
                            <option value="smk">SMK/MAK</option>
                        </select>
                    </div>

                    <!-- Kelas/Semester -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Kelas/Semester <span class="text-red-500">*</span></label>
                        <select id="kelas" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus bg-white">
                            <option value="">Pilih Kelas</option>
                        </select>
                    </div>

                    <!-- Mata Pelajaran -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Mata Pelajaran <span class="text-red-500">*</span></label>
                        <select id="mapel" onchange="updateCP()" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus bg-white">
                            <option value="">Pilih Mata Pelajaran</option>
                        </select>
                    </div>

                    <!-- Fase -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Fase <span class="text-red-500">*</span></label>
                        <select id="fase" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus bg-white">
                            <option value="">Pilih Fase</option>
                            <option value="A">Fase A (PAUD)</option>
                            <option value="B">Fase B (Kelas 1-2)</option>
                            <option value="C">Fase C (Kelas 3-4)</option>
                            <option value="D">Fase D (Kelas 5-6)</option>
                            <option value="E">Fase E (Kelas 7-8)</option>
                            <option value="F">Fase F (Kelas 9)</option>
                            <option value="G">Fase G (Kelas 10-11)</option>
                            <option value="H">Fase H (Kelas 12)</option>
                        </select>
                    </div>

                    <!-- Nama Guru -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Nama Guru <span class="text-red-500">*</span></label>
                        <input type="text" id="namaGuru" placeholder="Masukkan nama lengkap" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus">
                    </div>

                    <!-- Sekolah -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Nama Sekolah <span class="text-red-500">*</span></label>
                        <input type="text" id="sekolah" placeholder="Masukkan nama sekolah" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus">
                    </div>

                    <!-- Tahun Ajaran -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Tahun Ajaran <span class="text-red-500">*</span></label>
                        <input type="text" id="tahunAjaran" placeholder="Contoh: 2024/2025" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus">
                    </div>

                    <!-- Alokasi Waktu -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Alokasi Waktu <span class="text-red-500">*</span></label>
                        <div class="flex space-x-2">
                            <input type="number" id="waktuJP" placeholder="JP" class="w-1/3 px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus">
                            <input type="text" id="waktuDetail" placeholder="Keterangan (opsional)" class="w-2/3 px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus">
                        </div>
                    </div>
                </div>

                <div class="mt-8 flex justify-end">
                    <button onclick="nextStep(2)" class="bg-blue-600 hover:bg-blue-700 text-white px-8 py-3 rounded-lg font-semibold transition-all transform hover:scale-105 flex items-center shadow-lg">
                        Lanjutkan <i class="fas fa-arrow-right ml-2"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Step 2: CP dan Tujuan Pembelajaran -->
        <div id="step2" class="hidden animate-slide-up">
            <div class="max-w-4xl mx-auto bg-white rounded-2xl shadow-xl p-6 md:p-8">
                <h2 class="text-2xl font-bold text-gray-800 mb-6 flex items-center">
                    <span class="bg-blue-100 text-blue-600 w-8 h-8 rounded-full flex items-center justify-center text-sm mr-3">2</span>
                    Capaian Pembelajaran & Tujuan
                </h2>

                <div class="space-y-6">
                    <!-- Elemen/Topik -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Elemen/Topik <span class="text-red-500">*</span></label>
                        <input type="text" id="elemen" placeholder="Masukkan elemen atau topik pembelajaran" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus">
                    </div>

                    <!-- Capaian Pembelajaran -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Capaian Pembelajaran (CP) <span class="text-red-500">*</span></label>
                        <textarea id="cp" rows="4" placeholder="Pilih mata pelajaran terlebih dahulu atau masukkan CP secara manual" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus resize-none"></textarea>
                        <p class="text-xs text-gray-500">CP akan terisi otomatis berdasarkan mata pelajaran yang dipilih, atau Anda dapat mengeditnya.</p>
                    </div>

                    <!-- Tujuan Pembelajaran -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Tujuan Pembelajaran <span class="text-red-500">*</span></label>
                        <div id="tujuanContainer" class="space-y-3">
                            <div class="flex items-start space-x-2">
                                <span class="bg-blue-100 text-blue-600 w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold mt-2">1</span>
                                <textarea rows="2" placeholder="Tujuan pembelajaran 1" class="tujuan-input flex-1 px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus resize-none"></textarea>
                            </div>
                        </div>
                        <button onclick="addTujuan()" class="mt-2 text-blue-600 hover:text-blue-700 text-sm font-semibold flex items-center">
                            <i class="fas fa-plus-circle mr-1"></i> Tambah Tujuan Pembelajaran
                        </button>
                    </div>

                    <!-- Profil Pelajar Pancasila -->
                    <div class="space-y-3">
                        <label class="block text-sm font-semibold text-gray-700">Profil Pelajar Pancasila yang Dikembangkan</label>
                        <div class="grid grid-cols-2 md:grid-cols-3 gap-3">
                            <label class="flex items-center space-x-2 p-3 border rounded-lg cursor-pointer hover:bg-gray-50 transition-all">
                                <input type="checkbox" value="Beriman, Bertakwa kepada Tuhan YME, dan Berakhlak Mulia" class="profil-checkbox w-4 h-4 text-blue-600 rounded focus:ring-blue-500">
                                <span class="text-sm">Beriman, Bertakwa</span>
                            </label>
                            <label class="flex items-center space-x-2 p-3 border rounded-lg cursor-pointer hover:bg-gray-50 transition-all">
                                <input type="checkbox" value="Mandiri" class="profil-checkbox w-4 h-4 text-blue-600 rounded focus:ring-blue-500">
                                <span class="text-sm">Mandiri</span>
                            </label>
                            <label class="flex items-center space-x-2 p-3 border rounded-lg cursor-pointer hover:bg-gray-50 transition-all">
                                <input type="checkbox" value="Bergotong Royong" class="profil-checkbox w-4 h-4 text-blue-600 rounded focus:ring-blue-500">
                                <span class="text-sm">Bergotong Royong</span>
                            </label>
                            <label class="flex items-center space-x-2 p-3 border rounded-lg cursor-pointer hover:bg-gray-50 transition-all">
                                <input type="checkbox" value="Kreatif" class="profil-checkbox w-4 h-4 text-blue-600 rounded focus:ring-blue-500">
                                <span class="text-sm">Kreatif</span>
                            </label>
                            <label class="flex items-center space-x-2 p-3 border rounded-lg cursor-pointer hover:bg-gray-50 transition-all">
                                <input type="checkbox" value="Bernalar Kritis" class="profil-checkbox w-4 h-4 text-blue-600 rounded focus:ring-blue-500">
                                <span class="text-sm">Bernalar Kritis</span>
                            </label>
                            <label class="flex items-center space-x-2 p-3 border rounded-lg cursor-pointer hover:bg-gray-50 transition-all">
                                <input type="checkbox" value="Berkebinekaan Global" class="profil-checkbox w-4 h-4 text-blue-600 rounded focus:ring-blue-500">
                                <span class="text-sm">Berkebinekaan Global</span>
                            </label>
                        </div>
                    </div>

                    <!-- Sarana & Prasarana -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Sarana dan Prasarana</label>
                        <textarea id="sarana" rows="3" placeholder="Masukkan sarana dan prasarana yang dibutuhkan (pisahkan dengan koma)" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus resize-none"></textarea>
                    </div>

                    <!-- Target Peserta Didik -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Target Peserta Didik</label>
                        <select id="targetPeserta" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus bg-white">
                            <option value="Reguler">Reguler</option>
                            <option value="Reguler dan Pembelajaran Adjusted">Reguler dan Pembelajaran Adjusted</option>
                            <option value="Khusus">Khusus (Anak Berkebutuhan Khusus)</option>
                        </select>
                    </div>

                    <!-- Model Pembelajaran -->
                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Model Pembelajaran</label>
                        <select id="modelPembelajaran" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus bg-white">
                            <option value="Project Based Learning (PjBL)">Project Based Learning (PjBL)</option>
                            <option value="Problem Based Learning (PBL)">Problem Based Learning (PBL)</option>
                            <option value="Discovery Learning">Discovery Learning</option>
                            <option value="Inquiry Learning">Inquiry Learning</option>
                            <option value="Collaborative Learning">Collaborative Learning</option>
                            <option value="Differentiated Learning">Differentiated Learning</option>
                        </select>
                    </div>
                </div>

                <div class="mt-8 flex justify-between">
                    <button onclick="prevStep(1)" class="bg-gray-500 hover:bg-gray-600 text-white px-8 py-3 rounded-lg font-semibold transition-all flex items-center">
                        <i class="fas fa-arrow-left mr-2"></i> Kembali
                    </button>
                    <button onclick="nextStep(3)" class="bg-blue-600 hover:bg-blue-700 text-white px-8 py-3 rounded-lg font-semibold transition-all transform hover:scale-105 flex items-center shadow-lg">
                        Lanjutkan <i class="fas fa-arrow-right ml-2"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Step 3: Kegiatan Pembelajaran -->
        <div id="step3" class="hidden animate-slide-up">
            <div class="max-w-5xl mx-auto bg-white rounded-2xl shadow-xl p-6 md:p-8">
                <h2 class="text-2xl font-bold text-gray-800 mb-6 flex items-center">
                    <span class="bg-blue-100 text-blue-600 w-8 h-8 rounded-full flex items-center justify-center text-sm mr-3">3</span>
                    Kegiatan Pembelajaran
                </h2>

                <!-- Pendahuluan -->
                <div class="mb-8 border-l-4 border-blue-500 pl-4">
                    <h3 class="text-lg font-bold text-gray-800 mb-4 flex items-center">
                        <i class="fas fa-play-circle text-blue-500 mr-2"></i> Kegiatan Pendahuluan (15-20 menit)
                    </h3>
                    <div class="space-y-3" id="pendahuluanContainer">
                        <div class="flex items-start space-x-2">
                            <span class="bg-blue-100 text-blue-600 w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold mt-2 flex-shrink-0">1</span>
                            <textarea rows="2" placeholder="Kegiatan pendahuluan 1 (misal: Apersepsi, motivasi, dll)" class="pendahuluan-input flex-1 px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus resize-none"></textarea>
                        </div>
                    </div>
                    <button onclick="addKegiatan('pendahuluan')" class="mt-2 text-blue-600 hover:text-blue-700 text-sm font-semibold flex items-center">
                        <i class="fas fa-plus-circle mr-1"></i> Tambah Kegiatan
                    </button>
                </div>

                <!-- Inti -->
                <div class="mb-8 border-l-4 border-green-500 pl-4">
                    <h3 class="text-lg font-bold text-gray-800 mb-4 flex items-center">
                        <i class="fas fa-bullseye text-green-500 mr-2"></i> Kegiatan Inti (60-120 menit)
                    </h3>
                    
                    <!-- Langkah-langkah Model Pembelajaran -->
                    <div class="bg-green-50 p-4 rounded-lg mb-4">
                        <h4 class="font-semibold text-green-800 mb-2">Langkah-langkah <span id="modelLabel">Project Based Learning</span>:</h4>
                        <div id="langkahModel" class="space-y-3">
                            <!-- Dynamic content based on model -->
                        </div>
                    </div>

                    <div class="space-y-3" id="intiContainer">
                        <div class="flex items-start space-x-2">
                            <span class="bg-green-100 text-green-600 w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold mt-2 flex-shrink-0">1</span>
                            <textarea rows="3" placeholder="Detail kegiatan inti pembelajaran" class="inti-input flex-1 px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-green-500 focus:border-green-500 transition-all input-focus resize-none"></textarea>
                        </div>
                    </div>
                    <button onclick="addKegiatan('inti')" class="mt-2 text-green-600 hover:text-green-700 text-sm font-semibold flex items-center">
                        <i class="fas fa-plus-circle mr-1"></i> Tambah Kegiatan Inti
                    </button>
                </div>

                <!-- Penutup -->
                <div class="mb-8 border-l-4 border-purple-500 pl-4">
                    <h3 class="text-lg font-bold text-gray-800 mb-4 flex items-center">
                        <i class="fas fa-flag-checkered text-purple-500 mr-2"></i> Kegiatan Penutup (10-15 menit)
                    </h3>
                    <div class="space-y-3" id="penutupContainer">
                        <div class="flex items-start space-x-2">
                            <span class="bg-purple-100 text-purple-600 w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold mt-2 flex-shrink-0">1</span>
                            <textarea rows="2" placeholder="Kegiatan penutup (refleksi, evaluasi, tindak lanjut)" class="penutup-input flex-1 px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-purple-500 focus:border-purple-500 transition-all input-focus resize-none"></textarea>
                        </div>
                    </div>
                    <button onclick="addKegiatan('penutup')" class="mt-2 text-purple-600 hover:text-purple-700 text-sm font-semibold flex items-center">
                        <i class="fas fa-plus-circle mr-1"></i> Tambah Kegiatan
                    </button>
                </div>

                <!-- Assessment -->
                <div class="mb-8 border-l-4 border-orange-500 pl-4">
                    <h3 class="text-lg font-bold text-gray-800 mb-4 flex items-center">
                        <i class="fas fa-clipboard-check text-orange-500 mr-2"></i> Asesmen/Penilaian
                    </h3>
                    
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
                        <div class="bg-orange-50 p-4 rounded-lg">
                            <h4 class="font-semibold text-orange-800 mb-2">Teknik</h4>
                            <div class="space-y-2">
                                <label class="flex items-center space-x-2">
                                    <input type="checkbox" class="asesmen-teknik w-4 h-4 rounded text-orange-600" value="Observasi">
                                    <span class="text-sm">Observasi</span>
                                </label>
                                <label class="flex items-center space-x-2">
                                    <input type="checkbox" class="asesmen-teknik w-4 h-4 rounded text-orange-600" value="Penugasan">
                                    <span class="text-sm">Penugasan</span>
                                </label>
                                <label class="flex items-center space-x-2">
                                    <input type="checkbox" class="asesmen-teknik w-4 h-4 rounded text-orange-600" value="Tes">
                                    <span class="text-sm">Tes</span>
                                </label>
                                <label class="flex items-center space-x-2">
                                    <input type="checkbox" class="asesmen-teknik w-4 h-4 rounded text-orange-600" value="Praktik">
                                    <span class="text-sm">Praktik</span>
                                </label>
                            </div>
                        </div>
                        
                        <div class="bg-orange-50 p-4 rounded-lg">
                            <h4 class="font-semibold text-orange-800 mb-2">Instrumen</h4>
                            <div class="space-y-2">
                                <label class="flex items-center space-x-2">
                                    <input type="checkbox" class="asesmen-instrumen w-4 h-4 rounded text-orange-600" value="Rubrik">
                                    <span class="text-sm">Rubrik</span>
                                </label>
                                <label class="flex items-center space-x-2">
                                    <input type="checkbox" class="asesmen-instrumen w-4 h-4 rounded text-orange-600" value="Portofolio">
                                    <span class="text-sm">Portofolio</span>
                                </label>
                                <label class="flex items-center space-x-2">
                                    <input type="checkbox" class="asesmen-instrumen w-4 h-4 rounded text-orange-600" value="Kuis">
                                    <span class="text-sm">Kuis/Tes</span>
                                </label>
                                <label class="flex items-center space-x-2">
                                    <input type="checkbox" class="asesmen-instrumen w-4 h-4 rounded text-orange-600" value="Checklist">
                                    <span class="text-sm">Checklist</span>
                                </label>
                            </div>
                        </div>

                        <div class="bg-orange-50 p-4 rounded-lg">
                            <h4 class="font-semibold text-orange-800 mb-2">Bentuk Soal</h4>
                            <div class="space-y-2">
                                <label class="flex items-center space-x-2">
                                    <input type="checkbox" class="asesmen-bentuk w-4 h-4 rounded text-orange-600" value="Pilihan Ganda">
                                    <span class="text-sm">Pilihan Ganda</span>
                                </label>
                                <label class="flex items-center space-x-2">
                                    <input type="checkbox" class="asesmen-bentuk w-4 h-4 rounded text-orange-600" value="Uraian/Essay">
                                    <span class="text-sm">Uraian/Essay</span>
                                </label>
                                <label class="flex items-center space-x-2">
                                    <input type="checkbox" class="asesmen-bentuk w-4 h-4 rounded text-orange-600" value="Proyek">
                                    <span class="text-sm">Proyek/Tugas</span>
                                </label>
                                <label class="flex items-center space-x-2">
                                    <input type="checkbox" class="asesmen-bentuk w-4 h-4 rounded text-orange-600" value="Performa">
                                    <span class="text-sm">Performa</span>
                                </label>
                            </div>
                        </div>
                    </div>

                    <div class="space-y-2">
                        <label class="block text-sm font-semibold text-gray-700">Kriteria Ketuntasan (KKM)</label>
                        <input type="text" id="kkm" placeholder="Nilai KKM (misal: 75)" class="w-full md:w-1/3 px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-orange-500 focus:border-orange-500 transition-all input-focus">
                    </div>
                </div>

                <div class="mt-8 flex justify-between">
                    <button onclick="prevStep(2)" class="bg-gray-500 hover:bg-gray-600 text-white px-8 py-3 rounded-lg font-semibold transition-all flex items-center">
                        <i class="fas fa-arrow-left mr-2"></i> Kembali
                    </button>
                    <button onclick="generateRPM()" class="bg-green-600 hover:bg-green-700 text-white px-8 py-3 rounded-lg font-semibold transition-all transform hover:scale-105 flex items-center shadow-lg">
                        <i class="fas fa-magic mr-2"></i> Generate RPM
                    </button>
                </div>
            </div>
        </div>

        <!-- Step 4: Hasil RPM -->
        <div id="step4" class="hidden animate-slide-up">
            <div class="max-w-5xl mx-auto">
                <!-- Action Buttons -->
                <div class="mb-6 flex flex-wrap gap-3 justify-end no-print">
                    <button onclick="editRPM()" class="bg-yellow-500 hover:bg-yellow-600 text-white px-6 py-2 rounded-lg font-semibold transition-all flex items-center shadow-md">
                        <i class="fas fa-edit mr-2"></i> Edit
                    </button>
                    <button onclick="printRPM()" class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-lg font-semibold transition-all flex items-center shadow-md">
                        <i class="fas fa-print mr-2"></i> Cetak / Simpan PDF
                    </button>
                    <button onclick="resetForm()" class="bg-gray-600 hover:bg-gray-700 text-white px-6 py-2 rounded-lg font-semibold transition-all flex items-center shadow-md">
                        <i class="fas fa-redo mr-2"></i> Buat Baru
                    </button>
                </div>

                <!-- RPM Document -->
                <div id="rpmDocument" class="print-area bg-white p-8 md:p-12 rounded-lg shadow-2xl">
                    <!-- Header Dokumen -->
                    <div class="text-center border-b-2 border-gray-800 pb-6 mb-6">
                        <h1 class="text-2xl md:text-3xl font-bold text-gray-900 mb-2">RANCANGAN PEMBELAJARAN MENDALAM (RPM)</h1>
                        <p class="text-gray-600">Kurikulum Merdeka Belajar</p>
                    </div>

                    <!-- Identitas -->
                    <div class="mb-6">
                        <table class="w-full text-sm">
                            <tr class="border-b">
                                <td class="py-2 font-semibold w-1/3">Satuan Pendidikan</td>
                                <td class="py-2">: <span id="outSekolah"></span></td>
                            </tr>
                            <tr class="border-b">
                                <td class="py-2 font-semibold">Mata Pelajaran</td>
                                <td class="py-2">: <span id="outMapel"></span></td>
                            </tr>
                            <tr class="border-b">
                                <td class="py-2 font-semibold">Jenjang/Kelas/Fase</td>
                                <td class="py-2">: <span id="outJenjang"></span></td>
                            </tr>
                            <tr class="border-b">
                                <td class="py-2 font-semibold">Elemen/Topik</td>
                                <td class="py-2">: <span id="outElemen"></span></td>
                            </tr>
                            <tr class="border-b">
                                <td class="py-2 font-semibold">Semester/Tahun Ajaran</td>
                                <td class="py-2">: <span id="outTahun"></span></td>
                            </tr>
                            <tr class="border-b">
                                <td class="py-2 font-semibold">Alokasi Waktu</td>
                                <td class="py-2">: <span id="outWaktu"></span></td>
                            </tr>
                            <tr class="border-b">
                                <td class="py-2 font-semibold">Guru Pengampu</td>
                                <td class="py-2">: <span id="outGuru"></span></td>
                            </tr>
                        </table>
                    </div>

                    <!-- CP -->
                    <div class="mb-6">
                        <h3 class="font-bold text-gray-900 border-b-2 border-gray-800 pb-1 mb-2">A. CAPAIAN PEMBELAJARAN</h3>
                        <p id="outCP" class="text-sm leading-relaxed text-justify"></p>
                    </div>

                    <!-- Tujuan -->
                    <div class="mb-6">
                        <h3 class="font-bold text-gray-900 border-b-2 border-gray-800 pb-1 mb-2">B. TUJUAN PEMBELAJARAN</h3>
                        <ol id="outTujuan" class="list-decimal list-inside text-sm space-y-1"></ol>
                    </div>

                    <!-- Profil Pelajar -->
                    <div class="mb-6">
                        <h3 class="font-bold text-gray-900 border-b-2 border-gray-800 pb-1 mb-2">C. PROFIL PELAJAR PANCASILA</h3>
                        <ul id="outProfil" class="list-disc list-inside text-sm space-y-1"></ul>
                    </div>

                    <!-- Sarana -->
                    <div class="mb-6">
                        <h3 class="font-bold text-gray-900 border-b-2 border-gray-800 pb-1 mb-2">D. SARANA DAN PRASARANA</h3>
                        <p id="outSarana" class="text-sm"></p>
                    </div>

                    <!-- Target -->
                    <div class="mb-6">
                        <h3 class="font-bold text-gray-900 border-b-2 border-gray-800 pb-1 mb-2">E. TARGET PESERTA DIDIK</h3>
                        <p id="outTarget" class="text-sm"></p>
                    </div>

                    <!-- Model -->
                    <div class="mb-6">
                        <h3 class="font-bold text-gray-900 border-b-2 border-gray-800 pb-1 mb-2">F. MODEL PEMBELAJARAN</h3>
                        <p id="outModel" class="text-sm font-semibold"></p>
                    </div>

                    <!-- Kegiatan -->
                    <div class="mb-6">
                        <h3 class="font-bold text-gray-900 border-b-2 border-gray-800 pb-1 mb-2">G. LANGKAH-LANGKAH PEMBELAJARAN</h3>
                        
                        <div class="mb-4">
                            <h4 class="font-semibold text-sm mb-2">1. Kegiatan Pendahuluan (15-20 menit)</h4>
                            <ol id="outPendahuluan" class="list-decimal list-inside text-sm space-y-1 ml-4"></ol>
                        </div>

                        <div class="mb-4">
                            <h4 class="font-semibold text-sm mb-2">2. Kegiatan Inti (60-120 menit)</h4>
                            <div class="bg-gray-50 p-3 rounded mb-2 text-sm">
                                <p class="font-semibold mb-1">Model: <span id="outModelDetail"></span></p>
                                <p class="text-xs text-gray-600">Menggunakan pendekatan saintifik (5M: Mengamati, Menanya, Mencoba, Menalar, Mengkomunikasikan)</p>
                            </div>
                            <ol id="outInti" class="list-decimal list-inside text-sm space-y-1 ml-4"></ol>
                        </div>

                        <div class="mb-4">
                            <h4 class="font-semibold text-sm mb-2">3. Kegiatan Penutup (10-15 menit)</h4>
                            <ol id="outPenutup" class="list-decimal list-inside text-sm space-y-1 ml-4"></ol>
                        </div>
                    </div>

                    <!-- Asesmen -->
                    <div class="mb-6">
                        <h3 class="font-bold text-gray-900 border-b-2 border-gray-800 pb-1 mb-2">H. ASESMEN/PENILAIAN</h3>
                        <table class="w-full text-sm border-collapse border border-gray-400">
                            <thead>
                                <tr class="bg-gray-100">
                                    <th class="border border-gray-400 px-3 py-2 text-left">Aspek</th>
                                    <th class="border border-gray-400 px-3 py-2 text-left">Keterangan</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <td class="border border-gray-400 px-3 py-2 font-semibold">Teknik</td>
                                    <td class="border border-gray-400 px-3 py-2" id="outTeknik"></td>
                                </tr>
                                <tr>
                                    <td class="border border-gray-400 px-3 py-2 font-semibold">Instrumen</td>
                                    <td class="border border-gray-400 px-3 py-2" id="outInstrumen"></td>
                                </tr>
                                <tr>
                                    <td class="border border-gray-400 px-3 py-2 font-semibold">Bentuk Soal</td>
                                    <td class="border border-gray-400 px-3 py-2" id="outBentuk"></td>
                                </tr>
                                <tr>
                                    <td class="border border-gray-400 px-3 py-2 font-semibold">KKM</td>
                                    <td class="border border-gray-400 px-3 py-2" id="outKKM"></td>
                                </tr>
                            </tbody>
                        </table>
                    </div>

                    <!-- Refleksi Guru -->
                    <div class="mb-6">
                        <h3 class="font-bold text-gray-900 border-b-2 border-gray-800 pb-1 mb-2">I. REFLEKSI GURU</h3>
                        <div class="grid grid-cols-2 gap-4 text-sm">
                            <div>
                                <p class="font-semibold mb-2">Hal-hal yang perlu diperbaiki:</p>
                                <div class="border border-gray-300 h-20 rounded p-2"></div>
                            </div>
                            <div>
                                <p class="font-semibold mb-2">Tindak lanjut:</p>
                                <div class="border border-gray-300 h-20 rounded p-2"></div>
                            </div>
                        </div>
                    </div>

                    <!-- Tanda Tangan -->
                    <div class="mt-12 flex justify-end">
                        <div class="text-center">
                            <p class="text-sm mb-8">..................., ...........................</p>
                            <p class="text-sm">Guru Pengampu,</p>
                            <br><br><br>
                            <p class="text-sm font-bold underline" id="outTTDGuru"></p>
                            <p class="text-sm">NIP. ....................................</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>

    </main>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-6 mt-12 no-print">
        <div class="container mx-auto px-4 text-center">
            <p class="text-sm opacity-80">© 2024 Generator RPM - Rancangan Pembelajaran Mendalam</p>
            <p class="text-xs opacity-60 mt-1">Sesuai dengan Kurikulum Merdeka dan Capaian Pembelajaran Terbaru</p>
        </div>
    </footer>

    <script>
        // Data Mata Pelajaran per Jenjang
        const dataMapel = {
            paud: ['Pengembangan Nilai Agama dan Budi Pekerti', 'Fisik Motorik', 'Kognitif', 'Bahasa', 'Sosial Emosional', 'Seni'],
            sd: ['Pendidikan Agama dan Budi Pekerti', 'Pendidikan Pancasila', 'Bahasa Indonesia', 'Matematika', 'Ilmu Pengetahuan Alam (IPA)', 'Ilmu Pengetahuan Sosial (IPS)', 'Seni Musik', 'Seni Rupa', 'Seni Teater', 'Seni Tari', 'Pendidikan Jasmani, Olahraga, dan Kesehatan', 'Bahasa Inggris'],
            smp: ['Pendidikan Agama dan Budi Pekerti', 'Pendidikan Pancasila', 'Bahasa Indonesia', 'Matematika', 'Ilmu Pengetahuan Alam (IPA)', 'Ilmu Pengetahuan Sosial (IPS)', 'Bahasa Inggris', 'Seni Musik', 'Seni Rupa', 'Seni Teater', 'Seni Tari', 'Pendidikan Jasmani, Olahraga, dan Kesehatan', 'Informatika', 'Projek IPAS', 'Projek Bahasa Indonesia dan Bahasa Inggris', 'Projek Bahasa Daerah'],
            sma: ['Pendidikan Agama dan Budi Pekerti', 'Pendidikan Pancasila', 'Bahasa Indonesia', 'Matematika', 'Sejarah', 'Bahasa Inggris', 'Seni Musik', 'Seni Rupa', 'Seni Teater', 'Seni Tari', 'Pendidikan Jasmani, Olahraga, dan Kesehatan', 'Informatika', 'Projek', 'Fisika', 'Kimia', 'Biologi', 'Geografi', 'Ekonomi', 'Sosiologi'],
            smk: ['Pendidikan Agama dan Budi Pekerti', 'Pendidikan Pancasila', 'Bahasa Indonesia', 'Matematika', 'Sejarah', 'Bahasa Inggris', 'Seni', 'Pendidikan Jasmani, Olahraga, dan Kesehatan', 'Informatika', 'Projek', 'Dasar-dasar Kejuruan', 'Mata Pelajaran Kejuruan']
        };

        // Data CP (Contoh sederhana, bisa diperluas)
        const dataCP = {
            'Bahasa Indonesia': {
                sd: 'Peserta didik memiliki kemampuan berbahasa Indonesia untuk berkomunikasi dalam berbagai konteks, baik lisan maupun tulis, dengan memperhatikan kaidah kebahasaan dan norma kesopanan.',
                smp: 'Peserta didik menggunakan bahasa Indonesia untuk berkomunikasi secara efektif dan kreatif dalam berbagai konteks, serta mengapresiasi karya sastra.',
                sma: 'Peserta didik menggunakan bahasa Indonesia secara kritis dan kreatif untuk berkomunikasi, mengakses informasi, serta mengapresiasi dan menciptakan karya sastra.'
            },
            'Matematika': {
                sd: 'Peserta didik memiliki kemampuan berpikir matematis dalam memecahkan masalah konkret dan abstrak yang melibatkan pola, bilangan, geometri, dan statistika.',
                smp: 'Peserta didik menggunakan konsep matematika untuk memecahkan masalah dalam kehidupan sehari-hari dan mengembangkan kemampuan bernalar matematis.',
                sma: 'Peserta didik menggunakan matematika secara logis, analitis, dan kritis untuk memecahkan masalah kompleks dan mengembangkan kemampuan abstraksi.'
            },
            'Ilmu Pengetahuan Alam (IPA)': {
                sd: 'Peserta didik memiliki kemampuan memahami konsep IPA dan menggunakannya untuk menjelaskan fenomena alam serta menyelesaikan masalah dalam kehidupan sehari-hari.',
                smp: 'Peserta didik memahami konsep IPA secara sistematis dan mengaplikasikannya untuk menyelesaikan masalah serta mengembangkan sikap ilmiah.',
                sma: 'Peserta didik menguasai konsep IPA secara mendalam dan mengintegrasikannya untuk menyelesaikan masalah kompleks serta mengembangkan kemampuan penelitian sederhana.'
            }
        };

        // Langkah Model Pembelajaran
        const langkahModel = {
            'Project Based Learning (PjBL)': [
                'Menentukan Pertanyaan Mendasar (Start with the Essential Question)',
                'Merancang Perencanaan Proyek (Design a Plan for the Project)',
                'Menyusun Jadwal (Create a Schedule)',
                'Memonitor Peserta Didik (Monitor the Students)',
                'Menguji Hasil (Assess the Outcome)',
                'Mengevaluasi Pengalaman (Evaluate the Experience)'
            ],
            'Problem Based Learning (PBL)': [
                'Orientasi pada Masalah (Problem Orientation)',
                'Mengorganisasikan Peserta Didik (Organizing Students)',
                'Membimbing Penyelidikan Individual/Grup (Guiding Individual/Group Investigation)',
                'Mengembangkan dan Menyajikan Hasil (Developing and Presenting Artifacts)',
                'Menganalisis dan Mengevaluasi Proses (Analyzing and Evaluating the Problem-Solving Process)'
            ],
            'Discovery Learning': [
                'Stimulation (Pemberian Rangsangan)',
                'Problem Statement (Identifikasi Masalah)',
                'Data Collection (Pengumpulan Data)',
                'Data Processing (Pengolahan Data)',
                'Verification (Pembuktian)',
                'Generalization (Menarik Kesimpulan)'
            ],
            'Inquiry Learning': [
                'Orientasi (Pengenalan masalah)',
                'Formulasi Masalah (Merumuskan pertanyaan)',
                'Hipotesis (Membuat dugaan sementara)',
                'Pengumpulan Data (Mengumpulkan informasi)',
                'Pengujian Hipotesis (Menguji dugaan)',
                'Penarikan Kesimpulan (Membuat generalisasi)'
            ],
            'Collaborative Learning': [
                'Pembentukan Kelompok (Group Formation)',
                'Penetapan Tujuan (Goal Setting)',
                'Persiapan Individu (Individual Preparation)',
                'Kerja Sama Kelompok (Group Collaboration)',
                'Presentasi/Penilaian (Presentation/Assessment)',
                'Refleksi (Reflection)'
            ],
            'Differentiated Learning': [
                'Identifikasi Kesiapan (Readiness Assessment)',
                'Penyesuaian Konten (Content Differentiation)',
                'Proses Diferensiasi (Process Differentiation)',
                'Produk Diferensiasi (Product Differentiation)',
                'Lingkungan Belajar (Learning Environment)',
                'Penilaian Berkelanjutan (Ongoing Assessment)'
            ]
        };

        let currentStep = 1;

        function updateMataPelajaran() {
            const jenjang = document.getElementById('jenjang').value;
            const mapelSelect = document.getElementById('mapel');
            const kelasSelect = document.getElementById('kelas');
            
            // Reset
            mapelSelect.innerHTML = '<option value="">Pilih Mata Pelajaran</option>';
            kelasSelect.innerHTML = '<option value="">Pilih Kelas</option>';
            
            if (jenjang && dataMapel[jenjang]) {
                dataMapel[jenjang].forEach(mapel => {
                    mapelSelect.innerHTML += `<option value="${mapel}">${mapel}</option>`;
                });
                
                // Update kelas options based on jenjang
                let kelasOptions = '';
                if (jenjang === 'paud') {
                    kelasOptions = '<option value="TK A">TK A</option><option value="TK B">TK B</option>';
                } else if (jenjang === 'sd') {
                    for (let i = 1; i <= 6; i++) {
                        kelasOptions += `<option value="Kelas ${i}">Kelas ${i}</option>`;
                    }
                } else if (jenjang === 'smp') {
                    for (let i = 7; i <= 9; i++) {
                        kelasOptions += `<option value="Kelas ${i}">Kelas ${i}</option>`;
                    }
                } else if (jenjang === 'sma' || jenjang === 'smk') {
                    for (let i = 10; i <= 12; i++) {
                        kelasOptions += `<option value="Kelas ${i}">Kelas ${i}</option>`;
                    }
                }
                kelasSelect.innerHTML = '<option value="">Pilih Kelas</option>' + kelasOptions;
                
                // Auto select fase
                const faseSelect = document.getElementById('fase');
                const faseMap = {
                    'paud': 'A',
                    'sd': ['B', 'C', 'D'],
                    'smp': ['E', 'F'],
                    'sma': ['G', 'H'],
                    'smk': ['G', 'H']
                };
            }
        }

        function updateCP() {
            const mapel = document.getElementById('mapel').value;
            const jenjang = document.getElementById('jenjang').value;
            const cpTextarea = document.getElementById('cp');
            
            if (dataCP[mapel] && dataCP[mapel][jenjang]) {
                cpTextarea.value = dataCP[mapel][jenjang];
            }
        }

        function addTujuan() {
            const container = document.getElementById('tujuanContainer');
            const count = container.children.length + 1;
            const div = document.createElement('div');
            div.className = 'flex items-start space-x-2 animate-fade-in';
            div.innerHTML = `
                <span class="bg-blue-100 text-blue-600 w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold mt-2">${count}</span>
                <textarea rows="2" placeholder="Tujuan pembelajaran ${count}" class="tujuan-input flex-1 px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all input-focus resize-none"></textarea>
                <button onclick="this.parentElement.remove()" class="text-red-500 hover:text-red-700 mt-2">
                    <i class="fas fa-trash"></i>
                </button>
            `;
            container.appendChild(div);
        }

        function addKegiatan(type) {
            const container = document.getElementById(type + 'Container');
            const count = container.children.length + 1;
            const colors = {
                'pendahuluan': 'blue',
                'inti': 'green',
                'penutup': 'purple'
            };
            const color = colors[type];
            
            const div = document.createElement('div');
            div.className = 'flex items-start space-x-2 animate-fade-in';
            div.innerHTML = `
                <span class="bg-${color}-100 text-${color}-600 w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold mt-2 flex-shrink-0">${count}</span>
                <textarea rows="${type === 'inti' ? '3' : '2'}" placeholder="Kegiatan ${count}" class="${type}-input flex-1 px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-${color}-500 focus:border-${color}-500 transition-all input-focus resize-none"></textarea>
                <button onclick="this.parentElement.remove()" class="text-red-500 hover:text-red-700 mt-2">
                    <i class="fas fa-trash"></i>
                </button>
            `;
            container.appendChild(div);
        }

        function updateLangkahModel() {
            const model = document.getElementById('modelPembelajaran').value;
            document.getElementById('modelLabel').textContent = model;
            const container = document.getElementById('langkahModel');
            container.innerHTML = '';
            
            if (langkahModel[model]) {
                langkahModel[model].forEach((langkah, index) => {
                    container.innerHTML += `
                        <div class="flex items-start space-x-2">
                            <span class="bg-green-200 text-green-800 w-5 h-5 rounded-full flex items-center justify-center text-xs font-bold flex-shrink-0">${index + 1}</span>
                            <span class="text-sm text-green-900">${langkah}</span>
                        </div>
                    `;
                });
            }
        }

        // Event listener untuk model pembelajaran
        document.getElementById('modelPembelajaran').addEventListener('change', updateLangkahModel);
        
        // Initialize langkah model
        updateLangkahModel();

        function nextStep(step) {
            // Validasi
            if (step === 2) {
                const required = ['jenjang', 'kelas', 'mapel', 'fase', 'namaGuru', 'sekolah', 'tahunAjaran', 'waktuJP'];
                for (let id of required) {
                    const el = document.getElementById(id);
                    if (!el.value) {
                        alert('Mohon lengkapi semua field yang wajib diisi!');
                        el.focus();
                        return;
                    }
                }
            }
            
            if (step === 3) {
                if (!document.getElementById('cp').value || !document.getElementById('elemen').value) {
                    alert('Mohon lengkapi CP dan Elemen!');
                    return;
                }
                const tujuanInputs = document.querySelectorAll('.tujuan-input');
                let hasTujuan = false;
                tujuanInputs.forEach(input => {
                    if (input.value.trim()) hasTujuan = true;
                });
                if (!hasTujuan) {
                    alert('Mohon isi minimal satu tujuan pembelajaran!');
                    return;
                }
            }

            // Update UI
            document.getElementById(`step${currentStep}`).classList.add('hidden');
            document.getElementById(`step${step}`).classList.remove('hidden');
            
            // Update indicator
            document.getElementById(`step${currentStep}-indicator`).classList.remove('step-active');
            document.getElementById(`step${currentStep}-indicator`).classList.add('step-completed');
            document.getElementById(`step${currentStep}-indicator`).innerHTML = '<i class="fas fa-check"></i>';
            
            document.getElementById(`step${step}-indicator`).classList.remove('bg-gray-300');
            document.getElementById(`step${step}-indicator`).classList.add('step-active');
            
            // Update progress bar
            if (currentStep < step) {
                document.getElementById(`progress${currentStep}`).style.width = '100%';
            }
            
            currentStep = step;
            window.scrollTo(0, 0);
        }

        function prevStep(step) {
            document.getElementById(`step${currentStep}`).classList.add('hidden');
            document.getElementById(`step${step}`).classList.remove('hidden');
            currentStep = step;
            window.scrollTo(0, 0);
        }

        function generateRPM() {
            // Fill output
            document.getElementById('outSekolah').textContent = document.getElementById('sekolah').value;
            document.getElementById('outMapel').textContent = document.getElementById('mapel').value;
            document.getElementById('outJenjang').textContent = 
                document.getElementById('jenjang').options[document.getElementById('jenjang').selectedIndex].text + ' / ' +
                document.getElementById('kelas').value + ' / Fase ' + 
                document.getElementById('fase').value;
            document.getElementById('outElemen').textContent = document.getElementById('elemen').value;
            document.getElementById('outTahun').textContent = document.getElementById('tahunAjaran').value;
            document.getElementById('outWaktu').textContent = document.getElementById('waktuJP').value + ' JP ' + 
                (document.getElementById('waktuDetail').value ? '(' + document.getElementById('waktuDetail').value + ')' : '');
            document.getElementById('outGuru').textContent = document.getElementById('namaGuru').value;
            document.getElementById('outTTDGuru').textContent = document.getElementById('namaGuru').value;
            
            document.getElementById('outCP').textContent = document.getElementById('cp').value;
            
            // Tujuan
            const tujuanList = document.getElementById('outTujuan');
            tujuanList.innerHTML = '';
            document.querySelectorAll('.tujuan-input').forEach(input => {
                if (input.value.trim()) {
                    tujuanList.innerHTML += `<li>${input.value}</li>`;
                }
            });
            
            // Profil Pelajar
            const profilList = document.getElementById('outProfil');
            profilList.innerHTML = '';
            document.querySelectorAll('.profil-checkbox:checked').forEach(cb => {
                profilList.innerHTML += `<li>${cb.value}</li>`;
            });
            
            document.getElementById('outSarana').textContent = document.getElementById('sarana').value || '-';
            document.getElementById('outTarget').textContent = document.getElementById('targetPeserta').value;
            document.getElementById('outModel').textContent = document.getElementById('modelPembelajaran').value;
            document.getElementById('outModelDetail').textContent = document.getElementById('modelPembelajaran').value;
            
            // Kegiatan
            const fillList = (selector, outputId) => {
                const list = document.getElementById(outputId);
                list.innerHTML = '';
                document.querySelectorAll(selector).forEach(input => {
                    if (input.value.trim()) {
                        list.innerHTML += `<li class="mb-1">${input.value}</li>`;
                    }
                });
            };
            
            fillList('.pendahuluan-input', 'outPendahuluan');
            fillList('.inti-input', 'outInti');
            fillList('.penutup-input', 'outPenutup');
            
            // Asesmen
            const getChecked = (selector) => {
                const checked = [];
                document.querySelectorAll(selector + ':checked').forEach(cb => {
                    checked.push(cb.value);
                });
                return checked.join(', ') || '-';
            };
            
            document.getElementById('outTeknik').textContent = getChecked('.asesmen-teknik');
            document.getElementById('outInstrumen').textContent = getChecked('.asesmen-instrumen');
            document.getElementById('outBentuk').textContent = getChecked('.asesmen-bentuk');
            document.getElementById('outKKM').textContent = document.getElementById('kkm').value || '-';
            
            nextStep(4);
        }

        function editRPM() {
            prevStep(3);
        }

        function printRPM() {
            window.print();
        }

        function resetForm() {
            if (confirm('Apakah Anda yakin ingin membuat RPM baru? Semua data akan direset.')) {
                location.reload();
            }
        }

        // Auto-save to localStorage
        window.addEventListener('beforeunload', () => {
            const formData = {
                jenjang: document.getElementById('jenjang').value,
                kelas: document.getElementById('kelas').value,
                mapel: document.getElementById('mapel').value,
                fase: document.getElementById('fase').value,
                namaGuru: document.getElementById('namaGuru').value,
                sekolah: document.getElementById('sekolah').value,
                tahunAjaran: document.getElementById('tahunAjaran').value,
                waktuJP: document.getElementById('waktuJP').value,
                waktuDetail: document.getElementById('waktuDetail').value,
                elemen: document.getElementById('elemen').value,
                cp: document.getElementById('cp').value
            };
            localStorage.setItem('rpm_draft', JSON.stringify(formData));
        });

        // Load from localStorage
        window.addEventListener('load', () => {
            const saved = localStorage.getItem('rpm_draft');
            if (saved) {
                const data = JSON.parse(saved);
                if (confirm('Ada data tersimpan sebelumnya. Apakah Anda ingin melanjutkan?')) {
                    Object.keys(data).forEach(key => {
                        const el = document.getElementById(key);
                        if (el) el.value = data[key];
                    });
                    if (data.jenjang) updateMataPelajaran();
                } else {
                    localStorage.removeItem('rpm_draft');
                }
            }
        });
    </script>
</body>
</html>
