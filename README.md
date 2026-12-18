<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>來領自己的聖誕卡!!</title>
  <style>
    * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      background-color: #f9f6ee;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
      font-family: "PingFang TC", "Microsoft JhengHei", sans-serif;
    }

    .stage {
      position: relative;
      width: 100vw;
      max-width: 430px;
      height: 100dvh;
      max-height: 764px;
      overflow: hidden;
      background-color: #f9f6ee;
      box-shadow: 0 12px 36px rgba(60, 45, 35, 0.12);
    }

    .scene {
      position: absolute;
      inset: 0;
      display: none;
    }
    .scene.active { display: block; }

    .full-img {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      pointer-events: none;
    }

    .key-img {
      position: absolute;
      left: 50%;
      bottom: 8%;
      width: 26%;
      transform: translateX(-50%);
      cursor: pointer;
      filter: drop-shadow(0 6px 12px rgba(90, 65, 35, 0.22));
      z-index: 12;
      transition: transform 0.2s ease;
    }
    .key-img:hover { transform: translateX(-50%) scale(1.05); }

    #drag-key {
      cursor: grab;
      touch-action: none;
      transition: none;
    }
    #drag-key:active { cursor: grabbing; }

    .lock-img {
      position: absolute;
      left: 50%;
      top: 64%;
      width: 25%;
      transform: translate(-50%, -50%);
      filter: drop-shadow(0 4px 10px rgba(90, 65, 35, 0.18));
      z-index: 8;
      pointer-events: none;
    }

    .hint-badge {
      position: absolute;
      left: 50%;
      bottom: 24%;
      transform: translateX(-50%);
      background: rgba(255, 252, 245, 0.94);
      color: #6b5344;
      border: 2px solid #e6d5c3;
      padding: 8px 16px;
      border-radius: 999px;
      font-size: 14px;
      font-weight: bold;
      white-space: nowrap;
      z-index: 10;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
      pointer-events: none;
    }

    .asset-warn {
      position: absolute;
      top: 10px;
      left: 10px;
      right: 10px;
      background: rgba(120, 45, 45, 0.9);
      color: #fff;
      font-size: 12px;
      padding: 6px 10px;
      border-radius: 10px;
      z-index: 30;
      display: none;
      text-align: center;
    }

    .modal-overlay {
      position: absolute;
      inset: 0;
      background: rgba(60, 45, 35, 0.35);
      display: none;
      justify-content: center;
      align-items: center;
      z-index: 25;
      padding: 20px;
    }
    .modal-overlay.show { display: flex; }

    .modal-box {
      background: #fffdf8;
      border: 3px solid #e6d5c3;
      border-radius: 20px;
      padding: 24px 20px;
      width: 100%;
      max-width: 300px;
      text-align: center;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.15);
    }
    .modal-box h3 {
      margin: 0 0 8px;
      color: #5c4638;
      font-size: 17px;
    }
    .modal-box p {
      margin: 0 0 16px;
      color: #8b7365;
      font-size: 13px;
    }
    .modal-box input {
      width: 100%;
      padding: 10px;
      font-size: 20px;
      letter-spacing: 4px;
      text-align: center;
      border: 2px solid #d9c5b2;
      border-radius: 12px;
      outline: none;
      color: #5c4638;
      background: #faf6f0;
      user-select: text;
      -webkit-user-select: text;
    }
    .modal-box .error-msg {
      color: #d96b6b;
      font-size: 12px;
      min-height: 18px;
      margin: 8px 0;
    }
    .modal-btns {
      display: flex;
      gap: 10px;
      justify-content: center;
      margin-top: 6px;
    }
    .modal-btns button {
      border: none;
      border-radius: 999px;
      padding: 8px 20px;
      font-size: 14px;
      font-weight: bold;
      cursor: pointer;
    }
    .btn-ok { background: #e89b9b; color: #fff; }
    .btn-cancel { background: #eee3d7; color: #6b5344; }

    .tap-area {
      position: absolute;
      inset: 0;
      cursor: pointer;
      z-index: 12;
    }

    .card-wrap {
      position: absolute;
      left: 0;
      right: 0;
      top: 56%;
      transform: translateY(-50%);
      display: flex;
      flex-direction: column;
      align-items: center;
      z-index: 8;
      animation: popIn 0.5s ease;
    }
    .card-overlay {
      width: 100%;
      max-height: 54dvh;
      object-fit: contain;
      display: block;
      box-shadow: 0 10px 24px rgba(80, 60, 40, 0.22);
    }
    .card-actions {
      margin-top: 14px;
      display: flex;
      gap: 10px;
      justify-content: center;
    }
    .action-btn {
      background: rgba(255, 252, 245, 0.96);
      color: #5c4638;
      border: 2px solid #e6d5c3;
      border-radius: 999px;
      padding: 8px 18px;
      font-size: 14px;
      font-weight: bold;
      cursor: pointer;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
      text-decoration: none;
    }
    .action-btn.primary {
      background: #e89b9b;
      border-color: #e89b9b;
      color: #fff;
    }
    @keyframes popIn {
      from { opacity: 0; transform: translateY(-44%) scale(0.95); }
      to { opacity: 1; transform: translateY(-50%) scale(1); }
    }
  </style>
</head>
<body>
  <div class="stage">
    <div id="asset-warn" class="asset-warn"></div>

    <!-- 步驟 1 -->
    <div id="scene-1" class="scene active">
      <img src="background1.png" class="full-img" alt="背景1">
      <img src="tree.sleep.png" class="full-img" alt="睡覺樹大叔">
      <div class="hint-badge">點一下鑰匙輸入密碼！</div>
      <img src="key.png" id="start-key" class="key-img" alt="鑰匙">
    </div>

    <!-- 密碼輸入視窗 -->
    <div id="pwd-modal" class="modal-overlay">
      <div class="modal-box">
        <h3>請輸入專屬密碼</h3>
        <p>輸入後就能找到你的聖誕卡片！</p>
        <input type="text" id="pwd-input" inputmode="numeric" placeholder="例如 123456" autocomplete="off">
        <div class="error-msg" id="error-msg"></div>
        <div class="modal-btns">
          <button class="btn-cancel" id="cancel-btn">取消</button>
          <button class="btn-ok" id="confirm-btn">確定</button>
        </div>
      </div>
    </div>

    <!-- 步驟 2 -->
    <div id="scene-2" class="scene">
      <img src="background1.png" class="full-img" alt="背景1">
      <img src="tree.ok.png" class="full-img" alt="醒來樹大叔">
      <img src="lock1.png" id="lock-img" class="lock-img" alt="鎖">
      <div class="hint-badge" id="unlock-hint">把鑰匙移去開鎖！</div>
      <img src="key.png" id="drag-key" class="key-img" alt="鑰匙">
    </div>

    <!-- 步驟 3 -->
    <div id="scene-3" class="scene">
      <img src="background2.tap.png" class="full-img" alt="點擊信封">
      <div class="tap-area" id="tap-envelope"></div>
    </div>

    <!-- 步驟 4 -->
    <div id="scene-4" class="scene">
      <img src="background2.png" class="full-img" alt="信封已打開">
    </div>

    <!-- 步驟 5 -->
    <div id="scene-5" class="scene">
      <img src="background3.png" class="full-img" alt="謝謝你！祝你哈皮ㄛ！">
      <div class="card-wrap">
        <img id="final-card" class="card-overlay" src="" alt="你的專屬聖誕卡">
        <div class="card-actions">
          <a id="download-btn" class="action-btn primary" download="christmas-card.png">下載卡片</a>
          <button class="action-btn" onclick="location.reload()">再看一次</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    const scenes = {
      1: document.getElementById('scene-1'),
      2: document.getElementById('scene-2'),
      3: document.getElementById('scene-3'),
      4: document.getElementById('scene-4'),
      5: document.getElementById('scene-5')
    };

    const warnBox = document.getElementById('asset-warn');
    const missingFiles = new Set();

    function checkRequiredImages() {
      const required = [
        'background1.png',
        'tree.sleep.png',
        'tree.ok.png',
        'lock1.png',
        'lock2.png',
        'key.png',
        'background2.tap.png',
        'background2.png',
        'background3.png'
      ];
      required.forEach((name) => {
        const img = new Image();
        img.src = name;
        img.onerror = () => {
          missingFiles.add(name);
          warnBox.style.display = 'block';
          warnBox.textContent = '缺少或檔名不符：' + Array.from(missingFiles).join(', ');
        };
      });
    }
    checkRequiredImages();

    function showScene(num) {
      Object.values(scenes).forEach((s) => s.classList.remove('active'));
      scenes[num].classList.add('active');
    }

    const pwdModal = document.getElementById('pwd-modal');
    const pwdInput = document.getElementById('pwd-input');
    const errorMsg = document.getElementById('error-msg');
    const finalCard = document.getElementById('final-card');
    const downloadBtn = document.getElementById('download-btn');
    let currentCardPath = '';

    document.getElementById('start-key').addEventListener('click', () => {
      errorMsg.textContent = '';
      pwdInput.value = '';
      pwdModal.classList.add('show');
      setTimeout(() => pwdInput.focus(), 100);
    });

    document.getElementById('cancel-btn').addEventListener('click', () => {
      pwdModal.classList.remove('show');
    });

    function checkPassword() {
      const code = pwdInput.value.trim();
      if (!code) {
        errorMsg.textContent = '請先輸入密碼喔！';
        return;
      }

      const cardPath = `${code}.png`;
      const testImg = new Image();
      testImg.src = cardPath;

      testImg.onload = () => {
        currentCardPath = cardPath;
        finalCard.src = cardPath;
        downloadBtn.href = cardPath;
        downloadBtn.download = `christmas-card-${code}.png`;
        pwdModal.classList.remove('show');
        showScene(2);
      };

      testImg.onerror = () => {
        errorMsg.textContent = `找不到 ${code}.png，再檢查一次密碼！`;
      };
    }

    document.getElementById('confirm-btn').addEventListener('click', checkPassword);
    pwdInput.addEventListener('keydown', (e) => {
      if (e.key === 'Enter') checkPassword();
    });

    downloadBtn.addEventListener('click', async (e) => {
      if (!currentCardPath || location.protocol === 'file:') return;
      e.preventDefault();
      try {
        const res = await fetch(currentCardPath);
        const blob = await res.blob();
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = downloadBtn.download || 'christmas-card.png';
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() => URL.revokeObjectURL(url), 1000);
      } catch {
        window.open(currentCardPath, '_blank');
      }
    });

    const dragKey = document.getElementById('drag-key');
    const lockImg = document.getElementById('lock-img');
    const unlockHint = document.getElementById('unlock-hint');
    let isDragging = false;
    let isUnlocked = false;
    let offsetX = 0;
    let offsetY = 0;

    function isOverlapping(rectA, rectB) {
      return !(
        rectA.right < rectB.left ||
        rectA.left > rectB.right ||
        rectA.bottom < rectB.top ||
        rectA.top > rectB.bottom
      );
    }

    dragKey.addEventListener('pointerdown', (e) => {
      if (isUnlocked) return;
      isDragging = true;
      dragKey.setPointerCapture(e.pointerId);
      const rect = dragKey.getBoundingClientRect();
      offsetX = e.clientX - rect.left;
      offsetY = e.clientY - rect.top;
      dragKey.style.transform = 'none';
    });

    dragKey.addEventListener('pointermove', (e) => {
      if (!isDragging || isUnlocked) return;
      const stageRect = scenes[2].getBoundingClientRect();
      const x = e.clientX - stageRect.left - offsetX;
      const y = e.clientY - stageRect.top - offsetY;
      dragKey.style.left = `${x}px`;
      dragKey.style.top = `${y}px`;
      dragKey.style.bottom = 'auto';

      if (isOverlapping(dragKey.getBoundingClientRect(), lockImg.getBoundingClientRect())) {
        isUnlocked = true;
        isDragging = false;
        lockImg.src = 'lock2.png';
        unlockHint.textContent = '打開啦！準備收信...';
        dragKey.style.opacity = '0.5';

        setTimeout(() => {
          showScene(3);
        }, 3000);
      }
    });

    dragKey.addEventListener('pointerup', () => {
      isDragging = false;
    });

    document.getElementById('tap-envelope').addEventListener('click', () => {
      showScene(4);
      setTimeout(() => {
        showScene(5);
      }, 3000);
    });
  </script>
</body>
</html>
