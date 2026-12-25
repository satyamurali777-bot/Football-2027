<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" content="#0f172a">
<title>3D Penalty Champion</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; user-select: none; -webkit-user-select: none; }
  body { overflow: hidden; background: #090d16; font-family: 'Segoe UI', Roboto, sans-serif; touch-action: none; }
  canvas { display: block; width: 100vw; height: 100vh; }
  #hud {
    position: absolute; top: 14px; left: 14px; right: 14px;
    display: flex; justify-content: space-between; align-items: center; gap: 6px;
    color: #fff; font-weight: 800; font-size: 14px; text-shadow: 0 2px 6px rgba(0,0,0,0.9);
    pointer-events: none; z-index: 5;
  }
  .pill { background: rgba(15, 23, 42, 0.78); padding: 8px 12px; border-radius: 20px; border: 1px solid rgba(255,255,255,0.2); }
  #banner {
    position: absolute; top: 30%; left: 50%; transform: translate(-50%, -50%);
    color: #facc15; font-size: 30px; font-weight: 900; text-align: center; width: 90%;
    text-shadow: 0 4px 14px rgba(0,0,0,0.95); pointer-events: none; z-index: 6;
  }
  .overlay {
    position: absolute; inset: 0; background: radial-gradient(circle at center, rgba(15,23,42,0.88), rgba(5,8,17,0.96));
    display: flex; flex-direction: column; justify-content: center; align-items: center;
    color: #fff; text-align: center; padding: 24px; z-index: 10;
  }
  .overlay h1 { font-size: 34px; color: #4ade80; margin-bottom: 8px; letter-spacing: 1px; }
  .overlay p { font-size: 15px; color: #cbd5e1; margin-bottom: 22px; max-width: 320px; line-height: 1.5; }
  .btn-group { display: flex; flex-direction: column; gap: 14px; width: 100%; max-width: 270px; }
  button {
    background: linear-gradient(135deg, #22c55e, #15803d); color: #fff; border: none;
    padding: 15px 24px; font-size: 18px; font-weight: 800; border-radius: 30px;
    box-shadow: 0 6px 20px rgba(34, 197, 94, 0.4); cursor: pointer; width: 100%;
  }
  button.secondary {
    background: linear-gradient(135deg, #3b82f6, #1d4ed8);
    box-shadow: 0 6px 20px rgba(59, 130, 246, 0.4);
  }
  button:active { transform: scale(0.96); }
  #turnBadge {
    position: absolute; top: 60px; left: 50%; transform: translateX(-50%);
    background: #eab308; color: #0f172a; font-weight: 900; font-size: 13px;
    padding: 5px 14px; border-radius: 14px; display: none; z-index: 5;
  }
</style>
</head>
<body>

<div id="hud" style="display:none;">
  <div class="pill" id="scoreBox">SCORE: 0</div>
  <div class="pill" id="levelBox">LVL 1</div>
  <div class="pill" id="livesBox">BALLS: 5</div>
</div>
<div id="turnBadge">PLAYER 1 KICK</div>
<div id="banner"></div>

<div id="startScreen" class="overlay">
  <h1>⚽ 3D PENALTY PRO</h1>
  <p>Swipe up to shoot! Bend your swipe left or right to curve shots around jumping defenders and hit the golden ring.</p>
  <div class="btn-group">
    <button onclick="startGame('solo')">SOLO CAREER MODE</button>
    <button class="secondary" onclick="startGame('2p')">2-PLAYER SHOOTOUT</button>
  </div>
</div>

<div id="gameOverScreen" class="overlay" style="display:none;">
  <h1 id="endTitle" style="color:#f87171;">FULL TIME!</h1>
  <p id="finalStats">Score: 0 | Best: 0</p>
  <div class="btn-group">
    <button onclick="showMenu()">MAIN MENU</button>
  </div>
</div>

<script src="https://cloudflare.com"></script>
<script>
  // --- AUDIO ENGINE ---
  const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  function playTone(freq, type, duration, vol=0.2) {
    if (audioCtx.state === 'suspended') audioCtx.resume();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = type; osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
    gain.gain.setValueAtTime(vol, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + duration);
    osc.connect(gain); gain.connect(audioCtx.destination);
    osc.start(); osc.stop(audioCtx.currentTime + duration);
  }

  // --- 3D SCENE & STADIUM ---
  const scene = new THREE.Scene();
  scene.background = new THREE.Color(0x090d16);
  scene.fog = new THREE.Fog(0x090d16, 28, 75);

  const camera = new THREE.PerspectiveCamera(55, window.innerWidth / window.innerHeight, 0.1, 120);
  const renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  renderer.shadowMap.enabled = true;
  document.body.appendChild(renderer.domElement);

  // Lights & Night Floodlights
  scene.add(new THREE.AmbientLight(0xffffff, 0.6));
  const dirLight = new THREE.DirectionalLight(0xffffff, 0.95);
  dirLight.position.set(12, 24, 12);
  dirLight.castShadow = true;
  scene.add(dirLight);

  // Striped Pitch
  const pitch = new THREE.Mesh(
    new THREE.PlaneGeometry(36, 68),
    new THREE.MeshStandardMaterial({ color: 0x166534, roughness: 0.85 })
  );
  pitch.rotation.x = -Math.PI / 2;
  pitch.receiveShadow = true;
  scene.add(pitch);

  // Stadium Stands & Floodlight Towers
  const standMat = new THREE.MeshStandardMaterial({ color: 0x1e293b });
  const backStand = new THREE.Mesh(new THREE.BoxGeometry(44, 9, 6), standMat);
  backStand.position.set(0, 4.5, -28);
  const leftStand = new THREE.Mesh(new THREE.BoxGeometry(6, 8, 60), standMat);
  leftStand.position.set(-20, 4, -5);
  const rightStand = new THREE.Mesh(new THREE.BoxGeometry(6, 8, 60), standMat);
  rightStand.position.set(20, 4, -5);
  scene.add(backStand, leftStand, rightStand);

  // White Pitch Lines
  const lineMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
  const goalLine = new THREE.Mesh(new THREE.PlaneGeometry(24, 0.2), lineMat);
  goalLine.rotation.x = -Math.PI / 2; goalLine.position.set(0, 0.01, -20);
  const boxLine = new THREE.Mesh(new THREE.PlaneGeometry(18, 0.16), lineMat);
  boxLine.rotation.x = -Math.PI / 2; boxLine.position.set(0, 0.01, -7);
  scene.add(goalLine, boxLine);

  // Goalposts & Net
  const postMat = new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.25 });
  const leftPost = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.13, 3.2, 16), postMat);
  leftPost.position.set(-4.2, 1.6, -20);
  const rightPost = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.13, 3.2, 16), postMat);
  rightPost.position.set(4.2, 1.6, -20);
  const crossbar = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.13, 8.66, 16), postMat);
  crossbar.rotation.z = Math.PI / 2; crossbar.position.set(0, 3.2, -20);
  const net = new THREE.Mesh(
    new THREE.BoxGeometry(8.4, 3.2, 2.2),
    new THREE.MeshBasicMaterial({ color: 0xffffff, wireframe: true, transparent: true, opacity: 0.22 })
  );
  net.position.set(0, 1.6, -21.1);
  scene.add(leftPost, rightPost, crossbar, net);

  // Bonus Golden Target
  const targetRing = new THREE.Mesh(
    new THREE.TorusGeometry(0.68, 0.11, 12, 24),
    new THREE.MeshStandardMaterial({ color: 0xfacc15, emissive: 0xb45309 })
  );
  targetRing.position.set(3.0, 2.3, -19.85);
  scene.add(targetRing);

  // Goalkeeper
  const keeperGroup = new THREE.Group();
  const keeperBody = new THREE.Mesh(
    new THREE.BoxGeometry(0.95, 1.75, 0.5),
    new THREE.MeshStandardMaterial({ color: 0xf97316 })
  );
  keeperBody.position.y = 0.95;
  const keeperHead = new THREE.Mesh(
    new THREE.SphereGeometry(0.33, 16, 16),
    new THREE.MeshStandardMaterial({ color: 0xfde047 })
  );
  keeperHead.position.y = 2.08;
  keeperGroup.add(keeperBody, keeperHead);
  keeperGroup.position.set(0, 0, -19.5);
  scene.add(keeperGroup);

  // Jumping Defensive Wall
  const wallGroup = new THREE.Group();
  for (let i = -1; i <= 1; i++) {
    const def = new THREE.Mesh(
      new THREE.BoxGeometry(0.75, 1.85, 0.45),
      new THREE.MeshStandardMaterial({ color: 0x3b82f6 })
    );
    def.position.set(i * 0.95, 0.92, 0);
    wallGroup.add(def);
  }
  wallGroup.position.set(0, 0, -11);
  wallGroup.visible = false;
  scene.add(wallGroup);

  // 3D Football with Procedural Pentagon Texture
  const ballCanvas = document.createElement('canvas');
  ballCanvas.width = 256; ballCanvas.height = 256;
  const bCtx = ballCanvas.getContext('2d');
  bCtx.fillStyle = '#ffffff'; bCtx.fillRect(0, 0, 256, 256);
  bCtx.fillStyle = '#111827';
  for (let y = 0; y < 256; y += 64) {
    for (let x = 0; x < 256; x += 64) {
      bCtx.beginPath(); bCtx.arc(x + ((y/64)%2)*32, y + 32, 16, 0, Math.PI * 2); bCtx.fill();
    }
  }
  const ballTex = new THREE.CanvasTexture(ballCanvas);
  const ball = new THREE.Mesh(
    new THREE.SphereGeometry(0.36, 24, 24),
    new THREE.MeshStandardMaterial({ map: ballTex, roughness: 0.35 })
  );
  ball.castShadow = true;
  scene.add(ball);

  // --- GAME STATE ---
  let gameMode = 'solo';
  let score = 0, bestScore = Number(localStorage.getItem('fb3d_best') || 0);
  let p1Score = 0, p2Score = 0, p1Shots = 0, p2Shots = 0, currentTurn = 1;
  let lives = 5, level = 1, goalsInLevel = 0, streak = 0;
  let playing = false, kicked = false, resolved = false;
  let vel = new THREE.Vector3(), curve = 0;
  let keeperTargetX = 0, keeperSpeed = 4.6, wallJumpY = 0;
  let swipePoints = [];

  function showBanner(text, color='#facc15') {
    const b = document.getElementById('banner');
    b.style.color = color; b.innerText = text;
    setTimeout(() => { if (b.innerText === text) b.innerText = ''; }, 1650);
  }

  function updateHUD() {
    if (gameMode === 'solo') {
      document.getElementById('scoreBox').innerText = `SCORE: ${score}`;
      document.getElementById('levelBox').innerText = `LVL ${level}`;
      document.getElementById('livesBox').innerText = `BALLS: ${lives}`;
      document.getElementById('turnBadge').style.display = 'none';
    } else {
      document.getElementById('scoreBox').innerText = `P1: ${p1Score}`;
      document.getElementById('levelBox').innerText = `SHOT ${Math.min(5, p1Shots + 1)}/5`;
      document.getElementById('livesBox').innerText = `P2: ${p2Score}`;
      const badge = document.getElementById('turnBadge');
      badge.style.display = 'block';
      badge.innerText = currentTurn === 1 ? 'PLAYER 1 KICK' : 'PLAYER 2 KICK';
      badge.style.background = currentTurn === 1 ? '#4ade80' : '#60a5fa';
    }
  }

  function resetRound() {
    kicked = false; resolved = false;
    vel.set(0, 0, 0); curve = 0; wallJumpY = 0;
    const xOffset = (gameMode === 'solo' && level === 1) ? 0 : (Math.random() * 5 - 2.5);
    const zOffset = (gameMode === 'solo' && level === 1) ? 0 : (Math.random() * 4 - 2);
    ball.position.set(xOffset, 0.36, zOffset);
    ball.rotation.set(0, 0, 0);

    keeperGroup.position.set(0, 0, -19.5);
    keeperGroup.rotation.set(0, 0, 0);
    keeperTargetX = 0;

    wallGroup.visible = (gameMode === 'solo' && level >= 2) || (gameMode === '2p' && p1Shots >= 2);
    wallGroup.position.set(Math.random() * 3 - 1.5, 0, -11);

    targetRing.position.x = Math.random() > 0.5 ? 2.9 : -2.9;
    targetRing.position.y = 1.6 + Math.random() * 0.9;
    updateHUD();
  }

  function showMenu() {
    document.getElementById('gameOverScreen').style.display = 'none';
    document.getElementById('startScreen').style.display = 'flex';
  }

  function startGame(mode) {
    gameMode = mode;
    score = 0; lives = 5; level = 1; goalsInLevel = 0; streak = 0; keeperSpeed = 4.6;
    p1Score = 0; p2Score = 0; p1Shots = 0; p2Shots = 0; currentTurn = 1;
    playing = true;
    document.getElementById('startScreen').style.display = 'none';
    document.getElementById('gameOverScreen').style.display = 'none';
    document.getElementById('hud').style.display = 'flex';
    resetRound();
    showBanner("SWIPE UP TO SHOOT!");
  }

  // --- TOUCH SWIPE INPUT ---
  window.addEventListener('pointerdown', e => {
    if (!playing || kicked) return;
    swipePoints = [{ x: e.clientX, y: e.clientY }];
  });
  window.addEventListener('pointermove', e => {
    if (!playing || kicked || swipePoints.length === 0) return;
    swipePoints.push({ x: e.clientX, y: e.clientY });
  });
  window.addEventListener('pointerup', () => {
    if (!playing || kicked || swipePoints.length < 2) return;
    const start = swipePoints[0];
    const end = swipePoints[swipePoints.length - 1];
    const mid = swipePoints[Math.floor(swipePoints.length / 2)];
    const dy = start.y - end.y;
    const dx = end.x - start.x;

    if (dy > 38) {
      kicked = true;
      wallJumpY = 0.75; // Defenders jump!
      playTone(155, 'triangle', 0.16, 0.32);

      const aimX = Math.max(-1.25, Math.min(1.25, dx / (window.innerWidth * 0.38)));
      const powerY = Math.max(0.55, Math.min(1.18, dy / (window.innerHeight * 0.44)));
      const straightMidX = (start.x + end.x) / 2;
      curve = Math.max(-1.55, Math.min(1.55, (mid.x - straightMidX) / (window.innerWidth * 0.17)));

      vel.set(aimX * 11.2, powerY * 8.3, -26.5 * powerY);

      const timeToGoal = Math.abs((-19.5 - ball.position.z) / vel.z);
      const predictedX = ball.position.x + vel.x * timeToGoal + curve * 1.85 + (Math.random() * 2.1 - 1.05);
      keeperTargetX = Math.max(-3.35, Math.min(3.35, predictedX));
    }
    swipePoints = [];
  });

  function advance2PTurn() {
    if (currentTurn === 1) { p1Shots++; currentTurn = 2; }
    else { p2Shots++; currentTurn = 1; }

    if (p1Shots >= 5 && p2Shots >= 5) {
      playing = false;
      document.getElementById('hud').style.display = 'none';
      document.getElementById('turnBadge').style.display = 'none';
      const winner = p1Score > p2Score ? "PLAYER 1 WINS! 🏆" : (p2Score > p1Score ? "PLAYER 2 WINS! 🏆" : "DRAW MATCH! 🤝");
      document.getElementById('endTitle').innerText = winner;
      document.getElementById('endTitle').style.color = '#4ade80';
      document.getElementById('finalStats').innerText = `PLAYER 1: ${p1Score}  |  PLAYER 2: ${p2Score}`;
      document.getElementById('gameOverScreen').style.display = 'flex';
    } else {
      resetRound();
    }
  }

  function handleGoal(bonus) {
    if (resolved) return;
    resolved = true;
    playTone(540, 'sine', 0.35, 0.25);

    if (gameMode === '2p') {
      if (currentTurn === 1) p1Score++; else p2Score++;
      showBanner(bonus ? 'TOP BIN GOAL!' : 'GOAL!', '#4ade80');
      updateHUD();
      setTimeout(advance2PTurn, 1650);
      return;
    }

    streak++;
    const pts = (bonus ? 250 : 100) + (streak > 1 ? streak * 25 : 0);
    score += pts; goalsInLevel++;
    if (score > bestScore) { bestScore = score; localStorage.setItem('fb3d_best', bestScore); }

    if (goalsInLevel >= 3) {
      level++; goalsInLevel = 0; keeperSpeed += 0.85;
      showBanner(`LEVEL ${level}! +${pts}`, '#4ade80');
    } else {
      showBanner(bonus ? `TOP CORNER! +${pts}!` : `GOAL! +${pts}!`, '#4ade80');
    }
    updateHUD();
    setTimeout(resetRound, 1650);
  }

  function handleFail(msg) {
    if (resolved) return;
    resolved = true;
    playTone(125, 'sawtooth', 0.3, 0.22);
    showBanner(msg, '#f87171');

    if (gameMode === '2p') {
      setTimeout(advance2PTurn, 1650);
      return;
    }

    streak = 0; lives--;
    updateHUD();
    if (lives <= 0) {
      playing = false;
      setTimeout(() => {
        document.getElementById('hud').style.display = 'none';
        document.getElementById('endTitle').innerText = 'FULL TIME!';
        document.getElementById('endTitle').style.color = '#f87171';
        document.getElementById('finalStats').innerText = `FINAL SCORE: ${score}  |  BEST: ${bestScore}`;
        document.getElementById('gameOverScreen').style.display = 'flex';
      }, 1500);
    } else {
      setTimeout(resetRound, 1650);
    }
  }

  // --- MAIN LOOP ---
  let lastTime = performance.now();
  function animate(now) {
    requestAnimationFrame(animate);
    const dt = Math.min(0.05, (now - lastTime) / 1000);
    lastTime = now;

    targetRing.rotation.z += dt * 2.2;

    if (wallGroup.visible && wallJumpY > 0) {
      wallGroup.position.y = Math.min(0.75, wallGroup.position.y + dt * 3.5);
    } else {
      wallGroup.position.y = 0;
    }

    if (kicked) {
      vel.y -= 14.5 * dt;
      vel.x += curve * 7.6 * dt;
      ball.position.addScaledVector(vel, dt);
      ball.rotation.x -= 13 * dt;
      ball.rotation.y += curve * 11 * dt;

      if (ball.position.y < 0.36) { ball.position.y = 0.36; vel.y *= -0.5; }

      const diffX = keeperTargetX - keeperGroup.position.x;
      keeperGroup.position.x += Math.sign(diffX) * Math.min(Math.abs(diffX), keeperSpeed * dt);
      if (Math.abs(diffX) > 0.3) keeperGroup.rotation.z = diffX > 0 ? -0.92 : 0.92;

      if (!resolved && wallGroup.visible && Math.abs(ball.position.z - wallGroup.position.z) < 0.65) {
        if (Math.abs(ball.position.x - wallGroup.position.x) < 1.55 && ball.position.y < (1.9 + wallGroup.position.y)) {
          vel.z *= -0.4;
          handleFail('BLOCKED BY WALL!');
        }
      }

      if (!resolved && Math.abs(ball.position.z - (-19.5)) < 0.78) {
        if (Math.abs(ball.position.x - keeperGroup.position.x) < 0.88 && ball.position.y < 2.35) {
          vel.z *= -0.5;
          handleFail('SAVED BY KEEPER!');
        }
      }

      if (!resolved && ball.position.z <= -20.0) {
        if (Math.abs(ball.position.x) < 4.05 && ball.position.y < 3.12) {
          const hitBonus = ball.position.distanceTo(targetRing.position) < 1.15;
          handleGoal(hitBonus);
        } else {
          handleFail('MISSED WIDE!');
        }
      }
    }

    const camTarget = new THREE.Vector3(ball.position.x * 0.45, ball.position.y + 2.4, Math.max(-10, ball.position.z + 6.3));
    camera.position.lerp(camTarget, 6 * dt);
    camera.lookAt(ball.position.x * 0.3, 1.3, -20);
    renderer.render(scene, camera);
  }
  animate(performance.now());

  window.addEventListener('resize', () => {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
  });
</script>
</body>
</html>
