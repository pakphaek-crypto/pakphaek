[ปากแพรกบ้านเรา.html](https://github.com/user-attachments/files/29074645/default.html)
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ปากแพรกบ้านเรา | ชุมชนปากแพรก จังหวัดกาญจนบุรี</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+Thai:wght@400;500;600;700&family=IBM+Plex+Sans+Thai:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --cream: #F2E8D9;
    --cream-2: #EADFC8;
    --teak: #3E2B23;
    --ink: #2A2018;
    --terracotta: #C97B4A;
    --terracotta-dark: #A85F35;
    --jade: #5C7A6B;
    --jade-dark: #44594E;
    --gold: #D9A85C;
    --paper: #FBF6EC;
    --line: rgba(62,43,35,0.18);
  }

  *{ box-sizing: border-box; margin:0; padding:0; }

  html{ scroll-behavior: smooth; }

  body{
    background: var(--cream);
    color: var(--ink);
    font-family: 'IBM Plex Sans Thai', sans-serif;
    line-height: 1.8;
    overflow-x: hidden;
  }

  h1,h2,h3,h4{
    font-family: 'Noto Serif Thai', serif;
    color: var(--teak);
  }

  a{ color: inherit; text-decoration: none; }

  img{ max-width:100%; display:block; }

  /* ===== Fretwork divider (signature element) ===== */
  .fretwork{
    width:100%;
    height: 28px;
    background-repeat: repeat-x;
    background-position: center;
    background-size: 56px 28px;
    opacity: 0.9;
  }
  .fretwork-gold{
    background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='56' height='28' viewBox='0 0 56 28'><path d='M0 28 V14 Q14 0 28 14 Q42 28 56 14 V28 Z' fill='none' stroke='%23D9A85C' stroke-width='1.6'/><circle cx='28' cy='13' r='2.2' fill='%23D9A85C'/></svg>");
  }
  .fretwork-jade{
    background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='56' height='28' viewBox='0 0 56 28'><path d='M0 28 V14 Q14 0 28 14 Q42 28 56 14 V28 Z' fill='none' stroke='%235C7A6B' stroke-width='1.6'/><circle cx='28' cy='13' r='2.2' fill='%235C7A6B'/></svg>");
  }

  /* ===== Navigation ===== */
  nav{
    position: sticky;
    top:0;
    z-index: 100;
    background: rgba(62,43,35,0.96);
    backdrop-filter: blur(6px);
    color: var(--paper);
  }
  .nav-inner{
    max-width: 1100px;
    margin:0 auto;
    display:flex;
    align-items:center;
    justify-content: space-between;
    padding: 14px 24px;
  }
  .nav-brand{
    font-family:'Noto Serif Thai', serif;
    font-weight:700;
    font-size: 1.25rem;
    color: var(--gold);
    letter-spacing: 0.5px;
    display:flex;
    align-items:center;
    gap:8px;
  }
  .nav-brand .mark{
    width: 26px; height: 26px;
    border: 1.6px solid var(--gold);
    border-radius: 50% 50% 50% 0;
    transform: rotate(45deg);
    display:inline-block;
  }
  .nav-links{
    display:flex;
    gap: 28px;
    list-style:none;
    font-size: 0.92rem;
    font-weight:500;
  }
  .nav-links a{
    position:relative;
    padding: 4px 2px;
    color: var(--cream-2);
    transition: color .25s;
  }
  .nav-links a:hover{ color: var(--gold); }
  .nav-links a::after{
    content:'';
    position:absolute;
    left:0; bottom:-3px;
    width:0%; height:2px;
    background: var(--gold);
    transition: width .25s;
  }
  .nav-links a:hover::after{ width:100%; }
  .nav-toggle{ display:none; }

  @media (max-width: 760px){
    .nav-links{
      position: fixed;
      top: 62px; right: 0;
      flex-direction: column;
      background: var(--teak);
      width: 220px;
      padding: 18px 24px;
      gap: 18px;
      transform: translateX(110%);
      transition: transform .3s ease;
      box-shadow: -6px 0 18px rgba(0,0,0,0.25);
    }
    .nav-links.open{ transform: translateX(0); }
    .nav-toggle{
      display:flex;
      flex-direction:column;
      gap:5px;
      cursor:pointer;
      background:none;
      border:none;
      padding: 6px;
    }
    .nav-toggle span{
      width: 22px; height: 2px;
      background: var(--gold);
      display:block;
    }
  }

  /* ===== Hero ===== */
  .hero{
    position: relative;
    min-height: 92vh;
    display:flex;
    flex-direction: column;
    align-items:center;
    justify-content:center;
    text-align:center;
    overflow:hidden;
    background:
      radial-gradient(ellipse at top, rgba(217,168,92,0.18), transparent 60%),
      linear-gradient(180deg, var(--cream) 0%, var(--cream-2) 100%);
    padding: 60px 24px 40px;
  }
  .hero-pattern{
    position:absolute;
    inset:0;
    opacity:0.5;
    background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='120' height='120'><g fill='none' stroke='%233E2B23' stroke-opacity='0.06' stroke-width='1.2'><path d='M0 60 Q30 20 60 60 Q90 100 120 60'/><path d='M0 0 V120 M120 0 V120'/></g></svg>");
    background-size: 120px 120px;
    pointer-events:none;
  }
  .hero-content{
    position:relative;
    max-width: 760px;
    z-index:2;
    animation: riseIn 1s ease both;
  }
  @keyframes riseIn{
    from{ opacity:0; transform: translateY(24px); }
    to{ opacity:1; transform: translateY(0); }
  }
  .hero-eyebrow{
    font-size: 0.85rem;
    letter-spacing: 3px;
    color: var(--terracotta-dark);
    font-weight:600;
    margin-bottom: 18px;
    text-transform: uppercase;
  }
  .hero h1{
    font-size: clamp(2.6rem, 7vw, 4.6rem);
    line-height: 1.15;
    font-weight:700;
    margin-bottom: 20px;
  }
  .hero h1 span{ color: var(--terracotta); }
  .hero p.lede{
    font-size: 1.15rem;
    color: rgba(42,32,24,0.78);
    max-width: 560px;
    margin: 0 auto 36px;
  }
  .hero-meta{
    display:flex;
    flex-wrap:wrap;
    gap: 14px 30px;
    justify-content:center;
    font-size: 0.92rem;
    color: var(--jade-dark);
    font-weight:500;
  }
  .hero-meta span{ display:flex; align-items:center; gap:8px;}
  .hero-meta b{ color: var(--teak); }
  .hero-scroll{
    position: relative;
    z-index: 2;
    margin-top: 36px;
    font-size: 0.8rem;
    color: var(--terracotta-dark);
    letter-spacing:1px;
    animation: bob 2s ease-in-out infinite;
  }
  @keyframes bob{ 0%,100%{transform:translateY(0);} 50%{transform:translateY(8px);} }

  /* ===== Section shells ===== */
  section{ padding: 90px 24px; position:relative; }
  .section-inner{ max-width: 1100px; margin: 0 auto; }

  .section-head{
    margin-bottom: 50px;
    max-width: 680px;
  }
  .section-eyebrow{
    font-size: 0.82rem;
    letter-spacing: 2.5px;
    text-transform: uppercase;
    color: var(--terracotta-dark);
    font-weight: 700;
    margin-bottom: 14px;
    display:flex;
    align-items:center;
    gap: 10px;
  }
  .section-eyebrow .num{
    font-family:'Noto Serif Thai', serif;
    background: var(--teak);
    color: var(--gold);
    width: 30px; height:30px;
    border-radius:50%;
    display:inline-flex;
    align-items:center;
    justify-content:center;
    font-size: 0.85rem;
  }
  .section-head h2{
    font-size: clamp(1.9rem, 4vw, 2.6rem);
    margin-bottom: 14px;
  }
  .section-head p{
    color: rgba(42,32,24,0.72);
    font-size: 1.04rem;
  }

  /* alternating section backgrounds */
  #history{ background: var(--paper); }
  #places{ background: var(--cream); }
  #life{ background: var(--paper); }
  #culture{ background: var(--cream); }
  #food{ background: var(--paper); }

  /* ===== History layout ===== */
  .history-grid{
    display:grid;
    grid-template-columns: 1.1fr 1fr;
    gap: 50px;
    align-items:start;
  }
  .history-text p{ margin-bottom: 20px; color: rgba(42,32,24,0.88); }
  .history-text strong{ color: var(--terracotta-dark); }

  .timeline{
    border-left: 2px solid var(--line);
    padding-left: 26px;
    display:flex;
    flex-direction:column;
    gap: 26px;
  }
  .timeline-item{ position:relative; }
  .timeline-item::before{
    content:'';
    position:absolute;
    left:-32px; top:4px;
    width:11px; height:11px;
    border-radius:50%;
    background: var(--terracotta);
    border: 2px solid var(--paper);
    box-shadow: 0 0 0 2px var(--terracotta);
  }
  .timeline-item .yr{
    font-family:'Noto Serif Thai',serif;
    font-weight:700;
    color: var(--teak);
    font-size: 1.05rem;
  }
  .timeline-item p{ color: rgba(42,32,24,0.75); font-size: 0.95rem; margin-top:4px;}

  .history-figure{
    margin-top: 36px;
    border-radius: 4px;
    overflow:hidden;
    border: 1px solid var(--line);
  }
  .history-figure img{ width:100%; }
  .figcap{
    background: var(--teak);
    color: var(--cream-2);
    font-size: 0.82rem;
    padding: 10px 16px;
  }

  /* ===== Places: card grid ===== */
  .places-grid{
    display:grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 28px;
  }
  .place-card{
    background: var(--paper);
    border: 1px solid var(--line);
    border-radius: 6px;
    overflow:hidden;
    transition: transform .3s, box-shadow .3s;
  }
  .place-card:hover{
    transform: translateY(-6px);
    box-shadow: 0 14px 30px rgba(62,43,35,0.14);
  }
  .place-card .imgwrap{
    aspect-ratio: 4/3;
    overflow:hidden;
    position:relative;
  }
  .place-card .imgwrap img{
    width:100%; height:100%; object-fit:cover;
    transition: transform .5s;
  }
  .place-card:hover .imgwrap img{ transform: scale(1.06); }
  .place-tag{
    position:absolute; top:12px; left:12px;
    background: rgba(62,43,35,0.85);
    color: var(--gold);
    font-size: 0.72rem;
    padding: 5px 10px;
    border-radius: 100px;
    letter-spacing: 0.5px;
  }
  .place-card .body{ padding: 20px 22px 24px; }
  .place-card h3{ font-size: 1.18rem; margin-bottom: 8px; }
  .place-card p{ color: rgba(42,32,24,0.72); font-size: 0.93rem; }

  /* ===== Life section ===== */
  .life-wrap{
    display:grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    align-items:center;
  }
  .life-figure{ border-radius: 6px; overflow:hidden; border:1px solid var(--line); }
  .life-list{ display:flex; flex-direction:column; gap: 22px; }
  .life-item{ display:flex; gap:16px; }
  .life-icon{
    flex-shrink:0;
    width: 44px; height:44px;
    border-radius: 50%;
    background: var(--jade);
    color: var(--paper);
    display:flex; align-items:center; justify-content:center;
    font-family:'Noto Serif Thai',serif;
    font-weight:700;
  }
  .life-item h4{ font-size: 1.05rem; margin-bottom:4px; }
  .life-item p{ color: rgba(42,32,24,0.74); font-size: 0.95rem; }

  /* ===== Culture section ===== */
  .culture-grid{
    display:grid;
    grid-template-columns: 1fr 1fr;
    gap: 36px;
  }
  .culture-card{
    background: var(--paper);
    border-left: 4px solid var(--terracotta);
    padding: 28px 30px;
    border-radius: 4px;
  }
  .culture-card h3{ font-size: 1.2rem; margin-bottom: 10px; }
  .culture-card p{ color: rgba(42,32,24,0.76); font-size: 0.96rem; }
  .culture-quote{
    grid-column: 1 / -1;
    background: var(--teak);
    color: var(--cream-2);
    padding: 40px 44px;
    border-radius: 6px;
    font-family:'Noto Serif Thai',serif;
    font-size: 1.25rem;
    line-height:1.7;
    position:relative;
  }
  .culture-quote::before{
    content:'“';
    font-size: 4rem;
    color: var(--gold);
    position:absolute;
    top: -6px; left: 20px;
    font-family: Georgia, serif;
  }
  .culture-quote span{
    display:block;
    margin-top:14px;
    font-family:'IBM Plex Sans Thai',sans-serif;
    font-size: 0.85rem;
    color: var(--gold);
  }

  /* ===== Food section ===== */
  .food-grid{
    display:grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 30px;
  }
  .food-card{
    display:grid;
    grid-template-columns: 130px 1fr;
    gap: 20px;
    background: var(--cream);
    border: 1px solid var(--line);
    border-radius: 8px;
    padding: 16px;
    align-items:center;
  }
  .food-card .imgwrap{
    width:130px; height:130px;
    border-radius: 6px;
    overflow:hidden;
  }
  .food-card img{ width:100%; height:100%; object-fit:cover; }
  .food-card h3{ font-size: 1.08rem; margin-bottom:6px; }
  .food-card p{ font-size: 0.9rem; color: rgba(42,32,24,0.72); }

  .food-feature{
    margin-top: 50px;
    display:grid;
    grid-template-columns: 1fr 1fr;
    gap: 40px;
    align-items:center;
    background: var(--teak);
    border-radius: 10px;
    overflow:hidden;
  }
  .food-feature .imgwrap{ height: 100%; min-height: 280px; }
  .food-feature img{ width:100%; height:100%; object-fit:cover; }
  .food-feature .txt{ padding: 36px 40px; color: var(--cream-2); }
  .food-feature h3{ color: var(--gold); font-size: 1.4rem; margin-bottom:14px; }
  .food-feature p{ font-size: 0.97rem; opacity: 0.9; }

  /* ===== Source notes ===== */
  .source-note{
    margin-top: 40px;
    padding-top: 22px;
    border-top: 1px dashed var(--line);
    font-size: 0.82rem;
    color: rgba(42,32,24,0.55);
    line-height: 1.7;
  }
  .source-note b{ color: var(--terracotta-dark); }

  /* ===== Footer ===== */
  footer{
    background: var(--teak);
    color: var(--cream-2);
    padding: 60px 24px 30px;
  }
  .footer-inner{
    max-width: 1100px;
    margin: 0 auto;
    display:grid;
    grid-template-columns: 1.3fr 1fr 1fr;
    gap: 40px;
  }
  footer h4{ color: var(--gold); font-size: 1.1rem; margin-bottom: 14px; }
  footer p, footer li{ font-size: 0.9rem; opacity: 0.85; }
  footer ul{ list-style:none; display:flex; flex-direction:column; gap:8px; }
  .footer-bottom{
    max-width:1100px; margin: 40px auto 0;
    border-top: 1px solid rgba(242,232,217,0.15);
    padding-top: 20px;
    font-size: 0.8rem;
    opacity:0.6;
    text-align:center;
  }

  /* ===== Responsive ===== */
  @media (max-width: 900px){
    .history-grid, .life-wrap, .culture-grid{ grid-template-columns: 1fr; }
    .places-grid{ grid-template-columns: repeat(2,1fr); }
    .food-grid{ grid-template-columns: 1fr; }
    .food-feature{ grid-template-columns: 1fr; }
    .food-feature .imgwrap{ min-height: 200px; }
    .footer-inner{ grid-template-columns: 1fr; }
  }
  @media (max-width: 600px){
    .places-grid{ grid-template-columns: 1fr; }
    section{ padding: 64px 18px; }
    .food-card{ grid-template-columns: 90px 1fr; }
    .food-card .imgwrap{ width:90px; height:90px; }
  }

  /* skip link / focus visibility */
  a:focus-visible, button:focus-visible{
    outline: 2px solid var(--terracotta);
    outline-offset: 3px;
  }
  @media (prefers-reduced-motion: reduce){
    *{ animation: none !important; transition: none !important; }
  }
