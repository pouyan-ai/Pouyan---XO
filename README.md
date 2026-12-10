# Pouyan---XO
XO
from http.server import HTTPServer, BaseHTTPRequestHandler

HTML = """
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Tic Tac Toe | Pouyan</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    background: #10131c;
    color: white;
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
}

.container {
    width: 90%;
    max-width: 420px;
    text-align: center;
}

h1 {
    font-size: 34px;
    letter-spacing: 3px;
    margin-bottom: 8px;
}

.subtitle {
    color: #858da3;
    margin-bottom: 30px;
}

.status {
    font-size: 17px;
    margin-bottom: 22px;
    color: #65d6ff;
    min-height: 24px;
}

.board {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
}

.cell {
    aspect-ratio: 1;
    background: #1c2230;
    border: 1px solid #30394b;
    border-radius: 14px;
    font-size: 52px;
    font-weight: bold;
    cursor: pointer;
    color: white;
    transition: 0.2s;
}

.cell:hover {
    background: #293449;
    transform: scale(1.03);
}

.cell.x {
    color: #58c9ff;
}

.cell.o {
    color: #ff6b91;
}

.cell.win {
    background: #24513e;
    border-color: #54e6a1;
}

.score {
    display: flex;
    justify-content: space-around;
    margin: 28px 0;
    background: #1c2230;
    border-radius: 12px;
    padding: 16px 5px;
}

.score div {
    color: #aab2c5;
    font-size: 13px;
}

.score span {
    display: block;
    font-size: 23px;
    color: white;
    margin-top: 7px;
}

button.restart {
    background: #58c9ff;
    border: none;
    padding: 13px 30px;
    border-radius: 9px;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
}

button.restart:hover {
    background: #8bdcff;
}

.footer {
    position: fixed;
    bottom: 17px;
    left: 0;
    width: 100%;
    text-align: center;
    color: #667087;
    font-size: 12px;
    letter-spacing: 2px;
}
</style>
</head>

<body>

<div class="container">

    <h1>TIC TAC TOE</h1>
    <div class="subtitle">Human vs Artificial Intelligence</div>

    <div class="status" id="status">
        Your turn (X)
    </div>

    <div class="board" id="board"></div>

    <div class="score">
        <div>
            YOU
            <span id="playerScore">0</span>
        </div>

        <div>
            DRAW
            <span id="drawScore">0</span>
        </div>

        <div>
            AI
            <span id="aiScore">0</span>
        </div>
    </div>

    <button class="restart" onclick="resetGame()">
        NEW GAME
    </button>

</div>

<div class="footer">Made by Pouyan</div>

<script>

let board = Array(9).fill("");

let gameOver = false;

let playerScore = 0;
let aiScore = 0;
let drawScore = 0;

const boardElement = document.getElementById("board");
const statusElement = document.getElementById("status");

function createBoard() {

    boardElement.innerHTML = "";

    for (let i = 0; i < 9; i++) {

        let cell = document.createElement("button");

        cell.className = "cell";
        cell.textContent = board[i];

        cell.onclick = () => playerMove(i);

        boardElement.appendChild(cell);
    }
}

function getWinner(b) {

    const lines = [
        [0,1,2], [3,4,5], [6,7,8],
        [0,3,6], [1,4,7], [2,5,8],
        [0,4,8], [2,4,6]
    ];

    for (let line of lines) {

        let [a,b1,c] = line;

        if (
            b[a] &&
            b[a] === b[b1] &&
            b[a] === b[c]
        ) {
            return {
                winner: b[a],
                line: line
            };
        }
    }

    return null;
}

function minimax(b, depth, isMaximizing) {

    let result = getWinner(b);

    if (result) {
        return result.winner === "O"
            ? 10 - depth
            : depth - 10;
    }

    if (!b.includes("")) {
        return 0;
    }

    if (isMaximizing) {

        let bestScore = -Infinity;

        for (let i = 0; i < 9; i++) {

            if (b[i] === "") {

                b[i] = "O";

                let score = minimax(
                    b,
                    depth + 1,
                    false
                );

                b[i] = "";

                bestScore = Math.max(
                    score,
                    bestScore
                );
            }
        }

        return bestScore;

    } else {

        let bestScore = Infinity;

        for (let i = 0; i < 9; i++) {

            if (b[i] === "") {

                b[i] = "X";

                let score = minimax(
                    b,
                    depth + 1,
                    true
                );

                b[i] = "";

                bestScore = Math.min(
                    score,
                    bestScore
                );
            }
        }

        return bestScore;
    }
}

function aiMove() {

    let bestScore = -Infinity;
    let bestMoves = [];

    for (let i = 0; i < 9; i++) {

        if (board[i] === "") {

            board[i] = "O";

            let score = minimax(
                board,
                0,
                false
            );

            board[i] = "";

            if (score > bestScore) {

                bestScore = score;
                bestMoves = [i];

            } else if (score === bestScore) {

                bestMoves.push(i);
            }
        }
    }

    if (bestMoves.length > 0) {

        let choice = bestMoves[
            Math.floor(Math.random() * bestMoves.length)
        ];

        board[choice] = "O";
    }

    createBoard();
    checkGame();
}

function playerMove(index) {

    if (gameOver || board[index] !== "") {
        return;
    }

    board[index] = "X";

    createBoard();

    if (checkGame()) {
        return;
    }

    gameOver = true;
    statusElement.textContent = "AI is thinking...";

    setTimeout(() => {

        gameOver = false;
        aiMove();

    }, 350);
}

function checkGame() {

    let result = getWinner(board);

    if (result) {

        gameOver = true;

        if (result.winner === "X") {

            playerScore++;
            statusElement.textContent = "You Win!";

        } else {

            aiScore++;
            statusElement.textContent = "AI Wins!";
        }

        document.getElementById("playerScore").textContent =
            playerScore;

        document.getElementById("aiScore").textContent =
            aiScore;

        result.line.forEach(i => {

            boardElement.children[i].classList.add("win");

        });

        return true;
    }

    if (!board.includes("")) {

        gameOver = true;

        drawScore++;

        document.getElementById("drawScore").textContent =
            drawScore;

        statusElement.textContent = "It's a Draw!";

        return true;
    }

    statusElement.textContent = "Your turn (X)";

    return false;
}

function resetGame() {

    board = Array(9).fill("");
    gameOver = false;

    statusElement.textContent = "Your turn (X)";

    createBoard();
}

createBoard();

</script>

</body>
</html>
"""


class GameServer(BaseHTTPRequestHandler):

    def do_GET(self):

        self.send_response(200)

        self.send_header(
            "Content-type",
            "text/html; charset=utf-8"
        )

        self.end_headers()

        self.wfile.write(HTML.encode("utf-8"))


server = HTTPServer(("0.0.0.0", 8000), GameServer)

print("Tic Tac Toe is running!")
print("Open: http://localhost:8000")

server.serve_forever()


