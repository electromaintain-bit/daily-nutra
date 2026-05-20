#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8" />  
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
<title>Daily Nutra</title>  
  
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">  
  
<style>  
*{  
margin:0;  
padding:0;  
box-sizing:border-box;  
font-family:'Poppins',sans-serif;  
scroll-behavior:smooth;  
}  
  
body{  
background:#050505;  
color:white;  
overflow-x:hidden;  
}  
  
header{  
position:fixed;  
top:0;  
width:100%;  
padding:20px 8%;  
display:flex;  
justify-content:space-between;  
align-items:center;  
background:rgba(0,0,0,0.5);  
backdrop-filter:blur(10px);  
z-index:1000;  
}  
  
.logo{  
font-size:28px;  
font-weight:700;  
letter-spacing:1px;  
color:#fff;  
}  
  
nav a{  
margin-left:25px;  
text-decoration:none;  
color:#aaa;  
transition:0.3s;  
}  
  
nav a:hover{  
color:#00ffe1;  
}  
  
.hero{  
height:100vh;  
display:flex;  
justify-content:center;  
align-items:center;  
text-align:center;  
padding:0 8%;  
background:  
linear-gradient(to bottom, rgba(0,0,0,0.6), rgba(0,0,0,0.95)),  
url('https://images.unsplash.com/photo-1517836357463-d25dfeac3438?q=80&w=1600&auto=format&fit=crop');  
background-size:cover;  
background-position:center;  
}  
  
.hero-content h1{  
font-size:60px;  
margin-bottom:20px;  
background:linear-gradient(90deg,#00ffe1,#4c8dff);  
-webkit-background-clip:text;  
-webkit-text-fill-color:transparent;  
}  
  
.hero-content p{  
font-size:18px;  
max-width:700px;  
margin:auto;  
line-height:1.8;  
color:#ccc;  
}  
  
.hero-buttons{  
margin-top:35px;  
}  
  
.btn{  
display:inline-block;  
padding:14px 35px;  
margin:10px;  
border-radius:50px;  
text-decoration:none;  
font-weight:600;  
transition:0.3s;  
}  
  
.btn-primary{  
background:#00ffe1;  
color:#000;  
}  
  
.btn-primary:hover{  
transform:translateY(-3px);  
box-shadow:0 0 20px #00ffe1;  
}  
  
.btn-secondary{  
border:1px solid #00ffe1;  
color:#00ffe1;  
}  
  
.btn-secondary:hover{  
background:#00ffe1;  
color:#000;  
}  
  
section{  
padding:100px 8%;  
}  
  
.section-title{  
font-size:40px;  
margin-bottom:50px;  
text-align:center;  
}  
  
.products{  
display:grid;  
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));  
gap:30px;  
}  
  
.card{  
background:#111;  
border:1px solid #1f1f1f;  
padding:25px;  
border-radius:20px;  
transition:0.4s;  
}  
  
.card:hover{  
transform:translateY(-8px);  
border-color:#00ffe1;  
box-shadow:0 0 20px rgba(0,255,225,0.2);  
}  
  
.card img{  
width:100%;  
border-radius:15px;  
margin-bottom:20px;  
}  
  
.card h3{  
margin-bottom:10px;  
}  
  
.card p{  
color:#aaa;  
line-height:1.6;  
}  
  
.features{  
display:grid;  
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));  
gap:25px;  
margin-top:40px;  
}  
  
.feature-box{  
background:#0f0f0f;  
padding:30px;  
border-radius:20px;  
text-align:center;  
border:1px solid #1f1f1f;  
}  
  
.feature-box h3{  
margin-bottom:15px;  
color:#00ffe1;  
}  
  
.contact{  
text-align:center;  
}  
  
.contact form{  
max-width:600px;  
margin:auto;  
}  
  
.contact input,  
.contact textarea{  
width:100%;  
padding:16px;  
margin:12px 0;  
background:#111;  
border:1px solid #222;  
border-radius:12px;  
color:white;  
}  
  
.contact button{  
padding:15px 35px;  
border:none;  
border-radius:50px;  
background:#00ffe1;  
color:black;  
font-weight:600;  
cursor:pointer;  
margin-top:10px;  
}  
  
