<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Bot Prédicteur Global - FIFA FC 25</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f4;
      padding: 40px;
      text-align: center;
    }
    textarea {
      width: 80%;
      height: 200px;
      font-size: 16px;
      padding: 10px;
    }
    button {
      padding: 12px 25px;
      font-size: 18px;
      margin-top: 15px;
      cursor: pointer;
    }
    .result {
      margin-top: 30px;
      font-size: 18px;
      text-align: left;
      max-width: 800px;
      margin-left: auto;
      margin-right: auto;
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    .match-block {
      margin-bottom: 20px;
      border-bottom: 1px solid #ddd;
      padding-bottom: 10px;
    }
  </style>
</head>
<body>
  <h1>🌍 Bot Prédicteur Global - FIFA FC 25</h1>
  <p>Entre 5 à 15 matchs (ex: PSG vs Manchester City)</p>
  <textarea id="matchList" placeholder="Exemple :\nPSG vs Manchester City\nReal Madrid vs Bayern Munich"></textarea><br>
  <button onclick="analyzeMatches()">Lancer les Prédictions</button>
  <div class="result" id="output"></div>

  <script>
    async function analyzeMatches() {
      const input = document.getElementById('matchList').value.trim();
      const lines = input.split('\n').filter(line => line.toLowerCase().includes('vs'));
      const output = document.getElementById('output');
      output.innerHTML = '';

      if (lines.length < 5 || lines.length > 15) {
        output.innerHTML = "<p style='color:red;'>⚠️ Veuillez entrer entre 5 et 15 matchs.</p>";
        return;
      }

      for (const line of lines) {
        const [team1, team2] = line.split(/vs/i).map(t => t.trim());
        const prediction = await getPrediction(team1, team2);
        output.innerHTML += `
          <div class="match-block">
            <strong>${team1} vs ${team2}</strong><br>
            ${prediction}
          </div>
        `;
      }
    }

    async function getPrediction(team1, team2) {
      const isReliable = Math.random() > 0.1;

      if (!isReliable) {
        return "❌ Aucune prédiction disponible pour ce match.";
      }

      const ht1 = Math.floor(Math.random() * 3);
      const ht2 = Math.floor(Math.random() * 3);
      const ft1 = ht1 + Math.floor(Math.random() * 3);
      const ft2 = ht2 + Math.floor(Math.random() * 3);

      const firstHalfGoals = ht1 + ht2;
      const secondHalfGoals = (ft1 - ht1) + (ft2 - ht2);

      const competitions = [
        "UEFA Champions League", "Premier League", "Serie A", "Bundesliga",
        "La Liga", "Ligue 1", "Copa Libertadores", "MLS", "Coupe du Monde des Clubs"
      ];
      const selectedCompetition = competitions[Math.floor(Math.random() * competitions.length)];

      const matchTime = new Date(Date.now() + Math.floor(Math.random() * 172800000));
      const formattedTime = matchTime.toLocaleString('fr-FR', {
        weekday: 'short', day: '2-digit', month: '2-digit',
        hour: '2-digit', minute: '2-digit'
