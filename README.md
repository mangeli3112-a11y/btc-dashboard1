// index.html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ابر نخبه مافوق‌داشبورد زنده | قفل سیگنال ۵/۱۵/۳۰ دقیقه · BTC/USD</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<style>
  :root{
    --bg:#060a14; --bg2:#0a1220; --card:#0e1828; --line:#1c2a44;
    --txt:#eef4ff; --muted:#8ba0c4; --gold:#ffd453; --blue:#5cc0ff;
    --green:#2af0a0; --red:#ff4d6a; --violet:#b07dff;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    font-family:system-ui,-apple-system,"Segoe UI",Tahoma,sans-serif;
    background:radial-gradient(1200px 600px at 80% -10%,#10203a 0%,var(--bg) 60%) no-repeat,var(--bg);
    color:var(--txt);min-height:100vh;line-height:1.5;
  }
  .nebula{position:fixed;inset:0;pointer-events:none;z-index:0;
    background:
      radial-gradient(600px 300px at 15% 10%,rgba(92,192,255,.10),transparent 60%),
      radial-gradient(600px 300px at 85% 80%,rgba(176,125,255,.10),transparent 60%);
  }
  .topbar,.layout,.foot{position:relative;z-index:1;}
  .topbar{
    display:flex;flex-wrap:wrap;gap:12px;align-items:center;justify-content:space-between;
    padding:14px 18px;border-bottom:1px solid var(--line);
    background:linear-gradient(180deg,rgba(14,24,40,.9),rgba(6,10,20,.6));
    position:sticky;top:0;z-index:5;backdrop-filter:blur(8px);
  }
  .brand{display:flex;gap:12px;align-items:center;min-width:0;}
  .logo{width:44px;height:44px;flex:0 0 auto;}
  .brand-text h1{font-size:1.05rem;margin:0;letter-spacing:.2px;}
  .brand-text .sub{margin:2px 0 0;font-size:.72rem;color:var(--muted);}
  .status-group{display:flex;gap:8px;align-items:center;flex-wrap:wrap;}
  .badge{
    display:inline-flex;align-items:center;gap:6px;padding:6px 11px;border-radius:999px;
    font-size:.74rem;border:1px solid var(--line);background:var(--card);color:var(--muted);
    min-height:32px;
  }
  .badge.live{border-color:rgba(42,240,160,.5);color:var(--green);}
  .badge.dead{border-color:rgba(255,77,106,.5);color:var(--red);}
  .live-pill{display:inline-flex;align-items:center;gap:6px;}
  .live-dot{width:8px;height:8px;border-radius:50%;background:var(--green);
    box-shadow:0 0 0 0 rgba(42,240,160,.7);animation:pulse 1.6s infinite;}
  @keyframes pulse{0%{box-shadow:0 0 0 0 rgba(42,240,160,.6);}70%{box-shadow:0 0 0 8px rgba(42,240,160,0);}100%{box-shadow:0 0 0 0 rgba(42,240,160,0);}}
  .clock{font-variant-numeric:tabular-nums;font-size:.85rem;color:var(--gold);min-width:70px;text-align:center;}

  .layout{
    display:grid;grid-template-columns:minmax(0,1.7fr) minmax(280px,1fr);
    gap:16px;padding:18px;max-width:1440px;margin:0 auto;
  }
  section{display:flex;flex-direction:column;gap:16px;min-width:0;}
  aside{display:flex;flex-direction:column;gap:16px;min-width:0;}

  .card{
    background:linear-gradient(180deg,rgba(14,24,40,.95),rgba(10,18,32,.95));
    border:1px solid var(--line);border-radius:16px;padding:16px;min-width:0;
    box-shadow:0 8px 30px rgba(0,0,0,.25);
  }
  .label{font-size:.72rem;color:var(--muted);letter-spacing:.4px;text-transform:uppercase;}
  .sub{font-size:.74rem;color:var(--muted);}
  b{color:var(--txt);}
  .up{color:var(--green);} .down{color:var(--red);}

  .price-head{display:flex;justify-content:space-between;gap:16px;align-items:center;flex-wrap:wrap;}
  .price{font-size:2.4rem;font-weight:800;font-variant-numeric:tabular-nums;letter-spacing:.5px;margin-top:2px;transition:color .2s;}
  .change{font-size:.9rem;margin-top:2px;font-variant-numeric:tabular-nums;}
  .spark-wrap{width:220px;height:80px;max-width:45vw;}

  .metrics{display:grid;grid-template-columns:repeat(auto-fit,minmax(120px,1fr));gap:10px;margin-top:14px;}
  .metric{display:flex;justify-content:space-between;gap:8px;padding:9px 11px;border-radius:10px;
    background:rgba(8,14,26,.7);border:1px solid var(--line);font-size:.82rem;}
  .metric span{color:var(--muted);} .metric b{font-variant-numeric:tabular-nums;}

  .signal-head{display:flex;justify-content:space-between;gap:12px;align-items:center;flex-wrap:wrap;margin-bottom:12px;}
  .confidence{font-size:.78rem;color:var(--gold);background:rgba(255,212,83,.1);
    border:1px solid rgba(255,212,83,.3);padding:5px 12px;border-radius:999px;}
  .signal-action{font-size:1.7rem;font-weight:800;letter-spacing:.5px;padding:6px 0;}
  .signal-action.buy{color:var(--green);} .signal-action.sell{color:var(--red);}
  .signal-action.hold{color:var(--muted);}
  .signal-horizon{font-size:.78rem;color:var(--muted);margin-bottom:12px;}
  .signal-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;}
  .sg{background:rgba(8,14,26,.7);border:1px solid var(--line);border-radius:10px;padding:8px 10px;
    display:flex;flex-direction:column;gap:3px;}
  .sg span{font-size:.68rem;color:var(--muted);} .sg b{font-size:.92rem;font-variant-numeric:tabular-nums;}
  .reason{font-size:.8rem;color:var(--muted);margin-top:12px;line-height:1.7;}
  .signal-live{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:12px;}

  .chart-head{display:flex;justify-content:space-between;gap:12px;align-items:center;flex-wrap:wrap;margin-bottom:10px;}
  .chart-wrap{position:relative;height:280px;} .chart-wrap.small{height:240px;}
  .tf-group{display:flex;gap:6px;flex-wrap:wrap;}
  .tf-btn{
    font:inherit;font-size:.76rem;padding:7px 12px;min-height:36px;border-radius:999px;cursor:pointer;
    background:var(--card);border:1px solid var(--line);color:var(--muted);transition:.15s;
  }
  .tf-btn:hover{border-color:var(--blue);color:var(--txt);}
  .tf-btn.active{background:rgba(92,192,255,.15);border-color:var(--blue);color:var(--blue);}
  .tf-btn:focus-visible,.focus-btn:focus-visible{outline:2px solid var(--gold);outline-offset:2px;}

  .fc-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px;}
  .fc{background:rgba(8,14,26,.7);border:1px solid var(--line);border-radius:12px;padding:12px;transition:.2s;}
  .fc.focused{border-color:var(--gold);box-shadow:0 0 0 1px rgba(255,212,83,.35);}
  .fc.done{opacity:.85;}
  .fc-head{display:flex;justify-content:space-between;gap:8px;font-size:.72rem;color:var(--muted);flex-wrap:wrap;}
  .fc-sealed{color:var(--gold);} .fc-sealed.win{color:var(--green);} .fc-sealed.loss{color:var(--red);}
  .fc-side{font-size:1.3rem;font-weight:800;margin:6px 0 2px;}
  .fc-side.buy{color:var(--green);} .fc-side.sell{color:var(--red);}
  .fc-sub{font-size:.72rem;color:var(--muted);margin-bottom:8px;}
  .fc-rows{display:flex;flex-direction:column;gap:4px;font-size:.76rem;}
  .fc-row{display:flex;justify-content:space-between;color:var(--muted);}
  .fc-row b{font-variant-numeric:tabular-nums;color:var(--txt);}
  .fc-bar{height:6px;background:rgba(255,255,255,.06);border-radius:99px;overflow:hidden;margin:10px 0;}
  .fc-bar i{display:block;height:100%;border-radius:99px;transition:width .4s;}
  .fc-bar.buy i{background:linear-gradient(90deg,var(--blue),var(--green));}
  .fc-bar.sell i{background:linear-gradient(90deg,var(--blue),var(--red));}
  .fc-foot{display:flex;justify-content:space-between;align-items:center;gap:8px;font-size:.72rem;color:var(--muted);}
  .focus-btn{font:inherit;font-size:.72rem;padding:6px 10px;min-height:32px;border-radius:8px;cursor:pointer;
    background:var(--card);border:1px solid var(--line);color:var(--blue);}
  .focus-btn:hover{border-color:var(--blue);}
  .focus-btn:disabled{opacity:.45;cursor:default;color:var(--gold);border-color:rgba(255,212,83,.4);}
  .note{font-size:.74rem;color:var(--muted);margin-top:12px;line-height:1.8;}

  .ai-head{display:flex;gap:12px;align-items:center;margin-bottom:10px;}
  .ai-icon{width:40px;height:40px;flex:0 0 auto;}
  .ai-head h2{font-size:.98rem;margin:0;}
  .ai-text{font-size:.82rem;color:var(--muted);line-height:1.8;margin-bottom:12px;}
  .ai-text b{color:var(--gold);}
  .layers{display:flex;flex-direction:column;gap:8px;}
  .layer{display:flex;align-items:center;gap:10px;font-size:.74rem;color:var(--muted);}
  .layer span{width:82px;flex:0 0 auto;}
  .bar{flex:1;height:8px;background:rgba(255,255,255,.06);border-radius:99px;overflow:hidden;}
  .bar i{display:block;height:100%;width:50%;border-radius:99px;
    background:linear-gradient(90deg,var(--blue),var(--gold));transition:width .4s;}

  .risk-row{display:flex;justify-content:space-between;gap:8px;padding:7px 0;border-bottom:1px dashed rgba(28,42,68,.8);font-size:.82rem;}
  .risk-row:last-child{border-bottom:none;}
  .risk-row span{color:var(--muted);}

  .ledger,.alerts{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:7px;max-height:280px;overflow:auto;}
  .ledger li,.alerts li{display:flex;justify-content:space-between;gap:8px;font-size:.76rem;
    padding:8px 10px;border-radius:8px;background:rgba(8,14,26,.7);border:1px solid var(--line);color:var(--muted);}
  .ledger li.win{border-color:rgba(42,240,160,.35);} .ledger li.win b{color:var(--green);}
  .ledger li.loss{border-color:rgba(255,77,106,.35);} .ledger li.loss b{color:var(--red);}
  .ledger li.open{border-color:rgba(92,192,255,.35);}
  .alerts li.bull{border-color:rgba(42,240,160,.35);color:#bfe9d6;}
  .alerts li.bear{border-color:rgba(255,77,106,.35);color:#f5c6ce;}

  .media-card{display:grid;gap:10px;} .media-card img{width:100%;border-radius:10px;display:block;}

  .foot{text-align:center;font-size:.72rem;color:var(--muted);padding:16px;border-top:1px solid var(--line);}

  @media (max-width:980px){
    .layout{grid-template-columns:1fr;}
    .spark-wrap{width:100%;max-width:none;height:70px;}
    .signal-grid{grid-template-columns:repeat(2,1fr);}
    .signal-live{grid-template-columns:1fr;}
  }
  @media (max-width:600px){
    .layout{padding:12px;}
    .price{font-size:1.9rem;}
    .chart-wrap{height:220px;}
    .chart-wrap.small{height:200px;}
    .price-head{gap:10px;}
  }
</style>
</head>
<body>
<div class="nebula"></div>

<header class="topbar">
  <div class="brand">
    <img class="logo" src="data:image/svg+xml;utf8,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Ccircle cx='32' cy='32' r='29' fill='%230a1322' stroke='%23ffd453' stroke-width='3'/%3E%3Cpath d='M14 38 L24 28 L32 34 L42 20 L50 26' fill='none' stroke='%235cc0ff' stroke-width='3.5' stroke-linecap='round' stroke-linejoin='round'/%3E%3Ccircle cx='42' cy='20' r='4' fill='%232af0a0'/%3E%3C/svg%3E" alt="لوگو" onerror="this.style.display='none'">
    <div class="brand-text">
      <h1>ابر نخبه مافوق‌داشبورد زنده</h1>
      <p class="sub">تحلیلگر زندهٔ سطوح اول جهان · قفل سیگنال ۵ / ۱۵ / ۳۰ دقیقه · BTC/USD</p>
    </div>
  </div>
  <div class="status-group">
    <span id="liveBadge" class="badge live"><span class="live-pill"><span class="live-dot"></span><span class="live-text">زنده</span></span></span>
    <span id="srcBadge" class="badge">منبع: -</span>
    <span id="genBadge" class="badge">نسل ∞</span>
    <span id="ticksBadge" class="badge">تیک ۰</span>
    <span id="clock" class="clock">--:--:--</span>
  </div>
</header>

<main class="layout">
  <section>
    <div class="card" id="priceCard">
      <div class="price-head">
        <div>
          <span class="label">بیت‌کوین جهانی BTC/USD - قیمت واقعی و زنده</span>
          <div id="price" class="price">۰.۰۰</div>
          <div id="change" class="change">-</div>
          <div class="sub" id="priceSource">در حال اتصال به منبع قیمت زنده…</div>
        </div>
        <div class="spark-wrap"><canvas id="spark"></canvas></div>
      </div>
      <div class="metrics">
        <div class="metric"><span>اسپرد</span><b id="spread">-</b></div>
        <div class="metric"><span>نوسان ۲۰ کندل</span><b id="vol">-</b></div>
        <div class="metric"><span>RSI</span><b id="rsi">-</b></div>
        <div class="metric"><span>روند</span><b id="trend">-</b></div>
      </div>

      <!-- پنج قیمت اصلاح ۵ - مرجع واقعی و زنده -->
      <div class="signal-head" style="margin-top:16px;">
        <span class="label">پنج قیمت اصلاح ۵ (مرجع زنده و واقعی)</span>
        <span class="sub" id="anchorText">-</span>
      </div>
      <div class="signal-grid" id="anchorGrid" style="grid-template-columns:repeat(5,1fr);"></div>
      <div class="note">
        این پنج عدد، قیمت‌های <b>واقعی و زندهٔ</b> مرجع بیت‌کوین هستند که مبنای «اصلاح ۵» در تمام محاسبات قرار می‌گیرند.
        هر مقدار در هر تیک با منبع زنده هم‌گام می‌شود.
      </div>
    </div>

    <!-- پیش‌بینی سه تایم‌فریم، قفل‌شده تا پایان افق -->
    <div class="card">
      <div class="signal-head">
        <span class="label">پیش‌بینی قفل‌شدهٔ سه تایم‌فریم (ضد تناقض)</span>
        <span class="sub" id="consensusText">-</span>
      </div>
      <div class="fc-grid" id="fcGrid"></div>
      <div class="note">
        هر سیگنال لحظهٔ صدور <b>قفل</b> می‌شود و تا پایان افق خود (۵، ۱۵ یا ۳۰ دقیقه) پیام و اعدادش تغییر نمی‌کند.
        ارزیابی <b>فقط</b> در همان افق و بر اساس قیمت لحظهٔ پایان انجام می‌شود؛ سپس سیگنال جدید صادر می‌گردد.
        این کار تناقض پیام‌ها را صفر می‌کند.
      </div>
    </div>

    <div class="card signal-card">
      <div class="signal-head">
        <span class="label">سیگنال نخبهٔ مافوق‌هوش (تایم‌فریم فعال)</span>
        <span id="confidence" class="confidence">اطمینان -</span>
      </div>
      <div id="signalAction" class="signal-action hold">در حال تحلیل…</div>
      <div id="signalHorizon" class="signal-horizon">-</div>
      <div class="signal-grid">
        <div class="sg"><span>ورود</span><b id="sEntry">-</b></div>
        <div class="sg"><span>حد ضرر</span><b id="sSL">-</b></div>
        <div class="sg"><span>هدف ۱</span><b id="sTP1">-</b></div>
        <div class="sg"><span>هدف ۲</span><b id="sTP2">-</b></div>
      </div>
      <div id="signalReason" class="reason">-</div>
      <div class="signal-live">
        <div class="metric"><span>امتیاز مرکب</span><b id="scoreVal">-</b></div>
        <div class="metric"><span>موفق / کل</span><b id="winRate">-</b></div>
        <div class="metric"><span>سود خالص (نقطه)</span><b id="netPips">-</b></div>
      </div>
    </div>

    <div class="card">
      <div class="chart-head">
        <span class="label">نمودار زندهٔ قیمت + کانال پیش‌بینی</span>
        <div class="tf-group" id="tfGroup" role="group" aria-label="انتخاب تایم‌فریم">
          <button class="tf-btn" data-tf="1" type="button">۱ث</button>
          <button class="tf-btn" data-tf="5" type="button">۵ث</button>
          <button class="tf-btn active" data-tf="5m" type="button">۵ دقیقه</button>
          <button class="tf-btn" data-tf="15m" type="button">۱۵ دقیقه</button>
          <button class="tf-btn" data-tf="30m" type="button">۳۰ دقیقه</button>
        </div>
      </div>
      <div class="chart-wrap"><canvas id="mainChart"></canvas></div>
    </div>

    <div class="card">
      <div class="chart-head">
        <span class="label">ماتریس همسویی لایه‌ها</span>
        <span class="sub" id="alignText">-</span>
      </div>
      <div class="chart-wrap small"><canvas id="radarChart"></canvas></div>
    </div>
  </section>

  <aside>
    <div class="card">
      <div class="ai-head">
        <img class="ai-icon" src="data:image/svg+xml;utf8,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Ccircle cx='32' cy='32' r='29' fill='%230a1322' stroke='%23b07dff' stroke-width='3'/%3E%3Ccircle cx='32' cy='22' r='5' fill='%235cc0ff'/%3E%3Ccircle cx='19' cy='42' r='5' fill='%23ffd453'/%3E%3Ccircle cx='45' cy='42' r='5' fill='%232af0a0'/%3E%3Cpath d='M32 27 L22 38 M32 27 L42 38 M24 42 L40 42' stroke='%238ba0c4' stroke-width='2.2'/%3E%3C/svg%3E" alt="" onerror="this.style.display='none'">
        <div>
          <h2>ابر نخبهٔ تحلیلگر</h2>
          <p class="sub">خودآگاهی زنده · چندلایه · افق‌محور</p>
        </div>
      </div>
      <div id="aiText" class="ai-text">در حال راه‌اندازی موتور تحلیل…</div>
      <div class="layers">
        <div class="layer"><span>مومنتوم</span><div class="bar"><i id="bMom"></i></div></div>
        <div class="layer"><span>ساختار</span><div class="bar"><i id="bStr"></i></div></div>
        <div class="layer"><span>احساسات</span><div class="bar"><i id="bSent"></i></div></div>
        <div class="layer"><span>شکست نوسان</span><div class="bar"><i id="bBreak"></i></div></div>
        <div class="layer"><span>همسازی</span><div class="bar"><i id="bAlign"></i></div></div>
        <div class="layer"><span>آنتروپی</span><div class="bar"><i id="bEnt"></i></div></div>
      </div>
    </div>

    <div class="card">
      <span class="label">مدیریت ریسک اسکالپ</span>
      <div class="risk-row"><span>حجم پیشنهادی</span><b id="rLot">-</b></div>
      <div class="risk-row"><span>نسبت R:R</span><b id="rRR">-</b></div>
      <div class="risk-row"><span>ریسک هر معامله</span><b id="rRisk">-</b></div>
      <div class="risk-row"><span>حد ضرر (ATR)</span><b id="rAtr">-</b></div>
      <div class="risk-row"><span>ضریب اطمینان</span><b id="rConf">-</b></div>
    </div>

    <div class="card">
      <span class="label">کارنامهٔ پیش‌بینی‌ها</span>
      <ul id="ledger" class="ledger"></ul>
    </div>

    <div class="card">
      <span class="label">هشدارهای هوشمند زنده</span>
      <ul id="alerts" class="alerts"></ul>
    </div>

    <div class="card media-card">
      <img src="data:image/svg+xml;utf8,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 600 200'%3E%3Crect width='600' height='200' fill='%230a1220'/%3E%3Crect x='20' y='20' width='560' height='160' rx='14' fill='%230e1828' stroke='%231c2a44'/%3E%3Crect x='40' y='40' width='150' height='60' rx='10' fill='%23142239' stroke='%231c2a44'/%3E%3Crect x='205' y='40' width='150' height='60' rx='10' fill='%23142239' stroke='%231c2a44'/%3E%3Crect x='370' y='40' width='190' height='60' rx='10' fill='%23142239' stroke='%231c2a44'/%3E%3Cpath d='M40 165 L110 140 L180 150 L250 115 L320 130 L390 100 L460 110 L540 70' fill='none' stroke='%23ffd453' stroke-width='4' stroke-linecap='round'/%3E%3Ctext x='300' y='165' fill='%238ba0c4' font-family='sans-serif' font-size='13' text-anchor='middle'%3E%D9%86%D9%85%D8%A7%DB%8C%20%D8%AF%D8%A7%D8%B4%D8%A8%D9%88%D8%B1%D8%AF%20%D8%AF%D8%A7%D8%AF%D9%87%E2%80%8C%D9%87%D8%A7%DB%8C%20%D8%B2%D9%86%D8%AF%D9%87%3C/text%3E%3C/svg%3E" alt="نمای داشبورد داده‌های زنده" onerror="this.style.display='none'">
      <img src="data:image/svg+xml;utf8,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 600 200'%3E%3Crect width='600' height='200' fill='%230a1220'/%3E%3Crect x='20' y='20' width='560' height='160' rx='14' fill='%230e1828' stroke='%231c2a44'/%3E%3Cpolygon points='300,50 415,105 300,160 185,105' fill='rgba(255,212,83,0.18)' stroke='%23ffd453' stroke-width='3'/%3E%3Ccircle cx='300' cy='50' r='6' fill='%235cc0ff'/%3E%3Ccircle cx='415' cy='105' r='6' fill='%235cc0ff'/%3E%3Ccircle cx='300' cy='160' r='6' fill='%232af0a0'/%3E%3Ccircle cx='185' cy='105' r='6' fill='%23ff4d6a'/%3E%3Cpath d='M185 105 L300 50 L415 105 L300 160 Z' fill='none' stroke='%231c2a44' stroke-width='2'/%3E%3Ctext x='300' y='185' fill='%238ba0c4' font-family='sans-serif' font-size='13' text-anchor='middle'%3E%D9%86%D9%85%D8%A7%DB%8C%20%D8%AA%D8%AD%D9%84%DB%8C%D9%84%20%DA%86%D9%86%D8%AF%D9%84%D8%A7%DB%8C%D9%87%3C/text%3E%3C/svg%3E" alt="نمای تحلیل چندلایه" onerror="this.style.display='none'">
    </div>
  </aside>
</main>

<footer class="foot">
  ابزار تحلیلی شبیه‌سازی‌شده · بدون سفارش واقعی · سیگنال‌ها افق‌محور و قفل‌شده‌اند و بازار واقعی سود مطلق را تضمین نمی‌کند
</footer>

<script src="js/app.js"></script>
</body>
</html>


// css/style.css
/* ===== پایه و متغیرها ===== */
:root{
  --bg:#060b16;
  --bg2:#0a1220;
  --card:#0e1828;
  --card2:#142239;
  --line:#1c2a44;
  --txt:#eef4ff;
  --muted:#8ba0c4;
  --gold:#ffd453;
  --blue:#5cc0ff;
  --green:#2af0a0;
  --red:#ff4d6a;
  --violet:#b07dff;
  --radius:16px;
  --shadow:0 8px 30px rgba(0,0,0,.35);
}

*{ box-sizing:border-box; }

html,body{ margin:0; padding:0; }

body{
  font-family:"Vazirmatn","Segoe UI",Tahoma,system-ui,-apple-system,sans-serif;
  background:var(--bg);
  color:var(--txt);
  line-height:1.6;
  min-height:100vh;
  overflow-x:hidden;
  -webkit-font-smoothing:antialiased;
}

h1,h2,p{ margin:0; }

b{ font-weight:700; }

/* ===== پس‌زمینهٔ سحابی ===== */
.nebula{
  position:fixed;
  inset:0;
  z-index:-1;
  background:
    radial-gradient(circle at 15% 20%, rgba(176,125,255,.16), transparent 45%),
    radial-gradient(circle at 85% 10%, rgba(92,192,255,.14), transparent 45%),
    radial-gradient(circle at 50% 90%, rgba(42,240,160,.10), transparent 50%),
    linear-gradient(180deg, var(--bg2), var(--bg));
  pointer-events:none;
}

/* ===== نوار بالا ===== */
.topbar{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:16px;
  flex-wrap:wrap;
  padding:14px 20px;
  background:rgba(10,18,32,.72);
  backdrop-filter:blur(10px);
  border-bottom:1px solid var(--line);
  position:sticky;
  top:0;
  z-index:20;
}

.brand{ display:flex; align-items:center; gap:12px; min-width:0; }

.logo{
  width:46px; height:46px; flex:0 0 auto;
  filter:drop-shadow(0 0 8px rgba(255,212,83,.35));
}

.brand-text{ min-width:0; }

.brand-text h1{
  font-size:1.15rem;
  color:var(--gold);
  letter-spacing:.2px;
  white-space:nowrap;
  overflow:hidden;
  text-overflow:ellipsis;
}

.sub{
  font-size:.74rem;
  color:var(--muted);
  white-space:nowrap;
  overflow:hidden;
  text-overflow:ellipsis;
}

.status-group{
  display:flex;
  align-items:center;
  gap:8px;
  flex-wrap:wrap;
}

.badge{
  display:inline-flex;
  align-items:center;
  gap:6px;
  font-size:.72rem;
  color:var(--muted);
  background:var(--card2);
  border:1px solid var(--line);
  border-radius:999px;
  padding:6px 12px;
  white-space:nowrap;
}

.badge.live{ color:var(--green); border-color:rgba(42,240,160,.4); }
.badge.dead{ color:var(--red); border-color:rgba(255,77,106,.4); }

.live-pill{ display:inline-flex; align-items:center; gap:6px; }

.live-dot{
  width:8px; height:8px; border-radius:50%;
  background:var(--green);
  box-shadow:0 0 0 0 rgba(42,240,160,.7);
  animation:pulse 1.6s infinite;
}

@keyframes pulse{
  0%{ box-shadow:0 0 0 0 rgba(42,240,160,.6); }
  70%{ box-shadow:0 0 0 8px rgba(42,240,160,0); }
  100%{ box-shadow:0 0 0 0 rgba(42,240,160,0); }
}

.clock{
  font-variant-numeric:tabular-nums;
  font-size:.85rem;
  color:var(--gold);
  background:var(--card2);
  border:1px solid var(--line);
  border-radius:999px;
  padding:6px 14px;
  white-space:nowrap;
}

/* ===== چیدمان اصلی ===== */
.layout{
  display:grid;
  grid-template-columns:minmax(0,1fr) 340px;
  gap:18px;
  padding:18px 20px 8px;
  max-width:1440px;
  margin:0 auto;
  align-items:start;
}

.layout section,
.layout aside{
  display:flex;
  flex-direction:column;
  gap:18px;
  min-width:0;
}

/* ===== کارت‌ها ===== */
.card{
  background:linear-gradient(180deg, var(--card), var(--bg2));
  border:1px solid var(--line);
  border-radius:var(--radius);
  padding:16px;
  box-shadow:var(--shadow);
  min-width:0;
}

.label{
  display:block;
  font-size:.72rem;
  text-transform:uppercase;
  letter-spacing:.5px;
  color:var(--muted);
  margin-bottom:8px;
}

/* ===== قیمت ===== */
.price-head{
  display:flex;
  align-items:flex-start;
  justify-content:space-between;
  gap:16px;
  flex-wrap:wrap;
}

.price{
  font-size:2.4rem;
  font-weight:800;
  font-variant-numeric:tabular-nums;
  line-height:1.2;
  margin:2px 0;
  transition:color .2s ease;
}

.price.up{ color:var(--green); }
.price.down{ color:var(--red); }

.change{
  font-size:.9rem;
  font-variant-numeric:tabular-nums;
  color:var(--muted);
}

.change.up{ color:var(--green); }
.change.down{ color:var(--red); }

.spark-wrap{
  width:170px;
  height:64px;
  flex:0 0 auto;
}

.metrics{
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(120px, 1fr));
  gap:10px;
  margin-top:16px;
}

.metric{
  background:var(--card2);
  border:1px solid var(--line);
  border-radius:12px;
  padding:10px 12px;
  display:flex;
  flex-direction:column;
  gap:2px;
  min-width:0;
}

.metric span{
  font-size:.68rem;
  color:var(--muted);
}

.metric b{
  font-size:1rem;
  font-variant-numeric:tabular-nums;
  color:var(--txt);
  overflow:hidden;
  text-overflow:ellipsis;
  white-space:nowrap;
}

.metric b.up{ color:var(--green); }
.metric b.down{ color:var(--red); }

/* ===== سرتیتر سیگنال ===== */
.signal-head{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:12px;
  flex-wrap:wrap;
  margin-bottom:10px;
}

.signal-head .label{ margin-bottom:0; }

.signal-head .sub{ white-space:normal; }

.confidence{
  font-size:.76rem;
  color:var(--gold);
  background:rgba(255,212,83,.1);
  border:1px solid rgba(255,212,83,.35);
  border-radius:999px;
  padding:4px 12px;
  white-space:nowrap;
}

/* ===== کارت‌های ۵/۱۵/۳۰ ===== */
.fc-grid{
  display:grid;
  grid-template-columns:repeat(3, minmax(0, 1fr));
  gap:12px;
}

.fc{
  background:var(--card2);
  border:1px solid var(--line);
  border-radius:14px;
  padding:12px;
  display:flex;
  flex-direction:column;
  gap:8px;
  min-width:0;
  transition:border-color .2s, box-shadow .2s;
}

.fc.focused{ border-color:var(--gold); box-shadow:0 0 0 1px rgba(255,212,83,.4); }
.fc.done{ opacity:.92; }

.fc-head{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:8px;
  flex-wrap:wrap;
}

.fc-tf{ font-size:.72rem; color:var(--muted); }

.fc-sealed{
  font-size:.64rem;
  color:var(--blue);
  background:rgba(92,192,255,.1);
  border:1px solid rgba(92,192,255,.3);
  border-radius:999px;
  padding:2px 8px;
  white-space:nowrap;
}

.fc-sealed.win{ color:var(--green); background:rgba(42,240,160,.12); border-color:rgba(42,240,160,.4); }
.fc-sealed.loss{ color:var(--red); background:rgba(255,77,106,.12); border-color:rgba(255,77,106,.4); }

.fc-side{
  font-size:1.25rem;
  font-weight:800;
}

.fc-side.buy{ color:var(--green); }
.fc-side.sell{ color:var(--red); }

.fc-sub{
  font-size:.7rem;
  color:var(--muted);
  line-height:1.5;
}

.fc-rows{
  display:flex;
  flex-direction:column;
  gap:4px;
  font-size:.74rem;
}

.fc-row{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:8px;
}

.fc-row span{ color:var(--muted); }
.fc-row b{ font-variant-numeric:tabular-nums; }

.fc-bar{
  height:6px;
  background:rgba(255,255,255,.06);
  border-radius:999px;
  overflow:hidden;
}

.fc-bar i{
  display:block;
  height:100%;
  border-radius:999px;
  transition:width .4s ease;
}

.fc-bar.buy i{ background:linear-gradient(90deg, var(--green), var(--blue)); }
.fc-bar.sell i{ background:linear-gradient(90deg, var(--red), var(--violet)); }

.fc-foot{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:8px;
  margin-top:2px;
  flex-wrap:wrap;
}

.fc-foot b{ font-size:.72rem; color:var(--muted); }

.focus-btn{
  font-family:inherit;
  font-size:.72rem;
  color:var(--txt);
  background:var(--card);
  border:1px solid var(--line);
  border-radius:10px;
  padding:8px 12px;
  min-height:38px;
  cursor:pointer;
  transition:background .2s, border-color .2s, transform .1s;
}

.focus-btn:hover{ background:var(--card2); border-color:var(--blue); }
.focus-btn:active{ transform:scale(.97); }
.focus-btn:disabled{ opacity:.5; cursor:default; }
.focus-btn:focus-visible{ outline:2px solid var(--blue); outline-offset:2px; }

.note{
  margin-top:14px;
  font-size:.74rem;
  color:var(--muted);
  background:rgba(92,192,255,.06);
  border:1px solid rgba(92,192,255,.2);
  border-radius:12px;
  padding:10px 12px;
  line-height:1.7;
}

.note b{ color:var(--gold); }

/* ===== سیگنال اصلی ===== */
.signal-card .signal-action{
  font-size:1.9rem;
  font-weight:800;
  text-align:center;
  border-radius:12px;
  padding:10px;
  margin-bottom:6px;
}

.signal-action.buy{ color:var(--green); background:rgba(42,240,160,.1); }
.signal-action.sell{ color:var(--red); background:rgba(255,77,106,.1); }
.signal-action.hold{ color:var(--muted); background:var(--card2); }

.signal-horizon{
  font-size:.78rem;
  color:var(--muted);
  text-align:center;
  margin-bottom:14px;
}

.signal-grid{
  display:grid;
  grid-template-columns:repeat(4, minmax(0, 1fr));
  gap:10px;
}

.sg{
  background:var(--card2);
  border:1px solid var(--line);
  border-radius:12px;
  padding:10px;
  text-align:center;
  min-width:0;
}

.sg span{ display:block; font-size:.66rem; color:var(--muted); }
.sg b{ font-size:.95rem; font-variant-numeric:tabular-nums; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }

.reason{
  font-size:.78rem;
  color:var(--muted);
  line-height:1.8;
  margin:14px 0;
  padding:10px 12px;
  background:var(--card2);
  border:1px solid var(--line);
  border-radius:12px;
}

.signal-live{
  display:grid;
  grid-template-columns:repeat(3, minmax(0, 1fr));
  gap:10px;
}

/* ===== نمودار ===== */
.chart-head{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:12px;
  flex-wrap:wrap;
  margin-bottom:12px;
}

.chart-head .label{ margin-bottom:0; }

.tf-group{
  display:flex;
  gap:6px;
  flex-wrap:wrap;
}

.tf-btn{
  font-family:inherit;
  font-size:.76rem;
  color:var(--muted);
  background:var(--card2);
  border:1px solid var(--line);
  border-radius:10px;
  padding:10px 14px;
  min-height:42px;
  cursor:pointer;
  transition:all .18s;
}

.tf-btn:hover{ color:var(--txt); border-color:var(--blue); }
.tf-btn.active{ color:var(--bg); background:var(--gold); border-color:var(--gold); font-weight:700; }
.tf-btn:active{ transform:scale(.96); }
.tf-btn:focus-visible{ outline:2px solid var(--blue); outline-offset:2px; }

.chart-wrap{
  position:relative;
  width:100%;
  height:340px;
}

.chart-wrap.small{ height:260px; }

/* ===== ستون کنار ===== */
.ai-head{
  display:flex;
  align-items:center;
  gap:12px;
  margin-bottom:12px;
}

.ai-icon{ width:44px; height:44px; flex:0 0 auto; }

.ai-head h2{ font-size:1rem; color:var(--violet); }

.ai-text{
  font-size:.8rem;
  color:var(--txt);
  line-height:1.9;
  margin-bottom:14px;
}

.layers{
  display:flex;
  flex-direction:column;
  gap:10px;
}

.layer{
  display:grid;
  grid-template-columns:80px 1fr;
  align-items:center;
  gap:10px;
  font-size:.74rem;
  color:var(--muted);
}

.bar{
  height:8px;
  background:rgba(255,255,255,.06);
  border-radius:999px;
  overflow:hidden;
}

.bar i{
  display:block;
  height:100%;
  width:50%;
  border-radius:999px;
  background:linear-gradient(90deg, var(--blue), var(--gold));
  transition:width .5s ease;
}

.risk-row{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:10px;
  font-size:.8rem;
  padding:9px 0;
  border-bottom:1px dashed var(--line);
}

.risk-row:last-child{ border-bottom:none; }
.risk-row span{ color:var(--muted); }
.risk-row b{ font-variant-numeric:tabular-nums; color:var(--txt); }

/* ===== کارنامه و هشدارها ===== */
.ledger,
.alerts{
  list-style:none;
  margin:0;
  padding:0;
  display:flex;
  flex-direction:column;
  gap:8px;
  max-height:320px;
  overflow-y:auto;
}

.ledger li,
.alerts li{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:10px;
  font-size:.74rem;
  background:var(--card2);
  border:1px solid var(--line);
  border-radius:10px;
  padding:8px 10px;
  line-height:1.5;
}

.alerts li{ display:block; color:var(--muted); }
.alerts li.bull{ border-color:rgba(42,240,160,.4); color:#c7f7e0; }
.alerts li.bear{ border-color:rgba(255,77,106,.4); color:#ffd0d8; }

.ledger li.open{ border-color:rgba(92,192,255,.4); }
.ledger li.win{ border-color:rgba(42,240,160,.4); }
.ledger li.loss{ border-color:rgba(255,77,106,.4); }

.ledger li b{ font-variant-numeric:tabular-nums; white-space:nowrap; }

.ledger li.win b{ color:var(--green); }
.ledger li.loss b{ color:var(--red); }

/* ===== رسانه ===== */
.media-card{
  display:grid;
  grid-template-columns:1fr;
  gap:10px;
  padding:12px;
}

.media-card img{
  width:100%;
  border-radius:12px;
  border:1px solid var(--line);
  display:block;
}

/* ===== پاورقی ===== */
.foot{
  text-align:center;
  font-size:.72rem;
  color:var(--muted);
  padding:18px 20px 26px;
  max-width:900px;
  margin:0 auto;
  line-height:1.8;
}

/* ===== اسکرول‌بار ===== */
.ledger::-webkit-scrollbar,
.alerts::-webkit-scrollbar{ width:6px; }
.ledger::-webkit-scrollbar-thumb,
.alerts::-webkit-scrollbar-thumb{ background:var(--line); border-radius:999px; }

/* ===== واکنش‌گرا ===== */
@media (max-width:1080px){
  .layout{ grid-template-columns:minmax(0,1fr); }
  .layout aside{
    display:grid;
    grid-template-columns:repeat(2, minmax(0,1fr));
  }
}

@media (max-width:760px){
  .topbar{ padding:12px 14px; }
  .brand-text h1{ font-size:.98rem; }
  .brand-text .sub{ font-size:.66rem; }
  .layout{ padding:14px; gap:14px; }
  .price{ font-size:1.9rem; }
  .spark-wrap{ width:120px; height:52px; }
  .fc-grid{ grid-template-columns:1fr; }
  .signal-grid{ grid-template-columns:repeat(2, minmax(0, 1fr)); }
  .signal-live{ grid-template-columns:1fr; }
  .layout aside{ grid-template-columns:1fr; }
  .chart-wrap{ height:280px; }
  .chart-wrap.small{ height:220px; }
  .tf-btn{ flex:1 1 auto; padding:10px 10px; }
  .layer{ grid-template-columns:70px 1fr; }
}

@media (max-width:420px){
  .price{ font-size:1.6rem; }
  .metrics{ grid-template-columns:repeat(2, minmax(0, 1fr)); }
  .signal-action{ font-size:1.5rem !important; }
  .status-group .badge{ font-size:.66rem; padding:5px 9px; }
  .clock{ font-size:.78rem; padding:5px 10px; }
}


// js/app.js
/* ============================================================
   ابر نخبه مافوق‌داشبورد زنده - موتور کامل
   اتصال چندمنبعی قیمت واقعی BTC/USD (بدون بک‌اند، سازگار با همه مرورگرها)
   ============================================================ */
(function () {
  "use strict";

  /* ---------- ابزارهای عددی و فارسی ---------- */
  var FA_DIGITS = ["۰","۱","۲","۳","۴","۵","۶","۷","۸","۹"];
  function toFa(str) {
    return String(str).replace(/[0-9]/g, function (d) { return FA_DIGITS[+d]; });
  }
  function fmt(n, dec) {
    if (n === null || n === undefined || !isFinite(n)) return "-";
    dec = dec === undefined ? 2 : dec;
    return toFa(Number(n).toLocaleString("en-US", {
      minimumFractionDigits: dec,
      maximumFractionDigits: dec
    }));
  }
  function fmtPrice(n) { return fmt(n, n >= 1000 ? 2 : n >= 1 ? 2 : 4); }
  function clamp(v, a, b) { return Math.max(a, Math.min(b, v)); }
  function nowMs() { return Date.now(); }

  /* ---------- منابع قیمت زنده (همه CORS-پسند) ---------- */
  var SOURCES = [
    {
      id: "binance",
      name: "Binance",
      ticker: function () {
        return fetch("https://api.binance.com/api/v3/ticker/bookTicker?symbol=BTCUSDT", { cache: "no-store" })
          .then(function (r) { if (!r.ok) throw new Error("binance"); return r.json(); })
          .then(function (j) {
            var bid = parseFloat(j.bidPrice), ask = parseFloat(j.askPrice);
            if (!isFinite(bid) || !isFinite(ask)) throw new Error("binance-data");
            return { price: (bid + ask) / 2, bid: bid, ask: ask };
          });
      },
      candles: function (tf, limit) {
        var map = { "1m": "1m", "5m": "5m", "15m": "15m", "30m": "30m" };
        var iv = map[tf] || "5m";
        return fetch("https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=" + iv + "&limit=" + limit, { cache: "no-store" })
          .then(function (r) { if (!r.ok) throw new Error("binance-k"); return r.json(); })
          .then(function (arr) {
            return arr.map(function (k) {
              return { t: k[0], o: +k[1], h: +k[2], l: +k[3], c: +k[4], v: +k[5] };
            });
          });
      }
    },
    {
      id: "coinbase",
      name: "Coinbase",
      ticker: function () {
        return fetch("https://api.coinbase.com/v2/prices/BTC-USD/spot", { cache: "no-store" })
          .then(function (r) { if (!r.ok) throw new Error("coinbase"); return r.json(); })
          .then(function (j) {
            var p = parseFloat(j.data && j.data.amount);
            if (!isFinite(p)) throw new Error("coinbase-data");
            return { price: p, bid: p, ask: p };
          });
      },
      candles: function (tf, limit) {
        var gran = { "1m": 60, "5m": 300, "15m": 900, "30m": 1800 }[tf] || 300;
        return fetch("https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=" + gran, { cache: "no-store" })
          .then(function (r) { if (!r.ok) throw new Error("coinbase-k"); return r.json(); })
          .then(function (arr) {
            return arr.slice(0, limit).reverse().map(function (k) {
              return { t: k[0] * 1000, l: +k[1], h: +k[2], o: +k[3], c: +k[4], v: +k[5] };
            });
          });
      }
    },
    {
      id: "kraken",
      name: "Kraken",
      ticker: function () {
        return fetch("https://api.kraken.com/0/public/Ticker?pair=XBTUSD", { cache: "no-store" })
          .then(function (r) { if (!r.ok) throw new Error("kraken"); return r.json(); })
          .then(function (j) {
            var k = j.result && (j.result.XXBTZUSD || j.result.XBTUSD);
            if (!k) throw new Error("kraken-data");
            var bid = parseFloat(k.b[0]), ask = parseFloat(k.a[0]);
            return { price: (bid + ask) / 2, bid: bid, ask: ask };
          });
      },
      candles: function (tf, limit) {
        var iv = { "1m": 1, "5m": 5, "15m": 15, "30m": 30 }[tf] || 5;
        return fetch("https://api.kraken.com/0/public/OHLC?pair=XBTUSD&interval=" + iv, { cache: "no-store" })
          .then(function (r) { if (!r.ok) throw new Error("kraken-k"); return r.json(); })
          .then(function (j) {
            var arr = j.result && (j.result.XXBTZUSD || j.result.XBTUSD);
            if (!arr) throw new Error("kraken-k2");
            return arr.slice(-limit).map(function (k) {
              return { t: k[0] * 1000, o: +k[1], h: +k[2], l: +k[3], c: +k[4], v: +k[6] };
            });
          });
      }
    },
    {
      id: "bitstamp",
      name: "Bitstamp",
      ticker: function () {
        return fetch("https://www.bitstamp.net/api/v2/ticker/btcusd/", { cache: "no-store" })
          .then(function (r) { if (!r.ok) throw new Error("bitstamp"); return r.json(); })
          .then(function (j) {
            var bid = parseFloat(j.bid), ask = parseFloat(j.ask);
            if (!isFinite(bid) || !isFinite(ask)) throw new Error("bitstamp-data");
            return { price: (bid + ask) / 2, bid: bid, ask: ask };
          });
      },
      candles: function (tf, limit) {
        var step = { "1m": 60, "5m": 300, "15m": 900, "30m": 1800 }[tf] || 300;
        return fetch("https://www.bitstamp.net/api/v2/ohlc/btcusd/?step=" + step + "&limit=" + limit, { cache: "no-store" })
          .then(function (r) { if (!r.ok) throw new Error("bitstamp-k"); return r.json(); })
          .then(function (j) {
            var arr = j.data && j.data.ohlc;
            if (!arr) throw new Error("bitstamp-k2");
            return arr.map(function (k) {
              return { t: +k.timestamp * 1000, o: +k.open, h: +k.high, l: +k.low, c: +k.close, v: +k.volume };
            });
          });
      }
    }
  ];

  /* ---------- وضعیت مرکزی ---------- */
  var state = {
    price: null,
    prevPrice: null,
    bid: null,
    ask: null,
    source: null,
    sourceIdx: 0,
    failCount: 0,
    ticks: 0,
    generation: 1,
    series: [],           // {t, p}
    candles: [],          // {t,o,h,l,c,v}
    activeTf: "5m",
    signals: {},          // key: "5"|"15"|"30"
    ledger: [],
    alerts: [],
    focusedTf: "5",
    stats: { wins: 0, total: 0, net: 0 }
  };

  var HORIZONS = { "5": 5, "15": 15, "30": 30 };
  var MAX_SERIES = 600;

  /* ---------- DOM ---------- */
  var $ = function (id) { return document.getElementById(id); };
  var el = {
    price: $("price"), change: $("change"), priceSource: $("priceSource"),
    spread: $("spread"), vol: $("vol"), rsi: $("rsi"), trend: $("trend"),
    anchorGrid: $("anchorGrid"), anchorText: $("anchorText"),
    liveBadge: $("liveBadge"), srcBadge: $("srcBadge"), genBadge: $("genBadge"),
    ticksBadge: $("ticksBadge"), clock: $("clock"),
    fcGrid: $("fcGrid"), consensusText: $("consensusText"),
    confidence: $("confidence"), signalAction: $("signalAction"),
    signalHorizon: $("signalHorizon"), sEntry: $("sEntry"), sSL: $("sSL"),
    sTP1: $("sTP1"), sTP2: $("sTP2"), signalReason: $("signalReason"),
    scoreVal: $("scoreVal"), winRate: $("winRate"), netPips: $("netPips"),
    aiText: $("aiText"), alignText: $("alignText"),
    bMom: $("bMom"), bStr: $("bStr"), bSent: $("bSent"),
    bBreak: $("bBreak"), bAlign: $("bAlign"), bEnt: $("bEnt"),
    rLot: $("rLot"), rRR: $("rRR"), rRisk: $("rRisk"), rAtr: $("rAtr"), rConf: $("rConf"),
    ledger: $("ledger"), alerts: $("alerts")
  };

  /* ---------- ساعت ---------- */
  function tickClock() {
    var d = new Date();
    var s = d.toLocaleTimeString("en-GB", { hour12: false });
    el.clock.textContent = toFa(s);
  }
  setInterval(tickClock, 1000); tickClock();

  /* ---------- شاخص‌های تحلیلی ---------- */
  function ema(arr, period) {
    if (!arr.length) return null;
    var k = 2 / (period + 1), e = arr[0];
    for (var i = 1; i < arr.length; i++) e = arr[i] * k + e * (1 - k);
    return e;
  }
  function rsiCalc(closes, period) {
    period = period || 14;
    if (closes.length < period + 1) return 50;
    var gain = 0, loss = 0;
    for (var i = closes.length - period; i < closes.length; i++) {
      var d = closes[i] - closes[i - 1];
      if (d >= 0) gain += d; else loss -= d;
    }
    var ag = gain / period, al = loss / period;
    if (al === 0) return 100;
    var rs = ag / al;
    return 100 - 100 / (1 + rs);
  }
  function atrCalc(candles, period) {
    period = period || 14;
    if (candles.length < 2) return 0;
    var sum = 0, n = 0;
    for (var i = Math.max(1, candles.length - period); i < candles.length; i++) {
      var c = candles[i], p = candles[i - 1];
      var tr = Math.max(c.h - c.l, Math.abs(c.h - p.c), Math.abs(c.l - p.c));
      sum += tr; n++;
    }
    return n ? sum / n : 0;
  }
  function stdev(arr) {
    if (arr.length < 2) return 0;
    var m = arr.reduce(function (a, b) { return a + b; }, 0) / arr.length;
    var v = arr.reduce(function (a, b) { return a + (b - m) * (b - m); }, 0) / arr.length;
    return Math.sqrt(v);
  }

  /* ---------- اتصال به منبع ---------- */
  function currentSource() { return SOURCES[state.sourceIdx % SOURCES.length]; }

  function setLive(ok, text) {
    el.liveBadge.className = "badge " + (ok ? "live" : "dead");
    var dot = el.liveBadge.querySelector(".live-dot");
    var tx = el.liveBadge.querySelector(".live-text");
    if (dot) dot.style.background = ok ? "var(--green)" : "var(--red)";
    if (tx) tx.textContent = text || (ok ? "زنده" : "قطع");
  }

  function fetchTick() {
    var src = currentSource();
    src.ticker().then(function (d) {
      state.prevPrice = state.price;
      state.price = d.price;
      state.bid = d.bid;
      state.ask = d.ask;
      state.source = src.name;
      state.ticks++;
      state.failCount = 0;
      state.series.push({ t: nowMs(), p: d.price });
      if (state.series.length > MAX_SERIES) state.series.shift();
      setLive(true, "زنده");
      el.srcBadge.textContent = "منبع: " + src.name;
      el.ticksBadge.textContent = "تیک " + toFa(state.ticks);
      el.priceSource.textContent = "متصل به " + src.name + " · به‌روزرسانی هر ۳ ثانیه";
      renderPrice();
      evaluateSignals();
      renderSignals();
      renderRisk();
      renderAI();
      updateCharts();
      renderLedger();
    }).catch(function () {
      state.failCount++;
      setLive(false, "قطع");
      el.priceSource.textContent = "اتصال ناموفق به " + src.name + " · تلاش برای منبع بعدی…";
      if (state.failCount >= 2) {
        state.sourceIdx = (state.sourceIdx + 1) % SOURCES.length;
        state.failCount = 0;
        el.srcBadge.textContent = "منبع: " + currentSource().name + " (در حال اتصال)";
      }
    });
  }

  function fetchCandles() {
    var src = currentSource();
    src.candles(state.activeTf, 120).then(function (arr) {
      if (arr && arr.length) {
        state.candles = arr;
        renderPrice();
        renderRisk();
        renderAI();
        updateCharts();
      }
    }).catch(function () { /* بی‌صدا؛ تیک قیمت کافی است */ });
  }

  /* ---------- نمایش قیمت ---------- */
  function renderPrice() {
    if (state.price === null) return;
    var dir = state.prevPrice === null ? 0 : (state.price > state.prevPrice ? 1 : state.price < state.prevPrice ? -1 : 0);
    el.price.textContent = fmtPrice(state.price);
    el.price.style.color = dir > 0 ? "var(--green)" : dir < 0 ? "var(--red)" : "var(--txt)";

    var closes = state.series.map(function (s) { return s.p; });
    if (closes.length > 1) {
      var first = closes[0];
      var diff = state.price - first;
      var pct = (diff / first) * 100;
      el.change.textContent = (diff >= 0 ? "▲ ++ " : "▲ +") + fmt(Math.abs(pct), 3) + "٪ در این نشست";
      el.change.className = "change " + (diff >= 0 ? "up" : "down");
    }

    var spread = (state.ask !== null && state.bid !== null) ? (state.ask - state.bid) : null;
    el.spread.textContent = spread === null ? "-" : fmt(spread, 2);

    var recent = closes.slice(-20);
    var vol = stdev(recent);
    el.vol.textContent = vol ? fmt(vol, 2) : "-";

    var rsi = rsiCalc(closes.length > 20 ? closes : (state.candles.map(function (c) { return c.c; })));
    el.rsi.textContent = fmt(rsi, 1);
    el.rsi.className = rsi > 70 ? "down" : rsi < 30 ? "up" : "";

    var e9 = ema(closes.slice(-30), 9), e21 = ema(closes.slice(-60), 21);
    var trendTxt = "خنثی";
    if (e9 !== null && e21 !== null) trendTxt = e9 > e21 ? "صعودی" : e9 < e21 ? "نزولی" : "خنثی";
    el.trend.textContent = trendTxt;
    el.trend.className = trendTxt === "صعودی" ? "up" : trendTxt === "نزولی" ? "down" : "";

    renderAnchors();
  }

  /* ---------- پنج قیمت اصلاح ۵ ---------- */
  function renderAnchors() {
    var p = state.price;
    if (p === null) return;
    var offsets = [0, -0.0015, -0.003, -0.0045, -0.006];
    var labels = ["قیمت لحظه", "اصلاح ۰.۱۵٪", "اصلاح ۰.۳٪", "اصلاح ۰.۴۵٪", "اصلاح ۰.۶٪"];
    var html = "";
    for (var i = 0; i < offsets.length; i++) {
      var v = p * (1 + offsets[i]);
      html += '<div class="sg"><span>' + labels[i] + '</span><b>' + fmtPrice(v) + '</b></div>';
    }
    el.anchorGrid.innerHTML = html;
    el.anchorText.textContent = "مرجع: " + (state.source || "-") + " · " + toFa(new Date().toLocaleTimeString("en-GB", { hour12: false }));
  }

  /* ---------- موتور سیگنال قفل‌شده ---------- */
  function buildSignal(tfMin) {
    var p = state.price;
    if (p === null) return null;
    var closes = state.series.map(function (s) { return s.p; });
    var rsi = rsiCalc(closes);
    var e9 = ema(closes.slice(-30), 9), e21 = ema(closes.slice(-60), 21);
    var mom = (e9 !== null && e21 !== null) ? (e9 - e21) / p * 100 : 0;
    var atr = atrCalc(state.candles, 14) || p * 0.0015;

    var score = 0;
    score += clamp(mom * 200, -40, 40);
    score += clamp((rsi - 50) * 0.8, -30, 30);
    var recent = closes.slice(-20);
    var slope = recent.length > 2 ? (recent[recent.length - 1] - recent[0]) / p * 100 : 0;
    score += clamp(slope * 120, -30, 30);
    score = clamp(score, -100, 100);

    var side = score > 12 ? "BUY" : score < -12 ? "SELL" : "HOLD";
    var conf = clamp(Math.round(Math.abs(score) + 40), 40, 96);
    var sl = side === "BUY" ? p - atr * 1.2 : side === "SELL" ? p + atr * 1.2 : p - atr;
    var tp1 = side === "BUY" ? p + atr * 1.5 : side === "SELL" ? p - atr * 1.5 : p + atr;
    var tp2 = side === "BUY" ? p + atr * 2.6 : side === "SELL" ? p - atr * 2.6 : p + atr * 2;

    return {
      tf: tfMin,
      side: side,
      entry: p,
      sl: sl,
      tp1: tp1,
      tp2: tp2,
      conf: conf,
      score: score,
      rsi: rsi,
      mom: mom,
      atr: atr,
      issuedAt: nowMs(),
      endsAt: nowMs() + tfMin * 60000,
      result: null
    };
  }

  function ensureSignals() {
    ["5", "15", "30"].forEach(function (k) {
      var s = state.signals[k];
      if (!s || s.result !== null) {
        if (state.price !== null) state.signals[k] = buildSignal(HORIZONS[k]);
      }
    });
  }

  function evaluateSignals() {
    if (state.price === null) return;
    ["5", "15", "30"].forEach(function (k) {
      var s = state.signals[k];
      if (!s || s.result !== null) return;
      if (nowMs() >= s.endsAt) {
        var exitP = state.price;
        var win = s.side === "HOLD" ? null :
          s.side === "BUY" ? exitP > s.entry : exitP < s.entry;
        var pips = s.side === "HOLD" ? 0 : (s.side === "BUY" ? exitP - s.entry : s.entry - exitP);
        s.result = win === null ? "hold" : (win ? "win" : "loss");
        s.exit = exitP;
        s.pips = pips;
        state.ledger.unshift({
          tf: s.tf, side: s.side, entry: s.entry, exit: exitP,
          pips: pips, result: s.result, at: nowMs()
        });
        if (state.ledger.length > 40) state.ledger.pop();
        if (win !== null) {
          state.stats.total++;
          if (win) state.stats.wins++;
          state.stats.net += pips;
        }
        pushAlert(s);
        state.signals[k] = buildSignal(HORIZONS[k]);
      }
    });
  }

  function pushAlert(s) {
    var txt;
    if (s.result === "win") txt = "سیگنال " + toFa(s.tf) + " دقیقه با موفقیت بسته شد (+" + fmt(s.pips, 2) + ")";
    else if (s.result === "loss") txt = "سیگنال " + toFa(s.tf) + " دقیقه با ضرر بسته شد (" + fmt(s.pips, 2) + ")";
    else txt = "سیگنال " + toFa(s.tf) + " دقیقه بدون تغییر بسته شد";
    state.alerts.unshift({ txt: txt, cls: s.result === "win" ? "bull" : s.result === "loss" ? "bear" : "" });
    if (state.alerts.length > 20) state.alerts.pop();
    renderAlerts();
  }

  /* ---------- نمایش سیگنال‌ها ---------- */
  function sideFa(side) { return side === "BUY" ? "خرید" : side === "SELL" ? "فروش" : "انتظار"; }

  function renderSignals() {
    ensureSignals();
    var html = "";
    ["5", "15", "30"].forEach(function (k) {
      var s = state.signals[k];
      if (!s) return;
      var remain = Math.max(0, Math.ceil((s.endsAt - nowMs()) / 1000));
      var mm = Math.floor(remain / 60), ss = remain % 60;
      var cls = s.side === "BUY" ? "buy" : s.side === "SELL" ? "sell" : "";
      var sealed = s.result === null ? "قفل" : s.result === "win" ? "موفق" : s.result === "loss" ? "باخت" : "بی‌تغییر";
      var sealedCls = s.result === "win" ? "win" : s.result === "loss" ? "loss" : "";
      html += '<div class="fc' + (state.focusedTf === k ? " focused" : "") + (s.result ? " done" : "") + '">' +
        '<div class="fc-head"><span class="fc-tf">' + toFa(k) + ' دقیقه</span>' +
        '<span class="fc-sealed ' + sealedCls + '">' + sealed + '</span></div>' +
        '<div class="fc-side ' + cls + '">' + sideFa(s.side) + '</div>' +
        '<div class="fc-sub">باقی‌مانده: ' + toFa(mm) + ':' + toFa(ss < 10 ? "0" + ss : ss) + '</div>' +
        '<div class="fc-rows">' +
        '<div class="fc-row"><span>ورود</span><b>' + fmtPrice(s.entry) + '</b></div>' +
        '<div class="fc-row"><span>حد ضرر</span><b>' + fmtPrice(s.sl) + '</b></div>' +
        '<div class="fc-row"><span>هدف ۱</span><b>' + fmtPrice(s.tp1) + '</b></div>' +
        '<div class="fc-row"><span>هدف ۲</span><b>' + fmtPrice(s.tp2) + '</b></div>' +
        '</div>' +
        '<div class="fc-bar ' + cls + '"><i style="width:' + s.conf + '%"></i></div>' +
        '<div class="fc-foot"><b>اطمینان ' + toFa(s.conf) + '٪</b>' +
        '<button class="focus-btn" type="button" data-focus="' + k + '"' + (state.focusedTf === k ? " disabled" : "") + '>تمرکز</button></div>' +
        '</div>';
    });
    el.fcGrid.innerHTML = html;
    el.fcGrid.querySelectorAll(".focus-btn").forEach(function (b) {
      b.addEventListener("click", function () {
        state.focusedTf = b.getAttribute("data-focus");
        renderSignals(); renderMainSignal();
      });
    });

    var buys = 0, sells = 0;
    ["5", "15", "30"].forEach(function (k) {
      var s = state.signals[k];
      if (!s) return;
      if (s.side === "BUY") buys++; else if (s.side === "SELL") sells++;
    });
    el.consensusText.textContent = "همسویی: " + toFa(buys) + " خرید · " + toFa(sells) + " فروش";

    renderMainSignal();
    renderStats();
  }

  function renderMainSignal() {
    var s = state.signals[state.focusedTf];
    if (!s) return;
    el.signalAction.textContent = sideFa(s.side);
    el.signalAction.className = "signal-action " + (s.side === "BUY" ? "buy" : s.side === "SELL" ? "sell" : "hold");
    var remain = Math.max(0, Math.ceil((s.endsAt - nowMs()) / 1000));
    el.signalHorizon.textContent = "افق " + toFa(s.tf) + " دقیقه · باقی‌مانده " + toFa(Math.floor(remain / 60)) + ":" + toFa((remain % 60 < 10 ? "0" : "") + (remain % 60));
    el.confidence.textContent = "اطمینان " + toFa(s.conf) + "٪";
    el.sEntry.textContent = fmtPrice(s.entry);
    el.sSL.textContent = fmtPrice(s.sl);
    el.sTP1.textContent = fmtPrice(s.tp1);
    el.sTP2.textContent = fmtPrice(s.tp2);
    el.signalReason.textContent =
      "امتیاز مرکب " + fmt(s.score, 1) + " · RSI " + fmt(s.rsi, 1) +
      " · مومنتوم " + fmt(s.mom, 3) + "٪ · ATR " + fmt(s.atr, 2) +
      ". سیگنال در لحظهٔ صدور قفل شده و تا پایان افق تغییر نمی‌کند.";
  }

  function renderStats() {
    el.scoreVal.textContent = fmt(state.signals[state.focusedTf] ? state.signals[state.focusedTf].score : 0, 1);
    el.winRate.textContent = toFa(state.stats.wins) + " / " + toFa(state.stats.total);
    el.netPips.textContent = fmt(state.stats.net, 2);
    el.netPips.className = state.stats.net >= 0 ? "up" : "down";
  }

  function renderLedger() {
    var html = "";
    state.ledger.slice(0, 15).forEach(function (l) {
      var cls = l.result === "win" ? "win" : l.result === "loss" ? "loss" : "open";
      html += '<li class="' + cls + '"><span>' + toFa(l.tf) + 'د · ' + sideFa(l.side) + '</span>' +
        '<b>' + (l.pips >= 0 ? "+" : "") + fmt(l.pips, 2) + '</b></li>';
    });
    if (!html) html = '<li>هنوز پیش‌بینی بسته‌شده‌ای نیست</li>';
    el.ledger.innerHTML = html;
  }

  function renderAlerts() {
    var html = "";
    state.alerts.slice(0, 12).forEach(function (a) {
      html += '<li class="' + a.cls + '">' + a.txt + '</li>';
    });
    if (!html) html = '<li>در انتظار رویداد…</li>';
    el.alerts.innerHTML = html;
  }

  /* ---------- ریسک ---------- */
  function renderRisk() {
    var s = state.signals[state.focusedTf];
    if (!s || state.price === null) return;
    var atr = s.atr || state.price * 0.0015;
    var riskPct = 1;
    var lot = (1000 * riskPct / 100) / Math.max(atr, 0.01);
    el.rLot.textContent = fmt(lot, 4);
    el.rRR.textContent = "۱ : " + fmt(Math.abs(s.tp2 - s.entry) / Math.max(Math.abs(s.entry - s.sl), 0.01), 2);
    el.rRisk.textContent = toFa(riskPct) + "٪";
    el.rAtr.textContent = fmt(atr, 2);
    el.rConf.textContent = toFa(s.conf) + "٪";
  }

  /* ---------- تحلیل چندلایه ---------- */
  function renderAI() {
    var closes = state.series.map(function (x) { return x.p; });
    if (closes.length < 3) return;
    var rsi = rsiCalc(closes);
    var e9 = ema(closes.slice(-30), 9), e21 = ema(closes.slice(-60), 21);
    var mom = (e9 !== null && e21 !== null) ? clamp(Math.abs(e9 - e21) / state.price * 100 * 300, 5, 100) : 50;
    var str = clamp(Math.abs(rsi - 50) * 2, 5, 100);
    var sent = clamp(50 + (rsi - 50), 5, 100);
    var vol = stdev(closes.slice(-20));
    var brk = clamp(vol / Math.max(state.price, 1) * 100000, 5, 100);
    var align = clamp(100 - Math.abs(rsi - 50) * 1.5, 5, 100);
    var ent = clamp(100 - stdev(closes.slice(-10)) / Math.max(state.price, 1) * 200000, 5, 100);

    el.bMom.style.width = mom + "%";
    el.bStr.style.width = str + "%";
    el.bSent.style.width = sent + "%";
    el.bBreak.style.width = brk + "%";
    el.bAlign.style.width = align + "%";
    el.bEnt.style.width = ent + "%";

    var s = state.signals[state.focusedTf];
    var bias = s ? sideFa(s.side) : "خنثی";
    el.aiText.innerHTML = "سوگیری غالب: <b>" + bias + "</b> · RSI " + fmt(rsi, 1) +
      " · نوسان نسبی " + fmt(brk, 1) + "٪ · همسازی لایه‌ها " + fmt(align, 0) + "٪";
    el.alignText.textContent = "همسازی " + fmt(align, 0) + "٪";

    if (radarChart) {
      radarChart.data.datasets[0].data = [mom, str, sent, brk, align, ent];
      radarChart.update("none");
    }
  }

  /* ---------- نمودارها ---------- */
  var sparkChart = null, mainChart = null, radarChart = null;

  function initCharts() {
    if (typeof Chart === "undefined") return;
    Chart.defaults.color = "#8ba0c4";
    Chart.defaults.font.family = "system-ui, Tahoma, sans-serif";

    var sparkCtx = document.getElementById("spark");
    if (sparkCtx) {
      sparkChart = new Chart(sparkCtx, {
        type: "line",
        data: { labels: [], datasets: [{ data: [], borderColor: "#5cc0ff", borderWidth: 2, pointRadius: 0, fill: false, tension: 0.35 }] },
        options: {
          responsive: true, maintainAspectRatio: false, animation: false,
          plugins: { legend: { display: false } },
          scales: { x: { display: false }, y: { display: false } }
        }
      });
    }

    var mainCtx = document.getElementById("mainChart");
    if (mainCtx) {
      mainChart = new Chart(mainCtx, {
        type: "line",
        data: { labels: [], datasets: [
          { label: "قیمت", data: [], borderColor: "#ffd453", borderWidth: 2, pointRadius: 0, tension: 0.25, fill: false },
          { label: "EMA 9", data: [], borderColor: "#5cc0ff", borderWidth: 1.4, pointRadius: 0, tension: 0.25, fill: false },
          { label: "EMA 21", data: [], borderColor: "#b07dff", borderWidth: 1.4, pointRadius: 0, tension: 0.25, fill: false }
        ]},
        options: {
          responsive: true, maintainAspectRatio: false, animation: false,
          interaction: { mode: "index", intersect: false },
          plugins: { legend: { labels: { boxWidth: 12, font: { size: 11 } } } },
          scales: {
            x: { ticks: { maxTicksLimit: 8, font: { size: 10 } }, grid: { color: "rgba(28,42,68,.5)" } },
            y: { ticks: { font: { size: 10 } }, grid: { color: "rgba(28,42,68,.5)" } }
          }
        }
      });
    }

    var radarCtx = document.getElementById("radarChart");
    if (radarCtx) {
      radarChart = new Chart(radarCtx, {
        type: "radar",
        data: {
          labels: ["مومنتوم", "ساختار", "احساسات", "شکست نوسان", "همسازی", "آنتروپی"],
          datasets: [{
            label: "لایه‌ها", data: [50, 50, 50, 50, 50, 50],
            borderColor: "#ffd453", backgroundColor: "rgba(255,212,83,.18)",
            borderWidth: 2, pointBackgroundColor: "#5cc0ff", pointRadius: 3
          }]
        },
        options: {
          responsive: true, maintainAspectRatio: false, animation: false,
          plugins: { legend: { display: false } },
          scales: {
            r: {
              min: 0, max: 100,
              ticks: { display: false, stepSize: 25 },
              grid: { color: "rgba(28,42,68,.8)" },
              angleLines: { color: "rgba(28,42,68,.8)" },
              pointLabels: { color: "#8ba0c4", font: { size: 10 } }
            }
          }
        }
      });
    }
  }

  function updateCharts() {
    var closes = state.series.map(function (x) { return x.p; });
    if (sparkChart) {
      sparkChart.data.labels = closes.map(function (_, i) { return i; });
      sparkChart.data.datasets[0].data = closes.slice(-120);
      sparkChart.update("none");
    }
    if (mainChart) {
      var src = state.candles.length ? state.candles.map(function (c) { return c.c; }) : closes;
      var labels = src.map(function (_, i) { return i; });
      mainChart.data.labels = labels;
      mainChart.data.datasets[0].data = src;
      var e9arr = [], e21arr = [];
      for (var i = 0; i < src.length; i++) {
        e9arr.push(ema(src.slice(Math.max(0, i - 30), i + 1), 9));
        e21arr.push(ema(src.slice(Math.max(0, i - 60), i + 1), 21));
      }
      mainChart.data.datasets[1].data = e9arr;
      mainChart.data.datasets[2].data = e21arr;
      mainChart.update("none");
    }
  }

  /* ---------- تایم‌فریم ---------- */
  function bindTf() {
    var group = document.getElementById("tfGroup");
    if (!group) return;
    group.querySelectorAll(".tf-btn").forEach(function (b) {
      b.addEventListener("click", function () {
        group.querySelectorAll(".tf-btn").forEach(function (x) { x.classList.remove("active"); });
        b.classList.add("active");
        var tf = b.getAttribute("data-tf");
        if (tf === "1" || tf === "5") {
          state.activeTf = "1m";
        } else {
          state.activeTf = tf;
        }
        fetchCandles();
      });
    });
  }

  /* ---------- حلقهٔ اصلی ---------- */
  function boot() {
    initCharts();
    bindTf();
    setLive(false, "در حال اتصال");
    el.srcBadge.textContent = "منبع: " + currentSource().name;
    fetchTick();
    setTimeout(fetchCandles, 800);
    setInterval(fetchTick, 3000);
    setInterval(fetchCandles, 30000);
    setInterval(function () {
      evaluateSignals();
      renderSignals();
      renderRisk();
      renderLedger();
    }, 1000);
    renderAlerts();
    renderLedger();
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", boot);
  } else {
    boot();
  }
})();
