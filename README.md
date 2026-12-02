<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CreaCuentosInfa · Cuentos para colorear creados con IA</title>
<meta name="description" content="Escribe una idea y CreaCuentosInfa crea un cuento ilustrado para colorear, con las páginas que tú elijas. Para profesores, familias y hospitales.">
<style>
  :root{
    --ink:#1f2a44; --muted:#5b6785; --bg:#fffaf2; --card:#ffffff;
    --sun:#ffc93c; --coral:#ff6b6b; --mint:#2ec4b6; --sky:#4d9de0; --violet:#7c5cff;
    --line:#e7dfd0; --radius:18px;
    --night:#121733; --night2:#1e1647; --light:#f1f3ff; --soft:#b9c1e0;
  }
  *{box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{margin:0;font-family:"Trebuchet MS","Segoe UI",system-ui,sans-serif;color:var(--light);background:var(--night);line-height:1.55;position:relative}
  .card,.gen,.step,details,.sheet{color:var(--ink)}
  main,header.top,footer{position:relative;z-index:1}

  /* Fondo animado con dibujos */
  .sky{position:fixed;inset:0;z-index:0;pointer-events:none;overflow:hidden;
    background:
      radial-gradient(1200px 700px at 15% 10%,rgba(124,92,255,.35),transparent 60%),
      radial-gradient(900px 600px at 90% 80%,rgba(46,196,182,.22),transparent 60%),
      radial-gradient(700px 500px at 70% 20%,rgba(255,107,107,.16),transparent 60%),
      linear-gradient(160deg,var(--night),var(--night2) 55%,#0e1a3a);
    background-size:140% 140%,140% 140%,140% 140%,100% 100%;
    animation:auroras 28s ease-in-out infinite alternate}
  @keyframes auroras{0%{background-position:0% 0%,100% 100%,60% 0%,0 0}100%{background-position:30% 20%,70% 70%,20% 40%,0 0}}
  .sky .dots{position:absolute;inset:-50px;
    background-image:radial-gradient(2px 2px at 20px 30px,#fff,transparent),radial-gradient(1.5px 1.5px at 140px 90px,#ffe9a8,transparent),radial-gradient(1.5px 1.5px at 260px 170px,#fff,transparent),radial-gradient(2px 2px at 330px 40px,#cdbfff,transparent),radial-gradient(1px 1px at 80px 210px,#fff,transparent);
    background-size:360px 240px;opacity:.55;animation:twinkle 5s ease-in-out infinite alternate}
  .sky .dots.b{background-size:520px 380px;background-position:120px 60px;opacity:.35;animation-duration:7s;animation-delay:-3s}
  @keyframes twinkle{from{opacity:.15}to{opacity:.6}}
  .sky svg{position:absolute;fill:none;stroke-width:3;stroke-linecap:round;stroke-linejoin:round;opacity:.55;animation:float 9s ease-in-out infinite}
  .sky svg.spin{animation:spin 40s linear infinite}
  .sky svg.drift{animation:drift 60s linear infinite}
  .sky svg.rise{animation:rise 34s linear infinite}
  @keyframes float{0%,100%{transform:translateY(0) rotate(-4deg)}50%{transform:translateY(-22px) rotate(4deg)}}
  @keyframes spin{to{transform:rotate(360deg)}}
  @keyframes drift{from{transform:translateX(-25vw)}to{transform:translateX(125vw)}}
  @keyframes rise{from{transform:translateY(20vh) rotate(-6deg)}to{transform:translateY(-130vh) rotate(6deg)}}
  @media (prefers-reduced-motion:reduce){.sky,.sky *,.hero svg{animation:none!important}}
  h1,h2,h3{font-family:"Comic Sans MS","Chalkboard SE","Trebuchet MS",sans-serif;line-height:1.15;margin:0 0 .5em}
  a{color:var(--violet)}
  .wrap{max-width:1040px;margin:0 auto;padding:0 20px}
  section{padding:64px 0}

  /* Header */
  header.top{position:sticky;top:0;z-index:20;background:rgba(18,23,51,.82);backdrop-filter:blur(8px);border-bottom:1px solid rgba(255,255,255,.1)}
  .nav{display:flex;align-items:center;justify-content:space-between;height:64px}
  .logo{font-family:"Comic Sans MS","Chalkboard SE",sans-serif;font-weight:700;font-size:1.25rem;text-decoration:none;color:var(--light)}
  .logo span:nth-child(1){color:var(--coral)} .logo span:nth-child(2){color:var(--sky)}
  .nav a.l{margin-left:20px;text-decoration:none;color:var(--soft);font-weight:600}
  .nav a.l:hover{color:#fff}
  @media(max-width:640px){.nav a.l{display:none}}

  .btn{display:inline-block;border:0;cursor:pointer;font:inherit;font-weight:700;padding:14px 26px;border-radius:999px;background:var(--coral);color:#fff;text-decoration:none;box-shadow:0 4px 0 #d94f4f;transition:transform .08s}
  .btn:active{transform:translateY(3px);box-shadow:0 1px 0 #d94f4f}
  .btn.alt{background:#fff;color:var(--ink);box-shadow:0 4px 0 var(--line);border:2px solid var(--line)}
  .btn[disabled]{opacity:.6;cursor:wait}

  /* Hero */
  .hero{padding:72px 0 40px;text-align:center}
  .hero h1{font-size:clamp(2.2rem,6vw,3.8rem)}
  .hero h1 em{font-style:normal;color:var(--sun);text-decoration:underline wavy var(--coral);text-decoration-thickness:3px;text-underline-offset:10px}
  .hero p.lead{max-width:640px;margin:0 auto 28px;font-size:1.15rem;color:var(--soft)}
  .hero .cta{display:flex;gap:14px;justify-content:center;flex-wrap:wrap}
  .hero svg{max-width:420px;width:100%;margin:36px auto 0;display:block;animation:float 7s ease-in-out infinite}

  /* Audiences */
  .grid3{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px}
  .card{background:var(--card);border:2px solid var(--line);border-radius:var(--radius);padding:26px}
  .card .ico{font-size:2rem}
  .card h3{font-size:1.25rem}
  .card p{margin:0;color:var(--muted)}
  .center{text-align:center}
  .sub{color:var(--soft);max-width:620px;margin:0 auto 36px}
  .band{background:rgba(255,255,255,.04);border-block:1px solid rgba(255,255,255,.08)}

  /* Steps */
  .steps{counter-reset:s;display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px}
  .step{position:relative;padding:26px 22px 22px;background:var(--card);border-radius:var(--radius);border:2px dashed var(--line)}
  .step::before{counter-increment:s;content:counter(s);position:absolute;top:-18px;left:20px;width:36px;height:36px;border-radius:50%;background:var(--mint);color:#fff;font-weight:700;display:grid;place-items:center}
  .step h3{font-size:1.1rem}
  .step p{margin:0;color:var(--muted)}

  /* Generator */
  #crear{background:radial-gradient(700px 360px at 50% 0%,rgba(255,201,60,.14),transparent 70%)}
  .gen{background:var(--card);border:2px solid var(--line);border-radius:24px;padding:30px;max-width:760px;margin:0 auto;box-shadow:0 20px 50px rgba(0,0,0,.35)}
  label{display:block;font-weight:700;margin:0 0 6px}
  textarea,input[type=number],select,input[type=text]{width:100%;font:inherit;padding:12px 14px;border:2px solid var(--line);border-radius:12px;background:#fff;color:var(--ink)}
  textarea:focus,input:focus,select:focus{outline:3px solid #cdbfff;border-color:var(--violet)}
  input:disabled{background:#f3efe7;color:#9aa3bb;cursor:not-allowed}
  .badge{display:inline-block;background:var(--violet);color:#fff;font-size:.72rem;font-weight:700;padding:2px 9px;border-radius:99px;margin-left:6px;vertical-align:middle}
  textarea{min-height:130px;resize:vertical}
  .row{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:16px;margin:18px 0}
  .hint{font-size:.88rem;color:var(--muted);margin:6px 0 0}
  .check{display:flex;gap:10px;align-items:flex-start;margin:18px 0;font-size:.92rem;color:var(--muted)}
  .check input{margin-top:4px;width:18px;height:18px;flex:none}
  .alert{border-radius:12px;padding:12px 16px;margin:16px 0;font-size:.93rem}
  .alert.err{background:#ffeaea;border:1px solid #ffb7b7;color:#8a1f1f}
  .counter{float:right;font-weight:400;font-size:.85rem;color:var(--muted)}

  /* Progress */
  #progress{display:none;text-align:center;margin-top:24px}
  .bar{height:14px;border-radius:99px;background:var(--line);overflow:hidden}
  .bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--sun),var(--coral));transition:width .4s}

  /* Result */
  #resultado{display:none;margin-top:44px}
  .tools{display:flex;gap:12px;flex-wrap:wrap;align-items:center;justify-content:center;margin:18px 0 28px}
  .tools label{display:inline-flex;gap:8px;align-items:center;margin:0;font-weight:600}
  .book{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:22px}
  .sheet{background:#fff;border:2px solid var(--line);border-radius:14px;padding:16px;display:flex;flex-direction:column;gap:12px}
  .sheet .art{aspect-ratio:1/1;border:2px solid var(--ink);border-radius:10px;display:grid;place-items:center;overflow:hidden;background:#fff}
  .sheet .art img,.sheet .art svg{width:100%;height:100%;object-fit:contain}
  .sheet .txt{font-size:1.05rem}
  .sheet .num{font-size:.8rem;color:var(--muted);text-align:center}
  .cover{grid-column:1/-1;text-align:center;padding:30px}
  .cover h2{font-size:2rem}

  /* Pricing */
  .price{text-align:center}
  .price .amt{font-family:"Comic Sans MS",sans-serif;font-size:2.4rem;font-weight:700;margin:6px 0}
  .price ul{list-style:none;padding:0;margin:14px 0 0;color:var(--muted);text-align:left}
  .price li{padding:5px 0 5px 26px;position:relative}
  .price li::before{content:"✓";position:absolute;left:0;color:var(--mint);font-weight:700}
  .price li.no{text-decoration:line-through;opacity:.7}
  .price li.no::before{content:"✕";color:var(--coral)}
  .grid4{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px;align-items:start}
  .tag.save{background:var(--mint)}
  .price.pop{border-color:var(--violet);transform:translateY(-6px)}
  .tag{display:inline-block;background:var(--violet);color:#fff;font-size:.78rem;font-weight:700;padding:3px 12px;border-radius:99px;margin-bottom:8px}

  /* FAQ */
  details{background:var(--card);border:2px solid var(--line);border-radius:14px;padding:16px 20px;margin-bottom:12px;max-width:760px;margin-left:auto;margin-right:auto}
  summary{cursor:pointer;font-weight:700}
  details p{color:var(--muted);margin:10px 0 0}

  footer{background:rgba(8,11,28,.75);border-top:1px solid rgba(255,255,255,.08);color:#cdd3e4;padding:40px 0;font-size:.92rem}
  footer a{color:#fff}
  footer .cols{display:flex;gap:24px;flex-wrap:wrap;justify-content:space-between}

  /* Impresión: una página por hoja */
  .print-only{display:none}
  @media print{
    body{background:#fff}
    .sky{display:none!important}
    header.top,section:not(#crear),footer,.gen > *:not(#resultado),#resultado .tools,.hero,.no-print{display:none!important}
    #crear{background:#fff;padding:0}
    .gen{border:0;box-shadow:none;padding:0;max-width:none}
    #resultado{display:block!important;margin:0}
    .book{display:block}
    .sheet,.cover{break-after:page;page-break-after:always;border:0;padding:0;height:96vh;justify-content:center}
    .sheet .art{border:3px solid #000;aspect-ratio:auto;flex:1}
    .sheet .txt{font-size:15pt;text-align:center}
    .sheet .num{display:none}
    .hide-text .sheet .txt{display:none}
  }
</style>
</head>
<body>

<!-- Fondo animado con dibujos -->
<div class="sky" aria-hidden="true">
  <div class="dots"></div><div class="dots b"></div>
  <!-- estrella -->
  <svg style="top:12%;left:6%;width:54px;stroke:#ffc93c" viewBox="0 0 60 60"><path d="M30 6l7 15 16 2-12 11 3 16-14-8-14 8 3-16L7 23l16-2z"/></svg>
  <!-- luna -->
  <svg style="top:8%;right:8%;width:80px;stroke:#ffe9a8;animation-delay:-2s" viewBox="0 0 80 80"><path d="M50 10a32 32 0 1 0 22 46A36 36 0 0 1 50 10z"/><path d="M40 40h.1M30 52h.1"/></svg>
  <!-- nube que cruza -->
  <svg class="drift" style="top:24%;left:0;width:150px;stroke:#cdbfff" viewBox="0 0 150 80"><path d="M20 66q-14 0-14-14t16-14q2-22 26-22 16 0 24 14 6-6 16-6 20 0 22 22 18 0 18 20H20z"/></svg>
  <svg class="drift" style="top:62%;left:0;width:110px;stroke:#9fd8ff;animation-duration:85s;animation-delay:-40s" viewBox="0 0 150 80"><path d="M20 66q-14 0-14-14t16-14q2-22 26-22 16 0 24 14 6-6 16-6 20 0 22 22 18 0 18 20H20z"/></svg>
  <!-- globo -->
  <svg class="rise" style="bottom:-120px;left:14%;width:60px;stroke:#ff6b6b" viewBox="0 0 60 110"><path d="M30 6c14 0 24 11 24 25 0 18-14 32-24 36C20 63 6 49 6 31 6 17 16 6 30 6z"/><path d="M26 67l4 6 4-6M30 73q-8 12 0 22t0 14"/></svg>
  <svg class="rise" style="bottom:-120px;right:20%;width:48px;stroke:#2ec4b6;animation-duration:44s;animation-delay:-20s" viewBox="0 0 60 110"><path d="M30 6c14 0 24 11 24 25 0 18-14 32-24 36C20 63 6 49 6 31 6 17 16 6 30 6z"/><path d="M26 67l4 6 4-6M30 73q-8 12 0 22t0 14"/></svg>
  <!-- cohete -->
  <svg style="top:42%;right:4%;width:70px;stroke:#ffc93c;animation-duration:6s" viewBox="0 0 70 90"><path d="M35 6c14 12 18 30 12 52H23C17 36 21 18 35 6z"/><circle cx="35" cy="30" r="6"/><path d="M23 50l-10 14 12-2M47 50l10 14-12-2M29 66q6 14 6 18 0-4 6-18"/></svg>
  <!-- planeta -->
  <svg class="spin" style="top:70%;left:4%;width:90px;stroke:#7c5cff" viewBox="0 0 90 90"><circle cx="45" cy="45" r="20"/><ellipse cx="45" cy="45" rx="40" ry="12" transform="rotate(-20 45 45)"/></svg>
  <!-- avión de papel -->
  <svg style="top:34%;left:22%;width:64px;stroke:#f1f3ff;animation-duration:11s;animation-delay:-4s" viewBox="0 0 70 50"><path d="M4 22L66 4 46 46 34 30zM34 30L66 4"/></svg>
  <!-- lápiz -->
  <svg style="top:82%;right:10%;width:84px;stroke:#ff9f6b;animation-duration:10s;animation-delay:-6s" viewBox="0 0 100 40"><path d="M8 20l14-10h66v20H22z"/><path d="M22 10v20M76 10v20M8 20h6"/></svg>
  <!-- pez -->
  <svg style="top:56%;left:40%;width:70px;stroke:#9fd8ff;opacity:.35;animation-duration:12s;animation-delay:-1s" viewBox="0 0 80 50"><path d="M6 25q22-22 48 0-26 22-48 0zM54 25l20-14v28z"/><path d="M20 22h.1"/></svg>
  <!-- corazón -->
  <svg style="top:18%;left:46%;width:40px;stroke:#ff6b6b;opacity:.4;animation-duration:8s;animation-delay:-3s" viewBox="0 0 50 46"><path d="M25 42S4 28 4 15A10 10 0 0 1 25 10a10 10 0 0 1 21 5c0 13-21 27-21 27z"/></svg>
  <!-- libro -->
  <svg style="top:88%;left:34%;width:76px;stroke:#2ec4b6;opacity:.45;animation-duration:9s;animation-delay:-5s" viewBox="0 0 90 60"><path d="M6 50q20-8 39 0 19-8 39 0V12q-20-8-39 0Q26 4 6 12z"/><path d="M45 12v38"/></svg>
  <!-- estrellitas -->
  <svg style="top:50%;left:12%;width:28px;stroke:#ffe9a8;animation-duration:5s" viewBox="0 0 30 30"><path d="M15 3v24M3 15h24M7 7l16 16M23 7L7 23"/></svg>
  <svg style="top:28%;right:26%;width:34px;stroke:#ffc93c;animation-duration:6.5s;animation-delay:-2s" viewBox="0 0 60 60"><path d="M30 6l7 15 16 2-12 11 3 16-14-8-14 8 3-16L7 23l16-2z"/></svg>
  <svg style="top:76%;left:60%;width:26px;stroke:#cdbfff;animation-duration:4.5s;animation-delay:-1s" viewBox="0 0 30 30"><path d="M15 3v24M3 15h24M7 7l16 16M23 7L7 23"/></svg>
</div>

<header class="top">
  <div class="wrap nav">
    <a class="logo" href="#"><span>Crea</span><span>Cuentos</span><span style="color:var(--mint)">Infa</span></a>
    <nav>
      <a class="l" href="#para-quien">Para quién</a>
      <a class="l" href="#como">Cómo funciona</a>
      <a class="l" href="#precios">Precios</a>
      <a class="l" href="#faq">Preguntas</a>
      <a class="btn" style="margin-left:20px;padding:10px 20px" href="#crear">Crear cuento</a>
    </nav>
  </div>
</header>

<main>
  <!-- HERO -->
  <section class="hero">
    <div class="wrap">
      <h1>Tu idea se convierte en un <em>cuento para colorear</em></h1>
      <p class="lead">Escribe un resumen o una ocurrencia, elige cuántas páginas quieres y CreaCuentosInfa crea un cuento único, con dibujos listos para imprimir y colorear.</p>
      <div class="cta">
        <a class="btn" href="#crear">Crear mi cuento</a>
        <a class="btn alt" href="#como">Ver cómo funciona</a>
      </div>
      <svg viewBox="0 0 420 220" role="img" aria-label="Dibujo de un libro abierto con un sol y una estrella">
        <g fill="none" stroke="#f1f3ff" stroke-width="4" stroke-linecap="round" stroke-linejoin="round">
          <path d="M50 190 Q130 160 210 190 Q290 160 370 190 L370 80 Q290 50 210 80 Q130 50 50 80 Z" fill="rgba(255,255,255,.08)"/>
          <path d="M210 80 V190"/>
          <circle cx="110" cy="40" r="22" fill="#ffc93c"/>
          <path d="M110 6v8M110 66v8M76 40h8M136 40h8M86 16l6 6M128 58l6 6M134 16l-6 6M92 58l-6 6"/>
          <path d="M310 30l8 17 19 2-14 13 4 19-17-9-17 9 4-19-14-13 19-2z" fill="#ff6b6b"/>
          <path d="M85 125q25-25 50 0M255 125q25-25 50 0"/>
          <path d="M90 150h90M240 150h90" stroke-width="3"/>
        </g>
      </svg>
    </div>
  </section>

  <!-- PARA QUIÉN -->
  <section id="para-quien">
    <div class="wrap">
      <h2 class="center">Pensado para quienes cuidan e inspiran a los más pequeños</h2>
      <p class="center sub">Un cuento hecho a medida de cada momento, clase o situación.</p>
      <div class="grid3">
        <div class="card"><div class="ico">🏫</div><h3>Profesores</h3><p>Cuentos sobre el tema de la unidad, valores o fechas especiales, con el número de páginas que necesite tu aula. Imprime una copia por alumno.</p></div>
        <div class="card"><div class="ico">🏠</div><h3>Padres y madres</h3><p>Convierte el cumpleaños, la mascota o una aventura inventada en un cuento personalizado para disfrutar y colorear juntos.</p></div>
        <div class="card"><div class="ico">🏥</div><h3>Hospitales</h3><p>Una actividad tranquila y creativa para niños en planta o en sala de espera, con historias amables y cercanas.</p></div>
      </div>
    </div>
  </section>

  <!-- CÓMO FUNCIONA -->
  <section id="como" class="band">
    <div class="wrap">
      <h2 class="center">Así de fácil</h2>
      <p class="center sub">Tres pasos y tu cuento está listo.</p>
      <div class="steps">
        <div class="step"><h3>Cuéntanos la idea</h3><p>Escribe un resumen del cuento o una idea suelta. Con una frase basta.</p></div>
        <div class="step"><h3>Elige las páginas</h3><p>Decide la extensión, desde un cuento cortito hasta un librito completo.</p></div>
        <div class="step"><h3>Imprime y colorea</h3><p>Descarga el PDF con dibujos en línea negra y texto, y a pintar.</p></div>
      </div>
    </div>
  </section>

  <!-- GENERADOR -->
  <section id="crear">
    <div class="wrap">
      <h2 class="center">Crea tu cuento</h2>
      <p class="center sub">Rellena el formulario y en unos instantes verás tu cuento.</p>

      <div class="gen">
        <form id="form" novalidate>
          <label for="idea">Tu idea o resumen del cuento <span class="counter"><span id="cnt">0</span>/800</span></label>
          <textarea id="idea" maxlength="800" placeholder="Ej.: Una tortuga muy lenta que sueña con ver el mar y hace amigos por el camino."></textarea>
          <p class="hint">Por privacidad, no escribas apellidos, direcciones ni datos de salud.</p>

          <div class="row">
            <div>
              <label for="paginas">Número de páginas</label>
              <input type="number" id="paginas" min="1" max="20" value="6">
              <p class="hint">Entre 1 y 20.</p>
            </div>
            <div>
              <label for="edad">Edad aproximada</label>
              <select id="edad">
                <option value="3-5">3 a 5 años (trazos muy simples)</option>
                <option value="6-8" selected>6 a 8 años</option>
                <option value="9-12">9 a 12 años (más detalle)</option>
              </select>
            </div>
            <div>
              <label for="tono">Tono</label>
              <select id="tono">
                <option value="alegre">Alegre</option>
                <option value="tranquilo">Tranquilo y relajante</option>
                <option value="aventura">Aventura</option>
                <option value="educativo">Educativo</option>
              </select>
            </div>
          </div>

          <label for="plan">Tipo de cuento</label>
          <select id="plan">
            <option value="personalizado">Cuento personalizado · 2,99 €</option>
            <option value="premium" selected>Cuento premium · 4,99 € (con personaje coherente)</option>
          </select>
          <p class="hint" style="margin-bottom:18px">El personaje coherente solo está disponible en el cuento premium.</p>

          <label for="personaje">Personaje coherente (opcional) <span class="badge">Premium</span></label>
          <input type="text" id="personaje" maxlength="120" placeholder="Ej.: una niña con trenzas y una tortuga verde">
          <p class="hint" id="personajeHint">Cuanto mejor lo describas, más parecido saldrá en todas las páginas.</p>

          <label class="check"><input type="checkbox" id="ok">
            <span>He leído la <a href="#" onclick="return false">política de privacidad</a> y confirmo que no he incluido datos personales ni de salud.</span>
          </label>

          <div id="err" class="alert err" style="display:none"></div>
          <button class="btn" id="go" type="submit">✨ Crear cuento</button>
        </form>

        <div id="progress" aria-live="polite">
          <p id="progTxt">Escribiendo la historia…</p>
          <div class="bar"><i id="progBar"></i></div>
        </div>

        <!-- RESULTADO -->
        <div id="resultado">
          <div class="tools no-print">
            <button class="btn" id="btnPdf" type="button">⬇ Descargar PDF / Imprimir</button>
            <label><input type="checkbox" id="chkTexto" checked> Incluir texto en las páginas</label>
            <button class="btn alt" id="btnNuevo" type="button">Crear otro</button>
          </div>
          <p class="hint center no-print" style="margin-top:-12px">En el cuadro de impresión elige «Guardar como PDF».</p>
          <div id="book" class="book"></div>
        </div>
      </div>
    </div>
  </section>

  <!-- PRECIOS -->
  <section id="precios" class="band">
    <div class="wrap">
      <h2 class="center">Precios</h2>
      <p class="center sub">Pagas por cuento creado. Sin suscripciones ni permanencia.</p>
      <div class="grid4">
        <div class="card price">
          <h3>1 cuento personalizado</h3><div class="amt">2,99 €</div>
          <p>Un cuento creado con tu idea</p>
          <ul><li>Dibujos para colorear</li><li>PDF listo para imprimir</li><li class="no">Personaje coherente</li></ul>
          <p style="margin-top:18px"><a class="btn alt" href="#crear" data-plan="personalizado">Elegir</a></p>
        </div>
        <div class="card price pop">
          <span class="tag">Más elegido</span>
          <h3>1 cuento premium</h3><div class="amt">4,99 €</div>
          <p>Tu protagonista en todas las páginas</p>
          <ul><li>Dibujos para colorear</li><li>PDF listo para imprimir</li><li>Personaje coherente</li></ul>
          <p style="margin-top:18px"><a class="btn" href="#crear" data-plan="premium">Elegir</a></p>
        </div>
        <div class="card price">
          <h3>Pack de 3 cuentos</h3><div class="amt">6,99 €</div>
          <p>Sale a 2,33 € por cuento</p>
          <ul><li>3 cuentos para crear cuando quieras</li><li>Dibujos para colorear</li><li>PDF listo para imprimir</li></ul>
          <p style="margin-top:18px"><a class="btn alt" href="#crear">Elegir</a></p>
        </div>
        <div class="card price">
          <span class="tag save">Mejor precio</span>
          <h3>Pack de 10 cuentos</h3><div class="amt">14,99 €</div>
          <p>Sale a 1,50 € por cuento</p>
          <ul><li>10 cuentos para crear cuando quieras</li><li>Ideal para aulas y hospitales</li><li>PDF listo para imprimir</li></ul>
          <p style="margin-top:18px"><a class="btn alt" href="#crear">Elegir</a></p>
        </div>
      </div>
      <p class="center sub" style="margin:32px auto 0">¿Necesitas más cuentos para tu centro? Escríbenos a <a style="color:var(--sun)" href="mailto:creacuentosinfa@gmail.com">creacuentosinfa@gmail.com</a></p>
    </div>
  </section>

  <!-- FAQ -->
  <section id="faq">
    <div class="wrap">
      <h2 class="center">Preguntas frecuentes</h2>
      <p class="center sub">&nbsp;</p>
      <details><summary>¿Quién crea los cuentos y los dibujos?</summary><p>Los textos y las ilustraciones se generan con inteligencia artificial a partir de tu idea. Recomendamos que un adulto revise el cuento antes de compartirlo con los niños.</p></details>
      <details><summary>¿Puedo pedir personajes de películas o dibujos animados?</summary><p>No. Para respetar los derechos de autor, el servicio crea personajes originales. Puedes describir cómo quieres que sea el tuyo.</p></details>
      <details><summary>¿Qué datos guardáis?</summary><p>Solo lo necesario para generar el cuento y gestionar el pago. Pedimos no incluir nombres completos ni datos de salud en las ideas.</p></details>
      <details><summary>¿Puedo imprimirlo en el colegio u hospital?</summary><p>Sí. El PDF está pensado para imprimir en blanco y negro en tamaño A4.</p></details>
    </div>
  </section>
</main>

<footer>
  <div class="wrap cols">
    <div>
      <strong style="color:#fff">CreaCuentosInfa</strong><br>
      Cuentos para colorear creados con IA.
    </div>
    <div>
      <a href="#" onclick="return false">Aviso legal</a> ·
      <a href="#" onclick="return false">Privacidad</a> ·
      <a href="#" onclick="return false">Cookies</a><br>
      <a href="mailto:creacuentosinfa@gmail.com">creacuentosinfa@gmail.com</a>
    </div>
  </div>
</footer>

<script>
/* ============================================================
   CONFIGURACIÓN
   Cuando tengas tu servidor intermedio (el que llama a las IAs
   con tus claves), pon aquí su dirección. Ejemplo:
     const API_URL = "https://api.creacuentosinfa.com/generar";
   Si queda vacío, la web funciona en MODO DEMOSTRACIÓN.

   El servidor debe aceptar POST con JSON:
     { idea, paginas, edad, tono, plan, personaje }
   y devolver JSON:
     { titulo: "…", paginas: [ { texto: "…", imagen: "https://… o data:image/png;base64,…" }, … ] }
   ============================================================ */
const API_URL = "";
const MAX_PAGINAS = 20;

const $ = id => document.getElementById(id);
const form = $("form"), idea = $("idea");

idea.addEventListener("input", () => $("cnt").textContent = idea.value.length);

/* Tipo de cuento: el personalizado no permite elegir personaje coherente */
function aplicarPlan(){
  const premium = $("plan").value === "premium";
  const p = $("personaje");
  p.disabled = !premium;
  if (!premium) p.value = "";
  $("personajeHint").textContent = premium
    ? "Cuanto mejor lo describas, más parecido saldrá en todas las páginas."
    : "Disponible solo en el cuento premium (4,99 €).";
}
$("plan").addEventListener("change", aplicarPlan);
document.querySelectorAll("[data-plan]").forEach(a => a.addEventListener("click", () => {
  $("plan").value = a.dataset.plan; aplicarPlan();
}));
aplicarPlan();

function showErr(m){ const e=$("err"); e.textContent=m; e.style.display="block"; }
function clearErr(){ $("err").style.display="none"; }
function esc(s){ return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c])); }

form.addEventListener("submit", async ev => {
  ev.preventDefault(); clearErr();
  const data = {
    idea: idea.value.trim(),
    paginas: parseInt($("paginas").value,10),
    edad: $("edad").value,
    tono: $("tono").value,
    plan: $("plan").value,
    personaje: $("plan").value === "premium" ? $("personaje").value.trim() : ""
  };
  if (data.idea.length < 10) return showErr("Cuéntanos un poco más de tu idea (mínimo 10 caracteres).");
  if (!(data.paginas >= 1 && data.paginas <= MAX_PAGINAS)) return showErr("Elige entre 1 y " + MAX_PAGINAS + " páginas.");
  if (!$("ok").checked) return showErr("Debes confirmar que has leído la política de privacidad.");

  $("go").disabled = true; $("resultado").style.display = "none";
  $("progress").style.display = "block"; setProg(8, "Escribiendo la historia…");

  try {
    const cuento = API_URL ? await generarReal(data) : await generarDemo(data);
    pintar(cuento);
  } catch (e) {
    console.error(e);
    showErr("No hemos podido crear el cuento. Inténtalo de nuevo en unos minutos.");
  } finally {
    $("go").disabled = false; $("progress").style.display = "none";
  }
});

function setProg(p, t){ $("progBar").style.width = p + "%"; if (t) $("progTxt").textContent = t; }

async function generarReal(data){
  setProg(20, "Dibujando las páginas… puede tardar un minuto");
  const r = await fetch(API_URL, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(data)
  });
  if (!r.ok) throw new Error("HTTP " + r.status);
  const j = await r.json();
  if (!j || !Array.isArray(j.paginas) || !j.paginas.length) throw new Error("Respuesta no válida");
  setProg(100, "¡Listo!");
  return j;
}

/* ---------- Modo demostración ---------- */
const sleep = ms => new Promise(r => setTimeout(r, ms));
async function generarDemo(d){
  const n = d.paginas, pasos = [];
  for (let i = 1; i <= n; i++){
    setProg(10 + 85 * i / n, "Dibujando página " + i + " de " + n + "…");
    await sleep(250);
  }
  const prot = d.personaje || "nuestro protagonista";
  const frases = [
    "Había una vez " + prot + ", que vivía en un lugar lleno de colores.",
    "Un día, algo extraordinario despertó su curiosidad.",
    "Decidió salir a explorar, con ganas de aventura.",
    "En el camino conoció a nuevos amigos muy especiales.",
    "Juntos superaron un pequeño problema con ingenio y cariño.",
    "Y al final del día, todos regresaron a casa con una sonrisa."
  ];
  return {
    titulo: "Cuento de ejemplo",
    paginas: Array.from({length:n}, (_,i) => ({
      texto: i === 0 ? frases[0] : (i === n-1 && n>1 ? frases[5] : frases[1 + (i-1) % 4]),
      imagen: "data:image/svg+xml;utf8," + encodeURIComponent(escena(i))
    })),
    demo: true,
    ideaOriginal: d.idea
  };
}
function escena(i){
  const s='fill="none" stroke="#000" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"';
  const sol='<circle cx="320" cy="80" r="30" '+s+'/><path d="M320 28v14M320 118v14M268 80h14M358 80h14M284 44l10 10M346 106l10 10M356 44l-10 10M294 106l-10 10" '+s+'/>';
  const nube='<path d="M70 110q0-28 28-28 8-20 34-14 22-6 30 18 24 2 24 24H70z" '+s+'/>';
  const suelo='<path d="M0 330q100-30 200 0t200 0" '+s+'/>';
  const arbol='<path d="M90 330V250" '+s+'/><circle cx="90" cy="220" r="46" '+s+'/>';
  const casa='<path d="M230 330V250h110v80M215 255l70-55 70 55" '+s+'/><rect x="270" y="285" width="26" height="45" '+s+'/>';
  const estrella='<path d="M200 90l12 26 28 3-21 19 6 28-25-14-25 14 6-28-21-19 28-3z" '+s+'/>';
  const pez='<path d="M110 220q60-60 130 0q-70 60-130 0zM240 220l50-34v68z" '+s+'/><circle cx="145" cy="212" r="5" fill="#000"/><path d="M60 300q20-14 40 0t40 0t40 0t40 0t40 0" '+s+'/>';
  const luna='<path d="M240 60a60 60 0 1 0 50 100a70 70 0 0 1-50-100z" '+s+'/>'+estrella.replace('M200 90','M120 120');
  const v=[sol+nube+suelo+arbol+casa, nube+sol+suelo+casa, estrella+luna+suelo+arbol, pez+nube, sol+suelo+arbol+arbol.replace(/90/g,'200').replace(/250/g,'270')];
  return '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 400"><rect width="400" height="400" fill="#fff"/>'+v[i % v.length]+'</svg>';
}

/* ---------- Pintar resultado ---------- */
function pintar(c){
  const book = $("book");
  let h = '<div class="sheet cover"><h2>' + esc(c.titulo || "Mi cuento") + '</h2><p class="num">Un cuento para colorear · CreaCuentosInfa</p></div>';
  c.paginas.forEach((p, i) => {
    h += '<div class="sheet"><div class="art"><img alt="Dibujo para colorear de la página ' + (i+1) + '" src="' + esc(p.imagen) + '"></div>'
       + '<div class="txt">' + esc(p.texto || "") + '</div><div class="num">Página ' + (i+1) + '</div></div>';
  });
  book.innerHTML = h;
  $("resultado").style.display = "block";
  $("resultado").scrollIntoView({behavior:"smooth", block:"start"});
}

$("btnPdf").addEventListener("click", () => window.print());
$("chkTexto").addEventListener("change", e => document.body.classList.toggle("hide-text", !e.target.checked));
$("btnNuevo").addEventListener("click", () => {
  $("resultado").style.display = "none";
  form.scrollIntoView({behavior:"smooth"});
});
</script>
</body>
</html>
<script async src="/.netlify/scripts/ar" data-netlify-deploy-id="6b0f1359370fe4f372a6e28d" data-netlify-site-id="bcc377cb-71f0-478f-8344-a09e119391da" data-agent-runner-id="6b0f0e43cc0ace4290a023ef"></script>
<script async src="/.netlify/scripts/hud?variant=owner-private" data-nf-variant="owner-private" data-netlify-site-id="bcc377cb-71f0-478f-8344-a09e119391da" data-app-host="app.netlify.com"></script>
