<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Biodata Pribadi - Haikal Al Farizy</title>

    <!-- Tailwind CSS CDN (Wajib dimuat sebelum tailwind.config) -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Google Fonts: Plus Jakarta Sans & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600&family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    
    <!-- Font Awesome 6 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Konfigurasi Kustom Tailwind -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        mono: ['"JetBrains Mono"', 'monospace'],
                    },
                    colors: {
                        navy: {
                            950: '#040814',
                            900: '#081128',
                            800: '#0f1c3f',
                            700: '#172a5e',
                        },
                        accent: {
                            cyan: '#38bdf8',
                            teal: '#2dd4bf',
                            gold: '#fbbf24',
                            amber: '#f59e0b'
                        }
                    },
                    animation: {
                        'blob': 'blob 10s infinite',
                        'float': 'float 6s ease-in-out infinite',
                        'pulse-slow': 'pulse 4s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                    },
                    keyframes: {
                        blob: {
                            '0%': { transform: 'translate(0px, 0px) scale(1)' },
                            '33%': { transform: 'translate(30px, -40px) scale(1.1)' },
                            '66%': { transform: 'translate(-20px, 20px) scale(0.9)' },
                            '100%': { transform: 'translate(0px, 0px) scale(1)' },
                        },
                        float: {
                            '0%, 100%': { transform: 'translateY(0)' },
                            '50%': { transform: 'translateY(-8px)' },
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Kustomisasi Dasar & Glassmorphism */
        body {
            background-color: #040814;
            color: #f8fafc;
            overflow-x: hidden;
        }

        /* Latar Belakang Mesh Gradient Halus */
        .bg-mesh {
            background-image: 
                radial-gradient(at 15% 15%, rgba(56, 189, 248, 0.13) 0px, transparent 50%),
                radial-gradient(at 85% 20%, rgba(251, 191, 36, 0.09) 0px, transparent 50%),
                radial-gradient(at 50% 85%, rgba(23, 42, 94, 0.45) 0px, transparent 60%);
        }

        /* Kartu Glassmorphism dengan Spotlight Kursor */
        .glass-card {
            --mouse-x: 50%;
            --mouse-y: 50%;
            background: rgba(15, 28, 63, 0.44);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.35);
            transition: all 0.35s cubic-bezier(0.25, 0.8, 0.25, 1);
            position: relative;
            overflow: hidden;
        }

        /* Efek Sorotan Cahaya Dinamis Mengikuti Kursor */
        .glass-card::before {
            content: "";
            position: absolute;
            inset: 0;
            background: radial-gradient(
                520px circle at var(--mouse-x) var(--mouse-y),
                rgba(56, 189, 248, 0.12),
                rgba(251, 191, 36, 0.04) 40%,
                transparent 75%
            );
            opacity: 0;
            transition: opacity 0.35s ease;
            pointer-events: none;
            z-index: 0;
        }

        .glass-card:hover::before {
            opacity: 1;
        }

        .glass-card > * {
            position: relative;
            z-index: 1;
        }

        .glass-card:hover {
            transform: translateY(-4px);
            border-color: rgba(56, 189, 248, 0.35);
            box-shadow: 0 14px 40px -10px rgba(56, 189, 248, 0.2);
            background: rgba(15, 28, 63, 0.6);
        }

        /* Bingkai & Fokus Foto Profil */
        .profile-photo-frame {
            background: linear-gradient(135deg, rgba(56, 189, 248, 0.85), rgba(23, 42, 94, 0.9), rgba(251, 191, 36, 0.85));
            box-shadow: 0 18px 45px -12px rgba(56, 189, 248, 0.28), 0 0 0 1px rgba(255, 255, 255, 0.12);
        }

        .profile-avatar-img {
            object-fit: cover;
            object-position: 50% 44%;
            transition: transform 0.6s cubic-bezier(0.22, 1, 0.36, 1), filter 0.4s ease;
        }

        .profile-group:hover .profile-avatar-img {
            transform: scale(1.06);
        }

        /* Teks Gradien Emas & Cyan */
        .text-gradient-cyan {
            background: linear-gradient(135deg, #38bdf8 0%, #2dd4bf 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .text-gradient-gold {
            background: linear-gradient(135deg, #fde68a 0%, #fbbf24 50%, #d97706 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* Animasi Muncul Saat Scroll */
        .reveal {
            opacity: 0;
            transform: translateY(24px);
            transition: all 0.7s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Kustomisasi Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #040814;
        }
        ::-webkit-scrollbar-thumb {
            background: #172a5e;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #38bdf8;
        }
    </style>
</head>
<body class="bg-mesh min-h-screen antialiased selection:bg-accent-cyan/30 selection:text-accent-cyan relative">

    <!-- Canvas Partikel Latar Belakang -->
    <canvas id="particleCanvas" class="fixed inset-0 w-full h-full pointer-events-none z-0"></canvas>

    <!-- Dekorasi Cahaya Ambient (Blobs) -->
    <div class="fixed top-0 left-0 w-full h-full overflow-hidden pointer-events-none z-0">
        <div class="absolute -top-24 -left-24 w-96 h-96 bg-accent-cyan/10 rounded-full blur-3xl animate-blob"></div>
        <div class="absolute top-1/3 -right-24 w-96 h-96 bg-accent-gold/10 rounded-full blur-3xl animate-blob" style="animation-delay: 3s;"></div>
        <div class="absolute -bottom-24 left-1/3 w-96 h-96 bg-blue-600/15 rounded-full blur-3xl animate-blob" style="animation-delay: 6s;"></div>
    </div>

    <!-- Notifikasi Toast (Pengganti Alert) -->
    <div id="toastNotification" class="fixed bottom-6 right-6 z-50 transform translate-y-20 opacity-0 transition-all duration-300 pointer-events-none">
        <div class="glass-card px-5 py-3.5 rounded-2xl border border-accent-cyan/40 flex items-center gap-3 shadow-2xl bg-navy-900/90">
            <div class="w-8 h-8 rounded-full bg-accent-cyan/20 flex items-center justify-center text-accent-cyan">
                <i class="fa-solid fa-check"></i>
            </div>
            <div>
                <p id="toastTitle" class="text-sm font-semibold text-white">Berhasil Disalin!</p>
                <p id="toastMessage" class="text-xs text-slate-300">Teks telah disalin ke clipboard.</p>
            </div>
        </div>
    </div>

    <!-- Navigasi Mengambang (Sticky Glass Navbar) -->
    <header class="sticky top-0 z-40 px-4 pt-4 pb-2">
        <nav class="max-w-5xl mx-auto glass-card rounded-2xl px-5 py-3 flex items-center justify-between">
            <a href="#profil" class="flex items-center gap-2.5 group">
                <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-accent-cyan to-blue-600 flex items-center justify-center text-navy-950 font-extrabold text-lg shadow-lg shadow-accent-cyan/20 group-hover:scale-105 transition-transform">
                    H
                </div>
                <span class="font-bold tracking-tight text-white text-base sm:text-lg">
                    Haikal<span class="text-accent-cyan">.dev</span>
                </span>
            </a>

            <!-- Menu Desktop -->
            <div class="hidden md:flex items-center gap-1 bg-navy-950/50 p-1 rounded-xl border border-white/5">
                <a href="#profil" class="px-3.5 py-1.5 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-white/5 transition-colors">Profil</a>
                <a href="#identitas" class="px-3.5 py-1.5 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-white/5 transition-colors">Identitas</a>
                <a href="#pendidikan" class="px-3.5 py-1.5 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-white/5 transition-colors">Pendidikan</a>
                <a href="#hobi" class="px-3.5 py-1.5 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-white/5 transition-colors">Hobi & Minat</a>
                <a href="#motto" class="px-3.5 py-1.5 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-white/5 transition-colors">Motto</a>
            </div>

            <!-- Tombol GitHub Cepat -->
            <a href="https://github.com/tuanrum12-3" target="_blank" rel="noopener noreferrer" 
               class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-white/5 hover:bg-accent-cyan hover:text-navy-950 text-slate-200 border border-white/10 hover:border-accent-cyan text-xs sm:text-sm font-semibold transition-all duration-300">
                <i class="fa-brands fa-github text-base"></i>
                <span>GitHub</span>
            </a>
        </nav>
    </header>

    <!-- Konten Utama -->
    <main class="relative z-10 max-w-5xl mx-auto px-4 py-8 sm:py-12 space-y-8 sm:space-y-10">

        <!-- BAGIAN 1: HERO / KARTU PROFIL UTAMA -->
        <section id="profil" class="glass-card rounded-3xl p-6 sm:p-10 reveal active">
            <div class="flex flex-col md:flex-row items-center md:items-start gap-8">
                
                <!-- Foto Profil Utama -->
                <div class="relative shrink-0 animate-float profile-group">
                    <div class="w-40 h-40 sm:w-48 sm:h-48 rounded-full p-1.5 profile-photo-frame relative">
                        <div class="w-full h-full rounded-full bg-navy-950 overflow-hidden relative border-2 border-navy-900/90">
                            <img 
                                id="profileAvatar"
                                src="foto.jpg.jpeg" 
                                alt="Foto Profil Haikal Al Farizy mengenakan setelan jas hitam, dasi oranye, medali, dan buket"
                                class="w-full h-full profile-avatar-img"
                                onerror="handleAvatarFallback(this)"
                            />

                            <!-- Fallback jika file gambar belum berada di direktori lokal saat dibuka -->
                            <div id="avatarFallback" class="hidden w-full h-full bg-navy-900 flex-col items-center justify-center relative p-3 text-center">
                                <div class="absolute inset-0 opacity-20" style="background-image: radial-gradient(#38bdf8 1px, transparent 1px); background-size: 12px 12px;"></div>
                                <span class="text-4xl font-extrabold text-gradient-cyan tracking-tighter z-10">HA</span>
                                <span class="text-[10px] font-mono text-slate-300 mt-1 z-10 leading-tight">
                                    foto.jpg.jpeg
                                </span>
                            </div>

                            <!-- Vignette Halus pada Tepi Bingkai -->
                            <div class="absolute inset-0 rounded-full ring-1 ring-inset ring-white/15 pointer-events-none"></div>
                        </div>
                    </div>

                    <!-- Tombol Ganti Mode Fokus (Wajah / Penuh) -->
                    <button 
                        type="button"
                        id="toggleCropBtn"
                        onclick="togglePhotoFocus()"
                        title="Ubah fokus tampilan foto"
                        class="absolute top-1 left-1 w-9 h-9 rounded-full glass-card bg-navy-900/90 border border-white/15 text-accent-cyan hover:text-white hover:border-accent-cyan flex items-center justify-center text-xs shadow-lg transition-all">
                        <i class="fa-solid fa-crop-simple"></i>
                    </button>
                    
                    <!-- Indikator Status Aktif -->
                    <div class="absolute -bottom-2 -right-2 glass-card px-3.5 py-1.5 rounded-full border border-emerald-400/35 flex items-center gap-1.5 bg-navy-900/95 shadow-lg">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
                        <span class="text-[11px] font-semibold text-emerald-300">Mahasiswa Aktif</span>
                    </div>
                </div>

                <!-- Informasi Utama -->
                <div class="flex-1 text-center md:text-left space-y-4">
                    <div class="inline-flex flex-wrap items-center justify-center md:justify-start gap-2">
                        <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-accent-cyan/10 border border-accent-cyan/25 text-accent-cyan text-xs font-medium">
                            <i class="fa-solid fa-sparkles text-accent-gold"></i>
                            <span>Biodata Pribadi & Akademik</span>
                        </span>
                        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-accent-gold/10 border border-accent-gold/25 text-accent-gold text-xs font-mono font-medium">
                            <i class="fa-solid fa-user-graduate"></i>
                            <span>Mahasiswa • Kelas 1B Informatika</span>
                        </span>
                    </div>

                    <div>
                        <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-white">
                            Haikal <span class="text-gradient-cyan">Al Farizy</span>
                        </h1>
                        <p class="mt-2 text-slate-300 text-sm sm:text-base max-w-2xl leading-relaxed">
                            Mahasiswa aktif Program Studi <span class="text-white font-semibold">Teknik Informatika</span> di Fakultas Teknologi Industri dan Informatika, <span class="text-white font-semibold">Universitas Muhammadiyah Prof. DR. HAMKA (Uhamka)</span>, dengan ketertarikan tinggi pada pengembangan web interaktif dan algoritma pemrograman.
                        </p>
                    </div>

                    <!-- Ringkasan Cepat Mahasiswa & Kampus -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                        <!-- Status Mahasiswa & Kampus -->
                        <div class="flex items-center gap-3 p-3 rounded-2xl bg-navy-950/50 border border-white/5 hover:border-accent-cyan/30 transition-colors">
                            <div class="w-10 h-10 rounded-xl bg-accent-cyan/10 text-accent-cyan flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-building-columns"></i>
                            </div>
                            <div class="text-left">
                                <p class="text-[11px] uppercase tracking-wider text-slate-400 font-medium">Perguruan Tinggi</p>
                                <p class="text-sm font-semibold text-slate-100">Uhamka • Teknik Informatika (1B)</p>
                            </div>
                        </div>

                        <!-- NIM / Identitas Mahasiswa -->
                        <div class="flex items-center justify-between gap-3 p-3 rounded-2xl bg-navy-950/50 border border-white/5 hover:border-accent-gold/30 transition-colors group">
                            <div class="flex items-center gap-3">
                                <div class="w-10 h-10 rounded-xl bg-accent-gold/10 text-accent-gold flex items-center justify-center shrink-0">
                                    <i class="fa-solid fa-id-card"></i>
                                </div>
                                <div class="text-left">
                                    <p class="text-[11px] uppercase tracking-wider text-slate-400 font-medium">Status & NIM Mahasiswa</p>
                                    <p class="text-sm font-mono font-semibold text-slate-100">2603015052 <span class="text-xs font-sans text-emerald-400">(Aktif)</span></p>
                                </div>
                            </div>
                            <button onclick="copyText('2603015052', 'NIM Disalin', 'NIM 2603015052 berhasil disalin ke clipboard.')" 
                                    title="Salin NIM"
                                    class="p-2 rounded-lg text-slate-400 hover:text-accent-gold hover:bg-white/5 transition-colors">
                                <i class="fa-regular fa-copy"></i>
                            </button>
                        </div>
                    </div>

                    <!-- Aksi Sosial & Kontak -->
                    <div class="pt-2 flex flex-wrap items-center justify-center md:justify-start gap-3">
                        <a href="https://github.com/tuanrum12-3" target="_blank" rel="noopener noreferrer"
                           class="inline-flex items-center gap-2.5 px-5 py-2.5 rounded-xl bg-gradient-to-r from-accent-cyan to-blue-500 text-navy-950 font-bold text-sm shadow-lg shadow-accent-cyan/25 hover:shadow-accent-cyan/40 hover:-translate-y-0.5 transition-all">
                            <i class="fa-brands fa-github text-lg"></i>
                            <span>github.com/tuanrum12-3</span>
                            <i class="fa-solid fa-arrow-up-right-from-square text-xs opacity-75"></i>
                        </a>

                        <button onclick="copyText('https://github.com/tuanrum12-3', 'Tautan GitHub Disalin', 'URL profil GitHub berhasil disalin.')"
                                class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white/5 hover:bg-white/10 text-slate-200 border border-white/10 text-sm font-medium transition-all">
                            <i class="fa-solid fa-link text-accent-gold"></i>
                            <span>Salin Profil</span>
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- BAGIAN 2: IDENTITAS DIRI & KELAHIRAN -->
        <section id="identitas" class="reveal">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4 px-1">
                <div class="flex items-center gap-3">
                    <div class="w-8 h-8 rounded-lg bg-accent-cyan/15 border border-accent-cyan/30 flex items-center justify-center text-accent-cyan">
                        <i class="fa-solid fa-address-card"></i>
                    </div>
                    <h2 class="text-xl sm:text-2xl font-bold text-white tracking-tight">Identitas Diri & Kelahiran</h2>
                </div>
                <span class="text-xs text-slate-400">Informasi personal & status mahasiswa</span>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                <!-- Tempat Lahir -->
                <div class="glass-card rounded-2xl p-5 flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-accent-cyan/10 border border-accent-cyan/20 text-accent-cyan flex items-center justify-center shrink-0 text-lg">
                        <i class="fa-solid fa-location-dot"></i>
                    </div>
                    <div>
                        <p class="text-xs uppercase tracking-wider text-slate-400 font-medium">Tempat Lahir</p>
                        <p class="text-lg font-bold text-white mt-0.5">Jakarta</p>
                        <p class="text-xs text-slate-400 mt-1">DKI Jakarta, Indonesia</p>
                    </div>
                </div>

                <!-- Tanggal Lahir -->
                <div class="glass-card rounded-2xl p-5 flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-accent-gold/10 border border-accent-gold/20 text-accent-gold flex items-center justify-center shrink-0 text-lg">
                        <i class="fa-solid fa-calendar-day"></i>
                    </div>
                    <div>
                        <p class="text-xs uppercase tracking-wider text-slate-400 font-medium">Tanggal Lahir</p>
                        <p class="text-lg font-bold text-white mt-0.5">12 Oktober 2007</p>
                        <p class="text-xs text-slate-400 mt-1">12 / 10 / 2007</p>
                    </div>
                </div>

                <!-- Tahun Lahir -->
                <div class="glass-card rounded-2xl p-5 flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-teal-400/10 border border-teal-400/20 text-teal-300 flex items-center justify-center shrink-0 text-lg">
                        <i class="fa-solid fa-hourglass-half"></i>
                    </div>
                    <div>
                        <p class="text-xs uppercase tracking-wider text-slate-400 font-medium">Tahun Lahir</p>
                        <p class="text-lg font-mono font-bold text-white mt-0.5">2007</p>
                        <p class="text-xs text-slate-400 mt-1">Generasi Digital</p>
                    </div>
                </div>

                <!-- Tahun Masuk Kuliah / Angkatan -->
                <div class="glass-card rounded-2xl p-5 flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-blue-500/10 border border-blue-500/20 text-blue-300 flex items-center justify-center shrink-0 text-lg">
                        <i class="fa-solid fa-calendar-check"></i>
                    </div>
                    <div>
                        <p class="text-xs uppercase tracking-wider text-slate-400 font-medium">Tahun Masuk / Angkatan</p>
                        <p class="text-lg font-mono font-bold text-white mt-0.5">2026 <span class="text-xs font-sans font-normal text-accent-cyan">(September 2026)</span></p>
                        <p class="text-xs text-slate-400 mt-1">Semester Ganjil 2026/2027</p>
                    </div>
                </div>

                <!-- Status Mahasiswa (Span 2 kolom di layar besar) -->
                <div class="glass-card rounded-2xl p-5 flex items-start gap-4 sm:col-span-2">
                    <div class="w-11 h-11 rounded-xl bg-emerald-500/10 border border-emerald-500/20 text-emerald-300 flex items-center justify-center shrink-0 text-lg">
                        <i class="fa-solid fa-user-graduate"></i>
                    </div>
                    <div class="flex-1">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <p class="text-xs uppercase tracking-wider text-slate-400 font-medium">Status Kemahasiswaan</p>
                            <span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-emerald-500/15 text-emerald-300 border border-emerald-500/30">
                                Aktif Kuliah
                            </span>
                        </div>
                        <p class="text-base sm:text-lg font-bold text-white mt-0.5">
                            Mahasiswa Teknik Informatika <span class="font-mono text-accent-gold text-sm">(NIM: 2603015052)</span>
                        </p>
                        <p class="text-xs text-slate-300 mt-1">
                            Kelas 1B Informatika — Fakultas Teknologi Industri dan Informatika, Uhamka
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- BAGIAN 3: PENDIDIKAN (TIMELINE & DETAIL AKADEMIK) -->
        <section id="pendidikan" class="reveal">
            <div class="flex items-center gap-3 mb-4 px-1">
                <div class="w-8 h-8 rounded-lg bg-accent-gold/15 border border-accent-gold/30 flex items-center justify-center text-accent-gold">
                    <i class="fa-solid fa-graduation-cap"></i>
                </div>
                <h2 class="text-xl sm:text-2xl font-bold text-white tracking-tight">Riwayat Pendidikan</h2>
            </div>

            <div class="glass-card rounded-3xl p-6 sm:p-8">
                <div class="relative pl-6 sm:pl-8 border-l-2 border-accent-cyan/30 space-y-8">
                    
                    <!-- Item 1: Pendidikan Tinggi -->
                    <div class="relative">
                        <!-- Titik Linimasa -->
                        <span class="absolute -left-[33px] sm:-left-[41px] top-1 w-4 h-4 rounded-full bg-accent-gold ring-4 ring-navy-900 shadow-lg shadow-accent-gold/40"></span>
                        
                        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 bg-navy-950/50 p-5 rounded-2xl border border-white/10">
                            <div class="space-y-2">
                                <div class="inline-flex flex-wrap items-center gap-2">
                                    <span class="px-3 py-1 rounded-full text-xs font-mono font-semibold bg-accent-gold/15 text-accent-gold border border-accent-gold/30">
                                        2026 – Sekarang
                                    </span>
                                    <span class="px-3 py-1 rounded-full text-xs font-semibold bg-emerald-500/15 text-emerald-300 border border-emerald-500/30">
                                        Mahasiswa Aktif
                                    </span>
                                    <span class="px-3 py-1 rounded-full text-xs font-mono font-medium bg-accent-cyan/10 text-accent-cyan border border-accent-cyan/20">
                                        Kelas 1B Informatika
                                    </span>
                                </div>

                                <h3 class="text-lg sm:text-xl font-bold text-white leading-snug">
                                    Universitas Muhammadiyah Prof. DR. HAMKA (Uhamka)
                                </h3>
                                
                                <p class="text-slate-300 text-sm flex items-start sm:items-center gap-2">
                                    <i class="fa-solid fa-laptop-code text-accent-cyan mt-1 sm:mt-0"></i>
                                    <span>Program Studi <strong class="text-white">S1 Teknik Informatika</strong> — Fakultas Teknologi Industri dan Informatika</span>
                                </p>
                            </div>

                            <!-- Lencana NIM & Kelas -->
                            <div class="flex sm:inline-flex items-center gap-4 p-3.5 rounded-xl bg-navy-900/80 border border-white/10 shrink-0">
                                <div class="text-center px-3 border-r border-white/10">
                                    <p class="text-[10px] uppercase tracking-wider text-slate-400">Kelas</p>
                                    <p class="text-base font-extrabold text-accent-cyan mt-0.5">1B</p>
                                </div>
                                <div class="text-center px-3">
                                    <p class="text-[10px] uppercase tracking-wider text-slate-400">NIM</p>
                                    <p class="text-base font-mono font-extrabold text-accent-gold mt-0.5">2603015052</p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Item 2: Pendidikan Menengah Atas -->
                    <div class="relative">
                        <!-- Titik Linimasa -->
                        <span class="absolute -left-[33px] sm:-left-[41px] top-1 w-4 h-4 rounded-full bg-accent-cyan ring-4 ring-navy-900"></span>
                        
                        <div class="bg-navy-950/35 p-5 rounded-2xl border border-white/5 space-y-2">
                            <div class="inline-flex flex-wrap items-center gap-2">
                                <span class="px-3 py-1 rounded-full text-xs font-mono font-semibold bg-accent-cyan/15 text-accent-cyan border border-accent-cyan/30">
                                    Lulus Tahun 2026
                                </span>
                                <span class="px-3 py-1 rounded-full text-xs font-medium bg-white/5 text-slate-300 border border-white/10">
                                    Pendidikan Menengah Atas
                                </span>
                            </div>

                            <h3 class="text-lg font-bold text-white">
                                Sekolah Menengah Atas (SMA / Kelas XII)
                            </h3>
                            <p class="text-sm text-slate-300 leading-relaxed">
                                Menyelesaikan pendidikan menengah atas pada tahun 2026 sekaligus mempersiapkan seleksi masuk perguruan tinggi (UTBK SNBT) hingga melanjutkan studi ke jenjang Sarjana Teknik Informatika.
                            </p>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- BAGIAN 4: HOBI & MINAT -->
        <section id="hobi" class="reveal">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4 px-1">
                <div class="flex items-center gap-3">
                    <div class="w-8 h-8 rounded-lg bg-accent-cyan/15 border border-accent-cyan/30 flex items-center justify-center text-accent-cyan">
                        <i class="fa-solid fa-heart-pulse"></i>
                    </div>
                    <h2 class="text-xl sm:text-2xl font-bold text-white tracking-tight">Hobi & Minat</h2>
                </div>
                <span class="text-xs text-slate-400">Aktivitas favorit di bidang teknologi, olahraga & musik</span>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                
                <!-- Kartu 1: Pengembangan Web Interaktif -->
                <div class="glass-card rounded-3xl p-6 flex flex-col justify-between group">
                    <div>
                        <div class="flex items-center justify-between mb-4">
                            <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-accent-cyan/20 to-blue-600/20 border border-accent-cyan/30 flex items-center justify-center text-accent-cyan text-xl group-hover:scale-110 transition-transform">
                                <i class="fa-solid fa-code"></i>
                            </div>
                            <span class="text-[11px] font-mono uppercase tracking-wider px-2.5 py-1 rounded-full bg-accent-cyan/10 text-accent-cyan border border-accent-cyan/20">
                                Tech & Web
                            </span>
                        </div>
                        <h3 class="text-lg font-bold text-white mb-2 group-hover:text-accent-cyan transition-colors">
                            Pengembangan Web Interaktif
                        </h3>
                        <p class="text-sm text-slate-300 leading-relaxed mb-5">
                            Merancang tampilan antarmuka web modern yang responsif serta membangun skrip otomatisasi terintegrasi berbasis cloud.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2 pt-3 border-t border-white/10">
                        <span class="px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-orange-500/10 text-orange-300 border border-orange-500/20">HTML</span>
                        <span class="px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-sky-500/10 text-sky-300 border border-sky-500/20">CSS</span>
                        <span class="px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-yellow-500/10 text-yellow-300 border border-yellow-500/20">JavaScript</span>
                        <span class="px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-emerald-500/10 text-emerald-300 border border-emerald-500/20">Google Apps Script</span>
                    </div>
                </div>

                <!-- Kartu 2: Pemrograman & Eksplorasi Algoritma -->
                <div class="glass-card rounded-3xl p-6 flex flex-col justify-between group">
                    <div>
                        <div class="flex items-center justify-between mb-4">
                            <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-accent-gold/20 to-amber-600/20 border border-accent-gold/30 flex items-center justify-center text-accent-gold text-xl group-hover:scale-110 transition-transform">
                                <i class="fa-solid fa-terminal"></i>
                            </div>
                            <span class="text-[11px] font-mono uppercase tracking-wider px-2.5 py-1 rounded-full bg-accent-gold/10 text-accent-gold border border-accent-gold/20">
                                Programming
                            </span>
                        </div>
                        <h3 class="text-lg font-bold text-white mb-2 group-hover:text-accent-gold transition-colors">
                            Pemrograman & Eksplorasi Algoritma
                        </h3>
                        <p class="text-sm text-slate-300 leading-relaxed mb-5">
                            Melatih logika pemrograman terstruktur, penyelesaian studi kasus algoritma, serta pengelolaan struktur basis data.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2 pt-3 border-t border-white/10">
                        <span class="px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-blue-500/10 text-blue-300 border border-blue-500/20">C++</span>
                        <span class="px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-amber-500/10 text-amber-300 border border-amber-500/20">Python</span>
                        <span class="px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-purple-500/10 text-purple-300 border border-purple-500/20">Basis Data</span>
                    </div>
                </div>

                <!-- Kartu 3: Lari / Olahraga Lari (Running) -->
                <div class="glass-card rounded-3xl p-6 flex flex-col justify-between group">
                    <div>
                        <div class="flex items-center justify-between mb-4">
                            <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-teal-400/20 to-emerald-600/20 border border-teal-400/30 flex items-center justify-center text-teal-300 text-xl group-hover:scale-110 transition-transform">
                                <i class="fa-solid fa-person-running"></i>
                            </div>
                            <span class="text-[11px] font-mono uppercase tracking-wider px-2.5 py-1 rounded-full bg-teal-400/10 text-teal-300 border border-teal-400/20">
                                Olahraga
                            </span>
                        </div>
                        <h3 class="text-lg font-bold text-white mb-2 group-hover:text-teal-300 transition-colors">
                            Olahraga Lari (Running)
                        </h3>
                        <p class="text-sm text-slate-300 leading-relaxed mb-5">
                            Menjaga kebugaran fisik, ketahanan stamina, dan kejernihan pikiran melalui rutinitas lari jarak pendek maupun menengah.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2 pt-3 border-t border-white/10">
                        <span class="px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-teal-500/10 text-teal-300 border border-teal-500/20">Running</span>
                        <span class="px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-emerald-500/10 text-emerald-300 border border-emerald-500/20">Endurance & Kebugaran</span>
                    </div>
                </div>

                <!-- Kartu 4: Musik & Eksplorasi Lirik Lagu -->
                <div class="glass-card rounded-3xl p-6 flex flex-col justify-between group">
                    <div>
                        <div class="flex items-center justify-between mb-4">
                            <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-indigo-400/20 to-purple-600/20 border border-indigo-400/30 flex items-center justify-center text-indigo-300 text-xl group-hover:scale-110 transition-transform">
                                <i class="fa-solid fa-headphones"></i>
                            </div>
                            <span class="text-[11px] font-mono uppercase tracking-wider px-2.5 py-1 rounded-full bg-indigo-400/10 text-indigo-300 border border-indigo-400/20">
                                Seni & Musik
                            </span>
                        </div>
                        <h3 class="text-lg font-bold text-white mb-2 group-hover:text-indigo-300 transition-colors">
                            Musik & Eksplorasi Lirik Lagu
                        </h3>
                        <p class="text-sm text-slate-300 leading-relaxed mb-5">
                            Mendengarkan beragam genre musik sebagai teman fokus saat menulis kode sekaligus menyelami makna mendalam di balik lirik lagu.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2 pt-3 border-t border-white/10">
                        <span class="px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-indigo-500/10 text-indigo-300 border border-indigo-500/20">Music</span>
                        <span class="px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-pink-500/10 text-pink-300 border border-pink-500/20">Eksplorasi Lirik</span>
                    </div>
                </div>

            </div>
        </section>

        <!-- BAGIAN 5: MOTTO HIDUP -->
        <section id="motto" class="reveal">
            <div class="flex items-center gap-3 mb-4 px-1">
                <div class="w-8 h-8 rounded-lg bg-accent-gold/15 border border-accent-gold/30 flex items-center justify-center text-accent-gold">
                    <i class="fa-solid fa-compass"></i>
                </div>
                <h2 class="text-xl sm:text-2xl font-bold text-white tracking-tight">Motto & Prinsip Hidup</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                
                <!-- Motto 1 -->
                <div class="glass-card rounded-3xl p-6 sm:p-8 relative group border-t-2 border-t-accent-cyan/50">
                    <i class="fa-solid fa-quote-right absolute top-6 right-6 text-4xl text-accent-cyan/10 group-hover:text-accent-cyan/25 transition-colors"></i>
                    <span class="inline-block text-[11px] font-mono uppercase tracking-widest text-accent-cyan mb-3">
                        Prinsip #01 — Progresivitas
                    </span>
                    <blockquote class="text-lg sm:text-xl font-bold text-white leading-relaxed">
                        "Lebih baik jalan terus dari pada mundur ke masa lalu"
                    </blockquote>
                    <p class="mt-3 text-xs sm:text-sm text-slate-400">
                        Fokus melangkah maju, menjadikan pengalaman sebagai pelajaran tanpa terjebak penyesalan.
                    </p>
                </div>

                <!-- Motto 2 -->
                <div class="glass-card rounded-3xl p-6 sm:p-8 relative group border-t-2 border-t-accent-gold/50">
                    <i class="fa-solid fa-quote-right absolute top-6 right-6 text-4xl text-accent-gold/10 group-hover:text-accent-gold/25 transition-colors"></i>
                    <span class="inline-block text-[11px] font-mono uppercase tracking-widest text-accent-gold mb-3">
                        Prinsip #02 — Ketekunan
                    </span>
                    <blockquote class="text-lg sm:text-xl font-bold text-gradient-gold leading-relaxed">
                        "Semua ada waktunya.sabar"
                    </blockquote>
                    <p class="mt-3 text-xs sm:text-sm text-slate-400">
                        Menghargai setiap proses belajar dan bertumbuh dengan keyakinan bahwa hasil terbaik tiba di waktu yang tepat.
                    </p>
                </div>

            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="relative z-10 max-w-5xl mx-auto px-4 pt-4 pb-10">
        <div class="glass-card rounded-2xl px-6 py-5 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs sm:text-sm text-slate-400">
            <p>
                &copy; <span id="currentYear">2026</span> <strong class="text-slate-200">Haikal Al Farizy</strong>. Teknik Informatika — Uhamka.
            </p>
            <div class="flex items-center gap-4">
                <a href="https://github.com/tuanrum12-3" target="_blank" rel="noopener noreferrer" class="hover:text-accent-cyan transition-colors flex items-center gap-1.5">
                    <i class="fa-brands fa-github"></i>
                    <span>@tuanrum12-3</span>
                </a>
                <span class="text-slate-600">•</span>
                <a href="#profil" class="hover:text-accent-gold transition-colors flex items-center gap-1">
                    <span>Ke Atas</span>
                    <i class="fa-solid fa-arrow-up text-[10px]"></i>
                </a>
            </div>
        </div>
    </footer>

    <!-- Script Interaktif (Partikel Latar Belakang, Scroll Reveal, & Clipboard) -->
    <script>
        // 0. Penanganan Fallback Foto Profil & Mode Fokus Tampilan
        let isPortraitFocus = true;

        function handleAvatarFallback(imgElement) {
            imgElement.classList.add('hidden');
            const fallbackEl = document.getElementById('avatarFallback');
            if (fallbackEl) {
                fallbackEl.classList.remove('hidden');
                fallbackEl.classList.add('flex');
            }
        }

        function togglePhotoFocus() {
            const imgElement = document.getElementById('profileAvatar');
            if (!imgElement || imgElement.classList.contains('hidden')) {
                showToast('Info Foto', 'Letakkan file foto.jpg.jpeg di folder yang sama untuk memuat foto profil.');
                return;
            }

            isPortraitFocus = !isPortraitFocus;
            if (isPortraitFocus) {
                imgElement.style.objectPosition = '50% 44%';
                imgElement.style.transform = 'scale(1)';
                showToast('Fokus Wajah', 'Menampilkan fokus utama pada wajah, setelan jas, dan medali.');
            } else {
                imgElement.style.objectPosition = '50% 50%';
                imgElement.style.transform = 'scale(0.96)';
                showToast('Tampilan Penuh', 'Menampilkan sudut pandang lebih luas pada bingkai lingkaran.');
            }
        }

        // 1. Set Tahun Otomatis di Footer
        document.getElementById('currentYear').textContent = new Date().getFullYear();

        // 2. Fungsi Toast Notification & Salin Teks ke Clipboard
        let toastTimeout;
        function showToast(title, message) {
            const toast = document.getElementById('toastNotification');
            const toastTitle = document.getElementById('toastTitle');
            const toastMessage = document.getElementById('toastMessage');
            if (!toast || !toastTitle || !toastMessage) return;

            toastTitle.textContent = title;
            toastMessage.textContent = message;
            toast.classList.remove('translate-y-20', 'opacity-0');
            toast.classList.add('translate-y-0', 'opacity-100');

            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('translate-y-20', 'opacity-0');
                toast.classList.remove('translate-y-0', 'opacity-100');
            }, 3000);
        }

        function copyText(text, title, message) {
            const tempInput = document.createElement('input');
            tempInput.value = text;
            document.body.appendChild(tempInput);
            tempInput.select();
            try {
                document.execCommand('copy');
                showToast(title, message);
            } catch (err) {
                console.error('Gagal menyalin teks:', err);
            }
            document.body.removeChild(tempInput);
        }
        // 3. Animasi Scroll Reveal & Spotlight Kursor pada Kartu
        function revealOnScroll() {
            const reveals = document.querySelectorAll('.reveal');
            const windowHeight = window.innerHeight;
            reveals.forEach(el => {
                const elementTop = el.getBoundingClientRect().top;
                if (elementTop < windowHeight - 60) {
                    el.classList.add('active');
                }
            });
        }

        function initCardSpotlight() {
            const cards = document.querySelectorAll('.glass-card');
            cards.forEach(card => {
                card.addEventListener('mousemove', (e) => {
                    const rect = card.getBoundingClientRect();
                    const x = e.clientX - rect.left;
                    const y = e.clientY - rect.top;
                    card.style.setProperty('--mouse-x', `${x}px`);
                    card.style.setProperty('--mouse-y', `${y}px`);
                });
            });
        }

        window.addEventListener('scroll', revealOnScroll);
        window.addEventListener('load', () => {
            revealOnScroll();
            initCardSpotlight();
        });

        // 4. Animasi Partikel Bercahaya Interaktif pada Canvas
        const canvas = document.getElementById('particleCanvas');
        const ctx = canvas.getContext('2d');
        let particles = [];
        let mouse = { x: null, y: null, radius: 130 };

        window.addEventListener('mousemove', (e) => {
            mouse.x = e.x;
            mouse.y = e.y;
        });

        window.addEventListener('mouseout', () => {
            mouse.x = null;
            mouse.y = null;
        });

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            initParticles();
        }

        class Particle {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 2 + 0.6;
                this.speedX = (Math.random() - 0.5) * 0.45;
                this.speedY = (Math.random() - 0.5) * 0.45;
                // Variasi warna cyan dan emas lembut
                this.color = Math.random() > 0.25 ? 'rgba(56, 189, 248, 0.45)' : 'rgba(251, 191, 36, 0.4)';
            }

            update() {
                this.x += this.speedX;
                this.y += this.speedY;

                // Pantulan tepi layar
                if (this.x > canvas.width || this.x < 0) this.speedX = -this.speedX;
                if (this.y > canvas.height || this.y < 0) this.speedY = -this.speedY;

                // Interaksi halus dengan kursor
                if (mouse.x !== null && mouse.y !== null) {
                    let dx = mouse.x - this.x;
                    let dy = mouse.y - this.y;
                    let distance = Math.sqrt(dx * dx + dy * dy);
                    if (distance < mouse.radius) {
                        const force = (mouse.radius - distance) / mouse.radius;
                        this.x -= (dx / distance) * force * 1.2;
                        this.y -= (dy / distance) * force * 1.2;
                    }
                }
            }

            draw() {
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fillStyle = this.color;
                ctx.fill();
            }
        }

        function initParticles() {
            particles = [];
            const numberOfParticles = Math.min(Math.floor((canvas.width * canvas.height) / 18000), 75);
            for (let i = 0; i < numberOfParticles; i++) {
                particles.push(new Particle());
            }
        }

        function connectParticles() {
            for (let a = 0; a < particles.length; a++) {
                for (let b = a + 1; b < particles.length; b++) {
                    let dx = particles[a].x - particles[b].x;
                    let dy = particles[a].y - particles[b].y;
                    let distance = Math.sqrt(dx * dx + dy * dy);

                    if (distance < 120) {
                        let opacity = 1 - (distance / 120);
                        ctx.strokeStyle = `rgba(56, 189, 248, ${opacity * 0.12})`;
                        ctx.lineWidth = 0.8;
                        ctx.beginPath();
                        ctx.moveTo(particles[a].x, particles[a].y);
                        ctx.lineTo(particles[b].x, particles[b].y);
                        ctx.stroke();
                    }
                }
            }
        }

        function animateParticles() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            for (let i = 0; i < particles.length; i++) {
                particles[i].update();
                particles[i].draw();
            }
            connectParticles();
            requestAnimationFrame(animateParticles);
        }

        window.addEventListener('resize', resizeCanvas);
        window.onload = function () {
            resizeCanvas();
            animateParticles();
            revealOnScroll();
        };
    </script>
</body>
</html>
