<!DOCTYPE html>
<html><head><meta name="viewport" content="width=device-width,initial-scale=1">
<title>FameBook</title>
<style>body{margin:0;font-family:Arial;background:#000;color:#fff}.top{padding:12px;background:linear-gradient(90deg,#00209F,#009A44,#FFD700);display:flex;justify-content:space-between;align-items:center}.logo{display:flex;align-items:center;gap:8px;color:#fff;font-weight:bold;font-size:22px;text-shadow:0 0 8px #FFD700}.orbit{width:34px;height:34px;border:2px solid #FFD700;border-radius:50%;display:flex;align-items:center;justify-content:center;position:relative;animation:spin 4s linear infinite;background:#000}.orbit span{font-size:18px;animation:spin2 4s linear infinite reverse}.orbit::after{content:'';position:absolute;width:6px;height:6px;background:#FFD700;border-radius:50%;top:-4px;left:50%}@keyframes spin{to{transform:rotate(360deg)}}@keyframes spin2{to{transform:rotate(-360deg)}}.btn{background:linear-gradient(90deg,#FFD700,#009A44);color:#000;border:0;padding:8px 14px;border-radius:20px;font-weight:bold}.post{background:#111;margin:10px;border-radius:12px;padding:10px;border-left:4px solid #FFD700}.post img{width:100%;border-radius:10px}.actions{display:flex;gap:15px;margin-top:8px}.points{color:#FFD700;background:#000;padding:5px 10px;border-radius:20px;border:1px solid #FFD700}</style>
</head><body>
<div class="top"><div class="logo"><div class="orbit"><span>⭐</span></div> FameBook</div><div class="points">🏆 <span id="pts">120</span> pts</div></div>
<div style="padding:10px"><button class="btn" onclick="post()">+ Post Photo / Video</button></div>
<div id="feed"></div>
<script>
let posts=[
{user:"@FameBook",img:"https://picsum.photos/500/600?1",likes:342,caption:"FameBook 🌍 Fame For All - World Got Talent 🔥 Everyone gets paid!"},
{user:"@Nthabi_LS",img:"https://picsum.photos/500/600?2",likes:512,caption:"FameZone Queen 👑 Fame For All"},
{user:"@Tee_JHB",img:"https://picsum.photos/500/600?3",likes:128,caption:"Who is next? Fame For All"}];
function show(){document.getElementById('feed').innerHTML=posts.map(p=>`<div class="post"><b>${p.user}</b><img src="${p.img}"><p>${p.caption}</p><div class="actions"><span onclick="like(this)">❤️ ${p.likes}</span><span>💬 Comment</span><span>🎁 Gift</span></div></div>`).join('')}
function like(e){let n=parseInt(e.textContent.replace(/\D/g,''))+1;e.textContent='❤️ '+n;let pts=document.getElementById('pts');pts.textContent=parseInt(pts.textContent)+5}
function post(){alert('FameBook - Fame For All! Everyone gets paid!')}
show()
</script></body></html>
