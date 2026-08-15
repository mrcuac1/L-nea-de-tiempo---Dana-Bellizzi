<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>La Bitácora del Canal · 1972–2016</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,600;0,700;0,800;1,500;1,600&family=Source+Serif+4:ital,wght@0,400;0,500;0,600;1,400;1,500&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --paper: #ECE4CE;
    --paper-deep: #E1D6B8;
    --paper-line: #C9B98D;
    --navy: #132D46;
    --navy-deep: #0B1E30;
    --navy-soft: #2C4B67;
    --brass: #B1852E;
    --brass-light: #D6AA55;
    --rust: #9A3A2A;
    --ink: #2B2620;
    --ink-soft: #5B5344;
    --paper-rgb: 236,228,206;
  }

  *{ box-sizing:border-box; }
  html{ scroll-behavior:smooth; }

  body{
    margin:0;
    background:
      radial-gradient(1200px 600px at 15% -10%, rgba(177,133,46,0.10), transparent 60%),
      var(--paper);
    background-image:
      radial-gradient(1200px 600px at 15% -10%, rgba(177,133,46,0.10), transparent 60%),
      repeating-linear-gradient(0deg, rgba(43,38,32,0.035) 0px, rgba(43,38,32,0.035) 1px, transparent 1px, transparent 96px),
      repeating-linear-gradient(90deg, rgba(43,38,32,0.035) 0px, rgba(43,38,32,0.035) 1px, transparent 1px, transparent 96px),
      var(--paper);
    color:var(--ink);
    font-family:'Source Serif 4', Georgia, serif;
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }

  ::selection{ background:var(--brass-light); color:var(--navy-deep); }

  /* ---------- HERO ---------- */
  .hero{
    position:relative;
    background:
      linear-gradient(180deg, var(--navy-deep) 0%, var(--navy) 62%, var(--navy) 100%);
    color:var(--paper);
    padding:5.4rem 1.5rem 6.5rem;
    overflow:hidden;
    text-align:center;
    isolation:isolate;
  }
  .hero::before{
    content:"";
    position:absolute; inset:0;
    background-image:
      repeating-linear-gradient(90deg, rgba(236,228,206,0.05) 0, rgba(236,228,206,0.05) 1px, transparent 1px, transparent 70px),
      repeating-linear-gradient(0deg, rgba(236,228,206,0.05) 0, rgba(236,228,206,0.05) 1px, transparent 1px, transparent 70px);
    mask-image:radial-gradient(80% 70% at 50% 30%, black, transparent);
    z-index:0;
  }
  .hero-content{ position:relative; z-index:1; max-width:760px; margin:0 auto; }
  .hero-eyebrow{
    font-family:'IBM Plex Mono', monospace;
    letter-spacing:.28em;
    text-transform:uppercase;
    font-size:.72rem;
    color:var(--brass-light);
    margin-bottom:1.4rem;
    display:flex; align-items:center; justify-content:center; gap:.7rem;
  }
  .hero-eyebrow .rule{ width:34px; height:1px; background:rgba(214,170,85,0.55); }
  .hero h1{
    font-family:'Playfair Display', serif;
    font-weight:700;
    font-size:clamp(2.4rem, 6vw, 4.1rem);
    line-height:1.06;
    margin:0 0 1.1rem;
    letter-spacing:-0.01em;
  }
  .hero h1 em{ font-style:italic; font-weight:500; color:var(--brass-light); }
  .hero p.lede{
    font-size:clamp(1rem, 1.6vw, 1.18rem);
    line-height:1.7;
    color:rgba(236,228,206,0.82);
    max-width:560px;
    margin:0 auto 2.6rem;
    font-style:italic;
  }
  .hero-range{
    display:inline-flex; gap:0; border:1px solid rgba(214,170,85,0.4);
    border-radius:3px; overflow:hidden;
    font-family:'IBM Plex Mono', monospace;
    font-size:.82rem;
  }
  .hero-range span{ padding:.65rem 1.3rem; }
  .hero-range span:first-child{ background:rgba(214,170,85,0.14); color:var(--brass-light); border-right:1px solid rgba(214,170,85,0.4); }
  .hero-range span:last-child{ color:rgba(236,228,206,0.7); }

  /* water-line signature under hero */
  .waterline{
    position:relative; height:64px; margin-top:-1px;
    background:var(--navy);
  }
  .waterline svg{ display:block; width:100%; height:64px; }

  /* ---------- INTRO STRIP ---------- */
  .intro{
    max-width:680px; margin:3.6rem auto 1rem; padding:0 1.6rem;
    text-align:center;
  }
  .intro p{
    color:var(--ink-soft); line-height:1.75; font-size:1.02rem;
  }
  .intro .tag{
    font-family:'IBM Plex Mono', monospace; font-size:.7rem; letter-spacing:.22em;
    text-transform:uppercase; color:var(--rust); margin-bottom:.9rem; display:block;
  }

  /* ---------- TIMELINE ---------- */
  .timeline-wrap{
    position:relative;
    max-width:920px;
    margin:3.2rem auto 2rem;
    padding:0 1.5rem 2rem;
  }

  .channel{
    position:absolute;
    left:44px;
    top:0; bottom:0;
    width:3px;
    background:var(--paper-line);
    border-radius:2px;
  }
  .channel-fill{
    position:absolute; left:0; top:0; width:100%; height:0%;
    background:linear-gradient(180deg, var(--brass) 0%, var(--navy-soft) 55%, var(--rust) 100%);
    border-radius:2px;
    transition:height .12s linear;
  }

  @media (min-width:720px){
    .channel{ left:50%; margin-left:-1.5px; }
  }

  .event{
    position:relative;
    padding:0 0 0 92px;
    margin-bottom:3rem;
    opacity:0;
    transform:translateY(28px);
    transition:opacity .7s cubic-bezier(.2,.7,.2,1), transform .7s cubic-bezier(.2,.7,.2,1);
  }
  .event.in-view{ opacity:1; transform:translateY(0); }

  @media (min-width:720px){
    .event{ width:calc(50% - 56px); padding:0 0 0 56px; }
    .event:nth-child(odd){ margin-left:0; text-align:right; padding:0 56px 0 0; }
    .event:nth-child(even){ margin-left:calc(50% + 56px); }
  }

  .marker{
    position:absolute;
    top:2px;
    left:14px;
    width:60px; height:60px;
    border-radius:50%;
    background:var(--paper);
    border:2px solid var(--navy);
    display:flex; align-items:center; justify-content:center;
    box-shadow:0 3px 0 rgba(43,38,32,0.12);
    z-index:2;
  }
  @media (min-width:720px){
    .event:nth-child(odd) .marker{ left:auto; right:-30px; }
    .event:nth-child(even) .marker{ left:-30px; }
  }
  .marker svg{ width:30px; height:30px; }
  .marker .ring{
    position:absolute; inset:-7px; border-radius:50%;
    border:1px dashed rgba(19,45,70,0.28);
    transform:rotate(0deg);
    transition:transform 1.1s cubic-bezier(.2,.7,.2,1);
  }
  .event.in-view .marker .ring{ transform:rotate(160deg); }

  .num{
    font-family:'IBM Plex Mono', monospace;
    font-size:.68rem; letter-spacing:.18em;
    color:var(--rust); text-transform:uppercase;
    display:block; margin-bottom:.5rem;
  }
  .date{
    font-family:'IBM Plex Mono', monospace;
    font-size:.86rem; color:var(--navy-soft);
    background:rgba(19,45,70,0.07);
    display:inline-block; padding:.22rem .6rem; border-radius:3px;
    margin-bottom:.7rem; font-weight:500;
  }
  .card{
    background:linear-gradient(180deg, rgba(255,253,246,0.55), rgba(255,253,246,0.28));
    border:1px solid rgba(19,45,70,0.14);
    border-radius:6px;
    padding:1.5rem 1.6rem;
    box-shadow:0 1px 0 rgba(255,255,255,0.5) inset, 0 10px 24px -18px rgba(11,30,48,0.4);
  }

  .photo{
    position:relative;
    width:100%;
    aspect-ratio:16/10.5;
    overflow:hidden;
    border-radius:4px;
    margin-bottom:1.1rem;
    border:1px solid rgba(19,45,70,0.18);
    background:
      radial-gradient(120% 140% at 20% 0%, rgba(177,133,46,0.10), transparent 60%),
      var(--paper-deep);
    box-shadow:inset 0 0 0 1px rgba(255,255,255,0.4), 0 10px 22px -16px rgba(11,30,48,0.45);
  }
  .photo svg{
    position:absolute; inset:0;
    width:100%; height:100%;
    transform:scale(1.04);
    opacity:0;
    transition:opacity .8s ease, transform 5s cubic-bezier(.2,.7,.2,1);
  }
  .event.in-view .photo svg{ opacity:1; transform:scale(1); }
  .photo::after{
    content:"";
    position:absolute; inset:0;
    background:
      repeating-linear-gradient(90deg, rgba(19,45,70,0.035) 0px, rgba(19,45,70,0.035) 1px, transparent 1px, transparent 18px);
    pointer-events:none;
  }
  .photo::before{
    content:"";
    position:absolute; inset:0;
    box-shadow:inset 0 0 0 1px rgba(19,45,70,0.1), inset 0 0 26px rgba(19,45,70,0.12);
    z-index:2;
    pointer-events:none;
  }
  .photo-credit{
    position:absolute; left:8px; bottom:6px; z-index:2;
    font-family:'IBM Plex Mono', monospace;
    font-size:.6rem; letter-spacing:.06em;
    color:var(--navy-soft);
    opacity:.75;
  }
  .event h3{
    font-family:'Playfair Display', serif;
    font-weight:700; font-size:1.32rem;
    color:var(--navy);
    margin:0 0 .6rem;
    line-height:1.25;
  }
  .event .desc{
    font-size:.98rem; line-height:1.68; color:var(--ink);
    margin:0 0 1rem;
  }
  .reflect{
    border-left:2px solid var(--rust);
    padding-left:.9rem;
    margin:0;
    font-style:italic;
    font-size:.92rem;
    line-height:1.65;
    color:var(--ink-soft);
  }
  @media (min-width:720px){
    .event:nth-child(odd) .reflect{ border-left:none; border-right:2px solid var(--rust); padding-left:0; padding-right:.9rem; }
  }
  .reflect::before{
    content:"Nota del cronista — ";
    font-family:'IBM Plex Mono', monospace;
    font-style:normal;
    font-size:.66rem;
    letter-spacing:.08em;
    text-transform:uppercase;
    color:var(--rust);
    display:block;
    margin-bottom:.3rem;
  }

  /* ---------- FOOTER ---------- */
  .closing{
    max-width:680px; margin:1rem auto 5rem; padding:0 1.6rem;
    text-align:center;
  }
  .closing .divider{
    width:1px; height:44px; background:var(--paper-line); margin:0 auto 1.6rem;
  }
  .closing h4{
    font-family:'Playfair Display', serif; font-style:italic; font-weight:600;
    font-size:1.3rem; color:var(--navy); margin:0 0 .8rem;
  }
  .closing p{ color:var(--ink-soft); line-height:1.7; font-size:.96rem; }

  footer.site{
    background:var(--navy-deep); color:rgba(236,228,206,0.55);
    text-align:center; padding:2rem 1.5rem;
    font-family:'IBM Plex Mono', monospace; font-size:.72rem; letter-spacing:.08em;
  }

  @media (prefers-reduced-motion: reduce){
    *{ transition:none !important; scroll-behavior:auto !important; }
  }
