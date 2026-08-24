<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JC Football Academy — Tecnificación de Fútbol Sala</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Anton&family=Manrope:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg-0:#080d17;
    --bg-1:#0b1220;
    --bg-2:#121a2e;
    --bg-3:#182444;
    --line:rgba(245,243,236,0.12);
    --line-strong:rgba(245,243,236,0.22);
    --chalk:#f5f3ec;
    --chalk-dim:#b9beC9;
    --gray:#8a93a6;
    --orange:#ff6b1a;
    --orange-deep:#e5540a;
    --lime:#c6ff3d;
    --radius:2px;
  }

  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--bg-1);
    color:var(--chalk);
    font-family:'Manrope',sans-serif;
    font-size:16px;
    line-height:1.55;
    -webkit-font-smoothing:antialiased;
  }
  img{max-width:100%;display:block;}
  a{color:inherit;text-decoration:none;}
  ul{list-style:none;margin:0;padding:0;}
  button{font-family:inherit;cursor:pointer;}
  h1,h2,h3,h4{margin:0;font-family:'Anton',sans-serif;font-weight:400;letter-spacing:0.01em;text-transform:uppercase;}
  .eyebrow{
    font-family:'JetBrains Mono',monospace;
    font-size:12.5px;
    letter-spacing:0.16em;
    text-transform:uppercase;
    color:var(--orange);
    display:flex;
    align-items:center;
    gap:10px;
  }
  .eyebrow::before{
    content:"";
    width:22px;height:2px;
    background:var(--orange);
    display:inline-block;
  }
  .wrap{max-width:1180px;margin:0 auto;padding:0 28px;}
  .visually-hidden{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0,0,0,0);}

  :focus-visible{outline:2px solid var(--lime);outline-offset:3px;}

  @media (prefers-reduced-motion: reduce){
    *{animation-duration:0.001ms !important; animation-iteration-count:1 !important; transition-duration:0.001ms !important; scroll-behavior:auto !important;}
  }

  /* ---------- NAV ---------- */
  header.site{
    position:sticky;top:0;z-index:100;
    background:rgba(8,13,23,0.86);
    backdrop-filter:blur(10px);
    border-bottom:1px solid var(--line);
  }
  .nav{
    display:flex;align-items:center;justify-content:space-between;
    padding:16px 28px;max-width:1180px;margin:0 auto;
  }
  .logo{
    display:flex;align-items:center;gap:10px;
    font-family:'Anton',sans-serif;
    font-size:20px;letter-spacing:0.02em;
  }
  .logo .badge{
    width:34px;height:34px;border-radius:50%;
    background:conic-gradient(from 220deg, var(--orange), var(--orange-deep) 60%, var(--orange) 100%);
    display:flex;align-items:center;justify-content:center;
    font-family:'Anton',sans-serif;color:var(--bg-0);font-size:15px;
    flex-shrink:0;
  }
  .logo span.jc{color:var(--orange);}
  nav.links{display:flex;gap:30px;}
  nav.links a{
    font-family:'JetBrains Mono',monospace;
    font-size:12.5px;letter-spacing:0.1em;text-transform:uppercase;
    color:var(--chalk-dim);
    position:relative;
    padding:4px 0;
    transition:color .2s ease;
  }
  nav.links a::after{
    content:"";position:absolute;left:0;bottom:-2px;width:0;height:2px;background:var(--orange);
    transition:width .25s ease;
  }
  nav.links a:hover{color:var(--chalk);}
  nav.links a:hover::after{width:100%;}
  .nav-right{display:flex;align-items:center;gap:18px;}
  .cart-btn{
    display:flex;align-items:center;gap:8px;
    background:transparent;border:1px solid var(--line-strong);
    color:var(--chalk);padding:9px 14px;border-radius:999px;
    font-family:'JetBrains Mono',monospace;font-size:12.5px;letter-spacing:0.06em;
    transition:border-color .2s ease, background .2s ease;
  }
  .cart-btn:hover{border-color:var(--orange);background:rgba(255,107,26,0.08);}
  .cart-count{
    background:var(--orange);color:var(--bg-0);
    min-width:18px;height:18px;border-radius:50%;
    font-size:11px;display:flex;align-items:center;justify-content:center;font-weight:700;
  }
  .btn-menu{display:none;background:none;border:1px solid var(--line-strong);color:var(--chalk);padding:8px 10px;border-radius:6px;}

  /* ---------- HERO ---------- */
  .hero{
    position:relative;overflow:hidden;
    padding:96px 0 90px;
    background:
      radial-gradient(ellipse 900px 500px at 78% -10%, rgba(255,107,26,0.16), transparent 60%),
      radial-gradient(ellipse 700px 500px at 5% 110%, rgba(198,255,61,0.08), transparent 60%),
      var(--bg-1);
  }
  .court-lines{
    position:absolute;inset:0;z-index:0;opacity:0.55;
    pointer-events:none;
  }
  .hero .wrap{position:relative;z-index:2;}
  .hero-grid{
    display:grid;grid-template-columns:1.1fr 0.9fr;gap:50px;align-items:center;
  }
  .hero h1{
    font-size:clamp(44px,6.4vw,84px);
    line-height:0.96;
    color:var(--chalk);
  }
  .hero h1 .accent{color:var(--orange);}
  .hero-sub{
    margin-top:22px;max-width:480px;
    font-size:17px;color:var(--chalk-dim);
  }
  .hero-cta{display:flex;gap:16px;margin-top:34px;flex-wrap:wrap;}
  .btn-primary, .btn-secondary{
    font-family:'JetBrains Mono',monospace;
    font-size:13px;letter-spacing:0.08em;text-transform:uppercase;
    padding:15px 26px;border-radius:2px;
    display:inline-flex;align-items:center;gap:10px;
    transition:transform .18s ease, background .18s ease, box-shadow .18s ease;
    border:1px solid transparent;
  }
  .btn-primary{
    background:var(--orange);color:var(--bg-0);font-weight:700;
    box-shadow:0 0 0 0 rgba(255,107,26,0.5);
  }
  .btn-primary:hover{transform:translateY(-2px);box-shadow:0 10px 24px -8px rgba(255,107,26,0.55);}
  .btn-secondary{
    border-color:var(--line-strong);color:var(--chalk);
  }
  .btn-secondary:hover{border-color:var(--chalk);transform:translateY(-2px);}

  .hero-stats{
    display:flex;gap:34px;margin-top:48px;flex-wrap:wrap;
  }
  .stat b{
    display:block;font-family:'Anton',sans-serif;font-size:34px;color:var(--chalk);
  }
  .stat span{
    font-family:'JetBrains Mono',monospace;font-size:11.5px;color:var(--gray);letter-spacing:0.08em;text-transform:uppercase;
  }

  /* hero visual: scoreboard / drill card */
  .hero-panel{
    position:relative;
    background:linear-gradient(160deg,var(--bg-2),var(--bg-3));
    border:1px solid var(--line-strong);
    border-radius:6px;
    padding:26px;
    overflow:hidden;
  }
  .hero-panel::before{
    content:"";position:absolute;top:0;left:0;right:0;height:4px;
    background:linear-gradient(90deg,var(--orange),var(--lime));
  }
  .panel-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;}
  .panel-top .eyebrow::before{display:none;}
  .live-dot{width:8px;height:8px;border-radius:50%;background:var(--lime);display:inline-block;box-shadow:0 0 0 0 rgba(198,255,61,0.6);animation:pulse 1.8s infinite;}
  @keyframes pulse{
    0%{box-shadow:0 0 0 0 rgba(198,255,61,0.55);}
    70%{box-shadow:0 0 0 8px rgba(198,255,61,0);}
    100%{box-shadow:0 0 0 0 rgba(198,255,61,0);}
  }
  .drill-court{
    position:relative;width:100%;aspect-ratio:16/10;
    background:
      repeating-linear-gradient(90deg, rgba(245,243,236,0.03) 0 1px, transparent 1px 40px),
      repeating-linear-gradient(0deg, rgba(245,243,236,0.03) 0 1px, transparent 1px 40px),
      #0e1526;
    border:1px solid var(--line-strong);border-radius:4px;
    overflow:hidden;
  }
  .ball{
    position:absolute;width:16px;height:16px;border-radius:50%;
    background:radial-gradient(circle at 35% 30%, #ffd9b8, var(--orange) 55%, var(--orange-deep));
    top:50%;left:8%;
    animation:dribble 5.5s ease-in-out infinite;
    box-shadow:0 3px 8px rgba(0,0,0,0.45);
  }
  @keyframes dribble{
    0%{left:8%; top:65%;}
    15%{left:22%; top:35%;}
    30%{left:38%; top:70%;}
    45%{left:54%; top:30%;}
    60%{left:70%; top:65%;}
    75%{left:86%; top:35%;}
    90%{left:70%; top:55%;}
    100%{left:8%; top:65%;}
  }
  .cone{position:absolute;width:0;height:0;border-left:6px solid transparent;border-right:6px solid transparent;border-bottom:14px solid var(--orange);opacity:0.75;}
  .panel-legend{display:flex;justify-content:space-between;margin-top:16px;font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--gray);}
  .panel-legend b{color:var(--chalk);}

  /* ---------- SECTION SHELL ---------- */
  section{padding:96px 0;}
  .section-head{display:flex;justify-content:space-between;align-items:flex-end;gap:24px;margin-bottom:48px;flex-wrap:wrap;}
  .section-head h2{font-size:clamp(30px,4vw,46px);color:var(--chalk);}
  .section-head p{color:var(--chalk-dim);max-width:420px;font-size:15px;margin-top:10px;}
  .alt{background:var(--bg-0);border-top:1px solid var(--line);border-bottom:1px solid var(--line);}

  /* ---------- NEWS ---------- */
  .news-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:22px;}
  .news-grid article{grid-column:span 1;}
  .news-grid article.feature{grid-column:span 2;grid-row:span 2;}
  .news-card{
    background:var(--bg-2);border:1px solid var(--line);border-radius:4px;
    overflow:hidden;height:100%;display:flex;flex-direction:column;
    transition:border-color .2s ease, transform .2s ease;
  }
  .news-card:hover{border-color:var(--orange);transform:translateY(-3px);}
  .news-thumb{
    aspect-ratio:16/9;position:relative;overflow:hidden;
    display:flex;align-items:center;justify-content:center;
  }
  .feature .news-thumb{aspect-ratio:16/11;}
  .news-thumb svg{width:100%;height:100%;}
  .news-body{padding:20px;display:flex;flex-direction:column;gap:10px;flex:1;}
  .news-date{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--orange);letter-spacing:0.08em;text-transform:uppercase;}
  .news-card h3{font-size:19px;line-height:1.15;text-transform:none;font-family:'Manrope',sans-serif;font-weight:800;color:var(--chalk);}
  .feature h3{font-size:26px;}
  .news-card p{color:var(--chalk-dim);font-size:14px;flex:1;}
  .news-tag{
    align-self:flex-start;font-family:'JetBrains Mono',monospace;font-size:10.5px;
    text-transform:uppercase;letter-spacing:0.08em;color:var(--lime);
    border:1px solid rgba(198,255,61,0.35);padding:3px 8px;border-radius:999px;
  }
  .read-more{font-family:'JetBrains Mono',monospace;font-size:12px;color:var(--chalk);letter-spacing:0.04em;display:inline-flex;align-items:center;gap:6px;margin-top:6px;}
  .read-more svg{width:14px;height:14px;transition:transform .2s ease;}
  .news-card:hover .read-more svg{transform:translateX(4px);}

  /* ---------- METODOLOGÍA ---------- */
  .pillars{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:var(--line);border:1px solid var(--line);}
  .pillar{background:var(--bg-1);padding:34px 26px;}
  .pillar .num{font-family:'JetBrains Mono',monospace;color:var(--gray);font-size:12px;}
  .pillar h3{font-family:'Manrope',sans-serif;text-transform:none;font-weight:800;font-size:19px;color:var(--chalk);margin:14px 0 10px;}
  .pillar p{color:var(--chalk-dim);font-size:14px;}
  .pillar .icon{width:34px;height:34px;color:var(--orange);margin-bottom:6px;}

  .levels{margin-top:64px;display:grid;grid-template-columns:repeat(3,1fr);gap:20px;}
  .level-card{
    border:1px solid var(--line-strong);border-radius:4px;padding:28px;
    background:linear-gradient(160deg, var(--bg-2), transparent);
    position:relative;
  }
  .level-card h4{font-family:'Manrope',sans-serif;text-transform:none;font-weight:800;font-size:18px;color:var(--chalk);}
  .level-card .age{font-family:'JetBrains Mono',monospace;font-size:11.5px;color:var(--orange);letter-spacing:0.05em;margin-top:4px;display:block;}
  .level-card p{color:var(--chalk-dim);font-size:14px;margin-top:12px;}

  /* ---------- GALERÍA ---------- */
  .gallery{
    display:grid;grid-template-columns:repeat(4,1fr);grid-auto-rows:130px;gap:10px;
  }
  .gallery figure{
    margin:0;position:relative;overflow:hidden;border-radius:4px;
    grid-column:span 1;grid-row:span 1;
  }
  .gallery figure:nth-child(1){grid-column:span 2;grid-row:span 2;}
  .gallery figure:nth-child(4){grid-row:span 2;}
  .gallery figure:nth-child(7){grid-column:span 2;}
  .gallery figure svg{width:100%;height:100%;display:block;transition:transform .35s ease;}
  .gallery figure:hover svg{transform:scale(1.06);}
  .gallery figcaption{
    position:absolute;left:0;right:0;bottom:0;padding:12px 14px;
    background:linear-gradient(0deg, rgba(8,13,23,0.85), transparent);
    font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:0.04em;color:var(--chalk);
    opacity:0;transform:translateY(6px);transition:all .25s ease;
  }
  .gallery figure:hover figcaption{opacity:1;transform:translateY(0);}

  /* ---------- TIENDA ---------- */
  .product-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px;}
  .product-card{
    background:var(--bg-2);border:1px solid var(--line);border-radius:4px;
    overflow:hidden;display:flex;flex-direction:column;
    transition:border-color .2s ease, transform .2s ease;
  }
  .product-card:hover{border-color:var(--orange);transform:translateY(-3px);}
  .product-img{
    aspect-ratio:1/1;background:var(--bg-3);display:flex;align-items:center;justify-content:center;
    padding:30px;position:relative;
  }
  .product-img svg{width:100%;height:100%;}
  .stock-badge{
    position:absolute;top:12px;left:12px;
    font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:0.06em;text-transform:uppercase;
    background:var(--lime);color:var(--bg-0);padding:3px 8px;border-radius:999px;font-weight:700;
  }
  .product-body{padding:18px 20px 22px;display:flex;flex-direction:column;gap:6px;flex:1;}
  .product-cat{font-family:'JetBrains Mono',monospace;font-size:10.5px;color:var(--gray);text-transform:uppercase;letter-spacing:0.08em;}
  .product-body h3{font-family:'Manrope',sans-serif;text-transform:none;font-weight:800;font-size:17px;color:var(--chalk);}
  .product-foot{display:flex;justify-content:space-between;align-items:center;margin-top:12px;}
  .price{font-family:'JetBrains Mono',monospace;font-size:18px;font-weight:700;color:var(--chalk);}
  .add-btn{
    background:transparent;border:1px solid var(--orange);color:var(--orange);
    padding:9px 14px;border-radius:2px;font-family:'JetBrains Mono',monospace;font-size:11.5px;
    letter-spacing:0.06em;text-transform:uppercase;transition:all .2s ease;
  }
  .add-btn:hover{background:var(--orange);color:var(--bg-0);}
  .add-btn.added{background:var(--lime);border-color:var(--lime);color:var(--bg-0);}

  .store-note{
    margin-top:36px;padding:16px 20px;border:1px dashed var(--line-strong);border-radius:4px;
    font-family:'JetBrains Mono',monospace;font-size:12px;color:var(--gray);line-height:1.7;
  }

  /* ---------- CONTACTO ---------- */
  .contact-grid{display:grid;grid-template-columns:0.9fr 1.1fr;gap:50px;}
  .contact-info h2{font-size:clamp(30px,4vw,46px);}
  .info-list{margin-top:28px;display:flex;flex-direction:column;gap:22px;}
  .info-item{display:flex;gap:16px;align-items:flex-start;}
  .info-item .ic{
    width:38px;height:38px;border-radius:50%;border:1px solid var(--line-strong);
    display:flex;align-items:center;justify-content:center;flex-shrink:0;color:var(--orange);
  }
  .info-item .ic svg{width:18px;height:18px;}
  .info-item h4{font-family:'Manrope',sans-serif;text-transform:none;font-weight:800;font-size:14.5px;color:var(--chalk);}
  .info-item p{color:var(--chalk-dim);font-size:14px;margin-top:2px;}
  .social-row{display:flex;gap:12px;margin-top:32px;}
  .social-row a{
    width:38px;height:38px;border-radius:50%;border:1px solid var(--line-strong);
    display:flex;align-items:center;justify-content:center;transition:all .2s ease;
  }
  .social-row a svg{width:16px;height:16px;}
  .social-row a:hover{border-color:var(--orange);background:rgba(255,107,26,0.1);color:var(--orange);}

  .schedule-mini{margin-top:32px;border:1px solid var(--line);border-radius:4px;overflow:hidden;}
  .schedule-mini .row{display:flex;justify-content:space-between;padding:10px 16px;font-family:'JetBrains Mono',monospace;font-size:12.5px;}
  .schedule-mini .row:nth-child(odd){background:var(--bg-2);}
  .schedule-mini .row span:first-child{color:var(--chalk-dim);}
  .schedule-mini .row span:last-child{color:var(--chalk);}

  form.contact-form{
    background:var(--bg-2);border:1px solid var(--line-strong);border-radius:6px;padding:34px;
  }
  .form-row{display:grid;grid-template-columns:1fr 1fr;gap:16px;}
  .field{margin-bottom:18px;}
  .field label{
    display:block;font-family:'JetBrains Mono',monospace;font-size:11.5px;letter-spacing:0.06em;
    text-transform:uppercase;color:var(--gray);margin-bottom:8px;
  }
  .field input, .field select, .field textarea{
    width:100%;background:var(--bg-0);border:1px solid var(--line-strong);border-radius:2px;
    padding:12px 14px;color:var(--chalk);font-family:'Manrope',sans-serif;font-size:14.5px;
    transition:border-color .2s ease;
  }
  .field input:focus, .field select:focus, .field textarea:focus{border-color:var(--orange);outline:none;}
  .field textarea{resize:vertical;min-height:110px;}
  .radio-group{display:flex;gap:18px;flex-wrap:wrap;}
  .radio-opt{display:flex;align-items:center;gap:8px;font-size:13.5px;color:var(--chalk-dim);}
  .radio-opt input{width:auto;}
  .submit-row{display:flex;align-items:center;gap:16px;margin-top:6px;}
  .form-msg{font-family:'JetBrains Mono',monospace;font-size:12.5px;color:var(--lime);display:none;align-items:center;gap:8px;}
  .form-msg.show{display:flex;}

  /* ---------- FOOTER ---------- */
  footer{
    background:var(--bg-0);border-top:1px solid var(--line);padding:56px 0 24px;
  }
  .footer-grid{display:grid;grid-template-columns:1.4fr 1fr 1fr 1fr;gap:40px;}
  .footer-grid h4{font-family:'JetBrains Mono',monospace;font-size:12px;letter-spacing:0.08em;text-transform:uppercase;color:var(--chalk-dim);margin-bottom:16px;}
  .footer-grid ul li{margin-bottom:10px;}
  .footer-grid ul a{color:var(--chalk-dim);font-size:14px;transition:color .2s ease;}
  .footer-grid ul a:hover{color:var(--orange);}
  .footer-brand p{color:var(--chalk-dim);font-size:14px;margin-top:14px;max-width:280px;}
  .footer-bottom{
    margin-top:48px;padding-top:22px;border-top:1px solid var(--line);
    display:flex;justify-content:space-between;flex-wrap:wrap;gap:10px;
    font-family:'JetBrains Mono',monospace;font-size:11.5px;color:var(--gray);
  }

  /* ---------- RESPONSIVE ---------- */
  @media (max-width:960px){
    nav.links{display:none;}
    .btn-menu{display:block;}
    .hero-grid{grid-template-columns:1fr;}
    .hero-stats{gap:26px;}
    .news-grid{grid-template-columns:repeat(2,1fr);}
    .news-grid article.feature{grid-column:span 2;grid-row:span 1;}
    .pillars{grid-template-columns:repeat(2,1fr);}
    .levels{grid-template-columns:1fr;}
    .gallery{grid-template-columns:repeat(3,1fr);grid-auto-rows:110px;}
    .gallery figure:nth-child(7){grid-column:span 1;}
    .product-grid{grid-template-columns:repeat(2,1fr);}
    .contact-grid{grid-template-columns:1fr;}
    .footer-grid{grid-template-columns:1fr 1fr;}
  }
  @media (max-width:600px){
    .wrap{padding:0 18px;}
    section{padding:64px 0;}
    .news-grid{grid-template-columns:1fr;}
    .news-grid article.feature{grid-column:span 1;}
    .pillars{grid-template-columns:1fr;}
    .gallery{grid-template-columns:repeat(2,1fr);}
    .gallery figure:nth-child(1){grid-column:span 2;}
    .product-grid{grid-template-columns:1fr;}
    .form-row{grid-template-columns:1fr;}
    .footer-grid{grid-template-columns:1fr;}
    .hero-stats{gap:20px;}
  }