</style>
</head>
<body>

<nav>
  <div class="nav-inner">
    <a href="#top" class="nav-brand"><span class="mark"></span> ปากแพรกบ้านเรา</a>
    <button class="nav-toggle" id="navToggle" aria-label="เปิดเมนู"><span></span><span></span><span></span></button>
    <ul class="nav-links" id="navLinks">
      <li><a href="#history">ประวัติความเป็นมา</a></li>
      <li><a href="#places">สถานที่สำคัญ</a></li>
      <li><a href="#life">วิถีชีวิต</a></li>
      <li><a href="#culture">วัฒนธรรม</a></li>
      <li><a href="#food">อาหารท้องถิ่น</a></li>
    </ul>
  </div>
</nav>

<header class="hero" id="top">
  <div class="hero-pattern"></div>
  <div class="hero-content">
    <div class="hero-eyebrow">ตำบลปากแพรก · อำเภอเมือง · จังหวัดกาญจนบุรี</div>
    <h1>ปากแพรก<span>บ้านเรา</span></h1>
    <p class="lede">เรื่องราวกว่า 180 ปีของชุมชนการค้าเก่าแก่ริมกำแพงเมืองกาญจนบุรี
      จุดที่แม่น้ำแควใหญ่และแควน้อยมาบรรจบกัน ก่อเกิดเป็นแม่น้ำแม่กลอง</p>
    <div class="hero-meta">
      <span>🏛️ <b>ก่อตั้ง</b> พ.ศ. 2374</span>
      <span>🌊 <b>ตั้งอยู่ที่</b> จุดบรรจบแม่น้ำ 3 สาย</span>
      <span>🏘️ <b>ชุมชน</b> เก่าแก่ที่สุดของกาญจนบุรี</span>
    </div>
  </div>
  <div class="hero-scroll">เลื่อนลงเพื่อเริ่มเดินทาง ↓</div>
