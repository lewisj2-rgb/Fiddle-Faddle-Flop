[fiddle-faddle-flop (1).html](https://github.com/user-attachments/files/25495899/fiddle-faddle-flop.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fiddle Faddle Flop</title>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=Fredoka+One&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #f7f5f0;
    --surface: #ffffff;
    --border: #e0dbd0;
    --text: #2c2a26;
    --muted: #8a8478;
    --fiddle: #2d9e6b;
    --fiddle-bg: #eaf7f1;
    --faddle: #d9900a;
    --faddle-bg: #fef6e4;
    --flop: #c0392b;
    --flop-bg: #fdecea;
    --accent: #4a90d9;
    --radius: 12px;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Nunito', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 20px 16px 40px;
  }

  header {
    text-align: center;
    margin-bottom: 24px;
    padding-top: 8px;
  }

  h1 {
    font-family: 'Fredoka One', cursive;
    font-size: clamp(2rem, 6vw, 3rem);
    letter-spacing: 0.5px;
    color: var(--text);
    line-height: 1.1;
  }

  .subtitle {
    font-size: 0.9rem;
    color: var(--muted);
    margin-top: 4px;
    font-weight: 600;
  }

  /* MODE SELECT */
  #mode-screen {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 16px;
    margin-top: 20px;
  }

  .mode-label {
    font-size: 1.1rem;
    font-weight: 800;
    color: var(--text);
  }

  .mode-buttons {
    display: flex;
    gap: 16px;
  }

  .mode-btn {
    font-family: 'Fredoka One', cursive;
    font-size: 1.6rem;
    padding: 20px 36px;
    border: 3px solid var(--border);
    border-radius: var(--radius);
    background: var(--surface);
    color: var(--text);
    cursor: pointer;
    transition: all 0.15s ease;
    box-shadow: 0 2px 0 var(--border);
  }

  .mode-btn:hover {
    border-color: var(--accent);
    color: var(--accent);
    transform: translateY(-2px);
    box-shadow: 0 4px 0 #c5d9f0;
  }

  /* GAME SCREEN */
  #game-screen { display: none; width: 100%; max-width: 480px; }

  .game-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
    padding: 12px 16px;
    background: var(--surface);
    border-radius: var(--radius);
    border: 2px solid var(--border);
  }

  .guess-counter {
    font-size: 0.85rem;
    font-weight: 800;
    color: var(--muted);
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .guess-counter span {
    color: var(--text);
    font-size: 1.1rem;
  }

  .mode-badge {
    font-weight: 800;
    font-size: 0.8rem;
    color: var(--accent);
    background: #eaf2fb;
    padding: 4px 10px;
    border-radius: 20px;
    letter-spacing: 0.5px;
  }

  /* LEGEND */
  .legend {
    display: flex;
    gap: 12px;
    justify-content: center;
    margin-bottom: 20px;
    flex-wrap: wrap;
  }

  .legend-item {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 0.78rem;
    font-weight: 700;
  }

  .legend-dot {
    width: 14px; height: 14px;
    border-radius: 50%;
  }

  .dot-fiddle { background: var(--fiddle); }
  .dot-faddle { background: var(--faddle); }
  .dot-flop { background: #c0392b; }

  /* GUESS HISTORY */
  #guess-history {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-bottom: 20px;
    min-height: 0;
  }

  .guess-row {
    display: flex;
    gap: 8px;
    animation: slideIn 0.25s ease;
  }

  @keyframes slideIn {
    from { opacity: 0; transform: translateY(-8px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .digit-cell {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
    padding: 10px 6px 8px;
    border-radius: 10px;
    border: 2px solid transparent;
    transition: all 0.2s ease;
  }

  .digit-cell.fiddle {
    background: var(--fiddle-bg);
    border-color: #a8dfc5;
  }
  .digit-cell.faddle {
    background: var(--faddle-bg);
    border-color: #f5d08a;
  }
  .digit-cell.flop {
    background: var(--flop-bg);
    border-color: #f1a9a0;
  }

  .digit-num {
    font-family: 'Fredoka One', cursive;
    font-size: 1.8rem;
    line-height: 1;
  }

  .fiddle .digit-num { color: var(--fiddle); }
  .faddle .digit-num { color: var(--faddle); }
  .flop .digit-num { color: var(--flop); }

  .digit-label {
    font-size: 0.65rem;
    font-weight: 800;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .fiddle .digit-label { color: var(--fiddle); }
  .faddle .digit-label { color: var(--faddle); }
  .flop .digit-label { color: var(--flop); }

  /* INPUT AREA */
  #input-area {
    background: var(--surface);
    border: 2px solid var(--border);
    border-radius: var(--radius);
    padding: 16px;
  }

  .input-row {
    display: flex;
    gap: 8px;
    margin-bottom: 12px;
    justify-content: center;
  }

  .digit-input {
    width: 60px;
    height: 70px;
    font-family: 'Fredoka One', cursive;
    font-size: 2rem;
    text-align: center;
    border: 2px solid var(--border);
    border-radius: 10px;
    background: var(--bg);
    color: var(--text);
    outline: none;
    transition: border-color 0.15s;
    -moz-appearance: textfield;
  }

  .digit-input::-webkit-outer-spin-button,
  .digit-input::-webkit-inner-spin-button { -webkit-appearance: none; }

  .digit-input:focus {
    border-color: var(--accent);
    background: #f0f6fd;
  }

  .error-msg {
    font-size: 0.82rem;
    font-weight: 700;
    color: #c0392b;
    text-align: center;
    min-height: 20px;
    margin-bottom: 8px;
  }

  .submit-btn {
    width: 100%;
    font-family: 'Fredoka One', cursive;
    font-size: 1.2rem;
    padding: 12px;
    border: none;
    border-radius: 10px;
    background: var(--text);
    color: white;
    cursor: pointer;
    transition: all 0.15s ease;
    letter-spacing: 0.5px;
  }

  .submit-btn:hover:not(:disabled) {
    background: #1a1816;
    transform: translateY(-1px);
  }

  .submit-btn:disabled {
    opacity: 0.4;
    cursor: not-allowed;
  }

  /* END SCREEN */
  #end-screen {
    display: none;
    text-align: center;
    background: var(--surface);
    border: 2px solid var(--border);
    border-radius: var(--radius);
    padding: 28px 24px;
    margin-top: 16px;
    animation: slideIn 0.3s ease;
  }

  .end-icon { font-size: 3rem; margin-bottom: 8px; }

  .end-title {
    font-family: 'Fredoka One', cursive;
    font-size: 1.8rem;
    margin-bottom: 6px;
  }

  .end-detail {
    font-size: 0.95rem;
    font-weight: 600;
    color: var(--muted);
    margin-bottom: 20px;
  }

  .secret-reveal {
    font-family: 'Fredoka One', cursive;
    font-size: 2.4rem;
    letter-spacing: 6px;
    color: var(--text);
    margin-bottom: 20px;
  }

  .play-again-btn {
    font-family: 'Fredoka One', cursive;
    font-size: 1.1rem;
    padding: 12px 32px;
    border: none;
    border-radius: 10px;
    background: var(--accent);
    color: white;
    cursor: pointer;
    margin: 4px;
    transition: all 0.15s ease;
  }

  .play-again-btn:hover { background: #3a7ec9; transform: translateY(-1px); }

  .change-mode-btn {
    font-family: 'Nunito', sans-serif;
    font-size: 0.9rem;
    font-weight: 700;
    padding: 10px 20px;
    border: 2px solid var(--border);
    border-radius: 10px;
    background: transparent;
    color: var(--muted);
    cursor: pointer;
    margin: 4px;
    transition: all 0.15s ease;
  }

  .change-mode-btn:hover { border-color: var(--text); color: var(--text); }

  /* CONFETTI */
  #confetti-canvas {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none;
    z-index: 999;
  }

  /* EMPTY ROW PLACEHOLDERS */
  .empty-row {
    display: flex;
    gap: 8px;
  }

  .empty-cell {
    flex: 1;
    height: 78px;
    border-radius: 10px;
    border: 2px dashed var(--border);
    background: transparent;
  }
</style>
</head>
<body>

<canvas id="confetti-canvas"></canvas>

<header>
  <h1>Fiddle Faddle Flop</h1>
  <p class="subtitle">Guess the secret number!</p>
</header>

<!-- MODE SELECT -->
<div id="mode-screen">
  <p class="mode-label">Choose your challenge:</p>
  <div class="mode-buttons">
    <button class="mode-btn" onclick="startGame(3)">3 digits</button>
    <button class="mode-btn" onclick="startGame(4)">4 digits</button>
  </div>
</div>

<!-- GAME SCREEN -->
<div id="game-screen">
  <div class="game-header">
    <div class="guess-counter">Guesses left: <span id="guesses-left">5</span></div>
    <div class="mode-badge" id="mode-badge">3-Digit</div>
  </div>

  <div class="legend">
    <div class="legend-item"><div class="legend-dot dot-fiddle"></div> Fiddle = right digit, right place</div>
    <div class="legend-item"><div class="legend-dot dot-faddle"></div> Faddle = right digit, wrong place</div>
    <div class="legend-item"><div class="legend-dot dot-flop"></div> Flop = not in number</div>
  </div>

  <div id="guess-history"></div>
  <div id="empty-rows"></div>

  <div id="input-area">
    <div class="input-row" id="input-row"></div>
    <div class="error-msg" id="error-msg"></div>
    <button class="submit-btn" id="submit-btn" onclick="submitGuess()">Check My Guess</button>
  </div>

  <div id="end-screen">
    <div class="end-icon" id="end-icon"></div>
    <div class="end-title" id="end-title"></div>
    <div class="end-detail" id="end-detail"></div>
    <div class="secret-reveal" id="secret-reveal"></div>
    <div>
      <button class="play-again-btn" id="play-again-btn" onclick="playAgain()">Play Again</button>
      <button class="change-mode-btn" onclick="changeMode()">Change Mode</button>
    </div>
  </div>
</div>

<!-- AUDIO -->
<script>
const AudioCtx = window.AudioContext || window.webkitAudioContext;
let audioCtx = null;

function getAudioCtx() {
  if (!audioCtx) audioCtx = new AudioCtx();
  return audioCtx;
}

function playTone(freq, type, duration, gainVal = 0.3, delay = 0) {
  try {
    const ctx = getAudioCtx();
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.type = type;
    osc.frequency.setValueAtTime(freq, ctx.currentTime + delay);
    gain.gain.setValueAtTime(gainVal, ctx.currentTime + delay);
    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + delay + duration);
    osc.start(ctx.currentTime + delay);
    osc.stop(ctx.currentTime + delay + duration);
  } catch(e) {}
}

function soundCorrectDigit() {
  playTone(440, 'sine', 0.12, 0.2);
}

function soundSubmit() {
  playTone(300, 'triangle', 0.1, 0.15);
  playTone(380, 'triangle', 0.1, 0.15, 0.08);
}

function soundError() {
  playTone(200, 'sawtooth', 0.15, 0.2);
}

function soundWin() {
  const notes = [523, 659, 784, 1047];
  notes.forEach((f, i) => playTone(f, 'sine', 0.3, 0.25, i * 0.12));
}

function soundLose() {
  playTone(300, 'sawtooth', 0.2, 0.3);
  playTone(220, 'sawtooth', 0.3, 0.3, 0.25);
}

function soundFiddle() { playTone(660, 'sine', 0.1, 0.2); }
function soundFaddle() { playTone(440, 'triangle', 0.1, 0.2); }
function soundFlop()   { playTone(220, 'sine', 0.1, 0.15); }

// GAME STATE
let secret = [];
let digitCount = 3;
let guessesLeft = 5;
let guessCount = 0;
let gameOver = false;

function generateSecret(n) {
  const result = [];
  // First digit: 1-9 (no leading zero)
  result.push(1 + Math.floor(Math.random() * 9));
  // Remaining digits: 0-9, repeats allowed
  for (let i = 1; i < n; i++) {
    result.push(Math.floor(Math.random() * 10));
  }
  return result;
}

function startGame(n) {
  digitCount = n;
  guessesLeft = 5;
  guessCount = 0;
  gameOver = false;
  secret = generateSecret(n);

  document.getElementById('mode-screen').style.display = 'none';
  document.getElementById('game-screen').style.display = 'block';
  document.getElementById('end-screen').style.display = 'none';
  document.getElementById('guess-history').innerHTML = '';
  document.getElementById('error-msg').textContent = '';
  document.getElementById('mode-badge').textContent = n + '-Digit';
  document.getElementById('guesses-left').textContent = 5;

  buildInputs(n);
  buildEmptyRows(n, 5);
  document.getElementById('input-area').style.display = 'block';
  document.getElementById('submit-btn').disabled = false;

  // focus first input
  setTimeout(() => {
    const inputs = document.querySelectorAll('.digit-input');
    if (inputs[0]) inputs[0].focus();
  }, 50);
}

function buildInputs(n) {
  const row = document.getElementById('input-row');
  row.innerHTML = '';
  for (let i = 0; i < n; i++) {
    const inp = document.createElement('input');
    inp.type = 'number';
    inp.className = 'digit-input';
    inp.maxLength = 1;
    inp.min = 0; inp.max = 9;
    inp.dataset.index = i;
    inp.addEventListener('input', onDigitInput);
    inp.addEventListener('keydown', onDigitKeydown);
    inp.addEventListener('focus', () => inp.select());
    row.appendChild(inp);
  }
}

function onDigitInput(e) {
  const inp = e.target;
  const val = inp.value.replace(/[^0-9]/g, '');
  inp.value = val.length > 1 ? val[val.length - 1] : val;
  document.getElementById('error-msg').textContent = '';
  if (inp.value.length === 1) {
    soundCorrectDigit();
    const next = inp.parentElement.children[parseInt(inp.dataset.index) + 1];
    if (next) next.focus();
  }
}

function onDigitKeydown(e) {
  const inp = e.target;
  const idx = parseInt(inp.dataset.index);
  if (e.key === 'Backspace' && inp.value === '') {
    const prev = inp.parentElement.children[idx - 1];
    if (prev) { prev.focus(); prev.value = ''; }
  }
  if (e.key === 'Enter') submitGuess();
  if (e.key === 'ArrowLeft' && idx > 0) inp.parentElement.children[idx - 1].focus();
  if (e.key === 'ArrowRight' && idx < digitCount - 1) inp.parentElement.children[idx + 1].focus();
}

function buildEmptyRows(n, count) {
  const container = document.getElementById('empty-rows');
  container.innerHTML = '';
  for (let r = 0; r < count; r++) {
    const row = document.createElement('div');
    row.className = 'empty-row';
    row.id = 'empty-' + r;
    row.style.gap = '8px';
    row.style.marginBottom = '10px';
    for (let c = 0; c < n; c++) {
      const cell = document.createElement('div');
      cell.className = 'empty-cell';
      row.appendChild(cell);
    }
    container.appendChild(row);
  }
}

function submitGuess() {
  if (gameOver) return;
  const inputs = document.querySelectorAll('.digit-input');
  const vals = Array.from(inputs).map(i => i.value);

  // Validation
  if (vals.some(v => v === '')) {
    document.getElementById('error-msg').textContent = 'Please fill in all digits!';
    soundError();
    return;
  }

  const digits = vals.map(Number);

  document.getElementById('error-msg').textContent = '';
  soundSubmit();

  // Score — handles repeated digits correctly
  const clues = new Array(digitCount).fill('flop');
  const secretUsed = new Array(digitCount).fill(false);
  const guessUsed  = new Array(digitCount).fill(false);

  // First pass: find Fiddles
  for (let i = 0; i < digitCount; i++) {
    if (digits[i] === secret[i]) {
      clues[i] = 'fiddle';
      secretUsed[i] = true;
      guessUsed[i]  = true;
    }
  }

  // Second pass: find Faddles
  for (let i = 0; i < digitCount; i++) {
    if (guessUsed[i]) continue;
    for (let j = 0; j < digitCount; j++) {
      if (secretUsed[j]) continue;
      if (digits[i] === secret[j]) {
        clues[i] = 'faddle';
        secretUsed[j] = true;
        break;
      }
    }
  }

  // Play clue sounds with delay
  clues.forEach((c, i) => {
    setTimeout(() => {
      if (c === 'fiddle') soundFiddle();
      else if (c === 'faddle') soundFaddle();
      else soundFlop();
    }, i * 150);
  });

  // Add row to history
  guessCount++;
  guessesLeft--;
  document.getElementById('guesses-left').textContent = guessesLeft;

  // Remove the first empty row placeholder
  const emptyRow = document.getElementById('empty-' + (guessCount - 1));
  if (emptyRow) emptyRow.remove();

  addGuessRow(digits, clues);

  // Clear inputs
  Array.from(inputs).forEach(i => i.value = '');
  inputs[0].focus();

  const won = clues.every(c => c === 'fiddle');

  if (won) {
    setTimeout(() => endGame(true), 300);
  } else if (guessesLeft === 0) {
    setTimeout(() => endGame(false), 300);
  }
}

function addGuessRow(digits, clues) {
  const history = document.getElementById('guess-history');
  const row = document.createElement('div');
  row.className = 'guess-row';

  digits.forEach((d, i) => {
    const cell = document.createElement('div');
    cell.className = 'digit-cell ' + clues[i];

    const num = document.createElement('div');
    num.className = 'digit-num';
    num.textContent = d;

    const label = document.createElement('div');
    label.className = 'digit-label';
    label.textContent = clues[i].charAt(0).toUpperCase() + clues[i].slice(1);

    cell.appendChild(num);
    cell.appendChild(label);
    row.appendChild(cell);
  });

  history.appendChild(row);
}

function endGame(won) {
  gameOver = true;
  document.getElementById('submit-btn').disabled = true;
  document.getElementById('input-area').style.display = 'none';

  // Remove remaining empty rows
  document.getElementById('empty-rows').innerHTML = '';

  const endScreen = document.getElementById('end-screen');
  endScreen.style.display = 'block';

  document.getElementById('secret-reveal').textContent = secret.join('  ');

  if (won) {
    soundWin();
    document.getElementById('end-icon').textContent = '🎉';
    document.getElementById('end-title').textContent = 'You got it!';
    document.getElementById('end-detail').textContent =
      guessCount === 1 ? 'First try — incredible!' :
      `Solved in ${guessCount} guess${guessCount > 1 ? 'es' : ''}!`;
    launchConfetti();
  } else {
    soundLose();
    document.getElementById('end-icon').textContent = '😔';
    document.getElementById('end-title').textContent = 'Better luck next time!';
    document.getElementById('end-detail').textContent = 'The secret number was:';
  }
}

function playAgain() {
  startGame(digitCount);
}

function changeMode() {
  document.getElementById('game-screen').style.display = 'none';
  document.getElementById('mode-screen').style.display = 'flex';
}

// CONFETTI
function launchConfetti() {
  const canvas = document.getElementById('confetti-canvas');
  const ctx = canvas.getContext('2d');
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;

  const colors = ['#2d9e6b','#d9900a','#4a90d9','#e74c3c','#9b59b6','#f39c12'];
  const pieces = Array.from({length: 120}, () => ({
    x: Math.random() * canvas.width,
    y: -20 - Math.random() * 100,
    w: 8 + Math.random() * 8,
    h: 4 + Math.random() * 4,
    color: colors[Math.floor(Math.random() * colors.length)],
    rot: Math.random() * Math.PI * 2,
    vx: (Math.random() - 0.5) * 4,
    vy: 2 + Math.random() * 4,
    vr: (Math.random() - 0.5) * 0.2,
    alpha: 1
  }));

  let frame = 0;
  function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    pieces.forEach(p => {
      p.x += p.vx;
      p.y += p.vy;
      p.rot += p.vr;
      if (frame > 80) p.alpha = Math.max(0, p.alpha - 0.015);
      ctx.save();
      ctx.globalAlpha = p.alpha;
      ctx.translate(p.x, p.y);
      ctx.rotate(p.rot);
      ctx.fillStyle = p.color;
      ctx.fillRect(-p.w/2, -p.h/2, p.w, p.h);
      ctx.restore();
    });
    frame++;
    if (frame < 160) requestAnimationFrame(draw);
    else ctx.clearRect(0, 0, canvas.width, canvas.height);
  }
  draw();
}
</script>
</body>
</html>