</style>
</head>
<body>

<header class="site">
  <div class="nav">
    <a href="#inicio" class="logo">
      <span class="badge">JC</span>
      <span><span class="jc">JC</span> FOOTBALL<br>ACADEMY</span>
    </a>
    <nav class="links" aria-label="Navegación principal">
      <a href="#noticias">Noticias</a>
      <a href="#metodologia">Metodología</a>
      <a href="#galeria">Galería</a>
      <a href="#tienda">Tienda</a>
      <a href="#contacto">Contacto</a>
    </nav>
    <div class="nav-right">
      <button class="cart-btn" id="cartBtn" aria-label="Carrito de compra">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/><path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"/></svg>
        Carrito <span class="cart-count" id="cartCount">0</span>
      </button>
      <button class="btn-menu" aria-label="Abrir menú">☰</button>
    </div>
  </div>
</header>

<!-- ============ HERO ============ -->
<section class="hero" id="inicio">
  <svg class="court-lines" viewBox="0 0 1180 640" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
    <rect x="40" y="40" width="1100" height="560" fill="none" stroke="#f5f3ec" stroke-opacity="0.08" stroke-width="2"/>
    <line x1="590" y1="40" x2="590" y2="600" stroke="#f5f3ec" stroke-opacity="0.08" stroke-width="2"/>
    <circle cx="590" cy="320" r="70" fill="none" stroke="#f5f3ec" stroke-opacity="0.08" stroke-width="2"/>
    <path d="M40,220 A100,100 0 0 1 40,420" fill="none" stroke="#f5f3ec" stroke-opacity="0.08" stroke-width="2"/>
    <path d="M1140,220 A100,100 0 0 0 1140,420" fill="none" stroke="#f5f3ec" stroke-opacity="0.08" stroke-width="2"/>
  </svg>
  <div class="wrap">
    <div class="hero-grid">
      <div>
        <p class="eyebrow">Escuela de tecnificación · Fútbol sala</p>
        <h1>Cada toque<br>cuenta.<br><span class="accent">Forma tu talento.</span></h1>
        <p class="hero-sub">JC Football Academy es un centro de tecnificación de fútbol sala para niños, niñas y jóvenes de 6 a 18 años. Trabajamos el control, el pase y el 1 contra 1 con la misma exigencia que un club profesional.</p>
        <div class="hero-cta">
          <a href="#contacto" class="btn-primary">Prueba gratuita</a>
          <a href="#metodologia" class="btn-secondary">Ver metodología</a>
        </div>
        <div class="hero-stats">
          <div class="stat"><b>230+</b><span>Jugadores activos</span></div>
          <div class="stat"><b>12</b><span>Años de experiencia</span></div>
          <div class="stat"><b>4</b><span>Niveles técnicos</span></div>
          <div class="stat"><b>9</b><span>Entrenadores titulados</span></div>
        </div>
      </div>
      <div class="hero-panel">
        <div class="panel-top">
          <p class="eyebrow"><span class="live-dot"></span> Sesión en directo</p>
          <span style="font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--gray);">Pista cubierta 1</span>
        </div>
        <div class="drill-court">
          <svg width="0" height="0"></svg>
          <div class="cone" style="left:18%;top:70%;"></div>
          <div class="cone" style="left:36%;top:28%;"></div>
          <div class="cone" style="left:54%;top:62%;"></div>
          <div class="cone" style="left:72%;top:28%;"></div>
          <div class="cone" style="left:86%;top:58%;"></div>
          <div class="ball"></div>
        </div>
        <div class="panel-legend">
          <span>Ejercicio: <b>Conducción y cambio de ritmo</b></span>
          <span>Nivel: <b>Tecnificación</b></span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============ NOTICIAS ============ -->
