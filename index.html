<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Neon Crawler: Zenith Edition</title>
    <style>
        body { 
            background: #050505; color: #0ff; font-family: 'Courier New', monospace; 
            display: flex; flex-direction: column; align-items: center; justify-content: center; 
            height: 100vh; margin: 0; overflow: hidden; 
        }
        
        #container {
            position: relative;
            width: 600px;
            height: 600px;
            border: 2px solid #0ff;
            box-shadow: 0 0 20px #0ff;
        }

        /* CRT Arcade Effects */
        #container::after {
            content: " "; display: block; position: absolute; top: 0; left: 0; bottom: 0; right: 0;
            background: linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.25) 50%), 
                        linear-gradient(90deg, rgba(255, 0, 0, 0.05), rgba(0, 255, 0, 0.02), rgba(0, 0, 255, 0.05));
            background-size: 100% 4px, 3px 100%; pointer-events: none; z-index: 10;
        }

        #container::before {
            content: " "; display: block; position: absolute; top: 0; left: 0; bottom: 0; right: 0;
            background: radial-gradient(circle, rgba(18, 16, 16, 0) 40%, rgba(0, 0, 0, 0.4) 100%);
            box-shadow: inset 0 0 80px rgba(0,0,0,0.5); pointer-events: none; z-index: 11;
            animation: flicker 0.1s infinite;
        }

        @keyframes flicker { 0% { opacity: 0.97; } 50% { opacity: 1; } 100% { opacity: 0.98; } }

        canvas { background: #000; display: block; }
        .ui { margin-top: 15px; text-transform: uppercase; letter-spacing: 2px; font-size: 12px; }
    </style>
</head>
<body>

    <div id="container">
        <canvas id="gameCanvas" width="600" height="600"></canvas>
    </div>
    <div id="status" class="ui">Press Start or Enter to Boot System</div>

<script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const status = document.getElementById('status');

    // --- CONFIG ---
    const gridSize = 30;
    const cols = canvas.width / gridSize;
    const rows = canvas.height / gridSize;
    const DASH_COOLDOWN_MS = 800;
    const FREEZE_DURATION = 5000;
    const SPEEDRUN_LIMIT = 10000;

    // --- STATE ---
    let gameState = 'START'; // START, PLAYING, GAMEOVER
    let player = { x: 1, y: 1 }, goal = { x: cols-2, y: rows-2 };
    let walls = [], enemies = [], shards = [], trail = [], powerups = [];
    let score = 0, levelCount = 1, highScore = localStorage.getItem('neonCrawlerHighScore') || 0;
    let lastInputTime = 0, dashCooldown = 0, freezeUntil = 0, levelStartTime = 0;
    let musicStarted = false, isNewRecord = false;

    // --- AUDIO ENGINE ---
    const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    function playNote(freq, type, duration, vol) {
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type; osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
        gain.gain.setValueAtTime(vol, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + duration);
        osc.connect(gain); gain.connect(audioCtx.destination);
        osc.start(); osc.stop(audioCtx.currentTime + duration);
    }

    function startAudio() { if(!musicStarted) { audioCtx.resume(); musicStarted = true; } }

    // --- CORE LOGIC ---
    function generateLevel() {
        walls = []; trail = []; powerups = [];
        const maze = Array.from({ length: rows }, () => Array(cols).fill(true));
        const stack = [{x: 1, y: 1}];
        maze[1][1] = false;

        while (stack.length > 0) {
            const curr = stack[stack.length - 1];
            const neighbors = [
                {x: curr.x, y: curr.y-2, dx: 0, dy: -1}, {x: curr.x, y: curr.y+2, dx: 0, dy: 1},
                {x: curr.x-2, y: curr.y, dx: -1, dy: 0}, {x: curr.x+2, y: curr.y, dx: 1, dy: 0}
            ].filter(n => n.x > 0 && n.x < cols-1 && n.y > 0 && n.y < rows-1 && maze[n.y][n.x]);

            if (neighbors.length > 0) {
                const next = neighbors[Math.floor(Math.random() * neighbors.length)];
                maze[next.y][next.x] = false;
                maze[curr.y + next.dy][curr.x + next.dx] = false;
                stack.push(next);
            } else stack.pop();
        }

        for(let y=0; y<rows; y++) for(let x=0; x<cols; x++) if(maze[y][x]) walls.push({x, y});
        spawnEntities();
        levelStartTime = Date.now();
    }

    function spawnEntities() {
        enemies = []; shards = [];
        const enemyCount = Math.min(3 + Math.floor(levelCount/2), 8);
        for(let i=0; i<enemyCount; i++) enemies.push({x: cols-2, y: Math.floor(Math.random()*(rows-2))+1, dx:-1, dy:0});
        for(let i=0; i<5; i++) {
            let sx, sy; do { sx = Math.floor(Math.random()*cols); sy = Math.floor(Math.random()*rows); } while(walls.some(w=>w.x===sx && w.y===sy));
            shards.push({x: sx, y: sy});
        }
        let px, py; do { px = Math.floor(Math.random()*cols); py = Math.floor(Math.random()*rows); } while(walls.some(w=>w.x===px && w.y===py));
        powerups.push({x: px, y: py});
    }

    function move(dx, dy, isDash = false) {
        if(gameState !== 'PLAYING') return;
        const now = Date.now();
        if(now - lastInputTime < 120 && !isDash) return;

        let dist = isDash ? 3 : 1;
        let nx = player.x, ny = player.y;

        for(let i=0; i<dist; i++){
            if(!walls.some(w=>w.x===nx+dx && w.y===ny+dy) && nx+dx>=0 && nx+dx<cols && ny+dy>=0 && ny+dy<rows){
                nx+=dx; ny+=dy;
            } else break;
        }

        if(nx !== player.x || ny !== player.y) {
            player.x = nx; player.y = ny; lastInputTime = now;
            if(isDash) { dashCooldown = now + DASH_COOLDOWN_MS; triggerHaptic(0.4, 100); }
            if(player.x === goal.x && player.y === goal.y) winLevel();
        }
    }

    function winLevel() {
        const bonus = Math.max(0, Math.floor((SPEEDRUN_LIMIT - (Date.now() - levelStartTime))/10));
        score += 100 + bonus; levelCount++;
        player = {x: 1, y: 1}; generateLevel();
        playNote(440, 'sine', 0.2, 0.1);
    }

    function triggerHaptic(s, d) {
        const gp = navigator.getGamepads()[0];
        if(gp?.vibrationActuator) gp.vibrationActuator.playEffect("dual-rumble", {duration: d, strongMagnitude: s, weakMagnitude: s});
    }

    function endGame() {
        gameState = 'GAMEOVER';
        if(score > highScore) { highScore = score; localStorage.setItem('neonCrawlerHighScore', highScore); isNewRecord = true; }
        triggerHaptic(1.0, 500);
    }

    // --- MAIN LOOP ---
    function update() {
        const now = Date.now();
        const gp = navigator.getGamepads()[0];
        if(status) status.innerText = gp ? `Controller: ${gp.id.split(' ')[0]}` : "Use WASD or Connect Controller";

        if(gameState === 'START' || gameState === 'GAMEOVER') {
            if(gp?.buttons[0].pressed || gp?.buttons[9].pressed) { startAudio(); gameState = 'PLAYING'; score=0; levelCount=1; generateLevel(); }
            return;
        }

        const isFrozen = now < freezeUntil;
        if(!isFrozen && now % 150 < 20) {
            enemies.forEach(en => {
                if(walls.some(w=>w.x===en.x+en.dx && w.y===en.y+en.dy)) {
                    const dirs = [[0,1],[0,-1],[1,0],[-1,0]]; const d = dirs[Math.floor(Math.random()*4)];
                    en.dx = d[0]; en.dy = d[1];
                } else { en.x += en.dx; en.y += en.dy; }
            });
        }

        enemies.forEach(en => { if(en.x === player.x && en.y === player.y) endGame(); });
        shards = shards.filter(s => { if(s.x === player.x && s.y === player.y) { score+=50; playNote(880, 'sine', 0.05, 0.05); return false; } return true; });
        powerups = powerups.filter(p => { if(p.x === player.x && p.y === player.y) { freezeUntil = now + FREEZE_DURATION; triggerHaptic(0.5, 200); return false; } return true; });

        if(gp) {
            const th = 0.5; const dsh = (gp.buttons[7].pressed || gp.buttons[5].pressed) && now > dashCooldown;
            if(gp.axes[0] < -th || gp.buttons[14].pressed) move(-1,0, dsh);
            else if(gp.axes[0] > th || gp.buttons[15].pressed) move(1,0, dsh);
            else if(gp.axes[1] < -th || gp.buttons[12].pressed) move(0,-1, dsh);
            else if(gp.axes[1] > th || gp.buttons[13].pressed) move(0,1, dsh);
        }

        // Music Heartbeat
        if(now % 500 < 20) playNote(now % 1000 < 500 ? 55 : 41, 'square', 0.2, 0.03);
    }

    function draw() {
        ctx.fillStyle = '#050505'; ctx.fillRect(0,0,600,600);
        
        if(gameState === 'START') {
            ctx.textAlign = "center"; ctx.fillStyle = "#0ff"; ctx.font = "bold 50px Courier";
            ctx.fillText("NEON CRAWLER", 300, 280);
            ctx.font = "20px Courier"; ctx.fillText("PRESS START TO BOOT", 300, 350);
        } else {
            // Walls pulsing
            const pulse = Math.sin(Date.now()/200)*2;
            ctx.strokeStyle = '#1a0033'; ctx.lineWidth = 2;
            walls.forEach(w => ctx.strokeRect(w.x*gridSize, w.y*gridSize, gridSize, gridSize));

            // Shards & Powerups
            ctx.shadowBlur = 10; ctx.fillStyle = "#ff0";
            powerups.forEach(p => ctx.fillRect(p.x*gridSize+10, p.y*gridSize+10, 10, 10));
            ctx.fillStyle = "#fff"; shards.forEach(s => ctx.fillRect(s.x*gridSize+12, s.y*gridSize+12, 6, 6));

            // Entities
            const isFrozen = Date.now() < freezeUntil;
            ctx.shadowColor = isFrozen ? "#00f" : "#f04"; ctx.fillStyle = isFrozen ? "#44f" : "#f04";
            enemies.forEach(en => { ctx.beginPath(); ctx.arc(en.x*gridSize+15, en.y*gridSize+15, 10, 0, 7); ctx.fill(); });

            ctx.shadowColor = "#0ff"; ctx.fillStyle = "#0ff"; 
            trail.push({x: player.x, y: player.y}); if(trail.length > 8) trail.shift();
            trail.forEach((t,i) => { ctx.globalAlpha = i/10; ctx.fillRect(t.x*gridSize+7, t.y*gridSize+7, 16, 16); });
            ctx.globalAlpha = 1; ctx.fillRect(player.x*gridSize+7, player.y*gridSize+7, 16, 16);

            ctx.shadowColor = "#f0f"; ctx.fillStyle = "#f0f"; ctx.fillRect(goal.x*gridSize+5, goal.y*gridSize+5, 20, 20);

            // HUD
            ctx.shadowBlur = 0; ctx.fillStyle = "#0ff"; ctx.font = "14px monospace"; ctx.textAlign="left";
            ctx.fillText(`SCORE: ${score}  LVL: ${levelCount}`, 20, 30);
            ctx.textAlign="right"; ctx.fillText(`BEST: ${highScore}`, 580, 30);
            
            const rem = Math.max(0, (SPEEDRUN_LIMIT - (Date.now()-levelStartTime))/1000);
            ctx.textAlign="center"; ctx.fillStyle = rem < 3 ? "#f04" : "#0ff";
            ctx.fillText(`BONUS: ${rem.toFixed(2)}s`, 300, 30);

            if(gameState === 'GAMEOVER') {
                ctx.fillStyle = "rgba(0,0,0,0.8)"; ctx.fillRect(0,0,600,600);
                ctx.fillStyle = "#f04"; ctx.font = "40px Courier"; ctx.fillText(isNewRecord ? "NEW RECORD!" : "SYSTEM FAILURE", 300, 280);
                ctx.font = "20px Courier"; ctx.fillStyle = "#0ff"; ctx.fillText("PRESS START TO REBOOT", 300, 330);
            }
        }

        update();
        requestAnimationFrame(draw);
    }

    window.addEventListener('keydown', (e) => {
        if(e.key === 'Enter') { startAudio(); if(gameState !== 'PLAYING') restart(); }
        const k = {ArrowUp:[0,-1],ArrowDown:[0,1],ArrowLeft:[-1,0],ArrowRight:[1,0],w:[0,-1],s:[0,1],a:[-1,0],d:[1,0]}[e.key];
        if(k) move(k[0], k[1], e.shiftKey || e.code === 'Space');
    });

    function restart() { score=0; levelCount=1; gameState='PLAYING'; isNewRecord=false; generateLevel(); }

    draw();
</script>
</body>
</html>
