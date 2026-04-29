<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>L-Coffee</title>

<style>
    body { margin: 0; font-family: Arial, sans-serif; background: linear-gradient(135deg, #0f0f0f, #1a1a1a); color: white; }
/* HEADER */
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px;
    background: rgba(0,0,0,0.85);
    position: sticky;
    top: 0;
    z-index: 100;
}

nav a {
    color: white;
    margin: 10px;
    text-decoration: none;
    transition: 0.3s;
}

nav a:hover {
    color: #c59d5f;
}

/* HERO */
.hero {
    height: 100vh;
    background: url('https://images.unsplash.com/photo-1495474472287-4d71bcdd2085') center/cover;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 20px;
}

.hero h1 {
    font-size: 60px;
    margin: 0;
}

.hero p {
    font-size: 18px;
    margin-top: 10px;
}

.btn {
    display: inline-block;
    margin-top: 20px;
    background: #c59d5f;
    padding: 15px 30px;
    text-decoration: none;
    color: white;
    border-radius: 5px;
    transition: 0.3s;
}

.btn:hover {
    transform: scale(1.1);
    background: #a67c3b;
}

/* SECCIONES */
.section {
    padding: 80px 20px;
    text-align: center;
}

/* ANIMACIÓN */
.fade-in {
    opacity: 0;
    transform: translateY(40px);
    transition: all 0.8s ease;
}

.show {
    opacity: 1;
    transform: translateY(0);
}

/* FOOTER SIMPLE */
footer {
    text-align: center;
    padding: 20px;
    background: #000;
    font-size: 14px;
}

/* RESPONSIVE */
@media (max-width: 768px) {
    .hero h1 {
        font-size: 35px;
    }

    header {
        flex-direction: column;
    }

    nav {
        margin-top: 10px;
    }
} 
.products {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
    margin-top: 30px;
}

.card {
    background: #1c1c1c;
    padding: 20px;
    border-radius: 10px;
    width: 250px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-10px);
}

.card h3 {
    margin-bottom: 10px;
}

.card span {
    display: block;
    margin: 10px 0;
    color: #c59d5f;
    font-weight: bold;
}

.card button {
    background: #c59d5f;
    border: none;
    padding: 10px;
    color: white;
    width: 100%;
    cursor: pointer;
    border-radius: 5px;
}

.card button:hover {
    background: #a67c3b;
}
</style>
</head>

<body>

<header>
    <h2>L-COFFEE</h2>
    <nav>
  <a href="#inicio">Inicio</a>
  <a href="#productos">Productos</a>
  <a href="#nosotros">Nosotros</a>
    </nav>
</header>

<!-- HERO -->
<section class="hero fade-in">
    <div>
        <h1>NO ES CAFÉ… ES PODER ☕</h1>
        <p>Para los que se levantan a ganar</p>
        <a href="#" class="btn">Desliza</a>
    </div>
</section>

<!-- SECCIÓN 1 -->
<section class="section fade-in">
    <h2>Más que una bebida</h2>
    <p>L-Coffee es energía, disciplina y mentalidad de éxito.</p>
</section>

<!-- SECCIÓN 2 -->
<section class="section fade-in">
    <h2>Nuestro Movimiento</h2>
    <p>#LCoffee #ModoBestia #DespiertaDiferente</p>
</section>
<section class="section fade-in">
    <h2>Nuestros Productos ☕</h2>

    <div class="products">

        <div class="card">
            <img src="Iced Late.png" width="220px" height="220px">
            <h3>Iced Late</h3>
            <span>Lps 75.00</span>
            <button>Comprar</button>
        </div>

        <div class="card">
            <img src="Cild.png" width="220px" height="220px">
            <h3>Cild Brew</h3>
            <span>Lps 45.00</span>
            <button>Comprar</button>
        </div>

        <div class="card">
            <img src="Frappe.png" width="220px" height="220px">
            <h3>Frappé</h3>
            <span>Lps 95.00</span>
            <button>Comprar</button>
        </div>
         <div class="card">
            <img src="Affogato.png" width="220px" height="220px">
            <h3>Affogato</h3>
            <span>Lps 125.00</span>
            <button>Comprar</button>
        </div>
         <div class="card">
            <img src="Mocha Helado.png" width="220px" height="220px">
            <h3>Mocha Helado</h3>
            <span>Lps 135.00</span>
            <button>Comprar</button>
        </div>
         <div class="card">
            <img src="Cafe.png" width="220px" height="220px">
            <h3>Café Normal</h3>
            <span>Lps 20.00</span>
            <button>Comprar</button>
        </div>
    </div>
</section>
<!-- FOOTER -->
<footer>
    © 2026 L-Coffee | Hecho con actitud ☕🔥
</footer>

<!-- JS ANIMACIONES -->
<script>
const elements = document.querySelectorAll('.fade-in');

window.addEventListener('scroll', () => {
    elements.forEach(el => {
        const top = el.getBoundingClientRect().top;
        const height = window.innerHeight;

        if(top < height - 100){
            el.classList.add('show');
        }
    });
});
</script>

</body>
</html>
