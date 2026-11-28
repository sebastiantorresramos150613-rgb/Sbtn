<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Portafolio artístico de Juan Sebastián Ortiz Ramos, bailarín de danza folclórica de Tibacuy, Cundinamarca.">
  <title>Juan Sebastián Ortiz Ramos | Bailarín</title>
  <style>
    :root {
      --vino: #702d3d;
      --dorado: #d6ad62;
      --crema: #fbf5eb;
      --tinta: #292321;
      --suave: #766b65;
      --blanco: #fffdf9;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      color: var(--tinta);
      background: var(--crema);
      font-family: Georgia, "Times New Roman", serif;
      line-height: 1.65;
    }
    header {
      min-height: 88vh;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      color: var(--blanco);
      background:
        radial-gradient(ellipse at 80% 25%, rgba(214,173,98,.22), transparent 34%),
        linear-gradient(135deg, rgba(35,22,26,.97), rgba(112,45,61,.94));
      padding: 26px clamp(22px, 7vw, 100px) 54px;
      position: relative;
      overflow: hidden;
    }
    header::after {
      content: "✦";
      position: absolute;
      right: 7%;
      bottom: 9%;
      font-size: clamp(150px, 28vw, 360px);
      color: rgba(255,255,255,.045);
      pointer-events: none;
    }
    nav { display:flex; justify-content:space-between; align-items:center; gap:20px; flex-wrap:wrap; }
    .brand { letter-spacing: .16em; text-transform:uppercase; font-size:.8rem; color:var(--dorado); }
    nav a { color:var(--blanco); text-decoration:none; margin-left:18px; font: .9rem Arial,sans-serif; }
    nav a:hover { color:var(--dorado); }
    .hero { max-width:850px; padding:70px 0 30px; position:relative; z-index:1; }
    .eyebrow { color:var(--dorado); text-transform:uppercase; letter-spacing:.22em; font: .78rem Arial,sans-serif; }
    h1 { font-size:clamp(2.8rem, 8vw, 6.4rem); line-height:.98; font-weight:normal; margin:20px 0; }
    .hero p { max-width:650px; color:#f0e5df; font-size:clamp(1.05rem, 2vw, 1.3rem); }
    .hero-link {
      display:inline-block; margin-top:24px; padding:12px 22px;
      border:1px solid var(--dorado); color:var(--blanco); text-decoration:none;
      font: .9rem Arial,sans-serif; letter-spacing:.05em;
    }
    .hero-link:hover { background:var(--dorado); color:#2b2020; }
    main { max-width:1100px; margin:auto; padding:0 24px; }
    section { padding:78px 0; border-bottom:1px solid #e5d9ca; }
    .section-tag { color:var(--vino); font: .75rem Arial,sans-serif; letter-spacing:.2em; text-transform:uppercase; }
    h2 { font-size:clamp(2rem, 5vw, 3.4rem); line-height:1.1; font-weight:normal; margin:12px 0 24px; }
    .intro { max-width:760px; color:var(--suave); font-size:1.12rem; }
    .profile-grid { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:14px; margin-top:32px; }
    .fact { background:var(--blanco); padding:20px 22px; border-left:3px solid var(--dorado); }
    .fact small { display:block; color:var(--suave); text-transform:uppercase; letter-spacing:.12em; font: .7rem Arial,sans-serif; }
    .fact strong { display:block; margin-top:5px; font-size:1.05rem; font-weight:normal; }
    .awards { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:18px; margin-top:30px; }
    .award { background:var(--blanco); padding:26px; box-shadow:0 8px 24px rgba(60,35,25,.05); }
    .number { color:var(--dorado); font-size:2rem; }
    .award h3 { color:var(--vino); font-size:1.25rem; line-height:1.25; font-weight:normal; margin:8px 0; }
    .award p { color:var(--suave); margin:0; }
    .dance-box { background:var(--vino); color:var(--blanco); padding:clamp(26px,5vw,50px); margin-top:28px; }
    .dance-box h3 { color:var(--dorado); font-size:1.8rem; font-weight:normal; margin:0 0 10px; }
    .dance-box p { max-width:700px; margin-bottom:0; color:#f4e9e5; }

    .gallery { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:16px; margin-top:30px; }
    .gallery-card { margin:0; background:var(--blanco); overflow:hidden; box-shadow:0 8px 24px rgba(60,35,25,.07); }
    .gallery-card img { display:block; width:100%; height:310px; object-fit:cover; background:#e8dfd3; }
    .gallery-card figcaption { padding:15px 17px 18px; }
    .gallery-card strong { display:block; color:var(--vino); font-weight:normal; font-size:1.1rem; }
    .gallery-card span { display:block; color:var(--suave); font-size:.9rem; margin-top:4px; }
    @media (max-width:850px) { .gallery { grid-template-columns:repeat(2,minmax(0,1fr)); } }
    @media (max-width:560px) { .gallery { grid-template-columns:1fr; } .gallery-card img { height:auto; max-height:520px; object-fit:contain; } }

    .people { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:18px; margin-top:28px; }
    .person { padding:24px; background:var(--blanco); }
    .person span { color:var(--vino); font: .72rem Arial,sans-serif; text-transform:uppercase; letter-spacing:.13em; }
    .person h3 { margin:8px 0 0; font-size:1.3rem; font-weight:normal; }
    footer { text-align:center; padding:35px 20px; color:#e9dcd5; background:#2b2020; }
    footer strong { color:var(--dorado); font-weight:normal; }
    @media (max-width:650px) {
      header { min-height:80vh; }
      nav { align-items:flex-start; }
      nav div:last-child { width:100%; }
      nav a { margin:0 14px 0 0; font-size:.82rem; }
      .profile-grid,.awards,.people { grid-template-columns:1fr; }
      section { padding:58px 0; }
    }
  </style>
</head>
<body>
  <header id="inicio">
    <nav>
      <div class="brand">Portafolio artístico</div>
      <div>
        <a href="#perfil">Perfil</a>
        <a href="#trayectoria">Trayectoria</a>
        <a href="#galeria">Galería</a>
        <a href="#reconocimientos">Reconocimientos</a>
      </div>
    </nav>
    <div class="hero">
      <div class="eyebrow">Danza · Tradición · Identidad</div>
      <h1>Juan Sebastián<br>Ortiz Ramos</h1>
      <p>Bailarín de danza folclórica, orgulloso de sus raíces y comprometido con mantener vivas las tradiciones culturales de su tierra.</p>
      <a class="hero-link" href="#perfil">Conoce mi trayectoria</a>
    </div>
    <div class="eyebrow">Tibacuy · Cundinamarca · Colombia</div>
  </header>

  <main>
    <section id="perfil">
      <div class="section-tag">01 · Sobre mí</div>
      <h2>El arte de contar historias con el movimiento</h2>
      <p class="intro">
        Soy Juan Sebastián Ortiz Ramos, bailarín con cuatro años de trayectoria artística.
        Mi camino en la danza nace del amor por el folclor colombiano, sus ritmos, sus
        costumbres y las historias que se transmiten de generación en generación.
        Desde Tibacuy, Cundinamarca, sigo aprendiendo y creciendo en cada presentación.
      </p>
      <div class="profile-grid">
        <div class="fact"><small>Nombre</small><strong>Juan Sebastián Ortiz Ramos</strong></div>
        <div class="fact"><small>Edad</small><strong>13 años</strong></div>
        <div class="fact"><small>Origen</small><strong>Tibacuy, Cundinamarca</strong></div>
        <div class="fact"><small>Experiencia</small><strong>4 años de trayectoria</strong></div>
        <div class="fact"><small>Docente artístico</small><strong>Juan David Jiménez Suárez</strong></div>
        <div class="fact"><small>Pareja oficial de baile</small><strong>Nattaly Camila Murillo Acosta</strong></div>
      </div>
    </section>

    <section id="trayectoria">
      <div class="section-tag">02 · Mi camino artístico</div>
      <h2>Aprender, representar y compartir</h2>
      <p class="intro">
        Cada escenario representa una oportunidad para demostrar disciplina, expresión,
        respeto por la tradición y pasión por la danza. Mi formación continúa gracias
        al acompañamiento de mi docente artístico y al trabajo en equipo con mi pareja de baile.
      </p>
      <div class="dance-box">
        <h3>Sanjuanero Contrabandista</h3>
        <p>
          Me desempeño como parejo y bailarín de Sanjuanero Contrabandista, una experiencia
          que fortalece mi conexión con las expresiones folclóricas y el orgullo por nuestras raíces.
        </p>
      </div>
    </section>

    <section id="reconocimientos">
      <div class="section-tag">03 · Experiencias y reconocimientos</div>
      <h2>Escenarios que dejan huella</h2>
      <p class="intro">Estas son algunas de las experiencias más importantes que han marcado mi recorrido como bailarín.</p>
      <div class="awards">
        <article class="award">
          <div class="number">01</div>
          <h3>Concurso de Danza Princesa Zeratema</h3>
          <p>Participación en este concurso realizado en Silvania, Cundinamarca.</p>
        </article>
        <article class="award">
          <div class="number">02</div>
          <h3>Festival Folclórico Normalista</h3>
          <p>Participación en las fiestas del Colegio Normal Superior de Icononzo, Tolima, donde obtuve el reconocimiento de virrey.</p>
        </article>
        <article class="award">
          <div class="number">03</div>
          <h3>Fiestas de Bateas</h3>
          <p>Participación en dos ocasiones en el concurso de danza folclórica de las fiestas de Bateas, en el municipio de Tibacuy.</p>
        </article>
        <article class="award">
          <div class="number">04</div>
          <h3>Sanjuanero Contrabandista</h3>
          <p>Experiencia como parejo y bailarín, llevando esta expresión folclórica al escenario.</p>
        </article>
      </div>
    </section>


    <section id="galeria">
      <div class="section-tag">04 · Galería fotográfica</div>
      <h2>Mis recuerdos sobre el escenario</h2>
      <p class="intro">
        Cada fotografía guarda un momento de aprendizaje, dedicación y amor por la danza.
        Esta galería reúne algunos recuerdos de mis presentaciones y experiencias folclóricas.
      </p>
      <div class="gallery">
        
      <figure class="gallery-card">
        <img src="data:image/jpeg;base64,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
