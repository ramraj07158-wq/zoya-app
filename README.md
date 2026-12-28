
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#07111f">
<title>ZOYA AI</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#07111f;color:white;
 font-family:Arial,sans-serif;
}
header{
 text-align:center;padding:22px;
 background:linear-gradient(135deg,#102d50,#061321);
 border-bottom:1px solid #23628b;
}
.logo{font-size:35px;color:#42d9ff;font-weight:bold}
header p{color:#a8c5df}
main{max-width:750px;margin:auto;padding:14px}
.card{
 background:#10243b;border:1px solid #244767;
 border-radius:16px;padding:16px;margin-bottom:15px;
}
h3{color:#42d9ff}
button{
 background:#087eae;color:white;border:0;
 border-radius:10px;padding:13px 17px;
 margin:4px;font-size:15px;cursor:pointer;
}
input,textarea{
 width:100%;padding:14px;border-radius:10px;
 border:1px solid #42617f;background:#071827;
 color:white;margin:8px 0;font-size:15px;
}
textarea{min-height:110px}
#chat{
 height:300px;overflow-y:auto;
 background:#071827;border-radius:12px;padding:12px;
}
.msg{padding:12px;margin:8px 0;border-radius:12px;
 white-space:pre-wrap;overflow-wrap:anywhere}
.user{background:#16476b;text-align:right}
.bot{background:#18334c}
pre{
 white-space:pre-wrap;overflow-wrap:anywhere;
 background:#071827;padding:12px;border-radius:10px;
 max-height:400px;overflow:auto;
}
iframe{
 width:100%;height:300px;background:white;
 border:0;border-radius:10px;
}
.small{font-size:12px;color:#a8c5df}
</style>
</head>
<body>
<header>
 <div class="logo">✦ ZOYA AI ✦</div>
 <h2>Your Personal Assistant</h2>
 <p id="status">Hello Boss! Zoya तैयार है ❤️</p>
</header>

<main>
<section class="card">
<h3>🎤 Voice Assistant</h3>
<button onclick="listen()">🎙️ बोलकर पूछें</button>
<button onclick="stopVoice()">आवाज बंद करें</button>
<p id="voiceText">माइक्रोफोन दबाकर बोलिए Boss।</p>
</section>

<section class="card">
<h3>💬 Zoya AI Chat</h3>
<div id="chat">
<div class="msg bot">नमस्ते Boss! मैं Zoya हूँ। बताइए क्या करना है?</div>
</div>
<input id="question" placeholder="Boss, यहाँ अपना सवाल लिखें...">
<button onclick="sendMessage()">भेजें ➤</button>
<button onclick="clearChat()">चैट साफ करें</button>
<p class="small">AI जवाब के लिए नीचे API सेटिंग जरूरी है।</p>
</section>

<section class="card">
<h3>⚙️ AI API सेटिंग</h3>
<input id="api" type="password" placeholder="अपनी AI API Key यहाँ डालें">
<input id="endpoint" placeholder="AI API endpoint">
<input id="model" placeholder="AI Model का नाम">
<button onclick="saveSettings()">सेटिंग सेव करें</button>
<p class="small">API Key को सार्वजनिक HTML में रखना सुरक्षित नहीं है। असली उपयोग के लिए इसे अपने सुरक्षित Backend में रखें।</p>
</section>

<section class="card">
<h3>🌐 Zoya Website Builder</h3>
<textarea id="idea" placeholder="Boss, कैसी वेबसाइट बनानी है? जैसे ऑनलाइन दुकान, स्कूल, गेमिंग वेबसाइट..."></textarea>
<button onclick="buildWebsite()">वेबसाइट बनाएँ</button>
<button onclick="downloadWebsite()">HTML डाउनलोड करें</button>
<h4>वेबसाइट कोड</h4>
<pre id="websiteCode">यहाँ वेबसाइट का कोड बनेगा।</pre>
<h4>Live Preview</h4>
<iframe id="preview" title="Website Preview"></iframe>
</section>

<section class="card">
<h3>ℹ️ Zoya की जानकारी</h3>
<p>नाम: Zoya AI</p>
<p>मालिक: Boss</p>
<p>भाषा: हिंदी / भोजपुरी / English</p>
<p>काम: AI Chat, Voice और Website Builder</p>
</section>
</main>

<script>
let recognition=null;
let generatedCode="";

function speak(text){
 if(!("speechSynthesis" in window))return;
 speechSynthesis.cancel();
 let u=new SpeechSynthesisUtterance(text);
 u.lang="hi-IN";
 speechSynthesis.speak(u);
}

function listen(){
 const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
 if(!SR){
 alert("इस ब्राउज़र में Voice Recognition उपलब्ध नहीं है। Chrome में कोशिश करें।");
 return;
 }
 recognition=new SR();
 recognition.lang="hi-IN";
 recognition.onresult=function(e){
 let t=e.results[0][0].transcript;
 document.getElementById("voiceText").textContent=t;
 document.getElementById("question").value=t;
 sendMessage();
 };
 recognition.onerror=function(){
 document.getElementById("status").textContent="माइक्रोफोन की अनुमति जाँचें।";
 };
 recognition.start();
}
function stopVoice(){
 if(recognition)recognition.stop();
 speechSynthesis.cancel();
}
function addMessage(t,type){
 let d=document.createElement("div");
 d.className="msg "+type;
 d.textContent=t;
 let c=document.getElementById("chat");
 c.appendChild(d);
 c.scrollTop=c.scrollHeight;
}
function clearChat(){
 document.getElementById("chat").innerHTML="";
 addMessage("नमस्ते Boss! बताइए क्या करना है?","bot");
}
function saveSettings(){
 alert("सेटिंग इस ब्राउज़र में सुरक्षित रखने के लिए Backend सेटअप जरूरी है।");
}
async function sendMessage(){
 let input=document.getElementById("question");
 let q=input.value.trim();
 if(!q)return;
 input.value="";
 addMessage(q,"user");
 document.getElementById("status").textContent="Zoya सोच रही है...";
 let answer="Boss, आपका संदेश मिल गया। असली AI जवाब के लिए सुरक्षित Backend और AI API जोड़ना जरूरी है। अभी मैं इस संस्करण में बिना API के सामान्य चैट और वेबसाइट का नमूना बना सकती हूँ।";
 addMessage(answer,"bot");
 document.getElementById("status").textContent="Zoya तैयार है ❤️";
 speak(answer);
}
function buildWebsite(){
 let idea=document.getElementById("idea").value.trim();
 if(!idea){
 alert("Boss, पहले वेबसाइट का नाम और जानकारी लिखिए।");
 return;
 }
 let safe=idea.replace(/[&<>"']/g,function(c){
 return {"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c];
 });
 generatedCode=`<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>${safe}</title>
<style>
body{margin:0;font-family:Arial;background:#edf4ff;color:#172b45;text-align:center}
header{background:#102e50;color:white;padding:55px 15px}
section{padding:40px 15px}
button{padding:14px 25px;border:0;border-radius:8px;background:#087eae;color:white}
</style>
</head>
<body>
<header>
<h1>${safe}</h1>
<p>आपका स्वागत है!</p>
</header>
<section>
<h2>हमारे बारे में</h2>
<p>${safe} के लिए बनाई गई आपकी वेबसाइट।</p>
<button onclick="alert('धन्यवाद!')">संपर्क करें</button>
</section>
</body>
</html>`;
 document.getElementById("websiteCode").textContent=generatedCode;
 document.getElementById("preview").srcdoc=generatedCode;
}
function downloadWebsite(){
 if(!generatedCode){
 alert("पहले वेबसाइट बनाएँ।");
 return;
 }
 let blob=new Blob([generatedCode],{type:"text/html"});
 let url=URL.createObjectURL(blob);
 let a=document.createElement("a");
 a.href=url;a.download="zoya-website.html";
 a.click();
 URL.revokeObjectURL(url);
}
</script>
</body>
</html>
