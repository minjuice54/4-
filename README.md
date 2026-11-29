<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>타자 점프맵</title>
<style>
/*
VOICE: 요즘 중학생이 하는 블록 게임 로비처럼 신나고 통통 튀는 말투
IDEA: 서술형 답안을 블록 점프맵(오비) 스테이지로 — 문장 하나가 블록 하나
PICTURE: 하늘색 스터드 바닥 위에 지그재그로 이어진 블록 스테이지, 오리지널 블록 캐릭터
COLOUR and TYPE: 하늘 #3FA9F5 바탕, 남색 #1B2A4A 외곽선, 초록·노랑·빨강 블록 / Black Han Sans + Jua
LAYOUT: 640px 한 줄 세로 배치, 폰에서도 그대로; 타자 화면은 카드-입력창 위아래
*/
:root{color-scheme:light;--sky:#3FA9F5;--sky2:#2F95DE;--navy:#1B2A4A;--navy2:#0E1830;--green:#51CF66;--green2:#2B8A3E;--yel:#FFD43B;--yel2:#E67700;--red:#FF6B6B;--red2:#C92A2A;--blue:#4DABF7;--blue2:#1971C2;--pur:#9775FA;--pur2:#6741D9;--gray:#A5B4C8;--gray2:#5C6B80;--white:#fff}
*{box-sizing:border-box;min-width:0;-webkit-tap-highlight-color:transparent}
html,body{margin:0;min-height:100%}
body{background:var(--sky);background-image:linear-gradient(rgba(255,255,255,.09) 2px,transparent 2px),linear-gradient(90deg,rgba(255,255,255,.09) 2px,transparent 2px);background-size:32px 32px;color:var(--navy);font:17px/1.55 'Jua','Apple SD Gothic Neo','Malgun Gothic',sans-serif;overflow-x:clip}
.bt{font-family:'Black Han Sans','Jua',sans-serif;font-weight:400;letter-spacing:.3px}
.wrap{max-width:640px;margin:0 auto;padding:14px 14px 40px}
.out{color:#fff;text-shadow:0 4px 0 var(--navy),3px 0 0 var(--navy),-3px 0 0 var(--navy),0 -3px 0 var(--navy),2px 2px 0 var(--navy),-2px 2px 0 var(--navy),2px -2px 0 var(--navy),-2px -2px 0 var(--navy)}
.chip{display:inline-flex;align-items:center;gap:6px;background:#fff;border:3px solid var(--navy);border-radius:10px;padding:3px 10px;box-shadow:0 4px 0 var(--navy);font-size:15px;white-space:nowrap}
.btn{white-space:nowrap;font-family:'Black Han Sans','Jua',sans-serif;font-size:19px;color:#fff;border:3px solid var(--navy);border-radius:14px;padding:10px 16px;min-height:48px;cursor:pointer;background:var(--blue);box-shadow:inset 0 -5px 0 var(--blue2),0 5px 0 var(--navy);transition:transform .06s;touch-action:manipulation}
.btn:active{transform:translateY(4px);box-shadow:inset 0 -3px 0 var(--blue2),0 1px 0 var(--navy)}
.btn:focus-visible,.stage:focus-visible,textarea:focus-visible{outline:4px solid #fff;outline-offset:2px}
.btn.g{background:var(--green);box-shadow:inset 0 -5px 0 var(--green2),0 5px 0 var(--navy)}
.btn.y{background:var(--yel);color:var(--navy);box-shadow:inset 0 -5px 0 var(--yel2),0 5px 0 var(--navy)}
.btn.r{background:var(--red);box-shadow:inset 0 -5px 0 var(--red2),0 5px 0 var(--navy)}
.btn.p{background:var(--pur);box-shadow:inset 0 -5px 0 var(--pur2),0 5px 0 var(--navy)}
.btn.w{background:#fff;color:var(--navy);box-shadow:inset 0 -5px 0 #D0DAE6,0 5px 0 var(--navy)}
.btn.lock{background:var(--gray);box-shadow:inset 0 -5px 0 var(--gray2),0 5px 0 var(--navy)}
.btn.sm{font-size:15px;min-height:44px;padding:6px 12px;border-radius:11px}
.top{display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap}
.panel{background:#fff;border:3px solid var(--navy);border-radius:16px;box-shadow:0 6px 0 var(--navy);padding:14px}
.screen{display:none}.screen.on{display:block;animation:pop .25s ease-out}
@keyframes pop{from{transform:scale(.96);opacity:0}to{transform:none;opacity:1}}
/* home */
.logo{font-size:clamp(40px,11vw,64px);line-height:1.05;text-align:center;margin:18px 0 2px}
.sub{text-align:center;color:#fff;font-size:17px;text-shadow:0 2px 0 var(--navy2)}
.hero{display:flex;align-items:flex-end;justify-content:center;gap:18px;margin:18px 0 8px;height:150px}
.bloxy{position:relative;width:74px;height:136px;animation:bob 1.6s ease-in-out infinite}
.bloxy .hd{position:absolute;left:9px;top:0;width:56px;height:52px;background:#FF9F68;border:3px solid var(--navy);border-radius:8px;box-shadow:inset -7px -7px 0 #E8784A}
.bloxy .hd::before,.bloxy .hd::after{content:"";position:absolute;top:17px;width:8px;height:12px;background:var(--navy);border-radius:2px}
.bloxy .hd::before{left:12px}.bloxy .hd::after{right:16px}
.bloxy .mo{position:absolute;left:21px;top:34px;width:16px;height:6px;border:3px solid var(--navy);border-top:0;border-radius:0 0 8px 8px;z-index:1}
.bloxy .bd{position:absolute;left:4px;top:54px;width:66px;height:46px;background:var(--pur);border:3px solid var(--navy);border-radius:6px;box-shadow:inset -7px -7px 0 var(--pur2)}
.bloxy .lg{position:absolute;top:100px;width:30px;height:36px;background:var(--navy);border:3px solid var(--navy2);border-radius:4px}
.bloxy .lg.a{left:6px}.bloxy .lg.b{left:38px}
@keyframes bob{50%{transform:translateY(-8px)}}
.stack3{display:flex;flex-direction:column;align-items:center}
.cube{width:54px;height:54px;border:3px solid var(--navy);border-radius:8px}
.lvl{display:grid;grid-template-columns:auto 1fr auto;gap:12px;align-items:center}
.lvl .badge{width:56px;height:56px;border-radius:12px;background:var(--yel);border:3px solid var(--navy);box-shadow:inset 0 -5px 0 var(--yel2);display:grid;place-items:center;font-size:22px}
.xp{height:16px;background:#E6EDF5;border:3px solid var(--navy);border-radius:9px;overflow:hidden;margin-top:6px}
.xp i{display:block;height:100%;background:var(--green);box-shadow:inset 0 -4px 0 var(--green2);transition:width .6s}
.subj{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:20px}
.subj .btn{min-height:150px;font-size:30px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:4px;border-radius:18px}
.subj small{font-family:'Jua',sans-serif;font-size:15px;opacity:.95}
.foot{display:flex;justify-content:center;gap:10px;margin-top:24px;flex-wrap:wrap}
.howto{margin-top:18px;font-size:15px;line-height:1.7}
.howto b{font-weight:400;color:var(--blue2)}
/* map */
.maptitle{font-size:clamp(30px,8vw,42px);margin:16px 0 4px}
.sec{margin:22px 0 4px;font-size:22px}
.path{position:relative;padding:8px 0}
.stage{display:flex;align-items:center;gap:12px;margin:12px 0;background:none;border:0;padding:0;font:inherit;color:inherit;cursor:pointer;width:100%;text-align:left}
.stage .blk{flex:none;width:66px;height:66px;border:3px solid var(--navy);border-radius:12px;display:grid;place-items:center;font-size:26px;color:#fff;background:var(--gray);box-shadow:inset 0 -7px 0 var(--gray2),0 6px 0 var(--navy);transition:transform .1s}
.stage:active .blk{transform:translateY(4px)}
.stage .blk.done1{background:var(--yel);color:var(--navy);box-shadow:inset 0 -7px 0 var(--yel2),0 6px 0 var(--navy)}
.stage .blk.done2{background:var(--green);box-shadow:inset 0 -7px 0 var(--green2),0 6px 0 var(--navy)}
.stage .lab{background:#fff;border:3px solid var(--navy);border-radius:12px;padding:6px 12px;box-shadow:0 4px 0 var(--navy);flex:1}
.stage .lab .n{font-size:17px;line-height:1.3}
.stars{color:var(--yel2);font-size:16px;letter-spacing:2px}
.stars .off{color:#C9D3DF}
.z0{padding-left:0}.z1{padding-left:12%}.z2{padding-left:24%}
/* sheet */
.dim{position:fixed;inset:0;background:rgba(14,24,48,.55);display:none;align-items:flex-end;justify-content:center;z-index:20;padding:12px}
.dim.on{display:flex}
.sheet{width:100%;max-width:520px;margin-bottom:10px;animation:up .2s ease-out}
@keyframes up{from{transform:translateY(40px)}}
.sheet h3{margin:0 0 4px;font-size:24px}
.sheet .q{font-size:15px;color:var(--gray2);margin-bottom:12px}
.sheet .btn{width:100%;margin-top:12px;text-align:left;display:flex;justify-content:space-between;align-items:center}
/* play */
.hud{display:flex;gap:8px;align-items:center}
.hud .grow{flex:1}
.bar{height:16px;background:var(--navy2);border:3px solid var(--navy);border-radius:9px;overflow:hidden}
.bar i{display:block;height:100%;width:0;background:var(--green);box-shadow:inset 0 -4px 0 var(--green2);transition:width .3s}
.qbox{margin-top:12px;background:var(--navy);color:#fff;border:3px solid var(--navy2);border-radius:14px;padding:10px 12px;font-size:15px;line-height:1.5}
.qbox .mode{display:inline-block;background:var(--yel);color:var(--navy);border-radius:7px;padding:0 8px;margin-right:6px;font-size:14px}
.qbox details{margin-top:6px}
.qbox summary{cursor:pointer;color:var(--yel);min-height:28px}
.qbox .src{background:rgba(255,255,255,.1);border-radius:8px;padding:8px 10px;margin-top:6px;font-size:14px;line-height:1.6}
.tip{margin-top:6px;color:#FFE08A;font-size:14px}
.card{position:relative;margin-top:14px;background:#fff;border:3px solid var(--navy);border-radius:16px;box-shadow:0 6px 0 var(--navy);padding:16px 16px 18px;scroll-margin-top:8px}
.card .pre{display:inline-block;background:var(--pur);color:#fff;border:2px solid var(--navy);border-radius:8px;padding:0 8px;font-size:15px;margin-bottom:8px}
.tgt{font-size:clamp(20px,5.2vw,25px);line-height:1.95;white-space:pre-wrap;word-break:keep-all;overflow-wrap:anywhere}
.tgt span{border-radius:3px}
.u{color:#AEBBCB}
.k{color:var(--navy)}
.x{background:#FFD0D0;color:var(--red2);box-shadow:inset 0 -3px 0 var(--red)}
.pd{color:var(--blue2);box-shadow:inset 0 -3px 0 var(--blue)}
.hl{background:#FFF3BF}
.bk{background:#FFE8A3;color:transparent;box-shadow:inset 0 -4px 0 var(--yel2)}
.bk.rv{color:var(--yel2)}
.bo{background:#C3F5CC;color:var(--green2);box-shadow:inset 0 -4px 0 var(--green)}
.cur{position:relative}
.cur::before{content:"";position:absolute;left:-1px;top:.25em;bottom:.2em;width:3px;background:var(--blue);animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
.combo{position:absolute;right:12px;top:-18px;background:var(--red);color:#fff;border:3px solid var(--navy);border-radius:10px;padding:0 10px;font-size:18px;box-shadow:0 4px 0 var(--navy);transform:rotate(3deg);opacity:0;transition:opacity .2s}
.combo.on{opacity:1}
.combo.bump{animation:bump .25s}
@keyframes bump{50%{transform:rotate(3deg) scale(1.25)}}
.nice{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%) scale(.5);font-size:44px;opacity:0;pointer-events:none}
.nice.on{animation:nice .7s ease-out}
@keyframes nice{20%{opacity:1;transform:translate(-50%,-50%) scale(1.15)}70%{opacity:1;transform:translate(-50%,-50%) scale(1)}100%{opacity:0;transform:translate(-50%,-70%) scale(1)}}
textarea{display:block;width:100%;margin-top:14px;font:20px/1.5 'Jua','Apple SD Gothic Neo',sans-serif;color:var(--navy);background:#F4F8FC;border:3px solid var(--navy);border-radius:14px;padding:12px 14px;resize:none;box-shadow:inset 0 4px 0 #DDE6F0;min-height:64px}
textarea::placeholder{color:#9AA9BC}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:14px}
.stat{border:3px solid var(--navy);border-radius:12px;padding:6px;text-align:center;color:#fff;box-shadow:0 4px 0 var(--navy)}
.stat small{display:block;font-size:13px}
.stat b{font-family:'Black Han Sans',sans-serif;font-weight:400;font-size:22px}
.s1{background:var(--blue)}.s2{background:var(--yel);color:var(--navy)}.s3{background:var(--red)}
.acts{display:flex;gap:10px;margin-top:14px}
.acts .btn{flex:1}
/* result */
.clear{font-size:clamp(52px,15vw,84px);text-align:center;margin:26px 0 0;line-height:1}
.bigstars{text-align:center;font-size:56px;letter-spacing:8px;color:var(--yel);text-shadow:0 4px 0 var(--navy)}
.bigstars .off{color:rgba(255,255,255,.45)}
.rgrid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:6px}
.confetti{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:30}
.confetti i{position:absolute;top:-30px;width:16px;height:16px;border:2px solid var(--navy);border-radius:3px;animation:fall 1.6s ease-in forwards}
@keyframes fall{to{transform:translateY(110vh) rotate(540deg)}}
.toast{position:fixed;left:50%;top:14px;transform:translateX(-50%);z-index:40;background:var(--yel);border:3px solid var(--navy);border-radius:12px;box-shadow:0 4px 0 var(--navy);padding:6px 14px;font-size:17px;display:none;white-space:nowrap}
.toast.on{display:block;animation:pop .2s}
.mini{font-size:13px;color:#fff;text-align:center;margin-top:20px;text-shadow:0 1px 0 var(--navy2)}
@media(max-width:420px){.subj .btn{min-height:128px;font-size:26px}.stage .blk{width:58px;height:58px;font-size:22px}.z1{padding-left:8%}.z2{padding-left:16%}.tgt{line-height:1.85}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<div class="wrap">

<section id="home" class="screen on">
  <div class="top"><span class="chip" id="hTitle">Lv.1 뉴비</span><span class="chip" style="background:var(--yel)">● <span id="hCoin">0</span></span></div>
  <h1 class="logo bt out">타자 점프맵</h1>
  <div class="sub">시험에 나오는 문장, 손가락으로 외우자</div>
  <div class="hero" aria-hidden="true">
    <div class="stack3"><div class="cube" style="background:var(--green);box-shadow:inset -6px -6px 0 var(--green2)"></div><div class="cube" style="background:var(--yel);box-shadow:inset -6px -6px 0 var(--yel2)"></div></div>
    <div class="bloxy"><div class="hd"></div><div class="mo"></div><div class="bd"></div><div class="lg a"></div><div class="lg b"></div></div>
    <div class="stack3"><div class="cube" style="background:var(--red);box-shadow:inset -6px -6px 0 var(--red2)"></div><div class="cube" style="background:var(--blue);box-shadow:inset -6px -6px 0 var(--blue2)"></div><div class="cube" style="width:40px;height:40px;background:var(--pur);box-shadow:inset -5px -5px 0 var(--pur2)"></div></div>
  </div>
  <div class="panel lvl">
    <div class="badge bt" id="hLv">1</div>
    <div><div class="bt" style="font-size:20px" id="hName">뉴비</div><div class="xp"><i id="hXp" style="width:0"></i></div></div>
    <div style="font-size:14px;color:var(--gray2);text-align:right" id="hNext">다음 레벨까지<br>200</div>
  </div>
  <div class="subj">
    <button class="btn r" data-subj="history"><span>역사</span><small id="pHist">서술형 8스테이지</small></button>
    <button class="btn g" data-subj="tech"><span>기술</span><small id="pTech">건설·생명 11스테이지</small></button>
  </div>
  <div class="panel howto">
    <div class="bt" style="font-size:19px;margin-bottom:4px">플레이 방법</div>
    <div><b>1단계 따라쓰기</b> 문장을 보면서 그대로 쳐요. 노란 칸이 시험에 나오는 핵심어!</div>
    <div><b>2단계 빈칸 채우기</b> 핵심어가 사라져요. 외운 대로 채워 넣어요.</div>
    <div><b>별 3개</b> 1단계 클리어 · 2단계 클리어 · 2단계를 정확도 95% 이상, 힌트 없이</div>
  </div>
  <div class="foot">
    <button class="btn w sm" id="sndBtn">소리 켜짐</button>
    <button class="btn w sm" id="rstBtn">기록 초기화</button>
  </div>
  <div class="mini">기록은 이 기기에만 저장돼요</div>
</section>

<section id="map" class="screen">
  <div class="top"><button class="btn w sm" id="mapBack">← 로비</button><span class="chip" style="background:var(--yel)">● <span id="mCoin">0</span></span></div>
  <h2 class="maptitle bt out" id="mTitle">역사 점프맵</h2>
  <div class="sub" style="text-align:left" id="mSub"></div>
  <div id="mapList"></div>
</section>

<section id="play" class="screen">
  <div class="hud"><button class="btn w sm" id="playBack" aria-label="맵으로">←</button><div class="grow"><div class="bar"><i id="pBar"></i></div></div><span class="chip" id="pCnt">1/3</span></div>
  <div class="qbox" id="qbox"></div>
  <div class="card" id="card">
    <div class="combo bt" id="combo">COMBO x0</div>
    <div id="pre"></div>
    <div class="tgt" id="tgt"></div>
    <div class="nice bt out" id="nice">NICE!</div>
  </div>
  <textarea id="inp" rows="2" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" placeholder="여기를 누르고 입력 시작!" aria-label="문장 입력"></textarea>
  <div class="stats">
    <div class="stat s1"><small>정확도</small><b id="sAcc">100%</b></div>
    <div class="stat s2"><small>타수</small><b id="sCpm">0</b></div>
    <div class="stat s3"><small>코인</small><b id="sCoin">+0</b></div>
  </div>
  <div class="acts" id="playActs"></div>
</section>

<section id="result" class="screen">
  <div class="clear bt out">CLEAR!</div>
  <div class="bigstars" id="rStars"></div>
  <div class="panel">
    <div class="bt" style="font-size:20px;text-align:center" id="rName"></div>
    <div class="rgrid" style="margin-top:12px">
      <div class="stat s1"><small>정확도</small><b id="rAcc"></b></div>
      <div class="stat s2"><small>타수</small><b id="rCpm"></b></div>
      <div class="stat s3"><small>코인</small><b id="rCoin"></b></div>
    </div>
    <div style="text-align:center;margin-top:12px;color:var(--gray2);font-size:15px" id="rMsg"></div>
  </div>
  <div class="acts" style="margin-top:18px;flex-wrap:wrap" id="rActs"></div>
</section>

</div>

<div class="dim" id="dim"><div class="panel sheet" id="sheet"></div></div>
<div class="toast bt" id="toast"></div>
<div class="confetti" id="conf"></div>

<script>
{
const fl=document.createElement('link');fl.rel='stylesheet';fl.href='https://fonts.googleapis.com/css2?family=Black+Han+Sans&family=Jua&display=swap';document.head.appendChild(fl);

const DATA={
history:{name:'역사',color:'r',groups:[{title:'서술형 6문항',stages:[
 {id:'h1',name:'1. 탄지마트 칙령',q:'밑줄 친 우환의 내용을 3가지 서술하시오.',src:'최근 150년 동안 우환이 잇따르고 여러 요인으로 법령도 지켜지지 않아 오스만 제국은 나약한 처지가 되었다. 모든 신민의 생명, 명예, 재산을 완전히 보장한다는 원칙 아래 새 법의 제정이 필요하다. 주민 각자의 재산과 지위에 따라 적절한 조세를 부과하며 어떤 누구도 그 이상의 세금을 요구 받지 않도록 한다. 모든 피고는 이슬람법에 의해 공개 재판을 받으며, 판결 이전에 처형되어서는 안된다. <탄지마트 칙령>\n우환: 걱정이나 근심',items:[
  {pre:'①',t:'[술탄] 중심의 [중앙집권체제]가 약화되었다.'},
  {pre:'②',t:'[그리스] 독립을 시작으로 제국 내 [여러 민족]이 독립을 요구했다.'},
  {pre:'③',t:'[종교],[영토] 문제로 [유럽 열강]들의 압력이 계속되었다.'}]},
 {id:'h2',name:'2. 국제연맹의 한계',q:'국제연맹의 한계를 3가지 서술하시오.',tip:'제재: 일정한 규칙이나 관습을 위반했을 때 제한하거나 금지하는 조치',items:[
  {pre:'①',t:'국제연맹 창설을 주도했던 [미국]이 [불참]하여 국제적인 영향력이 약해졌다.'},
  {pre:'②',t:'중요한 문제를 결정할 때 [만장일치제] 원칙을 적용해 문제 해결이 어려웠다.'},
  {pre:'③',t:'다른 나라에 침략한 국가를 응징할 [군사적 제재] 수단이 없었다.'}]},
 {id:'h3',name:'3. 쑨원의 삼민주의',q:'사료를 읽고 ㉠, ㉡에 들어갈 단어를 포함해서, 그 특징을 각각 서술하시오.',src:'"나는 구미(유럽과 미국)의 진화가 모두 3대 주의에서 시작되었다고 본다. 첫째는 민족주의요, 둘째는 ㉠요, 셋째는 ㉡다...(중략)... 이제 중국은 천년 전제 정치를 벗어나려 하니, 이 세 가지 주의를 한꺼번에 실행하여 구미의 폐단을 미리 막고자 한다." -쑨원 <삼민주의>-',items:[
  {pre:'㉠은',t:'[민권주의]이고, 그 특징은 [군주제]를 폐지하고 [입헌 공화제]를 실시하여 국민의 [정치적 참여]와 권리를 보장하는 것을 원칙으로 삼았다.'},
  {pre:'㉡은',t:'[민생주의]이고, 그 특징은 [토지 문제]와 [자본의 독점]을 해결하여 사회적 불평등을 줄이고, 국민의 [경제적 복지]를 보장하는 것을 원칙으로 삼았다.'}]},
 {id:'h41',name:'4-1. 전체주의 등장 배경',q:'전체주의가 등장하게 된 배경을 3가지 서술하시오.',src:'제1차 세계 대전 이후 여러 국가에서는 전쟁으로 인한 경제적 어려움과 사회적 혼란이 나타났다. 특히 1929년 세계 경제 대공황으로 실업과 빈곤이 심각해지자 국민들의 불만이 커졌다. 이에 이탈리아, 독일, 일본 등 일부 국가에서는 강력한 지도자를 중심으로 국가의 위기를 극복하고 사회를 통제해야 한다는 주장이 힘을 얻게 되었고, 민족이나 국가 전체의 이익을 강조하고 개인을 전체에 예속하려는 \'전체주의\'가 확대되었다.',items:[
  {pre:'①',t:'[1929년] 세계 경제 [대공황]으로 [실업률]이 증가하고 국민들의 불만이 커졌다.'},
  {pre:'②',t:'[공산주의 혁명]의 확산에 대한 두려움으로 사회 불안이 커지고 국민들은 [강력한 지도자]의 출현을 요구했다.'},
  {pre:'③',t:'[식민지] 획득을 위한 [대외 팽창] 정책을 효과적으로 수행하기 위해 국민 전체를 통제하고자 했다.'}]},
 {id:'h42',name:'4-2. 나라별 전체주의',q:'이탈리아, 독일, 일본의 전체주의 명칭과 그 특징을 각각 1가지 서술하시오.',tip:'나라 이름과 전체주의 명칭이 반드시 일치해야 해요. 나라 이름 꼭 쓰기!',items:[
  {t:'이탈리아는 [파시즘]으로 그 특징은 [국가의 이익]을 개인의 자유와 권리보다 우선시하였다.'},
  {t:'독일은 [나치즘]으로 그 특징은 [게르만족의 우월성]을 주장하고 [유대인] 등 다른 민족을 차별하였다.'},
  {t:'일본은 [군국주의]로 그 특징은 [천황]에 대한 충성을 강조하고 [침략 전쟁]을 확대했다.'}]},
 {id:'h51',name:'5-1. 양무운동의 배경',q:'사료에서 나타난 운동의 명칭을 포함하여, 이 운동이 일어난 배경을 1가지 서술하시오.',src:'중국의 학문은 사람의 마음과 도덕을 바르게 하는 근본이며, 서양의 학문은 생활에 필요한 기술과 지식을 배우는 데 도움이 된다. 따라서 중국의 전통과 가치는 지키면서 서양의 뛰어난 기술과 문물을 받아들인다면 나라를 강하게 만들 수 있을 것이다. -장지동 <학문을 권하다>-',items:[
  {t:'[양무운동]이 일어난 배경은 [태평천국운동]을 진압하는 과정에서 [이홍장] 등의 [한족] 출신 관리들이 [서양무기]의 우수성을 경험했다.'}]},
 {id:'h52',name:'5-2. 양무운동의 활동',q:'서양의 뛰어난 기술과 문물을 받아들인 활동을 4가지 서술하시오.',items:[
  {pre:'①',t:'[군수공장]을 설립해서 각종 무기를 제작했다.'},
  {pre:'②',t:'외국에 [유학생]을 파견해 서양 문물의 우수성을 경험시켰다.'},
  {pre:'③',t:'[외교관]을 양성하는 학교를 설립했다.'},
  {pre:'④',t:'서양식 [군함]을 만들거나 구입해 [해군]을 전문적으로 육성했다.'}]},
 {id:'h6',name:'6. 영국 산업 혁명의 배경',q:'영국에서 산업혁명이 시작된 배경을 3가지 서술하시오.',items:[
  {pre:'①',t:'[석탄], [철] 등의 [천연자원]이 풍부했다.'},
  {pre:'②',t:'[인클로저 운동]을 통해서 농민들이 도시로 이동해서 [노동력]이 풍부했다.'},
  {pre:'③',t:'[식민지]를 많이 확보해 [원료공급지]와 [상품 판매처]로 활용했다.'}]}
]}]},
tech:{name:'기술',color:'g',groups:[
 {title:'건설 기술',stages:[
 {id:'c1',name:'건설 기술의 의미',q:'건설 기술의 의미',items:[
  {t:'[건설] 기술의 의미: 인간이 쾌적하고 편리한 생활을 위해 [자연환경]과 [자원]을 효과적으로 [활용]하여 [구조물]이나 [시설]을 만들어 내는 수단이나 방법'}]},
 {id:'c2',name:'건설 기술의 특성',q:'건설 기술의 특성 6가지',items:[
  {pre:'1)',t:'[장기성]: 건물을 [건설]할 때에는 [오랜 기간]이 필요하고, 오랫동안 [사용]해야 하므로 장래를 예측해 설계한다.'},
  {pre:'2)',t:'[일회성]: 다 지어진 건물은 [다시 고치거나 새로 짓기 어려우므로] 계획과 설계가 정확히 이루어져야 한다.'},
  {pre:'3)',t:'[지역성]: 자연이나 환경 조건에 따라 건물의 규모와 용도, 형태가 달라지므로 [지역의 특성]을 [고려]해야 한다.'},
  {pre:'4)',t:'[경제성]: 건물의 건설 비용과 운영 비용을 합리적으로 관리하여 [비용]을 [최소화하]면서도 [안정성]을 [보장]해야 한다.'},
  {pre:'5)',t:'[공공성]: 많은 사람들이 함께 사용하므로 [공공의 이익]과 [편리함]을 감안해야 한다.'},
  {pre:'6)',t:'[종합성]: 건설과 관련된 여러 가지 전문 기술과 학문, 예술을 종합하여 조화를 이루어야 한다.'}]},
 {id:'c3',name:'시대별 발달 ① 고대',q:'건설 기술의 시대별 발달 과정 — 고대',items:[
  {pre:'고대 특징',t:'정착생활 → [움집], 계획된 도시 건설 → 극장, 체육시설, 도로'},
  {pre:'고대 대표 사례',t:'[아크로폴리스 야외 극장](높은 바위 지대), [파르테논 신전], [피라미드](무덤), [로마가도](군대이동, 고속도로)'}]},
 {id:'c4',name:'시대별 발달 ② 중세',q:'건설 기술의 시대별 발달 과정 — 중세',items:[
  {pre:'중세 특징',t:'[종교]적 이상, [석공 기술] → 시멘트, 벽돌'},
  {pre:'로마네스크 양식',t:'[수평], [반원형 아치 구조], [두꺼운 외벽], [튼튼한 기둥], [어두운 실내] → [생트 푸아 수도원]'},
  {pre:'고딕 양식',t:'[수직], [첨두 아치 구조], [높은 첨탑], [스테인드글라스] 창문, [얇은 벽]과 기둥, [밝은 실내] → [노트르담 대성당]'}]},
 {id:'c5',name:'시대별 발달 ③ 근대',q:'건설 기술의 시대별 발달 과정 — 근대',items:[
  {pre:'근대 특징',t:'산업혁명 → [실용]적인 [구조물](주거, 공공시설), [교량], [도로용 교량], 새로운 재료([유리], [철강재], [철근 콘크리트]) → 강도, 안정성 향상 → [대형·고층화]'},
  {pre:'근대 대표 사례',t:'[플랫 아이언 빌딩](철골구조, 삼각형), [에펠탑](철골구조, 만국박람회), [브루클린 대교](현수교, 강철과 석조, 케이블)'}]},
 {id:'c6',name:'시대별 발달 ④ 현대',q:'건설 기술의 시대별 발달 과정 — 현대',items:[
  {pre:'현대 특징',t:'[친환경], [무선통신], 통합적 제어, [스마트 도시], 시공의 [기계화], 재료의 [표준화], 건설 활동의 [전문화·대량생산화]'},
  {pre:'현대 대표 사례',t:'스마트 도시([에코델타시티]), [타이베이101](추 → 안정성)'}]}
 ]},
 {title:'생명 기술',stages:[
 {id:'l1',name:'생명 기술의 의미',q:'생명 기술의 의미',items:[
  {t:'[생명 기술]의 의미: [생명체]를 직접 [이용]하거나 생명체에서 [추출한 물질]로 인간에게 [유용한 물질]을 만들어 내는 수단이나 방법'}]},
 {id:'l2',name:'발달 과정 ①~⑥',q:'생명 기술과 의공학의 시대순 발달 과정',items:[
  {pre:'①',t:'[곡식 발효] → [술, 빵]'},
  {pre:'②',t:'[이집트]인: 나무로 만든 [인공 발가락]'},
  {pre:'③',t:'[윌리엄 하비](영국): 심장에 의해 [혈액]이 [순환]되는 [과정]'},
  {pre:'④',t:'[로버트 훅](영국): [현미경] → [세포 발견]'},
  {pre:'⑤',t:'[제너](영국): [천연두 백신] → [백신 개발]'},
  {pre:'⑥',t:'[루이지 갈바니](이탈리아): 생물체 내 [전기로 근육이 수축]'}]},
 {id:'l3',name:'발달 과정 ⑦~⑫',q:'생명 기술과 의공학의 시대순 발달 과정',items:[
  {pre:'⑦',t:'[르네 라에네크](프랑스): 속이 빈 나무관 → [청진기]'},
  {pre:'⑧',t:'[멘델](오스트리아): 크기, 색깔, 모양이 다른 [완두콩] → [유전 법칙]'},
  {pre:'⑨',t:'[플레밍](영국): [항생물질] → [페니실린]'},
  {pre:'⑩',t:'[폴 로버티](미국): [강력한 자석] → 인체 내부를 보여주는 [자기 공명 영상(MRI) 장치]'},
  {pre:'⑪',t:'[바이오 3D 프린팅 연구]: 세포 같은 생체 물질이 포함된 [바이오 잉크]로 [출력]하면 [살아 있는 장기] 제작'},
  {pre:'⑫',t:'[크리스퍼 유전자 가위]: 단백질을 이용해 동식물의 유전 정보가 담긴 [DNA에서 특정 부위를 잘라 내는 기술]'}]},
 {id:'l4',name:'생명 기술의 활용',q:'생명 기술의 활용 4가지',items:[
  {pre:'①',t:'[레드 바이오]: 의학, 제약, 건강 → [의약품], [스마트 건강 관리]'},
  {pre:'②',t:'[그린 바이오]: 농업, 식품, 지구 환경 → [유전자 변형 농산물(GMO)], [친환경 비료]'},
  {pre:'③',t:'[화이트 바이오]: 바이오 에너지, 청정 산업 → [바이오 플라스틱], [바이오 연료]'},
  {pre:'④',t:'[블루 바이오]: 해양 자원, 해양 환경 → [해조류를 활용한 의약품], [해양 에너지]'}]},
 {id:'l5',name:'생명 기술의 영향',q:'생명 기술의 영향 (긍정 / 부정)',items:[
  {pre:'의약품 · 긍정',t:'[치료제 개발] → [질병 치료], [수명 연장]'},
  {pre:'의약품 · 부정',t:'[희생되는 수많은 생명체] → [생명 윤리 문제]'},
  {pre:'식품 · 긍정',t:'[유전자 조작] → [병충해에 강한 농산물 수확량 증대]'},
  {pre:'식품 · 부정',t:'[유전자 변형 식품] → [인체 영향의 안전성 검증 부족]'},
  {pre:'생태계 · 긍정',t:'[멸종 위기 동식물의 유전자 보존] → [생태계 보존]'},
  {pre:'생태계 · 부정',t:'[유전자가 조작된 동식물의 종 다양성이 감소] → [생태계의 균형 깨어짐]'}]}
 ]}]}
};

const LEVELS=[[0,'뉴비'],[200,'루키'],[600,'프로'],[1500,'고수'],[3000,'마스터'],[6000,'레전드'],[10000,'전설의 수험생']];
const KEY='typingObby.v1';
let S={coins:0,sound:true,st:{}};
try{const r=localStorage.getItem(KEY);if(r)S=Object.assign(S,JSON.parse(r))}catch(e){}
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}};
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

/* parse [blanks] */
function parse(t){let txt='',mask=[];let inB=false;for(const ch of t){if(ch==='['){inB=true;continue}if(ch===']'){inB=false;continue}txt+=ch;mask.push(inB)}return{txt,mask}}

/* hangul jamo */
const CHO='ㄱㄲㄴㄷㄸㄹㅁㅂㅃㅅㅆㅇㅈㅉㅊㅋㅌㅍㅎ',JUNG=['ㅏ','ㅐ','ㅑ','ㅒ','ㅓ','ㅔ','ㅕ','ㅖ','ㅗ','ㅗㅏ','ㅗㅐ','ㅗㅣ','ㅛ','ㅜ','ㅜㅓ','ㅜㅔ','ㅜㅣ','ㅠ','ㅡ','ㅡㅣ','ㅣ'],JONG=['','ㄱ','ㄲ','ㄱㅅ','ㄴ','ㄴㅈ','ㄴㅎ','ㄷ','ㄹ','ㄹㄱ','ㄹㅁ','ㄹㅂ','ㄹㅅ','ㄹㅌ','ㄹㅍ','ㄹㅎ','ㅁ','ㅂ','ㅂㅅ','ㅅ','ㅆ','ㅇ','ㅈ','ㅊ','ㅋ','ㅌ','ㅍ','ㅎ'];
const CMP={'ㄳ':'ㄱㅅ','ㄵ':'ㄴㅈ','ㄶ':'ㄴㅎ','ㄺ':'ㄹㄱ','ㄻ':'ㄹㅁ','ㄼ':'ㄹㅂ','ㄽ':'ㄹㅅ','ㄾ':'ㄹㅌ','ㄿ':'ㄹㅍ','ㅀ':'ㄹㅎ','ㅄ':'ㅂㅅ','ㅘ':'ㅗㅏ','ㅙ':'ㅗㅐ','ㅚ':'ㅗㅣ','ㅝ':'ㅜㅓ','ㅞ':'ㅜㅔ','ㅟ':'ㅜㅣ','ㅢ':'ㅡㅣ'};
function jamo(c){if(!c)return'';const n=c.charCodeAt(0)-0xAC00;if(n>=0&&n<11172)return CHO[Math.floor(n/588)]+JUNG[Math.floor(n%588/28)]+JONG[n%28];if(/[ㄱ-ㅣ]/.test(c))return CMP[c]||c;return''}
function strokes(s){let k=0;for(const c of s){const j=jamo(c);k+=j?j.length:1}return k}
const DOTS='·ㆍ.,/ ';
function eq(u,t){if(u===t)return true;if(t==='·')return DOTS.includes(u);if(t==='→')return u==='→';return u.toLowerCase()===t.toLowerCase()}
function partial(u,t,tn){if(t==='→')return u==='-';if(t==='·')return false;const ju=jamo(u);if(!ju)return false;const jt=jamo(t)+(tn?jamo(tn).slice(0,1):'');return jt.startsWith(ju)}
function evalInput(raw,tgt){const u=[...raw.replace(/->/g,'→').replace(/\n/g,'')];const n=u.length,st=[];for(let i=0;i<n;i++){const t=tgt[i];if(t===undefined){st.push('x');continue}if(eq(u[i],t)){st.push('k');continue}if(i===n-1&&partial(u[i],t,tgt[i+1])){st.push('p');continue}st.push('x')}return{u,st,done:n===tgt.length&&st.every(s=>s==='k')}}

/* sound */
let AC=null;
function beep(f,d,type,vol){if(!S.sound)return;try{AC=AC||new (window.AudioContext||window.webkitAudioContext)();const o=AC.createOscillator(),g=AC.createGain();o.type=type||'square';o.frequency.value=f;g.gain.setValueAtTime(vol||.04,AC.currentTime);g.gain.exponentialRampToValueAtTime(.0001,AC.currentTime+d);o.connect(g);g.connect(AC.destination);o.start();o.stop(AC.currentTime+d)}catch(e){}}
const sTick=()=>beep(880,.05,'square',.02),sBad=()=>beep(140,.15,'sawtooth',.05),sNice=()=>{beep(660,.08);setTimeout(()=>beep(990,.12),80)},sClear=()=>[523,659,784,1047].forEach((f,i)=>setTimeout(()=>beep(f,.16,'square',.05),i*110));

function level(c){let i=0;while(i+1<LEVELS.length&&c>=LEVELS[i+1][0])i++;return i}
function toast(m){const t=$('toast');t.textContent=m;t.classList.remove('on');void t.offsetWidth;t.classList.add('on');clearTimeout(toast.h);toast.h=setTimeout(()=>t.classList.remove('on'),1600)}
function confetti(){const c=$('conf'),cols=['#51CF66','#FFD43B','#FF6B6B','#4DABF7','#9775FA'];c.innerHTML=Array.from({length:36},()=>`<i style="left:${Math.random()*100}%;background:${cols[Math.floor(Math.random()*5)]};animation-delay:${(Math.random()*.6).toFixed(2)}s"></i>`).join('');setTimeout(()=>c.innerHTML='',2400)}
function show(id){document.querySelectorAll('.screen').forEach(s=>s.classList.toggle('on',s.id===id));window.scrollTo(0,0)}
const stOf=id=>S.st[id]||(S.st[id]={s1:false,s2:false,s3:false});
const starHtml=o=>['s1','s2','s3'].map(k=>o[k]?'★':'<span class="off">★</span>').join('');
const allStages=sub=>DATA[sub].groups.flatMap(g=>g.stages);

/* home */
function renderHome(){const lv=level(S.coins),cur=LEVELS[lv],nx=LEVELS[lv+1];$('hTitle').textContent=`Lv.${lv+1} ${cur[1]}`;$('hLv').textContent=lv+1;$('hName').textContent=cur[1];$('hCoin').textContent=S.coins.toLocaleString();
 if(nx){$('hXp').style.width=Math.round((S.coins-cur[0])/(nx[0]-cur[0])*100)+'%';$('hNext').innerHTML=`다음 레벨까지<br>${(nx[0]-S.coins).toLocaleString()}`}else{$('hXp').style.width='100%';$('hNext').textContent='최고 레벨!'}
 for(const[sub,el]of[['history','pHist'],['tech','pTech']]){const ss=allStages(sub);const got=ss.reduce((a,s)=>a+['s1','s2','s3'].filter(k=>stOf(s.id)[k]).length,0);$(el).textContent=`★ ${got} / ${ss.length*3}`}
 $('sndBtn').textContent=S.sound?'소리 켜짐':'소리 꺼짐'}

/* map */
let SUB='history';
function renderMap(){const D=DATA[SUB];$('mTitle').textContent=D.name+' 점프맵';$('mCoin').textContent=S.coins.toLocaleString();
 const ss=allStages(SUB);const got=ss.reduce((a,s)=>a+['s1','s2','s3'].filter(k=>stOf(s.id)[k]).length,0);$('mSub').textContent=`모은 별 ${got} / ${ss.length*3} · 블록을 눌러 시작`;
 let n=0;$('mapList').innerHTML=D.groups.map(g=>`<div class="sec bt out">${esc(g.title)}</div><div class="path">`+g.stages.map(s=>{const o=stOf(s.id),z=['z0','z1','z2','z1'][n%4];n++;const cls=o.s2?'done2':o.s1?'done1':'';return `<button class="stage ${z}" data-st="${s.id}"><span class="blk bt ${cls}">${n}</span><span class="lab"><div class="n">${esc(s.name)}</div><div class="stars">${starHtml(o)}</div></span></button>`}).join('')+'</div>').join('')}
$('mapList').addEventListener('click',e=>{const b=e.target.closest('[data-st]');if(b)openSheet(b.dataset.st)});

function findStage(id){for(const sub in DATA)for(const g of DATA[sub].groups)for(const s of g.stages)if(s.id===id)return s}
function openSheet(id){const s=findStage(id),o=stOf(id);const best=o.bestAcc!=null?`<div class="q">최고 기록 · 정확도 ${o.bestAcc}% · 타수 ${o.bestCpm}</div>`:'';
 $('sheet').innerHTML=`<h3 class="bt">${esc(s.name)}</h3><div class="q">${esc(s.q)} · 문장 ${s.items.length}개</div><div class="stars" style="font-size:22px">${starHtml(o)}</div>${best}
 <button class="btn y" data-m="1"><span>1단계 따라쓰기</span><span>${o.s1?'★':''}</span></button>
 <button class="btn ${o.s1?'g':'lock'}" data-m="2"><span>2단계 빈칸 채우기</span><span>${o.s1?(o.s2?'★':'▶'):'잠김'}</span></button>
 <button class="btn w sm" data-m="0" style="justify-content:center">닫기</button>`;
 $('sheet').dataset.id=id;$('dim').classList.add('on')}
$('dim').addEventListener('click',e=>{if(e.target.id==='dim'){$('dim').classList.remove('on');return}const b=e.target.closest('[data-m]');if(!b)return;const m=+b.dataset.m;if(!m){$('dim').classList.remove('on');return}
 const id=$('sheet').dataset.id;if(m===2&&!stOf(id).s1){sBad();toast('1단계를 먼저 깨야 열려요!');return}$('dim').classList.remove('on');startPlay(id,m)});

/* play */
let P=null;
function startPlay(id,mode){const s=findStage(id);P={id,s,mode,i:0,coins:0,errs:0,total:0,strokes:0,ms:0,combo:0,hint:false};show('play');loadItem()}
function loadItem(){const it=P.s.items[P.i];const{txt,mask}=parse(it.t);Object.assign(P,{tgt:[...txt],mask,err:new Set(),seen:new Set(),t0:0,reveal:false});
 $('pCnt').textContent=`${P.i+1}/${P.s.items.length}`;$('pBar').style.width=Math.round(P.i/P.s.items.length*100)+'%';
 $('qbox').innerHTML=`<span class="mode bt">${P.mode===1?'1단계 따라쓰기':'2단계 빈칸 채우기'}</span>${esc(P.s.q)}`+(P.s.src?`<details><summary>사료 보기</summary><div class="src">${esc(P.s.src).replace(/\n/g,'<br>')}</div></details>`:'')+(P.s.tip?`<div class="tip">TIP · ${esc(P.s.tip)}</div>`:'');
 $('pre').innerHTML=it.pre?`<span class="pre">${esc(it.pre)}</span>`:'';
 $('playActs').innerHTML=(P.mode===2?'<button class="btn p sm" id="hintBtn">힌트 보기 (-10코인)</button>':'')+'<button class="btn w sm" id="clrBtn">지우고 다시</button>';
 const inp=$('inp');inp.value='';inp.style.height='auto';inp.disabled=false;draw();updStats();setTimeout(()=>inp.focus({preventScroll:true}),50)}
function draw(){const r=evalInput($('inp').value,P.tgt),n=r.u.length;let h='';
 for(let i=0;i<P.tgt.length;i++){const t=P.tgt[i],b=P.mask[i];let cls,ch=t;
  if(i<n){const s=r.st[i];if(s==='k')cls=(P.mode===2&&b)?'bo':(b?'k hl':'k');else if(s==='p'){cls='pd';if(P.mode===2&&b)ch=r.u[i]}else{cls='x';if(P.mode===2&&b)ch=r.u[i]}}
  else{cls=b?(P.mode===2?'bk'+(P.reveal?' rv':''):'u hl'):'u'}
  if(i===n||(i===n-1&&r.st[i]==='p'))cls+=' cur';h+=`<span class="${cls}">${esc(ch)}</span>`}
 if(n>P.tgt.length)h+=`<span class="x">${esc(r.u.slice(P.tgt.length).join(''))}</span>`;else if(n===P.tgt.length&&!r.done)h+='<span class="cur"> </span>';
 $('tgt').innerHTML=h;return r}
function updStats(){const tot=P.total+P.tgt.length,er=P.errs+P.err.size;$('sAcc').textContent=Math.max(0,Math.round((1-er/Math.max(1,tot))*100))+'%';
 const ms=P.ms+(P.t0?Date.now()-P.t0:0),done=P.strokes+strokes(P.tgt.slice(0,[...P.seen].length).join(''));$('sCpm').textContent=ms>1500?Math.min(1500,Math.round(done/(ms/60000))):0;$('sCoin').textContent='+'+P.coins}
function setCombo(){const c=$('combo');c.textContent='COMBO x'+P.combo;c.classList.toggle('on',P.combo>=5);if(P.combo>=5&&P.combo%5===0){c.classList.remove('bump');void c.offsetWidth;c.classList.add('bump')}}
$('inp').addEventListener('input',()=>{const ta=$('inp');ta.style.height='auto';ta.style.height=ta.scrollHeight+6+'px';if(!P)return;if(!P.t0)P.t0=Date.now();const r=draw();let newErr=false,gain=0;
 r.st.forEach((s,i)=>{if(s==='x'&&!P.err.has(i)){P.err.add(i);newErr=true}if(s==='k'&&!P.seen.has(i)){P.seen.add(i);gain++}});
 if(newErr){P.combo=0;sBad()}else if(gain){P.combo+=gain;P.coins+=gain;if(P.combo%20===0){P.coins+=10;toast('콤보 보너스 +10')}sTick()}
 setCombo();updStats();if(r.done)finishItem()});
$('inp').addEventListener('keydown',e=>{if(e.key==='Enter')e.preventDefault()});
['paste','drop'].forEach(ev=>$('inp').addEventListener(ev,e=>{e.preventDefault();toast('붙여넣기는 안 돼요!')}));
$('inp').addEventListener('focus',()=>setTimeout(()=>$('card').scrollIntoView({block:'start',behavior:'smooth'}),350));
$('playActs').addEventListener('click',e=>{if(e.target.id==='clrBtn'){$('inp').value='';draw();$('inp').focus()}
 if(e.target.id==='hintBtn'){if(S.coins+P.coins<10){toast('코인이 부족해요');return}P.coins-=10;P.hint=true;P.reveal=true;draw();updStats();setTimeout(()=>{P.reveal=false;draw()},1800);$('inp').focus()}});
function finishItem(){$('inp').disabled=true;P.ms+=Date.now()-P.t0;P.total+=P.tgt.length;P.errs+=P.err.size;P.strokes+=strokes(P.tgt.join(''));P.coins+=5;
 const nv=$('nice');nv.textContent=P.err.size===0?'PERFECT!':'NICE!';nv.classList.remove('on');void nv.offsetWidth;nv.classList.add('on');sNice();updStats();
 setTimeout(()=>{P.i++;if(P.i<P.s.items.length)loadItem();else finishStage()},750)}
function finishStage(){const acc=Math.max(0,Math.round((1-P.errs/Math.max(1,P.total))*100)),cpm=Math.min(1500,Math.round(P.strokes/Math.max(.01,P.ms/60000))),o=stOf(P.id),before=level(S.coins);
 const bonus=P.mode===1?20:40;P.coins+=bonus;
 if(P.mode===1)o.s1=true;else{o.s2=true;if(acc>=95&&!P.hint)o.s3=true}
 if(o.bestAcc==null||acc>o.bestAcc||(acc===o.bestAcc&&cpm>o.bestCpm)){o.bestAcc=acc;o.bestCpm=cpm}
 S.coins=Math.max(0,S.coins+P.coins);save();
 $('rStars').innerHTML=starHtml(o);$('rName').textContent=`${P.s.name} · ${P.mode}단계`;$('rAcc').textContent=acc+'%';$('rCpm').textContent=cpm;$('rCoin').textContent='+'+P.coins;
 let msg=P.mode===1?'2단계 빈칸 채우기가 열렸어요!':(o.s3?'별 3개 완벽 클리어!':acc<95?'정확도 95% 이상이면 별 3개!':'힌트 없이 하면 별 3개!');
 const after=level(S.coins);if(after>before)msg=`레벨 업! 이제 ${LEVELS[after][1]}`;$('rMsg').textContent=msg;
 const ss=allStages(SUB),idx=ss.findIndex(s=>s.id===P.id),next=ss[idx+1];
 $('rActs').innerHTML=(P.mode===1?`<button class="btn g" data-r="2">2단계 도전</button>`:'')+`<button class="btn y" data-r="again">다시 하기</button>`+(next&&P.mode===2?`<button class="btn g" data-r="next">다음 스테이지</button>`:'')+`<button class="btn w" data-r="map">맵으로</button>`;
 show('result');confetti();sClear()}
$('rActs').addEventListener('click',e=>{const b=e.target.closest('[data-r]');if(!b)return;const r=b.dataset.r,id=P.id;
 if(r==='2')startPlay(id,2);else if(r==='again')startPlay(id,P.mode);else if(r==='next'){const ss=allStages(SUB);startPlay(ss[ss.findIndex(s=>s.id===id)+1].id,1)}else{renderMap();show('map')}});
$('playBack').addEventListener('click',()=>{P=null;renderMap();show('map')});

document.querySelectorAll('[data-subj]').forEach(b=>b.addEventListener('click',()=>{SUB=b.dataset.subj;renderMap();show('map')}));
$('mapBack').addEventListener('click',()=>{renderHome();show('home')});
$('sndBtn').addEventListener('click',()=>{S.sound=!S.sound;save();renderHome();if(S.sound)sNice()});
let rstArm=0;$('rstBtn').addEventListener('click',()=>{if(Date.now()-rstArm<3000){S={coins:0,sound:S.sound,st:{}};save();renderHome();toast('기록을 지웠어요');rstArm=0}else{rstArm=Date.now();toast('한 번 더 누르면 기록이 지워져요')}});
renderHome();
}
</script>
</body>
</html>
