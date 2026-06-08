<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>智慧排課工具 · 個人化健身課表產生器</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700;900&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #f7f5f0;
  --surface: #ffffff;
  --surface2: #f0ede6;
  --border: #ddd9d0;
  --accent: #2d5a27;
  --accent2: #e8521a;
  --accent3: #1a6b8a;
  --text: #1a1a1a;
  --text-muted: #6b6560;
  --tag-bg: #eaf0e8;
  --tag-text: #2d5a27;
  --radius: 12px;
}
* { margin:0; padding:0; box-sizing:border-box; }
body { background: var(--bg); color: var(--text); font-family: 'Noto Sans TC', sans-serif; min-height: 100vh; }
 
nav {
  background: var(--surface); border-bottom: 1px solid var(--border);
  padding: 0 24px; display: flex; align-items: center;
  justify-content: space-between; height: 56px;
  position: sticky; top: 0; z-index: 100;
}
.nav-brand { font-family: 'DM Mono', monospace; font-weight: 500; font-size: 14px; color: var(--accent); letter-spacing: 0.05em; }
.nav-tag { font-size: 11px; background: var(--tag-bg); color: var(--tag-text); border-radius: 3px; padding: 2px 8px; font-family: 'DM Mono', monospace; }
 
.page { max-width: 860px; margin: 0 auto; padding: 40px 20px 80px; }
 
.hero { text-align: center; margin-bottom: 48px; }
.hero h1 { font-size: clamp(26px,5vw,42px); font-weight: 900; letter-spacing: -0.02em; line-height: 1.2; margin-bottom: 10px; }
.hero h1 span { color: var(--accent); }
.hero p { color: var(--text-muted); font-size: 14px; line-height: 1.7; }
 
