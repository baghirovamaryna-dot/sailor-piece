# sailor-piece
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Sailor Peace - Gaming Hub</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #0a0f2c, #1b1f5c);
      color: white;
    }

    header {
      background: black;
      padding: 15px;
      text-align: center;
      font-size: 28px;
      font-weight: bold;
      color: cyan;
      border-bottom: 2px solid cyan;
    }

    nav {
      display: flex;
      justify-content: center;
      gap: 15px;
      padding: 15px;
    }

    button {
      background: #111;
      color: cyan;
      border: 2px solid cyan;
      padding: 10px 20px;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background: cyan;
      color: black;
    }

    .content {
      padding: 20px;
      display: none;
    }

    .active {
      display: block;
    }

    .card {
      background: rgba(0,0,0,0.6);
      padding: 15px;
      margin: 10px 0;
      border: 1px solid cyan;
    }

    input, textarea {
      width: 100%;
      padding: 10px;
      margin-top: 10px;
      background: black;
      color: white;
      border: 1px solid cyan;
    }
  </style>
</head>
<body>

<header>
  Sailor Peace ⚔️ | Gamer: _042
</header>

<nav>
  <button onclick="show('info')">Infos</button>
  <button onclick="show('update')">Updates</button>
  <button onclick="show('items')">Items</button>
  <button onclick="show('guild')">Gilde</button>
  <button onclick="show('chat')">Chat</button>
</nav>

<div id="info" class="content active">
  <h2>Was ist Sailor Peace?</h2>
  <div class="card">
    Sailor Peace ist ein Roblox Game mit Schwertern, Charakteren und Kämpfen.
  </div>

  <h3>Was kommt später?</h3>
  <div class="card">
    Neue Waffen, Charaktere und PvP-Modi.
  </div>
</div>

<div id="update" class="content">
  <h2>Aktuelles Update</h2>
  <div class="card">
    Version 1.0: Neue Schwerter und Skills wurden hinzugefügt.
  </div>
</div>

<div id="items" class="content">
  <h2>Items & Charaktere</h2>
  <div class="card">
    ⚔️ Schwert: Durch Boss-Drops erhalten
  </div>
  <div class="card">
    🛡️ Rüstung: Quest-Belohnung
  </div>
  <div class="card">
    🧙 Charakter: Level 10 erreichen
  </div>
</div>

<div id="guild" class="content">
  <h2>Gilde von _042</h2>
  <div class="card">
    Trete meiner Gilde bei!
  </div>

  <input type="text" placeholder="Dein Name">
  <textarea placeholder="Nachricht"></textarea>
  <button onclick="alert('Anfrage gesendet (Demo)')">Anfrage senden</button>
</div>

<div id="chat" class="content">
  <h2>Chat (Demo)</h2>
  <div id="chatbox" class="card" style="height:200px; overflow:auto;"></div>

  <input id="msg" placeholder="Nachricht schreiben">
  <button onclick="sendMessage()">Senden</button>
</div>

<script>
function show(id) {
  document.querySelectorAll('.content').forEach(c => c.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

function sendMessage() {
  let msg = document.getElementById("msg").value;
  if(msg.trim() === "") return;

  let box = document.getElementById("chatbox");
  box.innerHTML += "<p>Du: " + msg + "</p>";
  document.getElementById("msg").value = "";
}
</script>

</body>
</html>
