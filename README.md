# snack-game

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Snake Game by Kode Gurukul</title>
  <style>
    body {
  font-family: 'Segoe UI', sans-serif;
  background-color: #111;
  color: #fff;
  text-align: center;
  margin: 0;
  padding: 0;
}

.game-container {
  margin-top: 40px;
}

canvas {
  background-color: #222;
  border: 2px solid #444;
}

.info {
  margin-top: 10px;
}

#gameOver {
  margin-top: 20px;
}

button {
  padding: 8px 16px;
  margin-left: 10px;
  border: none;
  border-radius: 4px;
  background-color: #5cb85c;
  color: white;
  font-size: 16px;
  cursor: pointer;
}

button:hover {
  background-color: #4cae4c;
}

.hidden {
  display: none;
}
  </style>
</head>
<body>

  <!-- REMOVE -->
  <h1>Please subscribe my YouTube channel</h1>
  <a href="https://www.youtube.com/@coding_professor" 
     target="_blank" 
     style="display:inline-block; padding:12px 25px; background:red; color:white; 
            text-decoration:none; border-radius:6px; font-size:18px; font-family:sans-serif;">
    Subscribe Now
  </a>
  <!-- REMOVE -->
  
  <div class="game-container">
    <h1>Snake Game by coding_professor</h1>
    <canvas id="gameCanvas" width="400" 
    height="400"></canvas>
    <div class="info">
      <span>Score: <span id="score">0
      </span></span>
      <button id="restartBtn">Restart
      </button>
    </div>
    <div id="gameOver" class="hidden">
      <p>Game Over!</p>
      <button id="playAgainBtn">Play 
        Again</button>
    </div>
  </div>

  <script>
    const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const scoreDisplay = document.getElementById('score');
const gameOverDiv = document.getElementById('gameOver');
const restartBtn = document.getElementById('restartBtn');
const playAgainBtn = document.getElementById('playAgainBtn');

const box = 20;
const canvasSize = 400;

let snake;
let direction;
let food;
let score;
let game = null;

function initGame() {
  snake = [{ x: 9 * box, y: 10 * box }];
  direction = '';
  food = generateFood();
  score = 0;
  scoreDisplay.textContent = score;
  gameOverDiv.classList.add('hidden');
  if (game) clearInterval(game);
  game = setInterval(draw, 100);
}

function generateFood() {
  return {
    x: Math.floor(Math.random() * (canvasSize / box)) * box,
    y: Math.floor(Math.random() * (canvasSize / box)) * box,
  };
}

function draw() {
  ctx.clearRect(0, 0, canvasSize, canvasSize);

  for (let i = 0; i < snake.length; i++) {
    ctx.fillStyle = i === 0 ? '#0f0' : '#0a0';
    ctx.fillRect(snake[i].x, snake[i].y, box, box);
  }

  ctx.fillStyle = '#f00';
  ctx.fillRect(food.x, food.y, box, box);

  if (direction === '') return;

  let headX = snake[0].x;
  let headY = snake[0].y;

  if (direction === 'LEFT') headX -= box;
  if (direction === 'UP') headY -= box;
  if (direction === 'RIGHT') headX += box;
  if (direction === 'DOWN') headY += box;

  if (
    headX < 0 || headY < 0 ||
    headX >= canvasSize || headY >= canvasSize ||
    collision(headX, headY, snake)
  ) {
    clearInterval(game);
    game = null;
    gameOverDiv.classList.remove('hidden');
    return;
  }

  let newHead = { x: headX, y: headY };

  if (headX === food.x && headY === food.y) {
    score++;
    scoreDisplay.textContent = score;
    food = generateFood();
  } else {
    snake.pop();
  }

  snake.unshift(newHead);
}

function changeDirection(event) {
  const key = event.keyCode;

  if (!game) return; 

  if (key === 37 && direction !== 'RIGHT') direction = 'LEFT';
  else if (key === 38 && direction !== 'DOWN') direction = 'UP';
  else if (key === 39 && direction !== 'LEFT') direction = 'RIGHT';
  else if (key === 40 && direction !== 'UP') direction = 'DOWN';
}

function collision(x, y, array) {
  return array.some(part => part.x === x && part.y === y);
}

function restartGame() {
  initGame();
}

document.addEventListener('keydown', changeDirection);
restartBtn.addEventListener('click', restartGame);
playAgainBtn.addEventListener('click', restartGame);

initGame();
  </script>

</body>
</html>
