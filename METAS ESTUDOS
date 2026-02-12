<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Metas e Projetos - Study RPG</title>
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root {
            --primary: #6c5ce7;
            --secondary: #a29bfe;
            --accent: #fdcb6e;
            --danger: #ff7675;
            --bg: #1a1a2e;
            --card: #16213e;
            --text: #e9ecef;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; }
        body { background-color: var(--bg); color: var(--text); padding: 20px; padding-bottom: 100px; }

        /* Estilo Gamer / Retro */
        .pixel-font { font-family: 'Press Start 2P', cursive; font-size: 10px; }

        header {
            background: var(--card);
            padding: 20px;
            border-radius: 20px;
            border: 2px solid var(--primary);
            margin-bottom: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .stats-container { display: flex; gap: 15px; }
        .stat-item { background: rgba(255,255,255,0.1); padding: 5px 10px; border-radius: 10px; text-align: center; }

        /* Dashboard de Progresso */
        .dashboard {
            background: var(--card);
            padding: 20px;
            border-radius: 20px;
            margin-bottom: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        #chartContainer { width: 200px; height: 200px; }

        /* Cards de Metas */
        .goal-card {
            background: var(--card);
            border-left: 5px solid var(--primary);
            padding: 15px;
            border-radius: 15px;
            margin-bottom: 15px;
            position: relative;
            transition: 0.3s;
        }

        .goal-card.urgent { border-left-color: var(--danger); }
        
        .deadline-tag {
            font-size: 0.7rem;
            background: var(--danger);
            padding: 2px 8px;
            border-radius: 5px;
            float: right;
        }

        .sugestao-box {
            font-size: 0.8rem;
            background: rgba(108, 92, 231, 0.2);
            padding: 10px;
            margin-top: 10px;
            border-radius: 8px;
            border-left: 3px solid var(--accent);
        }

        /* Botão Flutuante */
        .fab {
            position: fixed; bottom: 20px; right: 20px;
            width: 60px; height: 60px;
            background: var(--primary);
            border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 30px; border: none; color: white; cursor: pointer;
            box-shadow: 0 0 20px var(--primary);
        }

        /* Modal */
        .modal {
            display: none; position: fixed; top:0; left:0; width:100%; height:100%;
            background: rgba(0,0,0,0.8); z-index: 100;
            align-items: center; justify-content: center;
        }
        .modal-content {
            background: var(--card); width: 90%; max-width: 400px;
            padding: 25px; border-radius: 20px; border: 1px solid var(--secondary);
        }

        input, select {
            width: 100%; padding: 10px; margin: 10px 0;
            background: #0f3460; border: 1px solid var(--secondary);
            color: white; border-radius: 8px;
        }

        .btn-action {
            width: 100%; padding: 12px; background: var(--primary);
            border: none; color: white; border-radius: 10px; font-weight: bold; cursor: pointer;
        }

        .checkbox-custom {
            width: 30px; height: 30px; border: 2px solid var(--accent);
            border-radius: 50%; display: inline-block; cursor: pointer;
        }
        .done .checkbox-custom { background: var(--accent); }
    </style>
</head>
<body>

    <header>
        <div>
            <p class="pixel-font" style="color: var(--accent);">LEVEL 01</p>
            <h2 style="font-size: 1rem;">Estudante Herói</h2>
        </div>
        <div class="stats-container">
            <div class="stat-item">
                <p class="pixel-font">GOLD</p>
                <span id="goldCount">0</span>
            </div>
            <div class="stat-item">
                <p class="pixel-font">XP</p>
                <span id="xpCount">0</span>
            </div>
        </div>
    </header>

    <div class="dashboard">
        <h3 class="pixel-font" style="margin-bottom: 15px;">DOMÍNIO TOTAL</h3>
        <div id="chartContainer">
            <canvas id="progressChart"></canvas>
        </div>
    </div>

    <div id="goalsContainer">
        </div>

    <button class="fab" onclick="toggleModal(true)">+</button>

    <div class="modal" id="goalModal">
        <div class="modal-content">
            <h3 class="pixel-font">NOVA MISSÃO</h3>
            <input type="text" id="goalTitle" placeholder="Tema (ex: Anatomia, Python)">
            <label>Prazo Final:</label>
            <input type="date" id="goalDeadline">
            <label>Moedas de recompensa:</label>
            <input type="number" id="goalValue" value="50">
            <button class="btn-action" onclick="addGoal()">ACEITAR MISSÃO</button>
            <button onclick="toggleModal(false)" style="background:none; border:none; color:grey; width:100%; margin-top:10px;">Cancelar</button>
        </div>
    </div>

    <script>
        let goals = JSON.parse(localStorage.getItem('studyGoals')) || [];
        let gold = parseInt(localStorage.getItem('studyGold')) || 0;
        let xp = parseInt(localStorage.getItem('studyXP')) || 0;
        let myChart;

        function toggleModal(show) {
            document.getElementById('goalModal').style.display = show ? 'flex' : 'none';
        }

        function addGoal() {
            const title = document.getElementById('goalTitle').value;
            const deadline = document.getElementById('goalDeadline').value;
            const value = document.getElementById('goalValue').value;

            if(!title || !deadline) return alert("Preencha todos os campos!");

            const newGoal = {
                id: Date.now(),
                title,
                deadline,
                value: parseInt(value),
                completed: false,
                sugestao: gerarSugestao(title)
            };

            goals.push(newGoal);
            save();
            render();
            toggleModal(false);
        }

        function gerarSugestao(tema) {
            const dicas = [
                "Aplique a Técnica Pomodoro (25min foco / 5min descanso).",
                "Crie um Mapa Mental focando nos conceitos principais.",
                "Explique o tema para uma pessoa imaginária (Método Feynman).",
                "Faça 10 exercícios práticos sobre este tema hoje.",
                "Assista a um vídeo curto de introdução antes de ler a teoria."
            ];
            return dicas[Math.floor(Math.random() * dicas.length)];
        }

        function toggleComplete(id) {
            const goal = goals.find(g => g.id === id);
            if(!goal.completed) {
                gold += goal.value;
                xp += Math.floor(goal.value * 1.5);
                goal.completed = true;
            } else {
                gold -= goal.value;
                xp -= Math.floor(goal.value * 1.5);
                goal.completed = false;
            }
            save();
            render();
        }

        function deleteGoal(id) {
            goals = goals.filter(g => g.id !== id);
            save();
            render();
        }

        function save() {
            localStorage.setItem('studyGoals', JSON.stringify(goals));
            localStorage.setItem('studyGold', gold);
            localStorage.setItem('studyXP', xp);
        }

        function render() {
            document.getElementById('goldCount').innerText = gold;
            document.getElementById('xpCount').innerText = xp;
            
            const container = document.getElementById('goalsContainer');
            container.innerHTML = '';

            goals.forEach(goal => {
                const diffTime = new Date(goal.deadline) - new Date();
                const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
                const isUrgent = diffDays <= 2 && !goal.completed;

                const div = document.createElement('div');
                div.className = `goal-card ${goal.completed ? 'done' : ''} ${isUrgent ? 'urgent' : ''}`;
                div.innerHTML = `
                    <span class="deadline-tag">${goal.completed ? 'CONCLUÍDO' : 'Faltam ' + diffDays + ' dias'}</span>
                    <div style="display:flex; align-items:center; gap:15px;">
                        <div class="checkbox-custom" onclick="toggleComplete(${goal.id})"></div>
                        <div>
                            <h4 class="goal-title">${goal.title}</h4>
                            <p style="font-size:0.8rem; color:var(--accent)">💰 Recompensa: ${goal.value} moedas</p>
                        </div>
                    </div>
                    <div class="sugestao-box">
                        <strong>🛡️ Dica do Mestre:</strong> ${goal.sugestao}
                    </div>
                    <button onclick="deleteGoal(${goal.id})" style="background:none; border:none; color:var(--danger); font-size:0.7rem; margin-top:10px; cursor:pointer;">[Abandonar Missão]</button>
                `;
                container.appendChild(div);
            });

            updateChart();
        }

        function updateChart() {
            const completed = goals.filter(g => g.completed).length;
            const total = goals.length || 1;
            const percent = Math.round((completed / total) * 100);

            if (myChart) myChart.destroy();

            const ctx = document.getElementById('progressChart').getContext('2d');
            myChart = new Chart(ctx, {
                type: 'doughnut',
                data: {
                    datasets: [{
                        data: [completed, goals.length - completed],
                        backgroundColor: ['#6c5ce7', '#16213e'],
                        borderWidth: 0
                    }]
                },
                options: {
                    cutout: '80%',
                    plugins: {
                        tooltip: { enabled: false }
                    }
                }
            });
        }

        render();
    </script>
</body>
</html>
