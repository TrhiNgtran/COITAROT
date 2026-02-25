<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>TAROT</title>

  <style>
    :root{
      --bg:#12070A;
      --gold:#d6b16b;
      --white:#ffffff;
      --shadow: 0 18px 70px rgba(0,0,0,.55);
      --ui-font: ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, Helvetica, Arial;

      --wine:#5b0012;
      --deep:#000;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: var(--ui-font);
      background:
        radial-gradient(1200px 700px at 25% 20%, rgba(214,177,107,.12), transparent 55%),
        radial-gradient(900px 600px at 80% 65%, rgba(214,177,107,.10), transparent 55%),
        linear-gradient(180deg, var(--bg), #080205 65%, #050103);
      color:var(--white);
      overflow-x:hidden;
    }

    /* ======= global meteor canvas ======= */
    #meteorBg{
      position:fixed;
      inset:0;
      z-index:0;
      pointer-events:none;
      opacity:.82;
      mix-blend-mode: screen;
    }

    .page{
      position:relative;
      z-index:1;
      min-height:100%;
      display:flex;
      justify-content:center;
      padding:22px 14px 34px;
    }
    .frame{
      width:min(1180px, 96vw);
      background: rgba(255,255,255,.03);
      border: 2px solid rgba(255,255,255,.15);
      border-radius: 10px;
      padding: 16px 16px 22px;
      box-shadow: 0 22px 90px rgba(0,0,0,.55);
      position:relative;
      overflow:visible; /* allow dropdown */
    }

    /* TOP NAV */
    .topbar{
      display:grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 16px;
      padding: 6px 6px 14px;
      font-family: var(--ui-font);
      position:relative;
      z-index: 50;
    }
    .pill{
      height: 56px;
      border-radius: 999px;
      border: 1px solid rgba(214,177,107,.35);
      background: linear-gradient(180deg, rgba(214,177,107,.18), rgba(214,177,107,.08));
      box-shadow: 0 10px 30px rgba(0,0,0,.25);
      display:flex;
      align-items:center;
      justify-content:center;
      text-align:center;
      padding: 0 14px;
      user-select:none;
      cursor:pointer;
      position:relative;
      overflow:hidden;
      transition: transform .15s ease, background .2s ease, border-color .2s ease;
      letter-spacing:.2px;
      font-weight: 650;
      color: rgba(255,255,255,.92);
      text-decoration:none;
    }
    .pill::before{
      content:"";
      position:absolute;
      inset:-2px;
      background: radial-gradient(240px 80px at 50% 0%, rgba(214,177,107,.32), transparent 70%);
      opacity:.65;
      transition: opacity .25s ease;
    }
    .pill:hover{
      transform: translateY(-1px);
      border-color: rgba(214,177,107,.60);
      background: linear-gradient(180deg, rgba(214,177,107,.24), rgba(214,177,107,.10));
    }
    .pill:hover::before{opacity:1}
    .pill span{position:relative; z-index:1; font-size: 15px;}

    /* ======= Dropdown submenu (Packages) ======= */
    .navItem{ position:relative; }
    .submenu{
      position:absolute;
      left: 50%;
      transform: translateX(-50%);
      top: 62px;
      width: min(340px, 90vw);
      padding: 10px;
      border-radius: 16px;
      border: 1px solid rgba(214,177,107,.30);
      background: rgba(0,0,0,.78);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      box-shadow: 0 18px 60px rgba(0,0,0,.65);
      display:none;
      z-index: 999;
    }
    .navItem:hover .submenu{ display:block; }
    .subItem{
      border-radius: 14px;
      border: 1px solid rgba(255,255,255,.12);
      background: linear-gradient(180deg, rgba(91,0,18,.38), rgba(0,0,0,.78));
      padding: 12px 14px;
      cursor:pointer;
      transition: transform .15s ease, border-color .2s ease, background .2s ease;
      position:relative;
      overflow:hidden;
    }
    .subItem + .subItem{ margin-top: 10px; }
    .subItem:hover{
      transform: translateY(-1px);
      border-color: rgba(214,177,107,.55);
      background: linear-gradient(180deg, rgba(214,177,107,.14), rgba(0,0,0,.78));
    }
    .subTitle{
      font-weight: 850;
      letter-spacing:.2px;
      color: rgba(255,255,255,.95);
      font-size: 14px;
    }
    .subNote{
      margin-top: 6px;
      font-size: 12px;
      color: rgba(255,255,255,.72);
      line-height: 1.5;
    }

    /* Sections */
    .section{ display:none; }
    .section.show{ display:block; }

    /* ======= HOME HERO ======= */
    .hero{
      border-radius: 10px;
      min-height: 560px;
      position:relative;
      overflow:hidden;
      border: 1px solid rgba(255,255,255,.10);
      box-shadow: var(--shadow);
      background:
        linear-gradient(90deg, rgba(0,0,0,.30) 0%, rgba(0,0,0,.12) 45%, rgba(0,0,0,.30) 100%),
        url("https://i.pinimg.com/736x/17/20/73/1720730a86b4e9cdb114dbc1c8b98b37.jpg");
      background-size: cover;
      background-position: center;
      filter: brightness(1.22) contrast(1.05) saturate(1.08);
    }
    .hero::after{
      content:"";
      position:absolute;
      inset:-10px;
      background: radial-gradient(900px 520px at 55% 40%, rgba(0,0,0,.03), rgba(0,0,0,.42) 65%, rgba(0,0,0,.60) 92%);
      pointer-events:none;
      z-index: 1;
    }

    .heroInner{
      position:absolute;
      inset:0;
      z-index:4;
      display:grid;
      grid-template-columns: 1.05fr .95fr;
      gap: 24px;
      padding: 56px 56px;
      align-items:center;
    }

    .leftBlock{position:relative; max-width: 520px;}
    .title{
      margin:0 0 22px 0;
      font-family: Georgia, "Times New Roman", serif;
      font-weight: 800;
      letter-spacing: 1px;
      font-size: clamp(70px, 6.8vw, 120px);
      transform: scale(1.05);
      transform-origin: left top;
      color: #fff;
      text-shadow: 0 0 14px rgba(255,255,255,.72), 0 0 46px rgba(214,177,107,.22), 0 0 90px rgba(214,177,107,.12);
      display:inline-block;
      filter: drop-shadow(0 10px 22px rgba(0,0,0,.35));
    }

    .sparkle{
      position:absolute;
      width: 18px;
      height: 18px;
      z-index: 6;
      filter: drop-shadow(0 0 8px rgba(255,255,255,.7)) drop-shadow(0 0 16px rgba(214,177,107,.45));
      opacity:.95;
      animation: twinkle 1.8s ease-in-out infinite;
      pointer-events:none;
    }
    .sparkle.big{width:26px;height:26px; animation-duration: 2.4s}
    .sparkle.small{width:14px;height:14px; animation-duration: 1.55s}
    @keyframes twinkle{
      0%,100%{transform: scale(.8) rotate(0deg); opacity:.55}
      50%{transform: scale(1.12) rotate(18deg); opacity:1}
    }

    .btnCol{
      display:flex;
      flex-direction:column;
      gap: 16px;
      margin-top: 10px;
      width: 240px;
      font-family: var(--ui-font);
    }
    .ghostBtn{
      width: 240px;
      height: 56px;
      border-radius: 18px;
      border: 1px solid rgba(255,255,255,.12);
      background: rgba(255,255,255,.10);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      color: rgba(255,255,255,.92);
      font-family: var(--ui-font);
      font-size: 18px;
      font-weight: 700;
      letter-spacing:.2px;
      text-shadow: 0 0 10px rgba(255,255,255,.18);
      box-shadow: 0 10px 30px rgba(0,0,0,.25);
      display:flex;
      align-items:center;
      justify-content:center;
      cursor:pointer;
      transition: transform .15s ease, border-color .2s ease, background .2s ease;
      position: relative;
      user-select:none;
    }
    .ghostBtn:hover{
      transform: translateY(-1px);
      border-color: rgba(214,177,107,.42);
      background: rgba(255,255,255,.12);
    }

    /* auth button states */
    .authBtn{ position:relative; overflow:hidden; }
    .authBtn::before{
      content:"";
      position:absolute;
      inset:-2px;
      opacity:.0;
      background: radial-gradient(300px 90px at 50% 0%, rgba(214,177,107,.22), transparent 70%);
      transition: opacity .25s ease;
    }
    .authBtn:hover::before{opacity:.75}
    .authBtn span{position:relative; z-index:1}

    .auth--signup{
      background: rgba(255,255,255,.10);
      border-color: rgba(255,255,255,.12);
    }
    .auth--login{
      border-color: rgba(214,177,107,.60);
      background: linear-gradient(180deg, rgba(91, 0, 18, .58), rgba(0,0,0,.90));
      color: rgba(255,255,255,.96);
    }
    .auth--logged{
      border-color: rgba(214,177,107,1);
      background: linear-gradient(180deg, rgba(214,177,107,.52), rgba(214,177,107,.20));
      color: rgba(255,255,255,.98);
      box-shadow:
        0 14px 38px rgba(0,0,0,.40),
        0 0 30px rgba(214,177,107,.32),
        inset 0 0 0 1px rgba(214,177,107,.22);
    }

    .rightBlock{
      position:relative;
      height: 440px;
      display:flex;
      align-items:center;
      justify-content:center;
    }
    .mandalaWrap{
      position:relative;
      width: 410px;
      height: 410px;
      border-radius: 50%;
      overflow:hidden;
      box-shadow: 0 22px 65px rgba(0,0,0,.55);
      border: 1px solid rgba(214,177,107,.22);
      -webkit-mask-image: radial-gradient(circle at 50% 50%, #000 0 71%, transparent 72.5%);
      mask-image: radial-gradient(circle at 50% 50%, #000 0 71%, transparent 72.5%);
      -webkit-mask-repeat: no-repeat;
      mask-repeat: no-repeat;
      -webkit-mask-size: 100% 100%;
      mask-size: 100% 100%;
    }
    .mandala{
      position:absolute;
      inset: -10%;
      background-image: url("https://i.pinimg.com/736x/77/87/6d/77876d11d63a91503fd19edf82bd2966.jpg");
      background-size: contain;
      background-position: center;
      background-repeat:no-repeat;
      mix-blend-mode: screen;
      filter: brightness(1.10) contrast(1.25) saturate(1.15);
      animation: spin 18s linear infinite;
      transform-origin: 50% 50%;
    }
    .mandalaGlow{
      position:absolute;
      inset:0;
      border-radius:50%;
      box-shadow: inset 0 0 44px rgba(214,177,107,.16), 0 0 60px rgba(214,177,107,.10);
      pointer-events:none;
      z-index:2;
    }
    @keyframes spin{ to{ transform: rotate(360deg); } }

    canvas#dust{
      position:absolute;
      inset:0;
      z-index: 2;
      pointer-events:none;
      opacity: .55;
      mix-blend-mode: screen;
    }

    /* =========================
       INTRO
       ========================= */
    .introWrap{
      margin-top: 16px;
      display:none;
      gap: 16px;
    }
    .introWrap.show{ display:grid; }

    .introSection{
      position:relative;
      border-radius: 12px;
      overflow:hidden;
      border: 1px solid rgba(255,255,255,.10);
      box-shadow: 0 18px 70px rgba(0,0,0,.45);
      background: #000;
    }
    .introInner{
      position:relative;
      display:grid;
      grid-template-columns: 2fr 1fr;
      gap: 18px;
      padding: 22px 22px;
      z-index: 1;
      align-items:stretch;
    }
    .introTitle{
      margin:0 0 8px 0;
      font-weight: 800;
      letter-spacing: .2px;
      font-size: 28px;
      color: rgba(255,255,255,.96);
      text-shadow: 0 0 10px rgba(214,177,107,.10);
    }
    .introText{
      margin:0;
      line-height: 1.75;
      font-size: 16px;
      color: rgba(255,255,255,.90);
      text-shadow: 0 1px 0 rgba(0,0,0,.20);
    }
    .introBadge{
      display:inline-flex;
      align-items:center;
      gap:10px;
      margin-bottom: 10px;
      padding: 8px 12px;
      border-radius: 999px;
      border: 1px solid rgba(214,177,107,.22);
      background: rgba(214,177,107,.08);
      color: rgba(255,255,255,.92);
      font-weight: 750;
      letter-spacing:.2px;
      width: fit-content;
    }
    .introBadge i{
      width: 10px; height: 10px;
      border-radius:50%;
      background: rgba(214,177,107,.85);
      box-shadow: 0 0 14px rgba(214,177,107,.45);
      display:inline-block;
    }

    .visualBox{
      position:relative;
      border-radius: 14px;
      border: none;
      background: transparent;
      box-shadow: none;
      overflow: visible;
      min-height: 240px;
    }

    .tarotFloatStage{
      position:absolute;
      inset:0;
      display:flex;
      align-items:center;
      justify-content:center;
      padding: 10px;
    }
    .tarotFloatImg{
      width: min(300px, 92%);
      max-height: 240px;
      border-radius: 14px;
      display:block;
      object-fit: contain;
      filter:
        drop-shadow(0 18px 38px rgba(0,0,0,.70))
        drop-shadow(0 0 22px rgba(214,177,107,.12));
      animation: floatySoft 3.7s ease-in-out infinite;
      will-change: transform;
      user-select:none;
      -webkit-user-drag:none;
    }
    @keyframes floatySoft{
      0%,100%{ transform: translateY(0px) scale(1); }
      50%    { transform: translateY(-10.5px) scale(1.01); }
    }

    .cardStage{
      position:absolute;
      inset:0;
      display:flex;
      align-items:center;
      justify-content:center;
      padding: 14px;
    }
    .fan{
      position:relative;
      width: min(300px, 96%);
      height: 220px;
    }
    .clowCard{
      position:absolute;
      left: 50%;
      bottom: 6px;
      transform-origin: 50% 90%;
      width: 140px;
      height: 200px;
      border-radius: 10px;
      border: 0;
      background: transparent;
      box-shadow: none;
      overflow: visible;
      animation: bob 3.4s ease-in-out infinite;
      will-change: transform;
      cursor: default;
    }
    .clowCard img{
      width:100%;
      height:100%;
      object-fit: contain;
      display:block;
      border-radius: 10px;
      filter: drop-shadow(0 18px 34px rgba(0,0,0,.55));
      background: transparent;
    }
    .c1{ --tx:-120px; --rot:-18deg; z-index:1; animation-delay: .00s;}
    .c2{ --tx:-60px;  --rot:-9deg;  z-index:2; animation-delay: .15s;}
    .c3{ --tx:0px;    --rot:0deg;   z-index:3; animation-delay: .30s;}
    .c4{ --tx:60px;   --rot:9deg;   z-index:2; animation-delay: .45s;}
    .c5{ --tx:120px;  --rot:18deg;  z-index:1; animation-delay: .60s;}
    @keyframes bob{
      0%,100%{ transform: translateX(var(--tx)) rotate(var(--rot)) translateY(0px); }
      50%    { transform: translateX(var(--tx)) rotate(var(--rot)) translateY(-8.4px); }
    }
    .clowCard:hover{
      animation-play-state: paused;
      transform: translateX(var(--tx)) rotate(var(--rot)) translateY(-23.1px);
      z-index: 9;
    }
    .clowCard:hover img{
      filter:
        drop-shadow(0 22px 44px rgba(0,0,0,.62))
        drop-shadow(0 0 18px rgba(214,177,107,.20));
    }

    /* =========================
       SIGNUP + LOGIN
       ========================= */
    .signupPage, .loginPage{
      border-radius: 10px;
      border: 1px solid rgba(255,255,255,.10);
      box-shadow: var(--shadow);
      background: #000;
      overflow:hidden;
      position:relative;
      padding: 26px 18px 28px;
    }
    .signupPage::before, .loginPage::before{
      content:"";
      position:absolute;
      inset:0;
      pointer-events:none;
      background: radial-gradient(900px 520px at 50% 30%, rgba(255,255,255,.04), transparent 60%);
      opacity:.35;
    }

    .signupHeader{
      position:relative;
      display:flex;
      align-items:center;
      justify-content:center;
      gap: 22px;
      margin: 10px auto 22px;
      padding: 4px 6px;
      max-width: 980px;
      z-index:1;
    }
    .signupImg{
      width: 170px;
      max-width: 22vw;
      height: auto;
      border-radius: 16px;
      object-fit: contain;
      filter:
        drop-shadow(0 18px 40px rgba(0,0,0,.75))
        drop-shadow(0 0 18px rgba(214,177,107,.12));
      animation: floatRegister 4s ease-in-out infinite;
      user-select:none;
      -webkit-user-drag:none;
    }
    .signupImg.left{ animation-delay: .15s; }
    .signupImg.right{ animation-delay: .55s; }
    @keyframes floatRegister{
      0%,100%{ transform: translateY(0); }
      50%{ transform: translateY(-12.6px); }
    }

    .signupTitle, .loginTitle{
      position:relative;
      z-index:1;
      font-weight: 900;
      letter-spacing: .3px;
      font-size: clamp(26px, 3.2vw, 44px);
      text-align:center;
      margin:0;
      color: rgba(255,255,255,.96);
      text-shadow: 0 0 16px rgba(214,177,107,.12);
      white-space: nowrap;
    }

    .signupBody{
      position:relative;
      max-width: 860px;
      margin: 0 auto;
      padding: 14px 10px 6px;
      z-index:1;
      background: transparent;
    }

    .formCard{
      border-radius: 14px;
      border: 1px solid rgba(255,255,255,.12);
      background: #000;
      box-shadow: 0 18px 60px rgba(0,0,0,.55);
      padding: 18px 18px 16px;
    }

    .grid2{
      display:grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
    }
    .field{
      display:flex;
      flex-direction:column;
      gap: 8px;
    }
    .label{
      font-size: 13px;
      letter-spacing: .2px;
      color: rgba(255,255,255,.78);
      font-weight: 700;
    }
    .input{
      height: 46px;
      border-radius: 12px;
      border: 1px solid rgba(214,177,107,.72);
      background: linear-gradient(180deg, rgba(88, 0, 18, .52), rgba(0,0,0,.86));
      color: rgba(255,255,255,.94);
      padding: 0 14px;
      outline: none;
      font-family: var(--ui-font);
      font-size: 15px;
      box-shadow:
        inset 0 0 0 1px rgba(0,0,0,.55),
        0 0 0 1px rgba(214,177,107,.08);
      transition: border-color .2s ease, transform .12s ease, background .2s ease, box-shadow .2s ease;
    }
    .input::placeholder{ color: rgba(255,255,255,.55); }
    .input:focus{
      border-color: rgba(214,177,107,.95);
      background: linear-gradient(180deg, rgba(96, 0, 22, .60), rgba(0,0,0,.90));
      transform: translateY(-1px);
      box-shadow:
        inset 0 0 0 1px rgba(0,0,0,.55),
        0 0 18px rgba(214,177,107,.18);
    }

    .formActions{
      display:flex;
      justify-content:flex-end;
      align-items:center;
      gap: 10px;
      margin-top: 16px;
      flex-wrap: wrap;
    }

    .goldBtn{
      height: 46px;
      padding: 0 18px;
      border-radius: 14px;
      border: 1px solid rgba(214,177,107,.45);
      background: linear-gradient(180deg, rgba(214,177,107,.20), rgba(214,177,107,.10));
      color: rgba(255,255,255,.92);
      font-family: var(--ui-font);
      font-weight: 850;
      letter-spacing: .2px;
      cursor:pointer;
      box-shadow: 0 12px 30px rgba(0,0,0,.35);
      transition: transform .15s ease, border-color .2s ease, background .2s ease;
      display:inline-flex;
      align-items:center;
      justify-content:center;
      gap:10px;
    }
    .goldBtn:hover{
      transform: translateY(-1px);
      border-color: rgba(214,177,107,.70);
      background: linear-gradient(180deg, rgba(214,177,107,.25), rgba(214,177,107,.12));
    }

    .altBtn{
      height: 46px;
      padding: 0 18px;
      border-radius: 14px;
      border: 1px solid rgba(255,255,255,.14);
      background: rgba(255,255,255,.08);
      color: rgba(255,255,255,.92);
      font-family: var(--ui-font);
      font-weight: 850;
      letter-spacing: .2px;
      cursor:pointer;
      box-shadow: 0 12px 30px rgba(0,0,0,.28);
      transition: transform .15s ease, border-color .2s ease, background .2s ease;
      display:inline-flex;
      align-items:center;
      justify-content:center;
      gap:10px;
    }
    .altBtn:hover{
      transform: translateY(-1px);
      border-color: rgba(214,177,107,.45);
      background: rgba(255,255,255,.10);
    }

    .iconBtn{
      width: 46px;
      height: 46px;
      border-radius: 14px;
      border: 1px solid rgba(214,177,107,.45);
      background: linear-gradient(180deg, rgba(214,177,107,.20), rgba(214,177,107,.10));
      box-shadow: 0 12px 30px rgba(0,0,0,.35);
      cursor:pointer;
      display:inline-flex;
      align-items:center;
      justify-content:center;
      transition: transform .15s ease, border-color .2s ease, background .2s ease;
    }
    .iconBtn:hover{
      transform: translateY(-1px);
      border-color: rgba(214,177,107,.70);
      background: linear-gradient(180deg, rgba(214,177,107,.25), rgba(214,177,107,.12));
    }
    .iconBtn svg{
      width: 22px;
      height: 22px;
      fill: rgba(255,255,255,.92);
      filter: drop-shadow(0 0 10px rgba(255,255,255,.12));
    }

    .loginHeader{
      position:relative;
      display:flex;
      align-items:center;
      justify-content:center;
      gap: 18px;
      margin: 10px auto 22px;
      padding: 4px 6px;
      max-width: 980px;
      z-index:1;
    }

    /* =========================
       TOPICS PAGE
       ========================= */
    .topicsBoard{
      border-radius: 10px;
      border: 1px solid rgba(255,255,255,.10);
      box-shadow: var(--shadow);
      overflow:hidden;
      position:relative;
      min-height: 640px;
      background:
        linear-gradient(180deg, rgba(0,0,0,.52), rgba(0,0,0,.78)),
        url("https://i.pinimg.com/736x/60/df/8a/60df8a911dc7bbedc06560d7fc0e0f1f.jpg");
      background-size: cover;
      background-position: center;
    }
    .topicsBoard::after{
      content:"";
      position:absolute;
      inset:0;
      background:
        radial-gradient(1100px 520px at 70% 20%, rgba(214,177,107,.08), transparent 55%),
        radial-gradient(900px 520px at 22% 80%, rgba(91,0,18,.14), transparent 55%),
        linear-gradient(90deg, rgba(0,0,0,.55), rgba(0,0,0,.28) 40%, rgba(0,0,0,.62));
      pointer-events:none;
    }
    .topicsInner{
      position:relative;
      z-index:1;
      padding: 34px 34px 30px;
    }
    .topicsHero{
      display:grid;
      grid-template-columns: 1.05fr .95fr;
      gap: 18px;
      align-items:end;
      padding: 6px 2px 18px;
    }
    .topicsTitle{
      margin:0;
      font-family: Georgia, "Times New Roman", serif;
      font-weight: 900;
      letter-spacing: .8px;
      font-size: clamp(44px, 4.6vw, 72px);
      text-shadow: 0 0 16px rgba(255,255,255,.55), 0 0 44px rgba(214,177,107,.16);
      line-height: 1;
      white-space: nowrap;
      text-align: left;
    }
    .topicsSub{ display:none !important; }

    .topicsGrid{
      margin-top: calc(10px + 10vh);
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 24px;
      max-width: 1040px;
      margin-left: auto;
      margin-right: auto;
      align-items: stretch;
    }
    .topicCard{
      width: 100%;
      border-radius: 14px;
      overflow:hidden;
      position:relative;
      border: 1px solid rgba(255,255,255,.10);
      box-shadow: 0 18px 70px rgba(0,0,0,.50);
      min-height: 320px;
      display:grid;
      grid-template-columns: 1fr 1fr;
    }
    .topicCard.red{
      background: linear-gradient(180deg, rgba(91,0,18,.88), rgba(0,0,0,.78));
      border-color: rgba(214,177,107,.18);
    }
    .topicCard.black{
      background: linear-gradient(180deg, rgba(0,0,0,.92), rgba(0,0,0,.78));
      border-color: rgba(214,177,107,.14);
    }
    .pos-l1{ grid-column: 1; grid-row: 1; }
    .pos-l2{ grid-column: 1; grid-row: 2; }
    .pos-r1{ grid-column: 2; grid-row: 1; }
    .pos-r2{ grid-column: 2; grid-row: 2; }

    .topicMedia{
      position:relative;
      overflow:hidden;
      background: rgba(0,0,0,.45);
    }
    .topicMedia::after{
      content:"";
      position:absolute;
      inset:0;
      background:
        radial-gradient(800px 320px at 60% 30%, rgba(214,177,107,.10), transparent 55%),
        linear-gradient(90deg, rgba(0,0,0,.20), rgba(0,0,0,.55));
      pointer-events:none;
      mix-blend-mode: screen;
      opacity: .75;
    }
    .topicMedia img{
      width:100%;
      height:100%;
      object-fit: cover;
      display:block;
      filter: brightness(1.06) contrast(1.02) saturate(1.05);
      transform: scale(1.02);
    }
    .topicBody{
      padding: 18px 18px 16px;
      display:flex;
      flex-direction:column;
      justify-content:flex-end;
      gap: 10px;
      position:relative;
    }
    .topicKicker{
      display:inline-flex;
      align-items:center;
      gap:10px;
      width: fit-content;
      padding: 8px 12px;
      border-radius: 999px;
      border: 1px solid rgba(214,177,107,.22);
      background: rgba(214,177,107,.08);
      color: rgba(255,255,255,.92);
      font-weight: 850;
      letter-spacing:.2px;
      font-size: 13.2px;
    }
    .topicKicker i{
      width: 9px; height: 9px; border-radius: 50%;
      background: rgba(214,177,107,.88);
      box-shadow: 0 0 14px rgba(214,177,107,.50);
      display:inline-block;
    }
    .topicText{
      margin:0;
      line-height: 1.78;
      font-size: 16.5px;
      color: rgba(255,255,255,.92);
      text-shadow: 0 1px 0 rgba(0,0,0,.25);
      white-space: pre-line;
    }

    /* top-right back icon (used on many pages) */
    .backCorner{
      position:absolute;
      right: 18px;
      top: 18px;
      bottom: auto;
      z-index: 3;
    }
    .cornerBtn{
      width: 54px;
      height: 54px;
      border-radius: 16px;
      border: 1px solid rgba(214,177,107,.55);
      background: linear-gradient(180deg, rgba(214,177,107,.22), rgba(214,177,107,.10));
      box-shadow: 0 18px 46px rgba(0,0,0,.55);
      cursor:pointer;
      display:inline-flex;
      align-items:center;
      justify-content:center;
      transition: transform .15s ease, border-color .2s ease, background .2s ease;
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
    }
    .cornerBtn:hover{
      transform: translateY(-1px);
      border-color: rgba(214,177,107,.85);
      background: linear-gradient(180deg, rgba(214,177,107,.28), rgba(214,177,107,.12));
    }
    .cornerBtn svg{
      width: 24px;
      height: 24px;
      fill: rgba(255,255,255,.94);
      filter: drop-shadow(0 0 10px rgba(255,255,255,.12));
    }

    /* =========================
       PACKAGES PAGES (carousel top 1/3 + table bottom)
       ========================= */
    .pkgBoard{
      border-radius: 10px;
      border: 1px solid rgba(255,255,255,.10);
      box-shadow: var(--shadow);
      overflow:hidden;
      position:relative;
      min-height: 660px;
    }
    .pkgBoard.pkgQ{
      background:
        radial-gradient(1100px 520px at 60% 20%, rgba(214,177,107,.10), transparent 55%),
        linear-gradient(180deg, rgba(91,0,18,.78), rgba(0,0,0,.92));
    }
    .pkgBoard.pkgT{
      background:
        radial-gradient(1100px 520px at 55% 25%, rgba(214,177,107,.20), transparent 55%),
        linear-gradient(180deg, rgba(214,177,107,.28), rgba(91,0,18,.88));
    }

    .pkgInner{
      position:relative;
      z-index:1;
      padding: 26px 26px 26px;
      display:flex;
      flex-direction:column;
      gap: 18px;
      min-height: 660px;
    }

    /* Carousel area (top ~1/3) */
    .pkgCarouselWrap{
      position:relative;
      border-radius: 14px;
      border: 1px solid rgba(255,255,255,.14);
      overflow:hidden;
      height: 230px; /* ~1/3 feel */
      box-shadow: 0 18px 70px rgba(0,0,0,.50);
    }
    .pkgSlide{
      position:absolute;
      inset:0;
      opacity:0;
      transform: scale(1.03);
      transition: opacity .9s ease, transform 1.4s ease;
      background-position:center;
      background-size: cover;
      filter: brightness(1.05) contrast(1.05) saturate(1.05);
    }
    .pkgSlide.show{
      opacity:1;
      transform: scale(1.00);
    }
    .pkgSlide::after{
      content:"";
      position:absolute;
      inset:0;
      background: linear-gradient(180deg, rgba(0,0,0,.38), rgba(0,0,0,.55));
      pointer-events:none;
    }
    .pkgGlowTitle{
      position:absolute;
      left: 18px;
      bottom: 18px;
      z-index:2;
      margin:0;
      font-family: Georgia, "Times New Roman", serif;
      font-weight: 900;
      letter-spacing: .6px;
      font-size: clamp(24px, 3.2vw, 42px);
      color: rgba(255,255,255,.98);
      text-shadow:
        0 0 16px rgba(255,255,255,.55),
        0 0 44px rgba(214,177,107,.18);
    }

    /* Table area (bottom) */
    .pkgTableWrap{
      flex:1;
      border-radius: 14px;
      border: 1px solid rgba(255,255,255,.14);
      background: rgba(0,0,0,.55);
      box-shadow: 0 18px 70px rgba(0,0,0,.40);
      overflow:hidden;
    }
    table.pkgTable{
      width:100%;
      border-collapse: collapse;
      font-size: 15px;
      color: rgba(255,255,255,.92);
    }
    .pkgTable th,
    .pkgTable td{
      border: 1px solid rgba(255,255,255,.85); /* white clear grid */
      padding: 12px 12px;
      vertical-align: top;
    }
    .pkgTable th{
      text-align:left;
      font-weight: 900;
      font-size: 15.75px; /* +5% */
      color: rgba(255,255,255,.98);
      text-shadow: 0 0 12px rgba(214,177,107,.18);
      background: rgba(255,255,255,.06);
    }
    .pkgName{
      font-weight: 900;
      letter-spacing: .2px;
      color: rgba(255,255,255,.98);
      text-shadow: 0 0 12px rgba(214,177,107,.12);
    }
    .pkgMuted{
      color: rgba(255,255,255,.86);
      line-height: 1.65;
      white-space: pre-line;
    }
    .pkgPrice{
      font-weight: 900;
      color: rgba(255,255,255,.98);
    }
    .bookMiniBtn{
      height: 40px;
      padding: 0 14px;
      border-radius: 12px;
      border: 1px solid rgba(214,177,107,.65);
      background: linear-gradient(180deg, rgba(214,177,107,.22), rgba(214,177,107,.10));
      color: rgba(255,255,255,.95);
      font-weight: 900;
      letter-spacing:.2px;
      cursor:pointer;
      box-shadow: 0 12px 26px rgba(0,0,0,.35);
      transition: transform .15s ease, border-color .2s ease, background .2s ease;
      white-space: nowrap;
    }
    .bookMiniBtn:hover{
      transform: translateY(-1px);
      border-color: rgba(214,177,107,.95);
      background: linear-gradient(180deg, rgba(214,177,107,.30), rgba(214,177,107,.14));
    }

    /* ===== booking form (final integrated) ===== */
    .bookingPage{
      border-radius: 10px;
      border: 1px solid rgba(255,255,255,.10);
      box-shadow: var(--shadow);
      background: #000;
      overflow:hidden;
      position:relative;
      padding: 26px 18px 28px;
    }
    .bookingPage::before{
      content:"";
      position:absolute;
      inset:0;
      pointer-events:none;
      background: radial-gradient(900px 520px at 50% 30%, rgba(255,255,255,.04), transparent 60%);
      opacity:.35;
    }
    .bookingHeader{
      position:relative;
      display:flex;
      align-items:center;
      justify-content:center;
      gap: 22px;
      margin: 10px auto 22px;
      padding: 4px 6px;
      max-width: 980px;
      z-index:1;
    }
    .bookingTitle{
      position:relative;
      z-index:1;
      font-weight: 900;
      letter-spacing: .3px;
      font-size: clamp(26px, 3.2vw, 44px);
      text-align:center;
      margin:0;
      color: rgba(255,255,255,.96);
      text-shadow: 0 0 16px rgba(214,177,107,.12);
      white-space: nowrap;
    }
    .bookingBody{
      position:relative;
      max-width: 860px;
      margin: 0 auto;
      padding: 14px 10px 6px;
      z-index:1;
    }
    .gridDateTime{
      display:grid;
      grid-template-columns: repeat(6, minmax(0,1fr));
      gap: 12px;
    }
    .select{
      height: 46px;
      border-radius: 12px;
      border: 1px solid rgba(214,177,107,.72);
      background: linear-gradient(180deg, rgba(88, 0, 18, .52), rgba(0,0,0,.86));
      color: rgba(255,255,255,.94);
      padding: 0 14px;
      outline: none;
      font-family: var(--ui-font);
      font-size: 15px;
      box-shadow:
        inset 0 0 0 1px rgba(0,0,0,.55),
        0 0 0 1px rgba(214,177,107,.08);
      transition: border-color .2s ease, transform .12s ease, background .2s ease, box-shadow .2s ease;
      appearance:none;
      -webkit-appearance:none;
    }
    .select:focus{
      border-color: rgba(214,177,107,.95);
      background: linear-gradient(180deg, rgba(96, 0, 22, .60), rgba(0,0,0,.90));
      transform: translateY(-1px);
      box-shadow:
        inset 0 0 0 1px rgba(0,0,0,.55),
        0 0 18px rgba(214,177,107,.18);
    }
    .bookBtn{ position:relative; overflow:hidden; }
    .bookBtn.booked{
      border-color: rgba(214,177,107,1);
      background: linear-gradient(180deg, rgba(214,177,107,.56), rgba(214,177,107,.22));
      box-shadow:
        0 14px 38px rgba(0,0,0,.40),
        0 0 30px rgba(214,177,107,.30),
        inset 0 0 0 1px rgba(214,177,107,.22);
    }

    /* Responsive */
    @media (max-width: 980px){
      .topbar{grid-template-columns: 1fr 1fr; gap:12px}
      .heroInner{grid-template-columns: 1fr; padding: 40px 24px}
      .rightBlock{height: 380px}
      .mandalaWrap{width: 360px; height: 360px}
      .btnCol{width: 220px}
      .ghostBtn{width: 220px}

      .introInner{ grid-template-columns: 1fr; }
      .visualBox{ min-height: 260px; }
      .fan{ height: 240px; }
      .tarotFloatImg{ max-height: 260px; }

      .grid2{ grid-template-columns: 1fr; }
      .gridDateTime{ grid-template-columns: repeat(3, minmax(0,1fr)); }

      .signupHeader{ gap: 14px; }
      .signupImg{ width: 150px; }
      .signupTitle{ white-space: normal; }
      .loginTitle{ white-space: normal; }
      .bookingTitle{ white-space: normal; }

      .topicsHero{grid-template-columns: 1fr; gap: 8px}
      .topicsGrid{ grid-template-columns: 1fr; }
      .topicCard{
        grid-template-columns: 1fr;
        min-height: unset;
      }
      .topicMedia{height: 220px;}
      .topicsInner{padding: 26px 18px 24px;}

      .backCorner{ right: 14px; top: 14px; }
      .pkgInner{ padding: 22px 16px 22px; }
      .pkgCarouselWrap{ height: 220px; }
    }
    @media (max-width: 560px){
      .topbar{grid-template-columns: 1fr; gap:10px}
      .heroInner{padding: 34px 16px}
      .mandalaWrap{width: 320px; height: 320px}

      .introInner{ padding: 18px 14px; }
      .introTitle{ font-size: 24px; }
      .introText{ font-size: 15px; }

      .clowCard{ width: 128px; height: 186px; }
      .c1{ --tx:-98px; --rot:-16deg; }
      .c2{ --tx:-48px; --rot:-8deg; }
      .c3{ --tx:0px;   --rot:0deg; }
      .c4{ --tx:48px;  --rot:8deg; }
      .c5{ --tx:98px;  --rot:16deg; }

      .signupHeader{ flex-direction: column; gap: 12px; }
      .signupImg{ width: 170px; max-width: 70vw; }
      .loginHeader{ flex-direction: column; gap: 10px; }
      .bookingHeader{ flex-direction: column; gap: 12px; }

      .cornerBtn{width: 52px; height: 52px;}
      .gridDateTime{ grid-template-columns: repeat(2, minmax(0,1fr)); }
/* =========================
   READING: TAROT SPREAD UI
   ========================= */
.readingWrap{
  width: 100%;
  display:flex;
  flex-direction:column;
  gap: 16px;
  align-items:center;
}

.tarotTopicBar{
  width: min(980px, 96%);
  border-radius: 16px;
  padding: 14px 14px;
  border: 1px solid rgba(214,177,107,.35);
  background: linear-gradient(180deg, rgba(214,177,107,.22), rgba(214,177,107,.10));
  box-shadow: 0 18px 70px rgba(0,0,0,.35);
}

.tarotTopicTitle{
  font-weight: 900;
  letter-spacing: .3px;
  font-size: 20px;
  margin: 0 0 10px 0;
  color: rgba(255,255,255,.95);
  text-shadow: 0 0 12px rgba(214,177,107,.12);
}

.tarotTopicOpts{
  display:flex;
  flex-wrap:wrap;
  gap: 10px;
}

.topicOptBtn{
  height: 46px;
  padding: 0 16px;
  border-radius: 14px;
  border: 1px solid rgba(255,255,255,.16);
  cursor:pointer;
  font-weight: 900;
  letter-spacing:.2px;
  color: rgba(255,255,255,.95);
  box-shadow: 0 12px 28px rgba(0,0,0,.35);
  transition: transform .15s ease, border-color .2s ease, filter .2s ease;

  /* đỏ đô + chữ trắng */
  background: linear-gradient(180deg, rgba(91,0,18,.92), rgba(0,0,0,.82));
}
.topicOptBtn:hover{ transform: translateY(-1px); filter: brightness(1.05); }
.topicOptBtn.active{
  border-color: rgba(214,177,107,.85);
  box-shadow: 0 16px 34px rgba(214,177,107,.10), 0 14px 30px rgba(0,0,0,.45);
}

.tarotHint{
  width: min(980px, 96%);
  color: rgba(255,255,255,.78);
  font-size: 14px;
  line-height: 1.5;
  margin-top: 2px;
}

/* stage */
.tarotStage{
  width: min(1100px, 98%);
  position: relative;
  display:flex;
  flex-direction:column;
  align-items:center;
  gap: 12px;
  padding: 10px 0 0;
}

/* deck stack */
.deckWrap{
  width: 320px;
  height: 260px;
  position: relative;
  display:grid;
  place-items:center;
}
.deck3D{
  width: 230px;
  height: 160px;
  position: relative;
  transform-style: preserve-3d;
  perspective: 1000px;
  cursor: pointer;
}
.deckShadow{
  position:absolute;
  width: 240px;
  height: 40px;
  border-radius: 999px;
  background: rgba(0,0,0,.58);
  filter: blur(14px);
  bottom: 26px;
  left: 50%;
  transform: translateX(-50%);
  opacity: .85;
}

/* fan row */
.fanRow{
  width: min(1100px, 98%);
  min-height: 210px;
  display:flex;
  justify-content:center;
  align-items:flex-start;
  gap: 10px;
  padding: 16px 10px;
  border-radius: 16px;
  border: 1px solid rgba(255,255,255,.10);
  background: rgba(255,255,255,.03);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);

  opacity: 0;
  transform: translateY(10px);
  pointer-events:none;
  transition: opacity .6s ease, transform .6s ease;
}
.fanRow.ready{
  opacity: 1;
  transform: translateY(0);
  pointer-events:auto;
}

/* card */
.tCard{
  width: 120px;
  height: 185px;
  position: absolute; /* stacked */
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  transform-style: preserve-3d;
  border-radius: 14px;
  will-change: transform;
  transition: transform .7s ease, box-shadow .25s ease;
}
.tCard.inFan{
  position: relative;
  top:auto; left:auto;
  transform:none;
}

.tInner{
  width:100%;
  height:100%;
  position: relative;
  transform-style: preserve-3d;
  transition: transform .78s cubic-bezier(.2,.78,.2,1);
  border-radius: 14px;
}
.tCard.flipped .tInner{ transform: rotateY(180deg); }

.tFace{
  position:absolute;
  inset:0;
  border-radius: 14px;
  backface-visibility: hidden;
  overflow:hidden;
  border: 1px solid rgba(255,255,255,.12);
  box-shadow: 0 18px 40px rgba(0,0,0,.45);
  background: rgba(0,0,0,.30);
}

/* KHÔNG CẮT ẢNH */
.tFace img{
  width:100%;
  height:100%;
  object-fit: contain;
  display:block;
  background: rgba(0,0,0,.18);
}

.tFront{ transform: rotateY(180deg); }
.tBack{ transform: rotateY(0deg); }

.fanRow .tCard.inFan:hover{ transform: translateY(-8px); }

.tCard.selected{
  z-index: 50;
  transform: translateY(-40px) scale(1.02) !important;
  box-shadow: 0 30px 64px rgba(0,0,0,.58);
}

/* spinner emblem */
.tarotSpinner{
  position:absolute;
  left:50%;
  top: 50%;
  transform: translate(-50%,-50%);
  width: 140px;
  height: 140px;
  display:none;
  place-items:center;
  z-index: 999;
  pointer-events:none;
  filter: drop-shadow(0 18px 34px rgba(0,0,0,.55));
}
.tarotSpinner img{
  width:100%;
  height:100%;
  object-fit: contain;
  animation: tarotSpin 1.2s linear infinite;
  border-radius: 18px;
}
@keyframes tarotSpin{ from{transform:rotate(0)} to{transform:rotate(360deg)} }

/* result */
.tarotResult{
  width: min(980px, 96%);
  border-radius: 16px;
  border: 1px solid rgba(214,177,107,.22);
  background: rgba(214,177,107,.06);
  box-shadow: 0 18px 70px rgba(0,0,0,.35);
  padding: 16px 14px;
  display:none;
}
.tarotResult h3{
  margin: 0 0 10px 0;
  font-size: 18px;
  letter-spacing:.2px;
  color: rgba(255,255,255,.95);
}
.tarotResult p{
  margin: 0;
  line-height: 1.75;
  font-size: 15px;
  color: rgba(255,255,255,.88);
  white-space: pre-line;
}

/* =========================
   BOOKING SELECT OPTION COLOR FIX
   ========================= */
/* select itself */
.select{
  color: rgba(255,255,255,.94);
}
/* options: đỏ đô chữ trắng */
.select option{
  background: #5b0012;
  color: #ffffff;
}
    }
