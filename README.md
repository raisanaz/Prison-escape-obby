<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🏚️ Prison Escape Obby - Roblox Style</title>
    <style>
        :root {
            --bg: #1a1a2e;
            --panel: #16213e;
            --accent: #e94560;
            --gold: #f0c040;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: var(--bg);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            font-family: 'Segoe UI', 'Arial', sans-serif;
            flex-direction: column;
            overflow-y: auto;
            padding: 10px;
            user-select: none;
            -webkit-user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        .game-wrapper {
            background: #0d1117;
            border-radius: 20px;
            padding: 15px;
            box-shadow: 0 0 60px rgba(233, 68, 96, 0.3), 0 0 0 3px #2a2a3a;
            position: relative;
        }

        .game-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 8px 16px;
            margin-bottom: 6px;
            background: var(--panel);
            border-radius: 12px;
            color: #fff;
            font-weight: bold;
            font-size: 14px;
            gap: 15px;
            flex-wrap: wrap;
        }

        .game-header .stat {
            display: flex;
            align-items: center;
            gap: 6px;
            white-space: nowrap;
        }
        .stat-icon {
            font-size: 18px;
        }
        .stat-value {
            color: var(--gold);
            font-size: 16px;
            min-width: 28px;
            text-align: center;
        }
        .stat-label {
            color: #aaa;
            font-size: 11px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        canvas {
            display: block;
            border-radius: 10px;
            cursor: pointer;
            max-width: 100%;
            height: auto;
            border: 2px solid #333;
        }

        .mobile-controls {
            display: none;
            justify-content: space-between;
            align-items: center;
            margin-top: 10px;
            gap: 10px;
            padding: 0 5px;
        }

        .ctrl-btn {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            border: 3px solid #555;
            background: rgba(30, 30, 50, 0.9);
            color: #fff;
            font-size: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.1s;
            -webkit-tap-highlight-color: transparent;
            touch-action: manipulation;
        }
        .ctrl-btn:active {
            background: rgba(233, 68, 96, 0.6);
            border-color: var(--accent);
            transform: scale(0.9);
            box-shadow: 0 0 20px rgba(233, 68, 96, 0.5);
        }
        .jump-btn {
            width: 80px;
            height: 80px;
            background: rgba(233, 68, 96, 0.3);
            border-color: var(--accent);
            font-size: 30px;
            font-weight: bold;
            letter-spacing: 1px;
        }
        .jump-btn:active {
            background: rgba(233, 68, 96, 0.8);
            box-shadow: 0 0 30px rgba(233, 68, 96, 0.8);
        }
        .dpad {
            display: flex;
            gap: 8px;
        }

        .instructions {
            color: #888;
            text-align: center;
            margin-top: 8px;
            font-size: 12px;
            letter-spacing: 1px;
        }
        .instructions span {
            color: var(--accent);
            font-weight: bold;
        }

        @media (max-width: 850px) {
            .mobile-controls {
                display: flex;
            }
            .game-header {
                font-size: 11px;
                padding: 6px 10px;
                gap: 8px;
            }
            .game-wrapper {
                padding: 8px;
                border-radius: 14px;
            }
            canvas {
                border-radius: 8px;
            }
        }
    </style>
</head>
<body>

    <div class="game-wrapper">
        <!-- Header Stats -->
        <div class="game-header">
            <div class="stat">
                <span class="stat-icon">💀</span>
                <span class="stat-label">Mati</span>
                <span class="stat-value" id="deathCount">0</span>
            </div>
            <div class="stat">
                <span class="stat-icon">🚩</span>
                <span class="stat-label">Checkpoint</span>
                <span class="stat-value" id="cpDisplay">0</span>
            </div>
            <div class="stat">
                <span class="stat-icon">⏱️</span>
                <span class="stat-label">Waktu</span>
                <span class="stat-value" id="timerDisplay">0s</span>
            </div>
            <div class="stat">
                <span class="stat-icon">🔑</span>
                <span class="stat-label">Progress</span>
                <span class="stat-value" id="progressDisplay">0%</span>
            </div>
        </div>

        <!-- Game Canvas -->
        <canvas id="gameCanvas" width="800" height="480"></canvas>

        <!-- Mobile Controls -->
        <div class="mobile-controls" id="mobileControls">
            <div class="dpad">
                <button class="ctrl-btn" id="btnLeft" title="Kiri">◀</button>
                <button class="ctrl-btn" id="btnRight" title="Kanan">▶</button>
            </div>
            <button class="ctrl-btn jump-btn" id="btnJump" title="Lompat">LOMPAT</button>
        </div>

        <div class="instructions">
            🎮 <span>WASD</span> atau <span>Panah</span> untuk bergerak &nbsp;|&nbsp;
            <span>SPACE</span> / <span>W</span> / <span>↑</span> untuk lompat &nbsp;|&nbsp;
            <span>R</span> untuk restart &nbsp;|&nbsp;
            Kabur dari penjara! 🏃‍♂️💨
        </div>
    </div>

    <script>
        (function() {
            const canvas = document.getElementById('gameCanvas');
            const ctx = canvas.getContext('2d');
            const W = canvas.width;
            const H = canvas.height;

            // DOM elements
            const deathCountEl = document.getElementById('deathCount');
            const cpDisplayEl = document.getElementById('cpDisplay');
            const timerDisplayEl = document.getElementById('timerDisplay');
            const progressDisplayEl = document.getElementById('progressDisplay');
            const mobileControls = document.getElementById('mobileControls');

            // Detect mobile
            const isMobile = /Android|iPhone|iPad|iPod|webOS/i.test(navigator.userAgent) || window.innerWidth < 850;
            if (isMobile) mobileControls.style.display = 'flex';

            // ============ GAME STATE ============
            const WORLD_WIDTH = 4200;
            const WORLD_HEIGHT = 700;
            const KILL_Y = 720; // Fall below this = death
            const GRAVITY = 0.7;
            const PLAYER_SPEED = 5.5;
            const JUMP_VELOCITY = -13.5;
            const PLAYER_W = 28;
            const PLAYER_H = 40;

            let gameState = 'playing'; // 'playing' | 'dead' | 'won'
            let deathTimer = 0;
            let deaths = 0;
            let checkpointIndex = -1; // -1 = start
            let gameTime = 0;
            let shakeAmount = 0;
            let particles = [];
            let confetti = [];

            // ============ CAMERA ============
            let camera = { x: 0, y: 0, targetX: 0, targetY: 0 };

            // ============ INPUT ============
            const keys = {};
            let jumpPressed = false;
            let jumpBuffered = false;
            let jumpBufferTimer = 0;

            window.addEventListener('keydown', e => {
                keys[e.key.toLowerCase()] = true;
                if (e.key.toLowerCase() === ' ' || e.key.toLowerCase() === 'w' || e.key === 'ArrowUp') {
                    if (!jumpPressed) jumpBuffered = true;
                    jumpPressed = true;
                    jumpBufferTimer = 8;
                    e.preventDefault();
                }
                if (e.key.toLowerCase() === 'r') restartGame();
                if (e.key === 'ArrowDown') e.preventDefault();
            });
            window.addEventListener('keyup', e => {
                keys[e.key.toLowerCase()] = false;
                if (e.key.toLowerCase() === ' ' || e.key.toLowerCase() === 'w' || e.key === 'ArrowUp') {
                    jumpPressed = false;
                }
            });

            // Mobile button states
            let mobileLeft = false;
            let mobileRight = false;
            let mobileJumpTriggered = false;

            function setupMobileButton(id, onDown, onUp) {
                const btn = document.getElementById(id);
                if (!btn) return;
                btn.addEventListener('pointerdown', (e) => { e.preventDefault();
                    onDown(); });
                btn.addEventListener('pointerup', (e) => { e.preventDefault();
                    onUp(); });
                btn.addEventListener('pointerleave', (e) => { onUp(); });
                btn.addEventListener('pointercancel', (e) => { onUp(); });
                btn.addEventListener('touchstart', (e) => { e.preventDefault();
                    onDown(); });
                btn.addEventListener('touchend', (e) => { e.preventDefault();
                    onUp(); });
            }

            setupMobileButton('btnLeft',
                () => { mobileLeft = true; },
                () => { mobileLeft = false; }
            );
            setupMobileButton('btnRight',
                () => { mobileRight = true; },
                () => { mobileRight = false; }
            );
            setupMobileButton('btnJump',
                () => {
                    mobileJumpTriggered = true;
                    jumpBuffered = true;
                    jumpBufferTimer = 8;
                },
                () => { /* release handled by buffer */ }
            );

            // ============ PLAYER ============
            let player = {
                x: 80,
                y: 320,
                vx: 0,
                vy: 0,
                w: PLAYER_W,
                h: PLAYER_H,
                onGround: false,
                facing: 1, // 1 = right, -1 = left
                spawnX: 80,
                spawnY: 320,
                animTimer: 0,
                trailPositions: [],
            };

            function resetPlayer() {
                if (checkpointIndex >= 0 && checkpointIndex < checkpoints.length) {
                    const cp = checkpoints[checkpointIndex];
                    player.x = cp.x;
                    player.y = cp.y - player.h;
                    player.spawnX = cp.x;
                    player.spawnY = cp.y - player.h;
                } else {
                    player.x = 80;
                    player.y = 320;
                    player.spawnX = 80;
                    player.spawnY = 320;
                }
                player.vx = 0;
                player.vy = 0;
                player.onGround = false;
                player.trailPositions = [];
                player.animTimer = 0;
            }

            // ============ LEVEL DATA ============
            // Platforms: {x, y, w, h, type, ...}
            // type: 'solid' | 'moving' | 'crumbling' | 'oneway'
            let platforms = [];
            let hazards = []; // {x, y, w, h, type: 'spike'|'laser'|'lava', toggleGroup?, active?}
            let checkpoints = []; // {x, y, w, h, index}
            let exitZone = null;
            let movingPlatformData = []; // parallel to moving platforms
            let crumblingPlatformData = []; // parallel to crumbling platforms

            function buildLevel() {
                platforms = [];
                hazards = [];
                checkpoints = [];
                movingPlatformData = [];
                crumblingPlatformData = [];

                // ===== SECTION 1: CELL BLOCK (x: 0-550) =====
                // Ground
                platforms.push({ x: 0, y: 400, w: 180, h: 300, type: 'solid' });
                // Cell floor
                platforms.push({ x: 30, y: 360, w: 120, h: 20, type: 'solid' });
                // Cell walls (bars)
                platforms.push({ x: 25, y: 200, w: 8, h: 180, type: 'solid' });
                platforms.push({ x: 145, y: 200, w: 8, h: 180, type: 'solid' });
                platforms.push({ x: 25, y: 195, w: 128, h: 10, type: 'solid' });
                // Corridor platforms
                platforms.push({ x: 200, y: 390, w: 100, h: 20, type: 'solid' });
                platforms.push({ x: 340, y: 370, w: 80, h: 20, type: 'solid' });
                platforms.push({ x: 460, y: 340, w: 90, h: 20, type: 'solid' });
                // High platform
                platforms.push({ x: 380, y: 270, w: 70, h: 15, type: 'solid' });

                // Checkpoint 1
                checkpoints.push({ x: 470, y: 300, w: 30, h: 40, index: 0 });

                // ===== SECTION 2: LASER CORRIDOR (x: 550-1100) =====
                platforms.push({ x: 580, y: 380, w: 120, h: 20, type: 'solid' });
                platforms.push({ x: 740, y: 350, w: 100, h: 20, type: 'solid' });
                platforms.push({ x: 880, y: 320, w: 80, h: 20, type: 'solid' });
                platforms.push({ x: 1000, y: 360, w: 100, h: 20, type: 'solid' });
                // Ceiling platforms for lasers
                platforms.push({ x: 620, y: 120, w: 30, h: 15, type: 'solid' });
                platforms.push({ x: 780, y: 100, w: 30, h: 15, type: 'solid' });
                platforms.push({ x: 940, y: 130, w: 30, h: 15, type: 'solid' });

                // Lasers (toggle groups)
                hazards.push({ x: 635, y: 135, w: 6, h: 245, type: 'laser', toggleGroup: 0, active: true,
                    toggleTimer: 0, toggleInterval: 150 });
                hazards.push({ x: 795, y: 115, w: 6, h: 235, type: 'laser', toggleGroup: 1, active: true,
                    toggleTimer: 80, toggleInterval: 150 });
                hazards.push({ x: 955, y: 145, w: 6, h: 175, type: 'laser', toggleGroup: 0, active: true,
                    toggleTimer: 0, toggleInterval: 150 });

                // Checkpoint 2
                checkpoints.push({ x: 1010, y: 320, w: 30, h: 40, index: 1 });

                // ===== SECTION 3: PRISON YARD (x: 1100-1800) =====
                platforms.push({ x: 1130, y: 400, w: 150, h: 20, type: 'solid' });
                platforms.push({ x: 1320, y: 370, w: 100, h: 20, type: 'solid' });
                // Moving platform
                platforms.push({ x: 1460, y: 330, w: 90, h: 18, type: 'moving', moveAxis: 'y', moveRange: 80,
                    moveSpeed: 1.2, moveOriginY: 330 });
                platforms.push({ x: 1580, y: 380, w: 110, h: 20, type: 'solid' });
                platforms.push({ x: 1720, y: 350, w: 80, h: 20, type: 'solid' });
                // High ledge
                platforms.push({ x: 1500, y: 220, w: 100, h: 15, type: 'solid' });

                // Spike pits
                hazards.push({ x: 1280, y: 420, w: 40, h: 25, type: 'spike' });
                hazards.push({ x: 1700, y: 420, w: 50, h: 25, type: 'spike' });

                // Checkpoint 3
                checkpoints.push({ x: 1590, y: 340, w: 30, h: 40, index: 2 });

                // ===== SECTION 4: CRUMBLING BRIDGE & TUNNEL (x: 1800-2500) =====
                platforms.push({ x: 1830, y: 390, w: 70, h: 20, type: 'crumbling', crumbleTimer: 0, crumbleDelay: 50,
                    fallen: false, respawnTimer: 0, respawnDelay: 200, origX: 1830, origY: 390, origW: 70,
                origH: 20 });
                platforms.push({ x: 1940, y: 380, w: 70, h: 20, type: 'crumbling', crumbleTimer: 0, crumbleDelay: 45,
                    fallen: false, respawnTimer: 0, respawnDelay: 200, origX: 1940, origY: 380, origW: 70,
                origH: 20 });
                platforms.push({ x: 2050, y: 370, w: 70, h: 20, type: 'crumbling', crumbleTimer: 0, crumbleDelay: 40,
                    fallen: false, respawnTimer: 0, respawnDelay: 200, origX: 2050, origY: 370, origW: 70,
                origH: 20 });
                platforms.push({ x: 2160, y: 400, w: 120, h: 20, type: 'solid' });
                platforms.push({ x: 2320, y: 370, w: 90, h: 20, type: 'solid' });
                platforms.push({ x: 2450, y: 340, w: 80, h: 20, type: 'solid' });

                // Laser in tunnel
                hazards.push({ x: 2250, y: 180, w: 6, h: 190, type: 'laser', toggleGroup: 2, active: true,
                    toggleTimer: 40, toggleInterval: 120 });

                // Checkpoint 4
                checkpoints.push({ x: 2330, y: 330, w: 30, h: 40, index: 3 });

                // ===== SECTION 5: FINAL GAUNTLET (x: 2500-3400) =====
                platforms.push({ x: 2560, y: 380, w: 80, h: 20, type: 'solid' });
                platforms.push({ x: 2680, y: 350, w: 70, h: 20, type: 'solid' });
                // Moving platform horizontal
                platforms.push({ x: 2800, y: 310, w: 80, h: 18, type: 'moving', moveAxis: 'x', moveRange: 120,
                    moveSpeed: 1.5, moveOriginX: 2800 });
                platforms.push({ x: 2960, y: 370, w: 90, h: 20, type: 'solid' });
                platforms.push({ x: 3100, y: 330, w: 80, h: 20, type: 'solid' });
                // Moving platform vertical
                platforms.push({ x: 3220, y: 280, w: 80, h: 18, type: 'moving', moveAxis: 'y', moveRange: 100,
                    moveSpeed: 1.6, moveOriginY: 280 });
                platforms.push({ x: 3340, y: 360, w: 100, h: 20, type: 'solid' });

                // Multiple lasers
                hazards.push({ x: 2620, y: 150, w: 5, h: 230, type: 'laser', toggleGroup: 3, active: true,
                    toggleTimer: 0, toggleInterval: 100 });
                hazards.push({ x: 2760, y: 160, w: 5, h: 220, type: 'laser', toggleGroup: 3, active: false,
                    toggleTimer: 50, toggleInterval: 100 });
                hazards.push({ x: 3080, y: 140, w: 5, h: 190, type: 'laser', toggleGroup: 4, active: true,
                    toggleTimer: 30, toggleInterval: 130 });
                hazards.push({ x: 3300, y: 150, w: 5, h: 210, type: 'laser', toggleGroup: 4, active: false,
                    toggleTimer: 95, toggleInterval: 130 });

                // Spikes
                hazards.push({ x: 2950, y: 420, w: 45, h: 22, type: 'spike' });
                hazards.push({ x: 3190, y: 420, w: 40, h: 22, type: 'spike' });

                // Checkpoint 5
                checkpoints.push({ x: 3350, y: 320, w: 30, h: 40, index: 4 });

                // ===== SECTION 6: THE WALL & ESCAPE (x: 3400-4100) =====
                platforms.push({ x: 3420, y: 380, w: 100, h: 20, type: 'solid' });
                platforms.push({ x: 3560, y: 340, w: 80, h: 20, type: 'solid' });
                platforms.push({ x: 3680, y: 300, w: 70, h: 20, type: 'solid' });
                platforms.push({ x: 3800, y: 270, w: 80, h: 20, type: 'solid' });
                platforms.push({ x: 3930, y: 310, w: 120, h: 20, type: 'solid' });
                // Final platform before exit
                platforms.push({ x: 4050, y: 350, w: 100, h: 60, type: 'solid' });

                // Barbed wire hazards
                hazards.push({ x: 3600, y: 320, w: 60, h: 8, type: 'spike' });
                hazards.push({ x: 3750, y: 280, w: 50, h: 8, type: 'spike' });

                // Final laser
                hazards.push({ x: 3900, y: 130, w: 5, h: 180, type: 'laser', toggleGroup: 5, active: true,
                    toggleTimer: 0, toggleInterval: 90 });

                // EXIT ZONE
                exitZone = { x: 4080, y: 180, w: 50, h: 170 };

                // Build moving/crumbling platform data arrays
                platforms.forEach((p, i) => {
                    if (p.type === 'moving') {
                        movingPlatformData.push({
                            platformIndex: i,
                            originX: p.moveOriginX || p.x,
                            originY: p.moveOriginY || p.y,
                            phase: Math.random() * Math.PI * 2,
                        });
                    }
                    if (p.type === 'crumbling') {
                        crumblingPlatformData.push({
                            platformIndex: i,
                        });
                    }
                });
            }

            function restartGame() {
                deaths = 0;
                checkpointIndex = -1;
                gameTime = 0;
                gameState = 'playing';
                deathTimer = 0;
                shakeAmount = 0;
                particles = [];
                confetti = [];
                resetPlayer();
                buildLevel();
                updateUI();
                camera.x = player.x - W / 3;
                camera.y = player.y - H / 2;
                camera.targetX = camera.x;
                camera.targetY = camera.y;
            }

            function updateUI() {
                deathCountEl.textContent = deaths;
                cpDisplayEl.textContent = checkpointIndex >= 0 ? checkpointIndex + 1 : '0';
                timerDisplayEl.textContent = Math.floor(gameTime / 60) + 's';
                const progress = exitZone ? Math.min(100, Math.floor((player.x / exitZone.x) * 100)) : 0;
                progressDisplayEl.textContent = progress + '%';
            }

            // ============ COLLISION DETECTION ============
            function rectsOverlap(a, b) {
                return (
                    a.x < b.x + b.w &&
                    a.x + a.w > b.x &&
                    a.y < b.y + b.h &&
                    a.y + a.h > b.y
                );
            }

            function getPlayerRect() {
                return { x: player.x, y: player.y, w: player.w, h: player.h };
            }

            // ============ PARTICLES ============
            function spawnDeathParticles(x, y) {
                for (let i = 0; i < 25; i++) {
                    particles.push({
                        x,
                        y,
                        vx: (Math.random() - 0.5) * 8,
                        vy: (Math.random() - 0.5) * 8 - 4,
                        life: 40 + Math.random() * 30,
                        maxLife: 40 + Math.random() * 30,
                        color: Math.random() < 0.5 ? '#ff6b6b' : '#ff4444',
                        size: 2 + Math.random() * 5,
                    });
                }
            }

            function spawnConfetti(x, y) {
                const colors = ['#ff0', '#f0c040', '#ff6b6b', '#4ecdc4', '#45b7d1', '#f7fff7', '#ff9ff3',
                '#54a0ff'];
                for (let i = 0; i < 60; i++) {
                    confetti.push({
                        x,
                        y,
                        vx: (Math.random() - 0.5) * 14,
                        vy: (Math.random() - 0.5) * 14 - 6,
                        life: 60 + Math.random() * 80,
                        maxLife: 60 + Math.random() * 80,
                        color: colors[Math.floor(Math.random() * colors.length)],
                        size: 3 + Math.random() * 7,
                        rotation: Math.random() * Math.PI * 2,
                        rotSpeed: (Math.random() - 0.5) * 0.3,
                    });
                }
            }

            function updateParticles() {
                for (let i = particles.length - 1; i >= 0; i--) {
                    const p = particles[i];
                    p.x += p.vx;
                    p.y += p.vy;
                    p.vy += 0.3;
                    p.life--;
                    if (p.life <= 0) particles.splice(i, 1);
                }
                for (let i = confetti.length - 1; i >= 0; i--) {
                    const c = confetti[i];
                    c.x += c.vx;
                    c.y += c.vy;
                    c.vy += 0.15;
                    c.vx *= 0.995;
                    c.rotation += c.rotSpeed;
                    c.life--;
                    if (c.life <= 0) confetti.splice(i, 1);
                }
            }

            function drawParticles(ctx, camX, camY) {
                particles.forEach(p => {
                    const alpha = p.life / p.maxLife;
                    ctx.fillStyle = p.color;
                    ctx.globalAlpha = alpha;
                    ctx.fillRect(p.x - camX - p.size / 2, p.y - camY - p.size / 2, p.size, p.size);
                });
                ctx.globalAlpha = 1;

                confetti.forEach(c => {
                    const alpha = c.life / c.maxLife;
                    ctx.save();
                    ctx.translate(c.x - camX, c.y - camY);
                    ctx.rotate(c.rotation);
                    ctx.fillStyle = c.color;
                    ctx.globalAlpha = alpha;
                    ctx.fillRect(-c.size / 2, -c.size / 4, c.size, c.size / 2);
                    ctx.restore();
                });
                ctx.globalAlpha = 1;
            }

            // ============ GAME LOOP ============
            function update() {
                if (gameState === 'dead') {
                    deathTimer--;
                    shakeAmount *= 0.8;
                    updateParticles();
                    if (deathTimer <= 0) {
                        resetPlayer();
                        gameState = 'playing';
                        shakeAmount = 0;
                        // Reset crumbling platforms
                        platforms.forEach(p => {
                            if (p.type === 'crumbling' && p.fallen) {
                                p.fallen = false;
                                p.crumbleTimer = 0;
                                p.x = p.origX;
                                p.y = p.origY;
                                p.w = p.origW;
                                p.h = p.origH;
                            }
                        });
                    }
                    return;
                }

                if (gameState === 'won') {
                    updateParticles();
                    shakeAmount *= 0.9;
                    return;
                }

                gameTime++;

                // Update jump buffer
                if (jumpBufferTimer > 0) jumpBufferTimer--;

                // Update moving platforms
                platforms.forEach((p, i) => {
                    if (p.type === 'moving') {
                        const mpd = movingPlatformData.find(d => d.platformIndex === i);
                        if (!mpd) return;
                        mpd.phase += p.moveSpeed * 0.02;
                        if (p.moveAxis === 'y') {
                            const oldY = p.y;
                            p.y = mpd.originY + Math.sin(mpd.phase) * (p.moveRange / 2);
                            p.moveDeltaY = p.y - oldY;
                            p.moveDeltaX = 0;
                        } else if (p.moveAxis === 'x') {
                            const oldX = p.x;
                            p.x = mpd.originX + Math.sin(mpd.phase) * (p.moveRange / 2);
                            p.moveDeltaX = p.x - oldX;
                            p.moveDeltaY = 0;
                        }
                    }
                });

                // Update crumbling platforms
                platforms.forEach((p, i) => {
                    if (p.type === 'crumbling') {
                        if (p.fallen) {
                            p.respawnTimer--;
                            if (p.respawnTimer <= 0) {
                                p.fallen = false;
                                p.crumbleTimer = 0;
                                p.x = p.origX;
                                p.y = p.origY;
                                p.w = p.origW;
                                p.h = p.origH;
                            }
                        }
                    }
                });

                // Update laser toggles
                hazards.forEach(h => {
                    if (h.type === 'laser') {
                        h.toggleTimer++;
                        if (h.toggleTimer >= h.toggleInterval) {
                            h.toggleTimer = 0;
                            h.active = !h.active;
                        }
                    }
                });

                // Player input
                let moveX = 0;
                if (keys['a'] || keys['arrowleft'] || mobileLeft) moveX = -1;
                if (keys['d'] || keys['arrowright'] || mobileRight) moveX += 1;
                moveX = Math.max(-1, Math.min(1, moveX));

                const wantJump = (jumpBuffered && jumpBufferTimer > 0) || mobileJumpTriggered;
                if (mobileJumpTriggered) mobileJumpTriggered = false;

                // Apply horizontal movement
                player.vx = moveX * PLAYER_SPEED;
                if (moveX !== 0) player.facing = moveX > 0 ? 1 : -1;

                // Apply gravity
                player.vy += GRAVITY;
                if (player.vy > 18) player.vy = 18;

                // Jump
                if (wantJump && player.onGround && gameState === 'playing') {
                    player.vy = JUMP_VELOCITY;
                    player.onGround = false;
                    jumpBuffered = false;
                    jumpBufferTimer = 0;
                    // Spawn small particles
                    for (let i = 0; i < 6; i++) {
                        particles.push({
                            x: player.x + player.w / 2,
                            y: player.y + player.h,
                            vx: (Math.random() - 0.5) * 3,
                            vy: Math.random() * 2,
                            life: 15,
                            maxLife: 15,
                            color: '#ccc',
                            size: 2 + Math.random() * 3,
                        });
                    }
                }
                if (!player.onGround) {
                    jumpBuffered = false;
                    jumpBufferTimer = 0;
                }

                // Move player
                player.x += player.vx;
                player.y += player.vy;

                // Collision with platforms
                player.onGround = false;
                const playerRect = getPlayerRect();

                for (const p of platforms) {
                    if (p.type === 'crumbling' && p.fallen) continue;
                    if (!rectsOverlap(playerRect, p)) continue;

                    // Calculate overlap
                    const overlapX = Math.min(playerRect.x + playerRect.w, p.x + p.w) - Math.max(playerRect.x, p.x);
                    const overlapY = Math.min(playerRect.y + playerRect.h, p.y + p.h) - Math.max(playerRect.y, p.y);

                    if (overlapX < overlapY) {
                        // Horizontal collision
                        if (playerRect.x + playerRect.w / 2 < p.x + p.w / 2) {
                            player.x = p.x - player.w;
                        } else {
                            player.x = p.x + p.w;
                        }
                        player.vx = 0;
                    } else {
                        // Vertical collision
                        if (playerRect.y + playerRect.h / 2 < p.y + p.h / 2) {
                            // Landing on top
                            player.y = p.y - player.h;
                            player.vy = 0;
                            player.onGround = true;
                            // Handle moving platform attachment
                            if (p.type === 'moving' && p.moveDeltaY !== undefined) {
                                player.y += p.moveDeltaY || 0;
                                player.x += p.moveDeltaX || 0;
                            }
                            // Handle crumbling platform
                            if (p.type === 'crumbling' && !p.fallen) {
                                p.crumbleTimer++;
                                if (p.crumbleTimer >= p.crumbleDelay) {
                                    p.fallen = true;
                                    p.respawnTimer = p.respawnDelay;
                                    p.x = -999;
                                    p.y = -999;
                                    // Spawn particles
                                    for (let j = 0; j < 10; j++) {
                                        particles.push({
                                            x: p.origX + p.origW / 2,
                                            y: p.origY + p.origH / 2,
                                            vx: (Math.random() - 0.5) * 5,
                                            vy: (Math.random() - 0.5) * 5 - 3,
                                            life: 25,
                                            maxLife: 25,
                                            color: '#a08060',
                                            size: 3 + Math.random() * 4,
                                        });
                                    }
                                }
                            }
                        } else {
                            // Hitting from below
                            player.y = p.y + p.h;
                            player.vy = Math.max(0, player.vy);
                        }
                    }
                    // Update playerRect after resolution
                    playerRect.x = player.x;
                    playerRect.y = player.y;
                }

                // Check hazard collisions
                for (const h of hazards) {
                    if (h.type === 'laser' && !h.active) continue;
                    if (rectsOverlap(playerRect, h)) {
                        killPlayer();
                        return;
                    }
                }

                // Check checkpoint collection
                for (const cp of checkpoints) {
                    if (rectsOverlap(playerRect, cp)) {
                        if (checkpointIndex < cp.index) {
                            checkpointIndex = cp.index;
                            player.spawnX = cp.x;
                            player.spawnY = cp.y - player.h;
                            // Sparkle effect
                            for (let i = 0; i < 15; i++) {
                                particles.push({
                                    x: cp.x + cp.w / 2,
                                    y: cp.y + cp.h / 2,
                                    vx: (Math.random() - 0.5) * 6,
                                    vy: (Math.random() - 0.5) * 6 - 3,
                                    life: 30,
                                    maxLife: 30,
                                    color: '#f0c040',
                                    size: 2 + Math.random() * 4,
                                });
                            }
                        }
                    }
                }

                // Check exit
                if (exitZone && rectsOverlap(playerRect, exitZone)) {
                    winGame();
                    return;
                }

                // Check fall death
                if (player.y > KILL_Y) {
                    killPlayer();
                    return;
                }

                // Clamp player to world left edge
                if (player.x < 0) player.x = 0;

                // Update trail
                if (Math.abs(player.vx) > 0.5 || Math.abs(player.vy) > 2) {
                    player.trailPositions.push({ x: player.x + player.w / 2, y: player.y + player.h / 2, life: 8 });
                    if (player.trailPositions.length > 12) player.trailPositions.shift();
                }
                player.trailPositions.forEach(t => t.life--);
                player.trailPositions = player.trailPositions.filter(t => t.life > 0);

                // Animation timer
                if (Math.abs(player.vx) > 0.5 && player.onGround) {
                    player.animTimer += 0.3;
                } else if (player.onGround) {
                    player.animTimer *= 0.8;
                }

                // Update camera target
                camera.targetX = player.x - W / 3;
                camera.targetY = player.y - H / 2;
                // Clamp camera
                camera.targetX = Math.max(0, Math.min(WORLD_WIDTH - W, camera.targetX));
                camera.targetY = Math.max(-50, Math.min(WORLD_HEIGHT - H + 50, camera.targetY));

                // Smooth camera
                camera.x += (camera.targetX - camera.x) * 0.12;
                camera.y += (camera.targetY - camera.y) * 0.12;

                // Update particles
                updateParticles();
                updateUI();
            }

            function killPlayer() {
                if (gameState === 'dead' || gameState === 'won') return;
                gameState = 'dead';
                deathTimer = 35;
                deaths++;
                shakeAmount = 12;
                spawnDeathParticles(player.x + player.w / 2, player.y + player.h / 2);
                player.vy = -8;
                player.vx = (Math.random() - 0.5) * 6;
                updateUI();
            }

            function winGame() {
                if (gameState === 'won') return;
                gameState = 'won';
                spawnConfetti(player.x + player.w / 2, player.y + player.h / 2);
                shakeAmount = 5;
                updateUI();
            }

            // ============ RENDER ============
            function drawBackground(ctx, camX, camY) {
                // Sky gradient
                const skyGrad = ctx.createLinearGradient(0, 0, 0, H);
                skyGrad.addColorStop(0, '#0a0a1a');
                skyGrad.addColorStop(0.5, '#1a1a3a');
                skyGrad.addColorStop(1, '#2a2a4a');
                ctx.fillStyle = skyGrad;
                ctx.fillRect(0, 0, W, H);

                // Stars
                ctx.fillStyle = '#ffffff';
                const starSeed = 42;
                for (let i = 0; i < 80; i++) {
                    const sx = ((i * 137 + starSeed) % WORLD_WIDTH) - camX * 0.3;
                    const sy = ((i * 251 + starSeed * 2) % 300) - camY * 0.2;
                    const size = ((i * 73) % 3) * 0.5 + 0.5;
                    const twinkle = Math.sin(gameTime * 0.03 + i) * 0.4 + 0.6;
                    ctx.globalAlpha = twinkle;
                    ctx.fillRect(sx, sy, size, size);
                }
                ctx.globalAlpha = 1;

                // Distant prison walls (parallax)
                ctx.fillStyle = '#1a1a2e';
                for (let x = -200; x < WORLD_WIDTH + 400; x += 300) {
                    const wx = x - camX * 0.4;
                    const wy = 280 - camY * 0.3;
                    ctx.fillRect(wx, wy, 200, 250);
                    ctx.fillStyle = '#222240';
                    ctx.fillRect(wx + 10, wy + 10, 180, 230);
                    ctx.fillStyle = '#1a1a2e';
                    // Watchtower
                    if (x % 600 === 0) {
                        ctx.fillRect(wx + 60, wy - 60, 80, 80);
                        ctx.fillRect(wx + 85, wy - 90, 30, 30);
                        ctx.fillStyle = '#333355';
                        ctx.fillRect(wx + 65, wy - 55, 70, 70);
                        ctx.fillStyle = '#1a1a2e';
                    }
                }

                // Moon
                const moonX = 600 - camX * 0.1;
                const moonY = 60 - camY * 0.1;
                ctx.fillStyle = '#ffeebb';
                ctx.beginPath();
                ctx.arc(moonX, moonY, 35, 0, Math.PI * 2);
                ctx.fill();
                ctx.fillStyle = '#0a0a1a';
                ctx.beginPath();
                ctx.arc(moonX + 12, moonY - 8, 28, 0, Math.PI * 2);
                ctx.fill();

                // Ground far
                ctx.fillStyle = '#1a1a28';
                ctx.fillRect(0, 420 - camY * 0.5, W, 200);
                ctx.fillStyle = '#222238';
                ctx.fillRect(0, 440 - camY * 0.5, W, 180);
            }

            function drawPlatform(ctx, p, camX, camY) {
                if (p.type === 'crumbling' && p.fallen) return;

                const sx = p.x - camX;
                const sy = p.y - camY;

                // Shadow
                ctx.fillStyle = 'rgba(0,0,0,0.3)';
                ctx.fillRect(sx + 3, sy + 3, p.w, p.h);

                // Main body
                let color = '#5a5a7a';
                let borderColor = '#7a7a9a';
                if (p.type === 'moving') {
                    color = '#4a6a8a';
                    borderColor = '#6a9aca';
                } else if (p.type === 'crumbling') {
                    const shake = p.crumbleTimer > 0 ? Math.sin(p.crumbleTimer * 0.8) * 3 : 0;
                    color = '#8a7a5a';
                    borderColor = '#aa9a7a';
                    ctx.fillStyle = 'rgba(0,0,0,0.3)';
                    ctx.fillRect(sx + 3 + shake, sy + 3, p.w, p.h);
                    ctx.fillStyle = color;
                    ctx.fillRect(sx + shake, sy, p.w, p.h);
                    ctx.strokeStyle = borderColor;
                    ctx.lineWidth = 2;
                    ctx.strokeRect(sx + shake, sy, p.w, p.h);
                    // Crack lines
                    if (p.crumbleTimer > 0) {
                        ctx.strokeStyle = '#333';
                        ctx.lineWidth = 1;
                        const crackProgress = p.crumbleTimer / p.crumbleDelay;
                        ctx.beginPath();
                        ctx.moveTo(sx + p.w * 0.3, sy);
                        ctx.lineTo(sx + p.w * 0.5 + crackProgress * 10, sy + p.h * 0.5);
                        ctx.lineTo(sx + p.w * 0.7, sy + p.h);
                        ctx.stroke();
                    }
                    return;
                }

                ctx.fillStyle = color;
                ctx.fillRect(sx, sy, p.w, p.h);
                ctx.strokeStyle = borderColor;
                ctx.lineWidth = 2;
                ctx.strokeRect(sx, sy, p.w, p.h);

                // Brick pattern
                ctx.strokeStyle = 'rgba(255,255,255,0.08)';
                ctx.lineWidth = 1;
                for (let bx = 0; bx < p.w; bx += 20) {
                    ctx.beginPath();
                    ctx.moveTo(sx + bx, sy);
                    ctx.lineTo(sx + bx, sy + p.h);
                    ctx.stroke();
                }
                for (let by = 0; by < p.h; by += 10) {
                    ctx.beginPath();
                    ctx.moveTo(sx, sy + by);
                    ctx.lineTo(sx + p.w, sy + by);
                    ctx.stroke();
                }
            }

            function drawHazard(ctx, h, camX, camY) {
                const sx = h.x - camX;
                const sy = h.y - camY;

                if (h.type === 'spike') {
                    // Spike bed
                    const spikeHeight = h.h;
                    const spikeWidth = 10;
                    ctx.fillStyle = '#8b0000';
                    ctx.fillRect(sx, sy + spikeHeight * 0.5, h.w, spikeHeight * 0.5);
                    for (let sx2 = sx; sx2 < sx + h.w; sx2 += spikeWidth) {
                        ctx.fillStyle = '#cc2222';
                        ctx.beginPath();
                        ctx.moveTo(sx2, sy + spikeHeight * 0.5);
                        ctx.lineTo(sx2 + spikeWidth / 2, sy);
                        ctx.lineTo(sx2 + spikeWidth, sy + spikeHeight * 0.5);
                        ctx.fill();
                        ctx.strokeStyle = '#ff4444';
                        ctx.lineWidth = 1;
                        ctx.stroke();
                    }
                } else if (h.type === 'laser') {
                    if (!h.active) {
                        // Inactive - dim
                        ctx.fillStyle = 'rgba(255,50,50,0.15)';
                        ctx.fillRect(sx, sy, h.w, h.h);
                        ctx.strokeStyle = 'rgba(255,100,100,0.3)';
                        ctx.lineWidth = 2;
                        ctx.strokeRect(sx, sy, h.w, h.h);
                        return;
                    }
                    // Glow
                    const glowGrad = ctx.createLinearGradient(sx, 0, sx + h.w + 20, 0);
                    glowGrad.addColorStop(0, 'rgba(255,0,0,0)');
                    glowGrad.addColorStop(0.4, 'rgba(255,50,50,0.6)');
                    glowGrad.addColorStop(0.5, 'rgba(255,100,100,0.9)');
                    glowGrad.addColorStop(0.6, 'rgba(255,50,50,0.6)');
                    glowGrad.addColorStop(1, 'rgba(255,0,0,0)');
                    ctx.fillStyle = glowGrad;
                    ctx.fillRect(sx - 15, sy, h.w + 30, h.h);

                    // Core
                    ctx.fillStyle = '#ff2020';
                    ctx.fillRect(sx, sy, h.w, h.h);
                    ctx.fillStyle = '#ff8080';
                    ctx.fillRect(sx + h.w * 0.2, sy, h.w * 0.6, h.h);
                    ctx.fillStyle = '#ffffff';
                    ctx.fillRect(sx + h.w * 0.35, sy, h.w * 0.3, h.h);

                    // Pulsing
                    const pulse = Math.sin(gameTime * 0.2) * 0.3 + 0.7;
                    ctx.fillStyle = `rgba(255,255,255,${pulse})`;
                    ctx.fillRect(sx + h.w * 0.4, sy, h.w * 0.2, h.h);
                } else if (h.type === 'lava') {
                    ctx.fillStyle = '#ff4400';
                    ctx.fillRect(sx, sy, h.w, h.h);
                    ctx.fillStyle = '#ffaa00';
                    for (let lx = sx; lx < sx + h.w; lx += 15) {
                        const bob = Math.sin(gameTime * 0.1 + lx * 0.1) * 5;
                        ctx.fillRect(lx, sy + bob, 10, h.h - bob);
                    }
                }
            }

            function drawCheckpoint(ctx, cp, camX, camY) {
                const sx = cp.x - camX;
                const sy = cp.y - camY;
                const isActive = checkpointIndex >= cp.index;

                // Pole
                ctx.fillStyle = isActive ? '#4a4' : '#666';
                ctx.fillRect(sx + cp.w / 2 - 3, sy, 6, cp.h);

                // Flag
                ctx.fillStyle = isActive ? '#f0c040' : '#888';
                ctx.beginPath();
                ctx.moveTo(sx + cp.w / 2 + 3, sy);
                ctx.lineTo(sx + cp.w / 2 + 25, sy + 12);
                ctx.lineTo(sx + cp.w / 2 + 3, sy + 24);
                ctx.fill();
                ctx.strokeStyle = isActive ? '#daa020' : '#666';
                ctx.lineWidth = 1.5;
                ctx.stroke();

                // Glow if active
                if (isActive && checkpointIndex === cp.index) {
                    ctx.fillStyle = 'rgba(240,192,64,0.3)';
                    ctx.beginPath();
                    ctx.arc(sx + cp.w / 2, sy + cp.h / 2, 25, 0, Math.PI * 2);
                    ctx.fill();
                }
            }

            function drawExit(ctx, camX, camY) {
                if (!exitZone) return;
                const sx = exitZone.x - camX;
                const sy = exitZone.y - camY;

                // Door frame
                ctx.fillStyle = '#3a3a3a';
                ctx.fillRect(sx - 8, sy - 8, exitZone.w + 16, exitZone.h + 16);
                ctx.fillStyle = '#2a2a2a';
                ctx.fillRect(sx, sy, exitZone.w, exitZone.h);

                // Glowing exit sign
                const glowPulse = Math.sin(gameTime * 0.06) * 0.3 + 0.7;
                ctx.fillStyle = `rgba(100,255,100,${glowPulse})`;
                ctx.fillRect(sx + 5, sy + 10, exitZone.w - 10, exitZone.h - 20);

                // "EXIT" text
                ctx.fillStyle = '#fff';
                ctx.font = 'bold 18px "Segoe UI", Arial, sans-serif';
                ctx.textAlign = 'center';
                ctx.fillText('BEBAS', sx + exitZone.w / 2, sy + exitZone.h / 2 + 6);
                ctx.textAlign = 'start';

                // Arrow
                ctx.fillStyle = '#fff';
                ctx.beginPath();
                ctx.moveTo(sx + exitZone.w / 2, sy + exitZone.h / 2 + 20);
                ctx.lineTo(sx + exitZone.w / 2 + 15, sy + exitZone.h / 2 + 35);
                ctx.lineTo(sx + exitZone.w / 2 - 15, sy + exitZone.h / 2 + 35);
                ctx.fill();

                // Particles around exit
                for (let i = 0; i < 5; i++) {
                    const px = sx + exitZone.w / 2 + Math.cos(gameTime * 0.05 + i * 1.2) * 30;
                    const py = sy + exitZone.h / 2 + Math.sin(gameTime * 0.05 + i * 1.2) * 30;
                    ctx.fillStyle = 'rgba(255,255,200,0.6)';
                    ctx.beginPath();
                    ctx.arc(px, py, 2, 0, Math.PI * 2);
                    ctx.fill();
                }
            }

            function drawPlayerCharacter(ctx, camX, camY) {
                if (gameState === 'dead' && deathTimer < 20) {
                    // Fading out
                    ctx.globalAlpha = deathTimer / 20;
                }

                const sx = player.x - camX;
                const sy = player.y - camY;
                const cx = sx + player.w / 2;
                const cy = sy + player.h / 2;

                // Trail
                player.trailPositions.forEach((t, i) => {
                    const alpha = t.life / 8 * 0.4;
                    ctx.fillStyle = `rgba(255,150,50,${alpha})`;
                    ctx.beginPath();
                    ctx.arc(t.x - camX, t.y - camY, player.w * 0.4, 0, Math.PI * 2);
                    ctx.fill();
                });

                // Shadow
                ctx.fillStyle = 'rgba(0,0,0,0.4)';
                ctx.beginPath();
                ctx.ellipse(cx, sy + player.h - 2, player.w / 2, 4, 0, 0, Math.PI * 2);
                ctx.fill();

                // Body (orange jumpsuit)
                const bodyGrad = ctx.createLinearGradient(sx, 0, sx + player.w, 0);
                bodyGrad.addColorStop(0, '#e87820');
                bodyGrad.addColorStop(0.5, '#ff9930');
                bodyGrad.addColorStop(1, '#d06018');
                ctx.fillStyle = bodyGrad;
                ctx.fillRect(sx + 3, sy + 10, player.w - 6, player.h - 12);

                // Jumpsuit stripe
                ctx.fillStyle = '#ffcc80';
                ctx.fillRect(sx + player.w / 2 - 3, sy + 10, 6, player.h - 12);

                // Head
                const headY = sy + 4;
                const headR = player.w / 2 - 2;
                ctx.fillStyle = '#e8c090';
                ctx.beginPath();
                ctx.arc(cx, headY + headR, headR, 0, Math.PI * 2);
                ctx.fill();
                ctx.strokeStyle = '#c8a070';
                ctx.lineWidth = 1.5;
                ctx.stroke();

                // Beanie hat
                ctx.fillStyle = '#333';
                ctx.beginPath();
                ctx.arc(cx, headY + headR - 2, headR + 1, Math.PI, Math.PI * 2);
                ctx.fill();
                ctx.fillRect(cx - headR - 1, headY + headR - 3, headR * 2 + 2, 6);
                // Beanie fold
                ctx.fillStyle = '#444';
                ctx.fillRect(cx - headR, headY + headR - 1, headR * 2, 4);

                // Eyes
                const eyeY = headY + headR - 3;
                const eyeOffsetX = 5 * player.facing;
                ctx.fillStyle = '#fff';
                ctx.beginPath();
                ctx.arc(cx + eyeOffsetX, eyeY, 4.5, 0, Math.PI * 2);
                ctx.fill();
                ctx.fillStyle = '#111';
                ctx.beginPath();
                ctx.arc(cx + eyeOffsetX + 1.5 * player.facing, eyeY, 2.2, 0, Math.PI * 2);
                ctx.fill();
                // Pupil highlight
                ctx.fillStyle = '#fff';
                ctx.beginPath();
                ctx.arc(cx + eyeOffsetX + 0.5 * player.facing, eyeY - 1, 1, 0, Math.PI * 2);
                ctx.fill();

                // Legs (animated)
                const legOffset = player.onGround ? Math.sin(player.animTimer) * 6 : 2;
                ctx.fillStyle = '#d06018';
                ctx.fillRect(sx + 5, sy + player.h - 8, 7, 8);
                ctx.fillRect(sx + player.w - 12, sy + player.h - 8, 7, 8);
                // Shoes
                ctx.fillStyle = '#222';
                ctx.fillRect(sx + 3 + legOffset * 0.5, sy + player.h - 3, 10, 4);
                ctx.fillRect(sx + player.w - 13 - legOffset * 0.5, sy + player.h - 3, 10, 4);

                // Arms
                const armSwing = player.onGround ? Math.sin(player.animTimer + Math.PI) * 4 : -2;
                ctx.fillStyle = '#e87820';
                ctx.fillRect(sx - 3, sy + 12 + armSwing, 7, 14);
                ctx.fillRect(sx + player.w - 4, sy + 12 - armSwing, 7, 14);
                // Hands
                ctx.fillStyle = '#e8c090';
                ctx.fillRect(sx - 4, sy + 22 + armSwing, 8, 5);
                ctx.fillRect(sx + player.w - 4, sy + 22 - armSwing, 8, 5);

                ctx.globalAlpha = 1;
            }

            function drawUI(ctx) {
                // Game over / win overlay
                if (gameState === 'dead') {
                    ctx.fillStyle = 'rgba(0,0,0,0.5)';
                    ctx.fillRect(0, 0, W, H);
                    ctx.fillStyle = '#ff4444';
                    ctx.font = 'bold 40px "Segoe UI", Arial, sans-serif';
                    ctx.textAlign = 'center';
                    ctx.fillText('💀 KAMU TERTANGKAP! 💀', W / 2, H / 2 - 10);
                    ctx.fillStyle = '#fff';
                    ctx.font = '18px "Segoe UI", Arial, sans-serif';
                    ctx.fillText('Respawning...', W / 2, H / 2 + 30);
                    ctx.textAlign = 'start';
                }

                if (gameState === 'won') {
                    ctx.fillStyle = 'rgba(0,0,0,0.55)';
                    ctx.fillRect(0, 0, W, H);
                    ctx.fillStyle = '#f0c040';
                    ctx.font = 'bold 44px "Segoe UI", Arial, sans-serif';
                    ctx.textAlign = 'center';
                    ctx.fillText('🎉 KAMU BERHASIL KABUR! 🎉', W / 2, H / 2 - 20);
                    ctx.fillStyle = '#fff';
                    ctx.font = '20px "Segoe UI", Arial, sans-serif';
                    ctx.fillText('Kebebasan! 🗽', W / 2, H / 2 + 25);
                    ctx.fillText('Tekan R untuk main lagi', W / 2, H / 2 + 55);
                    ctx.fillStyle = '#f0c040';
                    ctx.fillText('Mati: ' + deaths + ' kali | Waktu: ' + Math.floor(gameTime / 60) + ' detik', W / 2,
                        H / 2 + 82);
                    ctx.textAlign = 'start';
                }

                // Progress bar at bottom
                const progress = exitZone ? Math.min(100, Math.floor((player.x / exitZone.x) * 100)) : 0;
                const barW = 200;
                const barH = 6;
                const barX = W - barW - 15;
                const barY = H - 20;
                ctx.fillStyle = 'rgba(0,0,0,0.6)';
                ctx.fillRect(barX - 2, barY - 2, barW + 4, barH + 4);
                ctx.fillStyle = '#333';
                ctx.fillRect(barX, barY, barW, barH);
                const progGrad = ctx.createLinearGradient(barX, 0, barX + barW, 0);
                progGrad.addColorStop(0, '#e94560');
                progGrad.addColorStop(1, '#f0c040');
                ctx.fillStyle = progGrad;
                ctx.fillRect(barX, barY, barW * (progress / 100), barH);
                ctx.fillStyle = '#fff';
                ctx.font = '10px "Segoe UI", Arial, sans-serif';
                ctx.textAlign = 'right';
                ctx.fillText(progress + '%', barX + barW, barY - 4);
                ctx.textAlign = 'start';
            }

            function render() {
                ctx.clearRect(0, 0, W, H);

                // Apply screen shake
                const shakeX = (Math.random() - 0.5) * shakeAmount;
                const shakeY = (Math.random() - 0.5) * shakeAmount;
                const camX = camera.x + shakeX;
                const camY = camera.y + shakeY;

                // Draw background
                drawBackground(ctx, camX, camY);

                // Draw all platforms
                platforms.forEach(p => drawPlatform(ctx, p, camX, camY));

                // Draw hazards
                hazards.forEach(h => drawHazard(ctx, h, camX, camY));

                // Draw checkpoints
                checkpoints.forEach(cp => drawCheckpoint(ctx, cp, camX, camY));

                // Draw exit
                drawExit(ctx, camX, camY);

                // Draw particles behind player
                drawParticles(ctx, camX, camY);

                // Draw player
                drawPlayerCharacter(ctx, camX, camY);

                // Draw UI
                drawUI(ctx);

                // Section labels (subtle)
                const sectionLabels = [
                    { x: 100, text: 'SEL BLOK', color: 'rgba(255,255,255,0.15)' },
                    { x: 650, text: 'KORIDOR LASER', color: 'rgba(255,100,100,0.2)' },
                    { x: 1300, text: 'LAPANGAN PENJARA', color: 'rgba(255,255,255,0.15)' },
                    { x: 2000, text: 'TEROWONGAN', color: 'rgba(255,255,255,0.12)' },
                    { x: 2800, text: 'TANTANGAN AKHIR', color: 'rgba(255,200,100,0.2)' },
                    { x: 3700, text: 'TEMBOK & KEBEBASAN', color: 'rgba(100,255,100,0.2)' },
                ];
                sectionLabels.forEach(sl => {
                    const lsx = sl.x - camX;
                    if (lsx > -200 && lsx < W + 200) {
                        ctx.fillStyle = sl.color;
                        ctx.font = 'bold 28px "Segoe UI", Arial, sans-serif';
                        ctx.textAlign = 'center';
                        ctx.fillText(sl.text, lsx, 80 - camY * 0.3);
                        ctx.textAlign = 'start';
                    }
                });
            }

            // ============ MAIN GAME LOOP ============
            function gameLoop() {
                update();
                render();
                requestAnimationFrame(gameLoop);
            }

            // ============ INITIALIZE ============
            function init() {
                buildLevel();
                resetPlayer();
                camera.x = player.x - W / 3;
                camera.y = player.y - H / 2;
                camera.targetX = camera.x;
                camera.targetY = camera.y;
                updateUI();
            }

            init();
            gameLoop();

            // Handle window resize for canvas scaling
            function handleResize() {
                const wrapper = document.querySelector('.game-wrapper');
                if (!wrapper) return;
                const maxWidth = Math.min(window.innerWidth - 20, 820);
                canvas.style.width = maxWidth + 'px';
                canvas.style.height = (maxWidth * (H / W)) + 'px';
            }
            window.addEventListener('resize', handleResize);
            handleResize();

            console.log('🏚️ Prison Escape Obby siap!');
            console.log('🎮 Gunakan WASD atau Panah untuk bergerak, SPACE untuk lompat');
            console.log('🚩 Capai checkpoint untuk menyimpan progress');
            console.log('🔑 Capai pintu BEBAS untuk menang!');
            console.log('💡 Tips: Laser menyala dan mati bergantian - tunggu momen yang tepat!');
            console.log('⚠️ Platform rapuh akan hancur jika diinjak terlalu lama!');
        })();
    </script>
</body>
</html>
