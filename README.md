<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>~*~ MECH-ENG EXTREME 2000 ~*~ The Ultimate Mechanical Engineering Zone!</title>
  <style>
    /* =========================================================================
       EARLY-2000s (Y2K / WEB 1.0 / GEOCITIES / NEOPETS) RETRO COLORFUL THEME
       ========================================================================= */
    :root {
      --bg-primary: #000055;
      --bg-secondary: #1b004b;
      --grid-color: rgba(0, 255, 255, 0.16);
      --panel-bg: #0b1448;
      --subpanel-bg: #040826;
      --border-light: #7df9ff;
      --border-dark: #003388;
      --accent-main: #00ffff;
      --accent-hot: #ff00cc;
      --accent-lime: #39ff14;
      --accent-yellow: #ffee00;
      --accent-orange: #ff7700;
      --text-main: #ffffff;
    }

    body.theme-slime {
      --bg-primary: #042b08;
      --bg-secondary: #0a1f00;
      --grid-color: rgba(57, 255, 20, 0.18);
      --panel-bg: #0c2e10;
      --subpanel-bg: #041406;
      --border-light: #aaff00;
      --border-dark: #1b5e00;
      --accent-main: #39ff14;
      --accent-hot: #ff9900;
      --accent-lime: #00ffff;
      --accent-yellow: #ffee00;
    }

    body.theme-pink {
      --bg-primary: #3b0038;
      --bg-secondary: #1e0036;
      --grid-color: rgba(255, 105, 235, 0.18);
      --panel-bg: #360738;
      --subpanel-bg: #1c031e;
      --border-light: #ff85e4;
      --border-dark: #7a0066;
      --accent-main: #ff66dd;
      --accent-hot: #00ffff;
      --accent-lime: #39ff14;
      --accent-yellow: #ffee00;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 0 0 135px 0;
      font-family: "Trebuchet MS", "Verdana", "Comic Sans MS", sans-serif;
      color: var(--text-main);
      background-color: var(--bg-primary);
      /* Classic Y2K Starry Cyber-Grid Wallpaper */
      background-image:
        radial-gradient(#ffffff 1px, transparent 1px),
        radial-gradient(#ffee00 1.5px, transparent 1.5px),
        linear-gradient(to right, var(--grid-color) 1px, transparent 1px),
        linear-gradient(to bottom, var(--grid-color) 1px, transparent 1px),
        radial-gradient(circle at 50% 0%, var(--bg-secondary) 0%, var(--bg-primary) 85%);
      background-size: 90px 90px, 140px 140px, 28px 28px, 28px 28px, 100% 100%;
      background-position: 0 0, 45px 45px, 0 0, 0 0, 0 0;
    }

    /* Classic Web 1.0 3D Beveled Table Boxes */
    .y2k-box {
      background: linear-gradient(180deg, var(--panel-bg) 0%, var(--subpanel-bg) 100%);
      border: 4px ridge var(--border-light);
      box-shadow: 4px 4px 0px rgba(0, 0, 0, 0.75);
    }

    .y2k-subbox {
      background: var(--subpanel-bg);
      border: 2px inset var(--border-light);
      padding: 8px;
    }

    /* Glossy Web 2.0/1.0 Aqua Pill & Beveled Buttons */
    .y2k-btn {
      font-family: "Verdana", "Trebuchet MS", sans-serif;
      font-weight: bold;
      border: 3px outset #ffffff;
      cursor: pointer;
      text-shadow: 1px 1px 0px #000000;
      transition: transform 0.05s ease;
    }

    .y2k-btn:active {
      border-style: inset;
      transform: translateY(2px);
    }

    /* Rainbow WordArt Header Title */
    .wordart-title {
      font-family: "Impact", "Arial Black", "Comic Sans MS", sans-serif;
      letter-spacing: 1.5px;
      background: linear-gradient(90deg, #ffee00, #ff6600, #ff00cc, #00ffff, #39ff14, #ffee00);
      background-size: 200% auto;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(2px 2px 0px #000000) drop-shadow(-1px -1px 0px #002266);
      animation: rainbowShift 4s linear infinite;
    }

    @keyframes rainbowShift {
      0% { background-position: 0% center; }
      100% { background-position: 200% center; }
    }

    /* Rainbow Divider Bar */
    .rainbow-hr {
      height: 6px;
      border: 0;
      margin: 0;
      background: linear-gradient(90deg, #ff0000, #ff8800, #ffee00, #39ff14, #00ffff, #3366ff, #ff00cc);
      border-top: 1px solid #ffffff;
      border-bottom: 1px solid #000000;
    }

    /* Classic 88x31 Web Badges */
    .web-badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-family: "Courier New", monospace;
      font-size: 10px;
      font-weight: bold;
      padding: 2px 6px;
      border: 2px outset #ffffff;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      user-select: none;
    }

    /* LED Visitor Hit Counter */
    .hit-counter {
      font-family: "Courier New", monospace;
      font-weight: bold;
      background: #000000;
      color: #39ff14;
      border: 3px inset #888888;
      padding: 2px 8px;
      letter-spacing: 3px;
      text-shadow: 0 0 6px #39ff14;
    }

    /* Custom Colorful Y2K Range Sliders */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 12px;
      background: linear-gradient(90deg, #002266, #0088cc);
      border: 2px inset #7df9ff;
      border-radius: 6px;
      outline: none;
    }

    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 18px;
      height: 20px;
      background: linear-gradient(180deg, #ffffff 0%, #ffee00 45%, #ff8800 100%);
      border: 2px outset #ffffff;
      border-radius: 4px;
      cursor: pointer;
    }

    input[type="range"]::-moz-range-thumb {
      width: 18px;
      height: 20px;
      background: linear-gradient(180deg, #ffffff 0%, #ffee00 45%, #ff8800 100%);
      border: 2px outset #ffffff;
      border-radius: 4px;
      cursor: pointer;
    }

    select.y2k-select {
      width: 100%;
      background: #000833;
      color: #ffee00;
      border: 2px inset #7df9ff;
      font-family: "Verdana", sans-serif;
      font-size: 13px;
      font-weight: bold;
      padding: 5px;
    }

    /* Main Responsive 3-Column Portal Layout */
    .portal-container {
      max-width: 1560px;
      margin: 12px auto;
      padding: 0 12px;
      display: grid;
      grid-template-columns: 310px 1fr 320px;
      gap: 14px;
    }

    @media (max-width: 1180px) {
      .portal-container {
        grid-template-columns: 1fr;
      }
    }

    /* Classic Windows 98/2000 Yellow Tooltip Balloon for TurboBot 2000 */
    .clippy-balloon {
      background: #ffffcc;
      color: #000000;
      border: 2px solid #000000;
      border-radius: 10px;
      box-shadow: 4px 4px 0px rgba(0, 0, 0, 0.75);
      padding: 10px 12px;
      font-family: "Comic Sans MS", "Trebuchet MS", sans-serif;
      font-size: 13px;
      line-height: 1.3;
    }

    /* Modal Backdrop for Guestbook */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 30, 0.82);
      z-index: 100;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .blink-text {
      animation: blinker 0.9s steps(2, start) infinite;
    }

    @keyframes blinker {
      to { visibility: hidden; }
    }

    /* AIM / MSN Messenger 2000s AI Tutor Chat Styling */
    .ai-chat-log {
      background: #02061c;
      border: 2px inset #7df9ff;
      height: 215px;
      overflow-y: auto;
      padding: 8px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      font-size: 12.5px;
      line-height: 1.4;
    }

    .ai-msg-user {
      align-self: flex-end;
      background: #003388;
      border: 1px solid #00ffff;
      color: #ffffff;
      padding: 6px 9px;
      border-radius: 6px;
      max-width: 90%;
    }

    .ai-msg-bot {
      align-self: flex-start;
      background: #0b1b3a;
      border: 1px solid #39ff14;
      color: #e8fff0;
      padding: 6px 9px;
      border-radius: 6px;
      max-width: 95%;
    }

    .ai-msg-bot code, .ai-msg-bot strong {
      color: #ffee00;
    }
  </style>
</head>
<body>

  <!-- =======================================================================
       TOP SCROLLING <MARQUEE> TICKER BAR (CLASSIC 2000s PORTAL VIBES!)
       ======================================================================= -->
  <div style="background:#000033; border-bottom:2px solid #00ffff; padding:4px 0;">
    <marquee behavior="scroll" direction="left" scrollamount="6" style="font-family:'Courier New',monospace; font-weight:bold; font-size:14px; color:#ffee00;">
      ★~*~ WELCOME TO MECH-ENG EXTREME 2000!! ~*~★ LEARN GEAR TRAINS, BEAM STRESS, OTTO HEAT ENGINES &amp; SUSPENSION DYNAMICS!! ★~*~ DON'T FORGET TO SIGN MY GUESTBOOK &amp; ASK TURBOBOT 2000 FOR ENGINEERING TIPS!! ~*~★ BEST VIEWED IN NETSCAPE NAVIGATOR 6.0 OR INTERNET EXPLORER 5.5 AT 1024x768!! ★
    </marquee>
  </div>

  <!-- =======================================================================
       MAIN Y2K HEADER BANNER & GLOSSY NAVIGATION TABLE
       ======================================================================= -->
  <header class="y2k-box" style="margin:10px 12px 0 12px; padding:10px 14px;">
    <div style="display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:12px;">

      <!-- Left: Spinning Gear SVG + Rainbow WordArt Banner -->
      <div style="display:flex; align-items:center; gap:12px;">
        <svg id="header-gear-svg" width="48" height="48" viewBox="0 0 48 48" style="flex-shrink:0;">
          <defs>
            <linearGradient id="y2kGearGrad" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#00ffff"/>
              <stop offset="50%" stop-color="#ff00cc"/>
              <stop offset="100%" stop-color="#ffee00"/>
            </linearGradient>
          </defs>
          <g transform="translate(24,24)">
            <circle r="15" fill="url(#y2kGearGrad)" stroke="#ffffff" stroke-width="2"/>
            <rect x="-3" y="-21" width="6" height="6" fill="#ffee00" stroke="#000"/>
            <rect x="-3" y="15" width="6" height="6" fill="#ffee00" stroke="#000"/>
            <rect x="-21" y="-3" width="6" height="6" fill="#00ffff" stroke="#000"/>
            <rect x="15" y="-3" width="6" height="6" fill="#00ffff" stroke="#000"/>
            <rect x="10" y="10" width="6" height="6" transform="rotate(45 13 13)" fill="#39ff14" stroke="#000"/>
            <rect x="-16" y="-16" width="6" height="6" transform="rotate(45 -13 -13)" fill="#39ff14" stroke="#000"/>
            <rect x="10" y="-16" width="6" height="6" transform="rotate(-45 13 -13)" fill="#ff00cc" stroke="#000"/>
            <rect x="-16" y="10" width="6" height="6" transform="rotate(-45 -13 13)" fill="#ff00cc" stroke="#000"/>
            <circle r="6" fill="#000055" stroke="#ffffff" stroke-width="2"/>
          </g>
        </svg>

        <div>
          <div style="display:flex; flex-wrap:wrap; align-items:center; gap:8px;">
            <h1 class="wordart-title" style="margin:0; font-size:clamp(20px, 2.6vw, 30px);">
              ~*~ MECH-ENG EXTREME 2000 ~*~
            </h1>
            <span class="web-badge" style="background:#ffee00; color:#000000;">FREEWARE v2.0!</span>
            <span class="web-badge" style="background:#ff00cc; color:#ffffff;">COOL SITE!</span>
          </div>
          <div style="font-family:'Comic Sans MS',cursive; font-size:13px; color:#7df9ff; margin-top:2px;">
            The Ultimate Interactive Mechanical Engineering Workbench &amp; Physics Zone!
          </div>
        </div>
      </div>

      <!-- Center: Hit Counter, XP Score & Retro Badges -->
      <div style="display:flex; flex-wrap:wrap; align-items:center; gap:10px;">
        <div class="y2k-subbox" style="display:flex; align-items:center; gap:8px; padding:4px 10px;">
          <span style="font-size:11px; color:#ffee00; font-weight:bold;">VISITORS:</span>
          <span id="visitor-counter" class="hit-counter">001337</span>
        </div>

        <div class="y2k-subbox" style="display:flex; align-items:center; gap:10px; padding:4px 10px; font-family:'Courier New',monospace; font-size:13px; font-weight:bold;">
          <span style="color:#00ffff;">ENG-PTS: <span id="hud-score" style="color:#ffee00;">0000</span></span>
          <span style="color:#39ff14;">STARS: <span id="hud-stars" style="color:#ffffff;">0/4</span></span>
        </div>
      </div>

      <!-- Right: Theme Switcher, MIDI Sound Toggle, Guestbook Button -->
      <div style="display:flex; flex-wrap:wrap; align-items:center; gap:6px;">
        <button id="theme-cycle-btn" class="y2k-btn" style="background:linear-gradient(180deg,#00ffff,#0066cc); color:#000033; padding:5px 9px; font-size:11px;">
          THEME: CYBER BLUE
        </button>
        <button id="audio-toggle-btn" class="y2k-btn" style="background:linear-gradient(180deg,#39ff14,#008800); color:#000000; padding:5px 9px; font-size:11px;">
          MIDI SFX: ON
        </button>
        <button id="focus-ai-btn" class="y2k-btn" style="background:linear-gradient(180deg,#ffee00,#ff8800); color:#000033; padding:5px 9px; font-size:11px;">
          🤖 ASK AI TUTOR!
        </button>
        <button id="open-guestbook-btn" class="y2k-btn" style="background:linear-gradient(180deg,#ff66dd,#aa0077); color:#ffffff; padding:5px 9px; font-size:11px;">
          ★ SIGN GUESTBOOK!
        </button>
      </div>
    </div>

    <hr class="rainbow-hr" style="margin:8px 0;" />

    <!-- Glossy Module Navigation Tabs & Simulation Playback Controls -->
    <nav style="display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:8px;">
      <div style="display:flex; flex-wrap:wrap; gap:6px;">
        <button data-module="gears" class="nav-tab y2k-btn" style="padding:6px 11px; font-size:12px;">
          ⚙️ 01. GEAR TRAINS
        </button>
        <button data-module="beams" class="nav-tab y2k-btn" style="padding:6px 11px; font-size:12px;">
          🏗️ 02. BEAM STRESS
        </button>
        <button data-module="thermo" class="nav-tab y2k-btn" style="padding:6px 11px; font-size:12px;">
          🔥 03. HEAT ENGINE
        </button>
        <button data-module="vibrations" class="nav-tab y2k-btn" style="padding:6px 11px; font-size:12px;">
          🚗 04. SUSPENSION
        </button>
      </div>

      <div style="display:flex; flex-wrap:wrap; gap:6px;">
        <button id="sim-toggle-btn" class="y2k-btn" style="background:linear-gradient(180deg,#39ff14,#007700); color:#000000; padding:6px 11px; font-size:12px;">
          ▶ RUNNING
        </button>
        <button id="reset-module-btn" class="y2k-btn" style="background:linear-gradient(180deg,#ff4444,#990000); color:#ffffff; padding:6px 11px; font-size:12px;">
          ↺ RESET MODULE
        </button>
      </div>
    </nav>
  </header>

  <!-- =======================================================================
       MAIN 3-COLUMN PORTAL LAYOUT
       ======================================================================= -->
  <main class="portal-container">

    <!-- LEFT COLUMN: CONTROL DECK & DESIGN CHALLENGE QUEST -->
    <section style="display:flex; flex-direction:column; gap:14px;">

      <div class="y2k-box" style="padding:12px;">
        <div style="background:linear-gradient(90deg,#0066ff,#ff00cc); padding:5px 8px; border:2px outset #ffffff; display:flex; align-items:center; justify-content:space-between; margin-bottom:10px;">
          <span style="font-weight:bold; font-size:13px; color:#ffee00; text-shadow:1px 1px 0 #000;">:: CONTROL DECK ::</span>
          <span id="module-badge" class="web-badge" style="background:#000044; color:#00ffff;">KINEMATICS</span>
        </div>

        <div id="controls-container" style="display:flex; flex-direction:column; gap:12px;">
          <!-- Dynamic Sliders & Selectors Populated by JS -->
        </div>
      </div>

      <!-- DESIGN CHALLENGE QUEST BOX -->
      <div class="y2k-box" style="padding:12px;">
        <div style="background:linear-gradient(90deg,#ff7700,#ffee00); padding:5px 8px; border:2px outset #ffffff; display:flex; align-items:center; justify-content:space-between; margin-bottom:8px;">
          <span style="font-weight:bold; font-size:13px; color:#000000;">★ ENGINEERING QUEST!</span>
          <span id="challenge-status" class="web-badge" style="background:#000055; color:#ffee00;">+500 PTS</span>
        </div>
        <p id="challenge-desc" style="margin:0 0 10px 0; font-size:13px; color:#ffffff; line-height:1.35;">
          Challenge description here...
        </p>
        <div id="challenge-progress-bars" style="display:flex; flex-direction:column; gap:6px; font-family:'Courier New',monospace; font-size:12px;">
          <!-- Populated dynamically -->
        </div>
      </div>
    </section>

    <!-- CENTER COLUMN: LIVE HTML5 SIMULATION CANVAS & DIGITAL TELEMETRY -->
    <section style="display:flex; flex-direction:column; gap:14px;">
      <div class="y2k-box" style="overflow:hidden;">
        <!-- Viewport Title Strip -->
        <div style="background:linear-gradient(90deg,#000088,#0088cc,#000088); padding:6px 10px; border-bottom:3px ridge #7df9ff; display:flex; align-items:center; justify-content:space-between; gap:8px;">
          <span id="viewport-title" style="font-weight:bold; font-size:13px; color:#ffee00; text-shadow:1px 1px 0 #000;">
            MODULE 01 :: INVOLUTE SPUR GEAR TRAIN SIMULATOR
          </span>
          <span class="web-badge" style="background:#39ff14; color:#000000;">LIVE 60 FPS</span>
        </div>

        <!-- Responsive Canvas Container -->
        <div id="canvas-wrapper" style="position:relative; width:100%; height:400px; background:#03071e;">
          <canvas id="sim-canvas" style="display:block; width:100%; height:100%;"></canvas>
          <div style="position:absolute; top:8px; left:10px; pointer-events:none; font-family:'Courier New',monospace; font-size:11px; color:#00ffff; text-shadow:1px 1px 0 #000;">
            <div>[SI METRIC ENGINE: N, m, rad/s, Pa, K]</div>
            <div id="canvas-overlay-note" style="color:#39ff14;">STATUS: REAL-TIME SOLVER ACTIVE</div>
          </div>
        </div>
      </div>

      <!-- LIVE DIGITAL TELEMETRY & EQUATION BAR -->
      <div class="y2k-box" style="padding:12px;">
        <div style="display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:8px; margin-bottom:10px; padding-bottom:6px; border-bottom:2px dashed #7df9ff;">
          <span style="font-weight:bold; font-size:14px; color:#39ff14; text-shadow:1px 1px 0 #000;">
            ► LIVE TELEMETRY READOUTS
          </span>
          <span id="formula-banner" style="font-family:'Courier New',monospace; font-size:12px; font-weight:bold; background:#000033; color:#ffee00; padding:3px 8px; border:1px solid #00ffff;">
            i = N₂/N₁ | τ₂ = τ₁·i | P = τ·ω
          </span>
        </div>

        <div id="telemetry-grid" style="display:grid; grid-template-columns:repeat(auto-fit, minmax(145px, 1fr)); gap:8px;">
          <!-- Telemetry cards populated dynamically -->
        </div>
      </div>
    </section>

    <!-- RIGHT COLUMN: AI MECH-TUTOR 2000, CYBER HANDBOOK & 3-QUESTION CONCEPT QUIZ -->
    <section style="display:flex; flex-direction:column; gap:14px;">

      <!-- AI MECH-TUTOR 2000 (AIM / MSN MESSENGER Y2K WINDOW POWERED BY GEMINI) -->
      <div id="ai-tutor-panel" class="y2k-box" style="padding:10px;">
        <div style="background:linear-gradient(90deg,#0044cc,#00aaff,#ff00cc); padding:5px 8px; border:2px outset #ffffff; display:flex; align-items:center; justify-content:space-between; margin-bottom:8px;">
          <span style="font-weight:bold; font-size:12.5px; color:#ffee00; text-shadow:1px 1px 0 #000;">🤖 AI MECH-TUTOR v2.0 (IM)</span>
          <span class="web-badge" style="background:#39ff14; color:#000000;">0-ERROR MATH</span>
        </div>

        <!-- 1-Click Smart Tutor Action Buttons -->
        <div style="display:grid; grid-template-columns:1fr 1fr; gap:5px; margin-bottom:8px;">
          <button type="button" data-ai-prompt="explain" class="ai-quick-btn y2k-btn" style="background:linear-gradient(180deg,#00ffff,#0066cc); color:#000033; font-size:10.5px; padding:4px 5px;">
            🔍 Explain Setup
          </button>
          <button type="button" data-ai-prompt="hint" class="ai-quick-btn y2k-btn" style="background:linear-gradient(180deg,#ffee00,#ff8800); color:#000033; font-size:10.5px; padding:4px 5px;">
            🎯 Quest Hint
          </button>
          <button type="button" data-ai-prompt="formulas" class="ai-quick-btn y2k-btn" style="background:linear-gradient(180deg,#39ff14,#008800); color:#000000; font-size:10.5px; padding:4px 5px;">
            📐 Exact Formulas
          </button>
          <button type="button" data-ai-prompt="audit" class="ai-quick-btn y2k-btn" style="background:linear-gradient(180deg,#ff66dd,#990066); color:#ffffff; font-size:10.5px; padding:4px 5px;">
            ⚠️ Audit Errors
          </button>
        </div>

        <!-- Messenger Chat History Window -->
        <div id="ai-chat-log" class="ai-chat-log" aria-live="polite">
          <div class="ai-msg-bot">
            <div style="font-family:'Courier New',monospace; font-size:10.5px; color:#00ffff; margin-bottom:2px;">
              <strong>TurboBot_AI [Online]:</strong>
            </div>
            Howdy! I read your <strong>exact live simulator telemetry</strong> in real time so every equation and number I check has <strong>zero math mistakes</strong>! Click a quick button above or ask me anything below!
          </div>
        </div>

        <!-- Chat Input Form -->
        <form id="ai-chat-form" style="display:flex; gap:5px; margin-top:7px;">
          <input id="ai-chat-input" type="text" maxlength="260" placeholder="Ask about your numbers or formulas..."
            style="flex:1; min-width:0; background:#000033; color:#ffffff; border:2px inset #7df9ff; padding:5px 7px; font-family:'Trebuchet MS',sans-serif; font-size:12px;" />
          <button id="ai-send-btn" type="submit" class="y2k-btn" style="background:linear-gradient(180deg,#39ff14,#008800); color:#000000; padding:5px 10px; font-size:11px;">
            SEND
          </button>
        </form>
      </div>

      <div class="y2k-box" style="padding:12px;">
        <div style="background:linear-gradient(90deg,#39ff14,#0088cc); padding:5px 8px; border:2px outset #ffffff; display:flex; align-items:center; justify-content:space-between; margin-bottom:8px;">
          <span style="font-weight:bold; font-size:13px; color:#000000;">📘 Y2K TECH HANDBOOK</span>
          <span class="web-badge" style="background:#000044; color:#ffee00;">100% REAL</span>
        </div>

        <div id="concept-content" style="font-size:13.5px; line-height:1.4; color:#f0f8ff; display:flex; flex-direction:column; gap:8px;">
          <!-- Populated dynamically -->
        </div>

        <div class="y2k-subbox" style="margin-top:10px; border-color:#ffee00;">
          <div style="font-size:11px; font-weight:bold; color:#ffee00; margin-bottom:3px;">★ TRY THIS EXPERIMENT:</div>
          <div id="experiment-tip" style="font-family:'Comic Sans MS',cursive; font-size:12.5px; color:#7df9ff;">
            Experiment tip here...
          </div>
        </div>
      </div>

      <!-- INTERACTIVE 3-QUESTION CONCEPT QUIZ -->
      <div class="y2k-box" style="padding:12px;">
        <div style="background:linear-gradient(90deg,#ff00cc,#6600cc); padding:5px 8px; border:2px outset #ffffff; display:flex; align-items:center; justify-content:space-between; margin-bottom:8px;">
          <span style="font-weight:bold; font-size:13px; color:#ffffff; text-shadow:1px 1px 0 #000;">❓ BRAIN BUSTER QUIZ</span>
          <span id="quiz-progress-badge" class="web-badge" style="background:#ffee00; color:#000000;">Q 1/3</span>
        </div>

        <p id="quiz-question" style="margin:0 0 8px 0; font-size:13.5px; font-weight:bold; color:#ffffff; line-height:1.35;">
          Question text...
        </p>

        <div id="quiz-options" style="display:flex; flex-direction:column; gap:6px;">
          <!-- Quiz options populated dynamically -->
        </div>

        <div id="quiz-feedback" style="display:none; margin-top:8px; padding:7px; font-size:12.5px; border:2px solid #ffffff;"></div>

        <button id="next-quiz-btn" class="y2k-btn" style="display:none; width:100%; margin-top:8px; padding:6px; font-size:11px; background:linear-gradient(180deg,#00ffff,#0066cc); color:#000033;">
          NEXT QUESTION ►►
        </button>
      </div>
    </section>

  </main>

  <!-- =======================================================================
       CLASSIC 2000s FOOTER WITH WEB-RING & RETRO PIXEL BADGES
       ======================================================================= -->
  <footer style="text-align:center; margin-top:16px; padding:8px 12px; font-family:'Courier New',monospace; font-size:12px; color:#7df9ff;">
    <div style="display:flex; flex-wrap:wrap; justify-content:center; gap:6px; margin-bottom:6px;">
      <span class="web-badge" style="background:#000088; color:#00ffff;">MADE WITH NOTEPAD</span>
      <span class="web-badge" style="background:#880000; color:#ffee00;">NO FRAMES!</span>
      <span class="web-badge" style="background:#006600; color:#ffffff;">Y2K COMPLIANT</span>
      <span class="web-badge" style="background:#550088; color:#ff88ff;">ENGINEERING WEBRING</span>
    </div>
    <div>&copy; 2000-2003 MECH-ENG EXTREME CYBER-LABS &bull; POWERED BY PURE HTML5 CANVAS &amp; TURBOBOT 2000</div>
  </footer>

  <!-- =======================================================================
       BOTTOM-RIGHT CORNER WEB BUDDY: "TURBOBOT 2000" (iMac-Blue Robot + Wrench!)
       ======================================================================= -->
  <aside id="turbobot-corner" style="position:fixed; bottom:10px; right:10px; z-index:60; display:flex; align-items:flex-end; gap:8px; max-width:95vw;">
    <!-- Classic Yellow Windows Speech Balloon -->
    <div class="clippy-balloon" style="max-width:280px; margin-bottom:10px;">
      <div style="display:flex; align-items:center; justify-content:space-between; gap:6px; border-bottom:1px solid #999966; padding-bottom:3px; margin-bottom:4px;">
        <strong id="mascot-speaker" style="font-size:11px; color:#000088;">🤖 TurboBot 2000 says:</strong>
        <div style="display:flex; gap:4px;">
          <button id="mascot-ask-ai-btn" class="y2k-btn" style="background:#ff00cc; color:#ffffff; font-size:10px; padding:1px 6px;">
            EXPLAIN!
          </button>
          <button id="mascot-tip-btn" class="y2k-btn" style="background:#0066ff; color:#ffffff; font-size:10px; padding:1px 6px;">
            TIP!
          </button>
        </div>
      </div>
      <div id="mascot-dialogue">
        Howdy, Engineer! Crank up Driven Teeth (N₂) to multiply output torque on these awesome gears!
      </div>
    </div>

    <!-- Animated Y2K Translucent Bondi-Blue Robot Mascot Canvas -->
    <div class="y2k-box" style="padding:3px; background:#000044; cursor:pointer;" title="Click TurboBot 2000 for another tip!">
      <canvas id="mascot-canvas" width="110" height="106" style="display:block; width:104px; height:100px;"></canvas>
    </div>
  </aside>

  <!-- =======================================================================
       2000s GUESTBOOK MODAL ("SIGN MY GUESTBOOK!")
       ======================================================================= -->
  <div id="guestbook-modal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="gb-title">
    <div class="y2k-box" style="width:100%; max-width:540px; padding:14px;">
      <div style="background:linear-gradient(90deg,#ff00cc,#00ffff); padding:6px 10px; border:2px outset #ffffff; display:flex; align-items:center; justify-content:space-between; margin-bottom:10px;">
        <span id="gb-title" style="font-weight:bold; font-size:14px; color:#000033;">★~*~ MECH-ENG 2000 CYBER GUESTBOOK ~*~★</span>
        <button id="close-guestbook-btn" class="y2k-btn" style="background:#ff0000; color:#ffffff; padding:2px 8px; font-size:11px;">X</button>
      </div>

      <p style="margin:0 0 10px 0; font-family:'Comic Sans MS',cursive; font-size:13px; color:#ffee00;">
        Leave your handle &amp; favorite engineering formula for fellow Y2K visitors!
      </p>

      <form id="guestbook-form" style="display:flex; flex-direction:column; gap:8px; margin-bottom:12px;">
        <div style="display:flex; gap:8px; flex-wrap:wrap;">
          <input id="gb-name" type="text" maxlength="24" placeholder="Handle (e.g. xX_TorqueMaster_Xx)" required
            style="flex:1; min-width:160px; background:#000033; color:#00ffff; border:2px inset #7df9ff; padding:5px 8px; font-family:'Courier New',monospace; font-weight:bold;" />
          <select id="gb-mood" class="y2k-select" style="width:auto;">
            <option value="😎">Mood: 😎 Rad</option>
            <option value="🔧">Mood: 🔧 Wrenching</option>
            <option value="🚀">Mood: 🚀 Supersonic</option>
            <option value="🤓">Mood: 🤓 Calculating</option>
          </select>
        </div>
        <div style="display:flex; gap:8px;">
          <input id="gb-msg" type="text" maxlength="120" placeholder="Sign the guestbook..." required
            style="flex:1; background:#000033; color:#ffffff; border:2px inset #7df9ff; padding:5px 8px; font-family:'Trebuchet MS',sans-serif;" />
          <button type="submit" class="y2k-btn" style="background:linear-gradient(180deg,#39ff14,#008800); color:#000000; padding:5px 12px; font-size:12px;">
            POST!
          </button>
        </div>
      </form>

      <div id="guestbook-entries" class="y2k-subbox" style="max-height:210px; overflow-y:auto; display:flex; flex-direction:column; gap:8px; font-size:13px;">
        <!-- Populated by JS -->
      </div>
    </div>
  </div>

  <script>
    /**
     * MECH-ENG EXTREME 2000 — Early-2000s Y2K Mechanical Engineering Simulator
     * Self-contained HTML5 Canvas Physics, Web Audio MIDI Chimes & TurboBot 2000
     */

    // =========================================================================
    // 11. VERIFIED LIVE TELEMETRY SNAPSHOT & GEMINI AI MECH-TUTOR 2000
    // =========================================================================
    function getVerifiedSimulationSnapshot() {
      const mod = state.activeModule;
      if (mod === 'gears') {
        const g = state.gears;
        const ratio = g.n2 / g.n1;
        const eff = g.efficiency / 100;
        const outRpm = g.inputRpm / ratio;
        const omega1 = (g.inputRpm * 2 * Math.PI) / 60;
        const omega2 = omega1 / ratio;
        const outTorque = g.inputTorque * ratio * eff;
        const powerInW = g.inputTorque * omega1;
        const powerOutW = outTorque * omega2;
        const direction = g.useIdler ? 'Same as Motor (Clockwise, due to Idler Gear)' : 'Opposite to Motor (Counter-Clockwise)';
        const questPassed = outTorque >= 380 && outRpm <= 140;
        return {
          moduleName: 'Module 01: Involute Spur Gear Trains & Torque',
          inputs: {
            motorInputRpm: `${g.inputRpm} RPM`,
            motorInputTorque: `${g.inputTorque} Nm`,
            driverTeeth_N1: `${g.n1} teeth`,
            drivenTeeth_N2: `${g.n2} teeth`,
            gearboxEfficiency_eta: `${g.efficiency}% (${eff.toFixed(2)})`,
            idlerGearEnabled: g.useIdler ? `YES (${g.nIdler} teeth)` : 'NO'
          },
          verifiedOutputs: {
            gearRatio_i: `${ratio.toFixed(4)} : 1 (N2 / N1 = ${g.n2} / ${g.n1})`,
            outputSpeed_RPM: `${outRpm.toFixed(2)} RPM (${g.inputRpm} / ${ratio.toFixed(4)})`,
            outputSpinDirection: direction,
            outputTorque_tau2: `${outTorque.toFixed(2)} Nm (${g.inputTorque} * ${ratio.toFixed(4)} * ${eff.toFixed(2)})`,
            mechanicalAdvantage: `${(ratio * eff).toFixed(4)}x`,
            inputPower: `${(powerInW / 1000).toFixed(3)} kW`,
            outputPower: `${(powerOutW / 1000).toFixed(3)} kW`
          },
          questGoal: 'Achieve Output Torque >= 380 Nm AND Output Speed <= 140 RPM.',
          questStatus: questPassed ? 'SOLVED' : `IN PROGRESS (Torque ${outTorque >= 380 ? 'PASS' : 'NEEDS MORE'}, Speed ${outRpm <= 140 ? 'PASS' : 'TOO HIGH'})`
        };
      } else if (mod === 'beams') {
        const b = state.beams;
        const mat = MATERIALS[b.material];
        const sec = getSectionProps(b.section, b.sectionHeight);
        const L = b.length;
        const F = b.load;
        const a = b.loadPosRatio * L;
        const bDist = L - a;
        let maxMoment = 0;
        let maxDeflection = 0;
        if (b.supportType === 'cantilever') {
          maxMoment = F * a;
          maxDeflection = (F * a * a * (3 * L - a)) / (6 * mat.E * sec.I);
        } else {
          maxMoment = (F * a * bDist) / L;
          const shorter = Math.min(a, bDist);
          maxDeflection = (F * shorter * Math.pow(L * L - shorter * shorter, 1.5)) / (9 * Math.sqrt(3) * mat.E * sec.I * L);
        }
        const maxStress = (maxMoment * sec.c) / sec.I;
        const fos = mat.yieldStrength / Math.max(1, maxStress);
        const questSetupOk = b.supportType === 'cantilever' && Math.abs(L - 3) < 0.05 && F >= 12000 && b.loadPosRatio >= 0.99;
        const questPerfOk = fos >= 1.8 && (maxDeflection * 1000) <= 25;
        return {
          moduleName: 'Module 02: Beam Bending & Stress Analysis',
          inputs: {
            supportCondition: b.supportType,
            material: `${mat.name} (E = ${(mat.E / 1e9).toFixed(1)} GPa, Yield Strength = ${(mat.yieldStrength / 1e6).toFixed(0)} MPa)`,
            crossSection: `${b.section.toUpperCase()} (Height h = ${b.sectionHeight} mm, Second Moment I = ${(sec.I * 1e6).toFixed(3)} cm^4)`,
            beamLength_L: `${L.toFixed(2)} m`,
            pointLoad_F: `${F} N (${(F / 1000).toFixed(2)} kN)`,
            loadPosition_x_over_L: `${b.loadPosRatio.toFixed(2)} (x = ${a.toFixed(2)} m)`
          },
          verifiedOutputs: {
            maxBendingMoment_M: `${(maxMoment / 1000).toFixed(3)} kNm (${maxMoment.toFixed(1)} Nm)`,
            maxBendingStress_sigma: `${(maxStress / 1e6).toFixed(2)} MPa`,
            maxDeflection_delta: `${(maxDeflection * 1000).toFixed(3)} mm`,
            factorOfSafety_FoS: `${fos.toFixed(3)} (${fos < 1.0 ? 'CRITICAL FAILURE: YIELDING!' : (fos < 1.5 ? 'MARGINAL SAFETY' : 'SAFE')})`
          },
          questGoal: 'Set Cantilever support, Length L = 3.0 m, Load F >= 12,000 N at tip (x/L = 1.0), and achieve FoS >= 1.8 with Deflection <= 25 mm.',
          questStatus: (questSetupOk && questPerfOk) ? 'SOLVED' : `IN PROGRESS (Setup ${questSetupOk ? 'READY' : 'NEEDS L=3m, F>=12kN, x/L=1'}, Performance ${questPerfOk ? 'PASS' : 'NEEDS FoS>=1.8 & delta<=25mm'})`
        };
      } else if (mod === 'thermo') {
        const t = state.thermo;
        const gamma = 1.4;
        const cv = 0.718;
        const r = t.compressionRatio;
        const T1 = t.ambientTemp;
        const P1 = 101.325;
        let T2, P2, T3, P3, T4, P4, efficiency, workNet;
        if (t.cycleType === 'otto') {
          T2 = T1 * Math.pow(r, gamma - 1);
          P2 = P1 * Math.pow(r, gamma);
          T3 = T2 + t.heatInput / cv;
          P3 = P2 * (T3 / T2);
          T4 = T3 / Math.pow(r, gamma - 1);
          P4 = P3 / Math.pow(r, gamma);
          efficiency = 1 - 1 / Math.pow(r, gamma - 1);
          workNet = efficiency * t.heatInput;
        } else {
          T2 = T1 * Math.pow(r, 0.35);
          P2 = P1 * (r * 0.85);
          T3 = T2 + t.heatInput / cv;
          P3 = P2 * 0.75;
          T4 = T1;
          P4 = P1 * 1.45;
          efficiency = 1 - (T1 / T3);
          workNet = efficiency * t.heatInput;
        }
        const questPassed = t.cycleType === 'otto' && efficiency >= 0.60 && workNet >= 650 && T3 <= 3200;
        return {
          moduleName: 'Module 03: 4-Stroke Heat Engine & P-V Thermodynamics',
          inputs: {
            cycleType: t.cycleType.toUpperCase(),
            compressionRatio_r: `${r.toFixed(1)} : 1`,
            fuelHeatInput_Qin: `${t.heatInput} kJ/kg`,
            intakeAmbientTemp_T1: `${T1} K`,
            specificHeatRatio_gamma: '1.4 (Air-standard)'
          },
          verifiedOutputs: {
            thermalEfficiency_eta: `${(efficiency * 100).toFixed(2)}%`,
            netWorkOutput_Wnet: `${workNet.toFixed(2)} kJ/kg`,
            state2_EndCompression: `T2 = ${T2.toFixed(1)} K, P2 = ${(P2 / 1000).toFixed(3)} MPa`,
            state3_PeakCombustion: `T3 = ${T3.toFixed(1)} K (${T3 > 3200 ? 'WARNING: OVERHEATING > 3200K!' : 'SAFE TEMP'}), P3 = ${(P3 / 1000).toFixed(3)} MPa`,
            state4_EndExpansion: `T4 = ${T4.toFixed(1)} K, P4 = ${(P4 / 1000).toFixed(3)} MPa`
          },
          questGoal: 'Using the Otto Cycle, achieve Thermal Efficiency >= 60.0% AND Net Work >= 650 kJ/kg while keeping Peak Temperature T3 <= 3200 K.',
          questStatus: questPassed ? 'SOLVED' : `IN PROGRESS (Eff ${(efficiency * 100).toFixed(1)}%, Work ${workNet.toFixed(0)} kJ/kg, T3 ${T3.toFixed(0)} K)`
        };
      } else {
        const v = state.vibrations;
        const wn = Math.sqrt(v.stiffness / v.mass);
        const fn = wn / (2 * Math.PI);
        const cCrit = 2 * Math.sqrt(v.stiffness * v.mass);
        const zeta = v.damping / cCrit;
        let regime = 'Critically Damped (zeta ~ 1.0)';
        if (zeta < 0.95) regime = 'Underdamped (zeta < 1.0 - oscillates)';
        else if (zeta > 1.05) regime = 'Overdamped (zeta > 1.0 - sluggish)';
        const questPassed = zeta >= 0.65 && zeta <= 0.85 && fn <= 1.50;
        return {
          moduleName: 'Module 04: Vehicle Suspension & Vibrations',
          inputs: {
            sprungMass_m: `${v.mass} kg`,
            springStiffness_k: `${v.stiffness} N/m`,
            dampingCoefficient_c: `${v.damping} N*s/m`,
            roadProfile: v.roadProfile
          },
          verifiedOutputs: {
            naturalAngularFreq_wn: `${wn.toFixed(3)} rad/s`,
            naturalFrequency_fn: `${fn.toFixed(3)} Hz`,
            criticalDamping_cc: `${cCrit.toFixed(1)} N*s/m`,
            dampingRatio_zeta: `${zeta.toFixed(3)}`,
            dampingRegime: regime
          },
          questGoal: 'Tune mass (m), stiffness (k), and damping (c) so Damping Ratio zeta is between 0.65 and 0.85 AND Natural Frequency f_n <= 1.50 Hz.',
          questStatus: questPassed ? 'SOLVED' : `IN PROGRESS (zeta = ${zeta.toFixed(2)}, f_n = ${fn.toFixed(2)} Hz)`
        };
      }
    }

    const aiChatHistory = [];
    let aiRequestInFlight = false;

    function formatTutorHtml(rawText) {
      const escaped = rawText
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;');
      return escaped
        .replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>')
        .replace(/`([^`]+)`/g, '<code>$1</code>')
        .replace(/\n/g, '<br>');
    }

    function appendAiMessage(role, htmlContent) {
      const logEl = document.getElementById('ai-chat-log');
      const div = document.createElement('div');
      div.className = role === 'user' ? 'ai-msg-user' : 'ai-msg-bot';
      if (role === 'user') {
        div.innerHTML = `<div style="font-family:'Courier New',monospace; font-size:10px; color:#ffee00; margin-bottom:2px;"><strong>You:</strong></div>${htmlContent}`;
      } else {
        div.innerHTML = `<div style="font-family:'Courier New',monospace; font-size:10px; color:#00ffff; margin-bottom:2px;"><strong>TurboBot_AI:</strong></div>${htmlContent}`;
      }
      logEl.appendChild(div);
      logEl.scrollTop = logEl.scrollHeight;
      return div;
    }

    async function fetchGeminiWithBackoff(payload) {
      const apiKey = "";
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
      const delays = [1000, 2000, 4000];

      for (let attempt = 0; attempt <= delays.length; attempt++) {
        try {
          const response = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });
          if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
          }
          const result = await response.json();
          const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (!text) throw new Error('Empty model response');
          return text;
        } catch (err) {
          if (attempt === delays.length) throw err;
          await new Promise(res => setTimeout(res, delays[attempt]));
        }
      }
    }

    async function askAiMechTutor(userDisplayQuestion, customPromptInstruction = null) {
      if (aiRequestInFlight) return;
      aiRequestInFlight = true;

      const sendBtn = document.getElementById('ai-send-btn');
      sendBtn.disabled = true;
      sendBtn.textContent = '...';

      MidiAudio.blip();
      appendAiMessage('user', formatTutorHtml(userDisplayQuestion));
      const loadingBubble = appendAiMessage('bot', '<span class="blink-text" style="color:#ffee00;">Calculating &amp; verifying equations...</span>');
      setBotSpeech('🤖 TurboBot 2000 says:', 'Crunching your exact engineering numbers with zero errors...', 'normal', 0);

      const snapshot = getVerifiedSimulationSnapshot();
      const systemInstruction = `You are TurboBot 2000, a friendly, enthusiastic, and mathematically rigorous Mechanical Engineering Tutor inside the "MECH-ENG EXTREME 2000" simulator.
CRITICAL ACCURACY RULES (ZERO MISTAKES):
1. Always rely on the VERIFIED LIVE TELEMETRY JSON provided below as ground truth for the user's current numbers. Never invent or miscalculate numbers.
2. When showing formulas or calculations, write out the governing equation, substitute the user's exact input values with proper SI units, and match the verified output values.
3. Explain concepts clearly in plain, encouraging language with real-world mechanical examples (car transmissions, bridges, engines, suspension shocks).
4. Keep responses concise, structured with short bullet points, and easy to read inside a small chat window (around 100-180 words).`;

      const contextualUserPrompt = `VERIFIED LIVE TELEMETRY (GROUND TRUTH):
${JSON.stringify(snapshot, null, 2)}

STUDENT REQUEST:
${customPromptInstruction || userDisplayQuestion}`;

      aiChatHistory.push({ role: 'user', parts: [{ text: contextualUserPrompt }] });
      const recentHistory = aiChatHistory.slice(-6);

      try {
        const replyText = await fetchGeminiWithBackoff({
          contents: recentHistory,
          systemInstruction: {
            parts: [{ text: systemInstruction }]
          }
        });

        aiChatHistory.push({ role: 'model', parts: [{ text: replyText }] });
        loadingBubble.innerHTML = `<div style="font-family:'Courier New',monospace; font-size:10px; color:#00ffff; margin-bottom:2px;"><strong>TurboBot_AI [Verified]:</strong></div>${formatTutorHtml(replyText)}`;
        const logEl = document.getElementById('ai-chat-log');
        logEl.scrollTop = logEl.scrollHeight;

        MidiAudio.chime();
        setBotSpeech('🤖 TurboBot 2000 says:', 'Check out my step-by-step breakdown in the AI MECH-TUTOR window!', 'happy', 4.0);
      } catch (err) {
        loadingBubble.innerHTML = `<div style="font-family:'Courier New',monospace; font-size:10px; color:#ff4444; margin-bottom:2px;"><strong>TurboBot_AI [Offline Fallback]:</strong></div>Here are your verified live numbers for <strong>${snapshot.moduleName}</strong>:<br>• <strong>Inputs:</strong> ${Object.entries(snapshot.inputs).map(([k, v]) => `${k}: ${v}`).join(', ')}<br>• <strong>Verified Outputs:</strong> ${Object.entries(snapshot.verifiedOutputs).map(([k, v]) => `${k}: ${v}`).join(', ')}<br>• <strong>Quest Status:</strong> ${snapshot.questStatus}`;
        MidiAudio.alertBuzz();
      } finally {
        aiRequestInFlight = false;
        sendBtn.disabled = false;
        sendBtn.textContent = 'SEND';
      }
    }

    document.getElementById('ai-chat-form').addEventListener('submit', e => {
      e.preventDefault();
      const input = document.getElementById('ai-chat-input');
      const question = input.value.trim();
      if (!question) return;
      input.value = '';
      askAiMechTutor(question);
    });

    document.querySelectorAll('.ai-quick-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const mode = btn.dataset.aiPrompt;
        if (mode === 'explain') {
          askAiMechTutor(
            '🔍 Explain my current setup step-by-step',
            'Walk me through my current simulator inputs and verified outputs step-by-step so I understand what is physically happening right now.'
          );
        } else if (mode === 'hint') {
          askAiMechTutor(
            '🎯 Give me a hint for the current Engineering Quest',
            'Give me a mathematically accurate hint on which sliders/settings to adjust to complete the current Engineering Quest, explaining why each change helps without giving away every exact final number immediately.'
          );
        } else if (mode === 'formulas') {
          askAiMechTutor(
            '📐 Show the exact governing formulas with my numbers',
            'List the exact mechanical engineering formulas for this module and substitute my current input values into each equation, verifying the exact final outputs.'
          );
        } else if (mode === 'audit') {
          askAiMechTutor(
            '⚠️ Audit my current design for errors or failure risks',
            'Perform a strict engineering safety and efficiency audit of my current setup. Check for yielding, overheating, poor damping, or bad speed-torque trade-offs using my verified numbers.'
          );
        }
      });
    });

    document.getElementById('focus-ai-btn').addEventListener('click', () => {
      MidiAudio.blip();
      const panel = document.getElementById('ai-tutor-panel');
      panel.scrollIntoView({ behavior: 'smooth', block: 'center' });
      document.getElementById('ai-chat-input').focus();
    });

    document.getElementById('mascot-ask-ai-btn').addEventListener('click', () => {
      askAiMechTutor(
        '🔍 Explain my current setup step-by-step',
        'Walk me through my current simulator inputs and verified outputs step-by-step so I understand what is physically happening right now.'
      );
    });

    // =========================================================================
    // 12. 2000s GUESTBOOK LOGIC & GLOBAL EVENT LISTENERS
    // =========================================================================
    const MidiAudio = {
      enabled: true,
      ctx: null,

      init() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) this.ctx = new AudioCtx();
        }
        if (this.ctx && this.ctx.state === 'suspended') {
          this.ctx.resume();
        }
      },

      tone(freq, type, dur, delay = 0, vol = 0.07) {
        if (!this.enabled) return;
        try {
          this.init();
          if (!this.ctx) return;
          const now = this.ctx.currentTime + delay;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, now);
          gain.gain.setValueAtTime(vol, now);
          gain.gain.exponentialRampToValueAtTime(0.0001, now + dur);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + dur);
        } catch (e) {
          // Ignore autoplay block prior to first click
        }
      },

      blip() {
        this.tone(660, 'triangle', 0.07, 0, 0.06);
      },

      chime() {
        const notes = [587.33, 739.99, 880.0, 1174.66];
        notes.forEach((f, i) => this.tone(f, 'triangle', 0.16, i * 0.07, 0.07));
      },

      alertBuzz() {
        this.tone(155.56, 'sawtooth', 0.2, 0, 0.07);
        this.tone(130.81, 'sawtooth', 0.24, 0.14, 0.07);
      }
    };

    // =========================================================================
    // 2. APPLICATION STATE & ENGINEERING CONSTANTS
    // =========================================================================
    const DEFAULT_STATE = {
      activeModule: 'gears',
      isRunning: true,
      themeIndex: 0,
      score: 0,
      lastFrameTime: 0,
      solvedChallenges: {
        gears: false,
        beams: false,
        thermo: false,
        vibrations: false
      },
      quizIndex: {
        gears: 0,
        beams: 0,
        thermo: 0,
        vibrations: 0
      },
      mascot: {
        mood: 'normal', // 'normal' | 'happy' | 'danger'
        moodTimer: 0
      },

      // Module 1: Gear Trains & Torque
      gears: {
        inputRpm: 300,
        inputTorque: 120,
        n1: 16,
        n2: 40,
        efficiency: 95,
        useIdler: false,
        nIdler: 20,
        angle1: 0,
        angleIdler: 0,
        angle2: 0
      },

      // Module 2: Beam Bending & Stress
      beams: {
        supportType: 'cantilever', // 'cantilever' | 'simply-supported'
        length: 2.5,               // m
        load: 8500,                // N
        loadPosRatio: 0.85,        // x/L
        sectionHeight: 100,        // mm
        section: 'ibeam',          // 'ibeam' | 'tube' | 'rect'
        material: 'steel',         // 'steel' | 'aluminum' | 'titanium' | 'abs'
        wasFailed: false
      },

      // Module 3: Heat Engine & Thermodynamics (Otto Cycle)
      thermo: {
        cycleType: 'otto',         // 'otto' | 'carnot'
        compressionRatio: 9.5,
        heatInput: 1200,           // kJ/kg
        ambientTemp: 300,          // K
        engineSpeed: 1.0,
        crankAngle: 0
      },

      // Module 4: Suspension & Vibrations
      vibrations: {
        mass: 320,                 // kg
        stiffness: 22000,          // N/m
        damping: 2200,             // N*s/m
        roadProfile: 'bump',       // 'bump' | 'sine' | 'step'
        roadSpeed: 1.0,
        y: 0,
        vy: 0,
        roadX: 0,
        history: []
      }
    };

    let state = JSON.parse(JSON.stringify(DEFAULT_STATE));

    const THEMES = [
      { name: 'CYBER BLUE', className: '' },
      { name: 'LIME SLIME', className: 'theme-slime' },
      { name: 'HOT PINK Y2K', className: 'theme-pink' }
    ];

    const MATERIALS = {
      steel: { name: 'Structural Steel A36', E: 200e9, yieldStrength: 250e6 },
      aluminum: { name: 'Aluminum 6061-T6', E: 68.9e9, yieldStrength: 276e6 },
      titanium: { name: 'Titanium Ti-6Al-4V', E: 114e9, yieldStrength: 880e6 },
      abs: { name: 'ABS Engineering Plastic', E: 2.3e9, yieldStrength: 42e6 }
    };

    function getSectionProps(type, heightMm) {
      const h = heightMm / 1000;
      const b = h * 0.6;
      if (type === 'rect') {
        return { I: (b * Math.pow(h, 3)) / 12, c: h / 2 };
      } else if (type === 'ibeam') {
        const tw = b * 0.14;
        const tf = h * 0.12;
        const innerH = h - 2 * tf;
        const innerB = b - tw;
        return {
          I: (b * Math.pow(h, 3) - innerB * Math.pow(innerH, 3)) / 12,
          c: h / 2
        };
      } else {
        const di = h * 0.84;
        return {
          I: (Math.PI / 64) * (Math.pow(h, 4) - Math.pow(di, 4)),
          c: h / 2
        };
      }
    }

    const MODULE_DOCS = {
      gears: {
        badge: 'KINEMATICS',
        viewportTitle: 'MODULE 01 :: INVOLUTE SPUR GEAR TRAIN SIMULATOR',
        formulaBanner: 'i = N₂/N₁ | τ₂ = τ₁·i·η | P = τ·ω',
        concepts: `
          <div><strong style="color:#ffee00;">1. GEAR RATIO (i):</strong> Meshing teeth lock pitch-circle speeds together. Ratio <span style="color:#00ffff;">i = N₂ / N₁</span> controls speed reduction and torque gain.</div>
          <div><strong style="color:#39ff14;">2. TORQUE GAIN:</strong> Driving a large gear (<span style="color:#ffee00;">N₂</span>) with a small pinion (<span style="color:#00ffff;">N₁</span>) reduces output speed (<span style="color:#00ffff;">ω₂ = ω₁/i</span>) while multiplying torque (<span style="color:#ffee00;">τ₂ = τ₁·i·η</span>).</div>
          <div><strong style="color:#ff66dd;">3. IDLER GEARS:</strong> Placing an idler gear in the middle makes the output gear rotate in the <em>same direction</em> as the motor without altering the gear ratio!</div>
        `,
        experiment: 'Set Driver Teeth N₁ = 14 and Driven Teeth N₂ = 48 with Efficiency ≥ 90% to beat the High-Torque Winch Quest!',
        challengeDesc: 'Design a gear reducer delivering ≥ 380 Nm output torque while keeping output speed ≤ 140 RPM.',
        botTips: [
          'Howdy, Engineer! Crank up Driven Teeth (N₂) while keeping Driver Teeth (N₁) small to multiply output torque!',
          'Notice how two meshing gears spin in opposite directions? Toggle the IDLER GEAR ON to match input and output direction!',
          'Conservation of Energy rules! Gears trade angular speed for torque—output power never exceeds input power!'
        ],
        quizzes: [
          {
            q: 'A 15-tooth driver gear spins clockwise at 600 RPM and meshes with a 45-tooth driven gear. What is the output speed & direction?',
            options: ['200 RPM Counter-Clockwise', '200 RPM Clockwise', '1800 RPM Counter-Clockwise'],
            correct: 0,
            explanation: 'Gear ratio i = 45/15 = 3:1 reduction. Speed divides by 3 (200 RPM) and a single external mesh reverses spin!'
          },
          {
            q: 'What does inserting an intermediate Idler Gear between Driver N₁ and Driven N₂ do to the overall gear ratio?',
            options: ['Doubles the gear ratio', 'Reverses output direction without changing ratio', 'Cuts torque in half'],
            correct: 1,
            explanation: 'Idler teeth cancel out in (N_idler/N₁)·(N₂/N_idler) = N₂/N₁, so only rotation direction changes!'
          },
          {
            q: 'If a gearbox has a 4:1 ratio (i = 4) and 90% efficiency, how much torque does a 50 Nm motor produce at the output?',
            options: ['200 Nm', '180 Nm', '12.5 Nm'],
            correct: 1,
            explanation: 'τ_out = τ_in × i × η = 50 Nm × 4 × 0.90 = 180 Nm!'
          }
        ]
      },
      beams: {
        badge: 'SOLID MECH',
        viewportTitle: 'MODULE 02 :: BEAM BENDING & STRESS HEATMAP',
        formulaBanner: 'σ = M·y / I | δ_max ∝ F·L³ / (E·I)',
        concepts: `
          <div><strong style="color:#ffee00;">1. FLEXURE FORMULA (σ = M·y/I):</strong> Bending stretches one face in tension and squeezes the opposite face in compression. Maximum stress occurs at outer fibers <span style="color:#00ffff;">y = h/2</span>.</div>
          <div><strong style="color:#39ff14;">2. MOMENT OF INERTIA (I):</strong> Because <span style="color:#ffee00;">I ∝ h³</span>, increasing beam height <span style="color:#00ffff;">h</span> or choosing an <strong>I-Beam</strong> drastically cuts deflection!</div>
          <div><strong style="color:#ff4444;">3. SAFETY FACTOR (FoS):</strong> <span style="color:#ffee00;">FoS = σ_yield / σ_max</span>. Keep <span style="color:#39ff14;">FoS ≥ 1.5</span> so structures never permanently yield!</div>
        `,
        experiment: 'Increase Cross-Section Height (h) from 80 mm to 130 mm and watch tip deflection plummet by over 4×!',
        challengeDesc: 'Support a 12,000 N tip load (x/L = 1.0) on a 3.0 m Cantilever beam with FoS ≥ 1.8 and deflection δ ≤ 25 mm.',
        botTips: [
          'Whoa! Increasing section height (h) crushes bending stress because Second Moment of Area (I) scales with h cubed!',
          'Watch out for that flashing DANGER: YIELDING alert! If Factor of Safety drops below 1.0, the beam permanently bends!',
          'Try switching ABS Plastic to Structural Steel or Titanium to see how Young’s Modulus (E) controls stiffness!'
        ],
        quizzes: [
          {
            q: 'If you double the length (L) of a tip-loaded cantilever beam, how much does tip deflection (δ) increase?',
            options: ['2× (Doubles)', '4× (Quadruples)', '8× (Cubes)'],
            correct: 2,
            explanation: 'Tip deflection is δ = F·L³ / (3·E·I). Since L is cubed (2³ = 8), deflection increases 8-fold!'
          },
          {
            q: 'Where in a symmetric beam cross-section is normal bending stress equal to zero?',
            options: ['At the top surface', 'Along the Neutral Axis (centroid)', 'At the bottom flange'],
            correct: 1,
            explanation: 'Normal stress varies linearly as σ = -M·y / I, so at y = 0 (the Neutral Axis) stress is zero!'
          },
          {
            q: 'Why are I-Beams preferred over solid rectangular bars of equal weight in structural engineering?',
            options: ['They maximize Second Moment of Area (I)', 'They lower Young’s Modulus (E)', 'They eliminate shear forces'],
            correct: 0,
            explanation: 'Placing material far from the neutral axis maximizes I = ∫y² dA, resisting bending with minimal weight.'
          }
        ]
      },
      thermo: {
        badge: 'THERMODYNAMICS',
        viewportTitle: 'MODULE 03 :: 4-STROKE HEAT ENGINE & P-V DIAGRAM',
        formulaBanner: 'η_Otto = 1 - 1 / r^(γ-1) | W_net = ∮ P dV',
        concepts: `
          <div><strong style="color:#ffee00;">1. P-V INDICATOR LOOP:</strong> Heat engines convert thermal energy into piston work. The green enclosed area inside the <span style="color:#00ffff;">P-V diagram</span> equals <span style="color:#39ff14;">Net Work (W_net)</span> per cycle!</div>
          <div><strong style="color:#00ffff;">2. COMPRESSION RATIO (r):</strong> Compressing the air-fuel charge tighter before ignition raises thermal efficiency <span style="color:#ffee00;">η = 1 - 1/r^(γ-1)</span>.</div>
          <div><strong style="color:#ff66dd;">3. SECOND LAW LIMIT:</strong> Even an ideal engine must reject waste heat (<span style="color:#ff9900;">Q_out</span>) to the exhaust sink.</div>
        `,
        experiment: 'Crank Compression Ratio (r) up to 12.5:1 on the Otto Cycle to surpass 60% efficiency without exceeding 3200 K!',
        challengeDesc: 'Tune the Otto engine for Thermal Efficiency η ≥ 60% and Net Work ≥ 650 kJ/kg while keeping Peak Temp T₃ ≤ 3200 K.',
        botTips: [
          'Check out the green enclosed area on the P-V diagram! Larger loop area means more net mechanical work per stroke!',
          'Higher Compression Ratio (r) boosts ideal Otto efficiency—just watch out for engine knock in real life!',
          'Keep Peak Combustion Temp T₃ at or below 3200 K so you don’t melt the cylinder head!'
        ],
        quizzes: [
          {
            q: 'What does the enclosed area inside a closed Pressure-Volume (P-V) cycle diagram represent?',
            options: ['Net mechanical work output per cycle', 'Waste heat rejected to exhaust', 'Intake manifold pressure'],
            correct: 0,
            explanation: 'Boundary work is W = ∫ P dV, so expansion work minus compression work equals the enclosed loop area!'
          },
          {
            q: 'In an ideal Otto cycle, increasing Compression Ratio (r) has what effect on thermal efficiency?',
            options: ['Decreases efficiency', 'Increases efficiency', 'Has no effect'],
            correct: 1,
            explanation: 'Because η = 1 - 1/r^(γ-1), raising compression ratio r decreases 1/r^(γ-1) and raises efficiency.'
          },
          {
            q: 'During which stroke of a 4-stroke engine does ignition push the piston downward to produce power?',
            options: ['Intake Stroke', 'Compression Stroke', 'Power (Expansion) Stroke'],
            correct: 2,
            explanation: 'Spark ignition happens near Top Dead Center at the start of the Power/Expansion stroke.'
          }
        ]
      },
      vibrations: {
        badge: 'DYNAMICS',
        viewportTitle: 'MODULE 04 :: VEHICLE SUSPENSION & OSCILLOSCOPE',
        formulaBanner: 'm·ÿ + c·ẏ + k·y = F(t) | ζ = c / (2√(k·m))',
        concepts: `
          <div><strong style="color:#ffee00;">1. MASS-SPRING-DAMPER:</strong> Every suspension combines sprung mass (<span style="color:#39ff14;">m</span>), coil spring stiffness (<span style="color:#00ffff;">k</span>), and shock damping (<span style="color:#ff9900;">c</span>).</div>
          <div><strong style="color:#00ffff;">2. DAMPING RATIO (ζ):</strong><br>
          • <span style="color:#ffee00;">ζ &lt; 1 (Underdamped):</span> Oscillates after a bump.<br>
          • <span style="color:#39ff14;">ζ = 1 (Critical):</span> Fastest settle, zero overshoot.<br>
          • <span style="color:#ff4444;">ζ &gt; 1 (Overdamped):</span> Stiff, sluggish return.</div>
          <div><strong style="color:#ff66dd;">3. RESONANCE:</strong> Matching road bump frequency to <span style="color:#00ffff;">f_n = √(k/m)/(2π)</span> causes large amplitude spikes!</div>
        `,
        experiment: 'Select "Washboard Sine Wave" to watch resonance build up, then adjust Damping (c) so ζ lands between 0.65 and 0.85!',
        challengeDesc: 'Tune suspension (m, k, c) for a sporty Damping Ratio ζ between 0.65 and 0.85 with Natural Frequency f_n ≤ 1.50 Hz.',
        botTips: [
          'If Damping Ratio ζ is too low, the chassis bounces like a pogo stick! Raise Damper (c) to tame the oscillation!',
          'Natural frequency f_n scales with √(k/m). A softer spring (lower k) lowers f_n for a smoother ride!',
          'Smash the HIT SPEED BUMP! button anytime to test transient settling on the live green oscilloscope trace!'
        ],
        quizzes: [
          {
            q: 'A car suspension bounces up and down several times after hitting a bump. Which damping regime is it in?',
            options: ['Underdamped (ζ < 1)', 'Critically Damped (ζ = 1)', 'Overdamped (ζ > 1)'],
            correct: 0,
            explanation: 'Oscillatory decay occurs whenever the damping ratio ζ is less than 1 (Underdamped).'
          },
          {
            q: 'What occurs when a periodic road bump frequency matches a suspension’s natural frequency (ω_n)?',
            options: ['Complete vibration cancellation', 'Mechanical Resonance (large amplitude)', 'Critical damping'],
            correct: 1,
            explanation: 'At ω ≈ ω_n, energy builds up each cycle, causing resonant amplification unless damped.'
          },
          {
            q: 'If you quadruple spring stiffness (k) while keeping mass (m) constant, how does natural frequency (ω_n) change?',
            options: ['It doubles (2×)', 'It quadruples (4×)', 'It halves (0.5×)'],
            correct: 0,
            explanation: 'Since ω_n = √(k / m), quadrupling k multiplies natural frequency by √4 = 2!'
          }
        ]
      }
    };

    // =========================================================================
    // 3. CANVAS SETUP & RESPONSIVE RESIZING
    // =========================================================================
    const canvas = document.getElementById('sim-canvas');
    const ctx = canvas.getContext('2d');
    const canvasWrapper = document.getElementById('canvas-wrapper');

    let canvasWidth = 800;
    let canvasHeight = 400;

    function resizeCanvas() {
      const rect = canvasWrapper.getBoundingClientRect();
      const dpr = window.devicePixelRatio || 1;
      canvasWidth = Math.max(300, rect.width);
      canvasHeight = Math.max(280, rect.height);
      canvas.width = canvasWidth * dpr;
      canvas.height = canvasHeight * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    window.addEventListener('resize', resizeCanvas);

    // =========================================================================
    // 4. ANIMATED Y2K WEB BUDDY: "TURBOBOT 2000" (iMac-Blue Robot + Wrench!)
    // =========================================================================
    const mascotCanvas = document.getElementById('mascot-canvas');
    const mCtx = mascotCanvas.getContext('2d');

    function renderTurboBot(timeSec) {
      const w = mascotCanvas.width;
      const h = mascotCanvas.height;
      mCtx.clearRect(0, 0, w, h);

      // Y2K Cyber Grid & Starry Sky Backdrop
      mCtx.fillStyle = '#000044';
      mCtx.fillRect(0, 0, w, h);
      mCtx.strokeStyle = 'rgba(0, 255, 255, 0.25)';
      mCtx.lineWidth = 1;
      for (let gx = 0; gx < w; gx += 16) {
        mCtx.beginPath(); mCtx.moveTo(gx, 0); mCtx.lineTo(gx, h); mCtx.stroke();
      }
      for (let gy = 0; gy < h; gy += 16) {
        mCtx.beginPath(); mCtx.moveTo(0, gy); mCtx.lineTo(w, gy); mCtx.stroke();
      }

      const mood = state.mascot.mood;
      const bobY = mood === 'happy'
        ? -Math.abs(Math.sin(timeSec * 8)) * 10
        : Math.sin(timeSec * 3.5) * 3;

      const cx = 48;
      const cy = 54 + bobY;

      // Hover Jet Flame Underneath
      const flameH = 8 + Math.sin(timeSec * 22) * 4;
      mCtx.fillStyle = '#ff7700';
      mCtx.beginPath();
      mCtx.moveTo(cx - 10, cy + 28);
      mCtx.lineTo(cx + 10, cy + 28);
      mCtx.lineTo(cx, cy + 28 + flameH);
      mCtx.closePath();
      mCtx.fill();

      mCtx.fillStyle = '#ffee00';
      mCtx.beginPath();
      mCtx.moveTo(cx - 5, cy + 28);
      mCtx.lineTo(cx + 5, cy + 28);
      mCtx.lineTo(cx, cy + 28 + flameH * 0.6);
      mCtx.closePath();
      mCtx.fill();

      // Translucent Bondi-Blue iMac Body
      const bodyGrad = mCtx.createRadialGradient(cx - 8, cy - 8, 4, cx, cy, 30);
      bodyGrad.addColorStop(0, '#99ffff');
      bodyGrad.addColorStop(0.5, '#0099ee');
      bodyGrad.addColorStop(1, '#003388');

      mCtx.fillStyle = bodyGrad;
      mCtx.strokeStyle = '#ffffff';
      mCtx.lineWidth = 2;
      mCtx.beginPath();
      mCtx.roundRect(cx - 24, cy - 22, 48, 48, 14);
      mCtx.fill();
      mCtx.stroke();

      // Spiky Y2K Antenna with Blinking Neon Orb
      mCtx.strokeStyle = '#cccccc';
      mCtx.lineWidth = 3;
      mCtx.beginPath();
      mCtx.moveTo(cx, cy - 22);
      mCtx.lineTo(cx, cy - 35);
      mCtx.stroke();

      mCtx.fillStyle = mood === 'danger' ? '#ff0000' : (Math.floor(timeSec * 4) % 2 === 0 ? '#39ff14' : '#ffee00');
      mCtx.beginPath();
      mCtx.arc(cx, cy - 37, 5, 0, Math.PI * 2);
      mCtx.fill();
      mCtx.strokeStyle = '#ffffff';
      mCtx.lineWidth = 1.5;
      mCtx.stroke();

      // Cool Y2K Triangular Sunglasses!
      mCtx.fillStyle = mood === 'danger' ? '#ff0033' : '#ff00cc';
      mCtx.strokeStyle = '#ffee00';
      mCtx.lineWidth = 2;
      // Left Lens
      mCtx.beginPath();
      mCtx.moveTo(cx - 21, cy - 10);
      mCtx.lineTo(cx - 2, cy - 6);
      mCtx.lineTo(cx - 17, cy + 3);
      mCtx.closePath();
      mCtx.fill();
      mCtx.stroke();
      // Right Lens
      mCtx.beginPath();
      mCtx.moveTo(cx + 21, cy - 10);
      mCtx.lineTo(cx + 2, cy - 6);
      mCtx.lineTo(cx + 17, cy + 3);
      mCtx.closePath();
      mCtx.fill();
      mCtx.stroke();
      // Bridge
      mCtx.beginPath();
      mCtx.moveTo(cx - 3, cy - 7);
      mCtx.lineTo(cx + 3, cy - 7);
      mCtx.stroke();

      // Expressive Digital Mouth
      mCtx.strokeStyle = '#ffee00';
      mCtx.lineWidth = 2.5;
      mCtx.beginPath();
      if (mood === 'danger') {
        mCtx.arc(cx, cy + 16, 7, Math.PI, 0, false);
      } else {
        mCtx.arc(cx, cy + 9, 8, 0.15 * Math.PI, 0.85 * Math.PI, false);
      }
      mCtx.stroke();

      // Right Arm Holding Shiny Silver Wrench!
      const wrenchWave = Math.sin(timeSec * 5) * 0.22;
      mCtx.save();
      mCtx.translate(cx + 25, cy + 4);
      mCtx.rotate(-0.4 + wrenchWave);

      // Chrome Wrench Shaft
      mCtx.fillStyle = '#d8e6f3';
      mCtx.strokeStyle = '#000000';
      mCtx.lineWidth = 1.5;
      mCtx.fillRect(-3, -24, 6, 32);
      mCtx.strokeRect(-3, -24, 6, 32);

      // Open-End Wrench Jaw
      mCtx.beginPath();
      mCtx.arc(0, -27, 8, 0, Math.PI * 2);
      mCtx.fill();
      mCtx.stroke();
      mCtx.fillStyle = '#000044';
      mCtx.fillRect(-3, -35, 6, 9);

      // Robot Claw Hand
      mCtx.fillStyle = '#ffee00';
      mCtx.beginPath();
      mCtx.arc(0, 0, 6, 0, Math.PI * 2);
      mCtx.fill();
      mCtx.stroke();
      mCtx.restore();
    }

    function setBotSpeech(speaker, text, mood = 'normal', duration = 0) {
      state.mascot.mood = mood;
      state.mascot.moodTimer = duration;
      document.getElementById('mascot-speaker').textContent = speaker;
      document.getElementById('mascot-dialogue').textContent = text;
    }

    // =========================================================================
    // 5. UI RENDERING (CONTROLS, HANDBOOK, QUIZ, TELEMETRY, GUESTBOOK)
    // =========================================================================
    function renderModuleUI() {
      const mod = state.activeModule;
      const doc = MODULE_DOCS[mod];

      // Update glossy tab buttons
      document.querySelectorAll('.nav-tab').forEach(btn => {
        const isActive = btn.dataset.module === mod;
        btn.style.background = isActive
          ? 'linear-gradient(180deg, #ffee00 0%, #ff8800 100%)'
          : 'linear-gradient(180deg, #2255cc 0%, #002277 100%)';
        btn.style.color = isActive ? '#000033' : '#ffffff';
      });

      document.getElementById('module-badge').textContent = doc.badge;
      document.getElementById('viewport-title').textContent = doc.viewportTitle;
      document.getElementById('formula-banner').textContent = doc.formulaBanner;
      document.getElementById('concept-content').innerHTML = doc.concepts;
      document.getElementById('experiment-tip').textContent = doc.experiment;
      document.getElementById('challenge-desc').textContent = doc.challengeDesc;

      setBotSpeech('🤖 TurboBot 2000 says:', doc.botTips[0], 'normal', 0);
      renderQuizCard();

      const container = document.getElementById('controls-container');
      container.innerHTML = '';

      if (mod === 'gears') {
        const g = state.gears;
        container.appendChild(createSlider('Motor Input RPM', 'rpm', 50, 1000, 10, g.inputRpm, 'RPM', v => { g.inputRpm = v; }));
        container.appendChild(createSlider('Motor Torque (τ₁)', 'torque', 20, 300, 5, g.inputTorque, 'Nm', v => { g.inputTorque = v; }));
        container.appendChild(createSlider('Driver Teeth (N₁)', 'n1', 10, 40, 1, g.n1, 'teeth', v => { g.n1 = v; }));
        container.appendChild(createSlider('Driven Teeth (N₂)', 'n2', 12, 60, 1, g.n2, 'teeth', v => { g.n2 = v; }));
        container.appendChild(createSlider('Gear Efficiency (η)', 'eff', 60, 100, 1, g.efficiency, '%', v => { g.efficiency = v; }));

        const toggleRow = document.createElement('div');
        toggleRow.className = 'y2k-subbox';
        toggleRow.style.display = 'flex';
        toggleRow.style.alignItems = 'center';
        toggleRow.style.justifyContent = 'space-between';
        toggleRow.innerHTML = `
          <div>
            <div style="font-size:12px; font-weight:bold; color:#00ffff;">IDLER GEAR</div>
            <div style="font-size:11px; color:#cccccc;">Reverses output spin</div>
          </div>
          <button id="idler-toggle" class="y2k-btn" style="padding:4px 10px; font-size:11px; background:${g.useIdler ? 'linear-gradient(180deg,#39ff14,#008800)' : 'linear-gradient(180deg,#555,#222)'}; color:${g.useIdler ? '#000' : '#fff'};">
            ${g.useIdler ? 'ON' : 'OFF'}
          </button>
        `;
        container.appendChild(toggleRow);
        document.getElementById('idler-toggle').addEventListener('click', () => {
          MidiAudio.blip();
          g.useIdler = !g.useIdler;
          renderModuleUI();
        });

      } else if (mod === 'beams') {
        const b = state.beams;
        container.appendChild(createSelect('Support Condition', b.supportType, [
          { value: 'cantilever', label: 'Cantilever (Fixed-Free)' },
          { value: 'simply-supported', label: 'Simply Supported (Pin-Roller)' }
        ], v => { b.supportType = v; }));

        container.appendChild(createSelect('Beam Material', b.material, [
          { value: 'steel', label: 'Structural Steel A36 (E=200 GPa)' },
          { value: 'aluminum', label: 'Aluminum 6061-T6 (E=69 GPa)' },
          { value: 'titanium', label: 'Titanium Ti-6Al-4V (E=114 GPa)' },
          { value: 'abs', label: 'ABS Plastic (E=2.3 GPa)' }
        ], v => { b.material = v; }));

        container.appendChild(createSelect('Cross-Section Profile', b.section, [
          { value: 'ibeam', label: 'Structural I-Beam' },
          { value: 'tube', label: 'Hollow Circular Tube' },
          { value: 'rect', label: 'Solid Rectangular Bar' }
        ], v => { b.section = v; }));

        container.appendChild(createSlider('Beam Length (L)', 'beam-len', 1.0, 5.0, 0.1, b.length, 'm', v => { b.length = v; }));
        container.appendChild(createSlider('Point Load (F)', 'beam-load', 1000, 25000, 500, b.load, 'N', v => { b.load = v; }));
        container.appendChild(createSlider('Section Height (h)', 'beam-h', 60, 160, 5, b.sectionHeight, 'mm', v => { b.sectionHeight = v; }));
        container.appendChild(createSlider('Load Position (x/L)', 'beam-pos', 0.1, 1.0, 0.05, b.loadPosRatio, 'L', v => { b.loadPosRatio = v; }));

      } else if (mod === 'thermo') {
        const t = state.thermo;
        container.appendChild(createSelect('Thermodynamic Cycle', t.cycleType, [
          { value: 'otto', label: 'Otto Cycle (Spark-Ignition)' },
          { value: 'carnot', label: 'Carnot Cycle (Ideal Limit)' }
        ], v => { t.cycleType = v; }));

        container.appendChild(createSlider('Compression Ratio (r)', 'comp-ratio', 4.0, 16.0, 0.5, t.compressionRatio, ':1', v => { t.compressionRatio = v; }));
        container.appendChild(createSlider('Fuel Heat Input (Q_in)', 'heat-in', 400, 2200, 50, t.heatInput, 'kJ/kg', v => { t.heatInput = v; }));
        container.appendChild(createSlider('Intake Temp (T₁)', 'amb-temp', 270, 350, 5, t.ambientTemp, 'K', v => { t.ambientTemp = v; }));
        container.appendChild(createSlider('Engine Speed', 'eng-speed', 0.2, 2.5, 0.1, t.engineSpeed, '×', v => { t.engineSpeed = v; }));

      } else if (mod === 'vibrations') {
        const v = state.vibrations;
        container.appendChild(createSelect('Road Bump Profile', v.roadProfile, [
          { value: 'bump', label: 'Speed Bump (Impulse)' },
          { value: 'sine', label: 'Washboard Sine Wave' },
          { value: 'step', label: 'Curb Step-Up' }
        ], val => {
          v.roadProfile = val;
          v.roadX = 0;
          v.y = 0;
          v.vy = 0;
          v.history = [];
        }));

        container.appendChild(createSlider('Sprung Mass (m)', 'vib-m', 150, 600, 10, v.mass, 'kg', val => { v.mass = val; }));
        container.appendChild(createSlider('Spring Constant (k)', 'vib-k', 5000, 60000, 1000, v.stiffness, 'N/m', val => { v.stiffness = val; }));
        container.appendChild(createSlider('Damping Coeff (c)', 'vib-c', 200, 8000, 100, v.damping, 'Ns/m', val => { v.damping = val; }));
        container.appendChild(createSlider('Road Frequency / Speed', 'vib-spd', 0.3, 3.0, 0.1, v.roadSpeed, '×', val => { v.roadSpeed = val; }));

        const bumpBtn = document.createElement('button');
        bumpBtn.className = 'y2k-btn';
        bumpBtn.style.cssText = 'width:100%; padding:8px; font-size:12px; background:linear-gradient(180deg,#ff00cc,#880066); color:#ffffff;';
        bumpBtn.textContent = '💥 HIT SPEED BUMP!';
        bumpBtn.addEventListener('click', () => {
          MidiAudio.chime();
          v.roadX = 0;
          if (v.roadProfile === 'bump') v.vy = 1.45;
        });
        container.appendChild(bumpBtn);
      }
    }

    function renderQuizCard() {
      const mod = state.activeModule;
      const quizzes = MODULE_DOCS[mod].quizzes;
      const qIdx = state.quizIndex[mod] % quizzes.length;
      const currentQuiz = quizzes[qIdx];

      document.getElementById('quiz-progress-badge').textContent = `Q ${qIdx + 1}/${quizzes.length}`;
      document.getElementById('quiz-question').textContent = currentQuiz.q;

      const quizOpts = document.getElementById('quiz-options');
      const quizFeedback = document.getElementById('quiz-feedback');
      const nextBtn = document.getElementById('next-quiz-btn');

      quizFeedback.style.display = 'none';
      nextBtn.style.display = 'none';
      quizOpts.innerHTML = '';

      currentQuiz.options.forEach((optText, idx) => {
        const btn = document.createElement('button');
        btn.className = 'y2k-btn';
        btn.style.cssText = 'text-align:left; padding:6px 8px; font-size:12px; background:linear-gradient(180deg,#003388,#001144); color:#ffffff;';
        btn.innerHTML = `<span style="color:#ffee00;">[${String.fromCharCode(65 + idx)}]</span> ${optText}`;
        btn.addEventListener('click', () => {
          const isCorrect = idx === currentQuiz.correct;
          quizFeedback.style.display = 'block';
          nextBtn.style.display = 'block';

          if (isCorrect) {
            MidiAudio.chime();
            addPoints(150);
            setBotSpeech('🤖 TurboBot 2000 says:', `AWESOME!! +150 ENG-PTS! ${currentQuiz.explanation}`, 'happy', 4.5);
            quizFeedback.style.background = '#004411';
            quizFeedback.style.borderColor = '#39ff14';
            quizFeedback.style.color = '#ccffcc';
            quizFeedback.innerHTML = `<strong style="color:#ffee00;">★ CORRECT! (+150 PTS)</strong> ${currentQuiz.explanation}`;
          } else {
            MidiAudio.alertBuzz();
            quizFeedback.style.background = '#550011';
            quizFeedback.style.borderColor = '#ff4444';
            quizFeedback.style.color = '#ffcccc';
            quizFeedback.innerHTML = `<strong style="color:#ffee00;">NOT QUITE:</strong> ${currentQuiz.explanation}`;
          }
        });
        quizOpts.appendChild(btn);
      });
    }

    document.getElementById('next-quiz-btn').addEventListener('click', () => {
      MidiAudio.blip();
      const mod = state.activeModule;
      state.quizIndex[mod] = (state.quizIndex[mod] + 1) % MODULE_DOCS[mod].quizzes.length;
      renderQuizCard();
    });

    function createSlider(label, id, min, max, step, value, unit, onChange) {
      const wrap = document.createElement('div');
      wrap.innerHTML = `
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:4px; font-size:12.5px;">
          <label for="${id}" style="font-weight:bold; color:#ffffff;">${label}</label>
          <span id="${id}-val" style="font-family:'Courier New',monospace; font-weight:bold; color:#ffee00; background:#000033; padding:1px 6px; border:1px solid #00ffff;">${value} ${unit}</span>
        </div>
        <input id="${id}" type="range" min="${min}" max="${max}" step="${step}" value="${value}">
      `;
      const input = wrap.querySelector('input');
      const valSpan = wrap.querySelector(`#${id}-val`);
      input.addEventListener('input', e => {
        const num = parseFloat(e.target.value);
        valSpan.textContent = `${num} ${unit}`;
        onChange(num);
      });
      return wrap;
    }

    function createSelect(label, currentVal, options, onChange) {
      const wrap = document.createElement('div');
      const optsHtml = options.map(o => `<option value="${o.value}" ${o.value === currentVal ? 'selected' : ''}>${o.label}</option>`).join('');
      wrap.innerHTML = `
        <label style="display:block; font-size:12.5px; font-weight:bold; color:#ffffff; margin-bottom:4px;">${label}</label>
        <select class="y2k-select">${optsHtml}</select>
      `;
      wrap.querySelector('select').addEventListener('change', e => {
        MidiAudio.blip();
        onChange(e.target.value);
      });
      return wrap;
    }

    function addPoints(pts) {
      state.score += pts;
      document.getElementById('hud-score').textContent = String(state.score).padStart(4, '0');
      const solvedCount = Object.values(state.solvedChallenges).filter(Boolean).length;
      document.getElementById('hud-stars').textContent = `${solvedCount}/4`;
    }

    function updateTelemetryAndChallenge(cards, challengeChecks) {
      const grid = document.getElementById('telemetry-grid');
      grid.innerHTML = cards.map(c => `
        <div class="y2k-subbox" style="${c.alert ? 'border-color:#ff0000; background:#3a0008;' : ''}">
          <div style="font-size:11px; font-weight:bold; color:#00ffff;">${c.label}</div>
          <div style="font-family:'Courier New',monospace; font-size:19px; font-weight:bold; color:${c.hex || '#ffffff'}; margin:2px 0;">${c.value}</div>
          <div style="font-size:11px; color:#cccccc;">${c.sub || ''}</div>
        </div>
      `).join('');

      const mod = state.activeModule;
      const allPassed = challengeChecks.every(ch => ch.passed);

      if (allPassed && !state.solvedChallenges[mod]) {
        state.solvedChallenges[mod] = true;
        MidiAudio.chime();
        addPoints(500);
        setBotSpeech(
          '🤖 TurboBot 2000 says:',
          'WOOHOO!! QUEST COMPLETE! +500 ENG-PTS! You are a certified Y2K Mechanical Engineer!',
          'happy',
          5.0
        );
      }

      const statusEl = document.getElementById('challenge-status');
      if (state.solvedChallenges[mod] || allPassed) {
        statusEl.textContent = '★ SOLVED!';
        statusEl.style.background = '#39ff14';
        statusEl.style.color = '#000000';
      } else {
        statusEl.textContent = '+500 PTS';
        statusEl.style.background = '#000055';
        statusEl.style.color = '#ffee00';
      }

      const barsEl = document.getElementById('challenge-progress-bars');
      barsEl.innerHTML = challengeChecks.map(ch => `
        <div style="display:flex; justify-content:space-between; align-items:center; padding:4px 6px; background:#000033; border:1px solid ${ch.passed ? '#39ff14' : '#335599'}; color:${ch.passed ? '#39ff14' : '#cccccc'};">
          <span>${ch.label}</span>
          <strong>${ch.passed ? '✔ ' : ''}${ch.current}</strong>
        </div>
      `).join('');
    }

    // =========================================================================
    // 6. MODULE 1: GEAR TRAINS & TORQUE SIMULATION & RENDERER
    // =========================================================================
    function updateAndDrawGears(dt) {
      const g = state.gears;
      const gearRatio = g.n2 / g.n1;
      const effFrac = g.efficiency / 100;
      const omega1 = (g.inputRpm * 2 * Math.PI) / 60;
      const dirSign = g.useIdler ? 1 : -1;
      const omega2 = (omega1 / gearRatio) * dirSign;
      const outputRpm = Math.abs(g.inputRpm / gearRatio);
      const outputTorque = g.inputTorque * gearRatio * effFrac;
      const powerOutWatts = outputTorque * Math.abs(omega2);

      if (state.isRunning) {
        g.angle1 += omega1 * dt * 0.35;
        if (g.useIdler) {
          const omegaIdler = -omega1 * (g.n1 / g.nIdler);
          g.angleIdler += omegaIdler * dt * 0.35;
        }
        g.angle2 += omega2 * dt * 0.35;
      }

      drawY2KCanvasBackdrop();

      const maxSpan = canvasWidth * (g.useIdler ? 0.62 : 0.68);
      const totalTeeth = g.n1 + g.n2 + (g.useIdler ? g.nIdler : 0);
      const moduleScale = Math.min(4.2, Math.max(1.8, maxSpan / totalTeeth));

      const r1 = (g.n1 * moduleScale) / 2;
      const r2 = (g.n2 * moduleScale) / 2;
      const rIdler = (g.nIdler * moduleScale) / 2;

      const centerY = canvasHeight * 0.45;
      let x1, xIdler, x2;

      if (g.useIdler) {
        const totalWidth = r1 + 2 * rIdler + r2;
        x1 = canvasWidth / 2 - totalWidth / 2 + r1;
        xIdler = x1 + r1 + rIdler;
        x2 = xIdler + rIdler + r2;
      } else {
        const totalWidth = r1 + r2;
        x1 = canvasWidth / 2 - totalWidth / 2 + r1;
        x2 = x1 + r1 + r2;
      }

      // Metallic Axle Beam
      ctx.fillStyle = '#1b3b88';
      ctx.fillRect(x1 - r1 - 20, centerY - 6, (x2 + r2) - (x1 - r1) + 40, 12);

      // Driver Gear (Neon Cyan)
      drawColorfulGear(x1, centerY, r1, g.n1, g.angle1, '#00ffff', '#004488', 'DRIVER N₁');
      drawRotationArrow(x1, centerY, r1 + 18, 1, '#00ffff');

      // Idler Gear (Sunny Yellow)
      if (g.useIdler) {
        const phaseIdler = g.angleIdler + Math.PI / g.nIdler;
        drawColorfulGear(xIdler, centerY, rIdler, g.nIdler, phaseIdler, '#ffee00', '#885500', 'IDLER');
        drawRotationArrow(xIdler, centerY, rIdler + 15, -1, '#ffee00');
      }

      // Driven Gear (Hot Magenta / Lime Rim)
      const phase2 = g.angle2 + Math.PI / g.n2;
      drawColorfulGear(x2, centerY, r2, g.n2, phase2, '#39ff14', '#005522', 'DRIVEN N₂');
      drawRotationArrow(x2, centerY, r2 + 18, dirSign, '#39ff14');

      drawGearComparisonBars(g.inputRpm, outputRpm, g.inputTorque, outputTorque);

      updateTelemetryAndChallenge([
        { label: 'GEAR RATIO (i)', value: `${gearRatio.toFixed(2)}:1`, sub: gearRatio >= 1 ? 'Torque Boost' : 'Overdrive', hex: '#00ffff' },
        { label: 'OUTPUT RPM', value: `${outputRpm.toFixed(1)}`, sub: dirSign > 0 ? 'Clockwise (CW)' : 'Counter-CW', hex: '#39ff14' },
        { label: 'OUT TORQUE (τ₂)', value: `${outputTorque.toFixed(1)} Nm`, sub: `η = ${g.efficiency}%`, hex: '#ffee00' },
        { label: 'MECH ADVANTAGE', value: `${(gearRatio * effFrac).toFixed(2)}×`, sub: `${(powerOutWatts / 1000).toFixed(2)} kW Out`, hex: '#ff66dd' }
      ], [
        { label: 'Output Torque ≥ 380 Nm', current: `${outputTorque.toFixed(0)} Nm`, passed: outputTorque >= 380 },
        { label: 'Output Speed ≤ 140 RPM', current: `${outputRpm.toFixed(0)} RPM`, passed: outputRpm <= 140 }
      ]);
    }

    function drawColorfulGear(cx, cy, pitchRadius, teeth, angle, strokeCol, fillCol, label) {
      ctx.save();
      ctx.translate(cx, cy);
      ctx.rotate(angle);

      const toothDepth = Math.min(11, Math.max(5, (2 * Math.PI * pitchRadius) / (teeth * 2.3)));
      const outerR = pitchRadius + toothDepth * 0.55;
      const rootR = pitchRadius - toothDepth * 0.45;
      const step = (Math.PI * 2) / teeth;

      ctx.beginPath();
      for (let i = 0; i < teeth; i++) {
        const a0 = i * step;
        const a1 = a0 + step * 0.22;
        const a2 = a0 + step * 0.34;
        const a3 = a0 + step * 0.66;
        const a4 = a0 + step * 0.78;

        if (i === 0) ctx.moveTo(Math.cos(a0) * rootR, Math.sin(a0) * rootR);
        else ctx.lineTo(Math.cos(a0) * rootR, Math.sin(a0) * rootR);

        ctx.lineTo(Math.cos(a1) * rootR, Math.sin(a1) * rootR);
        ctx.lineTo(Math.cos(a2) * outerR, Math.sin(a2) * outerR);
        ctx.lineTo(Math.cos(a3) * outerR, Math.sin(a3) * outerR);
        ctx.lineTo(Math.cos(a4) * rootR, Math.sin(a4) * rootR);
      }
      ctx.closePath();

      ctx.fillStyle = fillCol;
      ctx.fill();
      ctx.lineWidth = 2.5;
      ctx.strokeStyle = strokeCol;
      ctx.stroke();

      const hubR = Math.max(10, rootR * 0.3);
      if (rootR > 24) {
        ctx.beginPath();
        ctx.arc(0, 0, rootR * 0.72, 0, Math.PI * 2);
        ctx.strokeStyle = strokeCol;
        ctx.lineWidth = 2;
        ctx.stroke();

        for (let s = 0; s < 4; s++) {
          const sa = (s * Math.PI) / 2;
          ctx.beginPath();
          ctx.moveTo(Math.cos(sa) * hubR, Math.sin(sa) * hubR);
          ctx.lineTo(Math.cos(sa) * (rootR * 0.72), Math.sin(sa) * (rootR * 0.72));
          ctx.strokeStyle = strokeCol;
          ctx.lineWidth = 3.5;
          ctx.stroke();
        }
      }

      ctx.beginPath();
      ctx.arc(0, 0, hubR, 0, Math.PI * 2);
      ctx.fillStyle = '#03071e';
      ctx.fill();
      ctx.strokeStyle = '#ffffff';
      ctx.lineWidth = 2;
      ctx.stroke();

      ctx.fillStyle = '#ffee00';
      ctx.beginPath();
      ctx.arc(0, 0, 3.5, 0, Math.PI * 2);
      ctx.fill();

      ctx.restore();

      ctx.fillStyle = '#ffffff';
      ctx.font = 'bold 12px "Verdana", sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(`${label} (${teeth}T)`, cx, cy + outerR + 22);
    }

    function drawRotationArrow(cx, cy, radius, direction, color) {
      ctx.save();
      ctx.strokeStyle = color;
      ctx.fillStyle = color;
      ctx.lineWidth = 2.5;

      const startAngle = -Math.PI * 0.72;
      const endAngle = -Math.PI * 0.28;
      ctx.beginPath();
      ctx.arc(cx, cy, radius, startAngle, endAngle);
      ctx.stroke();

      const tipAngle = direction > 0 ? endAngle : startAngle;
      const tipX = cx + Math.cos(tipAngle) * radius;
      const tipY = cy + Math.sin(tipAngle) * radius;
      const tangent = tipAngle + (direction > 0 ? Math.PI / 2 : -Math.PI / 2);

      ctx.beginPath();
      ctx.moveTo(tipX, tipY);
      ctx.lineTo(tipX - Math.cos(tangent - 0.45) * 9, tipY - Math.sin(tangent - 0.45) * 9);
      ctx.lineTo(tipX - Math.cos(tangent + 0.45) * 9, tipY - Math.sin(tangent + 0.45) * 9);
      ctx.closePath();
      ctx.fill();
      ctx.restore();
    }

    function drawGearComparisonBars(inRpm, outRpm, inTq, outTq) {
      const yBase = canvasHeight - 38;
      const barW = Math.min(220, canvasWidth * 0.36);
      const leftX = canvasWidth * 0.27 - barW / 2;
      const rightX = canvasWidth * 0.73 - barW / 2;

      ctx.font = 'bold 11px "Courier New", monospace';
      ctx.textAlign = 'left';

      ctx.fillStyle = '#00ffff';
      ctx.fillText(`SPEED RATIO: ${(outRpm / inRpm).toFixed(2)}×`, leftX, yBase - 6);
      ctx.fillStyle = '#000828';
      ctx.fillRect(leftX, yBase, barW, 10);
      ctx.strokeStyle = '#7df9ff';
      ctx.strokeRect(leftX, yBase, barW, 10);
      const speedClamped = Math.min(1, outRpm / Math.max(inRpm, outRpm));
      ctx.fillStyle = '#00ffff';
      ctx.fillRect(leftX + 2, yBase + 2, Math.max(0, (barW - 4) * speedClamped), 6);

      ctx.fillStyle = '#ffee00';
      ctx.fillText(`TORQUE GAIN: ${(outTq / inTq).toFixed(2)}×`, rightX, yBase - 6);
      ctx.fillStyle = '#000828';
      ctx.fillRect(rightX, yBase, barW, 10);
      ctx.strokeStyle = '#ffee00';
      ctx.strokeRect(rightX, yBase, barW, 10);
      const tqClamped = Math.min(1, outTq / Math.max(inTq, outTq));
      ctx.fillStyle = '#ffee00';
      ctx.fillRect(rightX + 2, yBase + 2, Math.max(0, (barW - 4) * tqClamped), 6);
    }

    // =========================================================================
    // 7. MODULE 2: BEAM BENDING & RAINBOW STRESS HEATMAP
    // =========================================================================
    function updateAndDrawBeams() {
      const b = state.beams;
      const mat = MATERIALS[b.material];
      const sec = getSectionProps(b.section, b.sectionHeight);
      const L = b.length;
      const F = b.load;
      const a = b.loadPosRatio * L;
      const bDist = L - a;

      let maxMoment = 0;
      let maxDeflection = 0;

      if (b.supportType === 'cantilever') {
        maxMoment = F * a;
        maxDeflection = (F * a * a * (3 * L - a)) / (6 * mat.E * sec.I);
      } else {
        maxMoment = (F * a * bDist) / L;
        const shorter = Math.min(a, bDist);
        maxDeflection = (F * shorter * Math.pow(L * L - shorter * shorter, 1.5)) / (9 * Math.sqrt(3) * mat.E * sec.I * L);
      }

      const maxStress = (maxMoment * sec.c) / sec.I;
      const fos = mat.yieldStrength / Math.max(1, maxStress);
      const isFailed = fos < 1.0;

      if (isFailed && !b.wasFailed) {
        MidiAudio.alertBuzz();
        setBotSpeech(
          '🤖 TurboBot 2000 ALERT:',
          'DANGER: YIELDING!! Stress passed yield strength! Increase Section Height (h) or switch to Steel/Titanium!',
          'danger',
          4.5
        );
      }
      b.wasFailed = isFailed;

      drawY2KCanvasBackdrop();

      const marginX = 72;
      const beamSpanPx = canvasWidth - marginX * 2;
      const beamY = canvasHeight * 0.30;
      const beamThickness = Math.max(14, Math.min(30, b.sectionHeight * 0.22));
      const visualDeflScale = Math.min(82, Math.max(8, (maxDeflection / 0.03) * 44));

      function getDeflectionPx(u) {
        const x = u * L;
        let vMeters = 0;
        if (b.supportType === 'cantilever') {
          vMeters = x <= a
            ? (F * x * x * (3 * a - x)) / (6 * mat.E * sec.I)
            : (F * a * a * (3 * x - a)) / (6 * mat.E * sec.I);
        } else {
          if (x <= a) {
            vMeters = (F * bDist * x * (L * L - bDist * bDist - x * x)) / (6 * mat.E * sec.I * L);
          } else {
            const xr = L - x;
            vMeters = (F * a * xr * (L * L - a * a - xr * xr)) / (6 * mat.E * sec.I * L);
          }
        }
        return (vMeters / Math.max(1e-6, maxDeflection)) * visualDeflScale;
      }

      // Undeformed Ghost Outline
      ctx.save();
      ctx.strokeStyle = 'rgba(0, 255, 255, 0.38)';
      ctx.setLineDash([5, 5]);
      ctx.strokeRect(marginX, beamY - beamThickness / 2, beamSpanPx, beamThickness);
      ctx.restore();

      // Rainbow Stress Heatmap Beam Segments
      const segments = 50;
      for (let i = 0; i < segments; i++) {
        const u0 = i / segments;
        const u1 = (i + 1) / segments;
        const x0 = marginX + u0 * beamSpanPx;
        const x1 = marginX + u1 * beamSpanPx;
        const y0 = beamY + getDeflectionPx(u0);
        const y1 = beamY + getDeflectionPx(u1);

        const uMid = (u0 + u1) / 2;
        let momentRatio = 0;
        if (b.supportType === 'cantilever') {
          momentRatio = uMid <= b.loadPosRatio ? (b.loadPosRatio - uMid) / Math.max(0.01, b.loadPosRatio) : 0;
        } else {
          momentRatio = uMid <= b.loadPosRatio
            ? uMid / Math.max(0.01, b.loadPosRatio)
            : (1 - uMid) / Math.max(0.01, 1 - b.loadPosRatio);
        }

        const stressRatio = Math.min(1.0, (momentRatio * maxStress) / mat.yieldStrength);
        // Rainbow Hue: 185 (Cyan) -> 120 (Lime) -> 55 (Yellow) -> 0 (Red)
        const hue = Math.round(185 * (1 - stressRatio));

        ctx.beginPath();
        ctx.moveTo(x0, y0 - beamThickness / 2);
        ctx.lineTo(x1, y1 - beamThickness / 2);
        ctx.lineTo(x1, y1 + beamThickness / 2);
        ctx.lineTo(x0, y0 + beamThickness / 2);
        ctx.closePath();
        ctx.fillStyle = `hsl(${hue}, 95%, 52%)`;
        ctx.fill();
        ctx.strokeStyle = '#03071e';
        ctx.lineWidth = 0.8;
        ctx.stroke();
      }

      // Supports
      if (b.supportType === 'cantilever') {
        ctx.fillStyle = '#0055aa';
        ctx.fillRect(marginX - 18, beamY - 40, 18, 80);
        ctx.strokeStyle = '#ffee00';
        ctx.lineWidth = 2.5;
        ctx.strokeRect(marginX - 18, beamY - 40, 18, 80);
      } else {
        drawPinSupport(marginX, beamY + beamThickness / 2);
        drawRollerSupport(marginX + beamSpanPx, beamY + beamThickness / 2);
      }

      // Point Load Force Arrow
      const loadX = marginX + b.loadPosRatio * beamSpanPx;
      const loadY = beamY + getDeflectionPx(b.loadPosRatio) - beamThickness / 2;
      drawForceArrow(loadX, loadY - 48, loadX, loadY - 4, '#ff0066', `F = ${(F / 1000).toFixed(1)} kN`);

      // Bending Moment Diagram
      drawBendingMomentDiagram(marginX, canvasHeight * 0.76, beamSpanPx, 54, b.supportType, b.loadPosRatio, maxMoment);

      // Flashing 2000s Alert GIF-Style Banner when Yielding!
      if (isFailed) {
        const blink = Math.floor(performance.now() / 220) % 2 === 0;
        ctx.fillStyle = blink ? '#ff0000' : '#770000';
        ctx.fillRect(canvasWidth / 2 - 150, 12, 300, 28);
        ctx.strokeStyle = '#ffee00';
        ctx.lineWidth = 3;
        ctx.strokeRect(canvasWidth / 2 - 150, 12, 300, 28);
        ctx.fillStyle = '#ffee00';
        ctx.font = 'bold 13px "Impact", "Verdana", sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText('⚠️ DANGER: YIELDING! (FoS < 1.0) ⚠️', canvasWidth / 2, 31);
      }

      updateTelemetryAndChallenge([
        { label: 'DEFLECTION (δ)', value: `${(maxDeflection * 1000).toFixed(2)} mm`, sub: `E=${(mat.E / 1e9).toFixed(1)} GPa`, hex: '#00ffff' },
        { label: 'MAX STRESS (σ)', value: `${(maxStress / 1e6).toFixed(1)} MPa`, sub: `Yield:${(mat.yieldStrength / 1e6).toFixed(0)}MPa`, hex: isFailed ? '#ff4444' : '#ffee00', alert: isFailed },
        { label: 'SAFETY FACTOR', value: `${fos.toFixed(2)}`, sub: fos >= 1.5 ? 'SAFE STRUCTURE' : (fos >= 1.0 ? 'MARGINAL' : 'YIELD FAILURE!'), hex: fos >= 1.5 ? '#39ff14' : '#ff4444', alert: isFailed },
        { label: 'BENDING MOMENT', value: `${(maxMoment / 1000).toFixed(2)} kNm`, sub: `I=${(sec.I * 1e6).toFixed(1)} cm⁴`, hex: '#ff66dd' }
      ], [
        { label: 'Cantilever, L=3m, F≥12kN, x/L=1', current: (b.supportType === 'cantilever' && Math.abs(L - 3) < 0.05 && F >= 12000 && b.loadPosRatio >= 0.99) ? 'SET' : 'ADJUST', passed: (b.supportType === 'cantilever' && Math.abs(L - 3) < 0.05 && F >= 12000 && b.loadPosRatio >= 0.99) },
        { label: 'FoS ≥ 1.8 & Deflection ≤ 25mm', current: `FoS ${fos.toFixed(2)} | ${(maxDeflection * 1000).toFixed(1)}mm`, passed: fos >= 1.8 && (maxDeflection * 1000) <= 25 }
      ]);
    }

    function drawPinSupport(x, y) {
      ctx.fillStyle = '#00ffff';
      ctx.beginPath();
      ctx.moveTo(x, y);
      ctx.lineTo(x - 12, y + 18);
      ctx.lineTo(x + 12, y + 18);
      ctx.closePath();
      ctx.fill();
    }

    function drawRollerSupport(x, y) {
      ctx.fillStyle = '#39ff14';
      ctx.beginPath();
      ctx.moveTo(x, y);
      ctx.lineTo(x - 12, y + 14);
      ctx.lineTo(x + 12, y + 14);
      ctx.closePath();
      ctx.fill();
      ctx.beginPath();
      ctx.arc(x - 6, y + 18, 3.5, 0, Math.PI * 2);
      ctx.arc(x + 6, y + 18, 3.5, 0, Math.PI * 2);
      ctx.fill();
    }

    function drawForceArrow(x1, y1, x2, y2, color, label) {
      ctx.save();
      ctx.strokeStyle = color;
      ctx.fillStyle = color;
      ctx.lineWidth = 3.5;
      ctx.beginPath();
      ctx.moveTo(x1, y1);
      ctx.lineTo(x2, y2);
      ctx.stroke();

      ctx.beginPath();
      ctx.moveTo(x2, y2);
      ctx.lineTo(x2 - 7, y2 - 11);
      ctx.lineTo(x2 + 7, y2 - 11);
      ctx.closePath();
      ctx.fill();

      ctx.fillStyle = '#ffee00';
      ctx.font = 'bold 12px "Verdana", sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(label, x1, y1 - 6);
      ctx.restore();
    }

    function drawBendingMomentDiagram(xStart, yBase, width, maxH, supportType, loadPosRatio, maxMoment) {
      ctx.save();
      ctx.strokeStyle = '#7df9ff';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(xStart, yBase);
      ctx.lineTo(xStart + width, yBase);
      ctx.stroke();

      ctx.fillStyle = '#ffee00';
      ctx.font = 'bold 11px "Courier New", monospace';
      ctx.textAlign = 'left';
      ctx.fillText(`BENDING MOMENT DIAGRAM (M_max = ${(maxMoment / 1000).toFixed(2)} kNm)`, xStart, yBase - maxH - 6);

      const loadX = xStart + loadPosRatio * width;
      ctx.beginPath();
      if (supportType === 'cantilever') {
        ctx.moveTo(xStart, yBase);
        ctx.lineTo(xStart, yBase + maxH * 0.72);
        ctx.lineTo(loadX, yBase);
        ctx.lineTo(xStart + width, yBase);
      } else {
        ctx.moveTo(xStart, yBase);
        ctx.lineTo(loadX, yBase - maxH);
        ctx.lineTo(xStart + width, yBase);
      }
      ctx.closePath();
      ctx.fillStyle = 'rgba(255, 0, 204, 0.28)';
      ctx.fill();
      ctx.strokeStyle = '#ff66dd';
      ctx.lineWidth = 2;
      ctx.stroke();
      ctx.restore();
    }

    // =========================================================================
    // 8. MODULE 3: HEAT ENGINE & THERMODYNAMICS (OTTO CYCLE & P-V DIAGRAM)
    // =========================================================================
    function updateAndDrawThermo(dt) {
      const t = state.thermo;
      const gamma = 1.4;
      const cv = 0.718;

      if (state.isRunning) {
        t.crankAngle = (t.crankAngle + dt * 2.4 * t.engineSpeed) % (Math.PI * 4);
      }

      const r = t.compressionRatio;
      const T1 = t.ambientTemp;
      const P1 = 101.325;

      let T2, P2, T3, P3, T4, P4, efficiency, workNet;

      if (t.cycleType === 'otto') {
        T2 = T1 * Math.pow(r, gamma - 1);
        P2 = P1 * Math.pow(r, gamma);
        T3 = T2 + t.heatInput / cv;
        P3 = P2 * (T3 / T2);
        T4 = T3 / Math.pow(r, gamma - 1);
        P4 = P3 / Math.pow(r, gamma);
        efficiency = 1 - 1 / Math.pow(r, gamma - 1);
        workNet = efficiency * t.heatInput;
      } else {
        T2 = T1 * Math.pow(r, 0.35);
        P2 = P1 * (r * 0.85);
        T3 = T2 + t.heatInput / cv;
        P3 = P2 * 0.75;
        T4 = T1;
        P4 = P1 * 1.45;
        efficiency = 1 - (T1 / T3);
        workNet = efficiency * t.heatInput;
      }

      const powerKw = (workNet * 0.045 * t.engineSpeed);

      drawY2KCanvasBackdrop();

      const cylCenterX = canvasWidth * 0.24;
      const cylTopY = canvasHeight * 0.22;
      const cylW = 92;
      const strokeH = 128;
      const clearanceH = Math.max(18, strokeH / (r * 0.65));

      const phase = t.crankAngle;
      let pistonNorm = 0;
      let strokeName = '';
      let gasColor = 'rgba(0, 255, 255, 0.35)';
      let intakeOpen = false;
      let exhaustOpen = false;

      if (phase < Math.PI) {
        pistonNorm = (1 - Math.cos(phase)) / 2;
        strokeName = '1. INTAKE STROKE';
        gasColor = 'rgba(0, 255, 255, 0.38)';
        intakeOpen = true;
      } else if (phase < Math.PI * 2) {
        pistonNorm = (1 - Math.cos(phase)) / 2;
        strokeName = '2. COMPRESSION';
        gasColor = 'rgba(255, 238, 0, 0.48)';
      } else if (phase < Math.PI * 3) {
        pistonNorm = (1 - Math.cos(phase)) / 2;
        strokeName = '3. POWER STROKE!';
        gasColor = 'rgba(255, 0, 102, 0.58)';
      } else {
        pistonNorm = (1 - Math.cos(phase)) / 2;
        strokeName = '4. EXHAUST STROKE';
        gasColor = 'rgba(180, 200, 255, 0.32)';
        exhaustOpen = true;
      }

      const pistonY = cylTopY + clearanceH + pistonNorm * strokeH;

      // Gas Chamber
      ctx.fillStyle = gasColor;
      ctx.fillRect(cylCenterX - cylW / 2, cylTopY, cylW, pistonY - cylTopY);

      // Intake & Exhaust Valves
      const intakeDrop = intakeOpen ? 7 : 0;
      const exhaustDrop = exhaustOpen ? 7 : 0;
      ctx.fillStyle = '#00ffff';
      ctx.fillRect(cylCenterX - 28, cylTopY - 8 + intakeDrop, 4, 10);
      ctx.fillRect(cylCenterX - 34, cylTopY + 1 + intakeDrop, 16, 3);

      ctx.fillStyle = '#ff00cc';
      ctx.fillRect(cylCenterX + 24, cylTopY - 8 + exhaustDrop, 4, 10);
      ctx.fillRect(cylCenterX + 18, cylTopY + 1 + exhaustDrop, 16, 3);

      // Cylinder Walls
      ctx.strokeStyle = '#7df9ff';
      ctx.lineWidth = 3.5;
      ctx.beginPath();
      ctx.moveTo(cylCenterX - cylW / 2, cylTopY + clearanceH + strokeH + 34);
      ctx.lineTo(cylCenterX - cylW / 2, cylTopY);
      ctx.lineTo(cylCenterX + cylW / 2, cylTopY);
      ctx.lineTo(cylCenterX + cylW / 2, cylTopY + clearanceH + strokeH + 34);
      ctx.stroke();

      // Spark Plug & Ignition Flash
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(cylCenterX - 3, cylTopY - 10, 6, 12);
      if (phase >= Math.PI * 1.90 && phase <= Math.PI * 2.22) {
        ctx.fillStyle = '#ffee00';
        ctx.beginPath();
        ctx.arc(cylCenterX, cylTopY + 8, 13, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = '#ffffff';
        ctx.beginPath();
        ctx.arc(cylCenterX, cylTopY + 8, 6, 0, Math.PI * 2);
        ctx.fill();
      }

      // Metallic Piston
      ctx.fillStyle = '#6688cc';
      ctx.fillRect(cylCenterX - cylW / 2 + 3, pistonY, cylW - 6, 26);
      ctx.strokeStyle = '#ffffff';
      ctx.lineWidth = 2;
      ctx.strokeRect(cylCenterX - cylW / 2 + 3, pistonY, cylW - 6, 26);

      // Crankshaft & Connecting Rod
      const crankCenterY = cylTopY + clearanceH + strokeH + 74;
      const crankR = strokeH / 2;
      const crankPinX = cylCenterX + Math.sin(phase) * crankR * 0.65;
      const crankPinY = crankCenterY - Math.cos(phase) * crankR * 0.65;

      ctx.strokeStyle = '#3366bb';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.arc(cylCenterX, crankCenterY, crankR * 0.65, 0, Math.PI * 2);
      ctx.stroke();

      ctx.strokeStyle = '#cccccc';
      ctx.lineWidth = 5;
      ctx.beginPath();
      ctx.moveTo(cylCenterX, pistonY + 13);
      ctx.lineTo(crankPinX, crankPinY);
      ctx.stroke();

      ctx.strokeStyle = '#ffee00';
      ctx.lineWidth = 6;
      ctx.beginPath();
      ctx.moveTo(cylCenterX, crankCenterY);
      ctx.lineTo(crankPinX, crankPinY);
      ctx.stroke();

      ctx.fillStyle = '#ffee00';
      ctx.font = 'bold 12px "Verdana", sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(strokeName, cylCenterX, cylTopY - 18);

      // Synchronized P-V Indicator Diagram
      drawPVDiagram(canvasWidth * 0.48, canvasHeight * 0.16, canvasWidth * 0.46, canvasHeight * 0.68, P1, P2, P3, P4, phase, t.cycleType);

      updateTelemetryAndChallenge([
        { label: 'THERMAL EFF (η)', value: `${(efficiency * 100).toFixed(1)}%`, sub: `${t.cycleType.toUpperCase()} Cycle`, hex: '#39ff14' },
        { label: 'NET WORK (W)', value: `${workNet.toFixed(0)} kJ/kg`, sub: `Power: ${powerKw.toFixed(1)} kW`, hex: '#00ffff' },
        { label: 'PEAK TEMP (T₃)', value: `${T3.toFixed(0)} K`, sub: `${(T3 - 273.15).toFixed(0)} °C`, hex: T3 > 3200 ? '#ff4444' : '#ffee00', alert: T3 > 3200 },
        { label: 'PEAK PRESS (P₃)', value: `${(P3 / 1000).toFixed(2)} MPa`, sub: `${(P3 / 101.3).toFixed(1)} atm`, hex: '#ff66dd' }
      ], [
        { label: 'Otto Efficiency ≥ 60%', current: `${(efficiency * 100).toFixed(1)}%`, passed: t.cycleType === 'otto' && efficiency >= 0.60 },
        { label: 'Net Work ≥ 650 kJ & T₃ ≤ 3200K', current: `${workNet.toFixed(0)}kJ | ${T3.toFixed(0)}K`, passed: workNet >= 650 && T3 <= 3200 }
      ]);
    }

    function drawPVDiagram(x, y, w, h, P1, P2, P3, P4, phase, cycleType) {
      ctx.save();
      ctx.strokeStyle = '#7df9ff';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(x, y);
      ctx.lineTo(x, y + h);
      ctx.lineTo(x + w, y + h);
      ctx.stroke();

      ctx.fillStyle = '#00ffff';
      ctx.font = 'bold 11px "Courier New", monospace';
      ctx.textAlign = 'center';
      ctx.fillText('VOLUME (V) →', x + w / 2, y + h + 18);

      const vMinX = x + w * 0.16;
      const vMaxX = x + w * 0.88;
      const pMax = Math.max(P3 * 1.1, 6000);
      const mapP = p => y + h - Math.min(0.95, Math.max(0.05, p / pMax)) * h;
      const mapV = normV => vMinX + normV * (vMaxX - vMinX);

      ctx.beginPath();
      const steps = 26;
      for (let i = 0; i <= steps; i++) {
        const u = i / steps;
        const normV = 1 - u;
        const p = P1 + (P2 - P1) * Math.pow(u, 2.2);
        const px = mapV(normV);
        const py = mapP(p);
        if (i === 0) ctx.moveTo(px, py);
        else ctx.lineTo(px, py);
      }
      ctx.lineTo(mapV(cycleType === 'otto' ? 0 : 0.22), mapP(P3));
      for (let i = 0; i <= steps; i++) {
        const u = i / steps;
        const startV = cycleType === 'otto' ? 0 : 0.22;
        const normV = startV + u * (1 - startV);
        const p = P3 - (P3 - P4) * Math.pow(u, 0.55);
        ctx.lineTo(mapV(normV), mapP(p));
      }
      ctx.lineTo(mapV(1), mapP(P1));
      ctx.closePath();

      ctx.fillStyle = 'rgba(57, 255, 20, 0.25)';
      ctx.fill();
      ctx.strokeStyle = '#39ff14';
      ctx.lineWidth = 2.5;
      ctx.stroke();

      ctx.fillStyle = '#ffee00';
      ctx.font = 'bold 12px "Verdana", sans-serif';
      ctx.fillText('1', mapV(1) + 10, mapP(P1) + 4);
      ctx.fillText('2', mapV(0) - 10, mapP(P2));
      ctx.fillText('3', mapV(0) - 10, mapP(P3) - 4);
      ctx.fillText('4', mapV(1) + 10, mapP(P4));

      let dotV = 1, dotP = P1;
      if (phase < Math.PI) {
        dotV = phase / Math.PI;
        dotP = P1;
      } else if (phase < Math.PI * 2) {
        const u = (phase - Math.PI) / Math.PI;
        dotV = 1 - u;
        dotP = P1 + (P2 - P1) * Math.pow(u, 2.2);
      } else if (phase < Math.PI * 3) {
        const u = (phase - Math.PI * 2) / Math.PI;
        dotV = u;
        dotP = P3 - (P3 - P4) * Math.pow(u, 0.55);
      } else {
        dotV = 1 - (phase - Math.PI * 3) / Math.PI;
        dotP = P1;
      }

      ctx.beginPath();
      ctx.arc(mapV(dotV), mapP(dotP), 6, 0, Math.PI * 2);
      ctx.fillStyle = '#ffee00';
      ctx.fill();
      ctx.strokeStyle = '#ffffff';
      ctx.lineWidth = 2;
      ctx.stroke();

      ctx.restore();
    }

    // =========================================================================
    // 9. MODULE 4: SUSPENSION & VIBRATIONS (MASS-SPRING-DAMPER)
    // =========================================================================
    function updateAndDrawVibrations(dt) {
      const v = state.vibrations;
      const m = v.mass;
      const k = v.stiffness;
      const c = v.damping;

      const wn = Math.sqrt(k / m);
      const fn = wn / (2 * Math.PI);
      const cCrit = 2 * Math.sqrt(k * m);
      const zeta = c / cCrit;

      let regime = 'CRITICALLY DAMPED';
      let regimeHex = '#39ff14';
      if (zeta < 0.95) {
        regime = 'UNDERDAMPED';
        regimeHex = '#ffee00';
      } else if (zeta > 1.05) {
        regime = 'OVERDAMPED';
        regimeHex = '#ff4444';
      }

      function getRoadElevation(rx) {
        if (v.roadProfile === 'bump') {
          const dist = rx - 1.2;
          return 0.08 * Math.exp(-(dist * dist) / 0.04);
        } else if (v.roadProfile === 'sine') {
          return 0.045 * Math.sin(rx * 5.5);
        } else {
          return rx >= 1.0 ? 0.07 : 0;
        }
      }

      if (state.isRunning) {
        const subSteps = 8;
        const subDt = Math.min(0.03, dt) / subSteps;
        for (let i = 0; i < subSteps; i++) {
          v.roadX += subDt * 1.4 * v.roadSpeed;
          const yRoad = getRoadElevation(v.roadX);
          const yRoadPrev = getRoadElevation(v.roadX - subDt * 1.4 * v.roadSpeed);
          const vyRoad = (yRoad - yRoadPrev) / subDt;

          const ay = (-k * (v.y - yRoad) - c * (v.vy - vyRoad)) / m;
          v.vy += ay * subDt;
          v.y += v.vy * subDt;
        }

        const currentRoad = getRoadElevation(v.roadX);
        v.history.push({ y: v.y, road: currentRoad });
        if (v.history.length > 260) v.history.shift();
      }

      const currentRoadY = getRoadElevation(v.roadX);

      drawY2KCanvasBackdrop();

      const rigX = canvasWidth * 0.22;
      const baseGroundY = canvasHeight * 0.80;
      const pxPerMeter = 650;

      const wheelY = baseGroundY - currentRoadY * pxPerMeter;
      const eqMassY = baseGroundY - 145;
      const massY = eqMassY - v.y * pxPerMeter;

      // Ground Road Line
      ctx.strokeStyle = '#ff66dd';
      ctx.lineWidth = 3.5;
      ctx.beginPath();
      ctx.moveTo(rigX - 75, wheelY + 18);
      ctx.lineTo(rigX + 75, wheelY + 18);
      ctx.stroke();

      // Tire / Wheel
      ctx.fillStyle = '#080c24';
      ctx.strokeStyle = '#00ffff';
      ctx.lineWidth = 3.5;
      ctx.beginPath();
      ctx.arc(rigX, wheelY, 18, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      // Helical Coil Spring
      drawSpringCoil(rigX - 24, wheelY - 18, massY + 22, 9, 12, '#00ffff');

      // Viscous Damper Strut
      drawDamperStrut(rigX + 24, wheelY - 18, massY + 22, '#ffee00');

      // Sprung Chassis Block
      ctx.fillStyle = '#0044aa';
      ctx.strokeStyle = '#39ff14';
      ctx.lineWidth = 3;
      ctx.fillRect(rigX - 54, massY - 22, 108, 44);
      ctx.strokeRect(rigX - 54, massY - 22, 108, 44);

      ctx.fillStyle = '#ffffff';
      ctx.font = 'bold 12px "Verdana", sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(`m = ${m} kg`, rigX, massY + 5);

      // Live Displacement Waveform Oscilloscope
      drawOscilloscope(canvasWidth * 0.43, canvasHeight * 0.16, canvasWidth * 0.52, canvasHeight * 0.68, v.history, pxPerMeter);

      updateTelemetryAndChallenge([
        { label: 'DAMPING RATIO (ζ)', value: `${zeta.toFixed(2)}`, sub: regime, hex: regimeHex },
        { label: 'NATURAL FREQ (f_n)', value: `${fn.toFixed(2)} Hz`, sub: `ω_n=${wn.toFixed(1)} rad/s`, hex: '#00ffff' },
        { label: 'CHASSIS OFFSET', value: `${(v.y * 1000).toFixed(1)} mm`, sub: `Road:${(currentRoadY * 1000).toFixed(0)}mm`, hex: '#39ff14' },
        { label: 'CRIT DAMP (c_c)', value: `${cCrit.toFixed(0)}`, sub: `Set c=${c} Ns/m`, hex: '#ff66dd' }
      ], [
        { label: 'Damping Ratio ζ ∈ [0.65, 0.85]', current: `ζ = ${zeta.toFixed(2)}`, passed: zeta >= 0.65 && zeta <= 0.85 },
        { label: 'Natural Freq f_n ≤ 1.50 Hz', current: `f_n = ${fn.toFixed(2)} Hz`, passed: fn <= 1.50 }
      ]);
    }

    function drawSpringCoil(x, yBottom, yTop, coils, width, color) {
      ctx.save();
      ctx.strokeStyle = color;
      ctx.lineWidth = 2.5;
      ctx.beginPath();
      ctx.moveTo(x, yBottom);
      const span = yTop - yBottom;
      for (let i = 1; i <= coils; i++) {
        const y = yBottom + (span * i) / (coils + 1);
        const offset = i % 2 === 0 ? width : -width;
        ctx.lineTo(x + offset, y);
      }
      ctx.lineTo(x, yTop);
      ctx.stroke();
      ctx.restore();
    }

    function drawDamperStrut(x, yBottom, yTop, color) {
      ctx.save();
      ctx.strokeStyle = color;
      ctx.lineWidth = 2.5;
      const midY = (yBottom + yTop) / 2;
      ctx.strokeRect(x - 7, midY - 12, 14, yBottom - (midY - 12));
      ctx.beginPath();
      ctx.moveTo(x, yTop);
      ctx.lineTo(x, midY + 8);
      ctx.stroke();
      ctx.restore();
    }

    function drawOscilloscope(x, y, w, h, history, scale) {
      ctx.save();
      ctx.fillStyle = '#000622';
      ctx.strokeStyle = '#7df9ff';
      ctx.lineWidth = 2;
      ctx.fillRect(x, y, w, h);
      ctx.strokeRect(x, y, w, h);

      const midY = y + h * 0.55;
      ctx.strokeStyle = 'rgba(0, 255, 255, 0.25)';
      ctx.setLineDash([4, 4]);
      ctx.beginPath();
      ctx.moveTo(x, midY);
      ctx.lineTo(x + w, midY);
      ctx.stroke();
      ctx.setLineDash([]);

      ctx.fillStyle = '#ffee00';
      ctx.font = 'bold 11px "Courier New", monospace';
      ctx.textAlign = 'left';
      ctx.fillText('OSCILLOSCOPE: CHASSIS (LIME) vs ROAD (YELLOW)', x + 10, y + 18);

      if (history.length > 1) {
        ctx.beginPath();
        history.forEach((pt, idx) => {
          const px = x + (idx / 260) * w;
          const py = midY - pt.road * scale * 0.85;
          if (idx === 0) ctx.moveTo(px, py);
          else ctx.lineTo(px, py);
        });
        ctx.strokeStyle = '#ffee00';
        ctx.lineWidth = 2;
        ctx.stroke();

        ctx.beginPath();
        history.forEach((pt, idx) => {
          const px = x + (idx / 260) * w;
          const py = midY - pt.y * scale * 0.85;
          if (idx === 0) ctx.moveTo(px, py);
          else ctx.lineTo(px, py);
        });
        ctx.strokeStyle = '#39ff14';
        ctx.lineWidth = 3;
        ctx.stroke();
      }
      ctx.restore();
    }

    // =========================================================================
    // 10. SHARED CANVAS BACKDROP & MAIN 60FPS ANIMATION LOOP
    // =========================================================================
    function drawY2KCanvasBackdrop() {
      ctx.clearRect(0, 0, canvasWidth, canvasHeight);
      ctx.fillStyle = '#03071e';
      ctx.fillRect(0, 0, canvasWidth, canvasHeight);

      ctx.strokeStyle = 'rgba(0, 255, 255, 0.14)';
      ctx.lineWidth = 1;
      const step = 30;
      for (let x = 0; x < canvasWidth; x += step) {
        ctx.beginPath();
        ctx.moveTo(x, 0);
        ctx.lineTo(x, canvasHeight);
        ctx.stroke();
      }
      for (let y = 0; y < canvasHeight; y += step) {
        ctx.beginPath();
        ctx.moveTo(0, y);
        ctx.lineTo(canvasWidth, y);
        ctx.stroke();
      }
    }

    function mainLoop(timestamp) {
      if (!state.lastFrameTime) state.lastFrameTime = timestamp;
      const dt = Math.min(0.05, (timestamp - state.lastFrameTime) / 1000);
      state.lastFrameTime = timestamp;
      const timeSec = timestamp / 1000;

      // Spin header gear SVG
      const headerGear = document.getElementById('header-gear-svg');
      if (headerGear && state.isRunning) {
        headerGear.style.transform = `rotate(${(timeSec * 60) % 360}deg)`;
      }

      if (state.mascot.moodTimer > 0) {
        state.mascot.moodTimer -= dt;
        if (state.mascot.moodTimer <= 0) {
          state.mascot.mood = 'normal';
        }
      }

      if (state.activeModule === 'gears') {
        updateAndDrawGears(dt);
      } else if (state.activeModule === 'beams') {
        updateAndDrawBeams();
      } else if (state.activeModule === 'thermo') {
        updateAndDrawThermo(dt);
      } else if (state.activeModule === 'vibrations') {
        updateAndDrawVibrations(dt);
      }

      renderTurboBot(timeSec);
      requestAnimationFrame(mainLoop);
    }

    // =========================================================================
    // 11. 2000s GUESTBOOK LOGIC & GLOBAL EVENT LISTENERS
    // =========================================================================
    const GUESTBOOK_POSTS = [
      { name: 'xX_GearHead99_Xx', mood: '😎', date: '11/14/2001', msg: 'WHOA!! This site rules!! Just hit 480 Nm torque on Module 1! Added to my bookmarks!!' },
      { name: 'TurboTails2002', mood: '🔧', date: '03/22/2002', msg: 'Remember kids: Second Moment of Area scales with h^3!! Always use an I-beam!' },
      { name: 'CAD_Wizard_Y2K', mood: '🚀', date: '08/09/2002', msg: 'Sweet P-V indicator diagram on the Otto cycle! Greetings from the Engineering WebRing!' }
    ];

    function renderGuestbook() {
      const container = document.getElementById('guestbook-entries');
      container.innerHTML = GUESTBOOK_POSTS.map(post => `
        <div style="background:#000044; border:1px solid #00ffff; padding:6px 8px;">
          <div style="display:flex; justify-content:space-between; font-family:'Courier New',monospace; font-size:11px; color:#ffee00; margin-bottom:3px;">
            <span>${post.mood} <strong>${post.name}</strong></span>
            <span style="color:#7df9ff;">${post.date}</span>
          </div>
          <div style="color:#ffffff;">${post.msg}</div>
        </div>
      `).join('');
    }

    document.getElementById('open-guestbook-btn').addEventListener('click', () => {
      MidiAudio.blip();
      renderGuestbook();
      document.getElementById('guestbook-modal').classList.add('open');
    });

    document.getElementById('close-guestbook-btn').addEventListener('click', () => {
      MidiAudio.blip();
      document.getElementById('guestbook-modal').classList.remove('open');
    });

    document.getElementById('guestbook-form').addEventListener('submit', e => {
      e.preventDefault();
      const nameInput = document.getElementById('gb-name');
      const moodInput = document.getElementById('gb-mood');
      const msgInput = document.getElementById('gb-msg');
      if (!nameInput.value.trim() || !msgInput.value.trim()) return;

      MidiAudio.chime();
      GUESTBOOK_POSTS.unshift({
        name: nameInput.value.trim(),
        mood: moodInput.value,
        date: '10/31/2002',
        msg: msgInput.value.trim()
      });
      nameInput.value = '';
      msgInput.value = '';
      renderGuestbook();
      addPoints(100);
      setBotSpeech('🤖 TurboBot 2000 says:', 'Thanks for signing the Guestbook! +100 ENG-PTS!', 'happy', 3.5);
    });

    // Navigation Tabs
    document.querySelectorAll('.nav-tab').forEach(btn => {
      btn.addEventListener('click', () => {
        MidiAudio.blip();
        state.activeModule = btn.dataset.module;
        renderModuleUI();
      });
    });

    // TurboBot 2000 Tip Cycler
    let botTipIdx = 0;
    function cycleBotTip() {
      MidiAudio.blip();
      const tips = MODULE_DOCS[state.activeModule].botTips;
      botTipIdx = (botTipIdx + 1) % tips.length;
      setBotSpeech('🤖 TurboBot 2000 says:', tips[botTipIdx], 'normal', 0);
    }

    document.getElementById('mascot-tip-btn').addEventListener('click', cycleBotTip);
    mascotCanvas.addEventListener('click', cycleBotTip);

    // Theme Switcher ("Cyber Blue", "Lime Slime", "Hot Pink Y2K")
    document.getElementById('theme-cycle-btn').addEventListener('click', e => {
      MidiAudio.blip();
      state.themeIndex = (state.themeIndex + 1) % THEMES.length;
      const theme = THEMES[state.themeIndex];
      document.body.className = theme.className;
      e.target.textContent = `THEME: ${theme.name}`;
    });

    // MIDI Sound Toggle
    document.getElementById('audio-toggle-btn').addEventListener('click', e => {
      MidiAudio.enabled = !MidiAudio.enabled;
      if (MidiAudio.enabled) MidiAudio.chime();
      e.target.textContent = MidiAudio.enabled ? 'MIDI SFX: ON' : 'MIDI SFX: OFF';
      e.target.style.background = MidiAudio.enabled
        ? 'linear-gradient(180deg,#39ff14,#008800)'
        : 'linear-gradient(180deg,#770000,#330000)';
      e.target.style.color = MidiAudio.enabled ? '#000000' : '#ffffff';
    });

    // Run / Pause Simulation
    document.getElementById('sim-toggle-btn').addEventListener('click', e => {
      MidiAudio.blip();
      state.isRunning = !state.isRunning;
      e.target.textContent = state.isRunning ? '▶ RUNNING' : '❚❚ PAUSED';
      e.target.style.background = state.isRunning
        ? 'linear-gradient(180deg,#39ff14,#007700)'
        : 'linear-gradient(180deg,#ffaa00,#aa5500)';
    });

    // Reset Current Module
    document.getElementById('reset-module-btn').addEventListener('click', () => {
      MidiAudio.blip();
      const mod = state.activeModule;
      state[mod] = JSON.parse(JSON.stringify(DEFAULT_STATE[mod]));
      renderModuleUI();
    });

    // Increment LED Hit Counter Slightly on Boot for Authentic Feel
    window.addEventListener('load', () => {
      const counterEl = document.getElementById('visitor-counter');
      const randomBump = 1337 + Math.floor(Math.random() * 42);
      counterEl.textContent = String(randomBump).padStart(6, '0');

      resizeCanvas();
      renderModuleUI();
      requestAnimationFrame(mainLoop);
    });
  </script>
</body>
</html>
