<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>SYRIA RUN 18.0</title>
<style>
*{box-sizing:border-box;touch-action:manipulation}
body{margin:0;background:#101820;color:white;font-family:Arial;overflow:hidden;text-align:center}
canvas{display:block;width:100vw;height:100dvh;touch-action:none}
.screen{position:fixed;inset:0;background:#101820f5;display:flex;flex-direction:column;justify-content:center;align-items:center;padding:12px;z-index:10;overflow:auto}
.hidden{display:none!important}
h1{color:#ffd43b;font-size:29px;margin:8px}
button,input{font-size:15px;padding:11px;margin:5px;border:0;border-radius:12px}
button{background:#ffd43b;color:#171717;font-weight:bold}
input{text-align:center;width:85%;max-width:300px}
#hud{position:fixed;top:8px;left:5px;right:5px;display:flex;justify-content:space-around;font-weight:bold;font-size:15px;pointer-events:none;z-index:3}
#flag{position:fixed;right:5px;top:95px;width:65px;height:45px;z-index:3}
#powerButton{position:fixed;top:48px;left:5px;z-index:5;background:#166c45;color:white}
#powerControls{position:fixed;top:95px;left:5px;z-index:5;background:#102b22ee;border:1px solid #d5aa36;border-radius:12px;padding:6px;width:155px;max-height:60vh;overflow:auto}
.power{display:block;width:100%;font-size:12px;padding:8px;background:#166c45;color:white;margin:3px 0}
#helpBtn{position:fixed;top:48px;right:8px;z-index:4;font-size:13px}
#status{position:fixed;top:150px;left:5px;color:white;font-size:12px;text-align:left;pointer-events:none;z-index:3;max-width:75%}
.welcome{background:linear-gradient(145deg,#173d2c,#101820);border:2px solid #d5aa36;border-radius:22px;padding:14px 18px;width:90%;max-width:340px}
.welcome h2{color:#ffd43b}.developer-name{color:#ffd43b;font-size:22px}
.shopItem,.characterItem,.mission{background:#183c30;border:1px solid #d5aa36;border-radius:14px;padding:9px;width:95%;max-width:350px;margin:5px}
.shopItem p,.characterItem p,.mission p{margin:4px;font-size:12px;color:#ddd}
.characterItem{display:flex;align-items:center;justify-content:space-between;gap:5px}
.characterIcon{font-size:35px;min-width:48px}.characterInfo{flex:1;text-align:right}
.characterItem button,.mission button{font-size:12px;padding:9px}
.characterInfo b,.sectionTitle{color:#ffd43b}
#shop,#missions{justify-content:flex-start;padding-top:15px}
#shopItems,#characterItems,#missionItems{width:100%;display:flex;flex-direction:column;align-items:center}
.small{font-size:12px;color:#ddd;max-width:340px}

.screen{background:radial-gradient(circle at top,#1d4938f5,#101820f7 65%)}
button{box-shadow:0 3px 0 #9c7415;transition:transform .12s,filter .12s}
button:active{transform:translateY(2px);filter:brightness(.9)}
button:disabled{opacity:.45;box-shadow:none}
#pauseBtn{position:fixed;top:48px;left:50%;transform:translateX(-50%);z-index:5;background:#253c65;color:#fff;font-size:13px}
#toast{position:fixed;top:185px;left:50%;transform:translateX(-50%);z-index:8;background:#101820ef;border:1px solid #ffd43b;border-radius:14px;padding:10px 15px;font-weight:bold;display:none;max-width:90%;pointer-events:none}
#crateHint{position:fixed;bottom:18px;left:50%;transform:translateX(-50%);z-index:4;background:#101820cc;border:1px solid #ffd43b;padding:7px 12px;border-radius:12px;font-size:12px;pointer-events:none}
#achievementItems{width:100%;max-width:360px}
.achievement{background:#183c30;border:1px solid #d5aa36;border-radius:14px;padding:10px;margin:6px}
.achievement.locked{opacity:.55;filter:grayscale(.8)}
#pauseScreen{background:#07111bef}
</style>
</head>
<body>
<canvas id="game" width="600" height="900"></canvas>
<div id="hud" class="hidden"><span>🪙 <b id="coins">0</b></span><span>⏱️ <b id="time">0</b></span><span>⭐ <b id="score">0</b></span><span id="stageLabel">🏙️ المدينة</span></div>
<img id="flag" class="hidden" src="syria_flag.png">
<button id="powerButton" class="hidden" onclick="togglePowers()">⚡ القوى ▼</button>
<div id="powerControls" class="hidden">
<button class="power" onclick="activate('magnet')">🧲 مغناطيس <span id="magnetCount">0</span></button>
<button class="power" onclick="activate('shield')">🛡️ درع <span id="shieldCount">0</span></button>
<button class="power" onclick="activate('speed')">⚡ سرعة <span id="speedCount">0</span></button>
<button class="power" onclick="activate('double')">💰 مضاعفة <span id="doubleCount">0</span></button>
<button class="power" onclick="activate('freeze')">❄️ تجميد <span id="freezeCount">0</span></button>
<button class="power" onclick="activate('ghost')">👻 اختفاء <span id="ghostCount">0</span></button>
<button class="power" onclick="activate('magnetPlus')">🧲 مغناطيس قوي <span id="magnetPlusCount">0</span></button>
<button class="power" onclick="activate('jump')">🚀 قفزة <span id="jumpCount">0</span></button>
<button class="power" onclick="activate('electric')">⚡ حماية <span id="electricCount">0</span></button>
<button class="power" onclick="activate('goldShield')">🌟 درع ذهبي <span id="goldShieldCount">0</span></button>
<button class="power" onclick="activate('dash')">💨 اندفاع <span id="dashCount">0</span></button>
<button class="power" onclick="activate('coinBurst')">🪙 دفعة عملات <span id="coinBurstCount">0</span></button>
</div>
<div id="status"></div><button id="helpBtn" class="hidden" onclick="showHelp()">مساعدة</button><button id="pauseBtn" class="hidden" onclick="togglePause()">⏸ إيقاف</button><div id="toast"></div><div id="crateHint" class="hidden">🎁 الصناديق الذهبية تمنحك مكافآت عشوائية</div>

<div id="start" class="screen">
<h1>🇸🇾 SYRIA RUN 18.0</h1>
<div class="welcome"><div style="font-size:42px">🇸🇾</div><h2>أهلاً بالأحرار</h2><p>مرحباً بكم في عالم</p><h2>SYRIA RUN</h2><hr><small>إبداع وتطوير</small><div class="developer-name">ياسر الفاعوري</div><p>صنع بكل فخر ❤️</p></div>
<p>🪙 رصيدك: <b id="homeCoins">0</b></p><p>👤 شخصيتك: <b id="homeCharacter">سوري</b></p>
<input id="playerName" maxlength="15" placeholder="اكتب اسم اللاعب">
<button onclick="startGame()">ابدأ اللعب ▶</button><button onclick="showShop()">🛒 المتجر</button>
<button onclick="showMissions()">🎯 المهام اليومية</button><button onclick="showRanking()">🏆 ترتيب اللاعبين</button><button onclick="showAchievements()">🎖️ الإنجازات</button>
</div>
<div id="shop" class="screen hidden">
<h1>🛒 المتجر السوري</h1><p>رصيدك: 🪙 <b id="shopCoins">0</b></p>
<h3 class="sectionTitle">👤 متجر الشخصيات</h3><div id="characterItems"></div>
<h3 class="sectionTitle">⚡ متجر القوى</h3><div id="shopItems"></div><button onclick="backHome()">رجوع</button>
</div>
<div id="missions" class="screen hidden"><h1>🎯 المهام اليومية</h1><p class="small">تتجدد المهام كل يوم، وتُحفظ مكافآتك على هذا الجهاز.</p><div id="missionItems"></div><button onclick="backHome()">رجوع</button></div>
<div id="ranking" class="screen hidden"><h1>🏆 ترتيب اللاعبين</h1><div id="rankList"></div><button onclick="backHome()">رجوع</button></div><div id="achievements" class="screen hidden"><h1>🎖️ سجل الإنجازات</h1><p class="small">إنجازاتك محفوظة على هذا الجهاز.</p><div id="achievementItems"></div><button onclick="backHome()">رجوع</button></div><div id="pauseScreen" class="screen hidden"><h1>⏸️ اللعبة متوقفة</h1><p>الجولة متوقفة مؤقتاً.</p><button onclick="togglePause()">متابعة اللعب ▶</button><button onclick="backHome()">القائمة الرئيسية</button></div>
<div id="helpScreen" class="screen hidden"><h1>❓ المساعدة</h1><p>اسحب يميناً أو يساراً لتغيير المسار.</p><p>اجمع العملات وتجنب العوائق.</p><p>استخدم القوى من زر ⚡ القوى.</p><p>المطارد يتبعك بعد تأخير 0.2 ثانية.</p><p>المناطق تتغير بين دمشق وحلب وحمص والصحراء وطريق الليل.</p><p>اجمع الصناديق الذهبية لتحصل على مكافآت عشوائية.</p><p>يمكنك إيقاف الجولة مؤقتاً من زر الإيقاف.</p><button onclick="backGame()">رجوع للعبة</button></div>
<div id="over" class="screen hidden"><h1>🇸🇾 انتهت الجولة</h1><h2 id="overSubtitle">اصطدمت بعائق! حاول مرة ثانية ❤️</h2><p>نتيجتك: <b id="finalScore">0</b></p><p>عملات الجولة: <b id="finalCoins">0</b></p><button onclick="startGame()">إعادة اللعب 🔄</button><button onclick="backHome()">القائمة الرئيسية</button></div>
<audio id="music" src="music.mp3" loop></audio><audio id="freedom" src="freedom.mp3"></audio>

<script>
const canvas=document.getElementById("game"),ctx=canvas.getContext("2d"),W=600,H=900;
const coinImg=new Image();coinImg.src="syria_coin.png";
const flagImg=new Image();flagImg.src="syria_flag.png";
const music=document.getElementById("music"),freedom=document.getElementById("freedom");music.loop=true;music.volume=.45;
const defaults={magnet:0,shield:0,speed:0,double:0,freeze:0,life:0,ghost:0,magnetPlus:0,jump:0,electric:0,goldShield:0,dash:0,coinBurst:0};
const characters=[
{id:"normal",name:"السوري",icon:"🇸🇾",price:0,shirt:"#16803a",pants:"#111",skin:"#d9a078",hat:"#222",bonus:0},
{id:"gold",name:"الذهبي",icon:"👑",price:100,shirt:"#e2ad20",pants:"#292929",skin:"#d9a078",hat:"#ffd43b",bonus:1},
{id:"blue",name:"البطل الأزرق",icon:"🔵",price:150,shirt:"#1676d2",pants:"#102b55",skin:"#d9a078",hat:"#123",bonus:0},
{id:"red",name:"المحارب الأحمر",icon:"🔴",price:200,shirt:"#c52c2c",pants:"#222",skin:"#c58b68",hat:"#771111",bonus:0},
{id:"black",name:"الأسطورة السوداء",icon:"🖤",price:300,shirt:"#222",pants:"#080808",skin:"#b87950",hat:"#050505",bonus:0},
{id:"freeSyrian",name:"السوري الحر",icon:"🇸🇾",price:1000,shirt:"#16803a",pants:"#222",skin:"#d9a078",hat:"#16803a",bonus:0},
{id:"desert",name:"فارس الصحراء",icon:"🏜️",price:650,shirt:"#b88742",pants:"#46321d",skin:"#c58b68",hat:"#79552d",bonus:0},
{id:"night",name:"حارس الليل",icon:"🌙",price:850,shirt:"#393c83",pants:"#15152d",skin:"#b87950",hat:"#20204c",bonus:0},
{id:"star",name:"النجم الذهبي",icon:"🌟",price:1400,shirt:"#ffd43b",pants:"#332600",skin:"#d9a078",hat:"#ffd43b",bonus:2}
];
function readJSON(key,fallback){try{return JSON.parse(localStorage.getItem(key)||"null")||fallback}catch(e){return fallback}}
let unlocked=readJSON("syriaCharacters",["normal"]),selectedCharacter=localStorage.getItem("syriaSelected")||"normal";
if(!unlocked.includes("normal"))unlocked.push("normal");
if(!characters.some(c=>c.id===selectedCharacter)||!unlocked.includes(selectedCharacter))selectedCharacter="normal";
function getCharacter(){return characters.find(c=>c.id===selectedCharacter)||characters[0]}
const shopData=[
["magnet","🧲 مغناطيس",25,"يجذب العملات لمدة 6 ثوانٍ"],["shield","🛡️ درع سوريا",20,"يحميك من اصطدام واحد"],
["speed","⚡ زيادة السرعة",15,"سرعة إضافية لمدة 4 ثوانٍ"],["double","💰 مضاعفة العملات",30,"تضاعف العملات لمدة 8 ثوانٍ"],
["freeze","❄️ تجميد العوائق",30,"يوقف العوائق لمدة 3 ثوانٍ"],["life","❤️ حياة إضافية",45,"تنقذك من اصطدام واحد"],
["pouch","💰 كيس عملات",10,"يضيف 50 عملة فوراً"],["ghost","👻 الاختفاء",35,"يحميك لمدة 5 ثوانٍ"],
["magnetPlus","🧲 مغناطيس قوي",40,"يجذب العملات من كل المسارات"],["jump","🚀 قفزة خارقة",35,"تتجاوز العوائق لمدة 4 ثوانٍ"],
["electric","⚡🛡️ حماية كهربائية",40,"تحميك لمدة 5 ثوانٍ"],["goldShield","🌟 الدرع الذهبي",55,"يتحمل اصطدامين"],
["dash","💨 اندفاع",45,"اندفاع سريع وتجاوز العوائق لمدة ثانيتين"],["coinBurst","🪙 دفعة عملات",50,"تضيف 20 عملة فوراً"]
];
let wallet=Math.max(0,Number(localStorage.getItem("syriaWallet")||0));
let inventory=Object.assign({},defaults,readJSON("syriaItems",{}));
let player={lane:1,x:300},chaser={x:300},chaserHistory=[],obstacles=[],money=[],crates=[];
let score=0,runCoins=0,seconds=0,frame=0,roadMove=0,running=false,last=0,playerName="لاعب",paused=false;
let magnet=0,shield=0,goldShield=0,speedBoost=0,doubleCoins=0,freezeTime=0,ghostTime=0,magnetPlusTime=0,jumpTime=0,electricTime=0,dashTime=0;
let stageIndex=0,bossTime=0,bossActive=false,bossMessage=0,missionData={};
let missionBuffer={coins:0,seconds:0,score:0},missionFlush=0,toastTimer=0;
let totalCrates=0,runCrates=0,runStageChanges=0;
const achievementDefs=[
{id:"first_run",name:"أول خطوة",desc:"أكمل أول جولة",test:s=>s.runs>=1,icon:"🏁"},
{id:"runner_100",name:"عدّاء 100",desc:"احصل على 100 نقطة في جولة",test:s=>s.best>=100,icon:"⭐"},
{id:"runner_500",name:"أسطورة الطريق",desc:"احصل على 500 نقطة في جولة",test:s=>s.best>=500,icon:"🏆"},
{id:"coin_100",name:"جامع الذهب",desc:"اجمع 100 عملة بالمجموع",test:s=>s.coins>=100,icon:"🪙"},
{id:"crate_5",name:"صياد الصناديق",desc:"افتح 5 صناديق",test:s=>s.crates>=5,icon:"🎁"},
{id:"long_run",name:"نَفَس طويل",desc:"أكمل جولة مدتها 120 ثانية",test:s=>s.longest>=120,icon:"⏱️"},
{id:"all_regions",name:"رحّالة سوريا",desc:"زر كل المناطق في جولة واحدة",test:s=>s.regions>=5,icon:"🗺️"}
];
function getAchievementStats(){return readJSON("syriaAchievementStats",{runs:0,best:0,coins:0,crates:0,longest:0,regions:0,unlocked:[]})}
function toast(msg){let el=document.getElementById("toast");el.textContent=msg;el.style.display="block";toastTimer=150}
function unlockAchievements(){let s=getAchievementStats();achievementDefs.forEach(a=>{if(!s.unlocked.includes(a.id)&&a.test(s)){s.unlocked.push(a.id);toast("🎖️ إنجاز جديد: "+a.name)}});localStorage.setItem("syriaAchievementStats",JSON.stringify(s))}
function showAchievements(){let s=getAchievementStats();document.getElementById("achievementItems").innerHTML=achievementDefs.map(a=>{let ok=s.unlocked.includes(a.id);return `<div class="achievement ${ok?"":"locked"}"><b>${a.icon} ${a.name}</b><p>${a.desc}</p><small>${ok?"✓ تم فتح الإنجاز":"🔒 غير مفتوح"}</small></div>`}).join("");show("achievements")}
function togglePause(){if(!running)return;if(!paused){paused=true;music.pause();show("pauseScreen")}else{paused=false;last=0;show(null);music.play().catch(()=>{});requestAnimationFrame(loop)}}
function flushMissionBuffer(){for(let k of Object.keys(missionBuffer)){if(missionBuffer[k]>0){let d=getMissions();d.progress[k]=(d.progress[k]||0)+missionBuffer[k];missionBuffer[k]=0;localStorage.setItem("syriaDailyMissions",JSON.stringify(d))}}}

const stages=[
{name:"🏛️ دمشق",sky:"#687c50",ground:"#65784e",road:"#30363a",side:"#9b8062",kind:"city"},
{name:"🏰 حلب",sky:"#b7a17c",ground:"#8c795d",road:"#34383b",side:"#a48b69",kind:"oldcity"},
{name:"🌆 حمص",sky:"#7894a1",ground:"#58736d",road:"#30383d",side:"#82958b",kind:"green"},
{name:"🏜️ الصحراء",sky:"#d5a75e",ground:"#b78a48",road:"#65513d",side:"#c79a57",kind:"desert"},
{name:"🌙 طريق الليل",sky:"#101b3c",ground:"#182b32",road:"#20252d",side:"#263b42",kind:"night"}
];
function save(){localStorage.setItem("syriaWallet",wallet);localStorage.setItem("syriaItems",JSON.stringify(inventory));localStorage.setItem("syriaCharacters",JSON.stringify(unlocked));localStorage.setItem("syriaSelected",selectedCharacter)}
function show(id){document.querySelectorAll(".screen").forEach(x=>x.classList.add("hidden"));if(id)document.getElementById(id).classList.remove("hidden")}
function togglePowers(){let b=document.getElementById("powerControls");b.classList.toggle("hidden");document.getElementById("powerButton").textContent=b.classList.contains("hidden")?"⚡ القوى ▼":"⚡ القوى ▲"}
function laneX(l){return 140+l*160}
function updateHome(){document.getElementById("homeCoins").textContent=wallet;document.getElementById("homeCharacter").textContent=getCharacter().name}
function buyCharacter(id){let c=characters.find(x=>x.id===id);if(!c)return;if(unlocked.includes(id)){selectCharacter(id);return}if(wallet<c.price){alert("عملاتك غير كافية!");return}wallet-=c.price;unlocked.push(id);selectedCharacter=id;save();renderShop();updateHome()}
function selectCharacter(id){if(!unlocked.includes(id))return;selectedCharacter=id;save();renderShop();updateHome()}
function renderCharacters(){let box=document.getElementById("characterItems");box.innerHTML=characters.map(c=>{let owned=unlocked.includes(c.id),selected=selectedCharacter===c.id,action=owned?(selected?"✓ مختارة":"اختيار"):"شراء 🪙 "+c.price;return `<div class="characterItem"><div class="characterIcon">${c.icon}</div><div class="characterInfo"><b>${c.name}</b><p>${owned?"مملوكة":("شخصية نادرة • "+(c.bonus?"مكافأة عملات إضافية":""))}</p></div><button onclick="${owned?`selectCharacter('${c.id}')`:`buyCharacter('${c.id}')`}">${action}</button></div>`}).join("")}
function drawRoad(){
 let st=stages[stageIndex];ctx.fillStyle=st.ground;ctx.fillRect(0,0,W,H);
 if(st.kind==="city"||st.kind==="oldcity"||st.kind==="green"){
  for(let i=0;i<10;i++){let y=(i*115+roadMove*.65)%H;ctx.fillStyle=st.kind==="oldcity"?"#74634f":st.kind==="green"?"#365b45":"#35483d";ctx.fillRect(0,y,62,85);ctx.fillRect(538,y,62,85);ctx.fillStyle=st.kind==="oldcity"?"#c2a77d":"#a5a18c";ctx.fillRect(8,y+12,45,8);ctx.fillRect(547,y+12,45,8);if(st.kind==="oldcity"){ctx.fillStyle="#57432f";ctx.fillRect(18,y+27,24,35);ctx.fillRect(555,y+27,24,35)}if(st.kind==="green"){ctx.fillStyle="#1e6b39";ctx.beginPath();ctx.arc(30,y+15,22,0,Math.PI*2);ctx.arc(570,y+15,22,0,Math.PI*2);ctx.fill()}}
 }
 if(st.kind==="desert"){for(let i=0;i<8;i++){let y=(i*140+roadMove*.5)%H;ctx.fillStyle="#80613a";ctx.beginPath();ctx.moveTo(0,y+60);ctx.lineTo(45,y-10);ctx.lineTo(90,y+60);ctx.fill();ctx.beginPath();ctx.moveTo(510,y+60);ctx.lineTo(560,y-15);ctx.lineTo(600,y+60);ctx.fill()}}
 if(st.kind==="night"){ctx.fillStyle="#e8e5b8";for(let i=0;i<18;i++){let x=(i*83)%600,y=(i*137+roadMove*.15)%650;ctx.fillRect(x,y,3,3)}}
 ctx.fillStyle=st.road;ctx.fillRect(65,0,470,H);ctx.strokeStyle="#fff";ctx.lineWidth=5;ctx.setLineDash([35,30]);ctx.beginPath();ctx.moveTo(215,0);ctx.lineTo(215,H);ctx.moveTo(365,0);ctx.lineTo(365,H);ctx.stroke();ctx.setLineDash([]);
 if(st.kind==="oldcity"){ctx.fillStyle="#d2bd96";ctx.font="bold 22px Arial";ctx.textAlign="center";ctx.fillText("حلب",300,45)}
}
function drawSmallFlag(x,y){ctx.fillStyle="#16803a";ctx.fillRect(x,y,25,8);ctx.fillStyle="#fff";ctx.fillRect(x,y+8,25,8);ctx.fillStyle="#111";ctx.fillRect(x,y+16,25,8);ctx.fillStyle="#d22";for(let i=0;i<3;i++){ctx.beginPath();ctx.arc(x+6+i*7,y+12,2,0,Math.PI*2);ctx.fill()}}
function drawCrowd(){for(let i=0;i<12;i++){let y=(i*85+roadMove*.7)%900;for(let side of [0,1]){let x=side===0?35:565;ctx.fillStyle="#222";ctx.beginPath();ctx.arc(x,y,13,0,Math.PI*2);ctx.fill();ctx.fillStyle=["#d9a078","#b87950","#e5bd91"][i%3];ctx.beginPath();ctx.arc(x,y-5,8,0,Math.PI*2);ctx.fill();ctx.fillStyle="#16803a";ctx.fillRect(x-12,y+13,24,25);drawSmallFlag(x+12,y+5)}}}
function drawChaser(){let x=chaser.x,y=835;ctx.globalAlpha=.7;ctx.fillStyle="#0007";ctx.beginPath();ctx.ellipse(x,y+25,34,10,0,0,Math.PI*2);ctx.fill();ctx.fillStyle=bossActive?"#7c1825":"#292929";ctx.fillRect(x-18,y-5,36,42);ctx.fillStyle="#d9a078";ctx.beginPath();ctx.arc(x,y-20,17,0,Math.PI*2);ctx.fill();ctx.fillStyle="#222";ctx.fillRect(x-17,y-36,34,8);ctx.fillStyle="#b22";ctx.fillRect(x-18,y-5,36,6);ctx.globalAlpha=1;if(bossActive){ctx.fillStyle="#ffd43b";ctx.font="bold 18px Arial";ctx.textAlign="center";ctx.fillText("مطاردة خاصة!",x,780)}}
function drawPlayer(){let c=getCharacter();ctx.fillStyle="#0006";ctx.beginPath();ctx.ellipse(player.x,770,38,12,0,0,Math.PI*2);ctx.fill();ctx.fillStyle=c.pants;ctx.fillRect(player.x-20,750,16,43);ctx.fillRect(player.x+5,750,16,43);ctx.fillStyle=c.shirt;ctx.fillRect(player.x-25,690,50,70);
 if(c.id==="freeSyrian"){ctx.fillStyle="#16803a";ctx.fillRect(player.x-25,690,50,23);ctx.fillStyle="#fff";ctx.fillRect(player.x-25,713,50,23);ctx.fillStyle="#111";ctx.fillRect(player.x-25,736,50,24);ctx.fillStyle="#d22";for(let i=0;i<3;i++){ctx.beginPath();ctx.arc(player.x-13+i*13,724,3,0,Math.PI*2);ctx.fill()}}
 else if(flagImg.complete&&flagImg.naturalWidth)ctx.drawImage(flagImg,player.x-19,704,38,23);
 ctx.fillStyle=c.skin;ctx.beginPath();ctx.arc(player.x,668,24,0,Math.PI*2);ctx.fill();ctx.fillStyle=c.hat;ctx.fillRect(player.x-22,648,44,10);ctx.fillStyle="#111";ctx.beginPath();ctx.arc(player.x-8,668,2,0,Math.PI*2);ctx.arc(player.x+8,668,2,0,Math.PI*2);ctx.fill();
 if(shield>0||electricTime>0||goldShield>0){ctx.strokeStyle=goldShield>0?"#ffd43b":"#36cfff";ctx.lineWidth=7;ctx.beginPath();ctx.arc(player.x,715,52,0,Math.PI*2);ctx.stroke()}if(jumpTime>0||dashTime>0){ctx.fillStyle="#fff";ctx.font="bold 25px Arial";ctx.fillText(dashTime>0?"💨":"🚀",player.x-12,620)}}
function drawObstacles(){obstacles.forEach(o=>{let x=laneX(o.lane);if(o.type===0){ctx.fillStyle="#ff8c00";ctx.fillRect(x-48,o.y,96,90);ctx.fillStyle="#222";ctx.fillRect(x-48,o.y+12,96,15);ctx.fillRect(x-48,o.y+55,96,15);ctx.strokeStyle="#fff";ctx.lineWidth=5;ctx.strokeRect(x-48,o.y,96,90)}else{ctx.fillStyle="#777";ctx.beginPath();ctx.moveTo(x-48,o.y+85);ctx.lineTo(x-35,o.y+12);ctx.lineTo(x+20,o.y);ctx.lineTo(x+48,o.y+85);ctx.closePath();ctx.fill();ctx.strokeStyle="#fff";ctx.lineWidth=4;ctx.stroke()}})}
function drawMoney(){money.forEach(m=>{let x=laneX(m.lane);if(coinImg.complete&&coinImg.naturalWidth)ctx.drawImage(coinImg,x-22,m.y-22,44,44);else{ctx.fillStyle="#ffd43b";ctx.beginPath();ctx.arc(x,m.y,19,0,Math.PI*2);ctx.fill();ctx.fillStyle="#573b00";ctx.font="bold 18px Arial";ctx.textAlign="center";ctx.fillText("ل",x,m.y+6)}})}
function drawCrates(){crates.forEach(c=>{let x=laneX(c.lane),y=c.y;ctx.save();ctx.translate(x,y);ctx.shadowColor="#ffd43b";ctx.shadowBlur=16;ctx.fillStyle="#b87918";ctx.fillRect(-23,-22,46,44);ctx.shadowBlur=0;ctx.strokeStyle="#ffe08a";ctx.lineWidth=4;ctx.strokeRect(-23,-22,46,44);ctx.fillStyle="#ffe08a";ctx.fillRect(-5,-22,10,44);ctx.fillRect(-23,-5,46,10);ctx.font="23px Arial";ctx.textAlign="center";ctx.fillText("★",0,8);ctx.restore()})}
function openCrate(){runCrates++;totalCrates++;let roll=Math.random();if(roll<.35){let n=10+Math.floor(Math.random()*16);wallet+=n;runCoins+=n;toast("🎁 وجدت "+n+" عملة!")}else if(roll<.55){inventory.shield++;toast("🎁 حصلت على درع!")}else if(roll<.72){inventory.magnet++;toast("🎁 حصلت على مغناطيس!")}else if(roll<.87){inventory.goldShield++;toast("🎁 حصلت على درع ذهبي!")}else{inventory.life++;toast("🎁 حياة إضافية!")}save();updateInventoryUI();let s=getAchievementStats();s.crates=totalCrates;localStorage.setItem("syriaAchievementStats",JSON.stringify(s));unlockAchievements()}
function updateInventoryUI(){for(let k of Object.keys(defaults)){let el=document.getElementById(k+"Count");if(el)el.textContent=inventory[k]||0}}
function activate(type){if(!running)return;if(!inventory[type]){document.getElementById("status").textContent="لا تملك هذه القوة! اشترها من المتجر.";return}inventory[type]--;let times={magnet:360,shield:600,speed:240,double:480,freeze:180,ghost:300,magnetPlus:480,jump:240,electric:300,dash:120};if(type==="magnet")magnet=times[type];if(type==="shield")shield=times[type];if(type==="speed")speedBoost=times[type];if(type==="double")doubleCoins=times[type];if(type==="freeze")freezeTime=times[type];if(type==="ghost")ghostTime=times[type];if(type==="magnetPlus")magnetPlusTime=times[type];if(type==="jump")jumpTime=times[type];if(type==="electric")electricTime=times[type];if(type==="goldShield")goldShield=2;if(type==="dash")dashTime=times[type];if(type==="coinBurst"){runCoins+=20;wallet+=20;save()}save();updateInventoryUI()}
function buy(type,cost){if(wallet<cost){alert("عملاتك غير كافية!");return}wallet-=cost;if(type==="pouch")wallet+=50;else if(type==="coinBurst")wallet+=20;else inventory[type]=(inventory[type]||0)+1;save();renderShop();updateInventoryUI()}
function renderShop(){document.getElementById("shopCoins").textContent=wallet;document.getElementById("shopItems").innerHTML=shopData.map(item=>`<div class="shopItem"><button onclick="buy('${item[0]}',${item[2]})">${item[1]} - ${item[2]} 🪙</button><p>${item[3]}</p></div>`).join("");renderCharacters()}
function todayKey(){let d=new Date();return d.getFullYear()+"-"+(d.getMonth()+1)+"-"+d.getDate()}
function getMissions(){let data=readJSON("syriaDailyMissions",null);if(!data||data.day!==todayKey()){data={day:todayKey(),claimed:[],progress:{coins:0,seconds:0,score:0}};localStorage.setItem("syriaDailyMissions",JSON.stringify(data))}return data}
function missionList(){return [{id:"coins",name:"جامع العملات",desc:"اجمع 30 عملة في جولاتك اليوم",goal:30,reward:40},{id:"seconds",name:"عدّاء مثابر",desc:"العب لمدة 90 ثانية إجمالاً",goal:90,reward:50},{id:"score",name:"صاحب الرقم",desc:"احصل على 150 نقطة إجمالاً",goal:150,reward:60}]}
function renderMissions(){let d=getMissions();document.getElementById("missionItems").innerHTML=missionList().map(m=>{let p=Math.min(m.goal,d.progress[m.id]||0),claimed=d.claimed.includes(m.id),done=p>=m.goal;return `<div class="mission"><b>${m.name}</b><p>${m.desc}</p><p>التقدم: ${p} / ${m.goal}</p><p>المكافأة: 🪙 ${m.reward}</p><button ${(!done||claimed)?"disabled":""} onclick="claimMission('${m.id}')">${claimed?"تم استلامها":done?"استلام المكافأة":"تابع اللعب"}</button></div>`}).join("")}
function updateMissionProgress(key,amount){missionBuffer[key]=(missionBuffer[key]||0)+amount;}
function claimMission(id){let d=getMissions(),m=missionList().find(x=>x.id===id);if(!m||d.claimed.includes(id)||(d.progress[id]||0)<m.goal)return;d.claimed.push(id);wallet+=m.reward;save();localStorage.setItem("syriaDailyMissions",JSON.stringify(d));renderMissions();updateHome()}
function showMissions(){renderMissions();show("missions")}
function startGame(){playerName=document.getElementById("playerName").value.trim()||"لاعب";music.pause();freedom.pause();freedom.currentTime=0;music.currentTime=0;music.play().catch(()=>{});show(null);["hud","flag","helpBtn","powerButton","pauseBtn","crateHint"].forEach(id=>document.getElementById(id).classList.remove("hidden"));document.getElementById("powerControls").classList.add("hidden");document.getElementById("powerButton").textContent="⚡ القوى ▼";
 obstacles=[];money=[];crates=[];score=runCoins=seconds=frame=roadMove=0;missionBuffer={coins:0,seconds:0,score:0};missionFlush=0;runCrates=0;runStageChanges=0;magnet=shield=goldShield=speedBoost=doubleCoins=freezeTime=0;ghostTime=magnetPlusTime=jumpTime=electricTime=dashTime=0;player.lane=1;player.x=300;chaser.x=300;chaserHistory=[];last=0;paused=false;running=true;stageIndex=0;bossActive=false;bossTime=0;bossMessage=0;document.getElementById("status").textContent="";updateInventoryUI();drawRoad();drawCrowd();drawChaser();drawPlayer();requestAnimationFrame(loop)}
function loop(t){if(!running||paused)return;let dt=Math.min((t-last)/16.67||1,2);last=t;frame+=dt;seconds+=dt/60;let newStage=Math.floor(seconds/25)%stages.length;if(newStage!==stageIndex){stageIndex=newStage;runStageChanges++;document.getElementById("stageLabel").textContent=stages[stageIndex].name;document.getElementById("status").textContent="🌍 وصلت إلى "+stages[stageIndex].name}
 let speed=(7+seconds*.16)*(speedBoost>0?1.7:1)*(bossActive?1.25:1);roadMove=(roadMove+speed*dt)%100;
 speedBoost=Math.max(0,speedBoost-dt);shield=Math.max(0,shield-dt);magnet=Math.max(0,magnet-dt);doubleCoins=Math.max(0,doubleCoins-dt);freezeTime=Math.max(0,freezeTime-dt);ghostTime=Math.max(0,ghostTime-dt);magnetPlusTime=Math.max(0,magnetPlusTime-dt);jumpTime=Math.max(0,jumpTime-dt);electricTime=Math.max(0,electricTime-dt);dashTime=Math.max(0,dashTime-dt);
 if(frame>Math.max(32,68-seconds*.5)){obstacles.push({lane:Math.floor(Math.random()*3),y:-110,type:Math.random()<.5?0:1});frame=0}
 if(Math.random()<.035*dt)money.push({lane:Math.floor(Math.random()*3),y:-40});
 if(Math.random()<.0018*dt)crates.push({lane:Math.floor(Math.random()*3),y:-55});
 if(freezeTime<=0){obstacles.forEach(o=>o.y+=speed*dt);crates.forEach(c=>c.y+=speed*dt)}money.forEach(m=>m.y+=speed*dt);
 if(magnet>0||magnetPlusTime>0)money.forEach(m=>{if(magnetPlusTime>0||Math.abs(m.y-720)<230){m.lane=player.lane;m.y+=(720-m.y)*.12*dt}});
 for(let i=obstacles.length-1;i>=0;i--){let o=obstacles[i],x=laneX(o.lane),hit=player.x-25<x+48&&player.x+25>x-48&&690<o.y+90&&760>o.y;if(hit&&jumpTime<=0&&dashTime<=0){if(shield>0||ghostTime>0||electricTime>0){if(shield>0)shield=0;obstacles.splice(i,1)}else if(goldShield>0){goldShield--;obstacles.splice(i,1)}else if(inventory.life>0){inventory.life--;save();obstacles.splice(i,1);document.getElementById("status").textContent="❤️ نجوت بالحياة الإضافية!"}else{endGame();return}}}
 for(let i=money.length-1;i>=0;i--){let m=money[i];if(m.lane===player.lane&&m.y>675&&m.y<785){let earned=(doubleCoins>0?2:1)+getCharacter().bonus;runCoins+=earned;wallet+=earned;updateMissionProgress("coins",earned);money.splice(i,1);save()}}
 for(let i=crates.length-1;i>=0;i--){let c=crates[i];if(c.lane===player.lane&&c.y>675&&c.y<790){openCrate();crates.splice(i,1)}}
 obstacles=obstacles.filter(o=>o.y<H+120);money=money.filter(m=>m.y<H+60);crates=crates.filter(c=>c.y<H+60);player.x+=(laneX(player.lane)-player.x)*Math.min(1,.28*dt);
 chaserHistory.push({time:t,x:player.x});let delayedTime=t-200;while(chaserHistory.length>2&&chaserHistory[1].time<=delayedTime)chaserHistory.shift();if(chaserHistory.length>=2){let a=chaserHistory[0],b=chaserHistory[1],span=b.time-a.time,mix=span>0?Math.max(0,Math.min(1,(delayedTime-a.time)/span)):0;chaser.x=a.x+(b.x-a.x)*mix}
 bossTime+=dt;if(bossTime>2700){bossTime=0;bossActive=true;bossMessage=240;document.getElementById("status").textContent="🚨 مطاردة خاصة! زادت سرعة المطارد والعوائق";}if(bossActive){bossMessage-=dt;if(bossMessage<=0)bossActive=false}
 drawRoad();drawCrowd();drawMoney();drawCrates();drawObstacles();drawChaser();drawPlayer();
 document.getElementById("coins").textContent=wallet;document.getElementById("score").textContent=Math.floor(score);document.getElementById("time").textContent=Math.floor(seconds);
 let a=[];if(magnet>0)a.push("مغناطيس");if(shield>0)a.push("درع");if(speedBoost>0)a.push("سرعة");if(doubleCoins>0)a.push("ضعف العملات");if(freezeTime>0)a.push("تجميد");if(ghostTime>0)a.push("اختفاء");if(magnetPlusTime>0)a.push("مغناطيس قوي");if(jumpTime>0)a.push("قفزة");if(electricTime>0)a.push("حماية كهربائية");if(goldShield>0)a.push("درع ذهبي "+goldShield);if(dashTime>0)a.push("اندفاع");if(inventory.life>0)a.push("حياة إضافية "+inventory.life);document.getElementById("status").textContent=bossActive?"🚨 مطاردة خاصة! "+a.join(" | "):a.join(" | ");
 score+=dt;updateMissionProgress("seconds",dt/60);updateMissionProgress("score",dt);missionFlush+=dt;if(missionFlush>=60){flushMissionBuffer();missionFlush=0}if(toastTimer>0){toastTimer-=dt;if(toastTimer<=0)document.getElementById("toast").style.display="none"}requestAnimationFrame(loop)}
function move(dir){if(running&&!paused)player.lane=Math.max(0,Math.min(2,player.lane+dir))}
let sx=0,sy=0;canvas.addEventListener("touchstart",e=>{if(!running||paused)return;sx=e.changedTouches[0].clientX;sy=e.changedTouches[0].clientY},{passive:true});canvas.addEventListener("touchend",e=>{if(!running||paused)return;let dx=e.changedTouches[0].clientX-sx,dy=e.changedTouches[0].clientY-sy;if(Math.abs(dx)>25&&Math.abs(dx)>Math.abs(dy))move(dx<0?-1:1)},{passive:true});
document.addEventListener("keydown",e=>{if(e.key==="ArrowLeft"||e.key==="a")move(-1);if(e.key==="ArrowRight"||e.key==="d")move(1)});
function endGame(){if(!running)return;running=false;paused=false;flushMissionBuffer();music.pause();["hud","flag","helpBtn","powerButton","pauseBtn","crateHint"].forEach(id=>document.getElementById(id).classList.add("hidden"));let stats=getAchievementStats();stats.runs++;stats.best=Math.max(stats.best,Math.floor(score));stats.coins+=runCoins;stats.crates=totalCrates;stats.longest=Math.max(stats.longest,seconds);stats.regions=Math.max(stats.regions,Math.min(stages.length,runStageChanges+1));localStorage.setItem("syriaAchievementStats",JSON.stringify(stats));unlockAchievements();document.getElementById("powerControls").classList.add("hidden");document.getElementById("finalScore").textContent=Math.floor(score);document.getElementById("finalCoins").textContent=runCoins;let records=readJSON("syriaRecords",[]);records.push({name:playerName,score:Math.floor(score)});records.sort((a,b)=>b.score-a.score);localStorage.setItem("syriaRecords",JSON.stringify(records.slice(0,10)));show("over");freedom.currentTime=0;freedom.play().catch(()=>{})}
function showShop(){renderShop();show("shop")}
function safeText(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function showRanking(){let r=readJSON("syriaRecords",[]);document.getElementById("rankList").innerHTML=r.length?r.map((x,i)=>`<p>${i+1}. ${safeText(x.name)} - ${x.score}</p>`).join(""):"لا توجد نتائج بعد";show("ranking")}
function showHelp(){if(!running)return;paused=true;music.pause();document.getElementById("powerControls").classList.add("hidden");show("helpScreen")}
function backGame(){show(null);paused=false;last=0;if(running){music.play().catch(()=>{});requestAnimationFrame(loop)}}
function backHome(){running=false;paused=false;music.pause();freedom.pause();freedom.currentTime=0;["hud","flag","helpBtn","powerButton","pauseBtn","crateHint"].forEach(id=>document.getElementById(id).classList.add("hidden"));document.getElementById("powerControls").classList.add("hidden");show("start");updateHome()}
document.addEventListener("visibilitychange",()=>{if(document.hidden){music.pause();if(running&&!paused){paused=true;show("pauseScreen")}}else if(running&&!paused)music.play().catch(()=>{})});
renderShop();updateHome();drawRoad();
 
/* ===== SYRIA RUN 19.0 UPGRADE ===== */

document.title = "SYRIA RUN 19.0";

document.querySelector("#start h1").textContent =
"🇸🇾 SYRIA RUN 19.0";

// المكافأة اليومية
const dailyButton = document.createElement("button");
dailyButton.textContent = "🎁 المكافأة اليومية";
document.getElementById("start").insertBefore(
  dailyButton,
  document.getElementById("start").querySelector("button")
);

dailyButton.onclick = function(){
  const today = todayKey();
  const claimed = localStorage.getItem("syriaDailyReward");

  if(claimed === today){
    toast("🎁 استلمت مكافأتك اليومية بالفعل!");
    return;
  }

  const reward = 50 + Math.floor(Math.random()*51);
  wallet += reward;

  localStorage.setItem("syriaDailyReward",today);
  save();
  updateHome();

  toast("🎉 حصلت على "+reward+" عملة مجانية!");
};

// القفز والانزلاق
let slideTime19 = 0;

const oldDrawPlayer19 = drawPlayer;

drawPlayer = function(){
  oldDrawPlayer19();

  if(slideTime19 > 0){
    slideTime19--;

    ctx.save();
    ctx.globalAlpha = 0.9;
    ctx.fillStyle = "#ffd43b";
    ctx.font = "bold 25px Arial";
    ctx.textAlign = "center";
    ctx.fillText("⬇️ انزلاق!",player.x,625);
    ctx.restore();
  }
};

// القفز بالسحب للأعلى
function jump19(){
  if(!running || paused) return;
  jumpTime = Math.max(jumpTime,85);
  slideTime19 = 0;
  toast("🚀 قفزة!");
}

// الانزلاق بالسحب للأسفل
function slide19(){
  if(!running || paused) return;
  slideTime19 = 35;
  ghostTime = Math.max(ghostTime,35);
  jumpTime = 0;
  toast("⬇️ انزلاق!");
}

// التحكم باللمس
canvas.addEventListener("touchend",function(e){
  if(!running || paused) return;

  const dx = e.changedTouches[0].clientX-sx;
  const dy = e.changedTouches[0].clientY-sy;

  if(Math.abs(dy)>35 && Math.abs(dy)>Math.abs(dx)){
    if(dy < 0) jump19();
    else slide19();
  }
},{passive:true});

// التحكم بلوحة المفاتيح
document.addEventListener("keydown",function(e){
  if(e.key==="ArrowUp" || e.key==="w"){
    jump19();
  }

  if(e.key==="ArrowDown" || e.key==="s"){
    slide19();
  }
});

// تحديث تعليمات المساعدة
const help = document.getElementById("helpScreen");
const helpParagraphs = help.querySelectorAll("p");

helpParagraphs[0].textContent =
"اسحب يميناً أو يساراً لتغيير المسار.";

const newHelp = document.createElement("p");
newHelp.textContent =
"اسحب للأعلى للقفز وللأسفل للانزلاق.";

help.insertBefore(newHelp,help.querySelector("button"));

// تصفير الانزلاق عند بدء جولة جديدة
const oldStartGame19 = startGame;

startGame = function(){
  slideTime19 = 0;
  oldStartGame19();
};

console.log
/* ===== SYRIA RUN 20.0 - REALISTIC PLAYER ===== */

document.title = "SYRIA RUN 20.0";

const realisticPlayer = new Image();
realisticPlayer.src = "syria_player.png";

function drawPlayer() {
    let jumpOffset = jumpTime > 0 ? 55 : 0;
    let slideOffset = slideTime19 > 0 ? 35 : 0;

    ctx.save();

    // ظل اللاعب
    ctx.fillStyle = "#0007";
    ctx.beginPath();
    ctx.ellipse(
        player.x,
        790,
        36,
        11,
        0, 0, Math.PI * 2
    );
    ctx.fill();

    // اللاعب الواقعي
    if (realisticPlayer.complete &&
        realisticPlayer.naturalWidth > 0) {

        let width = slideOffset > 0 ? 145 : 116;
        let height = slideOffset > 0 ? 160 : 243;

        ctx.drawImage(
            realisticPlayer,
            player.x - width / 2,
            550 - jumpOffset + slideOffset,
            width,
            height
        );
    } else {
        ctx.fillStyle = "#ffd43b";
        ctx.font = "20px Arial";
        ctx.textAlign = "center";
        ctx.fillText("تحميل اللاعب...", player.x, 680);
    }

    // الدرع
    if (shield > 0 || electricTime > 0 || goldShield > 0) {
        ctx.strokeStyle =
            goldShield > 0 ? "#ffd43b" : "#36cfff";

        ctx.lineWidth = 7;
        ctx.beginPath();
        ctx.arc(
            player.x,
            715 - jumpOffset,
            65,
            0,
            Math.PI * 2
        );
        ctx.stroke();
    }

    // تأثير القفز
    if (jumpTime > 0) {
        ctx.font = "27px Arial";
        ctx.textAlign = "center";
        ctx.fillText("🚀", player.x, 520 - jumpOffset);
    }

    // تأثير الانزلاق
    if (slideTime19 > 0) {
        ctx.font = "22px Arial";
        ctx.textAlign = "center";
        ctx.fillText("💨", player.x, 690);
    }

    ctx.restore();
}

document.title = "SYRIA RUN 20.0";

console.log("SYRIA RUN 20.0 READY");


</script>
</body>
</html>
