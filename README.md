<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Game Ular Tangga</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #2c3e50;
            color: #ecf0f1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }
        h1 { margin-bottom: 10px; }
        .game-container {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            justify-content: center;
            align-items: flex-start;
        }
        .board-wrapper {
            position: relative;
            width: 500px;
            height: 500px;
            border: 5px solid #34495e;
            border-radius: 8px;
            background-color: #fff;
            box-shadow: 0 10px 20px rgba(0,0,0,0.5);
        }
        .board {
            display: grid;
            grid-template-columns: repeat(10, 1fr);
            grid-template-rows: repeat(10, 1fr);
            width: 100%;
            height: 100%;
        }
        .cell {
            border: 1px solid #bdc3c7;
            display: flex;
            align-items: flex-start;
            justify-content: flex-start;
            padding: 2px;
            font-size: 12px;
            font-weight: bold;
            color: #2c3e50;
            position: relative;
            box-sizing: border-box;
        }
        .cell:nth-child(even) { background-color: #f1c40f; }
        .cell:nth-child(odd) { background-color: #ecf0f1; }
        
        /* Canvas untuk menggambar ular dan tangga */
        #linesCanvas {
            position: absolute;
            top: 0;
            left: 0;
            pointer-events: none;
            z-index: 1;
        }

        /* Pion Pemain */
        .player {
            width: 18px;
            height: 18px;
            border-radius: 50%;
            position: absolute;
            z-index: 2;
            transition: all 0.4s ease;
            border: 2px solid white;
            box-shadow: 0 2px 4px rgba(0,0,0,0.4);
        }
        #p1 { background-color: #e74c3c; } /* Merah */
        #p2 { background-color: #3498db; } /* Biru */

        /* Panel Kontrol */
        .controls {
            background-color: #34495e;
            padding: 20px;
            border-radius: 8px;
            width: 250px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.3);
            text-align: center;
        }
        .dice-box {
            width: 80px;
            height: 80px;
            background-color: white;
            color: #2c3e50;
            font-size: 40px;
            font-weight: bold;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 15px auto;
            border-radius: 12px;
            box-shadow: inset 0 0 10px rgba(0,0,0,0.2);
        }
        button {
            background-color: #27ae60;
            color: white;
            border: none;
            padding: 12px 24px;
            font-size: 16px;
            border-radius: 6px;
            cursor: pointer;
            width: 100%;
            font-weight: bold;
            transition: background 0.2s;
        }
        button:hover { background-color: #2ecc71; }
        button:disabled { background-color: #7f8c8d; cursor: not-allowed; }
        .btn-reset {
            background-color: #e67e22;
            margin-top: 10px;
        }
        .btn-reset:hover { background-color: #d35400; }
        
        .info { margin: 15px 0; font-size: 16px; }
        .p1-text { color: #ff7675; font-weight: bold; }
        .p2-text { color: #74b9ff; font-weight: bold; }
        .log {
            background-color: #2c3e50;
            padding: 10px;
            border-radius: 5px;
            height: 120px;
            overflow-y: auto;
            font-size: 13px;
            text-align: left;
            margin-top: 15px;
        }
        .legend {
            display: flex;
            justify-content: space-around;
            margin-top: 10px;
            font-size: 12px;
        }
    </style>
</head>
<body>

    <h1>Ular Tangga</h1>
    <div class="game-container">
        <div class="board-wrapper">
            <div class="board" id="board"></div>
            <canvas id="linesCanvas" width="500" height="500"></canvas>
            <div class="player" id="p1"></div>
            <div class="player" id="p2"></div>
        </div>

        <div class="controls">
            <div class="info">
                Giliran: <span id="turnIndicator" class="p1-text">Pemain 1 (Merah)</span>
            </div>
            <div class="dice-box" id="dice">🎲</div>
            <button id="rollBtn" onclick="rollDice()">Kocok Dadu</button>
            <button class="btn-reset" onclick="resetGame()">Ulangi Game</button>
            
            <div class="legend">
                <span style="color: #2ecc71;">━━ Tangga (Naik)</span>
                <span style="color: #e74c3c;">━━ Ular (Turun)</span>
            </div>

            <div class="log" id="log">
                <div>Selamat datang! Pemain 1 mulai duluan.</div>
            </div>
        </div>
    </div>

    <script>
        const boardEl = document.getElementById('board');
        const canvas = document.getElementById('linesCanvas');
        const ctx = canvas.getContext('2d');
        const p1El = document.getElementById('p1');
        const p2El = document.getElementById('p2');
        const diceEl = document.getElementById('dice');
        const rollBtn = document.getElementById('rollBtn');
        const turnIndicator = document.getElementById('turnIndicator');
        const logEl = document.getElementById('log');

        // Posisi Ular (Turun) dan Tangga (Naik)
        const jumps = {
            // Tangga
            4: 14, 9: 31, 20: 38, 28: 84, 40: 59, 63: 81, 71: 91,
            // Ular
            17: 7, 54: 34, 62: 19, 64: 60, 87: 24, 93: 73, 95: 75, 99: 78
        };

        let positions = { 1: 1, 2: 1 };
        let currentPlayer = 1;
        let isRolling = false;

        // 1. Membuat Papan 10x10 (Zig-zag dari bawah ke atas)
        function createBoard() {
            boardEl.innerHTML = '';
            for (let row = 9; row >= 0; row--) {
                let isEvenRow = row % 2 === 0;
                for (let col = 0; col < 10; col++) {
                    let num = isEvenRow 
                        ? (row * 10) + col + 1 
                        : (row * 10) + (10 - col);
                    
                    const cell = document.createElement('div');
                    cell.className = 'cell';
                    cell.id = `cell-${num}`;
                    cell.innerText = num;
                    boardEl.appendChild(cell);
                }
            }
            drawLines();
            updatePlayers();
        }

        // Mendapatkan koordinat tengah dari sebuah kotak
        function getCellCenter(num) {
            const cell = document.getElementById(`cell-${num}`);
            const x = cell.offsetLeft + cell.offsetWidth / 2;
            const y = cell.offsetTop + cell.offsetHeight / 2;
            return { x, y };
        }

        // 2. Menggambar Garis Ular dan Tangga
        function drawLines() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            for (let [start, end] of Object.entries(jumps)) {
                const pStart = getCellCenter(parseInt(start));
                const pEnd = getCellCenter(parseInt(end));
                const isLadder = end > start;

                ctx.beginPath();
                ctx.moveTo(pStart.x, pStart.y);
                ctx.lineTo(pEnd.x, pEnd.y);
                ctx.lineWidth = isLadder ? 8 : 6;
                ctx.strokeStyle = isLadder ? 'rgba(46, 204, 113, 0.7)' : 'rgba(231, 76, 60, 0.7)';
                ctx.lineCap = 'round';
                ctx.stroke();

                // Titik awal & akhir
                ctx.beginPath();
                ctx.arc(pStart.x, pStart.y, 5, 0, Math.PI * 2);
                ctx.fillStyle = isLadder ? '#27ae60' : '#c0392b';
                ctx.fill();
            }
        }

        // 3. Memperbarui Posisi Pion
        function updatePlayers() {
            const p1Pos = getCellCenter(positions[1]);
            const p2Pos = getCellCenter(positions[2]);

            // Sedikit digeser jika keduanya di kotak yang sama agar tidak bertumpuk
            const offset = positions[1] === positions[2] ? 8 : 0;

            p1El.style.left = `${p1Pos.x - 9 - offset}px`;
            p1El.style.top = `${p1Pos.y - 9}px`;

            p2El.style.left = `${p2Pos.x - 9 + offset}px`;
            p2El.style.top = `${p2Pos.y - 9}px`;
        }

        // 4. Fungsi Log
        function addLog(msg) {
            const div = document.createElement('div');
            div.innerText = msg;
            logEl.prepend(div);
        }

        // 5. Kocok Dadu & Jalankan Pemain
        function rollDice() {
            if (isRolling) return;
            isRolling = true;
            rollBtn.disabled = true;

            let rolls = 0;
            const interval = setInterval(() => {
                const tempVal = Math.floor(Math.random() * 6) + 1;
                diceEl.innerText = tempVal;
                rolls++;
                if (rolls >= 10) {
                    clearInterval(interval);
                    movePlayer(tempVal);
                }
            }, 60);
        }

        function movePlayer(steps) {
            let pName = `Pemain ${currentPlayer}`;
            let oldPos = positions[currentPlayer];
            let newPos = oldPos + steps;

            // Aturan harus pas di angka 100
            if (newPos > 100) {
                addLog(`${pName} dapat ${steps}, tapi melewati 100! Tetap di ${oldPos}.`);
                switchTurn();
                return;
            }

            positions[currentPlayer] = newPos;
            addLog(`${pName} dapat ${steps} -> pindah ke kotak ${newPos}.`);
            updatePlayers();

            // Cek apakah kena Ular atau Tangga
            setTimeout(() => {
                if (jumps[newPos]) {
                    const target = jumps[newPos];
                    if (target > newPos) {
                        addLog(`🪜 Yey! ${pName} naik tangga ke ${target}!`);
                    } else {
                        addLog(`🐍 Yah! ${pName} digigit ular, turun ke ${target}!`);
                    }
                    positions[currentPlayer] = target;
                    updatePlayers();
                }

                // Cek Kemenangan
                if (positions[currentPlayer] === 100) {
                    addLog(`🏆 SELAMAT! ${pName} MENANG!`);
                    alert(`Selamat! ${pName} memenangkan permainan!`);
                    rollBtn.disabled = true;
                    isRolling = false;
                    return;
                }

                switchTurn();
            }, 500);
        }

        function switchTurn() {
            currentPlayer = currentPlayer === 1 ? 2 : 1;
            if (currentPlayer === 1) {
                turnIndicator.innerText = "Pemain 1 (Merah)";
                turnIndicator.className = "p1-text";
            } else {
                turnIndicator.innerText = "Pemain 2 (Biru)";
                turnIndicator.className = "p2-text";
            }
            isRolling = false;
            rollBtn.disabled = false;
        }

        function resetGame() {
            positions = { 1: 1, 2: 1 };
            currentPlayer = 1;
            turnIndicator.innerText = "Pemain 1 (Merah)";
            turnIndicator.className = "p1-text";
            diceEl.innerText = "🎲";
            rollBtn.disabled = false;
            isRolling = false;
            logEl.innerHTML = '<div>Game direset! Pemain 1 mulai duluan.</div>';
            updatePlayers();
        }

        // Inisialisasi
        createBoard();
    </script>
</body>
</html>
