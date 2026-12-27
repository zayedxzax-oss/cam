# cam
<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>كام</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;font-family:system-ui,-apple-system,"Segoe UI",sans-serif;background:#0b0d10;color:#e8eaed;min-height:100vh;display:flex;flex-direction:column}
video{width:100%;flex:1;background:#000;object-fit:cover;min-height:40vh}
#rv{object-fit:contain;display:none}
.bar{padding:10px 14px;font-size:14px;text-align:center;color:#9aa0a6}
.row{display:flex;gap:8px;padding:10px 12px calc(14px + env(safe-area-inset-bottom))}
button{flex:1;padding:14px 8px;border:0;border-radius:12px;background:#232830;color:#e8eaed;font-size:15px;font-family:inherit}
button:active{background:#333b45}
#start{background:#1f7a3f}
input{flex:2;padding:12px;border-radius:10px;border:1px solid #2a3038;background:#161a1f;color:#e8eaed;font-family:inherit;font-size:16px}
</style>
</head>
<body>
<video id="lv" autoplay muted playsinline webkit-playsinline hidden></video>
<div id="s1" class="bar">جاهز</div>
<div class="row" id="r1" hidden>
  <button id="start">تشغيل</button>
  <button id="flip">تبديل</button>
</div>

<video id="rv" autoplay playsinline controls></video>
<div id="s2" class="bar">—</div>
<div class="row" id="r2">
  <input id="code" placeholder="الكود">
  <button id="go">اتصال</button>
  <button id="rec" hidden>تسجيل</button>
</div>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
(function(){
var q=new URLSearchParams(location.search);
var isViewer=q.has('v');
var room=q.get('r')||('r'+Math.random().toString(36).slice(2,8));
var lv=document.getElementById('lv'), rv=document.getElementById('rv');
var s1=document.getElementById('s1'), s2=document.getElementById('s2');
var peer,stream,call,rec,facing='environment',started=false,tick=null;

function say1(t){ s1.textContent=t; }
function say2(t){ s2.textContent=t; }
function stopS(){ if(stream){ stream.getTracks().forEach(function(t){t.stop();}); stream=null; } }

/* ---------- وضع الكاميرا ---------- */
async function cam(){
  try{
    stopS();
    stream=await navigator.mediaDevices.getUserMedia({
      video:{facingMode:{ideal:facing},width:{ideal:1280}},
      audio:{echoCancellation:true,noiseSuppression:true}
    });
    lv.srcObject=stream;
    stream.getVideoTracks()[0].onended=function(){ if(started) setTimeout(cam,900); };
    say1('يعمل — الكود: '+room);
    if(call){call.close();call=null;}
    tryCall();
  }catch(e){ say1('تعذّر: '+e.name+' — اضغط تشغيل'); }
}

function tryCall(){
  if(!peer||peer.destroyed||!stream) return;
  if(call&&!call.closed) return;
  call=peer.call(room+'v',stream);
  call.on('close',function(){call=null;});
  call.on('error',function(){call=null;});
}

function start(){
  started=true;
  peer=new Peer(room,{debug:1});
  peer.on('open',function(){ tryCall(); tick=setInterval(tryCall,3000); });
  peer.on('error',function(){ setTimeout(function(){ try{peer.reconnect();}catch(_){} },2000); });
  peer.on('disconnected',function(){ setTimeout(function(){ try{peer.reconnect();}catch(_){} },2000); });
  cam();
}

/* ---------- وضع المشاهدة ---------- */
function connect(id){
  if(!id) return say2('اكتب الكود');
  if(peer) peer.destroy();
  peer=new Peer(id+'v',{debug:1});
  peer.on('open',function(){ say2('بانتظار الجهاز…'); });
  peer.on('error',function(e){ say2('خطأ: '+e.type); });
  peer.on('call',function(c){
    c.answer();
    c.on('stream',function(s){
      rv.srcObject=s; rv.style.display='block';
      document.getElementById('rec').hidden=false;
      say2('مباشر');
    });
  });
}

/* ---------- التهيئة ---------- */
if(isViewer){
  lv.hidden=true; s1.hidden=true; document.getElementById('r1').hidden=true;
  rv.style.display='none';
  if(q.get('r')){ document.getElementById('code').value=q.get('r'); connect(q.get('r')); }
  document.getElementById('go').onclick=function(){ connect(document.getElementById('code').value.trim()); };
  document.getElementById('rec').onclick=function(){
    if(rec){ rec.stop(); return; }
    if(!rv.srcObject) return say2('لا يوجد بث');
    var o={};
    if(window.MediaRecorder&&MediaRecorder.isTypeSupported('video/mp4')) o.mimeType='video/mp4';
    else if(window.MediaRecorder&&MediaRecorder.isTypeSupported('video/webm;codecs=vp8')) o.mimeType='video/webm;codecs=vp8';
    var parts=[],mr=new MediaRecorder(rv.srcObject,o);
    mr.ondataavailable=function(e){ if(e.data.size) parts.push(e.data); };
    mr.onstop=function(){
      var ext=(mr.mimeType.indexOf('mp4')>-1)?'mp4':'webm';
      var a=document.createElement('a');
      a.href=URL.createObjectURL(new Blob(parts,{type:mr.mimeType}));
      a.download='rec-'+Date.now()+'.'+ext; a.click();
      rec=null; document.getElementById('rec').textContent='تسجيل';
    };
    mr.start(1000); rec=mr; document.getElementById('rec').textContent='إيقاف';
  };
}else{
  rv.style.display='none'; s2.hidden=true; document.getElementById('r2').hidden=true;
  lv.hidden=false; document.getElementById('r1').hidden=false;
  document.getElementById('start').onclick=function(){ if(!started) start(); };
  document.getElementById('flip').onclick=function(){
    facing=(facing==='environment'?'user':'environment'); if(started) cam();
  };
  say1('اضغط تشغيل');
  document.addEventListener('visibilitychange',function(){
    if(document.visibilityState==='visible'&&started){
      if(!stream||!stream.getVideoTracks()[0]||stream.getVideoTracks()[0].readyState==='ended') cam();
      try{ peer.reconnect(); }catch(_){}
      tryCall();
    }
  });
}
})();
</script>
</body>
</html>
