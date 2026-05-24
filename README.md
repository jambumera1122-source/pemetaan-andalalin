<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pemetaan Lokasi Andalalin - DISHUB Sulawesi Tengah</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>

    <script>
        // Konfigurasi Tema
        tailwind.config = {
            theme: {
                extend: {
                    colors: { primary: '#0F5298', dark: '#1E293B', light: '#F5F7FA' },
                    fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .scrollbar-hide { -ms-overflow-style: none; scrollbar-width: none; }
            .scrollbar-hide::-webkit-scrollbar { display: none; }
        }
    </style>
    <style> 
        #map { width: 100%; height: 100%; min-height: 650px; z-index: 1; } 
    </style>
</head>
<body class="bg-gray-50 font-sans">

    <!-- ==========================================
        MODAL LOGIN ADMIN (DENGAN LOGO KUSTOM)
    ========================================== -->
    <div id="loginModal" class="fixed inset-0 bg-dark/70 z-[999] hidden flex items-center justify-center px-4">
        <div class="bg-white rounded-xl shadow-2xl w-full max-w-md p-6 transform transition-all">
            <div class="text-center mb-6">
                <!-- LOGO DI DALAM KOTAK LOGIN -->
                <div class="w-20 h-20 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-3 overflow-hidden">
                    <img src="https://framerusercontent.com/images/Q7DsKlAQBtQMdOwhwcx79NeyhvQ.png" alt="Logo DISHUB" class="w-14 h-14 object-contain">
                </div>
                
                <h2 class="text-xl font-bold text-dark">Login Admin</h2>
                <p class="text-sm text-gray-500">Dinas Perhubungan Provinsi Sulawesi Tengah</p>
            </div>
            
            <div class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Username</label>
                    <input type="text" id="username" value="admin" class="w-full px-4 py-2 border border-gray-200 rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary outline-none" placeholder="Masukkan Username">
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Kata Sandi</label>
                    <input type="password" id="password" class="w-full px-4 py-2 border border-gray-200 rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary outline-none" placeholder="Masukkan Kata Sandi">
                </div>
                <div id="pesanError" class="text-red-500 text-sm hidden">❌ Username atau Kata Sandi salah!</div>
                
                <button id="btnLogin" class="w-full bg-primary hover:bg-primary/90 text-white font-medium py-2.5 px-4 rounded-lg transition-all">
                    Masuk ke Sistem
                </button>
            </div>
        </div>
    </div>

    <!-- ==========================================
        TAMPILAN UTAMA (GABUNGAN PUBLIK & ADMIN)
    ========================================== -->
    <div id="mainContent" class="transition-all duration-300">

        <!-- HEADER -->
        <header class="bg-white shadow-md sticky top-0 z-50">
            <div class="container mx-auto px-4 py-3 flex items-center justify-between">
                <div class="flex items-center gap-3">
                    <!-- LOGO DI HEADER -->
                    <div class="w-12 h-12 rounded-md overflow-hidden border-2 border-primary/10 bg-gray-100">
                        <img src="https://framerusercontent.com/images/Q7DsKlAQBtQMdOwhwcx79NeyhvQ.png" alt="Logo DISHUB" class="w-full h-full object-contain p-1">
                    </div>
                    <div>
                        <h1 class="text-lg font-bold text-primary leading-tight">Pemetaan Lokasi Andalalin</h1>
                        <p class="text-xs text-gray-500">Dinas Perhubungan Provinsi Sulawesi Tengah</p>
                    </div>
                </div>

                <!-- ✅ BAGIAN ATURAN BERLAKU - DI TENGAH HEADER -->
                <div class="hidden lg:block text-center px-4">
                    <p class="text-[11px] font-semibold text-primary/80 uppercase tracking-wide">Aturan Berdasarkan:</p>
                    <p class="text-[10px] text-gray-600">Permenhub No. 17 Tahun 2021 | Pergub Sulawesi Tengah No. 46 Tahun 2020 </p>
                </div>

                <div class="flex items-center gap-3">
                    <span id="statusPublik" class="text-sm text-green-600 bg-green-50 px-2 py-0.5 rounded-full hidden md:inline">
                        <i class="fa fa-globe"></i> Akses Publik
                    </span>
                    <button id="btnShowLogin" class="text-sm text-primary hover:text-primary/80">
                        <i class="fa fa-user-circle"></i> Login Admin
                    </button>
                    <button id="btnLogout" class="text-sm text-red-600 hover:text-red-800 hidden">
                        <i class="fa fa-sign-out"></i> Keluar
                    </button>
                </div>
            </div>
        </header>

        <!-- KONTEN UTAMA -->
        <main class="container mx-auto px-4 py-6">
            <div class="grid grid-cols-1 lg:grid-cols-4 gap-6">
                
                <!-- PANEL KIRI: KONTROL DATA & INFORMASI -->
                <div class="lg:col-span-1 space-y-4">

                    <!-- ✅ BAGIAN FILTER PENCARIAN (TERBUKA UNTUK PUBLIK) -->
                    <div class="bg-white rounded-xl shadow-sm p-5 border border-gray-100">
                        <h2 class="text-lg font-semibold text-dark mb-3 flex items-center gap-2">
                            <i class="fa fa-search text-primary"></i> Cari Berdasarkan Wilayah
                        </h2>

                        <!-- Filter Wilayah - BISA DIAKSI SIAPA SAJA -->
                        <div class="mb-3">
                            <select id="filterWilayah" class="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:ring-1 focus:ring-primary/50 focus:border-primary outline-none">
                                <option value="semua">-- Tampilkan Semua Wilayah --</option>
                                <option value="Kota Palu">Kota Palu</option>
                                <option value="Banggai">Banggai</option>
                                <option value="Banggai Kepulauan">Banggai Kepulauan</option>
                                <option value="Banggai Laut">Banggai Laut</option>
                                <option value="Buol">Buol</option>
                                <option value="Donggala">Donggala</option>
                                <option value="Morowali">Morowali</option>
                                <option value="Morowali Utara">Morowali Utara</option>
                                <option value="Parigi Moutong">Parigi Moutong</option>
                                <option value="Poso">Poso</option>
                                <option value="Sigi">Sigi</option>
                                <option value="Tojo Una-Una">Tojo Una-Una</option>
                                <option value="Toli-Toli">Toli-Toli</option>
                            </select>
                        </div>
                        
                        <div id="daftarTitikContainer" class="max-h-[300px] overflow-y-auto scrollbar-hide space-y-2 pr-1">
                            <p class="text-xs text-gray-500 italic text-center py-2">Pilih wilayah untuk melihat daftar lokasi</p>
                        </div>
                    </div>

                    <!-- KARTU: FITUR ADMIN (HANYA MUNCUL SETELAH LOGIN) -->
                    <div id="panelAdmin" class="bg-white rounded-xl shadow-sm p-5 border border-gray-100 hidden">
                        <h2 class="text-lg font-semibold text-dark mb-3 flex items-center gap-2">
                            <i class="fa fa-pencil-square text-primary"></i> Kelola Data
                            <span class="ml-auto text-xs bg-red-100 text-red-700 px-2 py-0.5 rounded">Admin</span>
                        </h2>
                        <div class="space-y-3">
                            
                            <!-- PILIH KABUPATEN/KOTA -->
                            <div>
                                <label class="block text-xs font-medium text-gray-700 mb-1">Kabupaten / Kota</label>
                                <select id="pilihWilayah" class="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:ring-2 focus:ring-primary/50 focus:border-primary outline-none">
                                    <option value="">-- Pilih Wilayah --</option>
                                    <option value="Kota Palu">Kota Palu</option>
                                    <option value="Banggai">Banggai (Luwuk)</option>
                                    <option value="Banggai Kepulauan">Banggai Kepulauan</option>
                                    <option value="Banggai Laut">Banggai Laut</option>
                                    <option value="Buol">Buol</option>
                                    <option value="Donggala">Donggala</option>
                                    <option value="Morowali">Morowali</option>
                                    <option value="Morowali Utara">Morowali Utara</option>
                                    <option value="Parigi Moutong">Parigi Moutong</option>
                                    <option value="Poso">Poso</option>
                                    <option value="Sigi">Sigi</option>
                                    <option value="Tojo Una-Una">Tojo Una-Una</option>
                                    <option value="Toli-Toli">Toli-Toli</option>
                                </select>
                            </div>

                            <div>
                                <label class="block text-xs font-medium text-gray-700 mb-1">Nama Lokasi</label>
                                <input type="text" id="namaLokasi" placeholder="Contoh: Kantor Camat" class="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:ring-2 focus:ring-primary/50 focus:border-primary outline-none">
                            </div>
                            
                            <!-- KOLOM NIB -->
                            <div>
                                <label class="block text-xs font-medium text-gray-700 mb-1">NIB (Nomor Induk Berusaha)</label>
                                <input type="text" id="nibInput" placeholder="Contoh: 1234567890123" class="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:ring-2 focus:ring-primary/50 focus:border-primary outline-none">
                            </div>
                            
                            <!-- KOLOM LUAS -->
                            <div>
                                <label class="block text-xs font-medium text-gray-700 mb-1">Luas (m²)</label>
                                <input type="number" id="luasInput" placeholder="Contoh: 2500" class="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:ring-2 focus:ring-primary/50 focus:border-primary outline-none">
                            </div>

                            <div class="grid grid-cols-2 gap-2">
                                <div>
                                    <label class="block text-xs font-medium text-gray-700 mb-1">Lintang</label>
                                    <input type="text" id="lintangInput" placeholder="-0.8934" class="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:ring-2 focus:ring-primary/50 focus:border-primary outline-none">
                                </div>
                                <div>
                                    <label class="block text-xs font-medium text-gray-700 mb-1">Bujur</label>
                                    <input type="text" id="bujurInput" placeholder="119.8692" class="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:ring-2 focus:ring-primary/50 focus:border-primary outline-none">
                                </div>
                            </div>
                            
                            <div>
                                <label class="block text-xs font-medium text-gray-700 mb-1">Keterangan</label>
                                <textarea id="keteranganInput" rows="2" placeholder="Keterangan tambahan..." class="w-full px-3 py-2 border border-gray-200 rounded-lg text-sm focus:ring-2 focus:ring-primary/50 focus:border-primary outline-none"></textarea>
                            </div>
                            
                            <button id="btnTambahTitik" class="w-full bg-primary hover:bg-primary/90 text-white font-medium py-2 px-4 rounded-lg transition-all flex items-center justify-center gap-2">
                                <i class="fa fa-map-marker"></i> Tambah ke Peta
                            </button>
                        </div>

                        <hr class="my-4">

                        <h2 class="text-lg font-semibold text-dark mb-3 flex items-center gap-2">
                            <i class="fa fa-upload text-primary"></i> Unggah File Excel
                        </h2>
                        <p class="text-xs text-gray-500 mb-4">Format kolom: <span class="font-mono bg-gray-100 px-1 rounded">wilayah, lintang, bujur, nama_lokasi, nib, luas_m2, keterangan</span></p>
                        
                        <label for="excelFile" class="block w-full cursor-pointer">
                            <div class="border-2 border-dashed border-gray-200 hover:border-primary/50 rounded-lg p-4 text-center transition-all">
                                <i class="fa fa-file-excel-o text-3xl text-green-600 mb-2"></i>
                                <p class="text-sm text-gray-600">Klik atau seret file ke sini</p>
                                <span class="text-xs text-gray-400">.xlsx / .xls</span>
                            </div>
                            <input type="file" id="excelFile" accept=".xlsx, .xls" class="hidden">
                        </label>
                        
                        <div id="fileInfo" class="mt-3 text-sm hidden">
                            <p class="font-medium text-gray-700">File: <span id="fileName"></span></p>
                            <p class="text-xs text-green-600" id="statusText">✅ Data dimuat</p>
                        </div>

                        <hr class="my-4">

                        <h2 class="text-lg font-semibold text-dark mb-3 flex items-center justify-between gap-2">
                            <span class="flex items-center gap-2"><i class="fa fa-cog text-primary"></i> Pengelolaan Data</span>
                            <button id="btnHapusSemua" class="text-xs bg-red-50 text-red-600 px-2 py-1 rounded hover:bg-red-100 transition-all" title="Hapus Semua Data">
                                <i class="fa fa-trash"></i> Hapus Data
                            </button>
                        </h2>
                    </div>

                    <!-- KARTU: INFORMASI & LEGENDA -->
                    <div class="bg-white rounded-xl shadow-sm p-5 border border-gray-100">
                        <h2 class="text-lg font-semibold text-dark mb-3 flex items-center gap-2">
                            <i class="fa fa-info-circle text-primary"></i> Informasi Wilayah
                        </h2>
                        <div class="space-y-2 mt-3">
                            <div class="flex items-center gap-2">
                                <span class="w-4 h-4 bg-[#0F5298] rounded-full inline-block"></span>
                                <span class="text-sm">Kantor DISHUB</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <span class="w-4 h-4 bg-red-500 rounded-full inline-block"></span>
                                <span class="text-sm">Titik Lokasi Andalalin</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <span class="w-4 h-4 bg-green-500 inline-block"></span>
                                <span class="text-sm">Jaringan Jalan</span>
                            </div>
                        </div>
                        <hr class="my-3">
                        <div class="text-sm space-y-1 text-gray-600">
                            <div class="flex justify-between"><span>Total Titik Lokasi:</span><span id="totalTitik" class="font-bold text-primary">0</span></div>
                            <div class="flex justify-between"><span>Wilayah:</span><span>Sulawesi Tengah</span></div>
                        </div>
                    </div>

                    <!-- KARTU: PANDUAN -->
                    <div class="bg-blue-50 rounded-xl shadow-sm p-4 border border-blue-100">
                        <h2 class="text-sm font-semibold text-primary mb-2 flex items-center gap-2">
                            <i class="fa fa-question-circle"></i> Panduan Pengguna
                        </h2>
                        <p class="text-xs text-gray-700">
                            Gunakan menu <b>Cari Berdasarkan Wilayah</b> untuk menampilkan lokasi di kabupaten tertentu. Klik penanda di peta untuk melihat detail informasi.
                        </p>
                    </div>
                </div>

                <!-- PANEL KANAN: AREA PETA -->
                <div class="lg:col-span-3">
                    <div class="bg-white rounded-xl shadow-sm p-3 border border-gray-100 overflow-hidden">
                        <div id="map" class="w-full rounded-lg"></div>
                    </div>
                </div>
            </div>
        </main>

        <!-- FOOTER -->
        <footer class="bg-white border-t mt-10 py-4">
            <div class="container mx-auto px-4 text-center text-xs text-gray-500">
                <p>© 2026 Dinas Perhubungan Provinsi Sulawesi Tengah - Sistem Informasi Pemetaan Andalalin</p>
                <p class="mt-1 text-[10px] text-gray-400">Dasar Hukum: Pergub Sulawesi Tengah No. 46 Tahun 2020 | Permenhub No. 17 Tahun 2021</p>
            </div>
        </footer>

    </div>

    <!-- ==========================================
        SCRIPT UTAMA
    ========================================== -->
    <script>
        // KONFIGURASI AKUN ADMIN
        const AKUN_ADMIN = {
            username: "admin",
            password: "dishub2026"
        };

        // Inisialisasi Peta
        const map = L.map('map').setView([-0.8958, 119.8708], 12);

        // Jenis Peta
        const baseMap = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
        }).addTo(map);

        const satelliteMap = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {
            attribution: 'Tiles © Esri'
        });

        L.control.layers({ "Peta Standar": baseMap, "Peta Satelit": satelliteMap }, null, {position: 'topright'}).addTo(map);

        // ==========================================
        // DEFINISI IKON / GAMBAR PENANDA
        // ==========================================
        // 1. IKON GEDUNG KANTOR DISHUB
        const kantorDishubIcon = L.icon({
            iconUrl: 'https://i.pinimg.com/474x/bc/66/8f/bc668f50ab4a3774e611789000cfa2ea.jpg', // Ikon Gedung/Kantor
            iconSize: [36, 36],
            iconAnchor: [18, 36],
            popupAnchor: [0, -36]
        });

        // 2. IKON LOKASI ANDALALIN (STANDAR)
        const andalalinIcon = L.icon({
            iconUrl: 'https://cdn-icons-png.flaticon.com/512/684/684908.png', // Ikon Pin Lokasi Merah
            iconSize: [32, 32],
            iconAnchor: [16, 32],
            popupAnchor: [0, -32]
        });

        // PENYIMPANAN DATA
        let daftarMarker = []; 
        let totalTitik = 0;

        // ==========================================
        // TAMBAHKAN LOKASI KANTOR PUSAT DISHUB
        // ALAMAT: Jl. Kartini No.35, Kota Palu
        // KOORDINAT: -0.8934, 119.8692
        // ==========================================
        const popupKantor = `
            <div class="p-2 min-w-[200px] text-center">
                <span class="bg-primary/20 text-primary font-semibold px-2 py-1 rounded-full text-xs">KANTOR PUSAT</span>
                <h4 class="font-bold text-primary text-lg mt-2 mb-1 border-b pb-1">Dinas Perhubungan Provinsi Sulawesi Tengah</h4>
                <p class="text-sm font-medium">Jl. Kartini No. 35, Lolu Utara, Kec. Palu Selatan</p>
                <p class="text-xs text-gray-600 mt-1">Kota Palu - 94111</p>
                <hr class="my-2">
                <p class="text-xs text-gray-700">Koordinat: -0.893400, 119.869200</p>
            </div>`;

        // Pasang Penanda Kantor Utama dengan IKON GEDUNG
        L.marker([-0.8934, 119.8692], {icon: kantorDishubIcon})
         .bindPopup(popupKantor)
         .addTo(map)
         .openPopup(); // Langsung terbuka saat halaman dimuat

        // ==========================================
        // FUNGSI UTAMA: Menambahkan Titik ke Peta
        // ==========================================
        function tambahTitikKePeta(wilayah, lat, lng, nama, nib, luas, keterangan) {
            if(isNaN(lat) || isNaN(lng)) {
                alert("⚠️ Koordinat tidak valid!");
                return;
            }

            const popup = `
                <div class="p-2 min-w-[180px]">
                    <span class="bg-primary/10 text-primary text-[10px] font-semibold px-2 py-0.5 rounded">${wilayah || 'Tidak Ada Wilayah'}</span>
                    <h4 class="font-bold text-primary text-lg mt-1 mb-2 border-b pb-1">${nama}</h4>
                    <table class="text-xs w-full space-y-1">
                        <tr><td class="font-medium align-top w-20">NIB</td><td>: ${nib || '-'}</td></tr>
                        <tr><td class="font-medium align-top">Luas</td><td>: ${luas ? luas + ' m²' : '-'}</td></tr>
                        <tr><td class="font-medium align-top">Koordinat</td><td>: ${lat.toFixed(6)}, ${lng.toFixed(6)}</td></tr>
                        <tr><td class="font-medium align-top">Keterangan</td><td>: ${keterangan || '-'}</td></tr>
                    </table>
                </div>`;

            const marker = L.marker([lat, lng], {icon: andalalinIcon}).bindPopup(popup).addTo(map);
            
            // Simpan data lengkap termasuk WILAYAH
            const dataMarker = { 
                id: Date.now() + Math.random(), 
                wilayah: wilayah, 
                marker: marker, 
                nama: nama 
            };
            daftarMarker.push(dataMarker);

            totalTitik++;
            document.getElementById('totalTitik').textContent = totalTitik;
            
            renderDaftarTitik();
        }

        // ==========================================
        // FUNGSI: TAMPILKAN DAFTAR BERDASARKAN FILTER (UNTUK PUBLIK & ADMIN)
        // ==========================================
        function renderDaftarTitik() {
            const container = document.getElementById('daftarTitikContainer');
            const filter = document.getElementById('filterWilayah').value;
            
            let dataFiltered = daftarMarker;
            if(filter !== 'semua') {
                dataFiltered = daftarMarker.filter(item => item.wilayah === filter);
            }

            if (dataFiltered.length === 0) {
                container.innerHTML = '<p class="text-xs text-gray-500 italic text-center py-2">Tidak ada data untuk wilayah ini</p>';
                return;
            }

            let html = '';
            dataFiltered.forEach((item) => {
                html += `
                <div class="flex items-center justify-between bg-gray-50 hover:bg-gray-100 p-2 rounded-lg border border-gray-100 transition-all cursor-pointer" onclick="item.marker.openPopup(); map.setView(item.marker.getLatLng(), 14);">
                    <div class="truncate mr-2">
                        <p class="text-xs font-medium text-gray-800 truncate">${item.nama}</p>
                        <p class="text-[10px] text-gray-500">${item.wilayah}</p>
                    </div>
                    <!-- Tombol Hapus HANYA muncul jika Admin sudah login -->
                    <button onclick="hapusTitik('${item.id}'); event.stopPropagation();" class="text-red-500 hover:text-red-700 transition-all admin-only hidden" title="Hapus Titik Ini">
                        <i class="fa fa-times-circle"></i>
                    </button>
                </div>`;
            });

            container.innerHTML = html;
        }

        // ==========================================
        // FUNGSI: HAPUS SATU TITIK (HANYA ADMIN)
        // ==========================================
        function hapusTitik(idTitik) {
            const index = daftarMarker.findIndex(item => item.id === idTitik);
            if (index > -1) {
                map.removeLayer(daftarMarker[index].marker);
                daftarMarker.splice(index, 1);
                totalTitik--;
                document.getElementById('totalTitik').textContent = totalTitik;
                renderDaftarTitik();
            }
        }

        // ==========================================
        // FUNGSI: HAPUS SEMUA / HAPUS BERDASARKAN WILAYAH (HANYA ADMIN)
        // ==========================================
        document.getElementById('btnHapusSemua').addEventListener('click', function() {
            const filter = document.getElementById('filterWilayah').value;
            
            if (daftarMarker.length === 0) return;

            let pesanKonfirmasi = "";
            let dataUntukDihapus = [];

            if(filter === 'semua') {
                pesanKonfirmasi = "⚠️ Peringatan!\nHapus SELURUH titik lokasi di semua wilayah?\n(Kantor Pusat DISHUB TIDAK akan terhapus)";
                dataUntukDihapus = [...daftarMarker];
            } else {
                pesanKonfirmasi = `⚠️ Peringatan!\nHapus SEMUA titik di wilayah:\n"${filter}"?`;
                dataUntukDihapus = daftarMarker.filter(item => item.wilayah === filter);
                if(dataUntukDihapus.length === 0) return alert("Tidak ada data di wilayah ini.");
            }

            if (confirm(pesanKonfirmasi)) {
                // Hapus dari peta
                dataUntukDihapus.forEach(item => map.removeLayer(item.marker));
                // Hapus dari array
                daftarMarker = daftarMarker.filter(item => !dataUntukDihapus.some(d => d.id === item.id));
                // Update Statistik
                totalTitik = daftarMarker.length;
                document.getElementById('totalTitik').textContent = totalTitik;
                // Update Tampilan
                renderDaftarTitik();
            }
        });

        // Event Ganti Filter Wilayah (Bisa diakses publik)
        document.getElementById('filterWilayah').addEventListener('change', renderDaftarTitik);

        // ==========================================
        // DATA CONTOH AWAL
        // ==========================================
        const dataAwal = [
            { wilayah:"Kota Palu", nama:"Terminal Tipe A Kota Palu", lintang:-0.8745, bujur:119.8823, nib:"9120100012346", luas_m2:"25000", keterangan:"Transportasi Darat" },
            { wilayah:"Donggala", nama:"Pelabuhan Pantoloan", lintang:-0.9221, bujur:119.8325, nib:"9120100054321", luas_m2:"150000", keterangan:"Logistik Laut" },
            { wilayah:"Morowali", nama:"Kawasan Industri IMIP", lintang:-2.1123, bujur:121.7890, nib:"9120400098765", luas_m2:"2500000", keterangan:"Pusat Industri" },
            { wilayah:"Poso", nama:"Terminal Poso", lintang:-1.3824, bujur:120.7452, nib:"9120500045678", luas_m2:"8500", keterangan:"Transportasi Darat" },
            { wilayah:"Parigi Moutong", nama:"Bandara Parigi", lintang:-0.8245, bujur:120.1245, nib:"9120600011223", luas_m2:"42000", keterangan:"Akses Udara" }
        ];
        dataAwal.forEach(d => tambahTitikKePeta(d.wilayah, d.lintang, d.bujur, d.nama, d.nib, d.luas_m2, d.keterangan));


        // ==========================================
        // LOGIKA SISTEM LOGIN
        // ==========================================
        document.getElementById('btnShowLogin').addEventListener('click', function() {
            document.getElementById('loginModal').classList.remove('hidden');
            document.getElementById('username').focus();
        });

        document.getElementById('loginModal').addEventListener('click', function(e) {
            if (e.target === this) this.classList.add('hidden');
        });

        document.getElementById('btnLogin').addEventListener('click', function() {
            const userInput = document.getElementById('username').value;
            const passInput = document.getElementById('password').value;
            const pesanError = document.getElementById('pesanError');

            if(userInput === AKUN_ADMIN.username && passInput === AKUN_ADMIN.password) {
                document.getElementById('loginModal').classList.add('hidden');
                document.getElementById('btnShowLogin').classList.add('hidden');
                document.getElementById('btnLogout').classList.remove('hidden');
                document.getElementById('statusPublik').classList.remove('hidden');
                document.getElementById('statusPublik').className = "text-sm text-blue-600 bg-blue-50 px-2 py-0.5 rounded-full hidden md:inline";
                document.getElementById('statusPublik').innerHTML = "<i class='fa fa-user-check'></i> Mode Admin Aktif";
                
                // TAMPILKAN FITUR KHUSUS ADMIN
                document.getElementById('panelAdmin').classList.remove('hidden');
                // Tampilkan tombol hapus di daftar lokasi
                document.querySelectorAll('.admin-only').forEach(el => el.classList.remove('hidden'));
                
                pesanError.classList.add('hidden');
            } else {
                pesanError.classList.remove('hidden');
            }
        });

        document.getElementById('btnLogout').addEventListener('click', function() {
            location.reload();
        });

        // ==========================================
        // FITUR: INPUT MANUAL & UNGGAH EXCEL (HANYA ADMIN)
        // ==========================================
        document.getElementById('btnTambahTitik').addEventListener('click', function() {
            const wilayah = document.getElementById('pilihWilayah').value;
            const nama = document.getElementById('namaLokasi').value || "Lokasi Baru";
            const nib = document.getElementById('nibInput').value || "";
            const luas = document.getElementById('luasInput').value || "";
            const lat = parseFloat(document.getElementById('lintangInput').value);
            const lng = parseFloat(document.getElementById('bujurInput').value);
            const ket = document.getElementById('keteranganInput').value || "";

            if(!wilayah) return alert("⚠️ Silakan pilih Kabupaten/Kota terlebih dahulu!");

            tambahTitikKePeta(wilayah, lat, lng, nama, nib, luas, ket);

            // Reset Form
            document.getElementById('pilihWilayah').value = "";
            document.getElementById('namaLokasi').value = "";
            document.getElementById('nibInput').value = "";
            document.getElementById('luasInput').value = "";
            document.getElementById('lintangInput').value = "";
            document.getElementById('bujurInput').value = "";
            document.getElementById('keteranganInput').value = "";

            if(!isNaN(lat) && !isNaN(lng)) map.setView([lat, lng], 14);
        });

        document.getElementById('excelFile').addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (!file) return;
            
            document.getElementById('fileInfo').classList.remove('hidden');
            document.getElementById('fileName').textContent = file.name;
            document.getElementById('statusText').textContent = "⏳ Memproses...";

            const reader = new FileReader();
            reader.onload = function(evt) {
                try {
                    const data = new Uint8Array(evt.target.result);
                    const workbook = XLSX.read(data, {type: 'array'});
                    const jsonData = XLSX.utils.sheet_to_json(workbook.Sheets[workbook.SheetNames[0]]);
                    
                    // Hapus semua lama
                    daftarMarker.forEach(item => map.removeLayer(item.marker));
                    daftarMarker = [];
                    totalTitik = 0;
                    document.getElementById('totalTitik').textContent = totalTitik;

                    // Masukkan data baru
                    jsonData.forEach(row => {
                        if(row.wilayah && row.lintang && row.bujur) {
                            tambahTitikKePeta(
                                row.wilayah,
                                parseFloat(row.lintang), 
                                parseFloat(row.bujur), 
                                row.nama_lokasi || `Titik ${totalTitik+1}`,
                                row.nib || "",
                                row.luas_m2 || "",
                                row.keterangan || ""
                            );
                        }
                    });

                    document.getElementById('statusText').innerHTML = "✅ Data berhasil dimuat";
                    if(totalTitik > 0) map.fitBounds(L.featureGroup(daftarMarker.map(i => i.marker)).getBounds().pad(0.1));

                } catch (err) {
                    document.getElementById('statusText').innerHTML = "❌ Gagal baca file! Pastikan format kolom: wilayah, lintang, bujur, ...";
                    document.getElementById('statusText').className = "text-xs text-red-600";
                }
            };
            reader.readAsArrayBuffer(file);
        });

    </script>
</body>
</html>