<section id="noticias">
  <div class="wrap">
    <div class="section-head">
      <div>
        <p class="eyebrow">Actualidad del club</p>
        <h2>Noticias</h2>
      </div>
      <p>Resultados, convocatorias y novedades de la academia, actualizadas cada semana.</p>
    </div>

    <div class="news-grid">
      <article class="feature">
        <div class="news-card">
          <div class="news-thumb">
            <svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg">
              <rect width="400" height="300" fill="#182444"/>
              <rect x="0" y="0" width="400" height="300" fill="url(#g1)"/>
              <defs><linearGradient id="g1" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0" stop-color="#ff6b1a" stop-opacity="0.35"/>
                <stop offset="1" stop-color="#121a2e" stop-opacity="0"/>
              </linearGradient></defs>
              <circle cx="330" cy="60" r="34" fill="#c6ff3d" fill-opacity="0.9"/>
              <text x="330" y="68" text-anchor="middle" font-family="Anton" font-size="26" fill="#0b1220">1º</text>
              <path d="M0,260 Q100,200 200,250 T400,230 V300 H0 Z" fill="#0e1526"/>
            </svg>
          </div>
          <div class="news-body">
            <span class="news-tag">Torneo</span>
            <span class="news-date">18 AGO 2026</span>
            <h3>Nuestro Sub-12 se proclama campeón del Torneo Interclubes de Verano</h3>
            <p>El equipo base de JC Football Academy cierra una temporada perfecta con 14 victorias consecutivas y se lleva el título tras una final resuelta en los penaltis.</p>
            <a href="#" class="read-more">Leer noticia <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M12 5l7 7-7 7"/></svg></a>
          </div>
        </div>
      </article>

      <article>
        <div class="news-card">
          <div class="news-thumb">
            <svg viewBox="0 0 300 220" xmlns="http://www.w3.org/2000/svg">
              <rect width="300" height="220" fill="#121a2e"/>
              <g stroke="#f5f3ec" stroke-opacity="0.15" stroke-width="2">
                <line x1="0" y1="110" x2="300" y2="110"/>
                <circle cx="150" cy="110" r="40" fill="none"/>
              </g>
              <circle cx="150" cy="110" r="10" fill="#ff6b1a"/>
            </svg>
          </div>
          <div class="news-body">
            <span class="news-tag">Matrícula</span>
            <span class="news-date">10 AGO 2026</span>
            <h3>Abierta la matrícula para la temporada 2026/27</h3>
            <p>Plazas limitadas en todos los niveles. Reserva tu prueba de valoración antes del 15 de septiembre.</p>
            <a href="#" class="read-more">Leer noticia <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M12 5l7 7-7 7"/></svg></a>
          </div>
        </div>
      </article>

      <article>
        <div class="news-card">
          <div class="news-thumb">
            <svg viewBox="0 0 300 220" xmlns="http://www.w3.org/2000/svg">
              <rect width="300" height="220" fill="#121a2e"/>
              <path d="M20,180 L80,90 L140,150 L200,60 L280,140" fill="none" stroke="#c6ff3d" stroke-width="3" stroke-opacity="0.8"/>
            </svg>
          </div>
          <div class="news-body">
            <span class="news-tag">Campus</span>
            <span class="news-date">02 AGO 2026</span>
            <h3>Nuevo campus intensivo de tecnificación en septiembre</h3>
            <p>Cinco días de entrenamiento a doble sesión centrados en el control orientado y la definición.</p>
            <a href="#" class="read-more">Leer noticia <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M12 5l7 7-7 7"/></svg></a>
          </div>
        </div>
      </article>

      <article>
        <div class="news-card">
          <div class="news-thumb">
            <svg viewBox="0 0 300 220" xmlns="http://www.w3.org/2000/svg">
              <rect width="300" height="220" fill="#121a2e"/>
              <rect x="20" y="20" width="260" height="180" fill="none" stroke="#f5f3ec" stroke-opacity="0.15" stroke-width="2"/>
              <rect x="20" y="70" width="40" height="80" fill="none" stroke="#f5f3ec" stroke-opacity="0.15" stroke-width="2"/>
              <rect x="240" y="70" width="40" height="80" fill="none" stroke="#f5f3ec" stroke-opacity="0.15" stroke-width="2"/>
              <circle cx="150" cy="110" r="8" fill="#ff6b1a"/>
            </svg>
          </div>
          <div class="news-body">
            <span class="news-tag">Instalaciones</span>
            <span class="news-date">20 JUL 2026</span>
            <h3>JC Football Academy estrena nueva pista cubierta</h3>
            <p>Ampliamos capacidad con una segunda pista homologada para poder abrir dos grupos más de base.</p>
            <a href="#" class="read-more">Leer noticia <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M12 5l7 7-7 7"/></svg></a>
          </div>
        </div>
      </article>
    </div>
  </div>
