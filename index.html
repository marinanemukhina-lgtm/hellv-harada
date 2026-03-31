<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HELL-V · Харада-матрица · 64 действия</title>
<!-- Telegram / Open Graph preview -->
<meta property="og:title" content="HELL-V · Харада-матрица">
<meta property="og:description" content="64 действия от NDD до Steam Early Access. Интерактивный трекер с Φ-функционалом.">
<meta property="og:type" content="website">
<meta name="theme-color" content="#0a0b0f">
<style>
  @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&family=Inter:wght@300;400;500;600;700&display=swap');
  
  * { margin: 0; padding: 0; box-sizing: border-box; }
  
  :root {
    --bg: #0a0b0f;
    --surface: #12141a;
    --surface2: #1a1d26;
    --border: #2a2d3a;
    --text: #e0e0e8;
    --text-dim: #8888aa;
    --accent: #c9a84c;
    --accent-dim: #c9a84c33;
    --pri: #1b3a5c;
    --d1: #4a7ab5; --d2: #b54a4a; --d3: #4ab56a; --d4: #8b5ab5;
    --d5: #b5954a; --d6: #4a8bb5; --d7: #b57a4a; --d8: #6a4ab5;
  }
  
  body {
    font-family: 'Inter', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    overflow-x: hidden;
  }
  
  .app { max-width: 1400px; margin: 0 auto; padding: 20px; }
  
  /* HEADER */
  .header {
    text-align: center;
    padding: 40px 20px 30px;
    border-bottom: 1px solid var(--border);
    margin-bottom: 30px;
  }
  .header h1 {
    font-family: 'JetBrains Mono', monospace;
    font-size: 2.2em;
    color: var(--accent);
    letter-spacing: 3px;
    margin-bottom: 8px;
  }
  .header .subtitle {
    font-size: 0.95em;
    color: var(--text-dim);
    letter-spacing: 1px;
  }
  .header .goal {
    margin-top: 20px;
    padding: 16px 24px;
    background: var(--accent-dim);
    border: 1px solid var(--accent);
    border-radius: 8px;
    font-size: 0.9em;
    color: var(--accent);
    max-width: 800px;
    margin-left: auto;
    margin-right: auto;
    line-height: 1.5;
  }
  
  /* PROGRESS BAR */
  .total-progress {
    display: flex;
    align-items: center;
    gap: 16px;
    padding: 20px;
    background: var(--surface);
    border-radius: 12px;
    margin-bottom: 24px;
    border: 1px solid var(--border);
  }
  .total-progress .label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.85em;
    color: var(--text-dim);
    white-space: nowrap;
  }
  .total-progress .bar-wrap {
    flex: 1;
    height: 20px;
    background: var(--surface2);
    border-radius: 10px;
    overflow: hidden;
    position: relative;
  }
  .total-progress .bar-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--d1), var(--d3), var(--accent));
    border-radius: 10px;
    transition: width 0.5s ease;
  }
  .total-progress .count {
    font-family: 'JetBrains Mono', monospace;
    font-size: 1.4em;
    font-weight: 700;
    color: var(--accent);
    min-width: 80px;
    text-align: right;
  }
  
  /* PHI INDICATOR */
  .phi-bar {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 14px 20px;
    background: var(--surface);
    border-radius: 10px;
    margin-bottom: 24px;
    border: 1px solid var(--border);
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.8em;
  }
  .phi-bar .phi-label { color: var(--text-dim); }
  .phi-bar .phi-value { font-size: 1.2em; font-weight: 700; }
  .phi-bar .phi-status { margin-left: auto; font-size: 0.85em; }
  
  /* DIRECTION CARDS */
  .directions { display: grid; grid-template-columns: repeat(auto-fill, minmax(340px, 1fr)); gap: 16px; }
  
  .dir-card {
    background: var(--surface);
    border-radius: 12px;
    border: 1px solid var(--border);
    overflow: hidden;
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .dir-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 24px rgba(0,0,0,0.3);
  }
  .dir-header {
    padding: 16px 20px;
    display: flex;
    align-items: center;
    gap: 12px;
    cursor: pointer;
    user-select: none;
  }
  .dir-header .dir-num {
    width: 32px; height: 32px;
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    font-family: 'JetBrains Mono', monospace;
    font-weight: 700;
    font-size: 0.85em;
    color: white;
    flex-shrink: 0;
  }
  .dir-header .dir-info { flex: 1; }
  .dir-header .dir-name {
    font-weight: 600;
    font-size: 0.95em;
    margin-bottom: 2px;
  }
  .dir-header .dir-sub {
    font-size: 0.75em;
    color: var(--text-dim);
  }
  .dir-header .dir-progress {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.85em;
    font-weight: 600;
    flex-shrink: 0;
  }
  .dir-header .dir-mini-bar {
    width: 60px; height: 4px;
    background: var(--surface2);
    border-radius: 2px;
    overflow: hidden;
    margin-top: 4px;
  }
  .dir-header .dir-mini-fill {
    height: 100%;
    border-radius: 2px;
    transition: width 0.4s ease;
  }
  
  .dir-actions {
    padding: 0 20px 16px;
    display: none;
  }
  .dir-card.open .dir-actions { display: block; }
  .dir-card.open { border-color: var(--accent); }
  
  .action-item {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    padding: 10px 0;
    border-bottom: 1px solid var(--border);
    cursor: pointer;
    transition: opacity 0.2s;
  }
  .action-item:last-child { border-bottom: none; }
  .action-item.done { opacity: 0.5; }
  .action-item.done .action-text { text-decoration: line-through; }
  
  .action-check {
    width: 20px; height: 20px;
    border-radius: 4px;
    border: 2px solid var(--border);
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
    margin-top: 1px;
    transition: all 0.2s;
  }
  .action-item.done .action-check {
    border-color: var(--accent);
    background: var(--accent);
  }
  .action-check svg { display: none; }
  .action-item.done .action-check svg { display: block; }
  
  .action-text {
    font-size: 0.85em;
    line-height: 1.45;
    color: var(--text);
    transition: all 0.2s;
  }
  .action-num {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.7em;
    color: var(--text-dim);
    min-width: 18px;
    margin-top: 2px;
  }
  
  /* FOOTER */
  .footer {
    text-align: center;
    padding: 30px;
    margin-top: 40px;
    border-top: 1px solid var(--border);
    color: var(--text-dim);
    font-size: 0.8em;
  }
  .footer .phi-quote {
    font-family: 'JetBrains Mono', monospace;
    color: var(--accent);
    font-size: 0.95em;
    margin-bottom: 8px;
  }
  
  /* TABS */
  .tabs {
    display: flex;
    gap: 8px;
    margin-bottom: 20px;
    flex-wrap: wrap;
  }
  .tab {
    padding: 8px 16px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    font-size: 0.8em;
    cursor: pointer;
    transition: all 0.2s;
    color: var(--text-dim);
  }
  .tab:hover { border-color: var(--accent); color: var(--text); }
  .tab.active { background: var(--accent-dim); border-color: var(--accent); color: var(--accent); }
  
  @media (max-width: 768px) {
    .directions { grid-template-columns: 1fr; }
    .header h1 { font-size: 1.5em; }
    .total-progress { flex-wrap: wrap; }
  }