</header>

<div class="fretwork fretwork-gold"></div>

<!-- ================= ประวัติความเป็นมา ================= -->
<section id="history">
  <div class="section-inner">
    <div class="section-head">
      <div class="section-eyebrow"><span class="num">1</span> ที่มาของชื่อและเรื่องราว</div>
      <h2>ประวัติความเป็นมา</h2>
      <p>จากทางแยกของสายน้ำ สู่ย่านการค้าที่เก่าแก่ที่สุดของเมืองกาญจนบุรี</p>
    </div>

    <div class="history-grid">
      <div class="history-text">
        <p>
          ชื่อ <strong>“ปากแพรก”</strong> เพี้ยนมาจากคำในภาษาจีนว่า “ปากเผ็ก” ซึ่งแปลว่า “ทางแยก”
          เพราะบริเวณนี้เป็นจุดที่แม่น้ำแควน้อยและแม่น้ำแควใหญ่ไหลมาสบกัน เกิดเป็นแม่น้ำแม่กลอง
          ก่อนจะไหลลงสู่อ่าวไทยที่จังหวัดสมุทรสงคราม ทำให้บริเวณนี้กลายเป็นทางแยกของสายน้ำถึง 3 สาย
          ในเอกสารภาษาพม่าเรียกที่นี่ว่า “เมี้ยโส่ง” หมายถึงแม่น้ำที่มาสบกัน
        </p>
        <p>
          ชุมชนปากแพรก หรือที่คนท้องถิ่นเรียกว่า “ชุมชนบ้านเหนือ” ก่อตั้งขึ้นในยุคที่มีการสร้างเมืองกาญจนบุรีขึ้นใหม่
          สมัยพระบาทสมเด็จพระนั่งเกล้าเจ้าอยู่หัว รัชกาลที่ 3 เมื่อราว พ.ศ. 2374 โดยมีชาวจีนและชาวญวนอพยพมาตั้งรกราก
          เพื่อค้าขายริมแม่น้ำ จนกลายเป็นชุมชนเมืองที่เก่าแก่ที่สุดของกาญจนบุรี มีอายุกว่า 180 ปี
        </p>
        <p>
          ตลอดแนวถนนปากแพรกซึ่งทอดยาวขนานไปกับกำแพงเมืองเก่าและแม่น้ำแควใหญ่ ยังเป็น
          <strong>ถนนคอนกรีตสายแรกของเมืองกาญจนบุรี</strong> และมีเรื่องราวทางประวัติศาสตร์ที่เชื่อมโยงกับ
          ช่วงสงครามโลกครั้งที่ 2 รวมถึงเป็นถิ่นกำเนิดของบุคคลสำคัญหลายท่านของประเทศ
        </p>
      </div>

      <div>
        <div class="timeline">
          <div class="timeline-item">
            <div class="yr">พ.ศ. 2374</div>
            <p>รัชกาลที่ 3 โปรดให้ย้ายเมืองกาญจนบุรีจากท่าเสาเขาชนไก่มาตั้งใหม่ที่ปากแพรก ชาวจีนและญวนเริ่มเข้ามาตั้งรกรากค้าขาย</p>
          </div>
          <div class="timeline-item">
            <div class="yr">รัชกาลที่ 4–6</div>
            <p>ยุคทองของย่านการค้า เกิดบ้านเรือนสถาปัตยกรรมตะวันออกผสมตะวันตกและแบบชิโน-ยูโรเปียนเรียงรายตลอดถนน</p>
          </div>
          <div class="timeline-item">
            <div class="yr">สงครามโลกครั้งที่ 2</div>
            <p>ชุมชนปากแพรกมีบทบาทช่วยเหลือเชลยศึก โดยมีนายบุญผ่อง สิริเวชชะพันธ์ เป็นผู้นำในการให้ความช่วยเหลือ</p>
          </div>
          <div class="timeline-item">
            <div class="yr">ปัจจุบัน</div>
            <p>ถนนปากแพรกฟื้นฟูเป็น “ถนนคนเดินปากแพรก” จัดทุกเย็นวันเสาร์ สืบสานวิถีชุมชนให้คนรุ่นใหม่ได้เรียนรู้</p>
          </div>
        </div>

        <div class="history-figure">
          <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/0a/Wat_Tham_Khao_Pun_2.jpg/640px-Wat_Tham_Khao_Pun_2.jpg" alt="ภาพประกอบเมืองกาญจนบุรี" onerror="this.parentElement.style.display='none'">
          <div class="figcap">ภูมิทัศน์ริมแม่น้ำแควที่หล่อเลี้ยงชุมชนปากแพรกมากว่า 180 ปี</div>
        </div>
      </div>
    </div>

    <div class="source-note">
      <b>แหล่งที่มา:</b> ฐานข้อมูลชุมชน ศูนย์มานุษยวิทยาสิรินธร (wikicommunity.sac.or.th/community/833) ·
      เทศบาลเมืองกาญจนบุรี (ww2.kanchanaburi.go.th) · ฐานข้อมูลท้องถิ่นกาญจนบุรี–สุพรรณบุรี มหาวิทยาลัยราชภัฏกาญจนบุรี (rlocal.kru.ac.th)
    </div>
  </div>