/* =========================
   READING (XEM TAROT) - FIX LAYOUT + DECK
   ========================= */
.readingBoard{ min-height: 760px; }
.readingInner{ min-height: 760px; }
.readingHero{ height: 220px; }

.readingWrap{
  margin-top: 10px;
  border-radius: 14px;
  border: 1px solid rgba(255,255,255,.14);
  background: rgba(0,0,0,.55);
  box-shadow: 0 18px 70px rgba(0,0,0,.40);
  padding: 18px 18px 22px;
  display:flex;
  flex-direction:column;
  align-items:center;
  gap: 14px;
}

.readingOptionBar{
  width: min(980px, 96%);
  height: 56px;
  border-radius: 18px;
  border: 1px solid rgba(255,255,255,.14);
  background: rgba(0,0,0,.55);
  display:flex;
  gap: 10px;
  padding: 8px;
}

.readingOpt{
  flex:1;
  border-radius: 14px;
  border: 1px solid rgba(255,255,255,.18);
  background: linear-gradient(180deg, rgba(91,0,18,.88), rgba(0,0,0,.78)); /* đỏ đô */
  color: rgba(255,255,255,.96);
  font-weight: 900;
  letter-spacing: .2px;
  cursor:pointer;
  box-shadow: 0 10px 24px rgba(0,0,0,.35);
  transition: transform .15s ease, border-color .2s ease, filter .2s ease;
}
.readingOpt:hover{ transform: translateY(-1px); border-color: rgba(214,177,107,.55); }
.readingOpt.active{
  border-color: rgba(214,177,107,.85);
  filter: brightness(1.06);
}

