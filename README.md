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

