<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>סגירת חשבונות ובדיקת אבטחת מנויים</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Heebo:wght@400;500;600;700;800&display=swap');
    body {
      font-family: 'Heebo', sans-serif;
      background-color: #0b1120;
      color: #e2e8f0;
    }
    .card {
      background-color: #111827;
      border: 1px solid #1f2937;
    }
    .badge-ok {
      background-color: rgba(16, 185, 129, 0.15);
      color: #34d399;
      border: 1px solid rgba(16, 185, 129, 0.3);
    }
    .badge-warn {
      background-color: rgba(245, 158, 11, 0.15);
      color: #fbbf24;
      border: 1px solid rgba(245, 158, 11, 0.3);
    }
    .badge-risk {
      background-color: rgba(239, 68, 68, 0.16);
      color: #f87171;
      border: 1px solid rgba(239, 68, 68, 0.35);
    }
    @media print {
      body { background: #ffffff !important; color: #000000 !important; }
      .no-print { display: none !important; }
      .card { background: #ffffff !important; border: 1px solid #cbd5e1 !important; color: #000000 !important; }
      .text-white, .text-slate-200, .text-slate-300, .text-slate-400 { color: #0f172a !important; }
      .bg-slate-900\/90, .bg-slate-950 { background: #f8fafc !important; border-color: #cbd5e1 !important; }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Sticky Header -->
  <header class="border-b border-slate-800 bg-slate-900/95 backdrop-blur sticky top-0 z-30 no-print">
    <div class="max-w-3xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2.5 min-w-0">
        <span class="text-xl">🛡️</span>
        <h1 class="text-base sm:text-lg font-bold text-white truncate">סגירת חשבונות ובדיקת אבטחת מנויים</h1>
      </div>
      <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
        <span id="statusBadge" class="px-2.5 py-1 rounded-full text-xs font-medium badge-warn">ממתין לאישור</span>
        <button id="toggleSetupBtn" onclick="toggleSetupPanel()" class="hidden px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-sky-300 text-xs border border-slate-700 cursor-pointer">
          פרטי אישור וסריקה
        </button>
        <button onclick="resetAll()" class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-red-950/60 text-slate-300 text-xs border border-slate-700 cursor-pointer">
          איפוס
        </button>
      </div>
    </div>
  </header>

  <main id="mainContainer" class="max-w-3xl mx-auto px-4 py-5 w-full space-y-5 flex-1 flex flex-col">

    <!-- 1. One-Click Client Approval -->
    <section id="section-approval" class="card rounded-2xl p-4 sm:p-5 border-r-4 border-r-sky-500 space-y-3 order-1">
      <div class="flex items-center justify-between gap-2">
        <h2 class="text-base font-bold text-white">1. אישור לקוח</h2>
        <span id="dateDisplay" class="text-xs font-mono bg-slate-950 border border-slate-800 px-2.5 py-1 rounded-lg text-sky-300">
          תאריך: --/--/----
        </span>
      </div>

      <div id="approvalForm" class="grid grid-cols-1 sm:grid-cols-12 gap-2.5 no-print">
        <div class="sm:col-span-4">
          <input type="text" id="clientName" placeholder="שם מלא / שם העסק *" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3 py-2.5 text-sm text-white focus:outline-none focus:border-sky-500" />
        </div>
        <div class="sm:col-span-3">
          <input type="text" id="clientId" placeholder="ת.ז. / ח.פ. *" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3 py-2.5 text-sm text-white focus:outline-none focus:border-sky-500" />
        </div>
        <div class="sm:col-span-3">
          <input type="tel" id="clientPhone" placeholder="טלפון *" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3 py-2.5 text-sm text-white focus:outline-none focus:border-sky-500" />
        </div>
        <div class="sm:col-span-2">
          <button onclick="approveClient()" class="w-full h-full py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-sm font-bold transition cursor-pointer">
            אישור
          </button>
        </div>
      </div>

      <div id="approvedBanner" class="hidden bg-emerald-950/30 border border-emerald-500/30 rounded-xl p-3 text-xs text-emerald-300 flex items-center justify-between gap-2">
        <span id="approvedText">מאושר</span>
        <button onclick="editApproval()" class="underline text-sky-300 font-semibold shrink-0 no-print cursor-pointer">ערוך</button>
      </div>
      <p id="formError" class="text-xs text-rose-400 hidden no-print">נא למלא שם, תעודת זהות וטלפון וללחוץ על "אישור".</p>
    </section>

    <!-- 2. Local File Scan & Connected Permissions -->
    <section id="section-scan" class="card rounded-2xl p-4 sm:p-5 space-y-4 no-print order-2">
      <div>
        <h2 class="text-base font-bold text-white">2. סריקה מקומית של קבצים וגישות</h2>
        <p class="text-xs text-slate-400 mt-0.5">
          העלה קובץ ייצוא מהדפדפן או ממנהל סיסמאות (CSV / HTML / EML) — הסריקה מתבצעת מקומית במכשיר בלבד, ללא שמירת סיסמאות וללא גישה לחשבונות חיצוניים.
        </p>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
        <label class="flex items-center justify-center gap-2 py-2.5 px-3 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs sm:text-sm font-bold cursor-pointer transition text-center">
          <span>📂 סרוק קובץ ייצוא (CSV / HTML / EML)</span>
          <input type="file" id="autoScanFile" accept=".csv,.html,.htm,.eml,.txt,.json" multiple onchange="handleAutoScanUpload(event)" class="hidden" />
        </label>

        <button onclick="copyGmailFilter()" class="py-2.5 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-sky-300 border border-slate-700 text-xs sm:text-sm font-semibold transition cursor-pointer">
          ✉️ העתק חיפוש הודעות הרשמה במייל
        </button>
      </div>

      <div id="scanFeedback" class="hidden text-xs text-emerald-300 bg-emerald-950/30 border border-emerald-500/30 rounded-xl p-2.5"></div>

      <div class="pt-2 border-t border-slate-800/80">
        <div class="text-xs font-semibold text-slate-300 mb-2">בדיקת הרשאות מחוברות בלחיצה ישירה:</div>
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-xs">
          <a href="https://myaccount.google.com/permissions" target="_blank" rel="noopener" class="p-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-800 text-center text-sky-300 font-medium">
            גישות Google ↗
          </a>
          <a href="https://passwords.google.com/" target="_blank" rel="noopener" class="p-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-800 text-center text-sky-300 font-medium">
            סיסמאות שמורות ↗
          </a>
          <a href="https://www.facebook.com/settings?tab=applications" target="_blank" rel="noopener" class="p-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-800 text-center text-sky-300 font-medium">
            חיבורי Facebook ↗
          </a>
          <a href="https://haveibeenpwned.com/" target="_blank" rel="noopener" class="p-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-800 text-center text-emerald-300 font-medium">
            בדיקת דליפות ↗
          </a>
        </div>
      </div>
    </section>

    <!-- 3. Closure List -->
    <section id="section-closure" class="card rounded-2xl p-4 sm:p-5 space-y-3.5 order-3">
      <div class="flex flex-wrap items-center justify-between gap-2">
        <div>
          <h2 class="text-base font-bold text-white">3. לסגירה</h2>
          <p class="text-xs text-slate-400">רשימת האתרים, החשבונות והמנויים — בחר מה לסגור בלחיצה אחת.</p>
        </div>
        <span id="openCountBadge" class="px-2.5 py-1 rounded-full text-xs font-semibold bg-slate-800 text-amber-300 border border-slate-700 shrink-0">
          0 ממתינים לסגירה
        </span>
      </div>

      <!-- Manual Add Input -->
      <div class="space-y-2 no-print">
        <input type="text" id="newServiceInput" placeholder="הוסף אתר, חשבון או מנוי (לדוגמה: נטפליקס / אתר קניות ישן)" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-sky-500" />
        <button onclick="addManualAccount()" class="w-full py-2.5 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-sm font-bold transition cursor-pointer">
          + הוסף לרשימה
        </button>
      </div>

      <!-- Items List -->
      <div id="closureList" class="space-y-2.5 pt-1"></div>

      <!-- Export & Share Actions Bar -->
      <div class="pt-3 border-t border-slate-800/80 grid grid-cols-1 sm:grid-cols-3 gap-2 no-print">
        <button onclick="exportClientReport()" class="py-2.5 px-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold transition cursor-pointer">
          📄 הורד דוח סיכום (HTML)
        </button>
        <button onclick="exportCsvList()" class="py-2.5 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-sky-300 border border-slate-700 text-xs font-bold transition cursor-pointer">
          📊 ייצוא לאקסל (CSV)
        </button>
        <button onclick="shareSummaryText()" class="py-2.5 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-emerald-300 border border-slate-700 text-xs font-bold transition cursor-pointer">
          📋 העתק סיכום ל-WhatsApp
        </button>
      </div>
    </section>

    <!-- 3B. Password & Subscription Security Checker -->
    <section id="section-passwords" class="card rounded-2xl p-4 sm:p-5 border-r-4 border-r-amber-500 space-y-3.5 order-4 no-print">
      <div class="flex flex-wrap items-center justify-between gap-2">
        <div>
          <h2 class="text-base font-bold text-white">🔐 בוחן סיסמאות וסיכוני אבטחה למנויים</h2>
          <p class="text-xs text-slate-400">
            בדיקה מקומית בלבד (ללא שמירה וללא שליחה החוצה): מזהה מנויים וחשבונות שדורשים החלפת סיסמה או סיסמה חלשה/חוזרת.
          </p>
        </div>
        <span id="pwRiskBadge" class="px-2.5 py-1 rounded-full text-xs font-semibold badge-risk shrink-0">
          0 מנויים דורשים החלפת סיסמה
        </span>
      </div>

      <!-- Local Password Strength Tester -->
      <div class="bg-slate-900/90 border border-slate-800 rounded-xl p-3 space-y-2">
        <label class="block text-xs font-semibold text-slate-300">בדיקת חוזק סיסמה מקומית (נבדק בזיכרון הדפדפן בלבד):</label>
        <div class="flex flex-col sm:flex-row gap-2">
          <input type="password" id="pwTestInput" oninput="evaluatePasswordInput()" placeholder="הקלד סיסמה לבדיקה..." class="flex-1 bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white focus:outline-none focus:border-amber-500" />
          <button type="button" onclick="togglePwVisibility()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs text-slate-200 border border-slate-700 cursor-pointer">
            הצג / הסתר
          </button>
        </div>
        <div id="pwEvalResult" class="text-xs text-slate-400">הזן סיסמה כדי לבדוק אורך, תווים וסיכון שימוש חוזר.</div>
      </div>

      <!-- Subscriptions Requiring Password Change -->
      <div id="passwordRiskList" class="space-y-2"></div>
    </section>

    <!-- 4. Official Deletion Request Template -->
    <section id="section-letter" class="card rounded-2xl p-4 sm:p-5 space-y-3 order-5">
      <div class="flex items-center justify-between gap-2">
        <div>
          <h2 class="text-base font-bold text-white">4. תבנית פנייה מוכנה למחיקת פרטים</h2>
          <p class="text-xs text-slate-400">מתמלאת אוטומטית עם פרטי האישור שלמעלה — מוכנה להעתקה ושליחה לשירות הלקוחות.</p>
        </div>
        <button onclick="copyDeletionText()" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold shrink-0 transition cursor-pointer no-print">
          העתק נוסח פנייה
        </button>
      </div>

      <textarea id="deletionLetterBox" rows="6" class="w-full bg-slate-950 border border-slate-800 rounded-xl p-3 text-xs sm:text-sm text-slate-200 leading-relaxed focus:outline-none"></textarea>
    </section>

  </main>

  <script>
    const STORAGE_KEY = 'fast_account_closure_dist_v1';

    function getToday() {
      const d = new Date();
      return `${String(d.getDate()).padStart(2, '0')}/${String(d.getMonth() + 1).padStart(2, '0')}/${d.getFullYear()}`;
    }

    const STARTER_ACCOUNTS = [
      { id: 1, name: 'מנוי סטרימינג / אפליקציה ישנה (לדוגמה)', source: 'רשימת התחלה', closed: false, passwordRisk: true, passwordUpdated: false, riskReason: 'מנוי או חשבון קיים — מומלץ לאמת סיסמה ייחודית' },
      { id: 2, name: 'אתר קניות ישן (לדוגמה)', source: 'רשימת התחלה', closed: false, passwordRisk: true, passwordUpdated: false, riskReason: 'חשש לשימוש חוזר בסיסמה ישנה' },
      { id: 3, name: 'ניוזלטר / דיוור ישן', source: 'רשימת התחלה', closed: false, passwordRisk: false, passwordUpdated: true, riskReason: '' }
    ];

    const DEFAULT_DATA = {
      client: {
        approved: false,
        name: '',
        idNumber: '',
        phone: '',
        date: getToday()
      },
      setupCollapsedAfterApproval: false,
      accounts: STARTER_ACCOUNTS
    };

    let data = loadData();
    let seenPasswordHashes = new Set();

    function loadData() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          parsed.client.date = parsed.client.date || getToday();
          return parsed;
        }
      } catch (e) {}
      return JSON.parse(JSON.stringify(DEFAULT_DATA));
    }

    function saveData() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
      } catch (e) {}
    }

    function resetAll() {
      data = JSON.parse(JSON.stringify(DEFAULT_DATA));
      data.client.date = getToday();
      seenPasswordHashes.clear();
      saveData();
      renderAll();
    }

    function approveClient() {
      const name = document.getElementById('clientName').value.trim();
      const idNumber = document.getElementById('clientId').value.trim();
      const phone = document.getElementById('clientPhone').value.trim();
      const err = document.getElementById('formError');

      if (!name || !idNumber || !phone) {
        err.classList.remove('hidden');
        return;
      }

      err.classList.add('hidden');
      data.client = {
        approved: true,
        name,
        idNumber,
        phone,
        date: getToday()
      };
      data.setupCollapsedAfterApproval = true;
      saveData();
      renderAll();

      const closureEl = document.getElementById('section-closure');
      if (closureEl) {
        closureEl.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    function editApproval() {
      data.client.approved = false;
      data.setupCollapsedAfterApproval = false;
      saveData();
      renderAll();
    }

    function toggleSetupPanel() {
      data.setupCollapsedAfterApproval = !data.setupCollapsedAfterApproval;
      saveData();
      applyLayoutOrder();
    }

    function applyLayoutOrder() {
      const approvalSec = document.getElementById('section-approval');
      const scanSec = document.getElementById('section-scan');
      const closureSec = document.getElementById('section-closure');
      const pwSec = document.getElementById('section-passwords');
      const letterSec = document.getElementById('section-letter');
      const toggleBtn = document.getElementById('toggleSetupBtn');

      if (data.client.approved && data.setupCollapsedAfterApproval) {
        closureSec.style.order = '1';
        pwSec.style.order = '2';
        letterSec.style.order = '3';
        approvalSec.classList.add('hidden');
        scanSec.classList.add('hidden');
        toggleBtn.classList.remove('hidden');
      } else {
        approvalSec.classList.remove('hidden');
        scanSec.classList.remove('hidden');
        approvalSec.style.order = '1';
        scanSec.style.order = '2';
        closureSec.style.order = '3';
        pwSec.style.order = '4';
        letterSec.style.order = '5';
        toggleBtn.classList.toggle('hidden', !data.client.approved);
      }
    }

    function renderApproval() {
      const dateStr = data.client.date || getToday();
      document.getElementById('dateDisplay').textContent = `תאריך: ${dateStr}`;
      document.getElementById('clientName').value = data.client.name || '';
      document.getElementById('clientId').value = data.client.idNumber || '';
      document.getElementById('clientPhone').value = data.client.phone || '';

      const badge = document.getElementById('statusBadge');
      const form = document.getElementById('approvalForm');
      const banner = document.getElementById('approvedBanner');
      const text = document.getElementById('approvedText');

      if (data.client.approved) {
        badge.textContent = 'מאושר ✓';
        badge.className = 'px-2.5 py-1 rounded-full text-xs font-medium badge-ok';
        form.classList.add('hidden');
        banner.classList.remove('hidden');
        text.textContent = `מאושר: ${data.client.name} | ת.ז./ח.פ.: ${data.client.idNumber} | טל': ${data.client.phone} | ${dateStr}`;
      } else {
        badge.textContent = 'ממתין לאישור';
        badge.className = 'px-2.5 py-1 rounded-full text-xs font-medium badge-warn';
        form.classList.remove('hidden');
        banner.classList.add('hidden');
      }
    }

    function isLikelySubscriptionOrAccount(label) {
      const lower = label.toLowerCase();
      return ['מנוי', 'subscription', 'play', 'tiktok', 'squarespace', 'supabase', 'openai', 'chatgpt', 'make', 'zapier', 'aliexpress', 'buyme', 'netflix', 'spotify', 'icloud', 'apple', 'google'].some(k => lower.includes(k));
    }

    function addManualAccount() {
      const input = document.getElementById('newServiceInput');
      const val = input.value.trim();
      if (!val) return;
      const needsPwCheck = isLikelySubscriptionOrAccount(val);
      addUniqueAccount(val, 'הזנה ידנית', needsPwCheck, needsPwCheck ? 'מומלץ לוודא סיסמה חזקה וייחודית' : '');
      input.value = '';
      saveData();
      renderList();
      renderPasswordRisks();
    }

    function addUniqueAccount(name, source, passwordRisk = false, riskReason = '') {
      const clean = name.trim();
      if (!clean) return;
      const existing = data.accounts.find(a => a.name.toLowerCase() === clean.toLowerCase());
      if (!existing) {
        data.accounts.unshift({
          id: Date.now() + Math.random(),
          name: clean,
          source,
          closed: false,
          passwordRisk,
          passwordUpdated: !passwordRisk,
          riskReason
        });
      } else if (passwordRisk) {
        existing.passwordRisk = true;
        existing.passwordUpdated = false;
        if (riskReason) existing.riskReason = riskReason;
      }
    }

    function toggleClosed(id) {
      const item = data.accounts.find(a => a.id === id);
      if (item) item.closed = !item.closed;
      saveData();
      renderList();
      renderPasswordRisks();
    }

    function markPasswordUpdated(id) {
      const item = data.accounts.find(a => a.id === id);
      if (item) {
        item.passwordUpdated = true;
        item.passwordRisk = false;
      }
      saveData();
      renderList();
      renderPasswordRisks();
    }

    function deleteAccount(id) {
      data.accounts = data.accounts.filter(a => a.id !== id);
      saveData();
      renderList();
      renderPasswordRisks();
    }

    function renderList() {
      const container = document.getElementById('closureList');
      const openCount = data.accounts.filter(a => !a.closed).length;
      document.getElementById('openCountBadge').textContent = `${openCount} ממתינים לסגירה`;

      container.innerHTML = '';
      data.accounts.forEach(item => {
        const needsPwChange = !item.closed && item.passwordRisk && !item.passwordUpdated;
        container.innerHTML += `
          <div class="bg-slate-900/90 border ${needsPwChange ? 'border-amber-500/40' : 'border-slate-800'} rounded-xl p-3 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
            <div class="flex items-start sm:items-center justify-between sm:justify-start gap-2.5 min-w-0">
              <div class="flex flex-col gap-1 shrink-0">
                <span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold text-center ${item.closed ? 'badge-ok' : 'badge-warn'}">
                  ${item.closed ? 'נסגר' : 'ממתין לסגירה'}
                </span>
                ${needsPwChange ? `<span class="px-2 py-0.5 rounded-full text-[10px] font-semibold badge-risk text-center">סיכון סיסמה</span>` : ''}
              </div>
              <div class="min-w-0">
                <div class="text-sm font-semibold truncate ${item.closed ? 'line-through text-slate-400' : 'text-white'}">
                  ${item.name}
                </div>
                <div class="text-[11px] text-slate-500">
                  ${item.source ? `מקור: ${item.source}` : ''}
                  ${needsPwChange && item.riskReason ? ` • ${item.riskReason}` : ''}
                </div>
              </div>
            </div>

            <div class="flex items-center gap-2 shrink-0 no-print">
              <button onclick="toggleClosed(${item.id})" class="flex-1 sm:flex-initial px-3.5 py-1.5 rounded-lg text-xs font-bold transition cursor-pointer ${
                item.closed
                  ? 'bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700'
                  : 'bg-emerald-600 hover:bg-emerald-500 text-white'
              }">
                ${item.closed ? 'בטל סגירה' : 'סמן כנסגר ✓'}
              </button>
              <button onclick="deleteAccount(${item.id})" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-red-950/60 text-slate-400 hover:text-red-300 text-xs border border-slate-700 transition cursor-pointer">
                מחק
              </button>
            </div>
          </div>
        `;
      });
    }

    function renderPasswordRisks() {
      const container = document.getElementById('passwordRiskList');
      const riskyItems = data.accounts.filter(a => !a.closed && a.passwordRisk && !a.passwordUpdated);
      const badge = document.getElementById('pwRiskBadge');

      badge.textContent = `${riskyItems.length} מנויים דורשים החלפת סיסמה`;
      badge.className = `px-2.5 py-1 rounded-full text-xs font-semibold shrink-0 ${riskyItems.length ? 'badge-risk' : 'badge-ok'}`;

      if (!riskyItems.length) {
        container.innerHTML = `<div class="text-xs text-emerald-300 bg-emerald-950/25 border border-emerald-500/25 rounded-xl p-3">אין כרגע מנויים פעילים המסומנים בסיכון סיסמה.</div>`;
        return;
      }

      container.innerHTML = riskyItems.map(item => `
        <div class="bg-slate-950/90 border border-amber-500/30 rounded-xl p-3 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
          <div class="min-w-0">
            <div class="text-xs sm:text-sm font-bold text-amber-300 truncate">${item.name}</div>
            <div class="text-[11px] text-slate-400">${item.riskReason || 'סיכון אבטחה — מומלץ לשנות לסיסמה חזקה וייחודית'}</div>
          </div>
          <button onclick="markPasswordUpdated(${item.id})" class="px-3 py-1.5 rounded-lg bg-amber-600 hover:bg-amber-500 text-white text-xs font-bold shrink-0 cursor-pointer">
            סומן שהסיסמה שונתה ✓
          </button>
        </div>
      `).join('');
    }

    function togglePwVisibility() {
      const inp = document.getElementById('pwTestInput');
      inp.type = inp.type === 'password' ? 'text' : 'password';
    }

    function evaluatePasswordInput() {
      const pw = document.getElementById('pwTestInput').value;
      const out = document.getElementById('pwEvalResult');
      if (!pw) {
        out.textContent = 'הזן סיסמה כדי לבדוק אורך, תווים וסיכון שימוש חוזר.';
        return;
      }
      const issues = [];
      if (pw.length < 12) issues.push('קצרה מ-12 תווים');
      if (!/[A-Z]/.test(pw) || !/[a-z]/.test(pw)) issues.push('חסר שילוב אותיות גדולות וקטנות');
      if (!/[0-9]/.test(pw)) issues.push('חסרים מספרים');
      if (!/[^A-Za-z0-9]/.test(pw)) issues.push('חסרים תווים מיוחדים');
      if (seenPasswordHashes.has(pw)) issues.push('סיסמה חוזרת שכבר הופיעה בקובץ שנסרק');

      if (!issues.length) {
        out.innerHTML = `<span class="text-emerald-400 font-semibold">✓ סיסמה חזקה:</span> עומדת בכללי האורך, המורכבות ואי-המחזור (הבדיקה בוצעה מקומית בלבד).`;
      } else {
        out.innerHTML = `<span class="text-rose-400 font-semibold">⚠️ סיכון אבטחה — מומלץ לשנות סיסמה:</span> ${issues.join(' • ')}.`;
      }
    }

    function handleAutoScanUpload(event) {
      const files = Array.from(event.target.files || []);
      if (!files.length) return;
      let totalFound = 0;
      let pwWarnings = 0;
      const seenInFile = new Map();

      files.forEach(file => {
        const reader = new FileReader();
        reader.onload = function(e) {
          const text = e.target.result || '';
          const beforeCount = data.accounts.length;

          if (file.name.toLowerCase().endsWith('.csv')) {
            const lines = text.split(/\r?\n/).slice(1);
            lines.forEach(line => {
              if (!line.trim()) return;
              const cols = line.split(',');
              const siteName = (cols[0] || '').replace(/"/g, '').trim();
              const siteUrl = (cols[1] || '').replace(/"/g, '').trim();
              const pwVal = (cols[3] || cols[2] || '').replace(/"/g, '').trim();
              const label = siteName && siteUrl && siteName !== siteUrl
                ? `${siteName} (${siteUrl})`
                : (siteName || siteUrl);

              let hasRisk = false;
              let reason = '';
              if (pwVal) {
                seenPasswordHashes.add(pwVal);
                const countForPw = (seenInFile.get(pwVal) || 0) + 1;
                seenInFile.set(pwVal, countForPw);
                if (countForPw > 1) {
                  hasRisk = true;
                  reason = 'אותה סיסמה משמשת ביותר מחשבון/מנוי אחד';
                } else if (pwVal.length < 10) {
                  hasRisk = true;
                  reason = 'סיסמה קצרה/חלשה — מומלץ להחליף';
                }
              }
              if (hasRisk) pwWarnings++;
              if (label) addUniqueAccount(label, 'ייבוא CSV (ללא שמירת סיסמה)', hasRisk, reason);
            });
          } else {
            const urlMatches = text.match(/https?:\/\/([a-zA-Z0-9.-]+\.[a-zA-Z]{2,})/g) || [];
            const ignoredDomains = ['w3.org', 'schema.org', 'google.com', 'googleapis.com', 'gstatic.com', 'apple.com'];
            const seenDomains = new Set();

            urlMatches.forEach(rawUrl => {
              try {
                const hostname = new URL(rawUrl).hostname.replace(/^www\./, '');
                if (!ignoredDomains.some(d => hostname.endsWith(d)) && !seenDomains.has(hostname)) {
                  seenDomains.add(hostname);
                  addUniqueAccount(hostname, `סריקת קובץ (${file.name})`, false, '');
                }
              } catch (err) {}
            });
          }

          totalFound += (data.accounts.length - beforeCount);
          saveData();
          renderList();
          renderPasswordRisks();

          const fb = document.getElementById('scanFeedback');
          fb.classList.remove('hidden');
          fb.textContent = `הסריקה המקומית הושלמה: נוספו ${totalFound} פריטים${pwWarnings ? ` וזוהו ${pwWarnings} מנויים/חשבונות בסיכון סיסמה` : ''}.`;
        };
        reader.readAsText(file);
      });
    }

    function copyGmailFilter() {
      const q = '("welcome" OR "verify your email" OR "ברוכים הבאים" OR "אישור הרשמה" OR "החשבון שלך נוצר")';
      navigator.clipboard.writeText(q);
      const fb = document.getElementById('scanFeedback');
      fb.classList.remove('hidden');
      fb.textContent = 'שאילתת החיפוש הועתקה ללוח — הדבק אותה בתיבת המייל כדי לאתר הודעות הרשמה.';
    }

    function renderDeletionLetter() {
      const name = data.client.name || '[שם הלקוח]';
      const idStr = data.client.idNumber ? ` (ת.ז./ח.פ. ${data.client.idNumber})` : '';
      const phoneStr = data.client.phone ? `, טלפון: ${data.client.phone}` : '';

      document.getElementById('deletionLetterBox').value =
`לכבוד צוות התמיכה והגנת הפרטיות,

הנדון: בקשה לסגירת חשבון ומחיקת מידע אישי

שלום רב,
אני ${name}${idStr}${phoneStr}, מבקש/ת בזאת לסגור לצמיתות את החשבון הקיים במערכת שלכם ולמחוק את המידע האישי השמור אצלכם בהתאם להוראות חוק הגנת הפרטיות.

אשמח לקבל אישור חוזר לאחר השלמת הסגירה.

בברכה,
${name}`;
    }

    function copyDeletionText() {
      const box = document.getElementById('deletionLetterBox');
      box.select();
      navigator.clipboard.writeText(box.value);
    }

    function exportClientReport() {
      const name = data.client.name || 'לקוח';
      const idNum = data.client.idNumber || 'לא צוין';
      const phone = data.client.phone || 'לא צוין';
      const dateStr = data.client.date || getToday();
      const closedList = data.accounts.filter(a => a.closed);
      const openList = data.accounts.filter(a => !a.closed);

      const rowsHtml = data.accounts.map(a => `
        <tr>
          <td style="padding:10px;border:1px solid #cbd5e1;">${a.name}</td>
          <td style="padding:10px;border:1px solid #cbd5e1;">${a.source || '-'}</td>
          <td style="padding:10px;border:1px solid #cbd5e1;font-weight:bold;color:${a.closed ? '#059669' : '#d97706'};">
            ${a.closed ? 'נסגר ✓' : 'ממתין לסגירה'}
          </td>
        </tr>
      `).join('');

      const reportHtml = `<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <title>דוח סיכום סגירת חשבונות - ${name}</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 32px; color: #0f172a; line-height: 1.6; max-width: 800px; margin: auto; }
    h1 { color: #0284c7; border-bottom: 2px solid #e2e8f0; padding-bottom: 8px; }
    .meta { background: #f8fafc; border: 1px solid #cbd5e1; border-radius: 8px; padding: 14px; margin-bottom: 20px; }
    table { width: 100%; border-collapse: collapse; margin-top: 12px; }
    th { background: #f1f5f9; padding: 10px; border: 1px solid #cbd5e1; text-align: right; }
    .letter { background: #f8fafc; border-right: 4px solid #0284c7; padding: 14px; white-space: pre-wrap; margin-top: 20px; font-size: 14px; }
  </style>
</head>
<body>
  <h1>דוח סיכום סגירת חשבונות וניקוי טביעת רגל דיגיטלית</h1>
  <div class="meta">
    <div><strong>שם הלקוח / העסק:</strong> ${name}</div>
    <div><strong>ת.ז. / ח.פ.:</strong> ${idNum} | <strong>טלפון:</strong> ${phone}</div>
    <div><strong>תאריך אישור והפקה:</strong> ${dateStr}</div>
    <div><strong>סטטוס הרשאה:</strong> ${data.client.approved ? 'מאושר על ידי הלקוח ✓' : 'ממתין לאישור'}</div>
    <div><strong>סיכום:</strong> ${closedList.length} נסגרו | ${openList.length} ממתינים לסגירה</div>
  </div>
  <h2>פירוט שירותים ואתרים</h2>
  <table>
    <thead>
      <tr><th>שם האתר / השירות</th><th>מקור</th><th>סטטוס</th></tr>
    </thead>
    <tbody>${rowsHtml}</tbody>
  </table>
  <h2>נוסח פנייה למחיקת פרטים</h2>
  <div class="letter">${document.getElementById('deletionLetterBox').value}</div>
</body>
</html>`;

      const blob = new Blob([reportHtml], { type: 'text/html;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `דוח-סגירת-חשבונות-${name.replace(/\s+/g, '-')}.html`;
      a.click();
    }

    function exportCsvList() {
      const header = '\uFEFFשם האתר / השירות,מקור,סטטוס,סיכון סיסמה\n';
      const rows = data.accounts.map(a =>
        `"${a.name.replace(/"/g, '""')}","${(a.source || '').replace(/"/g, '""')}","${a.closed ? 'נסגר' : 'ממתין לסגירה'}","${(!a.closed && a.passwordRisk && !a.passwordUpdated) ? 'נדרשת החלפה' : 'תקין'}"`
      ).join('\n');
      const blob = new Blob([header + rows], { type: 'text/csv;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `רשימת-חשבונות-${(data.client.name || 'לקוח').replace(/\s+/g, '-')}.csv`;
      a.click();
    }

    function shareSummaryText() {
      const name = data.client.name || 'הלקוח';
      const dateStr = data.client.date || getToday();
      const lines = data.accounts.map(a => `${a.closed ? '✅' : '⏳'} ${a.name} (${a.closed ? 'נסגר' : 'ממתין לסגירה'})`).join('\n');
      const msg = `סיכום סגירת חשבונות עבור ${name} (${dateStr}):\n\n${lines}`;
      navigator.clipboard.writeText(msg);
      const fb = document.getElementById('scanFeedback');
      fb.classList.remove('hidden');
      fb.textContent = 'הסיכום הועתק ללוח — מוכן להדבקה ושליחה ב-WhatsApp.';
    }

    function renderAll() {
      renderApproval();
      applyLayoutOrder();
      renderList();
      renderPasswordRisks();
      renderDeletionLetter();
    }

    renderAll();
  </script>
</body>
</html>
