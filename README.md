<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Loja Online</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#f4f4f4;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.pagina{
    display:none;
    background:white;
    padding:40px;
    border-radius:10px;
    text-align:center;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
    width:350px;
}

#inicio{
    display:block;
}

.btn{
    display:block;
    width:220px;
    margin:10px auto;
    padding:12px;
    border:none;
    border-radius:8px;
    color:white;
    cursor:pointer;
    font-size:16px;
}

.comprar{
    background:#28a745;
}

.vender{
    background:#007bff;
}

.opcoes{
    background:#6c757d;
}

.voltar{
    background:#dc3545;
    margin-top:20px;
}

h1{
    margin-bottom:15px;
}

p{
    margin-bottom:20px;
    color:#666;
}
</style>
</head>
<body>

<!-- Página Inicial -->
<div id="inicio" class="pagina">
    <h1>Bem-vindo à Loja Online</h1>
    <p>Compre e venda produtos de forma rápida e segura.</p>

    <button class="btn comprar" onclick="mostrarPagina('paginaComprar')">
        Comprar
    </button>

    <button class="btn vender" onclick="mostrarPagina('paginaVender')">
        Vender
    </button>

    <button class="btn opcoes" onclick="mostrarPagina('paginaOpcoes')">
        Opções
    </button>
</div>

<!-- Página Comprar -->
<div id="paginaComprar" class="pagina">
    <h1>O que você quer comprar?</h1>

    <button class="btn comprar">Móveis</button>
    <button class="btn comprar">Peças</button>
    <button class="btn comprar">Acessórios</button>

    <button class="btn voltar" onclick="mostrarPagina('inicio')">
        Voltar
    </button>
</div>

<!-- Página Vender -->
<div id="paginaVender" class="pagina">
    <h1>O que você quer vender?</h1>

    <button class="btn vender">Móveis</button>
    <button class="btn vender">Peças</button>
    <button class="btn vender">Acessórios</button>

    <button class="btn voltar" onclick="mostrarPagina('inicio')">
        Voltar
    </button>
</div>

<!-- Página Opções -->
<div id="paginaOpcoes" class="pagina">
    <h1>Em que podemos ajudar?</h1>

    <button class="btn opcoes">Central de Ajuda</button>
    <button class="btn opcoes">Política de Privacidade</button>

    <button class="btn voltar" onclick="mostrarPagina('inicio')">
        Voltar
    </button>
</div>

<script>
function mostrarPagina(id){
    let paginas = document.querySelectorAll('.pagina');

    paginas.forEach(function(pagina){
        pagina.style.display = 'none';
    });

    document.getElementById(id).style.display = 'block';
}
</script>

</body>
</html>