</section>

<div class="fretwork fretwork-jade"></div>

<!-- ================= สถานที่สำคัญ ================= -->
<section id="places">
  <div class="section-inner">
    <div class="section-head">
      <div class="section-eyebrow"><span class="num">2</span> เดินสำรวจย่านเก่า</div>
      <h2>สถานที่สำคัญ</h2>
      <p>ร่องรอยสถาปัตยกรรมและศาสนสถานที่ยังคงยืนหยัดอยู่บนถนนปากแพรกจนถึงทุกวันนี้</p>
    </div>

    <div class="places-grid">
      <div class="place-card">
        <div class="imgwrap">
          <span class="place-tag">ศาสนสถาน</span>
          <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3a/Wat_Tewasangkharam.jpg/640px-Wat_Tewasangkharam.jpg" alt="วัดเทวสังฆาราม" onerror="this.src='https://upload.wikimedia.org/wikipedia/commons/thumb/0/0a/Wat_Tham_Khao_Pun_2.jpg/640px-Wat_Tham_Khao_Pun_2.jpg'">
        </div>
        <div class="body">
          <h3>วัดเทวสังฆาราม</h3>
          <p>ศาสนสถานประจำชุมชน ตั้งอยู่ต้นถนนปากแพรกฝั่งทิศเหนือ มีภาพจิตรกรรมฝาผนังเล่าพุทธประวัติในพระอุโบสถหลังเก่า และยังคงมีตราสัญลักษณ์คณะราษฎรประดับหน้าบัน ซึ่งหาดูได้ยากในปัจจุบัน</p>
        </div>
      </div>

      <div class="place-card">
        <div class="imgwrap">
          <span class="place-tag">บ้านประวัติศาสตร์</span>
          <img src="https://images.unsplash.com/photo-1577128816855-3c34c0a08f31?w=640&q=80" alt="บ้านเรือนสถาปัตยกรรมชิโน-ยูโรเปียน">
        </div>
        <div class="body">
          <h3>บ้านสิทธิสังข์</h3>
          <p>บ้านสถาปัตยกรรมชิโน-ยูโรเปียน สร้างเมื่อ พ.ศ. 2463 ใช้สีทาบ้านที่ผลิตเองจากดินทุ่งนาคราชผสมน้ำข้าวเหนียว ปัจจุบันแปลงเป็นร้านกาแฟร่วมสมัยที่ยังคงกลิ่นอายของอดีต</p>
        </div>
      </div>

      <div class="place-card">
        <div class="imgwrap">
          <span class="place-tag">ย่านการค้า</span>
          <img src="https://images.unsplash.com/photo-1528181304800-259b08848526?w=640&q=80" alt="ถนนคนเดินปากแพรกยามค่ำ">
        </div>
        <div class="body">
          <h3>ถนนคนเดินปากแพรก</h3>
          <p>จัดขึ้นทุกเย็นวันเสาร์ เวลา 16.00–21.00 น. ตลอดแนวถนนปากแพรก เป็นพื้นที่ที่คนในชุมชนร่วมกันฟื้นฟูจากความภาคภูมิใจในถนนเก่าแก่อายุกว่า 177 ปี</p>
        </div>
      </div>

      <div class="place-card">
        <div class="imgwrap">
          <span class="place-tag">บ้านประวัติศาสตร์</span>
          <img src="https://images.unsplash.com/photo-1600585152220-90363fe7e115?w=640&q=80" alt="โรงแรมเก่าแก่ในชุมชนปากแพรก">
        </div>
        <div class="body">
          <h3>สุมิตราคาร</h3>
          <p>โรงแรมแห่งแรกของเมืองกาญจนบุรี สร้างเมื่อ พ.ศ. 2480 เป็นตึกแถวครึ่งตึกครึ่งไม้ 5 คูหา เคยเป็นที่พักของพ่อค้าไม้จากทองผาภูมิและสังขละบุรี</p>
        </div>
      </div>

      <div class="place-card">
        <div class="imgwrap">
          <span class="place-tag">กำแพงเมือง</span>
          <img src="https://images.unsplash.com/photo-1563492065599-3520f775eeed?w=640&q=80" alt="กำแพงเมืองกาญจนบุรี">
        </div>
        <div class="body">
          <h3>กำแพงเมืองกาญจนบุรี</h3>
          <p>แนวกำแพงเมืองเก่าที่ถนนปากแพรกทอดยาวขนานไปด้วย เป็นหลักฐานของการสร้างเมืองกาญจนบุรีขึ้นใหม่ในสมัยรัชกาลที่ 3 เมื่อ พ.ศ. 2374</p>
        </div>
      </div>

      <div class="place-card">
        <div class="imgwrap">
          <span class="place-tag">จุดบรรจบแม่น้ำ</span>
          <img src="https://images.unsplash.com/photo-1544986581905-58cf3c9c9d2c?w=640&q=80" alt="แม่น้ำแควใหญ่และแควน้อยที่ปากแพรก">
        </div>
        <div class="body">
          <h3>จุดบรรจบแม่น้ำสามสาย</h3>
          <p>บริเวณที่แม่น้ำแควน้อยและแควใหญ่ไหลมาบรรจบกันเกิดเป็นแม่น้ำแม่กลอง คือที่มาของชื่อ “ปากแพรก” และเป็นจุดยุทธศาสตร์สำคัญในการตั้งเมือง</p>
        </div>
      </div>
    </div>

    <div class="source-note">
      <b>แหล่งที่มา:</b> ฐานข้อมูลชุมชน ศูนย์มานุษยวิทยาสิรินธร (wikicommunity.sac.or.th/community/833) ·
      กองจัดการสิ่งแวดล้อมธรรมชาติและศิลปกรรม สำนักงานนโยบายและแผนทรัพยากรธรรมชาติและสิ่งแวดล้อม (culturalenvi.onep.go.th)
    </div>
  </div>
