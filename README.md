<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mis XV Años • Dilia Abigail</title>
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
        }
        .glass-card {
            background: rgba(11, 41, 72, 0.35);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(230, 201, 137, 0.28);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.45), inset 0 0 20px rgba(78, 168, 222, 0.08);
        }
        .gold-shimmer {
            background: linear-gradient(90deg, #cfa349 0%, #fff3d1 50%, #cfa349 100%);
            background-size: 200% auto;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shimmer 5s linear infinite;
        }
        @keyframes shimmer {
            to { background-position: 200% center; }
        }
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-12px); }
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
            0% { box-shadow: 0 0 0 0 rgba(230, 201, 137, 0.7); }
            70% { box-shadow: 0 0 0 14px rgba(230, 201, 137, 0); }
            100% { box-shadow: 0 0 0 0 rgba(230, 201, 137, 0); }
        }
        .music-active {
            animation: pulse-gold 2s infinite;
        }
    </style>
</head>
<body class="text-ocean-pearl font-sans antialiased selection:bg-ocean-champagne selection:text-abyss overflow-hidden" id="main-body">

    <div id="particles-container"></div>

    <!-- AUDIO DE FONDO LOCAL (Debe llamarse lejos-de-ti.mp3 en la misma carpeta) -->
    <audio id="bg-music" loop preload="auto">
        <source src="lejos-de-ti.mp3" type="audio/mpeg">
        Tu navegador no soporta el elemento de audio.
    </audio>

    <!-- PANTALLA DE BIENVENIDA -->
    <div id="welcome-screen" class="fixed inset-0 z-50 bg-abyss flex flex-col items-center justify-center text-center px-6 transition-all duration-1000">
        <div class="absolute inset-0 opacity-30 bg-[url('https://images.unsplash.com/photo-1518837695005-2083093ee35b?auto=format&fit=crop&w=1920&q=80')] bg-cover bg-center"></div>
        <div class="absolute inset-0 bg-gradient-to-t from-abyss via-abyss/70 to-transparent"></div>

        <div class="relative z-10 max-w-md w-full glass-card p-10 md:p-12 rounded-[2.5rem] border border-ocean-champagne/40">
            <div class="text-ocean-champagne/80 text-xl mb-3 tracking-[0.4em]">✦ ✧ ✦</div>
            <p class="font-editorial italic text-lg text-ocean-champagne tracking-wide mb-2">Una noche mágica bajo las estrellas y el mar</p>
            <p class="font-sans text-[11px] uppercase tracking-[0.35em] text-white/70 mb-4">Mis XV Años</p>
            
            <h2 class="font-script text-6xl md:text-7xl gold-shimmer py-2">Dilia Abigail</h2>
            
            <div class="flex items-center justify-center gap-3 my-6">
                <span class="h-px w-12 bg-gradient-to-r from-transparent to-ocean-champagne"></span>
                <i class="fas fa-gem text-xs text-ocean-champagne"></i>
                <span class="h-px w-12 bg-gradient-to-l from-transparent to-ocean-champagne"></span>
            </div>

            <p class="text-xs text-white/80 font-light mb-8 leading-relaxed">
                Toca el botón para abrir tu invitación y activar la música<br>
                <span class="text-ocean-champagne/90 italic"><i class="fas fa-music mr-1"></i> "Lejos de Ti" — The Marías</span>
            </p>

            <button onclick="enterInvitation()" class="group relative inline-flex items-center justify-center px-9 py-4 font-medium tracking-widest uppercase text-xs text-abyss bg-gradient-to-r from-ocean-champagne via-[#fff1d0] to-ocean-champagne rounded-full shadow-[0_0_25px_rgba(230,201,137,0.45)] hover:scale-105 transition-all duration-300">
                <i class="fas fa-envelope-open mr-2.5 text-sm"></i> Abrir Invitación
            </button>
        </div>
    </div>

    <!-- BOTÓN FLOTANTE MÚSICA -->
    <button id="music-btn" onclick="toggleMusic()" class="fixed bottom-6 right-6 z-40 glass-card text-ocean-champagne w-13 h-13 p-3.5 rounded-full flex items-center justify-center hover:scale-110 transition-transform duration-300 border border-ocean-champagne/50" title="Pausar / Reproducir Música">
        <i id="music-icon" class="fas fa-music text-base"></i>
    </button>

    <!-- PORTADA -->
    <header class="relative min-h-screen flex flex-col items-center justify-center text-center px-4 overflow-hidden">
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1518837695005-2083093ee35b?auto=format&fit=crop&w=1920&q=80" alt="Océano Nocturno" class="w-full h-full object-cover opacity-35 scale-105">
            <div class="absolute inset-0 bg-gradient-to-b from-abyss/80 via-ocean-dark/60 to-abyss"></div>
        </div>

        <div class="relative z-10 max-w-3xl mx-auto animate-float">
            <p class="font-sans text-xs md:text-sm tracking-[0.45em] text-ocean-champagne uppercase mb-4">Mis XV Años</p>
            
            <h1 class="font-script text-7xl md:text-9xl gold-shimmer drop-shadow-[0_5px_25px_rgba(230,201,137,0.3)] mb-2">
                Dilia Abigail
            </h1>
            <p class="font-royal text-lg md:text-2xl text-white/95 tracking-[0.25em] uppercase mb-6">
                Lares Yaquian
            </p>

            <div class="flex items-center justify-center gap-4 my-6">
                <span class="h-px w-16 md:w-24 bg-gradient-to-r from-transparent to-ocean-champagne"></span>
                <span class="text-ocean-champagne text-sm">✦</span>
                <span class="h-px w-16 md:w-24 bg-gradient-to-l from-transparent to-ocean-champagne"></span>
            </div>

            <p class="font-editorial italic text-xl md:text-2xl text-white/90 max-w-xl mx-auto leading-relaxed px-2">
                "Hay momentos en la vida que brillan como perlas en el fondo del océano; este día quiero compartir su luz contigo."
            </p>

            <div class="mt-10 inline-block glass-card px-8 py-4 rounded-2xl">
                <p class="font-royal text-lg md:text-2xl tracking-[0.2em] text-ocean-champagne">09 • ENERO • 2027</p>
                <p class="text-xs tracking-[0.3em] uppercase text-white/80 mt-1">Santa Elena, Petén</p>
            </div>
        </div>

        <a href="#cuenta-regresiva" class="absolute bottom-8 z-10 text-ocean-champagne/80 hover:text-ocean-champagne animate-bounce">
            <span class="block text-[10px] tracking-[0.3em] uppercase mb-1">Desliza</span>
            <i class="fas fa-chevron-down text-lg"></i>
        </a>
    </header>

    <!-- CUENTA REGRESIVA -->
    <section id="cuenta-regresiva" class="py-20 px-4 relative z-10">
        <div class="max-w-4xl mx-auto text-center">
            <p class="font-editorial italic text-xl text-ocean-champagne mb-1">El tiempo avanza como la marea...</p>
            <h2 class="font-royal text-2xl md:text-3xl text-white tracking-[0.2em] uppercase mb-12">Falta Muy Poco</h2>

            <div class="grid grid-cols-4 gap-3 md:gap-6 max-w-2xl mx-auto">
                <div class="glass-card rounded-2xl p-4 md:p-6">
                    <span id="days" class="block font-royal text-3xl md:text-5xl gold-shimmer font-bold">00</span>
                    <span class="text-[10px] md:text-xs uppercase tracking-[0.25em] text-white/75 mt-2 block">Días</span>
                </div>
                <div class="glass-card rounded-2xl p-4 md:p-6">
                    <span id="hours" class="block font-royal text-3xl md:text-5xl gold-shimmer font-bold">00</span>
                    <span class="text-[10px] md:text-xs uppercase tracking-[0.25em] text-white/75 mt-2 block">Horas</span>
                </div>
                <div class="glass-card rounded-2xl p-4 md:p-6">
                    <span id="minutes" class="block font-royal text-3xl md:text-5xl gold-shimmer font-bold">00</span>
                    <span class="text-[10px] md:text-xs uppercase tracking-[0.25em] text-white/75 mt-2 block">Minutos</span>
                </div>
                <div class="glass-card rounded-2xl p-4 md:p-6">
                    <span id="seconds" class="block font-royal text-3xl md:text-5xl gold-shimmer font-bold">00</span>
                    <span class="text-[10px] md:text-xs uppercase tracking-[0.25em] text-white/75 mt-2 block">Segundos</span>
                </div>
            </div>
        </div>
    </section>

    <!-- PADRES -->
    <section class="py-20 px-4 relative z-10">
        <div class="max-w-3xl mx-auto text-center">
            <div class="glass-card rounded-[2.5rem] p-8 md:p-14 relative overflow-hidden">
                <i class="fas fa-crown text-ocean-champagne text-3xl mb-6"></i>
                <p class="font-editorial italic text-xl md:text-2xl text-white/90 mb-10 max-w-xl mx-auto leading-relaxed">
                    "Con la bendición de Dios y el amor infinito de quienes han guiado cada uno de mis pasos, tengo el honor de invitarte a celebrar mis XV años."
                </p>
                <h3 class="font-royal text-ocean-champagne text-lg md:text-xl tracking-[0.25em] uppercase mb-8">Mis Padres</h3>
                <div class="grid md:grid-cols-2 gap-8 items-center">
                    <div class="p-5 rounded-2xl bg-abyss/40 border border-ocean-champagne/20">
                        <p class="text-[11px] uppercase tracking-[0.3em] text-ocean-champagne mb-2">Mi Madre</p>
                        <p class="font-editorial text-2xl text-white font-semibold">Vidalia Adely Yaquian Carrillo</p>
                    </div>
                    <div class="p-5 rounded-2xl bg-abyss/40 border border-ocean-champagne/20">
                        <p class="text-[11px] uppercase tracking-[0.3em] text-ocean-champagne mb-2">Mi Padre</p>
                        <p class="font-editorial text-2xl text-white font-semibold">Yefri Natanael Lares Belloso</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CEREMONIA Y RECEPCIÓN -->
    <section class="py-20 px-4 relative z-10">
        <div class="max-w-5xl mx-auto">
            <div class="text-center mb-14">
                <p class="font-editorial italic text-xl text-ocean-champagne mb-1">Acompáñame en cada momento</p>
                <h2 class="font-royal text-2xl md:text-3xl text-white tracking-[0.2em] uppercase">Itinerario & Ubicación</h2>
            </div>

            <div class="grid md:grid-cols-2 gap-8">
                <div class="glass-card rounded-3xl p-8 md:p-10 text-center flex flex-col justify-between">
                    <div>
                        <div class="w-16 h-16 rounded-full bg-abyss/60 border border-ocean-champagne/40 flex items-center justify-center mx-auto mb-6 text-ocean-champagne text-2xl">
                            <i class="fas fa-church"></i>
                        </div>
                        <h3 class="font-royal text-xl md:text-2xl text-white mb-2">Acción de Gracias</h3>
                        <p class="text-ocean-champagne font-medium tracking-widest text-sm uppercase mb-5">09 Enero 2027 • 5:00 PM</p>
                        <p class="font-editorial text-2xl text-white mb-1">Santa Elena, Petén</p>
                        <p class="text-xs tracking-wider text-white/70 uppercase mb-8">Flores, Petén, Guatemala</p>
                    </div>
                    <a href="https://www.google.com/maps/search/?api=1&query=Santa+Elena+Peten+Guatemala" target="_blank" class="inline-flex items-center justify-center w-full py-3.5 px-6 rounded-full border border-ocean-champagne/60 text-ocean-champagne hover:bg-ocean-champagne hover:text-abyss text-xs font-semibold tracking-[0.2em] uppercase transition-all duration-300">
                        <i class="fas fa-location-dot mr-2"></i> Ver en Google Maps
                    </a>
                </div>

                <div class="glass-card rounded-3xl p-8 md:p-10 text-center flex flex-col justify-between">
                    <div>
                        <div class="w-16 h-16 rounded-full bg-abyss/60 border border-ocean-champagne/40 flex items-center justify-center mx-auto mb-6 text-ocean-champagne text-2xl">
                            <i class="fas fa-champagne-glasses"></i>
                        </div>
                        <h3 class="font-royal text-xl md:text-2xl text-white mb-2">Recepción & Gala</h3>
                        <p class="text-ocean-champagne font-medium tracking-widest text-sm uppercase mb-5">09 Enero 2027 • 7:00 PM</p>
                        <p class="font-editorial text-2xl text-white mb-1">Salón de Eventos • Santa Elena</p>
                        <p class="text-xs tracking-wider text-white/70 uppercase mb-8">Flores, Petén, Guatemala</p>
                    </div>
                    <a href="https://www.google.com/maps/search/?api=1&query=Santa+Elena+Peten+Guatemala" target="_blank" class="inline-flex items-center justify-center w-full py-3.5 px-6 rounded-full border border-ocean-champagne/60 text-ocean-champagne hover:bg-ocean-champagne hover:text-abyss text-xs font-semibold tracking-[0.2em] uppercase transition-all duration-300">
                        <i class="fas fa-location-dot mr-2"></i> Ver en Google Maps
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- VESTIMENTA Y REGALOS -->
    <section class="py-16 px-4 relative z-10">
        <div class="max-w-4xl mx-auto grid md:grid-cols-2 gap-8">
            <div class="glass-card rounded-3xl p-8 text-center">
                <i class="fas fa-user-tie text-3xl text-ocean-champagne mb-4"></i>
                <h3 class="font-royal text-lg text-white uppercase tracking-[0.2em] mb-2">Código de Vestimenta</h3>
                <p class="text-ocean-champagne text-sm font-semibold tracking-widest uppercase mb-3">Formal / Gala</p>
                <p class="font-editorial text-lg text-white/85 leading-relaxed">
                    Agradecemos reservar los tonos azul rey y plateado exclusivamente para la quinceañera.
                </p>
            </div>
            <div class="glass-card rounded-3xl p-8 text-center">
                <i class="fas fa-envelope-open-text text-3xl text-ocean-champagne mb-4"></i>
                <h3 class="font-royal text-lg text-white uppercase tracking-[0.2em] mb-2">Lluvia de Sobres</h3>
                <p class="text-ocean-champagne text-sm font-semibold tracking-widest uppercase mb-3">Presente</p>
                <p class="font-editorial text-lg text-white/85 leading-relaxed">
                    Tu compañía es mi mayor alegría. Si deseas obsequiarme un detalle, contaremos con un cofre en la recepción.
                </p>
            </div>
        </div>
    </section>

    <!-- RSVP -->
    <section class="py-24 px-4 relative z-10">
        <div class="max-w-xl mx-auto glass-card p-8 md:p-12 rounded-[2.5rem] border border-ocean-champagne/40">
            <div class="text-center mb-8">
                <span class="text-ocean-champagne text-sm tracking-[0.3em]">✦ ✧ ✦</span>
                <h2 class="font-script text-5xl md:text-6xl gold-shimmer mt-2 mb-2">Confirma tu Asistencia</h2>
                <p class="font-editorial italic text-lg text-white/85">Será un honor contar con tu presencia en esta noche inolvidable.</p>
            </div>

            <form id="rsvp-form" onsubmit="sendWhatsApp(event)" class="space-y-5 text-left">
                <div>
                    <label class="block text-[11px] uppercase tracking-[0.25em] text-ocean-champagne mb-2">Nombre Completo</label>
                    <input type="text" id="guest-name" required placeholder="Ej. Familia Morales" class="w-full px-4 py-3.5 rounded-xl bg-abyss/60 border border-ocean-champagne/30 text-white placeholder-white/40 focus:outline-none focus:border-ocean-champagne">
                </div>
                <div>
                    <label class="block text-[11px] uppercase tracking-[0.25em] text-ocean-champagne mb-2">¿Nos acompañarás?</label>
                    <select id="guest-attendance" class="w-full px-4 py-3.5 rounded-xl bg-abyss/80 border border-ocean-champagne/30 text-white focus:outline-none focus:border-ocean-champagne">
                        <option value="¡Sí, ahí estaré con mucho gusto!">¡Sí, ahí estaré con mucho gusto!</option>
                        <option value="Lamentablemente no podré asistir">Lamentablemente no podré asistir</option>
                    </select>
                </div>
                <div>
                    <label class="block text-[11px] uppercase tracking-[0.25em] text-ocean-champagne mb-2">Número de Invitados</label>
                    <input type="number" id="guest-count" min="1" max="10" value="1" class="w-full px-4 py-3.5 rounded-xl bg-abyss/60 border border-ocean-champagne/30 text-white focus:outline-none focus:border-ocean-champagne">
                </div>
                <div>
                    <label class="block text-[11px] uppercase tracking-[0.25em] text-ocean-champagne mb-2">Dedicatoria para Dilia Abigail</label>
                    <textarea id="guest-message" rows="2" placeholder="Escribe tus buenos deseos..." class="w-full px-4 py-3.5 rounded-xl bg-abyss/60 border border-ocean-champagne/30 text-white placeholder-white/40 focus:outline-none focus:border-ocean-champagne"></textarea>
                </div>
                <button type="submit" class="w-full py-4 mt-4 bg-gradient-to-r from-ocean-champagne via-[#fff1d0] to-ocean-champagne text-abyss font-bold text-xs uppercase tracking-[0.25em] rounded-xl shadow-[0_0_20px_rgba(230,201,137,0.35)] hover:scale-[1.02] transition-all duration-300 flex items-center justify-center gap-2.5">
                    <i class="fab fa-whatsapp text-lg"></i> Confirmar por WhatsApp
                </button>
            </form>
        </div>
    </section>

    <!-- FOOTER -->
    <footer class="py-10 border-t border-ocean-champagne/15 text-center relative z-10">
        <p class="font-script text-3xl text-ocean-champagne mb-1">Dilia Abigail Lares Yaquian</p>
        <p class="text-[11px] tracking-[0.3em] uppercase text-white/60">09 • Enero • 2027 • Santa Elena, Petén</p>
    </footer>

    <!-- SCRIPTS -->
    <script>
        // Partículas flotantes
        function createParticles() {
            const container = document.getElementById('particles-container');
            for (let i = 0; i < 28; i++) {
                const particle = document.createElement('div');
                particle.classList.add('pearl-particle');
                const size = Math.random() * 5 + 2;
                particle.style.width = `${size}px`;
                particle.style.height = `${size}px`;
                particle.style.left = `${Math.random() * 100}vw`;
                particle.style.animationDuration = `${Math.random() * 12 + 10}s`;
                particle.style.animationDelay = `-${Math.random() * 10}s`;
                container.appendChild(particle);
            }
        }
        createParticles();

        // Control de música y bienvenida
        const music = document.getElementById("bg-music");
        const musicIcon = document.getElementById("music-icon");
        const musicBtn = document.getElementById("music-btn");
        let isPlaying = false;

        function enterInvitation() {
            const welcomeScreen = document.getElementById("welcome-screen");
            const body = document.getElementById("main-body");
            
            welcomeScreen.style.opacity = "0";
            welcomeScreen.style.pointerEvents = "none";
            setTimeout(() => {
                welcomeScreen.style.display = "none";
                body.classList.remove("overflow-hidden");
            }, 900);

            music.play().then(() => {
                isPlaying = true;
                musicIcon.classList.remove("fa-music");
                musicIcon.classList.add("fa-pause");
                musicBtn.classList.add("music-active");
            }).catch(error => {
                console.log("Reproducción automática bloqueada por el navegador:", error);
            });
        }

        function toggleMusic() {
            if (isPlaying) {
                music.pause();
                musicIcon.classList.remove("fa-pause");
                musicIcon.classList.add("fa-music");
                musicBtn.classList.remove("music-active");
            } else {
                music.play();
                musicIcon.classList.remove("fa-music");
                musicIcon.classList.add("fa-pause");
                musicBtn.classList.add("music-active");
            }
            isPlaying = !isPlaying;
        }

        // Cuenta regresiva exacta ajustada a Guatemala (09 de Enero de 2027 a las 17:00 / 5:00 PM hora local)
        const eventDate = new Date("2027-01-09T17:00:00-06:00").getTime();

        const countdown = setInterval(function() {
            const now = new Date().getTime();
            const distance = eventDate - now;

            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);

            document.getElementById("days").innerText = days < 10 ? "0" + days : days;
            document.getElementById("hours").innerText = hours < 10 ? "0" + hours : hours;
            document.getElementById("minutes").innerText = minutes < 10 ? "0" + minutes : minutes;
            document.getElementById("seconds").innerText = seconds < 10 ? "0" + seconds : seconds;

            if (distance < 0) {
                clearInterval(countdown);
                document.getElementById("cuenta-regresiva").innerHTML = "<h2 class='font-script text-6xl gold-shimmer'>¡Hoy es el gran día!</h2>";
            }
        }, 1000);

        // Envío de WhatsApp al 5088-9845
        function sendWhatsApp(e) {
            e.preventDefault();
            const phoneNumber = "50250889845"; 
            const name = document.getElementById("guest-name").value;
            const attendance = document.getElementById("guest-attendance").value;
            const count = document.getElementById("guest-count").value;
            const message = document.getElementById("guest-message").value;

            let text = `¡Hola! Soy *${name}*.\nConfirmo mi asistencia a los XV años de *Dilia Abigail Lares Yaquian*:\n\n• *Asistencia:* ${attendance}\n• *Personas:* ${count}`;
            
            if (message.trim() !== "") {
                text += `\n• *Dedicatoria:* "${message}"`;
            }

            const encodedText = encodeURIComponent(text);
            window.open(`https://wa.me/${phoneNumber}?text=${encodedText}`, '_blank');
        }
    </script>
</body>
</html>