.readingHint{
  width:min(980px, 96%);
  text-align:center;
  color: rgba(255,255,255,.86);
  font-weight: 700;
  letter-spacing:.2px;
  padding-top: 4px;
}

.readingStage{
  width: min(980px, 96%);
  min-height: 360px;
  display:flex;
  align-items:center;
  justify-content:center;
  position:relative;
  margin-top: 6px;
}

/* ====== STACK (ban đầu) ====== */
.deckStack{
  width: 260px;
  height: 170px;
  position:relative;
  border:0;
  background: transparent;
  cursor:pointer;
  perspective: 900px;
  transition: transform .2s ease;
}
.deckStack:hover{ transform: translateY(-2px); }

.stackCard, .stackTop{
  position:absolute;
  inset: 0;
  border-radius: 14px;
  background-image: url("https://i.pinimg.com/1200x/d9/15/55/d9155549a05260f7d3f9fce9555e5f85.jpg");
  background-repeat: no-repeat;
  background-position: center;
  background-size: contain; /* không cắt ảnh */
  filter: drop-shadow(0 18px 40px rgba(0,0,0,.70));
  transform-style: preserve-3d;
}

/* mấy lá dưới tạo cảm giác 3D chồng */
.stackCard.s1{ transform: translate(10px, 10px) rotateX(12deg) rotateZ(-2deg); opacity:.70; }
.stackCard.s2{ transform: translate(7px, 7px) rotateX(10deg) rotateZ(-1.6deg); opacity:.78; }
.stackCard.s3{ transform: translate(4px, 4px) rotateX(8deg) rotateZ(-1.2deg); opacity:.86; }
.stackCard.s4{ transform: translate(2px, 2px) rotateX(6deg) rotateZ(-.8deg); opacity:.92; }
.stackCard.s5{ transform: translate(1px, 1px) rotateX(4deg) rotateZ(-.4deg); opacity:.96; }

