# Zam-Zam
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Zam-Zam: discover restaurants</title>
<link href="https://fonts.googleapis.com/css2?family=Young+Serif&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#f4f6f5;--sf:#fff;--tx:#14302f;--mu:#52696b;--ln:#d6e0de;--br:#0e4f4d;--bi:#f4f6f5;--ac:#e9a62b;--ai:#1d1405;--rd:#c8362b;
--serif:"Young Serif",Georgia,serif;--sans:"DM Sans",system-ui,-apple-system,"Segoe UI",Arial,sans-serif;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0b1918;--sf:#122524;--tx:#e6f0ee;--mu:#9bb5b1;--ln:#24413f;--br:#0a3836;--rd:#ff7a6e;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0b1918;--sf:#122524;--tx:#e6f0ee;--mu:#9bb5b1;--ln:#24413f;--br:#0a3836;--rd:#ff7a6e;color-scheme:dark}
html{scroll-padding-top:calc(env(safe-area-inset-top,0px) + 70px)}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:400 16px/1.5 var(--sans)}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--br);z-index:30}
h1,h2,h3{font-family:var(--serif);font-weight:400;margin:0;line-height:1.15}
button{font:inherit;cursor:pointer;color:inherit}
:focus-visible{outline:3px solid var(--ac);outline-offset:2px}
.wrap{max-width:1100px;margin:0 auto;padding:0 16px}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:var(--br);color:var(--bi)}
header .wrap{display:flex;align-items:center;gap:12px;height:60px}
.logo{font-family:var(--serif);font-size:1.45rem;white-space:nowrap}
.sr{flex:1;min-width:0}
.sr input{width:100%;font:inherit;padding:9px 14px;border-radius:999px;border:0;background:var(--sf);color:var(--tx)}
.cb{border:1px solid rgba(255,255,255,.4);background:transparent;color:var(--bi);border-radius:999px;padding:7px 14px;white-space:nowrap}
.hero{background:var(--br);color:var(--bi);padding:34px 0 40px}
.hero h1{font-size:clamp(1.9rem,6vw,3rem);max-width:18ch}
.hero p{margin:10px 0 0;max-width:52ch;opacity:.92}
.tabs{display:flex;gap:6px;margin:-20px 0 0;position:relative}
.tabs button{flex:1;padding:12px 8px;border:1px solid var(--ln);border-bottom:0;border-radius:12px 12px 0 0;background:var(--sf);color:var(--mu);font-weight:700}
.tabs button[aria-selected="true"]{color:var(--tx);box-shadow:inset 0 -3px 0 var(--ac)}
.panel{background:var(--sf);border:1px solid var(--ln);border-radius:0 0 12px 12px;padding:16px;margin-bottom:40px}
.note{border:1px dashed var(--ac);border-radius:10px;padding:8px 12px;font-size:.88rem;color:var(--mu);margin:0 0 14px}
.chips{display:flex;gap:8px;overflow-x:auto;padding-bottom:8px}
.chip{flex:none;border:1px solid var(--ln);background:var(--bg);padding:6px 14px;border-radius:999px;font-size:.92rem}
.chip[aria-pressed="true"]{background:var(--br);border-color:var(--br);color:var(--bi)}
.tools{display:flex;flex-wrap:wrap;gap:8px;margin:6px 0 14px;align-items:center}
select,input[type=date],input[type=text],input[type=tel]{font:inherit;padding:8px 10px;border:1px solid var(--ln);border-radius:8px;background:var(--bg);color:var(--tx)}
.cnt{margin-left:auto;color:var(--mu);font-size:.9rem}
.grid{display:grid;gap:16px;grid-template-columns:repeat(auto-fill,minmax(250px,1fr))}
.rc{background:var(--bg);border:1px solid var(--ln);border-radius:14px;overflow:hidden;text-align:left;padding:0;display:block;width:100%}
.ph{height:130px;display:grid;place-items:center;font-size:3.2rem;position:relative;background:linear-gradient(135deg,hsl(var(--h) 55% 28%),hsl(calc(var(--h) + 35) 60% 46%))}
.off{position:absolute;left:8px;bottom:8px;background:#fff;color:#14302f;font:700 .78rem var(--sans);padding:3px 8px;border-radius:6px}
.rb{padding:12px 14px 14px}
.rt{display:flex;justify-content:space-between;gap:8px;align-items:flex-start}
.rt h3{font-size:1.1rem}
.rate{background:#18794e;color:#fff;font:700 .82rem var(--sans);padding:2px 8px;border-radius:6px;white-space:nowrap}
.cu{margin:4px 0 0;color:var(--mu);font-size:.9rem}
.mt{display:flex;gap:14px;margin:6px 0 0;font-size:.88rem;color:var(--mu)}
.vg{display:inline-block;width:12px;height:12px;border:2px solid #18794e;border-radius:3px;position:relative;vertical-align:middle;margin-right:4px}
.vg::after{content:"";position:absolute;inset:2px;background:#18794e;border-radius:50%}
.top{display:grid;gap:12px;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));margin-bottom:18px}
.tc{border-radius:14px;padding:14px;color:#fff;min-height:128px;display:flex;flex-direction:column;justify-content:flex-end;background:linear-gradient(135deg,hsl(var(--h) 55% 24%),hsl(calc(var(--h) + 30) 55% 40%))}
.tc b{font:400 2rem var(--serif);line-height:1}
.tc span{font-size:.85rem;opacity:.9}
.wl{list-style:none;margin:0;padding:0}
.wl li{display:flex;align-items:center;gap:12px;padding:10px 0;border-bottom:1px solid var(--ln)}
.rk{flex:none;width:42px;height:42px;border-radius:50%;background:var(--br);color:var(--bi);display:grid;place-items:center;font:700 .95rem var(--sans)}
.wl .in{flex:1;min-width:0}
.wl .in b{display:block}
.wl .in span{color:var(--mu);font-size:.88rem}
.sv{border:1px solid var(--ln);background:transparent;border-radius:999px;padding:5px 12px;font-size:.88rem}
.sv[aria-pressed="true"]{background:var(--rd);border-color:var(--rd);color:#fff}
.empty{padding:30px 0;text-align:center;color:var(--mu)}
.ov{position:fixed;inset:0;z-index:50;background:rgba(0,0,0,.5);display:none;align-items:flex-end;justify-content:center}
.ov.open{display:flex}
.md{background:var(--sf);color:var(--tx);width:min(640px,100%);max-height:88vh;overflow:auto;border-radius:18px 18px 0 0;padding:18px 18px calc(18px + env(safe-area-inset-bottom,0px))}
@media (min-width:700px){.ov{align-items:center}.md{border-radius:18px}}
.md .x{float:right;border:0;background:transparent;font-size:1.5rem;color:var(--mu)}
.dh{display:flex;gap:8px;align-items:center;margin:6px 0}
.dish{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid var(--ln)}
.add,.btn{border:2px solid var(--ac);background:var(--ac);color:var(--ai);font-weight:700;border-radius:999px;padding:6px 16px}
.add{background:transparent;color:var(--tx);padding:4px 14px}
.qty{display:flex;align-items:center;gap:8px}
.qty button{width:28px;height:28px;border-radius:50%;border:1px solid var(--ln);background:transparent}
.fm{display:grid;gap:10px;margin-top:10px}
.two{display:grid;gap:10px;grid-template-columns:1fr 1fr}
.msg{min-height:1.3em;font-weight:500;margin:8px 0 0}.msg.err{color:#b3261e}.msg.ok{color:#18794e}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) .msg.err{color:#ff8a80}:root:not([data-theme="light"]) .msg.ok{color:#6fd6a0}}
.tot{display:flex;justify-content:space-between;font-weight:700;margin:12px 0}
footer{background:var(--br);color:var(--bi);padding:22px 0;font-size:.9rem}
@media (max-width:560px){.logo{font-size:1.2rem}.cb span{display:none}.tabs button{font-size:.88rem}}
</style>
</head>
<body>
<header><div class="wrap">
  <div class="logo">Zam-Zam</div>
  <div class="sr"><input id="q" type="search" placeholder="Search restaurant, cuisine or city" aria-label="Search"></div>
  <button class="cb" id="cartBtn" type="button">Cart <span id="cc">(0)</span></button>
</div></header>

<div class="hero"><div class="wrap">
  <h1>Find where to eat, near you or anywhere in the world.</h1>
  <p>Order from local kitchens, book a table, or browse the best restaurants on the planet.</p>
</div></div>

<main class="wrap">
  <div class="tabs" role="tablist">
    <button role="tab" id="t-order" aria-selected="true" data-t="order">Order online</button>
    <button role="tab" id="t-dine" aria-selected="false" data-t="dine">Dine out</button>
    <button role="tab" id="t-world" aria-selected="false" data-t="world">World’s 50 Best</button>
  </div>
  <div class="panel" id="panel"></div>
</main>
<footer><div class="wrap">© 2026 Zam-Zam. Local restaurants shown are sample data. The world ranking is from The 50 Best Restaurants 2026.</div></footer>

<div class="ov" id="ov"><div class="md" id="md" role="dialog" aria-modal="true"></div></div>

<script>
(function(){
var $=function(i){return document.getElementById(i)};
function esc(s){return String(s).replace(/[&<>"']/g,function(c){return {"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]})}
function money(n){return "$"+n.toFixed(2)}

// [name, cuisines, rating, costForTwo, minutes, veg, offer, emoji, hue, menu]
var R=[
["Zam-Zam Kitchen","Biryani, Mughlai, Grill",4.6,28,30,0,"20% off","🍛",20,"Chicken Biryani|12.50;Mutton Biryani|15.50;Chicken Shish Kebab|13.50;Butter Chicken|13.00;Garlic Naan|3.00"],
["Saffron Leaf","North Indian, Vegetarian",4.4,24,35,1,"Free dessert","🥘",35,"Palak Paneer|11.50;Dal Tadka|9.00;Paneer Tikka|10.00;Vegetable Pulao|9.50;Masala Chai|3.00"],
["Bella Napoli Corner","Pizza, Italian",4.3,30,25,0,"Buy 1 get 1","🍕",5,"Margherita Pizza|11.00;Chicken Tikka Pizza|13.50;Penne Arrabbiata|10.50;Garlic Bread|4.50"],
["Burger Barn","Burgers, Fast food",4.1,18,20,0,"$3 off","🍔",30,"Classic Beef Burger|11.00;Crispy Chicken Burger|10.50;Loaded Fries|8.00;Chocolate Shake|5.00"],
["Tokyo Bowl","Japanese, Ramen, Sushi",4.5,34,35,0,"","🍜",350,"Tonkotsu Ramen|14.00;Salmon Nigiri Set|16.50;Chicken Katsu Curry|13.00;Edamame|5.00"],
["Dragon Wok","Chinese, Asian",4.0,22,30,0,"15% off","🥡",0,"Egg Fried Rice|8.50;Kung Pao Chicken|12.00;Veg Hakka Noodles|9.00;Spring Rolls|6.00"],
["Olive & Thyme","Mediterranean, Healthy",4.4,32,30,0,"","🥙",120,"Chicken Shawarma Wrap|9.50;Falafel Plate|10.50;Hummus & Pita|5.50;Greek Salad|8.50"],
["Taco Sol","Mexican, Tex-Mex",4.2,26,25,0,"Free nachos","🌮",50,"Chicken Tacos|9.50;Beef Burrito|11.50;Veg Quesadilla|9.00;Nachos Grande|8.50"],
["Sweet Tooth Studio","Desserts, Bakery",4.7,16,20,1,"","🍰",320,"Kunafa|6.50;Gulab Jamun|4.50;Chocolate Brownie|5.50;Rice Pudding|4.50"],
["Green Plate","Healthy, Salads, Vegetarian",4.3,20,25,1,"10% off","🥗",140,"Quinoa Power Bowl|11.00;Avocado Toast|8.50;Green Smoothie|5.50;Lentil Soup|5.00"],
["Bangkok Street","Thai, Asian",4.4,27,30,0,"","🍲",80,"Pad Thai|11.50;Green Curry|12.50;Tom Yum Soup|7.50;Mango Sticky Rice|6.00"],
["Café Aroma","Café, Coffee, Snacks",4.2,14,15,1,"Free cookie","☕",25,"Cappuccino|4.00;Turkish Coffee|3.50;Club Sandwich|7.50;Fresh Lemonade|3.50"]
].map(function(a,i){return {id:i,n:a[0],c:a[1],r:a[2],two:a[3],t:a[4],v:!!a[5],o:a[6],e:a[7],h:a[8],m:a[9].split(";").map(function(s){var p=s.split("|");return {n:p[0],p:+p[1]}})}});
var cuisines=["All","Biryani","Indian","Pizza","Burgers","Japanese","Chinese","Mediterranean","Mexican","Desserts","Healthy","Thai","Café"];

// World’s 50 Best Restaurants 2026: rank|name|city|country
var W="1|Asador Etxebarri|Atxondo|Spain;2|Gaggan|Bangkok|Thailand;3|Alchemist|Copenhagen|Denmark;4|Quintonil|Mexico City|Mexico;5|Wing|Hong Kong|Hong Kong;6|The Chairman|Hong Kong|Hong Kong;7|Kjolle|Lima|Peru;8|Kadeau|Copenhagen|Denmark;9|Diverxo|Madrid|Spain;10|Plénitude|Paris|France;11|Atomix|New York|USA;12|Sorn|Bangkok|Thailand;13|Mérito|Lima|Peru;14|Sühring|Bangkok|Thailand;15|Odette|Singapore|Singapore;16|Tuju|São Paulo|Brazil;17|Mingles|Seoul|South Korea;18|Nusara|Bangkok|Thailand;19|Jan|Munich|Germany;20|Piazza Duomo|Alba|Italy;21|Meet the Bund|Shanghai|China;22|Boragó|Santiago|Chile;23|Vyn|Skillinge|Sweden;24|Al Gatto Verde|Modena|Italy;25|Lasai|Rio de Janeiro|Brazil;26|Masque|Mumbai|India;27|Reale|Castel di Sangro|Italy;28|Trèsind Studio|Dubai|UAE;29|Enigma|Barcelona|Spain;30|Steirereck|Vienna|Austria;31|Celele|Cartagena|Colombia;32|Potong|Bangkok|Thailand;33|Elkano|Getaria|Spain;34|Le Coquillage|Saint-Méloir-des-Ondes|France;35|La Colombe|Cape Town|South Africa;36|Ru Yuan|Hangzhou|China;37|Nuema|Quito|Ecuador;38|Atelier Moessmer Norbert Niederkofler|Brunico|Italy;39|Schloss Schauenstein|Fürstenau|Switzerland;40|Jordnær|Copenhagen|Denmark;41|Onjium|Seoul|South Korea;42|Bozar|Brussels|Belgium;43|Le Calandre|Rubano|Italy;44|Don Julio|Buenos Aires|Argentina;45|Mayta|Lima|Peru;46|El Chato|Bogotá|Colombia;47|Le Louis XV – Alain Ducasse|Monte Carlo|Monaco;48|Ikoyi|London|UK;49|Naar|Kasauli|India;50|Saint Peter|Sydney|Australia";
var NOTES={1:"Wood-fired cooking in the Basque Country. Named best restaurant in the world.",2:"Indian fine dining in Bangkok.",3:"Two Michelin stars. A tasting of about 50 courses.",5:"One of two Hong Kong restaurants in the top 6.",6:"One of two Hong Kong restaurants in the top 6.",11:"Highest ranked restaurant in the USA.",48:"Spice-led cooking built around British seasons."};
W=W.split(";").map(function(s){var p=s.split("|");return {k:+p[0],n:p[1],c:p[2],y:p[3]}});
var countries=["All countries"].concat(Array.from(new Set(W.map(function(x){return x.y}))).sort());

var S={tab:"order",q:"",cu:"All",sort:"rec",veg:false,r4:false,ct:"All countries"};
var saved={},cart={rid:null,it:{}};

function hueOf(n){return (n*47)%360}
function filtered(){
  var q=S.q.toLowerCase();
  var a=R.filter(function(r){
    if(S.veg&&!r.v)return false;
    if(S.r4&&r.r<4)return false;
    if(S.cu!=="All"&&r.c.toLowerCase().indexOf(S.cu.toLowerCase())<0)return false;
    if(q&&(r.n+" "+r.c).toLowerCase().indexOf(q)<0)return false;
    return true;
  });
  if(S.sort==="rate")a.sort(function(x,y){return y.r-x.r});
  if(S.sort==="time")a.sort(function(x,y){return S.tab==="dine"?x.n.localeCompare(y.n):x.t-y.t});
  if(S.sort==="cost")a.sort(function(x,y){return x.two-y.two});
  return a;
}
function viewLocal(){
  var a=filtered(),dine=S.tab==="dine";
  var h='<p class="note">Sample data: these local restaurants, ratings, prices and offers are made up for the preview.</p>';
  h+='<div class="chips" role="group" aria-label="Cuisine">'+cuisines.map(function(c){return '<button class="chip" type="button" data-cu="'+c+'" aria-pressed="'+(S.cu===c)+'">'+c+'</button>'}).join("")+'</div>';
  h+='<div class="tools"><select id="sort" aria-label="Sort"><option value="rec">Recommended</option><option value="rate">Rating: high to low</option><option value="time">'+(dine?'Name':'Delivery time')+'</option><option value="cost">Cost: low to high</option></select>';
  h+='<button class="chip" type="button" id="fv" aria-pressed="'+S.veg+'">Pure veg</button><button class="chip" type="button" id="fr" aria-pressed="'+S.r4+'">Rating 4.0+</button><span class="cnt">'+a.length+' places</span></div>';
  if(!a.length)return h+'<p class="empty">No restaurants match. Clear a filter or change your search.</p>';
  h+='<div class="grid">'+a.map(function(r){
    return '<button class="rc" type="button" data-id="'+r.id+'"><div class="ph" style="--h:'+r.h+'"><span aria-hidden="true">'+r.e+'</span>'+(r.o?'<span class="off">'+esc(r.o)+'</span>':'')+'</div><div class="rb"><div class="rt"><h3>'+(r.v?'<i class="vg" title="Pure veg"></i>':'')+esc(r.n)+'</h3><span class="rate">'+r.r.toFixed(1)+' ★</span></div><p class="cu">'+esc(r.c)+'</p><div class="mt"><span>'+money(r.two)+' for two</span>'+(dine?'<span>Table booking</span>':'<span>'+r.t+' min</span>')+'</div></div></button>';
  }).join("")+'</div>';
  return h;
}
function viewWorld(){
  var q=S.q.toLowerCase();
  var a=W.filter(function(x){
    if(S.ct!=="All countries"&&x.y!==S.ct)return false;
    return !q||(x.n+" "+x.c+" "+x.y).toLowerCase().indexOf(q)>=0;
  });
  var h='<p class="note">Ranking: The 50 Best Restaurants 2026, announced 4 November 2026 in Lima, Peru. Rankings are voted by industry experts and are not user ratings. Check each restaurant’s own site for booking, prices and menus.</p>';
  if(!q&&S.ct==="All countries"){
    h+='<div class="top">'+W.slice(0,5).map(function(x){return '<div class="tc" style="--h:'+hueOf(x.k*3+7)+'"><b>#'+x.k+'</b><strong>'+esc(x.n)+'</strong><span>'+esc(x.c)+', '+esc(x.y)+'</span></div>'}).join("")+'</div>';
  }
  h+='<div class="tools"><select id="ct" aria-label="Country">'+countries.map(function(c){return '<option'+(c===S.ct?' selected':'')+'>'+esc(c)+'</option>'}).join("")+'</select><span class="cnt">'+a.length+' restaurants</span></div>';
  if(!a.length)return h+'<p class="empty">No restaurants match your search.</p>';
  h+='<ul class="wl">'+a.map(function(x){
    return '<li><span class="rk">'+x.k+'</span><span class="in"><b>'+esc(x.n)+'</b><span>'+esc(x.c)+', '+esc(x.y)+(NOTES[x.k]?'. '+esc(NOTES[x.k]):'')+'</span></span><button class="sv" type="button" data-k="'+x.k+'" aria-pressed="'+!!saved[x.k]+'">'+(saved[x.k]?'Saved':'Save')+'</button></li>';
  }).join("")+'</ul>';
  return h;
}
function render(){
  ["order","dine","world"].forEach(function(t){$("t-"+t).setAttribute("aria-selected",S.tab===t)});
  $("panel").innerHTML=S.tab==="world"?viewWorld():viewLocal();
  var s=$("sort");if(s)s.value=S.sort;
  $("cc").textContent="("+count()+")";
}
$("q").addEventListener("input",function(e){S.q=e.target.value.trim();var p=$("panel").scrollTop;render()});
document.querySelector(".tabs").addEventListener("click",function(e){var b=e.target.closest("button");if(!b)return;S.tab=b.getAttribute("data-t");if(S.sort==="time"&&S.tab==="dine")S.sort="rec";render()});
$("panel").addEventListener("click",function(e){
  var t=e.target.closest("button");if(!t)return;
  if(t.hasAttribute("data-cu")){S.cu=t.getAttribute("data-cu");render()}
  else if(t.id==="fv"){S.veg=!S.veg;render()}
  else if(t.id==="fr"){S.r4=!S.r4;render()}
  else if(t.hasAttribute("data-k")){var k=t.getAttribute("data-k");saved[k]=!saved[k];render()}
  else if(t.hasAttribute("data-id")){openR(+t.getAttribute("data-id"))}
});
$("panel").addEventListener("change",function(e){
  if(e.target.id==="sort"){S.sort=e.target.value;render()}
  if(e.target.id==="ct"){S.ct=e.target.value;render()}
});

// modal
function openModal(h){$("md").innerHTML='<button class="x" type="button" id="mx" aria-label="Close">×</button>'+h;$("ov").classList.add("open");$("mx").focus()}
function closeModal(){$("ov").classList.remove("open")}
$("ov").addEventListener("click",function(e){if(e.target===$("ov")||e.target.id==="mx")closeModal()});
document.addEventListener("keydown",function(e){if(e.key==="Escape")closeModal()});

function openR(id){
  var r=R[id],dine=S.tab==="dine";
  var h='<h2>'+esc(r.n)+'</h2><div class="dh"><span class="rate">'+r.r.toFixed(1)+' ★</span><span>'+esc(r.c)+'</span></div><p class="cu">'+money(r.two)+' for two'+(dine?'':', delivery in about '+r.t+' min')+(r.o?'. Offer: '+esc(r.o):'')+'</p>';
  if(dine){
    h+='<h3 style="margin:16px 0 4px;font-size:1.2rem">Book a table</h3><form class="fm" id="bf" novalidate><div class="two"><input id="bn" type="text" placeholder="Your name" aria-label="Your name" autocomplete="name"><input id="bp" type="tel" placeholder="Phone" aria-label="Phone" autocomplete="tel"></div><div class="two"><input id="bd" type="date" aria-label="Date"><select id="bt" aria-label="Time"></select></div><select id="bg" aria-label="Guests"></select><button class="btn" type="submit">Request table</button><p class="msg" id="bm" role="status" aria-live="polite"></p></form>';
    openModal(h);
    var bt=$("bt"),bg=$("bg");
    for(var x=12;x<=22;x++){["00","30"].forEach(function(m){var hh=x>12?x-12:x;bt.innerHTML+='<option>'+hh+':'+m+' '+(x>=12?'pm':'am')+'</option>'})}
    for(var g=1;g<=10;g++)bg.innerHTML+='<option value="'+g+'">'+g+(g===1?' guest':' guests')+'</option>';
    var d=new Date();d.setMinutes(d.getMinutes()-d.getTimezoneOffset());$("bd").min=d.toISOString().slice(0,10);
    $("bf").addEventListener("submit",function(e){
      e.preventDefault();var m=$("bm");m.className="msg err";
      if($("bn").value.trim().length<2){m.textContent="Enter your name.";return}
      if($("bp").value.replace(/\D/g,"").length<7){m.textContent="Enter a valid phone number.";return}
      if(!$("bd").value||$("bd").value<$("bd").min){m.textCont
