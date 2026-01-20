<style>
    @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Rajdhani:wght@500;700&display=swap');

    body {
        background-color: #0a0212; /* Fundo roxo ultra escuro */
        color: #bc13fe; /* Roxo Neon */
        font-family: 'Rajdhani', sans-serif;
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        margin: 0;
        padding: 20px;
    }

    .terminal-box {
        width: 100%;
        max-width: 400px;
        background: rgba(20, 5, 35, 0.95);
        border: 2px solid #bc13fe;
        box-shadow: 0 0 30px rgba(188, 19, 254, 0.2);
        padding: 25px;
        border-radius: 5px;
        position: relative;
    }

    /* Linhas decorativas futuristas */
    .terminal-box::before {
        content: "";
        position: absolute;
        top: 0; left: 0; width: 100%; height: 100%;
        background: linear-gradient(rgba(188, 19, 254, 0.05) 1px, transparent 1px);
        background-size: 100% 4px;
        pointer-events: none;
    }

    .menu {
        display: flex;
        justify-content: space-between;
        font-size: 10px;
        border-bottom: 1px solid #5a189a;
        padding-bottom: 8px;
        margin-bottom: 15px;
        font-family: 'Orbitron', sans-serif;
    }

    .header {
        text-align: center;
        margin-bottom: 20px;
    }

    h1 {
        font-family: 'Orbitron', sans-serif;
        font-size: 18px;
        margin: 0;
        text-shadow: 0 0 15px #bc13fe;
        text-transform: uppercase;
    }

    .section-title {
        font-size: 11px;
        background: #bc13fe;
        color: #000;
        padding: 3px 8px;
        display: block;
        margin: 15px 0 10px 0;
        font-weight: bold;
        text-transform: uppercase;
    }

    .campo { margin-bottom: 12px; }

    label {
        font-size: 11px;
        display: block;
        margin-bottom: 4px;
        font-weight: 700;
        letter-spacing: 1px;
    }

    input, textarea {
        width: 100%;
        background: rgba(0, 0, 0, 0.8);
        border: 1px solid #5a189a;
        color: #e0aaff;
        padding: 10px;
        font-size: 13px;
        outline: none;
        box-sizing: border-box;
    }

    input:focus, textarea:focus { 
        border-color: #bc13fe; 
        box-shadow: 0 0 10px rgba(188, 19, 254, 0.5); 
    }

    textarea { height: 60px; resize: none; }

    .btn-transmitir {
        width: 100%;
        padding: 15px;
        margin-top: 20px;
        background: transparent;
        border: 2px solid #bc13fe;
        color: #bc13fe;
        font-family: 'Orbitron', sans-serif;
        font-weight: bold;
        cursor: pointer;
        font-size: 12px;
        transition: 0.4s;
        text-transform: uppercase;
    }

    .btn-transmitir:hover {
        background: #bc13fe;
        color: #000;
        box-shadow: 0 0 25px #bc13fe;
    }
</style>

<div class="terminal-box">
    <div class="menu">
        <span>CORE: IMPÉRIO_V3</span>
        <span>STATUS: ACTIVE</span>
    </div>

    <div class="header">
        <h1>Entrada de Cidadão</h1>
    </div>

    <form id="rpForm">
        <span class="section-title">Dados de Registro</span>
        <div class="campo"><label>NOME RP</label><input type="text" id="nome" required></div>
        <div class="campo"><label>NICK ROBLOX</label><input type="text" id="nick_roblox" required></div>
        <div class="campo"><label>NICK DISCORD</label><input type="text" id="nick_discord" required></div>
        
        <div style="display: flex; gap: 10px;">
            <div class="campo" style="flex: 1;"><label>IDADE RP</label><input type="number" id="idade"></div>
            <div class="campo" style="flex: 1;"><label>GÊNERO</label><input type="text" id="genero"></div>
        </div>

        <span class="section-title">Filtro de Conhecimento</span>
        <div class="campo"><label>ANTI-RP / METAGAMING</label><textarea id="rp1" required></textarea></div>
        <div class="campo"><label>POWERGAMING / COMBAT LOGGING</label><textarea id="rp2" required></textarea></div>

        <span class="section-title">Trajetória</span>
        <div class="campo"><label>PROFISSÃO</label><input type="text" id="profissao"></div>
        <div class="campo"><label>HISTÓRIA (DETALHADA)</label><textarea id="historia" required></textarea></div>

        <button type="button" class="btn-transmitir" onclick="transmitir()">Transmitir Dados</button>
    </form>
</div>

<script>
    async function transmitir() {
        const webhook = "https://discord.com/api/webhooks/1463215717330456586/oJPre1Bm__uAuKFdGLR7pElMTn0XIZB2i-rbyUC9zwLORIrZgsT7t-nwpK1i501v37m6";
        
        const r1 = document.getElementById('rp1').value.toLowerCase();
        const r2 = document.getElementById('rp2').value.toLowerCase();
        const hist = document.getElementById('historia').value.toLowerCase();

        // Bloqueio de respostas proibidas
        if (r1.includes("nao sei") || r1.includes("não sei") || r1.length < 5 || 
            r2.includes("nao sei") || r2.includes("não sei") ||
            hist.length < 20) {
            alert("SISTEMA: Respostas insuficientes ou inválidas detectadas.");
            return;
        }

        const payload = {
            embeds: [{
                title: "🔮 NOVO CIDADÃO - IMPÉRIO CITY",
                color: 12325886, // Cor Roxa em Decimal
                fields: [
                    { name: "👤 Nome RP", value: document.getElementById('nome').value, inline: true },
                    { name: "🎮 Roblox", value: document.getElementById('nick_roblox').value, inline: true },
                    { name: "💬 Discord", value: document.getElementById('nick_discord').value, inline: true },
                    { name: "🎂 Idade/Gênero", value: document.getElementById('idade').value + " / " + document.getElementById('genero').value, inline: true },
                    { name: "🧠 Conhecimento", value: "Q1: " + r1 + "\nQ2: " + r2 },
                    { name: "📖 História", value: hist }
                ],
                timestamp: new Date()
            }]
        };

        try {
            const res = await fetch(webhook, {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify(payload)
            });
            if(res.ok) alert("TRANSMISSÃO CONCLUÍDA!");
            else alert("ERRO NA TRANSMISSÃO.");
        } catch (e) {
            alert("ERRO DE CONEXÃO.");
        }
    }
</script>
