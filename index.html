<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>公開鍵暗号ラボ|高校情報Ⅰ 体験教材</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=M+PLUS+Rounded+1c:wght@700;800&family=Noto+Sans+JP:wght@400;500;700&family=IBM+Plex+Mono:wght@500;600&display=swap" rel="stylesheet">
<style>
:root{
  --paper:#EDF1F6;
  --ink:#182B45;
  --ink-soft:rgba(24,43,69,.62);
  --line:rgba(24,43,69,.16);
  --card:#FFFFFF;
  --pub:#B45309;      /* 公開鍵:アンバー */
  --pub-bg:#FCF0D8;
  --pub-line:#E5C987;
  --priv:#0F766E;     /* 秘密鍵:ティール */
  --priv-bg:#DDF2EF;
  --priv-line:#9BD4CD;
  --eve:#5B6472;      /* 盗聴者:グレー */
  --eve-bg:#E8EBEF;
  --accent:#B4232A;   /* 計算結果の強調 */
  --mono:'IBM Plex Mono',ui-monospace,monospace;
  --disp:'M PLUS Rounded 1c','Noto Sans JP',sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  color:var(--ink);
  background-color:var(--paper);
  background-image:
    linear-gradient(rgba(24,43,69,.05) 1px,transparent 1px),
    linear-gradient(90deg,rgba(24,43,69,.05) 1px,transparent 1px);
  background-size:28px 28px;
  font-family:'Noto Sans JP',sans-serif;
  font-size:16px;line-height:1.75;
}
.wrap{max-width:960px;margin:0 auto;padding:0 20px 80px}
a{color:inherit}
button{font-family:inherit;cursor:pointer}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px;border-radius:4px}

/* ============ ヘッダー ============ */
header{padding:56px 0 8px}
.eyebrow{
  display:inline-block;font-size:.8rem;font-weight:700;letter-spacing:.14em;
  color:var(--ink);background:var(--card);border:1.5px solid var(--line);
  border-radius:999px;padding:4px 14px;margin-bottom:18px;
}
h1{
  font-family:var(--disp);font-weight:800;
  font-size:clamp(2.1rem,5.4vw,3.3rem);line-height:1.2;letter-spacing:.02em;
}
h1 .kanji{color:var(--accent)}
.lead{margin-top:14px;max-width:640px;color:var(--ink-soft);font-weight:500}

/* ============ 共通鍵 vs 公開鍵 ============ */
.compare{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin:36px 0 0}
@media(max-width:700px){.compare{grid-template-columns:1fr}}
.cmp{
  background:var(--card);border:1.5px solid var(--line);border-radius:14px;
  padding:20px 22px;
}
.cmp h3{font-family:var(--disp);font-size:1.05rem;margin-bottom:8px}
.cmp .tag{font-size:.72rem;font-weight:700;letter-spacing:.1em;border-radius:4px;padding:2px 8px;margin-left:8px;vertical-align:2px}
.cmp.bad .tag{background:var(--eve-bg);color:var(--eve)}
.cmp.good .tag{background:var(--priv-bg);color:var(--priv)}
.cmp p{font-size:.92rem;color:var(--ink-soft)}

