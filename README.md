<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>tetsudo-site4</title>
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, minimum-scale=1, user-scalable=no">

<style>
:root {
  --color-keio:#8e44ad;
  --color-jr:#27ae60;
  --color-ote:#e74c3c;
  --color-chika:#2980b9;
  --color-etc:#7f8c8d;
  --color-material:#e67e22;
  --color-data:#f1c40f;
  --color-fav:#ff8800;
}

body {
  margin:0;
  background:#0f0f0f;
  color:#eee;
  font-family:system-ui;
  overflow-x:hidden;
}

body.light {
  background:#f5f5f5;
  color:#222;
}
body.light .card,
body.light .item,
body.light .modal {
  background:#fff;
  color:#222;
}
body.light .nav {
  background:#e0e0e0;
}
body.light .nav button {
  background:#ccc;
  color:#222;
}
body.light .nav button.active {
  background:#0099ff;
  color:#fff;
}
body.light .modal input,
body.light .modal textarea,
body.light .modal select,
body.light .card input,
body.light .card select {
  background:#ececec;
  color:#222;
}
body.light .notif-table th,
body.light .notif-table td {
  border-bottom:1px solid #ddd;
}

header {
  position:relative;
  background:#0066cc;
  padding:14px 16px;
  text-align:center;
  font-size:20px;
  font-weight:bold;
  color:#fff;
}

.notif-btn {
  position:absolute;
  right:14px;
  top:50%;
  transform:translateY(-50%);
  background:#004c99;
  color:#fff;
  border:1px solid rgba(255,255,255,0.35);
  border-radius:8px;
  padding:6px 12px;
  font-size:14px;
  font-weight:bold;
  display:flex;
  align-items:center;
  gap:6px;
}

.notif-badge {
  background:#ff4444;
  color:#fff;
  font-size:11px;
  font-weight:bold;
  padding:1px 6px;
  border-radius:999px;
}

.nav {
  display:flex;
  gap:10px;
  padding:14px;
  background:#1a1a1a;
  justify-content:center;
  flex-wrap:wrap;
}

.nav button {
  padding:10px 18px;
  border:none;
  border-radius:8px;
  cursor:pointer;
  color:#fff;
  font-size:15px;
  flex-shrink:1;
}

#nav-all { background:#555; }
#nav-keio { background:var(--color-keio); }
#nav-jr { background:var(--color-jr); }
#nav-ote { background:var(--color-ote); }
#nav-chika { background:var(--color-chika); }
#nav-etc { background:var(--color-etc); }
#nav-material { background:var(--color-material); }
#nav-data { background:var(--color-data); color:#000; }
#nav-fav { background:var(--color-fav); }
#nav-settings { background:#444; }

.nav button.active {
  outline:3px solid #fff;
}

.section { display:none; padding:16px; }
.section.active { display:block; }

.item {
  background:#1c1c1c;
  padding:18px;
  border-radius:12px;
  margin-bottom:14px;
  display:flex;
  justify-content:space-between;
  gap:12px;
  border-left:6px solid #444;
  width:100%;
  box-sizing:border-box;
  cursor:pointer;
}

.item-title {
  font-size:26px;
  font-weight:bold;
  text-align:left;
}

.item-detail {
  font-size:16px;
  margin-top:10px;
  line-height:1.6;
}

.item-category {
  font-size:14px;
  opacity:0.9;
  margin-top:8px;
}

.visibility-badge {
  display:inline-block;
  margin-left:8px;
  padding:2px 8px;
  border-radius:6px;
  font-size:12px;
  font-weight:bold;
  background:#333;
  color:#fff;
}

.item-buttons {
  display:flex;
  flex-direction:column;
  gap:6px;
  min-width:110px;
}

button {
  cursor:pointer;
}