/* lá trên cùng */
.stackTop{
  transform: translate(0,0) rotateX(0deg) rotateZ(0deg);
  opacity:1;
  box-shadow: 0 22px 55px rgba(0,0,0,.60);
  border: 1px solid rgba(214,177,107,.18);
}

/* trạng thái đang xáo 10s */
.deckStack.shuffling .stackTop{
  animation: stackShuffle 1.1s ease-in-out infinite;
}
@keyframes stackShuffle{
  0%{ transform: translate(0,0) rotateZ(0deg) rotateY(0deg); }
  25%{ transform: translate(-6px,-4px) rotateZ(-6deg) rotateY(10deg); }
  50%{ transform: translate(6px,2px) rotateZ(6deg) rotateY(-10deg); }
  75%{ transform: translate(-3px,5px) rotateZ(-4deg) rotateY(8deg); }
  100%{ transform: translate(0,0) rotateZ(0deg) rotateY(0deg); }
}

/* ====== SPREAD (sau khi dàn) ====== */
.spreadGrid{
  width: min(980px, 96%);
  display:grid;
  grid-template-columns: repeat(10, 1fr); /* 2 hàng x 10 lá = 20 */
  gap: 10px;
  justify-items:center;
  align-items:center;
  padding: 16px 8px;
  opacity:0;
  transform: translateY(14px) scale(.985);
  pointer-events:none;
  transition: opacity .55s ease, transform .55s ease;
}
.spreadGrid.show{
  opacity:1;
  transform: translateY(0) scale(1);
  pointer-events:auto;
}

.rCard{
  width: 86px;
  height: 122px;
  border-radius: 12px;
  border: 1px solid rgba(255,255,255,.15);
  background: rgba(0,0,0,.35);
  position:relative;
  perspective: 1000px;
  cursor:pointer;
  transition: transform .18s ease, filter .18s ease;
}
.rCard:hover{ transform: translateY(-3px); filter: brightness(1.03); }

.rInner{
  position:absolute;
  inset:0;
  border-radius: 12px;
  transform-style: preserve-3d;
  transition: transform .65s ease;
}
.rCard.pickUp .rInner{
  transform: translateY(-44px) rotateY(180deg);
}

.rFace{
  position:absolute;
  inset:0;
  border-radius: 12px;
  backface-visibility: hidden;
  background-repeat: no-repeat;
  background-position:center;
  background-size: contain; /* không cắt ảnh */
}

/* back */
.rBack{
  background-image: url("https://i.pinimg.com/1200x/d9/15/55/d9155549a05260f7d3f9fce9555e5f85.jpg");
}
/* front (set bằng JS) */
.rFront{
  transform: rotateY(180deg);
  background-color: rgba(0,0,0,.15);
}

/* đã chọn thì disable hover */
.rCard.lock{
  cursor: default;
  opacity: .96;
}
.rCard.lock:hover{ transform:none; }

/* Loader: 3 dots jumping */
.readingLoader{
  margin-top: 8px;
  height: 44px;
  display:flex;
  align-items:center;
  justify-content:center;
}
.dots{ display:flex; gap:10px; }
.dots span{
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(255,255,255,.92);
  opacity:.85;
  animation: dotJump 1.1s infinite ease-in-out;
}
.dots span:nth-child(2){ animation-delay: .15s; }
.dots span:nth-child(3){ animation-delay: .30s; }
@keyframes dotJump{
  0%,100%{ transform: translateY(0); opacity:.55; }
  50%{ transform: translateY(-10px); opacity:1; }
}

.readingMessage{
  width: min(980px, 96%);
  margin-top: 10px;
  padding: 16px 16px;
  border-radius: 14px;
  border: 1px solid rgba(255,255,255,.14);
  background: rgba(0,0,0,.62);
  line-height: 1.75;
  color: rgba(255,255,255,.92);
  box-shadow: 0 18px 60px rgba(0,0,0,.35);
}

/* responsive */
@media (max-width: 980px){
  .spreadGrid{ grid-template-columns: repeat(8, 1fr); }
  .rCard{ width: 82px; height: 118px; }
}
@media (max-width: 560px){
  .spreadGrid{ grid-template-columns: repeat(5, 1fr); gap: 8px; }
  .rCard{ width: 70px; height: 102px; }
  .deckStack{ width: 240px; height: 160px; }
}

  </style>
</head>

