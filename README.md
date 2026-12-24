<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>تحدّي الفواز والفايز</title>
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-hover: #334155;
      --primary: #3b82f6;
      --accent: #f59e0b;
      --accent-dark: #d97706;
      --danger: #ef4444;
      --success: #10b981;
      --text: #f8fafc;
      --muted: #94a3b8;
      --fawaz: #06b6d4;
      --fayez: #ec4899;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Tajawal', sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 16px;
    }

    .container {
      width: 100%;
      max-width: 960px;
    }

    /* Setup Screen */
    #setup-screen {
      display: flex;
      flex-direction: column;
      gap: 20px;
      margin-top: 20px;
    }

    .header-title {
      text-align: center;
      margin-bottom: 10px;
    }

    .header-title h1 {
      font-size: 2rem;
      font-weight: 800;
      background: linear-gradient(to left, var(--fawaz), var(--accent), var(--fayez));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .header-title p {
      color: var(--muted);
      margin-top: 6px;
      font-size: 1rem;
    }

    .modes-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 14px;
    }

    .mode-card {
      background: var(--card);
      border: 2px solid transparent;
      border-radius: 16px;
      padding: 20px;
      cursor: pointer;
      transition: all 0.2s ease;
      text-align: right;
    }

    .mode-card:hover {
      background: var(--card-hover);
      transform: translateY(-2px);
    }

    .mode-card.selected {
      border-color: var(--accent);
      background: #1e293b;
      box-shadow: 0 0 20px rgba(245, 158, 11, 0.2);
    }

    .mode-card h3 {
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--text);
      margin-bottom: 6px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .mode-card p {
      font-size: 0.92rem;
      font-weight: 400;
      color: var(--muted);
      line-height: 1.5;
    }

    .btn-start {
      background: linear-gradient(135deg, var(--accent), var(--accent-dark));
      color: #000;
      border: none;
      border-radius: 14px;
      padding: 16px;
      font-size: 1.2rem;
      font-weight: 800;
      cursor: pointer;
      width: 100%;
      margin-top: 10px;
      transition: transform 0.15s ease;
    }

    .btn-start:active {
      transform: scale(0.98);
    }

    /* Game Screen */
    #game-screen {
      display: none;
      flex-direction: column;
      gap: 16px;
    }

    .scoreboard {
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      gap: 12px;
      align-items: center;
      background: var(--card);
      padding: 14px 18px;
      border-radius: 16px;
    }

    .team-box {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
    }

    .team-name {
      font-size: 1rem;
      font-weight: 700;
    }

    .team-fawaz .team-name { color: var(--fawaz); }
    .team-fayez .team-name { color: var(--fayez); }

    .team-score {
      font-size: 1.8rem;
      font-weight: 800;
    }

    .score-controls {
      display: flex;
      gap: 6px;
    }

    .score-btn {
      background: #0f172a;
      color: var(--text);
      border: 1px solid #334155;
      border-radius: 8px;
      padding: 4px 10px;
      font-size: 0.85rem;
      font-weight: 700;
      cursor: pointer;
    }

    .vs-badge {
      background: #0f172a;
      color: var(--accent);
      padding: 8px 14px;
      border-radius: 12px;
      font-weight: 800;
      font-size: 0.9rem;
      text-align: center;
    }

    .top-actions {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .btn-small {
      background: var(--card);
      color: var(--muted);
      border: 1px solid #334155;
      padding: 8px 14px;
      border-radius: 10px;
      font-size: 0.9rem;
      font-weight: 700;
      cursor: pointer;
    }

    .btn-small:hover { color: var(--text); }

    /* Categories Board */
    .board {
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .category-card {
      background: var(--card);
      border-radius: 16px;
      padding: 14px;
      border: 1px solid #334155;
    }

    .category-title {
      text-align: center;
      font-size: 1.15rem;
      font-weight: 800;
      margin-bottom: 12px;
      color: var(--text);
    }

    .points-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    .side-col {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .pt-btn {
      background: #0f172a;
      color: var(--text);
      border: 1px solid #334155;
      border-radius: 12px;
      padding: 14px 6px;
      font-size: 1.1rem;
      font-weight: 800;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .pt-btn.right-side { border-bottom: 3px solid var(--fawaz); }
    .pt-btn.left-side { border-bottom: 3px solid var(--fayez); }

    .pt-btn:hover:not(:disabled) {
      background: var(--card-hover);
      transform: scale(1.03);
    }

    .pt-btn:disabled {
      opacity: 0.25;
      cursor: default;
      text-decoration: line-through;
    }

    .special-btn {
      width: 100%;
      margin-top: 10px;
      background: linear-gradient(135deg, rgba(245, 158, 11, 0.15), rgba(217, 119, 6, 0.25));
      border: 2px dashed var(--accent);
      color: var(--accent);
      border-radius: 12px;
      padding: 12px;
      font-size: 1.05rem;
      font-weight: 800;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .special-btn:hover:not(:disabled) {
      background: var(--accent);
      color: #000;
    }

    .special-btn:disabled {
      opacity: 0.2;
      cursor: default;
      border-style: solid;
    }

    /* Question Modal */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(2, 6, 23, 0.92);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }

    .modal-overlay.active { display: flex; }

    .modal-box {
      background: var(--card);
      width: 100%;
      max-width: 600px;
      border-radius: 20px;
      padding: 24px;
      border: 1px solid #475569;
      display: flex;
      flex-direction: column;
      gap: 18px;
      text-align: center;
      max-height: 92vh;
      overflow-y: auto;
    }

    .modal-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--muted);
    }

    .badge-pts {
      background: var(--accent);
      color: #000;
      padding: 4px 12px;
      border-radius: 999px;
      font-weight: 800;
    }

    /* Timer */
    .timer-container {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
      background: #0f172a;
      padding: 12px;
      border-radius: 14px;
    }

    .timer-display {
      font-size: 2.2rem;
      font-weight: 800;
      color: var(--text);
      min-width: 75px;
    }

    .timer-display.danger {
      color: var(--danger);
      animation: pulse 0.6s infinite alternate;
    }

    @keyframes pulse {
      from { transform: scale(1); }
      to { transform: scale(1.1); }
    }

    .btn-timer {
      background: var(--card-hover);
      color: var(--text);
      border: none;
      padding: 8px 14px;
      border-radius: 10px;
      font-weight: 700;
      cursor: pointer;
    }

    .question-text {
      font-size: 1.5rem;
      font-weight: 700;
      line-height: 1.6;
      padding: 10px 0;
    }

    .answer-box {
      background: #064e3b;
      color: #a7f3d0;
      padding: 14px;
      border-radius: 12px;
      font-size: 1.25rem;
      font-weight: 800;
      display: none;
    }

    .answer-box.show { display: block; }

    /* Mode Specific Tools */
    .mode-tool-box {
      background: #0f172a;
      border: 1px solid var(--accent);
      border-radius: 14px;
      padding: 12px;
      display: none;
      flex-direction: column;
      gap: 10px;
    }

    .mode-tool-box.active { display: flex; }

    .bid-controls {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
    }

    .bid-num {
      font-size: 1.6rem;
      font-weight: 800;
      color: var(--accent);
    }

    .modal-actions {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .btn-reveal {
      background: var(--primary);
      color: #fff;
      border: none;
      border-radius: 12px;
      padding: 12px;
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
    }

    .award-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .btn-award {
      border: none;
      border-radius: 12px;
      padding: 12px;
      font-size: 1rem;
      font-weight: 800;
      cursor: pointer;
      color: #fff;
    }

    .btn-fawaz { background: var(--fawaz); color: #000; }
    .btn-fayez { background: var(--fayez); color: #fff; }
    .btn-skip {
      background: #334155;
      color: var(--text);
      border: none;
      border-radius: 12px;
      padding: 10px;
      font-weight: 700;
      cursor: pointer;
    }

    @media (max-width: 600px) {
      .points-row { grid-template-columns: 1fr; }
      .question-text { font-size: 1.3rem; }
    }
  </style>
</head>
<body>

  <div class="container">
    <!-- شاشة البداية واختيار الأطوار -->
    <section id="setup-screen">
      <div class="header-title">
        <h1>تحدّي الفواز والفايز</h1>
        <p>اختر نظام الجلسة وابدأ التحدّي</p>
      </div>

      <div class="modes-grid" id="modes-grid">
        <div class="mode-card selected" data-mode="classic" onclick="selectMode('classic', this)">
          <h3>اللعب الكلاسيكي</h3>
          <p>أسئلة عادية (200 / 400 / 600) بدون أي إضافات.</p>
        </div>

        <div class="mode-card" data-mode="auction" onclick="selectMode('auction', this)">
          <h3>طور المزاد</h3>
          <p>تحدّي مفتوح تتزايدون فيه على العدد؛ اللي يرسو عليه لازم يكمّلها (300 نقطة).</p>
        </div>

        <div class="mode-card" data-mode="fastest" onclick="selectMode('fastest', this)">
          <h3>طور من الأسرع</h3>
          <p>سؤال إضافي مفتوح للجميع بـ 300 نقطة؛ أول فريق يجاوب صح ياخذها.</p>
        </div>

        <div class="mode-card" data-mode="knockout" onclick="selectMode('knockout', this)">
          <h3>طور القاضية</h3>
          <p>تقدر تدبّل النقاط وتغامر؛ لو جاوبت صح تكسبها مضاعفة، ولو غلطت تنخصم منك.</p>
        </div>
      </div>

      <button class="btn-start" onclick="startGame()">ابدأ اللعب</button>
    </section>

    <!-- شاشة اللعب -->
    <section id="game-screen">
      <div class="top-actions">
        <button class="btn-small" onclick="backToSetup()">تغيير الطور</button>
        <div id="active-mode-label" style="font-weight: 800; color: var(--accent);">اللعب الكلاسيكي</div>
        <button class="btn-small" onclick="resetScores()">تصفير النقاط</button>
      </div>

      <div class="scoreboard">
        <div class="team-box team-fawaz">
          <div class="team-name">الفواز</div>
          <div class="team-score" id="score-fawaz">0</div>
          <div class="score-controls">
            <button class="score-btn" onclick="adjustScore('fawaz', 100)">+100</button>
            <button class="score-btn" onclick="adjustScore('fawaz', -100)">-100</button>
          </div>
        </div>

        <div class="vs-badge">VS</div>

        <div class="team-box team-fayez">
          <div class="team-name">الفايز</div>
          <div class="team-score" id="score-fayez">0</div>
          <div class="score-controls">
            <button class="score-btn" onclick="adjustScore('fayez', 100)">+100</button>
            <button class="score-btn" onclick="adjustScore('fayez', -100)">-100</button>
          </div>
        </div>
      </div>

      <div class="board" id="board"></div>
    </section>
  </div>

  <!-- نافذة السؤال -->
  <div class="modal-overlay" id="question-modal">
    <div class="modal-box">
      <div class="modal-meta">
        <span id="modal-category">الفئة</span>
        <span class="badge-pts" id="modal-points">200 نقطة</span>
      </div>

      <div class="timer-container">
        <div class="timer-display" id="timer-display">60</div>
        <button class="btn-timer" id="timer-toggle-btn" onclick="toggleTimer()">إيقاف مؤقت</button>
      </div>

      <!-- أداة طور المزاد -->
      <div class="mode-tool-box" id="auction-tool">
        <div style="font-weight: 700; color: var(--accent);">🔨 عدّاد المزاد (كم عدد الإجابات؟)</div>
        <div class="bid-controls">
          <button class="btn-timer" onclick="changeBid(-1)">-</button>
          <span class="bid-num" id="bid-count">3</span>
          <button class="btn-timer" onclick="changeBid(1)">+</button>
        </div>
      </div>

      <!-- أداة طور القاضية -->
      <div class="mode-tool-box" id="knockout-tool">
        <div style="font-weight: 700; color: var(--accent);">🔥 مخاطرة القاضية</div>
        <button class="btn-timer" id="double-btn" onclick="toggleDouble()">تفعيل الدبل (600 نقطة)</button>
      </div>

      <div class="question-text" id="modal-question">نص السؤال هنا</div>
      <div class="answer-box" id="modal-answer">الإجابة هنا</div>

      <div class="modal-actions">
        <button class="btn-reveal" onclick="revealAnswer()">إظهار الإجابة</button>
        <div class="award-row">
          <button class="btn-award btn-fawaz" id="award-fawaz-btn" onclick="awardPoints('fawaz')">+ للفواز</button>
          <button class="btn-award btn-fayez" id="award-fayez-btn" onclick="awardPoints('fayez')">+ للفايز</button>
        </div>
        <div class="award-row" id="penalty-row" style="display: none;">
          <button class="btn-skip" style="color: #fca5a5;" onclick="deductPoints('fawaz')">خصم من الفواز</button>
          <button class="btn-skip" style="color: #fca5a5;" onclick="deductPoints('fayez')">خصم من الفايز</button>
        </div>
        <button class="btn-skip" onclick="closeModal()">إغلاق بدون نقاط</button>
      </div>
    </div>
  </div>

  <script>
    const MODE_NAMES = {
      classic: 'اللعب الكلاسيكي',
      auction: 'طور المزاد',
      fastest: 'طور من الأسرع',
      knockout: 'طور القاضية'
    };

    // بنك الأسئلة (لكل فئة: يمين ويسار 200/400/600 + سؤال خاص 300)
    const CATEGORIES = [
      {
        id: 'movies',
        title: '🎬 أفلام مشهورة',
        right: {
          200: { q: 'ما الفيلم الذي يحكي قصة أسد صغير اسمه سيمبا؟', a: 'الأسد الملك (The Lion King)' },
          400: { q: 'فيلم شهير تدور أحداثه داخل سفينة غرقت في المحيط الأطلسي؟', a: 'تايتنك (Titanic)' },
          600: { q: 'من هو مخرج فيلم Inception و Interstellar؟', a: 'كريستوفر نولان' }
        },
        left: {
          200: { q: 'ما اسم الساحر الشاب الذي يرتدي نظارة دائرية وله ندبة على جبهته؟', a: 'هاري بوتر' },
          400: { q: 'خمن الفيلم من الإيموجي: 🕷️🧑‍🎓🏙️', a: 'سبايدرمان (Spider-Man)' },
          600: { q: 'ما هو أعلى فيلم تحقيقاً للإيرادات في تاريخ السينما (حتى 2024)؟', a: 'أفاتار (Avatar)' }
        },
        special: {
          q: 'تحدّي الأفلام: اذكر أفلام من إنتاج ديزني أو بيكسار!',
          a: 'مفتوح حسب الاتفاق (مثل: حكاية لعبة، علاء الدين، البحث عن نيمو...)'
        }
      },
      {
        id: 'general',
        title: '🌍 معلومات عامة',
        right: {
          200: { q: 'كم عدد أيام السنة الكبيسة؟', a: '366 يوماً' },
          400: { q: 'ما هي أكبر قارة في العالم من حيث المساحة؟', a: 'آسيا' },
          600: { q: 'ما هو العنصر الكيميائي الذي رمزه Au؟', a: 'الذهب' }
        },
        left: {
          200: { q: 'ما هي عاصمة المملكة العربية السعودية؟', a: 'الرياض' },
          400: { q: 'كم عدد كواكب المجموعة الشمسية؟', a: '8 كواكب' },
          600: { q: 'في أي عام هجري فُتحت مكة؟', a: '8 هـ' }
        },
        special: {
          q: 'تحدّي العواصم: اذكر عواصم دول عربية أو أوروبية!',
          a: 'مفتوح حسب الاتفاق'
        }
      },
      {
        id: 'food',
        title: '🍽️ أكلات شعبية',
        right: {
          200: { q: 'ما هي أشهر أكلة سعودية تُطبخ مع الأرز والدجاج أو اللحم؟', a: 'الكبسة' },
          400: { q: 'من أي بلد أصل أكلة «البيتزا»؟', a: 'إيطاليا' },
          600: { q: 'ما هو المكون الأساسي في «الجريش»؟', a: 'القمح المجروش (اللقيمي)' }
        },
        left: {
          200: { q: 'ما اسم الحلويات السعودية الشهيرة المصنوعة من التمر والدقيق والسمن؟', a: 'الحنيني أو القرصان/المراصيع' },
          400: { q: 'ما اسم الأكلة اليابانية التي تعتمد على الأرز والسمك النيء؟', a: 'السوشي' },
          600: { q: 'أي دولة تشتهر بأكلة «المنسف»؟', a: 'الأردن' }
        },
        special: {
          q: 'تحدّي الأكلات: اذكر أكلات شعبية أو مطاعم سريعة معروفة!',
          a: 'مفتوح حسب الاتفاق'
        }
      },
      {
        id: 'sports',
        title: '⚽ رياضة وكرة قدم',
        right: {
          200: { q: 'كم عدد لاعبي فريق كرة القدم داخل الملعب؟', a: '11 لاعباً' },
          400: { q: 'من هو الهداف التاريخي لبطولة دوري أبطال أوروبا؟', a: 'كريستيانو رونالدو' },
          600: { q: 'أي منتخب فاز بأول بطولة كأس عالم عام 1930؟', a: 'الأوروغواي' }
        },
        left: {
          200: { q: 'كم دقيقة مدة شوط واحد في كرة القدم؟', a: '45 دقيقة' },
          400: { q: 'ما هو النادي الأكثر تتويجاً بالدوري الإنجليزي الممتاز؟', a: 'مانشستر يونايتد' },
          600: { q: 'في أي دولة أُقيمت أول دورة ألعاب أولمبية حديثة؟', a: 'اليونان (أثينا)' }
        },
        special: {
          q: 'تحدّي الكورة: اذكر أندية أوروبية أو منتخبات شاركت في كأس العالم!',
          a: 'مفتوح حسب الاتفاق'
        }
      }
    ];

    let selectedMode = 'classic';
    let scores = { fawaz: 0, fayez: 0 };
    let usedKeys = new Set();

    let currentQuestionPoints = 200;
    let currentKey = null;
    let isSpecialRound = false;
    let isDoubled = false;
    let bidCount = 3;

    let timerInterval = null;
    let timeLeft = 60;
    let isPaused = false;

    function selectMode(mode, el) {
      selectedMode = mode;
      document.querySelectorAll('.mode-card').forEach(c => c.classList.remove('selected'));
      el.classList.add('selected');
    }

    function startGame() {
      document.getElementById('setup-screen').style.display = 'none';
      document.getElementById('game-screen').style.display = 'flex';
      document.getElementById('active-mode-label').textContent = MODE_NAMES[selectedMode];
      renderBoard();
    }

    function backToSetup() {
      document.getElementById('game-screen').style.display = 'none';
      document.getElementById('setup-screen').style.display = 'flex';
    }

    function resetScores() {
      scores = { fawaz: 0, fayez: 0 };
      usedKeys.clear();
      updateScoreUI();
      renderBoard();
    }

    function adjustScore(team, delta) {
      scores[team] += delta;
      updateScoreUI();
    }

    function updateScoreUI() {
      document.getElementById('score-fawaz').textContent = scores.fawaz;
      document.getElementById('score-fayez').textContent = scores.fayez;
    }

    function renderBoard() {
      const board = document.getElementById('board');
      board.innerHTML = '';

      CATEGORIES.forEach(cat => {
        const card = document.createElement('div');
        card.className = 'category-card';

        let specialHTML = '';
        if (selectedMode !== 'classic') {
          const sKey = `${cat.id}-special`;
          const sDisabled = usedKeys.has(sKey) ? 'disabled' : '';
          specialHTML = `
            <button class="special-btn" ${sDisabled} onclick="openQuestion('${cat.id}', 'special', 300)">
              ${MODE_NAMES[selectedMode]} — 300 نقطة
            </button>
          `;
        }

        const btnHTML = (side, pts) => {
          const key = `${cat.id}-${side}-${pts}`;
          const dis = usedKeys.has(key) ? 'disabled' : '';
          const sideClass = side === 'right' ? 'right-side' : 'left-side';
          return `<button class="pt-btn ${sideClass}" ${dis} onclick="openQuestion('${cat.id}', '${side}', ${pts})">${pts}</button>`;
        };

        card.innerHTML = `
          <div class="category-title">${cat.title}</div>
          <div class="points-row">
            <div class="side-col">
              ${btnHTML('right', 200)}
              ${btnHTML('right', 400)}
              ${btnHTML('right', 600)}
            </div>
            <div class="side-col">
              ${btnHTML('left', 200)}
              ${btnHTML('left', 400)}
              ${btnHTML('left', 600)}
            </div>
          </div>
          ${specialHTML}
        `;

        board.appendChild(card);
      });
    }

    function openQuestion(catId, side, pts) {
      const cat = CATEGORIES.find(c => c.id === catId);
      isSpecialRound = (side === 'special');
      currentKey = isSpecialRound ? `${catId}-special` : `${catId}-${side}-${pts}`;
      currentQuestionPoints = pts;
      isDoubled = false;
      bidCount = 3;

      const data = isSpecialRound ? cat.special : cat[side][pts];

      document.getElementById('modal-category').textContent = cat.title;
      document.getElementById('modal-question').textContent = data.q;
      document.getElementById('modal-answer').textContent = data.a;
      document.getElementById('modal-answer').classList.remove('show');

      // إظهار أدوات الطور الخاصة فقط في سؤال الـ 300
      const auctionTool = document.getElementById('auction-tool');
      const knockoutTool = document.getElementById('knockout-tool');
      const penaltyRow = document.getElementById('penalty-row');

      auctionTool.classList.remove('active');
      knockoutTool.classList.remove('active');
      penaltyRow.style.display = 'none';

      if (isSpecialRound && selectedMode === 'auction') {
        auctionTool.classList.add('active');
        document.getElementById('bid-count').textContent = bidCount;
      } else if (isSpecialRound && selectedMode === 'knockout') {
        knockoutTool.classList.add('active');
        penaltyRow.style.display = 'grid';
        document.getElementById('double-btn').textContent = 'تفعيل الدبل (600 نقطة)';
      }

      updateModalPointsUI();

      // ضبط العداد: 30 ثانية للأطوار، 60 ثانية للأسئلة العادية
      timeLeft = isSpecialRound ? 30 : 60;
      startTimer();

      document.getElementById('question-modal').classList.add('active');
    }

    function updateModalPointsUI() {
      const pts = isDoubled ? currentQuestionPoints * 2 : currentQuestionPoints;
      document.getElementById('modal-points').textContent = `${pts} نقطة`;
      document.getElementById('award-fawaz-btn').textContent = `+${pts} للفواز`;
      document.getElementById('award-fayez-btn').textContent = `+${pts} للفايز`;
    }

    function changeBid(delta) {
      bidCount = Math.max(1, bidCount + delta);
      document.getElementById('bid-count').textContent = bidCount;
    }

    function toggleDouble() {
      isDoubled = !isDoubled;
      document.getElementById('double-btn').textContent = isDoubled ? 'إلغاء الدبل (300 نقطة)' : 'تفعيل الدبل (600 نقطة)';
      updateModalPointsUI();
    }

    function startTimer() {
      clearInterval(timerInterval);
      isPaused = false;
      document.getElementById('timer-toggle-btn').textContent = 'إيقاف مؤقت';
      renderTimer();

      timerInterval = setInterval(() => {
        if (!isPaused) {
          timeLeft--;
          renderTimer();
          if (timeLeft <= 0) {
            clearInterval(timerInterval);
          }
        }
      }, 1000);
    }

    function renderTimer() {
      const el = document.getElementById('timer-display');
      el.textContent = Math.max(0, timeLeft);
      if (timeLeft <= 5 && timeLeft > 0) {
        el.classList.add('danger');
      } else {
        el.classList.remove('danger');
      }
    }

    function toggleTimer() {
      isPaused = !isPaused;
      document.getElementById('timer-toggle-btn').textContent = isPaused ? 'استئناف' : 'إيقاف مؤقت';
    }

    function revealAnswer() {
      document.getElementById('modal-answer').classList.add('show');
    }

    function awardPoints(team) {
      const pts = isDoubled ? currentQuestionPoints * 2 : currentQuestionPoints;
      scores[team] += pts;
      markUsedAndClose();
    }

    function deductPoints(team) {
      const pts = isDoubled ? currentQuestionPoints * 2 : currentQuestionPoints;
      scores[team] -= pts;
      markUsedAndClose();
    }

    function markUsedAndClose() {
      if (currentKey) usedKeys.add(currentKey);
      updateScoreUI();
      renderBoard();
      closeModal();
    }

    function closeModal() {
      clearInterval(timerInterval);
      document.getElementById('question-modal').classList.remove('active');
    }
  </script>
</body>
</html>