</section>

<div class="fretwork fretwork-gold"></div>

<!-- ================= วิถีชีวิต ================= -->
<section id="life">
  <div class="section-inner">
    <div class="section-head">
      <div class="section-eyebrow"><span class="num">3</span> ชีวิตประจำวันของคนในย่าน</div>
      <h2>วิถีชีวิต</h2>
      <p>จากครอบครัวพ่อค้าเรือยาสู่ลูกหลานที่ยังอาศัยและทำมาค้าขายอยู่ในบ้านเดิม</p>
    </div>

    <div class="life-wrap">
      <div class="life-figure">
        <img src="https://images.unsplash.com/photo-1509356843151-3e7d96241e11?w=700&q=80" alt="วิถีชีวิตชุมชนริมน้ำ">
      </div>

      <div class="life-list">
        <div class="life-item">
          <div class="life-icon">家</div>
          <div>
            <h4>บ้านที่เป็นทั้งที่อยู่และร้านค้า</h4>
            <p>บ้านเดี่ยวบนถนนปากแพรกมักเป็นบ้านของคหบดีที่ใช้พักอาศัยควบคู่กับการค้าขาย ส่วนห้องแถวสองฟากถนนใช้เป็นร้านค้าของครอบครัวรุ่นต่อรุ่น</p>
          </div>
        </div>
        <div class="life-item">
          <div class="life-icon">茶</div>
          <div>
            <h4>เศรษฐกิจยาสูบและเรือล่อง</h4>
            <p>ในอดีตชาวจีนและญวนยึดอาชีพค้าขายเป็นหลัก โดยมีระบบพ่อค้ายาสูบสามระดับ ตั้งแต่พ่อค้าท้องถิ่น พ่อค้าเรือล่อง จนถึงพ่อค้าส่งออกในกรุงเทพฯ</p>
          </div>
        </div>
        <div class="life-item">
          <div class="life-icon">水</div>
          <div>
            <h4>ผูกพันกับสายน้ำ</h4>
            <p>เพราะตั้งอยู่บนจุดบรรจบของแม่น้ำสามสาย การเดินทางและการค้าในอดีตจึงพึ่งพาเรือเป็นหลัก สายน้ำหล่อเลี้ยงทั้งเศรษฐกิจและชีวิตประจำวันของชุมชน</p>
          </div>
        </div>
        <div class="life-item">
          <div class="life-icon">市</div>
          <div>
            <h4>จากวันธรรมดาสู่ค่ำคืนวันเสาร์</h4>
            <p>วันธรรมดาถนนปากแพรกเงียบสงบเหมือนตรอกเก่าทั่วไป แต่ทุกเย็นวันเสาร์ ลูกหลานในชุมชนจะนำอาหาร ของขาย และการแสดงออกมาให้ผู้มาเยือนได้สัมผัสวิถีดั้งเดิม</p>
          </div>
        </div>
      </div>
    </div>

    <div class="source-note">
      <b>แหล่งที่มา:</b> ฐานข้อมูลท้องถิ่นกาญจนบุรี–สุพรรณบุรี มหาวิทยาลัยราชภัฏกาญจนบุรี (rlocal.kru.ac.th) ·
      ฐานข้อมูลชุมชน ศูนย์มานุษยวิทยาสิรินธร (wikicommunity.sac.or.th/community/833)
    </div>
  </div>
