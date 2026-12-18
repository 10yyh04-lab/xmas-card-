<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>來領自己的聖誕卡!!</title>
  <style>
    * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
    html, body {
      margin: 0; padding: 0; width: 100%; height: 100%;
      background: #f9f6ee; display: flex; justify-content: center; align-items: center;
      overflow: hidden; font-family: "PingFang TC", "Microsoft JhengHei", sans-serif;
    }
    .stage {
      position: relative;
      width: min(100vw, calc(100dvh * 9 / 16));
      height: min(100dvh, calc(100vw * 16 / 9));
      overflow: hidden; background: #f9f6ee;
    }
    .scene { position: absolute; inset: 0; display: none; }
    .scene.active { display: block; }
    .bg-img { width: 100%; height: 100%; object-fit: cover; display: block; pointer-events: none; }
    .tap-full { position: absolute; inset: 0; cursor: pointer; z-index: 10; }

    .modal {
      position: absolute; inset: 0; background: rgba(60, 45, 35, 0.4);
      display: none; justify-content: center; align-items: center; padding: 20px; z-index: 20;
    }
    .modal.show { display: flex; }
    .modal-box {
      width: 100%; max-width: 300px; background: #fffdf8; border: 3px solid #e6d5c3;
      border-radius: 20px; padding: 24px 20px; text-align: center;
    }
    .modal-box h3 { margin: 0 0 8px; color: #5c4638; font-size: 18px; }
    .modal-box p { margin: 0 0 14px; color: #8b7365; font-size: 13px; }
    .modal-box input {
      width: 100%; padding: 10px; font-size: 20px; letter-spacing: 4px; text-align: center;
      border: 2px solid #d9c5b2; border-radius: 12px; background: #faf6f0; color: #5c4638;
      outline: none; user-select: text; -webkit-user-select: text;
    }
    .err { color: #d96b6b; font-size: 12px; min-height: 18px; margin: 8px 0; }
    .btns { display: flex; gap: 10px; justify-content: center; }
    .btns button { border: none; border-radius: 999px; padding: 8px 20px; font-size: 14px; font-weight: bold; cursor: pointer; }
    .ok { background: #e89b9b; color: #fff; }
    .cancel { background: #eee3d7; color: #6b5344; }

    .card-panel {
      position: absolute; left: 0; right: 0; top: 62%; transform: translateY(-50%);
      display: flex; flex-direction: column; align-items: center; z-index: 8;
    }
    .card-img { width: 100%; height: auto; display: block; }
    .card-actions { margin-top: 14px; display: flex; gap: 10px; justify-content: center; }
    .action-btn {
      background: rgba(255, 252, 245, 0.96); color: #5c4638; border: 2px solid #e6d5c3;
      border-radius: 999px; padding: 8px 18px; font-size: 14px; font-weight: bold;
      text-decoration: none; cursor: pointer;
    }
    .action-btn.primary { background: #e89b9b; border-color: #e89b9b; color: #fff; }
  </style>
</head>
<body>
  <div class="stage">
    <section id="s1" class="scene active">
      <img src="off.png" class="bg-img" alt="off">
      <div id="tap-off" class="tap-full"></div>
    </section>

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

    <section id="s2" class="scene">
      <img src="on.png" class="bg-img" alt="on">
      <div id="tap-on" class="tap-full"></div>
    </section>

    <section id="s3" class="scene">
      <img src="background2.tap.png" class="bg-img" alt="tap">
      <div id="tap-envelope" class="tap-full"></div>
    </section>

    <section id="s4" class="scene">
      <img src="background2.png" class="bg-img" alt="open">
    </section>

    <section id="s5" class="scene">
      <img src="background3.png" class="bg-img" alt="thanks">
      <div class="card-panel">
        <img id="card-img" class="card-img" src="" alt="card">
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
    const modal = document.getElementById('modal');
    const pwd = document.getElementById('pwd');
    const err = document.getElementById('err');
    const cardImg = document.getElementById('card-img');
    const downloadBtn = document.getElementById('download-btn');

    let currentCard = '';
    let onTimerStarted = false;

    function show(n) {
      Object.keys(scenes).forEach((k) => {
        scenes[k].classList.toggle('active', Number(k) === n);
      });
    }

    document.getElementById('tap-off').addEventListener('click', () => {
      err.textContent = '';
      pwd.value = '';
      modal.classList.add('show');
      setTimeout(() => pwd.focus(), 80);
    });

    document.getElementById('cancel').addEventListener('click', () => {
      modal.classList.remove('show');
    });

    function submitPwd() {
      const code = pwd.value.trim();
      if (!code) {
        err.textContent = '請先輸入密碼喔！';
        return;
      }

      const path = `${code}.png`;
      currentCard = path;
      cardImg.src = path;
      downloadBtn.href = path;
      downloadBtn.download = `christmas-card-${code}.png`;

      // 先關視窗並進 on.png；若該密碼卡片不存在，最後一頁會提示缺圖
      cardImg.onerror = () => {
        cardImg.alt = `找不到 ${path}，請確認檔名是否一致`;
      };

      modal.classList.remove('show');
      onTimerStarted = false;
      show(2);
    }

    document.getElementById('confirm').addEventListener('click', submitPwd);
    pwd.addEventListener('keydown', (e) => {
      if (e.key === 'Enter') submitPwd();
    });

    document.getElementById('tap-on').addEventListener('click', () => {
      if (onTimerStarted) return;
      onTimerStarted = true;
      setTimeout(() => show(3), 3000);
    });

    document.getElementById('tap-envelope').addEventListener('click', () => {
      show(4);
      setTimeout(() => show(5), 3000);
    });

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
