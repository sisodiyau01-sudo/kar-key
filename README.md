

Index · HTML
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Uday Car Shopkeeper — Genuine Parts. Trusted Service.</title>
<meta name="description" content="Uday Car Shopkeeper — genuine car accessories and parts, fast WhatsApp ordering, trusted by customers.">
 
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
 
<style>
  :root{
    --bg:#0b0f14;
    --bg-alt:#0f151c;
    --surface:#161f29;
    --surface-2:#1c2733;
    --line:#26333f;
    --text:#f4f7fa;
    --text-muted:#93a1ae;
    --accent:#ff6a1a;
    --accent-dim:#ff6a1a26;
    --accent-2:#26c6ff;
    --success:#2fbf71;
    --radius:16px;
    --radius-sm:10px;
    --shadow:0 20px 50px -20px rgba(0,0,0,.6);
  }
 
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--bg);
    color:var(--text);
    font-family:'Inter',sans-serif;
    line-height:1.6;
    overflow-x:hidden;
    -webkit-font-smoothing:antialiased;
  }
  img{max-width:100%;display:block;}
  a{color:inherit;text-decoration:none;}
  ul{list-style:none;}
  button{font-family:inherit;cursor:pointer;border:none;}
 
  h1,h2,h3,h4{
    font-family:'Rajdhani',sans-serif;
    font-weight:700;
    letter-spacing:.02em;
    text-transform:uppercase;
    line-height:1.1;
  }
 
  .container{
    width:100%;
    max-width:1180px;
    margin:0 auto;
    padding:0 24px;
  }
 
  .eyebrow{
    display:inline-flex;
    align-items:center;
    gap:8px;
    font-family:'JetBrains Mono',monospace;
    font-size:.72rem;
    letter-spacing:.18em;
    text-transform:uppercase;
    color:var(--accent);
    margin-bottom:14px;
  }
  .eyebrow::before{
    content:"";
    width:22px;height:2px;
    background:var(--accent);
    display:inline-block;
  }
 
  /* ---------- SCROLL REVEAL ---------- */
  .reveal{
    opacity:0;
    transform:translateY(28px);
    transition:opacity .7s ease, transform .7s ease;
  }
  .reveal.is-visible{opacity:1;transform:translateY(0);}
 
  /* ---------- NAVBAR ---------- */
  header.navbar{
    position:fixed;
    top:0;left:0;right:0;
    z-index:1000;
    background:rgba(11,15,20,.75);
    backdrop-filter:blur(14px);
    border-bottom:1px solid var(--line);
    transition:border-color .3s ease, background .3s ease;
  }
  .nav-inner{
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:14px 24px;
    max-width:1180px;
    margin:0 auto;
  }
  .brand{
    display:flex;
    align-items:center;
    gap:10px;
  }
  .brand-mark{
    width:38px;height:38px;
    border-radius:9px;
    background:linear-gradient(135deg,var(--accent),#ff9351);
    display:flex;align-items:center;justify-content:center;
    font-family:'Rajdhani',sans-serif;
    font-weight:700;
    color:#0b0f14;
    font-size:1.1rem;
    box-shadow:0 6px 20px -6px var(--accent);
  }
  .brand-text{display:flex;flex-direction:column;line-height:1.1;}
  .brand-text .name{font-family:'Rajdhani',sans-serif;font-weight:700;font-size:1.08rem;letter-spacing:.03em;text-transform:uppercase;}
  .brand-text .role{font-family:'JetBrains Mono',monospace;font-size:.62rem;color:var(--text-muted);letter-spacing:.14em;text-transform:uppercase;}
 
  nav.links{display:flex;gap:32px;}
  nav.links a{
    font-size:.88rem;
    font-weight:500;
    color:var(--text-muted);
    position:relative;
    padding:4px 0;
    transition:color .25s ease;
  }
  nav.links a::after{
    content:"";
    position:absolute;left:0;bottom:-2px;
    width:0;height:2px;
    background:var(--accent);
    transition:width .25s ease;
  }
  nav.links a:hover{color:var(--text);}
  nav.links a:hover::after{width:100%;}
 
  .nav-cta{
    display:flex;align-items:center;gap:10px;
    background:var(--surface-2);
    border:1px solid var(--line);
    color:var(--text);
    padding:9px 16px;
    border-radius:999px;
    font-size:.84rem;
    font-weight:600;
    transition:border-color .25s ease, transform .2s ease, background .25s ease;
  }
  .nav-cta:hover{border-color:var(--success);background:#152018;transform:translateY(-1px);}
  .nav-cta svg{width:16px;height:16px;flex-shrink:0;}
 
  .nav-toggle{display:none;background:none;padding:8px;}
  .nav-toggle span{display:block;width:22px;height:2px;background:var(--text);margin:5px 0;transition:.3s;}
 
  /* ---------- HERO ---------- */
  .hero{
    position:relative;
    min-height:100vh;
    display:flex;
    align-items:flex-end;
    overflow:hidden;
  }
  .hero-bg{
    position:absolute;inset:0;
    background-image:url('https://i.ibb.co/pjZYQGr2/Screenshot-19-4-2026-142232-www-bing-com.jpg');
    background-size:cover;
    background-position:center;
    transform:scale(1.08);
    animation:heroZoom 18s ease-in-out infinite alternate;
  }
  @keyframes heroZoom{from{transform:scale(1.08);}to{transform:scale(1);}}
  .hero-scrim{
    position:absolute;inset:0;
    background:
      linear-gradient(180deg, rgba(8,10,13,.55) 0%, rgba(8,10,13,.35) 35%, rgba(8,10,13,.92) 100%),
      linear-gradient(90deg, rgba(8,10,13,.85) 0%, rgba(8,10,13,.25) 55%, rgba(8,10,13,.75) 100%);
  }
  .hero-content{
    position:relative;
    z-index:2;
    width:100%;
    padding:160px 24px 96px;
    max-width:1180px;
    margin:0 auto;
  }
  .hero-content h1{
    font-size:clamp(2.4rem,6vw,4.6rem);
    max-width:820px;
    margin-bottom:18px;
  }
  .hero-content h1 span{color:var(--accent);}
  .hero-tagline{
    font-size:clamp(1rem,1.6vw,1.25rem);
    color:#dfe6ec;
    max-width:520px;
    margin-bottom:36px;
    font-weight:500;
  }
  .hero-actions{display:flex;gap:16px;flex-wrap:wrap;align-items:center;}
 
  .btn{
    display:inline-flex;
    align-items:center;
    gap:10px;
    padding:16px 30px;
    border-radius:999px;
    font-family:'Rajdhani',sans-serif;
    font-weight:700;
    font-size:1rem;
    letter-spacing:.04em;
    text-transform:uppercase;
    transition:transform .25s cubic-bezier(.2,.8,.2,1), box-shadow .25s ease, background .25s ease;
  }
  .btn-primary{
    background:var(--accent);
    color:#0b0f14;
    box-shadow:0 14px 30px -10px var(--accent-dim), 0 0 0 0 var(--accent);
  }
  .btn-primary:hover{transform:translateY(-3px);box-shadow:0 20px 40px -12px rgba(255,106,26,.55);}
  .btn-ghost{
    background:transparent;
    color:var(--text);
    border:1.5px solid rgba(255,255,255,.35);
  }
  .btn-ghost:hover{border-color:var(--text);transform:translateY(-3px);background:rgba(255,255,255,.06);}
 
  .hero-stats{
    position:relative;z-index:2;
    display:flex;
    gap:0;
    border-top:1px solid rgba(255,255,255,.15);
    max-width:1180px;
    margin:0 auto;
  }
  .hero-stats .stat{
    flex:1;
    padding:20px 24px;
    border-right:1px solid rgba(255,255,255,.12);
  }
  .hero-stats .stat:last-child{border-right:none;}
  .hero-stats .stat b{
    font-family:'JetBrains Mono',monospace;
    color:var(--accent);
    font-size:1.4rem;
    display:block;
  }
  .hero-stats .stat span{font-size:.76rem;color:var(--text-muted);text-transform:uppercase;letter-spacing:.08em;}
 
  /* diagonal cut into next section */
  .section-cut{
    position:relative;
    height:64px;
    background:var(--bg-alt);
    clip-path:polygon(0 100%, 100% 0, 100% 100%, 0% 100%);
    margin-top:-1px;
  }
 
  /* ---------- GENERIC SECTION ---------- */
  section{padding:110px 0;position:relative;}
  .section-head{
    max-width:640px;
    margin-bottom:56px;
  }
  .section-head h2{font-size:clamp(1.9rem,3.4vw,2.6rem);margin-bottom:16px;}
  .section-head p{color:var(--text-muted);font-size:1.02rem;}
 
  /* ---------- PRODUCTS ---------- */
  #products{background:var(--bg-alt);}
  .product-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(270px,1fr));
    gap:26px;
  }
  .card{
    position:relative;
    background:var(--surface);
    border:1px solid var(--line);
    border-radius:var(--radius);
    overflow:hidden;
    transition:transform .35s cubic-bezier(.2,.8,.2,1), border-color .35s ease, box-shadow .35s ease;
    isolation:isolate;
  }
  .card:hover{transform:translateY(-8px);border-color:#3a4956;box-shadow:var(--shadow);}
  .card-media{
    position:relative;
    height:190px;
    overflow:hidden;
    background:#0e141b;
  }
  .card-media img{width:100%;height:100%;object-fit:cover;transition:transform .5s ease;}
  .card:hover .card-media img{transform:scale(1.08);}
  /* sweeping headlight highlight */
  .card-media::after{
    content:"";
    position:absolute;
    top:0;left:-60%;
    width:40%;height:100%;
    background:linear-gradient(115deg, transparent, rgba(255,255,255,.22), transparent);
    transform:skewX(-18deg);
    transition:left .7s ease;
  }
  .card:hover .card-media::after{left:130%;}
  .card-tag{
    position:absolute;top:12px;left:12px;
    background:rgba(11,15,20,.75);
    backdrop-filter:blur(6px);
    color:var(--accent);
    font-family:'JetBrains Mono',monospace;
    font-size:.65rem;
    letter-spacing:.1em;
    text-transform:uppercase;
    padding:5px 10px;
    border-radius:999px;
    border:1px solid rgba(255,106,26,.4);
  }
  .card-body{padding:20px 22px 24px;}
  .card-body h3{font-size:1.15rem;margin-bottom:6px;letter-spacing:.01em;}
  .card-body p{color:var(--text-muted);font-size:.9rem;margin-bottom:16px;min-height:42px;}
  .price-row{display:flex;align-items:center;justify-content:space-between;margin-bottom:16px;}
  .price{
    font-family:'JetBrains Mono',monospace;
    font-weight:700;
    font-size:1.25rem;
    color:var(--text);
  }
  .price small{color:var(--text-muted);font-weight:500;font-size:.7rem;text-transform:uppercase;letter-spacing:.06em;margin-left:6px;}
  .order-btn{
    width:100%;
    display:flex;
    align-items:center;
    justify-content:center;
    gap:9px;
    padding:12px 16px;
    border-radius:var(--radius-sm);
    background:var(--surface-2);
    border:1px solid var(--line);
    color:var(--text);
    font-weight:600;
    font-size:.9rem;
    transition:background .25s ease, border-color .25s ease, transform .2s ease;
  }
  .order-btn svg{width:18px;height:18px;fill:#2fbf71;flex-shrink:0;}
  .order-btn:hover{background:#132018;border-color:var(--success);transform:translateY(-2px);}
 
  /* ---------- ABOUT / WHY CHOOSE US ---------- */
  #about{background:var(--bg);}
  .about-grid{
    display:grid;
    grid-template-columns:1.1fr 1fr;
    gap:60px;
    align-items:start;
  }
  .about-copy p{color:var(--text-muted);margin-bottom:18px;font-size:1.02rem;}
  .why-grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:18px;
  }
  .why-card{
    background:var(--surface);
    border:1px solid var(--line);
    border-radius:var(--radius);
    padding:24px 20px;
    transition:border-color .3s ease, transform .3s ease;
  }
  .why-card:hover{border-color:var(--accent);transform:translateY(-4px);}
  .why-card .icon{
    width:42px;height:42px;
    border-radius:10px;
    background:var(--accent-dim);
    display:flex;align-items:center;justify-content:center;
    margin-bottom:14px;
  }
  .why-card .icon svg{width:22px;height:22px;stroke:var(--accent);}
  .why-card h4{font-size:.98rem;margin-bottom:6px;letter-spacing:.01em;}
  .why-card p{font-size:.85rem;color:var(--text-muted);}
 
  /* ---------- REVIEWS ---------- */
  #reviews{background:var(--bg-alt);}
  .review-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:24px;
  }
  .review-card{
    background:var(--surface);
    border:1px solid var(--line);
    border-radius:var(--radius);
    padding:28px 26px;
    position:relative;
    transition:transform .3s ease, border-color .3s ease;
  }
  .review-card:hover{transform:translateY(-6px);border-color:#3a4956;}
  .stars{color:var(--accent);font-size:.95rem;letter-spacing:2px;margin-bottom:14px;}
  .review-card p.quote{color:#dbe2e8;font-size:.95rem;margin-bottom:20px;}
  .reviewer{display:flex;align-items:center;gap:12px;}
  .reviewer-avatar{
    width:38px;height:38px;
    border-radius:50%;
    background:linear-gradient(135deg,var(--accent-2),#0b0f14);
    display:flex;align-items:center;justify-content:center;
    font-family:'Rajdhani',sans-serif;font-weight:700;font-size:.9rem;
  }
  .reviewer .who b{display:block;font-size:.88rem;}
  .reviewer .who span{font-size:.74rem;color:var(--text-muted);}
 
  /* ---------- CONTACT ---------- */
  #contact{background:var(--bg);}
  .contact-grid{
    display:grid;
    grid-template-columns:1fr 1.1fr;
    gap:50px;
  }
  .contact-info-card{
    background:var(--surface);
    border:1px solid var(--line);
    border-radius:var(--radius);
    padding:32px;
  }
  .contact-line{
    display:flex;
    align-items:center;
    gap:14px;
    padding:14px 0;
    border-bottom:1px solid var(--line);
  }
  .contact-line:last-child{border-bottom:none;}
  .contact-line .ic{
    width:40px;height:40px;
    border-radius:10px;
    background:var(--surface-2);
    display:flex;align-items:center;justify-content:center;
    flex-shrink:0;
  }
  .contact-line .ic svg{width:19px;height:19px;stroke:var(--accent);}
  .contact-line a{font-weight:600;font-size:.95rem;}
  .contact-line span.label{display:block;font-size:.7rem;text-transform:uppercase;letter-spacing:.1em;color:var(--text-muted);margin-bottom:2px;}
 
  form.enquiry{
    background:var(--surface);
    border:1px solid var(--line);
    border-radius:var(--radius);
    padding:32px;
    display:flex;
    flex-direction:column;
    gap:16px;
  }
  form.enquiry .field{display:flex;flex-direction:column;gap:6px;}
  form.enquiry label{font-size:.76rem;text-transform:uppercase;letter-spacing:.08em;color:var(--text-muted);}
  form.enquiry input, form.enquiry textarea{
    background:var(--bg-alt);
    border:1px solid var(--line);
    border-radius:var(--radius-sm);
    padding:13px 14px;
    color:var(--text);
    font-family:'Inter',sans-serif;
    font-size:.92rem;
    transition:border-color .25s ease;
  }
  form.enquiry input:focus, form.enquiry textarea:focus{outline:none;border-color:var(--accent);}
  form.enquiry textarea{resize:vertical;min-height:100px;}
  .enquiry-actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:6px;}
  .enquiry-actions .btn{padding:13px 22px;font-size:.88rem;}
  .form-note{font-size:.78rem;color:var(--text-muted);}
 
  /* ---------- FOOTER ---------- */
  footer{
    background:var(--bg-alt);
    border-top:1px solid var(--line);
    padding:56px 0 26px;
  }
  .footer-grid{
    display:grid;
    grid-template-columns:1.4fr 1fr 1fr;
    gap:40px;
    margin-bottom:40px;
  }
  .footer-brand p{color:var(--text-muted);font-size:.88rem;margin-top:14px;max-width:280px;}
  footer h5{font-size:.8rem;letter-spacing:.1em;text-transform:uppercase;color:var(--text-muted);margin-bottom:16px;}
  footer ul li{margin-bottom:10px;}
  footer ul li a{font-size:.9rem;color:#c9d2da;transition:color .2s ease;}
  footer ul li a:hover{color:var(--accent);}
  .footer-bottom{
    border-top:1px solid var(--line);
    padding-top:22px;
    display:flex;
    justify-content:space-between;
    flex-wrap:wrap;
    gap:12px;
    font-size:.8rem;
    color:var(--text-muted);
  }
 
  /* ---------- WHATSAPP FLOATING BUTTON ---------- */
  .wa-float{
    position:fixed;
    bottom:24px;right:24px;
    z-index:1200;
    width:60px;height:60px;
    border-radius:50%;
    background:var(--success);
    display:flex;align-items:center;justify-content:center;
    box-shadow:0 10px 30px -6px rgba(47,191,113,.6);
    animation:pulseWa 2.4s ease-in-out infinite;
  }
  .wa-float svg{width:30px;height:30px;fill:#0b0f14;}
  @keyframes pulseWa{
    0%,100%{box-shadow:0 10px 30px -6px rgba(47,191,113,.6);}
    50%{box-shadow:0 10px 40px -2px rgba(47,191,113,.9);}
  }
 
  /* ---------- RESPONSIVE ---------- */
  @media (max-width:900px){
    .about-grid, .contact-grid{grid-template-columns:1fr;}
    .footer-grid{grid-template-columns:1fr 1fr;}
  }
  @media (max-width:760px){
    nav.links{display:none;}
    .nav-toggle{display:block;}
    .nav-cta span{display:none;}
    .hero-content{padding-top:130px;}
    .hero-stats{flex-wrap:wrap;}
    .hero-stats .stat{flex:1 1 50%;border-bottom:1px solid rgba(255,255,255,.12);}
    section{padding:76px 0;}
    .why-grid{grid-template-columns:1fr;}
    .footer-grid{grid-template-columns:1fr;}
  }
 
  @media (prefers-reduced-motion: reduce){
    *{animation-duration:.001ms !important;transition-duration:.001ms !important;}
  }
</style>
</head>
<body>
 
<!-- ================= NAVBAR ================= -->
<header class="navbar">
  <div class="nav-inner">
    <a href="#home" class="brand">
      <div class="brand-mark">UC</div>
      <div class="brand-text">
        <span class="name">Uday Car Shopkeeper</span>
        <span class="role">Genuine Auto Parts &amp; Accessories</span>
      </div>
    </a>
    <nav class="links">
      <a href="#home">Home</a>
      <a href="#products">Products</a>
      <a href="#about">Why Us</a>
      <a href="#reviews">Reviews</a>
      <a href="#contact">Contact</a>
    </nav>
    <a class="nav-cta" id="navWaBtn" target="_blank" rel="noopener">
      <svg viewBox="0 0 32 32" fill="#2fbf71"><path d="M16 0C7.16 0 0 7.16 0 16c0 2.82.74 5.47 2.03 7.76L0 32l8.46-2.02A15.9 15.9 0 0 0 16 32c8.84 0 16-7.16 16-16S24.84 0 16 0zm0 29.09c-2.46 0-4.76-.68-6.73-1.86l-.48-.28-5.02 1.2 1.23-4.9-.31-.5A13.02 13.02 0 0 1 2.91 16C2.91 8.78 8.78 2.91 16 2.91S29.09 8.78 29.09 16 23.22 29.09 16 29.09z"/></svg>
      <span>WhatsApp Us</span>
    </a>
    <button class="nav-toggle" id="navToggle" aria-label="Toggle menu"><span></span><span></span><span></span></button>
  </div>
</header>
 
<!-- ================= HERO ================= -->
<section class="hero" id="home">
  <div class="hero-bg"></div>
  <div class="hero-scrim"></div>
  <div class="hero-content">
    <div class="eyebrow">Ahmedabad · Trusted Since Day One</div>
    <h1>Genuine Car Parts, <span>Delivered On Your Terms.</span></h1>
    <p class="hero-tagline">Fresh stock, fair prices, and a shopkeeper who picks up the phone. Order any part on WhatsApp — no queues, no back office delays.</p>
    <div class="hero-actions">
      <button class="btn btn-primary" id="shopNowBtn">Shop Now</button>
      <a class="btn btn-ghost" id="heroWaBtn" target="_blank" rel="noopener">Chat on WhatsApp</a>
    </div>
  </div>
  <div class="hero-stats">
    <div class="stat"><b>1200+</b><span>Parts In Stock</span></div>
    <div class="stat"><b>4.9★</b><span>Customer Rating</span></div>
    <div class="stat"><b>&lt;2 Hrs</b><span>WhatsApp Response</span></div>
    <div class="stat"><b>100%</b><span>Genuine Guarantee</span></div>
  </div>
</section>
<div class="section-cut"></div>
 
<!-- ================= PRODUCTS ================= -->
<section id="products">
  <div class="container">
    <div class="section-head reveal">
      <div class="eyebrow">Catalog</div>
      <h2>Pick a Part, Order in Seconds</h2>
      <p>Every card sends your order straight to WhatsApp with the product and price already filled in — just hit send.</p>
    </div>
 
    <div class="product-grid" id="productGrid"></div>
  </div>
</section>
 
<!-- ================= ABOUT / WHY CHOOSE US ================= -->
<section id="about">
  <div class="container about-grid">
    <div class="about-copy reveal">
      <div class="eyebrow">About The Shop</div>
      <h2 style="font-size:clamp(1.9rem,3.4vw,2.6rem);margin-bottom:20px;">Run By Uday. Trusted By The Neighbourhood.</h2>
      <p>Uday Car Shopkeeper started as a small counter stocking genuine spares for the local garages nearby — today it's the first call people make before they touch their car.</p>
      <p>No middlemen, no guesswork on fitment, and no waiting on hold. Message the part you need, get a straight price, and pick it up or have it delivered.</p>
      <a class="btn btn-primary" id="aboutWaBtn" target="_blank" rel="noopener" style="margin-top:10px;">Talk to Uday</a>
    </div>
 
    <div class="why-grid reveal">
      <div class="why-card">
        <div class="icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg></div>
        <h4>Genuine Parts Only</h4>
        <p>Every item is sourced and checked before it reaches the shelf.</p>
      </div>
      <div class="why-card">
        <div class="icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M13 2 3 14h7l-1 8 11-14h-7l1-6z"/></svg></div>
        <h4>Fast Turnaround</h4>
        <p>Most orders confirmed and packed within the hour.</p>
      </div>
      <div class="why-card">
        <div class="icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 3"/></svg></div>
        <h4>Real-Time Replies</h4>
        <p>Ask about fitment or stock and get an honest answer, fast.</p>
      </div>
      <div class="why-card">
        <div class="icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 21s-7-4.35-9.5-8.5C.8 8.9 2.6 5 6.5 5c2 0 3.5 1.2 4.5 2.6C12 6.2 13.5 5 15.5 5 19.4 5 21.2 8.9 21.5 12.5 19 16.65 12 21 12 21z"/></svg></div>
        <h4>1000+ Happy Customers</h4>
        <p>Word of mouth is still our biggest source of new orders.</p>
      </div>
    </div>
  </div>
</section>
 
<!-- ================= REVIEWS ================= -->
<section id="reviews">
  <div class="container">
    <div class="section-head reveal">
      <div class="eyebrow">Customer Reviews</div>
      <h2>What People Say After Ordering</h2>
    </div>
    <div class="review-grid" id="reviewGrid">
      <div class="review-card reveal">
        <div class="stars">★★★★★</div>
        <p class="quote">Ordered a headlight kit on WhatsApp at night, picked it up the next morning. Straightforward and no hassle.</p>
        <div class="reviewer">
          <div class="reviewer-avatar">R</div>
          <div class="who"><b>Ritesh Patel</b><span>Ahmedabad</span></div>
        </div>
      </div>
      <div class="review-card reveal">
        <div class="stars">★★★★★</div>
        <p class="quote">Uday bhai checks the part fits your car model before you even pay. That kind of honesty is rare now.</p>
        <div class="reviewer">
          <div class="reviewer-avatar">M</div>
          <div class="who"><b>Meera Shah</b><span>Naranpura</span></div>
        </div>
      </div>
      <div class="review-card reveal">
        <div class="stars">★★★★★</div>
        <p class="quote">Prices are clearly marked and matched exactly what I paid — no surprise add-ons at the counter.</p>
        <div class="reviewer">
          <div class="reviewer-avatar">K</div>
          <div class="who"><b>Kunal Trivedi</b><span>Bopal</span></div>
        </div>
      </div>
    </div>
  </div>
</section>
 
<!-- ================= CONTACT ================= -->
<section id="contact">
  <div class="container contact-grid">
    <div class="reveal">
      <div class="eyebrow">Get In Touch</div>
      <h2 style="font-size:clamp(1.9rem,3.4vw,2.6rem);margin-bottom:24px;">Order, Ask, Or Just Say Hello</h2>
      <div class="contact-info-card">
        <div class="contact-line">
          <div class="ic"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.13.96.36 1.9.68 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.9.32 1.85.55 2.81.68A2 2 0 0 1 22 16.92z"/></svg></div>
          <div><span class="label">Call / WhatsApp</span><a id="phoneLink" href="tel:+919106377300">+91 91063 77300</a></div>
        </div>
        <div class="contact-line">
          <div class="ic"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16v16H4z" opacity="0"/><path d="M22 6 12 13 2 6"/><path d="M2 6h20v12H2z"/></svg></div>
          <div><span class="label">Email</span><a href="mailto:udaysinh96591.mb@gmail.com">udaysinh96591.mb@gmail.com</a></div>
        </div>
        <div class="contact-line">
          <div class="ic"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 12-9 12s-9-5-9-12a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg></div>
          <div><span class="label">Shop Hours</span><a href="#">Mon – Sat, 9:30 AM – 8:30 PM</a></div>
        </div>
      </div>
    </div>
 
    <form class="enquiry reveal" id="enquiryForm">
      <div class="eyebrow" style="margin-bottom:2px;">Send An Enquiry</div>
      <div class="field">
        <label for="fName">Your Name</label>
        <input type="text" id="fName" placeholder="e.g. Ritesh Patel" required>
      </div>
      <div class="field">
        <label for="fPhone">Phone Number</label>
        <input type="tel" id="fPhone" placeholder="e.g. 98765 43210" required>
      </div>
      <div class="field">
        <label for="fEmail">Your Email</label>
        <input type="email" id="fEmail" placeholder="e.g. you@gmail.com" required>
      </div>
      <div class="field">
        <label for="fAddress">Delivery Address</label>
        <textarea id="fAddress" placeholder="House no., street, area, city, pincode" required style="min-height:70px;"></textarea>
      </div>
      <div class="field">
        <label for="fMsg">What do you need?</label>
        <textarea id="fMsg" placeholder="Tell us the part, model, or question..." required></textarea>
      </div>
      <div class="enquiry-actions">
        <button type="submit" class="btn btn-primary">Send via Gmail</button>
        <a class="btn btn-ghost" id="formWaBtn" target="_blank" rel="noopener">Send on WhatsApp Instead</a>
      </div>
      <p class="form-note">This form opens your email or WhatsApp app directly — nothing is stored on a server.</p>
    </form>
  </div>
</section>
 
<!-- ================= FOOTER ================= -->
<footer>
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <div class="brand">
          <div class="brand-mark">UC</div>
          <div class="brand-text">
            <span class="name">Uday Car Shopkeeper</span>
            <span class="role">Genuine Auto Parts &amp; Accessories</span>
          </div>
        </div>
        <p>Fresh finds, fair prices, and a shopkeeper who answers on WhatsApp — that's the whole promise.</p>
      </div>
      <div>
        <h5>Explore</h5>
        <ul>
          <li><a href="#home">Home</a></li>
          <li><a href="#products">Products</a></li>
          <li><a href="#about">Why Us</a></li>
          <li><a href="#reviews">Reviews</a></li>
        </ul>
      </div>
      <div>
        <h5>Contact</h5>
        <ul>
          <li><a href="tel:+919106377300">+91 91063 77300</a></li>
          <li><a href="mailto:udaysinh96591.mb@gmail.com">udaysinh96591.mb@gmail.com</a></li>
          <li><a id="footerWaLink" target="_blank" rel="noopener">Chat on WhatsApp</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© <span id="year"></span> Uday Car Shopkeeper. All rights reserved.</span>
      <span>Built with care, one order at a time.</span>
    </div>
  </div>
</footer>
 
<!-- ================= FLOATING WHATSAPP BUTTON ================= -->
<a class="wa-float" id="floatWaBtn" target="_blank" rel="noopener" aria-label="Chat on WhatsApp">
  <svg viewBox="0 0 32 32"><path d="M16 0C7.16 0 0 7.16 0 16c0 2.82.74 5.47 2.03 7.76L0 32l8.46-2.02A15.9 15.9 0 0 0 16 32c8.84 0 16-7.16 16-16S24.84 0 16 0zm0 29.09c-2.46 0-4.76-.68-6.73-1.86l-.48-.28-5.02 1.2 1.23-4.9-.31-.5A13.02 13.02 0 0 1 2.91 16C2.91 8.78 8.78 2.91 16 2.91S29.09 8.78 29.09 16 23.22 29.09 16 29.09zm7.13-9.44c-.39-.2-2.31-1.14-2.67-1.27-.36-.13-.62-.2-.88.2-.26.39-1 1.27-1.23 1.53-.23.26-.45.29-.84.1-.39-.2-1.63-.6-3.11-1.92-1.15-1.02-1.93-2.29-2.15-2.68-.23-.39-.02-.6.17-.79.17-.17.39-.45.58-.68.19-.23.26-.39.39-.65.13-.26.06-.49-.03-.68-.1-.2-.88-2.12-1.2-2.9-.32-.76-.65-.66-.88-.67-.23-.01-.49-.01-.75-.01-.26 0-.68.1-1.04.49-.36.39-1.36 1.33-1.36 3.25s1.39 3.77 1.58 4.03c.19.26 2.74 4.18 6.63 5.86.93.4 1.65.64 2.22.82.93.3 1.78.25 2.45.15.75-.11 2.31-.94 2.63-1.85.33-.91.33-1.69.23-1.85-.1-.16-.36-.26-.75-.46z"/></svg>
</a>
 
<script>
  // ---------- CONFIG ----------
  const PHONE = "919106377300"; // international format, no + or spaces
  const EMAIL = "udaysinh96591.mb@gmail.com";
  const SHOP_NAME = "Uday Car Shopkeeper";
 
  function waLink(message){
    return `https://wa.me/${PHONE}?text=${encodeURIComponent(message)}`;
  }
 
  const defaultMsg = `Hi ${SHOP_NAME}, I'd like to know more about your products.`;
  document.querySelectorAll('#navWaBtn, #heroWaBtn, #aboutWaBtn, #floatWaBtn, #footerWaLink').forEach(el=>{
    if(el) el.href = waLink(defaultMsg);
  });
 
  // ---------- PRODUCT DATA ----------
  const products = [
    {
      name: "Premium Fabric Seat Cover Set",
      price: 2499,
      tag: "Interior",
      desc: "Water-resistant 5-seat cover set, custom-fit for most hatchbacks & sedans.",
      img: "https://placehold.co/500x400/161f29/ff6a1a?text=Seat+Cover"
    },
    {
      name: "LED Headlight Upgrade Kit",
      price: 3999,
      tag: "Lighting",
      desc: "Plug-and-play 6000K LED kit — brighter beam, lower power draw.",
      img: "https://placehold.co/500x400/161f29/26c6ff?text=LED+Headlight"
    },
    {
      name: "Car Perfume Diffuser",
      price: 499,
      tag: "Accessory",
      desc: "Refillable dashboard diffuser, long-lasting fragrance, 3 scent options.",
      img: "https://placehold.co/500x400/161f29/ff6a1a?text=Perfume"
    },
    {
      name: "Alloy Wheel Cover Set (4 pcs)",
      price: 1799,
      tag: "Exterior",
      desc: "Scratch-resistant ABS covers that snap onto most 14–15 inch rims.",
      img: "https://placehold.co/500x400/161f29/26c6ff?text=Wheel+Cover"
    },
    {
      name: "Dash Cam Pro 1080p",
      price: 4499,
      tag: "Electronics",
      desc: "Loop recording, night vision and impact detection in one compact unit.",
      img: "https://placehold.co/500x400/161f29/ff6a1a?text=Dash+Cam"
    },
    {
      name: "Microfiber Car Body Cover",
      price: 1299,
      tag: "Protection",
      desc: "Dustproof, UV-resistant cover with elastic hem for a snug fit.",
      img: "https://placehold.co/500x400/161f29/26c6ff?text=Car+Cover"
    }
  ];
 
  const grid = document.getElementById('productGrid');
  grid.innerHTML = products.map(p => `
    <div class="card reveal">
      <div class="card-media">
        <span class="card-tag">${p.tag}</span>
        <img src="${p.img}" alt="${p.name}" loading="lazy">
      </div>
      <div class="card-body">
        <h3>${p.name}</h3>
        <p>${p.desc}</p>
        <div class="price-row">
          <span class="price">₹${p.price.toLocaleString('en-IN')}<small>MRP</small></span>
        </div>
        <a class="order-btn" target="_blank" rel="noopener" href="${waLink(`Hi ${SHOP_NAME}, I'd like to order:\n\n${p.name} — ₹${p.price.toLocaleString('en-IN')}\n\nPlease confirm availability.`)}">
          <svg viewBox="0 0 32 32"><path d="M16 0C7.16 0 0 7.16 0 16c0 2.82.74 5.47 2.03 7.76L0 32l8.46-2.02A15.9 15.9 0 0 0 16 32c8.84 0 16-7.16 16-16S24.84 0 16 0zm0 29.09c-2.46 0-4.76-.68-6.73-1.86l-.48-.28-5.02 1.2 1.23-4.9-.31-.5A13.02 13.02 0 0 1 2.91 16C2.91 8.78 8.78 2.91 16 2.91S29.09 8.78 29.09 16 23.22 29.09 16 29.09z"/></svg>
          Order on WhatsApp
        </a>
      </div>
    </div>
  `).join('');
 
  // ---------- SHOP NOW SCROLL ----------
  document.getElementById('shopNowBtn').addEventListener('click', ()=>{
    document.getElementById('products').scrollIntoView({behavior:'smooth'});
  });
 
  // ---------- MOBILE NAV ----------
  const toggle = document.getElementById('navToggle');
  const navLinks = document.querySelector('nav.links');
  toggle.addEventListener('click', ()=>{
    const open = navLinks.style.display === 'flex';
    navLinks.style.display = open ? 'none' : 'flex';
    navLinks.style.cssText += open ? '' : 'position:absolute;top:100%;left:0;right:0;flex-direction:column;background:#0b0f14;padding:20px 24px;border-bottom:1px solid #26333f;gap:18px;';
  });
  navLinks.querySelectorAll('a').forEach(a=>a.addEventListener('click', ()=>{
    if(window.innerWidth <= 760){ navLinks.style.display='none'; }
  }));
 
  // ---------- SCROLL REVEAL ----------
  const io = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{
      if(e.isIntersecting){ e.target.classList.add('is-visible'); io.unobserve(e.target); }
    });
  }, {threshold:.15});
  document.querySelectorAll('.reveal').forEach(el=>io.observe(el));
 
  // ---------- ENQUIRY FORM ----------
  const form = document.getElementById('enquiryForm');
  document.getElementById('formWaBtn').addEventListener('click', (e)=>{
    e.preventDefault();
    const name = document.getElementById('fName').value || 'there';
    const phone = document.getElementById('fPhone').value || '';
    const email = document.getElementById('fEmail').value || '';
    const address = document.getElementById('fAddress').value || '';
    const msg = document.getElementById('fMsg').value || 'I have a question about your products.';
    const text = `Hi ${SHOP_NAME}, I'm ${name} (${phone}).\nEmail: ${email}\nDelivery Address: ${address}\n\n${msg}`;
    window.open(waLink(text), '_blank');
  });
  form.addEventListener('submit', (e)=>{
    e.preventDefault();
    const name = document.getElementById('fName').value;
    const phone = document.getElementById('fPhone').value;
    const custEmail = document.getElementById('fEmail').value;
    const address = document.getElementById('fAddress').value;
    const msg = document.getElementById('fMsg').value;
    const subject = encodeURIComponent(`Enquiry from ${name} — ${SHOP_NAME} Website`);
    const body = encodeURIComponent(`Name: ${name}\nPhone: ${phone}\nEmail: ${custEmail}\nDelivery Address: ${address}\n\nMessage:\n${msg}`);
    // Opens Gmail's web compose window directly (works for anyone with a Google account signed in).
    const gmailUrl = `https://mail.google.com/mail/?view=cm&fs=1&to=${EMAIL}&su=${subject}&body=${body}`;
    const win = window.open(gmailUrl, '_blank');
    // Fallback to the default mail app if the popup was blocked or Gmail didn't open.
    if(!win){
      window.location.href = `mailto:${EMAIL}?subject=${subject}&body=${body}`;
    }
  });
 
  // ---------- NAVBAR SCROLL STATE ----------
  const navbar = document.querySelector('header.navbar');
  window.addEventListener('scroll', ()=>{
    navbar.style.background = window.scrollY > 40 ? 'rgba(11,15,20,.92)' : 'rgba(11,15,20,.75)';
  });
 
  // ---------- FOOTER YEAR ----------
  document.getElementById('year').textContent = new Date().getFullYear();
</script>
</body>
</html>
 # kar-key