</style>
</head>
<body>

<div class="app" id="app"></div>

<script>
const DIRECTIONS = [
  { name: "ДОКУМЕНТАЦИЯ", sub: "NDD → Production-ready", color: "#4a7ab5",
    actions: [
      "Написать полные описания 5 контрактов (брифинг, ветвления A/B, исходы)",
      "Составить матрицу реактивности: 5×2×2 = 20 строк",
      "Создать economy design document: валюты, SKU, sink/faucet Hell-V",
      "Разработать lore bible: хронология, фракции, терминология, канон",
      "Написать style guide: Boreal cyberpunk visual language, VFX спеки",
      "Составить LD brief для Нижнего Мидгарда: flow-схемы, encounter maps",
      "Определить мотив Хеймдаля (предатель / перепрограммирован / двойной агент)",
      "Написать Information Architecture: 4 слоя экспозиции"
    ]},
  { name: "ECONOMY DESIGN", sub: "Монетизация · MRI #1", color: "#b54a4a",
    actions: [
      "Спроектировать Модель C: consumable + cosmetic + BP + premium",
      "Определить 5 SKU: стабилизаторы, страховка, калибровка, допуск, BP",
      "Построить sink/faucet баланс Hell-V: Глитч vs стабилизация",
      "Смоделировать conversion funnel: install → D1 → purchase → whale",
      "Рассчитать unit economics: LTV vs CAC при ARPDAU $0.12",
      "Спроектировать Battle Pass «Кодекс Охотника» (30 уровней)",
      "Провести 3 раунда плейтестов economy",
      "Зафиксировать табу: НЕ продавать power gain"
    ]},
  { name: "CORE GAMEPLAY", sub: "Combat + Гемомантия + Глитч", color: "#4ab56a",
    actions: [
      "Прототипировать Гемомантию: Эйнхерии из крови",
      "Реализовать шкалу Глитча: visual degradation + gameplay impact",
      "Создать Глитч-шейдеры: вокселизация, фантомы HUD",
      "Разработать 2-4 типа врагов для Нижнего Мидгарда",
      "Реализовать Эхо (уровень 1): static scene + VO + filter",
      "Собрать core loop: хаб → брифинг → экспедиция → бой → extraction",
      "Определить систему Шума: глобальный + персональный",
      "Провести 5+ плейтестов core combat"
    ]},
  { name: "КОНТЕНТ", sub: "1 сектор + 5 контрактов", color: "#8b5ab5",
    actions: [
      "Построить Нижний Мидгард: environment art, tileset, освещение",
      "Реализовать аномалию сектора: Туман Шума",
      "Создать 5 контрактов с ветвлением A/B",
      "Записать голос Локки: кастинг + запись + интеграция (150+ реплик)",
      "Создать хаб Имир-1 с 2-3 визуальными состояниями",
      "Разместить 30+ даталогов и брифов по сектору и хабу",
      "Реализовать модульную архитектуру реактивности (3 var → 5)",
      "QA: протестировать 32 пути прохождения"
    ]},
  { name: "RETENTION", sub: "FTUE + Progression + Cadence", color: "#b5954a",
    actions: [
      "Спроектировать FTUE: первые 15 минут (4 концепта)",
      "Написать onboarding quest: от пробуждения до первого контракта",
      "Создать progression curve: milestone-график, reward schedule",
      "Спроектировать session pacing: target 25-40 мин, break points",
      "Создать Codex UI: лор, reputation, история выборов",
      "Заложить архитектуру endgame (пространство в codebase)",
      "Настроить daily/weekly cadence: миссии, challenges, streaks",
      "Провести 3 раунда retention-плейтестов: замерить D1/D7"
    ]},
  { name: "ФИНАНСИРОВАНИЕ", sub: "ИРИ + софин 5.7M ₽", color: "#4a8bb5",
    actions: [
      "Подготовить заявку на конкурс прототипов ИРИ (май 2026)",
      "Фреймировать Hell-V: «образ будущего» + связка с Гардарики",
      "Найти софинансирование 5.7M ₽ (30%)",
      "Составить production plan с этапами для договора ИРИ",
      "Рассчитать КПЭ по установкам: 50-100K за 6 мес",
      "Открыть отдельный расчётный счёт для проекта",
      "Подготовить план B: краудфандинг + angel investor",
      "Исследовать конкурс молодёжного контента (октябрь, до 60M)"
    ]},
  { name: "КОМАНДА", sub: "10 чел · Ростов-на-Дону", color: "#b57a4a",
    actions: [
      "Определить 10 ролей: lead prog, 2×3D, LD, narrative, VFX, UI, economy, QA, PM",
      "Разместить вакансии: hh.ru, DTF, Хабр, геймдев-чаты Ростова",
      "Дефицитные роли: искать удалённо из Москвы/СПб",
      "Провести game jam / тестовое: 48ч прототип Boreal cyberpunk",
      "Настроить pipeline: Git, Perforce, Jira/Notion, Discord",
      "Kick-off: NDD + style guide + lore bible для всей команды",
      "Назначить ownership: каждая core system = 1 ответственный",
      "Milestone reviews каждые 6 недель: playable build + ретро"
    ]},
  { name: "МАРКЕТИНГ", sub: "Community · Boreal cyberpunk USP", color: "#6a4ab5",
    actions: [
      "Создать Steam-страницу Hell-V: capsule art, описание, теги",
      "Запустить Discord-сервер: лор, dev-log, feedback, art",
      "Dev-log на DTF/Reddit/Twitter раз в 2 недели",
      "Подготовить announcement trailer (30-60 сек)",
      "Собрать 10K wishlists к моменту EA",
      "Закрытая альфа для 100-200 человек: feedback + контент",
      "Подготовить пресс-кит: screenshots, GIF, lore summary",
      "Подать Hell-V на ИГРОПРОМ (осень 2026)"
    ]}
];