/* ============ 通信路フロー図(シグネチャ) ============ */
.flowbox{
  margin:26px 0 0;background:var(--card);border:1.5px solid var(--line);
  border-radius:14px;padding:22px 18px 18px;position:relative;overflow:hidden;
}
.flowbox .cap{
  position:absolute;top:12px;left:20px;font-size:.74rem;font-weight:700;
  letter-spacing:.12em;color:var(--ink-soft);
}
.flow{
  margin-top:34px;display:flex;align-items:stretch;gap:6px;flex-wrap:nowrap;
}
.node{
  flex:1;min-width:0;border:1.5px solid var(--line);border-radius:10px;
  padding:10px 8px;text-align:center;background:#FAFBFC;
  display:flex;flex-direction:column;justify-content:center;gap:2px;
}
.node .who{font-family:var(--disp);font-weight:700;font-size:.86rem;white-space:nowrap}
.node .val{font-family:var(--mono);font-size:.82rem;font-weight:600;color:var(--ink-soft);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.node.pub{background:var(--pub-bg);border-color:var(--pub-line)}
.node.pub .who{color:var(--pub)}
.node.priv{background:var(--priv-bg);border-color:var(--priv-line)}
.node.priv .who{color:var(--priv)}
.node.wire{background:var(--eve-bg);border-color:var(--line);position:relative}
.node.wire .eve-line{font-size:.72rem;color:var(--eve);font-weight:700}
.arrow{
  align-self:center;flex:0 0 auto;color:var(--ink-soft);
  font-family:var(--mono);font-weight:600;font-size:.9rem;
}
.track{position:relative;height:0}
.dot{
  position:absolute;top:-11px;left:0;width:14px;height:14px;border-radius:50%;
  background:var(--accent);box-shadow:0 0 0 3px rgba(180,35,42,.18);
  opacity:0;pointer-events:none;
}
.dot.run{opacity:1;transition:left 1.4s cubic-bezier(.4,0,.6,1)}
@media(max-width:760px){
  .flow{flex-wrap:wrap}
  .arrow{display:none}
  .node{flex:1 1 44%}
}

/* ============ ステップ共通 ============ */
.steps{margin-top:52px;display:flex;flex-direction:column;gap:26px}
.step{
  background:var(--card);border:1.5px solid var(--line);border-radius:16px;
  overflow:hidden;position:relative;scroll-margin-top:24px;
}
.step-head{
  display:flex;align-items:center;gap:14px;
  padding:16px 24px;border-bottom:1.5px solid var(--line);
  background:linear-gradient(rgba(24,43,69,.02),transparent);
}
.step-no{
  flex:0 0 auto;width:40px;height:40px;border-radius:50%;
  background:var(--ink);color:#fff;display:flex;align-items:center;justify-content:center;
  font-family:var(--disp);font-weight:800;font-size:1.05rem;
}
.step-head h2{font-family:var(--disp);font-weight:800;font-size:1.28rem;line-height:1.3}
.step-head .sub{display:block;font-family:'Noto Sans JP';font-weight:500;font-size:.82rem;color:var(--ink-soft)}
.step-body{padding:22px 24px 26px}
.note{font-size:.85rem;color:var(--ink-soft);margin-top:14px}
.note b{color:var(--ink)}

/* 鍵ロック */
.locked-overlay .gate{
  display:none;
}
.step.locked .gate{
  display:flex;align-items:center;justify-content:center;gap:8px;
  padding:26px;margin:0 24px 24px;border:1.5px dashed var(--line);
  border-radius:12px;color:var(--ink-soft);font-weight:700;font-size:.92rem;
}
.step.locked .live{display:none}

/* 素数チップ */
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:8px}
.prime{
  min-width:46px;padding:8px 12px;border-radius:10px;border:1.5px solid var(--line);
  background:#fff;font-family:var(--mono);font-weight:600;font-size:1.05rem;color:var(--ink);
  transition:transform .08s ease,background .12s ease,border-color .12s ease;
}
.prime:hover{transform:translateY(-2px)}
.prime[aria-pressed="true"]{background:var(--ink);color:#fff;border-color:var(--ink)}
.slot-label{font-size:.82rem;font-weight:700;margin-top:16px;color:var(--ink-soft)}
.slot-label .mark{display:inline-block;width:10px;height:10px;border-radius:3px;margin-right:6px;vertical-align:0}
.mark.p{background:var(--pub)}
.mark.q{background:var(--priv)}

.action{
  display:inline-flex;align-items:center;gap:8px;margin-top:20px;
  background:var(--ink);color:#fff;border:none;border-radius:10px;
  padding:12px 26px;font-family:var(--disp);font-weight:700;font-size:1rem;
  transition:transform .08s ease,opacity .12s ease;
}
.action:hover{transform:translateY(-2px)}
.action:disabled{opacity:.4;cursor:not-allowed;transform:none}
.action.ghost{background:transparent;color:var(--ink);border:1.5px solid var(--line)}
.err{margin-top:12px;font-size:.88rem;font-weight:700;color:var(--accent)}

/* 計算ノート */
.calc{
  margin-top:22px;border:1.5px solid var(--line);border-radius:12px;overflow:hidden;
}
.calc .calc-title{
  padding:8px 16px;font-size:.76rem;font-weight:700;letter-spacing:.12em;
  color:var(--ink-soft);border-bottom:1.5px solid var(--line);background:#FAFBFC;
}
.calc ul{list-style:none}
.calc li{
  padding:10px 16px;font-family:var(--mono);font-size:.95rem;font-weight:500;
  border-bottom:1px dashed var(--line);overflow-wrap:anywhere;
}
.calc li:last-child{border-bottom:none}
.calc li .why{
  display:inline-block;margin-left:10px;font-family:'Noto Sans JP';
  font-size:.74rem;font-weight:700;border-radius:4px;padding:1px 8px;vertical-align:1px;
}
.calc li.pub{background:var(--pub-bg)}
.calc li.pub .why{background:#fff;color:var(--pub)}
.calc li.priv{background:var(--priv-bg)}
.calc li.priv .why{background:#fff;color:var(--priv)}
.calc li.ok{color:var(--priv);font-weight:600}

/* 鍵チップ */
.keyrow{display:flex;gap:14px;flex-wrap:wrap;margin-top:18px}
.keychip{
  flex:1 1 240px;border-radius:12px;padding:14px 16px;border:1.5px solid;
  display:flex;gap:12px;align-items:flex-start;
}
.keychip svg{flex:0 0 auto;margin-top:4px}
.keychip.pub{background:var(--pub-bg);border-color:var(--pub-line)}
.keychip.pub .ktitle{color:var(--pub)}
.keychip.priv{background:var(--priv-bg);border-color:var(--priv-line)}
.keychip.priv .ktitle{color:var(--priv)}
.ktitle{font-family:var(--disp);font-weight:800;font-size:.92rem}
.kval{font-family:var(--mono);font-size:.88rem;font-weight:600;overflow-wrap:anywhere}
.kuse{font-size:.76rem;color:var(--ink-soft);font-weight:500}

/* STEP2 入力 */
.field{display:flex;gap:10px;align-items:center;flex-wrap:wrap;margin-top:14px}
.field label{font-weight:700;font-size:.9rem}
.field input[type=number]{
  width:130px;padding:10px 12px;border:1.5px solid var(--line);border-radius:10px;
  font-family:var(--mono);font-size:1.05rem;font-weight:600;color:var(--ink);background:#fff;
}
.range-hint{font-size:.8rem;color:var(--ink-soft)}

.result{
  margin-top:18px;border-radius:12px;padding:16px 18px;
  background:#FAFBFC;border:1.5px solid var(--line);
  font-family:var(--mono);font-size:1rem;font-weight:600;overflow-wrap:anywhere;
}
.result .big{font-size:1.18rem;color:var(--accent)}
.result .plain{font-family:'Noto Sans JP';font-weight:500;font-size:.9rem;color:var(--ink-soft);display:block;margin-top:6px}

/* イブ */
.knowledge{
  display:flex;gap:10px;flex-wrap:wrap;margin-top:14px;
}
.kchip{
  background:var(--eve-bg);border:1.5px solid var(--line);border-radius:8px;
  padding:6px 14px;font-family:var(--mono);font-weight:600;font-size:.92rem;
}
.kchip .lbl{font-family:'Noto Sans JP';font-size:.7rem;font-weight:700;color:var(--eve);display:block;letter-spacing:.08em}
.attack{
  margin-top:20px;border:1.5px solid var(--line);border-radius:12px;padding:18px 20px;
}
.attack h3{font-family:var(--disp);font-size:1rem;display:flex;align-items:center;gap:10px}
.attack h3 .no{
  width:26px;height:26px;border-radius:50%;background:var(--eve);color:#fff;
  display:inline-flex;align-items:center;justify-content:center;
  font-size:.82rem;flex:0 0 auto;
}
.attack .out{margin-top:12px;font-size:.92rem}
.attack .out .mono{font-family:var(--mono);font-weight:600;overflow-wrap:anywhere}
.verdict{font-weight:700;margin-top:6px}
.verdict.fail{color:var(--accent)}
.verdict.win{color:var(--priv)}
.counter{
  font-family:var(--mono);font-weight:600;font-size:1.3rem;color:var(--ink);
  background:#FAFBFC;border:1.5px solid var(--line);border-radius:10px;
  padding:10px 16px;display:inline-block;margin-top:12px;min-width:260px;
}
.speedbar{margin-top:22px;border:1.5px solid var(--line);border-radius:12px;overflow:hidden}
.speedbar .row{
  display:flex;align-items:center;gap:14px;padding:12px 16px;
  border-bottom:1px dashed var(--line);font-size:.9rem;
}
.speedbar .row:last-child{border-bottom:none}
.speedbar .bar{height:14px;border-radius:7px;background:var(--eve);opacity:.85;flex:0 0 auto}
.speedbar .row .lbl{flex:0 0 190px;font-weight:700}
.speedbar .row .time{font-family:var(--mono);font-weight:600}

/* 素因数分解チャレンジ */
.lvls{display:flex;flex-wrap:wrap;gap:8px;margin-top:14px}
.lvl{
  border:1.5px solid var(--line);background:#fff;border-radius:10px;
  padding:9px 14px;font-family:var(--mono);font-weight:600;font-size:.92rem;color:var(--ink);
  transition:transform .08s ease;
}
.lvl:hover:not(:disabled){transform:translateY(-2px);border-color:var(--ink)}
.lvl:disabled{opacity:.4;cursor:not-allowed}
.runner{margin-top:16px;border:1.5px solid var(--line);border-radius:12px;padding:16px 18px;background:#FAFBFC}
.runner .nline{font-family:var(--mono);font-weight:600;overflow-wrap:anywhere;font-size:.95rem}
.rstat{display:flex;gap:10px;flex-wrap:wrap;margin-top:12px}
.rstat .kchip{flex:0 0 auto}
.stop{
  margin-top:14px;background:var(--accent);color:#fff;border:none;border-radius:8px;
  padding:8px 20px;font-weight:700;font-size:.9rem;
}
.stop:hover{opacity:.88}
.chart{margin-top:20px;border:1.5px solid var(--line);border-radius:12px;padding:14px 16px;background:#fff}
.chart h4{font-size:.78rem;font-weight:700;letter-spacing:.1em;color:var(--ink-soft);margin-bottom:10px}
.crow{display:flex;align-items:center;gap:10px;margin:7px 0;font-size:.85rem}
.crow .clabel{flex:0 0 128px;font-weight:700;font-family:var(--mono)}
.crow .cbar-area{flex:1;position:relative;height:16px;background:#FAFBFC;border:1px solid var(--line);border-radius:4px;min-width:60px}
.crow .cbar{position:absolute;left:0;top:0;bottom:0;border-radius:3px;background:var(--eve)}
.crow .cbar.eta{
  background:repeating-linear-gradient(45deg,var(--eve),var(--eve) 5px,transparent 5px,transparent 9px);
  border:1.5px dashed var(--eve);box-sizing:border-box;
}
.crow .ctime{flex:0 0 auto;font-family:var(--mono);font-weight:600;min-width:96px}
.chart .axisnote{font-size:.74rem;color:var(--ink-soft);margin-top:10px}
.eta-card{margin-top:20px;border:1.5px solid var(--pub-line);background:var(--pub-bg);border-radius:12px;padding:16px 18px}
.eta-card .etabig{font-family:var(--mono);font-weight:600;font-size:1.15rem;color:var(--pub);overflow-wrap:anywhere}
.eta-card p{font-size:.85rem;margin-top:8px}
.eta-card .calc{margin-top:14px;background:#fff}
.calc li.plain .why{color:var(--ink-soft)}

/* まとめ */
.summary{
  background:var(--ink);color:#F3F6FA;border-radius:16px;padding:30px 28px;margin-top:26px;
}
.summary h2{font-family:var(--disp);font-weight:800;font-size:1.35rem;margin-bottom:14px}
.summary li{margin:8px 0 8px 18px;font-size:.95rem}
.summary .mark-pub{color:#F5C66B;font-weight:700}
.summary .mark-priv{color:#7CD9CE;font-weight:700}
.summary .sig-note{
  margin-top:16px;border-top:1px solid rgba(243,246,250,.25);padding-top:14px;
  font-size:.88rem;color:rgba(243,246,250,.8);
}
footer{margin-top:40px;text-align:center;font-size:.8rem;color:var(--ink-soft)}

@media (prefers-reduced-motion:reduce){
  *{transition:none!important;animation:none!important}
  .dot{display:none}
}
</style>
</head>
<body>
<div class="wrap">

<header>
  <span class="eyebrow">高校情報Ⅰ・情報セキュリティ 体験教材</span>
  <h1>公開鍵暗号<span class="kanji">ラボ</span><br>— 自分の鍵で、暗号をやってみよう —</h1>
  <p class="lead">パスワードや送金データは、盗み見られては困る情報です。このページでは、<b>小さな数を使って本物と同じ仕組み</b>を、鍵づくりから盗聴攻撃まで4ステップで体験します。</p>

  <div class="compare">
    <div class="cmp bad">
      <h3>共通鍵暗号<span class="tag">課題あり</span></h3>
      <p>暗号化も復号も<b>同じ1つの鍵</b>を使う。しかし、その鍵を相手に渡す瞬間——道中で盗まれたら終わりです(鍵の配送問題)。</p>
    </div>
    <div class="cmp good">
      <h3>公開鍵暗号<span class="tag">ここが解決</span></h3>
      <p>暗号化用の鍵は<b>誰に渡してもOK</b>、復号用の鍵は自分だけが持つ。渡す必要があるのは「公開しても安全な鍵」だけなので、配送問題が起こりません。</p>
    </div>
  </div>

  <div class="flowbox">
    <span class="cap">メッセージの旅 — やったことが流れ図に反映されます</span>
    <div class="flow">
      <div class="node"><span class="who">アリス(送信者)</span><span class="val">m = <b id="flowM">?</b></span></div>
      <div class="arrow">→</div>
      <div class="node pub">
        <span class="who">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" style="vertical-align:-2px"><rect x="4" y="10" width="16" height="11" rx="2"/><path d="M8 10V7a4 4 0 0 1 8 0v3"/></svg>
          公開鍵で暗号化</span>
        <span class="val" id="flowPub">(n, e)</span>
      </div>
      <div class="arrow">→</div>
      <div class="node wire">
        <span class="who">通信路</span>
        <span class="eve-line">盗聴者イブが見ている</span>
        <span class="val">c = <b id="flowC">?</b></span>
      </div>
      <div class="arrow">→</div>
      <div class="node priv">
        <span class="who">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" style="vertical-align:-2px"><circle cx="8" cy="8" r="4"/><path d="M11 11l9 9M17 17l3-3M14.5 14.5l2-2"/></svg>
          秘密鍵で復号</span>
        <span class="val" id="flowPriv">(d)</span>
      </div>
      <div class="arrow">→</div>
      <div class="node"><span class="who">ボブ(受信者)</span><span class="val">m = <b id="flowM2">?</b></span></div>
    </div>
    <div class="track"><div class="dot" id="dot"></div></div>
  </div>
</header>

<main class="steps">

  <!-- ============ STEP 1 ============ -->
  <section class="step" id="step1">
    <div class="step-head">
      <span class="step-no">1</span>
      <h2>鍵ペアをつくる<span class="sub">2つの素数から、公開する鍵と秘密の鍵を計算</span></h2>
    </div>
    <div class="step-body">
      <p>まず<b>2つの異なる素数</b> p と q を選びます。実物のRSAでは数百桁の素数を使いますが、ここでは小さい素数で試します。</p>

      <p class="slot-label"><span class="mark p"></span>素数 p を選ぶ</p>
      <div class="chips" id="chipsP"></div>
      <p class="slot-label"><span class="mark q"></span>素数 q を選ぶ(p と違う数)</p>
      <div class="chips" id="chipsQ"></div>

      <button class="action" id="btnKeygen">鍵ペアをつくる</button>
      <p class="err" id="keyErr" hidden></p>

      <div class="calc" id="keyCalc" hidden>
        <div class="calc-title">計算ノート — どこが公開されて、どこが秘密か</div>
        <ul id="keyList"></ul>
      </div>

      <div class="keyrow" id="keyRow" hidden>
        <div class="keychip pub">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#B45309" stroke-width="2.2"><rect x="4" y="10" width="16" height="11" rx="2"/><path d="M8 10V7a4 4 0 0 1 8 0v3"/></svg>
          <div>
            <div class="ktitle">公開鍵 — 誰に渡してOK</div>
            <div class="kval" id="pubVal"></div>
            <div class="kuse">相手はこれで暗号化する。世界中に配布してよい</div>
          </div>
        </div>
        <div class="keychip priv">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#0F766E" stroke-width="2.2"><circle cx="8" cy="8" r="4"/><path d="M11 11l9 9M17 17l3-3M14.5 14.5l2-2"/></svg>
          <div>
            <div class="ktitle">秘密鍵 — 絶対に渡さない</div>
            <div class="kval" id="privVal"></div>
            <div class="kuse">自分だけが復号できる。漏れたら暗号は無意味になる</div>
          </div>
        </div>
      </div>
      <p class="note">※ 教材では L = (p−1)×(q−1) を使います(厳密には p−1 と q−1 の最小公倍数でも構いません)。p と q が外部に分かってしまうと、誰でも L と d を計算できてしまいます。だから p, q 自体も秘密です。</p>
    </div>
  </section>

  <!-- ============ STEP 2 ============ -->
  <section class="step locked" id="step2">
    <div class="step-head">
      <span class="step-no">2</span>
      <h2>公開鍵で暗号化する<span class="sub">アリスがボブ宛のメッセージを送る場面</span></h2>
    </div>
    <div class="step-body">
      <div class="gate">先に STEP 1 で鍵ペアをつくろう</div>
      <div class="live">
        <p>送りたいメッセージを <b>0 以上 n 未満の数</b> で用意します(実際のRSAでは文字を数に変換してから処理します)。暗号化は公開鍵 (n, e) を使って <b>c = m<sup>e</sup> mod n</b> と計算します。</p>
        <div class="field">
          <label for="mInput">メッセージ m</label>
          <input type="number" id="mInput" min="0" value="7">
          <span class="range-hint" id="mHint"></span>
          <button class="action ghost" id="btnSample" style="margin-top:0;padding:9px 16px;font-size:.85rem">例を入れる</button>
        </div>
        <button class="action" id="btnEnc">公開鍵で暗号化する</button>
        <p class="err" id="encErr" hidden></p>
        <div class="result" id="encOut" hidden></div>
        <p class="note"><b>ポイント:</b> 暗号化には<b>公開鍵しか使っていません</b>。だからアリスは「秘密にすべきものを何も渡さずに」ボブへ暗号文を送れます——鍵の配送問題の解決です。</p>
      </div>
    </div>
  </section>

  <!-- ============ STEP 3 ============ -->
  <section class="step locked" id="step3">
    <div class="step-head">
      <span class="step-no">3</span>
      <h2>秘密鍵で復号する<span class="sub">ボブが暗号文 c を受け取って読む場面</span></h2>
    </div>
    <div class="step-body">
      <div class="gate">STEP 2 で暗号文 c をつくろう</div>
      <div class="live">
        <p>受信したボブは、<b>自分だけが持つ秘密鍵 d</b> を使って <b>m = c<sup>d</sup> mod n</b> と計算します。c<sup>d</sup> は巨大な数になりますが、計算機は BigInt(多倍長整数)で正確に計算しています。</p>
        <button class="action" id="btnDec">秘密鍵で復号する</button>
        <div class="result" id="decOut" hidden></div>
        <p class="note"><b>なぜ元に戻る?</b> 鍵づくりのとき「e × d を L で割った余りが 1」になるよう d を選んであります。この性質があるので、m<sup>e</sup> をさらに d 乗すると m に戻る、という仕組みです。</p>
      </div>
    </div>
  </section>

  <!-- ============ STEP 4 ============ -->
  <section class="step locked" id="step4">
    <div class="step-head">
      <span class="step-no">4</span>
      <h2>盗聴者イブになってみる<span class="sub">公開鍵だけを手がかりに、解読を試みる</span></h2>
    </div>
    <div class="step-body">
      <div class="gate">STEP 2 まで進めると、イブの視点が体験できます</div>
      <div class="live">
        <p>通信路上のイブに見えているのは <b>公開鍵 (n, e) と暗号文 c だけ</b>。秘密鍵 d は見えていません。イブの攻撃を2つ、実際に試してみましょう。</p>
        <div class="knowledge">
          <span class="kchip"><span class="lbl">イブが知ってる</span>n = <b id="eveN"></b></span>
          <span class="kchip"><span class="lbl">イブが知ってる</span>e = <b id="eveE"></b></span>
          <span class="kchip"><span class="lbl">イブが知ってる</span>c = <b id="eveC"></b></span>
          <span class="kchip"><span class="lbl">イブが知らない</span>d = ???</span>
        </div>

        <div class="attack">
          <h3><span class="no">A</span>公開鍵で「解読」を試みる</h3>
          <p style="font-size:.9rem;margin-top:8px">持っている鍵は公開鍵だけ。試しに c を公開鍵 e で処理して、元の m に戻るか確かめます。</p>
          <button class="action ghost" id="btnEveA" style="padding:9px 18px;font-size:.88rem">c を e で処理してみる</button>
          <div class="out" id="eveAOut"></div>
        </div>

        <div class="attack">
          <h3><span class="no">B</span>n を素因数分解する — 桁数を増やして体感する</h3>
          <p style="font-size:.9rem;margin-top:8px">イブの攻撃方法はこれ一本:「小さい数から順に割っていく」。STEP 1の鍵(2〜3桁)なら一瞬で壊せます。では、鍵を大きくしたらどうなる?下のボタンは押すたびに<b>その場で新しい鍵</b>(p × q)をつくり、攻撃にかかる時間を実際に測定します。</p>
          <div class="lvls" id="chLvls"></div>
          <p class="note" style="margin-top:10px">※ 8桁×8桁は数秒〜数十秒かかることも。10桁×10桁以上は 20秒で自動的に打ち切りになり、測った速さから「終わるまでの見込み」を外挿して表示します。</p>

          <div class="runner" id="chRunner" hidden>
            <div class="nline" id="chN"></div>
            <div class="counter" id="chCounter" hidden>試行 0 回</div>
            <div class="rstat" id="chStat"></div>
            <button class="stop" id="btnChStop" hidden>中止する</button>
            <div class="out" id="chOut"></div>
          </div>

          <div class="chart" id="chChart" hidden>
            <h4>測定結果 — n の桁数 vs 解読にかかる時間</h4>
            <div id="chRows"></div>
            <div class="axisnote" id="chAxis"></div>
          </div>
        </div>

        <div class="eta-card" id="etaCard" hidden>
          <div class="etabig" id="etaVal"></div>
          <div class="calc" id="etaSteps" hidden>
            <div class="calc-title">途中式 — 手元の電卓で検算してみよう</div>
            <ul id="etaStepList"></ul>
          </div>
          <p>これは、あなたが今ちょうど測定した速さ(<span id="etaRate" style="font-family:var(--mono);font-weight:600"></span>)で、実際のRSAの鍵 n(<b>617桁・2048ビット</b>)を同じ方法で順に割った場合の推定です。</p>
          <p>※ 実際の攻撃者はもっと賢い方法(数体ふるいなど)を使いますが、それでも現実的な時間では分解できないと考えられています。だから鍵の n には617桁もの巨大な数が必要なのです。</p>
        </div>

        <p class="note"><b>まとめ:</b> 公開鍵暗号の安全性は「<b>n を素因数分解するのが大変</b>」という事実に支えられています。逆にいえば、n が小さいと一瞬で破られてしまう — <b>桁数がそのまま強さ</b>になります。</p>
      </div>
    </div>
  </section>

  <!-- ============ まとめ ============ -->
  <section class="summary">
    <h2>この授業のまとめ</h2>
    <ul>
      <li><span class="mark-pub">暗号化</span>には<b>公開鍵 (n, e)</b>、<span class="mark-priv">復号</span>には<b>秘密鍵 (d)</b> を使う。</li>
      <li>公開鍵は世界中に配布してよい。鍵を「渡す」必要がないので、<b>鍵の配送問題</b>が解決する。</li>
      <li>安全の根拠は「巨大な数 n の<b>素因数分解の困難性</b>」。n と e から d を求めるには、事実上 p と q を分解するしかない。</li>
    </ul>
    <p class="sig-note">発展 — <b>デジタル署名</b>はこの逆:送信者が<b>秘密鍵</b>で処理したデータを、受信者が<b>公開鍵</b>で確認すると「本物の本人が作った改ざんされていないデータ」と証明できます(教科書「情報のデジタル化」单元参照)。</p>
  </section>

</main>

<footer>
  高校情報Ⅰ「情報セキュリティ」授業用体験教材・計算はすべてブラウザ内で実行(データ送信なし)
</footer>

</div>

<script>
(function(){
"use strict";
const $ = id => document.getElementById(id);
const PRIMES = [3,5,7,11,13,17,19,23];
let selP = null, selQ = null;
let K = null;        // {p,q,n,L,e,d} BigInt
let cipher = null;   // c (BigInt)
let encM = null;     // m (BigInt)

function gcd(a,b){ while(b){ const t=a%b; a=b; b=t; } return a; }
function fmt(x){ // BigInt → 千区切り
  let s = x.toString(), neg = s[0]==="-";
  if(neg) s = s.slice(1);
  let out = "";
  while(s.length > 3){ out = "," + s.slice(-3) + out; s = s.slice(0,-3); }
  return (neg?"-":"") + s + out;
}

/* ---------- STEP 1 ---------- */
function buildChips(boxId, isP){
  const box = $(boxId);
  PRIMES.forEach(v=>{
    const b = document.createElement("button");
    b.className = "prime"; b.textContent = v;
    b.setAttribute("aria-pressed","false");
    b.addEventListener("click", ()=>{
      if(isP){ selP = v; } else { selQ = v; }
      [...box.children].forEach(c=>c.setAttribute("aria-pressed","false"));
      b.setAttribute("aria-pressed","true");
      $("keyErr").hidden = true;
    });
    box.appendChild(b);
  });
}
buildChips("chipsP", true);
buildChips("chipsQ", false);

$("btnKeygen").addEventListener("click", ()=>{
  const err = $("keyErr");
  err.hidden = true;
  if(selP === null || selQ === null){
    err.textContent = "p と q の両方の素数を選んでください。";
    err.hidden = false; return;
  }
  if(selP === selQ){
    err.textContent = "p と q は「異なる」素数を選んでください(同じだと鍵が成立しません)。";
    err.hidden = false; return;
  }
  const p = BigInt(selP), q = BigInt(selQ);
  const n = p*q;
  const L = (p-1n)*(q-1n);
  let e = null;
  for(let c = 2n; c < L; c++){ if(gcd(c,L) === 1n){ e = c; break; } }
  let d = null;
  for(let x = 1n; x < L; x++){ if(e*x % L === 1n){ d = x; break; } }
  K = {p,q,n,L,e,d};
  cipher = null; encM = null;

  const li = (cls, html) => '<li class="'+cls+'">'+html+'</li>';
  $("keyList").innerHTML =
    li("", "p = " + fmt(p) + '<span class="why">選んだ素数・秘密にする</span>') +
    li("", "q = " + fmt(q) + '<span class="why">選んだ素数・秘密にする</span>') +
    li("pub", "n = p × q = " + fmt(p) + " × " + fmt(q) + " = <b>" + fmt(n) + "</b>" + '<span class="why">公開鍵の一部・公開OK</span>') +
    li("", "L = (p−1)×(q−1) = " + fmt(p-1n) + " × " + fmt(q-1n) + " = <b>" + fmt(L) + "</b>" + '<span class="why">鍵づくりのための内部値・非公開</span>') +
    li("pub", "e = <b>" + fmt(e) + "</b>(L と互いに素な数)" + '<span class="why">公開鍵の一部・公開OK</span>') +
    li("priv", "d = <b>" + fmt(d) + "</b>(e × d を L で割った余りが 1 になる数)" + '<span class="why">秘密鍵・絶対非公開</span>') +
    li("ok", "確認: " + fmt(e) + " × " + fmt(d) + " = " + fmt(e*d) + "、" + fmt(e*d) + " mod " + fmt(L) + " = <b>" + fmt(e*d % L) + "</b> ✓");

  $("keyCalc").hidden = false;
  $("keyRow").hidden = false;
  $("pubVal").textContent = "n = " + fmt(n) + ",  e = " + fmt(e);
  $("privVal").textContent = "d = " + fmt(d);

  $("mInput").max = (n-1n).toString();
  $("mHint").textContent = "0 〜 " + fmt(n-1n) + " の範囲";
  $("mInput").value = Math.min(Number(n/2n), Number(n-1n));

  unlock(2, false);
  clearOutputs();
  resetChallenge();
  updateFlow();
});

function unlock(stepNo, alsoAfter){
  for(let s = stepNo; s <= (alsoAfter ? 4 : stepNo); s++){
    $("step" + s).classList.remove("locked");
  }
  if(stepNo === 2){
    $("step2").classList.remove("locked");
  }
  updateFlow();
}

function clearOutputs(){
  $("encOut").hidden = true;
  $("decOut").hidden = true;
  $("encErr").hidden = true;
  $("eveAOut").innerHTML = "";
  resetChallenge();
}

/* ---------- フロー図 ---------- */
function updateFlow(){
  $("flowPub").textContent = K ? "(n=" + fmt(K.n) + ", e=" + fmt(K.e) + ")" : "(n, e)";
  $("flowPriv").textContent = K ? "(d=" + fmt(K.d) + ")" : "(d)";
  $("flowC").textContent = cipher !== null ? fmt(cipher) : "?";
  $("flowM").textContent = encM !== null ? fmt(encM) : "?";
  $("flowM2").textContent = cipher !== null ? "?" : "?";
}

/* ---------- STEP 2 ---------- */
$("btnSample").addEventListener("click", ()=>{
  if(!K) return;
  $("mInput").value = Number(K.n / 3n) || 2;
});
$("btnEnc").addEventListener("click", ()=>{
  const err = $("encErr");
  err.hidden = true;
  const v = $("mInput").value;
  if(v === "" || isNaN(Number(v))){
    err.textContent = "メッセージ m を数で入力してください。"; err.hidden = false; return;
  }
  const m = BigInt(Math.trunc(Number(v)));
  if(m < 0n || m >= K.n){
    err.textContent = "m は 0 〜 " + fmt(K.n-1n) + " の範囲で入力してください。"; err.hidden = false; return;
  }
  encM = m;
  cipher = m ** K.e % K.n;
  const pw = m ** K.e;
  $("encOut").hidden = false;
  $("encOut").innerHTML =
    "m<sup>e</sup> = " + fmt(m) + "<sup>" + fmt(K.e) + "</sup> = " + fmt(pw) +
    "<br>→ mod n(" + fmt(K.n) + ") = <span class='big'>c = " + fmt(cipher) + "</span>" +
    "<span class='plain'>これが通信路を流れる暗号文です。まったく別の数に変わりましたね。</span>";
  unlock(3);
  $("step4").classList.remove("locked");
  updateFlow();
  $("eveN").textContent = fmt(K.n);
  $("eveE").textContent = fmt(K.e);
  $("eveC").textContent = fmt(cipher);
  runDot();
});

function runDot(){
  const dot = $("dot");
  if(window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;
  dot.classList.remove("run");
  dot.style.left = "0%";
  void dot.offsetWidth;
  const flow = document.querySelector(".flow");
  const wire = document.querySelector(".node.wire");
  const w = flow.getBoundingClientRect().width;
  const x = wire.getBoundingClientRect().left - flow.getBoundingClientRect().left + wire.getBoundingClientRect().width/2 - 7;
  dot.style.left = (x / w * 100) + "%";
  dot.classList.add("run");
  setTimeout(()=>dot.classList.remove("run"), 1500);
}

/* ---------- STEP 3 ---------- */
$("btnDec").addEventListener("click", ()=>{
  if(cipher === null) return;
  const pw = cipher ** K.d;
  const pwStr = pw.toString();
  let head;
  if(pwStr.length <= 130){
    head = "c<sup>d</sup> = " + fmt(pw) + " (全" + pwStr.length + "桁)";
  }else{
    head = "c<sup>d</sup> は <b>" + pwStr.length.toLocaleString("ja-JP") + "桁</b> の巨大な数(表示は省略)";
  }
  const m2 = pw % K.n;
  const same = m2 === encM;
  $("decOut").hidden = false;
  $("decOut").innerHTML =
    head + "<br>→ mod n(" + fmt(K.n) + ") = <span class='big'>m = " + fmt(m2) + "</span>" +
    "<span class='plain'>" + (same
      ? "元のメッセージ m = " + fmt(encM) + " に完全に戻りました ✓ 秘密鍵 d を知るのは、鍵をつくった人だけ。"
      : "STEP 2 で入力した m = " + fmt(encM) + " と一致しませんでした。鍵をつくり直した場合は、STEP 2 からやり直してみてください。") + "</span>";
  $("flowM2").textContent = fmt(m2);
});

/* ---------- STEP 4 ---------- */
$("btnEveA").addEventListener("click", ()=>{
  if(cipher === null) return;
  const x = cipher ** K.e % K.n;
  const same = x === encM;
  $("eveAOut").innerHTML =
    '<div class="mono">c<sup>e</sup> mod n = ' + fmt(cipher) + "<sup>" + fmt(K.e) + "</sup> mod " + fmt(K.n) + " = " + fmt(x) + "</div>" +
    '<div class="verdict ' + (same ? "win" : "fail") + '">' +
    (same
      ? "たまたま元の m と一致してしまいました(小さい数では起こり得ます)。しかし実際のRSAでは、これは偶然でしかありません。"
      : "元の m = " + fmt(encM) + " とは<b>別の値 → 解読失敗</b>。公開鍵では復号できない、という非対称性が実感できました。") +
    "</div>";
});

/* ---------- STEP 4-B:素因数分解チャレンジ ---------- */
const SMALL_PRIMES = [2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97];
function powMod(b,e,m){
  let r = 1n; b %= m;
  while(e > 0n){
    if(e & 1n) r = r*b % m;
    b = b*b % m;
    e >>= 1n;
  }
  return r;
}
function isPrimeBig(n){
  for(const sp of SMALL_PRIMES){
    const b = BigInt(sp);
    if(n % b === 0n) return n === b;
  }
  let d = n-1n, s = 0n;
  while(d % 2n === 0n){ d /= 2n; s++; }
  for(const a of [2,3,5,7,11,13,17,19,23,29,31,37]){
    const ab = BigInt(a);
    if(ab >= n) continue;
    let x = powMod(ab, d, n);
    if(x === 1n || x === n-1n) continue;
    let comp = true;
    for(let r = 1n; r < s; r++){
      x = x*x % n;
      if(x === n-1n){ comp = false; break; }
    }
    if(comp) return false;
  }
  return true;
}
function randPrime(digits){
  for(;;){
    let s = String(1 + Math.floor(Math.random()*9));
    for(let i = 0; i < digits-2; i++) s += Math.floor(Math.random()*10);
    s += "1379"[Math.floor(Math.random()*4)];
    const v = BigInt(s);
    if(isPrimeBig(v)) return v;
  }
}
const CH_LEVELS = [
  {id:"lesson", digits:null, label:"STEP 1の鍵"},
  {id:"d2",  digits:2,  label:"2桁 × 2桁"},
  {id:"d4",  digits:4,  label:"4桁 × 4桁"},
  {id:"d6",  digits:6,  label:"6桁 × 6桁"},
  {id:"d8",  digits:8,  label:"8桁 × 8桁"},
  {id:"d10", digits:10, label:"10桁 × 10桁"},
  {id:"d12", digits:12, label:"12桁 × 12桁"}
];
const CH_ABORT_MS = 20000;
const chResults = {};
let chRun = null, lastRate = 0;

function fmtNum(x){ return Math.round(x).toLocaleString("ja-JP"); }
function sciParts(x){
  const e = Math.floor(Math.log10(x));
  return {m: x / 10**e, e};
}
function norm(m, e){
  while(m >= 10){ m /= 10; e++; }
  while(m < 1){ m *= 10; e--; }
  return {m: Math.round(m*10)/10, e};
}
function fmtDurHTML(sec){
  if(sec < 1) return (sec*1000).toFixed(sec < 0.01 ? 2 : 1) + "ミリ秒";
  if(sec < 60) return sec.toFixed(1) + "秒";
  if(sec < 3600) return (sec/60).toFixed(1) + "分";
  if(sec < 86400) return (sec/3600).toFixed(1) + "時間";
  const days = sec/86400;
  if(days < 365) return (days < 10 ? days.toFixed(1) : Math.round(days)) + "日";
  const y = days/365.25;
  if(y < 1e6) return fmtNum(y) + "年";
  const e = Math.floor(Math.log10(y));
  return (y/10**e).toFixed(1) + " × 10<sup>" + e + "</sup>年";
}

const lvBox = $("chLvls");
CH_LEVELS.forEach(l=>{
  const b = document.createElement("button");
  b.className = "lvl";
  b.textContent = l.label;
  b.addEventListener("click", ()=>startChallenge(l));
  lvBox.appendChild(b);
});

function approxSqrtBig(n){
  let b = BigInt(Math.max(1, Math.floor(Math.sqrt(Number(n)))));
  while(b*b > n) b--;
  while((b+1n)*(b+1n) <= n) b++;
  return b;
}

function startChallenge(lvl){
  if(chRun) return;
  let n;
  if(lvl.digits === null){
    if(!K) return;
    n = K.n;
  }else{
    const p = randPrime(lvl.digits);
    let q = randPrime(lvl.digits), guard = 0;
    while(q === p && guard++ < 50){ q = randPrime(lvl.digits); }
    n = p*q;
  }
  const useNum = n < 9007199254740991n;
  let boundB, boundNum;
  if(useNum){
    let b = Math.floor(Math.sqrt(Number(n)));
    while(b*b > Number(n)) b--;
    while((b+1)*(b+1) <= Number(n)) b++;
    boundNum = b; boundB = BigInt(b);
  }else{
    boundB = approxSqrtBig(n);
    boundNum = Number(boundB);
  }
  chRun = {n, useNum, nNum: useNum ? Number(n) : 0, boundB, boundNum,
           c:3, cB:3n, cnt:0, start:performance.now(), lvl, timer:null};
  $("chRunner").hidden = false;
  $("chOut").innerHTML = "";
  $("btnChStop").hidden = false;
  $("chCounter").hidden = false;
  $("chN").innerHTML = "ターゲットの鍵:n = " + n.toString() +
    " <span class='plain' style='display:inline'>(全" + n.toString().length + "桁)</span>";
  document.querySelectorAll(".lvl").forEach(b=>b.disabled = true);
  updateRunner();
  (useNum ? chunkNum : chunkBig)();
}

function updateRunner(){
  if(!chRun) return;
  const el = (performance.now() - chRun.start)/1000;
  const rate = chRun.cnt / Math.max(el, 0.002);
  $("chCounter").textContent = "試行 " + fmtNum(chRun.cnt) + " 回 / 理論上最大 約" + fmtNum(chRun.boundNum) + " 回";
  $("chStat").innerHTML =
    '<span class="kchip"><span class="lbl">経過時間</span>' + el.toFixed(1) + " 秒</span>" +
    '<span class="kchip"><span class="lbl">測定速度</span>約 ' + fmtNum(rate) + " 回/秒</span>";
}

function chunkNum(){
  const R = chRun;
  if(!R) return;
  const tEnd = performance.now() + 40;
  const nN = R.nNum, bound = R.boundNum;
  let c = R.c, cnt = R.cnt;
  while(performance.now() < tEnd){
    for(let i = 0; i < 25000; i++){
      cnt++;
      if(c > bound){ R.c = c; R.cnt = cnt; finishChallenge(null); return; }
      if(nN % c === 0){ R.c = c; R.cnt = cnt; finishChallenge(c); return; }
      c += 2;
    }
  }
  R.c = c; R.cnt = cnt;
  updateRunner();
  if(performance.now() - R.start > CH_ABORT_MS){ abortChallenge(true); return; }
  R.timer = setTimeout(chunkNum, 0);
}

function chunkBig(){
  const R = chRun;
  if(!R) return;
  const tEnd = performance.now() + 40;
  const n = R.n, bound = R.boundB;
  let c = R.cB, cnt = R.cnt;
  while(performance.now() < tEnd){
    for(let i = 0; i < 5000; i++){
      cnt++;
      if(c > bound){ R.cB = c; R.cnt = cnt; finishChallenge(null); return; }
      if(n % c === 0n){ R.cB = c; R.cnt = cnt; finishChallenge(c); return; }
      c += 2n;
    }
  }
  R.cB = c; R.cnt = cnt;
  updateRunner();
  if(performance.now() - R.start > CH_ABORT_MS){ abortChallenge(true); return; }
  R.timer = setTimeout(chunkBig, 0);
}

function releaseUi(){
  document.querySelectorAll(".lvl").forEach(b=>b.disabled = false);
  $("btnChStop").hidden = true;
}

function finishChallenge(c){
  const R = chRun;
  chRun = null;
  releaseUi();
  const el = (performance.now() - R.start)/1000;
  const rate = R.cnt / Math.max(el, 0.002);
  let msg;
  if(c === null){
    msg = '<div class="verdict fail">最後まで割っても見つかりませんでした(n が素数の可能性 — 通常は起こりません)。</div>';
  }else{
    const pB = BigInt(c), qB = R.n / pB;
    chResults[R.lvl.id] = {digits: R.n.toString().length, seconds: el};
    msg =
      '<div class="mono">' + R.n + " = " + pB + " × " + qB + " が見つかってしまった。</div>" +
      '<div class="verdict fail">イブ視点では「解読成功」です:p が分かれば、あとは L → d まで全部自分で計算できてしまいます。</div>' +
      '<div class="verdict win">所要 ' + fmtDurHTML(el) + "(試行 " + fmtNum(R.cnt) + " 回)。それでもまだ " + R.n.toString().length + "桁 — 実際のRSAの鍵は617桁です。</div>";
  }
  $("chOut").innerHTML = msg;
  if(rate > lastRate) lastRate = rate;
  renderChart();
  renderEta();
}

function abortChallenge(auto){
  const R = chRun;
  chRun = null;
  releaseUi();
  const el = (performance.now() - R.start)/1000;
  const rate = R.cnt / Math.max(el, 0.002);
  const eta = (Number(R.boundB) - R.cnt) / Math.max(rate, 1);
  chResults[R.lvl.id] = {digits: R.n.toString().length, seconds: el, eta};
  $("chOut").innerHTML =
    '<div class="verdict fail">' + (auto ? (CH_ABORT_MS/1000) + "秒で自動打ち切り" : "打ち切り") +
    " — この調子で続けると、全体で<b>約 " + fmtDurHTML(eta) + "</b>かかる見込みです(実測速度からの外挿)。</div>" +
    '<div class="verdict win">鍵を大きくするだけで、解読時間がこれだけ膨らみます。これが「桁数」の力です。</div>';
  if(rate > lastRate) lastRate = rate;
  renderChart();
  renderEta();
}

$("btnChStop").addEventListener("click", ()=>{ if(chRun) abortChallenge(false); });

function renderChart(){
  const rows = Object.values(chResults).sort((a,b)=>a.digits - b.digits);
  if(!rows.length){ $("chChart").hidden = true; return; }
  const maxVal = Math.max(...rows.map(r=>r.eta || r.seconds));
  const maxE = Math.max(1, Math.ceil(Math.log10(maxVal)));
  const loE = -3;
  let html = "";
  for(const r of rows){
    const v = r.eta || r.seconds;
    const e = Math.log10(Math.max(v, 0.001));
    const pct = Math.max(1.5, Math.min(100, (e - loE)/(maxE - loE)*100));
    html += '<div class="crow"><span class="clabel">' + r.digits + "桁のn</span>" +
      '<span class="cbar-area"><span class="cbar' + (r.eta ? " eta" : "") + '" style="width:' + pct + '%"></span></span>' +
      '<span class="ctime">' + (r.eta ? "約 " + fmtDurHTML(r.eta) : fmtDurHTML(r.seconds)) + "</span></div>";
  }
  $("chRows").innerHTML = html;
  $("chAxis").textContent = "横棒の長さ = かかった時間(対数スケール:左端が1ミリ秒、右端が約" +
    fmtDurHTML(10**maxE) + "。斜線バーは打ち切ったレベルの外挿値)";
  $("chChart").hidden = false;
}

function renderEta(){
  if(!lastRate){ $("etaCard").hidden = true; return; }
  const r = sciParts(lastRate);
  const rateM = Math.round(r.m*10)/10, rateE = r.e;
  // 表示する数値はすべて「電卓で追える丸めた値」で計算する(手検算と完全一致させる)
  const candM = 3.2, candE = 308;          // √(10^617) = 10^308.5 ≈ 3.2 × 10^308
  const s = norm(candM/rateM, candE - rateE);   // 秒
  const y = norm(s.m/3.2, s.e - 7);             // 年(1年 ≈ 3.2 × 10^7 秒)
  $("etaVal").innerHTML = "617桁の鍵を順に割ると:約 " + y.m.toFixed(1) + " × 10<sup>" + y.e + "</sup> 年かかる計算";
  $("etaRate").innerHTML = "約 " + fmtNum(lastRate) + " 回/秒(" + rateM.toFixed(1) + " × 10<sup>" + rateE + "</sup> 回/秒)";
  const step = (html, why) =>
    '<li class="plain">' + html + '<span class="why">' + why + '</span></li>';
  $("etaStepList").innerHTML =
    step("候補の個数: √n ≈ √(10<sup>617</sup>) = 10<sup>617÷2</sup> = 10<sup>308.5</sup> ≈ <b>3.2 × 10<sup>308</sup> 個</b>",
         "617÷2=308.5 を確認。小さい方の素数 p は必ず √n 以下なので√n まで調べればよい") +
    step("あなたの測定速度: R = <b>" + rateM.toFixed(1) + " × 10<sup>" + rateE + "</sup> 回/秒</b>",
         "さっき実測した値(約 " + fmtNum(lastRate) + " 回/秒)を10のべきで表したもの") +
    step("(3.2 × 10<sup>308</sup>) ÷ (" + rateM.toFixed(1) + " × 10<sup>" + rateE + "</sup>) = (3.2 ÷ " + rateM.toFixed(1) + ") × 10<sup>" + (candE - rateE) + "</sup> ≈ " + (candM/rateM).toFixed(2) + " × 10<sup>" + (candE - rateE) + "</sup> = <b>" + s.m.toFixed(1) + " × 10<sup>" + s.e + "</sup> 秒</b>",
         "係数は係数同士で割り、指数は指数同士で引く(10のべきどうしの割り算)") +
    step("1年 = 365.25日 × 86400秒 ≈ <b>3.2 × 10<sup>7</sup> 秒</b>",
         "電卓で 365.25 × 86400 を計算して確認") +
    step("(" + s.m.toFixed(1) + " × 10<sup>" + s.e + "</sup>) ÷ (3.2 × 10<sup>7</sup>) = (" + s.m.toFixed(1) + " ÷ 3.2) × 10<sup>" + (s.e - 7) + "</sup> ≈ " + (s.m/3.2).toFixed(2) + " × 10<sup>" + (s.e - 7) + "</sup> = <b>" + y.m.toFixed(1) + " × 10<sup>" + y.e + "</sup> 年</b>",
         "指数は " + s.e + " − 7 = " + y.e);
  $("etaSteps").hidden = false;
  $("etaCard").hidden = false;
}

function resetChallenge(){
  if(chRun){
    clearTimeout(chRun.timer);
    chRun = null;
    releaseUi();
  }
  delete chResults["lesson"];
  $("chRunner").hidden = true;
  $("chOut").innerHTML = "";
  renderChart();
  renderEta();
}
})();
</script>
</body>
</html>