<body>
  <canvas id="meteorBg"></canvas>

  <div class="page">
    <div class="frame">

      <!-- Top navigation -->
      <div class="topbar">
        <div class="pill" data-open-tab="#topics"><span>CÁC CHỦ ĐỀ &amp; CÂU HỎI</span></div>

        <!-- Multi-level menu: Packages -->
        <div class="navItem">
          <div class="pill"><span>CÁC GÓI XEM</span></div>
          <div class="submenu">
            <div class="subItem" data-open-tab="#packagesQ">
              <div class="subTitle">Gói theo số lượng câu hỏi</div>
            </div>
            <div class="subItem" data-open-tab="#packagesT">
              <div class="subTitle">Gói theo thời gian xem</div>
              <div class="subNote">Dành cho khách đặt lịch xem trực tiếp.</div>
            </div>
          </div>
        </div>

        <div class="pill" data-open-tab="#reading"><span>XEM TAROT</span></div>
        <div class="pill" data-open-booking="1"><span>ĐẶT LỊCH XEM TRỰC TIẾP</span></div>
      </div>

      <!-- ================= HOME ================= -->
      <section class="section" id="home">
        <section class="hero">
          <canvas id="dust"></canvas>
          <div class="heroInner">

            <div class="leftBlock">
              <h1 class="title">TAROT</h1>

              <svg class="sparkle big" style="left: 220px; top: -10px;" viewBox="0 0 24 24">
                <path fill="white" d="M12 0l1.2 7.1L20 4l-3.1 6.1L24 12l-7.1 1.2L20 20l-6.8-3.1L12 24l-1.2-7.1L4 20l3.1-6.8L0 12l7.1-1.9L4 4l6.8 3.1L12 0z"/>
              </svg>
              <svg class="sparkle small" style="left: 340px; top: 64px;" viewBox="0 0 24 24">
                <path fill="white" d="M12 1.5l.9 5.2 5-2.3-2.3 5 5.2.9-5.2.9 2.3 5-5-2.3-.9 5.2-.9-5.2-5 2.3 2.3-5-5.2-.9 5.2-.9-2.3-5 5 2.3.9-5.2z"/>
              </svg>
              <svg class="sparkle" style="left: 120px; top: 108px;" viewBox="0 0 24 24">
                <path fill="white" d="M12 0l1.2 7.1L20 4l-3.1 6.1L24 12l-7.1 1.2L20 20l-6.8-3.1L12 24l-1.2-7.1L4 20l3.1-6.8L0 12l7.1-1.9L4 4l6.8 3.1L12 0z"/>
              </svg>

              <div class="btnCol">
                <button class="ghostBtn" id="introBtn">GIỚI THIỆU</button>
                <button class="ghostBtn authBtn auth--signup" id="authBtn"><span>ĐĂNG KÍ</span></button>
              </div>
            </div>

            <div class="rightBlock">
              <div class="mandalaWrap" aria-hidden="true">
                <div class="mandala"></div>
                <div class="mandalaGlow"></div>
              </div>
            </div>
          </div>
        </section>

        <div class="introWrap" id="introSections">
          <section class="introSection" aria-label="Giới thiệu về Tarot">
            <div class="introInner">
              <div>
                <div class="introBadge"><i></i> GIỚI THIỆU</div>
                <h2 class="introTitle">Giới thiệu về Tarot</h2>
                <p class="introText">
                  Tarot là hệ thống biểu tượng tâm linh được sử dụng rộng rãi như một công cụ hỗ trợ nhận thức và định hướng cá nhân.
                  Thông qua cấu trúc và ý nghĩa của từng lá bài, Tarot giúp làm rõ các khía cạnh về cảm xúc, suy nghĩ và hoàn cảnh hiện tại,
                  từ đó mở ra góc nhìn sâu sắc hơn cho việc ra quyết định.
                </p>
              </div>

              <div class="visualBox" aria-hidden="true">
                <div class="tarotFloatStage">
                  <img class="tarotFloatImg"
                       src="https://i.pinimg.com/736x/e9/02/ef/e902ef30f0a51aac4671ba1ba57e4258.jpg"
                       alt="Tarot Illustration" />
                </div>
              </div>
            </div>
          </section>

          <section class="introSection" aria-label="Giới thiệu về Clow Card">
            <div class="introInner">
              <div>
                <div class="introBadge"><i></i> GIỚI THIỆU</div>
                <h2 class="introTitle">Giới thiệu về Clow Card</h2>
                <p class="introText">
                  Clow Card là bộ bài mang tính biểu tượng cao, kết hợp yếu tố huyền thuật và tâm lý trực giác.
                  Mỗi lá bài đại diện cho một dạng năng lượng riêng, phản ánh trạng thái cảm xúc và các tình huống trong cuộc sống.
                </p>
              </div>

              <div class="visualBox" aria-hidden="true">
                <div class="cardStage">
                  <div class="fan">
                    <div class="clowCard c1"><img alt="Clow Card" src="https://i.pinimg.com/1200x/d9/15/55/d9155549a05260f7d3f9fce9555e5f85.jpg"></div>
                    <div class="clowCard c2"><img alt="Clow Card" src="https://i.pinimg.com/1200x/d9/15/55/d9155549a05260f7d3f9fce9555e5f85.jpg"></div>
                    <div class="clowCard c3"><img alt="Clow Card" src="https://i.pinimg.com/1200x/d9/15/55/d9155549a05260f7d3f9fce9555e5f85.jpg"></div>
                    <div class="clowCard c4"><img alt="Clow Card" src="https://i.pinimg.com/1200x/d9/15/55/d9155549a05260f7d3f9fce9555e5f85.jpg"></div>
                    <div class="clowCard c5"><img alt="Clow Card" src="https://i.pinimg.com/1200x/d9/15/55/d9155549a05260f7d3f9fce9555e5f85.jpg"></div>
                  </div>
                </div>
              </div>

            </div>
          </section>
        </div>
      </section>

      <!-- ================= SIGNUP ================= -->
      <section class="section" id="signup">
        <div class="signupPage">
          <div class="signupHeader">
            <img class="signupImg left"
                 src="https://i.pinimg.com/736x/d2/ac/93/d2ac93a0d47016fa4dec77582a5c011b.jpg"
                 alt="Left image" />
            <h2 class="signupTitle">ĐĂNG KÍ TÀI KHOẢN</h2>
            <img class="signupImg right"
                 src="https://i.pinimg.com/736x/cb/70/c0/cb70c0d4c67264154086c2b046611d12.jpg"
                 alt="Right image" />
          </div>

          <div class="signupBody">
            <div class="formCard">
              <form id="registerForm" autocomplete="on">
                <div class="grid2">
                  <div class="field">
                    <div class="label">Họ và tên</div>
                    <input class="input" type="text" name="fullname" placeholder="Nhập họ và tên" required />
                  </div>

                  <div class="field">
                    <div class="label">Email</div>
                    <input class="input" type="email" name="email" placeholder="example@gmail.com" required />
                  </div>

                  <div class="field">
                    <div class="label">Số điện thoại</div>
                    <input class="input" type="tel" name="phone" placeholder="Nhập số điện thoại" required />
                  </div>

                  <div class="field">
                    <div class="label">Mật khẩu</div>
                    <input class="input" type="password" name="password" placeholder="••••••••" required />
                  </div>
                </div>

                <div class="formActions">
                  <button class="goldBtn" type="submit">ĐĂNG KÍ</button>

                  <button class="iconBtn" type="button" id="backHomeBtn" aria-label="Về trang chủ">
                    <svg viewBox="0 0 24 24" aria-hidden="true">
                      <path d="M14.7 5.3a1 1 0 0 1 0 1.4L10.41 11H20a1 1 0 1 1 0 2h-9.59l4.29 4.29a1 1 0 1 1-1.4 1.42l-6-6a1 1 0 0 1 0-1.42l6-6a1 1 0 0 1 1.4 0z"/>
                    </svg>
                  </button>
                </div>
              </form>
            </div>
          </div>

        </div>
      </section>

      <!-- ================= LOGIN ================= -->
      <section class="section" id="login">
        <div class="loginPage">
          <div class="loginHeader">
            <h2 class="loginTitle">ĐĂNG NHẬP</h2>
          </div>

          <div class="signupBody">
            <div class="formCard">
              <form id="loginForm" autocomplete="on">
                <div class="grid2">
                  <div class="field">
                    <div class="label">Tên đăng nhập</div>
                    <input class="input" type="text" name="username" placeholder="Nhập tên" required />
                  </div>

                  <div class="field">
                    <div class="label">Mật khẩu</div>
                    <input class="input" type="password" name="password" placeholder="••••••••" required />
                  </div>
                </div>

                <div class="formActions">
                  <button class="goldBtn" type="submit">ĐĂNG NHẬP</button>
                  <button class="altBtn" type="button" id="goSignupBtn">ĐĂNG KÍ</button>

                  <button class="iconBtn" type="button" id="backHomeBtn2" aria-label="Về trang chủ">
                    <svg viewBox="0 0 24 24" aria-hidden="true">
                      <path d="M14.7 5.3a1 1 0 0 1 0 1.4L10.41 11H20a1 1 0 1 1 0 2h-9.59l4.29 4.29a1 1 0 1 1-1.4 1.42l-6-6a1 1 0 0 1 0-1.42l6-6a1 1 0 0 1 1.4 0z"/>
                    </svg>
                  </button>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- ================= TOPICS ================= -->
      <section class="section" id="topics">
        <div class="topicsBoard">
          <div class="topicsInner">
            <div class="topicsHero">
              <h2 class="topicsTitle">CHỦ ĐỀ &amp; CÂU HỎI</h2>
              <p class="topicsSub">Tarot • Clow Card • Tone đỏ đô / đen / vàng đồng</p>
            </div>

            <div class="topicsGrid">
              <article class="topicCard red pos-l1">
                <div class="topicMedia">
                  <img src="https://i.pinimg.com/1200x/b8/4e/ac/b84eacf046409e034936730bf311495e.jpg" alt="Tình cảm & mối quan hệ">
                </div>
                <div class="topicBody">
                  <div class="topicKicker"><i></i> Tình cảm &amp; mối quan hệ</div>
                  <p class="topicText">Mối quan hệ này đang phát triển theo hướng nào?

Người ấy thật sự nghĩ gì về tôi?

Tôi cần làm gì để tình cảm tiến triển tốt hơn?</p>
                </div>
              </article>

              <article class="topicCard black pos-r1">
                <div class="topicMedia">
                  <img src="https://i.pinimg.com/1200x/03/ce/7a/03ce7a0187023b0ec26f33192f3fcc8a.jpg" alt="Phát triển cá nhân">
                </div>
                <div class="topicBody">
                  <div class="topicKicker"><i></i> Phát triển &amp; cá nhân</div>
                  <p class="topicText">Điều gì đang cản trở tôi lúc này?

Tôi cần học bài học gì trong giai đoạn này?

Năng lượng hiện tại của tôi đang hướng đến đâu?</p>
                </div>
              </article>

              <article class="topicCard black pos-l2">
                <div class="topicMedia">
                  <img src="https://i.pinimg.com/736x/70/e7/ff/70e7ff9e0099e95add86640ee4fcd657.jpg" alt="Công việc & học tập">
                </div>
                <div class="topicBody">
                  <div class="topicKicker"><i></i> Công việc &amp; học tập</div>
                  <p class="topicText">Hướng đi hiện tại có phù hợp với tôi không?

Cơ hội nào đang đến mà tôi chưa nhìn thấy?

Tôi nên tập trung vào điều gì để tiến xa hơn?</p>
                </div>
              </article>

              <article class="topicCard red pos-r2">
                <div class="topicMedia">
                  <img src="https://i.pinimg.com/736x/87/0e/75/870e75cd2b2620e95febaa55b0e71351.jpg" alt="Quyết định & lựa chọn">
                </div>
                <div class="topicBody">
                  <div class="topicKicker"><i></i> Quyết định &amp; lựa chọn</div>
                  <p class="topicText">Lựa chọn nào mang lại lợi ích lâu dài cho tôi?

Nếu tôi đi theo hướng này, điều gì có thể xảy ra?

Tôi đang bỏ sót điều quan trọng nào?</p>
                </div>
              </article>
            </div>
          </div>

          <div class="backCorner">
            <button class="cornerBtn" data-back-home aria-label="Về trang chủ">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M14.7 5.3a1 1 0 0 1 0 1.4L10.41 11H20a1 1 0 1 1 0 2h-9.59l4.29 4.29a1 1 0 1 1-1.4 1.42l-6-6a1 1 0 0 1 0-1.42l6-6a1 1 0 0 1 1.4 0z"/>
              </svg>
            </button>
          </div>
        </div>
      </section>

      <!-- ================= PACKAGES: QUESTIONS ================= -->
      <section class="section" id="packagesQ">
        <div class="pkgBoard pkgQ">
          <div class="pkgInner">
            <div class="pkgCarouselWrap" data-carousel data-title="GÓI THEO CÂU HỎI">
              <div class="pkgSlide show" style="background-image:url('https://i.pinimg.com/736x/27/3c/75/273c759abcea1107a001ceb176a38f0e.jpg')"></div>
              <div class="pkgSlide" style="background-image:url('https://i.pinimg.com/736x/c0/af/7c/c0af7cc11bd71408f4a7ed6a6ec4705f.jpg')"></div>
              <div class="pkgSlide" style="background-image:url('https://i.pinimg.com/736x/9c/2a/75/9c2a756dd452a6315232ba55246e9e4c.jpg')"></div>
              <h2 class="pkgGlowTitle">GÓI THEO CÂU HỎI</h2>
            </div>

            <div class="pkgTableWrap">
              <table class="pkgTable" aria-label="Bảng giá gói theo câu hỏi">
                <thead>
                  <tr>
                    <th style="width:28%;">Gói</th>
                    <th>Nội dung</th>
                    <th style="width:22%;">Câu hỏi</th>
                    <th style="width:14%;">Giá</th>
                  </tr>
                </thead>
                <tbody>
                  <tr>
                    <td class="pkgName">🌸 Gói Khế Ước Ánh Sao</td>
                    <td class="pkgMuted">Giải đáp nhanh điều bạn đang băn khoăn — như một lời thì thầm từ những lá bài.</td>
                    <td class="pkgMuted">• 2 câu thường
• 1 Yes/No</td>
                    <td class="pkgPrice">50.000 VND</td>
                  </tr>
                  <tr>
                    <td class="pkgName">🌙 Gói Phong Ấn Trăng Non</td>
                    <td class="pkgMuted">Khám phá năng lượng xoay quanh bạn — mở ra những điều chưa nhìn thấy.</td>
                    <td class="pkgMuted">• 3 câu thường
• 2 Yes/No</td>
                    <td class="pkgPrice">90.000 VND</td>
                  </tr>
                  <tr>
                    <td class="pkgName">✨ Gói Triệu Hồi Vận Mệnh</td>
                    <td class="pkgMuted">Đào sâu vấn đề — tìm ra hướng đi và bài học.</td>
                    <td class="pkgMuted">• 5 câu thường
