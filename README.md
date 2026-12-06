<!DOCTYPE html>
<html lang="id" class="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>GA DTF PRO - Studio Persiapan Cetak DTF</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            brand: {
              500: '#3b82f6',
              600: '#2563eb',
              accent: '#10b981'
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Pola kotak-kotak transparan untuk simulasi alpha channel */
    .checkerboard {
      background-color: #1e293b;
      background-image: 
        linear-gradient(45deg, #334155 25%, transparent 25%), 
        linear-gradient(-45deg, #334155 25%, transparent 25%), 
        linear-gradient(45deg, transparent 75%, #334155 75%), 
        linear-gradient(-45deg, transparent 75%, #334155 75%);
      background-size: 20px 20px;
      background-position: 0 0, 0 10px, 10px -10px, -10px 0px;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #0f172a; }
    ::-webkit-scrollbar-thumb { background: #334155; border-radius: 3px; }
    ::-webkit-scrollbar-thumb:hover { background: #475569; }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 font-sans antialiased h-screen flex flex-col overflow-hidden">

  <!-- Top Navbar -->
  <header class="bg-slate-900 border-b border-slate-800 px-6 py-3 flex items-center justify-between shrink-0">
    <div class="flex items-center gap-3">
      <div class="w-9 h-9 rounded-lg bg-gradient-to-br from-blue-500 to-emerald-500 flex items-center justify-center shadow-lg shadow-blue-500/20">
        <i class="fa-solid fa-layer-group text-white text-lg"></i>
      </div>
      <div>
        <h1 class="font-bold text-lg tracking-wide flex items-center gap-2">
          GA DTF <span class="bg-blue-600 text-xs px-2 py-0.5 rounded font-semibold">PRO</span>
        </h1>
        <p class="text-xs text-slate-400">Pre-Press DTF Optimizer, Halftone & Vectorizer</p>
      </div>
    </div>

    <div class="flex items-center gap-3">
      <label for="fileInput" class="cursor-pointer bg-slate-800 hover:bg-slate-700 border border-slate-700 text-sm px-4 py-2 rounded-lg transition flex items-center gap-2">
        <i class="fa-solid fa-upload text-blue-400"></i>
        <span>Unggah Desain</span>
      </label>
      <input type="file" id="fileInput" accept="image/*" class="hidden">

      <button id="btnDownloadPNG" disabled class="bg-blue-600 hover:bg-blue-500 disabled:opacity-40 disabled:cursor-not-allowed text-white text-sm font-medium px-4 py-2 rounded-lg transition flex items-center gap-2 shadow-lg shadow-blue-600/20">
        <i class="fa-solid fa-download"></i>
        <span>Unduh PNG</span>
      </button>

      <button id="btnDownloadSVG" disabled class="bg-emerald-600 hover:bg-emerald-500 disabled:opacity-40 disabled:cursor-not-allowed text-white text-sm font-medium px-4 py-2 rounded-lg transition flex items-center gap-2 shadow-lg shadow-emerald-600/20">
        <i class="fa-solid fa-bezier-curve"></i>
        <span>Ekspor SVG</span>
      </button>

      <button id="btnSaveDrive" disabled title="Simpan ke Google Drive" class="bg-slate-800 hover:bg-slate-700 disabled:opacity-40 disabled:cursor-not-allowed border border-slate-700 text-slate-200 text-sm px-3 py-2 rounded-lg transition">
        <i class="fa-brands fa-google-drive text-amber-400"></i>
      </button>
    </div>
  </header>

  <!-- Main Workspace -->
  <div class="flex-1 flex overflow-hidden">
    
    <!-- Left Sidebar: Tools & Settings -->
    <aside class="w-80 bg-slate-900 border-r border-slate-800 flex flex-col overflow-y-auto shrink-0">
      
      <!-- Mode Selector Tabs -->
      <div class="p-4 border-b border-slate-800">
        <label class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2 block">Mode Pemrosesan</label>
        <div class="grid grid-cols-3 gap-1 bg-slate-950 p-1 rounded-lg border border-slate-800">
          <button onclick="setMode('enhance')" id="tab-enhance" class="mode-btn py-1.5 text-xs font-medium rounded-md bg-blue-600 text-white transition">Enhance</button>
          <button onclick="setMode('halftone')" id="tab-halftone" class="mode-btn py-1.5 text-xs font-medium rounded-md text-slate-400 hover:text-white transition">Halftone</button>
          <button onclick="setMode('vector')" id="tab-vector" class="mode-btn py-1.5 text-xs font-medium rounded-md text-slate-400 hover:text-white transition">Vector SVG</button>
        </div>
      </div>

      <!-- Panel 1: Enhance & Knockout -->
      <div id="panel-enhance" class="p-4 space-y-5">
        <div>
          <h3 class="text-sm font-semibold text-slate-200 mb-3 flex items-center gap-2">
            <i class="fa-solid fa-wand-magic-sparkles text-blue-400"></i> Perbaikan Kualitas DTF
          </h3>
          
          <div class="space-y-4">
            <div>
              <div class="flex justify-between text-xs mb-1">
                <span class="text-slate-400">Upscale Resolusi (HD Output)</span>
                <span id="val-upscale" class="text-emerald-400 font-mono font-bold">1x (Asli)</span>
              </div>
              <select id="ctrl-upscale" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-3 py-2 text-xs text-slate-200">
                <option value="1">1x — Ukuran Piksel Asli</option>
                <option value="2">2x — HD Upscale (2x Lebih Tajam)</option>
                <option value="3">3x — Ultra HD (Rekomendasi DTF)</option>
                <option value="4">4x — Super HD (Cetak Besar / A2+)</option>
                <option value="auto300">Auto 300 DPI (Sesuai Target Lebar cm)</option>
              </select>
            </div>

            <div>
              <div class="flex justify-between text-xs mb-1">
                <span class="text-slate-400">Ketajaman (Sharpen / Edge)</span>
                <span id="val-sharpen" class="text-blue-400 font-mono">0%</span>
              </div>
              <input type="range" id="ctrl-sharpen" min="0" max="100" value="0" class="w-full accent-blue-500">
            </div>

            <div>
              <div class="flex justify-between text-xs mb-1">
                <span class="text-slate-400">Kontras Warna</span>
                <span id="val-contrast" class="text-blue-400 font-mono">0</span>
              </div>
              <input type="range" id="ctrl-contrast" min="-50" max="100" value="0" class="w-full accent-blue-500">
            </div>

            <div>
              <div class="flex justify-between text-xs mb-1">
                <span class="text-slate-400">Saturasi (Vibrance DTF)</span>
                <span id="val-saturation" class="text-blue-400 font-mono">0%</span>
              </div>
              <input type="range" id="ctrl-saturation" min="-50" max="100" value="0" class="w-full accent-blue-500">
            </div>
          </div>
        </div>

        <hr class="border-slate-800">

        <div>
          <h3 class="text-sm font-semibold text-slate-200 mb-3 flex items-center gap-2">
            <i class="fa-solid fa-eraser text-rose-400"></i> Hapus Latar / Knockout
          </h3>
          <p class="text-xs text-slate-400 mb-3">Hapus warna hitam atau putih otomatis agar menyatu dengan warna kaos.</p>
          
          <select id="ctrl-knockout" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-3 py-2 text-xs text-slate-200 mb-3">
            <option value="none">Tidak Ada (Pertahankan Asli)</option>
            <option value="black">Knockout Hitam (Untuk Kaos Hitam)</option>
            <option value="white">Knockout Putih (Untuk Kaos Putih)</option>
          </select>

          <div id="knockout-tolerance-box" class="hidden">
            <div class="flex justify-between text-xs mb-1">
              <span class="text-slate-400">Toleransi Penghapusan</span>
              <span id="val-tolerance" class="text-rose-400 font-mono">35</span>
            </div>
            <input type="range" id="ctrl-tolerance" min="5" max="120" value="35" class="w-full accent-rose-500">
          </div>
        </div>
      </div>

      <!-- Panel 2: Halftone Raster Settings -->
      <div id="panel-halftone" class="p-4 space-y-5 hidden">
        <div>
          <h3 class="text-sm font-semibold text-slate-200 mb-1 flex items-center gap-2">
            <i class="fa-solid fa-braille text-emerald-400"></i> Raster Halftone DTF
          </h3>
          <p class="text-xs text-slate-400 mb-4">Mengubah gradasi menjadi titik raster agar hasil sablon lentur dan tidak kaku.</p>

          <div class="space-y-4">
            <div>
              <div class="flex justify-between text-xs mb-1">
                <span class="text-slate-400">Kerapatan Raster (LPI)</span>
                <span id="val-lpi" class="text-emerald-400 font-mono font-bold">45 LPI</span>
              </div>
              <input type="range" id="ctrl-lpi" min="15" max="85" value="45" class="w-full accent-emerald-500">
              <div class="flex justify-between text-[10px] text-slate-500 mt-1">
                <span>15 (Titik Besar)</span>
                <span>45 (Standar)</span>
                <span>85 (Halus)</span>
              </div>
            </div>

            <div>
              <div class="flex justify-between text-xs mb-1">
                <span class="text-slate-400">Sudut Kemiringan (Angle)</span>
                <span id="val-angle" class="text-emerald-400 font-mono">45°</span>
              </div>
              <input type="range" id="ctrl-angle" min="0" max="90" value="45" class="w-full accent-emerald-500">
            </div>

            <div>
              <label class="text-xs text-slate-400 block mb-1">Bentuk Titik (Dot Shape)</label>
              <select id="ctrl-dotshape" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-3 py-2 text-xs text-slate-200">
                <option value="circle">Bulat (Round Dot - Paling Aman DTF)</option>
                <option value="square">Kotak (Square / Diamond)</option>
                <option value="line">Garis (Line Screen)</option>
              </select>
            </div>

            <div>
              <label class="text-xs text-slate-400 block mb-1">Mode Warna Raster</label>
              <select id="ctrl-halftone-color" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-3 py-2 text-xs text-slate-200">
                <option value="color">Full Color Halftone (CMYK/RGB)</option>
                <option value="mono">Monokrom / Single Ink</option>
              </select>
            </div>
          </div>
        </div>
      </div>

      <!-- Panel 3: Vector SVG Settings -->
      <div id="panel-vector" class="p-4 space-y-5 hidden">
        <div>
          <h3 class="text-sm font-semibold text-slate-200 mb-1 flex items-center gap-2">
            <i class="fa-solid fa-vector-square text-purple-400"></i> Konversi ke Vector (SVG)
          </h3>
          <p class="text-xs text-slate-400 mb-4">Mengubah gambar bitmap menjadi kurva vektor tajam bebas pecah saat diperbesar.</p>

          <div class="space-y-4">
            <div>
              <div class="flex justify-between text-xs mb-1">
                <span class="text-slate-400">Jumlah Warna (Posterize)</span>
                <span id="val-vec-colors" class="text-purple-400 font-mono">8 Warna</span>
              </div>
              <input type="range" id="ctrl-vec-colors" min="2" max="24" value="8" class="w-full accent-purple-500">
            </div>

            <div>
              <div class="flex justify-between text-xs mb-1">
                <span class="text-slate-400">Detail / Kehalusan Path</span>
                <span id="val-vec-detail" class="text-purple-400 font-mono">Sedang</span>
              </div>
              <input type="range" id="ctrl-vec-detail" min="1" max="4" value="2" class="w-full accent-purple-500">
            </div>

            <button onclick="generateVectorPreview()" class="w-full bg-purple-600 hover:bg-purple-500 text-white text-xs font-medium py-2.5 rounded-lg transition shadow-lg shadow-purple-600/20">
              <i class="fa-solid fa-bolt mr-1"></i> Proses Tracing Vector
            </button>
          </div>
        </div>
      </div>

      <!-- Reset Button -->
      <div class="mt-auto p-4 border-t border-slate-800">
        <button onclick="resetAllSettings()" class="w-full bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs py-2 rounded-lg transition">
          <i class="fa-solid fa-rotate-left mr-1"></i> Reset Semua Pengaturan
        </button>
      </div>
    </aside>

    <!-- Center Canvas Area -->
    <main class="flex-1 flex flex-col bg-slate-950 relative overflow-hidden">
      
      <!-- Canvas Toolbar (Simulasi Latar Kaos & Zoom) -->
      <div class="bg-slate-900/80 backdrop-blur border-b border-slate-800 px-4 py-2 flex items-center justify-between z-10">
        <div class="flex items-center gap-2">
          <span class="text-xs text-slate-400 mr-1">Simulasi Latar Kaos:</span>
          <button onclick="setCanvasBg('checkerboard')" title="Transparan" class="w-6 h-6 rounded checkerboard border border-slate-600 focus:ring-2 ring-blue-500"></button>
          <button onclick="setCanvasBg('#09090b')" title="Kaos Hitam" class="w-6 h-6 rounded bg-zinc-950 border border-slate-600 focus:ring-2 ring-blue-500"></button>
          <button onclick="setCanvasBg('#ffffff')" title="Kaos Putih" class="w-6 h-6 rounded bg-white border border-slate-600 focus:ring-2 ring-blue-500"></button>
          <button onclick="setCanvasBg('#1e3a8a')" title="Kaos Navy" class="w-6 h-6 rounded bg-blue-900 border border-slate-600 focus:ring-2 ring-blue-500"></button>
          <button onclick="setCanvasBg('#7f1d1d')" title="Kaos Maroon" class="w-6 h-6 rounded bg-red-900 border border-slate-600 focus:ring-2 ring-blue-500"></button>
          <input type="color" id="customBgColor" title="Pilih Warna Kaos Kustom" class="w-6 h-6 rounded bg-transparent border-0 cursor-pointer">
        </div>

        <div class="flex items-center gap-3">
          <button onclick="toggleSplitView()" id="btnCompare" class="text-xs bg-slate-800 hover:bg-slate-700 px-3 py-1.5 rounded border border-slate-700 text-slate-300 transition">
            <i class="fa-solid fa-eye mr-1"></i> Tahan: Lihat Asli
          </button>
          <div class="flex items-center gap-1 bg-slate-900 border border-slate-800 rounded px-2 py-1">
            <button onclick="adjustZoom(-0.1)" class="text-slate-400 hover:text-white px-1"><i class="fa-solid fa-minus text-xs"></i></button>
            <span id="zoomLevel" class="text-xs font-mono w-12 text-center">100%</span>
            <button onclick="adjustZoom(0.1)" class="text-slate-400 hover:text-white px-1"><i class="fa-solid fa-plus text-xs"></i></button>
          </div>
        </div>
      </div>

      <!-- Canvas Viewport -->
      <div id="canvasViewport" class="flex-1 checkerboard flex items-center justify-center overflow-auto p-8 relative transition-colors duration-200">
        
        <!-- Empty State -->
        <div id="emptyState" class="text-center max-w-md p-8 rounded-2xl bg-slate-900/90 border border-slate-800 shadow-2xl">
          <div class="w-16 h-16 bg-blue-500/10 text-blue-400 rounded-2xl flex items-center justify-center mx-auto mb-4 border border-blue-500/20">
            <i class="fa-solid fa-cloud-arrow-up text-2xl"></i>
          </div>
          <h2 class="text-lg font-bold text-white mb-2">Mulai Siapkan File Cetak DTF</h2>
          <p class="text-xs text-slate-400 mb-5 leading-relaxed">
            Unggah desain PNG, JPG, atau WEBP Anda. Aplikasi akan otomatis memeriksa DPI, dimensi cetak, serta menyediakan fitur Halftone & Vectorizer.
          </p>
          <button onclick="document.getElementById('fileInput').click()" class="bg-blue-600 hover:bg-blue-500 text-white text-sm font-medium px-6 py-2.5 rounded-xl transition shadow-lg shadow-blue-600/25">
            Pilih File Desain
          </button>
        </div>

        <!-- Output Canvas & SVG Container -->
        <div id="previewWrapper" class="hidden relative shadow-2xl transition-transform duration-150 origin-center">
          <canvas id="mainCanvas" class="max-w-none block"></canvas>
          <div id="svgPreviewContainer" class="hidden"></div>
        </div>

      </div>
    </main>

    <!-- Right Sidebar: Pre-Flight Inspection & Print Calculator -->
    <aside class="w-72 bg-slate-900 border-l border-slate-800 p-4 flex flex-col gap-5 overflow-y-auto shrink-0">
      
      <div>
        <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-3 flex items-center gap-2">
          <i class="fa-solid fa-clipboard-check text-emerald-400"></i> Cek Kelayakan Cetak (Pre-Flight)
        </h3>

        <!-- DPI & Target Size Box -->
        <div class="bg-slate-950 border border-slate-800 rounded-xl p-3.5 space-y-3">
          <div>
            <label class="text-[11px] text-slate-400 block mb-1">Target Lebar Cetak di Kaos (cm)</label>
            <div class="flex items-center gap-2">
              <input type="number" id="targetWidthCm" value="28" min="1" max="100" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1.5 text-sm font-mono text-white">
              <span class="text-xs text-slate-400">cm</span>
            </div>
          </div>

          <div class="pt-2 border-t border-slate-800/80 space-y-2 text-xs">
            <div class="flex justify-between">
              <span class="text-slate-400">Resolusi Piksel:</span>
              <span id="info-px" class="font-mono text-slate-200">-</span>
            </div>
            <div class="flex justify-between">
              <span class="text-slate-400">Ukuran Fisik (cm):</span>
              <span id="info-cm" class="font-mono text-slate-200">-</span>
            </div>
            <div class="flex justify-between items-center">
              <span class="text-slate-400">Efektif DPI Cetak:</span>
              <span id="info-dpi" class="font-mono font-bold px-2 py-0.5 rounded bg-slate-800 text-slate-300">-</span>
            </div>
          </div>

          <!-- DPI Status Alert -->
          <div id="dpi-alert" class="hidden p-2.5 rounded-lg text-[11px] leading-relaxed border"></div>
        </div>
      </div>

      <!-- Transparency & Alpha Check -->
      <div>
        <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2">Analisis Latar & Warna</h3>
        <div class="bg-slate-950 border border-slate-800 rounded-xl p-3.5 space-y-2.5 text-xs">
          <div class="flex justify-between items-center">
            <span class="text-slate-400">Status Transparansi:</span>
            <span id="info-alpha" class="font-medium text-slate-300">-</span>
          </div>
          <div class="flex justify-between items-center">
            <span class="text-slate-400">Mode Output Aktif:</span>
            <span id="info-mode" class="font-mono text-blue-400 uppercase">ENHANCE</span>
          </div>
          <div class="flex justify-between items-center">
            <span class="text-slate-400">Estimasi Ukuran File:</span>
            <span id="info-size" class="font-mono text-slate-300">-</span>
          </div>
        </div>
      </div>

      <!-- Tips DTF -->
      <div class="mt-auto bg-blue-950/30 border border-blue-900/50 rounded-xl p-3.5">
        <h4 class="text-xs font-semibold text-blue-400 mb-1 flex items-center gap-1.5">
          <i class="fa-solid fa-lightbulb"></i> Standar Cetak DTF
        </h4>
        <ul class="text-[11px] text-slate-400 space-y-1 list-disc pl-4">
          <li>Gunakan minimal <strong>300 DPI</strong> pada ukuran cetak asli agar hasil tajam.</li>
          <li>Gunakan <strong>Halftone 35-45 LPI</strong> untuk gambar dengan gradasi asap/cahaya.</li>
          <li>Pastikan latar belakang sudah transparan sebelum mengunduh PNG.</li>
        </ul>
      </div>

    </aside>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-5 right-5 bg-slate-800 border border-slate-700 text-white px-4 py-3 rounded-xl shadow-2xl text-xs flex items-center gap-2.5 transform translate-y-20 opacity-0 transition-all duration-300 z-50">
    <i id="toastIcon" class="fa-solid fa-circle-check text-emerald-400 text-base"></i>
    <span id="toastMsg">Pesan notifikasi</span>
  </div>

  <script>
    // State Aplikasi
    let originalImage = null;
    let currentMode = 'enhance'; // 'enhance' | 'halftone' | 'vector'
    let zoomScale = 1;
    let currentSVGString = '';

    const canvas = document.getElementById('mainCanvas');
    const ctx = canvas.getContext('2d', { willReadFrequently: true });

    // Inisialisasi Event Listeners
    document.getElementById('fileInput').addEventListener('change', handleFileUpload);
    document.getElementById('targetWidthCm').addEventListener('input', updatePreFlightInfo);
    document.getElementById('customBgColor').addEventListener('input', (e) => setCanvasBg(e.target.value));

    // Slider & Control Listeners
    const controls = ['ctrl-sharpen', 'ctrl-contrast', 'ctrl-saturation', 'ctrl-tolerance', 'ctrl-lpi', 'ctrl-angle', 'ctrl-vec-colors', 'ctrl-vec-detail'];
    controls.forEach(id => {
      document.getElementById(id).addEventListener('input', () => {
        updateControlLabels();
        if (originalImage && currentMode !== 'vector') processImage();
      });
    });

    document.getElementById('ctrl-upscale').addEventListener('change', () => {
      updateControlLabels();
      if (originalImage) {
        updatePreFlightInfo();
        if (currentMode === 'vector') generateVectorPreview();
        else processImage();
      }
    });

    document.getElementById('ctrl-knockout').addEventListener('change', (e) => {
      document.getElementById('knockout-tolerance-box').classList.toggle('hidden', e.target.value === 'none');
      if (originalImage) processImage();
    });

    document.getElementById('ctrl-dotshape').addEventListener('change', () => { if (originalImage) processImage(); });
    document.getElementById('ctrl-halftone-color').addEventListener('change', () => { if (originalImage) processImage(); });

    // Tombol Compare (Tahan untuk melihat gambar asli)
    const btnCompare = document.getElementById('btnCompare');
    btnCompare.addEventListener('mousedown', () => showOriginalTemp(true));
    btnCompare.addEventListener('mouseup', () => showOriginalTemp(false));
    btnCompare.addEventListener('mouseleave', () => showOriginalTemp(false));

    // Tombol Unduh & Drive
    document.getElementById('btnDownloadPNG').addEventListener('click', downloadPNG);
    document.getElementById('btnDownloadSVG').addEventListener('click', downloadSVG);
    document.getElementById('btnSaveDrive').addEventListener('click', saveToDrive);

    function showToast(msg, isError = false) {
      const toast = document.getElementById('toast');
      const icon = document.getElementById('toastIcon');
      document.getElementById('toastMsg').textContent = msg;
      icon.className = isError ? 'fa-solid fa-circle-exclamation text-rose-400 text-base' : 'fa-solid fa-circle-check text-emerald-400 text-base';
      toast.classList.remove('translate-y-20', 'opacity-0');
      setTimeout(() => toast.classList.add('translate-y-20', 'opacity-0'), 3500);
    }

    function updateControlLabels() {
      const upscaleVal = document.getElementById('ctrl-upscale').value;
      const upscaleMap = {
        '1': '1x (Asli)',
        '2': '2x HD',
        '3': '3x Ultra HD',
        '4': '4x Super HD',
        'auto300': 'Auto 300 DPI'
      };
      document.getElementById('val-upscale').textContent = upscaleMap[upscaleVal] || '1x';
      document.getElementById('val-sharpen').textContent = document.getElementById('ctrl-sharpen').value + '%';
      document.getElementById('val-contrast').textContent = document.getElementById('ctrl-contrast').value;
      document.getElementById('val-saturation').textContent = document.getElementById('ctrl-saturation').value + '%';
      document.getElementById('val-tolerance').textContent = document.getElementById('ctrl-tolerance').value;
      document.getElementById('val-lpi').textContent = document.getElementById('ctrl-lpi').value + ' LPI';
      document.getElementById('val-angle').textContent = document.getElementById('ctrl-angle').value + '°';
      document.getElementById('val-vec-colors').textContent = document.getElementById('ctrl-vec-colors').value + ' Warna';
      
      const detailMap = { '1': 'Rendah (Sederhana)', '2': 'Sedang', '3': 'Tinggi', '4': 'Sangat Detail' };
      document.getElementById('val-vec-detail').textContent = detailMap[document.getElementById('ctrl-vec-detail').value];
    }

    function setMode(mode) {
      currentMode = mode;
      document.getElementById('info-mode').textContent = mode.toUpperCase();
      
      ['enhance', 'halftone', 'vector'].forEach(m => {
        const btn = document.getElementById('tab-' + m);
        const panel = document.getElementById('panel-' + m);
        if (m === mode) {
          btn.className = 'mode-btn py-1.5 text-xs font-medium rounded-md bg-blue-600 text-white transition';
          panel.classList.remove('hidden');
        } else {
          btn.className = 'mode-btn py-1.5 text-xs font-medium rounded-md text-slate-400 hover:text-white transition';
          panel.classList.add('hidden');
        }
      });

      const svgContainer = document.getElementById('svgPreviewContainer');
      if (mode === 'vector') {
        canvas.classList.add('hidden');
        svgContainer.classList.remove('hidden');
        if (originalImage) generateVectorPreview();
      } else {
        svgContainer.classList.add('hidden');
        canvas.classList.remove('hidden');
        if (originalImage) processImage();
      }
    }

    function handleFileUpload(e) {
      const file = e.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = function(event) {
        const img = new Image();
        img.onload = function() {
          originalImage = img;
    function getScaledDimensions() {
      if (!originalImage) return { w: 0, h: 0, scale: 1 };
      const mode = document.getElementById('ctrl-upscale').value;
      const targetWidthCm = parseFloat(document.getElementById('targetWidthCm').value) || 28;
      let scale = 1;

      if (mode === 'auto300') {
        const neededPxWidth = (targetWidthCm / 2.54) * 300;
        scale = Math.max(1, neededPxWidth / originalImage.width);
      } else {
        scale = parseFloat(mode) || 1;
      }

      // Batasi dimensi maksimal agar browser tetap responsif (maks 4500px)
      const maxAllowed = 4500;
      if (originalImage.width * scale > maxAllowed) {
        scale = maxAllowed / originalImage.width;
      }

      return {
        w: Math.round(originalImage.width * scale),
        h: Math.round(originalImage.height * scale),
        scale: scale
      };
    }

    function updatePreFlightInfo() {
      if (!originalImage) return;
      const { w, h } = getScaledDimensions();
      const targetWidthCm = parseFloat(document.getElementById('targetWidthCm').value) || 28;
      const aspectRatio = h / w;
      const targetHeightCm = (targetWidthCm * aspectRatio).toFixed(1);

      // Hitung DPI (1 inch = 2.54 cm)
      const targetWidthInch = targetWidthCm / 2.54;
      const effectiveDPI = Math.round(w / targetWidthInch);

      document.getElementById('info-px').textContent = `${w} × ${h} px`;
      document.getElementById('info-cm').textContent = `${targetWidthCm} × ${targetHeightCm} cm`;
      
      const dpiBadge = document.getElementById('info-dpi');
      const dpiAlert = document.getElementById('dpi-alert');
      dpiBadge.textContent = `${effectiveDPI} DPI`;
      dpiAlert.classList.remove('hidden');

      if (effectiveDPI >= 250) {
        dpiBadge.className = 'font-mono font-bold px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-400';
        dpiAlert.className = 'p-2.5 rounded-lg text-[11px] leading-relaxed border bg-emerald-950/40 border-emerald-800/60 text-emerald-300';
        dpiAlert.innerHTML = '<i class="fa-solid fa-circle-check mr-1"></i> <strong>Kualitas HD Optimal!</strong> Resolusi sangat tajam untuk dicetak pada ukuran ini.';
      } else if (effectiveDPI >= 150) {
        dpiBadge.className = 'font-mono font-bold px-2 py-0.5 rounded bg-amber-500/20 text-amber-400';
        dpiAlert.className = 'p-2.5 rounded-lg text-[11px] leading-relaxed border bg-amber-950/40 border-amber-800/60 text-amber-300';
        dpiAlert.innerHTML = '<i class="fa-solid fa-triangle-exclamation mr-1"></i> <strong>Cukup Baik.</strong> Pilih <strong>Auto 300 DPI</strong> atau <strong>2x HD Upscale</strong> di panel kiri agar makin tajam.';
      } else {
        dpiBadge.className = 'font-mono font-bold px-2 py-0.5 rounded bg-rose-500/20 text-rose-400';
        dpiAlert.className = 'p-2.5 rounded-lg text-[11px] leading-relaxed border bg-rose-950/40 border-rose-800/60 text-rose-300';
        dpiAlert.innerHTML = '<i class="fa-solid fa-circle-xmark mr-1"></i> <strong>Resolusi Rendah!</strong> Aktifkan <strong>Auto 300 DPI</strong> atau gunakan <strong>Vector SVG</strong>.';
      }
    }

    function processImage() {
      if (!originalImage) return;
      const { w, h } = getScaledDimensions();
      canvas.width = w;
      canvas.height = h;

      ctx.clearRect(0, 0, w, h);
      ctx.imageSmoothingEnabled = true;
      ctx.imageSmoothingQuality = 'high';
      ctx.drawImage(originalImage, 0, 0, w, h);

      let imgData = ctx.getImageData(0, 0, w, h);
      let data = imgData.data;

      // 1. Cek Transparansi Awal & Terapkan Knockout jika dipilih
      const knockout = document.getElementById('ctrl-knockout').value;
      const tolerance = parseInt(document.getElementById('ctrl-tolerance').value);
      const contrast = parseInt(document.getElementById('ctrl-contrast').value);
      const saturation = parseInt(document.getElementById('ctrl-saturation').value);

      const contrastFactor = (259 * (contrast + 255)) / (255 * (259 - contrast));
      const satFactor = 1 + (saturation / 100);
      let hasTransparentPixels = false;

      for (let i = 0; i < data.length; i += 4) {
        let r = data[i];
        let g = data[i + 1];
        let b = data[i + 2];
        let a = data[i + 3];

        // Knockout Background
        if (knockout === 'black') {
          const brightness = (r + g + b) / 3;
          if (brightness < tolerance) {
            a = Math.max(0, (brightness / tolerance) * 255 - 50);
          }
        } else if (knockout === 'white') {
          const distFromWhite = ((255 - r) + (255 - g) + (255 - b)) / 3;
          if (distFromWhite < tolerance) {
            a = Math.max(0, (distFromWhite / tolerance) * 255 - 50);
          }
        }

        if (a < 250) hasTransparentPixels = true;

        // Contrast
        if (contrast !== 0) {
          r = contrastFactor * (r - 128) + 128;
          g = contrastFactor * (g - 128) + 128;
          b = contrastFactor * (b - 128) + 128;
        }

        // Saturation
        if (saturation !== 0) {
          const gray = 0.2989 * r + 0.5870 * g + 0.1140 * b;
          r = gray + satFactor * (r - gray);
          g = gray + satFactor * (g - gray);
          b = gray + satFactor * (b - gray);
        }

        data[i] = Math.min(255, Math.max(0, r));
        data[i + 1] = Math.min(255, Math.max(0, g));
        data[i + 2] = Math.min(255, Math.max(0, b));
        data[i + 3] = Math.min(255, Math.max(0, a));
      }

      // Update info transparansi
      const alphaInfo = document.getElementById('info-alpha');
      if (hasTransparentPixels) {
        alphaInfo.textContent = 'Transparan (Siap DTF)';
        alphaInfo.className = 'font-medium text-emerald-400';
      } else {
        alphaInfo.textContent = 'Solid / Tanpa Alpha';
        alphaInfo.className = 'font-medium text-amber-400';
      }

      // 2. Sharpening (Convolution Kernel)
      const sharpenAmount = parseInt(document.getElementById('ctrl-sharpen').value) / 100;
      if (sharpenAmount > 0) {
        imgData = applySharpen(imgData, w, h, sharpenAmount);
      }

      ctx.putImageData(imgData, 0, 0);

      // 3. Jika Mode Halftone Aktif
      if (currentMode === 'halftone') {
        renderHalftone(imgData, w, h);
      }

      // Estimasi ukuran file
      const approxBytes = Math.round((w * h * 4) * 0.25);
      document.getElementById('info-size').textContent = (approxBytes / (1024 * 1024)).toFixed(2) + ' MB';
    }

    function applySharpen(imgData, w, h, amount) {
      const src = imgData.data;
      const output = ctx.createImageData(w, h);
      const dst = output.data;
      const mix = amount * 0.8;

      for (let y = 1; y < h - 1; y++) {
        for (let x = 1; x < w - 1; x++) {
          const idx = (y * w + x) * 4;
          for (let c = 0; c < 3; c++) {
            const center = src[idx + c] * 5;
            const neighbors = 
              src[((y - 1) * w + x) * 4 + c] +
              src[((y + 1) * w + x) * 4 + c] +
              src[(y * w + (x - 1)) * 4 + c] +
              src[(y * w + (x + 1)) * 4 + c];
            const sharpened = center - neighbors;
            dst[idx + c] = Math.min(255, Math.max(0, src[idx + c] * (1 - mix) + sharpened * mix));
          }
          dst[idx + 3] = src[idx + 3];
        }
      }
      return output;
    }

    /**
     * Engine Halftone DTF berdasarkan LPI (Lines Per Inch) & Target Ukuran Fisik
     */
    function renderHalftone(imgData, w, h) {
      const lpi = parseInt(document.getElementById('ctrl-lpi').value);
      const angleDeg = parseInt(document.getElementById('ctrl-angle').value);
      const dotShape = document.getElementById('ctrl-dotshape').value;
      const colorMode = document.getElementById('ctrl-halftone-color').value;
      const targetWidthCm = parseFloat(document.getElementById('targetWidthCm').value) || 28;

      // Hitung jarak antar titik (cell size dalam piksel) berdasarkan LPI fisik
      const targetWidthInch = targetWidthCm / 2.54;
      const totalLinesAcrossWidth = lpi * targetWidthInch;
      const step = Math.max(3, w / totalLinesAcrossWidth);

      const data = imgData.data;
      ctx.clearRect(0, 0, w, h);

      const angleRad = (angleDeg * Math.PI) / 180;
      const cos = Math.cos(angleRad);
      const sin = Math.sin(angleRad);

      // Buat grid rotasi agar mencakup seluruh kanvas
      const diag = Math.sqrt(w * w + h * h);
      const cx = w / 2;
      const cy = h / 2;

      for (let gy = -diag / 2; gy < diag / 2; gy += step) {
        for (let gx = -diag / 2; gx < diag / 2; gx += step) {
          // Rotasi koordinat kembali ke ruang kanvas
          const px = Math.round(cx + (gx * cos - gy * sin));
          const py = Math.round(cy + (gx * sin + gy * cos));

          if (px >= 0 && px < w && py >= 0 && py < h) {
            const idx = (py * w + px) * 4;
            const r = data[idx];
            const g = data[idx + 1];
            const b = data[idx + 2];
            const a = data[idx + 3];

            if (a < 30) continue; // Abaikan area transparan

            // Hitung intensitas / ukuran titik berdasarkan alpha & kecerahan
            const alphaNorm = a / 255;
            const luminance = (0.299 * r + 0.587 * g + 0.114 * b) / 255;
            
            // Untuk DTF, titik terbentuk dari opasitas & kepadatan warna
            const radius = (step * 0.52) * alphaNorm * (colorMode === 'mono' ? (1 - luminance * 0.85) : 1);

            if (radius > 0.4) {
              ctx.fillStyle = colorMode === 'mono' ? '#ffffff' : `rgb(${r},${g},${b})`;
              ctx.beginPath();
              
              if (dotShape === 'circle') {
                ctx.arc(px, py, radius, 0, Math.PI * 2);
                ctx.fill();
              } else if (dotShape === 'square') {
                ctx.save();
                ctx.translate(px, py);
                ctx.rotate(angleRad);
                ctx.fillRect(-radius, -radius, radius * 2, radius * 2);
                ctx.restore();
              } else if (dotShape === 'line') {
                ctx.save();
                ctx.translate(px, py);
                ctx.rotate(angleRad);
                ctx.fillRect(-step / 2, -radius * 0.7, step, radius * 1.4);
                ctx.restore();
              }
            }
          }
        }
      }
    }

    /**
     * Engine Konversi Gambar ke Vector SVG (Color Quantization + Run-Length Path Tracing)
     */
    function generateVectorPreview() {
      if (!originalImage) return;
      showToast('Sedang memproses vektorisasi SVG...');

      const numColors = parseInt(document.getElementById('ctrl-vec-colors').value);
      const detailLevel = parseInt(document.getElementById('ctrl-vec-detail').value);
      
      // Skalakan resolusi sampling sesuai tingkat detail agar SVG ringan & mulus
      const maxDim = detailLevel * 120;
      const scale = Math.min(1, maxDim / Math.max(originalImage.width, originalImage.height));
      const sw = Math.round(originalImage.width * scale);
      const sh = Math.round(originalImage.height * scale);

      const tempCanvas = document.createElement('canvas');
      tempCanvas.width = sw;
      tempCanvas.height = sh;
      const tCtx = tempCanvas.getContext('2d');
      tCtx.drawImage(originalImage, 0, 0, sw, sh);

      const imgData = tCtx.getImageData(0, 0, sw, sh).data;
      const stepFactor = Math.max(1, Math.floor(256 / Math.cbrt(numColors)));

      // Kelompokkan path berdasarkan warna terkuantisasi
      const colorPaths = {};

      for (let y = 0; y < sh; y++) {
        let runColor = null;
        let runStart = 0;

        for (let x = 0; x <= sw; x++) {
          let hex = null;
          if (x < sw) {
            const idx = (y * sw + x) * 4;
            const a = imgData[idx + 3];
            if (a > 128) {
              const r = Math.min(255, Math.round(imgData[idx] / stepFactor) * stepFactor);
              const g = Math.min(255, Math.round(imgData[idx + 1] / stepFactor) * stepFactor);
              const b = Math.min(255, Math.round(imgData[idx + 2] / stepFactor) * stepFactor);
              hex = `rgb(${r},${g},${b})`;
            }
          }

          if (hex !== runColor) {
            if (runColor !== null) {
              if (!colorPaths[runColor]) colorPaths[runColor] = [];
              const len = x - runStart;
              colorPaths[runColor].push(`M${runStart} ${y}h${len}v1.05H${runStart}z`);
            }
            runColor = hex;
            runStart = x;
          }
        }
      }

      let pathsMarkup = '';
      for (const [color, dList] of Object.entries(colorPaths)) {
        pathsMarkup += `<path fill="${color}" d="${dList.join('')}" />\n`;
      }

      currentSVGString = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 ${sw} ${sh}" width="${originalImage.width}" height="${originalImage.height}" shape-rendering="crispEdges">\n${pathsMarkup}</svg>`;

      const container = document.getElementById('svgPreviewContainer');
      container.innerHTML = currentSVGString;
      showToast('Konversi Vector SVG selesai!');
    }

    function showOriginalTemp(showOriginal) {
      if (!originalImage || currentMode === 'vector') return;
      if (showOriginal) {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        ctx.drawImage(originalImage, 0, 0);
      } else {
        processImage();
      }
    }

    function setCanvasBg(bg) {
      const vp = document.getElementById('canvasViewport');
      if (bg === 'checkerboard') {
        vp.style.backgroundColor = '';
        vp.classList.add('checkerboard');
      } else {
        vp.classList.remove('checkerboard');
        vp.style.backgroundColor = bg;
      }
    }

    function adjustZoom(delta) {
      zoomScale = Math.max(0.1, Math.min(3, zoomScale + delta));
      applyZoom();
    }

    function applyZoom() {
      document.getElementById('zoomLevel').textContent = Math.round(zoomScale * 100) + '%';
      document.getElementById('previewWrapper').style.transform = `scale(${zoomScale})`;
    }

    function resetAllSettings() {
      document.getElementById('ctrl-upscale').value = '1';
      document.getElementById('ctrl-sharpen').value = 0;
      document.getElementById('ctrl-contrast').value = 0;
      document.getElementById('ctrl-saturation').value = 0;
      document.getElementById('ctrl-knockout').value = 'none';
      document.getElementById('knockout-tolerance-box').classList.add('hidden');
      document.getElementById('ctrl-lpi').value = 45;
      document.getElementById('ctrl-angle').value = 45;
      updateControlLabels();
      if (originalImage) {
        updatePreFlightInfo();
        if (currentMode === 'vector') generateVectorPreview();
        else processImage();
      }
      showToast('Semua pengaturan direset.');
    }

    /**
     * Menyisipkan chunk pHYs 300 DPI asli ke dalam binary file PNG
     * agar software RIP DTF / CorelDRAW / Photoshop otomatis membaca 300 DPI.
     */
    function injectPng300Dpi(dataUrl) {
      const base64 = dataUrl.split(',')[1];
      const binaryStr = atob(base64);
      const len = binaryStr.length;
      const bytes = new Uint8Array(len);
      for (let i = 0; i < len; i++) bytes[i] = binaryStr.charCodeAt(i);

      // 300 DPI = 11811 pixels per meter (0x00002E23)
      const physChunk = new Uint8Array([
        0, 0, 0, 9, // Length: 9 bytes
        112, 72, 89, 115, // "pHYs"
        0, 0, 46, 35, // X pixels per unit: 11811
        0, 0, 46, 35, // Y pixels per unit: 11811
        1, // Unit: meter
        0, 154, 156, 24 // CRC32 checksum untuk pHYs 11811x11811
      ]);

      // Sisipkan setelah chunk IHDR (byte ke-33 pada standar PNG)
      const result = new Uint8Array(bytes.length + physChunk.length);
      result.set(bytes.subarray(0, 33), 0);
      result.set(physChunk, 33);
      result.set(bytes.subarray(33), 33 + physChunk.length);

      return new Blob([result], { type: 'image/png' });
    }

    function downloadPNG() {
      if (!originalImage) return;
      if (currentMode === 'vector') {
        showToast('Beralih ke mode Enhance/Halftone untuk mengunduh PNG, atau gunakan Ekspor SVG.', true);
        return;
      }
      const rawDataUrl = canvas.toDataURL('image/png', 1.0);
      const hdBlob = injectPng300Dpi(rawDataUrl);
      const url = URL.createObjectURL(hdBlob);
      
      const link = document.createElement('a');
      link.download = `GA-DTF-PRO-HD300DPI-${currentMode}-${Date.now()}.png`;
      link.href = url;
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      URL.revokeObjectURL(url);
      showToast('File PNG HD (300 DPI) berhasil diunduh!');
    }
      showToast('Semua pengaturan direset.');
    }

    function downloadPNG() {
      if (!originalImage) return;
      if (currentMode === 'vector') {
        showToast('Beralih ke mode Enhance/Halftone untuk mengunduh PNG, atau gunakan Ekspor SVG.', true);
        return;
      }
      const link = document.createElement('a');
      link.download = `GA-DTF-PRO-${currentMode}-${Date.now()}.png`;
      link.href = canvas.toDataURL('image/png');
      link.click();
      showToast('File PNG siap cetak berhasil diunduh!');
    }

    function downloadSVG() {
      if (!originalImage) return;
      if (!currentSVGString) generateVectorPreview();
      
      const blob = new Blob([currentSVGString], { type: 'image/svg+xml;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const link = document.createElement('a');
      link.download = `GA-DTF-PRO-VECTOR-${Date.now()}.svg`;
      link.href = url;
      link.click();
      URL.revokeObjectURL(url);
      showToast('File Vector SVG berhasil diekspor!');
    }

    function saveToDrive() {
      if (!originalImage) return;
      showToast('Menyimpan ke Google Drive...');

      let dataToSend, fileName, mimeType;
      if (currentMode === 'vector') {
        if (!currentSVGString) generateVectorPreview();
        dataToSend = btoa(unescape(encodeURIComponent(currentSVGString)));
        fileName = `GA_DTF_PRO_${Date.now()}.svg`;
        mimeType = 'image/svg+xml';
      } else {
        dataToSend = canvas.toDataURL('image/png');
        fileName = `GA_DTF_PRO_${currentMode}_${Date.now()}.png`;
        mimeType = 'image/png';
      }

      if (typeof google !== 'undefined' && google.script && google.script.run) {
        google.script.run
          .withSuccessHandler((res) => {
            if (res.success) {
              showToast(`Tersimpan di folder Drive: ${res.folder}`);
            } else {
              showToast('Gagal menyimpan: ' + res.error, true);
            }
          })
          .withFailureHandler((err) => {
            showToast('Error koneksi server: ' + err, true);
          })
          .saveToGoogleDrive(dataToSend, fileName, mimeType);
      } else {
        showToast('Fitur Google Drive aktif saat dijalankan melalui Web App Apps Script.', true);
      }
    }
  </script>
</body>
</html>