footer{  
padding:40px 8%;  
text-align:center;  
border-top:1px solid #1a1a1a;  
color:#777;  
}  
  
.socials{  
margin-top:15px;  
}  
  
.socials a{  
color:#00ffe1;  
margin:0 10px;  
text-decoration:none;  
}  
  
.whatsapp{  
position:fixed;  
bottom:25px;  
right:25px;  
background:#25d366;  
color:white;  
padding:16px 18px;  
border-radius:50%;  
font-size:24px;  
text-decoration:none;  
box-shadow:0 0 20px rgba(0,0,0,0.4);  
}  
  
@media(max-width:768px){  
  
.hero-content h1{  
font-size:42px;  
}  
  
nav{  
display:none;  
}  
  
}  
</style>  
</head>  
  
<body>  
  
<header>  
<div class="logo">Daily Nutra</div>  
  
<nav>  
<a href="#products">Products</a>  
<a href="#features">Why Us</a>  
<a href="#contact">Contact</a>  
</nav>  
</header>  
  
<section class="hero">  
  
<div class="hero-content">  
<h1>Fuel The Future Of Wellness</h1>  
  
<p>  
Daily Nutra combines advanced nutraceutical science with premium-grade ingredients  
to deliver high-performance wellness solutions for modern lifestyles.  
</p>  
  
<div class="hero-buttons">  
<a href="#products" class="btn btn-primary">Explore Products</a>  
<a href="#contact" class="btn btn-secondary">Contact Us</a>  
</div>  
  
</div>  
</section>  
  
<section id="products">  
  
<h2 class="section-title">Featured Products</h2>  
  
<div class="products">  
  
<div class="card">  
<img src="https://images.unsplash.com/photo-1607619056574-7b8d3ee536b2?q=80&w=1200&auto=format&fit=crop">  
  
<h3>Daily Boost</h3>  
  
<p>  
Premium daily multivitamin designed for energy, focus and immunity support.  
</p>  
</div>  
  
<div class="card">  
<img src="https://images.unsplash.com/photo-1579722821273-0f6c7d44362f?q=80&w=1200&auto=format&fit=crop">  
  
<h3>Neuro Focus</h3>  
  
<p>  
Advanced cognitive support formula engineered for productivity and mental clarity.  
</p>  
</div>  
  
<div class="card">  
<img src="https://images.unsplash.com/photo-1514996937319-344454492b37?q=80&w=1200&auto=format&fit=crop">  
  
<h3>Pure Recovery</h3>  
  
<p>  
Recovery and wellness blend crafted for active lifestyles and performance recovery.  
</p>  
</div>  
  
</div>  
  
</section>  
  
<section id="features">  
  
<h2 class="section-title">Why Daily Nutra</h2>  
  
<div class="features">  
  
<div class="feature-box">  
<h3>Lab Tested</h3>  
<p>Every product undergoes strict quality and purity testing.</p>  
</div>  
  
<div class="feature-box">  
<h3>Premium Ingredients</h3>  
<p>Clinically backed formulations with maximum bioavailability.</p>  
</div>  
  
<div class="feature-box">  
<h3>Fast Delivery</h3>  
<p>Reliable worldwide shipping with secure packaging.</p>  
</div>  
  
</div>  
  
</section>  
  
<section class="contact" id="contact">  
  
<h2 class="section-title">Get In Touch</h2>  
  
<form>  
<input type="text" placeholder="Your Name">  
<input type="email" placeholder="Your Email">  
<textarea rows="6" placeholder="Your Message"></textarea>  
  
<button type="submit">Send Message</button>  
</form>  
  
</section>  
  
<footer>  
  
<h3>Daily Nutra</h3>  
  
<p>Future-ready nutraceutical solutions.</p>  
  
<div class="socials">  
<a href="#">Instagram</a>  
<a href="#">WhatsApp</a>  
<a href="#">LinkedIn</a>  
</div>  
  
</footer>  
  
<a class="whatsapp" href="https://wa.me/">☎</a>  
  
</body>  
</html>  