• 2 Yes/No</td>
                    <td class="pkgPrice">140.000 VND</td>
                  </tr>
                  <tr>
                    <td class="pkgName">🔮 Gói Kết Giới Ma Pháp</td>
                    <td class="pkgMuted">Trải bài chuyên sâu — đọc năng lượng tương lai gần.</td>
                    <td class="pkgMuted">• 7 câu thường
• 3 Yes/No</td>
                    <td class="pkgPrice">200.000 VND</td>
                  </tr>
                  <tr>
                    <td class="pkgName">🌟 Gói Phong Ấn Vĩnh Hằng</td>
                    <td class="pkgMuted">Trải bài toàn diện — phân tích sâu nhiều khía cạnh cuộc sống.</td>
                    <td class="pkgMuted">• 10 câu thường
• 5 Yes/No</td>
                    <td class="pkgPrice">290.000 VND</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div class="backCorner">
            <button class="cornerBtn" data-back-home aria-label="Về trang chủ">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M14.7 5.3a1 1 0 0 1 0 1.4L10.41 11H20a1 1 0 1 1 0 2h-9.59l4.29 4.29a1 1 0 1 1-1.4 1.42l-6-6a1 1 0 0 1 0-1.42l6-6a1 1 0 0 1 1.4 0z"/>
              </svg>
            </button>
          </div>
        </div>
      </section>

      <!-- ================= PACKAGES: TIME ================= -->
      <section class="section" id="packagesT">
        <div class="pkgBoard pkgT">
          <div class="pkgInner">
            <div class="pkgCarouselWrap" data-carousel data-title="GÓI THEO THỜI GIAN">
              <div class="pkgSlide show" style="background-image:url('https://i.pinimg.com/736x/27/3c/75/273c759abcea1107a001ceb176a38f0e.jpg')"></div>
              <div class="pkgSlide" style="background-image:url('https://i.pinimg.com/736x/c0/af/7c/c0af7cc11bd71408f4a7ed6a6ec4705f.jpg')"></div>
              <div class="pkgSlide" style="background-image:url('https://i.pinimg.com/736x/9c/2a/75/9c2a756dd452a6315232ba55246e9e4c.jpg')"></div>
              <h2 class="pkgGlowTitle">GÓI THEO THỜI GIAN</h2>
            </div>

            <div class="pkgTableWrap">
              <table class="pkgTable" aria-label="Bảng giá gói theo thời gian">
                <thead>
                  <tr>
                    <th style="width:26%;">Gói</th>
                    <th style="width:14%;">Thời gian</th>
                    <th>Nội dung</th>
                    <th style="width:14%;">Giá</th>
                    <th style="width:14%;">Đặt lịch</th>
                  </tr>
                </thead>
                <tbody>
                  <tr>
                    <td class="pkgName">✨ Nghi Thức Ánh Trăng</td>
                    <td class="pkgMuted">~30 phút</td>
                    <td class="pkgMuted">Giải bài trọng tâm — kết nối nhanh với năng lượng hiện tại.</td>
                    <td class="pkgPrice">120.000 VND</td>
                    <td><button class="bookMiniBtn" data-book-time="Nghi Thức Ánh Trăng">ĐẶT LỊCH</button></td>
                  </tr>
                  <tr>
                    <td class="pkgName">🌸 Nghi Thức Hoa Anh Đào</td>
                    <td class="pkgMuted">~60 phút</td>
                    <td class="pkgMuted">Trải bài nhiều lớp — giải mã điều đang chuyển động quanh bạn.</td>
                    <td class="pkgPrice">230.000 VND</td>
                    <td><button class="bookMiniBtn" data-book-time="Nghi Thức Hoa Anh Đào">ĐẶT LỊCH</button></td>
                  </tr>
                  <tr>
                    <td class="pkgName">🔮 Nghi Thức Pháp Trận Sakura</td>
                    <td class="pkgMuted">~90 phút</td>
                    <td class="pkgMuted">Trải bài toàn diện — đào sâu tâm trí &amp; hướng đi.</td>
                    <td class="pkgPrice">350.000 VND</td>
                    <td><button class="bookMiniBtn" data-book-time="Nghi Thức Pháp Trận Sakura">ĐẶT LỊCH</button></td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div class="backCorner">
            <button class="cornerBtn" data-back-home aria-label="Về trang chủ">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M14.7 5.3a1 1 0 0 1 0 1.4L10.41 11H20a1 1 0 1 1 0 2h-9.59l4.29 4.29a1 1 0 1 1-1.4 1.42l-6-6a1 1 0 0 1 0-1.42l6-6a1 1 0 0 1 1.4 0z"/>
              </svg>
            </button>
          </div>
        </div>
      </section>

<!-- ================= READING ================= -->
<section class="section" id="reading">
  <div class="pkgBoard pkgQ readingBoard">
    <div class="pkgInner readingInner">
      <div class="pkgCarouselWrap readingHero">
        <div class="pkgSlide show" style="background-image:url('https://i.pinimg.com/736x/17/20/73/1720730a86b4e9cdb114dbc1c8b98b37.jpg')"></div>
        <h2 class="pkgGlowTitle">XEM TAROT</h2>
      </div>

      <div class="readingWrap">
        <!-- option box (đỏ đô chữ trắng) -->
        <div class="readingOptionBar">
          <button class="readingOpt active" data-topic="love">TÌNH CẢM</button>
          <button class="readingOpt" data-topic="work">CÔNG VIỆC</button>
          <button class="readingOpt" data-topic="relation">MỐI QUAN HỆ</button>
        </div>

        <!-- hint text -->
        <div class="readingHint" id="readingHint">Nhấn vào chồng bài để xáo và dàn bài.</div>

        <!-- stage -->
        <div class="readingStage">
          <!-- STACK (ban đầu hiện) -->
          <button class="deckStack" id="deckStack" aria-label="Chồng bài (nhấn để dàn bài)">
            <span class="stackCard s1"></span>
            <span class="stackCard s2"></span>
            <span class="stackCard s3"></span>
            <span class="stackCard s4"></span>
            <span class="stackCard s5"></span>
            <span class="stackTop"></span>
          </button>

          <!-- SPREAD (sau khi dàn hiện) -->
          <div class="spreadGrid" id="spreadGrid" aria-hidden="true"></div>
        </div>

        <!-- loading 3 dots (thay mandala) -->
        <div class="readingLoader" id="readingLoader" hidden>
          <div class="dots" aria-label="Đang tải">
            <span></span><span></span><span></span>
          </div>
        </div>

        <!-- message -->
        <div class="readingMessage" id="readingMessage" hidden></div>
      </div>
    </div>

    <div class="backCorner">
      <button class="cornerBtn" data-back-home aria-label="Về trang chủ">
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <path d="M14.7 5.3a1 1 0 0 1 0 1.4L10.41 11H20a1 1 0 1 1 0 2h-9.59l4.29 4.29a1 1 0 1 1-1.4 1.42l-6-6a1 1 0 0 1 0-1.42l6-6a1 1 0 0 1 1.4 0z"/>
        </svg>
      </button>
    </div>
  </div>
</section>

      <!-- ================= BOOKING (FINAL) ================= -->
      <section class="section" id="booking">
        <div class="bookingPage">
          <div class="bookingHeader">
            <img class="signupImg left"
                 src="https://i.pinimg.com/736x/d2/ac/93/d2ac93a0d47016fa4dec77582a5c011b.jpg"
                 alt="Left image" />
            <h2 class="bookingTitle">ĐẶT LỊCH XEM TRỰC TIẾP</h2>
            <img class="signupImg right"
                 src="https://i.pinimg.com/736x/cb/70/c0/cb70c0d4c67264154086c2b046611d12.jpg"
                 alt="Right image" />
          </div>

          <div class="bookingBody">
            <div class="formCard">
              <form id="bookingForm" autocomplete="on">
                <div class="grid2">
                  <div class="field">
                    <div class="label">Họ và tên</div>
                    <input class="input" type="text" name="fullname" placeholder="Nhập họ và tên" required />
                  </div>

                  <div class="field">
                    <div class="label">Email</div>
                    <input class="input" type="email" name="email" placeholder="example@gmail.com" required />
                  </div>

                  <div class="field">
                    <div class="label">Số điện thoại</div>
                    <input class="input" type="tel" name="phone" placeholder="Nhập số điện thoại" required />
                  </div>

                  <div class="field">
                    <div class="label">Hình thức xem</div>
                    <select class="select" name="mode" required>
                      <option value="" selected disabled>Chọn hình thức</option>
                      <option value="direct">Trực tiếp</option>
                      <option value="video">Video call</option>
                    </select>
                  </div>
                </div>

                <div class="field" style="margin-top:14px;">
                  <div class="label">Thời gian đặt lịch (Ngày / Tháng / Năm / Giờ / Phút)</div>
                  <div class="gridDateTime">
                    <input class="input" type="number" name="day" min="1" max="31" placeholder="DD" required />
                    <input class="input" type="number" name="month" min="1" max="12" placeholder="MM" required />
                    <input class="input" type="number" name="year" min="2025" max="2100" placeholder="YYYY" required />
                    <input class="input" type="number" name="hour" min="0" max="23" placeholder="HH" required />
                    <input class="input" type="number" name="minute" min="0" max="59" placeholder="Min" required />
                    <select class="select" name="timezone">
                      <option value="Asia/Ho_Chi_Minh" selected>GMT+7</option>
                    </select>
                  </div>
                </div>

                <!-- show only when user opened booking from HOME top button -->
                <div class="field" id="bookingPackageField" style="margin-top:14px; display:none;">
                  <div class="label">Chọn gói (theo thời gian)</div>
                  <select class="select" name="package" id="bookingPackageSelect">
                    <option value="" selected disabled>Chọn gói</option>
                    <option value="Nghi Thức Ánh Trăng">✨ Nghi Thức Ánh Trăng (~30 phút)</option>
                    <option value="Nghi Thức Hoa Anh Đào">🌸 Nghi Thức Hoa Anh Đào (~60 phút)</option>
                    <option value="Nghi Thức Pháp Trận Sakura">🔮 Nghi Thức Pháp Trận Sakura (~90 phút)</option>
                  </select>
                </div>

                <div class="formActions">
                  <button class="goldBtn bookBtn" id="bookSubmitBtn" type="submit">ĐẶT LỊCH</button>

                  <button class="iconBtn" type="button" id="backHomeBtnBooking" aria-label="Về trang chủ">
                    <svg viewBox="0 0 24 24" aria-hidden="true">
                      <path d="M14.7 5.3a1 1 0 0 1 0 1.4L10.41 11H20a1 1 0 1 1 0 2h-9.59l4.29 4.29a1 1 0 1 1-1.4 1.42l-6-6a1 1 0 0 1 0-1.42l6-6a1 1 0 0 1 1.4 0z"/>
                    </svg>
                  </button>
                </div>
              </form>
            </div>
          </div>

        </div>
      </section>

    </div>
  </div>

  <script>
    /* ===========================
       AUTH STATE (localStorage)
       =========================== */
    const AUTH_KEY = "tarot_auth_v2";
    function getAuth(){
      try{
        const raw = localStorage.getItem(AUTH_KEY);
        if(!raw) return { registered:false, loggedIn:false, profile:null };
        const obj = JSON.parse(raw);
        return { registered: !!obj.registered, loggedIn: !!obj.loggedIn, profile: obj.profile || null };
      }catch(_){
        return { registered:false, loggedIn:false, profile:null };
      }
    }
    function setAuth(next){ localStorage.setItem(AUTH_KEY, JSON.stringify(next)); }

    /* ===========================
       Router
       =========================== */
    const sections = {
      home: document.getElementById("home"),
      signup: document.getElementById("signup"),
      login: document.getElementById("login"),
      topics: document.getElementById("topics"),
      packagesQ: document.getElementById("packagesQ"),
      packagesT: document.getElementById("packagesT"),
      reading: document.getElementById("reading"),
      booking: document.getElementById("booking")
    };

    function scrollTopSafe(){ try{ window.scrollTo(0,0); }catch(_){ } }

    function showRoute(){
      const hash = (location.hash || "#home").replace("#","");
      Object.values(sections).forEach(s => s.classList.remove("show"));
      (sections[hash] || sections.home).classList.add("show");

      if(hash !== "home"){
        introSections.classList.remove("show");
      }

      requestAnimationFrame(() => {
        scrollTopSafe();
        resizeMeteor();
        resizeDust();
      });

      // If booking is opened in this tab, enforce auth
      if(hash === "booking"){
        const auth = getAuth();
        if(!auth.registered || !auth.loggedIn){
          alert("Bạn cần đăng nhập để đặt lịch.");
          location.hash = "#home";
          renderAuthButton();
          return;
        }
        renderBookingFormByCtx();
      }
    }
    window.addEventListener("hashchange", showRoute);

    /* ===========================
       Intro toggle
       =========================== */
    const introBtn = document.getElementById("introBtn");
    const introSections = document.getElementById("introSections");
    introBtn.addEventListener("click", () => {
      introSections.classList.toggle("show");
      if(introSections.classList.contains("show")){
        introSections.scrollIntoView({ behavior: "smooth", block: "start" });
      }
    });

    /* ===========================
       Auth button state render
       =========================== */
    const authBtn = document.getElementById("authBtn");
    function renderAuthButton(){
      const auth = getAuth();
      authBtn.classList.remove("auth--signup","auth--login","auth--logged");

      if(!auth.registered){
        authBtn.classList.add("auth--signup");
        authBtn.querySelector("span").textContent = "ĐĂNG KÍ";
        authBtn.title = "Đăng kí tài khoản";
      }else if(auth.registered && !auth.loggedIn){
        authBtn.classList.add("auth--login");
        authBtn.querySelector("span").textContent = "ĐĂNG NHẬP";
        authBtn.title = "Nhấn để mở form đăng nhập";
      }else{
        authBtn.classList.add("auth--logged");
        authBtn.querySelector("span").textContent = "ĐÃ ĐĂNG NHẬP";
        authBtn.title = "Nhấn để thoát đăng nhập";
      }
    }

    authBtn.addEventListener("click", () => {
      const auth = getAuth();
      if(!auth.registered){ location.hash = "#signup"; return; }
      if(auth.registered && !auth.loggedIn){ location.hash = "#login"; return; }
      if(auth.registered && auth.loggedIn){
        setAuth({ ...auth, loggedIn:false });
        renderAuthButton();
        alert("Bạn đã thoát đăng nhập.");
        location.hash = "#home";
      }
    });

    /* ===========================
       Signup form
       =========================== */
    const registerForm = document.getElementById("registerForm");
    registerForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const form = new FormData(registerForm);
      const profile = {
        fullname: String(form.get("fullname") || "").trim(),
        email: String(form.get("email") || "").trim(),
        phone: String(form.get("phone") || "").trim(),
        password: String(form.get("password") || "")
      };
      setAuth({ registered: true, loggedIn: false, profile });
      alert("Đăng kí thành công! Giờ bạn bấm ĐĂNG NHẬP để đăng nhập.");
      registerForm.reset();
      location.hash = "#home";
      setTimeout(renderAuthButton, 0);
    });

    document.getElementById("backHomeBtn").addEventListener("click", () => location.hash = "#home");

    /* ===========================
       Login form
       =========================== */
    const loginForm = document.getElementById("loginForm");
    loginForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const auth = getAuth();
      if(!auth.registered){
        alert('Bạn cần "Đăng kí" trước khi đăng nhập.');
        location.hash = "#signup";
        return;
      }
      setAuth({ ...auth, loggedIn:true });
      alert("Đăng nhập thành công!");
      loginForm.reset();
      renderAuthButton();
      location.hash = "#home";
    });

    document.getElementById("backHomeBtn2").addEventListener("click", () => location.hash = "#home");
    document.getElementById("goSignupBtn").addEventListener("click", () => location.hash = "#signup");

    /* ===========================
       Back-to-home corner buttons
       =========================== */
    document.querySelectorAll("[data-back-home]").forEach(btn=>{
      btn.addEventListener("click", ()=> location.hash = "#home");
    });

    /* ===========================
       Top menu: open in new tab
       =========================== */
