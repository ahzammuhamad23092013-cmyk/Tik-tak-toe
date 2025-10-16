<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Tic Tac Toe - 2 Pemain</title>
<style>
  body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: #282c34;
    color: #eee;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100vh;
    margin: 0;
  }
  h1 {
    margin-bottom: 10px;
    color: #61dafb;
  }
  #board {
    display: grid;
    grid-template-columns: repeat(3, 100px);
    grid-template-rows: repeat(3, 100px);
    gap: 10px;
  }
  .cell {
    background: #3a3f47;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 3rem;
    cursor: pointer;
    user-select: none;
    border-radius: 8px;
    transition: background 0.3s;
  }
  .cell:hover {
    background: #50575e;
  }
  .cell.disabled {
    cursor: not-allowed;
    color: #999;
  }
  #status {
    margin-top: 20px;
    font-size: 1.5rem;
  }
  button {
    margin-top: 15px;
    padding: 10px 20px;
    font-size: 1rem;
    background-color: #61dafb;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    color: #282c34;
    transition: background-color 0.3s;
  }
  button:hover {
    background-color: #21a1f1;
  }
</style>
</head>
<body>

<h1>Tic Tac Toe - 2 Pemain</h1>

<div id="board">
  <!-- Kotak akan diisi JS -->
</div>

<div id="status">Giliran: Pemain X</div>
<button id="restartBtn">Mulai Ulang</button>

<script>
  const boardElement = document.getElementById('board');
  const statusElement = document.getElementById('status');
  const restartBtn = document.getElementById('restartBtn');

  let board = ['', '', '', '', '', '', '', '', ''];
  let currentPlayer = 'X';
  let gameActive = true;

  const winningConditions = [
    [0,1,2], [3,4,5], [6,7,8], // baris
    [0,3,6], [1,4,7], [2,5,8], // kolom
    [0,4,8], [2,4,6]           // diagonal
  ];

  function handleCellClick(e) {
    const index = e.target.getAttribute('data-index');
    if (board[index] !== '' || !gameActive) return;

    board[index] = currentPlayer;
    e.target.textContent = currentPlayer;
    e.target.classList.add('disabled');

    if (checkWinner()) {
      statusElement.textContent = `Pemain ${currentPlayer} menang! 🎉`;
      gameActive = false;
      return;
    }

    if (board.every(cell => cell !== '')) {
      statusElement.textContent = 'Permainan seri! 🤝';
      gameActive = false;
      return;
    }

    currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
    statusElement.textContent = `Giliran: Pemain ${currentPlayer}`;
  }

  function checkWinner() {
    return winningConditions.some(condition => {
      const [a, b, c] = condition;
      return board[a] && board[a] === board[b] && board[b] === board[c];
    });
  }

  function restartGame() {
    board.fill('');
    gameActive = true;
    currentPlayer = 'X';
    statusElement.textContent = `Giliran: Pemain ${currentPlayer}`;
    Array.from(boardElement.children).forEach(cell => {
      cell.textContent = '';
      cell.classList.remove('disabled');
    });
  }

  function createBoard() {
    for (let i = 0; i < 9; i++) {
      const cell = document.createElement('div');
      cell.classList.add('cell');
      cell.setAttribute('data-index', i);
      cell.addEventListener('click', handleCellClick);
      boardElement.appendChild(cell);
    }
  }

  createBoard();
  restartBtn.addEventListener('click', restartGame);
</script>

</body>
</html>
