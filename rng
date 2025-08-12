<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Stickman RNG Battle</title>
  <style>
    body {
      font-family: sans-serif;
      background: #111;
      color: #fff;
      text-align: center;
      padding: 20px;
    }
    .stickman {
      font-size: 40px;
      line-height: 1;
      white-space: pre;
    }
    button {
      padding: 10px 20px;
      font-size: 18px;
      cursor: pointer;
      margin-top: 20px;
    }
    .log {
      margin-top: 20px;
      font-size: 18px;
      min-height: 60px;
    }
  </style>
</head>
<body>

<h1>Stickman RNG Battle</h1>

<div class="stickman" id="player1">O<br>|<br>/\</div>
<div style="margin: 10px; font-weight: bold;">VS</div>
<div class="stickman" id="player2">O<br>|<br>/\</div>

<button onclick="fight()">Fight!</button>

<div class="log" id="log">Click "Fight!" to start.</div>

<script>
  let player1HP = 10;
  let player2HP = 10;

  function fight() {
    if (player1HP <= 0 || player2HP <= 0) {
      document.getElementById('log').textContent = "Game over! Refresh to play again.";
      return;
    }

    // Random damage for each player (1–4)
    let p1Damage = Math.floor(Math.random() * 4) + 1;
    let p2Damage = Math.floor(Math.random() * 4) + 1;

    player1HP -= p2Damage;
    player2HP -= p1Damage;

    // Clamp at 0
    if (player1HP < 0) player1HP = 0;
    if (player2HP < 0) player2HP = 0;

    let logText = `You hit Stickman 2 for ${p1Damage} damage! (HP: ${player2HP})\n`;
    logText += `Stickman 2 hit you for ${p2Damage} damage! (HP: ${player1HP})`;

    if (player1HP <= 0 && player2HP <= 0) {
      logText += "\nIt's a draw!";
    } else if (player1HP <= 0) {
      logText += "\nYou lost!";
    } else if (player2HP <= 0) {
      logText += "\nYou won!";
    }

    document.getElementById('log').textContent = logText;
  }
</script>

</body>
</html>
