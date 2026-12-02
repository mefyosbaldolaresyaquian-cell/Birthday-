<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>Mis XV Años • Dilia Abigail</title>
    <meta name="theme-color" content="#030d18">
    <meta property="og:type" content="website">
    <meta property="og:locale" content="es_GT">
    <meta property="og:title" content="Mis XV Años • Dilia Abigail Lares Yaquian">
    <meta property="og:description" content="09 de Enero, 2027 • Santa Elena, Petén. Acompáñame en esta noche mágica.">
    <meta property="og:image" content="https://images.unsplash.com/photo-1518837695005-2083093ee35b?auto=format&fit=crop&w=1200&q=80">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@400;700&family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&family=Great+Vibes&family=Montserrat:wght@200;300;400;500;600&display=swap" rel="stylesheet">
    <!-- FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        abyss: '#030d18',
                        ocean: {
                            dark: '#06182c',
                            deep: '#0b2948',
                            mid: '#164a7a',
                            glow: '#4ea8de',
                            pearl: '#f8f9fa',
                            champagne: '#e6c989',
                            gold: '#cfa349'
                        }
                    },
                    fontFamily: {
                        script: ['"Great Vibes"', 'cursive'],
                        royal: ['"Cinzel Decorative"', 'serif'],
                        editorial: ['"Cormorant Garamond"', 'serif'],
                        sans: ['"Montserrat"', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #030d18;
            background-image:
                radial-gradient(circle at 20% 20%, rgba(22, 74, 122, 0.35) 0%, transparent 45%),
                radial-gradient(circle at 80% 70%, rgba(78, 168, 222, 0.2) 0%, transparent 50%);
            -webkit-tap-highlight-color: transparent;
        }
        .glass-card {
            background: rgba(11, 41, 72, 0.42);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(230, 201, 137, 0.28);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.45), inset 0 0 20px rgba(78, 168, 222, 0.08);
        }
        .gold-shimmer {
            background: linear-gradient(90deg, #cfa349 0%, #fff3d1 50%, #cfa349 100%);
            background-size: 200% auto;
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shimmer 5s linear infinite;
        }
        @keyframes shimmer {
            to { background-position: 200% center; }
        }
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-8px); }
        }
        .animate-float {
            animation: floatSlow 5s ease-in-out infinite;
        }
        .pearl-particle {
            position: fixed;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(255,255,255,0.9) 0%, rgba(230,201,137,0.4) 60%, transparent 100%);
            pointer-events: none;
            z-index: 1;
            animation: riseUp linear infinite;
        }
        @keyframes riseUp {
            0% { transform: translateY(105vh) scale(0.5); opacity: 0; }
            20% { opacity: 0.7; }
            80% { opacity: 0.5; }
            100% { transform: translateY(-10vh) scale(1.2); opacity: 0; }
        }
        @keyframes pulse-gold {
            0% { box-shadow: 0 0 0 0 rgba(230, 201, 137, 0.65); }
            70% { box-shadow: 0 0 0 12px rgba(230, 201, 137, 0); }
            100% { box-shadow: 0 0 0 0 rgba(230, 201, 137, 0); }
        }
        .music-active {
            animation: pulse-gold 2s infinite;
        }
        .reveal {
            opacity: 0;
            transform: translateY(24px);
            transition: all 0.8s cubic-bezier(0.22, 1, 0.36, 1);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }
        .safe-bottom {
            padding-bottom: calc(1rem + env(safe-area-inset-bottom));
        }

        /* Control deslizable de la barra de música (visible en Chrome, Safari y Firefox) */
        #music-seek::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 14px;
            height: 14px;
            border-radius: 50%;
            background: #e6c989;
            box-shadow: 0 0 6px rgba(230, 201, 137, 0.7);
        }
        #music-seek::-moz-range-thumb {
            width: 14px;
            height: 14px;
            border: 0;
            border-radius: 50%;
            background: #e6c989;
        }

        /* Respeta a quienes tienen las animaciones desactivadas */
        @media (prefers-reduced-motion: reduce) {
            .animate-float,
            .gold-shimmer,
            .pearl-particle,
            .music-active { animation: none; }
            .reveal { transition: none; opacity: 1; transform: none; }
        }
    </style>