</section>

<div class="fretwork fretwork-jade"></div>

<!-- ================= วัฒนธรรม ================= -->
<section id="culture">
  <div class="section-inner">
    <div class="section-head">
      <div class="section-eyebrow"><span class="num">4</span> ความหลากหลายที่หลอมรวมกัน</div>
      <h2>วัฒนธรรม</h2>
      <p>การผสมผสานของวัฒนธรรมจีน ญวน และไทยที่สะท้อนผ่านศาสนสถาน สถาปัตยกรรม และเรื่องราวบุคคลสำคัญ</p>
    </div>

    <div class="culture-grid">
      <div class="culture-card">
        <h3>สถาปัตยกรรมตะวันออกผสมตะวันตก</h3>
        <p>บ้านเรือนในชุมชนปากแพรกสร้างด้วยภูมิปัญญาแบบชิโน-ยูโรเปียน หลังคาทรงปั้นหยา หน้าจั่วประดับปูนปั้น ช่องลมฉลุลาย สะท้อนการผสมผสานฝีมือช่างจีนกับรูปแบบตะวันตกที่เข้ามาในยุครัชกาลที่ 4-6</p>
      </div>
      <div class="culture-card">
        <h3>วัดเทวสังฆาราม ศูนย์รวมจิตใจ</h3>
        <p>วัดประจำชุมชนที่มีอายุกว่า 200 ปี เป็นทั้งศาสนสถานและพื้นที่บันทึกประวัติศาสตร์การเมือง ผ่านตราสัญลักษณ์คณะราษฎรที่ยังหลงเหลืออยู่บนหน้าบันพระอุโบสถ</p>
      </div>
      <div class="culture-card">
        <h3>วีรบุรุษสงครามโลกครั้งที่ 2</h3>
        <p>นายบุญผ่อง สิริเวชชะพันธ์ อดีตนายกเทศมนตรีเมืองกาญจนบุรี ช่วยเหลือเชลยศึกฝ่ายสัมพันธมิตรด้วยยา อาหาร และข่าวสารตลอดสงคราม จนได้รับเครื่องราชอิสริยาภรณ์จากต่างประเทศ</p>
      </div>
      <div class="culture-card">
        <h3>ถิ่นกำเนิดสมเด็จพระสังฆราช</h3>
        <p>สมเด็จพระญาณสังวร สมเด็จพระสังฆราชพระองค์ที่ 19 ทรงประสูติและทรงใช้ชีวิตในวัยเยาว์ที่ย่านปากแพรกแห่งนี้ก่อนทรงบรรพชา</p>
      </div>

      <div class="culture-quote">
        ถนนเก่าเล่าเรื่องเมืองกาญจน์ — ที่ซึ่งเสน่ห์อันเก่าแก่ของอดีตยังคงปรากฏให้เห็นอย่างแจ่มชัดบนสองฟากฝั่งถนนในปัจจุบัน
        <span>แรงบันดาลใจจากโครงการ “ถนนคนเดิน 177 ปีปากแพรก”</span>
      </div>
    </div>

    <div class="source-note">
      <b>แหล่งที่มา:</b> ฐานข้อมูลชุมชน ศูนย์มานุษยวิทยาสิรินธร (wikicommunity.sac.or.th/community/833) ·
      เว็บไซต์ ReadTheCloud “ปากแพรก” โดย กนิษฐ์ วิเศษสิงห์ (อ้างอิงผ่านฐานข้อมูล สศร.)
    </div>
  </div>
