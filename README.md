<!DOCTYPE html>
<html lang="te">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080f0d">
<title>తెలుగు క్రైస్తవ కీర్తనలు</title>
<style>
:root{--bg:#080f0d;--panel:#101c18;--panel2:#172820;--panel3:#20382c;--green:#55c58d;--gold:#e6c77d;--text:#f3f6f3;--muted:#a1b2a8;--line:rgba(225,245,232,.11);--shadow:0 18px 45px rgba(0,0,0,.28)}
*{box-sizing:border-box}html{scroll-behavior:smooth}
body{margin:0;min-height:100vh;color:var(--text);font-family:"Noto Sans Telugu",sans-serif;background:radial-gradient(ellipse at 10% 0%,rgba(48,125,83,.20),transparent 38%),radial-gradient(ellipse at 100% 100%,rgba(34,89,62,.16),transparent 36%),var(--bg)}
button{font:inherit}.app{width:min(760px,100%);margin:auto;padding:28px 18px 42px}
.brand{text-align:center;margin:8px 0 34px}.brand.home-only{}.brand h1{margin:0;color:var(--gold);font-size:clamp(24px,5vw,34px);font-weight:800}.brand-line{width:52px;height:3px;border-radius:10px;background:var(--green);margin:14px auto 0}
.page{animation:pageIn .28s ease both}.hidden{display:none!important}body.subpage .brand,body.subpage .footer{display:none}.home-title{text-align:center;margin:28px 0 24px;color:#dce9e1;font-size:20px;font-weight:600}
.choices{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.choice{min-height:165px;padding:24px 16px;border:1px solid var(--line);border-radius:19px;color:var(--text);text-align:center;cursor:pointer;background:linear-gradient(145deg,rgba(29,57,43,.98),rgba(15,29,23,.98));box-shadow:var(--shadow);transition:transform .2s,border-color .2s}
.choice:hover,.choice:focus-visible{transform:translateY(-4px);border-color:rgba(85,197,141,.65);outline:none}.choice-icon{display:block;font-size:30px;margin-bottom:13px}.choice strong{display:block;color:var(--gold);font-size:18px;font-weight:700}
.panel{padding:20px;border:1px solid var(--line);border-radius:19px;background:rgba(16,28,24,.96);box-shadow:var(--shadow)}
.page-head{display:flex;align-items:center;gap:13px;margin-bottom:19px}.back{padding:9px 13px;border:1px solid var(--line);border-radius:10px;background:var(--panel3);color:var(--text);cursor:pointer}.back:hover{border-color:var(--green)}
.page-head h2{margin:0;color:var(--gold);font-size:19px;font-weight:700}
.song-list{list-style:none;margin:0;padding:0;display:grid;gap:9px}
.song-item{display:flex;align-items:center;justify-content:space-between;gap:12px;min-height:53px;padding:12px 15px;border:1px solid var(--line);border-radius:12px;background:var(--panel2);cursor:pointer;transition:transform .16s,border-color .16s,background .16s}
.song-item:hover,.song-item:focus-visible{transform:translateX(3px);border-color:rgba(85,197,141,.55);background:var(--panel3);outline:none}.song-name{font-size:16px;line-height:1.7}.song-arrow{color:var(--green);font-size:20px}
.letters{display:grid;grid-template-columns:repeat(6,minmax(0,1fr));gap:9px}.letter{min-height:49px;border:1px solid var(--line);border-radius:11px;background:var(--panel2);color:var(--text);font-size:19px;font-weight:600;cursor:pointer;transition:.17s}
.letter:hover,.letter:focus-visible{background:var(--green);color:#07150e;border-color:var(--green);transform:translateY(-2px);outline:none}
.empty{padding:23px 12px;text-align:center;color:var(--muted);border:1px dashed var(--line);border-radius:12px;list-style:none}
.lyrics-title{margin:0 0 17px;padding-bottom:13px;border-bottom:1px solid var(--line);color:var(--gold);font-size:21px}.lyrics{white-space:pre-wrap;line-height:2.05;font-size:18px;color:#eaf1ec}
.tools{display:flex;gap:10px;flex-wrap:wrap;margin-top:21px}.action{padding:10px 15px;border:0;border-radius:10px;background:var(--green);color:#07150e;font-weight:700;cursor:pointer}.action.secondary{background:var(--panel3);color:var(--text);border:1px solid var(--line)}
.footer{text-align:center;color:#71877b;font-size:12px;margin-top:27px}
@keyframes pageIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
@media(max-width:560px){.app{padding:22px 13px 34px}.brand{margin-bottom:27px}.choices{grid-template-columns:1fr;gap:12px}.choice{min-height:120px;padding:18px}.choice-icon{font-size:26px;margin-bottom:8px}.panel{padding:15px}.letters{grid-template-columns:repeat(5,minmax(0,1fr));gap:8px}.letter{min-height:47px;font-size:18px}.page-head{gap:10px}.page-head h2{font-size:17px}.lyrics{font-size:17px}}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation-duration:.01ms!important;transition-duration:.01ms!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<main class="app">
<header class="brand"><h1>తెలుగు క్రైస్తవ కీర్తనలు</h1><div class="brand-line"></div></header>
<section id="home" class="page">
<h2 class="home-title">కీర్తనలను ఎంచుకోండి</h2>
<div class="choices">
<button class="choice" type="button" onclick="openPage('numberPage')"><span class="choice-icon">🔢</span><strong>పాట సంఖ్య ద్వారా</strong></button>
<button class="choice" type="button" onclick="openPage('letterPage')"><span class="choice-icon">🔤</span><strong>పాట మొదటి అక్షరం ద్వారా</strong></button>
</div></section>
<section id="numberPage" class="panel page hidden"><div class="page-head"><button class="back" onclick="goHome()">← వెనుకకు</button></div><ul id="numberResults" class="song-list"></ul></section>
<section id="letterPage" class="panel page hidden"><div class="page-head"><button class="back" onclick="goHome()">← వెనుకకు</button></div><div id="letterButtons" class="letters"></div></section>
<section id="letterSongsPage" class="panel page hidden"><div class="page-head"><button class="back" onclick="openPage('letterPage')">← వెనుకకు</button></div><ul id="letterResults" class="song-list"></ul></section>
<section id="lyricsPanel" class="panel page hidden"><div class="page-head"><button class="back" onclick="goBackFromLyrics()">← వెనుకకు</button></div><h2 id="songTitle" class="lyrics-title"></h2><div id="songLyrics" class="lyrics"></div><div class="tools"><button class="action" onclick="copyLyrics()">కీర్తన కాపీ చేయండి</button><button class="action secondary" onclick="shareLyrics()">షేర్ చేయండి</button></div></section>
<footer class="footer">తెలుగు క్రైస్తవ కీర్తనలు</footer>
</main>
<script>
const songs = [
      { id: 23, title: "నీతిగల యెహోవా", lyrics: `నీతిగల యెహోవా స్తుతి మీ – ఆత్మతో నర్పించుడి
మీ ఆత్మతో నర్పించుడి – దాతయవు మన క్రీస్తు నీతిని
దాల్చుకొని సేవించుడి       ||నీతి||
చదల బుడమియు రవియు జలధియు – నదులు గిరులును జక్కగా
సదమలంబగు దైవ నామము – సర్వదా నుతి జేయును      ||నీతి||
సర్వశక్తుని కార్యముల కీ – సర్వ రాష్ట్రము లన్నియు
గర్వములు విడి తలలు వంచుచు – నుర్విలో నుతిజేయను      ||నీతి||
గీత తాండవ వాద్యములచే – బ్రీతి పరచెడు సేవతో
పాతకంబులు పరిహరించెడు – దాతనే సేవించుడి      ||నీతి||
పరమ దూతలు నరులు పుడమిని – మొరలుబెట్టుచు దేవుని
పరము నందున్నట్టి యేసుని – పాదములు సేవింతురు      ||నీతి||
ఇలను భక్తులు గూడుకొనియా – బలము గల్గిన దేవుని
వెలయు స్తుతి వే నోళ్ళతోడను – విసుగు జెందక జేయుడి      ||నీతి||
ఆత్మ నీవిక మేలుకొని శు – ధ్ధాత్మ యేసుని దండ్రిని
త్రిత్వమగునా యేక దేవుని – హర్షమున సేవింపవే      ||నీతి||` },
      { id: 24, title: "పరలోకమున నుండ", lyrics: `పరలోకమున నుండు దేవ నీ పదముల కొనరింతు సేవ దురితంబులకు
నేను వెఱచి యున్నానని కరుణించి నీ సుతుని ధర కంపితివి
గాదా అరయఁగా నీ ప్రేమ యింతనఁ దరము గాదో పరమ జనక
మరణ పర్యంతంబు నిను నే మరువఁ జాలను వరకృపా నిధి ||పరలోక||
1.యేసుక్రీస్తుని దయసేయ కున్న మోస మొందెద నెందుకన్న
దోసంబులకు నేను దాసుండనై ప్రతి వాసరంబును నీదు భాసు
రాజ్ఞలు విడిచి వేసటలు గల నరకమునఁ బడ ద్రోసిన నది న్యాయమౌ
గద నా సునాధా పేర్మిచేతను నీ సుతుని నంపించినావు ||పరలోక||
2.ఎన్నరాని మహిమ నుండి యేసు నన్నుఁ బాలింప నేతెంచి
యెన్న శక్యము గాక యున్న పాపములన్ని ఛిన్నాభిన్నము జేసి
నన్ను సమ్మతిపరప నన్న యగు నా రక్షకుండు తన్ను తానర్పించి
వెండియు నున్నతుండై లేచి యిప్పుడు సన్నిధానం బొసఁగె నాకుఁ ||బరలోక||` },
      { id: 25, title: "పరిశుద్ధ పరిశుద్", lyrics: `పరిశుద్ధ పరిశుద్ధ – పరిశుద్ధ ప్రభువా (2)
వరదూతలైనా నిన్ – వర్ణింప గలరా
వరదూతలైనా నిన్ (3) వర్ణింప గలరా
పరిశుద్ధ జనకుడ – పరమాత్మ రూపుడ (2)
నిరుపమ బలబుద్ధి – నీతి ప్రభావా
నిరుపమ బలబుద్ధి (3) నీతి ప్రభావా
పరిశుద్ధ తనయుడ – నర రూప ధారుడ (2)
నరులను రక్షించు – కరుణా నముద్రా
నరులను రక్షించు (3) కరుణా నముద్రా
పరిశుద్ధ మగు నాత్మ – వరము లిడు నాత్మ (2)
పరమానంద ప్రేమ – భక్తుల కిడుమా
పరమానంద ప్రేమ (3) భక్తుల కిడుమా
జనక కుమారాత్మ – లను నేక దేవ (2)
ఘన మహిమ చెల్లును – దనర నిత్యముగా
ఘన మహిమ చెల్లును (3) దనర నిత్యముగా` },
      { id: 26, title: "ఆకాశ వాసులారా", lyrics: `ఆకాశ వాసులారా` },
      { id: 27, title: "ఆకాశ వాసులారా", lyrics: `ఆకాశ వాసులారా` },
      { id: 28, title: "ఆకాశ వాసులారా", lyrics: `ఆకాశ వాసులారా` }
];
let currentPage="home",previousPage="numberPage";
const $=id=>document.getElementById(id);
const teluguLetters=["అ","ఆ","ఇ","ఈ","ఉ","ఊ","ఋ","ౠ","ఌ","ౡ","ఎ","ఏ","ఐ","ఒ","ఓ","ఔ","అం","అః","క","ఖ","గ","ఘ","ఙ","చ","ఛ","జ","ఝ","ఞ","ట","ఠ","డ","ఢ","ణ","త","థ","ద","ధ","న","ప","ఫ","బ","భ","మ","య","ర","ఱ","ల","ళ","వ","శ","ష","స","హ"];
function openPage(page){document.querySelectorAll(".page").forEach(el=>el.classList.add("hidden"));$(page).classList.remove("hidden");document.body.classList.toggle("subpage",page!=="home");currentPage=page;if(page==="numberPage")renderSongs([...songs].sort((a,b)=>a.id-b.id),$("numberResults"));if(page==="letterPage")buildLetters();window.scrollTo({top:0,behavior:"smooth"});}
function goHome(){openPage("home");}
function renderSongs(items,target){target.innerHTML="";if(!items.length){const empty=document.createElement("li");empty.className="empty";empty.textContent="ఈ అక్షరంతో పాటలు ఇంకా జోడించలేదు.";target.appendChild(empty);return;}items.forEach(song=>{const li=document.createElement("li");li.className="song-item";li.tabIndex=0;li.setAttribute("role","button");const name=document.createElement("span");name.className="song-name";name.textContent=`${song.id}. ${song.title}`;const arrow=document.createElement("span");arrow.className="song-arrow";arrow.textContent="›";li.append(name,arrow);li.onclick=()=>showSong(song);li.onkeydown=e=>{if(e.key==="Enter"||e.key===" "){e.preventDefault();showSong(song);}};target.appendChild(li);});}
function buildLetters(){const wrap=$("letterButtons");if(wrap.childElementCount)return;teluguLetters.forEach(letter=>{const b=document.createElement("button");b.type="button";b.className="letter";b.textContent=letter;b.onclick=()=>{const found=songs.filter(song=>Array.from(song.title.trim())[0]===letter);renderSongs(found,$("letterResults"));openPage("letterSongsPage");};wrap.appendChild(b);});}
function showSong(song){previousPage=currentPage;$("songTitle").textContent=`${song.id}. ${song.title}`;$("songLyrics").textContent=song.lyrics;openPage("lyricsPanel");}
function goBackFromLyrics(){openPage(previousPage||"numberPage");}
function copyLyrics(){const text=$("songTitle").textContent+"\n\n"+$("songLyrics").textContent;if(navigator.clipboard&&window.isSecureContext){navigator.clipboard.writeText(text).then(()=>alert("కీర్తన కాపీ అయింది!")).catch(()=>fallbackCopy(text));}else fallbackCopy(text);}
function fallbackCopy(text){const area=document.createElement("textarea");area.value=text;document.body.appendChild(area);area.select();try{document.execCommand("copy");alert("కీర్తన కాపీ అయింది!");}catch(e){alert("కాపీ చేయలేకపోయాము.");}area.remove();}
function shareLyrics(){const text=$("songTitle").textContent+"\n\n"+$("songLyrics").textContent;if(navigator.share)navigator.share({title:"తెలుగు క్రైస్తవ కీర్తనలు",text}).catch(()=>{});else if(navigator.clipboard)navigator.clipboard.writeText(text).then(()=>alert("షేర్ చేయడానికి కాపీ అయింది!"));else fallbackCopy(text);}
</script>
</body></html>
