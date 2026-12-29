<!DOCTYPE html>
<html lang="ja">
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Denchiire - Apps &amp; Sites</title>
  <style>
    /* --- 基本設定とリセット --- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    html {
      scroll-behavior: smooth;
    }

    /* ==========================================
       1. 基本デザイン（ライトモード）
       ========================================== */
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans JP", sans-serif;
      background-color: #e5e5e5;
      color: #222222;
      line-height: 1.6;
      letter-spacing: 0.05em;
      transition: background-color 0.3s, color 0.3s;
    }

    /* --- 左上「ホームページに戻る」ボタン --- */
    .home-back-btn {
      position: fixed;
      top: 9px;
      left: 20px;
      height: 40px;
      padding: 0 14px;
      background-color: #4a4a4a;
      color: #ffffff;
      border: 1px solid #333333;
      border-radius: 8px;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 7px;
      font-size: 0.78rem;
      font-weight: 500;
      z-index: 1100;
      transition: background-color 0.2s, transform 0.2s;
    }
    .home-back-btn:hover {
      background-color: #222222;
    }
    .home-back-btn svg {
      width: 16px;
      height: 16px;
      stroke: currentColor;
      fill: none;
      stroke-width: 2;
      stroke-linecap: round;
      stroke-linejoin: round;
      flex-shrink: 0;
    }

    /* 常駐ヘッダー（元のホームページと同一） */
    .header {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 58px;
      background-color: #4a4a4a;
      color: #ffffff;
      display: flex;
      justify-content: flex-end;
      align-items: center;
      padding: 0 72px 0 190px;
      z-index: 1000;
      transform: translateY(-100%);
      transition: transform 0.3s ease-in-out, background-color 0.3s;
      border-bottom: 1px solid #333333;
    }
    .header.visible {
      transform: translateY(0);
    }
    .header-logo {
      font-size: 1rem;
      font-weight: 500;
      text-decoration: none;
      color: #ffffff;
      margin-right: auto;
    }
    .header-nav a {
      color: #ffffff;
      text-decoration: none;
      margin-left: 18px;
      font-size: 0.78rem;
      transition: opacity 0.2s;
    }
    .header-nav a:hover {
      opacity: 0.7;
    }

    /* --- 右上メニューボタン --- */
    .menu-toggle {
      position: fixed;
      top: 9px;
      right: 20px;
      width: 40px;
      height: 40px;
      background-color: #4a4a4a;
      border: 1px solid #333333;
      border-radius: 8px;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      gap: 5px;
      z-index: 1100;
      transition: background-color 0.2s, transform 0.2s;
    }
    .menu-toggle:hover {
      background-color: #222222;
    }
    .menu-toggle span {
      display: block;
      width: 20px;
      height: 2px;
      background-color: #ffffff;
      border-radius: 2px;
      transition: transform 0.3s, opacity 0.3s;
    }
    .menu-toggle.active span:nth-child(1) {
      transform: translateY(7px) rotate(45deg);
    }
    .menu-toggle.active span:nth-child(2) {
      opacity: 0;
    }
    .menu-toggle.active span:nth-child(3) {
      transform: translateY(-7px) rotate(-45deg);
    }

    /* --- ドロップダウンメニュー --- */
    .side-menu {
      position: fixed;
      top: 64px;
      right: 20px;
      background-color: #ffffff;
      border: 1px solid #cccccc;
      border-radius: 10px;
      padding: 16px;
      min-width: 240px;
      max-width: calc(100vw - 24px);
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
      z-index: 1050;
      display: flex;
      flex-direction: column;
      gap: 10px;
      opacity: 0;
      visibility: hidden;
      transform: translateY(-10px);
      transition: opacity 0.25s ease, transform 0.25s ease, visibility 0.25s ease;
    }
    .side-menu.open {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }
    .menu-x-link {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      padding: 10px 16px;
      background-color: #121212;
      color: #ffffff;
      text-decoration: none;
      border-radius: 6px;
      font-size: 0.9rem;
      font-weight: 500;
      transition: background-color 0.2s;
    }
    .menu-x-link:hover {
      background-color: #333333;
    }
    .menu-x-link svg {
      width: 18px;
      height: 18px;
      fill: currentColor;
    }

    /* 「その他のアプリ」ボタンと四角い枠 */
    .other-apps-wrapper {
      position: relative;
      display: flex;
      flex-direction: column;
    }
    .menu-apps-btn {
      display: flex;
      align-items: center;
      justify-content: center;
      width: 100%;
      padding: 10px 16px;
      background-color: #4a4a4a;
      color: #ffffff;
      border: none;
      border-radius: 6px;
      font-size: 0.9rem;
      font-weight: 500;
      cursor: pointer;
      transition: background-color 0.2s;
    }
    .menu-apps-btn:hover {
      background-color: #222222;
    }
    .other-apps-box {
      display: none;
      margin-top: 8px;
      padding: 10px;
      background-color: #f5f5f5;
      border: 1px solid #cccccc;
      border-radius: 8px;
      flex-wrap: wrap;
      gap: 8px;
    }
    .other-apps-box.open {
      display: flex;
    }
    .app-chip-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 6px 12px;
      background-color: #ffffff;
      color: #222222;
      border: 1px solid #bbbbbb;
      border-radius: 6px;
      font-size: 0.78rem;
      text-decoration: none;
      cursor: pointer;
      transition: background-color 0.2s, border-color 0.2s, transform 0.15s;
    }
    .app-chip-btn:hover {
      background-color: #e9e9e9;
      border-color: #888888;
      transform: translateY(-1px);
    }

    /* 下部の2つのボタン */
    .menu-info-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      padding-top: 2px;
    }
    .menu-sub-btn {
      flex: 1 1 100px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 7px 8px;
      background-color: transparent;
      color: #222222;
      border: none;
      border-radius: 6px;
      font-size: 0.74rem;
      white-space: nowrap;
      cursor: pointer;
      transition: background-color 0.2s;
    }
    .menu-sub-btn:hover {
      background-color: rgba(0, 0, 0, 0.08);
    }

    /* 情報表示モーダル */
    .info-modal-backdrop {
      position: fixed;
      inset: 0;
      background-color: rgba(0, 0, 0, 0.5);
      display: none;
      justify-content: center;
      align-items: center;
      padding: 20px;
      z-index: 1200;
    }
    .info-modal-backdrop.open {
      display: flex;
    }
    .info-modal {
      background-color: #ffffff;
      color: #222222;
      border: 1px solid #cccccc;
      border-radius: 10px;
      max-width: 480px;
      width: 100%;
      max-height: 80vh;
      overflow-y: auto;
      padding: 24px;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.25);
    }
    .info-modal-title {
      font-size: 1.05rem;
      font-weight: 600;
      margin-bottom: 14px;
    }
    .info-modal-body {
      font-size: 0.85rem;
      line-height: 1.7;
      color: #333333;
      margin-bottom: 20px;
    }
    .info-modal-close {
      padding: 8px 18px;
      background-color: #4a4a4a;
      color: #ffffff;
      border: none;
      border-radius: 6px;
      font-size: 0.78rem;
      cursor: pointer;
    }
    .info-modal-close:hover {
      background-color: #222222;
    }

    /* --- 4:9 縦型広告モーダル --- */
    .ad-backdrop {
      position: fixed;
      inset: 0;
      background-color: rgba(0, 0, 0, 0.65);
      display: none;
      justify-content: center;
      align-items: center;
      padding: 20px;
      z-index: 1300;
    }
    .ad-backdrop.open {
      display: flex;
    }
    .ad-card {
      position: relative;
      width: min(300px, 85vw);
      max-height: 88vh;
      aspect-ratio: 4 / 9;
      background: linear-gradient(160deg, #1b1b1b 0%, #000000 100%);
      color: #ffffff;
      border: 1px solid #3a3a3a;
      border-radius: 16px;
      padding: 40px 22px 24px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      align-items: center;
      text-align: center;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
    }
    .ad-close-x {
      position: absolute;
      top: 12px;
      right: 12px;
      width: 32px;
      height: 32px;
      background-color: rgba(255, 255, 255, 0.12);
      color: #ffffff;
      border: none;
      border-radius: 50%;
      font-size: 1.2rem;
      line-height: 1;
      display: flex;
      justify-content: center;
      align-items: center;
      cursor: pointer;
      transition: background-color 0.2s;
    }
    .ad-close-x:hover {
      background-color: rgba(255, 255, 255, 0.28);
    }
    .ad-content {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 18px;
      margin: auto 0;
    }
    .ad-x-icon {
      width: 54px;
      height: 54px;
      fill: #ffffff;
    }
    .ad-title {
      font-size: 1.3rem;
      font-weight: 600;
      letter-spacing: 0.06em;
    }
    .ad-desc {
      font-size: 0.85rem;
      color: #cccccc;
      line-height: 1.7;
    }
    .ad-follow-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 12px 28px;
      background-color: #ffffff;
      color: #121212;
      text-decoration: none;
      border-radius: 30px;
      font-size: 0.9rem;
      font-weight: 600;
      margin-top: 8px;
      transition: transform 0.2s, opacity 0.2s;
    }
    .ad-follow-btn:hover {
      transform: translateY(-2px);
      opacity: 0.9;
    }
    .ad-close-bottom {
      background-color: transparent;
      color: #bbbbbb;
      border: none;
      font-size: 0.78rem;
      padding: 8px 20px;
      border-radius: 6px;
      cursor: pointer;
      transition: background-color 0.2s, color 0.2s;
    }
    .ad-close-bottom:hover {
      background-color: rgba(255, 255, 255, 0.12);
      color: #ffffff;
    }

    /* 右下のトップへ戻るボタン */
    .corner-action-container {
      position: fixed;
      bottom: 30px;
      right: 30px;
      width: 48px;
      height: 48px;
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 999;
    }
    .back-to-top {
      position: absolute;
      width: 48px;
      height: 48px;
      background-color: #4a4a4a;
      color: #ffffff;
      border: none;
      border-radius: 50%;
      display: flex;
      justify-content: center;
      align-items: center;
      cursor: pointer;
      font-size: 1.1rem;
      font-weight: bold;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
      opacity: 0;
      visibility: hidden;
      transform: translateY(10px);
      transition: opacity 0.3s, transform 0.3s, background-color 0.3s, visibility 0.3s;
    }
    .back-to-top.show {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }
    .back-to-top:hover {
      background-color: #222222;
      transform: translateY(-3px);
    }

    /* アプリアイコン一覧セクション */
    .content-section {
      min-height: calc(100vh - 110px);
      padding: 100px 24px 110px;
      max-width: 780px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }
    .content-title {
      font-size: 1.7rem;
      font-weight: 500;
      color: #121212;
      margin-bottom: 35px;
      border-left: 3px solid #121212;
      padding-left: 15px;
    }

    /* 3つ並びのアプリアイコングリッド */
    .apps-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }
    .app-tile {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      text-decoration: none;
      color: #222222;
      padding: 28px 16px;
      border-radius: 16px;
      background-color: rgba(255, 255, 255, 0.65);
      border: 1px solid #d0d0d0;
      cursor: pointer;
      font-family: inherit;
      transition: transform 0.2s ease, background-color 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    }
    .app-tile:hover {
      transform: translateY(-4px);
      background-color: #ffffff;
      border-color: #999999;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.1);
    }
    .app-icon-box {
      width: 72px;
      height: 72px;
      border-radius: 18px;
      background-color: #4a4a4a;
      color: #ffffff;
      display: flex;
      justify-content: center;
      align-items: center;
      margin-bottom: 14px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.12);
      overflow: hidden;
      transition: background-color 0.2s;
    }
    .app-tile:hover .app-icon-box {
      background-color: #121212;
    }
    .app-icon-box svg {
      width: 34px;
      height: 34px;
      stroke: currentColor;
      fill: none;
      stroke-width: 1.8;
      stroke-linecap: round;
      stroke-linejoin: round;
    }
    .app-tile-name {
      font-size: 0.98rem;
      font-weight: 500;
      color: #121212;
      line-height: 1.3;
      margin-bottom: 5px;
    }
    .app-tile-desc {
      font-size: 0.74rem;
      color: #666666;
      font-weight: 300;
      line-height: 1.4;
    }

    /* フッター */
    .footer {
      background-color: #4a4a4a;
      color: #cccccc;
      text-align: center;
      padding: 40px 20px;
      font-size: 0.75rem;
      border-top: 1px solid #333333;
      transition: background-color 0.3s;
    }

    /* ==========================================
       2. ダークモード用デザイン
       ========================================== */
    @media (prefers-color-scheme: dark) {
      body {
        background-color: #2c2c2c;
        color: #f0f0f0;
      }
      .home-back-btn {
        background-color: #000000;
        border: 1px solid #333333;
      }
      .home-back-btn:hover {
        background-color: #222222;
      }
      .header {
        background-color: #000000;
        border-bottom: 1px solid #1a1a1a;
      }
      .menu-toggle {
        background-color: #000000;
        border: 1px solid #333333;
      }
      .menu-toggle:hover {
        background-color: #222222;
      }
      .side-menu {
        background-color: #1a1a1a;
        border: 1px solid #333333;
      }
      .menu-x-link {
        background-color: #000000;
        border: 1px solid #333333;
      }
      .menu-x-link:hover {
        background-color: #2a2a2a;
      }
      .menu-apps-btn {
        background-color: #333333;
      }
      .menu-apps-btn:hover {
        background-color: #4a4a4a;
      }
      .other-apps-box {
        background-color: #242424;
        border-color: #444444;
      }
      .app-chip-btn {
        background-color: #1a1a1a;
        color: #f0f0f0;
        border-color: #444444;
      }
      .app-chip-btn:hover {
        background-color: #2e2e2e;
        border-color: #666666;
      }
      .menu-sub-btn {
        color: #ffffff;
      }
      .menu-sub-btn:hover {
        background-color: rgba(255, 255, 255, 0.22);
      }
      .info-modal {
        background-color: #1a1a1a;
        color: #f0f0f0;
        border-color: #333333;
      }
      .info-modal-body {
        color: #dddddd;
      }
      .info-modal-close {
        background-color: #333333;
      }
      .info-modal-close:hover {
        background-color: #4a4a4a;
      }
      .content-title {
        color: #ffffff;
        border-left: 3px solid #ffffff;
      }
      .app-tile {
        background-color: #1e1e1e;
        border-color: #3a3a3a;
        color: #f0f0f0;
      }
      .app-tile:hover {
        background-color: #282828;
        border-color: #666666;
        box-shadow: 0 10px 24px rgba(0, 0, 0, 0.4);
      }
      .app-icon-box {
        background-color: #333333;
        color: #ffffff;
      }
      .app-tile:hover .app-icon-box {
        background-color: #000000;
      }
      .app-tile-name {
        color: #ffffff;
      }
      .app-tile-desc {
        color: #aaaaaa;
      }
      .footer {
        background-color: #000000;
        border-top: 1px solid #1a1a1a;
      }
      .back-to-top {
        background-color: #000000;
        border: 1px solid #333333;
      }
      .back-to-top:hover {
        background-color: #333333;
      }
    }

    /* ==========================================
       3. スマートフォン用スタイル調整 (画面幅 768px 以下)
       ========================================== */
    @media (max-width: 768px) {
      .home-back-btn {
        top: 7px;
        left: 12px;
        height: 36px;
        padding: 0 10px;
        font-size: 0.72rem;
        gap: 5px;
      }
      .header {
        height: 50px;
        padding: 0 56px 0 160px;
      }
      .header-logo {
        display: none;
      }
      .header-nav a {
        margin-left: 10px;
        font-size: 0.72rem;
      }
      .menu-toggle {
        top: 7px;
        right: 12px;
        width: 36px;
        height: 36px;
      }
      .side-menu {
        top: 56px;
        right: 12px;
      }
      .content-section {
        padding: 80px 20px;
      }
      .content-title {
        font-size: 1.4rem;
        margin-bottom: 24px;
      }
      .apps-grid {
        grid-template-columns: 1fr;
        gap: 16px;
      }
      .app-tile {
        padding: 20px 16px;
      }
      .app-icon-box {
        width: 60px;
        height: 60px;
        border-radius: 14px;
      }
      .corner-action-container {
        bottom: 20px;
        right: 20px;
        width: 44px;
        height: 44px;
      }
      .back-to-top {
        width: 44px;
        height: 44px;
        font-size: 1rem;
      }
    }
  </style>
