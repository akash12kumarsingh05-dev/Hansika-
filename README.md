<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#fff9f5">
<title>A Little Something For You</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&family=Caveat:wght@500;600&display=swap');
:root{--pink:#df6688;--ink:#302827;--paper:#fffaf6;--lav:#b9a0d6}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 15% 15%,#fff0ed,transparent 34%),radial-gradient(circle at 90% 85%,#f4eafa,transparent 35%),#fffaf6;color:var(--ink);font-family:'DM Sans',sans-serif}
main{min-height:100svh;display:grid;place-items:center;padding:22px;overflow:hidden;position:relative}
.page{display:none;width:min(100%,500px);min-height:min(760px,calc(100svh - 44px));padding:38px 22px 28px;text-align:center;position:relative}
.page.active{display:flex;flex-direction:column;align-items:center;justify-content:center;animation:show .65s ease both}
@keyframes show{from{opacity:0;transform:translateY(18px)}to{opacity:1;transform:translateY(0)}}
.kicker{font:600 27px 'Caveat',cursive;color:var(--pink);margin:0 0 12px}
h1{font:600 clamp(42px,10vw,64px)/1.08 'Playfair Display',serif;margin:0 0 15px}
h1 span{color:var(--pink)}.sub{color:#79716d;font-size:15px;line-height:1.7;max-width:330px;margin:0 auto 24px}
.spark{position:absolute;color:#e5a0b6;font-size:25px;animation:float 3.4s ease-in-out infinite}
.a{top:13%;left:9%}.b{top:22%;right:10%;animation-delay:1s}.c{bottom:15%;left:13%;animation-delay:1.5s}.d{bottom:22%;right:9%;animation-delay:.5s}
@keyframes float{50%{transform:translateY(-12px) rotate(12deg)}}
.envelope-wrap{width:min(100%,360px);height:255px;position:relative;margin:8px auto 24px;perspective:900px;filter:drop-shadow(0 16px 16px #8d655022)}
.envelope{position:absolute;inset:34px 0 0;background:#f3dfbd;border:1px solid #e7cba2;border-radius:12px;overflow:visible}
.env-front{position:absolute;inset:0;background:linear-gradient(145deg,#f9e9cd,#efd4ac);clip-path:polygon(0 0,50% 58%,100% 0,100% 100%,0 100%);border-radius:10px}
.env-flap{position:absolute;inset:0;background:linear-gradient(145deg,#fff0d7,#e9c99e);clip-path:polygon(0 0,100% 0,50% 57%);transform-origin:top;transition:transform .9s ease;z-index:4}
.seal{position:absolute;z-index:5;left:50%;top:52%;transform:translate(-50%,-50%);width:64px;height:64px;border-radius:50%;display:grid;place-items:center;background:radial-gradient(circle at 35% 30%,#ffb1bb,#df6688);color:#fff;font-size:34px;box-shadow:0 4px 9px #a54e6850;border:3px solid #f7c1c7}
.ribbon{position:absolute;z-index:3;left:50%;top:68%;transform:translateX(-50%);width:150px;height:25px;background:#b99bd6;border-radius:50%;opacity:.9}
.flower{position:absolute;z-index:6;left:50%;top:1px;transform:translateX(-50%);font-size:35px}
.btn{border:0;border-radius:999px;padding:15px 25px;background:linear-gradient(100deg,#e76e91,#ed8eaa);color:white;font-weight:700;letter-spacing:.3px;font-size:15px;box-shadow:0 8px 18px #dc6b8b45;cursor:pointer;transition:transform .2s}
.btn:active{transform:scale(.97)}.btn small{font-size:18px;margin-right:8px}
.note{background:#fffdfb;border:1px solid #f1dce0;border-radius:14px;padding:20px 24px;width:min(100%,310px);box-shadow:0 12px 28px #a77b7820;position:relative;z-index:1;transform:rotate(-2deg);margin:8px 0 -32px}
.note:before{content:"";position:absolute;inset:10px;border:1px dashed #efc7d1;border-radius:8px;pointer-events:none}
.note .for{font:500 17px 'Caveat',cursive;color:#827879}
.note h2{font:600 37px 'Playfair Display',serif;color:var(--pink);margin:3px 0 4px}
.note p{font-size:12px;color:#9a8e8a;margin:0}
.scene{width:min(100%,370px);height:290px;position:relative;margin:0 auto 18px}
.open-env{position:absolute;bottom:12px;left:5%;width:90%;height:175px;border-radius:12px;background:linear-gradient(145deg,#f8e7c8,#eed3aa);border:1px solid #e7c99f;box-shadow:0 14px 22px #9b765025}
.open-env:before{content:"";position:absolute;inset:0;background:#f5dfba;clip-path:polygon(0 0,50% 56%,100% 0,100% 100%,0 100%);border-radius:12px}
.open-env:after{content:"";position:absolute;left:50%;top:42%;transform:translate(-50%,-50%);width:70px;height:70px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#ffb5c1,#df6688);border:4px solid #f7c4cc;box-shadow:0 4px 8px #a54e6840}
.bow{position:absolute;z-index:2;left:50%;bottom:45px;transform:translateX(-50%);font-size:48px;color:#a98acb}
.toy{position:absolute;z-index:3;bottom:20px;font-size:78px;filter:drop-shadow(0 6px 4px #80604a25);animation:bob 2.8s ease-in-out infinite}
.teddy{left:-2px}.bunny{right:-2px;animation-delay:.7s}
@keyframes bob{50%{transform:translateY(-7px) rotate(2deg)}}
.nextline{font-size:13px;color:#918581;margin:4px 0 18px}
.back{background:transparent;border:1px solid #e9c8d0;color:#bd6c84;box-shadow:none;margin-top:10px}
@media(max-height:700px){.page{min-height:650px;padding-top:20px}.scene{height:250px}.envelope-wrap{height:220px}}

.room-page{background:radial-gradient(ellipse at 50% 52%,#39366e 0,#25244f 48%,#17172f 100%);color:#fff;border-radius:24px;overflow:hidden;box-shadow:0 18px 50px #17132c30}
.room-page:before{content:"";position:absolute;inset:0;background-image:radial-gradient(2px 2px at 12% 18%,#fff 50%,transparent 55%),radial-gradient(1.5px 1.5px at 76% 24%,#d9d5ff 50%,transparent 55%),radial-gradient(2px 2px at 64% 71%,#fff 50%,transparent 55%),radial-gradient(1px 1px at 25% 78%,#fff 50%,transparent 55%);opacity:.8;pointer-events:none}
.room-page>*{position:relative;z-index:1}.room-kicker{font:600 34px 'Caveat',cursive;color:#f3e79b;margin:0 0 15px}
.room-title{font:600 clamp(39px,9vw,58px)/1.12 'Playfair Display',serif;color:#f7f3ff;max-width:390px;margin:0 auto 16px}
.room-sub{font-size:15px;color:#c9c6e7;line-height:1.7;max-width:320px;margin:0 auto 28px}
.lamp-btn{background:linear-gradient(100deg,#f5d85d,#ffeb8c);color:#5e4b23;box-shadow:0 9px 24px #f5d85d45}
.sleepy-bear{font-size:92px;position:absolute;bottom:36px;left:18px;opacity:.8;filter:drop-shadow(0 8px 8px #09091d50);transform:rotate(-9deg)}
.moon{position:absolute;top:15%;right:13%;font-size:42px;opacity:.9}
.room-page.lit{background:radial-gradient(ellipse at 50% 48%,#fff2cb 0,#f8dcb8 48%,#edc5ba 100%);color:#49383a;transition:background 1s}
.room-page.lit .room-kicker{color:#c66a82}.room-page.lit .room-title{color:#49383a}.room-page.lit .room-sub{color:#79646a}


.birthday-page{background:linear-gradient(180deg,#fff8e9 0%,#fff1e9 70%,#f8d7d9 100%);border-radius:24px;overflow:hidden;color:#332b2a;box-shadow:0 18px 50px #a77b7820}
.birthday-page:before{content:"";position:absolute;inset:0;background:repeating-linear-gradient(90deg,transparent 0 48px,#d8d4f3 49px 54px,transparent 55px 102px);opacity:.28;pointer-events:none}
.birthday-page>*{position:relative;z-index:1}
.bunting{font-size:clamp(27px,7vw,42px);letter-spacing:5px;margin:0 0 28px;filter:drop-shadow(0 3px 2px #cba5a555)}
.bday-kicker{font:600 22px 'Caveat',cursive;color:#d66e8d;margin:0 0 8px}
.bday-title{font:600 clamp(39px,10vw,62px)/1.08 'Playfair Display',serif;margin:0 0 12px;color:#302a2a}
.bday-title span{color:#df6688}
.date-pill{background:#f1fffa;border:1px solid #d8eee5;border-radius:999px;padding:9px 18px;color:#526d65;font-size:13px;font-weight:600;margin:8px 0 23px;box-shadow:0 5px 12px #8ab9a21c}
.bday-btn{background:linear-gradient(100deg,#e76e91,#ed8eaa);margin-bottom:15px}
.party-scene{width:min(100%,370px);height:235px;position:relative;margin:6px auto 12px}
.party-bear{position:absolute;bottom:0;left:50%;transform:translateX(-50%);font-size:105px;z-index:3;filter:drop-shadow(0 7px 5px #7a594522)}
.balloon{position:absolute;font-size:56px;animation:bob 3s ease-in-out infinite}
.balloon.one{left:4%;top:14%}.balloon.two{left:21%;top:2%;animation-delay:.7s}.balloon.three{right:19%;top:5%;animation-delay:1.2s}.balloon.four{right:2%;top:23%;animation-delay:.4s}
.gift{position:absolute;bottom:16px;right:7%;font-size:55px;z-index:2}.bouquet{position:absolute;bottom:15px;left:5%;font-size:50px;z-index:2}
.bday-footer{font:500 22px 'Caveat',cursive;color:#d66e8d;margin:0 0 10px}


.cake-page{background:radial-gradient(circle at 50% 30%,#fffdf6,#fff8ef 65%,#f8e9e4);border-radius:24px;overflow:hidden;color:#342b2b}
.cake-page .cake-kicker{font:600 24px 'Caveat',cursive;color:#d66e8d;margin:0 0 12px}
.cake-page h1{font:600 clamp(38px,9vw,57px)/1.1 'Playfair Display',serif;margin:0 0 12px}
.cake-page h1 span{color:#df6688}
.cake-instruction{font-size:15px;color:#817875;line-height:1.6;margin:0 auto 22px;max-width:310px}
.cake-stage{width:min(100%,350px);height:330px;position:relative;display:flex;align-items:flex-end;justify-content:center;margin:0 auto 10px;touch-action:pan-y;user-select:none}
.cake-plate{position:absolute;bottom:18px;width:94%;height:30px;border-radius:50%;background:linear-gradient(#fff,#e6e1e7);box-shadow:0 8px 14px #8b7c7522;border:1px solid #e8dfe1}
.cake{position:absolute;bottom:38px;width:78%;height:220px;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;cursor:crosshair}
.tier{position:relative;border-radius:12px 12px 7px 7px;box-shadow:inset 0 -9px #00000008,0 4px 7px #8b5a5a18}
.tier.top{width:56%;height:66px;background:#f5a0b7;border-bottom:13px solid #f8c6d1}
.tier.mid{width:78%;height:72px;background:#fff4ed;border-bottom:18px solid #b9a5e4}
.tier.bottom{width:100%;height:76px;background:#f28aaa;border-bottom:17px solid #f8c5d1}
.icing{position:absolute;left:0;right:0;top:0;height:15px;background:#fff8f1;border-radius:10px 10px 50% 50%}
.candles{position:absolute;top:-55px;display:flex;gap:26px;z-index:3}
.candle{width:10px;height:42px;border-radius:4px;background:repeating-linear-gradient(135deg,#fff 0 6px,#9ec9e8 6px 12px);position:relative}
.candle:before{content:"";position:absolute;top:-17px;left:1px;width:8px;height:15px;background:radial-gradient(ellipse at 50% 70%,#fff7a5 0 20%,#ffad43 55%,transparent 70%);border-radius:50% 50% 45% 45%;animation:flicker .7s infinite alternate}
@keyframes flicker{to{transform:scale(.82) rotate(8deg);opacity:.75}}
.cake-decoration{position:absolute;z-index:4;top:18px;left:50%;transform:translateX(-50%);font-size:23px;white-space:nowrap}
.cut-line{position:absolute;top:5px;bottom:0;left:50%;width:3px;border-left:2px dashed #b65d78;opacity:0;transform:translateX(-50%);z-index:8;pointer-events:none}
.cake.cut .cut-line{opacity:1;animation:cutDown .7s ease-out}
@keyframes cutDown{from{transform:translate(-50%,-25px);opacity:0}to{transform:translate(-50%,0);opacity:1}}
.cake-hint{font-size:13px;color:#a18b8b;margin:0 0 12px}
.cake-result{display:none;color:#d66e8d;font:600 25px 'Caveat',cursive;margin:5px 0 12px}
.cake-page .back{margin-top:8px}


.wish-page{background:radial-gradient(circle at 50% 42%,#fffdf7 0,#fff8ef 58%,#f7e9e9 100%);border-radius:24px;overflow:hidden;color:#342c2b;position:relative}
.wish-page:before{content:"";position:absolute;inset:0;background:radial-gradient(ellipse at 50% 55%,#fff4d6aa,transparent 55%);pointer-events:none}
.wish-page>*{position:relative;z-index:1}
.wish-art{display:flex;align-items:center;justify-content:center;gap:14px;margin:28px auto 20px;min-height:205px}
.wish-bear{font-size:clamp(95px,25vw,140px);filter:drop-shadow(0 8px 9px #80634a22);animation:bearBreathe 3s ease-in-out infinite}
.wish-cake{font-size:clamp(85px,21vw,120px);filter:drop-shadow(0 8px 9px #80634a22)}
@keyframes bearBreathe{50%{transform:translateY(-7px) rotate(-2deg)}}
.wish-title{font:600 clamp(42px,10vw,61px)/1.1 'Playfair Display',serif;color:#302a2a;margin:12px auto 12px}
.wish-subtitle{font-size:15px;line-height:1.7;color:#817875;max-width:310px;margin:0 auto 24px}
.wish-button{background:linear-gradient(100deg,#e76e91,#ed8eaa);min-width:210px}
.wish-reveal{display:none;max-width:320px;margin:18px auto 0;color:#8b6570;font:500 22px/1.45 'Caveat',cursive}
.wish-stars{font-size:25px;letter-spacing:18px;color:#e5b95e;margin:12px 0}


.memories-page{background:radial-gradient(circle at 50% 25%,#fffdf8,#fff8ef 70%,#f6e8e7);border-radius:24px;overflow:hidden;color:#352d2b;position:relative}
.memories-page:before{content:"";position:absolute;inset:0;background:radial-gradient(circle at 15% 30%,#f7d9df66,transparent 24%),radial-gradient(circle at 85% 75%,#dcd7f866,transparent 25%);pointer-events:none}
.memories-page>*{position:relative;z-index:1}
.memories-title{font:600 clamp(35px,8.5vw,52px)/1.08 'Playfair Display',serif;max-width:340px;margin:8px auto 12px}
.memories-subtitle{font:500 21px/1.4 'Caveat',cursive;color:#85716f;max-width:320px;margin:0 auto 25px}
.polaroid-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px 13px;max-width:370px;margin:0 auto 22px;align-items:start}
.polaroid{background:#fff;padding:8px 8px 23px;box-shadow:0 7px 18px #765d5620;transform:rotate(-3deg);border-radius:2px;position:relative}
.polaroid:nth-child(2){transform:rotate(3deg);margin-top:25px}
.polaroid:nth-child(3){transform:rotate(2deg);margin-top:-5px}
.polaroid:nth-child(4){transform:rotate(-4deg);margin-top:14px}
.polaroid-art{height:125px;border-radius:1px;display:flex;align-items:center;justify-content:center;font-size:55px;overflow:hidden;background:linear-gradient(145deg,#d9e9d1,#f8d8d0 55%,#f8e9bc)}
.polaroid:nth-child(2) .polaroid-art{background:linear-gradient(145deg,#242c58,#62528a 60%,#f5c3a5)}
.polaroid:nth-child(3) .polaroid-art{background:linear-gradient(145deg,#f9d8a8,#f4a5b5 55%,#d4e8d8)}
.polaroid:nth-child(4) .polaroid-art{background:linear-gradient(145deg,#f6b5a6,#8c79a8 60%,#f5d18a)}
.polaroid-caption{font:500 17px 'Caveat',cursive;color:#514745;margin:9px 0 0;text-align:center}
.tape{position:absolute;top:-10px;left:22%;width:58px;height:17px;background:#c9bff0aa;transform:rotate(-5deg)}
.polaroid:nth-child(2) .tape{background:#eab5c7aa;left:35%}
.polaroid:nth-child(3) .tape{background:#b6dcd3aa}
.polaroid:nth-child(4) .tape{background:#e8c6a7aa}
.memory-heart{position:absolute;top:32%;left:42%;font-size:31px;transform:rotate(-15deg);z-index:3}
.memories-page .btn{margin:6px auto 12px}


.letter-page{background:linear-gradient(145deg,#fffaf2,#fff4ed 58%,#f5eafa);border-radius:24px;overflow:hidden;color:#39302f;position:relative;text-align:left}
.letter-page:before{content:"";position:absolute;inset:14px;border:1px solid #e9d8d3;border-radius:17px;pointer-events:none}
.letter-page>*{position:relative;z-index:1}
.letter-top{font:600 21px 'Caveat',cursive;color:#d47791;text-align:center;margin:10px 0 12px}
.letter-heading{font:600 clamp(36px,9vw,52px)/1.12 'Playfair Display',serif;text-align:center;margin:0 auto 22px;max-width:320px}
.letter-heading span{color:#d66e8d}
.letter-paper{max-width:360px;margin:0 auto;padding:18px 18px 20px;background:#fffdf9d9;border-radius:8px;box-shadow:0 8px 25px #80645c12}
.letter-paper p{font:400 16px/1.85 'Playfair Display',Georgia,serif;color:#554b48;margin:0 0 14px}
.letter-paper p:first-child:first-letter{font-size:31px;color:#d66e8d;float:left;line-height:1;padding-right:3px}
.letter-sign{font:600 23px 'Caveat',cursive;color:#d47791;text-align:right;margin:12px 3px 0}
.letter-last{font:500 18px 'Caveat',cursive;color:#a17d7d;text-align:center;margin:18px auto 10px}


.final-page{
  background:radial-gradient(circle at 50% 38%,#fce5f2 0%,#f5e6ff 52%,#e9e9ff 100%);
  border-radius:24px;overflow:hidden;position:relative;color:#29243b;
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  text-align:center;min-height:680px;padding:42px 22px;
}
.final-page:before{
  content:"";position:absolute;inset:0;
  background:radial-gradient(circle at 18% 18%,#fff8 0 2px,transparent 3px),
             radial-gradient(circle at 82% 30%,#fff9 0 2px,transparent 3px),
             radial-gradient(circle at 25% 76%,#fff8 0 2px,transparent 3px),
             radial-gradient(circle at 76% 82%,#fff9 0 2px,transparent 3px);
  background-size:95px 110px;pointer-events:none;
}
.final-page>*{position:relative;z-index:1}
.final-bear{font-size:88px;line-height:1;margin:0 auto 22px;filter:drop-shadow(0 8px 8px #9c739933)}
.final-title{font:600 clamp(42px,10vw,64px)/1.08 'Playfair Display',Georgia,serif;margin:0 auto 14px;max-width:360px;color:#29243b}
.final-title span{color:#d75e91;font-style:italic}
.final-subtitle{font:500 18px/1.6 'Playfair Display',Georgia,serif;color:#62566e;max-width:310px;margin:0 auto 25px}
.final-sign{font:500 23px 'Caveat',cursive;color:#79648f;margin:0 auto 30px}
.final-replay{
  border:0;border-radius:999px;padding:15px 25px;background:#fffdfb;color:#433b50;
  box-shadow:0 7px 18px #6e5c7a26;font:600 15px inherit;cursor:pointer;
}

</style></head>
<body><main>
<section class="page active" id="page1">
<div class="spark a">✧</div><div class="spark b">♡</div><div class="spark c">✧</div><div class="spark d">✦</div>
<p class="kicker">a little something ✦</p>
<h1>There's<br>something <span>for you</span></h1>
<p class="sub">A tiny birthday surprise, made just for you.</p>
<div class="envelope-wrap">
<div class="envelope"><div class="flower">💐</div><div class="ribbon"></div><div class="env-front"></div><div class="env-flap" id="flap"></div><div class="seal">♡</div></div>
</div>
<button class="btn" onclick="openSurprise()"><small>♡</small>Open Your Surprise ✨</button>
</section>
<section class="page" id="page2">
<div class="spark a">✧</div><div class="spark b">♡</div><div class="spark c">✦</div><div class="spark d">✧</div>
<p class="kicker">just for you ✦</p>
<div class="note"><div class="for">a little note, especially</div><h2>For You ♡</h2><p>because today deserves a little extra magic</p></div>
<div class="scene"><div class="toy teddy">🧸</div><div class="toy bunny">🐰</div><div class="open-env"></div><div class="bow">🎀</div></div>
<h1 style="font-size:clamp(31px,8vw,43px);margin-bottom:8px">A little <span>surprise</span> awaits!</h1>
<p class="nextline">A tiny reminder that you deserve all the lovely things.</p>
<button class="btn" onclick="showPage3()">Continue ✨</button>
<button class="btn back" onclick="backHome()">Go back</button>
</section>

<section class="page room-page" id="page3">
  <div class="spark a">✧</div><div class="spark b">✦</div><div class="spark c">·</div><div class="spark d">✧</div>
  <div class="moon">☾</div>
  <p class="room-kicker">Shhh...</p>
  <h1 class="room-title">The room is<br>waiting for you.</h1>
  <p class="room-sub">Someone left the lights off on purpose.</p>
  <button class="btn lamp-btn" id="lightsButton" onclick="turnOnLights()">☼ &nbsp; Turn on the lights</button>
  <div class="sleepy-bear">🧸</div>
</section>


<section class="page birthday-page" id="page4">
  <div class="bunting">🎏 🎀 🎏 🎀 🎏</div>
  <p class="bday-kicker">Look who's having a birthday!</p>
  <h1 class="bday-title">Happy Birthday,<br><span>Hansika</span> ✨</h1>
  <div class="date-pill">✿ &nbsp; 28 September</div>
  <button class="btn bday-btn" onclick="showPage5()">There's more ♡</button>
  <div class="party-scene">
    <div class="balloon one">🎈</div><div class="balloon two">🎈</div>
    <div class="balloon three">🎈</div><div class="balloon four">🎈</div>
    <div class="bouquet">💐</div><div class="gift">🎁</div>
    <div class="party-bear">🧸</div>
  </div>
  <p class="bday-footer">Yay, you're here! ♡</p>
  <p id="birthdayWish" style="display:none;color:#76636a;line-height:1.7;max-width:310px;margin:0 auto 14px">Wishing you a day filled with little joys, lovely surprises and all the happiness you deserve. Happy Birthday! ♡</p>
  <button class="btn back" onclick="backToRoom()">Back</button>
</section>


<section class="page cake-page" id="page5">
  <div class="spark a">✧</div><div class="spark b">✦</div><div class="spark c">♡</div><div class="spark d">✧</div>
  <p class="cake-kicker">Cake time ✨</p>
  <h1>Make the <span>first cut</span></h1>
  <p class="cake-instruction">Swipe down across the cake, top to bottom.</p>
  <div class="cake-stage">
<div class="cake-plate"></div>
    <div class="cake" id="birthdayCake" aria-label="Swipe down on the cake to cut it">
      <div class="candles"><i class="candle"></i><i class="candle"></i><i class="candle"></i></div>
      <div class="tier top"><div class="icing"></div><div class="cake-decoration">🍒 ✦ 🍒</div></div>
      <div class="tier mid"><div class="icing"></div></div>
      <div class="tier bottom"><div class="icing"></div></div>
      <div class="cut-line"></div>
    </div>
  </div>
  <p class="cake-hint" id="cakeHint">Touch the cake and swipe down to make the first cut ♡</p>
  <p class="cake-result" id="cakeResult">Yay! Make a wish, birthday girl! 🎂</p>
  <button class="btn back" onclick="backToBirthday()">Back</button>
</section>


<section class="page wish-page" id="page6">
  <div class="spark a">✧</div><div class="spark b">✦</div><div class="spark c">♡</div><div class="spark d">✧</div>
  <div class="wish-art">
    <div class="wish-bear">🧸</div>
    <div class="wish-cake">🎂</div>
  </div>
  <div class="wish-stars">✦ ✧ ✦</div>
  <h1 class="wish-title">Close your eyes...</h1>
  <p class="wish-subtitle">Make a little wish for the year ahead.</p>
  <button class="btn wish-button" id="wishButton" onclick="makeBirthdayWish()">I made my wish ✨</button>
  <p class="wish-reveal" id="wishReveal">May this year bring you countless reasons to smile, beautiful little surprises, and everything your heart is hoping for. ♡</p>
  <button class="btn back" onclick="backToCake()">Back</button>
</section>


<section class="page memories-page" id="page7">
  <div class="spark a">✧</div><div class="spark b">✦</div><div class="spark c">♡</div><div class="spark d">✧</div>
  <p class="bday-kicker">A little trip down memory lane</p>
  <h1 class="memories-title">Some moments are worth keeping forever.</h1>
  <p class="memories-subtitle">Here's to all the laughs, chaos, late-night talks and little moments. ♡</p>
  <div class="polaroid-grid">
    <div class="polaroid"><span class="tape"></span><div class="polaroid-art">🧸 🐰 🌼</div><p class="polaroid-caption">that sunny picnic</p></div>
    <div class="polaroid"><span class="tape"></span><div class="polaroid-art">🧸 🐰 🌙</div><p class="polaroid-caption">counting stars</p></div>
    <div class="polaroid"><span class="tape"></span><div class="polaroid-art">🧸 🐰 🎀</div><p class="polaroid-caption">the great baking day</p></div>
    <div class="polaroid"><span class="tape"></span><div class="polaroid-art">🧸 🐰 🎡</div><p class="polaroid-caption">on top of the world</p></div>
  </div>
  <div class="memory-heart">❤️</div>
  <button class="btn bday-btn" onclick="showMemoryNote()">Read your little note ♡</button>
  <p id="memoryNote" class="wish-reveal" style="display:none">Some of the best memories are made in the simplest moments. Here's to many more laughs, silly conversations and happy days ahead. ♡</p>
  <button class="btn back" onclick="backToWish()">Back</button>
</section>


<section class="page letter-page" id="page8">
  <div class="spark a">✧</div><div class="spark b">✦</div><div class="spark c">♡</div><div class="spark d">✧</div>
  <p class="letter-top">A little something, from me to you</p>
  <h1 class="letter-heading">For you, <span>Hansika</span> ♡</h1>
  <div class="letter-paper">
    <p>Happy birthday, you wonderful human.</p>
    <p>I wanted to make you something that felt a little like you — warm, a bit silly, and full of tiny surprises. So here's a small corner of the internet, made just for today.</p>
    <p>Thank you for the laughs, the random conversations, and all those little moments that probably seemed ordinary at the time. Somehow, they're the kind of things that stay with you.</p>
    <p>Life has its way of changing the rhythm of things. Some days don't sound quite like they used to, but that doesn't make the good parts any less special. Every now and then, a familiar little thing brings back a memory and leaves a quiet smile.</p>
    <p>I hope this year brings you slow mornings, loud laughs, good news you've been waiting for, and at least one perfect slice of cake. Whatever you're wishing for, I hope it finds its way to you.</p>
    <p>And most importantly, I hope you always have reasons to feel happy, appreciated, and proud of yourself.</p>
    <p class="letter-sign">Happy birthday. Today is all yours. ♡</p>
  </div>
  <p class="letter-last">Made with a little care, and lots of good wishes ✨</p>
  <button class="btn bday-btn" onclick="showPage9()">One last little thing ♡</button>
<button class="btn back" onclick="backToMemories()">Back</button>
</section>


<section class="page final-page" id="page9">
  <div class="spark a">✧</div><div class="spark b">✦</div><div class="spark c">♡</div><div class="spark d">✧</div>
  <div class="final-bear">🧸🎈</div>
  <h1 class="final-title">Happy Birthday,<br><span>Hansika!</span> 🎂</h1>
  <p class="final-subtitle">May this year bring you countless little reasons to smile.</p>
  <p class="final-sign">— with love, someone who wishes you well ♡</p>
  <button class="final-replay" onclick="replayBirthday()">Replay the surprise ↻</button>
</section>

</main>
<script>
function openSurprise(){
 const flap=document.getElementById('flap');flap.style.transform='rotateX(180deg)';
 setTimeout(()=>{document.getElementById('page1').classList.remove('active');document.getElementById('page2').classList.add('active');window.scrollTo({top:0,behavior:'smooth'});},650);
}
function backHome(){document.getElementById('page2').classList.remove('active');document.getElementById('page1').classList.add('active');document.getElementById('flap').style.transform='';}

function showPage3(){
 document.getElementById('page2').classList.remove('active');
 document.getElementById('page3').classList.add('active');
 window.scrollTo({top:0,behavior:'smooth'});
}
function turnOnLights(){
 const room=document.getElementById('page3');
 room.classList.add('lit');
 document.getElementById('lightsButton').textContent='The lights are on! ✨';
 document.getElementById('lightsButton').disabled=true;
 const next=document.createElement('button'); next.className='btn'; next.style.marginTop='16px'; next.textContent='See the celebration ✨'; next.onclick=function(){document.getElementById('page3').classList.remove('active');document.getElementById('page4').classList.add('active');window.scrollTo({top:0,behavior:'smooth'});}; room.appendChild(next);
}


function showBirthdayWish(){
 const wish=document.getElementById('birthdayWish');
 wish.style.display='block';
 document.querySelector('#page4 .bday-btn').textContent='A little wish for you ♡';
}
function backToRoom(){
 document.getElementById('page4').classList.remove('active');
 document.getElementById('page3').classList.add('active');
}


function showPage5(){
 document.getElementById('page4').classList.remove('active');
 document.getElementById('page5').classList.add('active');
 window.scrollTo({top:0,behavior:'smooth'});
}
function backToBirthday(){
 document.getElementById('page5').classList.remove('active');
 document.getElementById('page4').classList.add('active');
}
(function(){
 const cake=document.getElementById('birthdayCake');
 if(!cake) return;
 let startY=null, startX=null;
 cake.addEventListener('pointerdown',function(e){
   startY=e.clientY; startX=e.clientX;
   if(cake.setPointerCapture) cake.setPointerCapture(e.pointerId);
 });
 cake.addEventListener('pointerup',function(e){
   if(startY===null) return;
   const dy=e.clientY-startY, dx=Math.abs(e.clientX-startX);
   if(dy>45 && dy>dx*.8){
     cake.classList.add('cut');
     document.getElementById('cakeHint').textContent='The first cut is made! ✨';
     document.getElementById('cakeResult').style.display='block';
     if(!document.getElementById('wishNextButton')){
       const next=document.createElement('button');
       next.id='wishNextButton'; next.className='btn'; next.style.marginTop='8px';
       next.textContent='Close your eyes… ✨'; next.onclick=function(){
         document.getElementById('page5').classList.remove('active');
         document.getElementById('page6').classList.add('active');
         window.scrollTo({top:0,behavior:'smooth'});
       };
       document.getElementById('cakeResult').after(next);
     }
   }
   startY=null;startX=null;
 });
})();


function makeBirthdayWish(){
 const reveal=document.getElementById('wishReveal');
 reveal.style.display='block';
 document.getElementById('wishButton').textContent='Wish sent to the universe ✨';
 const next=document.createElement('button');
 next.className='btn'; next.style.marginTop='12px'; next.textContent='A few memories ♡';
 next.onclick=showPage7;
 const reveal=document.getElementById('wishReveal');
 if(!document.getElementById('memoriesNext')){next.id='memoriesNext';reveal.after(next);}
}
function backToCake(){
 document.getElementById('page6').classList.remove('active');
 document.getElementById('page5').classList.add('active');
}


function showPage7(){
 document.getElementById('page6').classList.remove('active');
 document.getElementById('page7').classList.add('active');
 window.scrollTo({top:0,behavior:'smooth'});
}
function showMemoryNote(){
 document.getElementById('memoryNote').style.display='block';
 document.querySelector('#page7 .bday-btn').textContent='A little note for you ♡';
 if(!document.getElementById('letterNext')){
   const next=document.createElement('button');
   next.id='letterNext'; next.className='btn'; next.style.marginTop='10px';
   next.textContent='One last thing… 💌'; next.onclick=showPage8;
   document.getElementById('memoryNote').after(next);
 }
}
function showPage8(){
 document.getElementById('page7').classList.remove('active');
 document.getElementById('page8').classList.add('active');
 window.scrollTo({top:0,behavior:'smooth'});
}
function backToMemories(){
 document.getElementById('page8').classList.remove('active');
 document.getElementById('page7').classList.add('active');
}
function backToWish(){
 document.getElementById('page7').classList.remove('active');
 document.getElementById('page6').classList.add('active');
}


function showPage9(){
 document.querySelectorAll('main .page').forEach(p=>p.classList.remove('active'));
 document.getElementById('page9').classList.add('active');
 window.scrollTo({top:0,behavior:'smooth'});
}
function replayBirthday(){
 document.querySelectorAll('main .page').forEach(p=>p.classList.remove('active'));
 document.getElementById('page1').classList.add('active');
 const flap=document.getElementById('flap');
 if(flap) flap.style.transform='';
 const memoryNote=document.getElementById('memoryNote');
 if(memoryNote) memoryNote.style.display='none';
 const wishReveal=document.getElementById('wishReveal');
 if(wishReveal) wishReveal.style.display='none';
 const memoriesNext=document.getElementById('memoriesNext');
 if(memoriesNext) memoriesNext.remove();
 const letterNext=document.getElementById('letterNext');
 if(letterNext) letterNext.remove();
 const page7Button=document.querySelector('#page7 .bday-btn');
 if(page7Button) page7Button.textContent='Read your little note ♡';
 const page4Button=document.querySelector('#page4 .bday-btn');
 if(page4Button) page4Button.textContent="There's more ♡";
 window.scrollTo({top:0,behavior:'smooth'});
}

</script></body></html>