const GOAL = "Запустить Hell-V: Осколки миров в Steam EA — 1 сектор, 5 контрактов, монетизация, 50K установок, D1 > 35%";

// State
let checkedActions = {};
let openDirs = {};
let filter = 'all';

function init() {
  // Load from memory (no localStorage)
  render();
}

function toggleAction(dirIdx, actIdx) {
  const key = `${dirIdx}-${actIdx}`;
  checkedActions[key] = !checkedActions[key];
  render();
}

function toggleDir(idx) {
  openDirs[idx] = !openDirs[idx];
  render();
}

function setFilter(f) {
  filter = f;
  render();
}

function getStats() {
  let total = 0, done = 0;
  const dirStats = DIRECTIONS.map((d, di) => {
    let dd = 0;
    d.actions.forEach((_, ai) => { 
      total++; 
      if (checkedActions[`${di}-${ai}`]) { done++; dd++; }
    });
    return { done: dd, total: 8 };
  });
  return { total, done, dirStats };
}

function calcPhi(done, total) {
  const progress = done / total;
  const dlr = 0.412 + progress * 0.053;
  const sigma_n = (1 - progress) * 0.78;
  const lambda = 0.55;
  return dlr - lambda * sigma_n;
}

function render() {
  const stats = getStats();
  const phi = calcPhi(stats.done, stats.total);
  const pct = stats.total > 0 ? (stats.done / stats.total * 100) : 0;
  
  let html = `
    <div class="header">
      <h1>HELL-V · ХАРАДА</h1>
      <div class="subtitle">64 ДЕЙСТВИЯ ОТ NDD ДО STEAM EARLY ACCESS</div>
      <div class="goal">${GOAL}</div>
    </div>
    
    <div class="total-progress">
      <span class="label">ПРОГРЕСС</span>
      <div class="bar-wrap">
        <div class="bar-fill" style="width: ${pct}%"></div>
      </div>
      <span class="count">${stats.done}/64</span>
    </div>
    
    <div class="phi-bar">
      <span class="phi-label">Φ(t) =</span>
      <span class="phi-value" style="color: ${phi > 0 ? '#4ab56a' : '#b54a4a'}">${phi.toFixed(3)}</span>
      <span class="phi-label" style="margin-left: 20px">DLR ≈ ${(0.412 + (stats.done/64)*0.053).toFixed(3)}</span>
      <span class="phi-status" style="color: ${phi > 0.3 ? '#4ab56a' : phi > 0 ? '#b5954a' : '#b54a4a'}">
        ${phi > 0.3 ? '● СИЛЬНАЯ' : phi > 0.1 ? '● УСТОЙЧИВАЯ' : phi > 0 ? '● НА ГРАНИ' : '● МЕРТВА'}
      </span>
    </div>
    
    <div class="tabs">
      <div class="tab ${filter === 'all' ? 'active' : ''}" onclick="setFilter('all')">Все (64)</div>
      <div class="tab ${filter === 'todo' ? 'active' : ''}" onclick="setFilter('todo')">Осталось (${64 - stats.done})</div>
      <div class="tab ${filter === 'done' ? 'active' : ''}" onclick="setFilter('done')">Готово (${stats.done})</div>
    </div>
    
    <div class="directions">
  `;
  
  DIRECTIONS.forEach((dir, di) => {
    const ds = stats.dirStats[di];
    const isOpen = openDirs[di];
    const dirPct = ds.done / ds.total * 100;
    
    let actionsHtml = '';
    dir.actions.forEach((act, ai) => {
      const isDone = !!checkedActions[`${di}-${ai}`];
      if (filter === 'todo' && isDone) return;
      if (filter === 'done' && !isDone) return;
      
      actionsHtml += `
        <div class="action-item ${isDone ? 'done' : ''}" onclick="toggleAction(${di}, ${ai})">
          <span class="action-num">${ai + 1}</span>
          <div class="action-check" style="border-color: ${isDone ? dir.color : 'var(--border)'}; background: ${isDone ? dir.color : 'transparent'}">
            <svg width="12" height="12" viewBox="0 0 12 12" fill="none"><path d="M2 6L5 9L10 3" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
          </div>
          <span class="action-text">${act}</span>
        </div>
      `;
    });
    
    html += `
      <div class="dir-card ${isOpen ? 'open' : ''}">
        <div class="dir-header" onclick="toggleDir(${di})">
          <div class="dir-num" style="background: ${dir.color}">${di + 1}</div>
          <div class="dir-info">
            <div class="dir-name">${dir.name}</div>
            <div class="dir-sub">${dir.sub}</div>
          </div>
          <div style="text-align: right">
            <div class="dir-progress" style="color: ${dir.color}">${ds.done}/8</div>
            <div class="dir-mini-bar">
              <div class="dir-mini-fill" style="width: ${dirPct}%; background: ${dir.color}"></div>
            </div>
          </div>
        </div>
        <div class="dir-actions">${actionsHtml}</div>
      </div>
    `;
  });
  
  html += `
    </div>
    <div class="footer">
      <div class="phi-quote">Φ(t) > 0 — пока действуешь, система жива</div>
      Clockwork Drakkar · Ростов-на-Дону · ORACLE.DECISION v9.6 · Метод Харада
    </div>
  `;
  
  document.getElementById('app').innerHTML = html;
}

init();
</script>
</body>
</html>