</section>

<!-- ============ METODOLOGÍA ============ -->
<section id="metodologia" class="alt">
  <div class="wrap">
    <div class="section-head">
      <div>
        <p class="eyebrow">Cómo entrenamos</p>
        <h2>Metodología</h2>
      </div>
      <p>Cuatro pilares técnicos que trabajamos en todas las categorías, adaptados a cada edad y nivel.</p>
    </div>

    <div class="pillars">
      <div class="pillar">
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><path d="M12 3v18M3 12h18"/></svg>
        <span class="num">01 · Base técnica</span>
        <h3>Control y primer toque</h3>
        <p>Recepción orientada, superficies de contacto y control en espacios reducidos propios de la pista.</p>
      </div>
      <div class="pillar">
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M4 12h16M14 6l6 6-6 6"/></svg>
        <span class="num">02 · Juego colectivo</span>
        <h3>Pase y visión de juego</h3>
        <p>Circulación rápida del balón, apoyos y lectura de espacios en superioridades e igualdades numéricas.</p>
      </div>
      <div class="pillar">
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M5 3l14 9-14 9V3z"/></svg>
        <span class="num">03 · Individual</span>
        <h3>1 contra 1 y regate</h3>
        <p>Gestos técnicos, cambios de ritmo y desequilibrio en corto para ganar la calle en espacios pequeños.</p>
      </div>
      <div class="pillar">
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="3"/><path d="M12 3v4M12 17v4M3 12h4M17 12h4"/></svg>
        <span class="num">04 · Finalización</span>
        <h3>Definición y remate</h3>
        <p>Golpeo con precisión, definición ante el portero-jugador y remates en jugadas a balón parado.</p>
      </div>
    </div>

    <div class="levels">
      <div class="level-card">
        <h4>Escuela Base</h4>
        <span class="age">6 – 11 años</span>
        <p>Iniciación al fútbol sala a través del juego: coordinación, primer contacto con el balón y valores de equipo.</p>
      </div>
      <div class="level-card">
        <h4>Tecnificación</h4>
        <span class="age">12 – 16 años</span>
        <p>Trabajo técnico-táctico individualizado, doble sesión semanal y seguimiento de progresión por jugador.</p>
      </div>
      <div class="level-card">
        <h4>Alto Rendimiento</h4>
        <span class="age">16 años en adelante</span>
        <p>Preparación física específica, análisis de vídeo y contacto con equipos federados para dar el salto competitivo.</p>
      </div>
    </div>
  </div>