function openTab(hash){
  const base = location.href.split("#")[0];
  window.open(base + hash, "_blank");
}

    document.querySelectorAll("[data-open-tab]").forEach(el=>{
      el.addEventListener("click", ()=>{
        const hash = el.getAttribute("data-open-tab") || "#home";
        openTab(hash);
      });
    });

    /* booking from HOME top button (requires auth) */
    const BOOKING_CTX_KEY = "tarot_booking_ctx_v1";
    function setBookingCtx(ctx){
      try{ localStorage.setItem(BOOKING_CTX_KEY, JSON.stringify(ctx)); }catch(_){}
    }
    function getBookingCtx(){
      try{
        const raw = localStorage.getItem(BOOKING_CTX_KEY);
        if(!raw) return { source: "home", packageName: "" };
        const obj = JSON.parse(raw);
        return { source: obj.source || "home", packageName: obj.packageName || "" };
      }catch(_){
        return { source: "home", packageName: "" };
      }
    }

    document.querySelectorAll("[data-open-booking]").forEach(el=>{
      el.addEventListener("click", ()=>{
        const auth = getAuth();
        if(!auth.registered){
          alert('Yêu cầu đăng kí tài khoản để dùng "Đặt lịch xem trực tiếp".');
          location.hash = "#home";
          renderAuthButton();
          return;
        }
        if(auth.registered && !auth.loggedIn){
          alert('Bạn cần đăng nhập. Hãy bấm "ĐĂNG NHẬP" để điền form đăng nhập.');
          location.hash = "#home";
          renderAuthButton();
          return;
        }
        setBookingCtx({ source: "home", packageName: "" });
        openTab("#booking");
      });
    });

    /* ===========================
       Booking from time packages (preselect)
       =========================== */
    window.openBookingWithPackage = function(packageName){
      const auth = getAuth();
      if(!auth.registered){
        alert('Yêu cầu đăng kí tài khoản để đặt lịch.');
        renderAuthButton();
        return;
      }
      if(auth.registered && !auth.loggedIn){
        alert('Bạn cần đăng nhập trước khi đặt lịch.');
        renderAuthButton();
        return;
      }
      setBookingCtx({ source: "timePackage", packageName: String(packageName || "") });
      const base = location.href.split("#")[0];
      window.open(base + "#booking", "_blank");
    };

    document.querySelectorAll("[data-book-time]").forEach(btn=>{
      btn.addEventListener("click", ()=>{
        const name = btn.getAttribute("data-book-time") || "";
        openBookingWithPackage(name);
      });
    });

    /* ===========================
       Booking form render by ctx
       =========================== */
    function renderBookingFormByCtx(){
      const form = document.getElementById("bookingForm");
      if(!form) return;

      const pkgField = document.getElementById("bookingPackageField");
      const pkgSelect = document.getElementById("bookingPackageSelect");
      const ctx = getBookingCtx();

      // reset
      if(pkgSelect) pkgSelect.value = "";
      if(pkgField) pkgField.style.display = "none";

      if(ctx.source === "home"){
        if(pkgField) pkgField.style.display = "flex";
      }else{
        // hide field, but still set default in select so we can read it
        if(pkgField) pkgField.style.display = "none";
        if(pkgSelect && ctx.packageName){
          const values = Array.from(pkgSelect.options).map(o=>o.value);
          if(values.includes(ctx.packageName)){
            pkgSelect.value = ctx.packageName;
          }else{
            const opt = Array.from(pkgSelect.options).find(o=>String(o.value).includes(ctx.packageName));
            if(opt) pkgSelect.value = opt.value;
          }
        }
      }

      // Prefill from profile
      const auth = getAuth();
      if(auth && auth.profile){
        const pf = auth.profile;
        const fn = form.querySelector('input[name="fullname"]');
        const em = form.querySelector('input[name="email"]');
        const ph = form.querySelector('input[name="phone"]');
        if(fn && !fn.value) fn.value = pf.fullname || "";
        if(em && !em.value) em.value = pf.email || "";
        if(ph && !ph.value) ph.value = pf.phone || "";
      }

      // reset submit state
      const submitBtn = document.getElementById("bookSubmitBtn");
      if(submitBtn){
        submitBtn.classList.remove("booked");
        submitBtn.textContent = "ĐẶT LỊCH";
      }
    }

    /* Booking submit */
    function normalize2(n){ n = String(n||"").trim(); return n.length===1 ? "0"+n : n; }

    const bookingForm = document.getElementById("bookingForm");
    if(bookingForm){
      bookingForm.addEventListener("submit", (e)=>{
        e.preventDefault();

        const ctx = getBookingCtx();
        const submitBtn = document.getElementById("bookSubmitBtn");
        const pkgSelect = document.getElementById("bookingPackageSelect");

        let chosenPkg = "";
        if(ctx.source === "home"){
          chosenPkg = (pkgSelect && pkgSelect.value) ? pkgSelect.value : "";
          if(!chosenPkg){
            alert("Bạn vui lòng chọn gói theo thời gian trước khi đặt lịch.");
            if(pkgSelect) pkgSelect.focus();
            return;
          }
        }else{
          chosenPkg = ctx.packageName || (pkgSelect ? pkgSelect.value : "");
        }

        // validate datetime
        const day = bookingForm.querySelector('input[name="day"]').value;
        const month = bookingForm.querySelector('input[name="month"]').value;
        const year = bookingForm.querySelector('input[name="year"]').value;
        const hour = bookingForm.querySelector('input[name="hour"]').value;
        const minute = bookingForm.querySelector('input[name="minute"]').value;

        const dd = parseInt(day,10), mm = parseInt(month,10), yy = parseInt(year,10);
        const hh = parseInt(hour,10), mi = parseInt(minute,10);
        if(!(dd>=1 && dd<=31 && mm>=1 && mm<=12 && yy>=2025 && yy<=2100 && hh>=0 && hh<=23 && mi>=0 && mi<=59)){
          alert("Thời gian đặt lịch chưa hợp lệ. Bạn kiểm tra lại DD/MM/YYYY và HH:Min nhé.");
          return;
        }

        if(submitBtn){
          submitBtn.classList.add("booked");
          submitBtn.textContent = "ĐẶT LỊCH THÀNH CÔNG";
        }

        alert(`Đặt lịch thành công!\nGói: ${chosenPkg}\nThời gian: ${normalize2(dd)}/${normalize2(mm)}/${yy} ${normalize2(hh)}:${normalize2(mi)}`);
      });
    }

    document.getElementById("backHomeBtnBooking").addEventListener("click", () => location.hash = "#home");

    /* ===========================
       Carousel (shared for both package pages)
       =========================== */
    function initCarousels(){
      document.querySelectorAll("[data-carousel]").forEach(wrap=>{
        const slides = Array.from(wrap.querySelectorAll(".pkgSlide"));
        const title = wrap.getAttribute("data-title") || "";
        const titleEl = wrap.querySelector(".pkgGlowTitle");
        if(titleEl) titleEl.textContent = title;

        let i = 0;
        setInterval(()=>{
          slides.forEach(s=>s.classList.remove("show"));
          i = (i+1) % slides.length;
          slides[i].classList.add("show");
        }, 4200);
      });
    }

    /* ===========================
       Hero Dust
       =========================== */
    const dust = document.getElementById("dust");
    const dctx = dust.getContext("2d", { alpha:true });
    let particles = [];

    function resizeDust(){
      const hero = document.querySelector(".hero");
      if(!hero) return;

      const r = hero.getBoundingClientRect();
      const dpr = window.devicePixelRatio || 1;

      dust.width  = Math.max(1, Math.floor(r.width  * dpr));
      dust.height = Math.max(1, Math.floor(r.height * dpr));
      dust.style.width  = r.width + "px";
      dust.style.height = r.height + "px";
      dctx.setTransform(dpr,0,0,dpr,0,0);

      particles = [];
      const count = Math.floor(Math.min(95, (r.width*r.height)/9800));
      for(let i=0;i<count;i++){
        particles.push({
          x: Math.random()*r.width,
          y: Math.random()*r.height,
          r: 0.7 + Math.random()*1.7,
          a: 0.10 + Math.random()*0.30,
          vx: (-0.2 + Math.random()*0.4) * 0.20,
          vy: (-0.2 + Math.random()*0.4) * 0.20,
          tw: 0.8 + Math.random()*1.4,
          ph: Math.random()*Math.PI*2
        });
      }
    }

    function drawDust(t){
      const hero = document.querySelector(".hero");
      if(hero){
        const r = hero.getBoundingClientRect();
        dctx.clearRect(0,0,r.width,r.height);

        for(const p of particles){
          p.x += p.vx; p.y += p.vy;
          if(p.x < -20) p.x = r.width+20;
          if(p.x > r.width+20) p.x = -20;
          if(p.y < -20) p.y = r.height+20;
          if(p.y > r.height+20) p.y = -20;

          const tw = (Math.sin(t/1000*p.tw + p.ph)+1)/2;
          const alpha = p.a*(0.55 + 0.7*tw);

          dctx.beginPath();
          dctx.arc(p.x, p.y, p.r*(0.7+0.6*tw), 0, Math.PI*2);
          dctx.fillStyle = `rgba(255,255,255,${alpha})`;
          dctx.fill();

          dctx.beginPath();
          dctx.arc(p.x+0.8, p.y-0.6, p.r*0.55, 0, Math.PI*2);
          dctx.fillStyle = `rgba(214,177,107,${alpha*0.55})`;
          dctx.fill();
        }
      }
      requestAnimationFrame(drawDust);
    }

    /* ===========================
       Meteor / Star sparkle background
       =========================== */
    const m = document.getElementById("meteorBg");
    const mctx = m.getContext("2d", { alpha:true });

    let meteors = [];
    let stars = [];
    let sparkles = [];

    function resizeMeteor(){
      const dpr = window.devicePixelRatio || 1;
      m.width  = Math.floor(innerWidth * dpr);
      m.height = Math.floor(innerHeight * dpr);
      m.style.width  = innerWidth + "px";
      m.style.height = innerHeight + "px";
      mctx.setTransform(dpr,0,0,dpr,0,0);

      stars = [];
      const sc = Math.floor(Math.min(250, (innerWidth*innerHeight)/7400));
      for(let i=0;i<sc;i++){
        stars.push({
          x: Math.random()*innerWidth,
          y: Math.random()*innerHeight,
          r: 0.45 + Math.random()*1.45,
          a: 0.12 + Math.random()*0.26,
          tw: 0.7 + Math.random()*2.0,
          ph: Math.random()*Math.PI*2,
          goldBias: Math.random() < 0.33
        });
      }

      meteors = [];
      const mc = Math.max(12, Math.floor(innerWidth/170));
      for(let i=0;i<mc;i++){
        meteors.push(spawnMeteor(true));
      }

      sparkles = [];
    }

    function spawnMeteor(randomizeY=false){
      const startX = Math.random()*innerWidth*1.25 - innerWidth*0.12;
      const startY = randomizeY ? Math.random()*innerHeight*0.85 : -50;
      const len = 160 + Math.random()*280;
      const speed = 1.10 + Math.random()*1.20;
      const ang = (Math.PI * (120/180)) + (Math.random()*0.28 - 0.14);
      return {
        x: startX,
        y: startY,
        vx: Math.cos(ang)*speed,
        vy: Math.sin(ang)*speed,
        len,
        life: 0,
        maxLife: 220 + Math.random()*240,
        a: 0.15 + Math.random()*0.23
      };
    }

    function spawnSparkle(x,y){
      return {
        x,y,
        r: 0.9 + Math.random()*2.0,
        a: 0.55 + Math.random()*0.35,
        life: 0,
        maxLife: 18 + Math.random()*22,
        ph: Math.random()*Math.PI*2,
        gold: Math.random() < 0.45
      };
    }

    function drawMeteorBG(t){
      mctx.clearRect(0,0,innerWidth,innerHeight);

      for(const s of stars){
        const tw = (Math.sin(t/1000*s.tw + s.ph)+1)/2;
        const a = s.a*(0.55 + 0.85*tw);
        const rr = s.r*(0.72+0.62*tw);

        mctx.beginPath();
        mctx.arc(s.x, s.y, rr, 0, Math.PI*2);
        mctx.fillStyle = s.goldBias
          ? `rgba(214,177,107,${a*0.65})`
          : `rgba(255,255,255,${a})`;
        mctx.fill();

        if(tw > 0.92 && Math.random() < 0.008){
          sparkles.push(spawnSparkle(s.x, s.y));
        }
      }

      for(let i=0;i<meteors.length;i++){
        const me = meteors[i];
        me.x += me.vx;
        me.y += me.vy;
        me.life += 1;

        const tailX = me.x - me.vx*me.len;
        const tailY = me.y - me.vy*me.len;

        const grd = mctx.createLinearGradient(me.x, me.y, tailX, tailY);
        grd.addColorStop(0, `rgba(255,255,255,${me.a})`);
        grd.addColorStop(0.33, `rgba(214,177,107,${me.a*0.62})`);
        grd.addColorStop(1, `rgba(255,255,255,0)`);

        mctx.strokeStyle = grd;
        mctx.lineWidth = 2.6;
        mctx.beginPath();
        mctx.moveTo(me.x, me.y);
        mctx.lineTo(tailX, tailY);
        mctx.stroke();

        mctx.beginPath();
        mctx.arc(me.x, me.y, 2.5, 0, Math.PI*2);
        mctx.fillStyle = `rgba(255,255,255,${me.a*1.15})`;
        mctx.fill();

        if(Math.random() < 0.10){
          sparkles.push(spawnSparkle(me.x, me.y));
        }

        if(me.life > me.maxLife || me.x < -520 || me.x > innerWidth+520 || me.y > innerHeight+520){
          meteors[i] = spawnMeteor(true);
        }
      }

      for(let i=sparkles.length-1;i>=0;i--){
        const sp = sparkles[i];
        sp.life += 1;
        const k = sp.life / sp.maxLife;
        const alpha = sp.a * (1 - k);
        const pulse = 0.75 + 0.35*Math.sin((t/1000)*8 + sp.ph);

        mctx.strokeStyle = sp.gold
          ? `rgba(214,177,107,${alpha*0.70})`
          : `rgba(255,255,255,${alpha})`;
        mctx.lineWidth = 1;

        const r = sp.r * pulse;
        mctx.beginPath();
        mctx.moveTo(sp.x - r, sp.y);
        mctx.lineTo(sp.x + r, sp.y);
        mctx.moveTo(sp.x, sp.y - r);
        mctx.lineTo(sp.x, sp.y + r);
        mctx.stroke();

        if(sp.life >= sp.maxLife){
          sparkles.splice(i,1);
        }
      }

      requestAnimationFrame(drawMeteorBG);
    }

    /* ===========================
       Boot
       =========================== */
    function boot(){
      showRoute();
      renderAuthButton();
      initCarousels();
      resizeMeteor();
      resizeDust();
      requestAnimationFrame(drawMeteorBG);
      requestAnimationFrame(drawDust);
    }

    window.addEventListener("resize", () => {
      resizeMeteor();
      resizeDust();
    });
