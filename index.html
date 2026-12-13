<?php
declare(strict_types=1);

require_once __DIR__ . '/config/koneksi.php';

$infoRows = [];
try {
    $stmtInfo = $pdo->prepare(
        "SELECT
            i.id,
            COALESCE(w.nama_wilayah, 'Pusat Kota') AS area,
            i.kategori AS category,
            i.judul AS title,
            i.ringkasan AS summary,
            COALESCE(i.isi_lengkap, i.ringkasan) AS content,
            i.pelapor AS author,
            DATE_FORMAT(i.created_at, '%d %b %Y %H:%i') AS time,
            COALESCE(i.foto_berita, 'foto_berita.jpg') AS foto_berita
         FROM info_daerah i
         LEFT JOIN wilayah w ON w.id = i.wilayah_id
         WHERE i.status = 'tayang'
         ORDER BY i.id DESC"
    );
    $stmtInfo->execute();
    $infoRows = $stmtInfo->fetchAll(PDO::FETCH_ASSOC);
} catch (PDOException $e) {
    error_log('Gagal memuat info_daerah: ' . $e->getMessage());
    $infoRows = [];
}

$serviceRows = [];
try {
    $stmtService = $pdo->prepare(
        "SELECT
            id,
            nama_jasa AS name,
            layanan AS role,
            cakupan_area AS area,
            no_wa AS phone,
            COALESCE(NULLIF(TRIM(badge), ''), 'Siaga Cepat') AS badge,
            COALESCE(NULLIF(TRIM(ikon), ''), 'wrench') AS icon
         FROM direktori_jasa
         WHERE aktif = 1
         ORDER BY id DESC"
    );
    $stmtService->execute();
    $serviceRows = $stmtService->fetchAll(PDO::FETCH_ASSOC);
} catch (PDOException $e) {
    error_log('Gagal memuat direktori_jasa: ' . $e->getMessage());
    $serviceRows = [];
}

$commentRows = [];
try {
    $stmtComments = $pdo->prepare(
        "SELECT
            k.id,
            k.parent_id,
            k.nama_warga AS author,
            COALESCE(w.nama_wilayah, 'Pusat Kota') AS area,
            k.komentar AS text,
            DATE_FORMAT(k.created_at, '%d %b %Y %H:%i') AS time
         FROM kata_warga k
         LEFT JOIN wilayah w ON w.id = k.wilayah_id
         WHERE k.status = 'tayang'
         ORDER BY k.id DESC"
    );
    $stmtComments->execute();
    $allComments = $stmtComments->fetchAll(PDO::FETCH_ASSOC);

    $parents = [];
    $repliesByParent = [];

    foreach ($allComments as $row) {
        $parentId = (int) ($row['parent_id'] ?? 0);
        if ($parentId > 0) {
            $repliesByParent[$parentId][] = [
                'id'     => (int) $row['id'],
                'author' => (string) $row['author'],
                'time'   => (string) $row['time'],
                'text'   => (string) $row['text'],
            ];
        } else {
            $parents[] = [
                'id'      => (int) $row['id'],
                'author'  => (string) $row['author'],
                'area'    => (string) $row['area'],
                'time'    => (string) $row['time'],
                'text'    => (string) $row['text'],
                'replies' => [],
            ];
        }
    }

    foreach ($parents as &$parent) {
        $pid = $parent['id'];
        if (isset($repliesByParent[$pid])) {
            $parent['replies'] = array_reverse($repliesByParent[$pid]);
        }
    }
    unset($parent);

    $commentRows = $parents;
} catch (PDOException $e) {
    error_log('Gagal memuat kata_warga: ' . $e->getMessage());
    $commentRows = [];
}

$headlineDefaults = [
    'badge' => 'Berita Utama • Kota Tasikmalaya',
    'title_top' => 'Kabar Wilayah & Pasar Warga',
    'title_bottom' => 'Kota Tasikmalaya.',
    'summary' => 'Info wilayah terkini, pasar UMKM, dan jasa lokal se-Kota Tasikmalaya (Cihideung, Tawang, Bungursari, Indihiang & sekitarnya) yang langsung nyambung ke WhatsApp.',
    'full_body' => 'Pantau perkembangan kabar lingkungan, agenda warga, promo UMKM lokal, dan layanan jasa terpercaya di seluruh wilayah Kota Tasikmalaya dalam satu ruang informasi yang terhubung langsung ke WhatsApp.',
    'admin_url' => 'admin/login.php',
    'foto_berita' => 'foto_berita.jpg',
];

$headlineData = $headlineDefaults;
$headlineJsonPath = __DIR__ . '/config/headline.json';

if (is_file($headlineJsonPath)) {
    $parsedHeadline = json_decode((string) file_get_contents($headlineJsonPath), true);
    if (is_array($parsedHeadline)) {
        $headlineData = array_merge($headlineDefaults, $parsedHeadline);
    }
}

$headlineBadge = trim((string) ($headlineData['badge'] ?? '')) !== ''
    ? (string) $headlineData['badge']
    : $headlineDefaults['badge'];
$headlineTitleTop = (string) ($headlineData['title_top'] ?? '');
$headlineTitleBottom = (string) ($headlineData['title_bottom'] ?? '');
$headlineSummary = (string) ($headlineData['summary'] ?? '');
$headlineFullBody = (string) ($headlineData['full_body'] ?? '');
$headlineAdminUrl = trim((string) ($headlineData['admin_url'] ?? '')) !== ''
    ? (string) $headlineData['admin_url']
    : $headlineDefaults['admin_url'];

$headlineFotoRaw = trim((string) ($headlineData['foto_berita'] ?? ''));
$headlineFotoFile = $headlineFotoRaw !== '' ? basename($headlineFotoRaw) : 'foto_berita.jpg';
if (!is_file(__DIR__ . '/uploads/berita/' . $headlineFotoFile)) {
    $headlineFotoFile = 'foto_berita.jpg';
}
$headlineFotoSrc = 'uploads/berita/' . rawurlencode($headlineFotoFile);
$headlineFallbackSrc = 'uploads/berita/foto_berita.jpg';

$promoDefaults = [
    'valas' => [
        'sponsor_label' => 'Sponsor Valas',
        'sponsor_name'  => 'PT Valas Tasik Sejahtera',
        'sponsor_addr'  => 'Jl. HZ. Mustofa No. 12, Tasikmalaya',
        'wa_number'     => '6282124708893',
        'wa_text'       => 'Halo, saya ingin menanyakan info kurs dan penempatan sponsor valas di SEKOTAS.',
    ],
    'umroh' => [
        'program_label' => 'PROGRAM',
        'program_value' => 'Reguler 9 Hari',
        'price_label'   => 'MULAI',
        'price_value'   => 'Rp 28 Jutaan',
        'note_text'     => '(contoh estimasi / info mitra)',
        'sponsor_label' => 'Mitra Umroh',
        'sponsor_name'  => 'Slot Mitra Tersedia',
        'sponsor_addr'  => 'Wilayah Kota Tasikmalaya',
        'wa_number'     => '6282124708893',
        'wa_text'       => 'Halo, saya ingin menanyakan paket umroh / kerja sama mitra umroh di SEKOTAS.',
    ],
    'hotel' => [
        'type_label'    => 'TIPE',
        'type_value'    => 'Hotel & Transit',
        'access_label'  => 'AKSES',
        'access_value'  => 'Pusat Kota & Sekitarnya',
        'note_text'     => '(info direktori / mitra)',
        'sponsor_label' => 'Mitra Hotel',
        'sponsor_name'  => 'Slot Mitra Tersedia',
        'sponsor_addr'  => 'Kota Tasikmalaya',
        'wa_number'     => '6282124708893',
        'wa_text'       => 'Halo, saya ingin menanyakan info hotel / penempatan mitra penginapan di SEKOTAS.',
    ],
];

$promoCards = $promoDefaults;
$promoJsonPath = __DIR__ . '/config/hero_promo_cards.json';

if (is_file($promoJsonPath)) {
    $decodedPromo = json_decode((string) file_get_contents($promoJsonPath), true);
    if (is_array($decodedPromo)) {
        foreach (['valas', 'umroh', 'hotel'] as $key) {
            if (!empty($decodedPromo[$key]) && is_array($decodedPromo[$key])) {
                $promoCards[$key] = array_merge($promoDefaults[$key], $decodedPromo[$key]);
            }
        }
    }
}

if (!function_exists('sekotasWaLink')) {
    function sekotasWaLink(string $rawPhone, string $message): string
    {
        $digits = preg_replace('/\D+/', '', $rawPhone) ?? '';
        if ($digits === '') {
            return '#';
        }
        if (str_starts_with($digits, '0')) {
            $digits = '62' . substr($digits, 1);
        }
        return 'https://wa.me/' . $digits . '?text=' . rawurlencode($message);
    }
}

