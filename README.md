<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AAAC | Adoção e proteção animal</title>
<style>
:root {
 --verde: #176b50;
 --verde-claro: #e7f4ed;
 --texto: #20332c;
 --cinza: #63736b;
 --borda: #dce7e0;
 --fundo: #f7faf8;
}
* { box-sizing: border-box; }
body {
 margin: 0;
 background: var(--fundo);
 color: var(--texto);
 font: 16px/1.55 system-ui, Arial, sans-serif;
}
button, input, textarea, select { font: inherit; }
button {
 border: 0;
 border-radius: 10px;
 padding: 10px 14px;
 font-weight: 700;
 cursor: pointer;
}
a { overflow-wrap: anywhere; }
.topo {
 position: sticky;
 top: 0;
 z-index: 5;
 background: white;
 border-bottom: 1px solid var(--borda);
 padding: 12px 4%;
 display: flex;
 align-items: center;
 justify-content: space-between;
 gap: 14px;
 flex-wrap: wrap;
}
.marca {
 font-size: 1.2rem;
 font-weight: 900;
 color: var(--verde);
}
.marca small {
 display: block;
 font-size: .72rem;
 color: var(--cinza);
}
.acoes {
 display: flex;
 gap: 8px;
 flex-wrap: wrap;
}
.primario { background: var(--verde); color: white; }
.secundario { background: var(--verde-claro); color: var(--verde); }
.neutro { background: white; border: 1px solid var(--borda); }
.perigo { background: #fff0ee; color: #a8332a; }
.wrap {
 max-width: 1180px;
 margin: auto;
 padding: 24px 20px 60px;
}
.hero {
 background: linear-gradient(120deg, #0e513d, #218260);
 color: white;
 border-radius: 24px;
 padding: clamp(28px, 5vw, 58px);
 display: grid;
 grid-template-columns: 1.3fr .7fr;
 align-items: center;
 gap: 24px;
}
.hero .etiqueta {
 font-size: .76rem;
 letter-spacing: .12em;
 text-transform: uppercase;
 color: #c7f1d9;
 font-weight: 800;
}
.hero h1 {
 font-size: clamp(2rem, 5vw, 3.8rem);
 line-height: 1.08;
 margin: 12px 0;
}
.hero p { font-size: 1.1rem; color: #e6fff0; }
.hero img {
 width: 100%;
 max-height: 300px;
 object-fit: cover;
 border-radius: 18px;
}
.secao { margin-top: 34px; }
.cabecalho-secao {
 display: flex;
 justify-content: space-between;
 align-items: end;
 gap: 14px;
 flex-wrap: wrap;
 margin-bottom: 16px;
}
.cabecalho-secao h2 {
 margin: 0;
 font-size: clamp(1.45rem, 3vw, 2rem);
}
.sub, .muted { color: var(--cinza); }
.grade {
 display: grid;
 grid-template-columns: repeat(3, minmax(0, 1fr));
 gap: 16px;
}
.cartao {
 background: white;
 border: 1px solid var(--borda);
 border-radius: 18px;
 padding: 20px;
}
.cartao h3 { margin: 0 0 7px; }
.cartao p { color: var(--cinza); }
.cartao a {
 color: var(--verde);
 font-weight: 700;
}
.abas {
 display: flex;
 gap: 8px;
 flex-wrap: wrap;
 border-bottom: 1px solid var(--borda);
 padding-bottom: 12px;
 margin-bottom: 18px;
}
.aba {
 background: white;
 border: 1px solid var(--borda);
 color: var(--texto);
}
.aba.ativa {
 background: var(--verde);
 color: white;
}
.painel { display: none; }
.painel.ativo { display: block; }
.animais {
 display: grid;
 grid-template-columns: repeat(4, minmax(0, 1fr));
 gap: 15px;
}
.animal {
 background: white;
 border: 1px solid var(--borda);
 border-radius: 16px;
 overflow: hidden;
}
.animal img {
 width: 100%;
 height: 190px;
 object-fit: cover;
 background: var(--verde-claro);
 display: block;
}
.animal-conteudo { padding: 14px; }
.animal h3 { margin: 0; }
.animal p {
 color: var(--cinza);
 font-size: .92rem;
 margin: 5px 0 10px;
}
.status {
 display: inline-block;
 background: var(--verde-claro);
 color: var(--verde);
 border-radius: 99px;
 padding: 3px 9px;
 font-size: .75rem;
 font-weight: 800;
 margin-bottom: 9px;
}
.animal-acoes {
 display: flex;
 gap: 6px;
 flex-wrap: wrap;
}
.animal-acoes button {
 font-size: .8rem;
 padding: 7px 9px;
}
.formulario {
 background: white;
 border: 1px solid var(--borda);
 border-radius: 18px;
 padding: 20px;
}
.campos {
 display: grid;
 grid-template-columns: repeat(2, minmax(0, 1fr));
 gap: 14px;
}
.campo label {
 display: block;
 font-weight: 800;
 font-size: .85rem;
 margin-bottom: 5px;
}
.campo input,
.campo textarea,
.campo select {
 width: 100%;
 padding: 10px;
 border: 1px solid var(--borda);
 border-radius: 9px;
 background: white;
}
.campo textarea { min-height: 100px; resize: vertical; }
.campo.largo { grid-column: 1 / -1; }
.ajuda { font-size: .85rem; color: var(--cinza); }
.duas-colunas {
 display: grid;
 grid-template-columns: 1fr 1fr;
 gap: 18px;
}
.destaque {
 background: var(--verde-claro);
 border-radius: 18px;
 padding: 23px;
}
.destaque h2 { margin-top: 0; }
.rodape {
 margin-top: 38px;
 background: #143e30;
 color: #e9fff2;
 border-radius: 20px;
 padding: 25px;
}
.rodape p { color: #c7e6d5; }
.muted { font-size: .88rem; }
@media (max-width: 850px) {
 .hero { grid-template-columns: 1fr; }
 .hero img { max-height: 220px; }
 .grade { grid-template-columns: repeat(2, minmax(0, 1fr)); }
 .animais { grid-template-columns: repeat(2, minmax(0, 1fr)); }
 .duas-colunas { grid-template-columns: 1fr; }
}
@media (max-width: 520px) {
 .wrap { padding: 15px 12px 40px; }
 .grade, .animais, .campos { grid-template-columns: 1fr; }
 .topo { padding: 12px; }
 .campo.largo { grid-column: auto; }
}
@media print {
 .topo, .aviso, .abas, .animal-acoes { display: none !important; }
 .wrap { padding: 0; }
 .painel { display: block !important; }
}
</style>
</head>
<body>
<header class="topo">
 <div class="marca">
 AAAC
 <small>Associação Amigos dos Animais de Campinas</small>
 </div>
</header>
<main class="wrap">
 <section class="hero">
 <div>
 <div class="etiqueta editavel" data-key="etiqueta">
 Proteção, acolhimento e adoção responsável
 </div>
 <h1 class="editavel" data-key="titulo">
 Todo animal merece uma segunda chance.
 </h1>
 <p class="editavel" data-key="subtitulo">
 Conheça o trabalho da AAAC e descubra como ajudar cães e gatos a encontrarem um lar cheio de carinho.
 </p>
 <div class="acoes">
 <button class="secundario"onclick="document.getElem></button>
 </div>
 </div>
 <img
 src="https://images.unsplash.com/photo-1552053831-71594a27632d?auto=format&fit=crop&w=1000&q=85" alt="Cachorro olhando para a câmera">
 </section>
 <section class="secao">
 <div class="cabecalho-secao">
 <div>
 <h2 class="editavel" data-key="sobreTitulo">
 Uma rede de cuidado e proteção
 </h2>
 <p class="sub editavel" data-key="sobreTexto">
 O trabalho de proteção animal depende de dedicação,
 voluntariado e apoio da comunidade.
 </p>
 </div>
 </div>
 <div class="grade">
 <article class="cartao">
 <h3 class="editavel" data-key="sobreCardTitulo"> Conheça a AAAC</h3>
 <p class="editavel" data-key="sobreCardTexto">
 Saiba mais sobre a associação e suas ações de cuidado animal.
 </p>
 </article>
 <article class="cartao">
 <h3 class="editavel" data-key="doarCardTitulo"> Contribua</h3>
 <p class="editavel" data-key="doarCardTexto">
 Doações podem ajudar com alimentação, estrutura e cuidados veterinários.
 </p>

 </article>
 <article class="cartao">
 <h3 class="editavel" data-key="adotarCardTitulo"> Adote</h3>
 <p class="editavel" data-key="adotarCardTexto">
 A adoção responsável transforma a vida do animal e de toda a família.
 </p>

 </article>
 </div>
 </section>
 <section class="secao" id="secAnimais">
 <div class="cabecalho-secao">
 <div>
 <h2 class="editavel" data-key="animaisTitulo">Animais para adoção</h2>
 <p class="sub editavel" data-key="animaisSub">
 Confira os cadastros e confirme a disponibilidade com a AAAC.
 </p>
 </div>
 </div>
<!-- SEÇÃO DE ANIMAIS PARA ADOÇÃO -->
<section id="adocao" class="adocao-section">
 <div class="adocao-container">
 <h2>Encontre seu novo melhor amigo</h2>
 <p class="adocao-subtitulo">
 Esses animais estão esperando por uma família.
 Adote com amor e transforme uma vida!
 </p>
 <!-- GRADE COM 9 ANIMAIS -->
 <div class="animais-grid">
 <!-- ANIMAL 1 -->
 <article class="animal-card">
 <img src="https://images.dog.ceo/breeds/retriever-golden/n02099601_100.jpg"
 alt="Cachorro disponível para adoção">
 <div class="animal-info">
 <h3>Rex</h3>
 <p><strong>Idade:</strong> 2 anos</p>
 <p>Carinhoso, brincalhão e cheio de energia.</p>
 <a href="https://wa.me/5519991828435?"
 class="btn-adotar"
 target="_blank"
 rel="noopener noreferrer">Quero Adotar</a>
 </div>
 </article>
 <!-- ANIMAL 2 -->
 <article class="animal-card">
 <img src="https://img.band.com.br/image/2026/01/30/gato-102558.jpg"
 alt="Cachorro disponível para adoção">
 <div class="animal-info">
 <h3>Mel</h3>
 <p><strong>Idade:</strong> 1 ano</p>
 <p>Uma companheira dócil e muito amorosa.</p>
 <a href="https://wa.me/5519991828435?"
 class="btn-adotar"
 target="_blank"
 rel="noopener noreferrer">Quero Adotar</a>
 </div>
 </article>
 <!-- ANIMAL 3 -->
 <article class="animal-card">
 <img
src="https://media.adoteca.com.br/img/clean/patinhasdavila/3978798043663284700/1.jpg?f
m=auto&q=75&w=1080"
 alt="Cachorro disponível para adoção">
 <div class="animal-info">
 <h3>Bolinha</h3>
 <p><strong>Idade:</strong> 3 anos</p>
 <p>Adora companhia, carinho e momentos tranquilos.</p>
 <a href="https://wa.me/5519991828435?"
 class="btn-adotar"
 target="_blank"
 rel="noopener noreferrer">Quero Adotar</a>
 </div>
 </article>
 <!-- ANIMAL 4 -->
 <article class="animal-card">
 <img src="https://images.dog.ceo/breeds/husky/n02110185_10047.jpg"
 alt="Cachorro disponível para adoção">
 <div class="animal-info">
 <h3>Thor</h3>
 <p><strong>Idade:</strong> 2 anos</p>
 <p>Ativo, curioso e pronto para novas aventuras.</p>
 <a href="https://wa.me/5519991828435?"
 class="btn-adotar"
 target="_blank"
 rel="noopener noreferrer">Quero Adotar</a>
 </div>
 </article>
 <!-- ANIMAL 5 -->
 <article class="animal-card">
 <img src="https://uploads.maisgoias.com.br/2026/06/11111431/deu-match-commeu-pet-3.webp"
 alt="Cachorro disponível para adoção">
 <div class="animal-info">
 <h3>Bob</h3>
 <p><strong>Idade:</strong> 4 anos</p>
 <p>Amigável e companheiro para todas as horas.</p>
 <a href="https://wa.me/5519991828435?"
 class="btn-adotar"
 target="_blank"
 rel="noopener noreferrer">>Quero Adotar</a>
 </div>
 </article>
 <!-- ANIMAL 6 -->
 <article class="animal-card">
 <img src="https://prefeitura.sp.gov.br/documents/d/saude/muddy-jpg"
 alt="Gato disponível para adoção">
 <div class="animal-info">
 <h3>Cookie</h3>
 <p><strong>Idade:</strong> 8 meses</p>
 <p>Um filhote alegre que precisa de muito amor.</p>
 <a href="https://wa.me/5519991828435?"
 class="btn-adotar"
 target="_blank"
 rel="noopener noreferrer">Quero Adotar</a>
 </div>
 </article>
 <!-- ANIMAL 7 -->
 <article class="animal-card">
 <img src="https://aaac.org.br/wp-content/uploads/2024/07/JUCA.jpg"
 alt="Cachorro disponível para adoção">
 <div class="animal-info">
 <h3>Juca</h3>
 <p><strong>Idade:</strong> 5 meses</p>
 <p>Calmo, carinhoso e apaixonado por atenção.</p>
 <a href="https://wa.me/5519991828435?"
 class="btn-adotar"
 target="_blank"
 rel="noopener noreferrer">Quero Adotar</a>
 </div>
 </article>
 <!-- ANIMAL 8 -->
 <article class="animal-card">
 <img src="https://images.dog.ceo/breeds/boxer/n02108089_1003.jpg"
 alt="Cachorro disponível para adoção">
 <div class="animal-info">
 <h3>Max</h3>
 <p><strong>Idade:</strong> 1 ano</p>
 <p>Um amigo leal que adora brincar.</p>
 <a href="https://wa.me/5519991828435?"
 class="btn-adotar"
 target="_blank"
 rel="noopener noreferrer">Quero Adotar</a>
 </div>
 </article>
 <!-- ANIMAL 9 -->
 <article class="animal-card">
 <img src="https://aaac.org.br/wp-content/uploads/2024/07/GAYA.jpg"
 alt="Cachorro disponível para adoção">
 <div class="animal-info">
 <h3>Gaya</h3>
 <p><strong>Idade:</strong> 1 anos</p>
 <p>Inteligente, meiga e pronta para uma nova família.</p>
 <a href="https://wa.me/5519991828435?"
 class="btn-adotar"
 target="_blank"
 rel="noopener noreferrer">Quero Adotar</a>
 </div>
 </article>
 </div>
 </div>
</section>
<!-- ESTILIZAÇÃO CSS -->
<style>
 .adocao-section {
 padding: 70px 20px;
 background-color: #f8f9f5;
 font-family: Arial, sans-serif;
 }
 .adocao-container {
 max-width: 1200px;
 margin: 0 auto;
 }
 .adocao-section h2 {
 text-align: center;
 font-size: 2.2rem;
 color: #284b36;
 margin-bottom: 15px;
 }
 .adocao-subtitulo {
 text-align: center;
 color: #666;
 font-size: 1.1rem;
 margin-bottom: 40px;
 line-height: 1.6;
 }
 /* GRADE: 3 COLUNAS E 3 LINHAS */
 .animais-grid {
 display: grid;
 grid-template-columns: repeat(3, minmax(0, 1fr));
 gap: 25px;
 }
 /* CARTÃO DE CADA ANIMAL */
 .animal-card {
 background-color: #fff;
 border-radius: 14px;
 overflow: hidden;
 box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
 transition: transform 0.3s ease, box-shadow 0.3s ease;
 }
 .animal-card:hover {
 transform: translateY(-6px);
 box-shadow: 0 10px 25px rgba(0, 0, 0, 0.14);
 }
 .animal-card img {
 display: block;
 width: 100%;
 height: 240px;
 object-fit: cover;
 }
 .animal-info {
 padding: 22px;
 }
 .animal-info h3 {
 color: #284b36;
 font-size: 1.4rem;
 margin: 0 0 12px;
 }
 .animal-info p {
 color: #555;
 font-size: 0.95rem;
 line-height: 1.6;
 margin: 8px 0;
 }
 .btn-adotar {
 display: block;
 text-align: center;
 background-color: #3d8053;
 color: white;
 text-decoration: none;
 padding: 12px 16px;
 border-radius: 8px;
 margin-top: 18px;
 font-weight: bold;
 transition: background-color 0.3s ease;
 }
 .btn-adotar:hover {
 background-color: #285c39;
 }
 /* TABLETS */
 @media (max-width: 900px) {
 .animais-grid {
 grid-template-columns: repeat(2, minmax(0, 1fr));
 }
 }
 /* CELULARES */
 @media (max-width: 600px) {
 .adocao-section {
 padding: 45px 15px;
 }
 .adocao-section h2 {
 font-size: 1.7rem;
 }
 .animais-grid {
 grid-template-columns: 1fr;
 }
 .animal-card img {
 height: 250px;
 }
 }
</style>
 <h2 class="editavel" data-key="ajudaTitulo">Como ajudar</h2>
 <p class="editavel" data-key="ajudaTexto">
 Você pode colaborar divulgando a causa, oferecendo ajuda voluntária ou entrando em
contato para conhecer as necessidades atuais.
 </p>

 </div>
 <div class="destaque">
 <h2 class="editavel" data-key="larTitulo">Lar temporário</h2>
 <p class="editavel" data-key="larTexto">
 Um lar temporário oferece acolhimento por um período, enquanto o animal aguarda uma
adoção definitiva.
 </p>
 </div>
 </div>
 </section>
 <footer class="rodape">
 <h2 class="editavel" data-key="rodapeTitulo">
 AAAC — Associação Amigos dos Animais de Campinas
 </h2>
 <p class="editavel" data-key="rodapeTexto">
 Proteção animal feita com dedicação, responsabilidade e apoio da comunidade.
 </p>
 </footer>
 <p class="muted" style="text-align:center;margin-top:18px">
 Editor de conteúdo Arthur Lima · UNIP - Campinas.
<div class="pix-card">
 <span class="pix-titulo">Faça sua doação via PIX</span>
 <div class="pix-chave">
 <span id="chavePix">52.343.878/0001-23</span>
 <button
 type="button"
 class="pix-botao"
 onclick="copiarPix(52343878000123)">
 Copiar chave PIX
 </button>
 </div>
 <p id="pixMensagem" class="pix-mensagem" aria-live="polite"></p>
 <small>PIX — CNPJ</small>
 </div>
 </p>
</main>
<script>
const fotos = [
 "https://images.unsplash.com/photo-1552053831-71594a27632d?auto=format&fit=crop&w=800&q=80",
 "https://images.unsplash.com/photo-1517849845537-4d257902454a?auto=format&fit=crop&w=800&q=80",
 "https://images.unsplash.com/photo-1543466835-00a7907e9de1?auto=format&fit=crop&w=800&q=80",
 "https://images.unsplash.com/photo-1537151625747-768eb6cf92b2?auto=format&fit=crop&w=800&q=80",
 "https://images.unsplash.com/photo-1573865526739-10659fec78a5?auto=format&fit=crop&w=800&q=80",
 "https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba?auto=format&fit=crop&w=800&q=80"
];
const iniciais = [
 {id:"a1",nome:"Juca",especie:"Cachorro",idade:"5 meses",sexo:"Macho",status:"Disponível para adoção",porte:"Não informado",descricao:"Conheça este animal e confirme as informações com a associação.",foto:fotos[0],contato:""},
 {id:"a2",nome:"Teka",especie:"Cachorro",idade:"5 meses",sexo:"Fêmea",status:"Disponível para adoção",porte:"Não informado",descricao:"Conheça este animal e confirme as informações com a associação.",foto:fotos[1],contato:""},
 {id:"a3",nome:"Gaya",especie:"Cachorro",idade:"1 ano",sexo:"Fêmea",status:"Disponível para adoção",porte:"Não informado",descricao:"Conheça este animal e confirme as informações com a associação.",foto:fotos[2],contato:""},
 {id:"a4",nome:"Amora",especie:"Gato",idade:"Não informada",sexo:"Fêmea",status:"Disponível para adoção",porte:"Pequeno",descricao:"Foto ilustrativa. Substitua pela fotografia correta e confirme os dados.",foto:fotos[4],contato:""}
];
let animais = JSON.parse(localStorage.getItem("aaac_animais") || "null") || iniciais;
function guardar() {
 localStorage.setItem("aaac_animais", JSON.stringify(animais));
 const textos = {};
 document.querySelectorAll(".editavel[data-key]").forEach(el => {
 textos[el.dataset.key] = el.innerText;
 });
 localStorage.setItem("aaac_textos", JSON.stringify(textos));
}
function carregarTextos() {
 try {
 const textos = JSON.parse(localStorage.getItem("aaac_textos") || "{}");
 Object.entries(textos).forEach(([key, texto]) => {
 const el = document.querySelector(`.editavel[data-key="${key}"]`);
 if (el) el.innerText = texto;
 });
 } catch (erro) {
 console.error("Erro ao carregar textos:", erro);
 }
}
