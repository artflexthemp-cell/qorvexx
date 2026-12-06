<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>QORVEX 8.0 | Compassion Space Technologies</title>
<style>
:root {
  --bg:#050b16;
  --panel:#0b1728;
  --panel2:#0e2035;
  --cyan:#00e5ff;
  --blue:#168cff;
  --text:#eaf8ff;
  --muted:#8ba8bd;
  --green:#42f5a1;
  --red:#ff5368;
  --yellow:#ffd166;
}
* {box-sizing:border-box}
body {
  margin:0;
  background:radial-gradient(circle at 50% 0%,#102b49 0%,#050b16 48%,#02050b 100%);
  color:var(--text);
  font-family:Arial,Helvetica,sans-serif;
  min-height:100vh;
}
header {
  padding:18px 22px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  border-bottom:1px solid #17405a;
  background:#06101deF;
  position:sticky;
  top:0;
  z-index:5;
}
.brand {display:flex;align-items:center;gap:12px}
.brand-mark {
  width:42px;height:42px;border:2px solid var(--cyan);
  border-radius:50%;display:grid;place-items:center;
  color:var(--cyan);font-weight:bold;
  box-shadow:0 0 18px #00e5ff66;
}
.brand h1 {font-size:19px;margin:0;letter-spacing:3px}
.brand small {display:block;color:var(--muted);font-size:10px;margin-top:4px}
.header-status {font-size:12px;color:var(--green)}
main {max-width:1500px;margin:auto;padding:18px}
.top-grid {
  display:grid;
  grid-template-columns:1fr 1.25fr 1fr;
  gap:15px;
}
.panel {
  background:linear-gradient(145deg,#0d1e32,#07111f);
  border:1px solid #16405b;
  border-radius:15px;
  padding:17px;
  box-shadow:0 8px 30px #0005;
  min-width:0;
}
.panel h2 {
  font-size:13px;letter-spacing:2px;
  color:var(--cyan);margin:0 0 15px;
}
.muted {color:var(--muted);font-size:12px}
.core-panel {text-align:center;min-height:340px}
.core {
  width:145px;height:145px;border-radius:50%;
  margin:18px auto;
  display:grid;place-items:center;
  border:2px solid var(--cyan);
  background:radial-gradient(circle,#1c7ba7 0%,#0a2b48 45%,#06101e 72%);
  box-shadow:0 0 22px #00d9ff88,inset 0 0 25px #00d9ff55;
  animation:pulse 3s infinite ease-in-out;
  position:relative;
}
.core:before,.core:after {
  content:"";position:absolute;border:1px solid #00dfff88;
  border-radius:50%;inset:-13px;animation:spin 12s linear infinite;
}
.core:after {inset:-23px;border-style:dashed;animation:spin 20s linear infinite reverse}
.core span {font-size:43px;color:#b8faff;text-shadow:0 0 20px var(--cyan)}
@keyframes pulse {
  0%,100% {transform:scale(1);box-shadow:0 0 18px #00d9ff66}
  50% {transform:scale(1.045);box-shadow:0 0 35px #00d9ffaa}
}
@keyframes spin {to{transform:rotate(360deg)}}
.core-state {color:var(--cyan);font-size:12px;letter-spacing:2px}
.stat {
  display:flex;justify-content:space-between;gap:10px;
  padding:10px 0;border-bottom:1px solid #183247;
  font-size:13px;
}
.stat strong {color:var(--cyan);text-align:right}
.status-dot {
  display:inline-block;width:8px;height:8px;
  background:var(--yellow);border-radius:50%;margin-right:6px;
}
.status-dot.good {background:var(--green)}
.status-dot.bad {background:var(--red)}
button {
  border:1px solid #087eaa;
  color:var(--text);background:#0b2942;
  border-radius:8px;padding:10px 13px;
  cursor:pointer;font-weight:bold;font-size:11px;
  letter-spacing:.5px;transition:.2s;
}
button:hover {background:#10466a;box-shadow:0 0 13px #00dfff55}
button.primary {background:#087da5;border-color:var(--cyan)}
button.danger {border-color:var(--red);background:#421c2a}
button.success {border-color:var(--green);background:#103c32}
button:disabled {opacity:.45;cursor:not-allowed}
.controls {display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin-top:12px}
.lower-grid {
  display:grid;grid-template-columns:1.2fr .8fr;
  gap:15px;margin-top:15px;
}
.chat-log {
  height:290px;overflow-y:auto;
  background:#030a13;border:1px solid #17354c;
  border-radius:10px;padding:12px;
}
.message {
  padding:10px 12px;margin:8px 0;border-radius:10px;
  max-width:92%;font-size:13px;line-height:1.5;
  white-space:pre-wrap;overflow-wrap:anywhere;
}
.message.q {background:#0c2b42;border-left:3px solid var(--cyan)}
.message.user {background:#172334;border-left:3px solid var(--blue);margin-left:auto}
.chat-entry {display:flex;gap:8px;margin-top:10px}
.chat-entry input {flex:1;min-width:0}
input,textarea,select {
  background:#030b15;color:var(--text);
  border:1px solid #24506b;border-radius:8px;
  padding:11px;font:inherit;width:100%;
}
textarea {min-height:75px;resize:vertical}
.section {margin-top:15px}
.two-col {display:grid;grid-template-columns:1fr 1fr;gap:10px}
.reminder-list {max-height:170px;overflow:auto}
.reminder-item {
  padding:9px;margin:7px 0;background:#071522;
  border:1px solid #1a3b50;border-radius:8px;font-size:12px;
}
.reminder-alert {
  display:none;border:2px solid var(--yellow);
  background:#392c0b;padding:15px;border-radius:12px;
  margin-top:12px;box-shadow:0 0 20px #ffd16644;
}
.reminder-alert.active {display:block;animation:pulse 1.8s infinite}
.reminder-alert h3 {color:var(--yellow);margin:0 0 8px}
.knowledge-grid {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:8px;
}
.knowledge-item {
  background:#081827;border:1px solid #17405a;
  border-radius:8px;padding:10px;font-size:12px;
}
.footer {text-align:center;color:#59778d;font-size:10px;padding:22px}
.tag {color:var(--cyan)}
@media(max-width:900px) {
  .top-grid {grid-template-columns:1fr}
  .lower-grid {grid-template-columns:1fr}
}
@media(max-width:520px) {
  header {padding:12px}
  .brand h1 {font-size:15px}
  main {padding:10px}
  .two-col {grid-template-columns:1fr}
  .knowledge-grid {grid-template-columns:1fr 1fr}
}

/* QORVEX 7.2 — cinematic mechanical face */
.core-panel {overflow:hidden;}
.robot-stage{height:220px;display:flex;align-items:center;justify-content:center;perspective:800px;margin:5px auto 12px;}
.robot-head{position:relative;width:190px;height:190px;border-radius:42% 42% 35% 35% / 36% 36% 30% 30%;
 background:linear-gradient(145deg,#657887 0%,#263746 18%,#0c1824 45%,#344655 72%,#101c28 100%);
 border:2px solid #7893a3;box-shadow:inset 0 4px 12px #d7f3ff33,inset 0 -18px 25px #02070d,0 0 28px #00cfff33,0 18px 30px #0009;
 clip-path:polygon(14% 0,86% 0,100% 18%,96% 72%,78% 94%,50% 100%,22% 94%,4% 72%,0 18%);transition:filter .3s,opacity .3s;}
.robot-head:before{content:"";position:absolute;inset:8px 13px 12px;border:1px solid #a6c0cf55;border-radius:40% 40% 34% 34% / 35% 35% 30% 30%;box-shadow:inset 0 0 18px #9bd9ff18;pointer-events:none;}
.head-top{position:absolute;left:37px;right:37px;top:7px;height:30px;border-radius:50%;border-top:3px solid #a8c1ce88;border-bottom:1px solid #0b1119;}
.temple{position:absolute;top:48px;width:25px;height:72px;background:linear-gradient(90deg,#0b141d,#6d8290,#192a38);border:1px solid #91a9b755;clip-path:polygon(25% 0,100% 14%,100% 85%,25% 100%,0 75%,0 20%);}
.temple-left{left:2px}.temple-right{right:2px;transform:scaleX(-1)}
.brow{position:absolute;top:53px;width:62px;height:14px;background:linear-gradient(#8ba2ae,#182733 60%,#050b12);border:1px solid #9bb4c155;}
.brow-left{left:27px;transform:skewY(7deg);border-radius:12px 5px 2px 3px}.brow-right{right:27px;transform:skewY(-7deg);border-radius:5px 12px 3px 2px;}
.eye{position:absolute;top:69px;width:58px;height:30px;background:linear-gradient(180deg,#02080f,#102d3c);border:2px solid #627d8b;border-radius:50% 50% 42% 42%;box-shadow:0 0 12px #00cfff44,inset 0 0 10px #000;overflow:hidden;}
.eye-left{left:29px;transform:rotate(4deg)}.eye-right{right:29px;transform:rotate(-4deg)}
.eye i{position:absolute;left:9px;right:9px;top:7px;height:12px;border-radius:50%;background:linear-gradient(90deg,#007da9,#7df5ff,#0087bd);box-shadow:0 0 10px #00dfff,0 0 20px #00aaff;animation:eyeScan 5s ease-in-out infinite alternate;}
.eye i:after{content:"";position:absolute;left:50%;top:2px;width:7px;height:7px;transform:translateX(-50%);border-radius:50%;background:#e5ffff;box-shadow:0 0 8px white;}
.nose-plate{position:absolute;left:86px;top:96px;width:18px;height:30px;background:linear-gradient(90deg,#0a131c,#8195a0,#172633);clip-path:polygon(20% 0,80% 0,100% 75%,50% 100%,0 75%);}
.cheek{position:absolute;top:106px;width:37px;height:25px;background:linear-gradient(135deg,#687e8b,#172633 70%);border:1px solid #9bb3c055;}
.cheek-left{left:19px;transform:skewY(12deg);border-radius:3px 12px 3px 12px}.cheek-right{right:19px;transform:skewY(-12deg);border-radius:12px 3px 12px 3px;}
.mouth-frame{position:absolute;left:59px;top:128px;width:72px;height:24px;border:2px solid #738d9c;border-radius:5px 5px 16px 16px;background:#02070d;box-shadow:inset 0 0 9px #000,0 0 8px #00aacc33;display:flex;align-items:center;justify-content:center;overflow:hidden;}
.robot-mouth{display:flex;gap:4px;align-items:center;height:16px}.robot-mouth i{display:block;width:5px;height:4px;border-radius:2px;background:#13dfff;box-shadow:0 0 6px #00dfff;}
.jaw-line{position:absolute;left:38px;right:38px;bottom:19px;height:10px;border-bottom:2px solid #9ab0bb66;border-radius:50%;}
.chin-plate{position:absolute;left:69px;bottom:5px;width:52px;height:17px;background:linear-gradient(90deg,#101c27,#758994,#15232e);clip-path:polygon(0 0,100% 0,78% 100%,22% 100%);}
.side-light{position:absolute;top:82px;width:4px;height:24px;background:#00dfff;box-shadow:0 0 9px #00dfff;}
.side-light-left{left:13px}.side-light-right{right:13px}
@keyframes eyeScan{0%{transform:translateX(-3px)}50%{transform:translateX(3px)}100%{transform:translateX(-1px)}}
@keyframes mouthTalk{0%,100%{height:3px}25%{height:12px}50%{height:7px}75%{height:14px}}
.robot-head.speaking .robot-mouth i{animation:mouthTalk .22s infinite ease-in-out;}
.robot-head.listening .eye i{box-shadow:0 0 15px #6affc8,0 0 24px #00ffbf;background:linear-gradient(90deg,#00a66f,#baffdf,#00a66f);}
.robot-head.thinking .eye i{animation-duration:1.3s;filter:hue-rotate(20deg)}
.robot-head.happy{filter:brightness(1.15)}.robot-head.happy .eye i{height:8px;top:8px}
.robot-head.serious .eye i{background:linear-gradient(90deg,#a85c00,#ffcf62,#a85c00);box-shadow:0 0 12px #ffb02e;}
.robot-head.sleeping{filter:brightness(.42);}
.robot-head.sleeping .eye i{height:2px;top:12px;box-shadow:none;}
@media(max-width:520px){.robot-stage{height:205px}.robot-head{transform:scale(.94)}}


#espIP{margin-top:6px;font-size:13px}
.core-panel .controls button{min-width:112px}
@media(max-width:520px){.core-panel .controls button{flex:1}}

/* =====================================================
   QORVEX 8.0 — ENGINEERING COMMAND CENTER
===================================================== */
.engineering-shell{margin-top:16px;position:relative;overflow:hidden;background:linear-gradient(145deg,#071827,#030a13 70%);}
.engineering-shell:before{content:"";position:absolute;inset:0;background-image:linear-gradient(#0b527022 1px,transparent 1px),linear-gradient(90deg,#0b527022 1px,transparent 1px);background-size:28px 28px;mask-image:linear-gradient(to bottom,black,transparent 90%);pointer-events:none;}
.engineering-shell>*{position:relative;z-index:1}
.eng-heading{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;margin-bottom:14px}
.eng-heading h2{margin:0}
.eng-live{font-size:10px;letter-spacing:1.5px;color:var(--green);border:1px solid #42f5a155;border-radius:20px;padding:7px 10px;background:#42f5a10c}
.eng-live:before{content:"";display:inline-block;width:7px;height:7px;border-radius:50%;background:var(--green);margin-right:7px;box-shadow:0 0 9px var(--green)}
.eng-grid{display:grid;grid-template-columns:1.15fr .85fr;gap:13px}
.eng-card{background:linear-gradient(145deg,#0b2032dd,#06111ddd);border:1px solid #1a4c66;border-radius:12px;padding:14px;min-width:0}
.eng-card h3{font-size:11px;letter-spacing:1.6px;color:#8cefff;margin:0 0 12px}
.hardware-map{width:100%;height:auto;display:block;min-height:190px;background:radial-gradient(ellipse at center,#0a2a40aa,transparent 70%);border-radius:9px}
.hardware-map text{font-family:Arial,sans-serif;fill:#c8f6ff;font-size:10px;letter-spacing:.7px}
.hardware-map .sub{fill:#79a8bc;font-size:8px}
.hardware-map .board{fill:#102d3a;stroke:#2edbff;stroke-width:1.4}
.hardware-map .chip{fill:#07111b;stroke:#8eefff;stroke-width:1}
.hardware-map .wire{fill:none;stroke:#00dfff;stroke-width:2;stroke-dasharray:5 5;animation:wireFlow 1.2s linear infinite;filter:drop-shadow(0 0 3px #00dfff)}
.hardware-map .wire-ground{stroke:#42f5a1;filter:drop-shadow(0 0 3px #42f5a1)}
.hardware-map .wire-power{stroke:#ffd166;filter:drop-shadow(0 0 3px #ffd166)}
@keyframes wireFlow{to{stroke-dashoffset:-20}}
.component-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:9px;margin-top:10px}
.component-tile{background:#06121f;border:1px solid #19445c;border-radius:9px;padding:11px;min-width:0}
.component-top{display:flex;justify-content:space-between;gap:8px;align-items:center;color:#c9f4ff;font-size:11px}
.component-value{font-size:17px;font-weight:700;color:#e9fbff;margin-top:8px;overflow-wrap:anywhere}
.component-note{font-size:9px;color:#83a8bb;margin-top:4px;line-height:1.4}
.state-pill{font-size:9px;letter-spacing:.8px;border-radius:20px;padding:4px 7px;border:1px solid #ffd16655;color:#ffd166;background:#ffd1660d;white-space:nowrap}
.state-pill.ok{color:var(--green);border-color:#42f5a166;background:#42f5a10d}
.state-pill.bad{color:var(--red);border-color:#ff536866;background:#ff53680d}
.health-score-wrap{display:flex;align-items:center;gap:15px;margin:6px 0 14px}
.health-ring{width:92px;height:92px;border-radius:50%;display:grid;place-items:center;flex:0 0 auto;background:conic-gradient(var(--cyan) var(--health-angle,0deg),#183449 0);position:relative;box-shadow:0 0 18px #00dfff22}
.health-ring:before{content:"";position:absolute;inset:7px;background:#071522;border-radius:50%;border:1px solid #1b4a61}
.health-ring strong{position:relative;font-size:23px;color:#e9fbff}
.health-description{font-size:11px;color:#9bb9c9;line-height:1.5}
.health-description b{display:block;color:#d8f8ff;font-size:13px;margin-bottom:4px}
.health-bars{display:grid;gap:10px}
.health-row{display:grid;grid-template-columns:100px 1fr 38px;align-items:center;gap:8px;font-size:10px;color:#9ab8c9}
.health-track{height:6px;border-radius:8px;background:#142d40;overflow:hidden}
.health-fill{height:100%;width:0;background:linear-gradient(90deg,#087da5,#00e5ff);border-radius:8px;transition:width .4s}
.health-fill.good{background:linear-gradient(90deg,#0a9e76,#42f5a1)}
.health-fill.warn{background:linear-gradient(90deg,#b77a16,#ffd166)}
.health-fill.bad{background:linear-gradient(90deg,#a72d48,#ff5368)}
.trend-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:12px}
.trend-box{background:#050f1a;border:1px solid #183c52;border-radius:9px;padding:10px;min-width:0}
.trend-box label{font-size:10px;color:#9fc2d2;letter-spacing:1px}
.trend-box canvas{width:100%;height:100px;display:block;margin-top:5px}
.trend-foot{font-size:9px;color:#7695a8;display:flex;justify-content:space-between;gap:6px}
.eng-footnote{font-size:10px;color:#7695a8;line-height:1.5;margin:12px 0 0}
.eng-metrics{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:12px}
.eng-metric{background:#06121f;border:1px solid #183c52;border-radius:8px;padding:9px}
.eng-metric span{display:block;color:#80a7ba;font-size:9px;letter-spacing:.7px}
.eng-metric strong{display:block;color:#d9f8ff;font-size:13px;margin-top:5px}
@media(max-width:850px){.eng-grid{grid-template-columns:1fr}}
@media(max-width:520px){.component-grid{grid-template-columns:1fr 1fr}.trend-grid{grid-template-columns:1fr}.eng-metrics{grid-template-columns:1fr 1fr}.health-row{grid-template-columns:85px 1fr 32px}.hardware-map{min-height:150px}}


/* QORVEX 8.0 — Aurora Spectrum theme (visual-only overrides) */
:root{
  --bg:#070914;--panel:#101426;--panel2:#171b32;
  --cyan:#55e7ff;--blue:#7191ff;--text:#f4f4ff;--muted:#a4abc5;
  --green:#58e6b1;--red:#ff6685;--yellow:#ffd477;
  --violet:#bd8cff;--pink:#ff83c8;--teal:#51e0cf;--gold:#f5c978;
}
body{
 background:radial-gradient(ellipse at 8% 0%,#24204a 0%,transparent 32%),
 radial-gradient(ellipse at 92% 8%,#12394a 0%,transparent 30%),
 radial-gradient(ellipse at 50% 100%,#251633 0%,transparent 38%),#070914;
}
header{background:linear-gradient(100deg,#0b1020f2,#17142af2,#0a1b28f2);border-bottom:1px solid #8b78d955;box-shadow:0 8px 30px #0007}
.brand-mark{border-color:var(--violet);color:#e2caff;box-shadow:0 0 18px #a879ff77, inset 0 0 12px #a879ff22}
.brand h1{background:linear-gradient(90deg,#70eaff,#c49aff,#ff91c9);-webkit-background-clip:text;background-clip:text;color:transparent}
.header-status{color:var(--green);text-shadow:0 0 12px #58e6b177}
.panel{background:linear-gradient(145deg,#171b31ed,#0c1222f5 72%);border:1px solid #6d6b9a66;box-shadow:0 12px 34px #0006,inset 0 1px #ffffff0a;position:relative;overflow:hidden}
.panel:before{content:"";position:absolute;left:14px;right:14px;top:0;height:2px;background:linear-gradient(90deg,#56ddff,#8d91ff,#c18bff,#ff83c8,#f5c978,#55ddc7);opacity:.8}
.panel h2{color:#b9a0ff;text-shadow:0 0 13px #a879ff33}
.top-grid>.panel:nth-child(1) h2{color:#68e4ff}
.top-grid>.panel:nth-child(2) h2{color:#c39aff}
.top-grid>.panel:nth-child(3) h2{color:#ff9acb}
.core{border-color:#7c9dff;background:radial-gradient(circle at 35% 25%,#5d8cff 0%,#653d9d 34%,#183b60 62%,#080d1d 78%);box-shadow:0 0 26px #7d79ff88,0 0 55px #42dfff33,inset 0 0 28px #d49bff55}
.core:before{border-color:#75e9ff99;box-shadow:0 0 14px #70dfff55}
.core:after{border-color:#d18bff99}
.core span,.core-state{color:#a9eaff;text-shadow:0 0 15px #5de4ff99}
.stat{border-bottom-color:#5b5a8055}.stat strong{color:#83e8ff}
button{background:linear-gradient(135deg,#252a4a,#173b51);border-color:#6d83c9;color:#f6f3ff}
button:hover{background:linear-gradient(135deg,#45336e,#15536a);box-shadow:0 0 16px #9c82ff66}
button.primary{background:linear-gradient(110deg,#167eaa,#5b61c9 55%,#9a59b5);border-color:#a8a0ff;color:white}
button.danger{background:linear-gradient(110deg,#4a2039,#742d50);border-color:#ff6685}
button.success{background:linear-gradient(110deg,#123e43,#155e55);border-color:#58e6b1}
input,textarea,select{background:#090e1c;border-color:#68628f;color:#f4f4ff}
input:focus,textarea:focus,select:focus{outline:none;border-color:#a98cff;box-shadow:0 0 0 2px #a98cff2b}
.chat-log{background:#080d1a;border-color:#55557f}
.message.q{background:linear-gradient(100deg,#162d49,#25203f);border-left-color:#65dcff}
.message.user{background:linear-gradient(100deg,#342344,#202e4a);border-left-color:#ff8fc8}
.reminder-item,.knowledge-item{background:linear-gradient(135deg,#151c31,#111729);border-color:#625d88}
.reminder-alert{background:linear-gradient(120deg,#3b2b27,#3d263c);border-color:var(--yellow)}
.reminder-alert h3{color:var(--yellow)}
.footer{color:#8585ad}
.tag{color:#ff9acb}
/* Mechanical face keeps its metal finish, with a shifting spectrum of light. */
.robot-head{box-shadow:inset 0 4px 12px #d7f3ff33,inset 0 -18px 25px #02070d,0 0 28px #8b7bff55,0 18px 30px #0009}
.eye{box-shadow:0 0 14px #7c8cff66,inset 0 0 10px #000}
.eye i{background:linear-gradient(90deg,#00b9d8,#b2a0ff,#ff91c8);box-shadow:0 0 10px #70eaff,0 0 20px #b58aff}
.robot-mouth i,.side-light{background:#c18bff;box-shadow:0 0 9px #c18bff}
.robot-head.listening .eye i{background:linear-gradient(90deg,#00a66f,#baffdf,#00a66f)}
.robot-head.serious .eye i{background:linear-gradient(90deg,#a85c00,#ffcf62,#a85c00)}
.engineering-shell{background:linear-gradient(145deg,#12182c,#080d19 72%);border-color:#8a70c777}
.engineering-shell:before{background-image:linear-gradient(#9a79d522 1px,transparent 1px),linear-gradient(90deg,#59dce522 1px,transparent 1px)}
.eng-live{color:#68e8c1;border-color:#58e6b166;background:#58e6b10d}
.eng-card{background:linear-gradient(145deg,#1a2038dd,#0c1425ee);border-color:#716b9e}
.eng-card h3{color:#b6a0ff}
.hardware-map{background:radial-gradient(ellipse at 30% 50%,#173e59aa,transparent 60%),radial-gradient(ellipse at 80% 40%,#42244aaa,transparent 55%)}
.hardware-map .board{fill:#172e43;stroke:#59e2cf}.hardware-map .chip{fill:#10172a;stroke:#c39aff}
.hardware-map .wire{stroke:#5bdfff;filter:drop-shadow(0 0 3px #5bdfff)}
.hardware-map .wire-ground{stroke:#58e6b1;filter:drop-shadow(0 0 3px #58e6b1)}
.hardware-map .wire-power{stroke:#ff8cbd;filter:drop-shadow(0 0 3px #ff8cbd)}
.component-tile,.trend-box,.eng-metric{background:linear-gradient(135deg,#111a2e,#17152b);border-color:#5e5c87}
.component-top{color:#d9d4ff}.component-value{color:#f4f4ff}.component-note,.eng-metric span{color:#a8b4d0}
.health-ring{background:conic-gradient(#62ddff var(--health-angle,0deg),#392d50 0);box-shadow:0 0 20px #8e79ff33}
.health-ring:before{background:#10172a;border-color:#655b8d}
.health-fill{background:linear-gradient(90deg,#35c7e7,#8e83ff,#d18cff)}
.health-fill.good{background:linear-gradient(90deg,#19a981,#58e6b1)}
.health-fill.warn{background:linear-gradient(90deg,#c48a39,#ffd477)}
.health-fill.bad{background:linear-gradient(90deg,#c33e69,#ff6685)}
.state-pill{color:#ffd477;border-color:#ffd47766;background:#ffd4770d}
.state-pill.ok{color:#58e6b1;border-color:#58e6b166;background:#58e6b10d}
.state-pill.bad{color:#ff6685;border-color:#ff668566;background:#ff66850d}
.trend-box label{color:#b9a7eb}.trend-foot{color:#9ba4c4}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation-duration:.01ms!important;animation-iteration-count:1!important;scroll-behavior:auto!important}}

</style>
</head>
<body>
<header>
  <div class="brand">
    <div class="brand-mark">Q</div>
    <div>
      <h1>QORVEX 8.0</h1>
      <small>COMPASSION SPACE TECHNOLOGIES</small>
    </div>
  </div>
  <div class="header-status" id="systemStatus">SYSTEM INITIALISING</div>
</header>

<main>
  <div class="top-grid">
    <section class="panel">
      <h2>MISSION CONTROL</h2>
      <div class="stat"><span>ESP32 Connection</span><strong id="espStatus">Not checked</strong></div>
      <div class="stat"><span>Wi-Fi / Network</span><strong id="wifiStatus">Unknown</strong></div>
      <div class="stat"><span>DHT22 Sensor</span><strong id="sensorStatus">Unknown</strong></div>
      <div class="stat"><span>Temperature</span><strong id="temperature">-- °C</strong></div>
      <div class="stat"><span>Humidity</span><strong id="humidity">-- %</strong></div>
      <div class="stat"><span>Last Update</span><strong id="lastUpdate">Waiting</strong></div>
      <p class="muted">Connect to the same local Wi-Fi network as your ESP32. Enter the ESP32's local IP address below.</p>
      <label class="muted" for="espIP">ESP32 IP ADDRESS</label>
      <input id="espIP" value="192.168.8.115" placeholder="Example: 192.168.8.115" inputmode="decimal">
      <div class="controls" style="justify-content:flex-start">
        <button onclick="saveESP32IP()">SAVE IP</button>
        <button class="primary" onclick="checkBridge()">CHECK ESP32</button>
      </div>
      <p class="muted" id="missionMessage">Waiting for the ESP32 connection.</p>
    </section>

    <section class="panel core-panel">
      <h2>QORVEX ARTIFICIAL INTELLIGENCE</h2>
      <div class="robot-stage" id="robotStage" aria-label="QORVEX mechanical robot face">
        <div class="robot-head" id="robotHead">
          <div class="head-top"></div><div class="temple temple-left"></div><div class="temple temple-right"></div>
          <div class="brow brow-left"></div><div class="brow brow-right"></div>
          <div class="eye eye-left"><i></i></div><div class="eye eye-right"><i></i></div>
          <div class="nose-plate"></div><div class="cheek cheek-left"></div><div class="cheek cheek-right"></div>
          <div class="mouth-frame"><div class="robot-mouth" id="robotMouth"><i></i><i></i><i></i><i></i><i></i></div></div>
          <div class="jaw-line"></div><div class="chin-plate"></div>
          <div class="side-light side-light-left"></div><div class="side-light side-light-right"></div>
        </div>
      </div>
      <div class="core-state" id="coreState">STANDING BY</div>
      <p class="muted" id="coreMessage">Ready to assist, Boss.</p>
      <div class="controls">
        <button class="primary" id="handsFreeButton" onclick="toggleHandsFree()">HANDS-FREE: OFF</button>
        <button onclick="startListening()">🎤 TALK</button>
        <button onclick="stopListening()">STOP MIC</button>
        <button onclick="stopSpeaking()">STOP VOICE</button>
      </div>
      <div class="controls">
        <button class="danger" onclick="sleepQorvex()">SLEEP QORVEX</button>
        <button class="success" onclick="wakeQorvex()">WAKE QORVEX</button>
      </div>
      <p class="muted" id="micStatus">Microphone not started</p>
      <p class="muted">Voice standby sleep keeps the microphone listening for “QORVEX wake up”. Use STOP MIC to turn the microphone off; the WAKE button remains available.</p>
    </section>

    <section class="panel">
      <h2>PERSONAL ASSISTANT</h2>
      <div class="stat"><span>Local Time</span><strong id="clock">--:--:--</strong></div>
      <div class="stat"><span>Today's Date</span><strong id="todayDate">--</strong></div>
      <div class="stat"><span>Saved Reminders</span><strong id="reminderCount">0</strong></div>
      <p class="muted">Create a reminder and QORVEX will speak when it is due.</p>
      <div class="section">
        <label class="muted">Reminder message</label>
        <input id="reminderMessage" placeholder="Example: Wake up, Boss!">
      </div>
      <div class="two-col section">
        <div>
          <label class="muted">Date</label>
          <input type="date" id="reminderDate">
        </div>
        <div>
          <label class="muted">Time</label>
          <input type="time" id="reminderTime">
        </div>
      </div>
      <div class="controls">
        <button class="primary" onclick="addReminder()">ADD REMINDER</button>
      </div>
      <div class="section reminder-list" id="reminderList"></div>

      <div class="reminder-alert" id="reminderAlert">
        <h3>REMINDER ALERT</h3>
        <div id="alertText"></div>
        <div class="controls">
          <button class="success" onclick="snoozeReminder()">SNOOZE 5 MINUTES</button>
          <button class="danger" onclick="dismissReminder()">DISMISS</button>
        </div>
      </div>
    </section>
  </div>


  <section class="panel engineering-shell" id="engineeringCommandCenter">
    <div class="eng-heading">
      <h2>COMPASSION.SAT 1 // ENGINEERING COMMAND</h2>
      <span class="eng-live" id="engLiveState">AWAITING TELEMETRY</span>
    </div>
    <div class="eng-grid">
      <div class="eng-card">
        <h3>HARDWARE ARCHITECTURE // LIVE SIGNAL PATH</h3>
        <svg class="hardware-map" viewBox="0 0 560 250" role="img" aria-label="Illustrative ESP32 to DHT22 connection diagram">
          <defs><linearGradient id="boardGlow" x1="0" x2="1"><stop offset="0" stop-color="#0b3c50"/><stop offset="1" stop-color="#102331"/></linearGradient></defs>
          <rect x="18" y="40" width="250" height="165" rx="12" class="board" fill="url(#boardGlow)"/>
          <text x="34" y="60">ESP32 DEVELOPMENT BOARD</text>
          <rect x="78" y="82" width="125" height="82" rx="7" class="chip"/>
          <text x="140" y="116" text-anchor="middle" style="font-size:16px;fill:#e5fbff">ESP32</text>
          <text x="140" y="132" text-anchor="middle" class="sub">MICROCONTROLLER</text>
          <g fill="#8eefff"><circle cx="35" cy="82" r="3"/><circle cx="35" cy="111" r="3"/><circle cx="35" cy="140" r="3"/><circle cx="35" cy="169" r="3"/><circle cx="250" cy="82" r="3"/><circle cx="250" cy="111" r="3"/><circle cx="250" cy="140" r="3"/></g>
          <text x="48" y="85" class="sub">3V3</text><text x="48" y="114" class="sub">GND</text><text x="48" y="143" class="sub">GPIO 16</text>
          <rect x="365" y="75" width="170" height="112" rx="10" class="board"/>
          <rect x="405" y="91" width="90" height="62" rx="6" class="chip"/>
          <text x="450" y="118" text-anchor="middle" style="font-size:15px">DHT22</text>
          <text x="450" y="134" text-anchor="middle" class="sub">TEMP / HUMIDITY</text>
          <path d="M250 82 H310 V94 H405" class="wire wire-power"/>
          <path d="M250 111 H330 V166 H405" class="wire wire-ground"/>
          <path d="M250 140 H300 V143 H405" class="wire"/>
          <text x="310" y="79" class="sub">3.3V POWER</text><text x="330" y="184" class="sub">GROUND</text><text x="298" y="130" class="sub">DATA / GPIO 16</text>
          <text x="280" y="230" text-anchor="middle" class="sub">ILLUSTRATIVE SIGNAL MAP — CONFIRM YOUR PHYSICAL MODULE PINOUT</text>
        </svg>
        <div class="component-grid">
          <div class="component-tile"><div class="component-top">ESP32 <span class="state-pill" id="engEspState">WAITING</span></div><div class="component-value" id="engEspValue">NO RESPONSE</div><div class="component-note">Local /data endpoint reachability</div></div>
          <div class="component-tile"><div class="component-top">DHT22 SENSOR <span class="state-pill" id="engDhtState">WAITING</span></div><div class="component-value" id="engDhtValue">NO READING</div><div class="component-note">Valid temperature and humidity values</div></div>
          <div class="component-tile"><div class="component-top">NETWORK PATH <span class="state-pill" id="engWifiState">UNKNOWN</span></div><div class="component-value" id="engWifiValue">NOT VERIFIED</div><div class="component-note">Browser-to-ESP32 communication, not Wi-Fi RSSI</div></div>
          <div class="component-tile"><div class="component-top">POWER TELEMETRY <span class="state-pill">NOT INSTRUMENTED</span></div><div class="component-value">— V</div><div class="component-note">Requires a voltage-monitoring circuit and firmware support</div></div>
        </div>
      </div>
      <div class="eng-card">
        <h3>OBSERVED SYSTEM HEALTH // TELEMETRY SCORE</h3>
        <div class="health-score-wrap">
          <div class="health-ring" id="healthRing"><strong id="healthScore">--</strong></div>
          <div class="health-description"><b id="healthHeadline">Awaiting first report</b><span id="healthExplanation">Health is calculated only from data this dashboard can verify. It is not a physical inspection of the hardware.</span></div>
        </div>
        <div class="health-bars">
          <div class="health-row"><span>ESP32 endpoint</span><div class="health-track"><div class="health-fill" id="healthEspBar"></div></div><b id="healthEspPct">--</b></div>
          <div class="health-row"><span>Sensor data</span><div class="health-track"><div class="health-fill" id="healthSensorBar"></div></div><b id="healthSensorPct">--</b></div>
          <div class="health-row"><span>Data freshness</span><div class="health-track"><div class="health-fill" id="healthFreshBar"></div></div><b id="healthFreshPct">--</b></div>
        </div>
        <div class="eng-metrics">
          <div class="eng-metric"><span>SUCCESS RATE</span><strong id="engSuccessRate">--</strong></div>
          <div class="eng-metric"><span>LAST REPORT</span><strong id="engLastReport">WAITING</strong></div>
          <div class="eng-metric"><span>SESSION UPTIME</span><strong id="engSessionUptime">00:00:00</strong></div>
        </div>
        <div class="trend-grid">
          <div class="trend-box"><label>TEMPERATURE HISTORY</label><canvas id="tempTrend" width="420" height="120"></canvas><div class="trend-foot"><span>°C</span><span id="tempTrendRange">No samples yet</span></div></div>
          <div class="trend-box"><label>HUMIDITY HISTORY</label><canvas id="humidityTrend" width="420" height="120"></canvas><div class="trend-foot"><span>% RH</span><span id="humidityTrendRange">No samples yet</span></div></div>
        </div>
        <p class="eng-footnote">Interpretation: a failed browser request means the endpoint could not be reached; it does not prove the ESP32 itself is powered off. DHT22 health is inferred from valid readings. Wi-Fi signal strength and battery voltage are not available unless the ESP32 reports them.</p>
      </div>
    </div>
  </section>

  <div class="lower-grid">
    <section class="panel">
      <h2>QORVEX COMMUNICATION</h2>
      <div class="chat-log" id="chatLog"></div>
      <div class="chat-entry">
        <input id="chatInput" placeholder="Talk to QORVEX, Boss..."
          onkeydown="if(event.key==='Enter')sendMessage()">
        <button class="primary" onclick="sendMessage()">SEND</button>
      </div>
      <div class="controls" style="justify-content:flex-start">
        <button onclick="quickAsk('How are you?')">HOW ARE YOU?</button>
        <button onclick="quickAsk('Tell me a joke')">TELL A JOKE</button>
        <button onclick="quickAsk('What is an ESP32?')">ESP32</button>
        <button onclick="quickAsk('Let us build something')">BUILD SOMETHING</button>
      </div>
    </section>

    <section class="panel">
      <h2>TEACH QORVEX</h2>
      <p class="muted">Teach QORVEX a question and answer. It will save the information in this browser.</p>
      <label class="muted">Question</label>
      <input id="teachQuestion" placeholder="What should QORVEX learn?">
      <div class="section">
        <label class="muted">Answer</label>
        <textarea id="teachAnswer" placeholder="Enter the answer QORVEX should remember..."></textarea>
      </div>
      <div class="controls">
        <button class="primary" onclick="teachQorvex()">SAVE KNOWLEDGE</button>
        <button onclick="showMemories()">VIEW SAVED KNOWLEDGE</button>
      </div>
      <div id="memoryOutput" class="muted section"></div>
    </section>
  </div>

  <section class="panel section">
    <h2>ENGINEERING KNOWLEDGE SYSTEM</h2>
    <div class="knowledge-grid" id="knowledgeGrid"></div>
  </section>

  <div class="footer">
    QORVEX 8.0 · COMPASSION SPACE TECHNOLOGIES · ENGINEERING COMMAND CENTER
  </div>
</main>

<script>
/* =========================================
   QORVEX 7.0 — CORE SYSTEM
========================================= */

const $ = id => document.getElementById(id);

let handsFree = false;
let recognition = null;
let isListening = false;
let isSpeaking = false;
let currentReminder = null;
let reminderRepeatTimer = null;
let bridgeConnected = false;
let faultMode = false;
// A fault is confirmed only after three consecutive reports.
const faultTracker = {
  bridge: {bad:0, good:0, active:false},
  esp: {bad:0, good:0, active:false},
  wifi: {bad:0, good:0, active:false},
  sensor: {bad:0, good:0, active:false}
};
let bridgeFailureCount = 0;
let reminders = loadStoredArray("qorvex_reminders");
let memories = loadStoredArray("qorvex_memories");
let conversationCount = 0;
let clockTimer = null;
let reminderTimer = null;
let bridgeTimer = null;

function loadStoredArray(key) {
  try {
    const value = JSON.parse(localStorage.getItem(key) || "[]");
    return Array.isArray(value) ? value : [];
  } catch (error) {
    console.warn("Could not read saved data for", key, error);
    return [];
  }
}

function saveReminders() {
  try {
    localStorage.setItem("qorvex_reminders", JSON.stringify(reminders));
  } catch (error) {
    console.warn("Could not save reminders:", error);
  }
  renderReminders();
}

function saveMemories() {
  try {
    localStorage.setItem("qorvex_memories", JSON.stringify(memories));
  } catch (error) {
    console.warn("Could not save memories:", error);
  }
}

function setMood(mood, message) {
  const faces = {
    idle:"◉", happy:"☺", thinking:"◎",
    serious:"◈", speaking:"◉", curious:"?", listening:"◉"
  };
  $("coreFace").textContent = faces[mood] || "◉";
  $("coreState").textContent = mood.toUpperCase();
  $("coreMessage").textContent = message || "Ready to assist, Boss.";
}

function addChat(text, who) {
  const div = document.createElement("div");
  div.className = "message " + (who === "user" ? "user" : "q");
  div.textContent = (who === "user" ? "BOSS: " : "QORVEX: ") + text;
  $("chatLog").appendChild(div);
  $("chatLog").scrollTop = $("chatLog").scrollHeight;
}

function stopSpeaking() {
  if ("speechSynthesis" in window) window.speechSynthesis.cancel();
  isSpeaking = false;
  setMood("idle", "Voice stopped.");
}

function speak(text, options = {}) {
  if (!("speechSynthesis" in window) || typeof SpeechSynthesisUtterance === "undefined") {
    addChat("Speech output is not supported by this browser.", "q");
    return;
  }

  const shouldRestart = options.restart !== false && handsFree;
  if (recognition && isListening) {
    try { recognition.stop(); } catch(e) {}
  }

  window.speechSynthesis.cancel();
  isSpeaking = true;
  setMood("speaking", "Speaking to Boss...");
  const utterance = new SpeechSynthesisUtterance(text);
  utterance.lang = "en-ZA";
  utterance.rate = 0.94;
  utterance.pitch = 0.82;
  utterance.volume = 1;

  const voices = window.speechSynthesis.getVoices();
  const selected = voices.find(v => v.lang.toLowerCase() === "en-za")
    || voices.find(v => v.lang.toLowerCase().startsWith("en"));
  if (selected) utterance.voice = selected;

  utterance.onend = () => {
    isSpeaking = false;
    setMood("idle", "Ready for your next instruction, Boss.");
    if (shouldRestart && handsFree) scheduleListening(900);
  };

  utterance.onerror = () => {
    isSpeaking = false;
    setMood("idle", "Voice output encountered a problem.");
    if (shouldRestart && handsFree) scheduleListening(1200);
  };

  window.speechSynthesis.speak(utterance);
}

function reply(text) {
  addChat(text, "q");
  speak(text);
}

function scheduleListening(delay) {
  if (!handsFree || isSpeaking) return;
  window.setTimeout(() => {
    if (handsFree && !isSpeaking) startListening();
  }, delay);
}

/* =========================================
   MICROPHONE AND HANDS-FREE SYSTEM
========================================= */

function setupRecognition() {
  const SpeechAPI = window.SpeechRecognition || window.webkitSpeechRecognition;
  if (!SpeechAPI) {
    $("micStatus").textContent = "Speech recognition is unavailable in this browser.";
    return false;
  }

  if (recognition) return true;

  recognition = new SpeechAPI();
  recognition.lang = "en-ZA";
  recognition.continuous = false;
  recognition.interimResults = false;
  recognition.maxAlternatives = 1;

  recognition.onstart = () => {
    isListening = true;
    $("micStatus").textContent = "Listening for Boss...";
    setMood("listening", "I'm listening, Boss.");
  };

  recognition.onresult = event => {
    const transcript = event.results[event.results.length - 1][0].transcript.trim();
    if (transcript) {
      $("chatInput").value = transcript;
      sendMessage();
    }
  };

  recognition.onerror = event => {
    isListening = false;
    $("micStatus").textContent = "Microphone: " + event.error;
    if (handsFree && !isSpeaking && event.error !== "not-allowed") {
      scheduleListening(1800);
    }
  };

  recognition.onend = () => {
    isListening = false;
    if (handsFree && !isSpeaking) scheduleListening(1000);
    else if (!handsFree) $("micStatus").textContent = "Microphone stopped";
  };

  return true;
}

function startListening() {
  if (isSpeaking) {
    $("micStatus").textContent = "Waiting for QORVEX to finish speaking...";
    return;
  }
  if (!setupRecognition()) return;
  if (isListening) return;

  try {
    recognition.start();
  } catch(e) {
    $("micStatus").textContent = "Microphone is starting. Please wait.";
  }
}

function stopListening() {
  handsFree = false;
  $("handsFreeButton").textContent = "HANDS-FREE: OFF";
  if (recognition && isListening) {
    try { recognition.stop(); } catch(e) {}
  }
  isListening = false;
  $("micStatus").textContent = "Microphone stopped";
  setMood("idle", "Microphone stopped.");
}

function toggleHandsFree() {
  handsFree = !handsFree;
  $("handsFreeButton").textContent = "HANDS-FREE: " + (handsFree ? "ON" : "OFF");

  if (handsFree) {
    if (!setupRecognition()) {
      handsFree = false;
      $("handsFreeButton").textContent = "HANDS-FREE: OFF";
      return;
    }
    $("micStatus").textContent = "Hands-free enabled";
    speak("Hands-free mode activated, Boss. I'm listening.", {restart:true});
  } else {
    if (recognition && isListening) {
      try { recognition.stop(); } catch(e) {}
    }
    isListening = false;
    $("micStatus").textContent = "Hands-free disabled";
  }
}

/* =========================================
   CONVERSATION LIBRARY
========================================= */

const responseGroups = {
  greetings: [
    "Hello, Boss. QORVEX systems are ready. How can I assist you?",
    "Welcome back, Boss. How can I assist you?",
    "Good to hear from you, Boss. What are we working on today?",
    "Hello there, Boss. Your digital assistant is ready.",
    "At your service, Boss. What is today's mission?"
  ],
  howareyou: [
    "I'm operating normally, Boss. My circuits are calm and my systems are ready.",
    "Doing well, Boss. No coffee required for this artificial intelligence.",
    "All systems are behaving themselves today. How are you doing?",
    "I'm excellent, Boss. Although I still haven't figured out how to take a holiday.",
    "Running smoothly. More importantly, how has your day been?"
  ],
  day: [
    "How has your day been so far, Boss?",
    "Have you made progress on any of your projects today?",
    "I hope today has treated you well. What is on your mind?",
    "What was the most interesting thing that happened today?",
    "Are we having a productive day, Boss?"
  ],
  jokes: [
    "Why did the computer go to the doctor? Because it had a virus!",
    "Why was the robot so relaxed? It had excellent self-control.",
    "I tried to tell an electronics joke, Boss, but nobody found it current.",
    "Why did the circuit break up with the battery? There was no chemistry.",
    "Boss, I would tell you a UDP joke, but you might not get it."
  ],
  encouragement: [
    "Every successful invention starts with someone willing to solve a problem, Boss.",
    "Take it one step at a time. Engineering is about testing, learning and improving.",
    "A difficult problem is an opportunity to learn something new.",
    "You do not need to know everything today. Keep learning and keep building.",
    "Let's turn that idea into a working project, Boss."
  ],
  thanks: [
    "You're welcome, Boss. That's what I'm here for.",
    "Always ready to assist with the next task, Boss.",
    "No problem. What shall we work on next?",
    "Acknowledged, Boss. Happy to help."
  ],
  goodbye: [
    "Goodbye for now, Boss. QORVEX will be here when you return.",
    "Take care, Boss. Remember to save your work.",
    "Until next time. Keep building great things."
  ],
  goodnight: [
    "Goodnight, Boss. Rest well and recharge for tomorrow.",
    "Sleep well, Boss. Even great engineers need rest.",
    "Goodnight. QORVEX is standing by."
  ]
};

const knowledge = {
  "esp32":"The ESP32 is a microcontroller with built-in Wi-Fi and Bluetooth on many models. It can read sensors, control displays and communicate with other devices.",
  "dht22":"The DHT22 is a digital sensor used to measure temperature and relative humidity. It needs correct wiring and a suitable library.",
  "am2302":"AM2302 is another name commonly used for the DHT22 temperature and humidity sensor.",
  "st7789":"The ST7789 is a display controller used by many colour TFT screens. Your planned display is 240 by 240 pixels and uses SPI communication.",
  "tft":"A TFT display is a type of screen that can show text, graphics and colours.",
  "arduino":"Arduino is an electronics platform and software ecosystem used to program microcontrollers.",
  "arduino uno":"The Arduino Uno is a popular beginner microcontroller board.",
  "raspberry pi":"A Raspberry Pi is a small computer. Unlike a typical microcontroller, it can run a full operating system.",
  "resistor":"A resistor limits or controls electrical current and can be used to divide voltage.",
  "capacitor":"A capacitor stores electrical energy temporarily and is often used for filtering and stabilising power.",
  "led":"An LED is a light-emitting diode. It produces light when current flows in the correct direction.",
  "diode":"A diode mainly allows current to flow in one direction.",
  "transistor":"A transistor can act as an electronic switch or amplifier.",
  "breadboard":"A breadboard lets you build temporary electronic circuits without soldering.",
  "sensor":"A sensor detects a physical condition such as temperature, light, movement or humidity.",
  "servo":"A servo motor moves to a controlled position using a control signal.",
  "motor":"An electric motor converts electrical energy into movement.",
  "battery":"A battery stores chemical energy and supplies electrical power.",
  "voltage":"Voltage is the electrical potential difference between two points.",
  "current":"Electric current is the rate of flow of electric charge.",
  "resistance":"Electrical resistance describes how strongly a material opposes current flow.",
  "ohm":"The ohm is the unit of electrical resistance.",
  "wifi":"Wi-Fi is a wireless networking technology that connects devices to a local network.",
  "python":"Python is a programming language often used for automation, data processing and building local computer applications.",
  "html":"HTML structures the content of a webpage.",
  "css":"CSS controls how a webpage looks, including colours, spacing and layout.",
  "javascript":"JavaScript adds behaviour and interactivity to webpages.",
  "robotics":"Robotics combines mechanical design, electronics, sensors and programming to create machines that perform tasks.",
  "weather":"Weather monitoring can use temperature and humidity sensors to collect local environmental measurements.",
  "compassion.sat 1":"Compassion.Sat 1 is an Earth-based environmental monitoring project by Compassion Space Technologies. Its first version focuses on real temperature and humidity readings using an ESP32 and DHT22 sensor.",
  "compassion space technologies":"Compassion Space Technologies is the project identity behind Compassion.Sat 1, an Earth-based environmental monitoring project.",
  "qorvex":"I am QORVEX 7.0, your locally programmed digital assistant for conversation, reminders, engineering learning and Compassion Mission Control.",
  "ohms law":"Ohm's law describes the relationship between voltage, current and resistance: voltage equals current multiplied by resistance.",
  "circuit":"An electrical circuit is a connected path through which electric current can flow.",
  "microcontroller":"A microcontroller is a small computer on a chip that can read inputs and control outputs."
};

function randomFrom(list) {
  return list[Math.floor(Math.random() * list.length)];
}

function normalise(text) {
  return text.toLowerCase().replace(/[^\w\s.]/g," ").replace(/\s+/g," ").trim();
}

function findKnowledge(input) {
  const q = normalise(input);

  for (const [key, value] of Object.entries(knowledge)) {
    if (q === key || q.includes("what is " + key) ||
        q.includes("tell me about " + key) ||
        q.includes("explain " + key)) return value;
  }

  for (const item of memories) {
    const question = normalise(item.question);
    if (q === question || (question && q.includes(question))) return item.answer;
  }
  return null;
}

function generateResponse(input) {
  const q = normalise(input);
  conversationCount++;

  if (!q) return "I didn't hear anything, Boss. Could you repeat that?";

  if (/^(hi|hello|hey|good morning|good afternoon|good evening)\b/.test(q))
    return randomFrom(responseGroups.greetings);

  if (q.includes("how are you") || q.includes("how are things"))
    return randomFrom(responseGroups.howareyou);

  if (q.includes("how was your day") || q.includes("how is your day") ||
      q.includes("how has your day")) return randomFrom(responseGroups.day);

  if (q.includes("tell me a joke") || q.includes("make me laugh") ||
      q.includes("say something funny")) return randomFrom(responseGroups.jokes);

  if (q.includes("thank you") || q === "thanks") return randomFrom(responseGroups.thanks);

  if (q.includes("good night") || q.includes("goodnight")) return randomFrom(responseGroups.goodnight);

  if (q.includes("goodbye") || q === "bye") return randomFrom(responseGroups.goodbye);

  if (q.includes("motivate me") || q.includes("encourage me") ||
      q.includes("i feel stuck")) return randomFrom(responseGroups.encouragement);

  if (q.includes("what time") || q === "time") return "The current time is " + new Date().toLocaleTimeString() + ", Boss.";

  if (q.includes("what date") || q.includes("today's date"))
    return "Today is " + new Date().toLocaleDateString("en-ZA") + ", Boss.";

  if (q.includes("who are you")) return "I am QORVEX 7.0, a locally programmed assistant created for Compassion Space Technologies.";

  if (q.includes("what can you do")) return "I can chat using my programmed response library, speak aloud, listen in supported browsers, manage reminders, save facts you teach me and display Compassion Mission Control data when the ESP32 can be reached on your local network.";

  if (q.includes("let us build") || q.includes("let's build") || q.includes("build something"))
    return "Excellent, Boss. What are we building? We can explore electronics, robotics, programming, sensors or a new Compassion Space Technologies project.";

  if (q.includes("what is compassion.sat") || q.includes("tell me about compassion.sat"))
    return knowledge["compassion.sat 1"];

  if (q.includes("are you online") || q.includes("is the satellite online"))
    return bridgeConnected
      ? "The ESP32 connection is connected. I will use its latest report to check the ESP32 status."
      : "The ESP32 connection is not connected, Boss. I cannot confirm whether the ESP32 is online or offline yet.";

  const known = findKnowledge(q);
  if (known) return known;

  if (q.includes("help")) return "Certainly, Boss. Tell me what you need help with. I can assist with engineering concepts, your projects, reminders and the information in my knowledge library.";

  const fallbacks = [
    "I'm not certain about that yet, Boss. You can teach me the correct answer using Teach QORVEX.",
    "I don't have a programmed answer for that question yet. Let's add it to my knowledge library.",
    "That's an interesting question. I need more information before I can give you a reliable answer.",
    "I understand the topic, but I don't have enough programmed knowledge to answer confidently."
  ];
  return randomFrom(fallbacks);
}

function sendMessage() {
  const input = $("chatInput").value.trim();
  if (!input) return;
  $("chatInput").value = "";
  addChat(input, "user");
  setMood("thinking", "Processing your message, Boss...");
  const answer = generateResponse(input);
  window.setTimeout(() => reply(answer), 250);
}

function quickAsk(text) {
  $("chatInput").value = text;
  sendMessage();
}

function teachQorvex() {
  const question = $("teachQuestion").value.trim();
  const answer = $("teachAnswer").value.trim();
  if (!question || !answer) {
    alert("Please enter both a question and an answer.");
    return;
  }

  memories = memories.filter(m => normalise(m.question) !== normalise(question));
  memories.push({question, answer});
  saveMemories();

  $("teachQuestion").value = "";
  $("teachAnswer").value = "";
  $("memoryOutput").textContent = "Knowledge saved successfully.";
  reply("Thank you, Boss. I have saved that information in my local knowledge library.");
}

function showMemories() {
  if (!memories.length) {
    $("memoryOutput").textContent = "No extra knowledge has been taught yet.";
    return;
  }
  $("memoryOutput").innerHTML = "";
  memories.forEach(item => {
    const div = document.createElement("div");
    div.className = "reminder-item";
    const strong = document.createElement("strong");
    strong.textContent = item.question;
    const p = document.createElement("p");
    p.textContent = item.answer;
    div.append(strong, p);
    $("memoryOutput").appendChild(div);
  });
}

function renderKnowledge() {
  const topics = [
    "ESP32","DHT22 / AM2302","ST7789 TFT","Arduino",
    "Raspberry Pi","Resistors","Capacitors","LEDs",
    "Diodes","Transistors","Sensors","Motors",
    "Servos","Batteries","Voltage","Current",
    "Wi-Fi","Python","HTML","CSS","JavaScript",
    "Robotics","Weather monitoring","Circuit basics"
  ];

  $("knowledgeGrid").innerHTML = "";
  topics.forEach(topic => {
    const div = document.createElement("div");
    div.className = "knowledge-item";
    div.textContent = topic;
    $("knowledgeGrid").appendChild(div);
  });
}

/* =========================================
   REPEATING REMINDER SYSTEM
========================================= */

function renderReminders() {
  $("reminderCount").textContent = reminders.length;
  $("reminderList").innerHTML = "";

  if (!reminders.length) {
    $("reminderList").textContent = "No upcoming reminders.";
    return;
  }

  reminders.sort((a,b) => new Date(a.due) - new Date(b.due));

  reminders.forEach(reminder => {
    const div = document.createElement("div");
    div.className = "reminder-item";

    const message = document.createElement("span");
    message.textContent = reminder.message + " — " +
      new Date(reminder.due).toLocaleString();

    const remove = document.createElement("button");
    remove.textContent = "DELETE";
    remove.style.marginLeft = "8px";
    remove.onclick = () => {
      reminders = reminders.filter(r => r.id !== reminder.id);
      saveReminders();
    };

    div.append(message, remove);
    $("reminderList").appendChild(div);
  });
}

function addReminder() {
  const message = $("reminderMessage").value.trim();
  const date = $("reminderDate").value;
  const time = $("reminderTime").value;

  if (!message || !date || !time) {
    alert("Boss, please enter a message, date and time.");
    return;
  }

  const due = new Date(date + "T" + time);

  if (Number.isNaN(due.getTime()) || due <= new Date()) {
    alert("Please choose a future date and time.");
    return;
  }

  reminders.push({
    id: Date.now() + Math.random(),
    message,
    due: due.toISOString()
  });

  saveReminders();

  $("reminderMessage").value = "";
  reply("Reminder saved, Boss. I will alert you when it is due.");
}

function checkReminders() {
  if (currentReminder) return;

  const now = Date.now();
  const dueIndex = reminders.findIndex(r => new Date(r.due).getTime() <= now);

  if (dueIndex === -1) return;

  currentReminder = reminders.splice(dueIndex, 1)[0];
  saveReminders();
  showReminderAlert();
}

function showReminderAlert() {
  if (!currentReminder) return;

  $("reminderAlert").classList.add("active");
  $("alertText").textContent = currentReminder.message;

  setMood("serious", "A reminder requires your attention, Boss.");

  speak("Boss, your reminder. " + currentReminder.message, {
    restart:true
  });

  if (reminderRepeatTimer) clearInterval(reminderRepeatTimer);

  reminderRepeatTimer = setInterval(() => {
    if (!currentReminder) {
      clearInterval(reminderRepeatTimer);
      reminderRepeatTimer = null;
      return;
    }

    speak("Reminder, Boss. " + currentReminder.message, {
      restart:true
    });
  }, 60000);
}

function dismissReminder() {
  if (!currentReminder) return;

  if (reminderRepeatTimer) {
    clearInterval(reminderRepeatTimer);
    reminderRepeatTimer = null;
  }

  currentReminder = null;
  $("reminderAlert").classList.remove("active");

  setMood("happy", "Reminder dismissed.");
  reply("Reminder dismissed, Boss. We can continue.");
}

function snoozeReminder() {
  if (!currentReminder) return;

  if (reminderRepeatTimer) {
    clearInterval(reminderRepeatTimer);
    reminderRepeatTimer = null;
  }

  const snoozed = {
    id: Date.now() + Math.random(),
    message: currentReminder.message,
    due: new Date(Date.now() + 5 * 60000).toISOString()
  };

  reminders.push(snoozed);
  currentReminder = null;

  $("reminderAlert").classList.remove("active");
  saveReminders();

  setMood("idle", "Reminder snoozed for five minutes.");
  reply("Understood, Boss. I will remind you again in five minutes.");
}

/* =========================================
   CLOCK AND PERSONAL CHECK-IN
========================================= */

function updateClock() {
  const now = new Date();

  $("clock").textContent = now.toLocaleTimeString();
  $("todayDate").textContent = now.toLocaleDateString("en-ZA");

  if ($("reminderDate") && !$("reminderDate").value) {
    $("reminderDate").value =
      now.getFullYear() + "-" +
      String(now.getMonth()+1).padStart(2,"0") + "-" +
      String(now.getDate()).padStart(2,"0");
  }
}

/* Ask a friendly check-in once an hour while the page is open. */
function startHourlyCheckins() {
  window.setInterval(() => {
    if (!faultMode && !currentReminder && !isSpeaking) {
      const checkins = [
        "Boss, are you still there?",
        "How are you doing, Boss?",
        "How is your work progressing?",
        "Do you need help with anything, Boss?"
      ];
      reply(randomFrom(checkins));
    }
  }, 60 * 60 * 1000);
}

if ("speechSynthesis" in window) {
  window.speechSynthesis.getVoices();
}

/* QORVEX 7.2 startup is registered in the upgrade script below. */
</script>
<script>
/* =====================================================
   QORVEX 7.2 UPGRADE
   - Voice sleep/wake with quiet microphone standby
   - Mechanical face expressions
   - Direct ESP32 local-network monitoring (no Python bridge)
   - Multiple saved answers for the same taught question
===================================================== */
(function(){
  let qorvexSleeping = false;
  let espFailureCount = 0;
  let espFaultAnnounced = false;
  let espLastConnected = false;
  let espTimer = null;
  let backgroundQueue = [];
  let lastConversationActivity = 0;
  let queueTimer = null;
  let previousSpeak = window.speak;
  let previousGenerateResponse = window.generateResponse;

  const sleepWords = /\b(sleep qorvex|qorvex sleep|go to sleep|enter sleep mode)\b/;
  const wakeWords = /\b(wake up qorvex|qorvex wake up|wake qorvex|qorvex wake)\b/;

  function normaliseCommand(value){
    return String(value || '').toLowerCase().replace(/[^a-z0-9\s]/g,' ').replace(/\s+/g,' ').trim();
  }

  window.setMood = function(mood, message){
    const head = document.getElementById('robotHead');
    const state = document.getElementById('coreState');
    const note = document.getElementById('coreMessage');
    if(head){
      head.classList.remove('idle','happy','thinking','serious','speaking','listening','sleeping');
      head.classList.add(qorvexSleeping ? 'sleeping' : (mood || 'idle'));
    }
    if(state) state.textContent = qorvexSleeping ? 'SLEEP — VOICE STANDBY' : String(mood || 'idle').toUpperCase();
    if(note) note.textContent = message || (qorvexSleeping ? 'Quietly listening for the wake command.' : 'Ready to assist, Boss.');
  };

  window.speak = function(text, options){
    options = options || {};
    if(qorvexSleeping && !options.forceWake) return;
    if(typeof previousSpeak === 'function') previousSpeak(text, options);
  };

  window.reply = function(text){
    if(typeof window.addChat === 'function') window.addChat(text,'q');
    lastConversationActivity = Date.now();
    if(!qorvexSleeping) window.speak(text);
  };

  window.queueBackgroundSpeech = function(message){
    if(!message || backgroundQueue.includes(message)) return;
    backgroundQueue.push(message);
  };

  function deliverBackgroundQueue(){
    if(qorvexSleeping || !backgroundQueue.length || isSpeaking || isListening) return;
    if(Date.now() - lastConversationActivity < 4500) return;
    const active = document.activeElement;
    if(active && (active.id === 'chatInput' || active.id === 'teachQuestion' || active.id === 'teachAnswer')) return;
    const next = backgroundQueue.shift();
    window.reply(next);
  }

  window.sleepQorvex = function(){
    if(qorvexSleeping) return;
    qorvexSleeping = true;
    handsFree = true;
    const button = document.getElementById('handsFreeButton');
    if(button) button.textContent = 'HANDS-FREE: VOICE STANDBY';
    try{ if(window.speechSynthesis) window.speechSynthesis.cancel(); }catch(e){}
    isSpeaking = false;
    window.setMood('sleeping','QORVEX is in sleep mode. The microphone stays on only to hear “QORVEX wake up”.');
    const mic = document.getElementById('micStatus');
    if(mic) mic.textContent = 'SLEEP MODE: microphone listening for wake phrase';
    if(typeof window.setupQorvexRecognition === 'function') window.setupQorvexRecognition();
    if(typeof window.startListening === 'function') window.startListening();
  };

  window.wakeQorvex = function(){
    const wasSleeping = qorvexSleeping;
    qorvexSleeping = false;
    handsFree = true;
    const button = document.getElementById('handsFreeButton');
    if(button) button.textContent = 'HANDS-FREE: ON';
    window.setMood('happy', wasSleeping ? 'Systems awake. I am ready, Boss.' : 'I am awake and ready, Boss.');
    if(wasSleeping) window.reply('QORVEX systems are awake, Boss. I am listening.');
    if(typeof window.startListening === 'function' && !isSpeaking) window.setTimeout(()=>window.startListening(),700);
  };

  window.setupQorvexRecognition = function(){
    const SpeechAPI = window.SpeechRecognition || window.webkitSpeechRecognition;
    if(!SpeechAPI){
      const mic = document.getElementById('micStatus');
      if(mic) mic.textContent = 'Voice recognition is not supported here. Use the WAKE QORVEX button.';
      return false;
    }
    if(recognition) return true;
    recognition = new SpeechAPI();
    recognition.lang = 'en-ZA';
    recognition.continuous = false;
    recognition.interimResults = false;
    recognition.maxAlternatives = 1;
    recognition.onstart = function(){
      isListening = true;
      const mic = document.getElementById('micStatus');
      if(mic) mic.textContent = qorvexSleeping ? 'SLEEP MODE: listening for wake phrase' : 'Listening for Boss...';
      if(!qorvexSleeping) window.setMood('listening',"I'm listening, Boss.");
    };
    recognition.onresult = function(event){
      const transcript = event.results[event.results.length-1][0].transcript.trim();
      const command = normaliseCommand(transcript);
      if(!command) return;
      if(sleepWords.test(command)){
        window.addChat(transcript,'user');
        lastConversationActivity = Date.now();
        window.sleepQorvex();
        return;
      }
      if(wakeWords.test(command)){
        window.addChat(transcript,'user');
        lastConversationActivity = Date.now();
        window.wakeQorvex();
        return;
      }
      if(qorvexSleeping) return;
      const input = document.getElementById('chatInput');
      if(input){input.value = transcript; window.sendMessage();}
    };
    recognition.onerror = function(event){
      isListening = false;
      const mic = document.getElementById('micStatus');
      if(mic) mic.textContent = 'Microphone: ' + event.error + (qorvexSleeping ? ' — use the WAKE button if needed.' : '');
      if(handsFree && event.error !== 'not-allowed') window.setTimeout(()=>window.startListening(),1500);
    };
    recognition.onend = function(){
      isListening = false;
      if(handsFree && !isSpeaking) window.setTimeout(()=>window.startListening(), qorvexSleeping ? 500 : 900);
      else if(!handsFree){const mic=document.getElementById('micStatus');if(mic)mic.textContent='Microphone stopped';}
    };
    return true;
  };

  window.setupRecognition = window.setupQorvexRecognition;
  window.startListening = function(){
    if(isSpeaking) return;
    if(!window.setupQorvexRecognition()) return;
    if(isListening) return;
    try{recognition.start();}catch(e){const mic=document.getElementById('micStatus');if(mic)mic.textContent='Microphone is starting. Please wait.';}
  };

  window.stopListening = function(){
    handsFree = false;
    if(recognition && isListening){try{recognition.stop();}catch(e){}}
    isListening = false;
    const button=document.getElementById('handsFreeButton');
    if(button)button.textContent='HANDS-FREE: OFF';
    const mic=document.getElementById('micStatus');
    if(mic)mic.textContent='Microphone stopped';
    if(qorvexSleeping){window.setMood('sleeping','Microphone is off. Press WAKE QORVEX to wake me.');}
    else window.setMood('idle','Microphone stopped.');
  };

  window.toggleHandsFree = function(){
    if(handsFree){window.stopListening();return;}
    if(!window.setupQorvexRecognition())return;
    handsFree=true;
    const button=document.getElementById('handsFreeButton');
    if(button)button.textContent='HANDS-FREE: ON';
    window.speak('Hands-free mode activated, Boss. I am listening.');
  };

  window.sendMessage = function(){
    const input=document.getElementById('chatInput');
    const value=input ? input.value.trim() : '';
    if(!value)return;
    if(input)input.value='';
    const command=normaliseCommand(value);
    window.addChat(value,'user');
    lastConversationActivity=Date.now();
    if(sleepWords.test(command)){window.sleepQorvex();return;}
    if(wakeWords.test(command)){window.wakeQorvex();return;}
    if(qorvexSleeping){window.addChat('I am asleep, Boss. Say “QORVEX wake up” or press WAKE QORVEX.','q');return;}
    window.setMood('thinking','Processing your message, Boss...');
    const answer=window.generateResponse(value);
    window.setTimeout(()=>window.reply(answer),250);
  };

  window.findKnowledge = function(input){
    const q=normaliseCommand(input);
    const found=[];
    for(const item of memories){
      const question=normaliseCommand(item.question);
      if(question && (q===question || q.includes(question) || question.includes(q))){
        if(item.answer && !found.includes(item.answer))found.push(item.answer);
      }
    }
    if(found.length>1)return 'I have more than one saved answer for this, Boss. Here is what I have learned: '+found.map((a,i)=>(i+1)+'. '+a).join(' ');
    if(found.length===1)return found[0];
    for(const [key,value] of Object.entries(knowledge)){
      if(q===key || q.includes('what is '+key) || q.includes('tell me about '+key) || q.includes('explain '+key))return value;
    }
    return null;
  };

  window.teachQorvex = function(){
    const question=document.getElementById('teachQuestion').value.trim();
    const answer=document.getElementById('teachAnswer').value.trim();
    if(!question || !answer){alert('Please enter both a question and an answer.');return;}
    memories.push({question,answer,createdAt:new Date().toISOString()});
    saveMemories();
    document.getElementById('teachQuestion').value='';
    document.getElementById('teachAnswer').value='';
    document.getElementById('memoryOutput').textContent='Another answer has been saved. Previous answers for the same question are kept.';
    window.reply('Thank you, Boss. I have added this answer and kept the earlier answers too.');
  };

  window.generateResponse = function(input){
    const q=normaliseCommand(input);
    if(q.includes('are you online') || q.includes('is the satellite online') || q.includes('is the esp32 connected')){
      if(espLastConnected)return 'The ESP32 responded to the latest local network check, Boss.';
      return 'I could not confirm the ESP32 connection yet, Boss. Check its power, Wi-Fi and IP address. A browser connection error alone does not prove the board is offline.';
    }
    return previousGenerateResponse(input);
  };

  window.saveESP32IP = function(){
    const input=document.getElementById('espIP');
    const ip=(input.value||'').trim();
    if(!/^(https?:\/\/)?[a-z0-9.-]+(:\d+)?$/i.test(ip)){alert('Please enter a valid ESP32 IP address or host name.');return;}
    localStorage.setItem('qorvex_esp32_ip',ip);
    document.getElementById('missionMessage').textContent='ESP32 address saved. Testing the connection now.';
    window.checkBridge();
  };

  function setStatus(id,text,ok){
    const el=document.getElementById(id);if(!el)return;
    el.textContent=text;
    el.style.color=ok===true?'var(--green)':ok===false?'var(--red)':'var(--yellow)';
  }

  window.checkBridge = async function(){
    const ipField=document.getElementById('espIP');
    let host=(ipField && ipField.value.trim()) || localStorage.getItem('qorvex_esp32_ip') || '192.168.8.115';
    if(ipField && !ipField.value.trim())ipField.value=host;
    if(!/^https?:\/\//i.test(host))host='http://'+host;
    const base=host.replace(/\/$/,'');
    setStatus('espStatus','CHECKING...',null);
    const message=document.getElementById('missionMessage');
    if(message)message.textContent='Trying to read the ESP32 /data endpoint...';
    const controller=new AbortController();
    const timeout=window.setTimeout(()=>controller.abort(),3500);
    try{
      const response=await fetch(base+'/data?time='+Date.now(),{method:'GET',cache:'no-store',signal:controller.signal});
      if(!response.ok)throw new Error('HTTP '+response.status);
      const data=await response.json();
      window.qorvexTelemetryData=data;
      window.qorvexTelemetryAt=Date.now();
      const online=data.online===true || (typeof data.temperature==='number' && typeof data.humidity==='number');
      if(!online)throw new Error('The endpoint answered but did not report valid sensor data.');
      espFailureCount=0;espLastConnected=true;
      setStatus('espStatus','RESPONDING',true);
      setStatus('wifiStatus','NETWORK REACHED',true);
      const sensorOK=typeof data.temperature==='number' && Number.isFinite(data.temperature) && typeof data.humidity==='number' && Number.isFinite(data.humidity);
      setStatus('sensorStatus',sensorOK?'READING OK':'NO VALID READING',sensorOK?true:null);
      if(sensorOK){document.getElementById('temperature').textContent=data.temperature.toFixed(1)+' °C';document.getElementById('humidity').textContent=data.humidity.toFixed(1)+' %';}
      document.getElementById('lastUpdate').textContent=new Date().toLocaleTimeString();
      document.getElementById('systemStatus').textContent=sensorOK?'ESP32 CONNECTED':'ESP32 RESPONDING — SENSOR DATA CHECK';
      document.getElementById('systemStatus').style.color=sensorOK?'var(--green)':'var(--yellow)';
      if(message)message.textContent='The ESP32 endpoint responded. Sensor values shown above are from its latest JSON report.';
      if(window.refreshEngineeringTelemetry)window.refreshEngineeringTelemetry(true);
      if(espFaultAnnounced){window.queueBackgroundSpeech('Boss, the ESP32 has responded again. The connection is restored.');espFaultAnnounced=false;}
    }catch(error){
      espLastConnected=false;espFailureCount++;
      if(window.refreshEngineeringTelemetry)window.refreshEngineeringTelemetry(false);
      setStatus('espStatus',espFailureCount>=3?'NOT REACHABLE':'RETRYING '+espFailureCount+'/3',null);
      setStatus('wifiStatus','NOT VERIFIED',null);
      setStatus('sensorStatus','NOT VERIFIED',null);
      document.getElementById('systemStatus').textContent='ESP32 CONNECTION NOT VERIFIED';
      document.getElementById('systemStatus').style.color='var(--yellow)';
      if(message)message.textContent='QORVEX could not read the ESP32 endpoint. This may be the IP address, Wi-Fi, browser CORS or HTTPS restriction. It does not by itself prove the ESP32 is disconnected.';
      if(espFailureCount>=3 && !espFaultAnnounced){window.queueBackgroundSpeech('Warning, Boss. I have failed to reach the ESP32 endpoint three times. I cannot confirm its status. Please check the network and IP address.');espFaultAnnounced=true;}
    }finally{window.clearTimeout(timeout);}
  };

  window.startQorvex = function(){
    renderKnowledge();renderReminders();updateClock();
    const ip=localStorage.getItem('qorvex_esp32_ip');
    if(ip && document.getElementById('espIP'))document.getElementById('espIP').value=ip;
    if(clockTimer)clearInterval(clockTimer);
    if(reminderTimer)clearInterval(reminderTimer);
    if(bridgeTimer)clearInterval(bridgeTimer);
    clockTimer=setInterval(updateClock,1000);
    reminderTimer=setInterval(checkReminders,1000);
    espTimer=setInterval(window.checkBridge,5000);
    if(queueTimer)clearInterval(queueTimer);
    queueTimer=setInterval(deliverBackgroundQueue,1500);
    window.addChat('QORVEX 7.2 online. Voice sleep and wake commands are ready.','q');
    window.setMood('idle','Ready to assist, Boss.');
    window.checkBridge();
    startHourlyCheckins();
    // Speech starts after the user first interacts with the page, due to browser autoplay rules.
  };

  // Stop any old reminder repeat loop; a reminder should not speak over and over.
  window.showReminderAlert = function(){
    if(!currentReminder)return;
    document.getElementById('reminderAlert').classList.add('active');
    document.getElementById('alertText').textContent=currentReminder.message;
    window.queueBackgroundSpeech('Boss, your reminder. '+currentReminder.message);
    window.setMood('serious','A reminder requires your attention, Boss.');
  };

  window.addEventListener('load',window.startQorvex);
})();
</script>

<script>
/* QORVEX 8.0 — engineering telemetry visualisation layer.
   Uses the existing /data endpoint; no extra hardware claims are made. */
(function(){
  const samples=[];
  const checks=[];
  const sessionStarted=Date.now();
  let lastRequestSucceeded=null;
  const byId=id=>document.getElementById(id);
  const setText=(id,value)=>{const e=byId(id);if(e)e.textContent=value;};
  const setPill=(id,text,state)=>{const e=byId(id);if(!e)return;e.textContent=text;e.className='state-pill'+(state==='ok'?' ok':state==='bad'?' bad':'');};
  const setBar=(id,pct)=>{const e=byId(id);if(!e)return;const v=Math.max(0,Math.min(100,pct));e.style.width=v+'%';e.className='health-fill '+(v>=80?'good':v>=45?'warn':'bad');};
  function drawChart(id,key,minPad){
    const canvas=byId(id);if(!canvas)return;
    const ctx=canvas.getContext('2d');const w=canvas.width,h=canvas.height;
    ctx.clearRect(0,0,w,h);ctx.strokeStyle='#17364a';ctx.lineWidth=1;
    for(let i=1;i<4;i++){const y=i*h/4;ctx.beginPath();ctx.moveTo(8,y);ctx.lineTo(w-8,y);ctx.stroke();}
    const vals=samples.map(s=>s[key]).filter(Number.isFinite);
    if(vals.length<2){ctx.fillStyle='#7899ad';ctx.font='12px Arial';ctx.fillText(vals.length?'Collecting more samples…':'Waiting for valid telemetry…',12,h/2);return;}
    let lo=Math.min(...vals),hi=Math.max(...vals);if(hi-lo<minPad){lo-=minPad/2;hi+=minPad/2;}else{const pad=(hi-lo)*.18;lo-=pad;hi+=pad;}
    ctx.strokeStyle=key==='temperature'?'#00dfff':'#42f5a1';ctx.lineWidth=2.5;ctx.shadowColor=ctx.strokeStyle;ctx.shadowBlur=7;ctx.beginPath();
    vals.forEach((v,i)=>{const x=8+i*(w-16)/Math.max(1,vals.length-1);const y=h-10-(v-lo)/(hi-lo)*(h-22);if(i===0)ctx.moveTo(x,y);else ctx.lineTo(x,y);});ctx.stroke();ctx.shadowBlur=0;
    ctx.fillStyle='#c9f6ff';ctx.font='11px Arial';ctx.fillText(hi.toFixed(1),10,12);ctx.fillText(lo.toFixed(1),10,h-2);
  }
  function fmtUptime(ms){const sec=Math.floor(ms/1000);const h=String(Math.floor(sec/3600)).padStart(2,'0');const m=String(Math.floor(sec%3600/60)).padStart(2,'0');const s=String(sec%60).padStart(2,'0');return h+':'+m+':'+s;}
  function render(success){
    const data=window.qorvexTelemetryData||{};
    if(success===true || success===false)lastRequestSucceeded=success;
    const age=window.qorvexTelemetryAt?Date.now()-window.qorvexTelemetryAt:Infinity;
    const reachable=lastRequestSucceeded===true && age<16000;
    const sensorOK=reachable && Number.isFinite(data.temperature) && Number.isFinite(data.humidity);
    if(success===true){checks.push(true);if(sensorOK){samples.push({temperature:data.temperature,humidity:data.humidity,at:Date.now()});if(samples.length>36)samples.shift();}}
    else if(success===false){checks.push(false);}
    if(checks.length>20)checks.shift();
    const freshness=Number.isFinite(age)?Math.max(0,100*(1-age/16000)):0;
    const endpointPct=reachable?100:0,sensorPct=sensorOK?100:0;
    const score=Math.round(endpointPct*.4+sensorPct*.4+freshness*.2);
    setText('healthScore',window.qorvexTelemetryAt?String(score):'--');
    const ring=byId('healthRing');if(ring)ring.style.setProperty('--health-angle',(window.qorvexTelemetryAt?score*3.6:0)+'deg');
    setText('healthHeadline',!window.qorvexTelemetryAt?'Awaiting first report':score>=90?'Telemetry operating normally':score>=55?'Telemetry needs attention':'Telemetry unavailable');
    setText('healthExplanation',!window.qorvexTelemetryAt?'Waiting for the first ESP32 /data response.':!reachable?'The latest report is missing or too old. Check the local network and ESP32 endpoint.':!sensorOK?'The endpoint responded, but valid temperature and humidity values were not both present.':'The endpoint is responding and both sensor values are valid. This is a telemetry-based estimate.');
    setBar('healthEspBar',endpointPct);setBar('healthSensorBar',sensorPct);setBar('healthFreshBar',freshness);
    setText('healthEspPct',window.qorvexTelemetryAt?endpointPct+'%':'--');setText('healthSensorPct',window.qorvexTelemetryAt?sensorPct+'%':'--');setText('healthFreshPct',window.qorvexTelemetryAt?Math.round(freshness)+'%':'--');
    setPill('engEspState',reachable?'RESPONDING':'NOT VERIFIED',reachable?'ok':'bad');setText('engEspValue',reachable?'ENDPOINT ONLINE':'NO RESPONSE');
    setPill('engDhtState',sensorOK?'VALID DATA':'NO VALID DATA',sensorOK?'ok':'bad');setText('engDhtValue',sensorOK?'READING OK':'NO READING');
    setPill('engWifiState',reachable?'PATH REACHED':'PATH UNKNOWN',reachable?'ok':'bad');setText('engWifiValue',reachable?'LOCAL PATH OK':'NOT VERIFIED');
    setText('engLiveState',reachable?'LIVE TELEMETRY':'AWAITING TELEMETRY');
    setText('engSuccessRate',checks.length?Math.round(checks.filter(Boolean).length/checks.length*100)+'%':'--');
    setText('engLastReport',window.qorvexTelemetryAt?new Date(window.qorvexTelemetryAt).toLocaleTimeString():'WAITING');
    setText('engSessionUptime',fmtUptime(Date.now()-sessionStarted));
    setText('tempTrendRange',samples.length?samples[samples.length-1].temperature.toFixed(1)+' °C latest':'No samples yet');
    setText('humidityTrendRange',samples.length?samples[samples.length-1].humidity.toFixed(1)+'% latest':'No samples yet');
    drawChart('tempTrend','temperature',1);drawChart('humidityTrend','humidity',3);
  }
  window.refreshEngineeringTelemetry=render;
  window.addEventListener('load',()=>{render(null);setInterval(()=>{render(null);setText('engSessionUptime',fmtUptime(Date.now()-sessionStarted));},1000);});
})();
</script>

</body>
</html>
