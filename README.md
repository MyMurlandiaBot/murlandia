
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Мурляндия</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#fff3e9;color:#49382f;font-family:Arial,sans-serif}
main{max-width:520px;margin:auto;padding:16px}
.card{background:white;border-radius:22px;padding:18px;margin-bottom:14px}
header{display:flex;justify-content:space-between;font-size:21px;font-weight:bold;padding:12px}
.pet{text-align:center;padding:10px}
.pet img{width:100%;max-width:230px;height:220px;object-fit:contain;border-radius:18px}
.name{text-align:center;font-size:25px;font-weight:bold}
.stage{text-align:center;color:#997f70;margin:8px}
.photo-list{display:flex;gap:9px;overflow-x:auto;padding:12px 0}
.photo-list button{padding:3px;background:#fff5ed;border:2px solid transparent;flex:0 0 65px}
.photo-list button.selected{border-color:#ff9b60}
.photo-list img{width:55px;height:55px;object-fit:contain}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.stat{background:#fff5ed;padding:10px;border-radius:12px}
.bar{height:8px;background:#eaded4;border-radius:9px;margin-top:7px}
.fill{height:8px;background:#ff9b60;border-radius:9px}
.buttons{display:grid;grid-template-columns:1fr 1fr;gap:9px}
button{border:0;border-radius:14px;padding:13px;background:#ffe5d1;color:#49382f;font-weight:bold;font-size:15px}
.item{display:flex;justify-content:space-between;align-items:center;padding:12px 0;border-bottom:1px solid #eee}
.buy{background:#ff9b60;color:white;padding:9px}
small{color:#947f70}
</style>
</head>
<body>
<main>
<header><span>🐾 Мурляндия</span><span>🪙 <b id="coins">50</b></span></header>
<section class="card">
<h1 style="text-align:center">Твой питомец</h1>
<div class="pet"><img id="petPhoto" alt="Твой котик"></div>
<div class="name">Пушок</div>
<div class="stage" id="stage">Яйцо · Уровень 1</div>
<p style="text-align:center">Выбери внешность питомца:</p>
<div class="photo-list" id="photoList"></div>
<div class="stats" id="stats"></div>
</section>
<section class="card">
<h2>Уход за котиком</h2>
<div class="buttons">
<button onclick="act('food')">🐟 Покормить</button>
<button onclick="act('play')">🧶 Поиграть</button>
<button onclick="act('wash')">🫧 Помыть</button>
<button onclick="act('love')">💗 Погладить</button>
<button onclick="act('sleep')">🌙 Сон</button>
<button onclick="act('train')">🎓 Учить</button>
</div>
<p id="msg">Заботься о питомце!</p>
</section>
<section class="card">
<h2>🛍 Магазин</h2>
<div id="shop"></div>
</section>
<section class="card">
<h2>🎀 Гардероб</h2>
<div id="wardrobe">Пока пусто. Купи аксессуары!</div>
</section>
</main>
<script>
const photos=[
'https://raw.githubusercontent.com/MyMurlandiaBot/murlandia/main/0AA39724-5AE7-48E3-980A-DE81E767BCD7.png',
'https://raw.githubusercontent.com/MyMurlandiaBot/murlandia/main/108D3C11-4D2D-49D0-A292-02CD7F269B92.png',
'https://raw.githubusercontent.com/MyMurlandiaBot/murlandia/main/5A0E2AC1-E477-42B6-8063-BE93A1B58C38.png',
'https://raw.githubusercontent.com/MyMurlandiaBot/murlandia/main/BFF51FE6-297F-4A73-B72E-FC85F6A2F208.png',
'https://raw.githubusercontent.com/MyMurlandiaBot/murlandia/main/EE8ADA7D-BB7B-407A-99E2-D1B04BC21E9D.png',
'https://raw.githubusercontent.com/MyMurlandiaBot/murlandia/main/F88050C8-FCC1-4C05-AA11-5EAA97EF5B74.png'
];
let s=JSON.parse(localStorage.getItem('murSave')||'null')||{
coins:50,xp:0,stage:0,photo:0,
stats:{Сытость:75,Радость:70,Чистота:80,Энергия:75,Любовь:10},
items:[],wear:''
};
if(s.photo===undefined)s.photo=0;
let goods=[
['Бантик','🎀',20],['Корона','👑',45],
['Очки','🕶️',30],['Шарфик','🧣',35],
['Цветочек','🌼',25],['Крылышки','🪽',60]
];
function save(){
localStorage.setItem('murSave',JSON.stringify(s));
render();
}
function xp(n){
s.xp+=n;
if(s.stage===0&&s.xp>=30)s.stage=1;
if(s.stage===1&&s.xp>=100)s.stage=2;
if(s.stage===2&&s.xp>=220)s.stage=3;
}
function choosePhoto(i){s.photo=i;save()}
function act(a){
let t=s.stats,m='';
if(a==='food'){t.Сытость=Math.min(100,t.Сытость+22);t.Чистота=Math.max(0,t.Чистота-3);m='Котик покушал!';xp(5)}
if(a==='play'){t.Радость=Math.min(100,t.Радость+20);t.Энергия=Math.max(0,t.Энергия-12);m='Вы весело поиграли!';xp(7)}
if(a==='wash'){t.Чистота=Math.min(100,t.Чистота+28);m='Теперь котик чистый!';xp(4)}
if(a==='love'){t.Любовь=Math.min(100,t.Любовь+10);t.Радость=Math.min(100,t.Радость+7);m='Котик мурлычет!';xp(3)}
if(a==='sleep'){t.Энергия=Math.min(100,t.Энергия+28);m='Котик отдохнул.';xp(3)}
if(a==='train'){
if(t.Энергия<15)m='Котик устал. Пусть поспит!';
else{t.Энергия-=15;m='Выучили новый трюк!';xp(10)}
}
document.getElementById('msg').textContent=m;
save();
}
function buy(i){
let g=goods[i];
if(s.items.includes(g[0]))return;
if(s.coins<g[2]){alert('Не хватает монет!');return}
s.coins-=g[2];s.items.push(g[0]);save();
}
function wear(n){s.wear=s.wear===n?'':n;save()}
function render(){
document.getElementById('coins').textContent=s.coins;
document.getElementById('petPhoto').src=photos[s.photo];
document.getElementById('stage').textContent=
['Яйцо','Котёнок','Подросток','Взрослый кот'][s.stage]+
' · Уровень '+(s.stage+1)+' · Опыт '+s.xp;
document.getElementById('photoList').innerHTML=photos.map((p,i)=>
`<button class="${s.photo===i?'selected':''}" onclick="choosePhoto(${i})"><img src="${p}" alt="Кот ${i+1}"></button>`).join('');
document.getElementById('stats').innerHTML=
Object.entries(s.stats).map(([k,v])=>
`<div class="stat">${k}: ${v}%<div class="bar"><div class="fill" style="width:${v}%"></div></div></div>`).join('');
document.getElementById('shop').innerHTML=goods.map((g,i)=>
`<div class="item"><span>${g[1]} ${g[0]}<br><small>${g[2]} монет</small></span><button class="buy" onclick="buy(${i})" ${s.items.includes(g[0])?'disabled':''}>${s.items.includes(g[0])?'Куплено':'Купить'}</button></div>`).join('');
document.getElementById('wardrobe').innerHTML=s.items.length?
s.items.map(n=>`<div class="item">${n}<button onclick="wear('${n}')">${s.wear===n?'Снять':'Надеть'}</button></div>`).join(''):
'Пока пусто. Купи аксессуары!';
}
render();
</script>
</body>
</html>
