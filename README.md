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
      background: #f9f6ee;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
      font-family: "PingFang TC", "Microsoft JhengHei", sans-serif;
    }

    /* 鎖定 9:16 比例直式舞台 */
    .stage {
      position: relative;
      width: min(100vw, calc(100dvh * 9 / 16));
      height: min(100dvh, calc(100vw * 16 / 9));
      overflow: hidden;
      background: #f9f6ee;
      box-shadow: 0 12px 36px rgba(60, 45, 35, 0.12);
    }

    .scene {
      position: absolute;
      inset: 0;
      display: none;
    }
    .scene.active { display: block; }

    .bg-img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      pointer-events: none;
    }

    .tap-full {
      position: absolute;
      inset: 0;
      cursor: pointer;
      z-index: 10;
    }

    /* 密碼輸入視窗 */
    .modal {
      position: absolute;
      inset: 0;
      background: rgba(60, 45, 35, 0.4);
      display: none;
      justify-content: center;
      align-items: center;
      padding: 20px;
      z-index: 20;
    }
    .modal.show { display: flex; }

    .modal-box {
      width: 100%;
      max-width: 300px;
      background: #fffdf8;
      border: 3px solid #e6d5c3;
      border-radius: 20px;
      padding: 24px 20px;
      text-align: center;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.15);
    }
    .modal-box h3 {
      margin: 0 0 8px;
      color: #5c4638;
      font-size: 18px;
    }
    .modal-box p {
      margin: 0 0 14px;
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
      background: #faf6f0;
      color: #5c4638;
      outline: none;
      user-select: text;
      -webkit-user-select: text;
    }
    .err {
      color: #d96b6b;
      font-size: 12px;
      min-height: 18px;
      margin: 8px 0;
    }
    .btns {
      display: flex;
      gap: 10px;
      justify-content: center;
    }
    .btns button {
      border: none;
      border-radius: 999px;
      padding: 8px 20px;
      font-size: 14px;
      font-weight: bold;
      cursor: pointer;
    }
    .ok { background: #e89b9b; color: #fff; }
    .cancel { background: #eee3d7; color: #6b5344; }

    /* 小提示標籤（只在 on.png 點擊後倒數時顯示） */
    .toast {
      position: absolute;
      left: 50%;
      bottom: 8%;
      transform: translateX(-50%);
      background: rgba(255, 252, 245, 0.94);
      color: #6b5344;
      border: 2px solid #e6d5c3;
      padding: 8px 18px;
      border-radius: 999px;
      font-size: 14px;
      font-weight: bold;
      white-space: nowrap;
      display: none;
      z-index: 12;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    }
    .toast.show { display: block; }

    /* 最終卡片：寬邊剛剛好對到手機邊邊 */
    .card-panel {
      position: absolute;
      left: 0;
      right: 0;
      top: 62%;
      transform: translateY(-50%);
      display: flex;
      flex-direction: column;
      align-items: center;
      z-index: 8;
      animation: popIn 0.5s ease;
    }
    .card-img {
      width: 100%;
      height: auto;
      display: block;
      box-shadow: 0 10px 24px rgba(80, 60, 40, 0.18);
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
      text-decoration: none;
      cursor: pointer;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    }
    .action-btn.primary {
      background: #e89b9b;
      border-color: #e89b9b;
      color: #fff;
    }
    @keyframes popIn {
      from { opacity: 0; transform: translateY(-46%) scale(0.96); }
      to { opacity: 1; transform: translateY(-50%) scale(1); }
    }
  </style>
</head>
<body>
  <div class="stage">
    <!-- 1. off.png -->
    <section id="s1" class="scene active">
      <img src="off.png" class="bg-img" alt="首頁">
      <div id="tap-off" class="tap-full"></div>
    </section>

    <!-- 密碼輸入視窗 -->
    <div id="modal" class="modal">
      <div class="modal-box">
        <h3>請輸入專屬密碼</h3>
        <p>輸入後就能找到你的聖誕卡片！</p>
        <input type="text" id="pwd" inputmode="numeric" placeholder="例如 123456" autocomplete="off">
        <div id="err" class="err"></div>
        <div class="btns">
          <button id="cancel" class="cancel" type="button">取消</button>
          <button id="confirm" class="ok" type="button">確定</button>
        </div>
      </div>
    </div>

    <!-- 2. on.png（點擊後 3 秒自動換 background2.tap.png） -->
    <section id="s2" class="scene">
      <img src="on.png" class="bg-img" alt="打開鎖囉">
      <div id="on-toast" class="toast">打開囉！準備收信...</div>
      <div id="tap-on" class="tap-full"></div>
    </section>

    <!-- 3. background2.tap.png（點擊後換 background2.png） -->
    <section id="s3" class="scene">
      <img src="background2.tap.png" class="bg-img" alt="點擊信封">
      <div id="tap-envelope" class="tap-full"></div>
    </section>

    <!-- 4. background2.png（3 秒後自動換 background3.png） -->
    <section id="s4" class="scene">
      <img src="background2.png" class="bg-img" alt="信封打開">
    </section>

    <!-- 5. background3.png + 卡片 + 下載 -->
    <section id="s5" class="scene">
      <img src="background3.png" class="bg-img" alt="謝謝你！祝你哈皮ㄛ！">
      <div class="card-panel">
        <img id="card-img" class="card-img" src="" alt="你的專屬聖誕卡">
        <div class="card-actions">
          <a id="download-btn" class="action-btn primary" download="christmas-card.png">下載卡片</a>
          <button class="action-btn" type="button" onclick="location.reload()">再看一次</button>
        </div>
      </div>
    </section>
  </div>

  <script>
    const scenes = {
      1: document.getElementById('s1'),
      2: document.getElementById('s2'),
      3: document.getElementById('s3'),
      4: document.getElementById('s4'),
      5: document.getElementById('s5')
    };
    const show = (n) => {
      Object.values(scenes).forEach((el) => el.classList.remove('active'));
      scenes[n].classList.add('active');
    };

    const modal = document.getElementById('modal');
    const pwd = document.getElementById('pwd');
    const err = document.getElementById('err');
    const onToast = document.getElementById('on-toast');
    const cardImg = document.getElementById('card-img');
    const downloadBtn = document.getElementById('download-btn');
    let currentCard = '';
    let onClicked = false;

    // 1. 點 off.png 打開密碼框
    document.getElementById('tap-off').addEventListener('click', () => {
      err.textContent = '';
      pwd.value = '';
      modal.classList.add('show');
      setTimeout(() => pwd.focus(), 80);
    });

    document.getElementById('cancel').addEventListener('click', () => {
      modal.classList.remove('show');
    });

    // 檢查密碼對應的圖片
    function submitPwd() {
      const code = pwd.value.trim();
      if (!code) {
        err.textContent = '請先輸入密碼喔！';
        return;
      }
      const path = `${code}.png`;
      const tester = new Image();
      tester.src = path;
      tester.onload = () => {
        currentCard = path;
        cardImg.src = path;
        downloadBtn.href = path;
        downloadBtn.download = `christmas-card-${code}.png`;
        modal.classList.remove('show');
        show(2);
      };
      tester.onerror = () => {
        err.textContent = `找不到 ${code}.png，再檢查一次密碼！`;
      };
    }

    document.getElementById('confirm').addEventListener('click', submitPwd);
    pwd.addEventListener('keydown', (e) => {
      if (e.key === 'Enter') submitPwd();
    });

    // 2. 點 on.png 後等 3 秒換 background2.tap.png
    document.getElementById('tap-on').addEventListener('click', () => {
      if (onClicked) return;
      onClicked = true;
      onToast.classList.add('show');
      setTimeout(() => {
        show(3);
      }, 3000);
    });

    // 3. 點 background2.tap.png 換 background2.png，3 秒後換 background3.png
    document.getElementById('tap-envelope').addEventListener('click', () => {
      show(4);
      setTimeout(() => {
        show(5);
      }, 3000);
    });

    // 下載卡片
    downloadBtn.addEventListener('click', async (e) => {
      if (!currentCard || location.protocol === 'file:') return;
      e.preventDefault();
      try {
        const res = await fetch(currentCard);
        const blob = await res.blob();
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = downloadBtn.download;
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() => URL.revokeObjectURL(url), 1000);
      } catch {
        window.open(currentCard, '_blank');
      }
    });
  </script>
</body>
</html>
