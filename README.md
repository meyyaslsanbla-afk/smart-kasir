# smart-kasir
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Smart Kasir — Sistem Point of Sale (POS)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;600;700&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
    }
    .font-mono-receipt {
      font-family: 'JetBrains Mono', 'Courier New', monospace;
    }
    @media print {
      body * {
        visibility: hidden !important;
      }
      #print-area, #print-area * {
        visibility: visible !important;
      }
      #print-area {
        position: fixed !important;
        left: 0 !important;
        top: 0 !important;
        width: 100% !important;
        max-width: 100% !important;
        box-shadow: none !important;
        border: none !important;
        margin: 0 !important;
        padding: 16px !important;
      }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen flex flex-col">

  <!-- Toast / Notifikasi -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

  <!-- Navbar Atas -->
  <header class="bg-blue-950 text-white shadow-md sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-amber-400 text-blue-950 flex items-center justify-center font-extrabold text-lg shadow">
          SK
        </div>
        <div>
          <h1 class="text-lg sm:text-xl font-extrabold tracking-tight leading-tight">Smart Kasir</h1>
          <p class="text-xs text-blue-200">Sistem Point of Sale (POS) • Penyimpanan Otomatis Lokal</p>
        </div>
      </div>

      <!-- Navigasi Tab Utama -->
      <nav class="flex items-center bg-blue-900/80 p-1 rounded-xl border border-blue-800">
        <button id="tab-kasir" type="button" onclick="switchTab('kasir')" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold bg-amber-400 text-blue-950 shadow transition cursor-pointer">
          Kasir POS
        </button>
        <button id="tab-produk" type="button" onclick="switchTab('produk')" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold text-blue-100 hover:text-white transition cursor-pointer">
          Produk &amp; Stok
        </button>
        <button id="tab-riwayat" type="button" onclick="switchTab('riwayat')" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold text-blue-100 hover:text-white transition cursor-pointer">
          Riwayat &amp; Laporan
        </button>
      </nav>

      <!-- Tombol Reset Data Demo -->
      <button type="button" onclick="openResetModal()" class="px-3 py-2 rounded-xl bg-red-600 hover:bg-red-700 text-white text-xs font-bold flex items-center gap-1.5 shadow transition cursor-pointer">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
        </svg>
        <span>Reset Demo</span>
      </button>
    </div>
  </header>

  <!-- Konten Utama -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6">

    <!-- ==================== TAB 1: KASIR POS ==================== -->
    <section id="view-kasir" class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
      <!-- Kolom Katalog Produk -->
      <div class="lg:col-span-7 xl:col-span-8 space-y-4">
        <!-- Banner Stok Menipis -->
        <div id="low-stock-banner" class="hidden bg-amber-50 border border-amber-300 text-amber-950 rounded-2xl p-3.5 flex items-center justify-between gap-3 shadow-sm">
          <div class="flex items-center gap-2.5 text-xs sm:text-sm">
            <span class="w-7 h-7 rounded-lg bg-amber-400 text-blue-950 flex items-center justify-center font-extrabold shrink-0">!</span>
            <span id="low-stock-text" class="font-semibold">Ada produk dengan stok menipis.</span>
          </div>
          <button type="button" onclick="filterLowStockQuick()" class="text-xs font-extrabold underline text-blue-900 hover:text-blue-700 shrink-0 cursor-pointer">
            Tampilkan Stok Rendah
          </button>
        </div>

        <!-- Bar Pencarian & Filter Kategori -->
        <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm space-y-3">
          <div class="flex flex-col sm:flex-row gap-3">
            <div class="relative flex-1">
              <input id="search-input" type="text" oninput="renderCatalog()" placeholder="Cari nama produk atau SKU..." class="w-full pl-10 pr-4 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-blue-600 text-sm" />
              <svg class="w-4 h-4 text-slate-400 absolute left-3.5 top-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 104.5 4.5a7.5 7.5 0 0012.15 12.15z" />
              </svg>
            </div>
            <select id="stock-filter" onchange="renderCatalog()" class="px-3.5 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-blue-600 text-sm bg-white">
              <option value="all">Semua Stok</option>
              <option value="available">Tersedia (&gt; 0)</option>
              <option value="low">Stok Menipis (&le; 5)</option>
              <option value="out">Stok Habis (0)</option>
            </select>
          </div>
          <div id="category-chips" class="flex flex-wrap gap-2"></div>
        </div>

        <!-- Grid Produk -->
        <div id="product-grid" class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-3 gap-4"></div>
      </div>

      <!-- Kolom Keranjang & Pembayaran -->
      <div class="lg:col-span-5 xl:col-span-4 bg-white rounded-2xl border border-slate-200 shadow-sm p-4 sm:p-5 space-y-4 lg:sticky lg:top-20">
        <div class="flex items-center justify-between border-b border-slate-100 pb-3">
          <div class="flex items-center gap-2">
            <h2 class="text-base font-bold text-slate-900">Keranjang Belanja</h2>
            <span id="cart-count-badge" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-blue-100 text-blue-900">0 item</span>
          </div>
          <button type="button" onclick="clearCart()" class="text-xs font-bold text-red-600 hover:text-red-700 cursor-pointer">
            Kosongkan
          </button>
        </div>

        <!-- Daftar Item Keranjang -->
        <div id="cart-items" class="max-h-60 overflow-y-auto space-y-2.5 pr-1">
          <div class="text-center py-8 text-slate-400 text-sm">
            Keranjang masih kosong. Klik produk untuk menambahkan ke transaksi.
          </div>
        </div>

        <!-- Diskon & Pajak Opsional -->
        <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 space-y-3">
          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label for="discount-type" class="block text-xs font-semibold text-slate-600 mb-1">Tipe Diskon</label>
              <select id="discount-type" onchange="updateCartSummary()" class="w-full px-2.5 py-2 rounded-lg border border-slate-300 bg-white text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-blue-600">
                <option value="nominal">Nominal (Rp)</option>
                <option value="percent">Persentase (%)</option>
              </select>
            </div>
            <div>
              <label for="discount-value" class="block text-xs font-semibold text-slate-600 mb-1">Nilai Diskon</label>
              <input id="discount-value" type="number" min="0" step="100" value="0" oninput="updateCartSummary()" class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-xs font-bold focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
          </div>

          <div class="grid grid-cols-2 gap-2.5 items-end">
            <div class="flex items-center gap-2 bg-white px-3 py-2 rounded-lg border border-slate-300">
              <input id="tax-enabled" type="checkbox" onchange="updateCartSummary()" class="w-4 h-4 accent-blue-900 rounded cursor-pointer" />
              <label for="tax-enabled" class="text-xs font-semibold text-slate-700 cursor-pointer">Aktifkan PPN</label>
            </div>
            <div>
              <label for="tax-rate" class="block text-xs font-semibold text-slate-600 mb-1">Tarif PPN (%)</label>
              <input id="tax-rate" type="number" min="0" max="100" step="0.5" value="11" oninput="updateCartSummary()" class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-xs font-bold focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
          </div>

          <div class="space-y-1.5 text-sm pt-2 border-t border-slate-200">
            <div class="flex justify-between text-slate-600">
              <span>Subtotal</span>
              <span id="summary-subtotal" class="font-semibold">Rp 0</span>
            </div>
            <div class="flex justify-between text-emerald-700">
              <span>Diskon</span>
              <span id="summary-discount" class="font-semibold">- Rp 0</span>
            </div>
            <div class="flex justify-between text-slate-600">
              <span>Pajak / PPN</span>
              <span id="summary-tax" class="font-semibold">Rp 0</span>
            </div>
            <div class="flex justify-between text-base font-extrabold text-blue-950 pt-2 border-t border-slate-200">
              <span>Total Tagihan</span>
              <span id="summary-total">Rp 0</span>
            </div>
          </div>
        </div>

        <!-- Metode Pembayaran & Kembalian -->
        <div class="space-y-3">
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5">Metode Pembayaran</label>
            <div class="grid grid-cols-3 gap-2">
              <button type="button" id="pay-Tunai" onclick="setPaymentMethod('Tunai')" class="py-2 px-2 rounded-xl border-2 border-blue-950 bg-blue-950 text-white text-xs font-bold transition cursor-pointer">
                Tunai
              </button>
              <button type="button" id="pay-QRIS" onclick="setPaymentMethod('QRIS')" class="py-2 px-2 rounded-xl border border-slate-300 bg-white text-slate-700 hover:bg-slate-50 text-xs font-bold transition cursor-pointer">
                QRIS
              </button>
              <button type="button" id="pay-Transfer/E-Wallet" onclick="setPaymentMethod('Transfer/E-Wallet')" class="py-2 px-2 rounded-xl border border-slate-300 bg-white text-slate-700 hover:bg-slate-50 text-xs font-bold transition cursor-pointer">
                Transfer/E-Wallet
              </button>
            </div>
          </div>

          <div id="cash-section" class="space-y-2">
            <label for="cash-received" class="block text-xs font-semibold text-slate-600">Nominal Uang Tunai Diterima (Rp)</label>
            <input id="cash-received" type="number" min="0" step="500" placeholder="Masukkan nominal uang tunai..." oninput="updateCartSummary()" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-blue-600" />
            <div class="flex flex-wrap gap-1.5">
              <button type="button" onclick="setExactCash()" class="px-2.5 py-1 rounded-lg bg-amber-100 hover:bg-amber-200 text-amber-950 text-xs font-bold cursor-pointer">Uang Pas</button>
              <button type="button" onclick="addQuickCash(10000)" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-semibold cursor-pointer">+ Rp 10.000</button>
              <button type="button" onclick="addQuickCash(20000)" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-semibold cursor-pointer">+ Rp 20.000</button>
              <button type="button" onclick="addQuickCash(50000)" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-semibold cursor-pointer">+ Rp 50.000</button>
              <button type="button" onclick="addQuickCash(100000)" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-semibold cursor-pointer">+ Rp 100.000</button>
            </div>
          </div>

          <div id="non-cash-info" class="hidden bg-blue-50 border border-blue-200 rounded-xl p-3 text-xs text-blue-950 font-medium">
            Pembayaran non-tunai dicatat lunas sesuai <span id="non-cash-amount" class="font-bold">Rp 0</span> tanpa kembalian tunai.
          </div>

          <div class="flex items-center justify-between bg-slate-100 border border-slate-200 rounded-xl px-3.5 py-2.5">
            <span class="text-xs font-bold text-slate-700">Kembalian</span>
            <span id="summary-change" class="text-base font-extrabold text-blue-950">Rp 0</span>
          </div>

          <button id="checkout-btn" type="button" onclick="checkoutTransaction()" disabled class="w-full py-3 rounded-xl bg-blue-900 hover:bg-blue-800 disabled:bg-slate-300 disabled:cursor-not-allowed text-white font-bold text-sm shadow transition cursor-pointer">
            Selesaikan Transaksi &amp; Cetak Struk
          </button>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 2: PRODUK & STOK ==================== -->
    <section id="view-produk" class="hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- Form Tambah / Edit Produk -->
        <div class="lg:col-span-4 bg-white rounded-2xl border border-slate-200 shadow-sm p-5">
          <div class="flex items-center justify-between mb-4">
            <h2 id="product-form-title" class="text-base font-bold text-slate-900">Tambah Produk Baru</h2>
            <button type="button" id="cancel-edit-product" onclick="resetProductForm()" class="hidden text-xs font-bold text-slate-500 hover:text-slate-800 cursor-pointer">
              Batal
            </button>
          </div>

          <form id="product-form" onsubmit="handleSaveProduct(event)" class="space-y-3.5">
            <input type="hidden" id="prod-id" />
            <div>
              <label for="prod-sku" class="block text-xs font-semibold text-slate-600 mb-1">Kode SKU</label>
              <input id="prod-sku" type="text" required placeholder="Contoh: MIN-003" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
            <div>
              <label for="prod-name" class="block text-xs font-semibold text-slate-600 mb-1">Nama Produk</label>
              <input id="prod-name" type="text" required placeholder="Contoh: Teh Tarik Hangat" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
            <div>
              <label for="prod-category" class="block text-xs font-semibold text-slate-600 mb-1">Kategori</label>
              <select id="prod-category" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-blue-600">
                <option value="Kopi & Minuman">Kopi &amp; Minuman</option>
                <option value="Makanan & Snack">Makanan &amp; Snack</option>
                <option value="Kebutuhan Harian">Kebutuhan Harian</option>
              </select>
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label for="prod-cost" class="block text-xs font-semibold text-slate-600 mb-1">Harga Modal (Rp)</label>
                <input id="prod-cost" type="number" min="0" step="100" required value="0" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
              </div>
              <div>
                <label for="prod-price" class="block text-xs font-semibold text-slate-600 mb-1">Harga Jual (Rp)</label>
                <input id="prod-price" type="number" min="100" step="100" required placeholder="12000" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
              </div>
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label for="prod-stock" class="block text-xs font-semibold text-slate-600 mb-1">Stok</label>
                <input id="prod-stock" type="number" min="0" step="1" required value="15" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
              </div>
              <div>
                <label for="prod-emoji" class="block text-xs font-semibold text-slate-600 mb-1">Ikon / Emoji</label>
                <input id="prod-emoji" type="text" maxlength="4" value="🧋" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
              </div>
            </div>
            <button type="submit" class="w-full py-2.5 rounded-xl bg-blue-900 hover:bg-blue-800 text-white font-bold text-sm shadow transition cursor-pointer">
              Simpan Produk
            </button>
          </form>
        </div>

        <!-- Tabel Manajemen Produk & Restok Cepat -->
        <div class="lg:col-span-8 bg-white rounded-2xl border border-slate-200 shadow-sm p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h2 class="text-base font-bold text-slate-900">Manajemen Produk &amp; Stok</h2>
              <p class="text-xs text-slate-500">Gunakan tombol restok cepat (+5 / +10) atau edit harga dan stok kapan saja.</p>
            </div>
            <span class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-amber-50 text-amber-900 border border-amber-200">
              Stok menipis: &le; 5
            </span>
          </div>

          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-sm">
              <thead>
                <tr class="border-b border-slate-200 text-xs uppercase text-slate-500 bg-slate-50">
                  <th class="py-2.5 px-3 rounded-tl-lg">Produk</th>
                  <th class="py-2.5 px-3">Kategori</th>
                  <th class="py-2.5 px-3">Modal / Jual</th>
                  <th class="py-2.5 px-3">Stok</th>
                  <th class="py-2.5 px-3">Restok Cepat</th>
                  <th class="py-2.5 px-3 rounded-tr-lg text-right">Aksi</th>
                </tr>
              </thead>
              <tbody id="product-manage-body" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 3: RIWAYAT & LAPORAN ==================== -->
    <section id="view-riwayat" class="hidden space-y-6">
      <!-- Kartu Ringkasan Omzet, Laba Kotor & Jumlah Transaksi -->
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5">
          <p class="text-xs font-bold text-slate-500 uppercase">Total Omzet</p>
          <p id="report-omzet" class="text-2xl font-extrabold text-blue-950 mt-1">Rp 0</p>
          <p class="text-xs text-slate-400 mt-1">Akumulasi sesuai filter aktif</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5">
          <p class="text-xs font-bold text-slate-500 uppercase">Estimasi Laba Kotor</p>
          <p id="report-profit" class="text-2xl font-extrabold text-emerald-700 mt-1">Rp 0</p>
          <p class="text-xs text-slate-400 mt-1">(Harga jual - modal) &times; qty terjual</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5">
          <p class="text-xs font-bold text-slate-500 uppercase">Jumlah Transaksi</p>
          <p id="report-count" class="text-2xl font-extrabold text-slate-900 mt-1">0</p>
          <p class="text-xs text-slate-400 mt-1">Total faktur tercatat</p>
        </div>
      </div>

      <!-- Filter Tanggal, Metode & Ekspor/Impor JSON -->
      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 flex-1 min-w-[260px]">
            <div>
              <label for="filter-start-date" class="block text-xs font-semibold text-slate-600 mb-1">Dari Tanggal</label>
              <input id="filter-start-date" type="date" onchange="renderHistoryReport()" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
            <div>
              <label for="filter-end-date" class="block text-xs font-semibold text-slate-600 mb-1">Sampai Tanggal</label>
              <input id="filter-end-date" type="date" onchange="renderHistoryReport()" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
            <div>
              <label for="filter-payment-method" class="block text-xs font-semibold text-slate-600 mb-1">Metode Pembayaran</label>
              <select id="filter-payment-method" onchange="renderHistoryReport()" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-blue-600">
                <option value="Semua">Semua Metode</option>
                <option value="Tunai">Tunai</option>
                <option value="QRIS">QRIS</option>
                <option value="Transfer/E-Wallet">Transfer/E-Wallet</option>
              </select>
            </div>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <button type="button" onclick="resetHistoryFilters()" class="px-3 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-slate-700 text-xs font-bold cursor-pointer">
              Reset Filter
            </button>
            <button type="button" onclick="exportBackupJSON()" class="px-3.5 py-2 rounded-xl bg-blue-900 hover:bg-blue-800 text-white text-xs font-bold cursor-pointer">
              Ekspor JSON
            </button>
            <label class="px-3.5 py-2 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white text-xs font-bold cursor-pointer">
              Impor JSON
              <input id="import-json-input" type="file" accept=".json,application/json" onchange="importBackupJSON(event)" class="hidden" />
            </label>
          </div>
        </div>

        <!-- Tabel Riwayat Transaksi -->
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-sm">
            <thead>
              <tr class="border-b border-slate-200 text-xs uppercase text-slate-500 bg-slate-50">
                <th class="py-2.5 px-3 rounded-tl-lg">No. Faktur</th>
                <th class="py-2.5 px-3">Tanggal &amp; Jam</th>
                <th class="py-2.5 px-3">Detail Item</th>
                <th class="py-2.5 px-3">Metode</th>
                <th class="py-2.5 px-3">Total</th>
                <th class="py-2.5 px-3 rounded-tr-lg text-right">Struk</th>
              </tr>
            </thead>
            <tbody id="history-report-body" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== MODAL STRUK / NOTA ==================== -->
  <div id="receipt-modal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl overflow-hidden border border-slate-200">
      <div class="bg-blue-950 text-white px-5 py-3.5 flex items-center justify-between">
        <span class="font-bold text-sm">Struk / Nota Transaksi</span>
        <button type="button" onclick="closeReceiptModal()" class="text-blue-200 hover:text-white text-xl font-bold leading-none cursor-pointer">&times;</button>
      </div>

      <div id="print-area" class="p-5 bg-white font-mono-receipt text-xs text-slate-800 space-y-3">
        <div class="text-center border-b border-dashed border-slate-300 pb-3">
          <p class="font-extrabold text-sm text-slate-950">SMART KASIR</p>
          <p class="text-[11px] text-slate-500">Jl. Brigjen H. Hasan Basry, Banjarmasin</p>
          <p id="rc-invoice" class="text-[11px] font-bold mt-1.5"></p>
          <p id="rc-date" class="text-[11px] text-slate-500"></p>
        </div>

        <div id="rc-items" class="space-y-1.5 border-b border-dashed border-slate-300 pb-3"></div>

        <div class="space-y-1">
          <div class="flex justify-between">
            <span>Subtotal</span>
            <span id="rc-subtotal"></span>
          </div>
          <div class="flex justify-between">
            <span>Diskon</span>
            <span id="rc-discount"></span>
          </div>
          <div class="flex justify-between">
            <span>Pajak / PPN</span>
            <span id="rc-tax"></span>
          </div>
          <div class="flex justify-between font-bold text-sm text-slate-950 pt-1 border-t border-slate-200">
            <span>TOTAL</span>
            <span id="rc-total"></span>
          </div>
          <div class="flex justify-between pt-1">
            <span>Metode</span>
            <span id="rc-method"></span>
          </div>
          <div class="flex justify-between">
            <span>Bayar</span>
            <span id="rc-paid"></span>
          </div>
          <div class="flex justify-between font-bold">
            <span>Kembali</span>
            <span id="rc-change"></span>
          </div>
        </div>

        <div class="text-center border-t border-dashed border-slate-300 pt-3 text-[11px] text-slate-500">
          Terima kasih telah berbelanja di Smart Kasir!
        </div>
      </div>

      <div class="px-5 py-3.5 bg-slate-50 border-t border-slate-200 flex justify-end gap-2">
        <button type="button" onclick="closeReceiptModal()" class="px-4 py-2 rounded-xl border border-slate-300 bg-white hover:bg-slate-100 text-slate-700 text-xs font-bold cursor-pointer">
          Tutup
        </button>
        <button type="button" onclick="window.print()" class="px-4 py-2 rounded-xl bg-blue-900 hover:bg-blue-800 text-white text-xs font-bold cursor-pointer">
          Cetak Struk
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL KONFIRMASI RESET DEMO ==================== -->
  <div id="reset-modal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-5 shadow-2xl border border-slate-200 space-y-4">
      <h3 class="text-base font-bold text-slate-900">Reset Data Demo?</h3>
      <p class="text-xs sm:text-sm text-slate-600">
        Seluruh data produk, stok, dan riwayat transaksi akan dikembalikan ke data awal demo.
      </p>
      <div class="flex justify-end gap-2 pt-2">
        <button type="button" onclick="closeResetModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-xs font-bold text-slate-700 hover:bg-slate-50 cursor-pointer">
          Batal
        </button>
        <button type="button" onclick="resetDemoData()" class="px-4 py-2 rounded-xl bg-red-600 hover:bg-red-700 text-xs font-bold text-white cursor-pointer">
          Ya, Reset Demo
        </button>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEYS = {
      PRODUCTS: 'smart_kasir_pos_products_v2',
      TRANSACTIONS: 'smart_kasir_pos_transactions_v2'
    };
    const LOW_STOCK_LIMIT = 5;

    const DEFAULT_PRODUCTS = [
      { id: 'prd-1', sku: 'KOP-001', name: 'Es Kopi Susu Gula Aren', category: 'Kopi & Minuman', cost: 9000, price: 18000, stock: 22, emoji: '☕' },
      { id: 'prd-2', sku: 'KOP-002', name: 'Matcha Latte Dingin', category: 'Kopi & Minuman', cost: 11000, price: 22000, stock: 4, emoji: '🍵' },
      { id: 'prd-3', sku: 'MKN-001', name: 'Roti Bakar Cokelat Keju', category: 'Makanan & Snack', cost: 8000, price: 16000, stock: 14, emoji: '🥪' },
      { id: 'prd-4', sku: 'MKN-002', name: 'Kentang Goreng Crispy', category: 'Makanan & Snack', cost: 7000, price: 14000, stock: 3, emoji: '🍟' },
      { id: 'prd-5', sku: 'HAR-001', name: 'Air Mineral Botol 600ml', category: 'Kebutuhan Harian', cost: 2500, price: 4500, stock: 30, emoji: '💧' },
      { id: 'prd-6', sku: 'HAR-002', name: 'Minyak Goreng Pouch 1L', category: 'Kebutuhan Harian', cost: 16000, price: 19500, stock: 12, emoji: '🫙' },
      { id: 'prd-7', sku: 'HAR-003', name: 'Gula Pasir Kemasan 1 kg', category: 'Kebutuhan Harian', cost: 14500, price: 17500, stock: 9, emoji: '🧂' },
      { id: 'prd-8', sku: 'HAR-004', name: 'Sabun Mandi Cair 450ml', category: 'Kebutuhan Harian', cost: 13000, price: 17000, stock: 0, emoji: '🧴' }
    ];

    const todayISO = new Date().toISOString();
    const DEFAULT_TRANSACTIONS = [
      {
        invoice: 'INV-DEMO-001',
        date: todayISO,
        items: [
          { id: 'prd-1', name: 'Es Kopi Susu Gula Aren', cost: 9000, price: 18000, qty: 2 },
          { id: 'prd-3', name: 'Roti Bakar Cokelat Keju', cost: 8000, price: 16000, qty: 1 }
        ],
        subtotal: 52000,
        discount: 2000,
        tax: 0,
        total: 50000,
        paymentMethod: 'Tunai',
        paid: 50000,
        change: 0
      },
      {
        invoice: 'INV-DEMO-002',
        date: todayISO,
        items: [
          { id: 'prd-5', name: 'Air Mineral Botol 600ml', cost: 2500, price: 4500, qty: 3 },
          { id: 'prd-6', name: 'Minyak Goreng Pouch 1L', cost: 16000, price: 19500, qty: 1 }
        ],
        subtotal: 33000,
        discount: 0,
        tax: 0,
        total: 33000,
        paymentMethod: 'QRIS',
        paid: 33000,
        change: 0
      }
    ];

    let products = [];
    let transactions = [];
    let cart = [];
    let activeCategory = 'Semua';
    let activePaymentMethod = 'Tunai';

    function formatRp(num) {
      return 'Rp ' + Math.round(Number(num || 0)).toLocaleString('id-ID');
    }

    function escapeHtml(text) {
      return String(text ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function showToast(msg, type = 'info') {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      const styles = {
        success: 'bg-emerald-700 text-white',
        error: 'bg-red-600 text-white',
        warning: 'bg-amber-400 text-blue-950',
        info: 'bg-blue-950 text-white'
      };
      el.className = `px-4 py-3 rounded-xl shadow-lg text-xs sm:text-sm font-semibold ${styles[type] || styles.info} transition-opacity duration-300`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => {
        el.classList.add('opacity-0');
        setTimeout(() => el.remove(), 300);
      }, 2600);
    }

    function loadData() {
      try {
        const rawP = localStorage.getItem(STORAGE_KEYS.PRODUCTS);
        const rawT = localStorage.getItem(STORAGE_KEYS.TRANSACTIONS);
        products = rawP ? JSON.parse(rawP) : structuredClone(DEFAULT_PRODUCTS);
        transactions = rawT ? JSON.parse(rawT) : structuredClone(DEFAULT_TRANSACTIONS);
        if (!rawP) persistProducts();
        if (!rawT) persistTransactions();
      } catch (e) {
        products = structuredClone(DEFAULT_PRODUCTS);
        transactions = structuredClone(DEFAULT_TRANSACTIONS);
        showToast('Memuat data awal karena penyimpanan lokal belum tersedia.', 'warning');
      }
    }

    function persistProducts() {
      localStorage.setItem(STORAGE_KEYS.PRODUCTS, JSON.stringify(products));
    }

    function persistTransactions() {
      localStorage.setItem(STORAGE_KEYS.TRANSACTIONS, JSON.stringify(transactions));
    }

    function switchTab(tab) {
      ['kasir', 'produk', 'riwayat'].forEach((t) => {
        document.getElementById(`view-${t}`).classList.toggle('hidden', t !== tab);
        const btn = document.getElementById(`tab-${t}`);
        if (t === tab) {
          btn.className = 'px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold bg-amber-400 text-blue-950 shadow transition cursor-pointer';
        } else {
          btn.className = 'px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold text-blue-100 hover:text-white transition cursor-pointer';
        }
      });

      if (tab === 'kasir') {
        renderCategoryChips();
        renderCatalog();
        renderCart();
      } else if (tab === 'produk') {
        renderProductManageTable();
      } else if (tab === 'riwayat') {
        renderHistoryReport();
      }
    }

    function getAllCategories() {
      const set = new Set(['Semua', 'Kopi & Minuman', 'Makanan & Snack', 'Kebutuhan Harian']);
      products.forEach((p) => {
        if (p.category) set.add(p.category);
      });
      return Array.from(set);
    }

    function renderCategoryChips() {
      const cats = getAllCategories();
      document.getElementById('category-chips').innerHTML = cats
        .map((cat) => {
          const isAct = activeCategory === cat;
          const cls = isAct
            ? 'bg-blue-900 text-white border-blue-900'
            : 'bg-slate-100 text-slate-700 border-slate-200 hover:bg-slate-200';
          return `<button type="button" onclick="selectCategory('${cat.replace(/'/g, "\\'")}')" class="px-3 py-1.5 rounded-xl border text-xs font-semibold transition cursor-pointer ${cls}">${escapeHtml(cat)}</button>`;
        })
        .join('');
    }

    function selectCategory(cat) {
      activeCategory = cat;
      renderCategoryChips();
      renderCatalog();
    }

    function filterLowStockQuick() {
      document.getElementById('stock-filter').value = 'low';
      renderCatalog();
    }

    function updateLowStockBanner() {
      const low = products.filter((p) => p.stock > 0 && p.stock <= LOW_STOCK_LIMIT);
      const out = products.filter((p) => p.stock <= 0);
      const banner = document.getElementById('low-stock-banner');
      if (low.length > 0 || out.length > 0) {
        const notes = [];
        if (low.length > 0) notes.push(`${low.length} produk stok menipis (≤ ${LOW_STOCK_LIMIT})`);
        if (out.length > 0) notes.push(`${out.length} produk stok habis`);
        document.getElementById('low-stock-text').textContent = `Perhatian: ${notes.join(' & ')}.`;
        banner.classList.remove('hidden');
      } else {
        banner.classList.add('hidden');
      }
    }

    function renderCatalog() {
      updateLowStockBanner();
      const q = (document.getElementById('search-input').value || '').trim().toLowerCase();
      const stockMode = document.getElementById('stock-filter').value;
      const grid = document.getElementById('product-grid');

      const list = products.filter((p) => {
        const catOk = activeCategory === 'Semua' || p.category === activeCategory;
        const qOk = !q || p.name.toLowerCase().includes(q) || (p.sku && p.sku.toLowerCase().includes(q));
        let sOk = true;
        if (stockMode === 'available') sOk = p.stock > 0;
        else if (stockMode === 'low') sOk = p.stock > 0 && p.stock <= LOW_STOCK_LIMIT;
        else if (stockMode === 'out') sOk = p.stock <= 0;
        return catOk && qOk && sOk;
      });

      if (list.length === 0) {
        grid.innerHTML = `<div class="col-span-full bg-white border border-slate-200 rounded-2xl p-8 text-center text-slate-400 text-sm">Produk tidak ditemukan.</div>`;
        return;
      }

      grid.innerHTML = list
        .map((p) => {
          const isOut = p.stock <= 0;
          const isLow = p.stock > 0 && p.stock <= LOW_STOCK_LIMIT;
          const badge = isOut
            ? `<span class="px-2 py-0.5 rounded-full text-[11px] font-bold bg-red-100 text-red-700">Habis</span>`
            : isLow
            ? `<span class="px-2 py-0.5 rounded-full text-[11px] font-bold bg-amber-100 text-amber-800">Menipis: ${p.stock}</span>`
            : `<span class="px-2 py-0.5 rounded-full text-[11px] font-bold bg-emerald-100 text-emerald-800">Stok: ${p.stock}</span>`;

          return `
            <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-4 flex flex-col justify-between gap-3 hover:border-blue-300 transition">
              <div class="space-y-2">
                <div class="flex items-start justify-between gap-2">
                  <div class="w-11 h-11 rounded-xl bg-slate-100 flex items-center justify-center text-2xl">${escapeHtml(p.emoji || '📦')}</div>
                  ${badge}
                </div>
                <div>
                  <p class="text-[11px] font-semibold text-slate-400">${escapeHtml(p.sku || '-')} • ${escapeHtml(p.category)}</p>
                  <h3 class="font-bold text-slate-900 text-sm leading-snug mt-0.5">${escapeHtml(p.name)}</h3>
                </div>
              </div>
              <div class="flex items-center justify-between pt-2 border-t border-slate-100">
                <span class="font-extrabold text-blue-950 text-sm">${formatRp(p.price)}</span>
                <button type="button" onclick="addToCart('${p.id}')" ${isOut ? 'disabled' : ''} class="px-3 py-1.5 rounded-xl bg-blue-900 hover:bg-blue-800 disabled:bg-slate-200 disabled:text-slate-400 disabled:cursor-not-allowed text-white text-xs font-bold transition cursor-pointer">
                  + Tambah
                </button>
              </div>
            </div>
          `;
        })
        .join('');
    }

    function addToCart(id) {
      const prod = products.find((p) => p.id === id);
      if (!prod) return;
      if (prod.stock <= 0) {
        showToast(`Stok ${prod.name} habis.`, 'error');
        return;
      }
      const existing = cart.find((c) => c.id === id);
      if (existing) {
        if (existing.qty + 1 > prod.stock) {
          showToast(`Maksimal ${prod.stock} unit sesuai stok tersedia.`, 'warning');
          return;
        }
        existing.qty += 1;
      } else {
        cart.push({
          id: prod.id,
          name: prod.name,
          cost: Number(prod.cost || 0),
          price: Number(prod.price || 0),
          qty: 1
        });
      }
      renderCart();
      showToast(`${prod.name} masuk keranjang.`, 'success');
    }

    function changeQty(id, delta) {
      const item = cart.find((c) => c.id === id);
      const prod = products.find((p) => p.id === id);
      if (!item) return;
      const next = item.qty + delta;
      if (next <= 0) {
        cart = cart.filter((c) => c.id !== id);
      } else if (prod && next > prod.stock) {
        showToast(`Stok ${prod.name} hanya ${prod.stock} unit.`, 'warning');
        return;
      } else {
        item.qty = next;
      }
      renderCart();
    }

    function removeFromCart(id) {
      cart = cart.filter((c) => c.id !== id);
      renderCart();
    }

    function clearCart() {
      cart = [];
      document.getElementById('discount-value').value = 0;
      document.getElementById('tax-enabled').checked = false;
      document.getElementById('cash-received').value = '';
      renderCart();
    }

    function setPaymentMethod(method) {
      activePaymentMethod = method;
      ['Tunai', 'QRIS', 'Transfer/E-Wallet'].forEach((m) => {
        const btn = document.getElementById(`pay-${m}`);
        if (m === method) {
          btn.className = 'py-2 px-2 rounded-xl border-2 border-blue-950 bg-blue-950 text-white text-xs font-bold transition cursor-pointer';
        } else {
          btn.className = 'py-2 px-2 rounded-xl border border-slate-300 bg-white text-slate-700 hover:bg-slate-50 text-xs font-bold transition cursor-pointer';
        }
      });

      document.getElementById('cash-section').classList.toggle('hidden', method !== 'Tunai');
      document.getElementById('non-cash-info').classList.toggle('hidden', method === 'Tunai');
      updateCartSummary();
    }

    function calculateBilling() {
      const subtotal = cart.reduce((acc, item) => acc + item.price * item.qty, 0);
      const discType = document.getElementById('discount-type').value;
      const rawDisc = Math.max(0, Number(document.getElementById('discount-value').value || 0));

      let discount = 0;
      if (discType === 'percent') {
        const pct = Math.min(100, rawDisc);
        discount = Math.round(subtotal * (pct / 100));
      } else {
        discount = Math.min(rawDisc, subtotal);
      }

      const afterDisc = Math.max(0, subtotal - discount);
      const taxOn = document.getElementById('tax-enabled').checked;
      const taxPct = Math.max(0, Number(document.getElementById('tax-rate').value || 0));
      const tax = taxOn ? Math.round(afterDisc * (taxPct / 100)) : 0;
      const total = Math.max(0, afterDisc + tax);

      let paid = total;
      let change = 0;
      let ready = cart.length > 0;

      if (activePaymentMethod === 'Tunai') {
        paid = Math.max(0, Number(document.getElementById('cash-received').value || 0));
        change = paid - total;
        ready = cart.length > 0 && paid >= total;
      }

      return { subtotal, discount, tax, total, paid, change, ready };
    }

    function setExactCash() {
      const { total } = calculateBilling();
      document.getElementById('cash-received').value = total;
      updateCartSummary();
    }

    function addQuickCash(amount) {
      const curr = Number(document.getElementById('cash-received').value || 0);
      document.getElementById('cash-received').value = curr + amount;
      updateCartSummary();
    }

    function updateCartSummary() {
      const count = cart.reduce((s, i) => s + i.qty, 0);
      document.getElementById('cart-count-badge').textContent = `${count} item`;

      const { subtotal, discount, tax, total, paid, change, ready } = calculateBilling();
      document.getElementById('summary-subtotal').textContent = formatRp(subtotal);
      document.getElementById('summary-discount').textContent = `- ${formatRp(discount)}`;
      document.getElementById('summary-tax').textContent = formatRp(tax);
      document.getElementById('summary-total').textContent = formatRp(total);
      document.getElementById('non-cash-amount').textContent = formatRp(total);

      const changeEl = document.getElementById('summary-change');
      if (activePaymentMethod === 'Tunai') {
        if (cart.length === 0 && paid === 0) {
          changeEl.textContent = formatRp(0);
          changeEl.className = 'text-base font-extrabold text-blue-950';
        } else if (change < 0) {
          changeEl.textContent = `Kurang ${formatRp(Math.abs(change))}`;
          changeEl.className = 'text-sm font-extrabold text-red-600';
        } else {
          changeEl.textContent = formatRp(change);
          changeEl.className = 'text-base font-extrabold text-emerald-700';
        }
      } else {
        changeEl.textContent = formatRp(0);
        changeEl.className = 'text-base font-extrabold text-blue-950';
      }

      document.getElementById('checkout-btn').disabled = !ready;
    }

    function renderCart() {
      const box = document.getElementById('cart-items');
      if (cart.length === 0) {
        box.innerHTML = `<div class="text-center py-8 text-slate-400 text-sm">Keranjang masih kosong. Klik produk untuk menambahkan ke transaksi.</div>`;
        updateCartSummary();
        return;
      }

      box.innerHTML = cart
        .map(
          (item) => `
          <div class="flex items-center justify-between gap-2 bg-slate-50 border border-slate-200 rounded-xl p-2.5">
            <div class="min-w-0 flex-1">
              <p class="text-xs sm:text-sm font-bold text-slate-900 truncate">${escapeHtml(item.name)}</p>
              <p class="text-xs text-slate-500">${formatRp(item.price)} &times; ${item.qty} = <span class="font-bold text-slate-800">${formatRp(item.price * item.qty)}</span></p>
            </div>
            <div class="flex items-center gap-1 shrink-0">
              <button type="button" onclick="changeQty('${item.id}', -1)" class="w-7 h-7 rounded-lg bg-white border border-slate-300 hover:bg-slate-100 font-bold text-sm cursor-pointer">-</button>
              <span class="w-6 text-center text-xs font-bold">${item.qty}</span>
              <button type="button" onclick="changeQty('${item.id}', 1)" class="w-7 h-7 rounded-lg bg-white border border-slate-300 hover:bg-slate-100 font-bold text-sm cursor-pointer">+</button>
              <button type="button" onclick="removeFromCart('${item.id}')" class="ml-1 w-7 h-7 rounded-lg text-red-600 hover:bg-red-50 font-bold text-sm cursor-pointer" title="Hapus">&times;</button>
            </div>
          </div>
        `
        )
        .join('');

      updateCartSummary();
    }

    function nextInvoiceCode() {
      const now = new Date();
      const stamp = `${now.getFullYear()}${String(now.getMonth() + 1).padStart(2, '0')}${String(now.getDate()).padStart(2, '0')}`;
      const seq = transactions.filter((t) => t.invoice.includes(stamp)).length + 1;
      return `INV-${stamp}-${String(seq).padStart(3, '0')}`;
    }

    function checkoutTransaction() {
      const { subtotal, discount, tax, total, paid, change, ready } = calculateBilling();
      if (!ready) return;

      for (const item of cart) {
        const prod = products.find((p) => p.id === item.id);
        if (!prod || prod.stock < item.qty) {
          showToast(`Stok ${item.name} tidak mencukupi.`, 'error');
          renderCatalog();
          return;
        }
      }

      for (const item of cart) {
        const prod = products.find((p) => p.id === item.id);
        if (prod) prod.stock = Math.max(0, Number(prod.stock) - Number(item.qty));
      }

      const trx = {
        invoice: nextInvoiceCode(),
        date: new Date().toISOString(),
        items: cart.map((c) => ({ ...c })),
        subtotal,
        discount,
        tax,
        total,
        paymentMethod: activePaymentMethod,
        paid: activePaymentMethod === 'Tunai' ? paid : total,
        change: activePaymentMethod === 'Tunai' ? Math.max(0, change) : 0
      };

      transactions.unshift(trx);
      persistProducts();
      persistTransactions();

      clearCart();
      setPaymentMethod('Tunai');
      renderCatalog();
      renderProductManageTable();
      renderHistoryReport();

      showToast(`Transaksi ${trx.invoice} berhasil diproses!`, 'success');
      showReceipt(trx);
    }

    function showReceipt(trx) {
      document.getElementById('rc-invoice').textContent = `No. Faktur: ${trx.invoice}`;
      document.getElementById('rc-date').textContent = new Date(trx.date).toLocaleString('id-ID', {
        day: '2-digit',
        month: 'short',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      });

      document.getElementById('rc-items').innerHTML = trx.items
        .map(
          (i) => `
          <div>
            <div class="font-bold text-slate-900">${escapeHtml(i.name)}</div>
            <div class="flex justify-between text-slate-600">
              <span>${i.qty} x ${formatRp(i.price)}</span>
              <span>${formatRp(i.qty * i.price)}</span>
            </div>
          </div>
        `
        )
        .join('');

      document.getElementById('rc-subtotal').textContent = formatRp(trx.subtotal);
      document.getElementById('rc-discount').textContent = `- ${formatRp(trx.discount)}`;
      document.getElementById('rc-tax').textContent = formatRp(trx.tax);
      document.getElementById('rc-total').textContent = formatRp(trx.total);
      document.getElementById('rc-method').textContent = trx.paymentMethod;
      document.getElementById('rc-paid').textContent = formatRp(trx.paid);
      document.getElementById('rc-change').textContent = formatRp(trx.change);

      document.getElementById('receipt-modal').classList.remove('hidden');
    }

    function closeReceiptModal() {
      document.getElementById('receipt-modal').classList.add('hidden');
    }

    // ==================== PRODUK & STOK ====================
    function renderProductManageTable() {
      const tbody = document.getElementById('product-manage-body');
      if (products.length === 0) {
        tbody.innerHTML = `<tr><td colspan="6" class="py-8 text-center text-slate-400">Belum ada produk. Tambahkan melalui form di samping.</td></tr>`;
        return;
      }

      tbody.innerHTML = products
        .map((p) => {
          const isOut = p.stock <= 0;
          const isLow = p.stock > 0 && p.stock <= LOW_STOCK_LIMIT;
          const sBadge = isOut
            ? `<span class="px-2 py-0.5 rounded-full text-xs font-bold bg-red-100 text-red-700">Habis (0)</span>`
            : isLow
            ? `<span class="px-2 py-0.5 rounded-full text-xs font-bold bg-amber-100 text-amber-800">Menipis (${p.stock})</span>`
            : `<span class="px-2 py-0.5 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800">${p.stock}</span>`;

          return `
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3">
                <div class="flex items-center gap-2.5">
                  <span class="text-xl">${escapeHtml(p.emoji || '📦')}</span>
                  <div>
                    <p class="font-bold text-slate-900">${escapeHtml(p.name)}</p>
                    <p class="text-xs text-slate-400">${escapeHtml(p.sku || '-')}</p>
                  </div>
                </div>
              </td>
              <td class="py-3 px-3 text-xs text-slate-600 font-medium">${escapeHtml(p.category)}</td>
              <td class="py-3 px-3 text-xs">
                <div class="text-slate-400">Modal: ${formatRp(p.cost || 0)}</div>
                <div class="font-bold text-blue-950 text-sm">Jual: ${formatRp(p.price)}</div>
              </td>
              <td class="py-3 px-3">${sBadge}</td>
              <td class="py-3 px-3 space-x-1 whitespace-nowrap">
                <button type="button" onclick="quickRestock('${p.id}', 5)" class="px-2 py-1 rounded-lg bg-emerald-50 hover:bg-emerald-100 text-emerald-800 text-xs font-bold cursor-pointer">+5</button>
                <button type="button" onclick="quickRestock('${p.id}', 10)" class="px-2 py-1 rounded-lg bg-emerald-50 hover:bg-emerald-100 text-emerald-800 text-xs font-bold cursor-pointer">+10</button>
              </td>
              <td class="py-3 px-3 text-right space-x-1 whitespace-nowrap">
                <button type="button" onclick="startEditProduct('${p.id}')" class="px-2.5 py-1 rounded-lg bg-blue-50 hover:bg-blue-100 text-blue-900 text-xs font-bold cursor-pointer">Edit</button>
                <button type="button" onclick="removeProduct('${p.id}')" class="px-2.5 py-1 rounded-lg bg-red-50 hover:bg-red-100 text-red-700 text-xs font-bold cursor-pointer">Hapus</button>
              </td>
            </tr>
          `;
        })
        .join('');
    }

    function quickRestock(id, addQty) {
      const prod = products.find((p) => p.id === id);
      if (!prod) return;
      prod.stock = Number(prod.stock || 0) + addQty;
      persistProducts();
      renderProductManageTable();
      renderCatalog();
      showToast(`Stok ${prod.name} ditambah +${addQty} (total: ${prod.stock}).`, 'success');
    }

    function startEditProduct(id) {
      const prod = products.find((p) => p.id === id);
      if (!prod) return;
      document.getElementById('product-form-title').textContent = 'Edit Produk & Stok';
      document.getElementById('cancel-edit-product').classList.remove('hidden');
      document.getElementById('prod-id').value = prod.id;
      document.getElementById('prod-sku').value = prod.sku || '';
      document.getElementById('prod-name').value = prod.name;
      document.getElementById('prod-category').value = prod.category;
      document.getElementById('prod-cost').value = prod.cost || 0;
      document.getElementById('prod-price').value = prod.price;
      document.getElementById('prod-stock').value = prod.stock;
      document.getElementById('prod-emoji').value = prod.emoji || '📦';
    }

    function resetProductForm() {
      document.getElementById('product-form-title').textContent = 'Tambah Produk Baru';
      document.getElementById('cancel-edit-product').classList.add('hidden');
      document.getElementById('product-form').reset();
      document.getElementById('prod-id').value = '';
      document.getElementById('prod-cost').value = 0;
      document.getElementById('prod-stock').value = 15;
      document.getElementById('prod-emoji').value = '🧋';
    }

    function handleSaveProduct(e) {
      e.preventDefault();
      const id = document.getElementById('prod-id').value.trim();
      const sku = document.getElementById('prod-sku').value.trim();
      const name = document.getElementById('prod-name').value.trim();
      const category = document.getElementById('prod-category').value;
      const cost = Math.max(0, Number(document.getElementById('prod-cost').value || 0));
      const price = Math.max(0, Number(document.getElementById('prod-price').value || 0));
      const stock = Math.max(0, parseInt(document.getElementById('prod-stock').value || '0', 10));
      const emoji = (document.getElementById('prod-emoji').value || '📦').trim();

      if (!name || price <= 0) {
        showToast('Nama produk dan harga jual wajib valid.', 'error');
        return;
      }

      if (id) {
        const idx = products.findIndex((p) => p.id === id);
        if (idx !== -1) {
          products[idx] = { ...products[idx], sku, name, category, cost, price, stock, emoji };
          showToast(`Produk "${name}" diperbarui.`, 'success');
        }
      } else {
        products.unshift({
          id: 'prd-' + Date.now(),
          sku: sku || `SKU-${Math.floor(100 + Math.random() * 900)}`,
          name,
          category,
          cost,
          price,
          stock,
          emoji
        });
        showToast(`Produk "${name}" ditambahkan.`, 'success');
      }

      persistProducts();
      resetProductForm();
      renderProductManageTable();
      renderCategoryChips();
      renderCatalog();
    }

    function removeProduct(id) {
      const prod = products.find((p) => p.id === id);
      if (!prod) return;
      products = products.filter((p) => p.id !== id);
      cart = cart.filter((c) => c.id !== id);
      persistProducts();
      renderProductManageTable();
      renderCatalog();
      renderCart();
      showToast(`Produk "${prod.name}" dihapus.`, 'info');
    }

    // ==================== RIWAYAT, LAPORAN & JSON ====================
    function getFilteredTransactions() {
      const startVal = document.getElementById('filter-start-date').value;
      const endVal = document.getElementById('filter-end-date').value;
      const methodVal = document.getElementById('filter-payment-method').value;

      return transactions.filter((t) => {
        const d = new Date(t.date);
        const localDateStr = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
        if (startVal && localDateStr < startVal) return false;
        if (endVal && localDateStr > endVal) return false;
        if (methodVal !== 'Semua' && t.paymentMethod !== methodVal) return false;
        return true;
      });
    }

    function resetHistoryFilters() {
      document.getElementById('filter-start-date').value = '';
      document.getElementById('filter-end-date').value = '';
      document.getElementById('filter-payment-method').value = 'Semua';
      renderHistoryReport();
    }

    function renderHistoryReport() {
      const filtered = getFilteredTransactions();

      const omzet = filtered.reduce((sum, t) => sum + Number(t.total || 0), 0);
      const grossProfit = filtered.reduce((sum, t) => {
        const itemMargin = (t.items || []).reduce((m, item) => {
          const marginPerUnit = Number(item.price || 0) - Number(item.cost || 0);
          return m + marginPerUnit * Number(item.qty || 0);
        }, 0);
        return sum + (itemMargin - Number(t.discount || 0));
      }, 0);

      document.getElementById('report-omzet').textContent = formatRp(omzet);
      document.getElementById('report-profit').textContent = formatRp(grossProfit);
      document.getElementById('report-count').textContent = String(filtered.length);

      const tbody = document.getElementById('history-report-body');
      if (filtered.length === 0) {
        tbody.innerHTML = `<tr><td colspan="6" class="py-8 text-center text-slate-400">Tidak ada transaksi pada filter ini.</td></tr>`;
        return;
      }

      tbody.innerHTML = filtered
        .map((t) => {
          const itemsDesc = (t.items || []).map((i) => `${escapeHtml(i.name)} (${i.qty}x)`).join(', ');
          const dtText = new Date(t.date).toLocaleString('id-ID', {
            day: '2-digit',
            month: 'short',
            year: 'numeric',
            hour: '2-digit',
            minute: '2-digit'
          });
          return `
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3 font-bold text-slate-900 whitespace-nowrap">${escapeHtml(t.invoice)}</td>
              <td class="py-3 px-3 text-xs text-slate-600 whitespace-nowrap">${dtText}</td>
              <td class="py-3 px-3 text-xs text-slate-700 max-w-xs">${itemsDesc}</td>
              <td class="py-3 px-3 whitespace-nowrap">
                <span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-blue-50 text-blue-900">${escapeHtml(t.paymentMethod)}</span>
              </td>
              <td class="py-3 px-3 font-extrabold text-blue-950 whitespace-nowrap">${formatRp(t.total)}</td>
              <td class="py-3 px-3 text-right whitespace-nowrap">
                <button type="button" onclick="openReceiptByInvoice('${t.invoice.replace(/'/g, "\\'")}')" class="px-3 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold cursor-pointer">
                  Cetak Struk
                </button>
              </td>
            </tr>
          `;
        })
        .join('');
    }

    function openReceiptByInvoice(inv) {
      const trx = transactions.find((t) => t.invoice === inv);
      if (trx) showReceipt(trx);
    }

    function exportBackupJSON() {
      const payload = {
        app: 'Smart Kasir POS',
        exportedAt: new Date().toISOString(),
        products,
        transactions
      };
      const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `smart-kasir-backup-${new Date().toISOString().slice(0, 10)}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('Data berhasil diekspor ke berkas JSON.', 'success');
    }

    function importBackupJSON(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(String(reader.result || ''));
          if (!Array.isArray(parsed.products) || !Array.isArray(parsed.transactions)) {
            showToast('Format JSON tidak sesuai struktur Smart Kasir.', 'error');
            return;
          }
          products = parsed.products;
          transactions = parsed.transactions;
          cart = [];
          persistProducts();
          persistTransactions();
          renderCategoryChips();
          renderCatalog();
          renderCart();
          renderProductManageTable();
          renderHistoryReport();
          showToast('Data JSON berhasil diimpor dan disimpan.', 'success');
        } catch (err) {
          showToast('Gagal membaca berkas JSON.', 'error');
        } finally {
          event.target.value = '';
        }
      };
      reader.readAsText(file);
    }

    // ==================== RESET DATA DEMO ====================
    function openResetModal() {
      document.getElementById('reset-modal').classList.remove('hidden');
    }

    function closeResetModal() {
      document.getElementById('reset-modal').classList.add('hidden');
    }

    function resetDemoData() {
      products = structuredClone(DEFAULT_PRODUCTS);
      transactions = structuredClone(DEFAULT_TRANSACTIONS);
      cart = [];
      persistProducts();
      persistTransactions();
      closeResetModal();
      resetProductForm();
      resetHistoryFilters();
      renderCategoryChips();
      renderCatalog();
      renderCart();
      renderProductManageTable();
      renderHistoryReport();
      showToast('Data demo berhasil direset seperti semula.', 'success');
    }

    // ==================== INIT ====================
    window.addEventListener('DOMContentLoaded', () => {
      loadData();
      renderCategoryChips();
      renderCatalog();
      renderCart();
      renderProductManageTable();
      renderHistoryReport();
    });
  </script>
</body>
</html>
