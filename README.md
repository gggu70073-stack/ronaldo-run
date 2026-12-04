<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>SYRIA RUN 7.0</title>
<style>
*{box-sizing:border-box;touch-action:manipulation}
body{margin:0;background:#101820;color:#fff;font-family:Arial;overflow:hidden;text-align:center}
canvas{display:block;width:100vw;height:100dvh;touch-action:none}
.screen{position:absolute;inset:0;background:#101820f5;display:flex;flex-direction:column;justify-content:flex-start;align-items:center;padding:12px;z-index:10;overflow:auto}
#start,#over,#helpScreen,#ranking{justify-content:center}
#shop{padding-top:12px;padding-bottom:24px}
.hidden{display:none!important}
h1{color:#ffd43b;font-size:30px;margin:8px}
h2{margin:7px}
button,input{font-size:15px;padding:10px;margin:4px;border:0;border-radius:12px}
button{background:#ffd43b;color:#171717;font-weight:bold}
input{text-align:center;width:85%;max-width:300px}
#hud{position:absolute;top:8px;left:5px;right:5px;display:flex;justify-content:space-around;font-weight:bold;font-size:15px;pointer-events:none;z-index:3}
#flag{position:absolute;right:5px;top:95px;width:65px;height:45px;z-index:3}
#powerControls{position:absolute;top:48px;left:5px;display:flex;gap:3px;z-index:4;flex-wrap:wrap;max-width:78%}
.power{font-size:11px;padding:7px;background:#166c45;color:white}
#helpBtn{position:absolute;top:47px;right:8px;z-index:4;font-size:13px}
#status{position:absolute;top:100px;left:5px;color:white;font-size:12px;text-align:left;pointer-events:none;z-index:3;max-width:75%}
.welcome{background:linear-gradient(145deg,#173d2c,#101820);border:2px solid #d5aa36;border-radius:22px;padding:14px 18px;width:90%;max-width:340px;box-shadow:0 0 25px #d5aa3640;margin:8px auto}
.welcome-flag{font-size:38px}.welcome h2{color:#ffd43b;margin:7px}.welcome p{color:#ddd;margin:5px}
.welcome h3{color:white;font-size:24px;margin:5px}.welcome-line{height:2px;background:#d5aa36;margin:10px auto;width:75%}
.welcome small{color:#bbb}.developer-name{color:#ffd43b;font-size:22px}.welcome span{font-size:14px}
.shopItem{background:#183c30;border:1px solid #d5aa36;border-radius:14px;padding:7px;width:95%;max-width:340px;margin:3px}
.shopItem p{margin:4px;font-size:12px;color:#ddd}
</style>
</head>
<body>
<canvas id="game" width="600" height="900"></canvas>
<div id="hud" class="hidden"><span>🪙 <b id="coins">0</b></span><span>⏱️ <b id="time">0</b></span><span>⭐ <b id="score">0</b></span></div>
<img id="flag" class="hidden" src="syria_flag.png" alt="علم سوريا">
<button id="helpBtn" class="hidden" onclick="showHelp()">مساعدة</button>
<div id="powerControls" class="hidden">
<button class="power" onclick="activate('magnet')">🧲 <span id="magCount">0</span></button>
<button class="power" onclick="activate('shield')">🛡️ <span id="shieldCount">0</span></button>
<button class="power" onclick="activate('speed')">⚡ <span id="speedCount">0</span></button>
<button class="power" onclick="activate('double')">💰×2 <span id="doubleCount">0</span></button>
<button class="power" onclick="activate('freeze')">❄️ <span id="freezeCount">0</span></button>
<button class="power" onclick="activate('ghost')">👻 <span id="ghostCount">0</span></button>
<button class="power" onclick="activate('magnetPlus')">🧲+ <span id="magnetPlusCount">0</span></button>
<button class="power" onclick="activate('jump')">🚀 <span id="jumpCount">0</span></button>
<button class="power" onclick="activate('electric')">⚡🛡️ <span id="electricCount">0</span></button>
<button class="power" onclick="activate('slow')">🐢 <span id="slowCount">0</span></button>
<button class="power" onclick="activate('goldShield')">🌟 <span id="goldShieldCount">0</span></button>
</div>
<div id="status"></div>

<div id="start" class="screen">
<h1>🇸🇾 SYRIA RUN 7.0</h1>
<div class="welcome"><div class="welcome-flag">🇸🇾</div><h2>أهلاً بالأحرار</h2><p>مرحباً بكم في عالم</p><h3>SYRIA RUN</h3><div class="welcome-line"></div><small>إبداع وتطوير</small><h2 class="developer-name">ياسر الفاعوري</h2><span>صنع بكل فخر ❤️</span></div>
<input id="playerName" maxlength="15" placeholder="اكتب اسم اللاعب">
<button onclick="startGame()">ابدأ اللعب ▶</button><button onclick="showShop()">🛒 المتجر</button><button onclick="showRanking()">🏆 ترتيب اللاعبين</button>
</div>

<div id="shop" class="screen hidden">
<h1>🛒 المتجر السوري</h1><p>رصيدك: 🪙 <b id="shopCoins">0</b></p>
<div class="shopItem"><button onclick="buy('magnet',25)">🧲 مغناطيس - 25</button><p>يجذب العملات لمدة 6 ثوانٍ</p></div>
<div class="shopItem"><button onclick="buy('shield',20)">🛡️ درع سوريا - 20</button><p>يحميك من اصطدام واحد</p></div>
<div class="shopItem"><button onclick="buy('speed',15)">⚡ زيادة السرعة - 15</button><p>سرعة إضافية لمدة 4 ثوانٍ</p></div>
<div class="shopItem"><button onclick="buy('double',30)">💰 مضاعفة العملات - 30</button><p>تضاعف العملات لمدة 8 ثوانٍ</p></div>
<div class="shopItem"><button onclick="buy('freeze',30)">❄️ تجميد العوائق - 30</button><p>يوقف العوائق لمدة 3 ثوانٍ</p></div>
<div class="shopItem"><button onclick="buy('life',45)">❤️ حياة إضافية - 45</button><p>تنقذك من اصطدام واحد تلقائياً</p></div>
<div class="shopItem"><button onclick="buy('pouch',10)">💰 كيس عملات - 10</button><p>يضيف 50 عملة فوراً</p></div>
<div class="shopItem"><button onclick="buy('ghost',35)">👻 الاختفاء - 35</button><p>يحميك من العوائق لمدة 5 ثوانٍ</p></div>
<div class="shopItem"><button onclick="buy('magnetPlus',40)">🧲 مغناطيس قوي - 40</button><p>يجذب العملات من كل المسارات لمدة 8 ثوانٍ</p></div>
<div class="shopItem"><button onclick="buy('jump',35)">🚀 قفزة خارقة - 35</button><p>تتجاوز العوائق لمدة 4 ثوانٍ</p></div>
<div class="shopItem"><button onclick="buy('electric',40)">⚡🛡️ حماية كهربائية - 40</button><p>تحميك لمدة 5 ثوانٍ</p></div>
<div class="shopItem"><button onclick="buy('slow',35)">🐢 إبطاء المطارد - 35</button><p>يبطئ اقتراب المطارد لمدة 7 ثوانٍ</p></div>
<div class="shopItem"><button onclick="buy('goldShield',55)">🌟 الدرع الذهبي - 55</button><p>يتحمل اصطدامين قبل أن ينتهي</p></div>
<button onclick="backHome()">رجوع</button>
</div>

<div id="ranking" class="screen hidden"><h1>🏆 ترتيب اللاعبين</h1><div id="rankList"></div><button onclick="backHome()">رجوع</button></div>
<div id="helpScreen" class="screen hidden"><h1>❓ المساعدة</h1><p>اسحب يميناً أو يساراً لتغيير المسار.</p><p>اجمع العملات وتجنب العوائق.</p><p>اشترِ القوى من المتجر واستخدمها أثناء اللعب.</p><p>المطارد لا يمسك بك إلا إذا اصطدمت بعائق.</p><button onclick="backGame()">رجوع للعبة</button></div>
<div id="over" class="screen hidden"><h1 id="overTitle">🇸🇾 ارفع راسك فوق</h1><h2 id="overSubtitle">أنت سوري حر ❤️</h2><p>نتيجتك: <b id="finalScore">0</b></p><p>عملات الجولة: <b id="finalCoins">0</b></p><button onclick="startGame()">إعادة اللعب 🔄</button><button onclick="backHome()">القائمة الرئيسية</button></div>
<audio id="music" src="music.mp3" loop preload="auto"></audio><audio id="freedom" src="freedom.mp3" preload="auto"></audio>

<script>
const canvas=document.getElementById("game"),ctx=canvas.getContext("2d"),W=600,H=900;
const coinImg=new Image();coinImg.src="syria_coin.png";
const flagImg=new Image();flagImg.src="syria_flag.png";
const music=document.getElementById("music"),freedom=document.getElementById("freedom");
music.loop=true;music.volume=.5;
function stopMusic(){music.pause();music.currentTime=0}
function playMusic(){freedom.pause();music.currentTime=0;music.play().catch(()=>{})}
function playFreedom(){stopMusic();freedom.currentTime=0;freedom.play().catch(()=>{})}
const defaults={magnet:0,shield:0,speed:0,double:0,freeze:0,life:0,ghost:0,magnetPlus:0,jump:0,electric:0,slow:0,goldShield:0};
function readJSON(k,fallback){try{return JSON.parse(localStorage.getItem(k)||"null")||fallback}catch(e){return fallback}}
let wallet=Math.max(0,Number(localStorage.getItem("syriaWallet")||0));
let inventory=Object.assign({},defaults,readJSON("syriaItems",{}));
let player={lane:1,x:300},obstacles=[],money=[],score=0,runCoins=0,seconds=0,frame=0,roadMove=0;
let running=false,last=0,playerName="لاعب",caught=false;
let magnet=0,shield=0,goldShield=0,speedBoost=0,doubleCoins=0,freezeTime=0,ghostTime=0,magnetPlusTime=0,jumpTime=0,electricTime=0,slowTime=0;
let chaserX=300,chaserY=930,chaserDelay=.2,chaserSpeed=.75;
function save(){localStorage.setItem("syriaWallet",wallet);localStorage.setItem("syriaItems",JSON.stringify(inventory))}
function show(id){document.querySelectorAll(".screen").forEach(x=>x.classList.add("hidden"));if(id)document.getElementById(id).classList.remove("hidden")}
function laneX(l){return 150+l*150}
function startGame(){
 playerName=document.getElementById("playerName").value.trim()||"لاعب";playMusic();show(null);
 ["hud","flag","helpBtn","powerControls"].forEach(id=>document.getElementById(id).classList.remove("hidden"));
 obstacles=[];money=[];score=runCoins=seconds=frame=roadMove=0;
 magnet=shield=goldShield=speedBoost=doubleCoins=freezeTime=ghostTime=magnetPlusTime=jumpTime=electricTime=slowTime=0;
 player.lane=1;player.x=300;chaserX=300;chaserY=930;chaserDelay=.2;chaserSpeed=.75;caught=false;last=0;running=true;
 updateInventoryUI();requestAnimationFrame(loop)
}
function drawRoad(){
 ctx.fillStyle="#687c50";ctx.fillRect(0,0,W,H);
 for(let i=0;i<12;i++){let y=(i*100+roadMove)%H;ctx.fillStyle="#9b8062";ctx.fillRect(0,y,62,75);ctx.fillRect(538,y,62,75);ctx.fillStyle="#e7d4a9";ctx.fillRect(12,y+15,18,20);ctx.fillRect(32,y+15,18,20);ctx.fillRect(550,y+15,18,20);ctx.fillRect(575,y+15,15,20)}
 ctx.fillStyle="#30363a";ctx.fillRect(65,0,470,H);ctx.strokeStyle="#fff";ctx.lineWidth=5;ctx.setLineDash([35,30]);ctx.beginPath();ctx.moveTo(215,0);ctx.lineTo(215,H);ctx.moveTo(365,0);ctx.lineTo(365,H);ctx.stroke();ctx.setLineDash([])
}
function drawSmallFlag(x,y,w){ctx.save();ctx.strokeStyle="#ddd";ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(x,y+5);ctx.lineTo(x,y-25+w);ctx.stroke();ctx.fillStyle="#16803a";ctx.fillRect(x,y-25+w,25,8);ctx.fillStyle="#fff";ctx.fillRect(x,y-17+w,25,8);ctx.fillStyle="#111";ctx.fillRect(x,y-9+w,25,8);ctx.fillStyle="#d22";for(let i=0;i<3;i++){ctx.beginPath();ctx.arc(x+7+i*7,y-13+w,2,0,Math.PI*2);ctx.fill()}ctx.restore()}
function drawCrowd(){for(let i=0;i<12;i++){let y=(i*85+roadMove*.7)%900,w=Math.sin(frame*.12+i)*5;for(let side of [0,1]){let x=side===0?35:565;ctx.fillStyle="#222";ctx.beginPath();ctx.arc(x,y,13,0,Math.PI*2);ctx.fill();ctx.fillStyle=["#d9a078","#b87950","#e5bd91"][i%3];ctx.beginPath();ctx.arc(x,y-5,8,0,Math.PI*2);ctx.fill();ctx.fillStyle="#16803a";ctx.fillRect(x-12,y+13,24,25);drawSmallFlag(x+12,y+5,w)}}}
function drawPlayer(){
 ctx.fillStyle="#0006";ctx.beginPath();ctx.ellipse(player.x,770,38,12,0,0,Math.PI*2);ctx.fill();
 ctx.fillStyle="#111";ctx.fillRect(player.x-20,750,16,43);ctx.fillRect(player.x+5,750,16,43);
 ctx.fillStyle="#fff";ctx.fillRect(player.x-25,690,50,70);ctx.fillStyle="#16803a";ctx.fillRect(player.x-25,690,50,48);
 if(flagImg.complete&&flagImg.naturalWidth)ctx.drawImage(flagImg,player.x-19,704,38,23);
 ctx.fillStyle="#d9a078";ctx.beginPath();ctx.arc(player.x,668,24,0,Math.PI*2);ctx.fill();ctx.fillStyle="#111";ctx.fillRect(player.x-22,648,44,10);
 if(shield>0||electricTime>0||goldShield>0){ctx.strokeStyle=goldShield>0?"#ffd43b":"#36cfff";ctx.lineWidth=7;ctx.beginPath();ctx.arc(player.x,715,52,0,Math.PI*2);ctx.stroke()}
 if(jumpTime>0){ctx.fillStyle="#fff";ctx.font="bold 20px Arial";ctx.fillText("🚀",player.x-12,620)}
}
function drawChaser(){let bob=Math.sin(frame*.2)*4;ctx.save();ctx.translate(chaserX,chaserY+bob);ctx.fillStyle="#0006";ctx.beginPath();ctx.ellipse(0,48,34,10,0,0,Math.PI*2);ctx.fill();ctx.fillStyle="#222";ctx.fillRect(-19,25,14,35);ctx.fillRect(5,25,14,35);ctx.fillStyle="#fff";ctx.fillRect(-24,-5,48,45);ctx.fillStyle="#555";ctx.fillRect(-24,-5,48,12);ctx.fillStyle="#d9a078";ctx.beginPath();ctx.arc(0,-28,22,0,Math.PI*2);ctx.fill();ctx.fillStyle="#222";ctx.fillRect(-23,-48,46,10);ctx.fillStyle="#fff";ctx.font="bold 17px Arial";ctx.textAlign="center";ctx.fillText("المطارد",0,-62);ctx.restore()}
function drawObstacles(){obstacles.forEach(o=>{let x=laneX(o.lane);if(o.type===0){ctx.fillStyle="#ff8c00";ctx.fillRect(x-48,o.y,96,90);ctx.fillStyle="#222";ctx.fillRect(x-48,o.y+12,96,15);ctx.fillRect(x-48,o.y+55,96,15);ctx.strokeStyle="#fff";ctx.lineWidth=5;ctx.strokeRect(x-48,o.y,96,90)}else{ctx.fillStyle="#777";ctx.beginPath();ctx.moveTo(x-48,o.y+85);ctx.lineTo(x-35,o.y+12);ctx.lineTo(x+20,o.y);ctx.lineTo(x+48,o.y+85);ctx.closePath();ctx.fill();ctx.strokeStyle="#fff";ctx.lineWidth=4;ctx.stroke()}})}
function drawMoney(){money.forEach(m=>{let x=laneX(m.lane);if(coinImg.complete&&coinImg.naturalWidth)ctx.drawImage(coinImg,x-22,m.y-22,44,44);else{ctx.fillStyle="#ffd43b";ctx.beginPath();ctx.arc(x,m.y,19,0,Math.PI*2);ctx.fill();ctx.fillStyle="#573b00";ctx.font="bold 18px Arial";ctx.textAlign="center";ctx.fillText("ل",x,m.y+6)}})}
function updateInventoryUI(){for(let k of Object.keys(defaults)){let el=document.getElementById(k==="magnet"?"magCount":k==="shield"?"shieldCount":k==="speed"?"speedCount":k==="double"?"doubleCount":k==="freeze"?"freezeCount":k==="ghost"?"ghostCount":k==="magnetPlus"?"magnetPlusCount":k==="jump"?"jumpCount":k==="electric"?"electricCount":k==="slow"?"slowCount":"goldShieldCount");if(el)el.textContent=inventory[k]||0}}
function activate(type){
 if(!running)return;if(!inventory[type]){alert("لا تملك هذه الميزة! اشترها من المتجر.");return}
 inventory[type]--;
 const times={magnet:360,shield:600,speed:240,double:480,freeze:180,ghost:300,magnetPlus:480,jump:240,electric:300,slow:420,goldShield:900};
 if(type==="magnet")magnet=times[type];if(type==="shield")shield=times[type];if(type==="speed")speedBoost=times[type];if(type==="double")doubleCoins=times[type];if(type==="freeze")freezeTime=times[type];if(type==="ghost")ghostTime=times[type];if(type==="magnetPlus")magnetPlusTime=times[type];if(type==="jump")jumpTime=times[type];if(type==="electric")electricTime=times[type];if(type==="slow")slowTime=times[type];if(type==="goldShield")goldShield=2;
 save();updateInventoryUI()
}
function buy(type,cost){
 if(type==="pouch"){if(wallet<cost){alert("عملاتك غير كافية!");return}wallet-=cost;wallet+=50;save();document.getElementById("shopCoins").textContent=wallet;return}
 if(wallet<cost){alert("عملاتك غير كافية!");return}
 wallet-=cost;inventory[type]=(inventory[type]||0)+1;save();document.getElementById("shopCoins").textContent=wallet;updateInventoryUI()
}
function updateChaser(dt){if(chaserDelay>0){chaserDelay=Math.max(0,chaserDelay-dt/60);return}chaserX+=(player.x-chaserX)*Math.min(1,.045*dt);chaserSpeed=Math.min(1.65,chaserSpeed+.0008*dt);let slow=slowTime>0?.35:1;chaserY=Math.max(805,chaserY-chaserSpeed*dt*slow)}
function loop(t){
 if(!running)return;let dt=Math.min((t-last)/16.67||1,2);last=t;frame+=dt;seconds+=dt/60;
 let speed=(5+seconds*.12)*(speedBoost>0?1.7:1);roadMove=(roadMove+speed*dt)%100;
 speedBoost=Math.max(0,speedBoost-dt);shield=Math.max(0,shield-dt);magnet=Math.max(0,magnet-dt);doubleCoins=Math.max(0,doubleCoins-dt);freezeTime=Math.max(0,freezeTime-dt);ghostTime=Math.max(0,ghostTime-dt);magnetPlusTime=Math.max(0,magnetPlusTime-dt);jumpTime=Math.max(0,jumpTime-dt);electricTime=Math.max(0,electricTime-dt);slowTime=Math.max(0,slowTime-dt);
 updateChaser(dt);
 if(frame>Math.max(32,68-seconds*.5)){obstacles.push({lane:Math.floor(Math.random()*3),y:-110,type:Math.random()<.5?0:1});frame=0}
 if(Math.random()<.035*dt)money.push({lane:Math.floor(Math.random()*3),y:-40});
 if(freezeTime<=0)obstacles.forEach(o=>o.y+=speed*dt);money.forEach(m=>m.y+=speed*dt);
 if(magnet>0||magnetPlusTime>0)money.forEach(m=>{if(magnetPlusTime>0||Math.abs(m.y-720)<230){m.lane=player.lane;m.y+=(720-m.y)*.12*dt}});
 for(let i=obstacles.length-1;i>=0;i--){let o=obstacles[i],x=laneX(o.lane),hit=player.x-25<x+48&&player.x+25>x-48&&690<o.y+90&&760>o.y;if(hit&&jumpTime<=0){if(shield>0||ghostTime>0||electricTime>0){if(shield>0)shield=0;obstacles.splice(i,1)}else if(goldShield>0){goldShield--;obstacles.splice(i,1)}else if(inventory.life>0){inventory.life--;save();obstacles.splice(i,1);document.getElementById("status").textContent="❤️ نجوت بالحياة الإضافية!"}else{caught=true;chaserX=player.x;endGame();return}}}
 for(let i=money.length-1;i>=0;i--){let m=money[i];if(m.lane===player.lane&&m.y>675&&m.y<785){let earned=doubleCoins>0?2:1;runCoins+=earned;wallet+=earned;money.splice(i,1);save()}}
 obstacles=obstacles.filter(o=>o.y<H+120);money=money.filter(m=>m.y<H+60);
 player.x+=(laneX(player.lane)-player.x)*Math.min(1,.28*dt);score+=dt;
 drawRoad();drawCrowd();drawMoney();drawObstacles();drawChaser();drawPlayer();
 document.getElementById("coins").textContent=wallet;document.getElementById("score").textContent=Math.floor(score);document.getElementById("time").textContent=Math.floor(seconds);
 let a=[];if(magnet>0)a.push("مغناطيس "+Math.ceil(magnet/60)+"ث");if(shield>0)a.push("درع");if(speedBoost>0)a.push("سرعة");if(doubleCoins>0)a.push("ضعف العملات");if(freezeTime>0)a.push("تجميد");if(ghostTime>0)a.push("اختفاء");if(magnetPlusTime>0)a.push("مغناطيس قوي");if(jumpTime>0)a.push("قفزة");if(electricTime>0)a.push("حماية كهربائية");if(slowTime>0)a.push("إبطاء المطارد");if(goldShield>0)a.push("درع ذهبي "+goldShield);if(inventory.life>0)a.push("حياة إضافية "+inventory.life);
 document.getElementById("status").textContent=a.join(" | ");requestAnimationFrame(loop)
}
function move(dir){if(running)player.lane=Math.max(0,Math.min(2,player.lane+dir))}
let sx=0,sy=0;canvas.addEventListener("touchstart",e=>{if(!running)return;sx=e.changedTouches[0].clientX;sy=e.changedTouches[0].clientY},{passive:true});
canvas.addEventListener("touchend",e=>{if(!running)return;let dx=e.changedTouches[0].clientX-sx,dy=e.changedTouches[0].clientY-sy;if(Math.abs(dx)>25&&Math.abs(dx)>Math.abs(dy))move(dx<0?-1:1)},{passive:true});
document.addEventListener("keydown",e=>{if(e.key==="ArrowLeft"||e.key==="a")move(-1);if(e.key==="ArrowRight"||e.key==="d")move(1)});
function endGame(){
 if(!running)return;running=false;stopMusic();["hud","flag","helpBtn","powerControls"].forEach(id=>document.getElementById(id).classList.add("hidden"));
 document.getElementById("finalScore").textContent=Math.floor(score);document.getElementById("finalCoins").textContent=runCoins;
 document.getElementById("overTitle").textContent=caught?"انتهت الجولة!":"🇸🇾 ارفع راسك فوق";document.getElementById("overSubtitle").textContent=caught?"لقد اصطدمت بعائق! حاول مرة ثانية.":"أنت سوري حر ❤️";
 let records=readJSON("syriaRecords",[]);records.push({name:playerName,score:Math.floor(score)});records.sort((a,b)=>b.score-a.score);localStorage.setItem("syriaRecords",JSON.stringify(records.slice(0,10)));show("over");playFreedom()
}
function showShop(){document.getElementById("shopCoins").textContent=wallet;show("shop")}
function safeText(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function showRanking(){let r=readJSON("syriaRecords",[]);document.getElementById("rankList").innerHTML=r.length?r.map((x,i)=>`<p>${i+1}. ${safeText(x.name)} - ${x.score}</p>`).join(""):"لا توجد نتائج بعد";show("ranking")}
function showHelp(){if(!running)return;running=false;music.pause();show("helpScreen")}
function backGame(){show(null);running=true;last=0;music.play().catch(()=>{});requestAnimationFrame(loop)}
function backHome(){running=false;stopMusic();freedom.pause();freedom.currentTime=0;["hud","flag","helpBtn","powerControls"].forEach(id=>document.getElementById(id).classList.add("hidden"));show("start")}
</script>
</body>
</html>