</section>

<!-- ============ GALERÍA ============ -->
<section id="galeria">
  <div class="wrap">
    <div class="section-head">
      <div>
        <p class="eyebrow">Vida en la academia</p>
        <h2>Galería</h2>
      </div>
      <p>Entrenamientos, campus y partidos capturados temporada tras temporada.</p>
    </div>

    <div class="gallery">
      <figure>
        <svg viewBox="0 0 300 300" preserveAspectRatio="xMidYMid slice"><rect width="300" height="300" fill="#182444"/><circle cx="220" cy="90" r="60" fill="#ff6b1a" fill-opacity="0.25"/><path d="M0,240 Q150,180 300,230 V300 H0 Z" fill="#0e1526"/></svg>
        <figcaption>Entreno técnico · Sub-14</figcaption>
      </figure>
      <figure>
        <svg viewBox="0 0 300 150" preserveAspectRatio="xMidYMid slice"><rect width="300" height="150" fill="#121a2e"/><circle cx="150" cy="75" r="30" fill="none" stroke="#f5f3ec" stroke-opacity="0.2" stroke-width="2"/></svg>
        <figcaption>Rondo de calentamiento</figcaption>
      </figure>
      <figure>
        <svg viewBox="0 0 300 150" preserveAspectRatio="xMidYMid slice"><rect width="300" height="150" fill="#0e1526"/><rect x="40" y="40" width="220" height="70" fill="none" stroke="#c6ff3d" stroke-opacity="0.3" stroke-width="2"/></svg>
        <figcaption>Pista cubierta 2</figcaption>
      </figure>
      <figure>
        <svg viewBox="0 0 300 300" preserveAspectRatio="xMidYMid slice"><rect width="300" height="300" fill="#182444"/><circle cx="90" cy="220" r="70" fill="#ff6b1a" fill-opacity="0.2"/></svg>
        <figcaption>Final Interclubes 2026</figcaption>
      </figure>
      <figure>
        <svg viewBox="0 0 300 150" preserveAspectRatio="xMidYMid slice"><rect width="300" height="150" fill="#121a2e"/><path d="M0,90 L100,50 L200,100 L300,60" fill="none" stroke="#f5f3ec" stroke-opacity="0.25" stroke-width="2"/></svg>
        <figcaption>Trabajo de definición</figcaption>
      </figure>
      <figure>
        <svg viewBox="0 0 300 150" preserveAspectRatio="xMidYMid slice"><rect width="300" height="150" fill="#0e1526"/><circle cx="150" cy="75" r="14" fill="#ff6b1a"/></svg>
        <figcaption>Campus de verano</figcaption>
      </figure>
      <figure>
        <svg viewBox="0 0 300 150" preserveAspectRatio="xMidYMid slice"><rect width="300" height="150" fill="#182444"/><path d="M0,120 Q150,60 300,110" fill="none" stroke="#c6ff3d" stroke-opacity="0.35" stroke-width="2"/></svg>
        <figcaption>Sesión de porteros</figcaption>
      </figure>
      <figure>
        <svg viewBox="0 0 300 150" preserveAspectRatio="xMidYMid slice"><rect width="300" height="150" fill="#121a2e"/><rect x="60" y="30" width="180" height="90" fill="none" stroke="#f5f3ec" stroke-opacity="0.2" stroke-width="2"/></svg>
        <figcaption>Entrega de equipación</figcaption>
      </figure>
    </div>
  </div>
