<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Chat do Homem-Aranha</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: radial-gradient(circle at top, #b30000, #000);
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      overflow: hidden;
    }

    /* Efeito de teia */
    body::before {
      content: "";
      position: absolute;
      width: 100%;
      height: 100%;
      background-image: repeating-radial-gradient(circle, rgba(255,255,255,0.05) 1px, transparent 2px);
      opacity: 0.2;
    }

    .chat-container {
      position: relative;
      background: rgba(0,0,0,0.85);
      border: 2px solid #ff0000;
      border-radius: 20px;
      width: 360px;
      padding: 20px;
      box-shadow: 0 0 25px red;
      animation: fadeIn 1s ease;
    }

    @keyframes fadeIn {
      from {opacity: 0; transform: translateY(20px);} 
      to {opacity: 1; transform: translateY(0);} 
    }

    .header {
      text-align: center;
      font-size: 22px;
      font-weight: bold;
      margin-bottom: 10px;
      color: #ff0000;
    }

    .messages {
      height: 220px;
      overflow-y: auto;
      background: #111;
      padding: 10px;
      border-radius: 10px;
      margin-bottom: 10px;
    }

    .message {
      margin: 6px 0;
      padding: 10px;
      border-radius: 10px;
      max-width: 80%;
      animation: pop 0.2s ease;
    }

    @keyframes pop {
      from {transform: scale(0.8); opacity: 0;} 
      to {transform: scale(1); opacity: 1;} 
    }

    .bot {
      background: #ff0000;
      color: white;
    }

    .user {
      background: #333;
      margin-left: auto;
      text-align: right;
    }

    .input-area {
      display: flex;
      gap: 5px;
    }

    input {
      flex: 1;
      padding: 10px;
      border-radius: 10px;
      border: none;
      outline: none;
    }

    button {
      padding: 10px;
      border-radius: 10px;
      border: none;
      background: #ff0000;
      color: white;
      cursor: pointer;
    }

    button:hover {
      background: #cc0000;
    }

    .whatsapp {
      display: block;
      text-align: center;
      margin-top: 10px;
      padding: 10px;
      background: #25D366;
      color: white;
      border-radius: 10px;
      text-decoration: none;
      font-weight: bold;
    }

    .whatsapp:hover {
      background: #1ebe5d;
    }

    .footer {
      margin-top: 10px;
      text-align: center;
      font-size: 12px;
      color: #aaa;
    }
  </style>
</head>
<body>

  <div class="chat-container">
    <div class="header">🕷️ Chat do Homem-Aranha</div>

    <div class="messages" id="messages">
      <div class="message bot">E aí! 🕸️ Tu curte o Homem-Aranha?</div>
      <div class="message bot">Se quiser trocar ideia comigo, clica no botão verde 👇</div>
    </div>

    <div class="input-area">
      <input type="text" id="input" placeholder="Digite algo...">
      <button onclick="sendMessage()">Enviar</button>
    </div>

    <a class="whatsapp" href="https://wa.me/5551995255321" target="_blank">📱 Falar no WhatsApp</a>

    <div class="footer">"Com grandes poderes vêm grandes responsabilidades" 🕷️</div>
  </div>

  <script>
    function sendMessage() {
      const input = document.getElementById('input');
      const messages = document.getElementById('messages');

      if(input.value.trim() === '') return;

      const userMsg = document.createElement('div');
      userMsg.classList.add('message', 'user');
      userMsg.textContent = input.value;
      messages.appendChild(userMsg);

      setTimeout(() => {
        const botMsg = document.createElement('div');
        botMsg.classList.add('message', 'bot');
        botMsg.textContent = respostasAleatorias();
        messages.appendChild(botMsg);
        messages.scrollTop = messages.scrollHeight;
      }, 500);

      input.value = '';
      messages.scrollTop = messages.scrollHeight;
    }

    function respostasAleatorias() {
      const respostas = [
        "Isso aí foi estilo Homem-Aranha 😎",
        "Cuidado... senti perigo aranha agora 🕷️",
        "Boa! Continua assim 💪",
        "HAHA, gostei disso 🤣",
        "Tu tem potencial de herói 👀"
      ];
      return respostas[Math.floor(Math.random() * respostas.length)];
    }
  </script>

</body>
</html>