</section>

<div class="fretwork fretwork-gold"></div>

<!-- ================= อาหารท้องถิ่น ================= -->
<section id="food">
  <div class="section-inner">
    <div class="section-head">
      <div class="section-eyebrow"><span class="num">5</span> รสชาติแห่งความทรงจำ</div>
      <h2>อาหารท้องถิ่น</h2>
      <p>ของกินที่สืบทอดมาจากครัวชาวจีนและญวน หาชิมได้ในถนนคนเดินปากแพรกทุกค่ำคืนวันเสาร์</p>
    </div>

    <div class="food-grid">
      <div class="food-card">
        <div class="imgwrap">
          <img src="https://images.unsplash.com/photo-1585032226651-759b368d7246?w=300&q=80" alt="ก๋วยเตี๋ยวเนื้อน้ำใส">
        </div>
        <div>
          <h3>ก๋วยเตี๋ยวเนื้อน้ำใส</h3>
          <p>เมนูที่สืบทอดจากครัวชาวจีนในย่านปากแพรก น้ำซุปใสกลมกล่อม เคี่ยวจากเนื้อวัวเป็นชั่วโมง เป็นของขึ้นชื่อที่หลายร้านในชุมชนยังคงสูตรดั้งเดิมไว้</p>
        </div>
      </div>

      <div class="food-card">
        <div class="imgwrap">
          <img src="https://images.unsplash.com/photo-1591814468924-caf88d1232e1?w=300&q=80" alt="ขนมเก่าแก่หากินยาก">
        </div>
        <div>
          <h3>ขนมเก่าแก่หากินยาก</h3>
          <p>ขนมพื้นเมืองที่ทำตามภูมิปัญญารุ่นยายรุ่นย่า ปัจจุบันหาชิมได้ยากขึ้นทุกวัน แต่ยังมีให้เลือกในถนนคนเดินปากแพรกทุกเย็นวันเสาร์</p>
        </div>
      </div>

      <div class="food-card">
        <div class="imgwrap">
          <img src="https://images.unsplash.com/photo-1559847844-5315695dadae?w=300&q=80" alt="อาหารพื้นเมืองริมน้ำ">
        </div>
        <div>
          <h3>อาหารพื้นเมืองริมน้ำ</h3>
          <p>เมนูที่ใช้ปลาและวัตถุดิบจากแม่น้ำแควเป็นหลัก สะท้อนวิถีชีวิตของชุมชนที่ผูกพันกับสายน้ำมาตั้งแต่ก่อตั้งเมือง</p>
        </div>
      </div>

      <div class="food-card">
        <div class="imgwrap">
          <img src="https://images.unsplash.com/photo-1559314809-0d155014e29e?w=300&q=80" alt="ของว่างถนนคนเดิน">
        </div>
        <div>
          <h3>ของกินเล่นยามเย็น</h3>
          <p>ตลอดแนวถนนคนเดินปากแพรกเต็มไปด้วยแผงขายของกินเล่น ทั้งของทอด ของหวาน และเครื่องดื่มพื้นบ้านให้คนเดินเล่นได้แวะชิม</p>
        </div>
      </div>
    </div>

    <div class="food-feature">
      <div class="imgwrap">
        <img src="https://images.unsplash.com/photo-1555126634-323283e090fa?w=700&q=80" alt="ถนนคนเดินปากแพรกยามค่ำคืน">
      </div>
      <div class="txt">
        <h3>ถนนคนเดินปากแพรก: ตลาดแห่งรสชาติและความทรงจำ</h3>
        <p>ทุกเย็นวันเสาร์ เวลา 16.00–21.00 น. ถนนปากแพรกจะคึกคักไปด้วยร้านอาหารท้องถิ่น ขนมพื้นเมือง และการแสดงของคนในชุมชน เป็นพื้นที่ที่ลูกหลานเจ้าของบ้านเก่านำสูตรอาหารที่สืบทอดมาหลายชั่วอายุคนออกมาให้นักท่องเที่ยวและคนในจังหวัดได้ลิ้มลอง พร้อมกับได้เรียนรู้เรื่องราวของย่านการค้าที่เก่าแก่ที่สุดของกาญจนบุรีไปพร้อมกัน</p>
      </div>
    </div>

    <div class="source-note">
      <b>แหล่งที่มา:</b> การท่องเที่ยวแห่งประเทศไทย (thai.tourismthailand.org) ·
      ฐานข้อมูลชุมชน ศูนย์มานุษยวิทยาสิรินธร (wikicommunity.sac.or.th/community/833)
    </div>
  </div>