$waValas = sekotasWaLink((string) $promoCards['valas']['wa_number'], (string) $promoCards['valas']['wa_text']);
$waUmroh = sekotasWaLink((string) $promoCards['umroh']['wa_number'], (string) $promoCards['umroh']['wa_text']);
$waHotel = sekotasWaLink((string) $promoCards['hotel']['wa_number'], (string) $promoCards['hotel']['wa_text']);
?>
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sekotak — Kabar Wilayah &amp; Pasar Warga dalam Satu Ruang</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            navy: '#0f172a',
                            slate: '#1e293b',
                            emerald: '#059669',
                            emeraldDark: '#047857',
                            emeraldLight: '#ecfdf5',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased selection:bg-emerald-600 selection:text-white">

    <!-- Keranjang Pasar Warga (Tengah Kiri Layar) -->
    <button type="button" id="sekotas-cart-launcher" onclick="openCartModal()" class="fixed left-4 top-1/2 -translate-y-1/2 z-40 inline-flex items-center gap-2 rounded-full bg-slate-900 px-4 py-3 text-sm font-bold text-white shadow-xl hover:bg-slate-800 cursor-pointer">
        <i data-lucide="shopping-basket" class="w-5 h-5"></i><span>Keranjang</span><span id="sekotas-cart-count" class="min-w-6 h-6 rounded-full bg-emerald-500 px-1.5 flex items-center justify-center text-xs">0</span>
    </button>

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- HEADER & NAVIGASI -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 md:h-20 gap-3 lg:gap-4">

                <a href="index.php" class="flex items-center gap-2 shrink-0 group">
                    <img
                        src="uploads/logo_sekotak.jpg"
                        alt="Logo SEKOTAS"
                        class="w-16 h-16 md:w-20 md:h-20 object-contain select-none transition-transform group-hover:scale-105"
                    >

                    <div>
                        <span class="text-xl font-extrabold tracking-tight text-slate-900 block leading-none">
                            SEKOTAK
                        </span>
                        <span class="text-[11px] font-medium text-slate-500 hidden sm:block mt-1">
                            Seputar Kota Tasik
                        </span>
                    </div>
                </a>

                <div class="hidden md:flex flex-1 max-w-sm xl:max-w-md relative">
                    <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                    <input
                        type="text"
                        id="search-input-desktop"
                        placeholder="Cari info jalan, kuliner, tukang, atau produk UMKM..."
                        class="w-full pl-10 pr-9 py-2.5 bg-slate-100 border border-transparent focus:bg-white focus:border-emerald-600 rounded-xl text-sm text-slate-800 placeholder-slate-400 outline-none transition-all"
                    >
                    <button id="clear-search-desktop" type="button" class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 cursor-pointer">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>

                <nav class="flex items-center gap-1 lg:gap-2 shrink-0">
                    <a href="#info-daerah" class="hidden lg:inline-flex items-center gap-1.5 px-2.5 py-2 rounded-lg text-sm font-medium text-slate-600 hover:text-emerald-700 hover:bg-emerald-50/70 whitespace-nowrap transition-colors">
                        <i data-lucide="newspaper" class="w-4 h-4 shrink-0"></i>
                        <span>Info Daerah</span>
                    </a>
                    <a href="#pasar-warga" class="hidden lg:inline-flex items-center gap-1.5 px-2.5 py-2 rounded-lg text-sm font-medium text-slate-600 hover:text-emerald-700 hover:bg-emerald-50/70 whitespace-nowrap transition-colors">
                        <i data-lucide="shopping-bag" class="w-4 h-4 shrink-0"></i>
                        <span>Pasar Warga</span>
                    </a>
                    <a href="lensa_warga.php"
                       class="hidden lg:inline-flex items-center gap-1.5 px-2.5 py-2 rounded-lg text-sm font-medium text-slate-600 hover:text-emerald-700 hover:bg-emerald-50/70 whitespace-nowrap transition-colors">
                        <i data-lucide="camera" class="w-4 h-4"></i>
                        <span>Lensa Warga</span>
                    </a>
                    <a href="#kata-warga" class="hidden lg:inline-flex items-center gap-1.5 px-2.5 py-2 rounded-lg text-sm font-medium text-slate-600 hover:text-emerald-700 hover:bg-emerald-50/70 whitespace-nowrap transition-colors">
                        <i data-lucide="message-square" class="w-4 h-4 shrink-0"></i>
                        <span>Kata Warga</span>
                    </a>

                    <div class="hidden 2xl:flex items-center gap-1.5">
                        
                    </div>

                    <button
                        type="button"
                        onclick="openPostModal('produk')"
                        class="inline-flex items-center gap-1.5 px-3.5 sm:px-4 py-2 sm:py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-bold shadow-sm whitespace-nowrap transition-colors cursor-pointer shrink-0"
                    >
                        <i data-lucide="plus-circle" class="w-4 h-4 shrink-0"></i>
                        <span>Promosi</span>
                    </button>
                </nav>
            </div>

            <!-- Bar Bawah: Search khusus HP (<768px) + Navigasi Pill untuk HP & Tablet (<1024px) -->
            <div class="lg:hidden pb-3 space-y-2.5">
                <div class="md:hidden relative">
                    <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                    <input
                        type="text"
                        id="search-input-mobile"
                        placeholder="Cari kabar warga, UMKM, atau jasa terdekat..."
                        class="w-full pl-10 pr-9 py-2 bg-slate-100 border border-transparent focus:bg-white focus:border-emerald-600 rounded-xl text-sm text-slate-800 placeholder-slate-400 outline-none transition-all"
                    >
                    <button id="clear-search-mobile" type="button" class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 cursor-pointer">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>
                <div class="flex items-center gap-2 overflow-x-auto no-scrollbar text-xs font-medium">
                    <a href="#info-daerah" class="shrink-0 px-3 py-1.5 rounded-lg bg-slate-100 text-slate-700 hover:bg-emerald-50 hover:text-emerald-700">Info Daerah</a>
                    <a href="#pasar-warga" class="shrink-0 px-3 py-1.5 rounded-lg bg-slate-100 text-slate-700 hover:bg-emerald-50 hover:text-emerald-700">Pasar Warga</a>
                    <a href="#direktori-jasa" class="shrink-0 px-3 py-1.5 rounded-lg bg-slate-100 text-slate-700 hover:bg-emerald-50 hover:text-emerald-700">Direktori Jasa</a>
                    <a href="#kata-warga" class="shrink-0 px-3 py-1.5 rounded-lg bg-slate-100 text-slate-700 hover:bg-emerald-50 hover:text-emerald-700">Kata Warga</a>
                </div>
            </div>
        </div>
    </header>

    <!-- HERO SECTION & FILTER AREA -->
    <section class="bg-slate-900 text-white relative overflow-hidden">
        <div class="absolute inset-0 opacity-20 pointer-events-none">
            <div class="absolute -top-24 -right-24 w-96 h-96 rounded-full bg-emerald-500 blur-3xl"></div>
            <div class="absolute -bottom-24 -left-24 w-80 h-80 rounded-full bg-sky-600 blur-3xl"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 md:py-14 relative z-10">
            <div class="grid lg:grid-cols-12 gap-8 items-center">
                <div class="lg:col-span-7 space-y-4">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-400/30 text-emerald-300 text-xs font-semibold">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                        <?= htmlspecialchars($headlineBadge, ENT_QUOTES, 'UTF-8') ?>
                    </div>

                    <!-- Foto Headline Utama 16:9 penuh di atas judul -->
                    <div class="w-full aspect-video rounded-2xl overflow-hidden bg-slate-800 border border-slate-700/80 shadow-lg">
                        <img
                            src="<?= htmlspecialchars($headlineFotoSrc, ENT_QUOTES, 'UTF-8') ?>"
                            alt="<?= htmlspecialchars(trim($headlineTitleTop . ' ' . $headlineTitleBottom), ENT_QUOTES, 'UTF-8') ?>"
                            onerror="this.onerror=null;this.src='<?= htmlspecialchars($headlineFallbackSrc, ENT_QUOTES, 'UTF-8') ?>';"
                            class="w-full aspect-video object-cover"
                        >
                    </div>

                    <h1 class="text-2xl sm:text-4xl lg:text-[40px] font-extrabold tracking-tight leading-tight">
                        <?= htmlspecialchars($headlineTitleTop, ENT_QUOTES, 'UTF-8') ?>
                        <?php if ($headlineTitleBottom !== ''): ?>
                            <span class="block text-3xl sm:text-5xl lg:text-[40px] text-emerald-400 mt-1">
                                <?= htmlspecialchars($headlineTitleBottom, ENT_QUOTES, 'UTF-8') ?>
                            </span>
                        <?php endif; ?>
                    </h1>

                    <p class="text-slate-300 text-sm sm:text-base max-w-2xl leading-relaxed">
                        <?= nl2br(htmlspecialchars($headlineSummary, ENT_QUOTES, 'UTF-8')) ?>
                    </p>

                    <div class="pt-1 flex flex-wrap items-center gap-2">
                        <button type="button"
                                onclick="openSekotasHeadline()"
                                class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 text-xs sm:text-sm font-semibold transition-colors cursor-pointer">
                            <span>Baca Selengkapnya</span>
                            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" class="w-4 h-4">
                                <path d="M5 12h14"></path>
                                <path d="m12 5 7 7-7 7"></path>
                            </svg>
                        </button>

                        <a href="<?= htmlspecialchars($headlineAdminUrl, ENT_QUOTES, 'UTF-8') ?>"
                           class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 hover:text-white text-xs sm:text-sm font-semibold transition-colors">
                            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" class="w-4 h-4 text-emerald-400">
                                <path d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z"></path>
                                <path d="m9 12 2 2 4-4"></path>
                            </svg>
                            <span>Admin</span>
                        </a>
                    </div>
                </div>

                <div class="lg:col-span-5 lg:self-start lg:mt-4 flex flex-col gap-3 sm:gap-4 min-w-0">
                    <div class="grid grid-cols-3 gap-3 sm:gap-4">
                        <!-- Grid 1: Prakiraan Cuaca Kota Tasikmalaya -->
                        <div class="bg-slate-800/80 border border-slate-700/80 rounded-2xl p-4 text-center flex flex-col justify-center">
                            <div id="tasik-weather-temp" class="text-2xl sm:text-3xl font-extrabold text-emerald-400">--°C</div>
                            <div id="tasik-weather-desc" class="text-xs text-slate-300 mt-1 truncate" title="Cuaca Kota Tasikmalaya">Memuat...</div>
                        </div>

                        <!-- Grid 2: Waktu Sholat Kota Tasikmalaya -->
                        <div class="bg-slate-800/80 border border-slate-700/80 rounded-2xl p-4 text-center flex flex-col justify-center">
                            <div id="tasik-prayer-time" class="text-2xl sm:text-3xl font-extrabold text-white">03:57</div>
                            <div id="tasik-prayer-name" class="text-xs text-slate-300 mt-1 truncate" title="Jadwal Sholat Kota Tasikmalaya">Subuh &bull; Tasik</div>
                        </div>

                        <!-- Grid 3: Jam & Tanggal Real-Time -->
                        <div class="bg-slate-800/80 border border-slate-700/80 rounded-2xl p-4 text-center flex flex-col justify-center">
                            <div id="tasik-live-clock" class="text-2xl sm:text-3xl font-extrabold text-sky-400">20:24</div>
                            <div id="tasik-live-date" class="text-xs text-slate-300 mt-1 truncate">Sab, 5 Des 2026</div>
                        </div>
                    </div>

                    <!-- Strip Fakta Singkat Kota Tasikmalaya -->
                    <!-- Kartu 1 -->
                    <div class="bg-slate-800/70 border border-slate-700/80 rounded-2xl px-4 py-3.5 sm:px-5 sm:py-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div class="min-w-0">
                            <div class="text-xs font-semibold uppercase tracking-wider text-emerald-400">Fakta Singkat Tasik</div>
                            <div id="tasik-fun-fact" class="text-sm sm:text-base text-slate-100 mt-1 leading-relaxed">
                                Kota Tasikmalaya dikenal luas sebagai salah satu sentra bordir, kelom geulis, dan anyaman mendong di Jawa Barat.
                            </div>
                        </div>
                        <button type="button" id="tasik-fact-next" class="self-start sm:self-center shrink-0 text-xs sm:text-sm font-medium px-3 py-2 rounded-xl bg-slate-700/80 hover:bg-slate-700 text-slate-100 transition cursor-pointer">
                            Fakta Lain
                        </button>
                    </div>

                    <!-- Kartu 2: Kurs Referensi Valas -->
                    <div class="min-w-0 relative overflow-hidden bg-gradient-to-r from-slate-800/90 via-slate-800/75 to-emerald-950/50 border border-emerald-500/25 hover:border-emerald-400/45 rounded-2xl px-4 py-3.5 sm:px-5 sm:py-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3 shadow-sm transition">
                        <div class="min-w-0 flex-1">
                            <div class="flex flex-wrap items-center gap-2">
                                <span class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-emerald-400">
                                    <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                                    Kurs Referensi Valas
                                </span>
                                <span id="tasik-kurs-updated" class="text-[11px] text-slate-400"></span>
                            </div>

                            <div id="tasik-kurs-multi" class="mt-2 flex flex-wrap items-center gap-2 text-xs sm:text-sm text-slate-200">
                                <span class="text-slate-300">Memuat kurs referensi ke Rupiah...</span>
                            </div>
                        </div>

                        <div class="sm:text-right sm:border-l sm:border-slate-700/80 sm:pl-4 shrink-0 flex flex-col sm:items-end gap-1.5">
                            <div>
                                <div class="text-[10px] font-semibold uppercase tracking-wider text-amber-300"><?= htmlspecialchars((string) $promoCards['valas']['sponsor_label'], ENT_QUOTES, 'UTF-8') ?></div>
                                <div class="text-xs sm:text-sm font-bold text-white mt-0.5 leading-snug"><?= htmlspecialchars((string) $promoCards['valas']['sponsor_name'], ENT_QUOTES, 'UTF-8') ?></div>
                                <div class="text-[11px] text-slate-400 leading-snug"><?= htmlspecialchars((string) $promoCards['valas']['sponsor_addr'], ENT_QUOTES, 'UTF-8') ?></div>
                            </div>
                            <a href="<?= htmlspecialchars($waValas, ENT_QUOTES, 'UTF-8') ?>" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold transition">
                                <i data-lucide="message-circle" class="w-3.5 h-3.5"></i>
                                <span>WhatsApp</span>
                            </a>
                        </div>
                    </div>

                    <!-- Kartu 3: Paket Umroh -->
                    <div class="min-w-0 relative overflow-hidden bg-gradient-to-r from-slate-800/90 via-slate-800/75 to-emerald-950/50 border border-slate-700/80 hover:border-emerald-400/40 rounded-2xl px-4 py-3.5 sm:px-5 sm:py-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3 shadow-sm transition">
                        <div class="min-w-0 flex-1">
                            <div class="flex flex-wrap items-center gap-2">
                                <span class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-emerald-400">
                                    Paket Umroh • Tasikmalaya
                                </span>
                                <span class="text-[11px] text-slate-400">• Info &amp; Penawaran</span>
                            </div>

                            <div class="mt-2 flex flex-wrap items-center gap-2 text-xs sm:text-sm text-slate-200">
                                <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-slate-900/75 border border-slate-700/80">
                                    <span class="text-[11px] font-bold tracking-wide text-slate-400"><?= htmlspecialchars((string) $promoCards['umroh']['program_label'], ENT_QUOTES, 'UTF-8') ?></span>
                                    <strong class="font-bold text-white"><?= htmlspecialchars((string) $promoCards['umroh']['program_value'], ENT_QUOTES, 'UTF-8') ?></strong>
                                </span>
                                <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-slate-900/75 border border-slate-700/80">
                                    <span class="text-[11px] font-bold tracking-wide text-slate-400"><?= htmlspecialchars((string) $promoCards['umroh']['price_label'], ENT_QUOTES, 'UTF-8') ?></span>
                                    <strong class="font-extrabold text-emerald-300"><?= htmlspecialchars((string) $promoCards['umroh']['price_value'], ENT_QUOTES, 'UTF-8') ?></strong>
                                </span>
                                <span class="text-[11px] text-slate-400"><?= htmlspecialchars((string) $promoCards['umroh']['note_text'], ENT_QUOTES, 'UTF-8') ?></span>
                            </div>
                        </div>

                        <div class="sm:text-right sm:border-l sm:border-slate-700/80 sm:pl-4 shrink-0 flex flex-col sm:items-end gap-1.5">
                            <div>
                                <div class="text-[10px] font-semibold uppercase tracking-wider text-amber-300"><?= htmlspecialchars((string) $promoCards['umroh']['sponsor_label'], ENT_QUOTES, 'UTF-8') ?></div>
                                <div class="text-xs sm:text-sm font-bold text-white mt-0.5 leading-snug"><?= htmlspecialchars((string) $promoCards['umroh']['sponsor_name'], ENT_QUOTES, 'UTF-8') ?></div>
                                <div class="text-[11px] text-slate-400 leading-snug"><?= htmlspecialchars((string) $promoCards['umroh']['sponsor_addr'], ENT_QUOTES, 'UTF-8') ?></div>
                            </div>
                            <a href="<?= htmlspecialchars($waUmroh, ENT_QUOTES, 'UTF-8') ?>" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold transition">
                                <i data-lucide="message-circle" class="w-3.5 h-3.5"></i>
                                <span>WhatsApp</span>
                            </a>
                        </div>
                    </div>

                    <!-- Kartu 4: Info Hotel & Penginapan -->
                    <div class="min-w-0 relative overflow-hidden bg-gradient-to-r from-slate-800/90 via-slate-800/75 to-emerald-950/50 border border-slate-700/80 hover:border-emerald-400/40 rounded-2xl px-4 py-3.5 sm:px-5 sm:py-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3 shadow-sm transition">
                        <div class="min-w-0 flex-1">
                            <div class="flex flex-wrap items-center gap-2">
                                <span class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-emerald-400">
                                    Info Hotel &amp; Penginapan
                                </span>
                                <span class="text-[11px] text-slate-400">• Kota Tasikmalaya</span>
                            </div>

                            <div class="mt-2 flex flex-wrap items-center gap-2 text-xs sm:text-sm text-slate-200">
                                <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-slate-900/75 border border-slate-700/80">
                                    <span class="text-[11px] font-bold tracking-wide text-slate-400"><?= htmlspecialchars((string) $promoCards['hotel']['type_label'], ENT_QUOTES, 'UTF-8') ?></span>
                                    <strong class="font-bold text-white"><?= htmlspecialchars((string) $promoCards['hotel']['type_value'], ENT_QUOTES, 'UTF-8') ?></strong>
                                </span>
                                <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-slate-900/75 border border-slate-700/80">
                                    <span class="text-[11px] font-bold tracking-wide text-slate-400"><?= htmlspecialchars((string) $promoCards['hotel']['access_label'], ENT_QUOTES, 'UTF-8') ?></span>
                                    <strong class="font-extrabold text-emerald-300"><?= htmlspecialchars((string) $promoCards['hotel']['access_value'], ENT_QUOTES, 'UTF-8') ?></strong>
                                </span>
                                <span class="text-[11px] text-slate-400"><?= htmlspecialchars((string) $promoCards['hotel']['note_text'], ENT_QUOTES, 'UTF-8') ?></span>
                            </div>
                        </div>

                        <div class="sm:text-right sm:border-l sm:border-slate-700/80 sm:pl-4 shrink-0 flex flex-col sm:items-end gap-1.5">
                            <div>
                                <div class="text-[10px] font-semibold uppercase tracking-wider text-amber-300"><?= htmlspecialchars((string) $promoCards['hotel']['sponsor_label'], ENT_QUOTES, 'UTF-8') ?></div>
                                <div class="text-xs sm:text-sm font-bold text-white mt-0.5 leading-snug"><?= htmlspecialchars((string) $promoCards['hotel']['sponsor_name'], ENT_QUOTES, 'UTF-8') ?></div>
                                <div class="text-[11px] text-slate-400 leading-snug"><?= htmlspecialchars((string) $promoCards['hotel']['sponsor_addr'], ENT_QUOTES, 'UTF-8') ?></div>
                            </div>
                            <a href="<?= htmlspecialchars($waHotel, ENT_QUOTES, 'UTF-8') ?>" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold transition">
                                <i data-lucide="message-circle" class="w-3.5 h-3.5"></i>
                                <span>WhatsApp</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Filter Area Dinamis dari Tabel wilayah -->
            <div class="mt-8 pt-6 border-t border-slate-800 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div class="flex items-center gap-2 text-sm text-slate-300 shrink-0">
                    <i data-lucide="map-pin" class="w-4 h-4 text-emerald-400"></i>
                    <a href="info_loker.php" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-400/40 text-amber-300 text-xs sm:text-sm font-semibold transition-colors shrink-0">
                        <i data-lucide="briefcase" class="w-4 h-4 text-amber-400"></i>
                        <span>Info Loker</span>
                    </a>
                </div>
                <div id="area-filter-group" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1 sm:pb-0">
                    <button type="button" data-area="Semua Area" class="area-btn active px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-emerald-600 text-white shadow-sm transition-all cursor-pointer shrink-0">
                        Semua Area
                    </button>
                    <button type="button" data-area="Pusat Kota" class="area-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-slate-800 text-slate-300 hover:bg-slate-700 hover:text-white transition-all cursor-pointer shrink-0">
                        Pusat Kota
                    </button>
                    <button type="button" data-area="Utara" class="area-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-slate-800 text-slate-300 hover:bg-slate-700 hover:text-white transition-all cursor-pointer shrink-0">
                        Wilayah Utara
                    </button>
                    <button type="button" data-area="Selatan" class="area-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-slate-800 text-slate-300 hover:bg-slate-700 hover:text-white transition-all cursor-pointer shrink-0">
                        Wilayah Selatan
                    </button>
                    <button type="button" data-area="Barat" class="area-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-slate-800 text-slate-300 hover:bg-slate-700 hover:text-white transition-all cursor-pointer shrink-0">
                        Wilayah Barat
                    </button>
                    <button type="button" data-area="Timur" class="area-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-slate-800 text-slate-300 hover:bg-slate-700 hover:text-white transition-all cursor-pointer shrink-0">
                        Wilayah Timur
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- KONTEN UTAMA -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 space-y-16">

        <!-- BAGIAN 1: INFO DAERAH -->
        <section id="info-daerah" class="scroll-mt-24">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-6">
                <div>
                    <div class="inline-flex items-center gap-1.5 text-emerald-700 font-semibold text-xs uppercase tracking-wider mb-1">
                        <i data-lucide="radio" class="w-3.5 h-3.5"></i>
                        Update Terkini Wilayah
                    </div>
                    <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">Info Daerah &amp; Kabar Warga</h2>
                    <p class="text-sm text-slate-600 mt-1">Pengumuman layanan publik, kondisi lalu lintas, cuaca, dan agenda kegiatan warga.</p>
                </div>
            </div>

            <div id="info-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5"></div>

            <div id="info-empty" class="hidden bg-white border border-slate-200 rounded-2xl p-8 text-center">
                <div class="w-12 h-12 rounded-full bg-slate-100 text-slate-400 flex items-center justify-center mx-auto mb-3">
                    <i data-lucide="newspaper" class="w-6 h-6"></i>
                </div>
                <h3 class="text-base font-semibold text-slate-900">Belum ada kabar warga yang sesuai</h3>
                <p class="text-sm text-slate-500 mt-1">Coba ubah filter wilayah atau kata kunci pencarian Anda.</p>
            </div>
        </section>

        <!-- BAGIAN 2: PASAR WARGA -->
        <section id="pasar-warga" class="scroll-mt-24">
            <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4 mb-6">
                <div>
                    <div class="inline-flex items-center gap-1.5 text-emerald-700 font-semibold text-xs uppercase tracking-wider mb-1">
                        <i data-lucide="store" class="w-3.5 h-3.5"></i>
                        Ekonomi Lokal
                    </div>
                    <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">Pasar Warga</h2>
                    <p class="text-sm text-slate-600 mt-1">Belanja produk UMKM dan pesan jasa langsung ke tetangga tanpa perantara rumit.</p>
                </div>

                <div id="market-category-group" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1">
                    <button type="button" data-category="Semua" class="cat-btn active px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-900 text-white transition-all cursor-pointer shrink-0">
                        Semua Produk
                    </button>
                    <button type="button" data-category="Kuliner & Sembako" class="cat-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white border border-slate-200 text-slate-700 hover:border-emerald-500 hover:text-emerald-700 transition-all cursor-pointer shrink-0">
                        Kuliner &amp; Sembako
                    </button>
                    <button type="button" data-category="Kerajinan & Produk Lokal" class="cat-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white border border-slate-200 text-slate-700 hover:border-emerald-500 hover:text-emerald-700 transition-all cursor-pointer shrink-0">
                        Kerajinan &amp; Produk Lokal
                    </button>
                    <button type="button" data-category="Jasa Harian & Kurir" class="cat-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white border border-slate-200 text-slate-700 hover:border-emerald-500 hover:text-emerald-700 transition-all cursor-pointer shrink-0">
                        Jasa Harian &amp; Kurir
                    </button>
                </div>
            </div>

            <div id="market-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>

            <div id="market-empty" class="hidden bg-white border border-slate-200 rounded-2xl p-10 text-center">
                <div class="w-12 h-12 rounded-full bg-slate-100 text-slate-400 flex items-center justify-center mx-auto mb-3">
                    <i data-lucide="shopping-bag" class="w-6 h-6"></i>
                </div>
                <h3 class="text-base font-semibold text-slate-900">Produk atau jasa tidak ditemukan</h3>
                <p class="text-sm text-slate-500 mt-1 mb-4">Tidak ada item pada kategori atau wilayah yang dipilih.</p>
                <button type="button" onclick="resetAllFilters()" class="px-4 py-2 bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold rounded-xl transition-colors cursor-pointer">
                    Tampilkan Semua Produk
                </button>
            </div>
        </section>

        <!-- BAGIAN 3: DIREKTORI JASA -->
        <section id="direktori-jasa" class="scroll-mt-24">
            <div class="bg-white border border-slate-200 rounded-3xl p-6 sm:p-8 shadow-sm">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
                    <div>
                        <div class="inline-flex items-center gap-1.5 text-emerald-700 font-semibold text-xs uppercase tracking-wider mb-1">
                            <i data-lucide="phone-call" class="w-3.5 h-3.5"></i>
                            Kontak Cepat Warga
                        </div>
                        <h2 class="text-xl sm:text-2xl font-bold text-slate-900">Direktori Jasa &amp; Kurir Lokal</h2>
                        <p class="text-sm text-slate-600 mt-1">Penyedia jasa harian, kurir antar kota, dan layanan darurat di wilayah sekitar.</p>
                    </div>
                </div>

                <div id="service-directory-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>
        </section>

        <!-- BAGIAN 4: KATA WARGA -->
        <section id="kata-warga" class="scroll-mt-24">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-6">
                <div>
                    <div class="inline-flex items-center gap-1.5 text-emerald-700 font-semibold text-xs uppercase tracking-wider mb-1">
                        <i data-lucide="message-square-heart" class="w-3.5 h-3.5"></i>
                        Aspirasi &amp; Diskusi Lingkungan
                    </div>
                    <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">Kata Warga</h2>
                    <p class="text-sm text-slate-600 mt-1">Sampaikan pendapat, apresiasi lapak UMKM, atau tanggapi komentar warga sekitar.</p>
                </div>
                <div class="text-xs font-semibold text-slate-500 bg-white border border-slate-200 px-3.5 py-2 rounded-xl self-start sm:self-auto">
                    Total Suara: <span id="comment-total-count" class="text-emerald-700 font-bold">0</span> Komentar
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                <div class="lg:col-span-5 space-y-4">
                    <div class="bg-white border border-slate-200 rounded-3xl p-6 shadow-sm">
                        <h3 class="text-base font-bold text-slate-900 mb-1">Tulis Komentar Baru</h3>
                        <p class="text-xs text-slate-500 mb-4">Komentar yang disetujui admin akan tampil sesuai wilayah yang dipilih.</p>

                        <form id="form-kata-warga" class="space-y-3.5">
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Warga *</label>
                                <input
                                    type="text"
                                    id="comment-author"
                                    name="nama_warga"
                                    required
                                    placeholder="Contoh: Kang Dedi / Ibu Sari"
                                    class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 focus:ring-2 focus:ring-emerald-600/20 text-sm outline-none"
                                >
                            </div>

                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Wilayah *</label>
                                <select
                                    id="comment-area"
                                    name="wilayah"
                                    class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 text-sm outline-none bg-white"
                                >
                                    <option value="Pusat Kota">Pusat Kota</option>
                                    <option value="Utara">Wilayah Utara</option>
                                    <option value="Selatan">Wilayah Selatan</option>
                                    <option value="Barat">Wilayah Barat</option>
                                    <option value="Timur">Wilayah Timur</option>
                                </select>
                            </div>

                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Isi Komentar *</label>
                                <textarea
                                    id="comment-text"
                                    name="komentar"
                                    rows="3"
                                    required
                                    placeholder="Tulis saran fasilitas umum, pengalaman belanja di Pasar Warga, atau info singkat..."
                                    class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 text-sm outline-none"
                                ></textarea>
                            </div>

                            <button
                                type="submit"
                                class="w-full py-2.5 px-4 bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm rounded-xl shadow-sm inline-flex items-center justify-center gap-2 transition-colors cursor-pointer"
                            >
                                <i data-lucide="send" class="w-4 h-4"></i>
                                Kirim Kata Warga
                            </button>
                        </form>
                    </div>

                    <div class="bg-white border border-slate-200 rounded-2xl p-4 shadow-sm flex items-center justify-between gap-3">
                        <span class="text-xs sm:text-sm font-semibold text-slate-700">Sudah melakukan transfer DANA?</span>
                        <a
                            href="panel_pembayaran_dana.php"
                            class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-bold transition-colors shrink-0"
                        >
                            <i data-lucide="receipt" class="w-4 h-4"></i>
                            Kirim Bukti Pembayaran
                        </a>
                    </div>
                </div>

                <div class="lg:col-span-7 space-y-4">
                    <div id="comments-list" class="space-y-4"></div>

                    <div id="comments-empty" class="hidden bg-white border border-slate-200 rounded-2xl p-8 text-center">
                        <div class="w-11 h-11 rounded-full bg-slate-100 text-slate-400 flex items-center justify-center mx-auto mb-2.5">
                            <i data-lucide="message-square" class="w-5 h-5"></i>
                        </div>
                        <h3 class="text-sm font-semibold text-slate-900">Belum ada komentar untuk wilayah ini</h3>
                        <p class="text-xs text-slate-500 mt-1 mb-4">Jadilah warga pertama yang menyampaikan komentar di area ini.</p>
                        <button type="button" onclick="resetAllFilters()" class="px-4 py-2 bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold rounded-xl transition-colors cursor-pointer">
                            Tampilkan Semua Komentar
                        </button>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-300 border-t border-slate-800 mt-16">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 pb-8 border-b border-slate-800 items-start">
            <div class="md:col-span-5"></div>
        </div>

        <div class="pt-6 flex flex-col sm:flex-row items-center justify-center gap-4 text-xs text-slate-500 text-center">
            <p>&copy; 2026 SEKOTAK Digital Ekosistem. Jl.Gn Cariu, Cibunigeulis, Bungursari - Kota Tasikmalaya.</p>
        </div>
    </div>
