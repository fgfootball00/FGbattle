# FGbattle
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FGbattle - Arena Brawler</title>
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      margin: 0;
      padding: 0;
    }

    body {
      background: #12172b;
      font-family: 'Segoe UI', 'Arial Black', Impact, sans-serif;
      color: #fff;
      overflow: hidden;
      height: 100vh;
      width: 100vw;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
      cursor: crosshair;
    }

    /* PANTALLA DE MENÚ / LOBBY */
    #lobby {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at center, #2543a8 0%, #10193d 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 24px;
      z-index: 10;
    }

    .top-bar {
      width: 100%;
      max-width: 1100px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .trophy-box {
      background: rgba(0, 0, 0, 0.45);
      border: 3px solid #ffc82c;
      border-radius: 14px;
      padding: 8px 18px;
      font-size: 22px;
      font-weight: 900;
      color: #ffd84d;
      text-shadow: 2px 2px 0 #000;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .sound-btn {
      background: #2b3a67;
      border: 3px solid #5972b8;
      color: #fff;
      padding: 8px 14px;
      border-radius: 12px;
      font-weight: 800;
      cursor: pointer;
      font-size: 15px;
    }

    .logo {
      text-align: center;
      margin-top: -10px;
    }

    .logo h1 {
      font-size: clamp(46px, 7vw, 76px);
      font-weight: 900;
      letter-spacing: 2px;
      color: #ffd52b;
      text-shadow:
        0 6px 0 #b85d00,
        0 10px 20px rgba(0,0,0,0.6),
        -3px -3px 0 #000,
        3px -3px 0 #000,
        -3px 3px 0 #000,
        3px 3px 0 #000;
      transform: rotate(-2deg);
    }

    .logo p {
      color: #7ee8fa;
      font-weight: 800;
      font-size: 16px;
      letter-spacing: 3px;
      text-transform: uppercase;
      text-shadow: 2px 2px 0 #000;
      margin-top: 6px;
    }

    .brawlers-grid {
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
      justify-content: center;
      max-width: 1000px;
    }

    .brawler-card {
      width: 240px;
      background: rgba(16, 24, 58, 0.85);
      border: 4px solid #3c5299;
      border-radius: 20px;
      padding: 16px;
      cursor: pointer;
      transition: transform 0.15s ease, border-color 0.15s ease, box-shadow 0.15s ease;
      text-align: center;
      position: relative;
    }

    .brawler-card:hover {
      transform: translateY(-5px);
    }

    .brawler-card.selected {
      border-color: #ffd52b;
      background: rgba(34, 53, 122, 0.95);
      box-shadow: 0 0 25px rgba(255, 213, 43, 0.45);
      transform: scale(1.04);
    }

    .brawler-avatar {
      width: 76px;
      height: 76px;
      margin: 0 auto 10px;
      border-radius: 50%;
      border: 4px solid #000;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 36px;
      box-shadow: inset 0 -6px 0 rgba(0,0,0,0.3);
    }

    .brawler-card h3 {
      font-size: 22px;
      font-weight: 900;
      text-shadow: 2px 2px 0 #000;
      margin-bottom: 4px;
    }

    .brawler-role {
      font-size: 12px;
      font-weight: 800;
      color: #8ce99a;
      text-transform: uppercase;
      margin-bottom: 10px;
    }

    .brawler-desc {
      font-family: 'Segoe UI', sans-serif;
      font-size: 13px;
      color: #d0dcff;
      line-height: 1.35;
      margin-bottom: 10px;
    }

    .stats-mini {
      font-size: 12px;
      font-weight: 700;
      background: rgba(0,0,0,0.35);
      border-radius: 10px;
      padding: 6px;
      color: #ffd84d;
    }

    .bottom-bar {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
    }

    .controls-hint {
      font-family: 'Segoe UI', sans-serif;
      font-size: 14px;
      color: #b8c7f0;
      background: rgba(0,0,0,0.35);
      padding: 8px 16px;
      border-radius: 12px;
      text-align: center;
    }

    .controls-hint b {
      color: #ffd52b;
    }

    .play-btn {
      background: linear-gradient(180deg, #ffdf3c 0%, #f59f00 100%);
      border: 4px solid #000;
      border-radius: 18px;
      padding: 16px 64px;
      font-size: 30px;
      font-weight: 900;
      color: #1f1400;
      cursor: pointer;
      box-shadow: 0 7px 0 #9c5600, 0 12px 24px rgba(0,0,0,0.5);
      transition: transform 0.1s ease;
      text-transform: uppercase;
      letter-spacing: 2px;
    }

    .play-btn:hover {
      filter: brightness(1.06);
    }

    .play-btn:active {
      transform: translateY(5px);
      box-shadow: 0 2px 0 #9c5600;
    }

    /* HUD EN PARTIDA */
    #hud {
      position: fixed;
      inset: 0;
      pointer-events: none;
      display: none;
      z-index: 5;
    }

    .hud-top-left {
      position: absolute;
      top: 16px;
      left: 16px;
      background: rgba(0, 0, 0, 0.55);
      border: 3px solid #000;
      border-radius: 14px;
      padding: 8px 16px;
      font-size: 20px;
      font-weight: 900;
      text-shadow: 2px 2px 0 #000;
    }

    .hud-top-right {
      position: absolute;
      top: 16px;
      right: 16px;
      display: flex;
      gap: 10px;
      align-items: center;
    }

    .hud-badge {
      background: rgba(0, 0, 0, 0.55);
      border: 3px solid #000;
      border-radius: 14px;
      padding: 8px 14px;
      font-size: 16px;
      font-weight: 900;
      text-shadow: 2px 2px 0 #000;
    }

    .exit-match-btn {
      pointer-events: auto;
      background: #e03131;
      border: 3px solid #000;
      color: #fff;
      border-radius: 12px;
      padding: 8px 14px;
      font-weight: 900;
      cursor: pointer;
    }

    .hud-bottom {
      position: absolute;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      align-items: center;
      gap: 18px;
      background: rgba(10, 15, 35, 0.65);
      border: 3px solid #000;
      border-radius: 20px;
      padding: 10px 20px;
    }

    .super-circle {
      width: 68px;
      height: 68px;
      border-radius: 50%;
      border: 4px solid #000;
      background: #2b324d;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-size: 12px;
      font-weight: 900;
      position: relative;
      overflow: hidden;
      text-shadow: 1px 1px 0 #000;
    }

    .super-fill {
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      background: linear-gradient(180deg, #ffe066, #f08c00);
      height: 0%;
      transition: height 0.1s;
      z-index: 0;
    }

    .super-circle.ready {
      box-shadow: 0 0 20px #ffd43b;
      animation: pulse 0.8s infinite alternate;
    }

    .super-label {
      position: relative;
      z-index: 1;
      text-align: center;
      line-height: 1.1;
    }

    @keyframes pulse {
      from { transform: scale(1); }
      to { transform: scale(1.08); }
    }

    .ammo-container {
      display: flex;
      flex-direction: column;
      gap: 6px;
      min-width: 190px;
    }

    .hp-bar-hud {
      width: 100%;
      height: 18px;
      background: #222;
      border: 3px solid #000;
      border-radius: 10px;
      overflow: hidden;
      position: relative;
    }

    .hp-fill-hud {
      height: 100%;
      background: #51cf66;
      width: 100%;
      transition: width 0.1s;
    }

    .hp-text-hud {
      position: absolute;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 11px;
      font-weight: 900;
      text-shadow: 1px 1px 0 #000;
    }

    .ammo-bars {
      display: flex;
      gap: 6px;
    }

    .ammo-slot {
      flex: 1;
      height: 12px;
      background: #2b2b2b;
      border: 2px solid #000;
      border-radius: 6px;
      overflow: hidden;
    }

    .ammo-fill {
      height: 100%;
      background: #ff922b;
      width: 100%;
    }

    /* PANTALLA FIN DE PARTIDA */
    #gameover {
      position: fixed;
      inset: 0;
      background: rgba(8, 12, 28, 0.85);
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      z-index: 20;
      text-align: center;
      padding: 20px;
    }

    .result-card {
      background: linear-gradient(180deg, #1f3275, #121c45);
      border: 5px solid #000;
      border-radius: 26px;
      padding: 32px 48px;
      max-width: 460px;
      width: 100%;
      box-shadow: 0 15px 40px rgba(0,0,0,0.7);
    }

    .result-title {
      font-size: 42px;
      font-weight: 900;
      text-shadow: 3px 3px 0 #000;
      margin-bottom: 10px;
    }

    .result-rank {
      font-size: 24px;
      color: #ffd52b;
      font-weight: 900;
      margin-bottom: 20px;
    }

    .result-stats {
      background: rgba(0,0,0,0.35);
      border-radius: 16px;
      padding: 16px;
      margin-bottom: 24px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      font-size: 18px;
      font-weight: 700;
    }

    .btn-lobby {
      background: linear-gradient(180deg, #4dabf7, #1c7ed6);
      border: 4px solid #000;
      border-radius: 16px;
      padding: 14px 36px;
      font-size: 22px;
      font-weight: 900;
      color: #fff;
      cursor: pointer;
      text-shadow: 2px 2px 0 #000;
      box-shadow: 0 6px 0 #104a80;
    }

    .btn-lobby:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #104a80;
    }
  </style>
</head>
<body>

  <!-- MENÚ PRINCIPAL -->
  <div id="lobby">
    <div class="top-bar">
      <div class="trophy-box">🏆 <span id="trophies-display">0</span> Copas</div>
      <button class="sound-btn" id="sound-toggle">🔊 Sonido: ON</button>
    </div>

    <div class="logo">
      <h1>FGbattle</h1>
      <p>Modo Supervivencia • 10 Luchadores</p>
    </div>

    <div class="brawlers-grid" id="brawlers-grid"></div>

    <div class="bottom-bar">
      <div class="controls-hint">
        <b>WASD / Flechas:</b> Moverse &nbsp;|&nbsp;
        <b>Ratón + Clic Izq:</b> Apuntar y Disparar &nbsp;|&nbsp;
        <b>Espacio / Clic Der:</b> Habilidad SÚPER
      </div>
      <button class="play-btn" id="play-btn">¡JUGAR!</button>
    </div>
  </div>

  <!-- CANVAS DEL JUEGO -->
  <canvas id="gameCanvas"></canvas>

  <!-- HUD EN PARTIDA -->
  <div id="hud">
    <div class="hud-top-left">
      👥 Restantes: <span id="alive-count">10</span>/10
      &nbsp;|&nbsp;
      ⚡ Cubos: <span id="cubes-count">0</span>
    </div>
    <div class="hud-top-right">
      <div class="hud-badge">💀 Eliminaciones: <span id="kills-count">0</span></div>
      <button class="exit-match-btn" id="exit-match-btn">Salir</button>
    </div>

    <div class="hud-bottom">
      <div class="super-circle" id="super-circle">
        <div class="super-fill" id="super-fill"></div>
        <div class="super-label" id="super-label">SÚPER<br>0%</div>
      </div>
      <div class="ammo-container">
        <div class="hp-bar-hud">
          <div class="hp-fill-hud" id="hp-fill-hud"></div>
          <div class="hp-text-hud" id="hp-text-hud">4200 / 4200</div>
        </div>
        <div class="ammo-bars">
          <div class="ammo-slot"><div class="ammo-fill" id="ammo-0"></div></div>
          <div class="ammo-slot"><div class="ammo-fill" id="ammo-1"></div></div>
          <div class="ammo-slot"><div class="ammo-fill" id="ammo-2"></div></div>
        </div>
      </div>
    </div>
  </div>

  <!-- PANTALLA FIN DE PARTIDA -->
  <div id="gameover">
    <div class="result-card">
      <div class="result-title" id="result-title">¡VICTORIA!</div>
      <div class="result-rank" id="result-rank">Puesto #1</div>
      <div class="result-stats">
        <div>🏆 Copas obtenidas: <span id="result-trophies">+10</span></div>
        <div>💀 Eliminaciones: <span id="result-kills">0</span></div>
        <div>⚡ Cubos de Fuerza: <span id="result-cubes">0</span></div>
      </div>
      <button class="btn-lobby" id="back-lobby-btn">Volver al Menú</button>
    </div>
  </div>

<script>
(() => {
  // ==========================================
  // SISTEMA DE SONIDO SINTETIZADO (WEB AUDIO)
  // ==========================================
  let soundEnabled = true;
  const AudioCtx = window.AudioContext || window.webkitAudioContext;
  let audioCtx = null;

  function playSound(type) {
    if (!soundEnabled) return;
    if (!audioCtx) audioCtx = new AudioCtx();
    if (audioCtx.state === 'suspended') audioCtx.resume();

    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.connect(gain);
    gain.connect(audioCtx.destination);

    const now = audioCtx.currentTime;
    if (type === 'shoot') {
      osc.type = 'triangle';
      osc.frequency.setValueAtTime(340, now);
      osc.frequency.exponentialRampToValueAtTime(90, now + 0.12);
      gain.gain.setValueAtTime(0.15, now);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
      osc.start(now);
      osc.stop(now + 0.12);
    } else if (type === 'shotgun') {
      osc.type = 'sawtooth';
      osc.frequency.setValueAtTime(190, now);
      osc.frequency.exponentialRampToValueAtTime(55, now + 0.18);
      gain.gain.setValueAtTime(0.18, now);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 0.18);
      osc.start(now);
      osc.stop(now + 0.18);
    } else if (type === 'super') {
      osc.type = 'square';
      osc.frequency.setValueAtTime(220, now);
      osc.frequency.exponentialRampToValueAtTime(620, now + 0.25);
      gain.gain.setValueAtTime(0.2, now);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28);
      osc.start(now);
      osc.stop(now + 0.28);
    } else if (type === 'hit') {
      osc.type = 'sine';
      osc.frequency.setValueAtTime(160, now);
      osc.frequency.exponentialRampToValueAtTime(70, now + 0.08);
      gain.gain.setValueAtTime(0.12, now);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 0.08);
      osc.start(now);
      osc.stop(now + 0.08);
    } else if (type === 'cube') {
      osc.type = 'sine';
      osc.frequency.setValueAtTime(520, now);
      osc.frequency.exponentialRampToValueAtTime(880, now + 0.15);
      gain.gain.setValueAtTime(0.16, now);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
      osc.start(now);
      osc.stop(now + 0.15);
    } else if (type === 'kill') {
      osc.type = 'sawtooth';
      osc.frequency.setValueAtTime(300, now);
      osc.frequency.exponentialRampToValueAtTime(110, now + 0.35);
      gain.gain.setValueAtTime(0.2, now);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 0.35);
      osc.start(now);
      osc.stop(now + 0.35);
    }
  }

  // ==========================================
  // DEFINICIÓN DE LUCHADORES (BRAWLERS)
  // ==========================================
  const BRAWLERS = [
    {
      id: 'roco',
      name: 'Roco',
      role: 'Escopetero',
      icon: '💥',
      color: '#9c36b5',
      accent: '#e599f7',
      hp: 4400,
      speed: 235,
      reloadTime: 1.25,
      range: 310,
      spread: 0.48,
      pellets: 5,
      damage: 420,
      projSpeed: 740,
      projRadius: 7,
      desc: 'Dispara una ráfaga de perdigones en cono. Letal de cerca. Su Súper barre a los rivales con empuje.',
      superDesc: 'Mega Ráfaga de 10 cartuchos con retroceso'
    },
    {
      id: 'flash',
      name: 'Flash',
      role: 'Francotirador',
      icon: '🔫',
      color: '#1c7ed6',
      accent: '#74c0fc',
      hp: 3400,
      speed: 255,
      reloadTime: 1.1,
      range: 560,
      spread: 0.05,
      pellets: 4, // ráfaga secuencial
      burst: true,
      damage: 430,
      projSpeed: 960,
      projRadius: 6,
      desc: 'Gran alcance y precisión con ráfagas rápidas. Su Súper descarga una lluvia de balas imparable.',
      superDesc: 'Tormenta de 10 balas de largo alcance'
    },
    {
      id: 'titan',
      name: 'Titán',
      role: 'Tanque Luchador',
      icon: '🥊',
      color: '#e67700',
      accent: '#ffd43b',
      hp: 6200,
      speed: 260,
      reloadTime: 0.85,
      range: 195,
      spread: 0.45,
      pellets: 3,
      damage: 620,
      projSpeed: 640,
      projRadius: 12,
      desc: 'Mucha vida y puñetazos rápidos cuerpo a cuerpo. Su Súper salta sobre obstáculos y aplasta al caer.',
      superDesc: 'Salto Sísmico aéreo con daño en área'
    }
  ];

  const BOT_NAMES = ['Sombra', 'MaxPro', 'Rex_99', 'Kira', 'Bomba', 'Lobo', 'Viper', 'NitaBot', 'Tornado', 'Cobra', 'PacoFG'];

  // ==========================================
  // ESTADO GLOBAL DEL JUEGO
  // ==========================================
  let selectedBrawlerId = 'roco';
  let trophies = parseInt(localStorage.getItem('fgbattle_trophies') || '0', 10);

  const canvas = document.getElementById('gameCanvas');
  const ctx = canvas.getContext('2d');

  const WORLD_SIZE = 2400;
  let gameState = 'lobby'; // lobby | playing | gameover
  let lastTime = 0;

  let walls = [];
  let bushes = [];
  let crates = [];
  let cubes = [];
  let entities = [];
  let projectiles = [];
  let particles = [];
  let floatingTexts = [];
  let player = null;
  let stormRadius = WORLD_SIZE * 0.72;
  let minStormRadius = 140;
  let stormCenter = { x: WORLD_SIZE / 2, y: WORLD_SIZE / 2 };
  let screenShake = 0;
  let matchTime = 0;
  let playerKills = 0;
  let playerRank = 10;

  const camera = { x: 0, y: 0 };
  const keys = {};
  const mouse = { x: 0, y: 0, down: false };

  // ==========================================
  // INICIALIZACIÓN DEL LOBBY
  // ==========================================
  function renderLobby() {
    document.getElementById('trophies-display').textContent = trophies;
    const grid = document.getElementById('brawlers-grid');
    grid.innerHTML = '';

    BRAWLERS.forEach(b => {
      const card = document.createElement('div');
      card.className = 'brawler-card' + (b.id === selectedBrawlerId ? ' selected' : '');
      card.innerHTML = `
        <div class="brawler-avatar" style="background:${b.color};">${b.icon}</div>
        <h3>${b.name}</h3>
        <div class="brawler-role">${b.role}</div>
        <div class="brawler-desc">${b.desc}</div>
        <div class="stats-mini">❤️ Vida: ${b.hp} &nbsp;|&nbsp; ⚡ Vel: ${Math.round(b.speed / 2.5)}</div>
      `;
      card.onclick = () => {
        selectedBrawlerId = b.id;
        renderLobby();
      };
      grid.appendChild(card);
    });
  }

  document.getElementById('sound-toggle').onclick = () => {
    soundEnabled = !soundEnabled;
    document.getElementById('sound-toggle').textContent = soundEnabled ? '🔊 Sonido: ON' : '🔇 Sonido: OFF';
  };

  document.getElementById('play-btn').onclick = startMatch;
  document.getElementById('back-lobby-btn').onclick = returnToLobby;
  document.getElementById('exit-match-btn').onclick = returnToLobby;

  function returnToLobby() {
    gameState = 'lobby';
    document.getElementById('hud').style.display = 'none';
    document.getElementById('gameover').style.display = 'none';
    document.getElementById('lobby').style.display = 'flex';
    renderLobby();
  }

  // ==========================================
  // GENERACIÓN DEL MAPA Y ENTIDADES
  // ==========================================
  function createEntity(brawler, x, y, isPlayer, name) {
    return {
      brawler,
      name,
      isPlayer,
      x,
      y,
      vx: 0,
      vy: 0,
      radius: 26,
      angle: 0,
      hp: brawler.hp,
      maxHp: brawler.hp,
      cubes: 0,
      ammo: 3,
      maxAmmo: 3,
      reloadProgress: 0,
      superCharge: 0, // 0 a 100
      lastCombatTime: -10,
      healTimer: 0,
      hitFlash: 0,
      alive: true,
      // Para ráfagas (Flash)
      burstQueue: 0,
      burstTimer: 0,
      burstAngle: 0,
      burstIsSuper: false,
      // Para salto (Titán)
      jumping: false,
      jumpStart: { x: 0, y: 0 },
      jumpTarget: { x: 0, y: 0 },
      jumpProgress: 0,
      // Para IA
      aiState: 'roam',
      aiTargetAngle: Math.random() * Math.PI * 2,
      aiDecisionTimer: 0,
      inBush: false,
      revealedTimer: 0
    };
  }

  function generateMap() {
    walls = [];
    bushes = [];
    crates = [];
    cubes = [];
    projectiles = [];
    particles = [];
    floatingTexts = [];

    const C = WORLD_SIZE / 2;

    // Muros simétricos estilo arena Brawl Stars
    const wallSpecs = [
      // Centro
      { x: C - 180, y: C - 180, w: 90, h: 45 },
      { x: C + 90, y: C - 180, w: 90, h: 45 },
      { x: C - 180, y: C + 135, w: 90, h: 45 },
      { x: C + 90, y: C + 135, w: 90, h: 45 },

      // Anillo medio
      { x: C - 480, y: C - 80, w: 55, h: 160 },
      { x: C + 425, y: C - 80, w: 55, h: 160 },
      { x: C - 80, y: C - 480, w: 160, h: 55 },
      { x: C - 80, y: C + 425, w: 160, h: 55 },

      // Esquinas internas
      { x: 420, y: 420, w: 130, h: 55 },
      { x: 420, y: 420, w: 55, h: 130 },
      { x: WORLD_SIZE - 550, y: 420, w: 130, h: 55 },
      { x: WORLD_SIZE - 475, y: 420, w: 55, h: 130 },
      { x: 420, y: WORLD_SIZE - 475, w: 130, h: 55 },
      { x: 420, y: WORLD_SIZE - 550, w: 55, h: 130 },
      { x: WORLD_SIZE - 550, y: WORLD_SIZE - 475, w: 130, h: 55 },
      { x: WORLD_SIZE - 475, y: WORLD_SIZE - 550, w: 55, h: 130 },

      // Bloques exteriores
      { x: 750, y: 260, w: 120, h: 50 },
      { x: WORLD_SIZE - 870, y: 260, w: 120, h: 50 },
      { x: 750, y: WORLD_SIZE - 310, w: 120, h: 50 },
      { x: WORLD_SIZE - 870, y: WORLD_SIZE - 310, w: 120, h: 50 }
    ];
    walls = wallSpecs;

    // Zonas de arbustos para esconderse
    const bushSpecs = [
      { x: C - 110, y: C - 110, w: 220, h: 220 },
      { x: C - 410, y: C - 320, w: 160, h: 160 },
      { x: C + 250, y: C - 320, w: 160, h: 160 },
      { x: C - 410, y: C + 160, w: 160, h: 160 },
      { x: C + 250, y: C + 160, w: 160, h: 160 },
      { x: 260, y: C - 120, w: 160, h: 240 },
      { x: WORLD_SIZE - 420, y: C - 120, w: 160, h: 240 },
      { x: C - 120, y: 260, w: 240, h: 160 },
      { x: C - 120, y: WORLD_SIZE - 420, w: 240, h: 160 }
    ];
    bushes = bushSpecs;

    // Cajas destructibles (contienen Cubos de Fuerza)
    for (let i = 0; i < 18; i++) {
      let cx, cy, valid;
      for (let tries = 0; tries < 30; tries++) {
        cx = 220 + Math.random() * (WORLD_SIZE - 440);
        cy = 220 + Math.random() * (WORLD_SIZE - 440);
        valid = !collidesAnyWall(cx, cy, 42);
        if (valid) break;
      }
      if (valid) {
        crates.push({
          x: cx - 26,
          y: cy - 26,
          w: 52,
          h: 52,
          hp: 3000,
          maxHp: 3000,
          hitFlash: 0
        });
      }
    }
  }

  function startMatch() {
    document.getElementById('lobby').style.display = 'none';
    document.getElementById('gameover').style.display = 'none';
    document.getElementById('hud').style.display = 'block';

    resizeCanvas();
    generateMap();

    entities = [];
    stormRadius = WORLD_SIZE * 0.72;
    matchTime = 0;
    playerKills = 0;
    playerRank = 10;

    // Puntos de aparición en círculo
    const total = 10;
    const spawnDist = WORLD_SIZE * 0.39;
    const playerSlot = Math.floor(Math.random() * total);
    const shuffledNames = [...BOT_NAMES].sort(() => Math.random() - 0.5);

    for (let i = 0; i < total; i++) {
      const ang = (i / total) * Math.PI * 2;
      let sx = WORLD_SIZE / 2 + Math.cos(ang) * spawnDist;
      let sy = WORLD_SIZE / 2 + Math.sin(ang) * spawnDist;

      // Asegurar que no aparece dentro de un muro
      while (collidesAnyWall(sx, sy, 30)) {
        sx += (WORLD_SIZE / 2 - sx) * 0.1;
        sy += (WORLD_SIZE / 2 - sy) * 0.1;
      }

      if (i === playerSlot) {
        const b = BRAWLERS.find(x => x.id === selectedBrawlerId);
        player = createEntity(b, sx, sy, true, 'Tú');
        entities.push(player);
      } else {
        const b = BRAWLERS[Math.floor(Math.random() * BRAWLERS.length)];
        const bot = createEntity(b, sx, sy, false, shuffledNames[i % shuffledNames.length]);
        entities.push(bot);
      }
    }

    camera.x = player.x - canvas.width / 2;
    camera.y = player.y - canvas.height / 2;

    gameState = 'playing';
    lastTime = performance.now();
    requestAnimationFrame(gameLoop);
  }

  // ==========================================
  // FÍSICA Y COLISIONES
  // ==========================================
  function circleRectCollide(cx, cy, cr, rx, ry, rw, rh) {
    const closestX = Math.max(rx, Math.min(cx, rx + rw));
    const closestY = Math.max(ry, Math.min(cy, ry + rh));
    const dx = cx - closestX;
    const dy = cy - closestY;
    return (dx * dx + dy * dy) < (cr * cr);
  }

  function collidesAnyWall(cx, cy, cr) {
    for (const w of walls) {
      if (circleRectCollide(cx, cy, cr, w.x, w.y, w.w, w.h)) return true;
    }
    return false;
  }

  function resolveRectCollision(entity, rect) {
    const closestX = Math.max(rect.x, Math.min(entity.x, rect.x + rect.w));
    const closestY = Math.max(rect.y, Math.min(entity.y, rect.y + rect.h));
    const dx = entity.x - closestX;
    const dy = entity.y - closestY;
    const distSq = dx * dx + dy * dy;

    if (distSq < entity.radius * entity.radius) {
      const dist = Math.sqrt(distSq);
      if (dist > 0.001) {
        const overlap = entity.radius - dist;
        entity.x += (dx / dist) * overlap;
        entity.y += (dy / dist) * overlap;
      } else {
        // Centro dentro del rectángulo
        const leftPen = entity.x - rect.x;
        const rightPen = (rect.x + rect.w) - entity.x;
        const topPen = entity.y - rect.y;
        const bottomPen = (rect.y + rect.h) - entity.y;
        const minPen = Math.min(leftPen, rightPen, topPen, bottomPen);
        if (minPen === leftPen) entity.x = rect.x - entity.radius;
        else if (minPen === rightPen) entity.x = rect.x + rect.w + entity.radius;
        else if (minPen === topPen) entity.y = rect.y - entity.radius;
        else entity.y = rect.y + rect.h + entity.radius;
      }
    }
  }

  function rectContainsPoint(r, x, y) {
    return x >= r.x && x <= r.x + r.w && y >= r.y && y <= r.y + r.h;
  }

  // ==========================================
  // DISPARO Y HABILIDAD SÚPER
  // ==========================================
  function getDamageMultiplier(ent) {
    return 1 + ent.cubes * 0.12;
  }

  function spawnProjectile(owner, angle, isSuper = false, speedOverride = null, dmgOverride = null, rangeOverride = null, radiusOverride = null) {
    const b = owner.brawler;
    const dmg = (dmgOverride || b.damage) * getDamageMultiplier(owner);
    const spd = speedOverride || b.projSpeed;
    const rng = rangeOverride || b.range;
    const rad = radiusOverride || b.projRadius;

    projectiles.push({
      owner,
      x: owner.x + Math.cos(angle) * (owner.radius + 6),
      y: owner.y + Math.sin(angle) * (owner.radius + 6),
      vx: Math.cos(angle) * spd,
      vy: Math.sin(angle) * spd,
      radius: rad,
      damage: dmg,
      distLeft: rng,
      color: isSuper ? '#ffd43b' : b.accent,
      isSuper,
      knockback: isSuper ? 260 : 0
    });
  }

  function fireAttack(ent, angle) {
    if (!ent.alive || ent.jumping || ent.ammo < 1) return;
    ent.ammo -= 1;
    ent.lastCombatTime = matchTime;
    ent.revealedTimer = 0.8;
    ent.angle = angle;

    const b = ent.brawler;
    if (b.burst) {
      ent.burstQueue = b.pellets;
      ent.burstTimer = 0;
      ent.burstAngle = angle;
      ent.burstIsSuper = false;
    } else {
      for (let i = 0; i < b.pellets; i++) {
        const offset = (i / (b.pellets - 1) - 0.5) * b.spread;
        spawnProjectile(ent, angle + offset, false);
      }
      if (ent.isPlayer) playSound(b.id === 'roco' ? 'shotgun' : 'shoot');
    }
  }

  function fireSuper(ent, angle, targetX = null, targetY = null) {
    if (!ent.alive || ent.jumping || ent.superCharge < 100) return;
    ent.superCharge = 0;
    ent.lastCombatTime = matchTime;
    ent.revealedTimer = 1.0;
    ent.angle = angle;

    const b = ent.brawler;
    if (ent.isPlayer) {
      playSound('super');
      screenShake = 8;
    }
    addFloatingText(ent.x, ent.y - 45, '¡SÚPER!', '#ffd43b', 18);

    if (b.id === 'roco') {
      for (let i = 0; i < 10; i++) {
        const offset = (i / 9 - 0.5) * 0.65;
        spawnProjectile(ent, angle + offset, true, 860, 480, 390, 9);
      }
    } else if (b.id === 'flash') {
      ent.burstQueue = 10;
      ent.burstTimer = 0;
      ent.burstAngle = angle;
      ent.burstIsSuper = true;
    } else if (b.id === 'titan') {
      // Salto sísmico hacia el cursor
      const maxJump = 380;
      let tx = targetX !== null ? targetX : ent.x + Math.cos(angle) * 280;
      let ty = targetY !== null ? targetY : ent.y + Math.sin(angle) * 280;
      const dx = tx - ent.x;
      const dy = ty - ent.y;
      const dist = Math.hypot(dx, dy);
      if (dist > maxJump) {
        tx = ent.x + (dx / dist) * maxJump;
        ty = ent.y + (dy / dist) * maxJump;
      }
      tx = Math.max(40, Math.min(WORLD_SIZE - 40, tx));
      ty = Math.max(40, Math.min(WORLD_SIZE - 40, ty));

      ent.jumping = true;
      ent.jumpStart = { x: ent.x, y: ent.y };
      ent.jumpTarget = { x: tx, y: ty };
      ent.jumpProgress = 0;
    }
  }

  // ==========================================
  // EFECTOS VISUALES
  // ==========================================
  function addParticles(x, y, color, count = 8, speed = 160) {
    for (let i = 0; i < count; i++) {
      const a = Math.random() * Math.PI * 2;
      const s = (0.3 + Math.random() * 0.7) * speed;
      particles.push({
        x, y,
        vx: Math.cos(a) * s,
        vy: Math.sin(a) * s,
        life: 0.25 + Math.random() * 0.25,
        maxLife: 0.5,
        color,
        radius: 3 + Math.random() * 4
      });
    }
  }

  function addFloatingText(x, y, text, color = '#fff', size = 16) {
    floatingTexts.push({
      x, y,
      text,
      color,
      size,
      life: 0.85,
      vy: -45
    });
  }

  // ==========================================
  // INTELIGENCIA ARTIFICIAL DE BOTS
  // ==========================================
  function updateBotAI(bot, dt) {
    bot.aiDecisionTimer -= dt;

    // Verificar tormenta tóxica
    const distCenter = Math.hypot(bot.x - stormCenter.x, bot.y - stormCenter.y);
    if (distCenter > stormRadius - 120) {
      bot.aiTargetAngle = Math.atan2(stormCenter.y - bot.y, stormCenter.x - bot.x);
      bot.aiDecisionTimer = 0.4;
    }

    // Buscar enemigo visible cercano
    let nearestEnemy = null;
    let nearestEnemyDist = 580;
    for (const other of entities) {
      if (other === bot || !other.alive || other.jumping) continue;
      const d = Math.hypot(other.x - bot.x, other.y - bot.y);
      // Si el enemigo está en un arbusto y no disparó recientemente, cuesta verlo de lejos
      if (other.inBush && other.revealedTimer <= 0 && d > 170) continue;
      if (d < nearestEnemyDist) {
        nearestEnemyDist = d;
        nearestEnemy = other;
      }
    }

    // Buscar cubo cercano
    let nearestCube = null;
    let nearestCubeDist = 360;
    for (const c of cubes) {
      const d = Math.hypot(c.x - bot.x, c.y - bot.y);
      if (d < nearestCubeDist) {
        nearestCubeDist = d;
        nearestCube = c;
      }
    }

    // Buscar caja cercana
    let nearestCrate = null;
    let nearestCrateDist = 320;
    for (const cr of crates) {
      const cx = cr.x + cr.w / 2;
      const cy = cr.y + cr.h / 2;
      const d = Math.hypot(cx - bot.x, cy - bot.y);
      if (d < nearestCrateDist) {
        nearestCrateDist = d;
        nearestCrate = { x: cx, y: cy };
      }
    }

    let moveAngle = bot.aiTargetAngle;
    let moving = true;

    if (distCenter > stormRadius - 100) {
      // Huir de la tormenta es prioridad
      moveAngle = Math.atan2(stormCenter.y - bot.y, stormCenter.x - bot.x);
    } else if (nearestCube) {
      moveAngle = Math.atan2(nearestCube.y - bot.y, nearestCube.x - bot.x);
    } else if (nearestEnemy) {
      const angleToEnemy = Math.atan2(nearestEnemy.y - bot.y, nearestEnemy.x - bot.x);
      bot.angle = angleToEnemy;

      // Huir si tiene poca vida
      if (bot.hp < bot.maxHp * 0.28) {
        moveAngle = angleToEnemy + Math.PI;
      } else if (nearestEnemyDist < bot.brawler.range * 0.55) {
        // Mantener distancia ideal según rol
        moveAngle = angleToEnemy + (bot.brawler.id === 'titan' ? 0 : Math.PI * 0.65);
      } else {
        moveAngle = angleToEnemy + Math.sin(matchTime * 2 + bot.x) * 0.4;
      }

      // Disparar o usar Súper
      if (bot.superCharge >= 100 && nearestEnemyDist < bot.brawler.range + 80) {
        fireSuper(bot, angleToEnemy, nearestEnemy.x, nearestEnemy.y);
      } else if (bot.ammo >= 1 && nearestEnemyDist < bot.brawler.range + 30 && Math.random() < 0.08) {
        fireAttack(bot, angleToEnemy + (Math.random() - 0.5) * 0.14);
      }
    } else if (nearestCrate) {
      const angCrate = Math.atan2(nearestCrate.y - bot.y, nearestCrate.x - bot.x);
      moveAngle = angCrate;
      if (nearestCrateDist < bot.brawler.range * 0.85 && bot.ammo >= 1 && Math.random() < 0.06) {
        fireAttack(bot, angCrate);
      }
    } else if (bot.aiDecisionTimer <= 0) {
      bot.aiTargetAngle += (Math.random() - 0.5) * 2.2;
      bot.aiDecisionTimer = 1.0 + Math.random() * 1.5;
      moveAngle = bot.aiTargetAngle;
    }

    if (moving) {
      bot.vx = Math.cos(moveAngle) * bot.brawler.speed * 0.88;
      bot.vy = Math.sin(moveAngle) * bot.brawler.speed * 0.88;
      if (!nearestEnemy) bot.angle = moveAngle;
    }
  }

  // ==========================================
  // BUCLE PRINCIPAL DE ACTUALIZACIÓN
  // ==========================================
  function update(dt) {
    matchTime += dt;

    // Reducir tormenta progresivamente
    if (stormRadius > minStormRadius) {
      stormRadius = Math.max(minStormRadius, stormRadius - 14 * dt);
    }

    if (screenShake > 0) screenShake = Math.max(0, screenShake - 30 * dt);

    // Actualizar entidades
    for (const ent of entities) {
      if (!ent.alive) continue;

      if (ent.hitFlash > 0) ent.hitFlash -= dt;
      if (ent.revealedTimer > 0) ent.revealedTimer -= dt;

      // Recarga de munición
      if (ent.ammo < ent.maxAmmo) {
        ent.reloadProgress += dt / ent.brawler.reloadTime;
        if (ent.reloadProgress >= 1) {
          ent.ammo += 1;
          ent.reloadProgress = ent.ammo < ent.maxAmmo ? ent.reloadProgress - 1 : 0;
        }
      }

      // Autocuración estilo Brawl Stars (si no dispara ni recibe daño en 3 segundos)
      if (matchTime - ent.lastCombatTime > 3.0 && ent.hp < ent.maxHp) {
        ent.healTimer += dt;
        if (ent.healTimer >= 0.5) {
          ent.healTimer = 0;
          const healAmt = Math.round(ent.maxHp * 0.12);
          ent.hp = Math.min(ent.maxHp, ent.hp + healAmt);
          addFloatingText(ent.x, ent.y - 30, '+' + healAmt, '#51cf66', 14);
        }
      }

      // Ráfaga secuencial (Flash)
      if (ent.burstQueue > 0) {
        ent.burstTimer -= dt;
        if (ent.burstTimer <= 0) {
          ent.burstTimer = 0.055;
          ent.burstQueue -= 1;
          const spread = (Math.random() - 0.5) * (ent.burstIsSuper ? 0.12 : 0.06);
          spawnProjectile(
            ent,
            ent.burstAngle + spread,
            ent.burstIsSuper,
            ent.burstIsSuper ? 1100 : null,
            ent.burstIsSuper ? 450 : null,
            ent.burstIsSuper ? 680 : null,
            ent.burstIsSuper ? 8 : null
          );
          if (ent.isPlayer) playSound('shoot');
        }
      }

      // Salto sísmico de Titán
      if (ent.jumping) {
        ent.jumpProgress += dt * 2.1;
        if (ent.jumpProgress >= 1) {
          ent.jumping = false;
          ent.x = ent.jumpTarget.x;
          ent.y = ent.jumpTarget.y;
          // Sacar de muros si aterrizó encima
          for (const w of walls) resolveRectCollision(ent, w);

          // Daño en área al caer
          addParticles(ent.x, ent.y, '#ffd43b', 20, 260);
          if (ent.isPlayer) screenShake = 12;
          playSound('shotgun');

          for (const other of entities) {
            if (other === ent || !other.alive || other.jumping) continue;
            const d = Math.hypot(other.x - ent.x, other.y - ent.y);
            if (d < 145) {
              const dmg = Math.round(1350 * getDamageMultiplier(ent));
              damageEntity(other, dmg, ent);
              const ka = Math.atan2(other.y - ent.y, other.x - ent.x);
              other.x += Math.cos(ka) * 55;
              other.y += Math.sin(ka) * 55;
            }
          }
          for (let i = crates.length - 1; i >= 0; i--) {
            const cr = crates[i];
            const d = Math.hypot((cr.x + cr.w / 2) - ent.x, (cr.y + cr.h / 2) - ent.y);
            if (d < 145) damageCrate(cr, i, 1400);
          }
        } else {
          ent.x = ent.jumpStart.x + (ent.jumpTarget.x - ent.jumpStart.x) * ent.jumpProgress;
          ent.y = ent.jumpStart.y + (ent.jumpTarget.y - ent.jumpStart.y) * ent.jumpProgress;
        }
        continue;
      }

      // Movimiento Jugador vs Bot
      if (ent.isPlayer) {
        let mx = 0, my = 0;
        if (keys['KeyW'] || keys['ArrowUp']) my -= 1;
        if (keys['KeyS'] || keys['ArrowDown']) my += 1;
        if (keys['KeyA'] || keys['ArrowLeft']) mx -= 1;
        if (keys['KeyD'] || keys['ArrowRight']) mx += 1;

        if (mx !== 0 || my !== 0) {
          const len = Math.hypot(mx, my);
          ent.vx = (mx / len) * ent.brawler.speed;
          ent.vy = (my / len) * ent.brawler.speed;
        } else {
          ent.vx = 0;
          ent.vy = 0;
        }

        const worldMouseX = mouse.x + camera.x;
        const worldMouseY = mouse.y + camera.y;
        ent.angle = Math.atan2(worldMouseY - ent.y, worldMouseX - ent.x);

        if (mouse.down && ent.ammo >= 1 && ent.burstQueue === 0) {
          fireAttack(ent, ent.angle);
        }
      } else {
        updateBotAI(ent, dt);
      }

      // Aplicar velocidad
      ent.x += ent.vx * dt;
      ent.y += ent.vy * dt;

      // Límites del mapa
      ent.x = Math.max(ent.radius, Math.min(WORLD_SIZE - ent.radius, ent.x));
      ent.y = Math.max(ent.radius, Math.min(WORLD_SIZE - ent.radius, ent.y));

      // Colisión con muros y cajas
      for (const w of walls) resolveRectCollision(ent, w);
      for (const cr of crates) resolveRectCollision(ent, cr);

      // Comprobar si está en arbusto
      ent.inBush = bushes.some(b => rectContainsPoint(b, ent.x, ent.y));

      // Recoger Cubos de Fuerza
      for (let i = cubes.length - 1; i >= 0; i--) {
        const cb = cubes[i];
        if (Math.hypot(cb.x - ent.x, cb.y - ent.y) < ent.radius + 18) {
          ent.cubes += 1;
          ent.maxHp += 400;
          ent.hp += 400;
          if (ent.isPlayer) playSound('cube');
          addFloatingText(ent.x, ent.y - 35, '+400 ❤️ +12% ⚔️', '#8ce99a', 15);
          cubes.splice(i, 1);
        }
      }

      // Daño por Tormenta Tóxica
      const distStorm = Math.hypot(ent.x - stormCenter.x, ent.y - stormCenter.y);
      if (distStorm > stormRadius) {
        ent.stormTick = (ent.stormTick || 0) + dt;
        if (ent.stormTick >= 0.8) {
          ent.stormTick = 0;
          damageEntity(ent, 650, null);
        }
      }
    }

    // Colisión suave entre entidades
    for (let i = 0; i < entities.length; i++) {
      for (let j = i + 1; j < entities.length; j++) {
        const a = entities[i];
        const b = entities[j];
        if (!a.alive || !b.alive || a.jumping || b.jumping) continue;
        const dx = b.x - a.x;
        const dy = b.y - a.y;
        const dist = Math.hypot(dx, dy);
        const minDist = a.radius + b.radius;
        if (dist < minDist && dist > 0.01) {
          const push = (minDist - dist) * 0.5;
          a.x -= (dx / dist) * push;
          a.y -= (dy / dist) * push;
          b.x += (dx / dist) * push;
          b.y += (dy / dist) * push;
        }
      }
    }

    // Actualizar proyectiles
    for (let i = projectiles.length - 1; i >= 0; i--) {
      const p = projectiles[i];
      const stepX = p.vx * dt;
      const stepY = p.vy * dt;
      p.x += stepX;
      p.y += stepY;
      p.distLeft -= Math.hypot(stepX, stepY);

      let remove = p.distLeft <= 0 || p.x < 0 || p.x > WORLD_SIZE || p.y < 0 || p.y > WORLD_SIZE;

      // Impacto contra muros
      if (!remove) {
        for (const w of walls) {
          if (circleRectCollide(p.x, p.y, p.radius, w.x, w.y, w.w, w.h)) {
            addParticles(p.x, p.y, p.color, 4, 90);
            remove = true;
            break;
          }
        }
      }

      // Impacto contra cajas
      if (!remove) {
        for (let ci = crates.length - 1; ci >= 0; ci--) {
          const cr = crates[ci];
          if (circleRectCollide(p.x, p.y, p.radius, cr.x, cr.y, cr.w, cr.h)) {
            damageCrate(cr, ci, p.damage);
            addParticles(p.x, p.y, '#ffd8a8', 5, 110);
            remove = true;
            break;
          }
        }
      }

      // Impacto contra enemigos
      if (!remove) {
        for (const ent of entities) {
          if (!ent.alive || ent === p.owner || ent.jumping) continue;
          if (Math.hypot(ent.x - p.x, ent.y - p.y) < ent.radius + p.radius) {
            damageEntity(ent, Math.round(p.damage), p.owner);
            if (!p.isSuper && p.owner.alive) {
              p.owner.superCharge = Math.min(100, p.owner.superCharge + 14);
            }
            if (p.knockback > 0) {
              const ka = Math.atan2(p.vy, p.vx);
              ent.x += Math.cos(ka) * 20;
              ent.y += Math.sin(ka) * 20;
            }
            addParticles(p.x, p.y, p.color, 6, 130);
            if (p.owner.isPlayer) playSound('hit');
            remove = true;
            break;
          }
        }
      }

      if (remove) projectiles.splice(i, 1);
    }

    // Flash de cajas
    for (const cr of crates) {
      if (cr.hitFlash > 0) cr.hitFlash -= dt;
    }

    // Partículas
    for (let i = particles.length - 1; i >= 0; i--) {
      const pt = particles[i];
      pt.x += pt.vx * dt;
      pt.y += pt.vy * dt;
      pt.life -= dt;
      if (pt.life <= 0) particles.splice(i, 1);
    }

    // Textos flotantes
    for (let i = floatingTexts.length - 1; i >= 0; i--) {
      const ft = floatingTexts[i];
      ft.y += ft.vy * dt;
      ft.life -= dt;
      if (ft.life <= 0) floatingTexts.splice(i, 1);
    }

    // Cámara suave centrada en el jugador
    if (player) {
      const targetCamX = player.x - canvas.width / 2;
      const targetCamY = player.y - canvas.height / 2;
      camera.x += (targetCamX - camera.x) * Math.min(1, 10 * dt);
      camera.y += (targetCamY - camera.y) * Math.min(1, 10 * dt);
    }

    updateHUD();
    checkMatchEnd();
  }

  function damageCrate(cr, index, dmg) {
    cr.hp -= Math.round(dmg);
    cr.hitFlash = 0.1;
    addFloatingText(cr.x + cr.w / 2, cr.y, '-' + Math.round(dmg), '#ffd8a8', 13);
    if (cr.hp <= 0) {
      addParticles(cr.x + cr.w / 2, cr.y + cr.h / 2, '#d9480f', 12, 180);
      cubes.push({
        x: cr.x + cr.w / 2,
        y: cr.y + cr.h / 2,
        bob: Math.random() * 6
      });
      crates.splice(index, 1);
    }
  }

  function damageEntity(target, dmg, attacker) {
    if (!target.alive) return;
    target.hp -= dmg;
    target.hitFlash = 0.12;
    target.lastCombatTime = matchTime;
    target.revealedTimer = 0.7;
    addFloatingText(target.x, target.y - 32, '-' + dmg, '#ff6b6b', 16);

    if (target.hp <= 0) {
      target.hp = 0;
      target.alive = false;
      addParticles(target.x, target.y, target.brawler.color, 22, 240);
      playSound('kill');

      // Soltar cubos al morir
      const dropCount = Math.max(1, Math.floor((target.cubes + 1) / 2));
      for (let i = 0; i < dropCount; i++) {
        cubes.push({
          x: target.x + (Math.random() - 0.5) * 40,
          y: target.y + (Math.random() - 0.5) * 40,
          bob: Math.random() * 6
        });
      }

      if (attacker && attacker.isPlayer) {
        playerKills += 1;
        screenShake = 8;
        addFloatingText(attacker.x, attacker.y - 55, '¡ELIMINADO!', '#ffd43b', 18);
      }

      const aliveNow = entities.filter(e => e.alive).length;
      if (target.isPlayer) {
        playerRank = aliveNow + 1;
        endMatch(false);
      } else if (aliveNow === 1 && player.alive) {
        playerRank = 1;
        endMatch(true);
      }
    }
  }

  function checkMatchEnd() {
    if (gameState !== 'playing') return;
    const alive = entities.filter(e => e.alive);
    if (alive.length === 1 && alive[0].isPlayer) {
      playerRank = 1;
      endMatch(true);
    }
  }

  function endMatch(victory) {
    gameState = 'gameover';
    const trophyDelta = Math.max(-4, (6 - playerRank) * 2 + playerKills);
    trophies = Math.max(0, trophies + trophyDelta);
    localStorage.setItem('fgbattle_trophies', trophies);

    document.getElementById('hud').style.display = 'none';
    const go = document.getElementById('gameover');
    go.style.display = 'flex';

    const titleEl = document.getElementById('result-title');
    if (victory) {
      titleEl.textContent = '¡VICTORIA MAGISTRAL!';
      titleEl.style.color = '#ffd52b';
    } else if (playerRank <= 4) {
      titleEl.textContent = '¡BUEN PUESTO!';
      titleEl.style.color = '#74c0fc';
    } else {
      titleEl.textContent = 'ELIMINADO';
      titleEl.style.color = '#ff6b6b';
    }

    document.getElementById('result-rank').textContent = `Puesto #${playerRank} de 10`;
    document.getElementById('result-trophies').textContent = (trophyDelta >= 0 ? '+' : '') + trophyDelta;
    document.getElementById('result-kills').textContent = playerKills;
    document.getElementById('result-cubes').textContent = player ? player.cubes : 0;
  }

  // ==========================================
  // ACTUALIZACIÓN DEL HUD
  // ==========================================
  function updateHUD() {
    if (!player) return;
    const aliveCount = entities.filter(e => e.alive).length;
    document.getElementById('alive-count').textContent = aliveCount;
    document.getElementById('cubes-count').textContent = player.cubes;
    document.getElementById('kills-count').textContent = playerKills;

    const hpPct = Math.max(0, (player.hp / player.maxHp) * 100);
    document.getElementById('hp-fill-hud').style.width = hpPct + '%';
    document.getElementById('hp-text-hud').textContent = `${player.hp} / ${player.maxHp}`;

    for (let i = 0; i < 3; i++) {
      const slot = document.getElementById('ammo-' + i);
      if (i < player.ammo) {
        slot.style.width = '100%';
        slot.style.background = '#ff922b';
      } else if (i === player.ammo) {
        slot.style.width = (player.reloadProgress * 100) + '%';
        slot.style.background = '#ffd8a8';
      } else {
        slot.style.width = '0%';
      }
    }

    const sc = Math.round(player.superCharge);
    document.getElementById('super-fill').style.height = sc + '%';
    document.getElementById('super-label').innerHTML = sc >= 100 ? '¡LISTA!<br>ESPACIO' : `SÚPER<br>${sc}%`;
    document.getElementById('super-circle').classList.toggle('ready', sc >= 100);
  }

  // ==========================================
  // RENDERIZADO EN CANVAS
  // ==========================================
  function render() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    ctx.save();
    const shakeX = screenShake > 0 ? (Math.random() - 0.5) * screenShake : 0;
    const shakeY = screenShake > 0 ? (Math.random() - 0.5) * screenShake : 0;
    ctx.translate(-camera.x + shakeX, -camera.y + shakeY);

    // 1. Suelo del desierto/arena estilo Brawl Stars
    ctx.fillStyle = '#d9a45b';
    ctx.fillRect(0, 0, WORLD_SIZE, WORLD_SIZE);

    // Cuadrícula sutil del suelo
    ctx.strokeStyle = 'rgba(130, 82, 30, 0.16)';
    ctx.lineWidth = 2;
    const tile = 100;
    const startX = Math.max(0, Math.floor(camera.x / tile) * tile);
    const endX = Math.min(WORLD_SIZE, camera.x + canvas.width + tile);
    const startY = Math.max(0, Math.floor(camera.y / tile) * tile);
    const endY = Math.min(WORLD_SIZE, camera.y + canvas.height + tile);

    ctx.beginPath();
    for (let x = startX; x <= endX; x += tile) {
      ctx.moveTo(x, startY);
      ctx.lineTo(x, endY);
    }
    for (let y = startY; y <= endY; y += tile) {
      ctx.moveTo(startX, y);
      ctx.lineTo(endX, y);
    }
    ctx.stroke();

    // Borde exterior de la arena
    ctx.strokeStyle = '#5c330a';
    ctx.lineWidth = 14;
    ctx.strokeRect(0, 0, WORLD_SIZE, WORLD_SIZE);

    // 2. Arbustos (capa inferior)
    for (const b of bushes) {
      ctx.fillStyle = '#2b8a3e';
      ctx.fillRect(b.x, b.y, b.w, b.h);
      ctx.strokeStyle = '#1b5e20';
      ctx.lineWidth = 4;
      ctx.strokeRect(b.x, b.y, b.w, b.h);

      // Detalles de hojas
      ctx.fillStyle = '#40c057';
      for (let hx = b.x + 25; hx < b.x + b.w - 15; hx += 45) {
        for (let hy = b.y + 25; hy < b.y + b.h - 15; hy += 45) {
          ctx.beginPath();
          ctx.arc(hx, hy, 12, 0, Math.PI * 2);
          ctx.fill();
        }
      }
    }

    // 3. Cubos de Fuerza
    for (const cb of cubes) {
      const yOff = Math.sin(matchTime * 5 + cb.bob) * 4;
      ctx.fillStyle = 'rgba(0,0,0,0.3)';
      ctx.beginPath();
      ctx.ellipse(cb.x, cb.y + 14, 14, 6, 0, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = '#40c057';
      ctx.strokeStyle = '#000';
      ctx.lineWidth = 3;
      ctx.fillRect(cb.x - 13, cb.y - 13 + yOff, 26, 26);
      ctx.strokeRect(cb.x - 13, cb.y - 13 + yOff, 26, 26);

      ctx.fillStyle = '#d3f9d8';
      ctx.fillRect(cb.x - 6, cb.y - 6 + yOff, 12, 12);
    }

    // 4. Cajas destructibles
    for (const cr of crates) {
      // Sombra
      ctx.fillStyle = 'rgba(0,0,0,0.28)';
      ctx.fillRect(cr.x + 5, cr.y + 8, cr.w, cr.h);

      ctx.fillStyle = cr.hitFlash > 0 ? '#fff' : '#b5651d';
      ctx.strokeStyle = '#000';
      ctx.lineWidth = 3;
      ctx.fillRect(cr.x, cr.y, cr.w, cr.h);
      ctx.strokeRect(cr.x, cr.y, cr.w, cr.h);

      // Cruz de madera
      if (cr.hitFlash <= 0) {
        ctx.strokeStyle = '#7f4410';
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.moveTo(cr.x + 6, cr.y + 6);
        ctx.lineTo(cr.x + cr.w - 6, cr.y + cr.h - 6);
        ctx.moveTo(cr.x + cr.w - 6, cr.y + 6);
        ctx.lineTo(cr.x + 6, cr.y + cr.h - 6);
        ctx.stroke();
      }

      // Barra de vida de la caja si está dañada
      if (cr.hp < cr.maxHp) {
        ctx.fillStyle = '#000';
        ctx.fillRect(cr.x, cr.y - 12, cr.w, 7);
        ctx.fillStyle = '#ff922b';
        ctx.fillRect(cr.x + 1, cr.y - 11, (cr.w - 2) * (cr.hp / cr.maxHp), 5);
      }
    }

    // 5. Muros (con efecto 2.5D estilo Brawl Stars)
    for (const w of walls) {
      ctx.fillStyle = 'rgba(0,0,0,0.3)';
      ctx.fillRect(w.x + 6, w.y + 10, w.w, w.h);

      // Base frontal
      ctx.fillStyle = '#6c4f3d';
      ctx.fillRect(w.x, w.y, w.w, w.h);
      // Cara superior
      ctx.fillStyle = '#9c7a65';
      ctx.fillRect(w.x, w.y, w.w, w.h - 10);

      ctx.strokeStyle = '#000';
      ctx.lineWidth = 3;
      ctx.strokeRect(w.x, w.y, w.w, w.h);
    }

    // 6. Guía de apuntado del jugador (estilo Brawl Stars)
    if (player && player.alive && !player.jumping) {
      ctx.save();
      ctx.translate(player.x, player.y);
      ctx.rotate(player.angle);
      const b = player.brawler;

      if (b.id === 'roco') {
        ctx.fillStyle = 'rgba(255, 255, 255, 0.14)';
        ctx.beginPath();
        ctx.moveTo(0, 0);
        ctx.arc(0, 0, b.range, -b.spread * 0.55, b.spread * 0.55);
        ctx.closePath();
        ctx.fill();
      } else {
        ctx.fillStyle = 'rgba(255, 255, 255, 0.16)';
        ctx.fillRect(0, -10, b.range, 20);
      }
      ctx.restore();
    }

    // 7. Entidades (Brawlers)
    for (const ent of entities) {
      if (!ent.alive) continue;

      // Ocultar bots dentro de arbustos si no están cerca ni disparando
      if (!ent.isPlayer && ent.inBush && ent.revealedTimer <= 0) {
        const distToPlayer = player ? Math.hypot(ent.x - player.x, ent.y - player.y) : 999;
        if (distToPlayer > 170) continue;
      }

      const jumpScale = ent.jumping ? 1 + Math.sin(ent.jumpProgress * Math.PI) * 0.75 : 1;
      const alpha = (ent.inBush && ent.isPlayer) ? 0.55 : 1;

      ctx.save();
      ctx.globalAlpha = alpha;

      // Sombra
      ctx.fillStyle = 'rgba(0,0,0,0.32)';
      ctx.beginPath();
      ctx.ellipse(ent.x, ent.y + ent.radius * 0.85, ent.radius * 0.85, ent.radius * 0.35, 0, 0, Math.PI * 2);
      ctx.fill();

      ctx.translate(ent.x, ent.y);
      ctx.scale(jumpScale, jumpScale);

      // Aro indicador inferior (Verde jugador, Rojo rival, Amarillo si tiene Súper)
      ctx.strokeStyle = ent.superCharge >= 100 ? '#ffd43b' : (ent.isPlayer ? '#51cf66' : '#ff6b6b');
      ctx.lineWidth = 4;
      ctx.beginPath();
      ctx.arc(0, 0, ent.radius + 5, 0, Math.PI * 2);
      ctx.stroke();

      // Cañón / Dirección
      ctx.save();
      ctx.rotate(ent.angle);
      ctx.fillStyle = '#343a40';
      ctx.strokeStyle = '#000';
      ctx.lineWidth = 3;
      ctx.fillRect(10, -8, 22, 16);
      ctx.strokeRect(10, -8, 22, 16);
      ctx.restore();

      // Cuerpo
      ctx.fillStyle = ent.hitFlash > 0 ? '#fff' : ent.brawler.color;
      ctx.strokeStyle = '#000';
      ctx.lineWidth = 4;
      ctx.beginPath();
      ctx.arc(0, 0, ent.radius, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      // Icono central
      ctx.font = '22px sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText(ent.brawler.icon, 0, 2);

      ctx.restore();

      // Barras sobre la cabeza (no escalan con el salto)
      if (!ent.jumping) {
        // Nombre y cubos
        ctx.font = 'bold 13px sans-serif';
        ctx.textAlign = 'center';
        ctx.fillStyle = '#000';
        ctx.fillText(ent.name + (ent.cubes > 0 ? ` ⚡${ent.cubes}` : ''), ent.x + 1, ent.y - 47);
        ctx.fillStyle = ent.isPlayer ? '#8ce99a' : '#fff';
        ctx.fillText(ent.name + (ent.cubes > 0 ? ` ⚡${ent.cubes}` : ''), ent.x, ent.y - 48);

        // Barra de vida
        const bw = 64;
        const bh = 9;
        ctx.fillStyle = '#000';
        ctx.fillRect(ent.x - bw / 2 - 1, ent.y - 42, bw + 2, bh + 2);
        ctx.fillStyle = ent.isPlayer ? '#51cf66' : '#ff6b6b';
        ctx.fillRect(ent.x - bw / 2, ent.y - 41, bw * (ent.hp / ent.maxHp), bh);

        // Mini barra de munición solo para el jugador
        if (ent.isPlayer) {
          for (let a = 0; a < 3; a++) {
            const ax = ent.x - bw / 2 + a * 22;
            ctx.fillStyle = '#000';
            ctx.fillRect(ax, ent.y - 30, 20, 5);
            if (a < ent.ammo) {
              ctx.fillStyle = '#ff922b';
              ctx.fillRect(ax + 1, ent.y - 29, 18, 3);
            } else if (a === ent.ammo) {
              ctx.fillStyle = '#ffd8a8';
              ctx.fillRect(ax + 1, ent.y - 29, 18 * ent.reloadProgress, 3);
            }
          }
        }
      }
    }

    // 8. Proyectiles
    for (const p of projectiles) {
      ctx.fillStyle = p.color;
      ctx.strokeStyle = '#000';
      ctx.lineWidth = 2.5;
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();
    }

    // 9. Partículas
    for (const pt of particles) {
      ctx.globalAlpha = Math.max(0, pt.life / pt.maxLife);
      ctx.fillStyle = pt.color;
      ctx.beginPath();
      ctx.arc(pt.x, pt.y, pt.radius, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.globalAlpha = 1;

    // 10. Tormenta tóxica (nube verde venenosa exterior)
    ctx.save();
    ctx.beginPath();
    ctx.rect(-1000, -1000, WORLD_SIZE + 2000, WORLD_SIZE + 2000);
    ctx.arc(stormCenter.x, stormCenter.y, stormRadius, 0, Math.PI * 2, true);
    ctx.fillStyle = 'rgba(43, 138, 62, 0.48)';
    ctx.fill();

    ctx.strokeStyle = '#69db7c';
    ctx.lineWidth = 6;
    ctx.beginPath();
    ctx.arc(stormCenter.x, stormCenter.y, stormRadius, 0, Math.PI * 2);
    ctx.stroke();
    ctx.restore();

    // 11. Textos flotantes (daño, curación, cubos)
    for (const ft of floatingTexts) {
      ctx.globalAlpha = Math.min(1, ft.life * 1.5);
      ctx.font = `900 ${ft.size}px sans-serif`;
      ctx.textAlign = 'center';
      ctx.strokeStyle = '#000';
      ctx.lineWidth = 4;
      ctx.strokeText(ft.text, ft.x, ft.y);
      ctx.fillStyle = ft.color;
      ctx.fillText(ft.text, ft.x, ft.y);
    }
    ctx.globalAlpha = 1;

    ctx.restore();
  }

  function gameLoop(now) {
    if (gameState !== 'playing') return;
    const dt = Math.min(0.05, (now - lastTime) / 1000);
    lastTime = now;

    update(dt);
    render();
    requestAnimationFrame(gameLoop);
  }

  // ==========================================
  // EVENTOS DE ENTRADA Y PANTALLA
  // ==========================================
  function resizeCanvas() {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
  }
  window.addEventListener('resize', resizeCanvas);

  window.addEventListener('keydown', e => {
    keys[e.code] = true;
    if (gameState === 'playing' && (e.code === 'Space' || e.code === 'KeyQ' || e.code === 'KeyE')) {
      e.preventDefault();
      if (player) {
        const wx = mouse.x + camera.x;
        const wy = mouse.y + camera.y;
        fireSuper(player, player.angle, wx, wy);
      }
    }
  });

  window.addEventListener('keyup', e => {
    keys[e.code] = false;
  });

  canvas.addEventListener('mousemove', e => {
    const rect = canvas.getBoundingClientRect();
    mouse.x = e.clientX - rect.left;
    mouse.y = e.clientY - rect.top;
  });

  canvas.addEventListener('mousedown', e => {
    if (gameState !== 'playing') return;
    if (e.button === 0) {
      mouse.down = true;
      if (player && player.ammo >= 1 && player.burstQueue === 0) {
        fireAttack(player, player.angle);
      }
    } else if (e.button === 2 && player) {
      const wx = mouse.x + camera.x;
      const wy = mouse.y + camera.y;
      fireSuper(player, player.angle, wx, wy);
    }
  });

  window.addEventListener('mouseup', e => {
    if (e.button === 0) mouse.down = false;
  });

  canvas.addEventListener('contextmenu', e => e.preventDefault());

  // Arrancar lobby
  resizeCanvas();
  renderLobby();
})();
</script>
</body>
</html>