/* ── PROXY SETUP BANNER ── */
.setup-banner {
  background: #fff8f0;
  border: 1.5px solid #f5a623;
  border-radius: var(--radius);
  padding: 20px 24px;
  margin-bottom: 24px;
  font-size: 13.5px;
  line-height: 1.7;
}
.setup-banner .setup-title {
  font-weight: 700; color: #c07000; margin-bottom: 8px;
  font-family: 'DM Mono', monospace; font-size: 12px; letter-spacing: 0.1em;
}
.setup-banner .proxy-input-row { display: flex; gap: 8px; margin-top: 10px; }
.setup-banner input {
  flex: 1; padding: 9px 12px; border: 1.5px solid var(--border);
  border-radius: 8px; font-family: 'Noto Sans TC', sans-serif; font-size: 13px;
  background: white;
}
.setup-banner input:focus { outline: none; border-color: #f5a623; }
.btn-save-proxy {
  padding: 9px 18px; background: #c07000; color: white; border: none;
  border-radius: 8px; font-family: 'Noto Sans TC', sans-serif;
  font-size: 13px; font-weight: 700; cursor: pointer;
}
.btn-save-proxy:hover { background: #a06000; }
.proxy-status { margin-top: 8px; font-size: 12px; }
.proxy-status.ok { color: #2d5a27; }
.proxy-status.err { color: #c0392b; }
 
.form-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 32px; margin-bottom: 24px; }
.form-section-title { font-family: 'DM Mono', monospace; font-size: 11px; letter-spacing: 0.15em; text-transform: uppercase; color: var(--accent); margin-bottom: 20px; padding-bottom: 10px; border-bottom: 1px solid var(--border); }
.form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
@media(max-width:600px){ .form-grid { grid-template-columns: 1fr; } }
.field { display: flex; flex-direction: column; gap: 6px; }
.field.full { grid-column: 1 / -1; }
label { font-size: 12px; font-weight: 700; color: var(--text-muted); letter-spacing: 0.04em; }
input[type=text], input[type=number], select, textarea {
  background: var(--bg); border: 1.5px solid var(--border); border-radius: 8px;
  padding: 10px 12px; font-family: 'Noto Sans TC', sans-serif; font-size: 14px;
  color: var(--text); transition: border-color 0.15s; width: 100%;
}
input:focus, select:focus, textarea:focus { outline: none; border-color: var(--accent); }
textarea { resize: vertical; min-height: 80px; line-height: 1.6; }
 
.check-grid { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 4px; }
.check-item {
  display: flex; align-items: center; gap: 6px;
  background: var(--bg); border: 1.5px solid var(--border); border-radius: 6px;
  padding: 6px 12px; cursor: pointer; font-size: 13px;
  transition: all 0.15s; user-select: none;
}
.check-item input { display: none; }
.check-item:has(input:checked) { background: var(--tag-bg); border-color: var(--accent); color: var(--accent); font-weight: 700; }
.check-item .icon { font-size: 15px; }
 
.btn-generate {
  width: 100%; padding: 16px; background: var(--accent); color: white; border: none;
  border-radius: var(--radius); font-family: 'Noto Sans TC', sans-serif;
  font-size: 16px; font-weight: 700; letter-spacing: 0.04em; cursor: pointer;
  transition: all 0.2s; display: flex; align-items: center; justify-content: center; gap: 10px;
}
.btn-generate:hover { background: #1e3f1b; transform: translateY(-1px); }
.btn-generate:disabled { background: #aaa; cursor: not-allowed; transform: none; }
.btn-generate .spinner { width: 18px; height: 18px; border: 2px solid rgba(255,255,255,0.3); border-top-color: white; border-radius: 50%; animation: spin 0.7s linear infinite; display: none; }
.btn-generate.loading .spinner { display: block; }
.btn-generate.loading .btn-text { opacity: 0.7; }
@keyframes spin { to { transform: rotate(360deg); } }
 
.error-box { background: #fff3f0; border: 1px solid #fca99a; border-radius: 8px; padding: 14px 16px; font-size: 13px; color: #c0392b; margin-top: 12px; display: none; }
 
#result-area { display: none; margin-top: 40px; animation: fadeUp 0.4s ease; }
@keyframes fadeUp { from { opacity:0; transform: translateY(12px); } to { opacity:1; transform:none; } }
 
.result-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 20px; flex-wrap: wrap; gap: 12px; }
.result-title { font-size: 20px; font-weight: 900; letter-spacing: -0.01em; }
.result-actions { display: flex; gap: 8px; }
.btn-sm { padding: 7px 14px; border-radius: 6px; font-size: 12px; font-weight: 700; cursor: pointer; border: 1.5px solid var(--border); background: var(--surface); color: var(--text); font-family: 'Noto Sans TC', sans-serif; transition: all 0.15s; }
.btn-sm:hover { border-color: var(--accent); color: var(--accent); }
 
.view-tabs { display: flex; gap: 4px; background: var(--surface2); border-radius: 8px; padding: 4px; margin-bottom: 20px; width: fit-content; }
.view-tab { padding: 7px 18px; border-radius: 6px; font-size: 13px; font-weight: 700; cursor: pointer; border: none; background: transparent; color: var(--text-muted); font-family: 'Noto Sans TC', sans-serif; transition: all 0.15s; }
.view-tab.active { background: var(--surface); color: var(--accent); box-shadow: 0 1px 4px rgba(0,0,0,0.1); }
 
#view-interactive { display: block; }
#view-text { display: none; }
 
.day-nav { display: flex; gap: 8px; margin-bottom: 20px; flex-wrap: wrap; }
.day-btn { flex: 1; min-width: 120px; padding: 12px 10px; border-radius: 8px; border: 1.5px solid var(--border); background: var(--surface); cursor: pointer; text-align: center; font-family: 'Noto Sans TC', sans-serif; transition: all 0.15s; }
.day-btn.active { border-color: var(--accent); background: var(--tag-bg); }
.day-btn .d-label { font-size: 10px; font-family: 'DM Mono', monospace; color: var(--text-muted); letter-spacing: 0.1em; }
.day-btn .d-title { font-size: 13px; font-weight: 700; margin-top: 2px; color: var(--text); }
.day-btn.active .d-title { color: var(--accent); }
.day-content { display: none; }
.day-content.active { display: block; animation: fadeUp 0.25s ease; }
 
.sec-header { display: flex; align-items: center; gap: 10px; margin: 24px 0 12px; }
.sec-dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }
.sec-header h3 { font-family: 'DM Mono', monospace; font-size: 11px; letter-spacing: 0.15em; text-transform: uppercase; color: var(--text-muted); }
.sec-header .mins { margin-left: auto; font-family: 'DM Mono', monospace; font-size: 11px; border: 1px solid var(--border); border-radius: 3px; padding: 2px 8px; color: var(--text-muted); }
 
.ex-cards { display: flex; flex-direction: column; gap: 10px; }
.ex-card { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 14px 16px; display: grid; grid-template-columns: 52px 1fr; gap: 14px; align-items: start; }
.ex-icon-box { width: 52px; height: 52px; background: var(--surface2); border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 26px; flex-shrink: 0; }
.ex-name { font-weight: 700; font-size: 14px; margin-bottom: 4px; }
.ex-desc { font-size: 12.5px; color: var(--text-muted); line-height: 1.6; }
.ex-tags { display: flex; flex-wrap: wrap; gap: 5px; margin-top: 6px; }
.ex-tag { font-size: 11px; padding: 2px 8px; border-radius: 3px; border: 1px solid; font-family: 'DM Mono', monospace; }
.ex-tag.warn { color: var(--accent2); border-color: var(--accent2); background: rgba(232,82,26,0.06); }
.ex-tag.qty { color: var(--accent3); border-color: var(--accent3); background: rgba(26,107,138,0.06); }
.ex-tag.equip { color: var(--accent); border-color: var(--accent); background: var(--tag-bg); }
 
.hiit-wrap { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; overflow: hidden; }
.hiit-table { width: 100%; border-collapse: collapse; font-size: 13px; }
.hiit-table thead { background: var(--surface2); }
.hiit-table th { padding: 8px 12px; text-align: left; font-size: 11px; font-family:'DM Mono',monospace; color: var(--text-muted); font-weight:400; border-bottom:1px solid var(--border); }
.hiit-table td { padding: 9px 12px; border-bottom: 1px solid var(--border); }
.hiit-table tr:last-child td { border-bottom: none; }
.hiit-table tr.hi-row { background: rgba(232,82,26,0.04); }
.phase { display: flex; align-items: center; gap: 5px; }
.phase-dot { width: 7px; height: 7px; border-radius: 50%; }
.phase-dot.hi { background: var(--accent2); }
.phase-dot.lo { background: var(--accent3); }
 
#view-text .text-output { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 24px; font-size: 13.5px; line-height: 1.9; white-space: pre-wrap; font-family: 'Noto Sans TC', sans-serif; color: var(--text); }
.copy-btn { margin-top: 10px; width: 100%; padding: 10px; border: 1.5px solid var(--border); background: var(--surface); border-radius: 8px; cursor: pointer; font-size: 13px; font-family: 'Noto Sans TC', sans-serif; font-weight: 700; color: var(--text-muted); transition: all 0.15s; }
.copy-btn:hover { border-color: var(--accent); color: var(--accent); }
 
footer { text-align: center; padding: 32px 20px; font-size: 11px; font-family: 'DM Mono', monospace; color: var(--text-muted); border-top: 1px solid var(--border); margin-top: 60px; letter-spacing: 0.05em; }
</style>
</head>
<body>
 
<nav>
  <span class="nav-brand">💪 FitPlanner</span>
  <span class="nav-tag">AI 個人化排課</span>
</nav>
 
<div class="page">
 
  <div class="hero">
    <h1>輸入你的狀況<br><span>AI 幫你排課表</span></h1>
    <p>填入身體條件、可用器材與時間，即時生成個人化健身課表<br>由 Claude AI 擔任你的私人教練</p>
  </div>
 
  <!-- ── PROXY SETUP ── -->
  <div class="setup-banner">
    <div class="setup-title">⚙ 第一次使用設定 — 填入你的 Cloudflare Worker 網址</div>
    <div>將你的 Cloudflare Worker proxy 網址貼在下方，之後就不需要再填（儲存在瀏覽器中）。</div>
    <div class="proxy-input-row">
      <input type="text" id="proxy-url" placeholder="https://claude-proxy.你的帳號.workers.dev">
      <button class="btn-save-proxy" onclick="saveProxy()">儲存</button>
    </div>
    <div class="proxy-status" id="proxy-status"></div>
  </div>
 
  <!-- ── FORM ── -->
  <div class="form-card">
    <div class="form-section-title">👤 訓練者資訊</div>
    <div class="form-grid">
      <div class="field">
        <label>訓練模式</label>
        <select id="mode">
          <option value="solo">個人訓練</option>
          <option value="couple" selected>雙人訓練</option>
          <option value="group">小組訓練（3人以上）</option>
        </select>
      </div>
      <div class="field">
        <label>每週訓練天數</label>
        <select id="days-per-week">
          <option value="2">每週 2 天</option>
          <option value="3" selected>每週 3 天</option>
          <option value="4">每週 4 天</option>
          <option value="5">每週 5 天</option>
        </select>
      </div>
      <div class="field">
        <label>每次訓練時間（分鐘）</label>
        <select id="duration">
          <option value="30">30 分鐘</option>
          <option value="45">45 分鐘</option>
          <option value="60" selected>60 分鐘</option>
          <option value="90">90 分鐘</option>
        </select>
      </div>
      <div class="field">
        <label>主要訓練目標</label>
        <select id="goal">
          <option value="減重燃脂" selected>減重燃脂</option>
          <option value="增肌塑形">增肌塑形</option>
          <option value="心肺提升">心肺提升</option>
          <option value="功能性體能">功能性體能</option>
          <option value="術後復健">術後復健/低衝擊</option>
        </select>
      </div>
      <div class="field full">
        <label>訓練者 A 的身體狀況</label>
        <textarea id="person-a" placeholder="例如：女性、38歲、有規律運動習慣、腹部開過3次手術、容易腰酸、壺鈴可用4kg"></textarea>
      </div>
      <div class="field full" id="person-b-field">
        <label>訓練者 B 的身體狀況</label>
        <textarea id="person-b" placeholder="例如：女性、30歲、有運動基礎但目前不規律、糖尿病前期、高血脂、多囊性卵巢、腳踝容易扭傷"></textarea>
      </div>
    </div>
  </div>
 
  <div class="form-card">
    <div class="form-section-title">🏋 現有器材（可複選）</div>
    <div class="check-grid" id="equipment-grid">
      <label class="check-item"><input type="checkbox" value="瑜伽墊" checked><span class="icon">🧘</span>瑜伽墊</label>
      <label class="check-item"><input type="checkbox" value="跑步機" checked><span class="icon">🏃</span>跑步機</label>
      <label class="check-item"><input type="checkbox" value="壺鈴（4kg）" checked><span class="icon">🏋</span>壺鈴 4kg</label>
      <label class="check-item"><input type="checkbox" value="壺鈴（6kg）" checked><span class="icon">🏋</span>壺鈴 6kg</label>
      <label class="check-item"><input type="checkbox" value="壺鈴（8kg）"><span class="icon">🏋</span>壺鈴 8kg</label>
      <label class="check-item"><input type="checkbox" value="翹臀圈（阻力帶）" checked><span class="icon">⭕</span>翹臀圈</label>
      <label class="check-item"><input type="checkbox" value="長條彈力帶" checked><span class="icon">〰️</span>長條彈力帶</label>
      <label class="check-item"><input type="checkbox" value="抗力球（大）" checked><span class="icon">🔵</span>抗力球（大）</label>
      <label class="check-item"><input type="checkbox" value="皮拉提斯球（小）" checked><span class="icon">🟢</span>皮拉提斯球</label>
      <label class="check-item"><input type="checkbox" value="藥球" checked><span class="icon">⚫</span>藥球</label>
      <label class="check-item"><input type="checkbox" value="綁腿沙袋" checked><span class="icon">🦵</span>綁腿沙袋</label>
      <label class="check-item"><input type="checkbox" value="啞鈴"><span class="icon">🏋</span>啞鈴</label>
      <label class="check-item"><input type="checkbox" value="TRX懸吊帶"><span class="icon">🪢</span>TRX</label>
      <label class="check-item"><input type="checkbox" value="椅子/板凳"><span class="icon">🪑</span>椅子/板凳</label>
      <label class="check-item"><input type="checkbox" value="無器材（徒手）"><span class="icon">✋</span>徒手訓練</label>
    </div>
    <div class="field" style="margin-top:14px">
      <label>其他器材</label>
      <input type="text" id="extra-equip" placeholder="例如：有健身房機械、游泳池...">
    </div>
  </div>
 
  <div class="form-card">
    <div class="form-section-title">⚙️ 訓練偏好</div>
    <div class="form-grid">
      <div class="field">
        <label>訓練風格</label>
        <select id="style">
          <option value="循環訓練Circuit" selected>循環訓練 Circuit</option>
          <option value="超級組Superset">超級組 Superset</option>
          <option value="傳統直組">傳統直組</option>
          <option value="雙人合作互動">雙人合作互動優先</option>
          <option value="HIIT間歇為主">HIIT 間歇為主</option>
        </select>
      </div>
      <div class="field">
        <label>體能水平</label>
        <select id="level">
          <option value="初學者">初學者</option>
          <option value="中級" selected>中級（有基礎）</option>
          <option value="進階">進階</option>
        </select>
      </div>
      <div class="field full">
        <label>特別備註</label>
        <textarea id="notes" placeholder="例如：不想做跳躍動作、希望有很多雙人互動、特別想加強臀部..."></textarea>
      </div>
    </div>
  </div>
 
  <button class="btn-generate" id="gen-btn" onclick="generate()">
    <div class="spinner"></div>
    <span class="btn-text">✨ 生成我的專屬課表</span>
  </button>
  <div class="error-box" id="error-box"></div>
 
  <!-- ── RESULT ── -->
  <div id="result-area">
    <div class="result-header">
      <div class="result-title" id="plan-title">📋 你的專屬課表</div>
      <div class="result-actions">
        <button class="btn-sm" onclick="window.print()">🖨 列印</button>
        <button class="btn-sm" onclick="generate()">🔄 重新生成</button>
      </div>
    </div>
    <div class="view-tabs">
      <button class="view-tab active" onclick="switchView('interactive',this)">🗓 互動課表</button>
      <button class="view-tab" onclick="switchView('text',this)">📝 純文字版</button>
    </div>
    <div id="view-interactive">
      <div class="day-nav" id="day-nav"></div>
      <div id="day-contents"></div>
    </div>
    <div id="view-text">
      <div class="text-output" id="text-output"></div>
      <button class="copy-btn" onclick="copyText()">📋 複製全部文字</button>
    </div>
  </div>
 
</div>
 
<footer>
  FitPlanner · Powered by Claude AI · 課表僅供參考，請依個人身體狀況調整
</footer>
 
<script>
// ── PROXY 設定（存 localStorage）──
const PROXY_KEY = 'fitplanner_proxy_url';
 
window.addEventListener('DOMContentLoaded', () => {
  const saved = localStorage.getItem(PROXY_KEY);
  if (saved) {
    document.getElementById('proxy-url').value = saved;
    document.getElementById('proxy-status').textContent = '✅ 已設定：' + saved;
    document.getElementById('proxy-status').className = 'proxy-status ok';
  }
  document.getElementById('mode').addEventListener('change', function() {
    document.getElementById('person-b-field').style.display =
      (this.value === 'couple' || this.value === 'group') ? 'flex' : 'none';
  });
});
 
function saveProxy() {
  const url = document.getElementById('proxy-url').value.trim();
  if (!url.startsWith('https://')) {
    document.getElementById('proxy-status').textContent = '❌ 請輸入完整網址（https://...）';
    document.getElementById('proxy-status').className = 'proxy-status err';
    return;
  }
  localStorage.setItem(PROXY_KEY, url);
  document.getElementById('proxy-status').textContent = '✅ 已儲存！下次開啟此頁面不需要重新填寫。';
  document.getElementById('proxy-status').className = 'proxy-status ok';
}
 
function getProxy() {
  return localStorage.getItem(PROXY_KEY) || document.getElementById('proxy-url').value.trim();
}
 
// ── GENERATE ──
function getChecked(id) {
  return [...document.querySelectorAll(`#${id} input:checked`)].map(i => i.value);
}
 
async function generate() {
  const proxyUrl = getProxy();
  if (!proxyUrl) {
    showError('❌ 請先填入 Cloudflare Worker 網址並儲存');
    return;
  }
 
  const equipment = getChecked('equipment-grid');
  const extra = document.getElementById('extra-equip').value.trim();
  const allEquip = extra ? [...equipment, extra] : equipment;
 
  const prompt = buildPrompt({
    mode: document.getElementById('mode').value,
    daysPerWeek: document.getElementById('days-per-week').value,
    duration: document.getElementById('duration').value,
    goal: document.getElementById('goal').value,
    personA: document.getElementById('person-a').value,
    personB: document.getElementById('person-b').value,
    equipment: allEquip,
    style: document.getElementById('style').value,
    level: document.getElementById('level').value,
    notes: document.getElementById('notes').value,
  });
 
  setLoading(true);
  clearError();
 
  try {
    const response = await fetch(proxyUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 4000,
        messages: [{ role: 'user', content: prompt }]
      })
    });
 
    if (!response.ok) {
      const err = await response.json().catch(() => ({}));
      throw new Error(err.error?.message || `Proxy 回應錯誤 ${response.status}，請確認 Worker 網址是否正確`);
    }
 
    const data = await response.json();
    const text = data.content?.map(b => b.text || '').join('') || '';
    let parsed;
    try {
      const clean = text.replace(/```json|```/g, '').trim();
      parsed = JSON.parse(clean);
    } catch(e) {
      throw new Error('AI 回應格式有誤，請重試一次');
    }
 
    renderResult(parsed);
  } catch(e) {
    showError('❌ ' + e.message);
  } finally {
    setLoading(false);
  }
}
 
// ── PROMPT ──
function buildPrompt(p) {
  return `你是一位擁有 NASM-CPT 認證的專業健身教練。請根據以下條件生成一份完整的健身課表，並以 JSON 格式回傳（不要加任何說明文字，只回傳 JSON）。
 
【訓練條件】
- 訓練模式：${p.mode}
- 每週訓練天數：${p.daysPerWeek} 天
- 每次時間：${p.duration} 分鐘
- 主要目標：${p.goal}
- 訓練風格：${p.style}
- 體能水平：${p.level}
- 訓練者A：${p.personA || '未填寫'}
- 訓練者B：${p.personB || '無'}
- 可用器材：${p.equipment.join('、')}
- 特別備註：${p.notes || '無'}
 
【JSON 格式要求】
請回傳以下格式（days 陣列長度 = 訓練天數）：
 
{
  "planTitle": "課表名稱（中文，有創意）",
  "planSummary": "一句話說明課表設計邏輯",
  "timeBreakdown": { "warmup": 暖身分鐘, "main": 主訓練分鐘, "cardio": 有氧分鐘, "stretch": 伸展分鐘 },
  "days": [
    {
      "dayLabel": "DAY 1",
      "weekday": "週一",
      "focus": "訓練重點",
      "warmup": [ { "name": "動作名", "icon": "emoji", "duration": "時間", "desc": "說明", "warning": "注意事項或空字串" } ],
      "main": [ { "name": "動作名", "icon": "emoji", "sets": "組數×次數", "equipment": "器材", "desc": "白話說明", "warning": "注意或替代（或空字串）", "personA": "A的規格", "personB": "B的規格" } ],
      "hiit": [ { "time": "時間區間", "phase": "low或high", "speed": "速度", "incline": "坡度" } ],
      "stretch": [ { "name": "伸展動作", "icon": "emoji", "duration": "時間", "tip": "要領" } ]
    }
  ],
  "textVersion": "純文字完整課表，繁體中文，格式清楚，可直接複製傳給別人"
}
 
重要：所有說明用繁體中文白話文，warning 要針對訓練者身體狀況給具體安全提醒，若無跑步機則 hiit 改為其他有氧方式。`;
}
 
// ── RENDER ──
function renderResult(data) {
  document.getElementById('text-output').textContent = data.textVersion || '';
  document.getElementById('plan-title').textContent = '📋 ' + (data.planTitle || '你的專屬課表');
 
  const dayNav = document.getElementById('day-nav');
  const dayContents = document.getElementById('day-contents');
  dayNav.innerHTML = '';
  dayContents.innerHTML = '';
 
  (data.days || []).forEach((day, i) => {
    const btn = document.createElement('div');
    btn.className = 'day-btn' + (i === 0 ? ' active' : '');
    btn.innerHTML = `<div class="d-label">${day.dayLabel} · ${day.weekday}</div><div class="d-title">${day.focus}</div>`;
    btn.onclick = () => switchDay(i);
    dayNav.appendChild(btn);
 
    const content = document.createElement('div');
    content.className = 'day-content' + (i === 0 ? ' active' : '');
    content.id = 'dc-' + i;
    content.innerHTML = buildDayHTML(day, data.timeBreakdown || {});
    dayContents.appendChild(content);
  });
 
  document.getElementById('result-area').style.display = 'block';
  setTimeout(() => document.getElementById('result-area').scrollIntoView({ behavior: 'smooth' }), 100);
}
 
function buildDayHTML(day, tb) {
  let h = '';
 
  // 暖身
  h += sectionHeader('#2d5a27', '動態暖身', tb.warmup);
  h += '<div class="ex-cards">';
  (day.warmup||[]).forEach(ex => {
    h += exCard(ex.icon||'🏃', '', ex.name, ex.desc, [
      {cls:'qty', text: ex.duration},
      ex.warning ? {cls:'warn', text:'⚠ '+ex.warning} : null
    ]);
  });
  h += '</div>';
 
  // 主訓練
  h += sectionHeader('#e8521a', '主要肌力訓練', tb.main);
  h += '<div class="ex-cards">';
  (day.main||[]).forEach((ex, i) => {
    h += exCard(ex.icon||'💪', '#fff3f0', `${String(i+1).padStart(2,'0')} ${ex.name}`, ex.desc, [
      {cls:'qty', text:'× '+ex.sets},
      ex.equipment ? {cls:'equip', text: ex.equipment} : null,
      ex.personA ? {cls:'', text:'A: '+ex.personA, style:'color:#8b5cf6;border-color:#8b5cf6;background:rgba(139,92,246,0.06)'} : null,
      ex.personB ? {cls:'', text:'B: '+ex.personB, style:'color:#1a6b8a;border-color:#1a6b8a;background:rgba(26,107,138,0.06)'} : null,
      ex.warning ? {cls:'warn', text:'⚠ '+ex.warning} : null,
    ]);
  });
  h += '</div>';
 
  // HIIT
  if (day.hiit && day.hiit.length) {
    h += sectionHeader('#1a6b8a', '有氧燃脂', tb.cardio);
    h += '<div class="hiit-wrap"><table class="hiit-table"><thead><tr><th>時間</th><th>強度</th><th>速度</th><th>坡度</th></tr></thead><tbody>';
    day.hiit.forEach(r => {
      const hi = r.phase === 'high';
      h += `<tr class="${hi?'hi-row':''}"><td>${r.time}</td><td><div class="phase"><div class="phase-dot ${hi?'hi':'lo'}"></div>${hi?'高強度':'低強度'}</div></td><td>${r.speed}</td><td>${r.incline}</td></tr>`;
    });
    h += '</tbody></table></div>';
  }
 
  // 伸展
  h += sectionHeader('#8b5cf6', '靜態伸展', tb.stretch);
  h += '<div class="ex-cards">';
  (day.stretch||[]).forEach(ex => {
    h += exCard(ex.icon||'🧘', '#f5f0ff', ex.name, ex.tip, [{cls:'qty', text: ex.duration}]);
  });
  h += '</div>';
 
  return h;
}
 
function sectionHeader(color, title, mins) {
  return `<div class="sec-header"><div class="sec-dot" style="background:${color}"></div><h3>${title}</h3><span class="mins">${mins||'?'} min</span></div>`;
}
 
function exCard(icon, bg, name, desc, tags) {
  const tagHTML = (tags||[]).filter(Boolean).map(t =>
    `<span class="ex-tag ${t.cls||''}" ${t.style?`style="${t.style}"`:''}>${t.text}</span>`
  ).join('');
  return `<div class="ex-card">
    <div class="ex-icon-box" ${bg?`style="background:${bg}"`:''}>${icon}</div>
    <div class="ex-body">
      <div class="ex-name">${name}</div>
      <div class="ex-desc">${desc}</div>
      <div class="ex-tags">${tagHTML}</div>
    </div>
  </div>`;
}
 
// ── UI HELPERS ──
function switchDay(idx) {
  document.querySelectorAll('.day-btn').forEach((b,i) => b.classList.toggle('active', i===idx));
  document.querySelectorAll('.day-content').forEach((c,i) => c.classList.toggle('active', i===idx));
}
 
function switchView(v, btn) {
  document.querySelectorAll('.view-tab').forEach(t => t.classList.remove('active'));
  btn.classList.add('active');
  document.getElementById('view-interactive').style.display = v==='interactive' ? 'block' : 'none';
  document.getElementById('view-text').style.display = v==='text' ? 'block' : 'none';
}
 
function copyText() {
  const text = document.getElementById('text-output').textContent;
  navigator.clipboard.writeText(text).then(() => {
    const btn = document.querySelector('.copy-btn');
    btn.textContent = '✅ 已複製！';
    setTimeout(() => btn.textContent = '📋 複製全部文字', 2000);
  });
}
 
function setLoading(on) {
  const btn = document.getElementById('gen-btn');
  btn.disabled = on;
  btn.classList.toggle('loading', on);
  btn.querySelector('.btn-text').textContent = on ? 'AI 正在設計課表中...' : '✨ 生成我的專屬課表';
}
 
function showError(msg) {
  const box = document.getElementById('error-box');
  box.textContent = msg;
  box.style.display = 'block';
}
 
function clearError() {
  document.getElementById('error-box').style.display = 'none';
}
</script>
</body>
</html>
