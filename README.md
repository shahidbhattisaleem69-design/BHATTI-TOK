gi or shop bi uper
جی بھائی! SHOP بھی اوپر شامل ہوگا۔ اب BHATTI TOK کے اوپر یہ تمام Tabs ہوں گے:

LIVE | STEM | Community | Following | For You | SHOP | Search 🔍

SHOP پر کلک کرنے سے الگ شاپ پیج کھلے گا، جبکہ For You پر ویڈیوز چلیں گی۔ موبائل پر TikTok جیسا فل اسکرین ڈیزائن رہے گا۔

یہ مکمل نیا index.html کوڈ ہے۔


<!DOCTYPE html>
<html lang="ur">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BHATTI TOK</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{background:#000;color:white;font-family:Arial,sans-serif;overflow:hidden}
#app{height:100dvh;width:100%;position:relative;background:#000}
.top{
 position:absolute;top:0;left:0;width:100%;z-index:10;
 display:flex;align-items:center;gap:17px;padding:22px 12px 12px;
 background:linear-gradient(#0008,transparent);overflow-x:auto;
 scrollbar-width:none;white-space:nowrap
}
.top::-webkit-scrollbar{display:none}
.brand{font-weight:900;font-size:17px;color:white}
.brand span{color:#ff286d}
.tab{border:0;background:none;color:#ddd;font-size:14px;font-weight:600;cursor:pointer}
.tab.active{color:white;font-weight:900;font-size:16px}
.tab.active:after{content:"";display:block;width:25px;height:3px;background:white;margin:8px auto 0;border-radius:5px}
.search{font-size:25px;background:none;border:0;color:white;cursor:pointer}
.feed{height:100%;width:100%;overflow-y:auto;scroll-snap-type:y mandatory;scrollbar-width:none}
.feed::-webkit-scrollbar{display:none}
.video-card{height:100dvh;width:100%;position:relative;scroll-snap-align:start;background:#222;overflow:hidden}
.video-card video{width:100%;height:100%;object-fit:cover}
.shade{position:absolute;inset:0;background:linear-gradient(transparent 55%,#0009 78%,#000 100%);pointer-events:none}
.actions{position:absolute;right:10px;bottom:145px;display:flex;flex-direction:column;align-items:center;gap:18px;z-index:3}
.action{border:0;background:none;color:white;font-size:27px;cursor:pointer;text-shadow:0 1px 4px #000}
.action small{display:block;font-size:12px;margin-top:3px;text-align:center}
.avatar{width:47px;height:47px;border-radius:50%;background:#555;border:2px solid white;display:grid;place-items:center;font-size:22px}
.follow{background:#ff286d;border:0;border-radius:50%;color:white;width:23px;height:23px;margin-top:-12px;font-size:18px}
.caption{position:absolute;left:14px;right:85px;bottom:78px;z-index:3;text-shadow:0 1px 4px #000}
.caption b{font-size:17px}
.caption p{font-size:14px;line-height:1.5;margin-top:9px}
.bottom{position:absolute;bottom:0;left:0;width:100%;height:62px;background:#000;display:flex;justify-content:space-around;align-items:center;z-index:12}
.bottom button{background:none;border:0;color:white;font-size:12px;display:flex;flex-direction:column;align-items:center;gap:4px;cursor:pointer}
.bottom strong{font-size:24px}
.create{background:white!important;color:#000!important;border-radius:10px!important;padding:0 14px!important;font-size:27px!important}
.panel{display:none;position:absolute;inset:0;background:#101010;z-index:8;padding:85px 16px 80px;overflow-y:auto}
.panel h2{margin-bottom:18px}
.panel p{color:#ccc;line-height:1.6}
.products{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.product{background:#222;border-radius:12px;overflow:hidden;padding-bottom:12px}
.product .photo{height:125px;background:linear-gradient(135deg,#333,#555);display:grid;place-items:center;font-size:48px}
.product h3{font-size:14px;padding:9px 9px 4px}
.product p{padding:0 9px;font-size:12px}
.product button{margin:9px;background:#ff286d;color:white;border:0;padding:8px 12px;border-radius:18px}
.notice{background:#222;padding:18px;border-radius:12px;margin-top:15px}
#searchBox{display:none;position:absolute;z-index:20;top:65px;left:12px;right:12px}
#searchBox input{width:100%;padding:13px;border-radius:25px;border:0;background:#fff;color:#111;font-size:16px}
@media(min-width:700px){
 #app{max-width:430px;margin:auto;border-left:1px solid #333;border-right:1px solid #333}
 body{background:#171717}
}
</style>
</head>
<body>
<div id="app">

<div class="top">
 <div class="brand">BHATTI<span>TOK</span></div>
 <button class="tab" onclick="showPanel('live',this)">LIVE</button>
 <button class="tab" onclick="showPanel('stem',this)">STEM</button>
 <button class="tab" onclick="showPanel('community',this)">Community</button>
 <button class="tab" onclick="showPanel('following',this)">Following</button>
 <button class="tab active" onclick="showPanel('feed',this)">For You</button>
 <button class="tab" onclick="showPanel('shop',this)">SHOP</button>
 <button class="search" onclick="toggleSearch()">⌕</button>
</div>

<div id="searchBox">
 <input id="searchInput" placeholder="Search videos, creators, products..." oninput="searchItems()">
</div>

<div class="feed" id="feed">
 <section class="video-card">
  <video src="https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4" autoplay muted loop playsinline></video>
  <div class="shade"></div>
  <div class="actions">
   <div class="avatar">👤</div>
   <button class="follow" onclick="alert('Follow feature demo')">+</button>
   <button class="action" onclick="like(this)">♡<small>27.8K</small></button>
   <button class="action" onclick="alert('Comments feature demo')">☁<small>524</small></button>
   <button class="action" onclick="alert('Video saved (demo)')">▣<small>1,044</small></button>
   <button class="action" onclick="shareVideo()">➤<small>268</small></button>
  </div>
  <div class="caption">
   <b>BHATTI TOK Creator ⭐</b>
   <p>Welcome to BHATTI TOK! Watch amazing videos, enjoy and share with friends. #BhattiTok #ForYou</p>
  </div>
 </section>

 <section class="video-card">
  <video src="https://www.w3schools.com/html/mov_bbb.mp4" muted loop playsinline></video>
  <div class="shade"></div>
  <div class="actions">
   <div class="avatar">😎</div>
   <button class="follow" onclick="alert('Follow feature demo')">+</button>
   <button class="action" onclick="like(this)">♡<small>1.2K</small></button>
   <button class="action" onclick="alert('Comments feature demo')">☁<small>80</small></button>
   <button class="action" onclick="alert('Video saved (demo)')">▣<small>120</small></button>
   <button class="action" onclick="shareVideo()">➤<small>45</small></button>
  </div>
  <div class="caption">
   <b>Funny Videos 😂</b>
   <p>Enjoy funny videos on BHATTI TOK. Follow for more! #Funny #Comedy</p>
  </div>
 </section>
</div>

<div class="panel" id="live">
 <h2>🔴 LIVE</h2>
 <p>BHATTI TOK LIVE</p>
 <div class="notice">یہ LIVE کا ڈیمو پیج ہے۔ اصل لائیو ویڈیو براڈکاسٹ کے لیے سرور اور لائیو اسٹریمنگ سروس درکار ہوگی۔</div>
</div>

<div class="panel" id="stem">
 <h2>STEM</h2>
 <p>تعلیمی، سائنس اور ٹیکنالوجی کی ویڈیوز یہاں دکھائی جا سکتی ہیں۔</p>
</div>

<div class="panel" id="community">
 <h2>Community</h2>
 <p>اپنی کمیونٹی کی ویڈیوز اور تخلیق کاروں سے جڑیں۔</p>
</div>

<div class="panel" id="following">
 <h2>Following</h2>
 <p>جن تخلیق کاروں کو آپ فالو کریں گے، ان کی ویڈیوز یہاں دکھائی جا سکتی ہیں۔</p>
</div>

<div class="panel" id="shop">
 <h2>🛍️ BHATTI TOK SHOP</h2>
 <p>اپنی پسند کی چیزیں دیکھیں۔ یہ فی الحال شاپ کا ڈیمو ہے۔</p>
 <br>
 <div class="products">
  <div class="product"><div class="photo">👕</div><h3>Fashion T-Shirt</h3><p>Price: Rs. 999</p><button onclick="alert('Shopping feature coming soon')">View Product</button></div>
  <div class="product"><div class="photo">⌚</div><h3>Smart Watch</h3><p>Price: Rs. 2,499</p><button onclick="alert('Shopping feature coming soon')">View Product</button></div>
  <div class="product"><div class="photo">🎧</div><h3>Wireless Headphones</h3><p>Price: Rs. 1,799</p><button onclick="alert('Shopping feature coming soon')">View Product</button></div>
  <div class="product"><div class="photo">👟</div><h3>Sports Shoes</h3><p>Price: Rs. 2,999</p><button onclick="alert('Shopping feature coming soon')">View Product</button></div>
 </div>
</div>

<div class="bottom">
 <button onclick="showPanel('feed')"><strong>⌂</strong>Home</button>
 <button onclick="showPanel('community')"><strong>♧</strong>Friends</button>
 <button class="create" onclick="uploadVideo()">＋</button>
 <button onclick="alert('Inbox demo')"><strong>▢</strong>Inbox</button>
 <button onclick="alert('Profile demo')"><strong>♙</strong>Profile</button>
</div>

<input type="file" id="videoUpload" accept="video/*" hidden onchange="addVideo(event)">
</div>

<script>
function showPanel(name,btn){
 document.querySelectorAll('.panel').forEach(p=>p.style.display='none');
 document.getElementById('feed').style.display=name==='feed'?'block':'none';
 if(name!=='feed') document.getElementById(name).style.display='block';
 document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
 if(btn) btn.classList.add('active');
 document.querySelectorAll('#feed video').forEach(v=>{
  if(name==='feed'){v.play().catch(()=>{});}else{v.pause();}
 });
}
function like(btn){
 btn.innerHTML=btn.innerHTML.startsWith('♡')?'❤️'+btn.innerHTML.slice(1):'♡'+btn.innerHTML.slice(1);
}
function toggleSearch(){
 const box=document.getElementById('searchBox');
 box.style.display=box.style.display==='block'?'none':'block';
 if(box.style.display==='block')document.getElementById('searchInput').focus();
}
function searchItems(){
 const q=document.getElementById('searchInput').value.toLowerCase();
 document.querySelectorAll('.video-card').forEach(card=>{
  card.style.display=card.innerText.toLowerCase().includes(q)?'block':'none';
 });
}
function shareVideo(){
 if(navigator.share){navigator.share({title:'BHATTI TOK',text:'Watch this video on BHATTI TOK'});}
 else{alert('Share this BHATTI TOK video with your friends!');}
}
function uploadVideo(){document.getElementById('videoUpload').click();}
function addVideo(event){
 const file=event.target.files[0];
 if(!file)return;
 const url=URL.createObjectURL(file);
 const card=document.createElement('section');
 card.className='video-card';
 card.innerHTML=`<video src="${url}" autoplay muted loop playsinline controls></video>
 <div class="shade"></div><div class="caption"><b>Your Video</b><p>Uploaded on this device</p></div>`;
 document.getElementById('feed').prepend(card);
 showPanel('feed');
}
const observer=new IntersectionObserver(entries=>{
 entries.forEach(entry=>{
  const video=entry.target;
  if(entry.isIntersecting)video.play().catch(()=>{});
  else video.pause();
 });
},{threshold:.65});
document.querySelectorAll('#feed video').forEach(v=>observer.observe(v));
</script>
</body>
</html>

اب GitHub پر یہ کریں:

اپنے BHATTI-TOK ریپوزٹری میں index.html کھولیں۔

Edit (پنسل) پر کلک کریں۔

پرانا سارا کوڈ ختم کرکے اوپر والا مکمل کوڈ پیسٹ کریں۔

Commit changes دبائیں۔

یاد رہے: LIVE، Shop، لاگ اِن اور اپ لوڈ کے اصل آن لائن فیچرز کے لیے بعد میں Backend بنانا ہوگا۔ ابھی یہ فرنٹ اینڈ ڈیمو ہے۔

آپ کوڈ Commit کرلیں، پھر مجھے بتائیں؛ ہم اگلا مرحلہ کریں گے۔