/* ===========================
   READING: Deck -> Shuffle -> Spread -> Pick 3
   =========================== */
(function initReading(){
  const readingSection = document.getElementById("reading");
  const deckStack = document.getElementById("deckStack");
  const spreadGrid = document.getElementById("spreadGrid");
  const loader = document.getElementById("readingLoader");
  const msg = document.getElementById("readingMessage");
  const hint = document.getElementById("readingHint");

  if(!readingSection || !deckStack || !spreadGrid || !loader || !msg || !hint) return;

  // images
  const BACK = "https://i.pinimg.com/1200x/d9/15/55/d9155549a05260f7d3f9fce9555e5f85.jpg";
  const FACES = [
    "https://i.pinimg.com/736x/46/69/1e/46691e803507a90242ebe6dc0e3cde14.jpg",
    "https://i.pinimg.com/1200x/48/42/f7/4842f778aa82c4fad7cd56929368ca07.jpg",
    "https://i.pinimg.com/736x/06/d8/2f/06d82f65b97f504e45d476896bfef435.jpg"
  ];

  // texts
  const TEXT = {
    love: `Ba lá bài này nói rằng tình cảm của bạn đang bước vào một giai đoạn bừng sáng và mở ra theo cách rất tự nhiên. Glow cho thấy cảm xúc đang dần rõ ràng hơn — có thể bạn hoặc đối phương bắt đầu nhận ra những rung động thật sự mà trước đây còn mơ hồ. Năng lượng này mang tính soi sáng, giúp bạn hiểu điều mình muốn trong chuyện yêu đương. Khi Fly xuất hiện, nó nhắc rằng tình cảm chỉ có thể phát triển khi cả hai được tự do là chính mình. Đây không phải là lúc kiểm soát hay ép buộc mọi thứ đi theo ý muốn, mà là lúc học cách tin tưởng dòng chảy. Và rồi Flower mang thông điệp của sự nở rộ — nếu bạn cho mối quan hệ đủ không gian, nó có thể phát triển thành điều đẹp đẽ và bền vững. Tổng thể trải bài cho thấy tình yêu đang tiến triển theo hướng tích cực, nhưng chìa khóa nằm ở sự chân thành và nhẹ nhàng — để cảm xúc lớn lên một cách tự nhiên, không vội vàng.`,
    work: `Trong lĩnh vực công việc, bộ ba lá bài này phản ánh một giai đoạn thức tỉnh và chuyển động mạnh mẽ. Glow tượng trưng cho khoảnh khắc bạn bắt đầu nhìn thấy tiềm năng hoặc con đường mới — một sự sáng rõ trong suy nghĩ hoặc mục tiêu nghề nghiệp. Đây là lúc bạn nhận ra mình có thể làm được nhiều hơn những gì từng nghĩ. Fly mang năng lượng hành động và mở rộng — nó khuyến khích bạn bước ra khỏi vùng an toàn, thử nghiệm hướng đi mới hoặc thay đổi cách làm việc. Có thể ban đầu bạn thấy chưa chắc chắn, nhưng sự chuyển động chính là điều cần thiết để tạo đà phát triển. Khi Flower xuất hiện, nó báo hiệu thành quả — những nỗ lực hiện tại sẽ dần kết tinh thành kết quả rõ ràng nếu bạn kiên trì. Trải bài cho thấy công việc không chỉ đang tiến triển, mà còn có tiềm năng nở rộ — miễn là bạn dám tin vào khả năng của mình và tiếp tục tiến lên.`,
    relation: `Về các mối quan hệ xung quanh, trải bài này nói lên một chu kỳ mở rộng và kết nối tích cực. Glow cho thấy năng lượng cá nhân của bạn đang tỏa sáng — bạn dễ tạo thiện cảm và thu hút những người cùng tần số. Đây là giai đoạn bạn hiểu rõ hơn giá trị của bản thân, từ đó giao tiếp một cách tự tin và chân thành. Fly khuyến khích bạn mở rộng vòng tròn xã hội, chủ động kết nối hoặc bước vào những môi trường mới. Những cuộc gặp gỡ lúc này mang tính phát triển — mỗi kết nối đều dạy bạn điều gì đó về bản thân. Khi Flower xuất hiện, nó báo hiệu rằng các mối quan hệ lành mạnh sẽ dần nở rộ — tình bạn, cộng tác hay liên kết mới có thể trở thành điều quan trọng lâu dài. Tổng thể trải bài cho thấy bạn đang bước vào thời kỳ thu hút và nuôi dưỡng những kết nối tích cực, miễn là bạn cho phép mình cởi mở và hiện diện một cách chân thật.`
  };

  // topic selection
  let topic = "love";
  document.querySelectorAll(".readingOpt").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      document.querySelectorAll(".readingOpt").forEach(b=>b.classList.remove("active"));
      btn.classList.add("active");
      topic = btn.getAttribute("data-topic") || "love";
      // reset message if user changes topic before reveal
      if(!msg.hidden){
        msg.hidden = true;
      }
    });
  });

  // state
  let hasSpread = false;
  let isShuffling = false;
  let picked = 0;
  let facePool = []; // shuffled 3 faces assigned on first pick (no duplicates)
  let cardLocked = new Set();

  function resetReading(){
    hasSpread = false;
    isShuffling = false;
    picked = 0;
    facePool = [];
    cardLocked = new Set();
    deckStack.hidden = false;
    deckStack.classList.remove("shuffling");
    spreadGrid.classList.remove("show");
    spreadGrid.setAttribute("aria-hidden","true");
    spreadGrid.innerHTML = "";
    loader.hidden = true;
    msg.hidden = true;
    hint.textContent = "Nhấn vào chồng bài để xáo và dàn bài.";
  }

  function buildSpread(){
    spreadGrid.innerHTML = "";
    for(let i=0;i<20;i++){
      const card = document.createElement("button");
      card.className = "rCard";
      card.type = "button";
      card.setAttribute("data-idx", String(i));

      const inner = document.createElement("div");
      inner.className = "rInner";

      const back = document.createElement("div");
      back.className = "rFace rBack";

      const front = document.createElement("div");
      front.className = "rFace rFront";
      front.style.backgroundImage = `url("${BACK}")`; // placeholder; set when flip

      inner.appendChild(back);
      inner.appendChild(front);
      card.appendChild(inner);

      card.addEventListener("click", ()=> onPick(card, front));

      spreadGrid.appendChild(card);
    }
  }

  function shuffleArray(arr){
    for(let i=arr.length-1;i>0;i--){
      const j = Math.floor(Math.random()*(i+1));
      [arr[i],arr[j]] = [arr[j],arr[i]];
    }
    return arr;
  }

  function onPick(cardEl, frontEl){
    if(!hasSpread || isShuffling) return;
    if(picked >= 3) return;

    const idx = cardEl.getAttribute("data-idx");
    if(cardLocked.has(idx)) return;

    // first pick: create unique 3 faces and randomize order
    if(facePool.length === 0){
      facePool = shuffleArray([...FACES]);
    }

    const face = facePool[picked]; // 0..2, no duplicates
    frontEl.style.backgroundImage = `url("${face}")`;

    cardLocked.add(idx);
    cardEl.classList.add("lock", "pickUp");
    picked += 1;

    hint.textContent = `Bạn đã chọn ${picked}/3 lá.`;

    if(picked === 3){
      hint.textContent = "Đang giải bài...";
      showLoaderThenMessage();
    }
  }

  function showLoaderThenMessage(){
    isShuffling = true;
    loader.hidden = false;
    msg.hidden = true;

    // 5s loading
    setTimeout(()=>{
      loader.hidden = true;
      msg.textContent = (TEXT[topic] || TEXT.love);
      msg.hidden = false;
      hint.textContent = "Hoàn tất. Bạn có thể đọc thông điệp bên dưới.";
      isShuffling = false;
    }, 5000);
  }

  // click stack => shuffle 10s => spread
  deckStack.addEventListener("click", ()=>{
    if(isShuffling || hasSpread) return;

    isShuffling = true;
    deckStack.classList.add("shuffling");
    hint.textContent = "Đang xáo bài...";

    setTimeout(()=>{
      // done shuffle -> hide stack -> show spread
      deckStack.classList.remove("shuffling");
      deckStack.hidden = true;

      buildSpread();
      spreadGrid.classList.add("show");
      spreadGrid.setAttribute("aria-hidden","false");

      hasSpread = true;
      isShuffling = false;
      hint.textContent = "Hãy chọn 3 lá bài bất kỳ.";
    }, 10000);
  });

  // reset when open reading route
  window.addEventListener("hashchange", ()=>{
    const hash = (location.hash || "#home").replace("#","");
    if(hash === "reading"){
      resetReading();
    }
  });

  // initial if user loads #reading directly
  if((location.hash || "#home").replace("#","") === "reading"){
    resetReading();
  }
})();

    boot();
  </script>
</body>
</html>

