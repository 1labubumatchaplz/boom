<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>지뢰찾기 PRO</title>

<style>
body {
    margin: 0;
    background: linear-gradient(135deg, #0f0f0f, #1c1c1c);
    color: white;
    font-family: Arial;
    text-align: center;
}

h1 {
    margin-top: 15px;
}

.controls {
    margin-top: 10px;
}

select, button {
    padding: 8px 12px;
    font-size: 14px;
    margin: 5px;
    border-radius: 6px;
    border: none;
    cursor: pointer;
}

#board {
    display: grid;
    justify-content: center;
    margin-top: 20px;
    gap: 3px;
}

.cell {
    width: 34px;
    height: 34px;
    background: #2f2f2f;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    cursor: pointer;
    border-radius: 6px;
    transition: all 0.15s ease;
    transform: scale(1);
}

.cell:hover {
    transform: scale(1.05);
    background: #3a3a3a;
}

.cell.open {
    background: #e0e0e0;
    color: black;
    animation: pop 0.2s ease;
}

@keyframes pop {
    0% { transform: scale(0.6); }
    100% { transform: scale(1); }
}

.cell.mine {
    background: #ff4d4d;
    animation: shake 0.3s;
}

@keyframes shake {
    0% { transform: translateX(0); }
    25% { transform: translateX(-3px); }
    50% { transform: translateX(3px); }
    75% { transform: translateX(-3px); }
    100% { transform: translateX(0); }
}

.cell.flag {
    background: #444;
    color: gold;
}
</style>
</head>

<body>

<h1>💣 지뢰찾기 PRO</h1>

<div class="controls">
    <select id="sizeSelect">
        <option value="10">10 x 10 (쉬움)</option>
        <option value="12">12 x 12 (보통)</option>
        <option value="16">16 x 16 (어려움)</option>
    </select>

    <button onclick="init()">🔁 시작</button>
</div>

<div id="board"></div>

<script>
let size = 10;
let mineCount = 15;

let board = document.getElementById("board");
let cells = [];
let mines = new Set();
let gameOver = false;
let firstClick = true;

let pressTimer = null;

// 난이도 설정
function getMineCount(size) {
    return Math.floor(size * size * 0.15);
}

// 초기화
function init() {

    size = parseInt(document.getElementById("sizeSelect").value);
    mineCount = getMineCount(size);

    board.innerHTML = "";
    board.style.gridTemplateColumns = `repeat(${size}, 34px)`;

    cells = [];
    mines = new Set();
    gameOver = false;
    firstClick = true;

    while (mines.size < mineCount) {
        mines.add(Math.floor(Math.random() * size * size));
    }

    for (let i = 0; i < size * size; i++) {

        const cell = document.createElement("div");
        cell.classList.add("cell");
        cell.dataset.index = i;

        cell.addEventListener("click", () => openCell(i, cell));

        cell.addEventListener("contextmenu", (e) => {
            e.preventDefault();
            toggleFlag(cell);
        });

        // 📱 모바일 0.3초 롱프레스
        cell.addEventListener("touchstart", () => {
            pressTimer = setTimeout(() => {
                toggleFlag(cell);
            }, 300);
        });

        cell.addEventListener("touchend", () => {
            clearTimeout(pressTimer);
        });

        board.appendChild(cell);
        cells.push(cell);
    }
}

// 깃발
function toggleFlag(cell) {
    if (gameOver) return;
    if (cell.classList.contains("open")) return;

    if (cell.classList.contains("flag")) {
        cell.classList.remove("flag");
        cell.textContent = "";
    } else {
        cell.classList.add("flag");
        cell.textContent = "🚩";
    }
}

// 지뢰 계산
function countMines(index) {
    let count = 0;

    const x = index % size;
    const y = Math.floor(index / size);

    for (let dy = -1; dy <= 1; dy++) {
        for (let dx = -1; dx <= 1; dx++) {

            const nx = x + dx;
            const ny = y + dy;

            if (nx >= 0 && nx < size && ny >= 0 && ny < size) {
                const nIndex = ny * size + nx;
                if (mines.has(nIndex)) count++;
            }
        }
    }
    return count;
}

// 지뢰 공개
function revealMines() {
    mines.forEach(i => {
        const cell = cells[i];
        cell.classList.add("mine");
        cell.textContent = "💣";
    });
}

// 자동 확장
function autoExpand(index) {

    const x = index % size;
    const y = Math.floor(index / size);

    for (let dy = -1; dy <= 1; dy++) {
        for (let dx = -1; dx <= 1; dx++) {

            const nx = x + dx;
            const ny = y + dy;

            if (nx >= 0 && nx < size && ny >= 0 && ny < size) {

                const nIndex = ny * size + nx;
                const cell = cells[nIndex];

                if (!cell.classList.contains("open") &&
                    !cell.classList.contains("flag")) {

                    openCell(nIndex, cell);
                }
            }
        }
    }
}

// 칸 열기
function openCell(index, cell) {

    if (gameOver) return;
    if (cell.classList.contains("open")) return;
    if (cell.classList.contains("flag")) return;

    if (firstClick) {
        firstClick = false;

        if (mines.has(index)) {
            mines.delete(index);

            let newMine;
            do {
                newMine = Math.floor(Math.random() * size * size);
            } while (mines.has(newMine) || newMine === index);

            mines.add(newMine);
        }
    }

    cell.classList.add("open");

    if (mines.has(index)) {
        cell.textContent = "💣";
        revealMines();
        gameOver = true;
        setTimeout(() => alert("💥 게임 오버!"), 100);
        return;
    }

    const count = countMines(index);

    if (count > 0) {
        cell.textContent = count;
    } else {
        autoExpand(index);
    }
}

</script>

</body>
</html>
