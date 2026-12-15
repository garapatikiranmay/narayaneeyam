<!DOCTYPE html>
<html lang="te">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>శ్రీమన్నారాయణీయం - Sriman Narayaneeyam</title>
  <style>
    :root {
      --bg-color: #F4EFE6;
      --card-bg: #FFFDF9;
      --text-color: #1A1A1A;
      --accent-color: #8B0000;
      --sub-accent: #1B5E20;
      --btn-bg: #4F46E5;
      --border-color: #E2D5C1;
      --sloka-size: 18px;
    }
    body.dark-mode {
      --bg-color: #121212;
      --card-bg: #1E1E24;
      --text-color: #F1F5F9;
      --accent-color: #F59E0B;
      --sub-accent: #4ADE80;
      --btn-bg: #6366F1;
      --border-color: #334155;
    }
    * {
      box-sizing: border-box;
    }
    body {
      font-family: 'Noto Sans Telugu', sans-serif;
      background-color: var(--bg-color);
      color: var(--text-color);
      margin: 0;
      padding: 0;
      transition: background-color 0.2s, color 0.2s;
    }
    .top-bar {
      position: sticky;
      top: 0;
      z-index: 100;
      background-color: var(--card-bg);
      border-bottom: 1px solid var(--border-color);
      padding: 8px 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 6px rgba(0,0,0,0.06);
    }
    .top-left {
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .back-btn {
      background-color: var(--bg-color);
      color: var(--accent-color);
      border: 1px solid var(--border-color);
      border-radius: 8px;
      padding: 6px 10px;
      font-size: 15px;
      font-weight: bold;
      cursor: pointer;
    }
    .top-title {
      font-size: 18px;
      font-weight: bold;
      color: var(--accent-color);
    }
    .top-subtitle {
      font-size: 12px;
      opacity: 0.85;
    }
    .controls {
      display: flex;
      gap: 6px;
      align-items: center;
    }
    .btn-tool {
      background-color: var(--bg-color);
      color: var(--text-color);
      border: 1px solid var(--border-color);
      border-radius: 8px;
      padding: 6px 10px;
      font-size: 15px;
      font-weight: bold;
      cursor: pointer;
    }
    /* 1. హోమ్ స్క్రీన్ */
    #homeScreen {
      height: calc(100vh - 54px);
      height: calc(100dvh - 54px);
      background: linear-gradient(to bottom, #4A2B18 0%, #2C160A 100%);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      align-items: center;
      padding: 8px 12px 12px 12px;
      gap: 8px;
      overflow: hidden;
    }
    .hero-img-wrap {
      flex: 1;
      min-height: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      width: 100%;
    }
    .hero-img-wrap img {
      max-width: 100%;
      max-height: 100%;
      width: auto;
      height: auto;
      object-fit: contain;
      border-radius: 14px;
      border: 2px solid #E5B94C;
      box-shadow: 0 6px 20px rgba(0,0,0,0.55);
    }
    .launch-card {
      flex-shrink: 0;
      width: 100%;
      max-width: 440px;
      background-color: rgba(255, 253, 249, 0.98);
      border: 2px solid #E5B94C;
      border-radius: 16px;
      padding: 10px 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      box-shadow: 0 6px 20px rgba(0,0,0,0.45);
    }
    body.dark-mode .launch-card {
      background-color: rgba(30, 30, 36, 0.98);
    }
    .launch-info {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .book-icon {
      font-size: 24px;
      background-color: var(--bg-color);
      padding: 7px;
      border-radius: 10px;
      border: 1px solid var(--border-color);
    }
    .launch-title-en {
      font-size: 17px;
      font-weight: bold;
      color: var(--text-color);
    }
    .launch-title-te {
      font-size: 15px;
      font-weight: bold;
      color: var(--accent-color);
      margin-top: 1px;
    }
    .open-btn {
      background-color: var(--btn-bg);
      color: #FFFFFF;
      border: none;
      border-radius: 12px;
      padding: 10px 20px;
      font-size: 17px;
      font-weight: bold;
      cursor: pointer;
      white-space: nowrap;
      box-shadow: 0 4px 10px rgba(79, 70, 229, 0.35);
    }
    /* 2. దశకాల జాబితా (Index Screen) */
    #indexScreen {
      display: none;
      padding: 16px 12px 40px 12px;
      max-width: 680px;
      margin: 0 auto;
    }
    .index-header {
      text-align: center;
      font-size: 20px;
      font-weight: bold;
      color: var(--accent-color);
      margin-bottom: 14px;
    }
    .dasakam-item {
      background-color: var(--card-bg);
      border: 1px solid var(--border-color);
      border-left: 5px solid var(--accent-color);
      border-radius: 12px;
      padding: 14px 16px;
      margin-bottom: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      cursor: pointer;
      box-shadow: 0 2px 6px rgba(0,0,0,0.05);
    }
    .dasakam-num {
      font-size: 14px;
      font-weight: bold;
      color: var(--sub-accent);
      margin-bottom: 3px;
    }
    .dasakam-name {
      font-size: 18px;
      font-weight: bold;
      color: var(--text-color);
    }
    .dasakam-chandas {
      font-size: 13px;
      opacity: 0.8;
      margin-top: 3px;
    }
    .read-pill {
      background-color: var(--btn-bg);
      color: #FFFFFF;
      padding: 8px 14px;
      border-radius: 10px;
      font-size: 15px;
      font-weight: bold;
      white-space: nowrap;
    }
    /* 3. దశకం రీడింగ్ స్క్రీన్ */
    .reading-screen {
      display: none;
      padding-bottom: 40px;
    }
    .container {
      max-width: 720px;
      margin: 14px auto;
      padding: 0 10px;
    }
    .card {
      background-color: var(--card-bg);
      border: 1px solid var(--border-color);
      border-radius: 14px;
      padding: 16px 14px;
      margin-bottom: 14px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.04);
      width: 100%;
    }
    .skandha-tag {
      color: var(--sub-accent);
      font-size: 15px;
      font-weight: bold;
      text-align: center;
      margin-bottom: 6px;
    }
    .main-heading {
      font-size: 20px;
      font-weight: bold;
      color: var(--accent-color);
      text-align: center;
      margin: 0 0 4px 0;
    }
    .chandas-heading {
      font-size: 16px;
      color: var(--sub-accent);
      font-weight: bold;
      text-align: center;
      margin-bottom: 14px;
    }
    .play-btn {
      width: 100%;
      background-color: var(--btn-bg);
      color: #FFFFFF;
      border: none;
      border-radius: 10px;
      padding: 12px;
      font-size: 18px;
      font-weight: bold;
      cursor: pointer;
      margin-bottom: 10px;
    }
    audio {
      width: 100%;
      margin-top: 4px;
    }
    .sloka-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
      padding-bottom: 8px;
      border-bottom: 1px dashed var(--border-color);
    }
    .sloka-badge {
      color: var(--accent-color);
      font-size: 16px;
      font-weight: bold;
    }
    .sloka-play-btn {
      background-color: var(--btn-bg);
      color: #FFFFFF;
      border: none;
      border-radius: 18px;
      padding: 5px 14px;
      font-size: 14px;
      font-weight: bold;
      cursor: pointer;
    }
    .sloka-book {
      font-size: var(--sloka-size);
      line-height: 1.85;
      font-weight: bold;
      margin: 0;
    }
    .pada {
      display: block;
      margin-bottom: 4px;
      word-wrap: break-word;
      overflow-wrap: break-word;
    }
    .namah-line {
      margin-top: 10px;
      font-size: var(--sloka-size);
      font-weight: bold;
      color: var(--accent-color);
    }
    .ending-card {
      background-color: var(--card-bg);
      border: 2px solid #E5B94C;
      border-radius: 14px;
      padding: 18px 14px;
      margin: 20px 0 10px 0;
      text-align: center;
      font-size: 19px;
      line-height: 1.7;
      font-weight: bold;
      color: var(--accent-color);
      box-shadow: 0 3px 10px rgba(0,0,0,0.06);
    }
    .nav-bottom {
      display: flex;
      justify-content: space-between;
      gap: 10px;
      margin-top: 14px;
    }
    .nav-bottom button {
      flex: 1;
      background-color: var(--card-bg);
      color: var(--accent-color);
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 12px;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <div class="top-bar">
    <div class="top-left">
      <button class="back-btn" id="backBtn" onclick="handleBack()" style="display:none;">← వెనుకకు</button>
      <div>
        <div class="top-title">శ్రీమన్నారాయణీయం</div>
        <div class="top-subtitle" id="topSub">మేల్పత్తూర్ నారాయణ భట్టాద్రి</div>
      </div>
    </div>
    <div class="controls">
      <button class="btn-tool" id="sizeMinus" onclick="changeSize(-1.5)" style="display:none;">A-</button>
      <button class="btn-tool" id="sizePlus" onclick="changeSize(1.5)" style="display:none;">A+</button>
      <button class="btn-tool" onclick="toggleDark()">🌙</button>
    </div>
  </div>

  <!-- 1. హోమ్ స్క్రీన్ -->
  <div id="homeScreen">
    <div class="hero-img-wrap">
      <img src="1797354449565.png" alt="శ్రీమన్నారాయణీయం - గురువాయూరప్ప స్వామివారు">
    </div>
    <div class="launch-card">
      <div class="launch-info">
        <div class="book-icon">📖</div>
        <div>
          <div class="launch-title-en">Narayaneeyam</div>
          <div class="launch-title-te">నారాయణీయం (100 దశకాలు)</div>
        </div>
      </div>
      <button class="open-btn" onclick="openIndex()">Open</button>
    </div>
  </div>

  <!-- 2. దశకాల జాబితా స్క్రీన్ -->
  <div id="indexScreen">
    <div class="index-header">ప్రథమస్కంధ పరిచ్ఛేదః — దశకాల జాబితా</div>

    <div class="dasakam-item" onclick="openDasakam(1)">
      <div>
        <div class="dasakam-num">దశకం 1 • ప్రథమదశకమ్</div>
        <div class="dasakam-name">భగవతః స్వరూపం మాహాత్మ్యం</div>
        <div class="dasakam-chandas">ఛందః – స్రగ్ధరా (10 శ్లోకాలు)</div>
      </div>
      <div class="read-pill">చదవండి ▶</div>
    </div>

    <div class="dasakam-item" onclick="openDasakam(2)">
      <div>
        <div class="dasakam-num">దశకం 2 • ద్వితీయదశకమ్</div>
        <div class="dasakam-name">రూపమాధుర్యమ్, భక్తిమహత్త్వం</div>
        <div class="dasakam-chandas">ఛందః – శార్దూల విక్రీడితా (10 శ్లోకాలు)</div>
      </div>
      <div class="read-pill">చదవండి ▶</div>
    </div>
  </div>

  <!-- 3A. ఒకటవ దశకం రీడింగ్ స్క్రీన్ -->
  <div id="dasakam1Screen" class="reading-screen">
    <div class="container">
      <div class="card">
        <div class="skandha-tag">ప్రథమస్కంధ పరిచ్ఛేదః</div>
        <h1 class="main-heading">1. అథ ప్రథమదశకమ్ – భగవతః స్వరూపం మాహాత్మ్యం</h1>
        <div class="chandas-heading">(ఛందః – స్రగ్ధరా)</div>
        <button class="play-btn" id="mainPlayBtn-1" onclick="toggleFullAudio(1)">▶ పూర్తి దశకం వినండి</button>
        <audio id="player-1" controls>
          <source src="Dasaka 1.m4a" type="audio/mp4">
          మీ బ్రౌజర్ ఆడియోకు సపోర్ట్ చేయడం లేదు.
        </audio>
      </div>

      <div class="card">
        <div class="sloka-header">
          <span class="sloka-badge">శ్లోకం 1</span>
          <button class="sloka-play-btn" id="btn-1-1" onclick="playSloka(1, 1)">▶ Play</button>
        </div>
        <div class="sloka-book">
          <span class="pada">సాంద్రానందావబోధాత్మకమనుపమితం కాలదేశావధిభ్యాం</span>
          <span class="pada">నిర్ముక్తం నిత్యముక్తం నిగమశతసహస్రేణ నిర్భాస్యమానమ్ |</span>
          <span class="pada">అస్పష్టం దృష్టమాత్రే పునరురు పురుషార్థాత్మకం బ్రహ్మతత్త్వం</span>
          <span class="pada">తత్తావద్భాతి సాక్షాత్ గురుపవనపురే హంత భాగ్యం జనానామ్ || 1 ||</span>
        </div>
        <div class="namah-line">విశ్వస్మై నమః</div>
      </div>

      <div class="card">
        <div class="sloka-header">
          <span class="sloka-badge">శ్లోకం 2</span>
          <button class="sloka-play-btn" id="btn-1-2" onclick="playSloka(1, 2)">▶ Play</button>
        </div>
        <div class="sloka-book">
          <span class="pada">ఏవం దుర్లభ్యవస్తున్యపి సులభతయా హస్తలబ్ధే యదన్యత్</span>
          <span class="pada">తన్వా వాచా ధియా వా భజతి బత జనః(హ) క్షుద్రతైవ స్ఫుటేయమ్ |</span>
          <span class="pada">ఏతే తావద్వయం తు స్థిరతరమనసా విశ్వపీడాపహత్యై</span>
          <span class="pada">నిశ్శేషాత్మానమేనం గురుపవనపురాధీశమేవాశ్రయామః || 2 ||</span>
        </div>
        <div class="namah-line">విష్ణవే నమః</div>
      </div>

      <div class="card">
        <div class="sloka-header">
          <span class="sloka-badge">శ్లోకం 3</span>
          <button class="sloka-play-btn" id="btn-1-3" onclick="playSloka(1, 3)">▶ Play</button>
        </div>
        <div class="sloka-book">
          <span class="pada">సత్త్వం యత్తత్పరాభ్యామ్ అపరికలనతో నిర్మలం తేన తావత్</span>
          <span class="pada">భూతైర్భూతేంద్రియైస్తే వపురితి బహుశః శ్రూయతే వ్యాసవాక్యమ్ |</span>
          <span class="pada">తత్-స్వచ్ఛత్వాత్ యదచ్ఛాదితపరసుఖచిద్గర్భ నిర్భాసరూపం</span>
          <span class="pada">తస్మిన్ ధన్యా రమంతే శ్రుతిమతిమధురే సుగ్రహే విగ్రహే తే || 3 ||</span>
        </div>
        <div class="namah-line">వషట్కారాయ నమః</div>
      </div>

      <div class="card">
        <div class="sloka-header">
          <span class="sloka-badge">శ్లోకం 4</span>
          <button class="sloka-play-btn" id="btn-1-4" onclick="playSloka(1, 4)">▶ Play</button>
        </div>
        <div class="sloka-book">
          <span class="pada">నిష్కంపే నిత్యపూర్ణే నిరవధిపరమానందపీయూషరూపే</span>
          <span class="pada">నిర్లీనానేకముక్తావళిసుభగతమే నిర్మలబ్రహ్మసింధౌ |</span>
          <span class="pada">కల్లోలోల్లాసతుల్యం ఖలు విమలతరం సత్త్వమాహుస్తదాత్మా</span>
          <span class="pada">కస్మాన్నో నిష్కళస్త్వం సకల ఇతి వచః త్వత్కలాస్వేవ భూమన్ || 4 ||</span>
        </div>
        <div class="namah-line">భూతభవ్యభవత్ప్రభవే నమః</div>
      </div>

      <div class="card">
        <div class="sloka-header">
          <span class="sloka-badge">శ్లోకం 5</span>
          <button class="sloka-play-btn" id="btn-1-5" onclick="playSloka(1, 5)">▶ Play</button>
        </div>
        <div class="sloka-book">
          <span class="pada">నిర్-వ్యాపారోఽపి నిష్కారణమజ! భజసే యత్-క్రియామీక్షణాఖ్యాం</span>
          <span class="pada">తేనైవోదేతి లీనా ప్రకృతిరసతికల్పాపి కల్పాదికాలే |</span>
          <span class="pada">తస్యాస్సంశుద్ధమంశం కమపి తమతిరోధాయకం సత్త్వరూపం</span>
          <span class="pada">సత్త్వం ధృత్వా దధాసి స్వమహిమవిభవాకుంఠ! వైకుంఠ! రూపమ్ || 5 ||</span>
        </div>
        <div class="namah-line">భూతకృతే నమః</div>
      </div>

      <div class="card">
        <div class="sloka-header">
          <span class="sloka-badge">శ్లోకం 6</span>
          <button class="sloka-play-btn" id="btn-1-6" onclick="playSloka(1, 6)">▶ Play</button>
        </div>
        <div class="sloka-book">
          <span class="pada">తత్తే ప్రత్యగ్ర ధారాధర లలిత కలాయావలీ కేలికారం</span>
          <span class="pada">లావణ్యస్యైకసారం సుకృతిజనదృశాం పూర్ణపుణ్యావతారమ్ |</span>
          <span class="pada">లక్ష్మీనిశ్శంకలీలానిలయనమమృతస్యందసందోహమంతః-</span>
          <span class="pada">సించత్-సంచింతకానాం వపురనుకలయే మారుతాగారనాథ! || 6 ||</span>
        </div>
        <div class="namah-line">భూతభృతే నమః</div>
      </div>

      <div class="card">
        <div class="sloka-header">
          <span class="sloka-badge">శ్లోకం 7</span>
          <button class="sloka-play-btn" id="btn-1-7" onclick="playSloka(1, 7)">▶ Play</button>
        </div>
        <div class="sloka-book">
          <span class="pada">కష్టా తే సృష్టిచేష్టా బహుతరభవఖేదావహా జీవభాజామ్</span>
          <span class="pada">ఇత్యేవం పూర్వమాలోచితమజిత! మయా నైవమద్యాభిజానే |</span>
          <span class="pada">నోచేజ్జీవాః కథం వా మధురతరమిదం త్వద్వపుశ్చిద్రసార్-ద్రం</span>
          <span class="pada">నేత్రైః శ్రోత్రైశ్చ పీత్వా పరమరససుధాంభోధిపూరే రమేరన్ || 7 ||</span>
        </div>
        <div class="namah-line">భావాయ నమః</div>
      </div>

      <div class="card">
        <div class="sloka-header">
          <span class="sloka-badge">శ్లోకం 8</span>
          <button class="sloka-play-btn" id="btn-1-8" onclick="playSloka(1, 8)">▶ Play</button>
        </div>
        <div class="sloka-book">
          <span class="pada">నమ్రాణాం సన్నిధత్తే సతతమపి పురస్తైరనభ్యర్థితానపి</span>
          <span class="pada">అర్థాన్ కామానజస్రం వితరతి పరమానందసాంద్రాం గతిం చ |</span>
          <span class="pada">ఇత్థం నిశ్శేషలభ్యో నిరవధికఫలః పారిజాతో హరే! త్వం</span>
          <span class="pada">క్షుద్రం తం శక్రవాటీద్రుమమభిలషతి వ్యర్థమర్థివ్రజోఽయమ్ || 8 ||</span>
        </div>
        <div class="namah-line">భూతాత్మనే నమః</div>
      </div>

      <div class="card">
        <div class="sloka-header">
          <span class="sloka-badge">శ్లోకం 9</span>
          <button class="sloka-play-btn" id="btn-1-9" onclick="playSloka(1, 9)">▶ Play</button>
        </div>
        <div class="sloka-book">
          <span class="pada">కారుణ్యాత్కామమన్యం దదతి ఖలు పరే స్వాత్మదస్త్వం విశేషాత్</span>
          <span class="pada">ఐశ్వర్యాదీశతేఽన్యే జగతి పరజనే స్వాత్మనో పీశ్వరస్త్వమ్ |</span>
          <span class="pada">త్వయ్యుచ్చైరారమంతి ప్రతిపదమధురే చేతనాః స్ఫీతభాగ్యాః</span>
          <span class="pada">త్వం చాత్మారామ ఏవేత్యతులగుణగణాధార! శౌరే! నమస్తే || 9 ||</span>
        </div>
        <div class="namah-line">భూతభావనాయ నమః</div>
      </div>

      <div class="card">
        <div class="sloka-header">
          <span class="sloka-badge">శ్లోకం 10</span>
          <button class="sloka-play-btn" id="btn-1-10" onclick="playSloka(1, 10)">▶ Play</button>
        </div>
        <div class="sloka-book">
          <span class="pada">ఐశ్వర్యం శంకరాదీశ్వరవినియమనం విశ్వతేజోహరాణాం</span>
          <span class="pada">తేజస్సంహారి వీర్యం విమలమపి యశో నిస్పృహైశ్చోపగీతమ్ |</span>
          <span class="pada">అంగాసంగా సదా శ్రీరఖిలవిదసి న క్వాపి తే సంగవార్తా</span>
          <span class="pada">తద్వాతాగారవాసిన్! మురహర! భగవచ్ఛబ్దముఖ్యాశ్రయోసి || 10 ||</span>
        </div>
        <div class="namah-line">పూతాత్మనే నమః</div>
      </div>

      <div class="ending-card">
        గోపికా జీవన స్మరణం గోవిందా గోవిందా నారాయణ అఖిల గురో భగవన్ నమస్తే
      </div>

      <div class="nav-bottom">
        <button onclick="openIndex()">☰ దశకాల జాబితా</button>
        <button onclick="openDasakam(2)">2వ దశకం →</button>
      </div>
    </div>
  </div>

  <!-- 3B. రెండవ దశకం రీడింగ్ స్క్రీన్ -->
  <div id="dasakam2Screen" class="reading-screen">
    <div class="container">
      <div class="card">
        <div class="skandha-tag"> ప్రథమస్కంద పరిచ్ఛేదః</div>
        <h1 class="main-heading">2. అథ ద్వితీయదశకమ్ – రూపమాధుర్యమ్, భక్తిమహత్త్వం</h1>
        <div class="chandas-heading">(ఛందః – శార్దూల విక్రీడితా)</div>
        <button class="play-btn" id="mainPlayBtn-2" onclick="toggleFullAudio(2)">▶ పూర్తి దశకం వినండి</button>
        <audio id="player-2" controls>
          <source src="D2.m4a" type="audio/mp4">
          మీ బ్రౌజర్ ఆడియోకు సపోర్ట్ చేయడం లేదు.
        </audio>
      </div>

      <div class="card">
        <div class="sloka-header">
          <span class="sloka-badge">శ్లోకం 1</span>
          <button class="sloka-play-btn" id="btn-2-1" onclick="playSloka(2, 1)">▶ Play</button>
        </div>
        <div class="sloka-book">
          <span class="pada">సూర్యస్పర్ధికిరీటమూర్ధ్వతిలక ప్రోద్భాసిఫాలాంతరం</span>
          <span class="pada">కారుణ్యాకులనేత్రమార్ద్రహసితోల్లాసం సునాసాపుటమ్ |</span>
          <span class="pada">గండోద్యన్మకరాభకుండలయుగం కంఠోజ్జ్వలత్కౌస్తుభం</span>
          <span class="pada">త్వద్రూపం వనమాల్యహారపటలశ్రీవత్సదీప్రం భజే || 1 ||</span>
        </div>
        <div class="namah-line">పరమాత్మనే నమః</div>
      </div>

      <div class="card">
        <div class="sloka-header">
          <span class="sloka-badge">శ్లోకం 2</span>
          <button class="sloka-play-btn" id="btn-2-2" onclick="playSloka(2, 2)">▶ Play</button>
        </div>
        <div class="sloka-book">
          <span class="pada">కేయూ
