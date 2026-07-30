<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>紫の部屋 - 玉が青に染まる（正面壁）</title>
<style>
  html, body {
    margin: 0; padding: 0;
    width: 100%; height: 100%;
    overflow: hidden;
    background: #1a0f2e;
    font-family: 'BIZ UDPGothic', 'Hiragino Sans', sans-serif;
    touch-action: none;
  }
  #canvas-container { width: 100vw; height: 100vh; position: relative; }
  canvas { display: block; width: 100% !important; height: 100% !important; }

  #ui {
    position: fixed;
    left: 0; right: 0; bottom: 0;
    padding: 18px 20px calc(18px + env(safe-area-inset-bottom));
    display: flex;
    flex-direction: column;
    gap: 10px;
    background: linear-gradient(to top, rgba(0,0,0,0.55), rgba(0,0,0,0));
    box-sizing: border-box;
  }
  #controls {
    display: flex;
    align-items: center;
    gap: 14px;
  }
  button {
    min-width: 44px;
    min-height: 44px;
    padding: 0 20px;
    border-radius: 999px;
    border: none;
    background: #7c5cff;
    color: white;
    font-size: 16px;
    font-family: inherit;
    font-weight: 600;
    cursor: pointer;
    touch-action: manipulation;
  }
  button:active { background: #6547d9; }

  #progress-wrap {
    flex: 1;
    height: 10px;
    background: rgba(255,255,255,0.15);
    border-radius: 999px;
    overflow: hidden;
  }
  #progress-bar {
    height: 100%;
    width: 0%;
    background: linear-gradient(90deg, #6fa8ff, #3a7bd5);
    border-radius: 999px;
    transition: width 0.05s linear;
  }
  #time-label {
    color: #e5d9f7;
    font-size: 14px;
    min-width: 74px;
    text-align: right;
    font-variant-numeric: tabular-nums;
  }
  #title {
    position: fixed;
    top: 16px;
    left: 20px;
    color: #e5d9f7;
    font-size: 14px;
    letter-spacing: 0.02em;
    opacity: 0.75;
    pointer-events: none;
  }
</style>
</head>
<body>
<div id="canvas-container"></div>
<div id="title">紫の部屋 — 玉が青に染まる — 60秒</div>
<!-- 正面壁メイン・扉なし・青にばらつきあり版 -->
<div id="ui">
  <div id="controls">
    <button id="playBtn">再生</button>
    <div id="progress-wrap"><div id="progress-bar"></div></div>
    <div id="time-label">0.0 / 60.0s</div>
  </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js"></script>