</footer>

    <!-- MODAL HEADLINE UTAMA -->
    <div id="sekotas-headline-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/70 backdrop-blur-sm">
        <div class="bg-slate-900 text-white rounded-3xl max-w-xl w-full overflow-hidden shadow-2xl border border-slate-700 max-h-[92vh] overflow-y-auto">
            <div class="p-6 space-y-4">
                <div class="flex items-start justify-between gap-3 border-b border-slate-800 pb-3">
                    <div>
                        <span class="text-xs font-semibold text-emerald-400"><?= htmlspecialchars($headlineBadge, ENT_QUOTES, 'UTF-8') ?></span>
                        <h3 class="text-lg sm:text-xl font-extrabold text-white mt-0.5"><?= htmlspecialchars(trim($headlineTitleTop . ' ' . $headlineTitleBottom), ENT_QUOTES, 'UTF-8') ?></h3>
                    </div>
                    <button type="button" onclick="closeSekotasHeadline()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800 transition-colors cursor-pointer">
                        <i data-lucide="x" class="w-5 h-5"></i>
                    </button>
                </div>
                <div class="w-full aspect-video rounded-2xl overflow-hidden bg-slate-800 border border-slate-700/80">
                    <img
                        src="<?= htmlspecialchars($headlineFotoSrc, ENT_QUOTES, 'UTF-8') ?>"
                        alt="<?= htmlspecialchars(trim($headlineTitleTop . ' ' . $headlineTitleBottom), ENT_QUOTES, 'UTF-8') ?>"
                        onerror="this.onerror=null;this.src='<?= htmlspecialchars($headlineFallbackSrc, ENT_QUOTES, 'UTF-8') ?>';"
                        class="w-full h-full object-cover"
                    >
                </div>
                <div class="text-sm text-slate-300 leading-relaxed space-y-3">
                    <p><?= nl2br(htmlspecialchars($headlineFullBody, ENT_QUOTES, 'UTF-8')) ?></p>
                </div>
                <div class="pt-2 flex justify-end">
                    <button type="button" onclick="closeSekotasHeadline()" class="px-5 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 text-xs sm:text-sm font-bold transition-colors cursor-pointer">
                        Tutup
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- MODAL 1: DETAIL INFO DAERAH -->
    <div id="info-detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-lg w-full overflow-hidden shadow-2xl border border-slate-200">
            <div class="p-6 sm:p-7 space-y-4">
                <div class="flex items-center justify-between gap-3">
                    <span id="modal-info-tag" class="px-3 py-1 rounded-full text-xs font-semibold bg-emerald-100 text-emerald-800">Kategori</span>
                    <button type="button" onclick="closeModal('info-detail-modal')" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-100 transition-colors cursor-pointer">
                        <i data-lucide="x" class="w-5 h-5"></i>
                    </button>
                </div>
                <div class="w-full aspect-[4/3] rounded-2xl overflow-hidden bg-slate-100 border border-slate-200/80">
                    <img
                        id="modal-info-img"
                        src="uploads/berita/foto_berita.jpg"
                        alt="Foto Berita"
                        onerror="this.onerror=null;this.src='uploads/berita/foto_berita.jpg';"
                        class="w-full h-full object-cover"
                    >
                </div>
                <h3 id="modal-info-title" class="text-xl font-bold text-slate-900 leading-snug">Judul Kabar</h3>
                <div class="flex flex-wrap items-center gap-4 text-xs text-slate-500 pb-3 border-b border-slate-100">
                    <span class="inline-flex items-center gap-1"><i data-lucide="map-pin" class="w-3.5 h-3.5 text-emerald-600"></i> <span id="modal-info-area">Area</span></span>
                    <span class="inline-flex items-center gap-1"><i data-lucide="clock" class="w-3.5 h-3.5 text-slate-400"></i> <span id="modal-info-time">Waktu</span></span>
                    <span class="inline-flex items-center gap-1"><i data-lucide="user-check" class="w-3.5 h-3.5 text-slate-400"></i> <span id="modal-info-author">Sumber</span></span>
                </div>
                <div id="modal-info-body" class="text-sm text-slate-700 leading-relaxed space-y-3 max-h-64 overflow-y-auto pr-1 break-words"></div>
                <div class="pt-3 flex items-center justify-end gap-3">
                    <button type="button" onclick="shareCurrentInfo()" class="inline-flex items-center gap-1.5 px-4 py-2.5 rounded-xl border border-slate-200 hover:bg-slate-50 text-slate-700 text-sm font-semibold transition-colors cursor-pointer">
                        <i data-lucide="share-2" class="w-4 h-4"></i>
                        Salin Info
                    </button>
                    <button type="button" onclick="closeModal('info-detail-modal')" class="px-5 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold transition-colors cursor-pointer">
                        Tutup
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- MODAL 2: DETAIL PRODUK PASAR WARGA -->
    <div id="product-detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-xl w-full overflow-hidden shadow-2xl border border-slate-200">
            <div class="relative h-56 sm:h-64 bg-slate-100">
                <img id="modal-prod-img" src="" alt="Foto Produk" class="w-full h-full object-cover">
                <button type="button" onclick="closeModal('product-detail-modal')" class="absolute top-4 right-4 p-2 rounded-full bg-white/90 text-slate-800 hover:bg-white shadow-md transition-colors cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
                <span id="modal-prod-cat" class="absolute bottom-4 left-4 px-3 py-1 rounded-lg bg-slate-900/85 text-white text-xs font-semibold backdrop-blur-sm">
                    Kategori
                </span>
            </div>
            <div class="p-6 space-y-4">
                <div class="flex items-start justify-between gap-4">
                    <div>
                        <h3 id="modal-prod-title" class="text-xl font-bold text-slate-900">Nama Produk</h3>
                        <p id="modal-prod-price" class="text-lg font-extrabold text-emerald-600 mt-1">Rp 0</p>
                    </div>
                </div>
                <p id="modal-prod-desc" class="text-sm text-slate-600 leading-relaxed">
                    Deskripsi lengkap produk UMKM.
                </p>
                <div class="bg-slate-50 border border-slate-200/80 rounded-2xl p-3.5 flex items-center justify-between text-xs sm:text-sm">
                    <div class="flex items-center gap-2.5">
                        <div class="w-9 h-9 rounded-full bg-emerald-100 text-emerald-700 font-bold flex items-center justify-center">
                            <i data-lucide="store" class="w-4 h-4"></i>
                        </div>
                        <div>
                            <div id="modal-prod-seller" class="font-bold text-slate-900">Nama Penjual</div>
                            <div class="text-slate-500 flex items-center gap-1 text-xs">
                                <i data-lucide="map-pin" class="w-3 h-3 text-emerald-600"></i>
                                <span id="modal-prod-area">Lokasi</span>
                            </div>
                        </div>
                    </div>
                    <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-700 font-semibold text-xs">Siap Pesan</span>
                </div>
                <div class="pt-2 flex flex-col sm:flex-row gap-2">
                    <button type="button" id="modal-prod-add-cart" onclick="addCurrentProductToCart()" class="w-full py-3 px-4 bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm rounded-xl flex items-center justify-center gap-2 transition-colors cursor-pointer">
                        <i data-lucide="shopping-basket" class="w-5 h-5"></i> Tambah ke Keranjang
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- MODAL KERANJANG DAN CHECKOUT -->
    <div id="sekotas-cart-modal" class="fixed inset-0 z-[60] hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-2xl w-full max-h-[92vh] overflow-y-auto shadow-2xl border border-slate-200">
            <div class="p-5 sm:p-6 border-b border-slate-100 flex items-center justify-between">
                <div><h3 class="text-xl font-extrabold text-slate-900">Keranjang Belanja</h3><p class="text-xs text-slate-500 mt-1">Produk dari beberapa penjual dapat dibayar dalam satu pesanan.</p></div>
                <button type="button" onclick="closeModal('sekotas-cart-modal')" class="p-2 rounded-lg hover:bg-slate-100 cursor-pointer"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <div class="p-5 sm:p-6 space-y-5">
                <div id="sekotas-cart-items" class="space-y-3"><p class="text-sm text-slate-500">Keranjang masih kosong.</p></div>
                <div class="border-t border-slate-100 pt-4 flex items-center justify-between"><span class="font-bold text-slate-700">Subtotal</span><strong id="sekotas-cart-subtotal" class="text-lg text-emerald-700">Rp 0</strong></div>
                <form id="sekotas-checkout-form" class="space-y-3" onsubmit="submitSekotasCheckout(event)">
                    <h4 class="font-bold text-slate-900">Data Pemesan</h4>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <input name="nama_pelanggan" required maxlength="120" placeholder="Nama lengkap" class="w-full border border-slate-200 rounded-xl px-3 py-3 text-sm focus:outline-none focus:border-emerald-500">
                        <input name="no_wa_pelanggan" required maxlength="25" placeholder="Nomor kontak / HP (08...)" class="w-full border border-slate-200 rounded-xl px-3 py-3 text-sm focus:outline-none focus:border-emerald-500">
                    </div>
                    <textarea name="alamat_pengiriman" required rows="2" maxlength="1000" placeholder="Alamat pengiriman / titik pengambilan" class="w-full border border-slate-200 rounded-xl px-3 py-3 text-sm focus:outline-none focus:border-emerald-500"></textarea>
                    <textarea name="catatan" rows="2" maxlength="1000" placeholder="Catatan pesanan (opsional)" class="w-full border border-slate-200 rounded-xl px-3 py-3 text-sm focus:outline-none focus:border-emerald-500"></textarea>
                    <p class="text-xs text-slate-500">Pesanan akan dicatat sebagai satu transaksi. Setelah itu, transfer ke DANA 3901082124708893 (GEKITEMA) dan isi acuan pesanan/barang di panel pembayaran.</p>
                    <button id="sekotas-checkout-submit" type="submit" class="w-full py-3.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm cursor-pointer">Buat Pesanan</button>
                    <p id="sekotas-checkout-message" class="text-sm" role="status"></p>
                </form>
            </div>
        </div>
    </div>

    <!-- MODAL 3: PASANG DAGANGAN / KIRIM INFO WARGA -->
    <div id="post-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-lg w-full overflow-hidden shadow-2xl border border-slate-200 max-h-[92vh] flex flex-col">
            <div class="px-6 pt-6 pb-4 border-b border-slate-100 flex items-center justify-between">
                <div>
                    <h3 class="text-lg font-bold text-slate-900">Publikasikan ke Sekotas</h3>
                    <p class="text-xs text-slate-500">Kiriman Anda akan diproses ke database Sekotas.</p>
                </div>
                <button type="button" onclick="closeModal('post-modal')" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-100 transition-colors cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div class="p-6 overflow-y-auto">
                <form id="form-add-product" enctype="multipart/form-data" class="space-y-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Produk atau Jasa *</label>
                        <input type="text" id="prod-name" name="nama_item" required placeholder="Contoh: Paket Nasi Liwet Tampah / Servis AC Panggilan" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 focus:ring-2 focus:ring-emerald-600/20 text-sm outline-none">
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-semibold text-slate-700 mb-1">Kategori *</label>
                            <select id="prod-category" name="kategori" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 text-sm outline-none bg-white">
                                <option value="Kuliner & Sembako">Kuliner &amp; Sembako</option>
                                <option value="Kerajinan & Produk Lokal">Kerajinan &amp; Produk Lokal</option>
                                <option value="Jasa Harian & Kurir">Jasa Harian &amp; Kurir</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-700 mb-1">Harga (Rp) *</label>
                            <input type="number" id="prod-price" name="harga" required min="500" placeholder="Contoh: 25000" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 text-sm outline-none">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Penjual / Usaha *</label>
                            <input type="text" id="prod-seller" name="nama_penjual" required placeholder="Contoh: Dapur Bu Rina" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 text-sm outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-700 mb-1">Wilayah *</label>
                            <select id="prod-area" name="wilayah" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 text-sm outline-none bg-white">
                                <option value="Pusat Kota">Pusat Kota</option>
                                <option value="Utara">Wilayah Utara</option>
                                <option value="Selatan">Wilayah Selatan</option>
                                <option value="Barat">Wilayah Barat</option>
                                <option value="Timur">Wilayah Timur</option>
                            </select>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-semibold text-slate-700 mb-1">Nomor Kontak Aktif *</label>
                            <input type="tel" id="prod-wa" name="no_wa" required placeholder="Contoh: 081234567890" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 text-sm outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-700 mb-1">Foto Produk (Opsional)</label>
                            <input type="file" id="prod-foto" name="foto" accept="image/jpeg,image/png,image/webp" class="w-full text-xs text-slate-600 file:mr-2 file:py-2 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-emerald-50 file:text-emerald-700 hover:file:bg-emerald-100">
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Deskripsi Singkat *</label>
                        <textarea id="prod-desc" name="deskripsi" rows="2" required placeholder="Jelaskan keunggulan produk, jam buka, atau area jangkauan antar..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 text-sm outline-none"></textarea>
                    </div>

                    <button type="submit" class="w-full py-3 px-4 bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm rounded-xl shadow-sm transition-colors cursor-pointer">
                        Kirim ke Pasar Warga
                    </button>
                </form>
            </div>
        </div>
    </div>

    <!-- DATA DARI MYSQL KE JAVASCRIPT -->
    <script>
        let infoList = <?= json_encode($infoRows, JSON_UNESCAPED_UNICODE | JSON_HEX_TAG) ?>;
        let marketList = [{"id":6,"name":"Set Cangkir \u0026 Teko Keramik Tanah Liat","category":"Kerajinan \u0026 Produk Lokal","price":145000,"seller":"Gerabah Asri","area":"Barat","whatsapp":"6282124708893","image":"https:\/\/images.unsplash.com\/photo-1610701596007-11502861dcfa?auto=format\u0026fit=crop\u0026w=800\u0026q=80","desc":"Satu set berisi 1 teko dan 4 cangkir keramik glasir food-grade hasil karya perajin lokal wilayah Barat. Menjaga kehangatan teh dan kopi lebih lama."},{"id":5,"name":"Jasa Kurir Lokal \u0026 Antar Paket Sehari Sampai","category":"Jasa Harian \u0026 Kurir","price":10000,"seller":"KilatWarga Express","area":"Pusat Kota","whatsapp":"628159558893","image":"https:\/\/images.unsplash.com\/photo-1580674285054-bed31e145f59?auto=format\u0026fit=crop\u0026w=800\u0026q=80","desc":"Layanan antar dokumen, makanan, dan paket UMKM dalam kota. Tarif flat mulai Rp 10.000 jarak dekat, amanah, dan bisa bayar di tempat (COD)."},{"id":4,"name":"Kopi Arabika Gunung Lokal 250gr (Sangrai Medium)","category":"Kuliner \u0026 Sembako","price":65000,"seller":"Kedai Sangrai Warga","area":"Utara","whatsapp":"6282124708893","image":"https:\/\/images.unsplash.com\/photo-1559525839-b184a4d698c7?auto=format\u0026fit=crop\u0026w=800\u0026q=80","desc":"Biji kopi pilihan dari kebun dataran tinggi setempat. Tersedia dalam bentuk biji utuh (whole bean) atau giling halus\/sedang sesuai alat seduh Anda."},{"id":3,"name":"Tas Anyaman Bambu \u0026 Rotan Buatan Tangan","category":"Kerajinan \u0026 Produk Lokal","price":115000,"seller":"Kriya Nusantara","area":"Timur","whatsapp":"6282124708893","image":"https:\/\/images.unsplash.com\/photo-1590874103328-eac38a683ce7?auto=format\u0026fit=crop\u0026w=800\u0026q=80","desc":"Tas anyaman halus dengan lapisan kain katun di bagian dalam. Cocok untuk belanja harian, hampers lebaran, maupun suvenir khas daerah. Menerima pesanan custom."},{"id":2,"name":"Paket Sambal Roa \u0026 Lauk Kering Rumahan (3 Botol)","category":"Kuliner \u0026 Sembako","price":55000,"seller":"Dapur Mbok Darmi","area":"Pusat Kota","whatsapp":"6282124708893","image":"https:\/\/images.unsplash.com\/photo-1596040033229-a9821ebd058d?auto=format\u0026fit=crop\u0026w=800\u0026q=80","desc":"Dibuat segar setiap pagi dengan cabai pilihan dan ikan asap berkualitas. Tahan hingga 3 minggu di suhu ruang, praktis untuk stok lauk keluarga atau bekal perjalanan."},{"id":1,"name":"Beras Pandan Wangi Organik 5kg (Panen Petani Lokal)","category":"Kuliner \u0026 Sembako","price":74000,"seller":"Tani Sejahtera","area":"Selatan","whatsapp":"628159558893","image":"https:\/\/images.unsplash.com\/photo-1586201375761-83865001e31c?auto=format\u0026fit=crop\u0026w=800\u0026q=80","desc":"Beras pulen wangi alami tanpa pemutih dan pengawet, langsung dari penggilingan petani lokal. Gratis ongkir untuk area Selatan dan Pusat Kota minimal pembelian 2 karung."}];
        let serviceDirectory = <?= json_encode($serviceRows, JSON_UNESCAPED_UNICODE | JSON_HEX_TAG) ?>;
        let commentsList = <?= json_encode($commentRows, JSON_UNESCAPED_UNICODE | JSON_HEX_TAG) ?>;

        // Keranjang disimpan pada browser; data produk tetap divalidasi ulang oleh server saat checkout.
        let sekotasCart = {};
        let activeCartProductId = null;
        try { sekotasCart = JSON.parse(localStorage.getItem('sekotas_market_cart') || '{}') || {}; } catch (_) { sekotasCart = {}; }

        function setTextSafe(id, value) {
            const el = document.getElementById(id);
            if (el) {
                el.textContent = value;
            }
        }

        function saveSekotasCart() {
            localStorage.setItem('sekotas_market_cart', JSON.stringify(sekotasCart));
            updateSekotasCartCount();
        }
        function updateSekotasCartCount() {
            const count = Object.values(sekotasCart).reduce((sum, qty) => sum + Math.max(0, Number(qty) || 0), 0);
            const el = document.getElementById('sekotas-cart-count'); if (el) el.textContent = count;
        }
        function addToCart(id) {
            const item = marketList.find(p => Number(p.id) === Number(id));
            if (!item) return;
            sekotasCart[id] = Math.min(99, (Number(sekotasCart[id]) || 0) + 1);
            saveSekotasCart(); showToast(item.name + ' ditambahkan ke keranjang.');
        }
        function addCurrentProductToCart() {
            if (activeCartProductId !== null) addToCart(activeCartProductId);
        }
        function changeCartQty(id, delta) {
            const next = (Number(sekotasCart[id]) || 0) + delta;
            if (next <= 0) delete sekotasCart[id]; else sekotasCart[id] = Math.min(99, next);
            saveSekotasCart(); renderSekotasCart();
        }
        function removeCartItem(id) { delete sekotasCart[id]; saveSekotasCart(); renderSekotasCart(); }
        function renderSekotasCart() {
            const holder = document.getElementById('sekotas-cart-items');
            const subtotalEl = document.getElementById('sekotas-cart-subtotal');
            if (!holder || !subtotalEl) return;
            let subtotal = 0; const rows = [];
            Object.entries(sekotasCart).forEach(([id, qty]) => {
                const item = marketList.find(p => Number(p.id) === Number(id));
                if (!item || Number(qty) < 1) return;
                const line = Number(item.price) * Number(qty); subtotal += line;
                rows.push(`<div class="flex items-center gap-3 border border-slate-100 rounded-xl p-3"><div class="min-w-0 flex-1"><p class="font-bold text-sm text-slate-900 truncate">${escapeHTML(item.name)}</p><p class="text-xs text-slate-500">${escapeHTML(item.seller)} · ${formatRupiah(item.price)}</p></div><div class="flex items-center gap-2"><button type="button" onclick="changeCartQty(${Number(id)},-1)" class="w-7 h-7 rounded-lg bg-slate-100 cursor-pointer">−</button><span class="text-sm font-bold">${Number(qty)}</span><button type="button" onclick="changeCartQty(${Number(id)},1)" class="w-7 h-7 rounded-lg bg-slate-100 cursor-pointer">+</button><button type="button" onclick="removeCartItem(${Number(id)})" class="ml-1 text-rose-600 text-xs font-semibold cursor-pointer">Hapus</button></div></div>`);
            });
            holder.innerHTML = rows.length ? rows.join('') : '<p class="text-sm text-slate-500 py-3">Keranjang masih kosong. Tambahkan produk dari Pasar Warga.</p>';
            subtotalEl.textContent = formatRupiah(subtotal);
            const submit = document.getElementById('sekotas-checkout-submit');
            if (submit) {
                submit.disabled = rows.length === 0;
                submit.textContent = 'Buat Pesanan';
                submit.classList.toggle('opacity-50', rows.length === 0);
            }
        }
        function openCartModal() { renderSekotasCart(); openModal('sekotas-cart-modal'); refreshIcons(); }

        async function submitSekotasCheckout(event) {
            event.preventDefault();
            const message = document.getElementById('sekotas-checkout-message');
            const button = document.getElementById('sekotas-checkout-submit');
            const items = Object.entries(sekotasCart)
                .map(([id, qty]) => ({ id: Number(id), jumlah: Number(qty) }))
                .filter(row => row.id > 0 && row.jumlah > 0);

            if (!items.length) {
                if (message) {
                    message.className = 'text-sm text-rose-600 font-medium';
                    message.textContent = 'Keranjang masih kosong.';
                }
                return;
            }

            const form = event.currentTarget;
            const payload = Object.fromEntries(new FormData(form).entries());
            payload.items = items;

            if (button) {
                button.disabled = true;
                button.textContent = 'Menyimpan pesanan...';
            }
            if (message) {
                message.className = 'text-sm text-slate-600';
                message.textContent = '';
            }

            try {
                const response = await fetch('api/checkout.php', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                const result = await response.json();
                if (!response.ok || !result.success) {
                    throw new Error(result.message || 'Pesanan gagal disimpan.');
                }

                const buyerPhone = String(payload.no_wa_pelanggan || '').trim();
                sekotasCart = {};
                saveSekotasCart();
                renderSekotasCart();
                form.reset();

                if (message) {
                    const orderRef = result.no_pesanan
                        ? `<span class="inline-block px-2 py-0.5 rounded bg-emerald-100 text-emerald-900 font-extrabold tracking-wide">${escapeHTML(result.no_pesanan)}</span>`
                        : '<span class="font-bold">TERCATAT</span>';
                    message.className = 'text-sm text-emerald-700 font-semibold leading-relaxed';
                    message.innerHTML = `"SCREEN SHOOT" KODE PESANAN ANDA : ${orderRef} , Lakukan Pembayaran Ke DANA 3901082124708893 (GEKITEMA) . Kirim bukti pembayaran dengan meyertakan KODE PESANAN . Form Bukti Pembayaran terletak halaman paling bawah website sekotas`;
                }
                if (button) {
                    button.textContent = 'Buat Pesanan';
                    button.disabled = false;
                }

                setTextSafe('sekotas-payment-order', result.no_pesanan || '');
                setTextSafe('sekotas-payment-total', typeof result.total === 'number' ? formatRupiah(result.total) : '');

                const proofPhoneEl = document.getElementById('sekotas-proof-phone');
                const proofOrderEl = document.getElementById('sekotas-proof-order');
                const paymentPanel = document.getElementById('sekotas-payment-panel');

                if (proofPhoneEl && buyerPhone) proofPhoneEl.value = buyerPhone;
                if (proofOrderEl && !proofOrderEl.value.trim()) {
                    proofOrderEl.placeholder = 'Tulis nama, jenis & jumlah barang untuk transfer DANA';
                }
                if (paymentPanel) {
                    paymentPanel.classList.remove('hidden');
                    paymentPanel.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
                }
            } catch (error) {
                if (message) {
                    message.className = 'text-sm text-rose-600 font-medium';
                    message.textContent = (error && error.message) ? error.message : 'Terjadi kesalahan.';
                }
                if (button) {
                    button.disabled = false;
                    button.textContent = 'Buat Pesanan';
                }
            }
        }

        const defaultCategoryImages = {
            "Kuliner & Sembako": "https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=800&q=80",
            "Kerajinan & Produk Lokal": "https://images.unsplash.com/photo-1459411552884-841db9b3cc2a?auto=format&fit=crop&w=800&q=80",
            "Jasa Harian & Kurir": "https://images.unsplash.com/photo-1521791136064-7986c2920216?auto=format&fit=crop&w=800&q=80"
        };

        const defaultBeritaFoto = 'uploads/berita/foto_berita.jpg';
        const fallbackBeritaFoto = 'uploads/berita/foto_berita.jpg';

        function resolveBeritaFoto(item) {
            const raw = item && item.foto_berita ? String(item.foto_berita).trim() : '';
            if (!raw) return defaultBeritaFoto;
            if (raw.startsWith('http://') || raw.startsWith('https://') || raw.startsWith('uploads/')) {
                return raw;
            }
            return 'uploads/berita/' + raw;
        }

        let currentArea = "Semua Area";
        let currentCategory = "Semua";
        let currentSearch = "";
        let activeInfoDetail = null;
        let openReplyBoxId = null;

        function refreshIcons() {
            if (window.lucide && typeof window.lucide.createIcons === 'function') {
                window.lucide.createIcons();
            }
        }

        function escapeHTML(str) {
            return String(str ?? '')
                .replace(/&/g, "&amp;")
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;")
                .replace(/"/g, "&quot;")
                .replace(/'/g, "&#039;");
        }

        function formatRupiah(number) {
            return new Intl.NumberFormat('id-ID', {
                style: 'currency',
                currency: 'IDR',
                minimumFractionDigits: 0
            }).format(Number(number) || 0);
        }

        function getCategoryBadgeStyle(category) {
            switch (category) {
                case "Lalu Lintas & Jalan": return "bg-amber-100 text-amber-800 border-amber-200";
                case "Layanan Publik": return "bg-sky-100 text-sky-800 border-sky-200";
                case "Agenda & Bazar": return "bg-emerald-100 text-emerald-800 border-emerald-200";
                case "Cuaca & Siaga": return "bg-rose-100 text-rose-800 border-rose-200";
                default: return "bg-slate-100 text-slate-800 border-slate-200";
            }
        }

        function showToast(message) {
            const container = document.getElementById('toast-container');
            if (!container) return;
            const toast = document.createElement('div');
            toast.className = "pointer-events-auto flex items-center gap-2.5 bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-xl shadow-lg border border-slate-700 transition-all duration-300 translate-y-2 opacity-0";
            toast.innerHTML = `<i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-400 shrink-0"></i><span>${escapeHTML(message)}</span>`;
            container.appendChild(toast);
            refreshIcons();
            requestAnimationFrame(() => toast.classList.remove('translate-y-2', 'opacity-0'));
            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3200);
        }

        function renderInfoSection() {
            const grid = document.getElementById('info-grid');
            const empty = document.getElementById('info-empty');
            if (!grid || !empty) return;

            const filtered = infoList.filter(item => {
                const matchArea = currentArea === "Semua Area" || item.area === currentArea;
                const q = currentSearch.toLowerCase();
                const matchSearch = !q ||
                    item.title.toLowerCase().includes(q) ||
                    item.summary.toLowerCase().includes(q) ||
                    item.category.toLowerCase().includes(q) ||
                    item.area.toLowerCase().includes(q);
                return matchArea && matchSearch;
            });

            if (filtered.length === 0) {
                grid.innerHTML = '';
                empty.classList.remove('hidden');
                return;
            }
            empty.classList.add('hidden');
            grid.innerHTML = filtered.map(item => {
                const fotoSrc = resolveBeritaFoto(item);
                return `
                <article class="bg-white border border-slate-200/90 hover:border-emerald-500/60 rounded-2xl overflow-hidden flex flex-col justify-between shadow-sm hover:shadow-md transition-all group">
                    <div>
                        <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
                            <img
                                src="${escapeHTML(fotoSrc)}"
                                alt="${escapeHTML(item.title)}"
                                onerror="this.onerror=null;this.src='${fallbackBeritaFoto}';"
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            >
                        </div>
                        <div class="p-5 pb-0">
                            <div class="flex items-center justify-between gap-2 mb-3">
                                <span class="px-2.5 py-1 rounded-lg text-[11px] font-semibold border ${getCategoryBadgeStyle(item.category)}">
                                    ${escapeHTML(item.category)}
                                </span>
                                <span class="text-[11px] text-slate-400 font-medium">${escapeHTML(item.time)}</span>
                            </div>
                            <h3 class="text-base font-bold text-slate-900 group-hover:text-emerald-700 transition-colors leading-snug mb-2">
                                ${escapeHTML(item.title)}
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 line-clamp-3 leading-relaxed">
                                ${escapeHTML(item.summary)}
                            </p>
                        </div>
                    </div>
                    <div class="p-5 pt-4 mt-4 border-t border-slate-100 flex items-center justify-between gap-2">
                        <span class="inline-flex items-center gap-1 text-xs font-medium text-slate-500">
                            <i data-lucide="map-pin" class="w-3.5 h-3.5 text-emerald-600"></i>
                            ${escapeHTML(item.area)}
                        </span>
                        <button type="button" onclick="openInfoDetail(${Number(item.id)})" class="text-xs font-bold text-emerald-700 hover:text-emerald-800 inline-flex items-center gap-1 cursor-pointer">
                            Baca Selengkapnya <i data-lucide="chevron-right" class="w-3.5 h-3.5"></i>
                        </button>
                    </div>
                </article>
            `;
            }).join('');
            refreshIcons();
        }

        function renderMarketSection() {
            const grid = document.getElementById('market-grid');
            const empty = document.getElementById('market-empty');
            if (!grid || !empty) return;

            const filtered = marketList.filter(item => {
                const matchArea = currentArea === "Semua Area" || item.area === currentArea;
                const matchCat = currentCategory === "Semua" || item.category === currentCategory;
                const q = currentSearch.toLowerCase();
                const matchSearch = !q ||
                    item.name.toLowerCase().includes(q) ||
                    item.desc.toLowerCase().includes(q) ||
                    item.seller.toLowerCase().includes(q) ||
                    item.category.toLowerCase().includes(q) ||
                    item.area.toLowerCase().includes(q);
                return matchArea && matchCat && matchSearch;
            });

            if (filtered.length === 0) {
                grid.innerHTML = '';
                empty.classList.remove('hidden');
                return;
            }
            empty.classList.add('hidden');
            grid.innerHTML = filtered.map(item => {
                const formattedPrice = formatRupiah(item.price);
                const imgSrc = item.image || defaultCategoryImages[item.category] || defaultCategoryImages["Kuliner & Sembako"];

                return `
                <div class="bg-white border border-slate-200/90 hover:border-emerald-500/60 rounded-2xl overflow-hidden flex flex-col justify-between shadow-sm hover:shadow-md transition-all group">
                    <div>
                        <div class="relative h-48 bg-slate-100 overflow-hidden">
                            <img src="${escapeHTML(imgSrc)}" alt="${escapeHTML(item.name)}" onerror="this.src='https://placehold.co/600x400/e2e8f0/475569?text=Produk+Warga'" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                            <span class="absolute top-3 left-3 px-2.5 py-1 rounded-lg bg-slate-900/80 backdrop-blur-sm text-white text-[11px] font-semibold">
                                ${escapeHTML(item.category)}
                            </span>
                        </div>
                        <div class="p-5">
                            <div class="flex items-center justify-between gap-2 text-xs text-slate-500 mb-1.5">
                                <span class="font-semibold text-slate-700 truncate">${escapeHTML(item.seller)}</span>
                                <span class="inline-flex items-center gap-1 shrink-0 text-emerald-700 font-medium">
                                    <i data-lucide="map-pin" class="w-3 h-3"></i> ${escapeHTML(item.area)}
                                </span>
                            </div>
                            <h3 class="text-base font-bold text-slate-900 leading-snug mb-2 line-clamp-2">${escapeHTML(item.name)}</h3>
                            <p class="text-lg font-extrabold text-emerald-600">${formattedPrice}</p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-2 flex items-center gap-2">
                        <button type="button" onclick="addToCart(${Number(item.id)})" class="flex-1 py-2.5 px-3 bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-bold rounded-xl shadow-sm inline-flex items-center justify-center gap-1.5 transition-colors cursor-pointer">
                            <i data-lucide="shopping-basket" class="w-4 h-4"></i> Tambah ke Keranjang
                        </button>
                        <button type="button" onclick="openProductDetail(${Number(item.id)})" class="py-2.5 px-3.5 bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-semibold rounded-xl transition-colors cursor-pointer">
                            Detail
                        </button>
                    </div>
                </div>`;
            }).join('');
            refreshIcons();
        }

        function formatPhoneDisplay(rawPhone) {
            const digits = String(rawPhone ?? '').replace(/\D+/g, '');
            if (!digits) return '-';
            return digits.startsWith('62') ? '0' + digits.slice(2) : digits;
        }

        function normalizeServiceIcon(rawIcon) {
            const allowedIcons = ['wrench', 'wind', 'truck', 'hammer', 'phone-call', 'bike', 'sparkles', 'shield-check'];
            const clean = String(rawIcon ?? '').trim().toLowerCase();
            return allowedIcons.includes(clean) ? clean : 'wrench';
        }

        function renderServiceDirectory() {
            const grid = document.getElementById('service-directory-grid');
            if (!grid) return;

            if (!Array.isArray(serviceDirectory) || serviceDirectory.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full border border-dashed border-slate-200 rounded-2xl p-6 text-center text-xs sm:text-sm text-slate-500">
                        Belum ada data direktori jasa yang berstatus tayang.
                    </div>
                `;
                refreshIcons();
                return;
            }

            grid.innerHTML = serviceDirectory.map(srv => {
                const digits = String(srv.phone ?? '').replace(/\D+/g, '');
                const waNumber = digits.startsWith('0') ? '62' + digits.slice(1) : digits;
                const displayPhone = formatPhoneDisplay(digits);
                const waText = encodeURIComponent(`Halo, saya ingin menghubungi jasa ${srv.name || ''} melalui SEKOTAS.`);
                const waHref = waNumber ? `https://wa.me/${waNumber}?text=${waText}` : '#';
                const iconName = normalizeServiceIcon(srv.icon);
                const badgeText = srv.badge || 'Siaga Cepat';

                return `
                <div class="border border-slate-200 hover:border-emerald-500/60 rounded-2xl p-4 flex flex-col justify-between bg-slate-50/50 hover:bg-white transition-all">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <div class="w-9 h-9 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center">
                                <i data-lucide="${escapeHTML(iconName)}" class="w-4 h-4"></i>
                            </div>
                            <span class="px-2 py-0.5 rounded-md bg-slate-200/70 text-slate-700 text-[11px] font-semibold">${escapeHTML(badgeText)}</span>
                        </div>
                        <h3 class="text-sm font-bold text-slate-900 leading-snug">${escapeHTML(srv.name)}</h3>
                        <p class="text-xs text-slate-600 mt-1">${escapeHTML(srv.role)}</p>
                        <p class="text-[11px] text-slate-500 mt-2 flex items-center gap-1">
                            <i data-lucide="map-pin" class="w-3 h-3 text-emerald-600"></i> ${escapeHTML(srv.area)}
                        </p>
                        <p class="text-xs font-semibold text-slate-800 mt-2 flex items-center gap-1.5">
                            <i data-lucide="phone" class="w-3.5 h-3.5 text-emerald-600"></i>
                            <span>WA: ${escapeHTML(displayPhone)}</span>
                        </p>
                    </div>
                    <a href="${escapeHTML(waHref)}"
                       target="_blank" rel="noopener noreferrer"
                       class="mt-4 w-full inline-flex items-center justify-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold py-2.5 rounded-xl transition-all">
                        <i data-lucide="message-circle" class="w-4 h-4"></i>
                        Hubungi via WhatsApp
                    </a>
                </div>`;
            }).join('');
            refreshIcons();
        }

        function renderCommentsSection() {
            const listEl = document.getElementById('comments-list');
            const emptyEl = document.getElementById('comments-empty');
            const totalEl = document.getElementById('comment-total-count');
            if (!listEl || !emptyEl) return;

            const filtered = commentsList.filter(c => {
                const matchArea = currentArea === "Semua Area" || c.area === currentArea;
                const q = currentSearch.toLowerCase();
                const matchSearch = !q ||
                    c.author.toLowerCase().includes(q) ||
                    c.text.toLowerCase().includes(q) ||
                    c.area.toLowerCase().includes(q) ||
                    c.replies.some(r => r.author.toLowerCase().includes(q) || r.text.toLowerCase().includes(q));
                return matchArea && matchSearch;
            });

            if (totalEl) totalEl.textContent = commentsList.length;
            if (filtered.length === 0) {
                listEl.innerHTML = '';
                emptyEl.classList.remove('hidden');
                return;
            }
            emptyEl.classList.add('hidden');
            listEl.innerHTML = filtered.map(c => {
                const isReplyOpen = openReplyBoxId === c.id;
                const repliesHTML = c.replies.length > 0 ? `
                    <div class="mt-3.5 pl-4 border-l-2 border-emerald-200 space-y-2.5">
                        ${c.replies.map(r => `
                            <div class="bg-slate-50 rounded-xl p-3 border border-slate-100">
                                <div class="flex items-center justify-between gap-2 mb-1">
                                    <span class="text-xs font-bold text-slate-800">${escapeHTML(r.author)}</span>
                                    <span class="text-[11px] text-slate-400">${escapeHTML(r.time)}</span>
                                </div>
                                <p class="text-xs text-slate-600 leading-relaxed">${escapeHTML(r.text)}</p>
                            </div>
                        `).join('')}
                    </div>` : '';

                const replyFormHTML = isReplyOpen ? `
                    <form onsubmit="submitReply(event, ${Number(c.id)})" class="mt-3 pt-3 border-t border-slate-100 space-y-2.5">
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                            <input type="text" id="reply-author-${Number(c.id)}" required placeholder="Nama Anda *" class="sm:col-span-1 px-3 py-2 rounded-xl border border-slate-300 focus:border-emerald-600 text-xs outline-none">
                            <input type="text" id="reply-text-${Number(c.id)}" required placeholder="Tulis balasan singkat... *" class="sm:col-span-2 px-3 py-2 rounded-xl border border-slate-300 focus:border-emerald-600 text-xs outline-none">
                        </div>
                        <div class="flex items-center justify-end gap-2">
                            <button type="button" onclick="toggleReplyBox(${Number(c.id)})" class="px-3 py-1.5 rounded-lg text-xs font-medium text-slate-500 hover:bg-slate-100 cursor-pointer">Batal</button>
                            <button type="submit" class="px-3.5 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold cursor-pointer">Kirim Balasan</button>
                        </div>
                    </form>` : '';

                return `
                <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm">
                    <div class="flex items-start justify-between gap-3">
                        <div class="flex items-center gap-3">
                            <div class="w-9 h-9 rounded-full bg-emerald-100 text-emerald-800 font-bold text-sm flex items-center justify-center shrink-0">
                                ${escapeHTML(c.author.charAt(0).toUpperCase())}
                            </div>
                            <div>
                                <div class="text-sm font-bold text-slate-900">${escapeHTML(c.author)}</div>
                                <div class="flex items-center gap-2 text-[11px] text-slate-500">
                                    <span class="inline-flex items-center gap-1 text-emerald-700 font-medium">
                                        <i data-lucide="map-pin" class="w-3 h-3"></i> ${escapeHTML(c.area)}
                                    </span>
                                    <span>&bull;</span>
                                    <span>${escapeHTML(c.time)}</span>
                                </div>
                            </div>
                        </div>
                        <button type="button" onclick="toggleReplyBox(${Number(c.id)})" class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg text-xs font-semibold text-slate-600 hover:text-emerald-700 hover:bg-emerald-50 transition-colors cursor-pointer">
                            <i data-lucide="corner-down-right" class="w-3.5 h-3.5"></i>
                            <span>Balas (${c.replies.length})</span>
                        </button>
                    </div>
                    <p class="text-sm text-slate-700 leading-relaxed mt-3">${escapeHTML(c.text)}</p>
                    ${repliesHTML}
                    ${replyFormHTML}
                </div>`;
            }).join('');
            refreshIcons();
        }

        function toggleReplyBox(commentId) {
            openReplyBoxId = (openReplyBoxId === commentId) ? null : commentId;
            renderCommentsSection();
        }

        async function submitReply(event, commentId) {
            event.preventDefault();
            const authorInput = document.getElementById(`reply-author-${commentId}`);
            const textInput = document.getElementById(`reply-text-${commentId}`);
            const targetComment = commentsList.find(c => Number(c.id) === Number(commentId));
            if (!targetComment || !authorInput.value.trim() || !textInput.value.trim()) return;

            const fd = new FormData();
            fd.append('parent_id', String(commentId));
            fd.append('wilayah', targetComment.area);
            fd.append('nama_warga', authorInput.value.trim());
            fd.append('komentar', textInput.value.trim());

            try {
                const res = await fetch('api/simpan_komentar.php', { method: 'POST', body: fd });
                const data = await res.json();
                if (!res.ok || !data.success) {
                    showToast(data.message || 'Gagal menyimpan balasan.');
                    return;
                }
                openReplyBoxId = null;
                renderCommentsSection();
                showToast(data.message || 'Balasan terkirim dan menunggu moderasi admin.');
            } catch (_) {
                showToast('Gagal menghubungi server. Balasan belum tersimpan.');
            }
        }

        function renderAll() {
            renderInfoSection();
            renderMarketSection();
            renderCommentsSection();
        }

        document.querySelectorAll('.area-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.area-btn').forEach(b => {
                    b.classList.remove('bg-emerald-600', 'text-white', 'font-semibold', 'shadow-sm');
                    b.classList.add('bg-slate-800', 'text-slate-300', 'font-medium');
                });
                btn.classList.remove('bg-slate-800', 'text-slate-300', 'font-medium');
                btn.classList.add('bg-emerald-600', 'text-white', 'font-semibold', 'shadow-sm');
                currentArea = btn.getAttribute('data-area');
                renderAll();
            });
        });

        document.querySelectorAll('.cat-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.cat-btn').forEach(b => {
                    b.classList.remove('bg-slate-900', 'text-white', 'font-semibold');
                    b.classList.add('bg-white', 'border', 'border-slate-200', 'text-slate-700', 'font-medium');
                });
                btn.classList.remove('bg-white', 'border', 'border-slate-200', 'text-slate-700', 'font-medium');
                btn.classList.add('bg-slate-900', 'text-white', 'font-semibold');
                currentCategory = btn.getAttribute('data-category');
                renderMarketSection();
            });
        });

        const searchDesktop = document.getElementById('search-input-desktop');
        const searchMobile = document.getElementById('search-input-mobile');
        const clearDesktop = document.getElementById('clear-search-desktop');
        const clearMobile = document.getElementById('clear-search-mobile');

        function handleSearchInput(value) {
            currentSearch = value.trim();
            if (searchDesktop) searchDesktop.value = value;
            if (searchMobile) searchMobile.value = value;
            if (clearDesktop) clearDesktop.classList.toggle('hidden', currentSearch.length === 0);
            if (clearMobile) clearMobile.classList.toggle('hidden', currentSearch.length === 0);
            renderAll();
        }

        if (searchDesktop) searchDesktop.addEventListener('input', (e) => handleSearchInput(e.target.value));
        if (searchMobile) searchMobile.addEventListener('input', (e) => handleSearchInput(e.target.value));
        if (clearDesktop) clearDesktop.addEventListener('click', () => handleSearchInput(''));
        if (clearMobile) clearMobile.addEventListener('click', () => handleSearchInput(''));

        function resetAllFilters() {
            currentArea = "Semua Area";
            currentCategory = "Semua";
            handleSearchInput('');
            document.querySelectorAll('.area-btn').forEach((b, idx) => {
                b.className = idx === 0
                    ? "area-btn active px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-emerald-600 text-white shadow-sm transition-all cursor-pointer shrink-0"
                    : "area-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-slate-800 text-slate-300 hover:bg-slate-700 hover:text-white transition-all cursor-pointer shrink-0";
            });
            document.querySelectorAll('.cat-btn').forEach((b, idx) => {
                b.className = idx === 0
                    ? "cat-btn active px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-900 text-white transition-all cursor-pointer shrink-0"
                    : "cat-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white border border-slate-200 text-slate-700 hover:border-emerald-500 hover:text-emerald-700 transition-all cursor-pointer shrink-0";
            });
            renderAll();
        }

        function openModal(id) {
            const modal = document.getElementById(id);
            if (!modal) return;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }

        function closeModal(id) {
            const modal = document.getElementById(id);
            if (!modal) return;
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = '';
        }

        function openSekotasHeadline() {
            openModal('sekotas-headline-modal');
            refreshIcons();
        }

        function closeSekotasHeadline() {
            closeModal('sekotas-headline-modal');
        }

        ['sekotas-headline-modal', 'info-detail-modal', 'product-detail-modal', 'sekotas-cart-modal', 'post-modal'].forEach(id => {
            const el = document.getElementById(id);
            if (el) {
                el.addEventListener('click', (e) => {
                    if (e.target.id === id) closeModal(id);
                });
            }
        });

        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                ['sekotas-headline-modal', 'info-detail-modal', 'product-detail-modal', 'sekotas-cart-modal', 'post-modal'].forEach(id => {
                    const modal = document.getElementById(id);
                    if (modal && !modal.classList.contains('hidden')) {
                        closeModal(id);
                    }
                });
            }
        });

        function formatInfoParagraphs(rawText) {
            const normalized = String(rawText ?? '')
                .replace(/\r\n/g, '\n')
                .replace(/\r/g, '\n')
                .trim();

            if (!normalized) {
                return '<p class="text-slate-500 italic">Belum ada detail tambahan untuk kabar ini.</p>';
            }

            const paragraphs = normalized.split(/\n\s*\n+/);
            return paragraphs
                .map((para) => {
                    const safeLines = para
                        .trim()
                        .split('\n')
                        .map((line) => escapeHTML(line.trim()))
                        .filter(Boolean)
                        .join('<br>');
                    return safeLines ? `<p>${safeLines}</p>` : '';
                })
                .filter(Boolean)
                .join('');
        }

        function openInfoDetail(id) {
            const item = infoList.find(i => Number(i.id) === Number(id));
            if (!item) return;
            activeInfoDetail = item;

            const tagEl = document.getElementById('modal-info-tag');
            const imgEl = document.getElementById('modal-info-img');
            const titleEl = document.getElementById('modal-info-title');
            const areaEl = document.getElementById('modal-info-area');
            const timeEl = document.getElementById('modal-info-time');
            const authorEl = document.getElementById('modal-info-author');
            const bodyEl = document.getElementById('modal-info-body');

            if (tagEl) tagEl.textContent = item.category || 'Info Daerah';
            if (imgEl) {
                imgEl.src = resolveBeritaFoto(item);
                imgEl.alt = item.title || 'Foto Berita';
            }
            if (titleEl) titleEl.textContent = item.title || 'Detail Kabar';
            if (areaEl) areaEl.textContent = item.area || 'Kota Tasikmalaya';
            if (timeEl) timeEl.textContent = item.time || '';
            if (authorEl) authorEl.textContent = item.author || 'Warga Sekotas';

            const isi = String(item.content || item.summary || '').trim();
            if (bodyEl) {
                bodyEl.innerHTML = formatInfoParagraphs(isi);
                bodyEl.scrollTop = 0;
            }

            openModal('info-detail-modal');
            refreshIcons();
        }

        function shareCurrentInfo() {
            if (!activeInfoDetail) return;
            const shareText = `[Info Sekotas - ${activeInfoDetail.area}] ${activeInfoDetail.title}\n\n${activeInfoDetail.content || activeInfoDetail.summary}`;
            if (navigator.clipboard && navigator.clipboard.writeText) {
                navigator.clipboard.writeText(shareText)
                    .then(() => showToast('Ringkasan info berhasil disalin ke papan klip!'))
                    .catch(() => copyFallback(shareText));
            } else {
                copyFallback(shareText);
            }
        }

        function copyFallback(text) {
            const tempInput = document.createElement('textarea');
            tempInput.value = text;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);
            showToast('Ringkasan info berhasil disalin ke papan klip!');
        }

        function openProductDetail(id) {
            activeCartProductId = Number(id);
            const item = marketList.find(p => Number(p.id) === Number(id));
            if (!item) return;
            const formattedPrice = formatRupiah(item.price);
            const imgSrc = item.image || defaultCategoryImages[item.category] || defaultCategoryImages["Kuliner & Sembako"];
            document.getElementById('modal-prod-img').src = imgSrc;
            document.getElementById('modal-prod-cat').textContent = item.category;
            document.getElementById('modal-prod-title').textContent = item.name;
            document.getElementById('modal-prod-price').textContent = formattedPrice;
            document.getElementById('modal-prod-desc').textContent = item.desc;
            document.getElementById('modal-prod-seller').textContent = item.seller;
            document.getElementById('modal-prod-area').textContent = item.area;
            openModal('product-detail-modal');
            refreshIcons();
        }

        function openPostModal() {
            openModal('post-modal');
            refreshIcons();
        }

        document.getElementById('form-add-product').addEventListener('submit', async (e) => {
            e.preventDefault();
            const formEl = e.target;
            const fd = new FormData(formEl);

            try {
                const res = await fetch('api/simpan_produk.php', { method: 'POST', body: fd });
                const data = await res.json();
                if (!res.ok || !data.success) {
                    showToast(data.message || 'Gagal menyimpan produk.');
                    return;
                }
                if (data.item && data.item.status === 'tayang') {
                    marketList.unshift(data.item);
                    renderMarketSection();
                }
                formEl.reset();
                closeModal('post-modal');
                showToast(data.message || 'Produk/Jasa terkirim dan menunggu moderasi admin.');
            } catch (_) {
                showToast('Gagal menghubungi server. Produk/Jasa belum tersimpan.');
            }
        });

        document.getElementById('form-kata-warga').addEventListener('submit', async (e) => {
            e.preventDefault();
            const formEl = e.target;
            const fd = new FormData(formEl);

            try {
                const res = await fetch('api/simpan_komentar.php', { method: 'POST', body: fd });
                const data = await res.json();
                if (!res.ok || !data.success) {
                    showToast(data.message || 'Gagal mengirim komentar.');
                    return;
                }
                formEl.reset();
                showToast(data.message || 'Komentar terkirim dan menunggu moderasi admin.');
            } catch (_) {
                showToast('Gagal menghubungi server. Komentar belum tersimpan.');
            }
        });

        window.addEventListener('DOMContentLoaded', () => {
            renderAll();
            renderServiceDirectory();
            updateSekotasCartCount();
            refreshIcons();
        });
    </script>
    <script>
        (function () {
            const prayerTimeEl = document.getElementById('tasik-prayer-time');
            const prayerNameEl = document.getElementById('tasik-prayer-name');
            const clockEl = document.getElementById('tasik-live-clock');
            const dateEl = document.getElementById('tasik-live-date');

            const namaHari = ['Min', 'Sen', 'Sel', 'Rab', 'Kam', 'Jum', 'Sab'];
            const namaBulan = ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'];

            function updateClockAndDate() {
                const now = new Date();
                const jam = String(now.getHours()).padStart(2, '0');
                const menit = String(now.getMinutes()).padStart(2, '0');
                if (clockEl) clockEl.textContent = `${jam}:${menit}`;

                const hari = namaHari[now.getDay()];
                const tgl = now.getDate();
                const bln = namaBulan[now.getMonth()];
                const thn = now.getFullYear();
                if (dateEl) dateEl.textContent = `${hari}, ${tgl} ${bln} ${thn}`;
            }
            updateClockAndDate();
            setInterval(updateClockAndDate, 15000);

            async function loadTasikWeather() {
                const tempEl = document.getElementById('tasik-weather-temp');
                const wDescEl = document.getElementById('tasik-weather-desc');

                if (!tempEl || !wDescEl) return;

                try {
                    const url = 'https://api.open-meteo.com/v1/forecast?latitude=-7.3274&longitude=108.2207&current=temperature_2m,weather_code&timezone=Asia%2FJakarta';
                    const response = await fetch(url);
                    if (!response.ok) {
                        throw new Error('Gagal mengambil data cuaca');
                    }

                    const data = await response.json();
                    const temperature = data.current.temperature_2m;
                    const weatherCode = data.current.weather_code;

                    const weatherDescriptions = {
                        0: 'Cerah',
                        1: 'Cerah berawan',
                        2: 'Berawan sebagian',
                        3: 'Berawan',
                        45: 'Berkabut',
                        48: 'Kabut tebal',
                        51: 'Gerimis ringan',
                        53: 'Gerimis',
                        55: 'Gerimis lebat',
                        61: 'Hujan ringan',
                        63: 'Hujan sedang',
                        65: 'Hujan lebat',
                        71: 'Salju ringan',
                        73: 'Salju sedang',
                        75: 'Salju lebat',
                        80: 'Hujan lokal',
                        81: 'Hujan sedang',
                        82: 'Hujan deras',
                        95: 'Hujan petir',
                        96: 'Hujan petir dan es',
                        99: 'Hujan petir dan es lebat'
                    };

                    tempEl.textContent = Math.round(temperature) + '°C';
                    wDescEl.textContent = weatherDescriptions[weatherCode] || 'Kondisi cuaca diperbarui';
                } catch (error) {
                    if (wDescEl) wDescEl.textContent = 'Data cuaca tidak tersedia';
                    console.error(error);
                }
            }

            loadTasikWeather();
            setInterval(loadTasikWeather, 15 * 60 * 1000);

            function pilihSholatBerikutnya(timings) {
                const daftar = [
                    { nama: 'Subuh', waktu: timings.Fajr },
                    { nama: 'Dzuhur', waktu: timings.Dhuhr },
                    { nama: 'Ashar', waktu: timings.Asr },
                    { nama: 'Maghrib', waktu: timings.Maghrib },
                    { nama: 'Isya', waktu: timings.Isha }
                ];

                const now = new Date();
                const menitSekarang = now.getHours() * 60 + now.getMinutes();

                for (const item of daftar) {
                    if (!item.waktu) continue;
                    const bersih = item.waktu.split(' ')[0];
                    const [h, m] = bersih.split(':').map(Number);
                    if ((h * 60 + m) >= menitSekarang) {
                        return { nama: item.nama, waktu: bersih };
                    }
                }
                const subuhBesok = (timings.Fajr || '04:15').split(' ')[0];
                return { nama: 'Subuh', waktu: subuhBesok };
            }

            fetch('https://api.aladhan.com/v1/timingsByCity?city=Tasikmalaya&country=Indonesia&method=20')
                .then((res) => res.json())
                .then((json) => {
                    if (json && json.data && json.data.timings) {
                        const next = pilihSholatBerikutnya(json.data.timings);
                        if (prayerTimeEl) prayerTimeEl.textContent = next.waktu;
                        if (prayerNameEl) prayerNameEl.textContent = `${next.nama} • Tasik`;
                    }
                })
                .catch(() => {
                    if (prayerTimeEl) prayerTimeEl.textContent = '18:05';
                    if (prayerNameEl) prayerNameEl.textContent = 'Maghrib • Tasik';
                });
        })();
    </script>
    <script>
        (function () {
            const faktaTasik = [
                "Kota Tasikmalaya dikenal luas sebagai salah satu sentra bordir, kelom geulis, dan anyaman mendong di Jawa Barat.",
                "Masjid Agung Kota Tasikmalaya berdiri di kawasan pusat kota dekat Alun-Alun dan menjadi salah satu titik kumpul warga.",
                "Situ Gede di Kecamatan Mangkubumi menjadi salah satu danau sekaligus kawasan wisata alam yang lekat dengan warga Tasikmalaya.",
                "Kuliner khas seperti kupat tahu, nasi TO, dan rangginang mudah ditemukan di berbagai sudut kota dari pagi hingga malam.",
                "Kota Tasikmalaya terbagi ke dalam 10 kecamatan, di antaranya Cihideung, Tawang, Bungursari, Indihiang, dan Mangkubumi."
            ];

            const elFact = document.getElementById("tasik-fun-fact");
            const btnNext = document.getElementById("tasik-fact-next");
            if (!elFact || !btnNext || faktaTasik.length === 0) return;

            const hariKe = Math.floor(Date.now() / 86400000);
            let idx = hariKe % faktaTasik.length;
            elFact.textContent = faktaTasik[idx];

            btnNext.addEventListener("click", function () {
                idx = (idx + 1) % faktaTasik.length;
                elFact.textContent = faktaTasik[idx];
            });
        })();
    </script>
    <script>
        (function () {
            const kursTextEl = document.getElementById('tasik-kurs-multi');
            const kursBtnEl = document.getElementById('tasik-kurs-refresh');
            const kursUpdatedEl = document.getElementById('tasik-kurs-updated');
            if (!kursTextEl) return;

            function formatIdr(angka) {
                return new Intl.NumberFormat('id-ID', {
                    style: 'currency',
                    currency: 'IDR',
                    minimumFractionDigits: 0,
                    maximumFractionDigits: 0
                }).format(angka);
            }

            function formatJamSekarang() {
                const now = new Date();
                const jam = String(now.getHours()).padStart(2, '0');
                const menit = String(now.getMinutes()).padStart(2, '0');
                return `• Update ${jam}:${menit} WIB`;
            }

            function renderKursChips(items) {
                kursTextEl.innerHTML = items.map((item) => `
                    <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-slate-900/75 border border-slate-700/80">
                        <span class="text-[11px] font-bold tracking-wide text-slate-400">${item.code}</span>
                        <strong class="font-extrabold ${item.color}">${item.value}</strong>
                    </span>
                `).join('') + `<span class="text-[11px] text-slate-400 ml-0.5">(referensi)</span>`;
            }

            async function loadKursMulti() {
                kursTextEl.innerHTML = '<span class="text-slate-300">Memuat kurs referensi ke Rupiah...</span>';
                if (kursUpdatedEl) kursUpdatedEl.textContent = '';

                try {
                    const res = await fetch('https://open.er-api.com/v6/latest/USD');
                    if (!res.ok) {
                        throw new Error('Gagal mengambil data kurs');
                    }
                    const data = await res.json();
                    const rates = data && data.rates;
                    const usdToIdr = rates && Number(rates.IDR);
                    const usdToSgd = rates && Number(rates.SGD);
                    const usdToSar = rates && Number(rates.SAR);

                    if (!usdToIdr || !usdToSgd || !usdToSar) {
                        throw new Error('Data kurs belum lengkap');
                    }

                    const sgdToIdr = usdToIdr / usdToSgd;
                    const sarToIdr = usdToIdr / usdToSar;

                    renderKursChips([
                        { code: 'USD', value: formatIdr(usdToIdr), color: 'text-white' },
                        { code: 'SGD', value: `~${formatIdr(sgdToIdr)}`, color: 'text-emerald-300' },
                        { code: 'SAR', value: `~${formatIdr(sarToIdr)}`, color: 'text-amber-300' }
                    ]);

                    if (kursUpdatedEl) {
                        kursUpdatedEl.textContent = formatJamSekarang();
                    }
                } catch (err) {
                    kursTextEl.innerHTML = '<span class="text-slate-300">Kurs referensi belum tersedia saat ini.</span>';
                    if (kursUpdatedEl) kursUpdatedEl.textContent = '';
                    console.error(err);
                }
            }

            loadKursMulti();
            setInterval(loadKursMulti, 30 * 60 * 1000);

            if (kursBtnEl) {
                kursBtnEl.addEventListener('click', loadKursMulti);
            }
        })();
    </script>
</body>
</html>