</head>
<body class="text-ocean-pearl font-sans antialiased selection:bg-ocean-champagne selection:text-abyss overflow-x-hidden overflow-hidden" id="main-body">

    <div id="particles-container" aria-hidden="true"></div>

    <!-- AUDIO DE FONDO LOCAL -->
    <audio id="bg-music" loop preload="auto">
        <source src="lejos-de-ti.mp3" type="audio/mpeg">
    </audio>

    <!-- PANTALLA DE BIENVENIDA (OPTIMIZADA PARA MÓVIL) -->
    <div id="welcome-screen" class="fixed inset-0 z-50 min-h-[100dvh] bg-abyss flex flex-col items-center justify-center text-center px-5 py-8 transition-all duration-700">
        <div class="absolute inset-0 opacity-30 bg-[url('https://images.unsplash.com/photo-1518837695005-2083093ee35b?auto=format&fit=crop&w=1080&q=80')] bg-cover bg-center"></div>
        <div class="absolute inset-0 bg-gradient-to-t from-abyss via-abyss/75 to-abyss/50"></div>

        <div class="relative z-10 max-w-sm w-full glass-card px-7 py-9 rounded-[2rem] border border-ocean-champagne/40">
            <div class="text-ocean-champagne/80 text-base mb-2 tracking-[0.35em]">✦ ✧ ✦</div>
            <p class="font-editorial italic text-lg text-ocean-champagne leading-snug mb-1">Una noche mágica bajo las estrellas y el mar</p>
            <p class="font-sans text-[10px] uppercase tracking-[0.32em] text-white/70 mb-3">Mis XV Años</p>

            <h2 class="font-script text-5xl sm:text-6xl gold-shimmer py-1 leading-tight">Dilia Abigail</h2>

            <div class="flex items-center justify-center gap-3 my-5">
                <span class="h-px w-10 bg-gradient-to-r from-transparent to-ocean-champagne"></span>
                <i class="fas fa-gem text-xs text-ocean-champagne"></i>
                <span class="h-px w-10 bg-gradient-to-l from-transparent to-ocean-champagne"></span>
            </div>

            <p class="text-xs text-white/80 font-light mb-7 leading-relaxed">
                Toca para abrir tu invitación y activar el audio<br>
                <span class="text-ocean-champagne/95 italic block mt-1"><i class="fas fa-music mr-1"></i> "Lejos de Ti" — The Marías</span>
            </p>

            <button onclick="enterInvitation()" class="w-full py-4 px-6 font-semibold tracking-[0.2em] uppercase text-xs text-abyss bg-gradient-to-r from-ocean-champagne via-[#fff1d0] to-ocean-champagne rounded-full shadow-[0_0_25px_rgba(230,201,137,0.45)] active:scale-95 transition-all duration-200 flex items-center justify-center gap-2.5">
                <i class="fas fa-envelope-open text-sm"></i> Abrir Invitación
            </button>
        </div>
    </div>

    <!-- MINI-BARRA / CONTROL FLOTANTE DE MÚSICA PARA TELÉFONO -->
    <div id="music-widget" class="fixed bottom-4 left-4 right-4 z-40 max-w-md mx-auto glass-card rounded-2xl px-3.5 py-2.5 border border-ocean-champagne/45 flex items-center justify-between gap-3 transition-all duration-300" style="margin-bottom: env(safe-area-inset-bottom);">
        <button id="music-btn" onclick="toggleMusic()" aria-label="Pausar o reproducir música" class="w-11 h-11 shrink-0 rounded-full bg-ocean-champagne text-abyss flex items-center justify-center active:scale-95 transition-transform">
            <i id="music-icon" class="fas fa-play text-sm ml-0.5"></i>
        </button>

        <div class="flex-1 min-w-0">
            <div class="flex items-center justify-between text-[11px] mb-1">
                <span class="font-medium text-ocean-champagne truncate">Lejos de Ti • The Marías</span>
                <span id="music-time" class="text-[10px] text-white/65 ml-2 shrink-0">0:00</span>
            </div>
            <input id="music-seek" type="range" min="0" max="100" value="0" step="0.1" oninput="seekMusic(this.value)" aria-label="Progreso de la canción" class="w-full h-1.5 bg-white/15 rounded-lg appearance-none cursor-pointer accent-[#e6c989]">
        </div>

        <button onclick="restartMusic()" aria-label="Reiniciar canción" class="w-9 h-9 shrink-0 rounded-full border border-ocean-champagne/30 text-ocean-champagne/85 hover:text-ocean-champagne flex items-center justify-center active:scale-95 transition-transform" title="Reiniciar canción">
            <i class="fas fa-rotate-left text-xs"></i>
        </button>
    </div>

    <!-- PORTADA -->
    <header class="relative min-h-[100dvh] flex flex-col items-center justify-center text-center px-5 pt-8 pb-24 overflow-hidden">
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1518837695005-2083093ee35b?auto=format&fit=crop&w=1080&q=80" alt="Océano nocturno" class="w-full h-full object-cover opacity-35 scale-105">
            <div class="absolute inset-0 bg-gradient-to-b from-abyss/80 via-ocean-dark/60 to-abyss"></div>
        </div>

        <div class="relative z-10 w-full max-w-xl mx-auto animate-float">
            <p class="font-sans text-[11px] tracking-[0.4em] text-ocean-champagne uppercase mb-3">Mis XV Años</p>

            <h1 class="font-script text-6xl sm:text-7xl md:text-8xl gold-shimmer drop-shadow-[0_5px_25px_rgba(230,201,137,0.3)] leading-tight mb-1">
                Dilia Abigail
            </h1>
            <p class="font-royal text-base sm:text-xl text-white/95 tracking-[0.22em] uppercase mb-5">
                Lares Yaquian
            </p>

            <div class="flex items-center justify-center gap-3 my-5">
                <span class="h-px w-12 sm:w-20 bg-gradient-to-r from-transparent to-ocean-champagne"></span>
                <span class="text-ocean-champagne text-xs">✦</span>
                <span class="h-px w-12 sm:w-20 bg-gradient-to-l from-transparent to-ocean-champagne"></span>
            </div>

            <p class="font-editorial italic text-lg sm:text-xl text-white/90 max-w-md mx-auto leading-relaxed">
                "Hay momentos en la vida que brillan como perlas en el fondo del océano; este día quiero compartir su luz contigo."
            </p>

            <div class="mt-8 flex flex-col items-center gap-3.5">
                <div class="glass-card px-6 py-3.5 rounded-2xl w-full max-w-xs">
                    <p class="font-royal text-base sm:text-xl tracking-[0.18em] text-ocean-champagne">09 • ENERO • 2027</p>
                    <p class="text-[11px] tracking-[0.28em] uppercase text-white/80 mt-1">Santa Elena, Petén</p>
                </div>

                <a href="https://calendar.google.com/calendar/render?action=TEMPLATE&text=XV+A%C3%B1os+de+Dilia+Abigail+Lares+Yaquian&dates=20270109T230000Z/20270110T060000Z&details=Celebraci%C3%B3n+de+Mis+XV+A%C3%B1os.+Acci%C3%B3n+de+Gracias+5:00+PM+y+Recepci%C3%B3n+7:00+PM.&location=Santa+Elena,+Flores,+Pet%C3%A9n,+Guatemala" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 text-[11px] uppercase tracking-[0.22em] text-ocean-champagne hover:text-white transition-colors py-2.5 px-5 rounded-full border border-ocean-champagne/35 bg-abyss/50 active:scale-95">
                    <i class="far fa-calendar-plus"></i> Agendar Fecha
                </a>
            </div>
        </div>

        <a href="#cuenta-regresiva" class="absolute bottom-20 z-10 text-ocean-champagne/80 hover:text-ocean-champagne animate-bounce">
            <span class="block text-[9px] tracking-[0.3em] uppercase mb-1">Desliza</span>
            <i class="fas fa-chevron-down text-base"></i>
        </a>
    </header>

    <!-- CUENTA REGRESIVA -->
    <section id="cuenta-regresiva" class="py-16 px-4 relative z-10 reveal">
        <div class="max-w-lg mx-auto text-center">
            <p class="font-editorial italic text-lg text-ocean-champagne mb-1">El tiempo avanza como la marea...</p>
            <h2 class="font-royal text-xl sm:text-2xl text-white tracking-[0.18em] uppercase mb-8">Falta Muy Poco</h2>

            <div class="grid grid-cols-4 gap-2.5">
                <div class="glass-card rounded-2xl py-3.5 px-2">
                    <span id="days" class="block font-royal text-2xl sm:text-4xl gold-shimmer font-bold">--</span>
                    <span class="text-[9px] sm:text-[10px] uppercase tracking-[0.2em] text-white/75 mt-1.5 block">Días</span>
                </div>
                <div class="glass-card rounded-2xl py-3.5 px-2">
                    <span id="hours" class="block font-royal text-2xl sm:text-4xl gold-shimmer font-bold">--</span>
                    <span class="text-[9px] sm:text-[10px] uppercase tracking-[0.2em] text-white/75 mt-1.5 block">Horas</span>
                </div>
                <div class="glass-card rounded-2xl py-3.5 px-2">
                    <span id="minutes" class="block font-royal text-2xl sm:text-4xl gold-shimmer font-bold">--</span>
                    <span class="text-[9px] sm:text-[10px] uppercase tracking-[0.2em] text-white/75 mt-1.5 block">Min</span>
                </div>
                <div class="glass-card rounded-2xl py-3.5 px-2">
                    <span id="seconds" class="block font-royal text-2xl sm:text-4xl gold-shimmer font-bold">--</span>
                    <span class="text-[9px] sm:text-[10px] uppercase tracking-[0.2em] text-white/75 mt-1.5 block">Seg</span>
                </div>
            </div>
        </div>
    </section>

    <!-- PADRES -->
    <section class="py-14 px-4 relative z-10 reveal">
        <div class="max-w-lg mx-auto text-center">
            <div class="glass-card rounded-[2rem] px-6 py-9">
                <i class="fas fa-crown text-ocean-champagne text-2xl mb-5"></i>
                <p class="font-editorial italic text-lg sm:text-xl text-white/90 mb-8 leading-relaxed">
                    "Con la bendición de Dios y el amor infinito de quienes han guiado cada uno de mis pasos, tengo el honor de invitarte a celebrar mis XV años."
                </p>
                <h3 class="font-royal text-ocean-champagne text-base sm:text-lg tracking-[0.22em] uppercase mb-6">Mis Padres</h3>
                <div class="space-y-4">
                    <div class="p-4 rounded-2xl bg-abyss/45 border border-ocean-champagne/20">
                        <p class="text-[10px] uppercase tracking-[0.28em] text-ocean-champagne mb-1">Mi Madre</p>
                        <p class="font-editorial text-xl sm:text-2xl text-white font-semibold">Vidalia Adely Yaquian Carrillo</p>
                    </div>
                    <div class="p-4 rounded-2xl bg-abyss/45 border border-ocean-champagne/20">
                        <p class="text-[10px] uppercase tracking-[0.28em] text-ocean-champagne mb-1">Mi Padre</p>
                        <p class="font-editorial text-xl sm:text-2xl text-white font-semibold">Yefri Natanael Lares Belloso</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CEREMONIA Y RECEPCIÓN -->
    <section class="py-14 px-4 relative z-10 reveal">
        <div class="max-w-lg mx-auto">
            <div class="text-center mb-10">
                <p class="font-editorial italic text-lg text-ocean-champagne mb-1">Acompáñame en cada momento</p>
                <h2 class="font-royal text-xl sm:text-2xl text-white tracking-[0.18em] uppercase">Itinerario &amp; Ubicación</h2>
            </div>

            <div class="space-y-6">
                <div class="glass-card rounded-3xl p-7 text-center">
                    <div class="w-14 h-14 rounded-full bg-abyss/60 border border-ocean-champagne/40 flex items-center justify-center mx-auto mb-5 text-ocean-champagne text-xl">
                        <i class="fas fa-church"></i>
                    </div>
                    <h3 class="font-royal text-lg sm:text-xl text-white mb-1.5">Acción de Gracias</h3>
                    <p class="text-ocean-champagne font-medium tracking-widest text-xs uppercase mb-4">09 Enero 2027 • 5:00 PM</p>
                    <p class="font-editorial text-xl text-white mb-0.5">Santa Elena, Petén</p>
                    <p class="text-[11px] tracking-wider text-white/70 uppercase mb-6">Flores, Petén, Guatemala</p>
                    <a href="https://www.google.com/maps/search/?api=1&query=Santa+Elena+Peten+Guatemala" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full py-3.5 px-5 rounded-full border border-ocean-champagne/60 text-ocean-champagne active:bg-ocean-champagne active:text-abyss text-xs font-semibold tracking-[0.18em] uppercase transition-all">
                        <i class="fas fa-location-dot mr-2"></i> Ver en Google Maps
                    </a>
                </div>

                <div class="glass-card rounded-3xl p-7 text-center">
                    <div class="w-14 h-14 rounded-full bg-abyss/60 border border-ocean-champagne/40 flex items-center justify-center mx-auto mb-5 text-ocean-champagne text-xl">
                        <i class="fas fa-champagne-glasses"></i>
                    </div>
                    <h3 class="font-royal text-lg sm:text-xl text-white mb-1.5">Recepción &amp; Gala</h3>
                    <p class="text-ocean-champagne font-medium tracking-widest text-xs uppercase mb-4">09 Enero 2027 • 7:00 PM</p>
                    <p class="font-editorial text-xl text-white mb-0.5">Salón de Eventos • Santa Elena</p>
                    <p class="text-[11px] tracking-wider text-white/70 uppercase mb-6">Flores, Petén, Guatemala</p>
                    <a href="https://www.google.com/maps/search/?api=1&query=Santa+Elena+Peten+Guatemala" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full py-3.5 px-5 rounded-full border border-ocean-champagne/60 text-ocean-champagne active:bg-ocean-champagne active:text-abyss text-xs font-semibold tracking-[0.18em] uppercase transition-all">
                        <i class="fas fa-location-dot mr-2"></i> Ver en Google Maps
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- VESTIMENTA Y REGALOS -->
    <section class="py-12 px-4 relative z-10 reveal">
        <div class="max-w-lg mx-auto space-y-6">
            <div class="glass-card rounded-3xl p-7 text-center">
                <i class="fas fa-user-tie text-2xl text-ocean-champagne mb-3.5"></i>
                <h3 class="font-royal text-base text-white uppercase tracking-[0.2em] mb-1.5">Código de Vestimenta</h3>
                <p class="text-ocean-champagne text-xs font-semibold tracking-widest uppercase mb-2.5">Formal / Gala</p>
                <p class="font-editorial text-lg text-white/85 leading-relaxed">
                    Agradecemos reservar los tonos azul rey y plateado exclusivamente para la quinceañera.
                </p>
            </div>
            <div class="glass-card rounded-3xl p-7 text-center">
                <i class="fas fa-envelope-open-text text-2xl text-ocean-champagne mb-3.5"></i>
                <h3 class="font-royal text-base text-white uppercase tracking-[0.2em] mb-1.5">Lluvia de Sobres</h3>
                <p class="text-ocean-champagne text-xs font-semibold tracking-widest uppercase mb-2.5">Presente</p>
                <p class="font-editorial text-lg text-white/85 leading-relaxed">
                    Tu compañía es mi mayor alegría. Si deseas obsequiarme un detalle, contaremos con un cofre en la recepción.
                </p>
            </div>
        </div>
    </section>

    <!-- RSVP -->
    <section class="py-16 px-4 relative z-10 reveal">
        <div class="max-w-lg mx-auto glass-card px-6 py-9 rounded-[2rem] border border-ocean-champagne/40">
            <div class="text-center mb-7">
                <span class="text-ocean-champagne text-xs tracking-[0.3em]">✦ ✧ ✦</span>
                <h2 class="font-script text-5xl gold-shimmer mt-2 mb-1.5">Confirma tu Asistencia</h2>
                <p class="font-editorial italic text-base text-white/85">Será un honor contar con tu presencia en esta noche inolvidable.</p>
            </div>

            <form id="rsvp-form" onsubmit="sendWhatsApp(event)" class="space-y-4 text-left">
                <div>
                    <label for="guest-name" class="block text-[10px] uppercase tracking-[0.22em] text-ocean-champagne mb-1.5">Nombre Completo</label>
                    <input type="text" id="guest-name" required placeholder="Ej. Familia Morales" class="w-full px-4 py-3.5 text-sm rounded-xl bg-abyss/70 border border-ocean-champagne/30 text-white placeholder-white/40 focus:outline-none focus:border-ocean-champagne">
                </div>
                <div>
                    <label for="guest-attendance" class="block text-[10px] uppercase tracking-[0.22em] text-ocean-champagne mb-1.5">¿Nos acompañarás?</label>
                    <select id="guest-attendance" onchange="toggleGuestCount()" class="w-full px-4 py-3.5 text-sm rounded-xl bg-abyss/85 border border-ocean-champagne/30 text-white focus:outline-none focus:border-ocean-champagne">
                        <option value="¡Sí, ahí estaré con mucho gusto!">¡Sí, ahí estaré con mucho gusto!</option>
                        <option value="Lamentablemente no podré asistir">Lamentablemente no podré asistir</option>
                    </select>
                </div>
                <div id="guest-count-wrapper" class="transition-opacity duration-300">
                    <label for="guest-count" class="block text-[10px] uppercase tracking-[0.22em] text-ocean-champagne mb-1.5">Número de Invitados</label>
                    <input type="number" id="guest-count" min="1" max="15" value="1" class="w-full px-4 py-3.5 text-sm rounded-xl bg-abyss/70 border border-ocean-champagne/30 text-white focus:outline-none focus:border-ocean-champagne">
                </div>
                <div>
                    <label for="guest-message" class="block text-[10px] uppercase tracking-[0.22em] text-ocean-champagne mb-1.5">Dedicatoria para Dilia Abigail</label>
                    <textarea id="guest-message" rows="2" placeholder="Escribe tus buenos deseos..." class="w-full px-4 py-3.5 text-sm rounded-xl bg-abyss/70 border border-ocean-champagne/30 text-white placeholder-white/40 focus:outline-none focus:border-ocean-champagne"></textarea>
                </div>
                <button type="submit" class="w-full py-4 mt-2 bg-gradient-to-r from-ocean-champagne via-[#fff1d0] to-ocean-champagne text-abyss font-bold text-xs uppercase tracking-[0.2em] rounded-xl shadow-[0_0_20px_rgba(230,201,137,0.35)] active:scale-95 transition-all flex items-center justify-center gap-2">
                    <i class="fab fa-whatsapp text-lg"></i> Confirmar por WhatsApp
                </button>
            </form>
        </div>
    </section>

    <!-- FOOTER (CON ESPACIO PARA LA BARRA DE MÚSICA EN MÓVIL) -->
    <footer class="pt-10 pb-28 border-t border-ocean-champagne/15 text-center px-4 relative z-10">
        <p class="font-script text-3xl text-ocean-champagne mb-1">Dilia Abigail Lares Yaquian</p>
        <p class="text-[10px] tracking-[0.26em] uppercase text-white/60">09 • Enero • 2027 • Santa Elena, Petén</p>
    </footer>

    <!-- SCRIPTS -->
    <script>
        // 1. Partículas flotantes (menos cargadas para rendimiento fluido en teléfono)
        function createParticles() {
            const container = document.getElementById('particles-container');
            const count = window.innerWidth < 640 ? 16 : 28;
            for (let i = 0; i < count; i++) {
                const particle = document.createElement('div');
                particle.classList.add('pearl-particle');
                const size = Math.random() * 4 + 2;
                particle.style.width = `${size}px`;
                particle.style.height = `${size}px`;
                particle.style.left = `${Math.random() * 100}vw`;
                particle.style.animationDuration = `${Math.random() * 12 + 10}s`;
                particle.style.animationDelay = `-${Math.random() * 10}s`;
                container.appendChild(particle);
            }
        }
        createParticles();

        // 2. Scroll Reveal
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, { threshold: 0.1 });

        document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

        // 3. Control de música con fade-in y barra de progreso
        const music = document.getElementById("bg-music");
        const musicIcon = document.getElementById("music-icon");
        const musicBtn = document.getElementById("music-btn");
        const musicSeek = document.getElementById("music-seek");
        const musicTime = document.getElementById("music-time");
        let isPlaying = false;
        let fadeInterval = null;

        function fadeVolume(targetVol, durationMs = 1500, onComplete = null) {
            clearInterval(fadeInterval);
            const startVol = music.volume;
            const steps = 25;
            const stepTime = durationMs / steps;
            let currentStep = 0;

            fadeInterval = setInterval(() => {
                currentStep++;
                const progress = currentStep / steps;
                music.volume = Math.max(0, Math.min(1, startVol + (targetVol - startVol) * progress));
                if (currentStep >= steps) {
                    clearInterval(fadeInterval);
                    if (onComplete) onComplete();
                }
            }, stepTime);
        }

        function setPlayingUI(playing) {
            isPlaying = playing;
            if (playing) {
                musicIcon.classList.replace("fa-play", "fa-pause");
                musicIcon.classList.remove("ml-0.5");
                musicBtn.classList.add("music-active");
            } else {
                musicIcon.classList.replace("fa-pause", "fa-play");
                musicIcon.classList.add("ml-0.5");
                musicBtn.classList.remove("music-active");
            }
        }

        function enterInvitation() {
            // Libera el scroll de la página
            document.body.classList.remove("overflow-hidden");

            const welcomeScreen = document.getElementById("welcome-screen");
            welcomeScreen.style.opacity = "0";
            welcomeScreen.style.pointerEvents = "none";
            setTimeout(() => {
                welcomeScreen.style.display = "none";
            }, 650);

            music.volume = 0.05;
            music.play().then(() => {
                setPlayingUI(true);
                fadeVolume(0.75, 1600);
            }).catch(err => {
                console.log("Audio en espera de interacción:", err);
            });
        }

        function toggleMusic() {
            if (isPlaying) {
                fadeVolume(0, 400, () => {
                    music.pause();
                    setPlayingUI(false);
                });
            } else {
                music.volume = 0.05;
                music.play().then(() => {
                    setPlayingUI(true);
                    fadeVolume(0.75, 900);
                }).catch(err => console.log("No se pudo reproducir:", err));
            }
        }

        function restartMusic() {
            music.currentTime = 0;
            if (!isPlaying) {
                toggleMusic();
            }
        }

        function seekMusic(percent) {
            if (!isNaN(music.duration) && music.duration > 0) {
                music.currentTime = (percent / 100) * music.duration;
            }
        }

        function formatTime(sec) {
            if (isNaN(sec) || !isFinite(sec)) return "0:00";
            const m = Math.floor(sec / 60);
            const s = Math.floor(sec % 60);
            return `${m}:${s < 10 ? "0" + s : s}`;
        }

        music.addEventListener("timeupdate", () => {
            if (!isNaN(music.duration) && music.duration > 0) {
                musicSeek.value = (music.currentTime / music.duration) * 100;
            }
            musicTime.textContent = formatTime(music.currentTime);
        });

        // Pausar si el usuario cambia de pestaña o bloquea el teléfono
        document.addEventListener("visibilitychange", () => {
            if (document.hidden && isPlaying) {
                clearInterval(fadeInterval);
                music.pause();
                setPlayingUI(false);
            }
        });

        // 4. Cuenta regresiva (09 Enero 2027, 5:00 PM hora Guatemala)
        const eventDate = new Date("2027-01-09T17:00:00-06:00").getTime();
        let countdownInterval; // se declara ANTES de usarla

        function updateCountdown() {
            const now = new Date().getTime();
            const distance = eventDate - now;

            if (distance < 0) {
                clearInterval(countdownInterval);
                document.getElementById("cuenta-regresiva").innerHTML = "<h2 class='font-script text-5xl gold-shimmer'>¡Hoy es el gran día!</h2>";
                return;
            }

            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);

            document.getElementById("days").innerText = days < 10 ? "0" + days : days;
            document.getElementById("hours").innerText = hours < 10 ? "0" + hours : hours;
            document.getElementById("minutes").innerText = minutes < 10 ? "0" + minutes : minutes;
            document.getElementById("seconds").innerText = seconds < 10 ? "0" + seconds : seconds;
        }
        updateCountdown();
        countdownInterval = setInterval(updateCountdown, 1000);

        // 5. Lógica RSVP
        function toggleGuestCount() {
            const attendance = document.getElementById("guest-attendance").value;
            const countInput = document.getElementById("guest-count");
            const countWrapper = document.getElementById("guest-count-wrapper");

            if (attendance.includes("no podré")) {
                countInput.disabled = true;
                countWrapper.style.opacity = "0.4";
            } else {
                countInput.disabled = false;
                countWrapper.style.opacity = "1";
            }
        }

        function sendWhatsApp(e) {
            e.preventDefault();
            const phoneNumber = "50250889845";
            const name = document.getElementById("guest-name").value.trim();
            const attendance = document.getElementById("guest-attendance").value;
            const isAttending = !attendance.includes("no podré");
            const count = isAttending ? document.getElementById("guest-count").value : "0";
            const message = document.getElementById("guest-message").value.trim();

            let text = `¡Hola! Soy *${name}*.\nConfirmo mi respuesta para los XV años de *Dilia Abigail Lares Yaquian*:\n\n• *Asistencia:* ${attendance}`;

            if (isAttending) {
                text += `\n• *Personas:* ${count}`;
            }

            if (message !== "") {
                text += `\n• *Dedicatoria:* "${message}"`;
            }

            const encodedText = encodeURIComponent(text);
            window.open(`https://wa.me/${phoneNumber}?text=${encodedText}`, '_blank');
        }
    </script>
</body>
</html>
