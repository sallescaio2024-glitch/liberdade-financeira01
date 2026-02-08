[index.html](https://github.com/user-attachments/files/25161396/index.html)
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Liberdade Financeira — O Guia Definitivo</title>
  <meta name="description" content="Um guia direto para sair do ciclo de aperto e construir controle financeiro com passos simples e práticos." />

  <style>
    :root{
      --bg:#0b0f14;
      --card:#0f1620;
      --muted:#a8b3c2;
      --text:#e8eef7;
      --line:#1a2635;
      --accent:#22c55e;
      --accent2:#16a34a;
      --warn:#f59e0b;
      --shadow: 0 20px 60px rgba(0,0,0,.35);
      --radius:18px;
    }
    *{box-sizing:border-box}
    html,body{margin:0;background:radial-gradient(1200px 800px at 20% -10%, rgba(34,197,94,.18), transparent 60%),
                          radial-gradient(900px 600px at 90% 10%, rgba(245,158,11,.12), transparent 55%),
                          var(--bg);
              color:var(--text); font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial}
    a{color:inherit}
    .wrap{max-width:1100px;margin:0 auto;padding:26px 18px 120px}
    .topbar{display:flex;gap:14px;align-items:center;justify-content:space-between;margin-bottom:18px}
    .brand{display:flex;gap:10px;align-items:center}
    .logo{width:38px;height:38px;border-radius:12px;background:linear-gradient(135deg,#1f2937,#0b1220);
          border:1px solid var(--line); display:grid; place-items:center; font-weight:800}
    .pill{border:1px solid var(--line); background:rgba(255,255,255,.02);
          padding:8px 12px;border-radius:999px; color:var(--muted); font-size:13px}
    .hero{display:grid; grid-template-columns: 1.2fr .8fr; gap:18px; align-items:stretch}
    @media (max-width:900px){ .hero{grid-template-columns:1fr;}}
    .card{background:linear-gradient(180deg, rgba(255,255,255,.03), rgba(255,255,255,.015));
          border:1px solid var(--line); border-radius:var(--radius); box-shadow:var(--shadow)}
    .hero-left{padding:26px}
    .hero-right{padding:18px}
    h1{margin:0 0 10px; font-size:44px; line-height:1.05; letter-spacing:-.02em}
    @media (max-width:520px){ h1{font-size:34px} }
    .subtitle{color:var(--muted); font-size:16px; line-height:1.55; margin:0 0 18px}
    .badges{display:flex; flex-wrap:wrap; gap:10px; margin:14px 0 18px}
    .badge{border:1px solid var(--line); padding:8px 10px; border-radius:999px; color:#cdd7e6;
           font-size:13px; background:rgba(255,255,255,.02)}
    .cta-row{display:flex; flex-wrap:wrap; gap:12px; margin-top:18px}
    .btn{
      appearance:none; border:0; border-radius:14px; padding:14px 16px; cursor:pointer;
      font-weight:700; letter-spacing:.01em; display:inline-flex; align-items:center; justify-content:center; gap:10px;
      transition:transform .08s ease, filter .12s ease;
      text-decoration:none;
    }
    .btn:active{transform:scale(.99)}
    .btn-primary{background:linear-gradient(180deg,var(--accent),var(--accent2)); color:#06110a}
    .btn-ghost{background:rgba(255,255,255,.03); border:1px solid var(--line); color:var(--text)}
    .btn small{font-weight:600; opacity:.9}
    .mini{font-size:13px;color:var(--muted); margin-top:10px}
    .rightbox{display:grid; gap:12px}
    .cover{
      width:100%; aspect-ratio:1/1; border-radius:16px; border:1px solid var(--line);
      background:rgba(255,255,255,.02);
      display:grid; place-items:center; overflow:hidden;
    }
    .cover img{width:100%; height:100%; object-fit:cover; display:block}
    .pricebox{padding:14px;border-radius:16px; border:1px solid var(--line); background:rgba(255,255,255,.02)}
    .price{display:flex; align-items:baseline; justify-content:space-between; gap:10px}
    .price strong{font-size:18px}
    .price span{color:var(--muted); font-size:13px}
    .list{margin:10px 0 0; padding:0; list-style:none; display:grid; gap:8px}
    .list li{display:flex; gap:10px; color:#d8e3f4}
    .dot{width:10px;height:10px;border-radius:999px;background:var(--accent); margin-top:6px; flex:0 0 auto}
    .section{margin-top:18px; padding:22px}
    .section h2{margin:0 0 12px; font-size:22px}
    .grid3{display:grid; grid-template-columns:repeat(3,1fr); gap:12px}
    @media (max-width:900px){ .grid3{grid-template-columns:1fr} }
    .kpi{padding:16px;border-radius:16px;border:1px solid var(--line); background:rgba(255,255,255,.02)}
    .kpi b{display:block; font-size:15px; margin-bottom:6px}
    .kpi p{margin:0;color:var(--muted); line-height:1.5; font-size:14px}
    .split{display:grid; grid-template-columns:1fr 1fr; gap:12px; margin-top:12px}
    @media (max-width:900px){ .split{grid-template-columns:1fr} }
    .faq{display:grid; gap:10px; margin-top:12px}
    details{
      border:1px solid var(--line); border-radius:16px; padding:12px 14px;
      background:rgba(255,255,255,.02);
    }
    summary{cursor:pointer; font-weight:700}
    details p{margin:10px 0 0; color:var(--muted); line-height:1.6}
    .disclaimer{
      margin-top:14px; font-size:12px; color:rgba(232,238,247,.65); line-height:1.6
    }

    /* Sticky mobile CTA */
    .sticky{
      position:fixed; left:0; right:0; bottom:0; padding:12px 14px;
      background:rgba(10,14,20,.92); backdrop-filter: blur(10px);
      border-top:1px solid var(--line);
    }
    .sticky .inner{max-width:1100px;margin:0 auto; display:flex; gap:10px; align-items:center; justify-content:space-between}
    .sticky .inner span{color:var(--muted); font-size:13px}
    .sticky .inner a{min-width:180px}
    @media (max-width:520px){
      .sticky .inner{flex-direction:column; align-items:stretch}
      .sticky .inner a{width:100%}
    }
  </style>
</head>

<body>
  <div class="wrap">
    <div class="topbar">
      <div class="brand">
        <div class="logo">$</div>
        <div>
          <div style="font-weight:800;letter-spacing:.02em">LIBERDADE FINANCEIRA</div>
          <div style="color:var(--muted);font-size:13px">O Guia Definitivo</div>
        </div>
      </div>
      <div class="pill">Entrega digital • Acesso imediato</div>
    </div>

    <div class="hero">
      <div class="card hero-left">
        <h1>Você não precisa ganhar mais.<br/>Precisa parar de sangrar.</h1>
        <p class="subtitle">
          Se todo mês o dinheiro entra e some, o problema não é “sorte”.
          É falta de método. Esse guia te dá um caminho simples: <b>organizar, cortar vazamentos e retomar o controle</b>.
        </p>

        <div class="badges">
          <div class="badge">✅ Passo a passo prático</div>
          <div class="badge">✅ Linguagem simples</div>
          <div class="badge">✅ Foco em ação (não teoria)</div>
        </div>

        <div class="cta-row">
          <a class="btn btn-primary" href="https://pay.hotmart.com/A103927462E" target="_blank" rel="noopener">
            Comprar agora <small>→</small>
          </a>
          <a class="btn btn-ghost" href="#conteudo">
            Ver o que tem dentro
          </a>
        </div>

        <div class="mini">
          *Sem promessas mágicas. Você aplica, você melhora.
        </div>
      </div>

      <div class="card hero-right">
        <div class="rightbox">
          <div class="cover">
            <!-- TROQUE AQUI pela URL direta da sua capa (ex: https://i.imgur.com/xxxx.png) -->
            <img src="https://images.unsplash.com/photo-1553729459-efe14ef6055d?q=80&w=1200&auto=format&fit=crop"
                 alt="Capa do eBook Liberdade Financeira">
          </div>

          <div class="pricebox">
            <div class="price">
              <strong>Liberdade Financeira</strong>
              <span>eBook + material</span>
            </div>
            <ul class="list">
              <li><span class="dot"></span>Controle do dinheiro (sem planilha complicada)</li>
              <li><span class="dot"></span>Como parar o ciclo “salário some”</li>
              <li><span class="dot"></span>Rotina simples pra manter constância</li>
            </ul>
            <div class="cta-row" style="margin-top:12px">
              <a class="btn btn-primary" style="width:100%" href="https://pay.hotmart.com/A103927462E" target="_blank" rel="noopener">
                Quero acesso imediato
              </a>
            </div>
            <div class="disclaimer">
              Dica: depois que você hospedar a capa, eu ajusto o visual pra ficar idêntico ao seu design.
            </div>
          </div>
        </div>
      </div>
    </div>

    <div id="conteudo" class="card section">
      <h2>O que você vai aprender</h2>
      <div class="grid3">
        <div class="kpi">
          <b>1) Diagnóstico real</b>
          <p>Identificar onde o dinheiro está escapando sem você perceber.</p>
        </div>
        <div class="kpi">
          <b>2) Método de controle</b>
          <p>Um sistema simples pra organizar entradas/saídas e parar de viver no aperto.</p>
        </div>
        <div class="kpi">
          <b>3) Rotina sustentável</b>
          <p>Como manter consistência sem depender de motivação.</p>
        </div>
      </div>

      <div class="split">
        <div class="kpi">
          <b>Para quem é</b>
          <p>
            • Quem trabalha e mesmo assim vive no limite<br/>
            • Quem quer organizar o básico e parar o “caos financeiro”<br/>
            • Quem precisa de um caminho claro, sem enrolação
          </p>
        </div>
        <div class="kpi">
          <b>Para quem NÃO é</b>
          <p>
            • Quem procura “dinheiro rápido”<br/>
            • Quem não quer aplicar nada<br/>
            • Quem quer só motivação sem ação
          </p>
        </div>
      </div>

      <div class="cta-row" style="margin-top:16px">
        <a class="btn btn-primary" href="https://pay.hotmart.com/A103927462E" target="_blank" rel="noopener">
          Comprar com segurança (Hotmart) →
        </a>
        <a class="btn btn-ghost" href="#faq">Tirar dúvidas</a>
      </div>
    </div>

    <div id="faq" class="card section">
      <h2>Dúvidas rápidas</h2>
      <div class="faq">
        <details>
          <summary>Como recebo o eBook?</summary>
          <p>Após a compra, a Hotmart libera o acesso automaticamente no seu e-mail/conta.</p>
        </details>
        <details>
          <summary>Funciona pra quem ganha pouco?</summary>
          <p>O foco é controle e método. Quem ganha pouco geralmente sofre mais por falta de organização e vazamentos invisíveis.</p>
        </details>
        <details>
          <summary>Isso substitui um consultor financeiro?</summary>
          <p>Não. É um guia prático de organização e hábitos financeiros. Se você precisar de algo específico, aí é outro nível.</p>
        </details>
      </div>

      <p class="disclaimer">
        Aviso: Resultados variam de pessoa para pessoa. Este material é educacional e não é promessa de renda ou enriquecimento.
      </p>
    </div>

    <div class="card section">
      <h2>Último aviso (real):</h2>
      <p class="subtitle" style="margin-bottom:0">
        Se você continuar do mesmo jeito, o mês que vem vai ser igual.
        O guia não muda sua vida sozinho — mas <b>te dá o método</b>.
      </p>
      <div class="cta-row" style="margin-top:16px">
        <a class="btn btn-primary" href="https://pay.hotmart.com/A103927462E" target="_blank" rel="noopener">
          Ok. Eu quero o método →
        </a>
      </div>
    </div>
  </div>

  <div class="sticky">
    <div class="inner">
      <span>Liberdade Financeira — acesso imediato via Hotmart</span>
      <a class="btn btn-primary" href="https://pay.hotmart.com/A103927462E" target="_blank" rel="noopener">
        Comprar agora →
      </a>
    </div>
  </div>

  <script>
    // Scroll suave para âncoras
    document.querySelectorAll('a[href^="#"]').forEach(a=>{
      a.addEventListener('click', (e)=>{
        const id = a.getAttribute('href');
        if(id.length>1){
          const el = document.querySelector(id);
          if(el){ e.preventDefault(); el.scrollIntoView({behavior:'smooth', block:'start'}); }
        }
      })
    })
  </script>
</body>
</html>
