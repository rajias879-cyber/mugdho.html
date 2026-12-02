# mugdho.html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>J.A.R.V.I.S. Biographical Report // Misbahur Rashid Mugdho</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Orbitron (HUD Headers), Rajdhani (Technical Report Text), Inter (Clean Body) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Orbitron:wght@500;700;800;900&family=Rajdhani:wght@500;600;700&display=swap" rel="stylesheet">
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            hud: ['Orbitron', 'sans-serif'],
            tech: ['Rajdhani', 'sans-serif'],
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            stark: {
              bg: '#030812',
              cyan: '#00f3ff',
              blue: '#0088ff',
              crimson: '#ff2a4b',
              gold: '#ffbe0b',
              emerald: '#00f59b',
            }
          }
        }
      }
    }
  </script>

  <style>
    :root {
      --primary-glow: #00f3ff;
      --secondary-glow: #ffbe0b;
      --accent-crimson: #ff2a4b;
      --grid-line: rgba(0, 243, 255, 0.055);
      --core-radial: rgba(0, 136, 255, 0.18);
      --card-border: rgba(0, 243, 255, 0.28);
    }

    /* Stealth Hologram Mode Variables */
    body.stealth-mode {
      --primary-glow: #38bdf8;
      --secondary-glow: #00f59b;
      --accent-crimson: #818cf8;
      --grid-line: rgba(56, 189, 248, 0.06);
      --core-radial: rgba(0, 245, 155, 0.14);
      --card-border: rgba(56, 189, 248, 0.32);
    }

    /* Deep Cosmic Navy & Holographic Grid */
    body {
      background-color: #030812;
      color: #e6f4ff;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      transition: background-color 0.5s ease;
    }

    .hud-grid-bg {
      background-image:
        linear-gradient(to right, var(--grid-line) 1px, transparent 1px),
        linear-gradient(to bottom, var(--grid-line) 1px, transparent 1px),
        radial-gradient(circle at 50% 45%, var(--core-radial) 0%, rgba(3, 8, 18, 0.97) 72%);
      background-size: 46px 46px, 46px 46px, 100% 100%;
      background-position: center center;
    }

    /* Arc Reactor Rotation & Pulse Keyframes */
    @keyframes spinCW {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    @keyframes spinCCW {
      from { transform: rotate(360deg); }
      to { transform: rotate(0deg); }
    }
    @keyframes reactorPulse {
      0%, 100% {
        filter: drop-shadow(0 0 20px rgba(0, 243, 255, 0.9)) drop-shadow(0 0 46px rgba(0, 136, 255, 0.7));
        transform: scale(1);
      }
      50% {
        filter: drop-shadow(0 0 32px rgba(0, 243, 255, 1)) drop-shadow(0 0 70px rgba(255, 190, 11, 0.5));
        transform: scale(1.035);
      }
    }
    @keyframes scanlineSweep {
      0% { transform: translateY(-100%); }
      100% { transform: translateY(100vh); }
    }
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-10px); }
    }
    @keyframes shockwaveExpand {
      0% {
        width: 12px;
        height: 12px;
        opacity: 0.95;
        border-width: 3px;
      }
      100% {
        width: 180px;
        height: 180px;
        opacity: 0;
        border-width: 1px;
      }
    }

    .ring-cw-slow {
      transform-origin: 250px 250px;
      animation: spinCW 42s linear infinite;
    }
    .ring-ccw-med {
      transform-origin: 250px 250px;
      animation: spinCCW 24s linear infinite;
    }
    .ring-cw-fast {
      transform-origin: 250px 250px;
      animation: spinCW 13s linear infinite;
    }
    .reactor-core-pulse {
      transform-origin: 250px 250px;
      animation: reactorPulse 3.4s ease-in-out infinite;
    }

    /* HUD Scanline Beam */
    .hud-scanline {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 3px;
      background: linear-gradient(90deg, transparent, var(--primary-glow), var(--secondary-glow), var(--accent-crimson), transparent);
      opacity: 0.55;
      pointer-events: none;
      z-index: 45;
      animation: scanlineSweep 7.5s linear infinite;
    }

    /* Click Shockwave Ripple */
    .hud-ripple {
      position: fixed;
      border-radius: 9999px;
      border-style: solid;
      border-color: var(--primary-glow);
      box-shadow: 0 0 18px var(--primary-glow), inset 0 0 12px var(--secondary-glow);
      transform: translate(-50%, -50%);
      pointer-events: none;
      z-index: 60;
      animation: shockwaveExpand 0.65s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* Glassmorphic Holographic Report Card */
    .dossier-card {
      position: relative;
      background: linear-gradient(135deg, rgba(10, 24, 48, 0.80) 0%, rgba(5, 13, 28, 0.90) 100%);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid var(--card-border);
      box-shadow: 0 14px 45px rgba(0, 0, 0, 0.6), inset 0 0 28px rgba(0, 243, 255, 0.06);
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.3s ease, box-shadow 0.3s ease;
      transform-style: preserve-3d;
    }
    .dossier-card:hover {
      border-color: var(--primary-glow);
      box-shadow: 0 18px 54px rgba(0, 136, 255, 0.24), inset 0 0 32px rgba(0, 243, 255, 0.12);
    }

    /* Corner HUD Brackets (Mark LXXXV Red, Gold & Cyan) */
    .hud-bracket {
      position: absolute;
      width: 20px;
      height: 20px;
      pointer-events: none;
      transition: all 0.3s ease;
    }
    .dossier-card:hover .hud-bracket {
      width: 28px;
      height: 28px;
    }
    .bracket-tl { top: -1px; left: -1px; border-top: 2.5px solid var(--primary-glow); border-left: 2.5px solid var(--primary-glow); border-top-left-radius: 1rem; }
    .bracket-tr { top: -1px; right: -1px; border-top: 2.5px solid var(--secondary-glow); border-right: 2.5px solid var(--secondary-glow); border-top-right-radius: 1rem; }
    .bracket-bl { bottom: -1px; left: -1px; border-bottom: 2.5px solid var(--accent-crimson); border-left: 2.5px solid var(--accent-crimson); border-bottom-left-radius: 1rem; }
    .bracket-br { bottom: -1px; right: -1px; border-bottom: 2.5px solid var(--primary-glow); border-right: 2.5px solid var(--primary-glow); border-bottom-right-radius: 1rem; }

    /* Dedicated CSS Flexbox Side-by-Side Report Layout */
    .flex-report-row {
      display: flex;
      flex-direction: row;
      align-items: stretch;
      gap: 2.25rem;
    }
    .flex-report-row.reverse {
      flex-direction: row-reverse;
    }
    .flex-text-pane {
      flex: 1 1 54%;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }
    .flex-media-pane {
      flex: 1 1 46%;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    @media (max-width: 900px) {
      .flex-report-row,
      .flex-report-row.reverse {
        flex-direction: column;
        gap: 1.5rem;
      }
      .flex-text-pane,
      .flex-media-pane {
        flex: 1 1 100%;
      }
    }

    /* Neon Text Glow Utilities */
    .glow-cyan { text-shadow: 0 0 16px rgba(0, 243, 255, 0.7); }
    .glow-gold { text-shadow: 0 0 16px rgba(255, 190, 11, 0.7); }
    .glow-crimson { text-shadow: 0 0 16px rgba(255, 42, 75, 0.7); }

    /* Custom Scrollbar */
    ::-webkit-scrollbar { width: 8px; }
    ::-webkit-scrollbar-track { background: #030812; }
    ::-webkit-scrollbar-thumb { background: linear-gradient(180deg, #00f3ff, #0088ff, #ffbe0b, #ff2a4b); border-radius: 9999px; }
  </style>
</head>
<body class="hud-grid-bg min-h-screen selection:bg-cyan-400 selection:text-slate-950">

  <!-- Top Scroll Progress Bar -->
  <div id="scroll-progress" class="fixed top-0 left-0 h-[3px] w-0 bg-gradient-to-r from-[#00f3ff] via-[#ffbe0b] to-[#ff2a4b] z-[60] shadow-[0_0_12px_#00f3ff]"></div>

  <!-- Continuous Subtle HUD Scanline -->
  <div class="hud-scanline"></div>

  <!-- FIXED BACKGROUND PARALLAX STAGE: STARK ARC REACTOR + MULTI-LAYERED PARTICLES -->
  <div id="parallax-stage" class="fixed inset-0 pointer-events-none z-0 flex items-center justify-center overflow-hidden">
    <!-- Multi-Color Ambient Auroras (Stark Crimson, Arc Gold, Electric Blue & Cyan) -->
    <div id="parallax-aurora-1" class="absolute -top-28 -left-24 w-[480px] h-[480px] rounded-full bg-cyan-500/18 blur-[115px] transition-transform duration-300 ease-out"></div>
    <div id="parallax-aurora-2" class="absolute -bottom-20 -right-20 w-[520px] h-[520px] rounded-full bg-amber-500/14 blur-[125px] transition-transform duration-300 ease-out"></div>
    <div id="parallax-aurora-3" class="absolute top-1/3 left-1/5 w-[420px] h-[420px] rounded-full bg-rose-600/14 blur-[120px] transition-transform duration-300 ease-out"></div>

    <!-- Center Mouse-Reactive Stark Arc Reactor Core -->
    <div id="arc-reactor-wrapper" class="relative w-[350px] h-[350px] sm:w-[520px] sm:h-[520px] md:w-[660px] md:h-[660px] opacity-65 transition-transform duration-150 ease-out">
      <svg viewBox="0 0 500 500" class="w-full h-full overflow-visible">
        <defs>
          <radialGradient id="reactorGlow" cx="50%" cy="50%" r="50%">
            <stop offset="0%" stop-color="#ffffff" stop-opacity="0.98" />
            <stop offset="26%" stop-color="#00f3ff" stop-opacity="0.82" />
            <stop offset="60%" stop-color="#0088ff" stop-opacity="0.30" />
            <stop offset="100%" stop-color="#030812" stop-opacity="0" />
          </radialGradient>
          <linearGradient id="starkArmorGrad" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#00f3ff" />
            <stop offset="50%" stop-color="#ffbe0b" />
            <stop offset="100%" stop-color="#ff2a4b" />
          </linearGradient>
        </defs>

        <!-- Ambient Reactor Halo -->
        <circle cx="250" cy="250" r="240" fill="url(#reactorGlow)" />

        <!-- Outer Calibrated Degree Ring (CW Slow) -->
        <g class="ring-cw-slow">
          <circle cx="250" cy="250" r="232" fill="none" stroke="rgba(0, 243, 255, 0.42)" stroke-width="1.5" stroke-dasharray="6 10 2 10" />
          <circle cx="250" cy="250" r="216" fill="none" stroke="rgba(255, 190, 11, 0.45)" stroke-width="2.2" stroke-dasharray="48 24 12 24" />
          <!-- Cardinal Precision Crosshairs -->
          <line x1="250" y1="8" x2="250" y2="28" stroke="#00f3ff" stroke-width="2.5" />
          <line x1="250" y1="472" x2="250" y2="492" stroke="#00f3ff" stroke-width="2.5" />
          <line x1="8" y1="250" x2="28" y2="250" stroke="#ffbe0b" stroke-width="2.5" />
          <line x1="472" y1="250" x2="492" y2="250" stroke="#ffbe0b" stroke-width="2.5" />
        </g>

        <!-- Secondary Stark Gold & Crimson Electromagnetic Coil Ring (CCW Medium) -->
        <g class="ring-ccw-med">
          <circle cx="250" cy="250" r="184" fill="none" stroke="url(#starkArmorGrad)" stroke-width="5.5" stroke-dasharray="24 14" opacity="0.88" />
          <circle cx="250" cy="250" r="165" fill="none" stroke="rgba(0, 243, 255, 0.55)" stroke-width="1.5" stroke-dasharray="4 6" />
          <!-- 10 Palladium/New-Element Coil Nodes -->
          <g stroke="#ffbe0b" stroke-width="3.2" opacity="0.9">
            <line x1="250" y1="66" x2="250" y2="92" />
            <line x1="358" y1="101" x2="343" y2="122" />
            <line x1="425" y1="193" x2="400" y2="201" />
            <line x1="425" y1="307" x2="400" y2="299" />
            <line x1="358" y1="399" x2="343" y2="378" />
            <line x1="250" y1="434" x2="250" y2="408" />
            <line x1="142" y1="399" x2="157" y2="378" />
            <line x1="75" y1="307" x2="100" y2="299" />
            <line x1="75" y1="193" x2="100" y2="201" />
            <line x1="142" y1="101" x2="157" y2="122" />
          </g>
        </g>

        <!-- Inner High-Energy Plasma Containment Ring (CW Fast) -->
        <g class="ring-cw-fast">
          <circle cx="250" cy="250" r="132" fill="none" stroke="#00f3ff" stroke-width="3.5" stroke-dasharray="32 14 8 14" />
          <circle cx="250" cy="250" r="113" fill="none" stroke="#ff2a4b" stroke-width="2.2" stroke-dasharray="14 18" opacity="0.82" />
        </g>

        <!-- Central Glowing Mark VI / LXXXV Inverted Triangle Core -->
        <g class="reactor-core-pulse">
          <circle cx="250" cy="250" r="85" fill="rgba(0, 243, 255, 0.16)" stroke="#00f3ff" stroke-width="2.5" />
          <polygon points="250,320 184,206 316,206" fill="rgba(0, 243, 255, 0.25)" stroke="#ffffff" stroke-width="3.5" stroke-linejoin="round" />
          <polygon points="250,296 204,217 296,217" fill="rgba(255, 255, 255, 0.72)" stroke="#00f3ff" stroke-width="2" stroke-linejoin="round" />
          <circle cx="250" cy="248" r="24" fill="#ffffff" />
        </g>
      </svg>
    </div>

    <!-- Floating Parallax Telemetry Nodes & Particles -->
    <div id="parallax-hud-floaters" class="absolute inset-0 transition-transform duration-200 ease-out">
      <div class="hidden lg:block absolute top-28 left-8 font-hud text-[11px] tracking-widest text-cyan-300/60 border-l-2 border-cyan-400/50 pl-3">
        <div>LAT // 24.3745° N [RAJSHAHI]</div>
        <div>LON // 88.6042° E [BANGLADESH]</div>
        <div class="text-amber-400/75 mt-1">ARC_OUTPUT: 3.2 GJ/SEC</div>
      </div>

      <div class="hidden lg:block absolute bottom-24 right-8 font-hud text-[11px] tracking-widest text-right text-cyan-300/60 border-r-2 border-amber-400/60 pr-3">
        <div>AI_CORE // J.A.R.V.I.S. MK-LXXXV</div>
        <div>FILE_01 // MUGDHO-SHIMUL-XI</div>
        <div class="text-rose-400/75 mt-1" id="cursor-telemetry">CURSOR_XY: 0.00, 0.00</div>
      </div>

      <!-- Floating Geometric HUD Sparks -->
      <div class="hidden md:block absolute top-1/4 right-16 w-3 h-3 rotate-45 border border-amber-400/60 shadow-[0_0_10px_#ffbe0b]"></div>
      <div class="hidden md:block absolute bottom-1/3 left-16 w-2.5 h-2.5 rounded-full bg-cyan-400/50 shadow-[0_0_12px_#00f3ff]"></div>
      <div class="hidden md:block absolute top-2/3 right-1/4 w-2 h-2 rotate-45 bg-rose-500/60 shadow-[0_0_10px_#ff2a4b]"></div>
    </div>
  </div>

  <!-- MAIN FOREGROUND CONTENT -->
  <div class="relative z-10">

    <!-- STICKY J.A.R.V.I.S. COMMAND HEADER -->
    <header class="sticky top-0 z-50 backdrop-blur-xl bg-[#030812]/85 border-b border-cyan-500/25 shadow-lg shadow-cyan-950/40">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
        <!-- Brand / Report Identifier -->
        <a href="#top" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-cyan-500/20 via-blue-600/20 to-amber-500/20 border border-cyan-400 flex items-center justify-center shadow-[0_0_14px_rgba(0,243,255,0.45)] group-hover:rotate-90 transition-transform duration-500">
            <i class="fa-solid fa-atom text-cyan-300 text-lg"></i>
          </div>
          <div>
            <span class="font-hud text-xs sm:text-sm font-extrabold tracking-wider text-white block">
              J.A.R.V.I.S. <span class="text-cyan-400">REPORT</span> <span class="text-amber-400 text-[11px]">// FILE-01</span>
            </span>
            <span class="font-tech text-[11px] tracking-widest text-slate-300 uppercase block -mt-0.5">
              Misbahur Rashid Mugdho
            </span>
          </div>
        </a>

        <!-- Section Quick-Links -->
        <nav class="flex items-center flex-wrap gap-1.5 sm:gap-2 font-hud text-[11px] sm:text-xs">
          <a href="#life-story" class="px-2.5 py-1.5 rounded-lg bg-cyan-500/12 hover:bg-cyan-400/25 text-cyan-200 border border-cyan-400/35 transition">01. BIO</a>
          <a href="#sports" class="px-2.5 py-1.5 rounded-lg bg-sky-500/12 hover:bg-sky-400/25 text-sky-200 border border-sky-400/35 transition">02. SPORTS</a>
          <a href="#music" class="px-2.5 py-1.5 rounded-lg bg-rose-500/12 hover:bg-rose-400/25 text-rose-200 border border-rose-400/35 transition">03. MUSIC</a>
          <a href="#travel" class="px-2.5 py-1.5 rounded-lg bg-emerald-500/12 hover:bg-emerald-400/25 text-emerald-200 border border-emerald-400/35 transition">04. TRAVEL</a>
          <a href="#photography" class="px-2.5 py-1.5 rounded-lg bg-amber-500/12 hover:bg-amber-400/25 text-amber-200 border border-amber-400/35 transition">05. LENS</a>
        </nav>

        <!-- Interactive Armor Mode & HUD Scan Controls -->
        <div class="flex items-center gap-2">
          <button id="armor-toggle-btn" onclick="toggleArmorMode()" title="Switch Stark Armor HUD Palette" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg font-hud text-[11px] font-bold bg-amber-500/15 hover:bg-amber-400/30 text-amber-300 border border-amber-400/50 shadow-[0_0_12px_rgba(255,190,11,0.2)] transition cursor-pointer">
            <i class="fa-solid fa-palette"></i>
            <span id="armor-mode-label">MARK LXXXV</span>
          </button>

          <button onclick="triggerJarvisScan()" class="hidden sm:inline-flex items-center gap-2 px-3 py-1.5 rounded-lg font-hud text-[11px] font-bold bg-gradient-to-r from-cyan-500/20 via-blue-600/20 to-rose-500/20 hover:from-cyan-400/35 hover:to-rose-400/35 text-cyan-200 border border-cyan-400/50 shadow-[0_0_14px_rgba(0,243,255,0.25)] transition cursor-pointer">
            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
            <span>SCAN</span>
          </button>
        </div>
      </div>
    </header>

    <!-- HERO DOSSIER INTRODUCTION SECTION -->
    <section id="top" class="max-w-6xl mx-auto px-4 sm:px-6 pt-10 pb-12 sm:pt-14 sm:pb-16">
      <div class="dossier-card rounded-2xl p-6 sm:p-10 md:p-12 overflow-hidden" data-tilt>
        <span class="hud-bracket bracket-tl"></span>
        <span class="hud-bracket bracket-tr"></span>
        <span class="hud-bracket bracket-bl"></span>
        <span class="hud-bracket bracket-br"></span>

        <!-- Top Telemetry Header Strip -->
        <div class="flex flex-wrap items-center justify-between gap-3 pb-5 mb-6 border-b border-cyan-500/25 font-hud text-xs tracking-widest">
          <div class="flex items-center gap-2.5 text-cyan-300">
            <span class="inline-block w-2.5 h-2.5 rounded-full bg-cyan-400 shadow-[0_0_10px_#00f3ff]"></span>
            <span>J.A.R.V.I.S. BIOGRAPHICAL REPORT // FILE-01</span>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <span class="px-2.5 py-0.5 rounded-md bg-rose-500/15 border border-rose-400/45 text-rose-300">INSTITUTION: RAJCPSC</span>
            <span class="px-2.5 py-0.5 rounded-md bg-amber-500/15 border border-amber-400/45 text-amber-300">1ST YEAR • SHIMUL FORM</span>
          </div>
        </div>

        <!-- Hero Split Flexbox: Left Intro + Right Live Facebook Profile Card -->
        <div class="flex flex-col lg:flex-row items-start lg:items-center justify-between gap-8 mb-8">
          <div class="flex-1">
            <!-- Exact Required Introductory Line Highlighted Prominently -->
            <div class="mb-5">
              <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-gradient-to-r from-cyan-500/20 to-amber-500/15 border border-cyan-400/45 text-cyan-200 font-tech text-sm font-bold tracking-wider uppercase mb-4">
                <i class="fa-solid fa-shield-halved text-amber-400"></i>
                <span>PRIMARY SUBJECT IDENTIFICATION</span>
              </div>

              <h1 class="font-hud text-2xl sm:text-3xl md:text-4xl lg:text-[2.45rem] font-extrabold leading-tight text-white tracking-tight">
                <span class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-300 via-white to-amber-300 glow-cyan">
                  Assalamu Alaikum, I am Misbahur Rashid Mugdho. I am a first-year student at Rajshahi Cantonment Public School and College, in the Shimul form.
                </span>
              </h1>
            </div>

            <p class="text-slate-200/90 text-base sm:text-lg leading-relaxed max-w-3xl">
              Welcome to my interactive personal portfolio and biographical report. Powered by a responsive <span class="text-cyan-300 font-semibold">J.A.R.V.I.S. AI HUD</span> and multi-layered <span class="text-amber-300 font-semibold">Stark Arc Reactor</span> parallax engine, this dossier presents a structured overview of my academic roots, sporting passion, Bangla rock rhythm section journey, mountain expeditions, and photography craft.
            </p>
          </div>

          <!-- Interactive J.A.R.V.I.S. Facebook Profile Card with Visible Profile Photo -->
          <a
            href="https://www.facebook.com/share/18wUAeaP14/"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Visit Misbahur Rashid Mugdho on Facebook"
            class="w-full lg:w-[310px] shrink-0 rounded-2xl bg-gradient-to-b from-[#0b1f3f]/95 to-[#061124]/95 border border-sky-400/50 hover:border-cyan-300 p-5 shadow-[0_0_28px_rgba(24,119,242,0.28)] hover:shadow-[0_0_38px_rgba(0,243,255,0.45)] transition-all duration-300 group flex flex-col items-center text-center"
          >
            <div class="w-full flex items-center justify-between font-hud text-[10px] tracking-widest text-sky-300 mb-3 pb-2 border-b border-sky-400/25">
              <span class="flex items-center gap-1.5"><i class="fa-brands fa-facebook text-sky-400 text-xs"></i> SOCIAL UPLINK</span>
              <span class="px-2 py-0.5 rounded bg-sky-500/20 text-cyan-300">LIVE</span>
            </div>

            <!-- Glowing Circular Profile Picture Frame -->
            <div class="relative w-24 h-24 sm:w-28 sm:h-28 mb-3.5">
              <div class="absolute -inset-1 rounded-full bg-gradient-to-tr from-[#1877F2] via-[#00f3ff] to-[#ffbe0b] opacity-85 group-hover:rotate-180 transition-transform duration-700"></div>
              <img
                src="C:\Users\abc\Pictures\image_7a751d30.jpg.jpeg"
                onerror="this.onerror=null;this.src='https://placehold.co/300x300/081428/00f3ff?text=M.+R.+MUGDHO';"
                alt="Misbahur Rashid Mugdho Facebook Profile Picture"
                class="relative w-full h-full rounded-full object-cover object-top border-2 border-[#030812]"
              />
              <!-- Verified Facebook Icon Badge -->
              <span class="absolute bottom-0.5 right-0.5 w-7 h-7 rounded-full bg-[#1877F2] border-2 border-[#030812] flex items-center justify-center text-white shadow-md">
                <i class="fa-brands fa-facebook-f text-xs"></i>
              </span>
            </div>

            <div class="font-hud text-sm font-bold text-white group-hover:text-cyan-300 transition">
              Misbahur Rashid Mugdho
            </div>
            <div class="font-tech text-xs text-sky-300/90 tracking-wide mt-0.5 mb-3.5">
              Official Facebook Profile
            </div>

            <span class="w-full inline-flex items-center justify-center gap-2 px-4 py-2 rounded-xl font-hud text-[11px] font-bold tracking-wider bg-gradient-to-r from-[#1877F2] to-cyan-500 text-white shadow-[0_0_16px_rgba(24,119,242,0.5)] group-hover:scale-[1.03] transition-transform">
              <i class="fa-brands fa-facebook"></i>
              <span>OPEN FACEBOOK PROFILE</span>
              <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
            </span>
          </a>
        </div>

        <!-- Quick Telemetry Summary Bar (CSS Flexbox) -->
        <div class="flex flex-wrap gap-3 sm:gap-4">
          <div class="flex-1 min-w-[170px] rounded-xl bg-slate-900/80 border border-cyan-400/35 p-3.5">
            <div class="font-hud text-[10px] tracking-widest text-cyan-400 uppercase">COLLEGE</div>
            <div class="font-tech text-base sm:text-lg font-bold text-white mt-0.5">Rajshahi Cantonment Public School & College</div>
          </div>
          <div class="flex-1 min-w-[140px] rounded-xl bg-slate-900/80 border border-amber-400/35 p-3.5">
            <div class="font-hud text-[10px] tracking-widest text-amber-400 uppercase">ACADEMIC FORM</div>
            <div class="font-tech text-base sm:text-lg font-bold text-white mt-0.5">1st Year • Shimul Form</div>
          </div>
          <div class="flex-1 min-w-[150px] rounded-xl bg-slate-900/80 border border-rose-400/35 p-3.5">
            <div class="font-hud text-[10px] tracking-widest text-rose-400 uppercase">BANGLA ROCK</div>
            <div class="font-tech text-base sm:text-lg font-bold text-white mt-0.5">‘ZAATRA’ (Drums & Bass)</div>
          </div>
          <div class="flex-1 min-w-[145px] rounded-xl bg-slate-900/80 border border-emerald-400/35 p-3.5">
            <div class="font-hud text-[10px] tracking-widest text-emerald-400 uppercase">SPORTS ALLEGIANCE</div>
            <div class="font-tech text-base sm:text-lg font-bold text-white mt-0.5">Cricket & Argentina LM10</div>
          </div>
        </div>
      </div>
    </section>

    <!-- REPORT DOSSIER MODULES CONTAINER -->
    <main class="max-w-6xl mx-auto px-4 sm:px-6 space-y-10 sm:space-y-14 pb-20">

      <!-- ===================================================================== -->
      <!-- SECTION 01: LIFE STORY (CSS FLEXBOX: TEXT LEFT, IMAGE RIGHT)          -->
      <!-- ===================================================================== -->
      <article id="life-story" class="dossier-card rounded-2xl p-6 sm:p-8 md:p-10" data-tilt>
        <span class="hud-bracket bracket-tl"></span>
        <span class="hud-bracket bracket-tr"></span>
        <span class="hud-bracket bracket-bl"></span>
        <span class="hud-bracket bracket-br"></span>

        <div class="flex-report-row">
          <!-- Left Flex Segment: Written Report -->
          <div class="flex-text-pane">
            <div>
              <div class="flex items-center justify-between gap-2 mb-3">
                <span class="font-hud text-xs tracking-widest text-cyan-300 bg-cyan-500/15 border border-cyan-400/35 px-3 py-1 rounded-md">
                  SECTION 01 // LIFE STORY
                </span>
                <span class="font-tech text-xs text-amber-300 tracking-wider font-semibold">STATUS: VERIFIED</span>
              </div>

              <h2 class="font-hud text-2xl sm:text-3xl font-bold text-white mb-4 glow-cyan">
                Academic Foundation & Personal Biography
              </h2>

              <div class="space-y-3.5 text-slate-200/95 text-sm sm:text-base leading-relaxed">
                <p>
                  Raised in the peaceful academic city of <strong class="text-cyan-300">Rajshahi</strong>, my personal journey has always been shaped by curiosity, self-discipline, and a love for both science and creative arts. Today, I am proud to be a first-year student at <strong class="text-amber-300">Rajshahi Cantonment Public School and College (RAJCPSC)</strong>, belonging to the <strong class="text-cyan-300">Shimul form</strong>.
                </p>
                <p>
                  Studying at RAJCPSC has instilled in me strong values of punctuality, teamwork, and analytical problem-solving. Whether crafting modern web projects, exploring technology, or collaborating with classmates, I approach every challenge with focus and enthusiasm.
                </p>
                <p>
                  Beyond academics, I believe true growth comes from living with passion—balancing disciplined cricket practice, the thunderous energy of Bangla rock music, high-altitude mountain adventures, and capturing meaningful moments behind a camera lens.
                </p>
              </div>
            </div>

            <!-- Telemetry Badges -->
            <div class="mt-6 pt-4 border-t border-cyan-500/20 flex flex-wrap gap-2">
              <span class="px-3 py-1 rounded-full text-xs font-tech font-semibold bg-cyan-500/15 text-cyan-300 border border-cyan-400/35">
                <i class="fa-solid fa-graduation-cap mr-1.5"></i>RAJCPSC • Shimul Form
              </span>
              <span class="px-3 py-1 rounded-full text-xs font-tech font-semibold bg-amber-500/15 text-amber-300 border border-amber-400/35">
                <i class="fa-solid fa-microchip mr-1.5"></i>Curious & Creative Mindset
              </span>
              <span class="px-3 py-1 rounded-full text-xs font-tech font-semibold bg-rose-500/15 text-rose-300 border border-rose-400/35">
                <i class="fa-solid fa-location-dot mr-1.5"></i>Rajshahi, Bangladesh
              </span>
            </div>
          </div>

          <!-- Right Flex Segment: Visual Frame -->
          <div class="flex-media-pane">
            <div class="relative rounded-xl overflow-hidden border-2 border-cyan-400/40 shadow-[0_0_25px_rgba(0,240,255,0.2)] group h-full min-h-[270px] sm:min-h-[320px]">
              <img
                src="C:\Users\abc\Pictures\image_7a751d30.jpg.jpeg"
                onerror="this.onerror=null;this.src='https://placehold.co/800x600/081428/00f0ff?text=FIG+1.1+%2F%2F+MISBAHUR+RASHID+MUGDHO';"
                alt="Misbahur Rashid Mugdho Portrait - FIG 1.1"
                class="w-full h-full object-cover object-top group-hover:scale-105 transition-transform duration-700"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-[#040914] via-transparent to-cyan-950/30"></div>
              <!-- HUD Overlay Caption -->
              <div class="absolute bottom-3 left-3 right-3 flex items-center justify-between px-3 py-2 rounded-lg bg-[#040914]/85 backdrop-blur-md border border-cyan-400/35">
                <span class="font-hud text-[11px] text-cyan-300 tracking-wider">FIG 1.1 // SCHOLASTIC CORE</span>
                <span class="font-tech text-xs text-amber-300 font-semibold">SHIMUL FORM • XI</span>
              </div>
            </div>
          </div>
        </div>
      </article>

      <!-- =================================================================== -->
        <span class="hud-bracket bracket-bl"></span>
        <span class="hud-bracket bracket-br"></span>

        <div class="flex-report-row reverse">
          <!-- Right Flex Segment: Written Report -->
          <div class="flex-text-pane">
            <div>
              <div class="flex items-center justify-between gap-2 mb-3">
                <span class="font-hud text-xs tracking-widest text-sky-300 bg-sky-500/15 border border-sky-400/35 px-3 py-1 rounded-md">
                  SECTION 02 // SPORTS
                </span>
                <span class="font-tech text-xs text-amber-300 tracking-wider font-semibold">ALLEGIANCE: LM10</span>
              </div>

              <h2 class="font-hud text-2xl sm:text-3xl font-bold text-white mb-4 glow-cyan">
                Cricket Practice & Argentina Football Fandom
              </h2>

              <div class="space-y-3.5 text-slate-200/95 text-sm sm:text-base leading-relaxed">
                <p>
                  Athletics plays a central role in keeping me energized and focused. On the cricket ground, I dedicate regular hours to <strong class="text-amber-300">cricket practice</strong>—refining my batting timing, bowling accuracy, and sharp fielding reflexes through disciplined net sessions and team drills.
                </p>
                <p>
                  In the world of international football, I am an unwavering supporter of the <strong class="text-sky-300">Argentina national football team</strong> and <strong class="text-amber-300">Lionel Messi</strong>. Messi’s extraordinary vision, humility, and magical playmaking inspire me every time he steps onto the pitch—especially the historic joy of seeing him lead Argentina to World Cup glory.
                </p>
              </div>
            </div>

            <!-- Dual Highlight Sub-Cards -->
            <div class="mt-6 pt-4 border-t border-sky-500/25 grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div class="p-3.5 rounded-xl bg-amber-500/10 border border-amber-400/35">
                <div class="font-hud text-xs text-amber-300 flex items-center gap-2">
                  <i class="fa-solid fa-baseball-bat-ball"></i> CRICKET PRACTICE
                </div>
                <p class="text-xs text-slate-300 mt-1">Consistent net training, batting/bowling precision & team spirit.</p>
              </div>
              <div class="p-3.5 rounded-xl bg-sky-500/10 border border-sky-400/35">
                <div class="font-hud text-xs text-sky-300 flex items-center gap-2">
                  <i class="fa-solid fa-futbol"></i> ARGENTINA & MESSI
                </div>
                <p class="text-xs text-slate-300 mt-1">Lifelong Albiceleste supporter & admirer of Lionel Messi (#10).</p>
              </div>
            </div>
          </div>

          <!-- Left Flex Segment: Stacked Dual Sports Visuals -->
          <div class="flex-media-pane">
            <div class="grid grid-cols-1 gap-3.5 h-full">
              <!-- Cricket Visual -->
              <div class="relative rounded-xl overflow-hidden border-2 border-amber-400/45 shadow-[0_0_22px_rgba(255,190,11,0.2)] group h-44 sm:h-48">
                <img
                  src="https://images.unsplash.com/photo-1531415074968-036ba1b575da?auto=format&fit=crop&w=1000&q=80"
                  onerror="this.onerror=null;this.src='https://placehold.co/800x400/061224/ffbe0b?text=CRICKET+PRACTICE';"
                  alt="Cricket Ball and Pitch Training"
                  class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-700"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-[#030812]/90 via-transparent to-transparent"></div>
                <div class="absolute bottom-2.5 left-3 right-3 flex items-center justify-between">
                  <span class="font-hud text-[11px] text-amber-300">FIG 2.1 // CRICKET PITCH</span>
                  <span class="text-[11px] font-tech text-slate-200 bg-black/60 px-2 py-0.5 rounded border border-amber-400/30">NET DISCIPLINE</span>
                </div>
              </div>

              <!-- Football / Argentina Visual -->
              <div class="relative rounded-xl overflow-hidden border-2 border-sky-400/45 shadow-[0_0_22px_rgba(56,189,248,0.22)] group h-44 sm:h-48">
                <img
                  src="C:\Users\abc\Pictures\18ae97aa4c76724a195a344c0dcf2a0c.jpg"
                  onerror="this.onerror=null;this.src='https://images.unsplash.com/photo-1579952363873-27f3bade9f55?auto=format&fit=crop&w=1000&q=80';"
                  alt="Argentina National Team and Lionel Messi - FIG 2.2"
                  class="w-full h-full object-cover object-top group-hover:scale-105 transition-transform duration-700"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-[#030812]/90 via-transparent to-transparent"></div>
                <div class="absolute bottom-2.5 left-3 right-3 flex items-center justify-between">
                  <span class="font-hud text-[11px] text-sky-300">FIG 2.2 // VAMOS ARGENTINA</span>
                  <span class="text-[11px] font-tech text-amber-300 font-bold bg-sky-950/85 border border-sky-400/40 px-2 py-0.5 rounded">MESSI #10</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </article>

      <!-- ===================================================================== -->
      <!-- SECTION 03: MUSIC (CSS FLEXBOX: TEXT LEFT, IMAGE RIGHT)               -->
      <!-- ===================================================================== -->
      <article id="music" class="dossier-card rounded-2xl p-6 sm:p-8 md:p-10" data-tilt>
        <span class="hud-bracket bracket-tl"></span>
        <span class="hud-bracket bracket-tr"></span>
        <span class="hud-bracket bracket-bl"></span>
        <span class="hud-bracket bracket-br"></span>

        <div class="flex-report-row">
          <!-- Left Flex Segment: Written Report -->
          <div class="flex-text-pane">
            <div>
              <div class="flex items-center justify-between gap-2 mb-3">
                <span class="font-hud text-xs tracking-widest text-rose-300 bg-rose-500/15 border border-rose-400/40 px-3 py-1 rounded-md">
                  SECTION 03 // MUSIC
                </span>
                <span class="font-tech text-xs text-rose-300 tracking-wider font-semibold">GENRE: BANGLA ROCK</span>
              </div>

              <h2 class="font-hud text-2xl sm:text-3xl font-bold text-white mb-4 glow-crimson">
                Bangla Rock, ‘ZAATRA’ & Rhythm Section
              </h2>

              <div class="space-y-3.5 text-slate-200/95 text-sm sm:text-base leading-relaxed">
                <p>
                  Music is my loudest creative outlet. Deeply rooted in the <strong class="text-rose-300">Bangla rock</strong> movement, I drive the heartbeat of a band from the rhythm section—playing both <strong class="text-amber-300">drums</strong> and <strong class="text-cyan-300">bass guitar</strong>. Combining percussive power with deep, melodic bass grooves gives every song its unmistakable energy.
                </p>
                <p>
                  My musical journey shines through my work with the Bangla rock band <strong class="text-rose-300">‘ZAATRA’</strong>, where energetic jamming sessions and expressive rock compositions bring our sound to life. Earlier in my musical path, gaining valuable stage and jamming experience with <strong class="text-amber-300">Band Payra</strong> shaped my timing, live coordination, and passion for ensemble performance.
                </p>
              </div>
            </div>

            <!-- Telemetry Badges -->
            <div class="mt-6 pt-4 border-t border-rose-500/25 flex flex-wrap gap-2.5">
              <span class="px-3 py-1.5 rounded-lg text-xs font-hud bg-rose-500/15 text-rose-200 border border-rose-400/40">
                <i class="fa-solid fa-guitar mr-1.5 text-rose-400"></i>BAND: ‘ZAATRA’ (BANGLA ROCK)
              </span>
              <span class="px-3 py-1.5 rounded-lg text-xs font-hud bg-amber-500/15 text-amber-200 border border-amber-400/40">
                <i class="fa-solid fa-drum mr-1.5 text-amber-400"></i>DRUMS & BASS GUITAR
              </span>
              <span class="px-3 py-1.5 rounded-lg text-xs font-hud bg-purple-500/15 text-purple-200 border border-purple-400/40">
                <i class="fa-solid fa-compact-disc mr-1.5 text-purple-400"></i>PAST: BAND PAYRA
              </span>
            </div>
          </div>

          <!-- Right Flex Segment: Visual Frame -->
          <div class="flex-media-pane">
            <div class="relative rounded-xl overflow-hidden border-2 border-rose-500/45 shadow-[0_0_28px_rgba(255,42,75,0.24)] group h-full min-h-[280px] sm:min-h-[330px]">
              <img
                src="C:\Users\abc\Pictures\download (1).jfif"
                onerror="this.onerror=null;this.src='https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4?auto=format&fit=crop&w=1000&q=80';"
                alt="Bangla Rock Band ZAATRA - Drums and Bass Guitar"
                class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-700"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-[#030812] via-rose-950/20 to-transparent"></div>
              <!-- Animated Equalizer HUD Indicator -->
              <div class="absolute top-3 right-3 flex items-end gap-1 h-6 px-2.5 py-1 rounded bg-[#030812]/85 border border-rose-400/45">
                <span class="w-1 h-2 bg-rose-400 animate-pulse"></span>
                <span class="w-1 h-4 bg-amber-400 animate-bounce"></span>
                <span class="w-1 h-3 bg-cyan-400 animate-pulse"></span>
                <span class="w-1 h-4 bg-rose-500 animate-bounce"></span>
              </div>
              <div class="absolute bottom-3 left-3 right-3 flex items-center justify-between px-3 py-2 rounded-lg bg-[#030812]/85 backdrop-blur-md border border-rose-400/40">
                <span class="font-hud text-[11px] text-rose-300 tracking-wider">FIG 3.1 // RHYTHM ENGINE</span>
                <span class="font-tech text-xs text-amber-300 font-bold">ZAATRA • BAND PAYRA</span>
              </div>
            </div>
          </div>
        </div>
      </article>

      <!-- ===================================================================== -->
      <!-- SECTION 04: TRAVEL (CSS FLEXBOX: IMAGE LEFT, TEXT RIGHT)              -->
      <!-- ===================================================================== -->
      <article id="travel" class="dossier-card rounded-2xl p-6 sm:p-8 md:p-10" data-tilt>
        <span class="hud-bracket bracket-tl"></span>
        <span class="hud-bracket bracket-tr"></span>
        <span class="hud-bracket bracket-bl"></span>
        <span class="hud-bracket bracket-br"></span>

        <div class="flex-report-row reverse">
          <!-- Right Flex Segment: Written Report -->
          <div class="flex-text-pane">
            <div>
              <div class="flex items-center justify-between gap-2 mb-3">
                <span class="font-hud text-xs tracking-widest text-emerald-300 bg-emerald-500/15 border border-emerald-400/35 px-3 py-1 rounded-md">
                  SECTION 04 // TRAVEL
                </span>
                <span class="font-tech text-xs text-emerald-300 tracking-wider font-semibold">REGION: HILL TRACTS</span>
              </div>

              <h2 class="font-hud text-2xl sm:text-3xl font-bold text-white mb-4 glow-cyan">
                Mountain Expeditions: Sajek & Bandarban
              </h2>

              <div class="space-y-3.5 text-slate-200/95 text-sm sm:text-base leading-relaxed">
                <p>
                  Traveling into the mountains gives me a profound sense of freedom and perspective. I love ascending winding hill roads, breathing crisp highland air, and witnessing nature at its grandest scale across the hill tracts of Bangladesh.
                </p>
                <p>
                  Among my favorite mountain destinations are <strong class="text-emerald-300">Sajek Valley</strong>—the mesmerizing <em>“Queen of Hills”</em> where clouds drift right across wooden balconies at sunrise—and the rugged, breathtaking peaks of <strong class="text-amber-300">Bandarban</strong>, celebrated for its misty ridges, serene valleys, and adventurous trails.
                </p>
              </div>
            </div>

            <!-- Destination Telemetry Cards -->
            <div class="mt-6 pt-4 border-t border-emerald-500/25 grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div class="p-3.5 rounded-xl bg-emerald-500/10 border border-emerald-400/35">
                <div class="font-hud text-xs text-emerald-300 flex items-center justify-between">
                  <span><i class="fa-solid fa-cloud-sun mr-1.5"></i>SAJEK VALLEY</span>
                  <span class="text-[10px] text-slate-400">~1,800 FT</span>
                </div>
                <p class="text-xs text-slate-300 mt-1">Sea of floating clouds, Konglak Hill & golden mountain dawns.</p>
              </div>
              <div class="p-3.5 rounded-xl bg-teal-500/10 border border-teal-400/35">
                <div class="font-hud text-xs text-teal-300 flex items-center justify-between">
                  <span><i class="fa-solid fa-mountain mr-1.5"></i>BANDARBAN</span>
                  <span class="text-[10px] text-slate-400">HIGHLANDS</span>
                </div>
                <p class="text-xs text-slate-300 mt-1">Nilgiri, Nilachal, green mountain ridges & scenic treks.</p>
              </div>
            </div>
          </div>

          <!-- Left Flex Segment: Visual Frame -->
          <div class="flex-media-pane">
            <div class="relative rounded-xl overflow-hidden border-2 border-emerald-400/45 shadow-[0_0_28px_rgba(0,245,155,0.22)] group h-full min-h-[280px] sm:min-h-[330px]">
              <img
                src="https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=1000&q=80"
                onerror="this.onerror=null;this.src='https://placehold.co/800x600/061224/00f59b?text=SAJEK+%26+BANDARBAN+MOUNTAINS';"
                alt="Misty Mountain Peaks and Clouds"
                class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-700"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-[#030812] via-transparent to-emerald-950/25"></div>
              <div class="absolute bottom-3 left-3 right-3 flex items-center justify-between px-3 py-2 rounded-lg bg-[#030812]/85 backdrop-blur-md border border-emerald-400/40">
                <span class="font-hud text-[11px] text-emerald-300 tracking-wider">FIG 4.1 // HIGHLAND SECTOR</span>
                <span class="font-tech text-xs text-amber-300 font-bold">SAJEK • BANDARBAN</span>
              </div>
            </div>
          </div>
        </div>
      </article>

      <!-- ===================================================================== -->
      <!-- SECTION 05: PHOTOGRAPHY (CSS FLEXBOX: TEXT LEFT, IMAGE RIGHT)         -->
      <!-- ===================================================================== -->
      <article id="photography" class="dossier-card rounded-2xl p-6 sm:p-8 md:p-10" data-tilt>
        <span class="hud-bracket bracket-tl"></span>
        <span class="hud-bracket bracket-tr"></span>
        <span class="hud-bracket bracket-bl"></span>
        <span class="hud-bracket bracket-br"></span>

        <div class="flex-report-row">
          <!-- Left Flex Segment: Written Report -->
          <div class="flex-text-pane">
            <div>
              <div class="flex items-center justify-between gap-2 mb-3">
                <span class="font-hud text-xs tracking-widest text-amber-300 bg-amber-500/15 border border-amber-400/40 px-3 py-1 rounded-md">
                  SECTION 05 // PHOTOGRAPHY
                </span>
                <span class="font-tech text-xs text-cyan-300 tracking-wider font-semibold">OPTICS: WILDLIFE & PORTRAIT</span>
              </div>

              <h2 class="font-hud text-2xl sm:text-3xl font-bold text-white mb-4 glow-gold">
                Wildlife Animals & Portraits of Loved Ones
              </h2>

              <div class="space-y-3.5 text-slate-200/95 text-sm sm:text-base leading-relaxed">
                <p>
                  Photography allows me to freeze fleeting beauty into timeless visual stories. Behind the camera, I focus primarily on two subjects close to my heart: <strong class="text-amber-300">wildlife animals</strong> in their natural environments and candid, expressive <strong class="text-rose-300">portraits of my loved ones</strong>.
                </p>
                <p>
                  Capturing wildlife teaches patience, stillness, and appreciation for every creature in nature—waiting for the exact angle of natural light. Just as meaningful is photographing family and close friends, preserving genuine emotion, laughter, and cherished memories that grow more valuable with time.
                </p>
              </div>
            </div>

            <!-- Telemetry Badges -->
            <div class="mt-6 pt-4 border-t border-amber-500/25 flex flex-wrap gap-2.5">
              <span class="px-3 py-1.5 rounded-lg text-xs font-hud bg-amber-500/15 text-amber-200 border border-amber-400/40">
                <i class="fa-solid fa-paw mr-1.5 text-amber-400"></i>WILDLIFE ANIMALS
              </span>
              <span class="px-3 py-1.5 rounded-lg text-xs font-hud bg-rose-500/15 text-rose-200 border border-rose-400/40">
                <i class="fa-solid fa-heart mr-1.5 text-rose-400"></i>PORTRAITS OF LOVED ONES
              </span>
              <span class="px-3 py-1.5 rounded-lg text-xs font-hud bg-cyan-500/15 text-cyan-200 border border-cyan-400/40">
                <i class="fa-solid fa-camera-retro mr-1.5 text-cyan-400"></i>VISUAL STORYTELLING
              </span>
            </div>
          </div>

          <!-- Right Flex Segment: Dual Photography Frames -->
          <div class="flex-media-pane">
            <div class="grid grid-cols-2 gap-3.5 h-full min-h-[280px] sm:min-h-[330px]">
              <!-- Wildlife Photography Frame -->
              <div class="relative rounded-xl overflow-hidden border-2 border-amber-400/45 shadow-[0_0_24px_rgba(255,190,11,0.22)] group h-full">
                <img
                  src="https://images.unsplash.com/photo-1546182990-dffeafbe841d?auto=format&fit=crop&w=800&q=80"
                  onerror="this.onerror=null;this.src='https://placehold.co/500x700/061224/ffbe0b?text=WILDLIFE+CAPTURE';"
                  alt="Wildlife Photography Subject"
                  class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-700"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-[#030812]/90 via-transparent to-transparent"></div>
                <div class="absolute bottom-2.5 left-2.5 right-2.5">
                  <span class="font-hud text-[10px] text-amber-300 block">FIG 5.1</span>
                  <span class="font-tech text-xs text-white font-bold">WILDLIFE ANIMALS</span>
                </div>
              </div>

              <!-- Portrait Photography Frame -->
              <div class="relative rounded-xl overflow-hidden border-2 border-cyan-400/45 shadow-[0_0_24px_rgba(0,243,255,0.22)] group h-full">
                <img
                  src="https://images.unsplash.com/photo-1516035069371-29a1b244cc32?auto=format&fit=crop&w=800&q=80"
                  onerror="this.onerror=null;this.src='https://placehold.co/500x700/061224/00f3ff?text=PORTRAIT+LENS';"
                  alt="Camera Lens and Portrait Craft"
                  class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-700"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-[#030812]/90 via-transparent to-transparent"></div>
                <div class="absolute bottom-2.5 left-2.5 right-2.5">
                  <span class="font-hud text-[10px] text-cyan-300 block">FIG 5.2</span>
                  <span class="font-tech text-xs text-white font-bold">LOVED ONES PORTRAITS</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </article>

    </main>

    <!-- FORMAL REPORT FOOTER -->
    <footer class="border-t border-cyan-500/25 bg-[#02060e]/95 backdrop-blur-md">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 py-8 flex flex-col sm:flex-row items-center justify-between gap-4">
        <a
          href="https://www.facebook.com/share/18wUAeaP14/"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center gap-3.5 group text-left"
        >
          <img
            src="C:\Users\abc\Pictures\image_7a751d30.jpg.jpeg"
            onerror="this.onerror=null;this.src='https://placehold.co/120x120/081428/00f3ff?text=MRM';"
            alt="Misbahur Rashid Mugdho Profile Avatar"
            class="w-11 h-11 rounded-full object-cover object-top border-2 border-sky-400 group-hover:border-cyan-300 shadow-[0_0_12px_rgba(24,119,242,0.45)] transition"
          />
          <div>
            <div class="font-hud text-sm font-bold text-white tracking-wider group-hover:text-cyan-300 transition flex items-center gap-2">
              <span>MISBAHUR RASHID <span class="text-cyan-400">MUGDHO</span></span>
              <i class="fa-brands fa-facebook text-[#1877F2] text-sm"></i>
            </div>
            <div class="font-tech text-xs text-slate-400 tracking-wider mt-0.5">
              First-Year Student • Shimul Form • Rajshahi Cantonment Public School and College
            </div>
          </div>
        </a>

        <div class="flex flex-wrap items-center justify-center gap-2 font-hud text-[11px]">
          <a
            href="https://www.facebook.com/share/18wUAeaP14/"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-[#1877F2]/20 hover:bg-[#1877F2]/35 border border-sky-400/50 text-sky-200 transition"
          >
            <i class="fa-brands fa-facebook text-sky-400"></i>
            <span>FACEBOOK ID</span>
          </a>
          <span class="px-3 py-1.5 rounded-lg bg-cyan-500/10 border border-cyan-400/35 text-cyan-300">
            FILE-01 COMPLETE // J.A.R.V.I.S. VERIFIED
          </span>
          <a href="#top" class="px-3 py-1.5 rounded-lg bg-amber-500/15 hover:bg-amber-400/30 border border-amber-400/40 text-amber-300 transition">
            <i class="fa-solid fa-arrow-up mr-1"></i>TOP
          </a>
        </div>
      </div>
    </footer>
  </div>

  <!-- INTERACTIVE HUD DIAGNOSTIC TOAST (NO ALERT()) -->
  <div id="jarvis-toast" class="fixed bottom-5 right-5 z-50 max-w-sm pointer-events-none opacity-0 translate-y-4 transition-all duration-300">
    <div class="rounded-xl bg-[#07152b]/95 border border-cyan-400 shadow-[0_0_28px_rgba(0,243,255,0.45)] p-4 backdrop-blur-md">
      <div class="flex items-center gap-2.5 font-hud text-xs text-cyan-300 mb-1">
        <i class="fa-solid fa-shield-halved text-amber-400"></i>
        <span id="toast-title">J.A.R.V.I.S. DIAGNOSTIC COMPLETE</span>
      </div>
      <p id="toast-body" class="font-tech text-sm text-slate-200 leading-snug">
        Subject: <strong class="text-white">Misbahur Rashid Mugdho</strong> (RAJCPSC, Shimul Form). All 5 biography modules verified at 100% integrity.
      </p>
    </div>
  </div>

  <!-- JAVASCRIPT: MULTI-LAYERED MOUSE PARALLAX, ARMOR TOGGLE, RIPPLES & SCROLL PROGRESS -->
  <script>
    document.addEventListener('DOMContentLoaded', () => {
      const arcReactor = document.getElementById('arc-reactor-wrapper');
      const aurora1 = document.getElementById('parallax-aurora-1');
      const aurora2 = document.getElementById('parallax-aurora-2');
      const aurora3 = document.getElementById('parallax-aurora-3');
      const hudFloaters = document.getElementById('parallax-hud-floaters');
      const cursorTelemetry = document.getElementById('cursor-telemetry');
      const scrollProgress = document.getElementById('scroll-progress');
      const tiltCards = document.querySelectorAll('[data-tilt]');

      let mouseX = 0;
      let mouseY = 0;
      let currentX = 0;
      let currentY = 0;

      // Normalized mouse tracking (-1 to +1)
      window.addEventListener('mousemove', (e) => {
        const halfW = window.innerWidth / 2;
        const halfH = window.innerHeight / 2;
        mouseX = (e.clientX - halfW) / halfW;
        mouseY = (e.clientY - halfH) / halfH;

        if (cursorTelemetry) {
          cursorTelemetry.textContent = `CURSOR_XY: ${mouseX.toFixed(2)}, ${mouseY.toFixed(2)}`;
        }
      }, { passive: true });

      // Touch support for mobile/tablet parallax
      window.addEventListener('touchmove', (e) => {
        if (e.touches && e.touches.length > 0) {
          const halfW = window.innerWidth / 2;
          const halfH = window.innerHeight / 2;
          mouseX = (e.touches[0].clientX - halfW) / halfW;
          mouseY = (e.touches[0].clientY - halfH) / halfH;
        }
      }, { passive: true });

      // Smooth 60fps parallax loop for the Arc Reactor & background layers
      function animateParallax() {
        currentX += (mouseX - currentX) * 0.08;
        currentY += (mouseY - currentY) * 0.08;

        if (arcReactor) {
          arcReactor.style.transform = `translate3d(${currentX * -38}px, ${currentY * -38}px, 0) rotateX(${currentY * 12}deg) rotateY(${currentX * -12}deg)`;
        }
        if (aurora1) {
          aurora1.style.transform = `translate3d(${currentX * 48}px, ${currentY * 48}px, 0)`;
        }
        if (aurora2) {
          aurora2.style.transform = `translate3d(${currentX * -52}px, ${currentY * -42}px, 0)`;
        }
        if (aurora3) {
          aurora3.style.transform = `translate3d(${currentX * 32}px, ${currentY * -32}px, 0)`;
        }
        if (hudFloaters) {
          hudFloaters.style.transform = `translate3d(${currentX * 20}px, ${currentY * 20}px, 0)`;
        }

        requestAnimationFrame(animateParallax);
      }
      animateParallax();

      // Subtle 3D Hover Parallax Tilt on Dossier Cards
      tiltCards.forEach((card) => {
        card.addEventListener('mousemove', (e) => {
          if (window.innerWidth < 768) return;
          const rect = card.getBoundingClientRect();
          const x = (e.clientX - rect.left) / rect.width - 0.5;
          const y = (e.clientY - rect.top) / rect.height - 0.5;
          card.style.transform = `perspective(1150px) rotateX(${(-y * 3.2).toFixed(2)}deg) rotateY(${(x * 3.2).toFixed(2)}deg) translateY(-2px)`;
        });

        card.addEventListener('mouseleave', () => {
          card.style.transform = 'perspective(1150px) rotateX(0deg) rotateY(0deg) translateY(0px)';
        });
      });

      // Sound-free HUD Click Shockwave Ripple
      window.addEventListener('click', (e) => {
        const ripple = document.createElement('div');
        ripple.className = 'hud-ripple';
        ripple.style.left = `${e.clientX}px`;
        ripple.style.top = `${e.clientY}px`;
        document.body.appendChild(ripple);
        setTimeout(() => ripple.remove(), 700);
      });

      // Scroll Progress Indicator
      window.addEventListener('scroll', () => {
        const scrollTop = window.scrollY;
        const docHeight = document.documentElement.scrollHeight - window.innerHeight;
        const pct = docHeight > 0 ? (scrollTop / docHeight) * 100 : 0;
        if (scrollProgress) {
          scrollProgress.style.width = `${pct}%`;
        }
      }, { passive: true });
    });

    // Stark Armor HUD Palette Toggle (Mark LXXXV vs. Stealth Hologram)
    let isStealth = false;
    function toggleArmorMode() {
      isStealth = !isStealth;
      document.body.classList.toggle('stealth-mode', isStealth);
      const label = document.getElementById('armor-mode-label');
      if (label) {
        label.textContent = isStealth ? 'STEALTH HUD' : 'MARK LXXXV';
      }
      showJarvisToast(
        'ARMOR INTERFACE UPDATED',
        isStealth
          ? 'Switched to Stealth Hologram Cyan/Emerald HUD spectrum.'
          : 'Restored Classic Stark Mark LXXXV Gold/Crimson/Cyan HUD spectrum.'
      );
    }

    // Interactive J.A.R.V.I.S. Diagnostic Scan
    function triggerJarvisScan() {
      showJarvisToast(
        'J.A.R.V.I.S. DIAGNOSTIC COMPLETE',
        'Subject: Misbahur Rashid Mugdho (RAJCPSC, Shimul Form). All 5 biographical report sections verified at 100% integrity.'
      );
    }

    let toastTimeout;
    function showJarvisToast(title, message) {
      const toast = document.getElementById('jarvis-toast');
      const toastTitle = document.getElementById('toast-title');
      const toastBody = document.getElementById('toast-body');
      if (!toast) return;

      if (toastTitle) toastTitle.textContent = title;
      if (toastBody) toastBody.textContent = message;

      toast.classList.remove('opacity-0', 'translate-y-4');
      toast.classList.add('opacity-100', 'translate-y-0');

      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.remove('opacity-100', 'translate-y-0');
        toast.classList.add('opacity-0', 'translate-y-4');
      }, 3800);
    }
  </script>
</body>
</html>