.primary { background:#0099ff; color:#fff; border:none; padding:8px 12px; border-radius:6px; }
.gray { background:#444; color:#fff; border:none; padding:8px 12px; border-radius:6px; }
.danger { background:#c33; color:#fff; border:none; padding:8px 12px; border-radius:6px; }

.card {
  background:#1c1c1c;
  padding:16px;
  border-radius:12px;
  margin-bottom:16px;
}

.card input,
.card select {
  padding:10px;
  border-radius:8px;
  border:none;
  background:#2a2a2a;
  color:#fff;
  font-size:15px;
  margin-right:8px;
  margin-bottom:8px;
}

.modal-bg {
  position:fixed;
  inset:0;
  background:#000a;
  display:none;
  align-items:center;
  justify-content:center;
  z-index:1000;
}

.modal {
  background:#1c1c1c;
  padding:20px;
  border-radius:14px;
  width:90%;
  max-width:420px;
  box-sizing:border-box;
  max-height:85vh;
  overflow-y:auto;
}

.modal.notif-modal {
  max-width:720px;
}

.modal input,
.modal textarea,
.modal select {
  width:calc(100% - 20px);
  margin-left:10px;
  margin-right:10px;
  padding:12px;
  border-radius:8px;
  border:none;
  background:#2a2a2a;
  color:#fff;
  font-size:15px;
  margin-bottom:12px;
  box-sizing:border-box;
}

textarea {
  min-height:120px;
  resize:none;
}

.modal-buttons {
  display:flex;
  justify-content:flex-end;
  gap:10px;
}

.welcome-text {
  font-size:15px;
  line-height:1.7;
  margin:10px 0 18px;
  white-space:pre-line;
}

.notif-table-wrap {
  width:100%;
  overflow-x:auto;
  margin:12px 0 16px;
}

.notif-table {
  width:100%;
  border-collapse:collapse;
  font-size:14px;
  text-align:left;
}

.notif-table th,
.notif-table td {
  padding:10px 8px;
  border-bottom:1px solid #333;
  vertical-align:top;
}

.notif-table th {
  opacity:0.85;
  white-space:nowrap;
}

.notif-diff {
  display:flex;
  flex-direction:column;
  align-items:flex-start;
  gap:4px;
}

.notif-arrow {
  align-self:center;
  font-weight:bold;
  opacity:0.8;
}

.tag-add {
  display:inline-block;
  padding:2px 8px;
  border-radius:6px;
  background:#27ae60;
  color:#fff;
  font-size:12px;
  font-weight:bold;
  white-space:nowrap;
}

.tag-update {
  display:inline-block;
  padding:2px 8px;
  border-radius:6px;
  background:#0099ff;
  color:#fff;
  font-size:12px;
  font-weight:bold;
  white-space:nowrap;
}
</style>
</head>
<body>

<header>
  <span>tetsudo-site4</span>
  <button class="notif-btn" onclick="openNotifModal()">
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
         oninput="searchTitle()"
         style="width:100%; padding:10px; margin-bottom:12px; border-radius:8px; border:none; font-size:16px; box-sizing:border-box;">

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
    <h3>URL追加・公開設定（パスワード必要）</h3>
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

<!-- 最初の説明ポップアップ -->
<div id="welcomeModalBg" class="modal-bg" style="display:flex;">
  <div class="modal">
    <h3>tetsudo-site4 へようこそ</h3>
    <div class="welcome-text">内容は鉄道関連のURLや資料をカテゴリ・タイトル検索で素早く探せるサイトです。
   ・上部ボタンでカテゴリ切り替えや検索ができます。
   ・カードをクリックするとリンクが開きます。
   ・少しづつ追加、更新していきます。

注意事項
・無題転載は禁止です。
・詳細内容以外のことも録音されている場合があります。
・一部変な音が入ってる可能性があります。</div>
    <div class="modal-buttons">
      <button class="primary" onclick="closeWelcomeModal()">はじめる</button>
    </div>
  </div>
</div>

<!-- 通知ポップアップ -->
<div id="notifModalBg" class="modal-bg">
  <div class="modal notif-modal">
    <h3 style="margin-top:0;">直近1週間の追加・更新履歴</h3>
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

<div id="modalBg" class="modal-bg">
  <div class="modal">
    <h3 id="modalTitle">新規追加</h3>

    <input id="formTitle" placeholder="タイトル">
    <input id="formUrl" placeholder="URL">
    <textarea id="formDetail" placeholder="詳細"></textarea>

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

    <select id="formVisibility">
      <option value="公開">公開</option>
      <option value="限定公開">限定公開</option>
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

/* 最初の説明ポップアップ */
window.openWelcomeModal = function(){
  document.getElementById("welcomeModalBg").style.display = "flex";
};

window.closeWelcomeModal = function(){
  document.getElementById("welcomeModalBg").style.display = "none";
};

/* 1週間以内の履歴に絞る（期限切れは削除） */
function pruneExpiredLogs(logs){
  const now = Date.now();
  return (Array.isArray(logs) ? logs : []).filter(log => {
    const ts = Number(log && log.id ? log.id : 0);
    return ts > 0 && (now - ts) <= ONE_WEEK_MS;
  });
}

/* ローカルデータ */
let urls = JSON.parse(localStorage.getItem("urls") || "[]").map(item => ({
  ...item,
  visibility: item.visibility || "公開"
}));
let updateLogs = pruneExpiredLogs(JSON.parse(localStorage.getItem("updateLogs") || "[]"));
localStorage.setItem("updateLogs", JSON.stringify(updateLogs));
let lastSeenLogId = Number(localStorage.getItem("lastSeenLogId") || "0");

let currentCategory = "all";
let editIndex = null;
let isAuthed = false;
let searchKeyword = "";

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

/* 公開状態ごとの表示可否 */
function canViewVisibility(vis){
  const visibility = vis || "公開";
  if(visibility === "公開") return true;
  if(visibility === "限定公開" || visibility === "非公開") return isAuthed;
  return false;
}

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
    let detailHtml = "";
    if(log.action === "更新"){
      const oldD = escapeHtml(log.oldDetail || "（なし）");
      const newD = escapeHtml(log.newDetail || "（なし）");
      detailHtml = `
        <div class="notif-diff">
          <div>${oldD}</div>
          <div class="notif-arrow">↓</div>
          <div>${newD}</div>
        </div>
      `;
    } else {
      detailHtml = escapeHtml(log.detail || "（なし）");
    }

    const actionBadge = log.action === "更新"
      ? `<span class="tag-update">更新</span>`
      : `<span class="tag-add">追加</span>`;

    return `
      <tr>
        <td style="white-space:nowrap;">・${escapeHtml(log.category)}</td>
        <td>${escapeHtml(log.title)}</td>
        <td>${detailHtml}</td>
        <td>${actionBadge}</td>
      </tr>
    `;
  }).join("");
}