</style>
</head>
<body>

<header class="hero">
  <div class="hero-content">
    <div class="hero-eyebrow"><span class="rule"></span>REPÚBLICA DE PANAMÁ · CRÓNICA NACIONAL<span class="rule"></span></div>
    <h1>La Bitácora <em>del Canal</em></h1>
    <p class="lede">Diez esclusas de la memoria: del régimen militar de 1972 a las nuevas compuertas de 2016, el registro de cómo Panamá recuperó, palmo a palmo, el control de su propio territorio.</p>
    <div class="hero-range"><span>1972</span><span>→ 2016</span></div>
  </div>
</header>

<div class="waterline">
  <svg viewBox="0 0 1200 64" preserveAspectRatio="none">
    <path d="M0,20 C150,50 350,0 600,24 C850,48 1050,4 1200,26 L1200,64 L0,64 Z" fill="#ECE4CE"></path>
  </svg>
</div>

<section class="intro">
  <span class="tag">Cómo leer esta bitácora</span>
  <p>Cada marca a lo largo del canal central representa una esclusa histórica: un punto donde el nivel de soberanía de la nación subió un peldaño más. Desplácese para abrir cada compuerta, en orden, tal como ocurrieron los hechos.</p>
</section>

<main class="timeline-wrap">
  <div class="channel"><div class="channel-fill" id="channelFill"></div></div>
  <div id="events"></div>
