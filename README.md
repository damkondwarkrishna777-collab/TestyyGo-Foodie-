# TestyyGo-Foodie-
A online food ordering platform 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>TestyyGo Foodie – Pune's Finest</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400;1,700&family=DM+Sans:wght@300;400;500;600&family=Cormorant+Garamond:ital,wght@1,300;1,400&display=swap" rel="stylesheet" />
<style>
  /* ===== CSS VARIABLES ===== */
  :root {
    --gold:        #C9A84C;
    --gold-light:  #E8C97A;
    --gold-pale:   #F5E6C0;
    --black:       #0A0805;
    --dark:        #110F0A;
    --dark2:       #1C1810;
    --dark3:       #2A2318;
    --cream:       #FAF3E0;
    --red:         #C0392B;
    --red-vibrant: #E74C3C;
    --text-muted:  #8A7D68;
    --border:      rgba(201,168,76,0.22);
  }

  *, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--black);
    color: var(--cream);
    overflow-x: hidden;
    cursor: none;
  }

  /* ===== CUSTOM CURSOR ===== */
  .cursor {
    width: 12px; height: 12px;
    background: var(--gold);
    border-radius: 50%;
    position: fixed; top:0; left:0;
    pointer-events: none; z-index:9999;
    transition: transform .15s ease, background .2s;
    transform: translate(-50%,-50%);
  }
  .cursor-ring {
    width: 38px; height: 38px;
    border: 1.5px solid var(--gold);
    border-radius: 50%;
    position: fixed; top:0; left:0;
    pointer-events: none; z-index:9998;
    transition: transform .35s ease, opacity .2s;
    transform: translate(-50%,-50%);
    opacity: 0.6;
  }

  /* ===== NOISE OVERLAY ===== */
  body::before {
    content:'';
    position:fixed; inset:0; z-index:0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events:none; opacity:0.35;
  }

  /* ===== SPLASH / ENTRY PAGE ===== */
  #splash {
    position: fixed; inset:0; z-index:1000;
    background: var(--black);
    display: flex; flex-direction:column;
    align-items:center; justify-content:center;
    transition: opacity .9s ease, transform .9s ease;
  }
  #splash.hide {
    opacity:0; transform:scale(1.04);
    pointer-events:none;
  }

  .splash-glow {
    position:absolute; inset:0;
    background: radial-gradient(ellipse 60% 50% at 50% 50%,
      rgba(201,168,76,0.13) 0%, transparent 70%);
    animation: pulseGlow 3s ease-in-out infinite;
  }
  @keyframes pulseGlow {
    0%,100%{ opacity:.7; } 50%{ opacity:1; }
  }

  .splash-brand {
    text-align:center; position:relative; z-index:2;
    opacity:0; animation: fadeUp .9s ease .4s forwards;
  }
  .splash-tag {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: clamp(13px,2vw,17px);
    color: var(--gold);
    letter-spacing: 6px;
    text-transform: uppercase;
    margin-bottom: 18px;
  }
  .splash-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(52px,10vw,110px);
    font-weight: 900;
    line-height: 1;
    background: linear-gradient(135deg, var(--gold-pale) 0%, var(--gold) 40%, var(--gold-light) 60%, #8B6914 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    letter-spacing: -2px;
  }
  .splash-sub {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: clamp(18px,3.5vw,36px);
    color: var(--red-vibrant);
    margin-top: 6px;
    letter-spacing: 2px;
  }
  .splash-location {
    margin-top: 14px;
    font-size: 13px;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--text-muted);
  }
  .splash-divider {
    display:flex; align-items:center; gap:14px;
    margin: 34px auto; width:320px;
    opacity:0; animation: fadeUp .9s ease .7s forwards;
  }
  .splash-divider span { flex:1; height:1px; background: var(--border); }
  .splash-divider .diamond {
    width:8px; height:8px;
    background:var(--gold); transform:rotate(45deg);
  }
  .splash-welcome {
    font-size: clamp(13px,1.8vw,16px);
    color: var(--cream);
    opacity:0.7;
    text-align:center;
    line-height:1.7;
    max-width:420px;
    opacity:0; animation: fadeUp .9s ease .85s forwards;
  }

  .splash-btn {
    margin-top:42px;
    padding: 18px 56px;
    background: linear-gradient(135deg, var(--gold) 0%, #A07820 100%);
    color: var(--black);
    font-family: 'DM Sans', sans-serif;
    font-weight: 600;
    font-size: 14px;
    letter-spacing: 4px;
    text-transform: uppercase;
    border: none;
    cursor: pointer;
    position:relative; overflow:hidden;
    opacity:0; animation: fadeUp .9s ease 1.1s forwards;
    transition: transform .3s, box-shadow .3s;
  }
  .splash-btn::after {
    content:''; position:absolute; inset:0;
    background: linear-gradient(90deg, transparent, rgba(255,255,255,.2), transparent);
    transform: translateX(-100%);
    transition: transform .6s ease;
  }
  .splash-btn:hover { transform:translateY(-2px); box-shadow:0 12px 40px rgba(201,168,76,.35); }
  .splash-btn:hover::after { transform:translateX(100%); }

  .splash-plates {
    position:absolute; bottom:0; left:0; right:0;
    display:flex; justify-content:center; gap:24px;
    opacity:0.06; font-size:80px;
    pointer-events:none;
    animation: fadeUp 1.2s ease 0.6s forwards;
  }

  /* ===== MAIN PAGE ===== */
  main { position:relative; z-index:1; }

  /* NAVBAR */
  nav {
    position: fixed; top:0; left:0; right:0; z-index:500;
    display:flex; align-items:center; justify-content:space-between;
    padding: 22px 60px;
    background: linear-gradient(180deg, rgba(10,8,5,.95) 0%, transparent 100%);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
    transition: padding .3s;
  }
  .nav-logo {
    font-family: 'Playfair Display', serif;
    font-weight: 900;
    font-size: 22px;
    background: linear-gradient(135deg, var(--gold-pale), var(--gold));
    -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
  }
  .nav-logo span { color: var(--red-vibrant); -webkit-text-fill-color: var(--red-vibrant); }
  .nav-links { display:flex; gap:36px; list-style:none; }
  .nav-links a {
    font-size:13px; letter-spacing:2px; text-transform:uppercase;
    color: var(--text-muted); text-decoration:none;
    transition: color .3s;
    position:relative;
  }
  .nav-links a::after {
    content:''; position:absolute; bottom:-4px; left:0;
    width:0; height:1px; background:var(--gold);
    transition:width .3s;
  }
  .nav-links a:hover { color:var(--gold); }
  .nav-links a:hover::after { width:100%; }
  .nav-cta {
    padding:10px 28px;
    border: 1px solid var(--gold);
    color: var(--gold);
    font-size:12px; letter-spacing:3px; text-transform:uppercase;
    background:transparent; cursor:pointer;
    transition: background .3s, color .3s;
  }
  .nav-cta:hover { background:var(--gold); color:var(--black); }

  /* HERO */
  #hero {
    min-height:100vh;
    display:flex; align-items:center;
    position:relative; overflow:hidden;
    padding: 120px 60px 80px;
  }
  .hero-bg {
    position:absolute; inset:0;
    background:
      radial-gradient(ellipse 80% 60% at 70% 40%, rgba(192,57,43,0.12) 0%, transparent 60%),
      radial-gradient(ellipse 60% 80% at 20% 80%, rgba(201,168,76,0.10) 0%, transparent 60%),
      linear-gradient(160deg, var(--dark) 0%, var(--black) 100%);
  }
  .hero-grid {
    position:absolute; inset:0; opacity:0.04;
    background-image:
      linear-gradient(var(--gold) 1px, transparent 1px),
      linear-gradient(90deg, var(--gold) 1px, transparent 1px);
    background-size: 60px 60px;
  }

  .hero-content { position:relative; z-index:2; max-width:700px; }
  .hero-badge {
    display:inline-flex; align-items:center; gap:10px;
    padding:8px 20px;
    border:1px solid var(--border);
    background:rgba(201,168,76,.07);
    margin-bottom:32px;
    opacity:0; animation: fadeUp .8s ease 1.8s forwards;
  }
  .hero-badge-dot { width:6px;height:6px;border-radius:50%;background:var(--gold); animation:blink 1.5s infinite; }
  @keyframes blink{ 0%,100%{opacity:1}50%{opacity:.3} }
  .hero-badge span { font-size:12px;letter-spacing:3px;text-transform:uppercase;color:var(--gold); }

  .hero-h1 {
    font-family:'Playfair Display',serif;
    font-size: clamp(44px,7vw,88px);
    font-weight:900; line-height:1.05;
    opacity:0; animation: fadeUp .8s ease 2s forwards;
  }
  .hero-h1 em {
    font-style:italic;
    background:linear-gradient(135deg, var(--red-vibrant) 0%, var(--gold) 100%);
    -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
  }

  .hero-sub {
    margin-top:22px; font-size:17px; line-height:1.8;
    color:#B8A990; max-width:520px;
    opacity:0; animation: fadeUp .8s ease 2.2s forwards;
  }

  .hero-actions {
    margin-top:44px; display:flex; gap:18px; align-items:center;
    opacity:0; animation: fadeUp .8s ease 2.4s forwards;
  }
  .btn-primary {
    padding:17px 46px;
    background:linear-gradient(135deg, var(--gold) 0%, #8B6914 100%);
    color:var(--black); font-weight:700; font-size:13px;
    letter-spacing:3px; text-transform:uppercase;
    border:none; cursor:pointer;
    transition:transform .3s, box-shadow .3s;
    position:relative; overflow:hidden;
  }
  .btn-primary::before {
    content:''; position:absolute; inset:0;
    background:linear-gradient(135deg, transparent 0%, rgba(255,255,255,.15) 50%, transparent 100%);
    transform:skewX(-20deg) translateX(-150%);
    transition:transform .6s ease;
  }
  .btn-primary:hover { transform:translateY(-3px); box-shadow:0 16px 48px rgba(201,168,76,.3); }
  .btn-primary:hover::before { transform:skewX(-20deg) translateX(200%); }

  .btn-ghost {
    padding:16px 36px;
    border:1px solid rgba(255,255,255,.15);
    color:var(--cream); font-size:13px; letter-spacing:2px;
    text-transform:uppercase; background:transparent; cursor:pointer;
    transition: border-color .3s, color .3s;
  }
  .btn-ghost:hover { border-color:var(--gold); color:var(--gold); }

  .hero-stats {
    position:absolute; right:60px; bottom:80px; z-index:2;
    display:flex; gap:48px;
    opacity:0; animation: fadeUp .8s ease 2.6s forwards;
  }
  .stat { text-align:center; }
  .stat-num {
    font-family:'Playfair Display',serif;
    font-size:42px; font-weight:900; line-height:1;
    background:linear-gradient(135deg,var(--gold-pale),var(--gold));
    -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
  }
  .stat-label { font-size:11px;letter-spacing:3px;text-transform:uppercase;color:var(--text-muted);margin-top:6px; }

  /* FLOATING FOOD ICONS */
  .float-food {
    position:absolute; font-size:clamp(40px,6vw,80px);
    opacity:0.12; pointer-events:none; user-select:none;
    animation: floatY 6s ease-in-out infinite;
  }
  .float-food:nth-child(1){ top:18%; right:8%; animation-delay:0s; }
  .float-food:nth-child(2){ top:55%; right:18%; animation-delay:1.5s; font-size:50px; }
  .float-food:nth-child(3){ top:30%; right:28%; animation-delay:3s; font-size:35px; }
  .float-food:nth-child(4){ bottom:20%; right:6%; animation-delay:0.8s; }
  @keyframes floatY{
    0%,100%{transform:translateY(0) rotate(-5deg);}
    50%{transform:translateY(-22px) rotate(5deg);}
  }

  /* SCROLL INDICATOR */
  .scroll-hint {
    position:absolute; bottom:32px; left:50%; transform:translateX(-50%);
    display:flex; flex-direction:column; align-items:center; gap:8px;
    color:var(--text-muted); font-size:10px; letter-spacing:3px; text-transform:uppercase;
    opacity:0; animation: fadeUp .8s ease 3s forwards;
  }
  .scroll-line { width:1px; height:50px; background:linear-gradient(var(--gold),transparent); animation: scrollPulse 1.8s ease-in-out infinite; }
  @keyframes scrollPulse{ 0%,100%{opacity:.5;transform:scaleY(1)} 50%{opacity:1;transform:scaleY(1.1)} }

  /* ===== SECTIONS ===== */
  section { padding: 100px 60px; }
  .section-tag {
    font-family:'Cormorant Garamond',serif; font-style:italic;
    font-size:15px; letter-spacing:5px; text-transform:uppercase;
    color:var(--gold); margin-bottom:16px;
    display:flex; align-items:center; gap:14px;
  }
  .section-tag::before { content:''; width:30px; height:1px; background:var(--gold); }
  .section-title {
    font-family:'Playfair Display',serif;
    font-size:clamp(32px,5vw,60px); font-weight:900; line-height:1.1;
    margin-bottom:18px;
  }
  .section-desc { color:var(--text-muted); font-size:16px; line-height:1.8; max-width:500px; }

  /* CATEGORIES */
  #categories {
    background: var(--dark);
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
  }
  .cat-header { display:flex; justify-content:space-between; align-items:flex-end; margin-bottom:60px; }
  .cats-grid {
    display:grid; grid-template-columns:repeat(auto-fill, minmax(180px,1fr));
    gap:20px;
  }
  .cat-card {
    background: var(--dark2);
    border:1px solid var(--border);
    padding:36px 24px;
    text-align:center; cursor:pointer;
    transition: transform .3s, border-color .3s, background .3s;
    position:relative; overflow:hidden;
  }
  .cat-card::after {
    content:''; position:absolute; bottom:0; left:0; right:0;
    height:2px; background:linear-gradient(90deg,transparent,var(--gold),transparent);
    transform:scaleX(0); transition:transform .4s;
  }
  .cat-card:hover { transform:translateY(-6px); border-color:var(--gold); background:var(--dark3); }
  .cat-card:hover::after { transform:scaleX(1); }
  .cat-icon { font-size:46px; margin-bottom:16px; display:block; }
  .cat-name { font-weight:600; font-size:14px; letter-spacing:1px; }
  .cat-count { font-size:11px; color:var(--text-muted); margin-top:4px; }

  /* FEATURED DISHES */
  #dishes { background:var(--black); }
  .dishes-header { display:flex; justify-content:space-between; align-items:flex-end; margin-bottom:60px; }
  .dishes-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:28px; }

  .dish-card {
    background:var(--dark2);
    border:1px solid var(--border);
    overflow:hidden;
    transition:transform .4s, box-shadow .4s;
    cursor:pointer;
    position:relative;
  }
  .dish-card:hover { transform:translateY(-8px); box-shadow:0 24px 64px rgba(0,0,0,.5),0 0 0 1px var(--gold); }

  .dish-img {
    height:220px; display:flex; align-items:center; justify-content:center;
    font-size:80px;
    background:linear-gradient(135deg,var(--dark3) 0%,var(--dark) 100%);
    position:relative; overflow:hidden;
  }
  .dish-img::after {
    content:''; position:absolute; inset:0;
    background:linear-gradient(180deg,transparent 60%,var(--dark2) 100%);
  }
  .dish-badge {
    position:absolute; top:16px; left:16px; z-index:2;
    padding:5px 14px;
    background:var(--red);
    font-size:10px; font-weight:700; letter-spacing:2px; text-transform:uppercase;
  }
  .dish-badge.veg { background:linear-gradient(135deg,#27ae60,#1e8449); }

  .dish-body { padding:24px; }
  .dish-name { font-family:'Playfair Display',serif; font-size:20px; font-weight:700; margin-bottom:8px; }
  .dish-desc { font-size:13px; color:var(--text-muted); line-height:1.7; margin-bottom:18px; }
  .dish-footer { display:flex; justify-content:space-between; align-items:center; }
  .dish-price {
    font-family:'Playfair Display',serif; font-size:24px; font-weight:900;
    background:linear-gradient(135deg,var(--gold-pale),var(--gold));
    -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
  }
  .dish-stars { color:var(--gold); font-size:13px; }
  .add-btn {
    width:38px; height:38px; border-radius:50%;
    background:linear-gradient(135deg,var(--gold),#8B6914);
    border:none; color:var(--black); font-size:20px; font-weight:bold;
    cursor:pointer; display:flex; align-items:center; justify-content:center;
    transition:transform .3s, box-shadow .3s;
  }
  .add-btn:hover { transform:scale(1.15); box-shadow:0 6px 20px rgba(201,168,76,.4); }

  /* SPECIAL OFFER BANNER */
  #offer {
    background:linear-gradient(135deg,#1a0f06 0%,var(--dark2) 50%,#0f0a14 100%);
    border-top:1px solid var(--border); border-bottom:1px solid var(--border);
    padding:80px 60px;
    position:relative; overflow:hidden;
    display:flex; align-items:center; gap:80px;
  }
  #offer::before {
    content:''; position:absolute;
    width:600px; height:600px; border-radius:50%;
    background:radial-gradient(circle,rgba(192,57,43,.15) 0%, transparent 70%);
    right:-100px; top:-200px;
  }
  .offer-left { flex:1; position:relative;z-index:2; }
  .offer-tag { color:var(--red-vibrant); font-size:13px;letter-spacing:4px;text-transform:uppercase;margin-bottom:16px; }
  .offer-h2 { font-family:'Playfair Display',serif; font-size:clamp(32px,5vw,64px); font-weight:900; line-height:1.05; margin-bottom:20px; }
  .offer-h2 span { color:var(--gold); }
  .offer-desc { color:var(--text-muted); line-height:1.8; max-width:420px; margin-bottom:32px; }
  .offer-code {
    display:inline-flex; align-items:center; gap:14px;
    border:1px dashed var(--gold); padding:14px 24px;
    margin-bottom:32px;
  }
  .offer-code-label { font-size:11px;letter-spacing:3px;text-transform:uppercase;color:var(--text-muted); }
  .offer-code-val { font-family:'Playfair Display',serif;font-size:22px;font-weight:900;color:var(--gold); }
  .offer-right {
    flex:0 0 300px; text-align:center; font-size:160px;
    opacity:0.15; animation:floatY 5s ease-in-out infinite;
    position:relative;z-index:2;
  }

  /* HOW IT WORKS */
  #how { background:var(--dark); text-align:center; }
  .how-grid { display:grid; grid-template-columns:repeat(4,1fr); gap:40px; margin-top:60px; }
  .how-step { position:relative; }
  .how-step-num {
    font-family:'Playfair Display',serif;
    font-size:80px; font-weight:900;
    background:linear-gradient(135deg,rgba(201,168,76,.15),rgba(201,168,76,.03));
    -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
    line-height:1; margin-bottom:10px;
  }
  .how-icon { font-size:40px; margin-bottom:16px; display:block; }
  .how-title { font-family:'Playfair Display',serif; font-size:20px; font-weight:700; margin-bottom:10px; }
  .how-desc { font-size:13px; color:var(--text-muted); line-height:1.8; }
  .how-connector {
    position:absolute; top:40px; right:-20px; width:40px; height:1px;
    background:linear-gradient(90deg,var(--gold),transparent);
    display:none;
  }

  /* TESTIMONIALS */
  #testimonials { background:var(--black); }
  .testi-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:28px; margin-top:60px; }
  .testi-card {
    background:var(--dark2); border:1px solid var(--border);
    padding:36px;
    transition:transform .3s, border-color .3s;
  }
  .testi-card:hover { transform:translateY(-4px); border-color:rgba(201,168,76,.4); }
  .testi-quote { font-size:40px; color:var(--gold); opacity:.4; line-height:1; margin-bottom:16px; font-family:'Playfair Display',serif; }
  .testi-text { font-size:15px; line-height:1.8; color:#C8BAA8; margin-bottom:24px; font-style:italic; font-family:'Cormorant Garamond',serif; font-size:18px; }
  .testi-author { display:flex; align-items:center; gap:14px; }
  .testi-avatar { width:44px; height:44px; border-radius:50%; background:linear-gradient(135deg,var(--gold),#8B6914); display:flex; align-items:center; justify-content:center; font-size:18px; }
  .testi-name { font-weight:600; font-size:14px; }
  .testi-area { font-size:12px; color:var(--text-muted); }
  .testi-stars { color:var(--gold); font-size:12px; margin-top:4px; }

  /* FOOTER */
  footer {
    background:var(--dark);
    border-top:1px solid var(--border);
    padding:70px 60px 40px;
  }
  .footer-grid
