# Saranya-Aari-Studio-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aari Studio | Traditional Aari Work</title>
<style>
:root{--wine:#651b2b;--deep:#3b101c;--gold:#c9a45c;--cream:#fff8ed;--ink:#2b2020;--muted:#796b63}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;font-family:Georgia,'Times New Roman',serif;background:var(--cream);color:var(--ink)}
header{background:var(--deep);color:#fff;padding:16px 6%;display:flex;align-items:center;justify-content:space-between;gap:18px;position:sticky;top:0;z-index:5}
.brand{font-size:25px;letter-spacing:1px;color:#f2d99e}.brand small{display:block;font:10px Arial;letter-spacing:3px;color:#e9d8b8;margin-top:4px}
nav{display:flex;gap:22px;flex-wrap:wrap}nav a{color:#fff3dc;text-decoration:none;font:13px Arial}nav a:hover{color:var(--gold)}
.cart{border:1px solid var(--gold);background:transparent;color:#fff;padding:9px 14px;border-radius:25px;cursor:pointer}
.hero{min-height:510px;padding:70px 8%;display:grid;grid-template-columns:1.05fr .95fr;align-items:center;gap:36px;background:linear-gradient(110deg,#fff8ed 0%,#f6e7d2 100%)}
.eyebrow{color:var(--wine);letter-spacing:3px;font:12px Arial;text-transform:uppercase}
h1{font-size:clamp(42px,6vw,72px);line-height:1.02;color:var(--deep);font-weight:normal;margin:18px 0}
.hero p{font:16px/1.8 Arial;color:var(--muted);max-width:500px}
.btn{display:inline-block;background:var(--wine);color:white;text-decoration:none;padding:14px 22px;border:0;border-radius:3px;cursor:pointer;font:13px Arial;letter-spacing:.5px;margin:12px 8px 0 0}
.btn.gold{background:var(--gold);color:#2b1c10}
.hero-art{min-height:340px;border:1px solid #d4b77e;padding:12px;background:#fffaf1;display:flex;align-items:center;justify-content:center}
.hero-art img{width:100%;height:350px;object-fit:cover}
section{padding:65px 7%}.section-head{text-align:center;margin-bottom:34px}.section-head h2{font-size:38px;font-weight:normal;color:var(--deep);margin:10px}
.section-head p{font:14px Arial;color:var(--muted)}
.categories{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.category{background:#f2e5d1;padding:24px;text-align:center;border-bottom:3px solid var(--gold)}
.category h3{color:var(--wine);font-size:22px;font-weight:normal;margin:10px 0}
.category p{font:13px/1.6 Arial;color:var(--muted)}
.products{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
.product{background:#fff;border:1px solid #eadcc6;padding:12px}
.product img{width:100%;height:245px;object-fit:cover;background:#eadcc6}
.product h3{font-weight:normal;color:var(--deep);font-size:20px;margin:13px 0 5px}
.product p{font:13px Arial;color:var(--muted);min-height:34px}
.price{color:var(--wine);font: bold 16px Arial}
.product button{width:100%;margin-top:12px}
.about{background:var(--deep);color:#fff4e2;text-align:center}
.about h2{font-size:38px;font-weight:normal;color:#f1d69a}
.about p{max-width:720px;margin:0 auto;font:15px/1.9 Arial;color:#eadbc8}
.contact{text-align:center}.contact p{font:15px/1.8 Arial;color:var(--muted)}
footer{background:#260b13;color:#e8d7bd;text-align:center;padding:25px;font:12px Arial}
#cartPanel{display:none;position:fixed;right:16px;top:76px;width:min(360px,calc(100% - 32px));max-height:75vh;overflow:auto;background:#fffaf2;border:1px solid var(--gold);box-shadow:0 8px 30px #0003;padding:18px;z-index:10}
#cartPanel h3{color:var(--wine);font-weight:normal} .cartline{display:flex;justify-content:space-between;gap:12px;border-bottom:1px solid #eadcc6;padding:10px 0;font:13px Arial}
@media(max-width:760px){header{flex-wrap:wrap}.hero{grid-template-columns:1fr;padding:48px 7%}.hero-art img{height:260px}.categories,.products{grid-template-columns:1fr 1fr}nav{gap:12px}.section-head h2{font-size:30px}}
@media(max-width:480px){.categories,.products{grid-template-columns:1fr}.brand{font-size:22px}nav{width:100%;justify-content:center}}
</style>
</head>
<body>
<header>
  <div class="brand">AARI STUDIO<small>TRADITION • DETAIL • ELEGANCE</small></div>
  <nav><a href="#home">Home</a><a href="#collections">Collections</a><a href="#about">About</a><a href="#contact">Contact</a></nav>
  <button class="cart" onclick="toggleCart()">Bag (<span id="count">0</span>)</button>
</header>
<main>
<section class="hero" id="home">
  <div><div class="eyebrow">Handcrafted with care</div><h1>Threads of tradition, made beautiful.</h1>
  <p>Discover elegant Aari embroidery for blouses, bridal outfits and special occasions. Each design is a celebration of detail and craftsmanship.</p>
  <a class="btn" href="#collections">EXPLORE COLLECTION</a><a class="btn gold" href="#contact">CUSTOM ORDERS</a></div>
  <div class="hero-art"><img src="https://images.unsplash.com/photo-1610030469983-98e550d6193c?auto=format&fit=crop&w=1000&q=85" alt="Traditional Indian embroidered fabric"></div>
</section>
<section>
  <div class="section-head"><div class="eyebrow">What we create</div><h2>Our Craft</h2><p>Traditional artistry for your special moments.</p></div>
  <div class="categories">
    <div class="category"><h3>Bridal Aari Work</h3><p>Detailed embellishment for weddings and celebrations.</p></div>
    <div class="category"><h3>Blouse Designs</h3><p>Beautiful neck, sleeve and back designs.</p></div>
    <div class="category"><h3>Custom Embroidery</h3><p>Share your idea and request a design made to order.</p></div>
  </div>
</section>
<section id="collections">
  <div class="section-head"><div class="eyebrow">The collection</div><h2>Featured Designs</h2><p>Sample products — replace photos and prices with your own work.</p></div>
  <div class="products">
    <article class="product"><img src="https://images.unsplash.com/photo-1610030469983-98e550d6193c?auto=format&fit=crop&w=700&q=80" alt="Traditional embroidered textile"><h3>Classic Floral Blouse</h3><p>Floral-inspired Aari detailing.</p><div class="price">₹1,500 onwards</div><button class="btn" onclick="add('Classic Floral Blouse',1500)">ADD TO BAG</button></article>
    <article class="product"><img src="https://images.unsplash.com/photo-1583391733958-6c78276477e1?auto=format&fit=crop&w=700&q=80" alt="Indian traditional fabric"><h3>Bridal Special Work</h3><p>Statement embroidery for special occasions.</p><div class="price">₹3,500 onwards</div><button class="btn" onclick="add('Bridal Special Work',3500)">ADD TO BAG</button></article>
    <article class="product"><img src="https://images.unsplash.com/photo-1617627143750-d86bc21e42bb?auto=format&fit=crop&w=700&q=80" alt="Traditional Indian clothing detail"><h3>Elegant Sleeve Design</h3><p>Custom sleeve embellishment.</p><div class="price">₹1,000 onwards</div><button class="btn" onclick="add('Elegant Sleeve Design',1000)">ADD TO BAG</button></article>
  </div>
</section>
<section class="about" id="about"><div class="eyebrow" style="color:#e5c77f">Our story</div><h2>Made with patience. Worn with pride.</h2><p>Welcome to Aari Studio. We bring traditional embroidery together with your personal style. From simple blouse patterns to bridal designs, our goal is to make every piece special. Add your real business story, experience and location here.</p></section>
<section class="contact" id="contact"><div class="section-head"><div class="eyebrow">Let's create together</div><h2>Contact & Custom Orders</h2><p>Have a design in mind? Send us a message to discuss your requirements.</p></div>
<a class="btn" href="https://wa.me/91XXXXXXXXXX?text=Hello%2C%20I%20am%20interested%20in%20Aari%20work." target="_blank" rel="noopener">WHATSAPP US</a>
<a class="btn gold" href="https://instagram.com/" target="_blank" rel="noopener">VISIT INSTAGRAM</a>
<p style="font-size:12px">Replace the sample WhatsApp number and Instagram link before publishing.</p></section>
</main>
<div id="cartPanel"><button style="float:right" onclick="toggleCart()">Close ✕</button><h3>Your Bag</h3><div id="items">Your bag is empty.</div><p><b>Total: ₹<span id="total">0</span></b></p><button class="btn" onclick="checkout()">ORDER ON WHATSAPP</button></div>
<footer>© 2026 Aari Studio • Handcrafted with care<br><br>Replace “Aari Studio” with your final business name.</footer>
<script>
let bag=[];
function add(name,price){bag.push({name,price});document.getElementById('count').textContent=bag.length;render();document.getElementById('cartPanel').style.display='block'}
function toggleCart(){let p=document.getElementById('cartPanel');p.style.display=p.style.display==='block'?'none':'block';render()}
function render(){document.getElementById('items').innerHTML=bag.length?bag.map((x,i)=>`<div class="cartline"><span>${x.name}</span><span>₹${x.price} <button onclick="removeItem(${i})">×</button></span></div>`).join(''):'Your bag is empty.';document.getElementById('total').textContent=bag.reduce((s,x)=>s+x.price,0)}
function removeItem(i){bag.splice(i,1);document.getElementById('count').textContent=bag.length;render()}
function checkout(){if(!bag.length){alert('Please add a design to your bag first.');return}let msg='Hello! I would like to enquire about:%0A'+bag.map(x=>'- '+x.name+' (₹'+x.price+')').join('%0A')+'%0AEstimated total: ₹'+bag.reduce((s,x)=>s+x.price,0);window.open('https://wa.me/91XXXXXXXXXX?text='+msg,'_blank')}
</script>
</body></html>