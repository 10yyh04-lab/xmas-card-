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
      position: fixed;
      inset: 0;
      background: rgba(60, 45, 35, 0.45);
      display: none;
      justify-content: center;
      align-items: center;
      padding: 20px;
      z-index: 9999;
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
    .btns {
      display: flex;
      gap: 10px;
      justify-content: center;
      margin-top: 16px;
    }
    .btns button {
      border: none;
      border-radius: 999px;
      padding: 10px 22px;
      font-size: 15px;
      font-weight: bold;
      cursor: pointer;
    }
    .ok { background: #e89b9b; color: #fff; }
    .cancel { background: #eee3d7; color: #6b5344; }

    /* 最終卡片：寬邊貼齊手機邊緣 */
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
    }
    .action-btn.primary {
      background: #e89b9b;
      border-color: #e89b9b;
      color: #fff;
    }
  </style>
</head>
<body>
  <div class="stage">
    <!-- 1. 首頁：off.png -->
    <section id="s1" class="scene active">
      <img src="off.png" class="bg-img" alt="首頁">
      <div class="tap-full" onclick="openModal()"></div>
    </section>

    <!-- 2. 密碼正確後：on.png（無多餘提示字，點擊 3 秒後換下一張） -->
    <section id="s2" class="scene">
      <img src="on.png" class="bg-img" alt="打開鎖囉">
      <div class="tap-full" onclick="goTap()"></div>
    </section>

    <!-- 3. 信封點擊頁：background2.tap.png -->
    <section id="s3" class="scene">
      <img src="background2.tap.png" class="bg-img" alt="點擊信封">
      <div class="tap-full" onclick="goOpen()"></div>
    </section>

    <!-- 4. 信封打開：background2.png（3 秒後自動換最終頁） -->
    <section id="s4" class="scene">
      <img src="background2.png" class="bg-img" alt="信封打開">
    </section>

    <!-- 5. 最終頁：background3.png + 對應密碼卡片 -->
    <section id="s5" class="scene">
      <img src="background3.png" class="bg-img" alt="謝謝你">
      <div class="card-panel">
        <img id="cardImg" class="card-img" src="" alt="你的專屬聖誕卡">
        <div class="card-actions">
          <a id="dlBtn" class="action-btn primary" download="christmas-card.png" onclick="handleDownload(event)">下載卡片</a>
          <button class="action-btn" type="button" onclick="location.reload()">再看一次</button>
        </div>
      </div>
    </section>
  </div>

  <!-- 密碼輸入視窗 -->
  <div id="modal" class="modal">
    <div class="modal-box">
      <h3>請輸入專屬密碼</h3>
      <p>輸入後就能找到你的聖誕卡片！</p>
      <input id="pwd" type="text" inputmode="numeric" placeholder="例如 123456" autocomplete="off">
      <div class="btns">
        <button class="cancel" type="button" onclick="closeModal()">取消</button>
        <button class="ok" type="button" onclick="confirmPwd()">確定</button>
      </div>
    </div>
  </div>

  <script>
    var currentCardPath = '';
    var onClicked = false;
    var tapClicked = false;

    function showScene(id) {
      var scenes = document.querySelectorAll('.scene');
      for (var i = 0; i < scenes.length; i++) {
        scenes[i].classList.remove('active');
      }
      document.getElementById(id).classList.add('active');
    }

    function openModal() {
      var input = document.getElementById('pwd');
      input.value = '';
      document.getElementById('modal').classList.add('show');
      setTimeout(function () { input.focus(); }, 100);
    }

    function closeModal() {
      document.getElementById('modal').classList.remove('show');
    }

    function confirmPwd() {
      var raw = document.getElementById('pwd').value;
      var code = raw.replace(/\s+/g, '');
      if (!code) {
        alert('請先輸入密碼喔！');
        return;
      }

      currentCardPath = code + '.png';
      var cardImg = document.getElementById('cardImg');
      var dlBtn = document.getElementById('dlBtn');

      cardImg.src = currentCardPath;
      dlBtn.href = currentCardPath;
      dlBtn.download = 'christmas-card-' + code + '.png';

      // 直接關掉視窗並切換到 on.png，不再卡住等待
      closeModal();
      onClicked = false;
      tapClicked = false;
      showScene('s2');
    }

    // 支援鍵盤按 Enter 直接送出
    document.getElementById('pwd').addEventListener('keydown', function (e) {
      if (e.key === 'Enter') {
        confirmPwd();
      }
    });

    function goTap() {
      if (onClicked) return;
      onClicked = true;
      setTimeout(function () {
        showScene('s3');
      }, 3000);
    }

    function goOpen() {
      if (tapClicked) return;
      tapClicked = true;
      showScene('s4');
      setTimeout(function () {
        showScene('s5');
      }, 3000);
    }

    async function handleDownload(e) {
      if (!currentCardPath || location.protocol === 'file:') return;
      e.preventDefault();
      try {
        var res = await fetch(currentCardPath);
        var blob = await res.blob();
        var url = URL.createObjectURL(blob);
        var a = document.createElement('a');
        a.href = url;
        a.download = document.getElementById('dlBtn').download || 'christmas-card.png';
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(function () { URL.revokeObjectURL(url); }, 1000);
      } catch (err) {
        window.open(currentCardPath, '_blank');
      }
    }
  </script>
</body>
</html>