</section>

<!-- ============ TIENDA ============ -->
<section id="tienda" class="alt">
  <div class="wrap">
    <div class="section-head">
      <div>
        <p class="eyebrow">Equipación oficial</p>
        <h2>Tienda</h2>
      </div>
      <p>Material técnico y equipación de la academia. Retirada en pista o envío a domicilio.</p>
    </div>

    <div class="product-grid" id="productGrid">
      <!-- product cards injected by JS -->
    </div>

    <div class="store-note">
      * Los pedidos realizados antes del jueves se entregan en pista el fin de semana. Para envíos a domicilio, indícalo en el paso de contacto.
    </div>
  </div>
</section>

<!-- ============ CONTACTO ============ -->
<section id="contacto">
  <div class="wrap contact-grid">
    <div class="contact-info">
      <p class="eyebrow">Hablemos</p>
      <h2>Contacto</h2>
      <p style="color:var(--chalk-dim);margin-top:14px;max-width:400px;">¿Quieres reservar una prueba gratuita o resolver dudas sobre matrícula, tienda o campus? Escríbenos.</p>

      <div class="info-list">
        <div class="info-item">
          <span class="ic"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M21 10c0 6-9 12-9 12S3 16 3 10a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg></span>
          <div><h4>Dirección</h4><p>Polideportivo Municipal, Calle del Deporte 14, Madrid</p></div>
        </div>
        <div class="info-item">
          <span class="ic"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.8 19.8 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.8 19.8 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.13.96.36 1.9.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.9.34 1.85.57 2.81.7A2 2 0 0 1 22 16.92z"/></svg></span>
          <div><h4>Teléfono</h4><p>+34 612 345 678</p></div>
        </div>
        <div class="info-item">
          <span class="ic"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M4 4h16v16H4z"/><path d="M22 6l-10 7L2 6"/></svg></span>
          <div><h4>Email</h4><p>info@jcfootballacademy.es</p></div>
        </div>
      </div>

      <div class="schedule-mini">
        <div class="row"><span>Lunes – Viernes</span><span>16:30 – 21:00</span></div>
        <div class="row"><span>Sábado</span><span>09:00 – 13:00</span></div>
        <div class="row"><span>Domingo</span><span>Cerrado</span></div>
      </div>

      <div class="social-row">
        <a href="#" aria-label="Instagram"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1"/></svg></a>
        <a href="#" aria-label="YouTube"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="2" y="5" width="20" height="14" rx="4"/><path d="M10 9l5 3-5 3V9z" fill="currentColor" stroke="none"/></svg></a>
        <a href="#" aria-label="TikTok"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 2v13a4 4 0 1 1-4-4"/><path d="M12 2c1 3 3 4 6 4"/></svg></a>
      </div>
    </div>

    <form class="contact-form" id="contactForm">
      <div class="form-row">
        <div class="field">
          <label for="nombre">Nombre y apellidos</label>
          <input type="text" id="nombre" name="nombre" required placeholder="Ej. Marta Gómez">
        </div>
        <div class="field">
          <label for="edad">Edad del jugador/a</label>
          <input type="number" id="edad" name="edad" min="4" max="99" placeholder="Ej. 10">
        </div>
      </div>
      <div class="form-row">
        <div class="field">
          <label for="email">Email</label>
          <input type="email" id="email" name="email" required placeholder="tucorreo@ejemplo.com">
        </div>
        <div class="field">
          <label for="telefono">Teléfono</label>
          <input type="tel" id="telefono" name="telefono" required placeholder="+34 600 000 000">
        </div>
      </div>
      <div class="field">
        <label for="motivo">Motivo de contacto</label>
        <select id="motivo" name="motivo">
          <option>Prueba gratuita</option>
          <option>Información de matrícula</option>
          <option>Campus intensivo</option>
          <option>Tienda / pedidos</option>
          <option>Otro</option>
        </select>
      </div>
      <div class="field">
        <label>Nivel de interés</label>
        <div class="radio-group">
          <label class="radio-opt"><input type="radio" name="nivel" value="base" checked> Escuela Base</label>
          <label class="radio-opt"><input type="radio" name="nivel" value="tecnificacion"> Tecnificación</label>
          <label class="radio-opt"><input type="radio" name="nivel" value="rendimiento"> Alto Rendimiento</label>
        </div>
      </div>
      <div class="field">
        <label for="mensaje">Mensaje</label>
        <textarea id="mensaje" name="mensaje" placeholder="Cuéntanos brevemente qué necesitas..."></textarea>
      </div>
      <div class="submit-row">
        <button type="submit" class="btn-primary" style="border:none;">Enviar mensaje</button>
        <span class="form-msg" id="formMsg"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 6L9 17l-5-5"/></svg> Mensaje enviado. Te contestaremos en menos de 48h.</span>
      </div>
    </form>
  </div>
