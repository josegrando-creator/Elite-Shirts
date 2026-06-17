# Elite-Shirts
camisas personalizadas Elite Shirts
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Elite Camisas Personalizadas</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
background:#f5f7fa;
color:#222;
}

header{
background:linear-gradient(135deg,#111,#000);
color:white;
padding:20px 8%;
display:flex;
justify-content:space-between;
align-items:center;
position:sticky;
top:0;
z-index:1000;
}

.logo{
font-size:28px;
font-weight:700;
color:#00d4ff;
}

nav a{
color:white;
text-decoration:none;
margin-left:25px;
}

.hero{
height:80vh;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
background:
linear-gradient(rgba(0,0,0,.6),rgba(0,0,0,.6)),
url('https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=1200');
background-size:cover;
background-position:center;
color:white;
padding:20px;
}

.hero h1{
font-size:55px;
margin-bottom:15px;
}

.hero p{
font-size:20px;
margin-bottom:25px;
}

.btn{
background:#00d4ff;
padding:15px 30px;
border:none;
border-radius:30px;
font-size:18px;
cursor:pointer;
font-weight:bold;
}

.container{
max-width:1300px;
margin:auto;
padding:60px 20px;
}

.produto{
display:grid;
grid-template-columns:1fr 1fr;
gap:50px;
background:white;
padding:30px;
border-radius:20px;
box-shadow:0 10px 30px rgba(0,0,0,.1);
}

.produto img{
width:100%;
border-radius:15px;
}

.titulo{
font-size:35px;
font-weight:700;
margin-bottom:10px;
}

.preco{
font-size:40px;
font-weight:700;
color:#00a651;
margin:20px 0;
}

.form-group{
margin-bottom:20px;
}

label{
display:block;
margin-bottom:8px;
font-weight:600;
}

input,select{
width:100%;
padding:12px;
border:1px solid #ddd;
border-radius:10px;
font-size:16px;
}

.cores{
display:flex;
gap:10px;
margin-top:10px;
}

.cor{
width:45px;
height:45px;
border-radius:50%;
cursor:pointer;
border:3px solid transparent;
}

.cor.active{
border:3px solid #111;
}

.vermelho{background:red;}
.azul{background:blue;}
.preto{background:black;}
.verde{background:green;}
.branco{
background:white;
border:1px solid #aaa;
}

.extra{
margin-bottom:10px;
display:flex;
gap:10px;
}

.total{
font-size:35px;
font-weight:700;
margin-top:20px;
color:#111;
}

.comprar{
width:100%;
padding:18px;
margin-top:20px;
border:none;
border-radius:12px;
background:#00d4ff;
font-size:20px;
font-weight:bold;
cursor:pointer;
}

.comprar:hover{
background:#00b5d8;
}

.beneficios{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
margin-top:60px;
}

.card{
background:white;
padding:25px;
border-radius:15px;
text-align:center;
box-shadow:0 5px 15px rgba(0,0,0,.08);
}

.card h3{
margin-bottom:10px;
}

.avaliacoes{
margin-top:60px;
}

.clientes{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:20px;
}

.review{
background:white;
padding:20px;
border-radius:15px;
box-shadow:0 5px 15px rgba(0,0,0,.08);
}

footer{
background:#111;
color:white;
text-align:center;
padding:30px;
margin-top:50px;
}

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
background:#25D366;
color:white;
width:70px;
height:70px;
display:flex;
align-items:center;
justify-content:center;
border-radius:50%;
font-size:30px;
text-decoration:none;
box-shadow:0 5px 15px rgba(0,0,0,.3);
}

@media(max-width:900px){

.hero h1{
font-size:38px;
}

.produto{
grid-template-columns:1fr;
}

}

</style>
</head>
<body>

<header>

<div class="logo">👕 Elite Shirts</div>

<nav>
<a href="#">Início</a>
<a href="#">Produtos</a>
<a href="#">Contato</a>
</nav>

</header>

<section class="hero">

<div>

<h1>Crie Sua Camisa Personalizada</h1>

<p>
Nome, foto, logo, frase ou arte exclusiva.
</p>

