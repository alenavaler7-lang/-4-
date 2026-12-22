<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Новогодний математический марафон — 4 класс</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: 'Segoe UI', Tahoma, sans-serif;
    background: linear-gradient(180deg, #0b1a3a 0%, #123a6b 50%, #1e5a96 100%);
    color: #fff;
    min-height: 100vh;
    padding: 20px;
  }
  .container { max-width: 800px; margin: 0 auto; position: relative; }
  h1 {
    text-align: center;
    font-size: 1.8rem;
    color: #ffe066;
    text-shadow: 0 0 12px rgba(255,224,102,.7);
    margin-bottom: 6px;
  }
  .subtitle { text-align: center; color: #bcd6f5; margin-bottom: 24px; }
  .snow { font-size: 1.4rem; text-align: center; margin-bottom: 10px; letter-spacing: 6px; }

  .sound-toggle {
    position: fixed;
    top: 16px;
    right: 16px;
    z-index: 100;
    width: 48px;
    height: 48px;
    border-radius: 50%;
    border: 2px solid #ffe066;
    background: rgba(11,26,58,.8);
    color: #ffe066;
    font-size: 1.3rem;
    cursor: pointer;
    transition: transform .2s, background .2s;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .sound-toggle:hover { transform: scale(1.08); background: rgba(255,224,102,.2); }
  .sound-toggle.muted { border-color: #888; color: #888; }

  .progress-wrap {
    background: rgba(255,255,255,.15);
    border-radius: 12px;
    height: 14px;
    margin-bottom: 20px;
    overflow: hidden;
  }
  .progress-bar {
    height: 100%;
    width: 0%;
    background: linear-gradient(90deg, #4facfe, #ffe066);
    transition: width .4s ease;
  }

  .question-card {
    background: rgba(255,255,255,.08);
    border: 1px solid rgba(255,255,255,.2);
    border-radius: 18px;
    padding: 22px;
    margin-bottom: 18px;
    backdrop-filter: blur(4px);
    animation: fadeIn .35s ease;
  }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .q-number {
    display: inline-block;
    background: #ffe066;
    color: #0b1a3a;
    font-weight: 700;
    border-radius: 50%;
    width: 32px; height: 32px;
    line-height: 32px;
    text-align: center;
    margin-right: 10px;
  }
  .q-text { font-size: 1.1rem; margin-bottom: 14px; line-height: 1.5; }
  .q-text b { color: #ffe066; }

  .answers { display: grid; gap: 10px; }
  .answer-btn {
    display: block;
    width: 100%;
    text-align: left;
    padding: 12px 16px;
    font-size: 1rem;
    border-radius: 12px;
    border: 2px solid rgba(255,255,255,.25);
    background: rgba(255,255,255,.06);
    color: #fff;
    cursor: pointer;
    transition: all .2s;
  }
  .answer-btn:hover:not(:disabled) {
    background: rgba(255,224,102,.15);
    border-color: #ffe066;
    transform: translateX(4px);
  }
  .answer-btn:disabled { cursor: default; }
  .answer-btn.correct {
    background: rgba(46,204,113,.35);
    border-color: #2ecc71;
    color: #d4ffe4;
    animation: pulseOk .4s ease;
  }
  .answer-btn.wrong {
    background: rgba(231,76,60,.35);
    border-color: #e74c3c;
    color: #ffd6d0;
    animation: shake .4s ease;
  }
  @keyframes pulseOk {
    0%,100% { transform: scale(1); }
    50% { transform: scale(1.03); }
  }
  @keyframes shake {
    0%,100% { transform: translateX(0); }
    25% { transform: translateX(-6px); }
    75% { transform: translateX(6px); }
  }
  .feedback {
    margin-top: 10px;
    font-weight: 600;
    min-height: 22px;
  }
  .feedback.ok { color: #2ecc71; }
  .feedback.no { color: #ff7b6b; }

  .result {
    display: none;
    text-align: center;
    background: rgba(255,224,102,.12);
    border: 2px solid #ffe066;
    border-radius: 18px;
    padding: 26px;
    margin-top: 10px;
    animation: fadeIn .5s ease;
  }
  .result h2 { color: #ffe066; margin-top: 0; }
  .result .score { font-size: 2rem; font-weight: 800; color: #fff; }
  .result .rank { font-size: 1.3rem; margin: 10px 0; }
  .result .stars { font-size: 1.8rem; letter-spacing: 6px; }

  .btn-restart {
    margin-top: 16px;
    padding: 12px 26px;
    font-size: 1rem;
    border-radius: 30px;
    border: none;
    background: linear-gradient(90deg, #ffe066, #ffb703);
    color: #0b1a3a;
    font-weight: 700;
    cursor: pointer;
    transition: transform .2s;
  }
  .btn-restart:hover { transform: scale(1.05); }

  @media (max-width: 480px) {
    h1 { font-size: 1.3rem; }
    .q-text { font-size: 1rem; }
  }
</style>
</head>
<body>

<button class="sound-toggle" id="soundToggle" title="Включить/выключить звук">🔊</button>

<div class="container">
  <div class="snow">❄️ ⛄ 🎄 🎁 ❄️</div>
  <h1>Новогодний математический марафон</h1>
  <p class="subtitle">4 класс · Выбери правильный ответ на каждом слайде</p>

  <div class="progress-wrap"><div class="progress-bar" id="progress"></div></div>

  <div id="quiz"></div>

  <div class="result" id="result">
    <h2>🎉 Марафон завершён! 🎉</h2>
    <div class="stars" id="stars"></div>
    <div class="score" id="score"></div>
    <div class="rank" id="rank"></div>
    <button class="btn-restart" onclick="restart()">Пройти заново 🔄</button>
  </div>
</div>

<script>
/* ================== ЗВУКОВОЙ ДВИЖОК ================== */
let soundOn = true;
let audioCtx = null;

function getCtx() {
  if (!audioCtx) {
    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  }
  if (audioCtx.state === 'suspended') audioCtx.resume();
  return audioCtx;
}

// Одна нота: частота, длительность, тип волны, громкость, задержка старта
function playTone(freq, duration, type = 'sine', volume = 0.2, delay = 0) {
  if (!soundOn) return;
  const ctx = getCtx();
  const osc = ctx.createOscillator();
  const gain = ctx.createGain();
  osc.type = type;
  osc.frequency.value = freq;
  const start = ctx.currentTime + delay;
  gain.gain.setValueAtTime(0, start);
  gain.gain.linearRampToValueAtTime(volume, start + 0.02);
  gain.gain.exponentialRampToValueAtTime(0.001, start + duration);
  osc.connect(gain).connect(ctx.destination);
  osc.start(start);
  osc.stop(start + duration + 0.05);
}

// Звук правильного ответа — весёлое арпеджио вверх (мажорное трезвучие)
function playCorrect() {
  playTone(523.25, 0.12, 'sine', 0.22, 0);     // C5
  playTone(659.25, 0.12, 'sine', 0.22, 0.10);  // E5
  playTone(783.99, 0.20, 'sine', 0.24, 0.20);  // G5
}

// Звук ошибки — короткий низкий "бзз"
function playWrong() {
  playTone(220, 0.15, 'sawtooth', 0.18, 0);
  playTone(174.61, 0.22, 'sawtooth', 0.18, 0.12);
}

// Звук перехода к следующему вопросу — лёгкий "дзынь"
function playNext() {
  playTone(880, 0.08, 'triangle', 0.12, 0);
}

// Финальный звук — победный аккорд + колокольчики
function playVictory() {
  const notes = [523.25, 659.25, 783.99, 1046.5]; // C5 E5 G5 C6
  notes.forEach((f, i) => playTone(f, 0.4, 'sine', 0.2, i * 0.12));
  // колокольчики сверху
  setTimeout(() => {
    playTone(1568, 0.15, 'triangle', 0.1, 0);
    playTone(1318.5, 0.15, 'triangle', 0.1, 0.12);
    playTone(1760, 0.25, 'triangle', 0.1, 0.24);
  }, 700);
}

// Звук нажатия кнопки звука
function playClick() {
  playTone(660, 0.06, 'square', 0.08, 0);
}

/* Кнопка вкл/выкл звука */
const soundToggle = document.getElementById('soundToggle');
soundToggle.addEventListener('click', () => {
  soundOn = !soundOn;
  soundToggle.textContent = soundOn ? '🔊' : '🔇';
  soundToggle.classList.toggle('muted', !soundOn);
  if (soundOn) playClick();
});

/* ================== ВОПРОСЫ ================== */
const questions = [
  { text: "Снеговик потерял пуговицы. Реши: <b>240 : 8 + 35</b>", answers: ["65", "55", "75", "45"], correct: 0 },
  { text: "Реши: <b>6 × 70 − 120</b>", answers: ["280", "300", "320", "420"], correct: 1 },
  { text: "Реши: <b>900 − 450 : 9</b>", answers: ["850", "800", "950", "750"], correct: 0 },
  { text: "Дед Мороз заготовил 8 мешков по 45 подарков. 120 подарков уже раздал. Сколько осталось?", answers: ["240", "360", "280", "220"], correct: 0 },
  { text: "Ёлку украшали 5 дней по 36 шаров. Потом 3 шара разбились. Сколько шаров осталось?", answers: ["180", "177", "183", "173"], correct: 1 },
  { text: "Снегурочка купила 4 гирлянды по 125 лампочек. В каждой перегорело 7. Сколько лампочек горит?", answers: ["500", "472", "486", "458"], correct: 1 },
  { text: "Найди периметр открытки: длина 15 см, ширина 9 см.", answers: ["24 см", "48 см", "135 см", "54 см"], correct: 1 },
  { text: "Площадь ковра под ёлкой 36 м². Ширина 4 м. Найди длину.", answers: ["9 м", "8 м", "32 м", "40 м"], correct: 0 },
  { text: "Сколько кубиков в ледяной крепости формы 3×3×3?", answers: ["9", "18", "27", "36"], correct: 2 },
  { text: "Найди x: <b>x × 6 = 420</b>", answers: ["60", "70", "80", "90"], correct: 1 },
  { text: "Найди x: <b>810 : x = 9</b>", answers: ["90", "80", "9", "100"], correct: 0 },
  { text: "Найди x: <b>700 − x = 360</b>", answers: ["440", "340", "360", "1040"], correct: 1 },
  { text: "Сколько минут в 2 часах?", answers: ["100", "120", "140", "200"], correct: 1 },
  { text: "Во сколько раз 800 больше 200?", answers: ["в 2 раза", "в 3 раза", "в 4 раза", "в 6 раз"], correct: 2 },
  { text: "Найди 1/4 от 100.", answers: ["20", "25", "40", "50"], correct: 1 },
  { text: "Сколько сантиметров в 3 м 5 дм?", answers: ["35 см", "305 см", "350 см", "3050 см"], correct: 2 },
  { text: "Чему равно произведение 25 × 4?", answers: ["75", "90", "100", "125"], correct: 2 },
  { text: "Расставь знаки: <b>6 ? 6 ? 6 = 6</b>. Какой вариант верный?", answers: ["6 × (6 : 6)", "6 + 6 − 6", "6 : 6 + 6", "6 + 6 : 6"], correct: 0 }
];

let current = 0;
let score = 0;
let locked = false;

const quizEl = document.getElementById('quiz');
const progressEl = document.getElementById('progress');
const resultEl = document.getElementById('result');

function renderQuestion() {
  if (current >= questions.length) {
    showResult();
    return;
  }
  locked = false;
  const q = questions[current];
  progressEl.style.width = (current / questions.length * 100) + '%';

  let html = `
    <div class="question-card">
      <div class="q-text"><span class="q-number">${current + 1}</span>${q.text}</div>
      <div class="answers">
  `;
  q.answers.forEach((ans, i) => {
    html += `<button class="answer-btn" data-index="${i}">${ans}</button>`;
  });
  html += `</div><div class="feedback" id="feedback"></div></div>`;
  quizEl.innerHTML = html;

  quizEl.querySelectorAll('.answer-btn').forEach(btn => {
    btn.addEventListener('click', () => handleAnswer(parseInt(btn.dataset.index)));
  });
}

function handleAnswer(index) {
  if (locked) return;
  locked = true;
  const q = questions[current];
  const buttons = quizEl.querySelectorAll('.answer-btn');
  const feedback = document.getElementById('feedback');

  buttons.forEach((btn, i) => {
    btn.disabled = true;
    if (i === q.correct) btn.classList.add('correct');
    if (i === index && index !== q.correct) btn.classList.add('wrong');
  });

  if (index === q.correct) {
    score++;
    feedback.textContent = '✅ Верно! Молодец!';
    feedback.className = 'feedback ok';
    playCorrect();
  } else {
    feedback.textContent = `❌ Неверно. Правильный ответ: ${q.answers[q.correct]}`;
    feedback.className = 'feedback no';
    playWrong();
  }

  setTimeout(() => {
    current++;
    playNext();
    renderQuestion();
  }, 1100);
}

function showResult() {
  progressEl.style.width = '100%';
  quizEl.innerHTML = '';
  resultEl.style.display = 'block';

  const total = questions.length;
  const percent = Math.round(score / total * 100);
  document.getElementById('score').textContent = `${score} из ${total} (${percent}%)`;

  let rank, stars;
  if (percent >= 90) { rank = '🥇 Главный волшебник математики'; stars = '⭐⭐⭐⭐⭐'; }
  else if (percent >= 70) { rank = '🥈 Снежный отличник'; stars = '⭐⭐⭐⭐'; }
  else if (percent >= 50) { rank = '🥉 Новогодний эрудит'; stars = '⭐⭐⭐'; }
  else { rank = '🎄 Снежинка-ученик — попробуй ещё!'; stars = '⭐⭐'; }

  document.getElementById('rank').textContent = rank;
  document.getElementById('stars').textContent = stars;

  playVictory();
}

function restart() {
  current = 0;
  score = 0;
  resultEl.style.display = 'none';
  progressEl.style.width = '0%';
  renderQuestion();
}

renderQuestion();
</script>
</body>
</html>
