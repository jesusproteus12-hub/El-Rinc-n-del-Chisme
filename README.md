<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IA Blog | Inteligencia Artificial</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
background:#f4f7fb;
color:#333;
}

header{
background:linear-gradient(135deg,#005bea,#00c6fb);
color:white;
padding:20px 10%;
position:sticky;
top:0;
z-index:100;
}

nav{
display:flex;
justify-content:space-between;
align-items:center;
}

.logo{
font-size:28px;
font-weight:bold;
}

nav ul{
display:flex;
list-style:none;
}

nav ul li{
margin-left:25px;
}

nav ul li a{
color:white;
text-decoration:none;
font-weight:500;
transition:.3s;
}

nav ul li a:hover{
color:yellow;
}

.hero{

height:80vh;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
background:linear-gradient(rgba(0,0,0,.6),rgba(0,0,0,.6)),
url('https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1600&q=80');
background-size:cover;
background-position:center;
color:white;
padding:20px;

}

.hero h1{
font-size:55px;
margin-bottom:20px;
}

.hero p{
font-size:22px;
margin-bottom:30px;
}

.btn{
background:#00c6fb;
padding:15px 30px;
color:white;
text-decoration:none;
border-radius:30px;
font-weight:bold;
transition:.3s;
}

.btn:hover{
background:#005bea;
}

section{
padding:80px 10%;
}

.titulo{
text-align:center;
font-size:38px;
margin-bottom:50px;
}

.grid{

display:grid;
grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
gap:30px;

}

.card{

background:white;
border-radius:15px;
overflow:hidden;
box-shadow:0 10px 20px rgba(0,0,0,.08);
transition:.4s;

}

.card:hover{
transform:translateY(-10px);
}

.card img{
width:100%;
height:220px;
object-fit:cover;
}

.card-content{
padding:20px;
}

.card h3{
margin-bottom:15px;
}

.card p{
margin-bottom:20px;
}

.card button{

background:#005bea;
color:white;
border:none;
padding:12px 20px;
border-radius:8px;
cursor:pointer;

}

#contacto form{

max-width:700px;
margin:auto;
display:flex;
flex-direction:column;

}

input,textarea{

padding:15px;
margin:10px 0;
border:1px solid #ccc;
border-radius:8px;
font-size:16px;

}

textarea{
height:180px;
resize:none;
}

form button{

background:#005bea;
color:white;
padding:15px;
border:none;
font-size:18px;
cursor:pointer;
border-radius:8px;

}

footer{

background:#111;
color:white;
text-align:center;
padding:30px;

}

@media(max-width:768px){

.hero h1{
font-size:35px;
}

.hero p{
font-size:18px;
}

nav{
flex-direction:column;
}

nav ul{
margin-top:20px;
}

}

</style>

</head>

<body>

<header>

<nav>

<div class="logo">IA Blog</div>

<ul>

<li><a href="#">Inicio</a></li>
<li><a href="#articulos">Artículos</a></li>
<li><a href="#contacto">Contacto</a></li>

</ul>

</nav>

</header>

<section class="hero">

<div>

<h1>Descubre el Futuro con la Inteligencia Artificial</h1>

<p>Aprende IA, herramientas, negocios y cómo ganar dinero con tecnología.</p>

<a href="#articulos" class="btn">Leer Artículos</a>

</div>

</section>

<section id="articulos">

<h2 class="titulo">Últimos Artículos</h2>

<div class="grid">

<div class="card">

<img src="https://images.unsplash.com/photo-1676299081847-d93d0b0c7b39?auto=format&fit=crop&w=800&q=80">

<div class="card-content">

<h3>Cómo ganar dinero con IA</h3>

<p>Descubre las mejores estrategias para generar ingresos usando herramientas de Inteligencia Artificial.</p>

<button onclick="leer()">Leer Más</button>

</div>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1674027328881-6f5d1c99ceb7?auto=format&fit=crop&w=800&q=80">

<div class="card-content">

<h3>Las mejores IA gratuitas</h3>

<p>Conoce las herramientas gratuitas que están revolucionando el mundo.</p>

<button onclick="leer()">Leer Más</button>

</div>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1675557009875-5d4374c1c1ff?auto=format&fit=crop&w=800&q=80">

<div class="card-content">

<h3>IA para emprendedores</h3>

<p>Automatiza tareas y aumenta la productividad de tu negocio.</p>

<button onclick="leer()">Leer Más</button>

</div>

</div>

</div>

</section>

<section id="contacto">

<h2 class="titulo">Contacto</h2>

<form>

<input type="text" placeholder="Nombre">

<input type="email" placeholder="Correo">

<textarea placeholder="Escribe tu mensaje..."></textarea>

<button type="submit">Enviar</button>

</form>

</section>

<footer>

<p>© 2026 IA Blog | Creado con HTML, CSS y JavaScript.</p>

</footer>

<script>

function leer(){

alert("Próximamente podrás leer este artículo completo.");

}

document.querySelector("form").addEventListener("submit",function(e){

e.preventDefault();

alert("Gracias por contactarnos.");

this.reset();

});

</script>

</body>
</html>