<button class="btn">
Personalizar Agora
</button>

</div>

</section>

<div class="container">

<div class="produto">

<div>
<img id="camisa"
src="https://images.unsplash.com/photo-1576566588028-4147f3842f27?w=900">
</div>

<div>

<div class="titulo">
Camisa Premium Personalizada
</div>

<p>
100% algodão, impressão de alta qualidade e envio para todo Brasil.
</p>

<div class="preco">
R$ <span id="preco">59.90</span>
</div>

<div class="form-group">
<label>Nome na camisa</label>
<input type="text" id="nome" placeholder="Digite o nome">
</div>

<div class="form-group">
<label>Tamanho</label>

<select>
<option>P</option>
<option>M</option>
<option>G</option>
<option>GG</option>
<option>XGG</option>
</select>
</div>

<div class="form-group">

<label>Cor</label>

<div class="cores">

<div class="cor vermelho active"></div>
<div class="cor azul"></div>
<div class="cor preto"></div>
<div class="cor verde"></div>
<div class="cor branco"></div>

</div>

</div>

<div class="form-group">

<label>Adicionais</label>

<div class="extra">
<input type="checkbox" value="15" class="extraItem">
<span>Estampa Frente + R$15</span>
</div>

<div class="extra">
<input type="checkbox" value="20" class="extraItem">
<span>Estampa Costas + R$20</span>
</div>

<div class="extra">
<input type="checkbox" value="10" class="extraItem">
<span>Nome Personalizado + R$10</span>
</div>

<div class="extra">
<input type="checkbox" value="25" class="extraItem">
<span>Arte Exclusiva + R$25</span>
</div>

</div>

<div class="total">
Total: R$ <span id="total">59.90</span>
</div>

<button class="comprar" onclick="comprar()">
🛒 Comprar Agora
</button>

</div>

</div>

<div class="beneficios">

<div class="card">
<h3>🚚 Frete Rápido</h3>
<p>Entrega para todo Brasil.</p>
</div>

<div class="card">
<h3>⭐ Qualidade Premium</h3>
<p>Malha confortável e resistente.</p>
</div>

<div class="card">
<h3>🎨 Personalização Total</h3>
<p>Crie do seu jeito.</p>
</div>

<div class="card">
<h3>🔒 Compra Segura</h3>
<p>Pix, Cartão e Boleto.</p>
</div>

</div>

<div class="avaliacoes">

<h2 style="margin-bottom:20px;">
Avaliações dos Clientes
</h2>

<div class="clientes">

<div class="review">
⭐⭐⭐⭐⭐
<p>Excelente qualidade e entrega rápida.</p>
<b>Lucas</b>
</div>

<div class="review">
⭐⭐⭐⭐⭐
<p>Ficou exatamente como pedi.</p>
<b>Fernanda</b>
</div>

<div class="review">
⭐⭐⭐⭐⭐
<p>Vou comprar novamente.</p>
<b>Ricardo</b>
</div>

</div>

</div>

</div>

<footer>

© 2026 Elite Shirts - Todos os Direitos Reservados

</footer>

<a class="whatsapp"
href="https://wa.me/5500000000000"
target="_blank">
💬
</a>

<script>

let precoBase = 59.90;

const extras =
document.querySelectorAll('.extraItem');

function atualizar(){

let total = precoBase;

extras.forEach(item=>{

if(item.checked){
total += Number(item.value);
}

});

document.getElementById("preco").innerHTML =
total.toFixed(2);

document.getElementById("total").innerHTML =
total.toFixed(2);

}

extras.forEach(item=>{

item.addEventListener(
'change',
atualizar
);

});

const cores =
document.querySelectorAll('.cor');

cores.forEach(cor=>{

cor.addEventListener('click',()=>{

cores.forEach(c=>{
c.classList.remove('active');
});

cor.classList.add('active');

});

});

function comprar(){

let nome =
document.getElementById('nome').value;

if(nome === ""){
nome = "Cliente";
}

alert(
"Obrigado " +
nome +
"! Pedido enviado com sucesso."
);

}

</script>

</body>
</html>
