index.html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Botão de acessibilidade</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      font-size: 1.2rem;
      background-color: #ffffff; /* fundo claro */
      color: #000000; /* texto inicial */
      padding: 20px;
    }

    #btnMudarCor {
      padding: 10px 20px;
      font-size: 1rem;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      background-color: #0f62fe; /* azul forte */
      color: #ffffff;
    }

    #btnMudarCor:hover {
      background-color: #0043a7;
    }
  </style>
</head>
<body>
  <p id="texto">Este é um texto que mudará de cor para manter bom contraste e acessibilidade!</p>
  <button id="btnMudarCor">Mudar cor do texto</button>

  <script>
    const texto = document.getElementById("texto");
    const botao = document.getElementById("btnMudarCor");

    // Lista de cores escuras com bom contraste em fundo branco
    const cores = ["#000000", "#1e3a8a", "#116530", "#7c2d12", "#5a189a"];
    let indice = 0;

    botao.addEventListener("click", () => {
      indice = (indice + 1) % cores.length;
      texto.style.color = cores[indice];
    });
  </script>
</body>
</html>
<button id="botao-acessibilidade" class="btn btn-primary fw-bold">acessibilidade</button>
 <div id="acessibilidade">
  <button id="botao-acessibilidade" class="btn btn-primary fw-bold">acessibilidade</button>
  <div id="opcoes-acessibilidade">
    <button id="aumentar-fonte" class="btn btn-primary fw-bold">A+</button>
    <button id="diminuir-fonte" class="btn btn-primary fw-bold">A-</button>
  </div>
</div>
<div id="acessibilidade" class="menu-acessibilidade">
  <button id="botao-acessibilidade" class="btn btn-primary fw-bold rotacao-botao">acessibilidade</button>
  <div id="opcoes-acessibilidade" class="opcoes-acessibilidade apresenta-lista">
    <button id="aumentar-fonte" class="btn btn-primary fw-bold">A+</button>
    <button id="diminuir-fonte" class="btn btn-primary fw-bold">A-</button>
  </div>
</div>
.menu-acessibilidade{
    position: fixed;
    top:2rem;
    right:20px;
    z-index: 1000;
       .rotacao-botao{ 
      transform: rotate(-90deg);
      transform-origin: right center;
.opcoes-acessibilidade{
    margin-top:10px;
    display: flex;
    flex-direction: column;
.opcoes-acessibilidade button{
    margin-bottom: 5px;

<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Botão de Acessibilidade</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      font-size: 1.2rem;
      background-color: #f5f5f5;
      padding: 20px;
    }

    /* Botão principal de acessibilidade */
    #btnAcessibilidade {
      position: fixed; /* pode ser top/bottom, left/right */
      bottom: 20px;
      right: 20px;
      padding: 12px 16px;
      background-color: #0f62fe;
      color: #ffffff;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      z-index: 1000;
    }

    /* Container das opções de acessibilidade */
    .opcoes-acessibilidade {
      position: fixed;
      bottom: 70px; /* acima do botão */
      right: 20px;
      display: none; /* inicialmente escondido */
      flex-direction: column;
      gap: 8px;
      background: #ffffff;
      padding: 10px;
      border-radius: 8px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.2);
      z-index: 999;
    }

    .opcoes-acessibilidade button {
      padding: 8px 12px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      background-color: #e0e0e0;
    }

    .opcoes-acessibilidade button:hover {
      background-color: #c0c0c0;
    }
  </style>
</head>
<body>
  <p>Exemplo de texto que pode ser manipulado com acessibilidade.</p>

  <!-- Botão de acessibilidade -->
  <button id="btnAcessibilidade">Acessibilidade</button>

  <!-- Opções de acessibilidade -->
  <div class="opcoes-acessibilidade" id="opcoes">
    <button id="aumentarFonte">Aumentar fonte</button>
    <button id="diminuirFonte">Diminuir fonte</button>
    <button id="mudarCor">Mudar cor do texto</button>
  </div>

  <script>
    const btn = document.getElementById("btnAcessibilidade");
    const opcoes = document.getElementById("opcoes");
    const texto = document.querySelector("p");

    // Exibir opções ao passar o mouse
    btn.addEventListener("mouseenter", () => {
      opcoes.style.display = "flex";
    });

    // Esconder opções quando o mouse sair do botão ou das opções
    btn.addEventListener("mouseleave", () => {
      setTimeout(() => {
        if (!opcoes.matches(":hover")) {
          opcoes.style.display = "none";
        }
      }, 200);
    });

    opcoes.addEventListener("mouseleave", () => {
      opcoes.style.display = "none";
    });

    // Funções dos botões de acessibilidade
    let tamanhoFonte = 1.2;
    document.getElementById("aumentarFonte").addEventListener("click", () => {
      tamanhoFonte += 0.1;
      texto.style.fontSize = `${tamanhoFonte}rem`;
    });

    document.getElementById("diminuirFonte").addEventListener("click", () => {
      tamanhoFonte = Math.max(0.8, tamanhoFonte - 0.1);
      texto.style.fontSize = `${tamanhoFonte}rem`;
    });

    let cores = ["#000000", "#1e3a8a", "#116530", "#7c2d12"];
    let indiceCor = 0;
    document.getElementById("mudarCor").addEventListener("click", () => {
      indiceCor = (indiceCor + 1) % cores.length;
      texto.style.color = cores[indiceCor];
    });
  </script>
</body>
</html>
