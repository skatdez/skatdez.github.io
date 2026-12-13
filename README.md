<!DOCTYPE html> <!DOCTYPE html>
<html lang="ru" data-theme="sky">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Путь</title>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root,[data-theme="sky"]{--bg:#eaf4fb;--bg-2:#d6e9f7;--card:#fff;--bd:#c5ddec;--ink:#1a2e3f;--soft:#4d6a7f;--gold:#e0a84a;--gold-s:#f2e3c6;--blue:#2b7fc4;--blue-s:#d0e7f9;--green:#3d8066;--acc:#2b7fc4;--acc-ink:#fff;--shadow:0 8px 32px rgba(0,0,0,.08);--hdr:rgba(234,244,251,.72);--glass:rgba(255,255,255,.55);--gbd:rgba(255,255,255,.6);--bl1:rgba(43,127,196,.18);--bl2:rgba(224,168,74,.15)}
[data-theme="cream"]{--bg:#f6f2ea;--bg-2:#efe9dd;--card:#fff;--bd:#efe9dd;--ink:#2a2620;--soft:#5b544a;--gold:#b8862b;--gold-s:#e7d3a4;--blue:#2f4a6b;--blue-s:#d9e2ec;--green:#3e6b4f;--acc:#2f4a6b;--hdr:rgba(246,242,234,.72);--glass:rgba(255,255,255,.5);--gbd:rgba(255,255,255,.5);--bl1:rgba(184,134,43,.15);--bl2:rgba(47,74,107,.12)}
[data-theme="sepia"]{--bg:#f0e6d2;--bg-2:#e5d9c0;--card:#faf3e3;--bd:#d9caa8;--ink:#3a2e1e;--soft:#6b5a44;--gold:#a8722a;--gold-s:#e2c58f;--blue:#5a4a2e;--blue-s:#e0d1af;--green:#4a6a4a;--acc:#6b4a2a;--hdr:rgba(240,230,210,.75);--glass:rgba(250,243,227,.55);--gbd:rgba(217,202,168,.6);--bl1:rgba(168,114,42,.15);--bl2:rgba(90,74,46,.12)}
[data-theme="forest"]{--bg:#0f1a16;--bg-2:#16241e;--card:#172620;--bd:#24382e;--ink:#dbe5dd;--soft:#93a89a;--gold:#c9a44a;--gold-s:#3a3018;--blue:#7cb3a0;--blue-s:#1e3a32;--green:#8cc49a;--acc:#3d7a5f;--hdr:rgba(15,26,22,.7);--glass:rgba(30,45,38,.5);--gbd:rgba(140,196,154,.12);--bl1:rgba(124,179,160,.12);--bl2:rgba(201,164,74,.08)}
[data-theme="night"]{--bg:#0b1020;--bg-2:#131a30;--card:#131a30;--bd:#1f2a44;--ink:#dde3f2;--soft:#9099b5;--gold:#e0b877;--gold-s:#3a2f1c;--blue:#8ab0e6;--blue-s:#1c2a48;--green:#86b898;--acc:#3d5a96;--hdr:rgba(11,16,32,.7);--glass:rgba(19,26,48,.55);--gbd:rgba(138,176,230,.1);--bl1:rgba(138,176,230,.12);--bl2:rgba(224,184,119,.07)}
[data-theme="dark"]{--bg:#14161a;--bg-2:#1d2025;--card:#1e2127;--bd:#2a2e35;--ink:#e8e6e1;--soft:#a5a29b;--gold:#d4a544;--gold-s:#3a2f1a;--blue:#7aa6d6;--blue-s:#1e2a3a;--green:#6ea77c;--acc:#4a6fa5;--hdr:rgba(20,22,26,.75);--glass:rgba(30,33,39,.55);--gbd:rgba(255,255,255,.06);--bl1:rgba(122,166,214,.1);--bl2:rgba(212,165,68,.06)}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--ink);font-family:'Inter',sans-serif;line-height:1.65;min-height:100vh;transition:background .3s,color .3s}
body::before{content:'';position:fixed;inset:0;z-index:-1;pointer-events:none;background:radial-gradient(circle at 15% 20%,var(--bl1),transparent 45%),radial-gradient(circle at 85% 75%,var(--bl2),transparent 45%)}
h1,h2,h3{font-family:'Cormorant Garamond',serif;line-height:1.2;margin:0 0 .5em}
h1{font-size:clamp(2rem,4vw,3rem)}h2{font-size:1.6rem}h3{font-size:1.2rem}
p{margin-bottom:.8em}
a{color:var(--blue);text-decoration:none}
.hdr{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:10px 16px;background:var(--hdr);backdrop-filter:blur(24px);position:sticky;top:0;z-index:100;border-bottom:1px solid var(--gbd);flex-wrap:wrap}
.brand{display:flex;align-items:center;gap:8px;font-family:'Cormorant Garamond',serif;font-weight:700;font-size:1.3rem}
.cross-btn{width:38px;height:38px;border-radius:50%;background:var(--acc);color:var(--gold-s);border:none;cursor:pointer;font-size:1.2rem;display:grid;place-items:center}
.cross-btn:hover{transform:scale(1.08)}
.nav{display:flex;flex-wrap:wrap;gap:1px;flex:1;justify-content:center}
.nav a{padding:5px 9px;border-radius:999px;color:var(--soft);font-size:.78rem;font-weight:500;white-space:nowrap}
.nav a:hover{background:var(--bg-2);color:var(--ink)}
.nav a.active{background:var(--acc);color:var(--acc-ink)}
.tools{display:flex;gap:5px;align-items:center}
.lang{width:40px;padding:5px;border-radius:999px;border:1.5px solid var(--bd);background:var(--glass);color:var(--ink);font:inherit;font-size:.7rem;font-weight:700;cursor:pointer}
.themes{display:flex;gap:3px}
.themes button{width:16px;height:16px;border-radius:50%;border:2px solid transparent;cursor:pointer;padding:0}
.themes button[data-th="sky"]{background:linear-gradient(135deg,#eaf4fb,#2b7fc4)}
.themes button[data-th="cream"]{background:linear-gradient(135deg,#f6f2ea,#b8862b)}
.themes button[data-th="sepia"]{background:linear-gradient(135deg,#f0e6d2,#a8722a)}
.themes button[data-th="forest"]{background:linear-gradient(135deg,#0f1a16,#8cc49a)}
.themes button[data-th="night"]{background:linear-gradient(135deg,#0b1020,#8ab0e6)}
.themes button[data-th="dark"]{background:linear-gradient(135deg,#14161a,#e8e6e1)}
.themes button.on{border-color:var(--gold);transform:scale(1.15)}
.main{max-width:980px;margin:0 auto;padding:24px 16px 60px}
.hero{text-align:center;padding:30px 0 20px}
.hero p{max-width:600px;margin:0 auto;color:var(--soft)}
.sec-title{font-family:'Cormorant Garamond',serif;font-size:.95rem;letter-spacing:.14em;text-transform:uppercase;color:var(--gold);margin:30px 0 12px;font-weight:600}
.grid{display:grid;gap:14px;grid-template-columns:repeat(auto-fit,minmax(220px,1fr))}
.card,.scene,.qa-item,.route,.bible-box,.deed,.prayer,.step,.principle,.d-sin,.tip,.policy,.notfound,.entry{background:var(--glass);backdrop-filter:blur(20px);border:1px solid var(--gbd);border-radius:18px;box-shadow:var(--shadow);padding:18px;position:relative;overflow:hidden;transition:transform .2s}
.card.click{cursor:pointer}
.card.click:hover{transform:translateY(-3px)}
.card .ic{font-size:1.5rem;display:block;margin-bottom:6px}
.card p{color:var(--soft);font-size:.9rem;margin:0}
.btn{display:inline-flex;align-items:center;gap:6px;padding:9px 16px;border-radius:999px;background:var(--acc);color:var(--acc-ink);border:none;font:inherit;font-size:.88rem;font-weight:500;cursor:pointer;text-decoration:none}
.btn:hover{filter:brightness(1.1)}
.btn.ghost{background:var(--bg-2);color:var(--ink)}
.btn.small{padding:5px 12px;font-size:.8rem}
.crumbs{font-size:.8rem;color:var(--soft);margin-bottom:14px;padding-bottom:8px;border-bottom:1px solid var(--bd)}
.crumbs a{color:var(--soft)}
.crumbs .sep{margin:0 5px;color:var(--gold-s)}
.crumbs .cur{color:var(--ink);font-weight:500}
.q{width:100%;text-align:left;padding:14px 18px;background:transparent;border:none;font:inherit;font-weight:500;font-size:.94rem;cursor:pointer;display:flex;justify-content:space-between;color:var(--ink);gap:10px;align-items:center}
.q::after{content:'+';font-size:1.2rem;color:var(--gold)}
.qa-item.open .q::after{transform:rotate(45deg)}
.a{max-height:0;overflow:hidden;transition:max-height .3s,padding .3s;padding:0 18px;color:var(--soft);font-size:.9rem}
.qa-item.open .a{max-height:600px;padding:0 18px 14px}
.scene{padding:24px;margin-bottom:14px}
.scene-txt{font-family:'Cormorant Garamond',serif;font-size:1.2rem;margin-bottom:16px}
.choice{display:block;width:100%;text-align:left;padding:12px 16px;margin-bottom:8px;border-radius:12px;border:1.5px solid var(--bd);background:var(--card);font:inherit;font-size:.94rem;cursor:pointer;color:var(--ink);transition:all .15s}
.choice:hover{border-color:var(--gold);background:var(--bg-2)}
.outcome{padding:14px;background:var(--bg-2);border-left:3px solid var(--gold);border-radius:8px;font-style:italic;color:var(--soft);margin-bottom:12px}
.bible-box{padding:18px;margin-bottom:12px}
.sel-row{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px;align-items:center}
.sel-row select{padding:8px 10px;border-radius:10px;border:1.5px solid var(--bd);background:var(--card);color:var(--ink);font:inherit;font-size:.9rem;min-width:140px}
.b-text{font-family:'Cormorant Garamond',serif;font-size:1.05rem;line-height:1.7}
.b-text .v{font-size:.65rem;color:var(--gold);font-weight:600;margin-right:3px;vertical-align:super}
.loading{text-align:center;color:var(--soft);padding:16px;font-style:italic}
.filters{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:14px}
.chip{padding:5px 12px;border-radius:999px;border:1.5px solid var(--bd);background:var(--glass);font:inherit;font-size:.8rem;cursor:pointer;color:var(--soft)}
.chip.on{background:var(--acc);color:var(--acc-ink);border-color:var(--acc)}
#map{height:380px;border-radius:18px;margin-bottom:16px;border:1px solid var(--gbd);z-index:1;background:var(--card)}
.deed{display:flex;gap:10px;padding:14px;margin-bottom:8px;cursor:pointer;align-items:flex-start}
.deed.done{background:var(--bg-2);border-color:var(--green)}
.deed input{margin-top:3px;width:18px;height:18px;accent-color:var(--green);cursor:pointer}
.deed-txt strong{display:block;margin-bottom:2px;font-size:.94rem}
.deed-txt span{color:var(--soft);font-size:.85rem}
.bar{height:6px;background:var(--bg-2);border-radius:999px;overflow:hidden;margin:10px 0}
.bar>div{height:100%;background:var(--green);transition:width .4s}
textarea{width:100%;min-height:110px;padding:12px;border-radius:12px;border:1.5px solid var(--bd);background:var(--glass);color:var(--ink);font:inherit;font-size:.92rem}
textarea:focus{outline:none;border-color:var(--gold)}
.entry{padding:12px;margin-top:10px;border-left:3px solid var(--gold-s);font-size:.9rem}
.entry .meta{color:var(--soft);font-size:.75rem;margin-bottom:3px}
.prayer{padding:18px;margin-bottom:12px}
.prayer h3{margin:0 0 8px}
.prayer .txt{font-family:'Cormorant Garamond',serif;font-size:1.05rem;line-height:1.75;white-space:pre-line}
.prayer .note{font-size:.8rem;color:var(--soft);margin-top:8px;font-style:italic}
.step{display:flex;gap:12px;margin-bottom:8px;align-items:flex-start;padding:14px}
.step .n{flex-shrink:0;width:28px;height:28px;border-radius:50%;background:var(--gold-s);color:var(--gold);display:grid;place-items:center;font-weight:700;font-family:'Cormorant Garamond',serif;font-size:1rem}
.step h4{margin:0 0 3px;font-size:1rem}
.step p{margin:0;color:var(--soft);font-size:.88rem}
.principle{padding:14px;margin-bottom:8px}
.principle h4{margin:0 0 4px;font-size:.98rem}
.principle p{margin:0;color:var(--soft);font-size:.88rem}
.d-sin{display:flex;gap:12px;padding:14px;margin-bottom:8px;align-items:flex-start}
.d-sin .ic{font-size:1.4rem;flex-shrink:0;width:40px;height:40px;border-radius:50%;display:grid;place-items:center;background:var(--bg-2)}
.d-sin h4{margin:0 0 3px;font-size:1rem}
.d-sin p{margin:0;color:var(--soft);font-size:.86rem}
.tip{display:flex;gap:12px;padding:14px;margin-bottom:8px;align-items:flex-start}
.tip .em{font-size:1.3rem;flex-shrink:0;width:40px;height:40px;border-radius:50%;display:grid;place-items:center;background:var(--bg-2)}
.tip h4{margin:0 0 3px;font-size:1rem}
.tip p{margin:0;color:var(--soft);font-size:.88rem}
.saint-img{width:100%;height:180px;object-fit:cover;border-radius:12px;margin-bottom:8px}
.rank{display:inline-block;padding:2px 8px;border-radius:999px;font-size:.65rem;font-weight:600;text-transform:uppercase;background:var(--blue-s);color:var(--blue)}
.years{font-size:.78rem;color:var(--soft)}
.smeta{font-size:.82rem;color:var(--soft);display:flex;flex-direction:column;gap:4px;margin-top:6px}
.smeta b{color:var(--ink)}
.callout{padding:14px;border-radius:12px;border-left:4px solid var(--gold);background:var(--glass);margin:14px 0;border:1px solid var(--gbd);border-left-width:4px}
.callout.warn{border-left-color:#c0392b}
.footer{text-align:center;padding:20px;color:var(--soft);font-size:.82rem;border-top:1px solid var(--bd);margin-top:30px}
.footer a{margin:0 5px;color:var(--blue)}
.support{background:linear-gradient(135deg,#ff6b6b,#ee5a5a)!important;color:#fff!important;font-weight:600}
.err{max-width:900px;margin:20px auto;padding:16px;background:#fee;border:2px solid #c33;border-radius:8px;color:#900;font-family:monospace;font-size:13px;white-space:pre-wrap;word-break:break-word}
@media(max-width:640px){.nav a{padding:4px 7px;font-size:.72rem}.brand{font-size:1.1rem}.cross-btn{width:32px;height:32px}#map{height:280px}.themes button{width:14px;height:14px}}
</style>
</head>
<body>
<header class="hdr">
  <div class="brand">
    <button class="cross-btn" id="cross-btn" type="button"><span id="cross-sym">☦</span></button>
    <a href="#home" style="color:var(--ink)">Путь</a>
  </div>
  <nav class="nav" id="nav"></nav>
  <div class="tools">
    <button class="lang" id="lang-btn" type="button">EN</button>
    <div class="themes" id="themes">
      <button type="button" data-th="sky"></button>
      <button type="button" data-th="cream"></button>
      <button type="button" data-th="sepia"></button>
      <button type="button" data-th="forest"></button>
      <button type="button" data-th="night"></button>
      <button type="button" data-th="dark"></button>
    </div>
  </div>
</header>
<main class="main" id="app"><p style="text-align:center;color:var(--soft);padding:30px">Загрузка…</p></main>
<footer class="footer" id="footer"></footer>

<script>
/* Диагностика — до всего остального */
window.onerror = function(m, s, l, c, e){
  var el = document.getElementById('app');
  if(el) el.innerHTML = '<div class="err"><b>Ошибка JavaScript:</b>\n\n' + (e && e.stack ? e.stack : m) + '\n\nОткройте F12 → Console для деталей.</div>';
  return false;
};
</script>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
(function(){
"use strict";

/* ===== ДАННЫЕ ===== */
var CROSSES = [{s:'☦',l:'Православный'},{s:'✝',l:'Латинский'},{s:'✚',l:'Греческий'},{s:'☧',l:'Хи-Ро'},{s:'✞',l:'Протестантский'}];

var TXT = {
ru:{
  nav:{home:'Главная',story:'Истории',bible:'Библия',prayers:'Молитвы',tips:'Советы',sins:'Грехи',saints:'Святые',qa:'Вопросы',map:'Карта',deeds:'Дела',diary:'Дневник'},
  footer:['«Путь» — открытый проект.','Политика','404','Сделано с уважением к свободе.'],
  support:'Поддержите автора ❤',
  bcHome:'Главная',
  home:{k:'пространство для ищущих',t:'Здесь можно просто быть.',s:'Не нужно ничего доказывать. Выбери, с чего начать.',cards:{
    story:['🎮','Истории','Пройди притчу'],
    bible:['📖','Библия','Читать отрывок'],
    prayers:['🙏','Молитвы','Основные молитвы'],
    tips:['💡','Советы','Что делать сейчас'],
    sins:['🕊','Грехи','7 смертных грехов'],
    saints:['🕯','Святые','Жития и фото'],
    qa:['❓','Вопросы','Частые вопросы'],
    map:['🏘','Карта','150+ мест мира'],
    deeds:['🤲','Дела','7 дел в неделю'],
    diary:['📔','Дневник','Личные заметки']
  }},
  story:{next:'Дальше →',again:'Заново',fin:'Завершено',score:'очков',of:'из',crumb1:'Истории',crumb2:'Добрый самарянин'},
  bible:{title:'Библия',sub:'Синодальный перевод.',ot:'Ветхий Завет',nt:'Новый Завет',ch:'Глава',loading:'Загрузка…',refresh:'Обновить',prev:'← Назад',next:'Вперёд →',fail:'Не удалось загрузить.',pick:'Выберите книгу.'},
  prayers:{title:'Молитвы',sub:'Основные молитвы.',note:'Источники: azbyka.ru, patriarchia.ru.'},
  tips:{title:'Что делать прямо сейчас',sub:'Маленькие шаги на сегодня.'},
  sins:{title:'Борьба с грехом',sub:'Про свободу.',disc:'Не церковное учение, общие принципы.',deadly:'7 смертных грехов',deadlyIntro:'Семь страстей и противоположные добродетели.',principles:'Принципы',lust:'Про похоть',lustIntro:'Конкретные шаги.',others:'Другие грехи',today:'Сегодня',help:'Когда нужен специалист',helpTitle:'Важно',readings:'Что почитать',note:'Не заменяет исповедь и помощь специалиста.'},
  saints:{title:'Святые',sub:'Люди, прошедшие путь веры.',all:'Все',svyatitel:'Святители',prepodobny:'Преподобные',blazhennaya:'Блаженные',muchenik:'Мученики',apostol:'Апостолы',relics:'Мощи',mem:'Память',helpW:'Молятся',showMap:'На карте →'},
  qa:{title:'Вопросы',sub:'Честные ответы.'},
  map:{title:'Карта',sub:'Монастыри и храмы мира.',all:'Все',trad:'Россия',athos:'Афон',world:'Мир',route:'Как добраться →'},
  deeds:{title:'7 добрых дел',sub:'Каждую неделю новые.',week:'Неделя',of:'из',done:'Все выполнены 🙏'},
  diary:{title:'Дневник',sub:'Заметки в браузере.',ph:'Что откликнулось?',save:'Сохранить',notes:'Заметки',empty:'Пусто.'},
  nf:{title:'Страница не найдена',sub:'Ссылка устарела.',home:'Домой'},
  privacy:{title:'Политика конфиденциальности',intro:'Уважаем приватность.',l1:'Не собираем данные.',l2:'Дневник только в браузере.',l3:'Прогресс — локально.',l4:'Библия — bible-api.com; карта — OpenStreetMap.'}
},
en:{
  nav:{home:'Home',story:'Stories',bible:'Bible',prayers:'Prayers',tips:'Tips',sins:'Sins',saints:'Saints',qa:'Questions',map:'Map',deeds:'Deeds',diary:'Diary'},
  footer:['"Put" is an open project.','Privacy','404','Made with respect for your freedom.'],
  support:'Support the author ❤',
  bcHome:'Home',
  home:{k:'a space for seekers',t:'You can just be here.',s:'Nothing to prove.',cards:{
    story:['🎮','Stories','Walk a parable'],
    bible:['📖','Bible','Read a passage'],
    prayers:['🙏','Prayers','Main prayers'],
    tips:['💡','Tips','What to do now'],
    sins:['🕊','Sins','7 deadly sins'],
    saints:['🕯','Saints','Lives and photos'],
    qa:['❓','Questions','Common questions'],
    map:['🏘','Map','150+ places'],
    deeds:['🤲','Deeds','7 weekly'],
    diary:['📔','Diary','Notes']
  }},
  story:{next:'Next →',again:'Restart',fin:'Done',score:'points',of:'of',crumb1:'Stories',crumb2:'Good Samaritan'},
  bible:{title:'Bible',sub:'Read any passage.',ot:'Old Testament',nt:'New Testament',ch:'Chapter',loading:'Loading…',refresh:'Refresh',prev:'← Prev',next:'Next →',fail:'Failed to load.',pick:'Choose a book.'},
  prayers:{title:'Prayers',sub:'Main prayers.',note:'Sources: azbyka.ru.'},
  tips:{title:'What to do right now',sub:'Small steps today.'},
  sins:{title:'Fighting sin',sub:'About freedom.',disc:'Not official teaching.',deadly:'7 deadly sins',deadlyIntro:'Seven passions with opposite virtues.',principles:'Principles',lust:'On lust',lustIntro:'Concrete steps.',others:'Other sins',today:'Today',help:'When to seek help',helpTitle:'Important',readings:'To read',note:'Not a replacement for help.'},
  saints:{title:'Saints',sub:'People of faith.',all:'All',svyatitel:'Bishops',prepodobny:'Venerables',blazhennaya:'Blessed',muchenik:'Martyrs',apostol:'Apostles',relics:'Relics',mem:'Feast',helpW:'Patron',showMap:'On map →'},
  qa:{title:'Questions',sub:'Honest answers.'},
  map:{title:'Map',sub:'Monasteries and churches worldwide.',all:'All',trad:'Russia',athos:'Athos',world:'World',route:'Get there →'},
  deeds:{title:'7 deeds',sub:'New every week.',week:'Week',of:'of',done:'All done 🙏'},
  diary:{title:'Diary',sub:'Notes in browser.',ph:'What resonated?',save:'Save',notes:'Notes',empty:'Empty.'},
  nf:{title:'Page not found',sub:'Link may be old.',home:'Home'},
  privacy:{title:'Privacy',intro:'We respect privacy.',l1:'No data collection.',l2:'Diary in browser only.',l3:'Progress local.',l4:'Bible — bible-api.com; map — OpenStreetMap.'}
}};

var STORY = {
ru:{title:'Добрый самарянин',sub:'Лк 10:25-37',intro:'Дорога из Иерусалима в Иерихон. Впереди — кто-то лежит.',scenes:[
{t:'На камнях лежит избитый человек.',c:[{t:'Осмотреть его',s:2,o:'Он дышит.'},{t:'Пройти мимо',s:-1,o:'Его лицо не выходит из головы.'},{t:'Позвать кого-то',s:0,o:'Никого.'}]},
{t:'У тебя есть вода, масло, вино, осёл.',c:[{t:'Промыть и перевязать',s:2,o:'Ты делаешь всё, что можешь.'},{t:'Дать воды и сесть рядом',s:1,o:'Присутствие — уже помощь.'},{t:'Оставить и позвать стражу',s:-1,o:'Через час.'}]},
{t:'Он из Самарии. Чужой.',c:[{t:'Помочь на осла',s:2,o:'Он смотрит с удивлением.'},{t:'Спросить, почему он здесь',s:0,o:'Он рассказывает о семье.'},{t:'Оставить',s:-2,o:'Что-то сопротивляется.'}]},
{t:'Гостиница — 2 часа. Две монеты.',c:[{t:'Отдать обе',s:2,o:'«Присмотрю».'},{t:'Одну и вернуться',s:1,o:'Ты возвращаешься.'},{t:'Оставить',s:-1,o:'Монеты пригодятся.'}]},
{t:'На следующий день.',c:[{t:'Спросить, как он',s:1,o:'«Ты спас мне жизнь».'},{t:'Улыбнуться и уйти',s:1,o:'Слова не нужны.'},{t:'Сказать, что ничего не значило',s:0,o:'«Значило».'}]}
],fin:{title:'Кем ты оказался?',refl:'Иисус меняет вопрос.',verse:'«Иди, и поступай так же». — Лк 10:37'}},
en:{title:'Good Samaritan',sub:'Lk 10:25-37',intro:'Road from Jerusalem to Jericho.',scenes:[
{t:'Beaten man on the stones.',c:[{t:'Examine',s:2,o:'He is breathing.'},{t:'Pass by',s:-1,o:'His face stays.'},{t:'Call for help',s:0,o:'No one.'}]},
{t:'You have water, oil, wine, donkey.',c:[{t:'Wash and bandage',s:2,o:'Do what you can.'},{t:'Water and sit',s:1,o:'Presence helps.'},{t:'Leave and call guards',s:-1,o:'In an hour.'}]},
{t:'He is from Samaria.',c:[{t:'Help onto donkey',s:2,o:'He stares.'},{t:'Ask why',s:0,o:'Family story.'},{t:'Leave',s:-2,o:'Something resists.'}]},
{t:'Inn — 2 hours. Two coins.',c:[{t:'Give both',s:2,o:'"I will look".'},{t:'One, come back',s:1,o:'You return.'},{t:'Leave',s:-1,o:'Coins will help.'}]},
{t:'Next day.',c:[{t:'Ask how he is',s:1,o:'"You saved me".'},{t:'Smile and leave',s:1,o:'Words not needed.'},{t:'Say it meant nothing',s:0,o:'"It did".'}]}
],fin:{title:'Who did you turn out to be?',refl:'Jesus changes the question.',verse:'"Go and do likewise." — Lk 10:37'}}
};

var PRAYERS = {
ru:[
{title:'Отче наш',txt:'Отче наш, Иже еси на небесех! Да святится имя Твое, да приидет Царствие Твое, да будет воля Твоя, яко на небеси и на земли. Хлеб наш насущный даждь нам днесь; и остави нам долги наша, якоже и мы оставляем должником нашим; и не введи нас во искушение, но избави нас от лукаваго. Аминь.',note:'Молитва Господня (Мф 6:9-13).'},
{title:'Богородице Дево, радуйся',txt:'Богородице Дево, радуйся, Благодатная Марие, Господь с Тобою; благословенна Ты в женах и благословен Плод чрева Твоего, яко Спаса родила еси душ наших.',note:'Приветствие архангела Гавриила (Лк 1:28).'},
{title:'Символ веры',txt:'Верую во единаго Бога Отца, Вседержителя, Творца небу и земли, видимым же всем и невидимым. И во единаго Господа Иисуса Христа, Сына Божия, Единороднаго, Иже от Отца рожденнаго прежде всех век; Света от Света, Бога истинна от Бога истинна, рожденна, несотворенна, единосущна Отцу, Имже вся быша. Нас ради человек и нашего ради спасения сшедшаго с небес и воплотившагося от Духа Свята и Марии Девы и вочеловечшася. Распятаго же за ны при Понтийстем Пилате, и страдавша, и погребенна. И воскресшаго в третий день по Писанием. И возшедшаго на небеса, и седяща одесную Отца. И паки грядущаго со славою судити живым и мертвым, Егоже Царствию не будет конца. И в Духа Святаго, Господа Животворящаго, Иже от Отца исходящаго, Иже со Отцем и Сыном спокланяема и сславима, глаголавшаго пророки. Во едину Святую, Соборную и Апостольскую Церковь. Исповедую едино крещение во оставление грехов. Чаю воскресения мертвых, и жизни будущаго века. Аминь.',note:'Изложение веры.'},
{title:'Молитва Оптинских старцев',txt:'Господи, дай мне с душевным спокойствием встретить всё, что принесёт мне наступающий день. Дай мне всецело предаться воле Твоей Святой. На всякий час сего дня во всём наставь и поддержи меня. Какие бы я ни получал известия в течение дня, научи меня принять их со спокойной душою. Во всех словах и делах моих руководи моими мыслями и чувствами. Во всех непредвиденных случаях не дай мне забыть, что всё ниспослано Тобой. Научи меня прямо и разумно действовать с каждым членом семьи моей, никого не смущая и не огорчая. Господи, дай мне силу перенести утомление наступающего дня. Руководи моею волею и научи меня молиться, верить, надеяться, терпеть, прощать и любить. Аминь.',note:'Приписывается Амвросию Оптинскому.'}
],
en:[
{title:'The Lord\'s Prayer',txt:'Our Father, who art in heaven, hallowed be thy name; thy kingdom come; thy will be done on earth as it is in heaven. Give us this day our daily bread; and forgive us our trespasses as we forgive those who trespass against us; and lead us not into temptation, but deliver us from evil. Amen.',note:'Matthew 6:9-13.'},
{title:'Hail Mary',txt:'Hail Mary, full of grace, the Lord is with thee; blessed art thou among women, and blessed is the fruit of thy womb, Jesus. Holy Mary, Mother of God, pray for us sinners, now and at the hour of our death. Amen.',note:'Luke 1:28.'},
{title:'The Creed',txt:'I believe in one God, the Father Almighty, Maker of heaven and earth, and of all things visible and invisible. And in one Lord Jesus Christ, the Son of God, the Only-begotten, begotten of the Father before all ages. Who for us men and for our salvation came down from heaven, and was incarnate of the Holy Spirit and the Virgin Mary, and became man. And was crucified for us under Pontius Pilate, and suffered, and was buried. And arose again on the third day according to the Scriptures. And ascended into heaven, and sits at the right hand of the Father. And shall come again with glory. And in the Holy Spirit, the Lord, the Giver of life. In one Holy, Catholic, and Apostolic Church. I look for the resurrection of the dead, and the life of the world to come. Amen.',note:'Summary of faith.'},
{title:'Optina Elders\' Prayer',txt:'Lord, give me peace of mind to meet all that this day will bring. Let me surrender completely to Your holy will. Guide and support me every hour. Whatever news I receive, teach me to accept it with calmness. Teach me to act rightly with each member of my family. Give me strength to bear the weariness of the day. Teach me to pray, believe, hope, endure, forgive, and love. Amen.',note:'Attributed to St. Ambrose of Optina.'}
]};

var TIPS = {
ru:[
{em:'🕯',title:'Помолись одной фразой',txt:'«Господи, помоги мне сейчас». Этого достаточно.'},
{em:'📖',title:'Открой Евангелие от Луки',txt:'Одна глава. Пять минут. Не для галочки.'},
{em:'📵',title:'Убери телефон из спальни',txt:'Один физический барьер. Сегодня.'},
{em:'🤝',title:'Напиши тому, кому должен',txt:'Первый шаг — самый трудный.'},
{em:'📝',title:'Запиши одну благодарность',txt:'Одну вещь, за которую благодарен.'}
],
en:[
{em:'🕯',title:'Pray one phrase',txt:'"Lord, help me now."'},
{em:'📖',title:'Open Luke',txt:'One chapter. Five minutes.'},
{em:'📵',title:'Remove phone from bedroom',txt:'One physical barrier.'},
{em:'🤝',title:'Write to someone you owe',txt:'First step is hardest.'},
{em:'📝',title:'Write one gratitude',txt:'One thing you\'re grateful for.'}
]};

var DEADLY = {
ru:[
{ic:'👑',t:'Гордость',v:'Смирение',d:'Ставит себя выше других, не может просить прощения.'},
{ic:'💰',t:'Сребролюбие',v:'Благотворение',d:'Жадность, страх потерять, равнодушие к нуждающимся.'},
{ic:'🔥',t:'Блуд',v:'Целомудрие',d:'Нечистота мысли и тела.'},
{ic:'😠',t:'Гнев',v:'Кротость',d:'Вспыльчивость, злопамятность, месть.'},
{ic:'😔',t:'Уныние',v:'Терпение',d:'Отчаяние, потеря смысла.'},
{ic:'🍽',t:'Чревоугодие',v:'Воздержание',d:'Пресыщение, неумение остановиться.'},
{ic:'😒',t:'Зависть',v:'Любовь',d:'Боль от чужого успеха.'}
],
en:[
{ic:'👑',t:'Pride',v:'Humility',d:'Places self above others.'},
{ic:'💰',t:'Greed',v:'Generosity',d:'Hoarding, fear of loss.'},
{ic:'🔥',t:'Lust',v:'Chastity',d:'Impurity of thought and body.'},
{ic:'😠',t:'Wrath',v:'Meekness',d:'Anger, resentment, revenge.'},
{ic:'😔',t:'Despondency',v:'Patience',d:'Despair, loss of meaning.'},
{ic:'🍽',t:'Gluttony',v:'Abstinence',d:'Overeating.'},
{ic:'😒',t:'Envy',v:'Love',d:'Pain at another\'s success.'}
]};

var PRINCIPLES = {
ru:[
{title:'Признать честно',txt:'Пока отрицаешь — не сдвинешься.',verse:'1 Ин 1:9'},
{title:'Не в одиночку',txt:'Исповедь, друг — сила.',verse:'Иак 5:16'},
{title:'Заменять, а не выжигать',txt:'Заполняй молитвой, делом, чтением.',verse:'Мф 7:18'},
{title:'Убегать от поводов',txt:'Не борись на территории искушения.',verse:'2 Тим 2:22'},
{title:'Падение — не конец',txt:'Встань и иди дальше.',verse:'Притч 24:16'},
{title:'Благодать, не самоспасение',txt:'Прощение дают.',verse:'Еф 2:8'}
],
en:[
{title:'Admit honestly',txt:'While denied — no progress.',verse:'1 Jn 1:9'},
{title:'Not alone',txt:'Confession, friend — strength.',verse:'Jas 5:16'},
{title:'Replace',txt:'Fill with prayer, work.',verse:'Mt 7:18'},
{title:'Flee occasions',txt:'Don\'t fight on its turf.',verse:'2 Tim 2:22'},
{title:'Fall is not the end',txt:'Get up.',verse:'Prov 24:16'},
{title:'Grace, not self-save',txt:'Forgiveness is given.',verse:'Eph 2:8'}
]};

var LUST = {
ru:[
{title:'Не «просто не думай»',txt:'Переключи внимание: встань, выйди, попей воды.'},
{title:'Цифровая гигиена',txt:'Фильтры, ограничения, приложения убрать.'},
{title:'Сон, движение, пост',txt:'7–8 часов сна. Физическая нагрузка.'},
{title:'Прозрачность',txt:'Найди человека, которому можешь сказать «я сорвался».'},
{title:'Короткая молитва',txt:'«Господи, помоги сейчас».'},
{title:'Исповедь',txt:'Произнесённое вслух теряет власть.'},
{title:'Не отчаивайся',txt:'Встань и иди дальше.'}
],
en:[
{title:'Don\'t "just not think"',txt:'Switch attention.'},
{title:'Digital hygiene',txt:'Filters, limits.'},
{title:'Sleep, movement, fast',txt:'7-8 hours.'},
{title:'Transparency',txt:'Find someone to tell.'},
{title:'Short prayer',txt:'"Lord, help me now".'},
{title:'Confession',txt:'Spoken aloud loses power.'},
{title:'Don\'t despair',txt:'Get up.'}
]};

var OTHERS = {
ru:[
{title:'Гнев',txt:'Пауза, дыхание, движение.'},
{title:'Уныние',txt:'Режим, свет, люди. Депрессия — к врачу.'},
{title:'Гордость',txt:'Просить прощения первым.'},
{title:'Зависть',txt:'Список благодарности.'},
{title:'Жадность',txt:'Регулярная щедрость.'},
{title:'Ложь',txt:'Правда даже в мелочах.'},
{title:'Чревоугодие',txt:'Режим приёмов пищи.'},
{title:'Лень',txt:'Маленькое действие сейчас.'}
],
en:[
{title:'Anger',txt:'Pause, breathe.'},
{title:'Despondency',txt:'Routine, light, people.'},
{title:'Pride',txt:'Ask forgiveness first.'},
{title:'Envy',txt:'Gratitude list.'},
{title:'Greed',txt:'Generosity.'},
{title:'Lies',txt:'Truth in small things.'},
{title:'Gluttony',txt:'Regular meals.'},
{title:'Sloth',txt:'Small action now.'}
]};

var CHECKLIST = {
ru:['Назови один грех на эту неделю','Найди человека, которому можешь сказать','Поставь один физический барьер','Помолись: «Господи, помоги сейчас»','Ляг спать вовремя — сегодня'],
en:['Name one sin this week','Find one person you can tell','Set one physical barrier','Pray: "Lord, help me now"','Go to bed on time — today']
};

var HELP = {
ru:['Зависимость — нужен специалист.','Суицидальные мысли — к психиатру.','Насилие — уходи и обращайся за помощью.'],
en:['Addiction — specialist needed.','Suicidal thoughts — psychiatrist.','Violence — leave and seek help.']
};

var READINGS = {
ru:['«Невидимая брань» — Никодим Святогорец','«Исповедь» — Августин','Псалмы 50, 37, 24, 118','Письма Оптинских старцев'],
en:['"Unseen Warfare" — Nicodemus','"Confessions" — Augustine','Psalms 50, 37, 24, 118','Optina Letters']
};

var SAINTS = {
ru:[
{n:'Николай Чудотворец',y:'ок. 270–343',r:'Святитель',rk:'svyatitel',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/7/7b/Nikolaj-chudotvorec.jpg/400px-Nikolaj-chudotvorec.jpg',sh:'Архиепископ Мир Ликийских.',rel:'Базилика Св. Николая, Бари',lat:41.119,lng:16.870,mem:'19 дек, 22 мая',help:'о путешествиях, о детях'},
{n:'Сергий Радонежский',y:'1314–1392',r:'Преподобный',rk:'prepodobny',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/Sergius_of_Radonezh_%28icon%2C_17th_century%29.jpg/400px-Sergius_of_Radonezh_%28icon%2C_17th_century%29.jpg',sh:'Основатель Троице-Сергиевой лавры.',rel:'Троице-Сергиева лавра',lat:56.310,lng:38.131,mem:'8 окт, 18 июля',help:'о учёбе, о защите'},
{n:'Серафим Саровский',y:'1759–1833',r:'Преподобный',rk:'prepodobny',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/6/6d/Seraphim_of_Sarov.jpg/400px-Seraphim_of_Sarov.jpg',sh:'Святой старец Саровский.',rel:'Серафимо-Дивеевский монастырь',lat:55.040,lng:43.245,mem:'15 янв, 1 авг',help:'о мире души, об исцелении'},
{n:'Ксения Петербургская',y:'XVIII в.',r:'Блаженная',rk:'blazhennaya',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/5/5e/Xenia_of_Petersburg.jpg/400px-Xenia_of_Petersburg.jpg',sh:'Юродивая в Петербурге.',rel:'Смоленская церковь, СПб',lat:59.942,lng:30.257,mem:'6 фев',help:'о семье, о жилье'},
{n:'Матрона Московская',y:'1881–1952',r:'Блаженная',rk:'blazhennaya',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/8/8f/Matrona_of_Moscow.jpg/400px-Matrona_of_Moscow.jpg',sh:'Слепая от рождения.',rel:'Покровский монастырь, Москва',lat:55.744,lng:37.658,mem:'2 мая',help:'о семье, о здоровье'},
{n:'Спиридон Тримифунтский',y:'ок. 270–348',r:'Святитель',rk:'svyatitel',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/3/3e/St_Spiridon.png/400px-St_Spiridon.png',sh:'Епископ Тримифунта.',rel:'Корфу, Греция',lat:39.625,lng:19.922,mem:'25 дек',help:'о доме, о деньгах'},
{n:'Пантелеимон Целитель',y:'ок. 275–305',r:'Великомученик',rk:'muchenik',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/8/8c/Panteleimon_icon.jpg/400px-Panteleimon_icon.jpg',sh:'Врач-мученик.',rel:'Афон',lat:40.227,lng:24.205,mem:'9 авг',help:'об исцелении'},
{n:'Георгий Победоносец',y:'III в.',r:'Великомученик',rk:'muchenik',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/9/9d/St_George_icon.jpg/400px-St_George_icon.jpg',sh:'Римский воин-мученик.',rel:'Лидда, Израиль',lat:31.951,lng:34.889,mem:'6 мая',help:'о защите'},
{n:'Лука Крымский',y:'1877–1961',r:'Святитель',rk:'svyatitel',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/6/6e/Luke_of_Crimea.jpg/400px-Luke_of_Crimea.jpg',sh:'Хирург, архиепископ.',rel:'Симферополь',lat:44.948,lng:34.099,mem:'11 июня',help:'об исцелении, о врачах'},
{n:'Александр Невский',y:'1221–1263',r:'Благоверный князь',rk:'knyaz',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/5/5f/Alexander_Nevsky_icon.jpg/400px-Alexander_Nevsky_icon.jpg',sh:'Князь, полководец.',rel:'Александро-Невская лавра',lat:59.921,lng:30.389,mem:'12 сент, 6 дек',help:'о защите Отечества'},
{n:'Андрей Первозванный',y:'I век',r:'Апостол',rk:'apostol',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/2/2a/Andrew_the_First-Called.jpg/400px-Andrew_the_First-Called.jpg',sh:'Первый призванный Христом.',rel:'Патры, Греция',lat:38.246,lng:21.735,mem:'13 дек',help:'о миссии, о моряках'}
],
en:[
{n:'Nicholas the Wonderworker',y:'c. 270–343',r:'Bishop',rk:'svyatitel',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/7/7b/Nikolaj-chudotvorec.jpg/400px-Nikolaj-chudotvorec.jpg',sh:'Archbishop of Myra.',rel:'Basilica of St. Nicholas, Bari',lat:41.119,lng:16.870,mem:'Dec 19, May 22',help:'travellers, children'},
{n:'Sergius of Radonezh',y:'1314–1392',r:'Venerable',rk:'prepodobny',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/Sergius_of_Radonezh_%28icon%2C_17th_century%29.jpg/400px-Sergius_of_Radonezh_%28icon%2C_17th_century%29.jpg',sh:'Founder of Trinity Lavra.',rel:'Sergiev Posad',lat:56.310,lng:38.131,mem:'Oct 8, Jul 18',help:'study, defence'},
{n:'Seraphim of Sarov',y:'1759–1833',r:'Venerable',rk:'prepodobny',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/6/6d/Seraphim_of_Sarov.jpg/400px-Seraphim_of_Sarov.jpg',sh:'Holy elder.',rel:'Diveyevo',lat:55.040,lng:43.245,mem:'Jan 15, Aug 1',help:'peace, healing'},
{n:'Xenia of Petersburg',y:'18th c.',r:'Blessed',rk:'blazhennaya',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/5/5e/Xenia_of_Petersburg.jpg/400px-Xenia_of_Petersburg.jpg',sh:'Fool for Christ.',rel:'St. Petersburg',lat:59.942,lng:30.257,mem:'Feb 6',help:'sorrow, family'},
{n:'Matrona of Moscow',y:'1881–1952',r:'Blessed',rk:'blazhennaya',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/8/8f/Matrona_of_Moscow.jpg/400px-Matrona_of_Moscow.jpg',sh:'Clairvoyant.',rel:'Moscow',lat:55.744,lng:37.658,mem:'May 2',help:'family, health'},
{n:'Spyridon of Trimythous',y:'c. 270–348',r:'Bishop',rk:'svyatitel',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/3/3e/St_Spiridon.png/400px-St_Spiridon.png',sh:'Wonderworker.',rel:'Corfu',lat:39.625,lng:19.922,mem:'Dec 25',help:'home, money'},
{n:'Panteleimon the Healer',y:'c. 275–305',r:'Great Martyr',rk:'muchenik',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/8/8c/Panteleimon_icon.jpg/400px-Panteleimon_icon.jpg',sh:'Physician-martyr.',rel:'Athos',lat:40.227,lng:24.205,mem:'Aug 9',help:'healing'},
{n:'George the Victorious',y:'3rd c.',r:'Great Martyr',rk:'muchenik',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/9/9d/St_George_icon.jpg/400px-St_George_icon.jpg',sh:'Soldier-martyr.',rel:'Lydda',lat:31.951,lng:34.889,mem:'May 6',help:'protection'},
{n:'Luke of Crimea',y:'1877–1961',r:'Bishop',rk:'svyatitel',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/6/6e/Luke_of_Crimea.jpg/400px-Luke_of_Crimea.jpg',sh:'Surgeon-archbishop.',rel:'Simferopol',lat:44.948,lng:34.099,mem:'Jun 11',help:'healing'},
{n:'Alexander Nevsky',y:'1221–1263',r:'Prince',rk:'knyaz',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/5/5f/Alexander_Nevsky_icon.jpg/400px-Alexander_Nevsky_icon.jpg',sh:'Grand Prince.',rel:'St. Petersburg',lat:59.921,lng:30.389,mem:'Sep 12, Dec 6',help:'defence'},
{n:'Andrew the First-Called',y:'1st c.',r:'Apostle',rk:'apostol',img:'https://upload.wikimedia.org/wikipedia/commons/thumb/2/2a/Andrew_the_First-Called.jpg/400px-Andrew_the_First-Called.jpg',sh:'First called by Christ.',rel:'Patras',lat:38.246,lng:21.735,mem:'Dec 13',help:'mission, sailors'}
]};

var QUESTIONS = {
ru:[
{q:'Кто такой Иисус Христос?',a:'Христиане верят, что Иисус — Сын Божий, ставший человеком. Он родился в Вифлееме, учил о Царстве Божьем, был распят и, по свидетельству учеников, воскрес.'},
{q:'Почему в мире столько страдания?',a:'Нет простого ответа. Христианство говорит: Бог не остался в стороне — Он вошёл в человеческую боль через Христа.'},
{q:'Чем христианство отличается?',a:'В центре не учение, а личность. Человек не может сам себя спасти делами, но Бог приходит по благодати.'},
{q:'Нужно ли быть «идеальным»?',a:'Нет. Иисус чаще общается с теми, кто не считался праведным. Церковь — больница, а не клуб святых.'},
{q:'Как начать читать Библию?',a:'С Евангелия от Луки. По одному отрывку в день.'}
],
en:[
{q:'Who is Jesus Christ?',a:'Christians believe Jesus is the Son of God who became human. He taught, was crucified, and rose again.'},
{q:'Why so much suffering?',a:'No simple answer. God did not stay aside — He entered human pain through Christ.'},
{q:'How is Christianity different?',a:'At the center is a Person, not a teaching. Grace, not self-salvation.'},
{q:'Do I need to be perfect?',a:'No. The Church is a hospital, not a club of saints.'},
{q:'How to start reading the Bible?',a:'With the Gospel of Luke.'}
]};

/* Компактный конструктор мест */
function PL(nr,ne,cr,ce,fr,fe,ty,la,ln){return{name:{ru:nr,en:ne},city:{ru:cr,en:ce},format:{ru:fr,en:fe},type:ty,lat:la,lng:ln};}

var PLACES = [
/* Россия */
PL('Троице-Сергиева лавра','Trinity Lavra','Сергиев Посад','Sergiev Posad','Лавра','Lavra','trad',56.310,38.131),
PL('Оптина пустынь','Optina','Козельск','Kozelsk','Монастырь','Monastery','trad',54.053,35.832),
PL('Валаам','Valaam','Валаам','Valaam','Монастырь','Monastery','trad',61.389,30.945),
PL('Соловки','Solovetsky','Соловки','Solovki','Монастырь','Monastery','trad',65.024,35.710),
PL('Псково-Печерский','Pskov-Caves','Печоры','Pechory','Монастырь','Monastery','trad',57.810,27.614),
PL('Дивеево','Diveyevo','Дивеево','Diveyevo','Монастырь','Monastery','trad',55.040,43.245),
PL('Александро-Невская лавра','Alexander Nevsky','СПб','St. Petersburg','Лавра','Lavra','trad',59.921,30.389),
PL('Новодевичий','Novodevichy','Москва','Moscow','Монастырь','Convent','trad',55.726,37.556),
PL('Донской','Donskoy','Москва','Moscow','Монастырь','Monastery','trad',55.714,37.602),
PL('Сретенский','Sretensky','Москва','Moscow','Монастырь','Monastery','trad',55.766,37.629),
PL('Покровский','Pokrovsky','Москва','Moscow','Монастырь','Convent','trad',55.744,37.658),
PL('Храм Христа Спасителя','Christ the Saviour','Москва','Moscow','Собор','Cathedral','trad',55.744,37.605),
PL('Исаакиевский','St. Isaac','СПб','St. Petersburg','Собор','Cathedral','trad',59.934,30.306),
PL('Спас на Крови','Saviour on Blood','СПб','St. Petersburg','Собор','Cathedral','trad',59.940,30.329),
PL('Смоленская церковь','Smolensk','СПб','St. Petersburg','Храм','Church','trad',59.942,30.257),
PL('Иоанновский','Ioannovsky','СПб','St. Petersburg','Монастырь','Monastery','trad',59.930,30.297),
PL('София Новгородская','St. Sophia','В.Новгород','Novgorod','Собор','Cathedral','trad',58.522,31.276),
PL('Успенский Владимир','Dormition','Владимир','Vladimir','Собор','Cathedral','trad',56.129,40.409),
PL('Покрова на Нерли','Church on Nerl','Боголюбово','Bogolyubovo','Храм','Church','trad',56.196,40.561),
PL('Кирилло-Белозерский','Kirillov','Кириллов','Kirillov','Монастырь','Monastery','trad',59.859,38.374),
PL('Ипатьевский','Ipatiev','Кострома','Kostroma','Монастырь','Monastery','trad',57.776,40.894),
PL('Муромский Троицкий','Murom Trinity','Муром','Murom','Монастырь','Monastery','trad',55.575,42.052),
PL('Симферополь Троицкий','Simferopol','Симферополь','Simferopol','Собор','Cathedral','trad',44.948,34.099),
PL('Знаменский Иркутск','Znamensky','Иркутск','Irkutsk','Монастырь','Monastery','trad',52.301,104.295),
PL('Василия Блаженного','St. Basil','Москва','Moscow','Собор','Cathedral','trad',55.752,37.623),
PL('Казанский СПб','Kazan','СПб','St. Petersburg','Собор','Cathedral','trad',59.934,30.324),
PL('Вознесенский Новосибирск','Ascension','Новосибирск','Novosibirsk','Собор','Cathedral','trad',55.030,82.920),
PL('Казанский Казань','Kazan','Казань','Kazan','Собор','Cathedral','trad',55.796,49.105),
/* Афон */
PL('Великая Лавра','Great Lavra','Афон','Athos','Монастырь','Monastery','athos',40.1614,24.3831),
PL('Ватопед','Vatopedi','Афон','Athos','Монастырь','Monastery','athos',40.3075,24.2169),
PL('Иверон','Iveron','Афон','Athos','Монастырь','Monastery','athos',40.3192,24.2486),
PL('Хиландар','Chilandari','Афон','Athos','Монастырь','Monastery','athos',40.3358,24.2667),
PL('Дионисиат','Dionysiou','Афон','Athos','Монастырь','Monastery','athos',40.1703,24.2775),
PL('Пантократор','Pantokrator','Афон','Athos','Монастырь','Monastery','athos',40.2764,24.2314),
PL('Ксиропотам','Xeropotamou','Афон','Athos','Монастырь','Monastery','athos',40.2867,24.2203),
PL('Зограф','Zografou','Афон','Athos','Монастырь','Monastery','athos',40.3119,24.2358),
PL('Дохиар','Docheiariou','Афон','Athos','Монастырь','Monastery','athos',40.2703,24.2347),
PL('Каракал','Karakallou','Афон','Athos','Монастырь','Monastery','athos',40.2742,24.2319),
PL('Филофей','Philotheou','Афон','Athos','Монастырь','Monastery','athos',40.2881,24.2214),
PL('Симонопетра','Simonopetra','Афон','Athos','Монастырь','Monastery','athos',40.1997,24.3225),
PL('Св. Павла','St. Paul','Афон','Athos','Монастырь','Monastery','athos',40.1792,24.3183),
PL('Ставроникита','Stavronikita','Афон','Athos','Монастырь','Monastery','athos',40.2986,24.2372),
PL('Ксенофонт','Xenophontos','Афон','Athos','Монастырь','Monastery','athos',40.2903,24.2250),
PL('Григориат','Grigoriou','Афон','Athos','Монастырь','Monastery','athos',40.1750,24.2803),
PL('Есфигмен','Esphigmenou','Афон','Athos','Монастырь','Monastery','athos',40.3328,24.2833),
PL('Свято-Пантелеимонов','Panteleimon','Афон','Athos','Монастырь','Monastery','athos',40.2403,24.2639),
PL('Костамонит','Konstamonitou','Афон','Athos','Монастырь','Monastery','athos',40.2761,24.2294),
PL('Кутлумуш','Koutloumousiou','Афон','Athos','Монастырь','Monastery','athos',40.2833,24.2233),
/* Святая Земля */
PL('Гроб Господень','Holy Sepulchre','Иерусалим','Jerusalem','Храм','Church','world',31.7784,35.2298),
PL('Вифлеем','Nativity','Вифлеем','Bethlehem','Собор','Cathedral','world',31.7043,35.2075),
PL('Елеон','Mount of Olives','Иерусалим','Jerusalem','Гора','Mountain','world',31.7784,35.2456),
PL('Синай','St. Catherine','Синай','Sinai','Монастырь','Monastery','world',28.5559,33.9756),
PL('Назарет','Annunciation','Назарет','Nazareth','Собор','Cathedral','world',32.7021,35.2975),
PL('Капернаум','Capernaum','Капернаум','Capernaum','Город','Town','world',32.8808,35.5750),
PL('Кумран','Qumran','Кумран','Qumran','Пещеры','Caves','world',31.7417,35.4619),
PL('Фавор','Mount Tabor','Фавор','Tabor','Гора','Mountain','world',32.6864,35.3900),
PL('Иерихон','Jericho','Иерихон','Jericho','Город','Town','world',31.8667,35.4500),
/* Метеора */
PL('Большой Метеор','Great Meteoron','Метеора','Meteora','Монастырь','Monastery','world',39.7217,21.6306),
PL('Варлаам','Varlaam','Метеора','Meteora','Монастырь','Monastery','world',39.7233,21.6317),
PL('Русану','Rousanou','Метеора','Meteora','Монастырь','Monastery','world',39.7200,21.6339),
PL('Св. Николая','St. Nicholas','Метеора','Meteora','Монастырь','Monastery','world',39.7208,21.6278),
PL('Св. Троицы','Holy Trinity','Метеора','Meteora','Монастырь','Monastery','world',39.7225,21.6300),
PL('Св. Стефана','St. Stephen','Метеора','Meteora','Монастырь','Monastery','world',39.7200,21.6306),
PL('Патмос','Patmos','Патмос','Patmos','Монастырь','Monastery','world',37.3167,26.5500),
/* Италия */
PL('Собор Св. Петра','St. Peter','Ватикан','Vatican','Собор','Cathedral','world',41.9022,12.4539),
PL('Бари','St. Nicholas','Бари','Bari','Собор','Cathedral','world',41.1194,16.8697),
PL('Ассизи','St. Francis','Ассизи','Assisi','Собор','Cathedral','world',43.0747,12.6061),
PL('Венеция','St. Mark','Венеция','Venice','Собор','Cathedral','world',45.4345,12.3397),
/* Турция */
PL('Св. София Стамбул','Hagia Sophia','Стамбул','Istanbul','Собор','Cathedral','world',41.0086,28.9802),
PL('Эфес','Ephesus','Эфес','Ephesus','Храм','Church','world',37.9414,27.3364),
PL('Каппадокия','Cappadocia','Каппадокия','Cappadocia','Пещеры','Caves','world',38.6431,34.8289),
/* Египет */
PL('Висячая церковь','Hanging Church','Каир','Cairo','Храм','Church','world',30.0444,31.2306),
PL('Св. Антоний','St. Anthony','Египет','Egypt','Монастырь','Monastery','world',28.9167,32.3500),
/* Грузия / Армения */
PL('Светицховели','Svetitskhoveli','Мцхета','Mtskheta','Собор','Cathedral','world',41.8422,44.7214),
PL('Джвари','Jvari','Мцхета','Mtskheta','Монастырь','Monastery','world',41.8383,44.7147),
PL('Гелати','Gelati','Кутаиси','Kutaisi','Монастырь','Monastery','world',42.2967,42.7506),
PL('Эчмиадзин','Etchmiadzin','Вагаршапат','Vagharshapat','Собор','Cathedral','world',40.1628,44.2939),
PL('Гегард','Geghard','Гегард','Geghard','Монастырь','Monastery','world',40.1406,44.8197),
PL('Хор Вирап','Khor Virap','Арарат','Ararat','Монастырь','Monastery','world',39.8783,44.5769),
/* Сербия / Болгария / Румыния */
PL('Студеница','Studenica','Студеница','Studenica','Монастырь','Monastery','world',43.4853,20.5314),
PL('Рильский','Rila','Рила','Rila','Монастырь','Monastery','world',42.1333,23.3400),
PL('Александро-Невский София','Alexander Nevsky','София','Sofia','Собор','Cathedral','world',42.6956,23.3328),
PL('Воронец','Voroneț','Воронец','Voroneț','Монастырь','Monastery','world',47.5167,25.8500),
/* Украина / Кипр */
PL('Киево-Печерская','Kyiv Pechersk','Киев','Kyiv','Лавра','Lavra','world',50.4322,30.5586),
PL('София Киевская','St. Sophia','Киев','Kyiv','Собор','Cathedral','world',50.4528,30.5144),
PL('Почаевская','Pochayiv','Почаев','Pochayiv','Лавра','Lavra','world',49.9994,25.5000),
PL('Киккос','Kykkos','Кипр','Cyprus','Монастырь','Monastery','world',34.9833,32.7333),
/* Западная Европа */
PL('Сантьяго','Santiago','Испания','Spain','Собор','Cathedral','world',42.8808,-8.5447),
PL('Саграда Фамилия','Sagrada','Барселона','Barcelona','Собор','Cathedral','world',41.4036,2.1744),
PL('Нотр-Дам','Notre-Dame','Париж','Paris','Собор','Cathedral','world',48.8530,2.3499),
PL('Сакре-Кёр','Sacré-Cœur','Париж','Paris','Собор','Cathedral','world',48.8867,2.3431),
PL('Лурд','Lourdes','Лурд','Lourdes','Святилище','Shrine','world',43.0972,-0.0547),
PL('Мон-Сен-Мишель','Mont Saint-Michel','Франция','France','Монастырь','Monastery','world',48.6361,-1.5114),
PL('Вестминстер','Westminster','Лондон','London','Собор','Cathedral','world',51.4993,-0.1273),
PL('Кентербери','Canterbury','Кентербери','Canterbury','Собор','Cathedral','world',51.2797,1.0831),
PL('Кёльнский','Cologne','Кёльн','Cologne','Собор','Cathedral','world',50.9413,6.9583),
PL('Аахен','Aachen','Аахен','Aachen','Собор','Cathedral','world',50.7753,6.0839),
PL('Мельк','Melk','Мельк','Melk','Монастырь','Monastery','world',48.2289,15.3333),
PL('Св. Вита','St. Vitus','Прага','Prague','Собор','Cathedral','world',50.0908,14.4014),
PL('Ясна Гура','Jasna Góra','Ченстохова','Częstochowa','Монастырь','Monastery','world',50.8131,19.0958),
PL('Фатима','Fátima','Фатима','Fátima','Святилище','Shrine','world',39.6325,-8.6725),
PL('Уппсала','Uppsala','Уппсала','Uppsala','Собор','Cathedral','world',59.8586,17.6339),
/* США */
PL('Св. Патрика NYC','St. Patrick','Нью-Йорк','New York','Собор','Cathedral','world',40.7586,-73.9758),
PL('Вашингтонский','Washington','Вашингтон','Washington','Собор','Cathedral','world',38.9306,-77.0708)
];

var DEEDS = [
{id:'p1',ru:['Позвонить тому, с кем давно не говорил','Просто спросить, как дела.'],en:['Call someone you haven\'t talked to','Just ask how they are.']},
{id:'p2',ru:['Помочь незнакомому человеку','Донести сумку, уступить место.'],en:['Help a stranger','Carry a bag.']},
{id:'p3',ru:['Написать слова благодарности','Тому, кто сделал важное.'],en:['Write thanks','To someone important.']},
{id:'p4',ru:['Пожертвовать немного','В фонд помощи.'],en:['Donate a little','To a charity.']},
{id:'p5',ru:['Выслушать без советов','Просто слушать.'],en:['Listen without advice','Just listen.']},
{id:'p6',ru:['Простить мелкий долг','Или отпустить обиду.'],en:['Forgive a small debt','Or let go.']},
{id:'p7',ru:['Провести время с одиноким','Пожилой сосед.'],en:['Spend time with someone lonely','An elderly neighbor.']},
{id:'p8',ru:['Уступить место','Тем, кому тяжело.'],en:['Give up a seat','To someone who needs it.']},
{id:'p9',ru:['Приготовить еду близким','Без повода.'],en:['Cook for loved ones','No occasion.']},
{id:'p10',ru:['Помочь соседу','По дому.'],en:['Help a neighbor','Around the house.']},
{id:'p11',ru:['Написать грустному другу','«Я рядом» важно.'],en:['Write to a sad friend','"I\'m here" matters.']},
{id:'p12',ru:['Не ответить грубостью','Сдержаться — поступок.'],en:['Don\'t answer rudeness','Restraint is an act.']},
{id:'p13',ru:['Поддержать чужой проект','Лайком, репостом.'],en:['Support a project','Like, repost.']},
{id:'p14',ru:['Комплимент коллеге','Искренний.'],en:['Compliment a colleague','Sincere.']},
{id:'p15',ru:['Помыть посуду за кем-то','Тихо.'],en:['Wash dishes for someone','Quietly.']},
{id:'p16',ru:['Покормить птиц','Зимой важно.'],en:['Feed birds','Important in winter.']},
{id:'p17',ru:['Сдать вещи на благотворительность','Одежду, книги.'],en:['Donate unused things','Clothes, books.']},
{id:'p18',ru:['Навестить пожилого','Просто посидеть.'],en:['Visit an elderly relative','Just sit and talk.']},
{id:'p19',ru:['Убрать мусор во дворе','Хотя бы один пакет.'],en:['Clean up trash','At least one bag.']},
{id:'p20',ru:['Помочь с домашним заданием','Ребёнку.'],en:['Help with homework','A child.']},
{id:'p21',ru:['Поделиться книгой','С тем, кому нужно.'],en:['Share a book','With someone who needs it.']},
{id:'p22',ru:['Пропустить вперёд в очереди','Если торопится.'],en:['Let someone go ahead','If in a hurry.']},
{id:'p23',ru:['Взять чужую задачу','Если человек перегружен.'],en:['Take on a task','If they are overloaded.']},
{id:'p24',ru:['Написать благодарный отзыв','О сервисе.'],en:['Write a review','About a service.']},
{id:'p25',ru:['Подарить цветы','Близкому человеку.'],en:['Give flowers','To someone close.']},
{id:'p26',ru:['Помочь коллеге','С работой.'],en:['Help a colleague','With work.']},
{id:'p27',ru:['Извиниться','Первый шаг.'],en:['Apologize','Take the first step.']},
{id:'p28',ru:['Без телефона за ужином','Побыть с близкими.'],en:['No phone at dinner','Be with loved ones.']},
{id:'p29',ru:['Посадить дерево','Вклад в будущее.'],en:['Plant a tree','Invest in the future.']},
{id:'p30',ru:['Передать еду бездомному','Горячую еду.'],en:['Give food to homeless','Hot food.']}
];

var BOOKS = [
{id:'GEN',ru:'Бытие',en:'Genesis',ch:50,t:'OT'},{id:'EXO',ru:'Исход',en:'Exodus',ch:40,t:'OT'},
{id:'LEV',ru:'Левит',en:'Leviticus',ch:27,t:'OT'},{id:'NUM',ru:'Числа',en:'Numbers',ch:36,t:'OT'},
{id:'DEU',ru:'Второзаконие',en:'Deuteronomy',ch:34,t:'OT'},{id:'JOS',ru:'Иисус Навин',en:'Joshua',ch:24,t:'OT'},
{id:'JDG',ru:'Судьи',en:'Judges',ch:21,t:'OT'},{id:'RUT',ru:'Руфь',en:'Ruth',ch:4,t:'OT'},
{id:'1SA',ru:'1 Царств',en:'1 Samuel',ch:31,t:'OT'},{id:'2SA',ru:'2 Царств',en:'2 Samuel',ch:24,t:'OT'},
{id:'1KI',ru:'3 Царств',en:'1 Kings',ch:22,t:'OT'},{id:'2KI',ru:'4 Царств',en:'2 Kings',ch:25,t:'OT'},
{id:'1CH',ru:'1 Паралипоменон',en:'1 Chronicles',ch:29,t:'OT'},{id:'2CH',ru:'2 Паралипоменон',en:'2 Chronicles',ch:36,t:'OT'},
{id:'EZR',ru:'1 Ездры',en:'Ezra',ch:10,t:'OT'},{id:'NEH',ru:'Неемии',en:'Nehemiah',ch:13,t:'OT'},
{id:'EST',ru:'Есфирь',en:'Esther',ch:10,t:'OT'},{id:'JOB',ru:'Иов',en:'Job',ch:42,t:'OT'},
{id:'PSA',ru:'Псалтирь',en:'Psalms',ch:150,t:'OT'},{id:'PRO',ru:'Притчи',en:'Proverbs',ch:31,t:'OT'},
{id:'ECC',ru:'Екклезиаст',en:'Ecclesiastes',ch:12,t:'OT'},{id:'SNG',ru:'Песнь Песней',en:'Song of Songs',ch:8,t:'OT'},
{id:'ISA',ru:'Исаия',en:'Isaiah',ch:66,t:'OT'},{id:'JER',ru:'Иеремия',en:'Jeremiah',ch:52,t:'OT'},
{id:'LAM',ru:'Плач Иеремии',en:'Lamentations',ch:5,t:'OT'},{id:'EZK',ru:'Иезекииль',en:'Ezekiel',ch:48,t:'OT'},
{id:'DAN',ru:'Даниил',en:'Daniel',ch:12,t:'OT'},{id:'HOS',ru:'Осия',en:'Hosea',ch:14,t:'OT'},
{id:'JOL',ru:'Иоиль',en:'Joel',ch:3,t:'OT'},{id:'AMO',ru:'Амос',en:'Amos',ch:9,t:'OT'},
{id:'OBA',ru:'Авдий',en:'Obadiah',ch:1,t:'OT'},{id:'JON',ru:'Иона',en:'Jonah',ch:4,t:'OT'},
{id:'MIC',ru:'Михей',en:'Micah',ch:7,t:'OT'},{id:'NAM',ru:'Наум',en:'Nahum',ch:3,t:'OT'},
{id:'HAB',ru:'Аввакум',en:'Habakkuk',ch:3,t:'OT'},{id:'ZEP',ru:'Софония',en:'Zephaniah',ch:3,t:'OT'},
{id:'HAG',ru:'Аггей',en:'Haggai',ch:2,t:'OT'},{id:'ZEC',ru:'Захария',en:'Zechariah',ch:14,t:'OT'},
{id:'MAL',ru:'Малахия',en:'Malachi',ch:4,t:'OT'},
{id:'MAT',ru:'Матфей',en:'Matthew',ch:28,t:'NT'},{id:'MRK',ru:'Марк',en:'Mark',ch:16,t:'NT'},
{id:'LUK',ru:'Лука',en:'Luke',ch:24,t:'NT'},{id:'JHN',ru:'Иоанн',en:'John',ch:21,t:'NT'},
{id:'ACT',ru:'Деяния',en:'Acts',ch:28,t:'NT'},{id:'JAS',ru:'Иаков',en:'James',ch:5,t:'NT'},
{id:'1PE',ru:'1 Петра',en:'1 Peter',ch:5,t:'NT'},{id:'2PE',ru:'2 Петра',en:'2 Peter',ch:3,t:'NT'},
{id:'1JN',ru:'1 Иоанна',en:'1 John',ch:5,t:'NT'},{id:'2JN',ru:'2 Иоанна',en:'2 John',ch:1,t:'NT'},
{id:'3JN',ru:'3 Иоанна',en:'3 John',ch:1,t:'NT'},{id:'JUD',ru:'Иуда',en:'Jude',ch:1,t:'NT'},
{id:'ROM',ru:'Римлянам',en:'Romans',ch:16,t:'NT'},{id:'1CO',ru:'1 Коринфянам',en:'1 Corinthians',ch:16,t:'NT'},
{id:'2CO',ru:'2 Коринфянам',en:'2 Corinthians',ch:13,t:'NT'},{id:'GAL',ru:'Галатам',en:'Galatians',ch:6,t:'NT'},
{id:'EPH',ru:'Ефесянам',en:'Ephesians',ch:6,t:'NT'},{id:'PHP',ru:'Филиппийцам',en:'Philippians',ch:4,t:'NT'},
{id:'COL',ru:'Колоссянам',en:'Colossians',ch:4,t:'NT'},{id:'1TH',ru:'1 Фессалоникийцам',en:'1 Thessalonians',ch:5,t:'NT'},
{id:'2TH',ru:'2 Фессалоникийцам',en:'2 Thessalonians',ch:3,t:'NT'},{id:'1TI',ru:'1 Тимофею',en:'1 Timothy',ch:6,t:'NT'},
{id:'2TI',ru:'2 Тимофею',en:'2 Timothy',ch:4,t:'NT'},{id:'TIT',ru:'Титу',en:'Titus',ch:3,t:'NT'},
{id:'PHM',ru:'Филимону',en:'Philemon',ch:1,t:'NT'},{id:'HEB',ru:'Евреям',en:'Hebrews',ch:13,t:'NT'},
{id:'REV',ru:'Откровение',en:'Revelation',ch:22,t:'NT'}
];

/* ===== СТЕЙТ ===== */
var state={tab:'home',lang:'ru',story:{i:0,score:0,outcome:null,finished:false},qa:null,fMap:'all',fSaint:'all',diary:[],bBook:'LUK',bCh:1,bTxt:null,bLoad:false,week:'',deeds:{},fly:null};
try{state.diary=JSON.parse(localStorage.getItem('put_diary')||'[]');}catch(e){}

/* ===== ТЕМЫ, КРЕСТ, ЯЗЫК ===== */
var T_KEY='put_th',L_KEY='put_lang',C_KEY='put_cross',crossIdx=0;
var THEMES=['sky','cream','sepia','forest','night','dark'];
function setTheme(th){
  if(THEMES.indexOf(th)<0)th='sky';
  document.documentElement.setAttribute('data-theme',th);
  try{localStorage.setItem(T_KEY,th);}catch(e){}
  var b=document.querySelectorAll('[data-th]');
  for(var i=0;i<b.length;i++)b[i].classList.toggle('on',b[i].getAttribute('data-th')===th);
}
function setLang(l){
  if(l!=='ru'&&l!=='en')l='ru';
  state.lang=l;document.documentElement.setAttribute('lang',l);
  try{localStorage.setItem(L_KEY,l);}catch(e){}
  var b=document.getElementById('lang-btn');if(b)b.textContent=l==='ru'?'EN':'RU';
}
function setCross(i){
  crossIdx=((i%CROSSES.length)+CROSSES.length)%CROSSES.length;
  var s=document.getElementById('cross-sym');
  if(s)s.textContent=CROSSES[crossIdx].s;
  try{localStorage.setItem(C_KEY,String(crossIdx));}catch(e){}
}

function T(){return TXT[state.lang];}
function E(s){return String(s).replace(/[&<>"']/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];});}
function weekKey(){var d=new Date();d.setHours(0,0,0,0);d.setDate(d.getDate()+4-(d.getDay()||7));var ys=new Date(d.getFullYear(),0,1);var wk=Math.ceil((((d-ys)/86400000)+1)/7);return d.getFullYear()+'-W'+(wk<10?'0'+wk:wk);}
function seedShuffle(a,s){var c=a.slice(),x=s||1;for(var i=c.length-1;i>0;i--){x=(x*9301+49297)%233280;var j=Math.floor((x/233280)*(i+1));var t=c[i];c[i]=c[j];c[j]=t;}return c;}
function weekDeeds(){var w=weekKey();var s=0;for(var i=0;i<w.length;i++)s=s*31+w.charCodeAt(i);return seedShuffle(DEEDS,s).slice(0,7);}
function refreshWeek(){var w=weekKey();if(state.week!==w){state.week=w;try{state.deeds=JSON.parse(localStorage.getItem('put_deeds_'+w)||'{}');}catch(e){state.deeds={};}}}
state.week=weekKey();
try{state.deeds=JSON.parse(localStorage.getItem('put_deeds_'+state.week)||'{}');}catch(e){}

var TABS=['home','story','bible','prayers','tips','sins','saints','qa','map','deeds','diary'];

/* ===== ХЛЕБНЫЕ КРОШКИ ===== */
function crumbs(items){
  var h='<nav class="crumbs"><a href="#home">'+E(T().bcHome)+'</a>';
  items.forEach(function(it,i){
    h+='<span class="sep">›</span>';
    if(i===items.length-1)h+='<span class="cur">'+E(it)+'</span>';
    else h+='<a href="#'+it.tab+'">'+E(it)+'</a>';
  });
  return h+'</nav>';
}

/* ===== РЕНДЕРЫ ===== */
function rNav(){var n=T().nav;return TABS.map(function(id){return '<a href="#'+id+'" data-tab="'+id+'"'+(state.tab===id?' class="active"':'')+'>'+E(n[id])+'</a>';}).join('');}

function rFooter(){
  var f=T().footer;
  return '<p>'+E(f[0])+'</p><p style="margin:14px 0;"><a class="btn support" href="https://www.donationalerts.com/r/karabaevvv" target="_blank" rel="noopener">'+E(T().support)+'</a></p><p><a href="#privacy">'+E(f[1])+'</a> · <a href="#404">'+E(f[2])+'</a></p><p style="margin-top:6px;font-size:.78rem">'+E(f[3])+'</p>';
}

function rHome(){
  var H=T().home;
  var cards=['story','bible','prayers','tips','sins','saints','qa','map','deeds','diary'];
  return '<section class="hero"><div class="sec-title">'+E(H.k)+'</div><h1>'+E(H.t)+'</h1><p>'+E(H.s)+'</p></section><div class="sec-title">'+E(T().nav.home)+'</div><div class="grid">'+cards.map(function(id){
    var c=H.cards[id];
    return '<article class="card click" data-tab="'+id+'"><span class="ic">'+c[0]+'</span><h3>'+E(c[1])+'</h3><p>'+E(c[2])+'</p></article>';
  }).join('')+'</div>';
}

function rStory(){
  var s=STORY[state.lang],sc=state.story,S=T().story;
  var c=crumbs([{label:S.crumb1,tab:'story'},{label:S.crumb2}]);
  if(sc.finished){
    return c+'<div class="scene" style="text-align:center"><div class="sec-title">'+E(S.fin)+'</div><h2>'+E(s.fin.title)+'</h2><p style="font-size:2rem;color:var(--gold);font-family:\'Cormorant Garamond\',serif">'+(sc.score>0?'+'+sc.score:sc.score)+'</p><p style="color:var(--soft)">'+E(S.score)+'</p><p style="font-style:italic">'+E(s.fin.refl)+'</p><p style="color:var(--gold)">'+E(s.fin.verse)+'</p><div style="display:flex;gap:8px;justify-content:center;margin-top:20px;flex-wrap:wrap"><button type="button" class="btn" data-act="restart">'+E(S.again)+'</button><button type="button" class="btn ghost" data-tab="bible">'+E(S.crumb1)+' →</button></div></div>';
  }
  var scene=s.scenes[sc.i];
  var dots=s.scenes.map(function(_,i){return '<div style="width:8px;height:8px;border-radius:50%;background:'+(i<sc.i?'var(--gold-s)':i===sc.i?'var(--gold)':'var(--bg-2)')+'"></div>';}).join('');
  var body=sc.outcome?'<div class="outcome">'+E(sc.outcome)+'</div><div style="text-align:right"><button type="button" class="btn" data-act="next">'+E(S.next)+'</button></div>':'<div>'+scene.c.map(function(o,i){return '<button type="button" class="choice" data-choice="'+i+'">'+E(o.t)+'</button>';}).join('')+'</div>';
  return c+'<div style="max-width:700px;margin:0 auto"><div class="sec-title">'+E(s.sub)+'</div><h2 style="text-align:center">'+E(s.title)+'</h2><div style="display:flex;gap:6px;justify-content:center;margin:12px 0 20px">'+dots+'</div><div class="scene"><p class="scene-txt">'+(sc.i===0?E(s.intro)+'<br><br>':'')+E(scene.t)+'</p>'+body+'</div><p style="text-align:center;color:var(--soft);margin-top:14px">'+(sc.i+1)+' '+E(S.of)+' '+s.scenes.length+'</p></div>';
}

function rBible(){
  var B=T().bible;
  var cur=BOOKS.filter(function(b){return b.id===state.bBook;})[0]||BOOKS[0];
  var bo='';
  [['OT',B.ot],['NT',B.nt]].forEach(function(p){
    bo+='<optgroup label="'+p[1]+'">';
    BOOKS.filter(function(b){return b.t===p[0];}).forEach(function(b){bo+='<option value="'+b.id+'"'+(state.bBook===b.id?' selected':'')+'>'+E(b[state.lang])+'</option>';});
    bo+='</optgroup>';
  });
  var co='';for(var i=1;i<=cur.ch;i++)co+='<option value="'+i+'"'+(state.bCh===i?' selected':'')+'>'+E(B.ch)+' '+i+'</option>';
  var txt='';
  if(state.bLoad)txt='<div class="loading">'+E(B.loading)+'</div>';
  else if(state.bTxt)txt='<div class="b-text">'+state.bTxt+'</div>';
  else txt='<p style="color:var(--soft)">'+E(B.pick)+'</p>';
  return crumbs([{label:B.title,tab:'bible'}])+'<section class="hero" style="padding:16px 0"><h1>'+E(B.title)+'</h1><p>'+E(B.sub)+'</p></section><div class="bible-box"><div class="sel-row"><select id="bBook">'+bo+'</select><select id="bCh">'+co+'</select><button type="button" class="btn" id="bLoad">'+E(B.refresh)+'</button></div><div id="bContent">'+txt+'</div><div style="display:flex;justify-content:space-between;margin-top:14px;flex-wrap:wrap;gap:8px"><button type="button" class="btn ghost small" data-bnav="prev">'+E(B.prev)+'</button><button type="button" class="btn ghost small" data-bnav="next">'+E(B.next)+'</button></div></div>';
}

function rPrayers(){
  var P=T().prayers;
  var h=crumbs([{label:P.title,tab:'prayers'}])+'<section class="hero" style="padding:16px 0"><h1>'+E(P.title)+'</h1><p>'+E(P.sub)+'</p></section>';
  PRAYERS[state.lang].forEach(function(p){h+='<div class="prayer"><h3>'+E(p.title)+'</h3><div class="txt">'+E(p.txt)+'</div><div class="note">'+E(p.note)+'</div></div>';});
  h+='<p style="color:var(--soft);margin-top:14px;font-size:.85rem">'+E(P.note)+'</p>';
  return h;
}

function rTips(){
  var P=T().tips;
  var h=crumbs([{label:P.title,tab:'tips'}])+'<section class="hero" style="padding:16px 0"><h1>'+E(P.title)+'</h1><p>'+E(P.sub)+'</p></section>';
  TIPS[state.lang].forEach(function(t){h+='<div class="tip"><div class="em">'+t.em+'</div><div><h4>'+E(t.title)+'</h4><p>'+E(t.txt)+'</p></div></div>';});
  return h;
}

function rSins(){
  var S=T().sins;
  var h=crumbs([{label:S.title,tab:'sins'}])+'<section class="hero" style="padding:16px 0"><h1>'+E(S.title)+'</h1><p>'+E(S.sub)+'</p></section>';
  h+='<div class="callout"><p style="margin:0">'+E(S.disc)+'</p></div>';
  h+='<div class="sec-title">'+E(S.deadly)+'</div><p style="color:var(--soft);margin-bottom:12px">'+E(S.deadlyIntro)+'</p>';
  DEADLY[state.lang].forEach(function(d){h+='<div class="d-sin"><div class="ic">'+d.ic+'</div><div><h4>'+E(d.t)+' → <span style="color:var(--green)">'+E(d.v)+'</span></h4><p>'+E(d.d)+'</p></div></div>';});
  h+='<div class="sec-title">'+E(S.principles)+'</div>';
  PRINCIPLES[state.lang].forEach(function(p){h+='<div class="principle"><h4>'+E(p.title)+'</h4><p>'+E(p.txt)+'</p><p style="color:var(--gold);font-style:italic;margin-top:4px;font-size:.85rem">'+E(p.verse)+'</p></div>';});
  h+='<div class="sec-title">'+E(S.lust)+'</div><p style="color:var(--soft);margin-bottom:12px">'+E(S.lustIntro)+'</p>';
  LUST[state.lang].forEach(function(s,i){h+='<div class="step"><div class="n">'+(i+1)+'</div><div><h4>'+E(s.title)+'</h4><p>'+E(s.txt)+'</p></div></div>';});
  h+='<div class="sec-title">'+E(S.others)+'</div>';
  OTHERS[state.lang].forEach(function(p){h+='<div class="principle"><h4>'+E(p.title)+'</h4><p>'+E(p.txt)+'</p></div>';});
  h+='<div class="sec-title">'+E(S.today)+'</div>';
  CHECKLIST[state.lang].forEach(function(c){h+='<div class="principle" style="padding-left:30px;position:relative"><span style="position:absolute;left:10px;top:12px;color:var(--gold)">☐</span><p style="margin:0">'+E(c)+'</p></div>';});
  h+='<div class="sec-title">'+E(S.help)+'</div><div class="callout warn"><h3 style="margin-top:0">'+E(S.helpTitle)+'</h3><ul style="padding-left:18px;margin:0">';
  HELP[state.lang].forEach(function(x){h+='<li style="color:var(--soft);margin-bottom:4px">'+E(x)+'</li>';});
  h+='</ul></div><div class="sec-title">'+E(S.readings)+'</div><ul style="color:var(--soft);padding-left:18px">';
  READINGS[state.lang].forEach(function(x){h+='<li>'+E(x)+'</li>';});
  h+='</ul><p style="color:var(--soft);margin-top:14px;font-size:.85rem">'+E(S.note)+'</p>';
  return h;
}

function rSaints(){
  var S=T().saints;
  var filters=['all','svyatitel','prepodobny','blazhennaya','muchenik','apostol'];
  var list=SAINTS[state.lang].filter(function(s){return state.fSaint==='all'||s.rk===state.fSaint;});
  var h=crumbs([{label:S.title,tab:'saints'}])+'<section class="hero" style="padding:16px 0"><h1>'+E(S.title)+'</h1><p>'+E(S.sub)+'</p></section><div class="filters">'+filters.map(function(id){return '<button type="button" class="chip '+(state.fSaint===id?'on':'')+'" data-sf="'+id+'">'+E(S[id]||id)+'</button>';}).join('')+'</div>';
  h+='<div class="grid">';
  list.forEach(function(s){
    h+='<div class="card">'+(s.img?'<img src="'+s.img+'" alt="'+E(s.n)+'" class="saint-img" loading="lazy" onerror="this.style.display=\'none\'">':'')+'<div style="display:flex;gap:6px;align-items:baseline;flex-wrap:wrap;margin-bottom:4px"><span class="rank">'+E(s.r)+'</span><span class="years">'+E(s.y)+'</span></div><h3>'+E(s.n)+'</h3><p style="font-size:.9rem;margin-bottom:6px">'+E(s.sh)+'</p><div class="smeta"><div><b>'+E(S.relics)+':</b> '+E(s.rel)+'</div><div><b>'+E(S.mem)+':</b> '+E(s.mem)+'</div><div><b>'+E(S.helpW)+':</b> '+E(s.help)+'</div></div><div style="margin-top:10px"><button type="button" class="btn ghost small" data-saint-map="'+s.lat+','+s.lng+'" data-saint-name="'+E(s.n)+'">'+E(S.showMap)+'</button></div></div>';
  });
  h+='</div>';
  return h;
}

function rQA(){
  var Q=T().qa;
  var h=crumbs([{label:Q.title,tab:'qa'}])+'<section class="hero" style="padding:16px 0"><h1>'+E(Q.title)+'</h1><p>'+E(Q.sub)+'</p></section>';
  QUESTIONS[state.lang].forEach(function(it,i){
    var open=state.qa===i;
    h+='<div class="qa-item'+(open?' open':'')+'"><button type="button" class="q" data-qa="'+i+'">'+E(it.q)+'</button><div class="a"><p>'+E(it.a)+'</p></div></div>';
  });
  return h;
}

function rMap(){
  var M=T().map;
  var filters=['all','trad','athos','world'];
  var list=PLACES.filter(function(p){return state.fMap==='all'||p.type===state.fMap;});
  return crumbs([{label:M.title,tab:'map'}])+'<section class="hero" style="padding:16px 0"><h1>'+E(M.title)+'</h1><p>'+E(M.sub)+'</p></section><div id="map"></div><div class="filters">'+filters.map(function(id){return '<button type="button" class="chip '+(state.fMap===id?'on':'')+'" data-mf="'+id+'">'+E(M[id]||id)+'</button>';}).join('')+'</div><div class="grid">'+list.map(function(p){return '<div class="card"><h3>'+E(p.name[state.lang])+'</h3><p style="color:var(--soft);font-size:.9rem;margin-bottom:8px"><strong>'+E(p.city[state.lang])+'</strong><br>'+E(p.format[state.lang])+'</p><button type="button" class="btn ghost small" data-maps-lat="'+p.lat+'" data-maps-lng="'+p.lng+'">'+E(M.route)+'</button></div>';}).join('')+'</div>';
}

function rDeeds(){
  refreshWeek();
  var D=T().deeds;
  var ds=weekDeeds();
  var done=ds.filter(function(d){return state.deeds[d.id];}).length;
  var pct=Math.round(done/ds.length*100);
  var h=crumbs([{label:D.title,tab:'deeds'}])+'<section class="hero" style="padding:16px 0"><span style="display:inline-block;background:var(--blue-s);color:var(--blue);padding:3px 10px;border-radius:999px;font-size:.78rem;font-weight:600;margin-bottom:8px">'+E(D.week)+' · '+state.week+'</span><h1>'+E(D.title)+'</h1><p>'+E(D.sub)+'</p></section><div class="bar"><div style="width:'+pct+'%"></div></div><p style="text-align:center;color:var(--soft);margin-bottom:14px">'+done+' '+E(D.of)+' '+ds.length+' · '+pct+'%</p>';
  ds.forEach(function(d){
    var ck=state.deeds[d.id],info=d[state.lang];
    h+='<label class="deed'+(ck?' done':'')+'"><input type="checkbox" data-deed="'+d.id+'"'+(ck?' checked':'')+'><span class="deed-txt"><strong>'+E(info[0])+'</strong><span>'+E(info[1])+'</span></span></label>';
  });
  if(done===ds.length)h+='<div class="card" style="text-align:center;border-color:var(--green);margin-top:16px"><h3>'+E(D.done)+'</h3></div>';
  return h;
}

function rDiary(){
  var D=T().diary;
  var h=crumbs([{label:D.title,tab:'diary'}])+'<section class="hero" style="padding:16px 0"><h1>'+E(D.title)+'</h1><p>'+E(D.sub)+'</p></section><textarea id="dIn" placeholder="'+E(D.ph)+'"></textarea><div style="text-align:right;margin-top:8px"><button type="button" class="btn" data-act="saveDiary">'+E(D.save)+'</button></div><div class="sec-title">'+E(D.notes)+'</div>';
  if(state.diary.length===0)h+='<p style="color:var(--soft)">'+E(D.empty)+'</p>';
  else state.diary.slice().reverse().forEach(function(e){h+='<div class="entry"><div class="meta">'+E(e.date)+'</div><div>'+E(e.text).replace(/\n/g,'<br>')+'</div></div>';});
  return h;
}

function r404(){
  var N=T().nf;
  return crumbs([{label:N.title}])+'<div class="notfound" style="text-align:center"><div style="font-family:\'Cormorant Garamond\',serif;font-size:6rem;line-height:1;color:var(--gold-s)">404</div><h1>'+E(N.title)+'</h1><p style="color:var(--soft)">'+E(N.sub)+'</p><p style="margin-top:20px"><a class="btn" href="#home">'+E(N.home)+'</a></p></div>';
}

function rPrivacy(){
  var P=T().privacy;
  return crumbs([{label:P.title}])+'<div class="policy"><h2>'+E(P.title)+'</h2><p>'+E(P.intro)+'</p><h3>1. '+E(P.l1)+'</h3><ul style="padding-left:18px;color:var(--soft)"><li>'+E(P.l2)+'</li><li>'+E(P.l3)+'</li><li>'+E(P.l4)+'</li></ul><h3 style="margin-top:14px">2. '+E(P.l1)+'</h3><p style="color:var(--soft)">Никак.</p></div>';
}

/* ===== КАРТА ===== */
var lmap=null;
function openMaps(lat,lng){window.open('https://www.google.com/maps/dir/?api=1&destination='+lat+','+lng,'_blank','noopener');}
function flyTo(lat,lng,html){
  if(!lmap)return;
  lmap.flyTo([lat,lng],13,{duration:1.4});
  setTimeout(function(){L.popup().setLatLng([lat,lng]).setContent(html).openOn(lmap);},800);
}
function initMap(){
  var el=document.getElementById('map');
  if(!el||!window.L)return;
  if(lmap){try{lmap.remove();}catch(e){}lmap=null;}
  lmap=L.map('map').setView([40,20],2);
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{attribution:'© OpenStreetMap',maxZoom:18}).addTo(lmap);
  var M=T().map;
  var list=PLACES.filter(function(p){return state.fMap==='all'||p.type===state.fMap;});
  var bounds=[];
  list.forEach(function(p){
    var html='<div style="font-family:Inter,sans-serif;min-width:160px"><strong>'+E(p.name[state.lang])+'</strong><br>'+E(p.city[state.lang])+'<br><em>'+E(p.format[state.lang])+'</em><br><button type="button" data-maps-lat="'+p.lat+'" data-maps-lng="'+p.lng+'" style="margin-top:6px;padding:5px 10px;border-radius:6px;background:#2f4a6b;color:#fff;border:none;cursor:pointer;font:inherit;font-size:.8rem">'+E(M.route)+'</button></div>';
    var m=L.marker([p.lat,p.lng]).addTo(lmap);
    m.bindPopup(html);
    m.on('popupopen',function(e){
      var btn=e.popup.getElement().querySelector('[data-maps-lat]');
      if(btn){L.DomEvent.disableClickPropagation(btn);btn.addEventListener('click',function(ev){ev.preventDefault();ev.stopPropagation();openMaps(btn.getAttribute('data-maps-lat'),btn.getAttribute('data-maps-lng'));});}
    });
    bounds.push([p.lat,p.lng]);
  });
  if(bounds.length)lmap.fitBounds(bounds,{padding:[30,30]});
}

/* ===== БИБЛИЯ ===== */
function loadChapter(book,ch){
  state.bLoad=true;state.bTxt=null;render();
  var tr=state.lang==='en'?'web':'synodal';
  fetch('https://bible-api.com/data/'+tr+'/'+book+'/'+ch)
    .then(function(r){if(!r.ok)throw new Error('HTTP '+r.status);return r.json();})
    .then(function(d){
      var v=d.verses||d;
      if(!Array.isArray(v)||!v.length)throw new Error('Empty');
      state.bTxt=v.map(function(x){return '<span class="v">'+(x.verse||'')+'</span>'+E(String(x.text||'').replace(/\n/g,' ').trim());}).join(' ');
      state.bLoad=false;render();
    })
    .catch(function(err){state.bLoad=false;state.bTxt='<p style="color:var(--soft)">'+E(T().bible.fail)+' ('+E(err.message)+')</p>';render();});
}
function navChapter(dir){
  var idx=-1;for(var i=0;i<BOOKS.length;i++)if(BOOKS[i].id===state.bBook){idx=i;break;}
  if(idx<0)idx=0;
  var cur=BOOKS[idx];
  if(dir==='prev'){if(state.bCh>1)state.bCh--;else if(idx>0){state.bBook=BOOKS[idx-1].id;state.bCh=BOOKS[idx-1].ch;}else return;}
  else{if(state.bCh<cur.ch)state.bCh++;else if(idx<BOOKS.length-1){state.bBook=BOOKS[idx+1].id;state.bCh=1;}else return;}
  loadChapter(state.bBook,state.bCh);
}

/* ===== ГЛАВНЫЙ РЕНДЕР ===== */
var prevTab=null;
function render(){
  refreshWeek();
  document.getElementById('nav').innerHTML=rNav();
  var app=document.getElementById('app');
  var map={home:rHome,story:rStory,bible:rBible,prayers:rPrayers,tips:rTips,sins:rSins,saints:rSaints,qa:rQA,map:rMap,deeds:rDeeds,diary:rDiary,privacy:rPrivacy,'404':r404};
  app.innerHTML=(map[state.tab]||r404)();
  document.getElementById('footer').innerHTML=rFooter();
  if(prevTab!==state.tab){window.scrollTo({top:0,behavior:'smooth'});prevTab=state.tab;}
  if(state.tab==='map'){setTimeout(function(){initMap();if(state.fly){var p=state.fly;state.fly=null;setTimeout(function(){var M=T().map;var html='<div style="font-family:Inter,sans-serif;min-width:160px"><strong>'+E(p.name)+'</strong><br><button type="button" data-maps-lat="'+p.lat+'" data-maps-lng="'+p.lng+'" style="margin-top:6px;padding:5px 10px;border-radius:6px;background:#2f4a6b;color:#fff;border:none;cursor:pointer;font:inherit;font-size:.8rem">'+E(M.route)+'</button></div>';flyTo(p.lat,p.lng,html);},100);}},50);}
  if(state.tab==='bible'&&!state.bTxt&&!state.bLoad){setTimeout(function(){loadChapter(state.bBook,state.bCh);},100);}
}
function go(tab){state.tab=tab;try{history.replaceState(null,'','#'+tab);}catch(e){}render();}

/* ===== СОБЫТИЯ ===== */
document.addEventListener('click',function(e){
  if(e.target.closest('#cross-btn')){e.preventDefault();e.stopPropagation();setCross(crossIdx+1);return;}
  if(e.target.id==='lang-btn'){e.preventDefault();e.stopPropagation();setLang(state.lang==='ru'?'en':'ru');state.bTxt=null;render();return;}
  var th=e.target.closest('[data-th]');if(th){e.preventDefault();e.stopPropagation();setTheme(th.getAttribute('data-th'));return;}
  var tab=e.target.closest('[data-tab]');if(tab){e.preventDefault();e.stopPropagation();go(tab.getAttribute('data-tab'));return;}
  var sf=e.target.closest('[data-sf]');if(sf){e.preventDefault();e.stopPropagation();state.fSaint=sf.getAttribute('data-sf');render();return;}
  var mf=e.target.closest('[data-mf]');if(mf){e.preventDefault();e.stopPropagation();state.fMap=mf.getAttribute('data-mf');render();return;}
  var sm=e.target.closest('[data-saint-map]');if(sm){e.preventDefault();e.stopPropagation();var p=sm.getAttribute('data-saint-map').split(',');state.fly={lat:parseFloat(p[0]),lng:parseFloat(p[1]),name:sm.getAttribute('data-saint-name')||''};go('map');return;}
  var mb=e.target.closest('[data-maps-lat]');
  if(mb){e.preventDefault();e.stopPropagation();var lat=parseFloat(mb.getAttribute('data-maps-lat')),lng=parseFloat(mb.getAttribute('data-maps-lng'));var M=T().map;var html='<div style="font-family:Inter,sans-serif;min-width:160px"><button type="button" data-maps-lat="'+lat+'" data-maps-lng="'+lng+'" style="padding:5px 10px;border-radius:6px;background:#2f4a6b;color:#fff;border:none;cursor:pointer;font:inherit;font-size:.8rem">'+E(M.route)+'</button></div>';flyTo(lat,lng,html);setTimeout(function(){window.scrollTo({top:0,behavior:'smooth'});},1200);return;}
  var bnav=e.target.closest('[data-bnav]');if(bnav){e.preventDefault();e.stopPropagation();navChapter(bnav.getAttribute('data-bnav'));return;}
  var ch=e.target.closest('[data-choice]');
  if(ch){e.preventDefault();e.stopPropagation();var i=parseInt(ch.getAttribute('data-choice'),10);var sc=STORY[state.lang].scenes[state.story.i];var c=sc.c[i];state.story.score+=c.s;state.story.outcome=c.o;render();return;}
  if(e.target.closest('[data-act="next"]')){e.preventDefault();e.stopPropagation();state.story.outcome=null;state.story.i++;if(state.story.i>=STORY[state.lang].scenes.length)state.story.finished=true;render();return;}
  if(e.target.closest('[data-act="restart"]')){e.preventDefault();e.stopPropagation();state.story={i:0,score:0,outcome:null,finished:false};render();return;}
  var qa=e.target.closest('[data-qa]');
  if(qa){e.preventDefault();e.stopPropagation();var qi=parseInt(qa.getAttribute('data-qa'),10);if(!isNaN(qi)){state.qa=(state.qa===qi)?null:qi;render();}return;}
  if(e.target.closest('[data-act="saveDiary"]')){
    e.preventDefault();e.stopPropagation();
    var ta=document.getElementById('dIn');var txt=ta?ta.value.trim():'';if(!txt)return;
    var now=new Date(),d=now.getDate()+'.'+(now.getMonth()+1)+'.'+now.getFullYear();
    state.diary.push({date:d,text:txt});
    try{localStorage.setItem('put_diary',JSON.stringify(state.diary));}catch(err){}
    render();return;
  }
  if(e.target.id==='bLoad'){e.preventDefault();loadChapter(state.bBook,state.bCh);return;}
});

document.addEventListener('change',function(e){
  if(e.target.id==='bBook'){state.bBook=e.target.value;state.bCh=1;state.bTxt=null;loadChapter(state.bBook,1);return;}
  if(e.target.id==='bCh'){state.bCh=parseInt(e.target.value,10);loadChapter(state.bBook,state.bCh);return;}
  var cb=e.target.closest('[data-deed]');
  if(cb){var id=cb.getAttribute('data-deed');if(cb.checked)state.deeds[id]=true;else delete state.deeds[id];try{localStorage.setItem('put_deeds_'+state.week,JSON.stringify(state.deeds));}catch(err){}render();}
});

window.addEventListener('hashchange',function(){
  var tab=location.hash.replace('#','');
  if(TABS.indexOf(tab)!==-1)state.tab=tab;
  else if(tab==='privacy')state.tab='privacy';
  else state.tab='404';
  render();
});

/* ===== СТАРТ ===== */
try{
  var th='sky';try{th=localStorage.getItem(T_KEY)||'sky';}catch(e){}
  setTheme(th);
  var lg='ru';try{lg=localStorage.getItem(L_KEY)||'ru';}catch(e){}
  setLang(lg);
  var ci=0;try{ci=parseInt(localStorage.getItem(C_KEY)||'0',10);}catch(e){}
  if(isNaN(ci))ci=0;
  setCross(ci);
  var init=location.hash.replace('#','')||'home';
  if(TABS.indexOf(init)!==-1)state.tab=init;
  else if(init==='privacy')state.tab='privacy';
  else state.tab='404';
  render();
}catch(err){
  document.getElementById('app').innerHTML='<div class="err"><b>Ошибка запуска:</b>\n\n'+(err&&err.stack?err.stack:err)+'</div>';
}

})();
</script>
</body>
</html>
