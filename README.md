# Kembangapi```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Generator Kembang Api Interaktif</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;900&display=swap" rel="stylesheet">
    <!-- Tone.js untuk efek suara sintetis -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            overflow: hidden;
            background-color: #050510;
            user-select: none;
            -webkit-user-select: none;
            margin: 0;
            padding: 0;
        }
        canvas {
            display: block;
            width: 100vw;
            height: 100vh;
            cursor: crosshair;
        }
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(255, 255, 255, 0.05);
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(255, 255, 255, 0.2);
            border-radius: 3px;
        }
        input[type="range"] {
            accent-color: #f43f5e;
        }
    </style>
</head>
<body class="relative text-white">

    <!-- Canvas Utama untuk Kembang Api -->
    <canvas id="fireworksCanvas"></canvas>

    <!-- Header / Judul Mengambang -->
    <div class="absolute top-4 left-4 pointer-events-none z-10">
        <h1 class="text-xl sm:text-2xl font-bold tracking-tight bg-gradient-to-r from-rose-400 via-amber-300 to-indigo-400 bg-clip-text text-transparent drop-shadow-md">
            Studio Kembang Api
        </h1>
        <p class="text-xs sm:text-sm text-slate-400 mt-0.5">
            Klik atau ketuk di mana saja pada langit untuk meluncurkan!
        </p>
    </div>

    <!-- Tombol Toggle Panel & Aksi Cepat (Kanan Atas) -->
    <div class="absolute top-4 right-4 z-20 flex items-center gap-2">
        <button id="soundToggleBtn" class="p-2.5 rounded-xl bg-slate-900/70 hover:bg-slate-800/90 border border-slate-700/60 backdrop-blur-md transition shadow-lg flex items-center justify-center" title="Aktifkan/Matikan Suara">
            <svg id="soundOffIcon" xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 text-slate-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M17 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2" />
            </svg>
            <svg id="soundOnIcon" xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 text-emerald-400 hidden" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
            </svg>
        </button>

        <button id="togglePanelBtn" class="px-3.5 py-2.5 rounded-xl bg-slate-900/70 hover:bg-slate-800/90 border border-slate-700/60 backdrop-blur-md transition shadow-lg text-sm font-medium flex items-center gap-2">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-rose-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4" />
            </svg>
            <span class="hidden sm:inline">Pengaturan</span>
        </button>
    </div>

    <!-- Panel Kontrol Kustomisasi -->
    <div id="controlPanel" class="absolute top-16 right-4 z-20 w-72 sm:w-80 bg-slate-900/80 backdrop-blur-xl border border-slate-700/60 rounded-2xl p-4 shadow-2xl transition-all duration-300 max-h-[80vh] overflow-y-auto">
        <div class="space-y-4">
            <!-- Mode Peluncuran Otomatis -->
            <div class="flex items-center justify-between pb-3 border-b border-slate-800">
                <div>
                    <div class="text-sm font-semibold text-slate-200">Pertunjukan Otomatis</div>
                    <div class="text-xs text-slate-400">Luncurkan terus-menerus</div>
                </div>
                <label class="relative inline-flex items-center cursor-pointer">
                    <input type="checkbox" id="autoLaunchToggle" class="sr-only peer" checked>
                    <div class="w-11 h-6 bg-slate-700 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-rose-500"></div>
                </label>
            </div>

            <!-- Bentuk Ledakan -->
            <div>
                <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2">Bentuk Ledakan</label>
                <div class="grid grid-cols-2 gap-2" id="shapeSelector">
                    <button data-shape="random" class="shape-btn active px-3 py-2 rounded-xl text-xs font-medium bg-rose-500/20 border border-rose-500 text-rose-300 transition">Acak</button>
                    <button data-shape="sphere" class="shape-btn px-3 py-2 rounded-xl text-xs font-medium bg-slate-800/60 border border-slate-700/50 text-slate-300 hover:bg-slate-800 transition">Bola Klasik</button>
                    <button data-shape="ring" class="shape-btn px-3 py-2 rounded-xl text-xs font-medium bg-slate-800/60 border border-slate-700/50 text-slate-300 hover:bg-slate-800 transition">Cincin</button>
                    <button data-shape="heart" class="shape-btn px-3 py-2 rounded-xl text-xs font-medium bg-slate-800/60 border border-slate-700/50 text-slate-300 hover:bg-slate-800 transition">Hati</button>
                    <button data-shape="star" class="shape-btn px-3 py-2 rounded-xl text-xs font-medium bg-slate-800/60 border border-slate-700/50 text-slate-300 hover:bg-slate-800 transition">Bintang</button>
                    <button data-shape="willow" class="shape-btn px-3 py-2 rounded-xl text-xs font-medium bg-slate-800/60 border border-slate-700/50 text-slate-300 hover:bg-slate-800 transition">Willow Emas</button>
                    <button data-shape="codots" class="shape-btn col-span-2 px-3 py-2 rounded-xl text-xs font-bold bg-slate-800/60 border border-slate-700/50 text-amber-300 hover:bg-slate-800 transition">✨ Teks: CODOTS</button>
                </div>
            </div>

            <!-- Tema Warna -->
            <div>
                <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2">Palet Warna</label>
                <select id="colorTheme" class="w-full bg-slate-800/90 border border-slate-700 rounded-xl px-3 py-2 text-sm text-slate-200 focus:outline-none focus:border-rose-500">
                    <option value="superrainbow" selected>Super Warna-warni (Spektrum Penuh)</option>
                    <option value="rainbow">Pelangi Tiga Warna</option>
                    <option value="pastel">Permen Pastel Cerah</option>
                    <option value="gold">Emas & Perak Mewah</option>
                    <option value="cyberpunk">Neon Cyberpunk (Pink & Cyan)</option>
                    <option value="merahputih">Merah Putih</option>
                    <option value="emerald">Zamrud & Limau</option>
                </select>
            </div>

            <!-- Slider Kepadatan Partikel -->
            <div>
                <div class="flex justify-between text-xs mb-1">
                    <span class="text-slate-400 font-medium">Ukuran Ledakan</span>
                    <span id="particleCountVal" class="text-rose-400 font-semibold">Sedang</span>
                </div>
                <input type="range" id="particleCount" min="50" max="200" value="110" class="w-full h-1.5 bg-slate-700 rounded-lg cursor-pointer">
            </div>

            <!-- Slider Gravitasi -->
            <div>
                <div class="flex justify-between text-xs mb-1">
                    <span class="text-slate-400 font-medium">Gravitasi</span>
                    <span id="gravityVal" class="text-rose-400 font-semibold">Normal</span>
                </div>
                <input type="range" id="gravitySlider" min="0.02" max="0.15" step="0.01" value="0.06" class="w-full h-1.5 bg-slate-700 rounded-lg cursor-pointer">
            </div>

            <!-- Tombol Spesial: Grand Finale -->
            <div class="pt-2">
                <button id="finaleBtn" class="w-full py-2.5 px-4 rounded-xl font-bold text-sm bg-gradient-to-r from-rose-500 via-amber-500 to-orange-500 hover:from-rose-600 hover:to-orange-600 text-white shadow-lg shadow-rose-500/25 active:scale-95 transition flex items-center justify-center gap-2">
                    <span>LUNCURKAN GRAND FINALE!</span>
                </button>
            </div>
        </div>
    </div>

    <!-- Notifikasi Kecil -->
    <div id="toastMsg" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-30 px-4 py-2 rounded-full bg-slate-800/90 border border-slate-700 text-xs sm:text-sm text-slate-200 shadow-xl opacity-0 pointer-events-none transition-opacity duration-300">
        Pesan
    </div>

    <script>
        /**
         * INISIALISASI CANVAS & VARIABEL UTAMA
         */
        const canvas = document.getElementById('fireworksCanvas');
        const ctx = canvas.getContext('2d');

        let cw = window.innerWidth || 800;
        let ch = window.innerHeight || 600;

        let fireworks = [];
        let particles = [];
        let stars = [];
        let animationStarted = false;

        const config = {
            autoLaunch: true,
            shape: 'random',
            colorTheme: 'superrainbow',
            particleCount: 110,
            gravity: 0.06,
            soundEnabled: false
        };

        let autoLaunchTimer = 0;
        let autoLaunchInterval = 50;

        /**
         * SISTEM AUDIO SINTETIS (TONE.JS)
         */
        let noiseSynth, launchSynth, audioInitialized = false;

        async function initAudio() {
            if (audioInitialized || typeof Tone === 'undefined') return;
            try {
                await Tone.start();
                const filter = new Tone.Filter(400, "lowpass").toDestination();
                noiseSynth = new Tone.NoiseSynth({
                    noise: { type: 'brown' },
                    envelope: {
                        attack: 0.005,
                        decay: 0.6,
                        sustain: 0,
                        release: 0.4
                    }
                }).connect(filter);
                noiseSynth.volume.value = -6;

                launchSynth = new Tone.Synth({
                    oscillator: { type: 'sine' },
                    envelope: { attack: 0.05, decay: 0.3, sustain: 0, release: 0.1 }
                }).toDestination();
                launchSynth.volume.value = -18;

                audioInitialized = true;
            } catch (e) {
                console.warn("Audio gagal diinisialisasi:", e);
            }
        }

        function playLaunchSound() {
            if (!config.soundEnabled || !audioInitialized || !launchSynth) return;
            try {
                const now = Tone.now();
                launchSynth.triggerAttackRelease("C4", "0.25", now);
                launchSynth.frequency.exponentialRampToValueAtTime(800, now + 0.25);
            } catch (e) {}
        }

        function playExplosionSound(sizeMultiplier = 1) {
            if (!config.soundEnabled || !audioInitialized || !noiseSynth) return;
            try {
                noiseSynth.volume.value = Math.min(-2, -10 + (sizeMultiplier * 5));
                noiseSynth.triggerAttackRelease("0.5");
            } catch (e) {}
        }

        /**
         * UTILITAS & BANTUAN
         */
        function random(min, max) {
            return Math.random() * (max - min) + min;
        }

        function calculateDistance(p1x, p1y, p2x, p2y) {
            const xDistance = p1x - p2x;
            const yDistance = p1y - p2y;
            return Math.sqrt(Math.pow(xDistance, 2) + Math.pow(yDistance, 2));
        }

        function showToast(text) {
            const toast = document.getElementById('toastMsg');
            toast.textContent = text;
            toast.classList.remove('opacity-0');
            setTimeout(() => {
                toast.classList.add('opacity-0');
            }, 2500);
        }

        function createStars() {
            stars = [];
            const numStars = Math.max(40, Math.floor((cw * ch) / 9000));
            for (let i = 0; i < numStars; i++) {
                stars.push({
                    x: Math.random() * cw,
                    y: Math.random() * (ch * 0.8),
                    radius: Math.random() * 1.3 + 0.3,
                    alpha: Math.random(),
                    twinkleSpeed: random(0.005, 0.02)
                });
            }
        }

        function resizeCanvas() {
            cw = window.innerWidth || document.documentElement.clientWidth || 800;
            ch = window.innerHeight || document.documentElement.clientHeight || 600;
            canvas.width = cw;
            canvas.height = ch;
            createStars();
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        /**
         * LOGIKA PEMILIHAN WARNA BERDASARKAN TEMA
         */
        function getFireworkColors() {
            const theme = config.colorTheme;
            if (theme === 'superrainbow') {
                const startHue = random(0, 360);
                return [
                    startHue,
                    (startHue + 60) % 360,
                    (startHue + 120) % 360,
                    (startHue + 180) % 360,
                    (startHue + 240) % 360,
                    (startHue + 300) % 360
                ];
            } else if (theme === 'pastel') {
                return ['pastel', 'pastel', 'pastel'];
            } else if (theme === 'gold') {
                return [random(40, 55), random(35, 45), 0];
            } else if (theme === 'cyberpunk') {
                const choices = [320, 185, 280, 55];
                const base = choices[Math.floor(Math.random() * choices.length)];
                return [base, (base + 110) % 360, (base + 220) % 360];
            } else if (theme === 'merahputih') {
                return ['red', 'white'];
            } else if (theme === 'emerald') {
                return [random(120, 160), random(75, 95), 180];
            } else {
                const hue1 = random(0, 360);
                const hue2 = (hue1 + random(60, 180)) % 360;
                const hue3 = (hue2 + random(60, 180)) % 360;
                return [hue1, hue2, hue3];
            }
        }

        /**
         * KELAS ROKET KEMBANG API
         */
        class Firework {
            constructor(sx, sy, tx, ty, customShape = null) {
                this.x = sx;
                this.y = sy;
                this.sx = sx;
                this.sy = sy;
                this.tx = tx;
                this.ty = ty;
                this.distanceToTarget = calculateDistance(sx, sy, tx, ty);
                this.distanceTraveled = 0;

                this.coordinates = [];
                this.coordinateCount = 4;
                while (this.coordinateCount--) {
                    this.coordinates.push([this.x, this.y]);
                }

                this.angle = Math.atan2(ty - sy, tx - sx);
                this.speed = 3;
                this.acceleration = 1.045;
                this.brightness = random(55, 75);
                this.colors = getFireworkColors();
                this.shape = customShape || config.shape;
                if (this.shape === 'random') {
                    const shapes = ['sphere', 'ring', 'heart', 'star', 'willow', 'codots'];
                    this.shape = shapes[Math.floor(Math.random() * shapes.length)];
                }

                playLaunchSound();
            }

            update(index) {
                this.coordinates.pop();
                this.coordinates.unshift([this.x, this.y]);

                this.speed *= this.acceleration;

                const vx = Math.cos(this.angle) * this.speed;
                const vy = Math.sin(this.angle) * this.speed;

                this.distanceTraveled = calculateDistance(this.sx, this.sy, this.x + vx, this.y + vy);

                if (this.distanceTraveled >= this.distanceToTarget) {
                    createExplosion(this.tx, this.ty, this.colors, this.shape);
                    fireworks.splice(index, 1);
                } else {
                    this.x += vx;
                    this.y += vy;
                }
            }

            draw() {
                ctx.beginPath();
                ctx.moveTo(this.coordinates[this.coordinates.length - 1][0], this.coordinates[this.coordinates.length - 1][1]);
                ctx.lineTo(this.x, this.y);

                const primaryColor = this.colors[0];
                if (primaryColor === 'white') {
                    ctx.strokeStyle = 'rgba(255, 255, 255, 0.9)';
                } else if (primaryColor === 'red') {
                    ctx.strokeStyle = 'hsl(355, 95%, 60%)';
                } else if (primaryColor === 'pastel') {
                    ctx.strokeStyle = 'hsl(300, 95%, 80%)';
                } else {
                    ctx.strokeStyle = `hsl(${primaryColor}, 100%, ${this.brightness}%)`;
                }
                ctx.lineWidth = 2.5;
                ctx.stroke();

                ctx.beginPath();
                ctx.arc(this.x, this.y, 2, 0, Math.PI * 2);
                ctx.fillStyle = '#ffffff';
                ctx.fill();
            }
        }

        /**
         * KELAS PARTIKEL PERCIKAN LEDAKAN
         */
        class Particle {
            constructor(x, y, colorSpec, angle, speed, shapeType) {
                this.x = x;
                this.y = y;
                this.coordinates = [];
                this.coordinateCount = shapeType === 'willow' ? 8 : (shapeType === 'codots' ? 3 : 5);
                while (this.coordinateCount--) {
                    this.coordinates.push([this.x, this.y]);
                }

                this.angle = angle;
                this.speed = speed;
                this.isText = shapeType === 'codots';
                this.friction = this.isText ? 0.88 : (shapeType === 'willow' ? 0.94 : 0.955);
                this.gravity = this.isText ? config.gravity * 0.22 : (shapeType === 'willow' ? config.gravity * 1.4 : config.gravity);

                this.isWhite = colorSpec === 'white';
                this.isPastel = colorSpec === 'pastel';

                if (colorSpec === 'red') {
                    this.hue = random(350, 360);
                } else if (typeof colorSpec === 'number') {
                    this.hue = colorSpec + random(-12, 12);
                } else {
                    this.hue = random(0, 360);
                }

                this.hueShift = (config.colorTheme === 'superrainbow' || config.colorTheme === 'rainbow') ? random(0.6, 1.8) : 0;
                this.saturation = this.isPastel ? 95 : 100;
                this.brightness = this.isPastel ? random(72, 86) : random(55, 78);
                this.alpha = 1;
                this.decay = this.isText ? random(0.008, 0.013) : (shapeType === 'willow' ? random(0.007, 0.014) : random(0.012, 0.024));
                this.flicker = Math.random() > 0.55;
            }

            update(index) {
                this.coordinates.pop();
                this.coordinates.unshift([this.x, this.y]);

                this.speed *= this.friction;
                this.x += Math.cos(this.angle) * this.speed;
                this.y += Math.sin(this.angle) * this.speed + this.gravity;
                this.hue = (this.hue + this.hueShift) % 360;
                this.alpha -= this.decay;

                if (this.alpha <= this.decay) {
                    particles.splice(index, 1);
                }
            }

            draw() {
                ctx.beginPath();
                ctx.moveTo(this.coordinates[this.coordinates.length - 1][0], this.coordinates[this.coordinates.length - 1][1]);
                ctx.lineTo(this.x, this.y);

                const currentAlpha = this.flicker ? this.alpha * random(0.55, 1.15) : this.alpha;
                const safeAlpha = Math.max(0, Math.min(1, currentAlpha));

                if (this.isWhite) {
                    ctx.strokeStyle = `rgba(255, 255, 255, ${safeAlpha})`;
                } else {
                    ctx.strokeStyle = `hsla(${this.hue}, ${this.saturation}%, ${this.brightness}%, ${safeAlpha})`;
                }

                ctx.lineWidth = this.isText ? 2.6 : 2.2;
                ctx.stroke();
            }
        }

        /**
         * GENERATOR TITIK HURUF UNTUK TEKS "CODOTS"
         */
        function getCodotsPoints() {
            const offCanvas = document.createElement('canvas');
            offCanvas.width = 460;
            offCanvas.height = 110;
            const oCtx = offCanvas.getContext('2d');

            oCtx.fillStyle = '#ffffff';
            oCtx.font = '900 76px Inter, Arial, sans-serif';
            oCtx.textAlign = 'center';
            oCtx.textBaseline = 'middle';
            oCtx.fillText('CODOTS', offCanvas.width / 2, offCanvas.height / 2);

            const imgData = oCtx.getImageData(0, 0, offCanvas.width, offCanvas.height).data;
            const points = [];
            const step = 4;

            for (let y = 0; y < offCanvas.height; y += step) {
                for (let x = 0; x < offCanvas.width; x += step) {
                    const alphaIndex = (y * offCanvas.width + x) * 4 + 3;
                    if (imgData[alphaIndex] > 128) {
                        points.push({
                            dx: x - offCanvas.width / 2,
                            dy: y - offCanvas.height / 2
                        });
                    }
                }
            }
            return points;
        }

        const codotsLetterPoints = getCodotsPoints();

        /**
         * GENERATOR POLA LEDAKAN
         */
        function createExplosion(x, y, colors, shape) {
            const count = parseInt(config.particleCount, 10);
            playExplosionSound(count / 110);

            if (shape === 'codots') {
                const scaleFactor = Math.min(cw / 650, 1.15);
                codotsLetterPoints.forEach((pt, idx) => {
                    const angle = Math.atan2(pt.dy, pt.dx);
                    const dist = Math.sqrt(pt.dx * pt.dx + pt.dy * pt.dy);
                    const speed = dist * 0.125 * scaleFactor;
                    const color = colors[idx % colors.length];
                    particles.push(new Particle(x, y, color, angle, speed, 'codots'));
                });
            } else if (shape === 'heart') {
                for (let i = 0; i < count; i++) {
                    const t = (Math.PI * 2 * i) / count;
                    const hx = 16 * Math.pow(Math.sin(t), 3);
                    const hy = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));
                    const angle = Math.atan2(hy, hx);
                    const speed = (Math.sqrt(hx * hx + hy * hy) * 0.35) + random(-0.3, 0.3);
                    const color = colors[i % colors.length];
                    particles.push(new Particle(x, y, color, angle, speed, 'heart'));
                }
            } else if (shape === 'star') {
                const spikes = 5;
                for (let i = 0; i < count; i++) {
                    const angle = (Math.PI * 2 * i) / count;
                    const starRadius = 1 + 0.55 * Math.cos(spikes * angle);
                    const speed = starRadius * random(4.5, 6.5);
                    const color = colors[i % colors.length];
                    particles.push(new Particle(x, y, color, angle, speed, 'star'));
                }
            } else if (shape === 'ring') {
                const baseSpeed = random(5, 7);
                for (let i = 0; i < count; i++) {
                    const angle = (Math.PI * 2 * i) / count + random(-0.03, 0.03);
                    const speed = baseSpeed + random(-0.4, 0.4);
                    const color = colors[i % colors.length];
                    particles.push(new Particle(x, y, color, angle, speed, 'ring'));
                }
            } else if (shape === 'willow') {
                for (let i = 0; i < count * 1.2; i++) {
                    const angle = random(0, Math.PI * 2);
                    const speed = random(1.5, 7.5);
                    const color = colors[i % colors.length];
                    particles.push(new Particle(x, y, color, angle, speed, 'willow'));
                }
            } else {
                for (let i = 0; i < count; i++) {
                    const angle = random(0, Math.PI * 2);
                    const speed = random(1, 8.5);
                    const color = colors[i % colors.length];
                    particles.push(new Particle(x, y, color, angle, speed, 'sphere'));
                }
            }
        }

        /**
         * LOOP ANIMASI UTAMA
         */
        function loop() {
            requestAnimationFrame(loop);

            ctx.globalCompositeOperation = 'destination-out';
            ctx.fillStyle = 'rgba(0, 0, 0, 0.16)';
            ctx.fillRect(0, 0, cw, ch);

            ctx.globalCompositeOperation = 'source-over';
            for (let i = 0; i < stars.length; i++) {
                const s = stars[i];
                s.alpha += s.twinkleSpeed;
                if (s.alpha > 1 || s.alpha < 0.2) s.twinkleSpeed *= -1;
                ctx.beginPath();
                ctx.arc(s.x, s.y, s.radius, 0, Math.PI * 2);
                ctx.fillStyle = `rgba(255, 255, 255, ${Math.max(0.1, Math.min(1, s.alpha))})`;
                ctx.fill();
            }

            ctx.globalCompositeOperation = 'lighter';

            let i = fireworks.length;
            while (i--) {
                fireworks[i].draw();
                fireworks[i].update(i);
            }

            let j = particles.length;
            while (j--) {
                particles[j].draw();
                particles[j].update(j);
            }

            if (config.autoLaunch) {
                autoLaunchTimer++;
                if (autoLaunchTimer >= autoLaunchInterval) {
                    const startX = random(cw * 0.2, cw * 0.8);
                    const targetX = random(cw * 0.15, cw * 0.85);
                    const targetY = random(ch * 0.15, ch * 0.48);
                    fireworks.push(new Firework(startX, ch, targetX, targetY));
                    autoLaunchTimer = 0;
                    autoLaunchInterval = random(35, 75);
                }
            }
        }

        /**
         * INTERAKSI PENGGUNA & EVENT LISTENER UI
         */
        function launchAt(x, y) {
            if (!audioInitialized && config.soundEnabled) {
                initAudio();
            }
            const startX = cw / 2 + random(-cw * 0.25, cw * 0.25);
            fireworks.push(new Firework(startX, ch, x, y));
        }

        canvas.addEventListener('mousedown', (e) => {
            launchAt(e.clientX, e.clientY);
        });

        canvas.addEventListener('touchstart', (e) => {
            e.preventDefault();
            for (let i = 0; i < e.touches.length; i++) {
                launchAt(e.touches[i].clientX, e.touches[i].clientY);
            }
        }, { passive: false });

        const togglePanelBtn = document.getElementById('togglePanelBtn');
        const controlPanel = document.getElementById('controlPanel');
        let panelOpen = true;

        togglePanelBtn.addEventListener('click', () => {
            panelOpen = !panelOpen;
            if (panelOpen) {
                controlPanel.classList.remove('opacity-0', 'pointer-events-none', 'scale-95');
            } else {
                controlPanel.classList.add('opacity-0', 'pointer-events-none', 'scale-95');
            }
        });

        const soundToggleBtn = document.getElementById('soundToggleBtn');
        const soundOffIcon = document.getElementById('soundOffIcon');
        const soundOnIcon = document.getElementById('soundOnIcon');

        soundToggleBtn.addEventListener('click', async () => {
            if (!audioInitialized) {
                await initAudio();
            }
            config.soundEnabled = !config.soundEnabled;
            if (config.soundEnabled) {
                soundOffIcon.classList.add('hidden');
                soundOnIcon.classList.remove('hidden');
                showToast('Efek suara diaktifkan');
            } else {
                soundOnIcon.classList.add('hidden');
                soundOffIcon.classList.remove('hidden');
                showToast('Efek suara dimatikan');
            }
        });

        document.getElementById('autoLaunchToggle').addEventListener('change', (e) => {
            config.autoLaunch = e.target.checked;
        });

        const shapeBtns = document.querySelectorAll('.shape-btn');
        shapeBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                shapeBtns.forEach(b => {
                    b.classList.remove('active', 'bg-rose-500/20', 'border-rose-500', 'text-rose-300');
                    b.classList.add('bg-slate-800/60', 'border-slate-700/50');
                });
                btn.classList.add('active', 'bg-rose-500/20', 'border-rose-500', 'text-rose-300');
                btn.classList.remove('bg-slate-800/60', 'border-slate-700/50');
                config.shape = btn.getAttribute('data-shape');
            });
        });

        document.getElementById('colorTheme').addEventListener('change', (e) => {
            config.colorTheme = e.target.value;
        });

        const particleCountSlider = document.getElementById('particleCount');
        const particleCountVal = document.getElementById('particleCountVal');
        particleCountSlider.addEventListener('input', (e) => {
            const val = parseInt(e.target.value, 10);
            config.particleCount = val;
            if (val < 80) particleCountVal.textContent = 'Kecil';
            else if (val < 150) particleCountVal.textContent = 'Sedang';
            else particleCountVal.textContent = 'Raksasa';
        });

        const gravitySlider = document.getElementById('gravitySlider');
        const gravityVal = document.getElementById('gravityVal');
        gravitySlider.addEventListener('input', (e) => {
            const val = parseFloat(e.target.value);
            config.gravity = val;
            if (val <= 0.04) gravityVal.textContent = 'Ringan (Melayang)';
            else if (val <= 0.09) gravityVal.textContent = 'Normal';
            else gravityVal.textContent = 'Berat';
        });

        document.getElementById('finaleBtn').addEventListener('click', () => {
            if (!audioInitialized && config.soundEnabled) initAudio();
            showToast('Grand Finale Dimulai!');

            const volleyCount = 12;
            for (let i = 0; i < volleyCount; i++) {
                setTimeout(() => {
                    const sx = random(cw * 0.1, cw * 0.9);
                    const tx = random(cw * 0.15, cw * 0.85);
                    const ty = random(ch * 0.15, ch * 0.45);
                    fireworks.push(new Firework(sx, ch, tx, ty));
                }, i * 180);
            }
        });

        function startApp() {
            if (animationStarted) return;
            animationStarted = true;
            resizeCanvas();
            loop();
            setTimeout(() => {
                fireworks.push(new Firework(cw * 0.5, ch, cw * 0.5, ch * 0.32, 'codots'));
            }, 250);
        }

        window.onload = startApp;
        if (document.readyState === 'complete' || document.readyState === 'interactive') {
            startApp();
        }
    </script>
</body>
</html>

```