</head>
<body>

  <!-- 左上「ホームページに戻る」ボタン -->
  <a href="https://denchiire.github.io/denchiire/" class="home-back-btn" aria-label="ホームページに戻る">
    <svg viewBox="0 0 24 24" aria-hidden="true">
      <path d="M3 9.5L12 3l9 6.5V20a1 1 0 0 1-1 1h-5v-7H9v7H4a1 1 0 0 1-1-1V9.5z"></path>
    </svg>
    <span>ホームページに戻る</span>
  </a>

  <!-- 右上のメニューボタン -->
  <button class="menu-toggle" id="menuToggle" aria-label="メニューを開く" aria-expanded="false">
    <span></span>
    <span></span>
    <span></span>
  </button>

  <!-- メニュー内容 -->
  <div class="side-menu" id="sideMenu">
    <a href="https://x.com/denchiire" target="_blank" rel="noopener noreferrer" class="menu-x-link" aria-label="X">
      <svg viewBox="0 0 24 24" aria-hidden="true">
        <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"></path>
      </svg>
    </a>

    <!-- 「その他のアプリ」ボタンと四角い枠 -->
    <div class="other-apps-wrapper">
      <button type="button" class="menu-apps-btn" id="otherAppsBtn" aria-expanded="false">
        その他のアプリ
      </button>
      <div class="other-apps-box" id="otherAppsBox">
        <a href="https://denchiire.github.io/denchiire/notices.html" class="app-chip-btn">お知らせ</a>
        <a href="https://x.com/denchiire" target="_blank" rel="noopener noreferrer" class="app-chip-btn">X</a>
        <a href="https://denchiire.github.io/denchiire/" target="_blank" rel="noopener noreferrer" class="app-chip-btn">ホームページ</a>
      </div>
    </div>

    <!-- 下部の2つのボタン -->
    <div class="menu-info-row">
      <button type="button" class="menu-sub-btn" id="aboutSiteBtn">
        このホームページについて
      </button>
      <button type="button" class="menu-sub-btn" id="aboutMeBtn">
        私について
      </button>
    </div>
  </div>

  <!-- 情報表示用モーダル -->
  <div class="info-modal-backdrop" id="infoModalBackdrop" aria-hidden="true">
    <div class="info-modal" role="dialog" aria-modal="true" aria-labelledby="infoModalTitle">
      <h3 class="info-modal-title" id="infoModalTitle"></h3>
      <div class="info-modal-body" id="infoModalBody"></div>
      <button type="button" class="info-modal-close" id="infoModalClose">閉じる</button>
    </div>
  </div>

  <!-- 4:9 縦型広告 -->
  <div class="ad-backdrop" id="adBackdrop" aria-hidden="true">
    <div class="ad-card" role="dialog" aria-modal="true" aria-label="Xフォローのご案内">
      <button type="button" class="ad-close-x" id="adCloseX" aria-label="閉じる">×</button>
      <div class="ad-content">
        <svg class="ad-x-icon" viewBox="0 0 24 24" aria-hidden="true">
          <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"></path>
        </svg>
        <h3 class="ad-title">Xもやっています！</h3>
        <p class="ad-desc">
          ガジェットやパソコンの情報を発信しています。<br>
          ぜひフォローしてチェックしてみてください！
        </p>
        <a href="https://x.com/denchiire" target="_blank" rel="noopener noreferrer" class="ad-follow-btn">
          Xでフォローする
        </a>
      </div>
      <button type="button" class="ad-close-bottom" id="adCloseBottom">閉じる</button>
    </div>
  </div>

  <!-- 常駐ヘッダー（元のホームページと同一） -->
  <header class="header" id="mainHeader">
    <a href="#" class="header-logo">Denchiire</a>
    <nav class="header-nav">
      <a href="https://www.youtube.com/" target="_blank" rel="noopener noreferrer">YouTube</a>
      <a href="https://x.com/denchiire" target="_blank" rel="noopener noreferrer">Twitter</a>
    </nav>
  </header>

  <!-- アプリアイコン一覧セクション -->
  <main class="content-section" id="apps">
    <h2 class="content-title">メニュー</h2>

    <div class="apps-grid">
      <!-- 1. お知らせ -->
      <a href="https://denchiire.github.io/denchiire/notices.html" class="app-tile">
        <div class="app-icon-box">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M18 8a6 6 0 0 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"></path>
            <path d="M13.73 21a2 2 0 0 1-3.46 0"></path>
          </svg>
        </div>
        <span class="app-tile-name">お知らせ</span>
        <span class="app-tile-desc">最新の更新情報など</span>
      </a>

      <!-- 2. X -->
      <a href="https://x.com/denchiire" target="_blank" rel="noopener noreferrer" class="app-tile">
        <div class="app-icon-box">
          <svg viewBox="0 0 24 24" aria-hidden="true" style="fill: currentColor; stroke: none; width: 28px; height: 28px;">
            <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"></path>
          </svg>
        </div>
        <span class="app-tile-name">X</span>
        <span class="app-tile-desc">最新情報・発信</span>
      </a>

      <!-- 3. ホームページ（メインページ） -->
      <a href="https://denchiire.github.io/denchiire/" target="_blank" rel="noopener noreferrer" class="app-tile">
        <div class="app-icon-box">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M3 9.5L12 3l9 6.5V20a1 1 0 0 1-1 1h-5v-7H9v7H4a1 1 0 0 1-1-1V9.5z"></path>
          </svg>
        </div>
        <span class="app-tile-name">ホームページ</span>
        <span class="app-tile-desc">メインページ</span>
      </a>
    </div>
  </main>

  <footer class="footer">
    <p>© 2026 denchiire.</p>
  </footer>

  <div class="corner-action-container">
    <button class="back-to-top" id="backToTopBtn" title="ページ最上部へ戻る">↑</button>
  </div>

  <script>
    const header = document.getElementById('mainHeader');
    const backToTopBtn = document.getElementById('backToTopBtn');
    const menuToggle = document.getElementById('menuToggle');
    const sideMenu = document.getElementById('sideMenu');
    const otherAppsBtn = document.getElementById('otherAppsBtn');
    const otherAppsBox = document.getElementById('otherAppsBox');
    const aboutSiteBtn = document.getElementById('aboutSiteBtn');
    const aboutMeBtn = document.getElementById('aboutMeBtn');
    const infoModalBackdrop = document.getElementById('infoModalBackdrop');
    const infoModalTitle = document.getElementById('infoModalTitle');
    const infoModalBody = document.getElementById('infoModalBody');
    const infoModalClose = document.getElementById('infoModalClose');
    const adBackdrop = document.getElementById('adBackdrop');
    const adCloseX = document.getElementById('adCloseX');
    const adCloseBottom = document.getElementById('adCloseBottom');

    window.addEventListener('scroll', () => {
      const scrollY = window.scrollY;

      if (scrollY > 50) {
        header.classList.add('visible');
      } else {
        header.classList.remove('visible');
      }

      if (scrollY > 150) {
        backToTopBtn.classList.add('show');
      } else {
        backToTopBtn.classList.remove('show');
      }
    });

    backToTopBtn.addEventListener('click', () => {
      window.scrollTo({
        top: 0,
        behavior: 'smooth'
      });
    });

    menuToggle.addEventListener('click', () => {
      const isOpen = sideMenu.classList.toggle('open');
      menuToggle.classList.toggle('active', isOpen);
      menuToggle.setAttribute('aria-expanded', isOpen);
      if (!isOpen) {
        otherAppsBox.classList.remove('open');
        otherAppsBtn.setAttribute('aria-expanded', 'false');
      }
    });

    otherAppsBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      const isOpen = otherAppsBox.classList.toggle('open');
      otherAppsBtn.setAttribute('aria-expanded', isOpen);
    });

    function openInfoModal(title, htmlContent) {
      infoModalTitle.textContent = title;
      infoModalBody.innerHTML = htmlContent;
      infoModalBackdrop.classList.add('open');
      infoModalBackdrop.setAttribute('aria-hidden', 'false');
    }

    function closeInfoModal() {
      infoModalBackdrop.classList.remove('open');
      infoModalBackdrop.setAttribute('aria-hidden', 'true');
    }

    aboutSiteBtn.addEventListener('click', () => {
      openInfoModal(
        'このホームページについて',
        'お知らせ・X・メインホームページをまとめたDenchiireの案内ページです。'
      );
    });

    aboutMeBtn.addEventListener('click', () => {
      openInfoModal(
        '私について',
        'X（Twitter）などでガジェットやパソコンについて発信しているDenchiireです。'
      );
    });

    infoModalClose.addEventListener('click', closeInfoModal);
    infoModalBackdrop.addEventListener('click', (e) => {
      if (e.target === infoModalBackdrop) {
        closeInfoModal();
      }
    });

    document.addEventListener('click', (e) => {
      if (!menuToggle.contains(e.target) && !sideMenu.contains(e.target)) {
        sideMenu.classList.remove('open');
        menuToggle.classList.remove('active');
        menuToggle.setAttribute('aria-expanded', 'false');
        otherAppsBox.classList.remove('open');
        otherAppsBtn.setAttribute('aria-expanded', 'false');
      }
    });

    let adShown = false;
    const AD_DELAY_MS = 3 * 60 * 1000;

    function showAd() {
      if (adShown) return;
      adShown = true;
      adBackdrop.classList.add('open');
      adBackdrop.setAttribute('aria-hidden', 'false');
    }

    function closeAd() {
      adBackdrop.classList.remove('open');
      adBackdrop.setAttribute('aria-hidden', 'true');
    }

    setTimeout(showAd, AD_DELAY_MS);

    document.addEventListener('visibilitychange', () => {
      if (document.visibilityState === 'visible') {
        showAd();
      }
    });

    adCloseX.addEventListener('click', closeAd);
    adCloseBottom.addEventListener('click', closeAd);
    adBackdrop.addEventListener('click', (e) => {
      if (e.target === adBackdrop) {
        closeAd();
      }
    });
  </script>

</body>
</html>