</main>

<section class="closing">
  <div class="divider"></div>
  <h4>De la Zona del Canal a la nación entera</h4>
  <p>Entre la primera piedra constitucional de 1972 y el tránsito inaugural del Cosco Shipping Panama en 2016, transcurrieron cuarenta y cuatro años de soberanía disputada, recuperada y, finalmente, ampliada.</p>
</section>

<footer class="site">BITÁCORA DEL CANAL — DIEZ EVENTOS CLAVE DE LA HISTORIA PANAMEÑA, 1972–2016</footer>

<script>
const events = [
  {
    num: "Esclusa 01 / 10",
    date: "11 de octubre de 1972",
    title: "Promulgación de la Constitución de 1972",
    desc: "Aprobación del texto constitucional por la Asamblea de Representantes de Corregimientos, institucionalizando el régimen militar torrijista.",
    reflect: "Legalizó el poder unipersonal del régimen mediante el Art. 277, instaurando la representación territorial por corregimientos.",
    caption: "La Carta Magna de 1972",
    scene: `<svg viewBox="0 0 400 260" xmlns="http://www.w3.org/2000/svg">
      <rect x="0" y="0" width="400" height="260" fill="none"/>
      <path d="M120 40h130a10 10 0 0 1 10 10v150a6 6 0 0 1-6 6H126a6 6 0 0 1-6-6V46a6 6 0 0 1 6-6z" fill="#EFE8D8" stroke="#132D46" stroke-width="2"/>
      <path d="M250 40v20a6 6 0 0 0 6 6h14" fill="none" stroke="#132D46" stroke-width="2"/>
      <g stroke="#132D46" stroke-width="1.3" opacity="0.75">
        <line x1="140" y1="80" x2="230" y2="80"/><line x1="140" y1="94" x2="230" y2="94"/>
        <line x1="140" y1="108" x2="215" y2="108"/><line x1="140" y1="122" x2="230" y2="122"/>
        <line x1="140" y1="136" x2="200" y2="136"/><line x1="140" y1="150" x2="230" y2="150"/>
        <line x1="140" y1="164" x2="210" y2="164"/>
      </g>
      <circle cx="205" cy="200" r="16" fill="#9A3A2A" opacity="0.9"/>
      <path d="M198 200l5 5 10-11" stroke="#EDE4CE" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M60 190q30-70 70-30" fill="none" stroke="#B1852E" stroke-width="2" opacity="0.6"/>
      <path d="M330 70q-25 60-60 40" fill="none" stroke="#B1852E" stroke-width="2" opacity="0.6"/>
    </svg>`
  },
  {
    num: "Esclusa 02 / 10",
    date: "7 de septiembre de 1977",
    title: "Firma de los Tratados Torrijos-Carter",
    desc: "Celebración de los acuerdos en la sede de la OEA en Washington D.C., pactando la entrega gradual del Canal de Panamá.",
    reflect: "Puso fecha de cumpleaños al enclave colonial de la Zona del Canal y redefinió la soberanía territorial del país.",
    caption: "El acuerdo de Washington D.C.",
    scene: `<svg viewBox="0 0 400 260" xmlns="http://www.w3.org/2000/svg">
      <rect x="60" y="150" width="280" height="8" fill="#132D46" opacity="0.85"/>
      <path d="M120 158v-40l40-14 40 14v40" fill="none" stroke="#132D46" stroke-width="2"/>
      <path d="M200 158v-40l40-14 40 14v40" fill="none" stroke="#132D46" stroke-width="2"/>
      <path d="M110 158l0-6h180l0 6" fill="none" stroke="#132D46" stroke-width="2"/>
      <g>
        <circle cx="150" cy="80" r="14" fill="#EFE8D8" stroke="#132D46" stroke-width="2"/>
        <path d="M138 108q12-14 24 0" fill="#EFE8D8" stroke="#132D46" stroke-width="2"/>
        <circle cx="250" cy="80" r="14" fill="#EFE8D8" stroke="#9A3A2A" stroke-width="2"/>
        <path d="M238 108q12-14 24 0" fill="#EFE8D8" stroke="#9A3A2A" stroke-width="2"/>
      </g>
      <path d="M165 118l35 6 35-6" fill="none" stroke="#B1852E" stroke-width="3" stroke-linecap="round"/>
      <path d="M196 122l4 4-4 4" fill="none" stroke="#B1852E" stroke-width="2" stroke-linecap="round"/>
      <rect x="170" y="200" width="60" height="34" rx="2" fill="#EFE8D8" stroke="#132D46" stroke-width="1.6"/>
      <line x1="178" y1="212" x2="222" y2="212" stroke="#132D46" stroke-width="1.2"/>
      <line x1="178" y1="220" x2="210" y2="220" stroke="#132D46" stroke-width="1.2"/>
      <path d="M226 226q6-4 10 2" stroke="#9A3A2A" stroke-width="1.6" fill="none"/>
    </svg>`
  },
  {
    num: "Esclusa 03 / 10",
    date: "31 de julio de 1981",
    title: "Muerte del General Omar Torrijos Herrera",
    desc: "Deceso del líder militar en un accidente aéreo en Cerro Marta, Provincia de Coclé.",
    reflect: "Desató una pugna interna en la Guardia Nacional que derivó en la radicalización autoritaria de Manuel Antonio Noriega.",
    caption: "Cerro Marta, Coclé",
    scene: `<svg viewBox="0 0 400 260" xmlns="http://www.w3.org/2000/svg">
      <path d="M0 190l60-70 40 30 50-90 60 80 40-30 60 60 90-40v90H0z" fill="#132D46" opacity="0.08"/>
      <path d="M0 195l70-85 55 35 55-100 60 90 45-35 65 65 50-30v95H0z" fill="none" stroke="#132D46" stroke-width="2"/>
      <g transform="translate(255,95) rotate(24)">
        <path d="M-26 0h52M0 -8v16M-10 -10l10 -6 10 6" stroke="#9A3A2A" stroke-width="2.4" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
      </g>
      <path d="M255 105q-6 22 -18 34" stroke="#9A3A2A" stroke-width="1.4" fill="none" stroke-dasharray="2 4" opacity="0.8"/>
      <g stroke="#B1852E" stroke-width="1.6" opacity="0.85">
        <path d="M170 210q10-16 20 0" fill="none"/>
        <path d="M190 210q10-16 20 0" fill="none"/>
        <path d="M210 210q10-16 20 0" fill="none"/>
      </g>
      <line x1="150" y1="215" x2="250" y2="215" stroke="#132D46" stroke-width="1.6"/>
    </svg>`
  },
  {
    num: "Esclusa 04 / 10",
    date: "9 de junio de 1987",
    title: "Surgimiento de la Cruzada Civilista Nacional",
    desc: "Ola de manifestaciones de protesta pacífica encabezadas por la sociedad civil tras las revelaciones del coronel Roberto Díaz Herrera.",
    reflect: "Representó el despertar democrático de las clases medias y comerciales frente a la dictadura represiva.",
    caption: "La marcha de los pañuelos blancos",
    scene: `<svg viewBox="0 0 400 260" xmlns="http://www.w3.org/2000/svg">
      <path d="M170 40l14 60h-28z" fill="none" stroke="#132D46" stroke-width="1.6"/>
      <rect x="158" y="100" width="24" height="50" fill="none" stroke="#132D46" stroke-width="1.6"/>
      <g stroke="#132D46" stroke-width="1.8" fill="none" stroke-linecap="round">
        <path d="M60 220q10-40 30-10q10-30 30 0q8-24 26 0q10-30 32 0q8-26 28 0q10-30 30 0q8-24 26 0q10-30 30 0" />
      </g>
      <g fill="#EDE4CE" stroke="#9A3A2A" stroke-width="1.4">
        <circle cx="90" cy="196" r="5"/><circle cx="130" cy="188" r="5"/><circle cx="170" cy="196" r="5"/>
        <circle cx="210" cy="186" r="5"/><circle cx="250" cy="196" r="5"/><circle cx="290" cy="188" r="5"/>
        <circle cx="320" cy="198" r="5"/>
      </g>
      <g stroke="#132D46" stroke-width="1.3" fill="none">
        <path d="M90 201v18M130 193v18M170 201v18M210 191v18M250 201v18M290 193v18M320 203v18"/>
      </g>
      <g fill="none" stroke="#B1852E" stroke-width="1.6">
        <path d="M100 178l14 -4 -2 10z"/>
        <path d="M240 178l14 -4 -2 10z"/>
        <path d="M300 180l14 -4 -2 10z"/>
      </g>
    </svg>`
  },
  {
    num: "Esclusa 05 / 10",
    date: "7 de mayo de 1989",
    title: "Anulación de las Elecciones Generales",
    desc: "Desconocimiento formal de la aplastante victoria electoral de la nómina opositora de la ADO-Civilista.",
    reflect: "Agotó la vía política de salida pacífica, acelerando el aislamiento internacional e intervención externa.",
    caption: "La urna desconocida",
    scene: `<svg viewBox="0 0 400 260" xmlns="http://www.w3.org/2000/svg">
      <g transform="rotate(-9 200 150)">
        <path d="M155 110h90l-8 90a8 8 0 0 1-8 8h-58a8 8 0 0 1-8-8z" fill="#EFE8D8" stroke="#132D46" stroke-width="2"/>
        <rect x="150" y="98" width="100" height="16" rx="3" fill="none" stroke="#132D46" stroke-width="2"/>
        <rect x="188" y="82" width="24" height="20" fill="none" stroke="#132D46" stroke-width="2"/>
      </g>
      <g stroke="#9A3A2A" stroke-width="2" fill="none" stroke-linecap="round">
        <path d="M140 70l30 26M170 70l-30 26"/>
      </g>
      <g fill="#EDE4CE" stroke="#132D46" stroke-width="1.3">
        <rect x="80" y="185" width="26" height="18" transform="rotate(-18 93 194)"/>
        <rect x="270" y="175" width="26" height="18" transform="rotate(12 283 184)"/>
        <rect x="110" y="220" width="26" height="18" transform="rotate(8 123 229)"/>
      </g>
    </svg>`
  },
  {
    num: "Esclusa 06 / 10",
    date: "20 de diciembre de 1989",
    title: 'Invasión de EE. UU. a Panamá ("Causa Justa")',
    desc: "Despliegue masivo de fuerzas militares estadounidenses para deponer al régimen de Manuel Antonio Noriega.",
    reflect: "Punto de quiebre sangriento que abolió el militarismo a costa de vidas humanas y severos daños materiales.",
    caption: '"Causa Justa", 20 de diciembre',
    scene: `<svg viewBox="0 0 400 260" xmlns="http://www.w3.org/2000/svg">
      <g fill="none" stroke="#132D46" stroke-width="1.6">
        <rect x="30" y="150" width="34" height="70"/><rect x="80" y="120" width="34" height="100"/>
        <rect x="130" y="160" width="34" height="60"/><rect x="290" y="130" width="34" height="90"/>
        <rect x="340" y="155" width="30" height="65"/>
      </g>
      <g stroke="#132D46" stroke-width="1" opacity="0.5">
        <line x1="90" y1="130" x2="90" y2="215"/><line x1="100" y1="130" x2="100" y2="215"/>
        <line x1="300" y1="140" x2="300" y2="215"/><line x1="310" y1="140" x2="310" y2="215"/>
      </g>
      <g transform="translate(210,90)">
        <path d="M-38 0h76M0 -6v-16M-16 -22h32M-30 8l-14 -4M30 8l14 -4" stroke="#9A3A2A" stroke-width="2.4" fill="none" stroke-linecap="round"/>
        <ellipse cx="0" cy="0" rx="20" ry="7" fill="#EFE8D8" stroke="#9A3A2A" stroke-width="1.6"/>
      </g>
      <path d="M170 96l-70 60" stroke="#B1852E" stroke-width="1.4" stroke-dasharray="2 5" opacity="0.85"/>
      <path d="M250 96l70 60" stroke="#B1852E" stroke-width="1.4" stroke-dasharray="2 5" opacity="0.85"/>
      <line x1="0" y1="220" x2="400" y2="220" stroke="#132D46" stroke-width="1.8"/>
    </svg>`
  },
  {
    num: "Esclusa 07 / 10",
    date: "8 de mayo de 1994",
    title: "Elecciones de la Reconstrucción Democrática",
    desc: "Comicios organizados por un renovado Tribunal Electoral en los que resulta electo Ernesto Pérez Balladares (PRD).",
    reflect: "Consolidó la alternancia pacífica del poder y probó la madurez de la institucionalidad electoral pos-invasión.",
    caption: "El Tribunal Electoral renovado",
    scene: `<svg viewBox="0 0 400 260" xmlns="http://www.w3.org/2000/svg">
      <g stroke="#B1852E" stroke-width="1.6" opacity="0.8">
        <line x1="200" y1="30" x2="200" y2="60"/>
        <line x1="200" y1="30" x2="230" y2="45"/><line x1="200" y1="30" x2="170" y2="45"/>
        <line x1="200" y1="30" x2="245" y2="70"/><line x1="200" y1="30" x2="155" y2="70"/>
      </g>
      <circle cx="200" cy="30" r="8" fill="#EFE8D8" stroke="#B1852E" stroke-width="1.8"/>
      <path d="M150 120h100l-8 90a8 8 0 0 1-8 8h-68a8 8 0 0 1-8-8z" fill="#EFE8D8" stroke="#132D46" stroke-width="2"/>
      <rect x="145" y="108" width="110" height="16" rx="3" fill="none" stroke="#132D46" stroke-width="2"/>
      <path d="M175 130v-2a25 25 0 0 1 50 0v2" fill="none" stroke="#132D46" stroke-width="1.6"/>
      <path d="M182 165l14 16 26 -30" fill="none" stroke="#9A3A2A" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>`
  },
  {
    num: "Esclusa 08 / 10",
    date: "31 de diciembre de 1999",
    title: "Reversión Total del Canal de Panamá",
    desc: "Arriado de la bandera estadounidense e izada soberana de la bandera panameña en el Edificio de la Administración del Canal.",
    reflect: "Consumación del sueño generacional de soberanía plena, control interoceánico e integración territorial total.",
    caption: "Edificio de la Administración del Canal",
    scene: `<svg viewBox="0 0 400 260" xmlns="http://www.w3.org/2000/svg">
      <rect x="120" y="120" width="160" height="90" fill="none" stroke="#132D46" stroke-width="2"/>
      <path d="M110 120l90-40 90 40" fill="none" stroke="#132D46" stroke-width="2"/>
      <g stroke="#132D46" stroke-width="1.2" opacity="0.8">
        <line x1="145" y1="140" x2="145" y2="205"/><line x1="175" y1="140" x2="175" y2="205"/>
        <line x1="225" y1="140" x2="225" y2="205"/><line x1="255" y1="140" x2="255" y2="205"/>
      </g>
      <line x1="200" y1="80" x2="200" y2="20" stroke="#132D46" stroke-width="2.2"/>
      <path d="M200 22h30l-8 9 8 9h-30z" fill="#EFE8D8" stroke="#9A3A2A" stroke-width="1.6"/>
      <circle cx="210" cy="28" r="2.6" fill="#132D46"/>
      <circle cx="218" cy="33" r="2.6" fill="#132D46"/>
      <circle cx="210" cy="37" r="2.6" fill="#132D46"/>
      <rect x="200" y="36" width="30" height="4" fill="#9A3A2A" opacity="0.9"/>
      <line x1="100" y1="210" x2="300" y2="210" stroke="#132D46" stroke-width="1.8"/>
    </svg>`
  },
  {
    num: "Esclusa 09 / 10",
    date: "22 de octubre de 2006",
    title: "Referéndum para la Ampliación del Canal",
    desc: "Aprobación popular mediante votación nacional del proyecto de construcción del tercer juego de esclusas.",
    reflect: "Decisión soberana que garantizó la competitividad logística y económica de Panamá en el comercio global.",
    caption: "Papeleta del referéndum, 2006",
    scene: `<svg viewBox="0 0 400 260" xmlns="http://www.w3.org/2000/svg">
      <rect x="90" y="60" width="220" height="130" rx="4" fill="#EFE8D8" stroke="#132D46" stroke-width="2"/>
      <line x1="200" y1="60" x2="200" y2="190" stroke="#132D46" stroke-width="1.6"/>
      <rect x="98" y="70" width="94" height="34" fill="#132D46" opacity="0.08"/>
      <text x="145" y="94" font-family="IBM Plex Mono, monospace" font-size="22" fill="#132D46" text-anchor="middle" font-weight="600">SÍ</text>
      <text x="255" y="94" font-family="IBM Plex Mono, monospace" font-size="22" fill="#9A3A2A" text-anchor="middle" font-weight="600" opacity="0.55">NO</text>
      <path d="M120 130l16 16 30-34" fill="none" stroke="#B1852E" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
      <g fill="none" stroke="#132D46" stroke-width="1.6">
        <rect x="130" y="220" width="20" height="24"/><rect x="180" y="215" width="20" height="29"/>
        <rect x="230" y="220" width="20" height="24"/>
      </g>
    </svg>`
  },
  {
    num: "Esclusa 10 / 10",
    date: "26 de junio de 2016",
    title: "Inauguración del Canal Ampliado",
    desc: "Tránsito inaugural del buque Cosco Shipping Panama a través de las nuevas esclusas de Agua Clara y Cocolí.",
    reflect: "Consolidó al país como el principal nodo logístico del continente, dinamizando los ingresos del Tesoro Nacional.",
    caption: "Esclusas de Agua Clara, Colón",
    scene: `<svg viewBox="0 0 400 260" xmlns="http://www.w3.org/2000/svg">
      <path d="M20 200h360" stroke="#132D46" stroke-width="2"/>
      <g fill="none" stroke="#132D46" stroke-width="2">
        <path d="M90 200v-70M150 200v-70"/>
        <path d="M250 200v-70M310 200v-70"/>
      </g>
      <path d="M90 130h60M250 130h60" stroke="#B1852E" stroke-width="2"/>
      <g>
        <path d="M110 165h180l-14 22H124z" fill="#EFE8D8" stroke="#132D46" stroke-width="2"/>
        <rect x="130" y="140" width="26" height="25" fill="none" stroke="#9A3A2A" stroke-width="1.6"/>
        <rect x="160" y="140" width="26" height="25" fill="none" stroke="#132D46" stroke-width="1.6"/>
        <rect x="190" y="140" width="26" height="25" fill="none" stroke="#9A3A2A" stroke-width="1.6"/>
        <rect x="220" y="140" width="26" height="25" fill="none" stroke="#132D46" stroke-width="1.6"/>
        <rect x="250" y="140" width="20" height="25" fill="none" stroke="#9A3A2A" stroke-width="1.6"/>
      </g>
      <path d="M40 210q30-8 60 0M300 210q30-8 60 0" stroke="#132D46" stroke-width="1.2" fill="none" opacity="0.6"/>
    </svg>`
  }
];

