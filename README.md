<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>tetsudo-site4</title>
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, minimum-scale=1, user-scalable=no">

<style>
:root {
  --color-keio:#9b59b6;
  --color-jr:#2ecc71;
  --color-ote:#ff5252;
  --color-chika:#2196f3;
  --color-etc:#90a4ae;
  --color-material:#ff9800;
  --color-data:#ffd54f;
  --color-fav:#ff7043;

  --bg-main:#0b0f17;
  --bg-surface:#131a26;
  --bg-elevated:#1b2434;
  --bg-input:#222d42;
  --text-main:#f1f5f9;
  --text-muted:#94a3b8;
  --border-subtle:rgba(148, 163, 184, 0.16);
  --accent-blue:#1d8cf8;
  --accent-blue-dark:#0f5ec2;
  --shadow-card:0 10px 28px rgba(0, 0, 0, 0.35);
}

body.light {
  --bg-main:#eef2f7;
  --bg-surface:#ffffff;
  --bg-elevated:#f8fafc;
  --bg-input:#e9eef5;
  --text-main:#0f172a;
  --text-muted:#475569;
  --border-subtle:rgba(15, 23, 42, 0.12);
  --shadow-card:0 8px 22px rgba(15, 23, 42, 0.08);
}

* {
  box-sizing:border-box;
}

body {
  margin:0;
  background:var(--bg-main);
  color:var(--text-main);
  font-family:"Hiragino Kaku Gothic ProN", "Yu Gothic", system-ui, -apple-system, sans-serif;
  overflow-x:hidden;
  transition:background-color 0.25s ease, color 0.25s ease;
}

/* 鉄道案内ボード風ヘッダー */
header {
  position:relative;
  background:linear-gradient(135deg, #0a2540 0%, #0d47a1 55%, #0066cc 100%);
  padding:16px 124px;
  text-align:center;
  font-size:21px;
  font-weight:800;
  letter-spacing:0.06em;
  color:#fff;
  box-shadow:0 4px 18px rgba(0, 0, 0, 0.3);
  border-bottom:3px solid #38bdf8;
}

.header-sub {
  display:block;
  font-size:11px;
  font-weight:600;
  letter-spacing:0.14em;
  opacity:0.8;
  margin-top:2px;
}

.header-btn {
  position:absolute;
  top:50%;
  transform:translateY(-50%);
  background:rgba(255, 255, 255, 0.14);
  backdrop-filter:blur(8px);
  color:#fff;
  border:1px solid rgba(255, 255, 255, 0.35);
  border-radius:999px;
  padding:7px 14px;
  font-size:13px;
  font-weight:700;
  display:flex;
  align-items:center;
  gap:6px;
  transition:background-color 0.2s ease, transform 0.15s ease;
}

.header-btn:hover {
  background:rgba(255, 255, 255, 0.24);
  transform:translateY(-50%) scale(1.03);
}

.info-btn {
  left:14px;
}

.notif-btn {
  right:14px;
}

.notif-badge {
  background:#ff3b30;
  color:#fff;
  font-size:11px;
  font-weight:800;
  padding:1px 7px;
  border-radius:999px;
  box-shadow:0 2px 6px rgba(255, 59, 48, 0.5);
}

/* 路線・カテゴリナビゲーション */
.nav {
  display:flex;
  gap:8px;
  padding:12px 16px;
  background:var(--bg-surface);
  border-bottom:1px solid var(--border-subtle);
  justify-content:center;
  flex-wrap:wrap;
  position:sticky;
  top:0;
  z-index:50;
  backdrop-filter:blur(10px);
}

.nav button {
  padding:8px 16px;
  border:1px solid rgba(255, 255, 255, 0.14);
  border-radius:999px;
  cursor:pointer;
  color:#fff;
  font-size:14px;
  font-weight:700;
  flex-shrink:1;
  transition:transform 0.15s ease, box-shadow 0.2s ease, filter 0.2s ease;
}

.nav button:hover {
  transform:translateY(-1px);
  filter:brightness(1.08);
}

#nav-all { background:#475569; }
#nav-keio { background:var(--color-keio); }
#nav-jr { background:var(--color-jr); color:#062814; }
#nav-ote { background:var(--color-ote); }
#nav-chika { background:var(--color-chika); }
#nav-etc { background:var(--color-etc); color:#0f172a; }
#nav-material { background:var(--color-material); color:#1f1200; }
#nav-data { background:var(--color-data); color:#1f1800; }
#nav-fav { background:var(--color-fav); color:#1f0a00; }
#nav-settings { background:#334155; }

.nav button.active {
  box-shadow:0 0 0 2px var(--bg-main), 0 0 0 4px #38bdf8, 0 6px 14px rgba(56, 189, 248, 0.35);
  transform:translateY(-1px);
}

.section {
  display:none;
  padding:18px 16px 36px;
  max-width:980px;
  margin:0 auto;
}
.section.active { display:block; }

/* 検索バー */
#searchInput {
  width:100%;
  padding:12px 16px;
  margin-bottom:16px;
  border-radius:12px;
  border:1px solid var(--border-subtle);
  background:var(--bg-surface);
  color:var(--text-main);
  font-size:15px;
  box-shadow:var(--shadow-card);
  outline:none;
  transition:border-color 0.2s ease, box-shadow 0.2s ease;
}

#searchInput:focus {
  border-color:#38bdf8;
  box-shadow:0 0 0 3px rgba(56, 189, 248, 0.22);
}

#searchInput::placeholder {
  color:var(--text-muted);
}

/* URLカード・お知らせカード */
.item {
  background:var(--bg-surface);
  padding:18px 20px;
  border-radius:14px;
  margin-bottom:14px;
  display:flex;
  justify-content:space-between;
  align-items:flex-start;
  gap:14px;
  border:1px solid var(--border-subtle);
  border-left:7px solid #64748b;
  width:100%;
  cursor:pointer;
  box-shadow:var(--shadow-card);
  transition:transform 0.16s ease, box-shadow 0.2s ease, border-color 0.2s ease;
}

.item.no-link {
  cursor:default;
}

.item:hover {
  transform:translateY(-2px);
  box-shadow:0 14px 30px rgba(0, 0, 0, 0.42);
}

body.light .item:hover {
  box-shadow:0 12px 26px rgba(15, 23, 42, 0.14);
}

.item-title {
  font-size:23px;
  font-weight:800;
  text-align:left;
  line-height:1.3;
  letter-spacing:0.01em;
}