<script>
(function(){
  "use strict";

  // ================= 基本設定 =================
  const TOTAL_DURATION = 60.0;   // 色が青に変わりきるまでの時間（この後は揺らぎがループし続ける）

  const COLORS = {
    red:    0xff3b5c,
    blue:   0x3ac8ff,
    yellow: 0xffd23a,
    green:  0x39ff7a,
    purple: 0xb84dff
  };
  const COLOR_KEYS = ['red','yellow','green','purple'];
  const BALL_RADIUS = 0.42;

  // 最終的な「青」にばらつきを持たせる。
  // ほとんどはネオンのように明るく光る青だが、彩度・明度・色相に幅を持たせ、
  // さらにごく一部（約8%）はあまり光らない「くすんだ青」にする。
  function makeTargetBlueVariant(){
    const hue = Math.round(randRange(200, 216));     // 青の中でも少し幅を持たせる(水色寄り〜藍寄り)
    const sat = Math.round(randRange(75, 100));
    const light = Math.round(randRange(45, 60));
    return {
      color: new THREE.Color(`hsl(${hue}, ${sat}%, ${light}%)`),
      emissiveIntensity: randRange(0.22, 0.42)
    };
  }

  // ================= 部屋の寸法 =================
  const ROOM_WIDTH = 20;
  const ROOM_DEPTH = 9;
  const ROOM_HEIGHT = 9;

  // ================= シーン =================
  const container = document.getElementById('canvas-container');
  const scene = new THREE.Scene();
  scene.background = new THREE.Color(0x2a1547);
  scene.fog = new THREE.FogExp2(0x2a1547, 0.020);

  function getSize(){
    return { w: container.clientWidth || window.innerWidth, h: container.clientHeight || window.innerHeight };
  }
  const initSize = getSize();
  const camera = new THREE.PerspectiveCamera(55, initSize.w/initSize.h, 0.1, 200);

  const renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  renderer.setSize(initSize.w, initSize.h);
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.0;
  container.appendChild(renderer.domElement);

  function positionCamera(){
    camera.position.set(0, 4.6, 5.6);
    camera.lookAt(0, 3.8, -ROOM_DEPTH/2);
  }
  positionCamera();

  // ================= ライト =================
  const ambient = new THREE.AmbientLight(0x8866cc, 0.5);
  scene.add(ambient);

  const keyLight = new THREE.PointLight(0xffe6b3, 1.0, 40, 2);
  keyLight.position.set(0, 8, 3);
  keyLight.castShadow = true;
  keyLight.shadow.mapSize.set(1024, 1024);
  scene.add(keyLight);

  const glowA = new THREE.PointLight(0xc39bff, 0.7, 25, 2);
  glowA.position.set(-8, 4, -6);
  scene.add(glowA);

  const glowB = new THREE.PointLight(0xff9bd8, 0.5, 20, 2);
  glowB.position.set(8, 3, 6);
  scene.add(glowB);

  const rim = new THREE.DirectionalLight(0xd9c2ff, 0.3);
  rim.position.set(-5, 10, -8);
  scene.add(rim);

  // ================= 床：大理石調タイル =================
  function makeMarbleTexture(baseHue, size){
    const canvas = document.createElement('canvas');
    canvas.width = size; canvas.height = size;
    const ctx = canvas.getContext('2d');
    ctx.fillStyle = `hsl(${baseHue}, 35%, 88%)`;
    ctx.fillRect(0, 0, size, size);
    for (let i = 0; i < 26; i++){
      const alpha = 0.05 + Math.random()*0.12;
      ctx.strokeStyle = `hsla(${baseHue + (Math.random()*20-10)}, 30%, ${40 + Math.random()*20}%, ${alpha})`;
      ctx.lineWidth = 1 + Math.random()*2.5;
      ctx.beginPath();
      let x = Math.random()*size;
      let y = Math.random()*size;
      ctx.moveTo(x, y);
      for (let s = 0; s < 6; s++){
        x += (Math.random()-0.5) * size * 0.35;
        y += (Math.random()-0.5) * size * 0.35;
        ctx.lineTo(x, y);
      }
      ctx.stroke();
    }
    for (let i = 0; i < 8; i++){
      const r = 40 + Math.random()*90;
      const x = Math.random()*size, y = Math.random()*size;
      const grd = ctx.createRadialGradient(x,y,0,x,y,r);
      grd.addColorStop(0, `hsla(${baseHue}, 25%, 95%, 0.08)`);
      grd.addColorStop(1, `hsla(${baseHue}, 25%, 95%, 0)`);
      ctx.fillStyle = grd;
      ctx.fillRect(0,0,size,size);
    }
    return canvas;
  }

  function makeTileFloorTexture(){
    const marble = makeMarbleTexture(265, 512);
    const gridSize = 4096;
    const canvas = document.createElement('canvas');
    canvas.width = gridSize; canvas.height = gridSize;
    const ctx = canvas.getContext('2d');
    const tilesPerSide = 8;
    const tileSize = gridSize / tilesPerSide;
    const groutWidth = tileSize * 0.035;

    for (let ty = 0; ty < tilesPerSide; ty++){
      for (let tx = 0; tx < tilesPerSide; tx++){
        ctx.save();
        ctx.translate(tx*tileSize, ty*tileSize);
        const rotate = Math.random() < 0.5 ? 0 : Math.PI/2;
        ctx.translate(tileSize/2, tileSize/2);
        ctx.rotate(rotate);
        ctx.translate(-tileSize/2, -tileSize/2);
        ctx.drawImage(marble, groutWidth/2, groutWidth/2, tileSize-groutWidth, tileSize-groutWidth);
        ctx.restore();
      }
    }
    ctx.strokeStyle = 'rgba(20,10,35,0.5)';
    ctx.lineWidth = groutWidth;
    for (let i = 0; i <= tilesPerSide; i++){
      ctx.beginPath(); ctx.moveTo(i*tileSize, 0); ctx.lineTo(i*tileSize, gridSize); ctx.stroke();
      ctx.beginPath(); ctx.moveTo(0, i*tileSize); ctx.lineTo(gridSize, i*tileSize); ctx.stroke();
    }
    const texture = new THREE.CanvasTexture(canvas);
    texture.wrapS = THREE.RepeatWrapping;
    texture.wrapT = THREE.RepeatWrapping;
    texture.repeat.set(ROOM_WIDTH/6, ROOM_DEPTH/6);
    texture.anisotropy = 8;
    return texture;
  }

  const floorTexture = makeTileFloorTexture();
  const floorMat = new THREE.MeshStandardMaterial({ map: floorTexture, roughness: 0.35, metalness: 0.15 });
  const floor = new THREE.Mesh(new THREE.PlaneGeometry(ROOM_WIDTH, ROOM_DEPTH), floorMat);
  floor.rotation.x = -Math.PI/2;
  floor.receiveShadow = true;
  scene.add(floor);

  const glossOverlay = new THREE.Mesh(
    new THREE.PlaneGeometry(ROOM_WIDTH, ROOM_DEPTH),
    new THREE.MeshStandardMaterial({ color: 0xffffff, transparent: true, opacity: 0.04, roughness: 0.05, metalness: 0.6 })
  );
  glossOverlay.rotation.x = -Math.PI/2;
  glossOverlay.position.y = 0.01;
  scene.add(glossOverlay);

  // ================= 壁 =================
  function makeWallTexture(){
    const size = 1024;
    const canvas = document.createElement('canvas');
    canvas.width = size; canvas.height = size;
    const ctx = canvas.getContext('2d');
    const grd = ctx.createLinearGradient(0,0,0,size);
    grd.addColorStop(0, '#4a2b7a');
    grd.addColorStop(0.6, '#3a1f63');
    grd.addColorStop(1, '#2a1547');
    ctx.fillStyle = grd;
    ctx.fillRect(0,0,size,size);
    for (let i = 0; i < 300; i++){
      ctx.fillStyle = `hsla(270, 40%, ${30+Math.random()*30}%, ${Math.random()*0.05})`;
      const r = 20 + Math.random()*60;
      ctx.beginPath();
      ctx.arc(Math.random()*size, Math.random()*size, r, 0, Math.PI*2);
      ctx.fill();
    }
    const texture = new THREE.CanvasTexture(canvas);
    texture.wrapS = THREE.RepeatWrapping;
    texture.wrapT = THREE.RepeatWrapping;
    texture.repeat.set(3, 1.5);
    return texture;
  }

  const wallTexture = makeWallTexture();
  const wallMat = new THREE.MeshStandardMaterial({ map: wallTexture, roughness: 0.85, metalness: 0.05, side: THREE.DoubleSide });

  const backWall = new THREE.Mesh(new THREE.PlaneGeometry(ROOM_WIDTH, ROOM_HEIGHT), wallMat);
  backWall.position.set(0, ROOM_HEIGHT/2, -ROOM_DEPTH/2);
  backWall.receiveShadow = true;
  scene.add(backWall);

  const leftWall = new THREE.Mesh(new THREE.PlaneGeometry(ROOM_DEPTH, ROOM_HEIGHT), wallMat);
  leftWall.rotation.y = Math.PI/2;
  leftWall.position.set(-ROOM_WIDTH/2, ROOM_HEIGHT/2, 0);
  leftWall.receiveShadow = true;
  scene.add(leftWall);

  const rightWall = new THREE.Mesh(new THREE.PlaneGeometry(ROOM_DEPTH, ROOM_HEIGHT), wallMat);
  rightWall.rotation.y = -Math.PI/2;
  rightWall.position.set(ROOM_WIDTH/2, ROOM_HEIGHT/2, 0);
  rightWall.receiveShadow = true;
  scene.add(rightWall);

  const ceilingMat = new THREE.MeshStandardMaterial({ color: 0x241238, roughness: 0.9, metalness: 0.05, side: THREE.DoubleSide });
  const ceiling = new THREE.Mesh(new THREE.PlaneGeometry(ROOM_WIDTH, ROOM_DEPTH), ceilingMat);
  ceiling.rotation.x = Math.PI/2;
  ceiling.position.y = ROOM_HEIGHT;
  scene.add(ceiling);

  // ================= 棚（3面：正面・左・右）=================
  const shelfMat = new THREE.MeshStandardMaterial({ color: 0x2b2038, roughness: 0.8, metalness: 0.1 });
  const boardThickness = 0.12;
  const cellSize = 1.05;      // 玉1個あたりの間隔
  const rowHeight = 1.05;
  const shelfDepthOffset = 0.62; // 壁からの出っ張り（玉の奥行き半分程度）

  const balls = []; // { mesh, startColor, changeStart, changeDur }
  function randRange(a,b){ return a + Math.random()*(b-a); }

  // ---- 棚板ジオメトリを1面分作るヘルパー ----
  // wallAxis: 'z'(正面壁, x方向に伸びる) or 'x'(側面壁, z方向に伸びる)
  function buildShelfWall({ wallAxis, wallSign, span, rows, skipRanges }) {
    // span: 棚の可動範囲（-span/2 〜 span/2）
    const cols = Math.floor(span / cellSize);
    const startOffset = -(cols-1)/2 * cellSize;

    const shelfGroup = new THREE.Group();
    scene.add(shelfGroup);

    for (let r = 0; r <= rows; r++) {
      const y = r * rowHeight + 0.4;
      let boardGeo, boardPos;
      if (wallAxis === 'z') {
        boardGeo = new THREE.BoxGeometry(span, boardThickness, shelfDepthOffset*2);
        boardPos = [0, y, wallSign * (ROOM_DEPTH/2 - shelfDepthOffset)];
      } else {
        boardGeo = new THREE.BoxGeometry(shelfDepthOffset*2, boardThickness, span);
        boardPos = [wallSign * (ROOM_WIDTH/2 - shelfDepthOffset), y, 0];
      }
      const board = new THREE.Mesh(boardGeo, shelfMat);
      board.position.set(boardPos[0], boardPos[1], boardPos[2]);
      board.receiveShadow = true;
      shelfGroup.add(board);
    }

    for (let r = 0; r < rows; r++) {
      for (let c = 0; c < cols; c++) {
        const posAlong = startOffset + c * cellSize;

        // アーチ開口部を避ける（正面壁のみ、中央付近をスキップ）
        if (skipRanges) {
          let skip = false;
          for (const range of skipRanges) {
            if (posAlong > range[0] && posAlong < range[1] && (r*rowHeight+0.4) < range[2]) {
              skip = true; break;
            }
          }
          if (skip) continue;
        }

        const colorKey = COLOR_KEYS[Math.floor(Math.random()*COLOR_KEYS.length)];
        const mat = new THREE.MeshStandardMaterial({
          color: COLORS[colorKey],
          emissive: new THREE.Color(COLORS[colorKey]),
          emissiveIntensity: 0.32,
          roughness: 0.35,
          metalness: 0.1
        });
        const mesh = new THREE.Mesh(ballGeo, mat);

        const y = r * rowHeight + 0.4 + boardThickness/2 + BALL_RADIUS + 0.02;
        if (wallAxis === 'z') {
          mesh.position.set(posAlong, y, wallSign * (ROOM_DEPTH/2 - shelfDepthOffset*0.55));
        } else {
          mesh.position.set(wallSign * (ROOM_WIDTH/2 - shelfDepthOffset*0.55), y, posAlong);
        }
        mesh.castShadow = true;
        mesh.receiveShadow = true;
        shelfGroup.add(mesh);

        registerBall(mesh, colorKey, r, rows);
      }
    }
  }

  const ballGeo = new THREE.SphereGeometry(BALL_RADIUS, 20, 16);

  function registerBall(mesh, colorKey, row, totalRows){
    const rowRatio = row / Math.max(1, totalRows - 1); // 0(下) 〜 1(上)
    const baseStart = rowRatio * (TOTAL_DURATION * 0.55);
    const jitter = randRange(-6, 10) + rowRatio * randRange(0, 6);
    let changeStart = Math.max(0, baseStart + jitter + randRange(0,4));
    const changeDur = randRange(4, 9);
    if (changeStart + changeDur > TOTAL_DURATION - 1) {
      changeStart = Math.max(0, TOTAL_DURATION - 1 - changeDur);
    }
    const startEmissiveIntensity = mesh.material.emissiveIntensity;
    const targetVariant = makeTargetBlueVariant();

    // 青の目標HSLを保持しておき、揺らぎはこのHSL値に対してかける
    const targetHSL = {};
    targetVariant.color.getHSL(targetHSL);

    balls.push({
      mesh,
      startColor: new THREE.Color(COLORS[colorKey]),
      startEmissiveIntensity,
      targetColor: targetVariant.color,
      targetHue: targetHSL.h,
      targetSat: targetHSL.s,
      targetLight: targetHSL.l,
      targetEmissiveIntensity: targetVariant.emissiveIntensity,
      changeStart,
      changeDur,
      // 揺らぎ用パラメータ（ボールごとにバラバラの周期・位相にして自然に見せる。
      // 明るさ(emissive)・くすみ(彩度)・明度をそれぞれ違う周期で揺らす）
      flkIntensityFreq: randRange(0.08, 0.22),
      flkIntensityPhase: randRange(0, Math.PI*2),
      flkIntensityAmp: randRange(0.10, 0.22),
      flkSatFreq: randRange(0.05, 0.15),
      flkSatPhase: randRange(0, Math.PI*2),
      flkSatAmp: randRange(0.06, 0.16),
      flkLightFreq: randRange(0.06, 0.18),
      flkLightPhase: randRange(0, Math.PI*2),
      flkLightAmp: randRange(0.04, 0.10)
    });
  }

  const ROWS = 7; // 段数（部屋の高さに収まる範囲）

  // 正面壁（隙間なく埋める）
  buildShelfWall({
    wallAxis: 'z', wallSign: -1,
    span: ROOM_WIDTH - 1.0,
    rows: ROWS,
    skipRanges: null
  });

  // 左壁
  buildShelfWall({
    wallAxis: 'x', wallSign: -1,
    span: ROOM_DEPTH - 1.0,
    rows: ROWS,
    skipRanges: null
  });

  // 右壁
  buildShelfWall({
    wallAxis: 'x', wallSign: 1,
    span: ROOM_DEPTH - 1.0,
    rows: ROWS,
    skipRanges: null
  });

  // ================= アニメーション制御 =================
  let playing = false;
  let elapsed = 0;
  let lastTime = null;

  const playBtn = document.getElementById('playBtn');
  const progressBar = document.getElementById('progress-bar');
  const timeLabel = document.getElementById('time-label');

  function smoothstep(t){
    t = Math.min(1, Math.max(0, t));
    return t*t*(3 - 2*t);
  }

  const _tmpColor = new THREE.Color();

  function updateBalls(){
    for (let i = 0; i < balls.length; i++){
      const b = balls[i];
      let t = (elapsed - b.changeStart) / b.changeDur;
      t = smoothstep(t);

      // 揺らぎの強さは、青への変化が進むにつれてじわっと効いてくる(変化前は揺らがない)
      const flickerEnvelope = t;

      if (t > 0) {
        // 彩度・明度をベース値からじわっとランダムに揺らす（＝くすみ具合が変わる）
        const satWobble = Math.sin(elapsed * b.flkSatFreq + b.flkSatPhase) * b.flkSatAmp * flickerEnvelope;
        const lightWobble = Math.sin(elapsed * b.flkLightFreq + b.flkLightPhase) * b.flkLightAmp * flickerEnvelope;

        const wobbledSat = Math.max(0.15, Math.min(1, b.targetSat + satWobble));
        const wobbledLight = Math.max(0.2, Math.min(0.75, b.targetLight + lightWobble));

        _tmpColor.setHSL(b.targetHue, wobbledSat, wobbledLight);

        b.mesh.material.color.copy(b.startColor).lerp(_tmpColor, t);
        b.mesh.material.emissive.copy(b.startColor).lerp(_tmpColor, t);
      }

      // ベースのemissive強度（色変化の進行に応じて決まる値）
      const baseIntensity = b.startEmissiveIntensity + (b.targetEmissiveIntensity - b.startEmissiveIntensity) * t;

      // 明るさの揺らぎ（変化が進むほど効いてくる。全編通してずっとゆらゆら続く）
      const intensityWobble = Math.sin(elapsed * b.flkIntensityFreq + b.flkIntensityPhase) * b.flkIntensityAmp * flickerEnvelope;

      b.mesh.material.emissiveIntensity = Math.max(0.14, baseIntensity + intensityWobble);
    }
  }

  function updateUI(){
    // 色変化フェーズ(0〜60秒)の進捗を表示。それ以降はずっと「変化完了・ゆらめき中」
    const pct = Math.min(100, (elapsed / TOTAL_DURATION) * 100);
    progressBar.style.width = pct + '%';
    if (elapsed < TOTAL_DURATION) {
      timeLabel.textContent = elapsed.toFixed(1) + ' / ' + TOTAL_DURATION.toFixed(1) + 's';
    } else {
      timeLabel.textContent = 'ゆらめき中';
    }
  }

  function animate(time){
    requestAnimationFrame(animate);
    if (lastTime === null) lastTime = time;
    const dt = (time - lastTime) / 1000;
    lastTime = time;

    const t = performance.now() * 0.001;
    glowA.intensity = 0.7 + Math.sin(t*0.6) * 0.12;
    glowB.intensity = 0.5 + Math.cos(t*0.5) * 0.10;

    if (playing) {
      elapsed += dt; // 60秒(TOTAL_DURATION)を超えてもそのまま進み続け、ゆらめきがループし続ける
      updateBalls();
      updateUI();
    }

    renderer.render(scene, camera);
  }
  requestAnimationFrame(animate);

  playBtn.addEventListener('click', () => {
    playing = !playing;
    playBtn.textContent = playing ? '一時停止' : '再生';
  });

  window.addEventListener('resize', () => {
    const s = getSize();
    camera.aspect = s.w / s.h;
    camera.updateProjectionMatrix();
    renderer.setSize(s.w, s.h);
    positionCamera();
  });

  window.__scene = {
    get elapsed(){ return elapsed; },
    setElapsed(v){ elapsed = Math.max(0, v); updateBalls(); updateUI(); },
    play(){ playing = true; },
    pause(){ playing = false; },
    ballCount: balls.length,
    TOTAL_DURATION
  };
})();
</script>
</body>
</html>
