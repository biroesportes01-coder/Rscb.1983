<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BLUE Army | Call of Dragons</title>
  <style>
    body {margin:0;font-family:Arial,Helvetica,sans-serif;background:#0b0f1a;color:#eaeaea;}
    header {background:linear-gradient(135deg,#0a3cff,#00c6ff);padding:40px 20px;text-align:center;}
    header h1 {margin:0;font-size:42px;letter-spacing:2px;}
    header p {margin-top:10px;font-size:18px;}
    nav {display:flex;justify-content:center;gap:20px;background:#05070f;padding:15px;}
    nav a {color:#00c6ff;text-decoration:none;font-weight:bold;}
    section {padding:40px 20px;max-width:1200px;margin:auto;}
    h2 {color:#00c6ff;margin-bottom:20px;}
    .card {background:#11162a;border-radius:12px;padding:20px;margin-bottom:30px;}
    .grid {display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px;}
    input,button {width:100%;padding:10px;border-radius:8px;border:none;margin-top:10px;}
    button {background:#00c6ff;color:#000;font-weight:bold;cursor:pointer;}
    table {width:100%;border-collapse:collapse;}
    th,td {padding:10px;text-align:center;border-bottom:1px solid #222;}
    th {background:#0a3cff;}
    .top10 {background:#162cff;font-weight:bold;}
    footer {text-align:center;padding:20px;background:#05070f;color:#888;}
  </style>
</head>
<body>

<header>
  <h1>BLUE Army</h1>
  <p>Aliança Oficial • Call of Dragons</p>
</header>

<nav>
  <a href="#home">Início</a>
  <a href="#media">Mídia</a>
  <a href="#lideranca">Liderança</a>
</nav>

<section id="home">
  <h2>Filiação da Aliança</h2>
  <div class="card">
    <p>Candidate-se para entrar na <strong>BLUE Army</strong>. Informe pelo menos <strong>uma</strong> forma de contato.</p>
    <input type="text" placeholder="WhatsApp (opcional)" />
    <input type="text" placeholder="Discord ID (opcional)" />
    <input type="email" placeholder="E-mail (opcional)" />
    <button>Enviar Candidatura</button>
  </div>

  <h2>Ranking de Jogadores (LvL)</h2>
  <div class="card">
    <table>
      <tr><th>Posição</th><th>Jogador</th><th>LvL</th></tr>
      <tr class="top10"><td>1</td><td>Jogador Exemplo</td><td>60</td></tr>
      <tr class="top10"><td>2</td><td>Jogador Exemplo</td><td>59</td></tr>
      <tr class="top10"><td>3</td><td>Jogador Exemplo</td><td>58</td></tr>
      <!-- até posição 200 -->
    </table>
  </div>

  <h2>Ranking de Mortes</h2>
  <div class="card">
    <table>
      <tr><th>Posição</th><th>Jogador</th><th>Mortes</th></tr>
      <tr class="top10"><td>1</td><td>Jogador Exemplo</td><td>1.200.000</td></tr>
      <tr class="top10"><td>2</td><td>Jogador Exemplo</td><td>980.000</td></tr>
      <tr class="top10"><td>3</td><td>Jogador Exemplo</td><td>870.000</td></tr>
    </table>
  </div>
</section>

<section id="media">
  <h2>Vídeos & Fotos da Aliança</h2>
  <div class="grid">
    <div class="card">Espaço para Vídeo (YouTube / MP4)</div>
    <div class="card">Espaço para Foto</div>
    <div class="card">Espaço para Foto</div>
    <div class="card">Espaço para Vídeo</div>
  </div>
</section>

<section id="lideranca">
  <h2>Liderança & Parcerias</h2>
  <div class="grid">
    <div class="card">
      <h3>Líder da Aliança</h3>
      <p>Nome do Líder<br>ID do Jogo</p>
    </div>
    <div class="card">
      <h3>Oficiais</h3>
      <p>Lista de membros da liderança</p>
    </div>
    <div class="card">
      <h3>Alianças Parceiras</h3>
      <p>Nomes e descrições das alianças parceiras</p>
    </div>
  </div>
</section>

<footer>
  <p>© 2026 BLUE Army • Call of Dragons</p>
</footer>

</body>
</html>
