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

    /* 嚴格鎖定 9:16 直式比例，不管手機長短都不會放大裁切 */
    .stage {
      position: relative;
      width: min(100vw, calc(100dvh * 9 / 16));
      height: min(100dvh, calc(100vw * 16 / 9));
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

    /* 完整顯示 9:16 畫布，不裁切 */
    .full-img {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: contain;
      pointer-events: none;
    }

    /* 鑰匙 */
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

    /* 鎖（落在樹大叔雙手中間） */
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

    /* 提示小標籤 */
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

    /* 缺圖提醒列 */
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

    /* 密碼輸入視窗 */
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
