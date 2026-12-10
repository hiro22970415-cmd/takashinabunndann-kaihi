<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>消防団 会費徴収管理</title>
<!-- Google Identity Services & API Client -->
<script src="https://accounts.google.com/gsi/client" async defer></script>
<script src="https://apis.google.com/js/api.js" async defer></script>
<style>
  :root {
    --primary: #d32f2f;
    --primary-dark: #9a0007;
    --bg: #f4f6f8;
    --card: #ffffff;
    --text: #222222;
    --muted: #666666;
    --border: #dddddd;
    --success: #2e7d32;
    --warning: #ed6c02;
    --info: #0288d1;
  }

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    min-width: 0;
  }

  html, body {
    width: 100%;
    max-width: 100%;
    overflow-x: hidden;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
    background-color: var(--bg);
    color: var(--text);
    line-height: 1.45;
    padding-bottom: 48px;
  }

  header {
    background-color: var(--primary);
    color: #fff;
    padding: 10px 12px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    width: 100%;
    max-width: 100%;
  }

  .header-inner {
    max-width: 1000px;
    width: 100%;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px;
  }

  h1 {
    font-size: 1.15rem;
    font-weight: 700;
    line-height: 1.3;
    max-width: 100%;
  }

  .header-controls {
    display: flex;
    align-items: center;
    gap: 5px;
    flex-wrap: wrap;
    max-width: 100%;
  }

  .year-select {
    padding: 4px 6px;
    border-radius: 6px;
    border: none;
    font-size: 0.82rem;
    font-weight: bold;
    background: #fff;
    color: var(--text);
  }

  .btn-header {
    background: rgba(255,255,255,0.2);
    color: #fff;
    border: 1px solid rgba(255,255,255,0.4);
    padding: 4px 7px;
    border-radius: 6px;
    font-size: 0.75rem;
    cursor: pointer;
    font-weight: 600;
    white-space: nowrap;
  }
  .btn-header:hover { background: rgba(255,255,255,0.3); }
  .btn-sync-active { background: #fff; color: var(--primary); border-color: #fff; }

  .sync-bar {
    background: #e3f2fd;
    color: #0d47a1;
    font-size: 0.76rem;
    padding: 5px 12px;
    text-align: center;
    border-bottom: 1px solid #bbdefb;
    display: none;
  }
  .sync-bar.visible { display: block; }

  .container {
    max-width: 1000px;
    width: 100%;
    margin: 12px auto;
    padding: 0 10px;
  }

  /* サマリーカード */
  .summary-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
    margin-bottom: 12px;
  }

  .summary-card {
    background: var(--card);
    padding: 12px;
    border-radius: 10px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.08);
    text-align: center;
  }

  .summary-label {
    font-size: 0.78rem;
    color: var(--muted);
    margin-bottom: 3px;
    white-space: nowrap;
  }

  .summary-value {
    font-size: 1.15rem;
    font-weight: 700;
    white-space: nowrap;
  }

  .val-collected { color: var(--success); }
  .val-unpaid { color: var(--primary); }
  .val-count { color: var(--text); }

  /* 団員追加フォーム */
  .add-box {
    background: var(--card);
    padding: 10px;
    border-radius: 10px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.08);
    margin-bottom: 12px;
    display: flex;
    gap: 8px;
    width: 100%;
  }

  .add-box input {
    flex: 1;
    width: 100%;
    padding: 9px 10px;
    border: 1px solid var(--border);
    border-radius: 6px;
    font-size: 0.92rem;
  }

  /* フィルター＆検索バー */
  .filter-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 12px;
  }

  .filter-tabs {
    display: flex;
    gap: 5px;
    flex-wrap: wrap;
    width: 100%;
  }

  .filter-btn {
    flex: 1;
    padding: 6px 6px;
    border: 1px solid var(--border);
    background: #fff;
    border-radius: 16px;
    font-size: 0.78rem;
    cursor: pointer;
    color: var(--muted);
    font-weight: 600;
    text-align: center;
    white-space: nowrap;
  }

  .filter-btn.active {
    background: var(--text);
    color: #fff;
    border-color: var(--text);
  }

  .search-input {
    padding: 7px 12px;
    border: 1px solid var(--border);
    border-radius: 16px;
    font-size: 0.85rem;
    width: 100%;
    background: #fff;
  }

  .btn {
    padding: 9px 14px;
    border: none;
    border-radius: 6px;
    font-size: 0.9rem;
    font-weight: 600;
    cursor: pointer;
    transition: opacity 0.2s;
    white-space: nowrap;
  }

  .btn:hover { opacity: 0.85; }
  .btn-primary { background: var(--primary); color: #fff; }
  .btn-outline { background: #fff; border: 1px solid var(--border); color: var(--text); font-size: 0.82rem; padding: 6px 10px; }
  .btn-del { background: transparent; color: #888; border: 1px solid #ddd; padding: 3px 8px; font-size: 0.76rem; border-radius: 6px; cursor: pointer; }
  .btn-del:hover { background: #ffebee; color: var(--primary); border-color: var(--primary); }

  /* 団員リスト */
  .member-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .member-card {
    background: var(--card);
    border-radius: 10px;
    padding: 12px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.08);
    display: grid;
    grid-template-columns: 1.4fr 3.2fr 1fr auto;
    align-items: center;
    gap: 10px;
    border-left: 4px solid #ccc;
    width: 100%;
  }

  .member-card.status-full { border-left-color: var(--success); }
  .member-card.status-half { border-left-color: var(--warning); }
  .member-card.status-none { border-left-color: var(--primary); }

  .member-name {
    font-weight: 700;
    font-size: 1rem;
    word-break: break-word;
  }

  .checks-area {
    display: flex;
    flex-direction: column;
    gap: 6px;
    width: 100%;
  }

  .checks-group {
    display: flex;
    gap: 6px;
    width: 100%;
  }

  .check-label {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 4px;
    background: #f8f9fa;
    border: 1px solid var(--border);
    padding: 7px 4px;
    border-radius: 6px;
    cursor: pointer;
    font-size: 0.78rem;
    user-select: none;
    white-space: nowrap;
  }

  .check-label input[type="checkbox"] {
    width: 15px;
    height: 15px;
    accent-color: var(--primary);
    cursor: pointer;
    flex-shrink: 0;
  }

  .check-label.checked {
    background: #ffebee;
    border-color: var(--primary);
    font-weight: 600;
  }

  /* 徴収日表示エリア */
  .dates-row {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
    font-size: 0.74rem;
    color: var(--muted);
    width: 100%;
  }

  .date-item {
    display: inline-flex;
    align-items: center;
    gap: 3px;
    background: #f1f3f4;
    padding: 2px 6px;
    border-radius: 4px;
    max-width: 100%;
  }

  .date-item input[type="date"] {
    border: none;
    background: transparent;
    font-size: 0.74rem;
    color: var(--text);
    font-family: inherit;
    cursor: pointer;
    max-width: 108px;
  }

  .member-amount {
    text-align: right;
    font-weight: 700;
    font-size: 1rem;
  }

  .badge {
    display: inline-block;
    font-size: 0.7rem;
    padding: 1px 5px;
    border-radius: 4px;
    margin-left: 4px;
    vertical-align: middle;
  }
  .badge-full { background: #e8f5e9; color: var(--success); }
  .badge-half { background: #fff3e0; color: var(--warning); }
  .badge-none { background: #ffebee; color: var(--primary); }

  /* モーダル */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.5);
    display: none;
    justify-content: center;
    align-items: center;
    padding: 14px;
    z-index: 1000;
  }
  .modal-backdrop.open { display: flex; }
  .modal {
    background: #fff;
    border-radius: 12px;
    max-width: 480px;
    width: 100%;
    padding: 18px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.2);
  }
  .modal h2 { font-size: 1.05rem; margin-bottom: 8px; }
  .modal p { font-size: 0.82rem; color: var(--muted); margin-bottom: 12px; line-height: 1.45; }
  .modal input {
    width: 100%;
    padding: 8px 10px;
    border: 1px solid var(--border);
    border-radius: 6px;
    margin-bottom: 12px;
    font-size: 0.9rem;
  }
  .modal-actions { display: flex; justify-content: flex-end; gap: 8px; }

  .data-tools {
    margin-top: 20px;
    padding-top: 14px;
    border-top: 1px solid var(--border);
    display: flex;
    justify-content: flex-end;
    gap: 8px;
    flex-wrap: wrap;
  }

  .empty-msg {
    text-align: center;
    padding: 32px 14px;
    color: var(--muted);
    background: var(--card);
    border-radius: 10px;
    font-size: 0.9rem;
  }

  /* OPPOなどスマホ画面幅向けレイアウト（760px以下） */
  @media (max-width: 760px) {
    .header-inner {
      flex-direction: column;
      align-items: flex-start;
      gap: 6px;
    }

    h1 {
      font-size: clamp(0.85rem, 4.2vw, 1.02rem);
      display: block;
      width: 100%;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .header-controls {
      width: 100%;
      justify-content: flex-start;
    }

    .summary-grid {
      grid-template-columns: 1fr;
      gap: 6px;
    }
    .summary-card {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      gap: 2px;
      padding: 10px 14px;
      text-align: left;
    }
    .summary-label {
      margin-bottom: 0;
      font-size: 0.78rem;
      white-space: normal;
      line-height: 1.3;
    }
    .summary-value {
      font-size: 1.15rem;
      white-space: nowrap;
      text-align: left;
      width: 100%;
    }

    .member-card {
      grid-template-columns: 1fr auto;
      grid-template-areas:
        "name del"
        "checks checks"
        "amount amount";
      gap: 8px;
      padding: 10px;
    }
    .member-name {
      grid-area: name;
      font-size: 0.96rem;
    }
    .del-area {
      grid-area: del;
    }
    .checks-area {
      grid-area: checks;
    }
    .check-label {
      font-size: 0.75rem;
      padding: 7px 3px;
      gap: 3px;
    }
    .member-amount {
      grid-area: amount;
      text-align: right;
      border-top: 1px dashed var(--border);
      padding-top: 6px;
      font-size: 0.96rem;
    }
  }
</style>
</head>
<body>

<header>
  <div class="header-inner">
    <h1>🚒 消防団 会費徴収管理</h1>
    <div class="header-controls">
      <select id="yearSelect" class="year-select" onchange="changeYear()"></select>
      <button class="btn-header" onclick="openAddYearModal()">＋ 年追加</button>
      <button id="driveAuthBtn" class="btn-header" onclick="handleDriveAuth()" style="display:none;">☁️ Drive同期</button>
      <button class="btn-header" onclick="openSettings()">⚙️ 設定</button>
    </div>
  </div>
</header>

<div id="syncStatusBar" class="sync-bar">クラウド同期: 待機中</div>

<div class="container">
  <!-- 集計サマリー -->
  <div class="summary-grid">
    <div class="summary-card">
      <div class="summary-label">徴収済み合計</div>
      <div class="summary-value val-collected" id="totalCollected">0 円</div>
    </div>
    <div class="summary-card">
      <div class="summary-label">未収残高（目標比）</div>
      <div class="summary-value val-unpaid" id="totalUnpaid">0 円</div>
    </div>
    <div class="summary-card">
      <div class="summary-label">完納状況</div>
      <div class="summary-value val-count" id="completionStatus">0 / 0 名</div>
    </div>
  </div>

  <!-- 団員追加 -->
  <div class="add-box">
    <input type="text" id="memberNameInput" placeholder="団員名を入力（例：山田 太郎）" onkeypress="if(event.key==='Enter') addMember()">
    <button class="btn btn-primary" onclick="addMember()">＋ 追加</button>
  </div>

  <!-- 絞り込みフィルター & 検索 -->
  <div class="filter-bar">
    <div class="filter-tabs">
      <button class="filter-btn active" data-filter="all" onclick="setFilter('all')">全員</button>
      <button class="filter-btn" data-filter="none" onclick="setFilter('none')">未納</button>
      <button class="filter-btn" data-filter="half" onclick="setFilter('half')">一部</button>
      <button class="filter-btn" data-filter="full" onclick="setFilter('full')">完納</button>
    </div>
    <input type="text" id="searchInput" class="search-input" placeholder="🔍 名前で検索..." oninput="render()">
  </div>

  <!-- 団員一覧 -->
  <div id="memberList" class="member-list"></div>

  <!-- バックアップ・復元 -->
  <div class="data-tools">
    <button class="btn btn-outline" onclick="exportData()">📥 JSON保存</button>
    <button class="btn btn-outline" onclick="document.getElementById('importFile').click()">📤 JSON復元</button>
    <input type="file" id="importFile" accept=".json" style="display:none" onchange="importData(event)">
  </div>
</div>

<!-- 任意の西暦追加モーダル -->
<div id="addYearModal" class="modal-backdrop">
  <div class="modal">
    <h2>📅 西暦の追加</h2>
    <p>追加したい西暦（4桁の数字）を入力してください。2026年以降の任意の年を追加できます。</p>
    <input type="number" id="customYearInput" min="2026" max="2099" placeholder="例: 2028" onkeypress="if(event.key==='Enter') addCustomYear()">
    <div class="modal-actions">
      <button class="btn btn-outline" onclick="closeAddYearModal()">キャンセル</button>
      <button class="btn btn-primary" onclick="addCustomYear()">追加して切り替え</button>
    </div>
  </div>
</div>

<!-- Google Drive 設定モーダル -->
<div id="settingsModal" class="modal-backdrop">
  <div class="modal">
    <h2>☁️ Google Drive 自動同期設定</h2>
    <p>
      PCとスマホでリアルタイムにデータを共有したい場合は、Google Cloud Consoleで取得した OAuth 2.0 クライアントID を入力してください。<br>
      （※未設定でもブラウザ内に自動保存されます）
    </p>
    <input type="text" id="clientIdInput" placeholder="例: 123456789-xxxx.apps.googleusercontent.com">
    <div class="modal-actions">
      <button class="btn btn-outline" onclick="closeSettings()">閉じる</button>
      <button class="btn btn-primary" onclick="saveSettings()">保存して反映</button>
    </div>
  </div>
</div>

<script>
  const STORAGE_KEY = 'fire_brigade_dues_v4';
  const CUSTOM_YEARS_KEY = 'fire_brigade_custom_years';
  const CLIENT_ID_KEY = 'fire_brigade_gdrive_client_id';
  const DRIVE_FILE_NAME = 'fire_brigade_dues_data.json';
  const SCOPES = 'https://www.googleapis.com/auth/drive.file';

  // 2026年を起点とした西暦設定（必要に応じて変更可能）
  const BASE_START_YEAR = 2026;
  const DEFAULT_SPAN_YEARS = 5; // 2026〜2030年を初期表示

  const FEE_HALF = 15000;
  const FEE_FULL = 30000;

  let currentYear = String(BASE_START_YEAR);
  let currentFilter = 'all';
  let allData = loadAllData();

  // Google Drive 同期用変数
  let tokenClient = null;
  let accessToken = null;
  let driveFileId = null;

  function getCustomYears() {
    const raw = localStorage.getItem(CUSTOM_YEARS_KEY);
    if (!raw) return [];
    try {
      const arr = JSON.parse(raw);
      return Array.isArray(arr) ? arr.map(Number).filter(n => !Number.isNaN(n)) : [];
    } catch (e) {
      return [];
    }
  }

  function saveCustomYears(years) {
    localStorage.setItem(CUSTOM_YEARS_KEY, JSON.stringify(years));
  }

  function getYearList() {
    const set = new Set();
    for (let y = BASE_START_YEAR; y < BASE_START_YEAR + DEFAULT_SPAN_YEARS; y++) {
      set.add(y);
    }
    Object.keys(allData).forEach(key => {
      if (/^\d{4}$/.test(key)) {
        set.add(Number(key));
      }
    });
    getCustomYears().forEach(y => set.add(y));
    return Array.from(set).sort((a, b) => a - b);
  }

  function initYearOptions(selectedYear = null) {
    const select = document.getElementById('yearSelect');
    const years = getYearList();
    select.innerHTML = '';

    years.forEach(y => {
      const opt = document.createElement('option');
      opt.value = String(y);
      opt.textContent = `${y}年`;
      select.appendChild(opt);
    });

    const targetYear = selectedYear ? String(selectedYear) : String(BASE_START_YEAR);
    if (years.includes(Number(targetYear))) {
      select.value = targetYear;
    } else if (years.length > 0) {
      select.value = String(years[0]);
    }
    currentYear = select.value;
  }

  function openAddYearModal() {
    const input = document.getElementById('customYearInput');
    input.value = String(Math.max(BASE_START_YEAR, Number(currentYear) + 1));
    document.getElementById('addYearModal').classList.add('open');
    input.focus();
  }

  function closeAddYearModal() {
    document.getElementById('addYearModal').classList.remove('open');
  }

  function addCustomYear() {
    const input = document.getElementById('customYearInput');
    const yearNum = Number(input.value);
    if (!Number.isInteger(yearNum) || yearNum < 1900 || yearNum > 2099) {
      alert('1900〜2099の西暦を4桁の数字で入力してください。');
      return;
    }

    const customYears = getCustomYears();
    if (!customYears.includes(yearNum)) {
      customYears.push(yearNum);
      saveCustomYears(customYears);
    }

    closeAddYearModal();
    initYearOptions(yearNum);
    changeYear();
  }

  function getTodayStr() {
    const d = new Date();
    const yyyy = d.getFullYear();
    const mm = String(d.getMonth() + 1).padStart(2, '0');
    const dd = String(d.getDate()).padStart(2, '0');
    return `${yyyy}-${mm}-${dd}`;
  }

  function loadAllData() {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) {
      try {
        return JSON.parse(raw);
      } catch (e) {
        console.error(e);
      }
    }
    return {};
  }

  function saveAllData(skipCloud = false) {
    allData._updatedAt = Date.now();
    localStorage.setItem(STORAGE_KEY, JSON.stringify(allData));
    if (!skipCloud && accessToken) {
      syncToDrive();
    }
  }

  function getYearMembers() {
    if (!allData[currentYear]) {
      allData[currentYear] = [];
    }
    return allData[currentYear];
  }

  function changeYear() {
    const prevMembers = getYearMembers();
    currentYear = document.getElementById('yearSelect').value;
    if (!allData[currentYear] || allData[currentYear].length === 0) {
      if (prevMembers.length > 0 && confirm(`${currentYear}年のデータがありません。現在の団員名簿（${prevMembers.length}名）を未納状態で引き継ぎますか？`)) {
        allData[currentYear] = prevMembers.map(m => ({
          id: Date.now() + Math.random(),
          name: m.name,
          firstHalf: false,
          secondHalf: false,
          firstDate: '',
          secondDate: ''
        }));
        saveAllData();
      }
    }
    render();
  }

  function setFilter(filterType) {
    currentFilter = filterType;
    document.querySelectorAll('.filter-btn').forEach(btn => {
      btn.classList.toggle('active', btn.dataset.filter === filterType);
    });
    render();
  }

  function addMember() {
    const input = document.getElementById('memberNameInput');
    const name = input.value.trim();
    if (!name) return;

    const members = getYearMembers();
    members.push({
      id: Date.now(),
      name: name,
      firstHalf: false,
      secondHalf: false,
      firstDate: '',
      secondDate: ''
    });

    input.value = '';
    saveAllData();
    render();
  }

  function deleteMember(id) {
    const members = getYearMembers();
    const target = members.find(m => m.id === id);
    if (!target) return;

    if (confirm(`「${target.name}」さんをリストから削除しますか？`)) {
      allData[currentYear] = members.filter(m => m.id !== id);
      saveAllData();
      render();
    }
  }

  function togglePayment(id, type) {
    const members = getYearMembers();
    const m = members.find(item => item.id === id);
    if (!m) return;

    const today = getTodayStr();

    if (type === 'first') {
      m.firstHalf = !m.firstHalf;
      m.firstDate = m.firstHalf ? (m.firstDate || today) : '';
    } else if (type === 'second') {
      m.secondHalf = !m.secondHalf;
      m.secondDate = m.secondHalf ? (m.secondDate || today) : '';
    } else if (type === 'both') {
      const isCurrentlyBoth = m.firstHalf && m.secondHalf;
      if (isCurrentlyBoth) {
        m.firstHalf = false;
        m.secondHalf = false;
        m.firstDate = '';
        m.secondDate = '';
      } else {
        m.firstHalf = true;
        m.secondHalf = true;
        m.firstDate = m.firstDate || today;
        m.secondDate = m.secondDate || today;
      }
    }

    saveAllData();
    render();
  }

  function updateDate(id, half, newDate) {
    const members = getYearMembers();
    const m = members.find(item => item.id === id);
    if (!m) return;

    if (half === 'first') m.firstDate = newDate;
    if (half === 'second') m.secondDate = newDate;
    saveAllData();
  }

  function calcAmount(member) {
    if (member.firstHalf && member.secondHalf) return FEE_FULL;
    if (member.firstHalf || member.secondHalf) return FEE_HALF;
    return 0;
  }

  function render() {
    const members = getYearMembers();
    const listEl = document.getElementById('memberList');
    const keyword = document.getElementById('searchInput').value.trim().toLowerCase();

    let totalCollected = 0;
    let fullPaidCount = 0;
    const totalTarget = members.length * FEE_FULL;

    members.forEach(m => {
      const amt = calcAmount(m);
      totalCollected += amt;
      if (amt === FEE_FULL) fullPaidCount++;
    });

    const filtered = members.filter(m => {
      const amt = calcAmount(m);
      if (currentFilter === 'none' && amt !== 0) return false;
      if (currentFilter === 'half' && amt !== FEE_HALF) return false;
      if (currentFilter === 'full' && amt !== FEE_FULL) return false;
      if (keyword && !m.name.toLowerCase().includes(keyword)) return false;
      return true;
    });

    if (members.length === 0) {
      listEl.innerHTML = `<div class="empty-msg">団員が登録されていません。<br>上の入力欄から団員を追加してください。</div>`;
    } else if (filtered.length === 0) {
      listEl.innerHTML = `<div class="empty-msg">条件に一致する団員がいません。</div>`;
    } else {
      listEl.innerHTML = filtered.map(m => {
        const amount = calcAmount(m);
        const isBoth = m.firstHalf && m.secondHalf;

        let statusClass = 'status-none';
        let badgeHtml = '<span class="badge badge-none">未納</span>';
        if (amount === FEE_FULL) {
          statusClass = 'status-full';
          badgeHtml = '<span class="badge badge-full">完納</span>';
        } else if (amount === FEE_HALF) {
          statusClass = 'status-half';
          badgeHtml = '<span class="badge badge-half">一部</span>';
        }

        let datesHtml = '';
        if (m.firstHalf || m.secondHalf) {
          datesHtml = '<div class="dates-row">';
          if (m.firstHalf) {
            datesHtml += `
              <label class="date-item">
                前期日: <input type="date" value="${m.firstDate || ''}" onchange="updateDate(${m.id}, 'first', this.value)">
              </label>`;
          }
          if (m.secondHalf) {
            datesHtml += `
              <label class="date-item">
                後期日: <input type="date" value="${m.secondDate || ''}" onchange="updateDate(${m.id}, 'second', this.value)">
              </label>`;
          }
          datesHtml += '</div>';
        }

        return `
          <div class="member-card ${statusClass}">
            <div class="member-name">${escapeHtml(m.name)} ${badgeHtml}</div>
            <div class="checks-area">
              <div class="checks-group">
                <label class="check-label ${m.firstHalf ? 'checked' : ''}">
                  <input type="checkbox" ${m.firstHalf ? 'checked' : ''} onchange="togglePayment(${m.id}, 'first')">
                  前期(1.5万)
                </label>
                <label class="check-label ${m.secondHalf ? 'checked' : ''}">
                  <input type="checkbox" ${m.secondHalf ? 'checked' : ''} onchange="togglePayment(${m.id}, 'second')">
                  後期(1.5万)
                </label>
                <label class="check-label ${isBoth ? 'checked' : ''}">
                  <input type="checkbox" ${isBoth ? 'checked' : ''} onchange="togglePayment(${m.id}, 'both')">
                  前後期(3万)
                </label>
              </div>
              ${datesHtml}
            </div>
            <div class="member-amount">${amount.toLocaleString()} 円</div>
            <div class="del-area">
              <button class="btn-del" onclick="deleteMember(${m.id})">削除</button>
            </div>
          </div>
        `;
      }).join('');
    }

    const totalUnpaid = totalTarget - totalCollected;
    document.getElementById('totalCollected').textContent = `${totalCollected.toLocaleString()} 円`;
    document.getElementById('totalUnpaid').textContent = `${totalUnpaid.toLocaleString()} 円`;
    document.getElementById('completionStatus').textContent = `${fullPaidCount} / ${members.length} 名`;
  }

  function escapeHtml(str) {
    return str.replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#039;' }[m]));
  }

  /* ===== JSON エクスポート / インポート ===== */
  function exportData() {
    const blob = new Blob([JSON.stringify(allData, null, 2)], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `消防団会費データ_${getTodayStr()}.json`;
    a.click();
    URL.revokeObjectURL(url);
  }

  function importData(event) {
    const file = event.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = function(e) {
      try {
        const imported = JSON.parse(e.target.result);
        if (confirm('現在のデータを上書きして復元しますか？')) {
          allData = imported;
          saveAllData();
          initYearOptions(currentYear);
          render();
          alert('データを復元しました。');
        }
      } catch (err) {
        alert('ファイルの読み込みに失敗しました。');
      }
      event.target.value = '';
    };
    reader.readAsText(file);
  }

  /* ===== Google Drive 同期設定 & API連携 ===== */
  function openSettings() {
    document.getElementById('clientIdInput').value = localStorage.getItem(CLIENT_ID_KEY) || '';
    document.getElementById('settingsModal').classList.add('open');
  }

  function closeSettings() {
    document.getElementById('settingsModal').classList.remove('open');
  }

  function saveSettings() {
    const cid = document.getElementById('clientIdInput').value.trim();
    if (cid) {
      localStorage.setItem(CLIENT_ID_KEY, cid);
    } else {
      localStorage.removeItem(CLIENT_ID_KEY);
    }
    closeSettings();
    initGoogleDrive();
  }

  function setSyncStatus(msg, show = true) {
    const bar = document.getElementById('syncStatusBar');
    bar.textContent = msg;
    bar.classList.toggle('visible', show);
  }

  function initGoogleDrive() {
    const cid = localStorage.getItem(CLIENT_ID_KEY);
    const authBtn = document.getElementById('driveAuthBtn');
    if (!cid) {
      authBtn.style.display = 'none';
      setSyncStatus('', false);
      return;
    }
    authBtn.style.display = 'inline-block';

    if (window.google && google.accounts && google.accounts.oauth2) {
      tokenClient = google.accounts.oauth2.initTokenClient({
        client_id: cid,
        scope: SCOPES,
        callback: async (resp) => {
          if (resp.error) {
            setSyncStatus('⚠️ Google認証エラー: ' + resp.error);
            return;
          }
          accessToken = resp.access_token;
          authBtn.textContent = '🔄 再同期';
          authBtn.classList.add('btn-sync-active');
          await loadFromDrive();
        }
      });
    }
  }

  function handleDriveAuth() {
    if (!tokenClient) {
      initGoogleDrive();
    }
    if (tokenClient) {
      tokenClient.requestAccessToken({ prompt: accessToken ? '' : 'consent' });
    } else {
      alert('Google APIスクリプトの読み込み中です。数秒後にもう一度お試しください。');
    }
  }

  async function loadFromDrive() {
    if (!accessToken) return;
    setSyncStatus('☁️ Google Drive から最新データを確認中...');
    try {
      const q = encodeURIComponent(`name='${DRIVE_FILE_NAME}' and trashed=false`);
      const res = await fetch(`https://www.googleapis.com/drive/v3/files?q=${q}&fields=files(id,name)`, {
        headers: { Authorization: `Bearer ${accessToken}` }
      });
      const data = await res.json();
      if (data.files && data.files.length > 0) {
        driveFileId = data.files[0].id;
        const fileRes = await fetch(`https://www.googleapis.com/drive/v3/files/${driveFileId}?alt=media`, {
          headers: { Authorization: `Bearer ${accessToken}` }
        });
        const cloudData = await fileRes.json();

        if ((cloudData._updatedAt || 0) > (allData._updatedAt || 0)) {
          allData = cloudData;
          saveAllData(true);
          initYearOptions(currentYear);
          render();
          setSyncStatus(`✅ Google Drive から最新データを読み込みました (${new Date().toLocaleTimeString()})`);
        } else {
          await syncToDrive();
        }
      } else {
        await syncToDrive();
      }
    } catch (e) {
      console.error(e);
      setSyncStatus('⚠️ クラウド読み込みに失敗しました');
    }
  }

  async function syncToDrive() {
    if (!accessToken) return;
    setSyncStatus('☁️ Google Drive へ保存中...');
    try {
      const metadata = { name: DRIVE_FILE_NAME, mimeType: 'application/json' };
      const boundary = '-------314159265358979323846';
      const body =
        `--${boundary}\r\nContent-Type: application/json; charset=UTF-8\r\n\r\n` +
        JSON.stringify(metadata) +
        `\r\n--${boundary}\r\nContent-Type: application/json\r\n\r\n` +
        JSON.stringify(allData) +
        `\r\n--${boundary}--`;

      const url = driveFileId
        ? `https://www.googleapis.com/upload/drive/v3/files/${driveFileId}?uploadType=multipart`
        : 'https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart';
      const method = driveFileId ? 'PATCH' : 'POST';

      const res = await fetch(url, {
        method: method,
        headers: {
          Authorization: `Bearer ${accessToken}`,
          'Content-Type': `multipart/related; boundary="${boundary}"`
        },
        body: body
      });
      const result = await res.json();
      if (result.id) driveFileId = result.id;
      setSyncStatus(`✅ Google Drive と同期完了 (${new Date().toLocaleTimeString()})`);
    } catch (e) {
      console.error(e);
      setSyncStatus('⚠️ クラウド保存に失敗しました');
    }
  }

  // 初期化
  window.addEventListener('load', () => {
    initYearOptions();
    initGoogleDrive();
    render();
  });
</script>
</body>
</html>
