<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <title>Topu Yakala Oyunu</title>
  <style>
    body { font-family: Arial, sans-serif; text-align: center; background: #f5f5f5; }
    #game { width: 400px; height: 400px; margin: 20px auto; background: white; border: 2px solid #333; position: relative; }
    #ball { width: 40px; height: 40px; border-radius: 50%; background: red; position: absolute; cursor: pointer; }
  </style>
</head>
<body>
  <h1>🎯 Topu Yakala!</h1>
  <p>Puan: <span id="score">0</span></p>
  <div id="game">
    <div id="ball"></div>
  </div>

  <script>
    const ball = document.getElementById('ball');
    const game = document.getElementById('game');
    const scoreEl = document.getElementById('score');
    let score = 0;

    function moveBall() {
      const maxX = game.clientWidth - ball.clientWidth;
      const maxY = game.clientHeight - ball.clientHeight;
      const x = Math.random() * maxX;
      const y = Math.random() * maxY;
      ball.style.left = x + 'px';
      ball.style.top = y + 'px';
    }

    ball.addEventListener('click', () => {
      score++;
      scoreEl.textContent = score;
      moveBall();
    });

    moveBall();
  </script>
</body>
</html>