const container = document.getElementById('events');
const wheelIcon = `<path d="M16 2a14 14 0 1 0 14 14A14 14 0 0 0 16 2zm0 4a10 10 0 0 1 9.9 8.5h-4.02a6 6 0 0 0-4.88-4.88V5.62A10 10 0 0 1 16 6zm-1 0v4.02a6 6 0 0 0-4.88 4.88H6.1A10 10 0 0 1 15 6zm-8.9 11h4.02a6 6 0 0 0 4.88 4.88v4.02A10 10 0 0 1 6.1 17zm10.9 9.9v-4.02a6 6 0 0 0 4.88-4.88h4.02A10 10 0 0 1 17 26.9z" fill="#132D46"/>`;

events.forEach((e) => {
  const el = document.createElement('article');
  el.className = 'event';
  el.innerHTML = `
    <div class="marker">
      <div class="ring"></div>
      <svg viewBox="0 0 32 32">${wheelIcon}</svg>
    </div>
    <span class="num">${e.num}</span>
    <span class="date">${e.date}</span>
    <div class="card">
      <div class="photo">
        ${e.scene}
        <span class="photo-credit">${e.caption}</span>
      </div>
      <h3>${e.title}</h3>
      <p class="desc">${e.desc}</p>
      <p class="reflect">${e.reflect}</p>
    </div>
  `;
  container.appendChild(el);
});

const io = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) entry.target.classList.add('in-view');
  });
}, { threshold: 0.22 });
document.querySelectorAll('.event').forEach(el => io.observe(el));

const fill = document.getElementById('channelFill');
const wrap = document.querySelector('.timeline-wrap');

function updateFill(){
  const rect = wrap.getBoundingClientRect();
  const vh = window.innerHeight;
  const total = rect.height;
  const progressed = Math.min(Math.max(vh * 0.6 - rect.top, 0), total);
  const pct = total > 0 ? (progressed / total) * 100 : 0;
  fill.style.height = pct + '%';
}

window.addEventListener('scroll', updateFill, { passive:true });
window.addEventListener('resize', updateFill);
updateFill();
</script>

</body>
</html>
