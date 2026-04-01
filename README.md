<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Carpintería Sobrino y Núñez S.C.</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,400&family=Jost:wght@300;400;500&display=swap" rel="stylesheet"/>
<style>
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
:root{--cream:#f5f0e8;--dark:#1a1208;--wood:#8b5e3c;--wood-light:#c4956a;--gold:#c9a84c;--text:#3a2e1e;--muted:#7a6a55}
html{scroll-behavior:smooth}
body{font-family:'Jost',sans-serif;background:var(--cream);color:var(--text);overflow-x:hidden}
nav{position:fixed;top:0;left:0;right:0;z-index:100;display:flex;justify-content:space-between;align-items:center;padding:1.3rem 5rem;background:rgba(26,18,8,.94);backdrop-filter:blur(10px);border-bottom:1px solid rgba(201,168,76,.2)}
.nav-logo{font-family:'Cormorant Garamond',serif;font-size:1.15rem;font-weight:600;color:var(--gold);letter-spacing:.07em}
.nav-links{display:flex;gap:2.5rem;list-style:none}
.nav-links a{color:#d4c4aa;text-decoration:none;font-size:.75rem;letter-spacing:.15em;text-transform:uppercase;transition:color .3s}
.nav-links a:hover{color:var(--gold)}
.hero{height:100vh;background:linear-gradient(155deg,rgba(26,18,8,.85),rgba(139,94,60,.4)),url('https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=1800&q=80') center/cover no-repeat;display:flex;flex-direction:column;justify-content:center;align-items:flex-start;padding:0 8rem;position:relative}
.hero::after{content:'';position:absolute;bottom:0;left:0;right:0;height:140px;background:linear-gradient(to top,var(--cream),transparent)}
.eyebrow{font-size:.72rem;letter-spacing:.32em;text-transform:uppercase;color:var(--gold);margin-bottom:1.5rem;opacity:0;animation:fadeUp .9s .3s forwards}
.hero h1{font-family:'Cormorant Garamond',serif;font-size:clamp(3rem,6vw,5.5rem);font-weight:300;color:#fff;line-height:1.1;max-width:680px;opacity:0;animation:fadeUp .9s .6s forwards}
.hero h1 em{font-style:italic;color:var(--gold)}
.hero-sub{margin-top:1.8rem;color:#c4b49a;font-size:.96rem;font-weight:300;max-width:400px;line-height:1.8;opacity:0;animation:fadeUp .9s .9s forwards}
.hero-cta{margin-top:2.5rem;display:inline-block;padding:.9rem 2.5rem;border:1px solid var(--gold);color:var(--gold);text-decoration:none;font-size:.75rem;letter-spacing:.2em;text-transform:uppercase;transition:all .35s;opacity:0;animation:fadeUp .9s 1.1s forwards}
.hero-cta:hover{background:var(--gold);color:var(--dark)}
.badge{position:absolute;right:8rem;bottom:9rem;width:120px;height:120px;border-radius:50%;border:1px solid var(--gold);display:flex;flex-direction:column;align-items:center;justify-content:center;color:var(--gold);text-align:center;opacity:0;animation:fadeIn 1s 1.4s forwards}
.badge strong{font-family:'Cormorant Garamond',serif;font-size:1.9rem;font-weight:300}
.badge span{font-size:.58rem;letter-spacing:.14em;text-transform:uppercase;color:#c4b49a;margin-top:.2rem}
.orn{display:flex;align-items:center;gap:1.2rem;padding:0 8rem}
.orn::before,.orn::after{content:'';flex:1;height:1px;background:var(--gold);opacity:.25}
.orn span{color:var(--gold);opacity:.5;font-size:1.1rem}
#sobre{padding:7rem 8rem;display:grid;grid-template-columns:1fr 1fr;gap:6rem;align-items:center}
.lbl{font-size:.68rem;letter-spacing:.3em;text-transform:uppercase;color:var(--gold);margin-bottom:1rem}
.ttl{font-family:'Cormorant Garamond',serif;font-size:clamp(2rem,3.5vw,3rem);font-weight:400;line-height:1.2;color:var(--dark);margin-bottom:1.8rem}
.ttl em{font-style:italic;color:var(--wood)}
.body-txt{color:var(--muted);line-height:1.9;font-size:.92rem;font-weight:300}
.body-txt p+p{margin-top:1rem}
.stats{margin-top:2.5rem;display:flex;gap:3rem}
.stat strong{display:block;font-family:'Cormorant Garamond',serif;font-size:2.8rem;font-weight:300;color:var(--wood)}
.stat span{font-size:.68rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted)}
.vis{position:relative}
.vis img{width:100%;aspect-ratio:4/5;object-fit:cover;filter:sepia(10%) contrast(1.05);display:block}
.vis-accent{position:absolute;bottom:-2rem;left:-2rem;width:55%;aspect-ratio:1;border:1px solid var(--gold);opacity:.2;z-index:-1}
.vis-tag{position:absolute;top:2rem;right:-1.5rem;background:var(--dark);color:var(--gold);padding:1.2rem 1.4rem;text-align:center}
.vis-tag strong{display:block;font-family:'Cormorant Garamond',serif;font-size:1.9rem;font-weight:300}
.vis-tag span{font-size:.62rem;letter-spacing:.18em;text-transform:uppercase}
#servicios{padding:7rem 8rem;background:var(--dark)}
#servicios .lbl{color:var(--gold)}
#servicios .ttl{color:#f5f0e8}
#servicios .ttl em{color:var(--wood-light)}
.srv-intro{display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:4rem;flex-wrap:wrap;gap:2rem}
.srv-intro p{color:#7a6a55;max-width:400px;line-height:1.8;font-size:.9rem}
.srv-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:rgba(201,168,76,.1)}
.card{background:#1a1208;padding:2.8rem 2.2rem;position:relative;overflow:hidden;transition:background .4s;border:1px solid rgba(201,168,76,.07)}
.card::after{content:'';position:absolute;bottom:0;left:0;width:100%;height:2px;background:var(--gold);transform:scaleX(0);transform-origin:left;transition:transform .4s}
.card:hover{background:#22190d}
.card:hover::after{transform:scaleX(1)}
.card-icon{font-size:1.8rem;margin-bottom:1.3rem;display:block}
.card h3{font-family:'Cormorant Garamond',serif;font-size:1.45rem;font-weight:400;color:#f0e8d8;margin-bottom:.7rem}
.card p{color:#6a5a45;font-size:.86rem;line-height:1.8;font-weight:300}
.strip{background:var(--gold);padding:2.8rem 8rem;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:2rem}
.strip blockquote{font-family:'Cormorant Garamond',serif;font-size:1.45rem;font-style:italic;color:var(--dark);max-width:580px;line-height:1.5}
.rating{text-align:center;color:var(--dark)}
.rating strong{display:block;font-family:'Cormorant Garamond',serif;font-size:3.2rem;font-weight:300;line-height:1}
.stars{font-size:1rem;margin:.3rem 0}
.rating span{font-size:.68rem;letter-spacing:.18em;text-transform:uppercase}
#contacto{padding:7rem 8rem;display:grid;grid-template-columns:1fr 1fr;gap:6rem;align-items:start}
.ci{display:flex;align-items:flex-start;gap:1.2rem;margin-top:2rem}
.ci-icon{width:42px;height:42px;min-width:42px;border:1px solid var(--gold);display:flex;align-items:center;justify-content:center;color:var(--gold);font-size:.9rem}
.ci strong{display:block;font-size:.65rem;letter-spacing:.22em;text-transform:uppercase;color:var(--gold);margin-bottom:.3rem}
.ci p{color:var(--muted);font-size:.9rem;line-height:1.65}
.ci a{color:var(--wood);text-decoration:none;transition:color .3s}
.ci a:hover{color:var(--gold)}
.map-wrap{width:100%;height:360px;border:1px solid rgba(139,94,60,.25);overflow:hidden}
.map-wrap iframe{width:100%;height:100%;border:none;filter:sepia(30%) contrast(.9)}
footer{background:var(--dark);padding:2.2rem 8rem;display:flex;justify-content:space-between;align-items:center;border-top:1px solid rgba(201,168,76,.15);flex-wrap:wrap;gap:1rem}
.f-logo{font-family:'Cormorant Garamond',serif;font-size:1rem;color:var(--gold);letter-spacing:.07em}
footer p{color:#4a3a25;font-size:.75rem}
@keyframes fadeUp{from{opacity:0;transform:translateY(28px)}to{opacity:1;transform:translateY(0)}}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
.reveal{opacity:0;transform:translateY(35px);transition:opacity .8s,transform .8s}
.reveal.visible{opacity:1;transform:none}
@media(max-width:900px){
nav{padding:1.2rem 1.5rem}
.nav-links{gap:1.2rem}
.hero{padding:0 2rem}
.badge{display:none}
#sobre,#contacto{grid-template-columns:1fr;padding:4rem 2rem;gap:3rem}
#servicios{padding:4rem 2rem}
.srv-grid{grid-template-columns:1fr}
.orn,.strip{padding:2rem}
.vis-tag{right:0}
footer{padding:2rem;flex-direction:column;text-align:center}
}
</style>
</head>
<body>

<nav>
<div class="nav-logo">Sobrino &amp; Núñez</div>
<ul class="nav-links">
<li><a href="#sobre">Nosotros</a></li>
<li><a href="#servicios">Servicios</a></li>
<li><a href="#contacto">Contacto</a></li>
</ul>
</nav>

<section class="hero">
<p class="eyebrow">Carpintería artesanal · Oza dos Ríos, A Coruña</p>
<h1>La madera<br/>trabajada con <em>maestría</em></h1>
<p class="hero-sub">Décadas de experiencia creando espacios únicos con la precisión y el cuidado que solo una empresa familiar puede ofrecer.</p>
<a href="#servicios" class="hero-cta">Ver nuestros servicios</a>
<div class="badge">
<strong>5★</strong>
<span>Google<br/>Reviews</span>
</div>
</section>

<div class="orn"><span>✦</span></div>

<section id="sobre">
<div class="reveal">
<p class="lbl">Sobre nosotros</p>
<h2 class="ttl">Tradición familiar<br/>en cada <em>pieza</em></h2>
<div class="body-txt">
<p>Carpintería Sobrino y Núñez S.C. es una empresa familiar con sede en Porzomillos, Oza dos Ríos. Nacimos con la vocación de transformar la madera en soluciones duraderas y hermosas para hogares y negocios de toda Galicia.</p>
<p>Nuestro taller combina técnicas artesanales heredadas con maquinaria moderna, lo que nos permite ofrecer resultados de precisión sin perder la calidez del trabajo hecho a mano.</p>
<p>Cada encargo es único. Escuchamos, diseñamos y ejecutamos con el máximo compromiso de calidad.</p>
</div>
<div class="stats">
<div class="stat"><strong>30+</strong><span>Años de experiencia</span></div>
<div class="stat"><strong>5★</strong><span>Valoración Google</span></div>
<div class="stat"><strong>100%</strong><span>Trabajo a medida</span></div>
</div>
</div>
<div class="vis reveal" style="transition-delay:.2s">
<img src="https://images.unsplash.com/photo-1601058268499-e52658b8bb88?w=800&q=80" alt="Taller de carpintería"/>
<div class="vis-accent"></div>
<div class="vis-tag"><strong>Galicia</strong><span>A Coruña</span></div>
</div>
</section>

<section id="servicios">
<div class="srv-intro">
<div class="reveal">
<p class="lbl">Lo que hacemos</p>
<h2 class="ttl">Nuestros <em>servicios</em></h2>
</div>
<p class="reveal" style="transition-delay:.15s">Soluciones completas en madera, desde el diseño hasta la instalación, adaptándonos a cada cliente y proyecto.</p>
</div>
<div class="srv-grid">
<div class="card reveal"><span class="card-icon">🪵</span><h3>Carpintería a medida</h3><p>Muebles, armarios, estanterías y elementos en madera adaptados exactamente a tus necesidades y espacio.</p></div>
<div class="card reveal" style="transition-delay:.1s"><span class="card-icon">🚪</span><h3>Puertas y ventanas</h3><p>Diseño, fabricación e instalación de puertas interiores y exteriores, ventanas y marcos en madera maciza.</p></div>
<div class="card reveal" style="transition-delay:.2s"><span class="card-icon">🏠</span><h3>Reformas y revestimientos</h3><p>Tarimas, techos, rodapiés y revestimientos interiores que transforman cualquier espacio con calidez.</p></div>
<div class="card reveal" style="transition-delay:.3s"><span class="card-icon">🛠️</span><h3>Reparación y restauración</h3><p>Devolvemos la vida a muebles y elementos de madera antiguos, respetando su esencia y belleza original.</p></div>
<div class="card reveal" style="transition-delay:.4s"><span class="card-icon">🏗️</span><h3>Estructuras de madera</h3><p>Pérgolas, porches y cubiertas en madera tratada para resistir las condiciones climáticas de Galicia.</p></div>
<div class="card reveal" style="transition-delay:.5s"><span class="card-icon">✏️</span><h3>Asesoramiento y diseño</h3><p>Te acompañamos desde la idea inicial hasta el acabado final con la mejor solución técnica y estética.</p></div>
</div>
</section>

<div class="strip">
<blockquote>"La calidad de nuestro trabajo habla por sí sola. Cada pieza lleva el sello de nuestra familia."</blockquote>
<div class="rating">
<strong>5/5</strong>
<div class="stars">★★★★★</div>
<span>5 reseñas en Google</span>
</div>
</div>

<section id="contacto">
<div class="reveal">
<p class="lbl">Contáctanos</p>
<h2 class="ttl">Hablemos de tu <em>proyecto</em></h2>
<div class="ci">
<div class="ci-icon">📍</div>
<div><strong>Dirección</strong><p>153, Porzomillos, 15389<br/>Oza dos Ríos, A Coruña</p></div>
</div>
<div class="ci">
<div class="ci-icon">📞</div>
<div><strong>Teléfono</strong><p><a href="tel:+34981792403">981 79 24 03</a></p></div>
</div>
<div class="ci">
<div class="ci-icon">🕐</div>
<div><strong>Horario</strong><p>Lunes a Viernes: 8:00 – 18:00<br/>Sábados: consultar</p></div>
</div>
</div>
<div class="reveal" style="transition-delay:.2s">
<div class="map-wrap">
<iframe
src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2893.0!2d-8.2!3d43.0!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zNDPCsDAwJzAwLjAiTiA4wrAxMicwMC4wIlc!5e0!3m2!1ses!2ses!4v1234567890"
allowfullscreen="" loading="lazy">
</iframe>
</div>
</div>
</section>

<footer>
<div class="f-logo">Carpintería Sobrino &amp; Núñez S.C.</div>
<p>© 2025 · Porzomillos, Oza dos Ríos, A Coruña</p>
</footer>

<script>
const obs = new IntersectionObserver(entries => {
entries.forEach(e => { if(e.isIntersecting) e.target.classList.add('visible'); });
}, {threshold: 0.15});
document.querySelectorAll('.reveal').forEach(el => obs.observe(el));
</script>
</body>
</html>