/* 通知モーダル開閉 */
window.openNotifModal = function(){
  renderNotifications();
  document.getElementById("notifModalBg").style.display = "flex";

  const visibleLogs = updateLogs.filter(log => canViewVisibility(log.visibility));
  if(visibleLogs.length > 0){
    const maxId = Math.max(...visibleLogs.map(l => l.id || 0));
    lastSeenLogId = Math.max(lastSeenLogId, maxId);
    localStorage.setItem("lastSeenLogId", String(lastSeenLogId));
    updateNotifBadge();
  }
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
  }[cat] || "#444";
}

/* URL描画 */
function render(){
  const list = document.getElementById("urlList");
  list.innerHTML = "";

  let indexed = urls.map((item, index) => ({
    item: { ...item, visibility: item.visibility || "公開" },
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

  /* ソート */
  indexed.sort((a, b) => {
    const titleCmp = a.item.title.localeCompare(b.item.title, "ja", { numeric: true });
    if (titleCmp !== 0) return titleCmp;

    const detailA = a.item.detail || "";
    const detailB = b.item.detail || "";
    const detailCmp = detailA.localeCompare(detailB, "ja", { numeric: true });
    if (detailCmp !== 0) return detailCmp;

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
          <option value="限定公開" ${item.visibility === "限定公開" ? "selected" : ""}>限定公開</option>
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
  urls[index].visibility = visibility;
  localStorage.setItem("urls", JSON.stringify(urls));
  updateNotifBadge();
  render();
};

/* パスワード認証 */
window.checkPass = function(){
  if(document.getElementById("passInput").value==="0829"){
    isAuthed = true;
    document.getElementById("openAddBtn").style.display="inline-block";
    document.getElementById("passAuthStatus").textContent="認証済み：各カードの公開設定・追加・編集・削除が可能です";
    alert("認証成功");
    updateNotifBadge();
    render();
  }else{
    alert("違います");
  }
};

/* モーダル（追加） */
window.openAddModal = function(){
  if(!isAuthed){
    alert("パスワード認証が必要です");
    return;
  }
  editIndex=null;

  document.getElementById("modalTitle").textContent="新規追加";
  document.getElementById("modalSubmitBtn").textContent = "追加する";

  document.getElementById("formTitle").value="";
  document.getElementById("formUrl").value="";
  document.getElementById("formDetail").value="";
  document.getElementById("formCategory").value="京王";
  document.getElementById("formVisibility").value="公開";

  document.getElementById("modalBg").style.display="flex";
};

/* モーダル（編集） */
window.openEditModal = function(i){
  if(!isAuthed) return;
  editIndex=i;
  const item=urls[i];

  document.getElementById("modalTitle").textContent="編集";
  document.getElementById("modalSubmitBtn").textContent = "上書き保存";

  document.getElementById("formTitle").value=item.title;
  document.getElementById("formUrl").value=item.url;
  document.getElementById("formDetail").value=item.detail;
  document.getElementById("formCategory").value=item.category;
  document.getElementById("formVisibility").value=item.visibility || "公開";

  document.getElementById("modalBg").style.display="flex";
};

/* モーダル閉じる */
window.closeModal = function(){
  document.getElementById("modalBg").style.display="none";
};

/* モーダル送信 */
window.submitModal = function(){
  if(!isAuthed) return;
  const title=document.getElementById("formTitle").value.trim();
  const url=document.getElementById("formUrl").value.trim();
  const detail=document.getElementById("formDetail").value.trim();
  const category=document.getElementById("formCategory").value;
  const visibility=document.getElementById("formVisibility").value;

  if(!title || !url){
    alert("タイトルとURLは必須です");
    return;
  }

  const data={title,url,detail,category,visibility};

  if(editIndex===null){
    urls.push(data);
    pushLog({
      action: "追加",
      category,
      title,
      detail,
      visibility
    });
  }else{
    const prev = urls[editIndex];
    urls[editIndex]=data;
    pushLog({
      action: "更新",
      category,
      title,
      oldDetail: prev.detail || "",
      newDetail: detail,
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
  await set(ref(db,"updateLogs"), updateLogs);
  alert("クラウドに保存しました");
};

/* クラウド受信（手動） */
window.cloudLoad = async function(){
  const snapshot = await get(ref(db,"urlData"));
  const raw = snapshot.val() || [];
  urls = raw.map(item => ({
    ...item,
    visibility: item.visibility || "公開"
  }));
  localStorage.setItem("urls", JSON.stringify(urls));

  const logSnap = await get(ref(db,"updateLogs"));
  updateLogs = pruneExpiredLogs(logSnap.val() || []);
  localStorage.setItem("updateLogs", JSON.stringify(updateLogs));

  updateNotifBadge();
  render();
  alert("クラウドから受信しました");
};

/* 自動同期 */
onValue(ref(db,"urlData"), snap=>{
  const raw = snap.val() || [];
  urls = raw.map(item => ({
    ...item,
    visibility: item.visibility || "公開"
  }));
  localStorage.setItem("urls", JSON.stringify(urls));
  render();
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
</script>

</body>
</html>