</section>

<footer>
  <div class="footer-inner">
    <div>
      <h4>ปากแพรกบ้านเรา</h4>
      <p>เว็บไซต์เพื่อการเรียนรู้ จัดทำขึ้นเพื่อให้นักเรียนและผู้สนใจได้รู้จักชุมชนปากแพรก ย่านการค้าเก่าแก่ที่สุดของจังหวัดกาญจนบุรี ผ่านประวัติศาสตร์ สถานที่ วิถีชีวิต วัฒนธรรม และอาหารท้องถิ่น</p>
    </div>
    <div>
      <h4>หัวข้อในเว็บไซต์</h4>
      <ul>
        <li><a href="#history">ประวัติความเป็นมา</a></li>
        <li><a href="#places">สถานที่สำคัญ</a></li>
        <li><a href="#life">วิถีชีวิต</a></li>
        <li><a href="#culture">วัฒนธรรม</a></li>
        <li><a href="#food">อาหารท้องถิ่น</a></li>
      </ul>
    </div>
    <div>
      <h4>แหล่งอ้างอิงหลัก</h4>
      <ul>
        <li>ศูนย์มานุษยวิทยาสิรินธร (sac.or.th)</li>
        <li>เทศบาลเมืองกาญจนบุรี</li>
        <li>มหาวิทยาลัยราชภัฏกาญจนบุรี</li>
        <li>การท่องเที่ยวแห่งประเทศไทย</li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">จัดทำเพื่อการศึกษา · ข้อมูลรวบรวมจากแหล่งอ้างอิงที่ระบุไว้ในแต่ละหัวข้อ</div>
</footer>

<script>
  const navToggle = document.getElementById('navToggle');
  const navLinks = document.getElementById('navLinks');
  navToggle.addEventListener('click', () => navLinks.classList.toggle('open'));
  navLinks.querySelectorAll('a').forEach(a => a.addEventListener('click', () => navLinks.classList.remove('open')));
</script>

</body>
</html>