</section>

<footer>
  <div class="wrap">
    <div class="footer-grid">
      <div class="footer-brand">
        <div class="logo"><span class="badge">JC</span><span><span class="jc">JC</span> FOOTBALL<br>ACADEMY</span></div>
        <p>Escuela de tecnificación de fútbol sala. Formamos jugadores desde la base hasta el alto rendimiento.</p>
      </div>
      <div>
        <h4>Academia</h4>
        <ul>
          <li><a href="#metodologia">Metodología</a></li>
          <li><a href="#noticias">Noticias</a></li>
          <li><a href="#galeria">Galería</a></li>
        </ul>
      </div>
      <div>
        <h4>Club</h4>
        <ul>
          <li><a href="#tienda">Tienda</a></li>
          <li><a href="#contacto">Contacto</a></li>
          <li><a href="#contacto">Prueba gratuita</a></li>
        </ul>
      </div>
      <div>
        <h4>Legal</h4>
        <ul>
          <li><a href="#">Aviso legal</a></li>
          <li><a href="#">Privacidad</a></li>
          <li><a href="#">Cookies</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 JC FOOTBALL ACADEMY. Todos los derechos reservados.</span>
      <span>Madrid, España</span>
    </div>
  </div>
</footer>

<script>
  // ---------- Datos de productos ----------
  const products = [
    {
      name: "Camiseta Oficial 2026/27",
      cat: "Equipación",
      price: "34,90 €",
      stock: "Nuevo",
      art: `<svg viewBox="0 0 200 200"><path d="M60,30 L80,20 L100,35 L120,20 L140,30 L160,55 L140,75 L140,180 L60,180 L60,75 L40,55 Z" fill="#ff6b1a" fill-opacity="0.85"/><rect x="60" y="80" width="80" height="6" fill="#0b1220" fill-opacity="0.3"/></svg>`
    },
    {
      name: "Balón Sala Pro Match",
      cat: "Material",
      price: "42,00 €",
      stock: "Más vendido",
      art: `<svg viewBox="0 0 200 200"><circle cx="100" cy="100" r="70" fill="#f5f3ec" fill-opacity="0.92"/><path d="M100,30 L120,80 L175,90 L130,125 L145,180 L100,150 L55,180 L70,125 L25,90 L80,80 Z" fill="#0b1220" fill-opacity="0.85"/></svg>`
    },
    {
      name: "Botas Indoor Control",
      cat: "Calzado",
      price: "79,90 €",
      stock: "Nuevo",
      art: `<svg viewBox="0 0 200 200"><path d="M40,140 Q40,100 70,90 L150,90 Q170,90 170,120 L170,150 L40,150 Z" fill="#182444"/><path d="M40,150 L170,150 L170,165 L30,165 Z" fill="#ff6b1a"/></svg>`
    },
    {
      name: "Petos de Entreno (Pack 10)",
      cat: "Equipación",
      price: "65,00 €",
      stock: "",
      art: `<svg viewBox="0 0 200 200"><rect x="50" y="40" width="100" height="120" rx="8" fill="#c6ff3d" fill-opacity="0.8"/><circle cx="100" cy="100" r="26" fill="#0b1220" fill-opacity="0.5"/></svg>`
    },
    {
      name: "Espinilleras Compact",
      cat: "Protección",
      price: "15,90 €",
      stock: "",
      art: `<svg viewBox="0 0 200 200"><rect x="80" y="30" width="40" height="130" rx="14" fill="#ff6b1a" fill-opacity="0.85"/><rect x="88" y="50" width="24" height="8" fill="#0b1220" fill-opacity="0.4"/></svg>`
    },
    {
      name: "Mochila JC Academy",
      cat: "Accesorios",
      price: "29,90 €",
      stock: "",
      art: `<svg viewBox="0 0 200 200"><rect x="55" y="60" width="90" height="110" rx="16" fill="#182444"/><rect x="70" y="40" width="60" height="30" rx="10" fill="#182444"/><circle cx="100" cy="110" r="10" fill="#ff6b1a"/></svg>`
    }
  ];

  const grid = document.getElementById('productGrid');
  products.forEach((p, i) => {
    const card = document.createElement('div');
    card.className = 'product-card';
    card.innerHTML = `
      <div class="product-img">
        ${p.stock ? `<span class="stock-badge">${p.stock}</span>` : ''}
        ${p.art}
      </div>
      <div class="product-body">
        <span class="product-cat">${p.cat}</span>
        <h3>${p.name}</h3>
        <div class="product-foot">
          <span class="price">${p.price}</span>
          <button class="add-btn" data-index="${i}">Añadir</button>
        </div>
      </div>
    `;
    grid.appendChild(card);
  });

  // ---------- Carrito ----------
  let cartCount = 0;
  const cartCountEl = document.getElementById('cartCount');
  grid.addEventListener('click', (e) => {
    const btn = e.target.closest('.add-btn');
    if (!btn) return;
    if (btn.classList.contains('added')) return;
    cartCount++;
    cartCountEl.textContent = cartCount;
    btn.textContent = 'Añadido ✓';
    btn.classList.add('added');
    setTimeout(() => {
      btn.textContent = 'Añadir';
      btn.classList.remove('added');
    }, 1400);
  });

  // ---------- Formulario de contacto ----------
  const form = document.getElementById('contactForm');
  const formMsg = document.getElementById('formMsg');
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    formMsg.classList.add('show');
    form.reset();
    setTimeout(() => formMsg.classList.remove('show'), 5000);
  });
</script>

</body>
</html>