.item-detail {
  font-size:15px;
  margin-top:10px;
  line-height:1.65;
  color:var(--text-main);
  opacity:0.92;
}

.item-category {
  display:inline-block;
  font-size:12px;
  font-weight:700;
  margin-top:12px;
  padding:4px 10px;
  border-radius:999px;
  background:var(--bg-elevated);
  color:var(--text-muted);
  border:1px solid var(--border-subtle);
}

.visibility-badge {
  display:inline-block;
  vertical-align:middle;
  margin-left:10px;
  padding:3px 9px;
  border-radius:999px;
  font-size:11px;
  font-weight:800;
  background:#0284c7;
  color:#fff;
  letter-spacing:0.04em;
}

.item-buttons {
  display:flex;
  flex-direction:column;
  gap:8px;
  min-width:118px;
}

.item-buttons select {
  padding:7px 10px;
  border-radius:8px;
  border:1px solid var(--border-subtle);
  background:var(--bg-input);
  color:var(--text-main);
  font-size:13px;
  font-weight:700;
  outline:none;
}

button {
  cursor:pointer;
  font-family:inherit;
  transition:filter 0.15s ease, transform 0.12s ease;
}

button:hover {
  filter:brightness(1.08);
}

button:active {
  transform:scale(0.98);
}

.primary {
  background:linear-gradient(135deg, #0099ff, #0066cc);
  color:#fff;
  border:none;
  padding:9px 14px;
  border-radius:8px;
  font-weight:700;
  font-size:14px;
}

.gray {
  background:var(--bg-elevated);
  color:var(--text-main);
  border:1px solid var(--border-subtle);
  padding:9px 14px;
  border-radius:8px;
  font-weight:700;
  font-size:14px;
}

.danger {
  background:linear-gradient(135deg, #ef4444, #b91c1c);
  color:#fff;
  border:none;
  padding:9px 14px;
  border-radius:8px;
  font-weight:700;
  font-size:14px;
}

/* 設定カード */
.card {
  background:var(--bg-surface);
  padding:20px;
  border-radius:14px;
  margin-bottom:16px;
  border:1px solid var(--border-subtle);
  box-shadow:var(--shadow-card);
}

.card h3 {
  margin:0 0 12px;
  font-size:17px;
  font-weight:800;
  padding-left:10px;
  border-left:4px solid #38bdf8;
}

.card input,
.card select {
  padding:10px 12px;
  border-radius:8px;
  border:1px solid var(--border-subtle);
  background:var(--bg-input);
  color:var(--text-main);
  font-size:15px;
  margin-right:8px;
  margin-bottom:8px;
  outline:none;
}

.card input:focus,
.card select:focus {
  border-color:#38bdf8;
}

/* モーダル */
.modal-bg {
  position:fixed;
  inset:0;
  background:rgba(4, 8, 15, 0.72);
  backdrop-filter:blur(5px);
  display:none;
  align-items:center;
  justify-content:center;
  z-index:1000;
  padding:14px;
}

.modal {
  background:var(--bg-surface);
  padding:22px;
  border-radius:16px;
  width:100%;
  max-width:440px;
  border:1px solid var(--border-subtle);
  box-shadow:0 20px 50px rgba(0, 0, 0, 0.55);
  max-height:86vh;
  overflow-y:auto;
}

.modal.welcome-modal {
  max-width:480px;
}

.modal h3 {
  margin:0 0 14px;
  font-size:18px;
  font-weight:800;
}

.modal.notif-modal {
  max-width:740px;
}

.field-label {
  display:block;
  font-size:13px;
  font-weight:700;
  color:var(--text-muted);
  margin-bottom:5px;
}

.modal input,
.modal textarea,
.modal select {
  width:100%;
  padding:12px 14px;
  border-radius:10px;
  border:1px solid var(--border-subtle);
  background:var(--bg-input);
  color:var(--text-main);
  font-size:15px;
  margin-bottom:12px;
  outline:none;
}

.modal input:focus,
.modal textarea:focus,
.modal select:focus {
  border-color:#38bdf8;
}

textarea {
  min-height:120px;
  resize:none;
  font-family:inherit;
}

.modal-buttons {
  display:flex;
  justify-content:flex-end;
  gap:10px;
  margin-top:6px;
}

.welcome-body {
  display:flex;
  flex-direction:column;
  gap:12px;
  margin:10px 0 18px;
}

.welcome-lead {
  margin:0;
  font-size:15px;
  line-height:1.7;
  background:var(--bg-elevated);
  padding:12px 14px;
  border-radius:12px;
  border:1px solid var(--border-subtle);
}

.welcome-list {
  list-style:none;
  margin:0;
  padding:12px 14px;
  background:var(--bg-elevated);
  border-radius:12px;
  border:1px solid var(--border-subtle);
  display:flex;
  flex-direction:column;
  gap:10px;
  font-size:14px;
  line-height:1.65;
}

.welcome-list li {
  position:relative;
  padding-left:16px;
  word-break:break-all;
}

.welcome-list li::before {
  content:"・";
  position:absolute;
  left:0;
  color:#38bdf8;
  font-weight:800;
}

.welcome-caution {
  background:rgba(245, 158, 11, 0.1);
  border:1px solid rgba(245, 158, 11, 0.35);
  border-radius:12px;
  padding:12px 14px;
}

body.light .welcome-caution {
  background:rgba(245, 158, 11, 0.12);
  border-color:rgba(217, 119, 6, 0.35);
}

.welcome-caution-title {
  font-size:13px;
  font-weight:800;
  color:#fbbf24;
  margin-bottom:8px;
  letter-spacing:0.04em;
}

body.light .welcome-caution-title {
  color:#b45309;
}

.welcome-caution-list {
  list-style:none;
  margin:0;
  padding:0;
  display:flex;
  flex-direction:column;
  gap:6px;
  font-size:13.5px;
  line-height:1.6;
}

.welcome-caution-list li {
  position:relative;
  padding-left:16px;
}

.welcome-caution-list li::before {
  content:"・";
  position:absolute;
  left:0;
  font-weight:700;
}

.welcome-link {
  display:inline-block;
  margin-top:4px;
  padding:6px 10px;
  border-radius:8px;
  background:rgba(56, 189, 248, 0.14);
  color:#38bdf8;
  text-decoration:none;
  font-weight:700;
  font-size:13px;
  border:1px solid rgba(56, 189, 248, 0.3);
}

.welcome-link:hover {
  background:rgba(56, 189, 248, 0.24);
  text-decoration:underline;
}

body.light .welcome-link {
  background:rgba(2, 132, 199, 0.1);
  color:#0284c7;
  border-color:rgba(2, 132, 199, 0.25);
}

.notif-table-wrap {
  width:100%;
  overflow-x:auto;
  margin:12px 0 16px;
  border-radius:10px;
  border:1px solid var(--border-subtle);
}

.notif-table {
  width:100%;
  border-collapse:collapse;
  font-size:14px;
  text-align:left;
}

.notif-table th,
.notif-table td {
  padding:11px 10px;
  border-bottom:1px solid var(--border-subtle);
  vertical-align:top;
}

.notif-table th {
  background:var(--bg-elevated);
  color:var(--text-muted);
  font-weight:700;
  white-space:nowrap;
}

.notif-table tr:last-child td {
  border-bottom:none;
}

.tag-add {
  display:inline-block;
  padding:3px 9px;
  border-radius:999px;
  background:#16a34a;
  color:#fff;
  font-size:12px;
  font-weight:800;
  white-space:nowrap;
}

.tag-update {
  display:inline-block;
  padding:3px 9px;
  border-radius:999px;
  background:#0284c7;
  color:#fff;
  font-size:12px;
  font-weight:800;
  white-space:nowrap;
}

@media (max-width: 640px) {
  header {
    font-size:17px;
    padding:14px 96px;
  }
  .header-btn {
    padding:6px 10px;
    font-size:12px;
  }
  .info-btn {
    left:10px;
  }
  .notif-btn {
    right:10px;
  }
  .item {
    flex-direction:column;
  }
  .item-buttons {
    width:100%;
    flex-direction:row;
    flex-wrap:wrap;
  }
  .item-buttons select,
  .item-buttons button {
    flex:1;
    min-width:80px;
  }
  .item-title {
    font-size:20px;
  }
}
</style>
</head>
<body>

<header>
  <button class="header-btn info-btn" onclick="openInfoModal()">
    <span>お知らせ</span>
  </button>
  <span>tetsudo-site4</span>
  <span class="header-sub">RAILWAY URL &amp; ARCHIVE BOARD</span>
  <button class="notif-btn header-btn" onclick="openNotifModal()">
    <span>通知</span>
    <span id="notifBadge" class="notif-badge" style="display:none;">0</span>
  </button>
</header>

<div class="nav">
  <button id="nav-all" class="active" onclick="setCategory('all')">すべて</button>
  <button id="nav-keio" onclick="setCategory('京王')">京王</button>
  <button id="nav-jr" onclick="setCategory('JR')">JR</button>
  <button id="nav-ote" onclick="setCategory('大手私鉄')">大手私鉄</button>
  <button id="nav-chika" onclick="setCategory('地下鉄')">地下鉄</button>
  <button id="nav-etc" onclick="setCategory('その他')">その他</button>
  <button id="nav-material" onclick="setCategory('材料')">材料</button>
  <button id="nav-data" onclick="setCategory('資料')">資料</button>
  <button id="nav-fav" onclick="setCategory('よく使う')">よく使う</button>
  <button id="nav-settings" onclick="showSection('settings')">設定</button>
</div>

<section id="section-urls" class="section active">
  <input id="searchInput" placeholder="タイトル検索"
         oninput="searchTitle()">

  <div id="urlList"></div>
</section>

<section id="section-settings" class="section">
  <div class="card">
    <h3>サイト案内</h3>
    <button class="primary" onclick="openWelcomeModal()">最初の説明を表示</button>
  </div>

  <div class="card">
    <h3>クラウド同期</h3>
    <button class="primary" onclick="cloudSave()">クラウド保存</button>
    <button class="gray" onclick="cloudLoad()">クラウド受信</button>
  </div>

  <div class="card">
    <h3>URL・お知らせ追加／公開設定（パスワード必要）</h3>
    <input id="passInput" type="password" placeholder="パスワードを入力">
    <button class="primary" onclick="checkPass()">認証</button>
    <button id="openAddBtn" class="gray" style="display:none;" onclick="openAddModal()">新規追加画面を開く</button>
    <div id="passAuthStatus" style="margin-top:8px; font-size:14px;"></div>
  </div>

  <div class="card">
    <h3>テーマ切り替え</h3>
    <button class="primary" onclick="toggleTheme()">ライト / ダーク切り替え</button>
  </div>
</section>

<!-- お知らせポップアップ -->
<div id="infoModalBg" class="modal-bg">
  <div class="modal notif-modal">
    <h3>お知らせ</h3>
    <div id="infoListBody"></div>
    <div class="modal-buttons">
      <button class="primary" onclick="closeInfoModal()">閉じる</button>
    </div>
  </div>
</div>

<!-- 最初の説明ポップアップ -->
<div id="welcomeModalBg" class="modal-bg" style="display:flex;">
  <div class="modal welcome-modal">
    <h3>tetsudo-site4 へようこそ</h3>
    <div class="welcome-body">
      <p class="welcome-lead">鉄道関連のURLや資料をカテゴリ・タイトル検索で素早く探せるサイトです。</p>

      <ul class="welcome-list">
        <li>上部ボタンでカテゴリ切り替えや検索ができます。</li>
        <li>カードをクリックするとリンクが開きます。</li>
        <li>少しづつ追加、更新していきます。</li>
        <li>
          こちらをタップすると別画面のこのサイトが開きます。右上の設定ボタンを押し、ホーム画面に追加を押し「インストール」を押すとこのアプリをダウンロードできます。<br>
          <a class="welcome-link" href="https://appbuild.diy/preview/4b058ddc-adff-4c50-87f3-955711f09d4c" target="_blank" rel="noopener noreferrer">https://appbuild.diy/preview/4b058ddc-adff-4c50-87f3-955711f09d4c</a>
        </li>
      </ul>

      <div class="welcome-caution">
        <div class="welcome-caution-title">注意事項</div>
        <ul class="welcome-caution-list">
          <li>無題転載は禁止です。</li>
          <li>詳細内容以外のことも録音されている場合があります。</li>
          <li>一部変な音が入ってる可能性があります。</li>
        </ul>
      </div>
    </div>
    <div class="modal-buttons">
      <button class="primary" onclick="closeWelcomeModal()">はじめる</button>
    </div>
  </div>
</div>

<!-- 通知ポップアップ -->
<div id="notifModalBg" class="modal-bg">
  <div class="modal notif-modal">
    <h3>直近1週間の追加・更新履歴</h3>
    <div class="notif-table-wrap">
      <table class="notif-table">
        <thead>
          <tr>
            <th>カテゴリ</th>
            <th>タイトル</th>
            <th>詳細</th>
            <th>追加・更新</th>
          </tr>
        </thead>
        <tbody id="notifListBody"></tbody>
      </table>
    </div>
    <div class="modal-buttons">
      <button id="clearNotifBtn" class="danger" style="display:none;" onclick="clearLogs()">履歴を削除</button>
      <button class="primary" onclick="closeNotifModal()">閉じる</button>
    </div>
  </div>
</div>

<!-- 新規追加・編集モーダル（URL／お知らせ） -->
<div id="modalBg" class="modal-bg">
  <div class="modal">
    <h3 id="modalTitle">新規追加</h3>

    <label class="field-label" for="formEntryType">追加する項目</label>
    <select id="formEntryType" onchange="toggleFormFieldsByType()">
      <option value="url">URL</option>
      <option value="announcement">お知らせ</option>
    </select>

    <input id="formTitle" placeholder="タイトル">
    <input id="formUrl" placeholder="URL（お知らせの場合は任意）">
    <textarea id="formDetail" placeholder="詳細"></textarea>

    <div id="categoryFieldWrap">
      <label class="field-label" for="formCategory">カテゴリ</label>
      <select id="formCategory">
        <option value="京王">京王</option>
        <option value="JR">JR</option>
        <option value="大手私鉄">大手私鉄</option>
        <option value="地下鉄">地下鉄</option>
        <option value="その他">その他</option>
        <option value="材料">材料</option>
        <option value="資料">資料</option>
        <option value="よく使う">よく使う</option>
      </select>
    </div>

    <label class="field-label" for="formVisibility">公開設定</label>
    <select id="formVisibility">
      <option value="公開">公開</option>
      <option value="非公開">非公開</option>
    </select>

    <div class="modal-buttons">
      <button class="gray" onclick="closeModal()">閉じる</button>
      <button id="modalSubmitBtn" class="primary" onclick="submitModal()">追加する</button>
    </div>
  </div>
</div>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/12.14.0/firebase-app.js";
import { getDatabase, ref, set, onValue, get } from "https://www.gstatic.com/firebasejs/12.14.0/firebase-database.js";
import { getAuth, signInAnonymously } from "https://www.gstatic.com/firebasejs/12.14.0/firebase-auth.js";

/* Firebase設定 */
const firebaseConfig = {
  apiKey:"d47572a1cd7e50746a614ef286b5375c",
  authDomain:"tetsudo-site6.firebaseapp.com",
  databaseURL:"https://tetsudo-site6-default-rtdb.firebaseio.com",
  projectId:"tetsudo-site6",
  storageBucket:"tetsudo-site6.firebasestorage.app",
  messagingSenderId:"563943849207",
  appId:"1:563943849207:web:1c813365201cb431d6e7f2"
};

const app = initializeApp(firebaseConfig);
const db = getDatabase();
const auth = getAuth();

/* 1週間（7日）のミリ秒 */
const ONE_WEEK_MS = 7 * 24 * 60 * 60 * 1000;

/* 公開設定の正規化（公開 / 非公開 のみ） */
function normalizeVisibility(vis){
  return vis === "非公開" ? "非公開" : "公開";
}

/* 最初の説明ポップアップ */
window.openWelcomeModal = function(){
  document.getElementById("welcomeModalBg").style.display = "flex";
};

window.closeWelcomeModal = function(){
  document.getElementById("welcomeModalBg").style.display = "none";
};

/* 1週間以内の履歴に絞る（1週間経過したものは削除） */
function pruneExpiredLogs(logs){
  const now = Date.now();
  return (Array.isArray(logs) ? logs : []).filter(log => {
    const ts = Number(log && log.id ? log.id : 0);
    return ts > 0 && (now - ts) <= ONE_WEEK_MS;
  });
}

/* データの正規化（登録日時を保持） */
function normalizeUrls(rawList){
  return (Array.isArray(rawList) ? rawList : []).map((item, idx) => ({
    ...item,
    visibility: normalizeVisibility(item.visibility),
    createdAt: Number(item.createdAt || item.id || (idx + 1))
  }));
}

function normalizeAnnouncements(rawList){
  return (Array.isArray(rawList) ? rawList : []).map((item, idx) => ({
    ...item,
    title: String(item.title || ""),
    url: String(item.url || ""),
    detail: String(item.detail || ""),
    visibility: normalizeVisibility(item.visibility),
    createdAt: Number(item.createdAt || item.id || (idx + 1))
  }));
}

/* ローカルデータ */
let urls = normalizeUrls(JSON.parse(localStorage.getItem("urls") || "[]"));
let announcements = normalizeAnnouncements(JSON.parse(localStorage.getItem("announcements") || "[]"));
let updateLogs = pruneExpiredLogs(JSON.parse(localStorage.getItem("updateLogs") || "[]"));
localStorage.setItem("updateLogs", JSON.stringify(updateLogs));
let lastSeenLogId = Number(localStorage.getItem("lastSeenLogId") || "0");

let currentCategory = "all";
let editTarget = null; // { type: "url" | "announcement", index: number } | null
let isAuthed = false;
let searchKeyword = "";

/* 全角英数を半角に、カタカナをひらがなに変換 */
function normalizeKanaAndWidth(str){
  return String(str || "")
    .replace(/[！-～]/g, ch => String.fromCharCode(ch.charCodeAt(0) - 0xfee0))
    .replace(/ /g, " ")
    .replace(/[ァ-ヶ]/g, ch => String.fromCharCode(ch.charCodeAt(0) - 0x60))
    .replace(/ヴ/g, "う゛");
}

/* 50音並び替え用の読み辞書（長い語句を先に一致させる） */
const READING_DICT = [
  ["上野東京ライン", "うえのとうきょうらいん"],
  ["湘南新宿ライン", "しょうなんしんじゅくらいん"],
  ["京浜東北線", "けいひんとうほくせん"],
  ["宇都宮線", "うつのみやせん"],
  ["高崎線", "たかさきせん"],
  ["埼京線", "さいきょうせん"],
  ["横浜線", "よこはません"],
  ["京葉線", "けいようせん"],
  ["上越線", "じょうえつせん"],
  ["中央本線", "ちゅうおうほんせん"],
  ["山手線", "やまのてせん"],
  ["相鉄", "そうてつ"],
  ["各駅停車", "かくえきていしゃ"],
  ["特別快速", "とくべつかいそく"],
  ["快速", "かいそく"],
  ["普通", "ふつう"],
  ["行き", "ゆき"],
  ["発車", "はっしゃ"],
  ["到着", "とうちゃく"],
  ["内回り", "うちまわり"],
  ["外回り", "そとまわり"],
  ["新宿", "しんじゅく"],
  ["品川", "しながわ"],
  ["上野", "うえの"],
  ["東京", "とうきょう"],
  ["大宮", "おおみや"],
  ["赤羽", "あかばね"],
  ["桜木町", "さくらぎちょう"],
  ["橋本", "はしもと"],
  ["東神奈川", "ひがしかながわ"],
  ["八王子", "はちおうじ"],
  ["籠原", "かごはら"],
  ["尾久", "おく"],
  ["新木場", "しんきば"],
  ["大崎", "おおさき"],
  ["小田原", "おだわら"],
  ["宇都宮", "うつのみや"],
  ["水上", "みなかみ"],
  ["松本", "まつもと"],
  ["高尾", "たかお"],
  ["調布", "ちょうふ"],
  ["十日町", "とおかまち"],
  ["直江津", "なおえつ"],
  ["京王", "けいおう"],
  ["地下鉄", "ちかてつ"],
  ["大手私鉄", "おおてしてつ"],
  ["その他", "そのた"],
  ["材料", "ざいりょう"],
  ["資料", "しりょう"],
  ["よく使う", "よくつかう"],
  ["系", "けい"],
  ["線", "せん"],
  ["駅", "えき"],
  ["番線", "ばんせん"],
  ["号", "ごう"],
  ["車", "しゃ"],
  ["両", "りょう"]
].sort((a, b) => b[0].length - a[0].length);

/* 文字列をひらがな読みに変換 */
function toHiraganaReading(str){
  let text = normalizeKanaAndWidth(str);
  for(const [word, kana] of READING_DICT){
    text = text.split(word).join(kana);
  }
  return text.trim();
}

/* 50音基準文字（濁点・半濁点・小書きを基本ひらがなへ正規化） */
function toGojuonBaseChar(ch){
  const map = {
    "ぁ":"あ", "あ":"あ",
    "ぃ":"い", "い":"い",
    "ぅ":"う", "う":"う", "ゔ":"う",
    "ぇ":"え", "え":"え",
    "ぉ":"お", "お":"お",
    "か":"か", "が":"か", "ゕ":"か",
    "き":"き", "ぎ":"き",
    "く":"く", "ぐ":"く",
    "け":"け", "げ":"け", "ゖ":"け",
    "こ":"こ", "ご":"こ",
    "さ":"さ", "ざ":"さ",
    "し":"し", "じ":"し",
    "す":"す", "ず":"す",
    "せ":"せ", "ぜ":"せ",
    "そ":"そ", "ぞ":"そ",
    "た":"た", "だ":"た",
    "ち":"ち", "ぢ":"ち",
    "っ":"つ", "つ":"つ", "づ":"つ",
    "て":"て", "で":"て",
    "と":"と", "ど":"と",
    "な":"な", "に":"に", "ぬ":"ぬ", "ね":"ね", "の":"の",
    "は":"は", "ば":"は", "ぱ":"は",
    "ひ":"ひ", "び":"ひ", "ぴ":"ひ",
    "ふ":"ふ", "ぶ":"ふ", "ぷ":"ふ",
    "へ":"へ", "べ":"へ", "ぺ":"へ",
    "ほ":"ほ", "ぼ":"ほ", "ぽ":"ほ",
    "ま":"ま", "み":"ま", "む":"み", "め":"め", "も":"も",
    "ゃ":"や", "や":"や",
    "ゅ":"ゆ", "ゆ":"ゆ",
    "ょ":"よ", "よ":"よ",
    "ら":"ら", "り":"り", "る":"る", "れ":"れ", "ろ":"ろ",
    "ゎ":"わ", "わ":"わ", "ゐ":"わ", "ゑ":"わ", "を":"わ",
    "ん":"ん"
  };
  return map[ch] || ch;
}

/* ひらがな文字列の頭文字（50音順比較用） */
function getInitialGojuonKey(str){
  const reading = toHiraganaReading(str);
  for(const ch of reading){
    if(/[ぁ-ゖ]/.test(ch)){
      return toGojuonBaseChar(ch);
    }
  }
  return reading;
}

/* 先頭文字の種別ランク：0=数字, 1=英語, 2=ひらがな・その他 */
function getFirstCharRank(str){
  const trimmed = normalizeKanaAndWidth(str).trim();
  if(!trimmed) return 3;
  const first = trimmed[0];
  if(/[0-9]/.test(first)) return 0;
  if(/[A-Za-z]/.test(first)) return 1;
  return 2;
}

/* タイトル比較（数字 → 英語 → 漢字の読みをひらがなにしたときの頭文字の50音順） */
function compareTitle(a, b){
  const titleA = String(a || "");
  const titleB = String(b || "");
  const rankA = getFirstCharRank(titleA);
  const rankB = getFirstCharRank(titleB);

  if(rankA !== rankB) return rankA - rankB;

  if(rankA === 0){
    const numA = parseInt(normalizeKanaAndWidth(titleA).match(/^\d+/)?.[0] || "0", 10);
    const numB = parseInt(normalizeKanaAndWidth(titleB).match(/^\d+/)?.[0] || "0", 10);
    if(numA !== numB) return numA - numB;
  }

  if(rankA === 2){
    const initA = getInitialGojuonKey(titleA);
    const initB = getInitialGojuonKey(titleB);
    const initCmp = initA.localeCompare(initB, "ja", { sensitivity: "base" });
    if(initCmp !== 0) return initCmp;
  }

  const readA = toHiraganaReading(titleA);
  const readB = toHiraganaReading(titleB);
  const cmp = readA.localeCompare(readB, "ja", {
    numeric: true,
    sensitivity: "base"
  });
  if(cmp !== 0) return cmp;
  return titleA.localeCompare(titleB, "ja", { numeric: true });
}

/* 詳細比較（50音順） */
function compareDetailGojuon(a, b){
  const detailA = String(a || "");
  const detailB = String(b || "");
  const readA = toHiraganaReading(detailA);
  const readB = toHiraganaReading(detailB);

  const cmp = readA.localeCompare(readB, "ja", {
    numeric: true,
    sensitivity: "base"
  });
  if(cmp !== 0) return cmp;
  return detailA.localeCompare(detailB, "ja", { numeric: true });
}

/* HTMLエスケープ */
function escapeHtml(str){
  return String(str || "")
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#039;")
    .replace(/\n/g, "<br>");
}

/* 公開状態ごとの表示可否（公開 / 非公開） */
function canViewVisibility(vis){
  return normalizeVisibility(vis) === "公開" || isAuthed;
}

/* お知らせ一覧描画 */
function renderAnnouncements(){
  const container = document.getElementById("infoListBody");
  const visibleItems = announcements
    .map((item, index) => ({ item: { ...item, visibility: normalizeVisibility(item.visibility) }, index }))
    .filter(obj => canViewVisibility(obj.item.visibility))
    .sort((a, b) => (b.item.createdAt || 0) - (a.item.createdAt || 0));

  if(visibleItems.length === 0){
    container.innerHTML = `<p style="text-align:center; opacity:0.7; margin:18px 0;">現在表示できるお知らせはありません</p>`;
    return;
  }

  container.innerHTML = visibleItems.map(({ item, index: realIndex }) => {
    const badgeHtml = isAuthed || item.visibility !== "公開"
      ? `<span class="visibility-badge">${item.visibility}</span>`
      : "";

    let buttonsHtml = "";
    if(isAuthed){
      buttonsHtml = `
        <select aria-label="お知らせ公開設定" onchange="changeAnnouncementVisibility(${realIndex}, this.value)">
          <option value="公開" ${item.visibility === "公開" ? "selected" : ""}>公開</option>
          <option value="非公開" ${item.visibility === "非公開" ? "selected" : ""}>非公開</option>
        </select>
        <button class="gray" onclick="openEditAnnouncementModal(${realIndex})">編集</button>
        <button class="danger" onclick="removeAnnouncement(${realIndex})">削除</button>
      `;
    }

    const hasUrl = Boolean(item.url && item.url.trim());
    const linkHtml = hasUrl
      ? `<div style="margin-top:10px;"><a class="welcome-link" href="${escapeHtml(item.url.trim())}" target="_blank" rel="noopener noreferrer" onclick="event.stopPropagation();">${escapeHtml(item.url.trim())}</a></div>`
      : "";

    return `
      <div class="item no-link" style="border-left-color:#38bdf8; margin-bottom:12px;">
        <div class="item-inner" style="width:100%;">
          <div class="item-title">${escapeHtml(item.title)}${badgeHtml}</div>
          <div class="item-detail">${escapeHtml(item.detail)}</div>
          ${linkHtml}
        </div>
        <div class="item-buttons">${buttonsHtml}</div>
      </div>
    `;
  }).join("");
}

window.openInfoModal = function(){
  renderAnnouncements();
  document.getElementById("infoModalBg").style.display = "flex";
};

window.closeInfoModal = function(){
  document.getElementById("infoModalBg").style.display = "none";
};

window.changeAnnouncementVisibility = function(index, visibility){
  if(!isAuthed) return;
  announcements[index].visibility = normalizeVisibility(visibility);
  localStorage.setItem("announcements", JSON.stringify(announcements));
  renderAnnouncements();
};

window.openEditAnnouncementModal = function(index){
  if(!isAuthed) return;
  editTarget = { type: "announcement", index };
  const item = announcements[index];

  document.getElementById("modalTitle").textContent = "お知らせを編集";
  document.getElementById("modalSubmitBtn").textContent = "上書き保存";
  document.getElementById("formEntryType").value = "announcement";
  document.getElementById("formEntryType").disabled = true;
  document.getElementById("formTitle").value = item.title || "";
  document.getElementById("formUrl").value = item.url || "";
  document.getElementById("formDetail").value = item.detail || "";
  document.getElementById("formVisibility").value = normalizeVisibility(item.visibility);

  toggleFormFieldsByType();
  document.getElementById("modalBg").style.display = "flex";
};

window.removeAnnouncement = function(index){
  if(!isAuthed) return;
  if(!confirm("このお知らせを削除しますか？")) return;
  announcements.splice(index, 1);
  localStorage.setItem("announcements", JSON.stringify(announcements));
  renderAnnouncements();
};

/* 通知バッジ更新 */
function updateNotifBadge(){
  updateLogs = pruneExpiredLogs(updateLogs);
  localStorage.setItem("updateLogs", JSON.stringify(updateLogs));

  const badge = document.getElementById("notifBadge");
  const visibleLogs = updateLogs.filter(log => canViewVisibility(log.visibility));
  const unreadCount = visibleLogs.filter(log => (log.id || 0) > lastSeenLogId).length;

  if(unreadCount > 0){
    badge.style.display = "inline-block";
    badge.textContent = unreadCount > 99 ? "99+" : String(unreadCount);
  } else {
    badge.style.display = "none";
  }
}

/* 通知一覧描画 */
function renderNotifications(){
  updateLogs = pruneExpiredLogs(updateLogs);
  localStorage.setItem("updateLogs", JSON.stringify(updateLogs));

  const tbody = document.getElementById("notifListBody");
  const clearBtn = document.getElementById("clearNotifBtn");
  clearBtn.style.display = isAuthed ? "inline-block" : "none";

  const visibleLogs = updateLogs.filter(log => canViewVisibility(log.visibility));
  if(visibleLogs.length === 0){
    tbody.innerHTML = `<tr><td colspan="4" style="text-align:center; opacity:0.7;">直近1週間の追加・更新はありません</td></tr>`;
    return;
  }

  tbody.innerHTML = visibleLogs.map(log => {
    const detailText = log.action === "更新"
      ? (log.newDetail || log.detail || "（なし）")
      : (log.detail || "（なし）");

    const actionBadge = log.action === "更新"
      ? `<span class="tag-update">更新</span>`
      : `<span class="tag-add">追加</span>`;

    return `
      <tr>
        <td style="white-space:nowrap;">・${escapeHtml(log.category)}</td>
        <td>${escapeHtml(log.title)}</td>
        <td>${escapeHtml(detailText)}</td>
        <td>${actionBadge}</td>
      </tr>
    `;
  }).join("");
}

/* 通知モーダル開閉 */
window.openNotifModal = function(){
  renderNotifications();
  document.getElementById("notifModalBg").style.display = "flex";
  updateNotifBadge();
};

window.closeNotifModal = function(){
  document.getElementById("notifModalBg").style.display = "none";
};

window.clearLogs = function(){
  if(!isAuthed) return;
  if(!confirm("通知履歴をすべて削除しますか？")) return;
  updateLogs = [];
  localStorage.setItem("updateLogs", JSON.stringify(updateLogs));
  renderNotifications();
  updateNotifBadge();
};

/* 履歴追加ヘルパー */
function pushLog(entry){
  updateLogs = pruneExpiredLogs(updateLogs);
  updateLogs.unshift({
    id: Date.now(),
    ...entry
  });
  if(updateLogs.length > 50){
    updateLogs = updateLogs.slice(0, 50);
  }
  localStorage.setItem("updateLogs", JSON.stringify(updateLogs));
  updateNotifBadge();
}

/* タイトル検索 */
window.searchTitle = function(){
  searchKeyword = document.getElementById("searchInput").value.trim();
  render();
};

/* ナビID変換 */
function navIdForCategory(cat){
  return {
    "all":"nav-all",
    "京王":"nav-keio",
    "JR":"nav-jr",
    "大手私鉄":"nav-ote",
    "地下鉄":"nav-chika",
    "その他":"nav-etc",
    "材料":"nav-material",
    "資料":"nav-data",
    "よく使う":"nav-fav"
  }[cat] || "nav-all";
}

/* 画面切り替え */
window.showSection = function(name){
  document.querySelectorAll(".section").forEach(s=>s.classList.remove("active"));
  document.querySelectorAll(".nav button").forEach(b=>b.classList.remove("active"));

  if(name==="settings"){
    document.getElementById("section-settings").classList.add("active");
    document.getElementById("nav-settings").classList.add("active");
  }else{
    document.getElementById("section-urls").classList.add("active");
    document.getElementById(navIdForCategory(currentCategory)).classList.add("active");
  }
};

/* カテゴリ切り替え */
window.setCategory = function(cat){
  currentCategory = cat;
  showSection("urls");
  render();
};

/* カード色 */
function categoryBorderColor(cat){
  return {
    "京王":"var(--color-keio)",
    "JR":"var(--color-jr)",
    "大手私鉄":"var(--color-ote)",
    "地下鉄":"var(--color-chika)",
    "その他":"var(--color-etc)",
    "材料":"var(--color-material)",
    "資料":"var(--color-data)",
    "よく使う":"var(--color-fav)"
  }[cat] || "#64748b";
}

/* URL描画 */
function render(){
  const list = document.getElementById("urlList");
  list.innerHTML = "";

  let indexed = urls.map((item, index) => ({
    item: {
      ...item,
      visibility: normalizeVisibility(item.visibility),
      createdAt: Number(item.createdAt || item.id || (index + 1))
    },
    index
  }));

  /* 公開設定フィルタ */
  indexed = indexed.filter(obj => canViewVisibility(obj.item.visibility));

  /* カテゴリ絞り込み */
  if(currentCategory !== "all"){
    indexed = indexed.filter(obj => obj.item.category === currentCategory);
  } else {
    const excludedCategories = ["資料", "よく使う", "材料"];
    indexed = indexed.filter(obj => !excludedCategories.includes(obj.item.category));
  }

  /* タイトル検索 */
  if(searchKeyword !== ""){
    indexed = indexed.filter(obj => obj.item.title.includes(searchKeyword));
  }

  /* ソート：タイトル(数字→英語→ひらがな頭文字50音順) → 同じタイトルなら詳細(50音順) → タイトル・詳細とも同じなら登録日順 */
  indexed.sort((a, b) => {
    const titleCmp = compareTitle(a.item.title, b.item.title);
    if(titleCmp !== 0) return titleCmp;

    const detailA = a.item.detail || "";
    const detailB = b.item.detail || "";
    const detailCmp = compareDetailGojuon(detailA, detailB);
    if(detailCmp !== 0) return detailCmp;

    if(a.item.createdAt !== b.item.createdAt){
      return a.item.createdAt - b.item.createdAt;
    }

    return a.index - b.index;
  });

  indexed.forEach(({ item, index: realIndex })=>{
    const div = document.createElement("div");
    div.className="item";
    div.style.borderLeftColor = categoryBorderColor(item.category);

    div.addEventListener("click", (e) => {
      if (e.target.tagName.toLowerCase() === "button" || e.target.tagName.toLowerCase() === "select") return;
      window.open(item.url, "_blank");
    });

    let buttonsHtml = "";
    if(isAuthed){
      buttonsHtml = `
        <select aria-label="公開設定" onchange="changeVisibility(${realIndex}, this.value)">
          <option value="公開" ${item.visibility === "公開" ? "selected" : ""}>公開</option>
          <option value="非公開" ${item.visibility === "非公開" ? "selected" : ""}>非公開</option>
        </select>
        <button class="gray" onclick="openEditModal(${realIndex})">編集</button>
        <button class="danger" onclick="removeUrl(${realIndex})">削除</button>
      `;
    }

    const badgeHtml = isAuthed || item.visibility !== "公開"
      ? `<span class="visibility-badge">${item.visibility}</span>`
      : "";

    div.innerHTML = `
      <div class="item-inner" style="width:100%;">
        <div class="item-title">${item.title}${badgeHtml}</div>

        <div class="item-detail">
          ${(item.detail || "").replace(/\n/g, "<br>")}
        </div>

        <div class="item-category">カテゴリ: ${item.category}</div>
      </div>

      <div class="item-buttons">${buttonsHtml}</div>
    `;
    list.appendChild(div);
  });
}

/* カードごとの公開設定変更 */
window.changeVisibility = function(index, visibility){
  if(!isAuthed) return;
  urls[index].visibility = normalizeVisibility(visibility);
  localStorage.setItem("urls", JSON.stringify(urls));
  updateNotifBadge();
  render();
};

/* パスワード認証 */
window.checkPass = function(){
  if(document.getElementById("passInput").value==="0829"){
    isAuthed = true;
    document.getElementById("openAddBtn").style.display="inline-block";
    document.getElementById("passAuthStatus").textContent="認証済み：URL・お知らせの公開設定・追加・編集・削除が可能です";
    alert("認証成功");
    updateNotifBadge();
    render();
    renderAnnouncements();
  }else{
    alert("違います");
  }
};

window.toggleFormFieldsByType = function(){
  const type = document.getElementById("formEntryType").value;
  const catWrap = document.getElementById("categoryFieldWrap");
  const urlInput = document.getElementById("formUrl");
  if(type === "announcement"){
    catWrap.style.display = "none";
    urlInput.placeholder = "リンクURL（任意）";
  }else{
    catWrap.style.display = "block";
    urlInput.placeholder = "URL";
  }
};

/* モーダル（追加） */
window.openAddModal = function(){
  if(!isAuthed){
    alert("パスワード認証が必要です");
    return;
  }
  editTarget = null;

  document.getElementById("modalTitle").textContent="新規追加";
  document.getElementById("modalSubmitBtn").textContent = "追加する";

  document.getElementById("formEntryType").disabled = false;
  document.getElementById("formEntryType").value = "url";
  document.getElementById("formTitle").value="";
  document.getElementById("formUrl").value="";
  document.getElementById("formDetail").value="";
  document.getElementById("formCategory").value="京王";
  document.getElementById("formVisibility").value="公開";

  toggleFormFieldsByType();
  document.getElementById("modalBg").style.display="flex";
};

/* モーダル（URL編集） */
window.openEditModal = function(i){
  if(!isAuthed) return;
  editTarget = { type: "url", index: i };
  const item=urls[i];

  document.getElementById("modalTitle").textContent="編集";
  document.getElementById("modalSubmitBtn").textContent = "上書き保存";

  document.getElementById("formEntryType").disabled = true;
  document.getElementById("formEntryType").value = "url";
  document.getElementById("formTitle").value=item.title;
  document.getElementById("formUrl").value=item.url;
  document.getElementById("formDetail").value=item.detail;
  document.getElementById("formCategory").value=item.category;
  document.getElementById("formVisibility").value=normalizeVisibility(item.visibility);

  toggleFormFieldsByType();
  document.getElementById("modalBg").style.display="flex";
};

/* モーダル閉じる */
window.closeModal = function(){
  document.getElementById("modalBg").style.display="none";
};

/* モーダル送信 */
window.submitModal = function(){
  if(!isAuthed) return;
  const entryType = document.getElementById("formEntryType").value;
  const title=document.getElementById("formTitle").value.trim();
  const url=document.getElementById("formUrl").value.trim();
  const detail=document.getElementById("formDetail").value.trim();
  const category=document.getElementById("formCategory").value;
  const visibility=normalizeVisibility(document.getElementById("formVisibility").value);

  if(entryType === "announcement"){
    if(!title){
      alert("お知らせのタイトルは必須です");
      return;
    }
    if(editTarget && editTarget.type === "announcement"){
      const prev = announcements[editTarget.index];
      const createdAt = Number(prev.createdAt || prev.id || Date.now());
      announcements[editTarget.index] = { title, url, detail, visibility, createdAt };
      pushLog({
        action: "更新",
        category: "お知らせ",
        title,
        newDetail: detail,
        visibility
      });
    }else{
      announcements.push({
        title,
        url,
        detail,
        visibility,
        createdAt: Date.now()
      });
      pushLog({
        action: "追加",
        category: "お知らせ",
        title,
        detail,
        visibility
      });
    }
    localStorage.setItem("announcements", JSON.stringify(announcements));
    renderAnnouncements();
    closeModal();
    return;
  }

  if(!title || !url){
    alert("タイトルとURLは必須です");
    return;
  }

  if(editTarget && editTarget.type === "url"){
    const prev = urls[editTarget.index];
    const createdAt = Number(prev.createdAt || prev.id || Date.now());
    urls[editTarget.index] = { title, url, detail, category, visibility, createdAt };
    pushLog({
      action: "更新",
      category,
      title,
      newDetail: detail,
      visibility
    });
  }else{
    const createdAt = Date.now();
    urls.push({ title, url, detail, category, visibility, createdAt });
    pushLog({
      action: "追加",
      category,
      title,
      detail,
      visibility
    });
  }

  localStorage.setItem("urls",JSON.stringify(urls));
  render();
  closeModal();
};

/* 削除 */
window.removeUrl = function(i){
  if(!isAuthed) return;
  if(!confirm("削除しますか？")) return;

  urls.splice(i,1);
  localStorage.setItem("urls",JSON.stringify(urls));
  render();
};

/* クラウド保存（手動のみ） */
window.cloudSave = async function(){
  updateLogs = pruneExpiredLogs(updateLogs);
  await set(ref(db,"urlData"), urls);
  await set(ref(db,"announcements"), announcements);
  await set(ref(db,"updateLogs"), updateLogs);
  alert("クラウドに保存しました");
};

/* クラウド受信（手動） */
window.cloudLoad = async function(){
  const snapshot = await get(ref(db,"urlData"));
  urls = normalizeUrls(snapshot.val() || []);
  localStorage.setItem("urls", JSON.stringify(urls));

  const annSnap = await get(ref(db,"announcements"));
  announcements = normalizeAnnouncements(annSnap.val() || []);
  localStorage.setItem("announcements", JSON.stringify(announcements));

  const logSnap = await get(ref(db,"updateLogs"));
  updateLogs = pruneExpiredLogs(logSnap.val() || []);
  localStorage.setItem("updateLogs", JSON.stringify(updateLogs));

  updateNotifBadge();
  render();
  renderAnnouncements();
  alert("クラウドから受信しました");
};

/* 自動同期 */
onValue(ref(db,"urlData"), snap=>{
  urls = normalizeUrls(snap.val() || []);
  localStorage.setItem("urls", JSON.stringify(urls));
  render();
});

onValue(ref(db,"announcements"), snap=>{
  announcements = normalizeAnnouncements(snap.val() || []);
  localStorage.setItem("announcements", JSON.stringify(announcements));
  if(document.getElementById("infoModalBg").style.display === "flex"){
    renderAnnouncements();
  }
});

onValue(ref(db,"updateLogs"), snap=>{
  updateLogs = pruneExpiredLogs(snap.val() || []);
  localStorage.setItem("updateLogs", JSON.stringify(updateLogs));
  updateNotifBadge();
  if(document.getElementById("notifModalBg").style.display === "flex"){
    renderNotifications();
  }
});

/* テーマ切り替え */
window.toggleTheme = function(){
  document.body.classList.toggle("light");
  localStorage.setItem("theme",document.body.classList.contains("light")?"light":"dark");
};

if(localStorage.getItem("theme")==="light"){
  document.body.classList.add("light");
}

/* 初期化 */
updateNotifBadge();
signInAnonymously(auth).then(()=>cloudLoad());
render();
renderAnnouncements();
</script>

</body>
</html>
