<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>極簡奶茶風・台灣16張麻將</title>
<style>
:root {
--bg: #f6f1ea;
--bg-card: #fffaf3;
--table: #b9997b;
--table-inner: #a88769;
--text: #3b2a1e;
--muted: #7b6250;
--accent: #8c5e3c;
--tile-bg: #fffdf9;
--tile-border: #d9c7b5;
}
* { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
html, body {
margin: 0;
padding: 0;
height: 100%;
font-family: -apple-system, BlinkMacSystemFont, "PingFang TC", "Microsoft JhengHei", sans-serif;
background: var(--bg);
color: var(--text);
}
#lobby {
min-height: 100vh;
display: flex;
align-items: center;
justify-content: center;
padding: 20px;
}
.card {
background: var(--bg-card);
border-radius: 22px;
padding: 24px;
width: 100%;
max-width: 430px;
box-shadow: 0 14px 36px rgba(59, 42, 30, 0.14);
}
h1 { margin: 0 0 6px; font-size: 22px; }
.subtitle { color: var(--muted); font-size: 14px; margin-bottom: 18px; }
.field { margin-bottom: 14px; }
label { display: block; font-size: 14px; font-weight: 700; margin-bottom: 6px; }
input[type="text"] {
width: 100%;
padding: 11px 12px;
border-radius: 12px;
border: 1px solid #d8c7b8;
background: #fff;
font-size: 15px;
color: var(--text);
}
.avatar-grid {
display: grid;
grid-template-columns: repeat(3, 1fr);
gap: 8px;
}
.avatar-btn {
border: 2px solid #e3d5c7;
background: #fff;
border-radius: 14px;
padding: 10px 6px;
font-size: 26px;
cursor: pointer;
}
.avatar-btn.active {
border-color: var(--accent);
background: #f4e6d8;
}
.btn-primary {
width: 100%;
padding: 13px;
border: 0;
border-radius: 14px;
background: var(--accent);
color: #fff;
font-size: 15px;
font-weight: 700;
cursor: pointer;
}
.btn-soft {
padding: 10px 14px;
border: 0;
border-radius: 12px;
background: #e6d7c8;
color: var(--text);
font-weight: 700;
cursor: pointer;
}
.divider {
text-align: center;
color: #9b8270;
font-size: 13px;
margin: 16px 0;
}
.status-pill {
display: inline-block;
padding: 6px 12px;
border-radius: 999px;
font-size: 13px;
background: #eee2d6;
color: #5c4636;
}
.status-pill.ok {
background: #d7f2df;
color: #175c32;
font-weight: 700;
}
#game {
display: none;
min-height: 100vh;
padding: 14px;
max-width: 920px;
margin: 0 auto;
}
.topbar {
display: flex;
flex-wrap: wrap;
gap: 8px;
align-items: center;
justify-content: space-between;
background: var(--bg-card);
padding: 10px 14px;
border-radius: 16px;
margin-bottom: 12px;
box-shadow: 0 4px 14px rgba(59, 42, 30, 0.08);
}
.table-wrap {
background: var(--table);
border-radius: 24px;
padding: 16px;
box-shadow: inset 0 0 0 4px var(--table-inner);
}
.seats {
display: grid;
grid-template-columns: repeat(2, 1fr);
gap: 10px;
margin-bottom: 14px;
}
.seat {
background: rgba(255, 250, 243, 0.92);
border-radius: 14px;
padding: 10px 12px;
display: flex;
justify-content: space-between;
align-items: center;
font-size: 14px;
}
.seat.turn { outline: 3px solid #fff3c4; }
.center-box {
background: rgba(255, 250, 243, 0.85);
border-radius: 16px;
padding: 12px;
margin-bottom: 14px;
}
.discards {
display: flex;
flex-wrap: wrap;
gap: 6px;
min-height: 44px;
margin-top: 6px;
}
.hand {
display: flex;
flex-wrap: wrap;
gap: 6px;
padding: 12px;
background: var(--bg-card);
border-radius: 18px;
min-height: 76px;
}
.tile {
min-width: 42px;
height: 58px;
padding: 0 6px;
border-radius: 8px;
background: var(--tile-bg);
border: 1px solid var(--tile-border);
box-shadow: 0 3px 0 #cbb49e;
display: inline-flex;
align-items: center;
justify-content: center;
font-size: 18px;
font-weight: 700;
cursor: pointer;
}
.tile.selected { transform: translateY(-8px); border-color: var(--accent); }
.actions {
display: flex;
flex-wrap: wrap;
gap: 8px;
margin-top: 12px;
}
.modal-bg {
position: fixed;
inset: 0;
background: rgba(45, 30, 18, 0.55);
display: none;
align-items: center;
justify-content: center;
padding: 16px;
z-index: 99;
}
.modal {
background: var(--bg-card);
border-radius: 22px;
padding: 22px;
width: 100%;
max-width: 420px;
box-shadow: 0 16px 40px rgba(0, 0, 0, 0.28);
}
.modal h2 { margin: 0 0 10px; font-size: 19px; }
.settle-list {
background: #f4ece2;
border-radius: 14px;
padding: 12px;
font-size: 14px;
line-height: 1.7;
margin: 12px 0;
white-space: pre-wrap;
}
</style>
</head>
<body>
<div id="lobby">
<div class="card">
<h1>極簡奶茶風・台灣16張麻將</h1>
<div class="subtitle">四家同桌・50/20 含花計分・Firebase 即時連線</div>

<div class="field">
<label>您的暱稱</label>
<input id="inpName" type="text" maxlength="10" placeholder="例如：Mandy" />
</div>

<div class="field">
<label>選擇 Q 版豬豬頭像</label>
<div id="avatarGrid" class="avatar-grid"></div>
</div>

<button id="btnCreateRoom" class="btn-primary">建立新房間（產生 6 碼房號）</button>

<div class="divider">—— 或輸入朋友的房號加入 ——</div>

<div class="field" style="display:flex; gap:8px; margin-bottom:14px;">
<input id="inpRoomCode" type="text" maxlength="6" placeholder="輸入 6 碼房號" style="text-transform:uppercase; letter-spacing:2px; font-weight:700;" />
<button id="btnJoinRoom" class="btn-soft" style="white-space:nowrap;">加入房間</button>
</div>

<div style="text-align:center;">
<span id="fbStatus" class="status-pill">連線 Firebase 中...</span>
</div>
</div>
</div>

<div id="game">
<div class="topbar">
<div>
<strong id="roomLabel">房號：------</strong>
<span id="remainLabel" style="margin-left:10px; color:var(--muted);">剩餘牌數：--</span>
</div>
<div style="display:flex; gap:8px;">
<button id="btnCopyCode" class="btn-soft">複製房號</button>
<button id="btnLeaveRoom" class="btn-soft">離開</button>
</div>
</div>

<div class="table-wrap">
<div id="seats" class="seats"></div>
<div class="center-box">
<div style="display:flex; justify-content:space-between; align-items:center;">
<strong id="turnLabel">等待玩家入座...</strong>
<span id="lastDiscardLabel" style="font-size:13px; color:var(--muted);"></span>
</div>
<div id="discards" class="discards"></div>
</div>

<div id="hand" class="hand"></div>

<div class="actions">
<button id="btnDeal" class="btn-primary" style="width:auto; padding:10px 18px;">發牌 / 開局</button>
<button id="btnDraw" class="btn-soft">摸牌</button>
<button id="btnDiscard" class="btn-soft">打出選中牌</button>
<button id="btnPong" class="btn-soft">碰</button>
<button id="btnKong" class="btn-soft">槓</button>
<button id="btnHu" class="btn-soft">胡牌結算</button>
</div>
</div>
</div>

<div id="settleModal" class="modal-bg">
<div class="modal">
<h2>本局結算（50/20 含花計分）</h2>
<div id="settleContent" class="settle-list"></div>
<button id="btnCloseSettle" class="btn-primary">繼續下一局</button>
</div>
</div>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.5/firebase-app.js";
import { getDatabase, ref, set, onValue, get, update } from "https://www.gstatic.com/firebasejs/10.12.5/firebase-database.js";

const firebaseConfig = {
apiKey: "AIzaSyDsF2tjpbxAdYg9giXN2bKgo7qgNce7msA",
authDomain: "mandy168-d1eb8.firebaseapp.com",
databaseURL: "https://mandy168-d1eb8-default-rtdb.asia-southeast1.firebasedatabase.app",
projectId: "mandy168-d1eb8",
storageBucket: "mandy168-d1eb8.firebasestorage.app",
messagingSenderId: "241478999892",
appId: "1:241478999892:web:4a273ecb0bc5baf28d72c1",
measurementId: "G-5XNGT929VS"
};

const avatars = ["🐷", "🐽", "🐖", "🐗", "🧸", "🎀"];
let selectedAvatar = avatars[0];
const avatarGrid = document.getElementById("avatarGrid");
avatars.forEach((emo, i) => {
const b = document.createElement("button");
b.type = "button";
b.className = "avatar-btn" + (i === 0 ? " active" : "");
b.textContent = emo;
b.onclick = () => {
selectedAvatar = emo;
document.querySelectorAll(".avatar-btn").forEach(el => el.classList.remove("active"));
b.classList.add("active");
};
avatarGrid.appendChild(b);
});

const statusEl = document.getElementById("fbStatus");
let db = null;
try {
const app = initializeApp(firebaseConfig);
db = getDatabase(app);
onValue(ref(db, ".info/connected"), (snap) => {
if (snap.val() === true) {
statusEl.textContent = "已連線 Firebase：mandy168";
statusEl.classList.add("ok");
}
});
} catch (e) {
statusEl.textContent = "Firebase 連線失敗：" + e.message;
}

const playerId = "p_" + Math.random().toString(36).slice(2, 8);
let currentRoom = null;
let roomState = null;
let selectedTileIdx = null;

function buildDeck() {
const suits = ["1萬", "2萬", "3萬", "4萬", "5萬", "6萬", "7萬", "8萬", "9萬", "1筒", "2筒", "3筒", "4筒", "5筒", "6筒", "7筒", "8筒", "9筒", "1條", "2條", "3條", "4條", "5條", "6條", "7條", "8條", "9條"];
const honors = ["東", "南", "西", "北", "中", "發", "白"];
const flowers = ["春", "夏", "秋", "冬", "梅", "蘭", "菊", "竹"];
const deck = [];
suits.forEach(s => { for (let i = 0; i < 4; i++) deck.push(s); });
honors.forEach(h => { for (let i = 0; i < 4; i++) deck.push(h); });
flowers.forEach(f => deck.push(f));
for (let i = deck.length - 1; i > 0; i--) {
const j = Math.floor(Math.random() * (i + 1));
[deck[i], deck[j]] = [deck[j], deck[i]];
}
return deck;
}

function renderRoom(data) {
roomState = data;
if (!data) return;
document.getElementById("roomLabel").textContent = 房號：${currentRoom}; const deck = data.deck || []; document.getElementById("remainLabel").textContent =剩餘牌數：${deck.length};

const players = Object.entries(data.players || {});
const seatsEl = document.getElementById("seats");
seatsEl.innerHTML = "";
for (let i = 0; i < 4; i++) {
const entry = players[i];
const div = document.createElement("div");
const isTurn = entry && entry[0] === data.turn;
div.className = "seat" + (isTurn ? " turn" : "");
if (entry) {
const [pid, p] = entry;
div.innerHTML = <span&gt;${p.avatar} <strong>${p.name}&lt;/strong&gt; ${pid === playerId ? "(你)" : ""}</span><span>${(p.hand || []).length} 張&lt;/span>;
} else {
div.innerHTML = <span style="color:var(--muted);"&gt;空位 ${i + 1}</span><span>等待加入</span>`;
}
seatsEl.appendChild(div);
}

const turnPlayer = data.players?.[data.turn];
document.getElementById("turnLabel").textContent = turnPlayer
? 目前回合：${turnPlayer.avatar} ${turnPlayer.name}
: "等待開局";

const discards = data.discards || [];
const last = discards[discards.length - 1];
document.getElementById("lastDiscardLabel").textContent = last ? 最新打出：${last}` : "";

const discardsEl = document.getElementById("discards");
discardsEl.innerHTML = "";
discards.slice(-18).forEach(t => {
const el = document.createElement("div");
el.className = "tile";
el.style.minWidth = "34px";
el.style.height = "46px";
el.style.fontSize = "14px";
el.textContent = t;
discardsEl.appendChild(el);
});

const myHand = (data.players?.[playerId]?.hand || []).slice();
const handEl = document.getElementById("hand");
handEl.innerHTML = "";
myHand.forEach((tile, idx) => {
const el = document.createElement("button");
el.type = "button";
el.className = "tile" + (selectedTileIdx === idx ? " selected" : "");
el.textContent = tile;
el.onclick = () => {
selectedTileIdx = selectedTileIdx === idx ? null : idx;
renderRoom(roomState);
};
handEl.appendChild(el);
});
}

async function joinOrCreate(code, isCreate) {
const name = (document.getElementById("inpName").value || "Mandy").trim();
currentRoom = code;
if (db) {
const roomRef = ref(db, rooms/${code}); const snap = await get(roomRef); if (!snap.exists() && !isCreate) { alert("找不到這個房號"); return; } if (!snap.exists()) { await set(roomRef, { createdAt: Date.now(), turn: playerId, deck: [], discards: [], players: { [playerId]: { name, avatar: selectedAvatar, hand: [], score: 0 } } }); } else { await set(ref(db,rooms/${code}/players/${playerId}`), {
name,
avatar: selectedAvatar,
hand: snap.val()?.players?.[playerId]?.hand || [],
score: snap.val()?.players?.[playerId]?.score || 0
});
}
onValue(roomRef, (s) => renderRoom(s.val()));
}
document.getElementById("lobby").style.display = "none";
document.getElementById("game").style.display = "block";
}

document.getElementById("btnCreateRoom").onclick = () => {
const code = Math.random().toString(36).slice(2, 8).toUpperCase();
joinOrCreate(code, true);
};

document.getElementById("btnJoinRoom").onclick = () => {
const code = (document.getElementById("inpRoomCode").value || "").trim().toUpperCase();
if (code.length < 4) return alert("請輸入房號");
joinOrCreate(code, false);
};

document.getElementById("btnDeal").onclick = async () => {
if (!db || !currentRoom || !roomState) return;
const deck = buildDeck();
const pids = Object.keys(roomState.players || {});
const updates = {};
pids.forEach((pid, idx) => {
const count = idx === 0 ? 17 : 16;
updates[rooms/${currentRoom}/players/latex
{pid}/hand`] = deck.splice(0, count); }); updates[`rooms/

{currentRoom}/deck] = deck; updates[rooms/{currentRoom}/turn`] = pids[0] || playerId;
selectedTileIdx = null;
await update(ref(db), updates);
};

document.getElementById("btnDraw").onclick = async () => {
if (!db || !currentRoom || !roomState) return;
const deck = (roomState.deck || []).slice();
if (!deck.length) return alert("牌山已空");
const hand = (roomState.players?.[playerId]?.hand || []).slice();
hand.push(deck.shift());
await update(ref(db), {
[rooms/${currentRoom}/deck]: deck, [rooms/${currentRoom}/players/${playerId}/hand`]: hand
});
};

document.getElementById("btnDiscard").onclick = async () => {
if (!db || !currentRoom || !roomState || selectedTileIdx === null) return alert("請先點選一張手牌");
const hand = (roomState.players?.[playerId]?.hand || []).slice();
const [card] = hand.splice(selectedTileIdx, 1);
const discards = (roomState.discards || []).slice();
discards.push(card);
const pids = Object.keys(roomState.players || {});
const nextTurn = pids[(pids.indexOf(playerId) + 1) % pids.length] || playerId;
selectedTileIdx = null;
await update(ref(db), {
[rooms/${currentRoom}/players/{currentRoom}/discards]: discards, [rooms/${currentRoom}/turn]: nextTurn
});
};

document.getElementById("btnPong").onclick = () => alert("已送出「碰」提示（可與同桌玩家語音/文字確認）");
document.getElementById("btnKong").onclick = () => alert("已送出「槓」提示");

document.getElementById("btnHu").onclick = () => {
const myHand = roomState?.players?.[playerId]?.hand || [];
const flowers = myHand.filter(t => ["春", "夏", "秋", "冬", "梅", "蘭", "菊", "竹"].includes(t));
const base = 50;
const tai = 20 * (1 + flowers.length);
document.getElementById("settleContent").textContent =
胡牌者：${roomState?.players?.[playerId]?.name || "玩家"}\n底台：latex
{base}\n花牌數：

{flowers.length} 張（latex
{flowers.join("、") || "無"}）\n台數計算：

{tai}\n合計：${base + tai}`;
document.getElementById("settleModal").style.display = "flex";
};

document.getElementById("btnCloseSettle").onclick = () => {
document.getElementById("settleModal").style.display = "none";
};

document.getElementById("btnCopyCode").onclick = () => {
if (!currentRoom) return;
navigator.clipboard?.writeText(currentRoom);
alert("已複製房號：" + currentRoom);
};

document.getElementById("btnLeaveRoom").onclick = () => {
location.reload();
};
</script>
</body>
</html>
