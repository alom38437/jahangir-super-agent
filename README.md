# jahangir-super-agent
Friends, Dating, Chat and Premium Social Platform

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#070d1c">
<title>JAHANGIR AI SUPER AGENT</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#070d1c;color:#eaf2ff;font-family:Arial,sans-serif}
header{padding:20px 16px;text-align:center;background:#101b32;border-bottom:1px solid #24416b}
header h1{margin:0;color:#55c8ff;font-size:23px}
header p{font-size:12px;color:#9db6d8}
main{max-width:850px;margin:auto;padding:14px}
.card{background:#101b30;border:1px solid #243e63;border-radius:15px;padding:15px;margin-bottom:14px}
h2{font-size:17px;color:#63caff;margin:0 0 12px}
button,select,input,textarea{font:inherit}
button{border:0;border-radius:10px;padding:12px;background:#147bc0;color:white;font-weight:bold;cursor:pointer}
button:active{opacity:.7}
.secondary{background:#263a59}
.danger{background:#9c3547}
input,select,textarea{width:100%;padding:12px;background:#081326;border:1px solid #30496b;border-radius:9px;color:white;margin:5px 0 10px}
textarea{min-height:100px;resize:vertical}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:9px}
.agent{background:#0a172b;border:1px solid #294365;border-radius:10px;padding:12px;font-size:13px}
.agent b{display:block;color:#65caff;margin-bottom:5px}
.status{color:#7edda7;font-size:12px}
.orb{width:105px;height:105px;border-radius:50%;margin:12px auto;background:radial-gradient(circle,#6deaff,#1266a9 50%,#09142b 75%);box-shadow:0 0 35px #148edb;display:flex;align-items:center;justify-content:center;font-size:30px}
#chat{height:220px;overflow:auto;background:#071225;border-radius:10px;padding:10px;margin:10px 0;font-size:14px}
.msg{padding:9px;margin:7px 0;border-radius:9px;white-space:pre-wrap;overflow-wrap:anywhere}
.user{background:#153b60}
.bot{background:#17263b}
.small{font-size:12px;color:#9bb2d1}
.row{display:flex;gap:8px}
.row>*{flex:1;min-width:0}
.output{white-space:pre-wrap;background:#071225;padding:12px;border-radius:10px;min-height:65px;font-size:13px;overflow-wrap:anywhere}
footer{text-align:center;color:#8096b4;font-size:11px;padding:20px}
@media(max-width:380px){.grid{grid-template-columns:1fr}.row{flex-wrap:wrap}}
</style>
</head>
<body>
<header>
<h1>⚡ JAHANGIR AI</h1>
<p>SUPER AGENT · YOUR PERSONAL AI COMMAND CENTER</p>
<div class="status" id="systemStatus">SYSTEM READY · LOCAL V1</div>
</header>

<main>
<section class="card">
<h2>🎙️ JARVIS VOICE ASSISTANT</h2>
<div class="orb">J</div>
<div class="row">
<button onclick="startListening()">🎤 Speak</button>
<button class="secondary" onclick="stopListening()">Stop</button>
</div>
<label class="small">Default language</label>
<select id="language">
<option value="auto">Auto Detect</option>
<option value="hi-IN">हिंदी</option>
<option value="en-IN">English</option>
<option value="as-IN">অসমীয়া</option>
</select>
<label class="small">Voice speed</label>
<input id="speed" type="range" min="0.75" max="1.15" step="0.05" value="0.9">
<p class="small">Deep male voice is selected when your phone/browser offers a suitable voice. Availability depends on your device.</p>
<div id="chat">
<div class="msg bot">नमस्ते! मैं JAHANGIR AI का शुरुआती असिस्टेंट हूँ। आप बोलकर या लिखकर अपना काम बता सकते हैं।</div>
</div>
<div class="row">
<input id="command" placeholder="Type your command..." onkeydown="if(event.key==='Enter')sendCommand()">
<button onclick="sendCommand()">Send</button>
</div>
<button class="secondary" style="width:100%;margin-top:8px" onclick="clearChat()">Clear Chat</button>
</section>

<section class="card">
<h2>🤖 YOUR 8 AI AGENTS</h2>
<div class="grid">
<div class="agent"><b>01 · CEO Agent</b>Coordinates all agents</div>
<div class="agent"><b>02 · Personal Agent</b>Daily tasks and reminders</div>
<div class="agent"><b>03 · Research Agent</b>Research and information</div>
<div class="agent"><b>04 · Business Agent</b>Business planning and ideas</div>
<div class="agent"><b>05 · Creator Agent</b>Video and audio planning</div>
<div class="agent"><b>06 · Communication Agent</b>Messages and email drafts</div>
<div class="agent"><b>07 · Automation Agent</b>Approved task workflows</div>
<div class="agent"><b>08 · Security Agent</b>Permissions and activity log</div>
</div>
<p class="small">V1 agent roles are local workflows, not eight independent cloud AI models.</p>
</section>

<section class="card">
<h2>🎬 AI VIDEO & AUDIO STUDIO</h2>
<label>Video topic</label>
<input id="topic" placeholder="Example: Beauty of Assam">
<label>Video language</label>
<select id="videoLang">
<option value="Hindi">Hindi</option>
<option value="English">English</option>
<option value="Assamese">Assamese</option>
</select>
<label>Duration</label>
<select id="duration">
<option>30 seconds</option>
<option selected>60 seconds</option>
<option>90 seconds</option>
</select>
<label>Video style</label>
<select id="style">
<option>Documentary</option>
<option>Motivational</option>
<option>Educational</option>
<option>Travel and Nature</option>
<option>Business</option>
</select>
<button style="width:100%" onclick="makeScript()">✨ Create Video Script</button>
<div class="output" id="scriptOutput">Your video script will appear here.</div>
<div class="row" style="margin-top:9px">
<button class="secondary" onclick="copyScript()">Copy Script</button>
<button class="secondary" onclick="speakScript()">🔊 Speak Script</button>
</div>
<p class="small">This version creates a starter script. Actual AI video rendering, voice-file export and MP4 creation require a connected generation service.</p>
</section>

<section class="card">
<h2>📱 SOCIAL MEDIA PUBLISHING</h2>
<p class="small">Prepare your content, review it and publish manually. Direct account publishing will be added through official integrations.</p>
<div class="grid">
<button onclick="openSocial('youtube')">YouTube Studio</button>
<button onclick="openSocial('instagram')">Instagram</button>
<button onclick="openSocial('facebook')">Facebook</button>
</div>
<label>Publishing approval</label>
<select id="approval">
<option value="no">Not approved</option>
<option value="yes">I approve this content for publishing</option>
</select>
<button class="secondary" style="width:100%" onclick="approveContent()">Save Approval Status</button>
<div id="approvalStatus" class="small" style="margin-top:8px">No content approved.</div>
</section>

<section class="card">
<h2>⏰ PERSONAL REMINDERS</h2>
<label>Reminder message</label>
<input id="reminderText" placeholder="What should I remind you about?">
<label>Date and time</label>
<input type="datetime-local" id="reminderTime">
<button style="width:100%" onclick="addReminder()">Set Reminder</button>
<div id="reminders" class="small" style="margin-top:12px"></div>
<p class="small">Reminders in this starter version work while this page remains open. Browser notification permission may be requested.</p>
</section>

<section class="card">
<h2>🛡️ SECURITY & ACTIVITY LOG</h2>
<div id="activity" class="output">System started. No external accounts connected.</div>
<button class="secondary" style="width:100%;margin-top:9px" onclick="exportData()">Export My Local Data</button>
</section>
</main>
<footer>JAHANGIR AI SUPER AGENT · V1 · MOBILE WEB EDITION</footer>

<script>
const $=id=>document.getElementById(id);
let recognition=null;
let reminders=JSON.parse(localStorage.getItem("ja_reminders")||"[]");
let scriptText="";
let approved=false;

function log(text){
let a=$("activity");
a.textContent=new Date().toLocaleString()+" — "+text+"\n"+a.textContent;
localStorage.setItem("ja_activity",a.textContent);
}
$("activity").textContent=localStorage.getItem("ja_activity")||"System started.";

function addMessage(text,type){
let d=document.createElement("div");
d.className="msg "+type;
d.textContent=text;
$("chat").appendChild(d);
$("chat").scrollTop=$("chat").scrollHeight;
}
function detectLanguage(text){
if(/[\u0980-\u09FF]/.test(text))return "as-IN";
if(/[\u0900-\u097F]/.test(text))return "hi-IN";
return "en-IN";
}
function speak(text){
if(!("speechSynthesis" in window)){addMessage("Speech output is not supported by this browser.","bot");return;}
speechSynthesis.cancel();
let utter=new SpeechSynthesisUtterance(text);
let selected=$("language").value;
utter.lang=selected==="auto"?detectLanguage(text):selected;
utter.rate=Number($("speed").value);
let voices=speechSynthesis.getVoices();
let candidates=voices.filter(v=>v.lang.toLowerCase().startsWith(utter.lang.slice(0,2).toLowerCase()));
let male=candidates.find(v=>/male|david|daniel|google uk english male/i.test(v.name));
if(male)utter.voice=male;
speechSynthesis.speak(utter);
}
function stopListening(){
if(recognition)recognition.stop();
if("speechSynthesis" in window)speechSynthesis.cancel();
}
function startListening(){
const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
if(!SR){addMessage("Voice recognition is not available here. Try Chrome and allow microphone permission, or type your command.","bot");return;}
recognition=new SR();
let lang=$("language").value;
recognition.lang=lang==="auto"?"hi-IN":lang;
recognition.interimResults=false;
recognition.maxAlternatives=1;
recognition.onstart=()=>{$("systemStatus").textContent="LISTENING...";};
recognition.onresult=e=>{
let text=e.results[0][0].transcript;
$("command").value=text;
sendCommand();
};
recognition.onerror=e=>addMessage("Microphone: "+e.error,"bot");
recognition.onend=()=>{$("systemStatus").textContent="SYSTEM READY";};
recognition.start();
}
function reply(text,voice=true){
addMessage(text,"bot");
if(voice)speak(text);
}
function sendCommand(){
let text=$("command").value.trim();
if(!text)return;
$("command").value="";
addMessage(text,"user");
handleCommand(text);
}
function handleCommand(text){
let t=text.toLowerCase();
log("Command received: "+text);
if(/hello|hi|नमस्ते|हेलो|জয়|নমস্কাৰ/.test(t)){
reply("नमस्ते! JAHANGIR AI तैयार है। बताइए, आज क्या काम करना है।");return;
}
if(/video|वीडियो|ভিডিঅ/.test(t)){
$("topic").value=text;
reply("Creator Agent सक्रिय है। Video Studio में अपना विषय भरकर Create Video Script दबाएँ।");return;
}
if(/remind|याद|रिमाइंड|মনত/.test(t)){
reply("Personal Agent तैयार है। नीचे Reminder सेक्शन में संदेश और समय डालकर Set Reminder दबाएँ।");return;
}
if(/research|search|खोज|जानकारी|গৱেষণা/.test(t)){
reply("Research Agent के लिए विषय बताइए। इस शुरुआती वर्जन में लाइव वेब रिसर्च कनेक्ट नहीं है।");return;
}
if(/business|बिजनेस|व्यापार|ব্যৱসা/.test(t)){
reply("Business Agent तैयार है। अपना बिजनेस आइडिया लिखिए; मैं शुरुआती योजना बनाने में मदद कर सकता हूँ।");return;
}
if(/instagram|facebook|youtube|पोस्ट|publish|পোষ্ট/.test(t)){
reply("Publishing Agent तैयार है। पहले कंटेंट की समीक्षा करें और Approval Status सेट करें। अभी पोस्ट अपने हाथ से प्रकाशित करनी होगी।");return;
}
if(/time|समय|কিমান বাজে/.test(t)){
reply("अभी का समय "+new Date().toLocaleTimeString()+" है।");return;
}
if(/stop|बंद करो|চুপ/.test(t)){
stopListening();addMessage("Voice stopped.","bot");return;
}
reply("आपका आदेश मिला। इस V1 में यह काम अभी कनेक्ट नहीं है। मैं इसे Activity Log में दर्ज कर रहा हूँ। आप इसे Personal, Research, Business, Creator या Communication Agent के काम के रूप में बता सकते हैं।");
}
function makeScript(){
let topic=$("topic").value.trim();
if(!topic){alert("Please enter a video topic.");return;}
let lang=$("videoLang").value;
let duration=$("duration").value;
let style=$("style").value;
let scripts={
Hindi:`नमस्कार दोस्तों!\n\nआज हम जानेंगे: ${topic}।\n\n[दृश्य 1: विषय का आकर्षक परिचय]\n\n${topic} हमारे लिए क्यों खास है? इसके पीछे की कहानी, इसकी खूबसूरती और इससे जुड़ी महत्वपूर्ण बातें जानना बेहद दिलचस्प है।\n\n[दृश्य 2: मुख्य जानकारी और सुंदर दृश्य]\n\nयह थी हमारी आज की खास जानकारी। ऐसी और वीडियो के लिए हमें फॉलो करें। धन्यवाद!`,
English:`Hello everyone!\n\nToday we explore: ${topic}.\n\n[Scene 1: Strong visual introduction]\n\nWhat makes ${topic} special? Let's discover its story, important details and unique features.\n\n[Scene 2: Main facts and engaging visuals]\n\nThank you for watching. Follow us for more interesting videos!`,
Assamese:`নমস্কাৰ বন্ধুসকল!\n\nআজি আমি জানিম: ${topic}।\n\n[দৃশ্য ১: আকৰ্ষণীয় পৰিচয়]\n\n${topic} কিয় বিশেষ? ইয়াৰ কাহিনী আৰু গুৰুত্বপূৰ্ণ কথাবোৰ জানোঁ আহক।\n\n[দৃশ্য ২: মূল তথ্য আৰু সুন্দৰ দৃশ্য]\n\nভিডিঅ'টো চোৱাৰ বাবে ধন্যবাদ। এনে অধিক ভিডিঅ'ৰ বাবে আমাক অনুসৰণ কৰক।`
};
scriptText=`JAHANGIR AI — VIDEO DRAFT\nTopic: ${topic}\nLanguage: ${lang}\nDuration: ${duration}\nStyle: ${style}\n\n${scripts[lang]}\n\nNOTE: Verify facts and media rights before publishing.`;
$("scriptOutput").textContent=scriptText;
approved=false;
$("approval").value="no";
$("approvalStatus").textContent="New draft created. Approval required.";
log("Video script draft created: "+topic);
}
function copyScript(){
if(!scriptText){alert("Create a script first.");return;}
navigator.clipboard.writeText(scriptText).then(()=>alert("Script copied.")).catch(()=>alert("Copy not available. Select and copy the text."));
}
function speakScript(){
if(!scriptText){alert("Create a script first.");return;}
speak(scriptText);
}
function approveContent(){
if(!scriptText){alert("Create a script first.");return;}
approved=$("approval").value==="yes";
$("approvalStatus").textContent=approved?"Approval saved locally. You can now open a social platform and publish manually.":"Approval not given. Content is not approved.";
log(approved?"User approved content for manual publishing.":"Approval not given.");
}
function openSocial(platform){
let urls={
youtube:"https://studio.youtube.com/",
instagram:"https://www.instagram.com/",
facebook:"https://www.facebook.com/"
};
if(platform==="youtube"||platform==="instagram"||platform==="facebook"){
window.open(urls[platform],"_blank");
log("Opened "+platform+" website.");
}
}
function addReminder(){
let message=$("reminderText").value.trim();
let time=$("reminderTime").value;
if(!message||!time){alert("Enter reminder message and time.");return;}
let date=new Date(time);
if(date<=new Date()){alert("Choose a future time.");return;}
reminders.push({message,time:date.getTime(),done:false});
saveReminders();
$("reminderText").value="";
renderReminders();
log("Reminder created: "+message);
if("Notification" in window&&Notification.permission==="default"){
Notification.requestPermission();
}
}
function saveReminders(){localStorage.setItem("ja_reminders",JSON.stringify(reminders));}
function renderReminders(){
$("reminders").innerHTML="";
reminders.forEach((r,i)=>{
let d=document.createElement("div");
d.style.padding="8px";
d.style.borderBottom="1px solid #294365";
d.textContent=(r.done?"✓ ":"⏰ ")+r.message+" — "+new Date(r.time).toLocaleString();
let b=document.createElement("button");
b.textContent="Delete";b.className="danger";b.style.marginLeft="8px";b.style.padding="6px";
b.onclick=()=>{reminders.splice(i,1);saveReminders();renderReminders();};
d.appendChild(b);$("reminders").appendChild(d);
});
}
function checkReminders(){
let now=Date.now();
reminders.forEach(r=>{
if(!r.done&&r.time<=now){
r.done=true;
if("Notification" in window&&Notification.permission==="granted"){
new Notification("JAHANGIR AI Reminder",{body:r.message});
}
addMessage("Reminder: "+r.message,"bot");
speak("Reminder. "+r.message);
log("Reminder triggered: "+r.message);
}
});
saveReminders();
}
function exportData(){
let data={reminders,activity:$("activity").textContent,script:scriptText};
let blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});
let url=URL.createObjectURL(blob);
let a=document.createElement("a");a.href=url;a.download="jahangir-ai-data.json";a.click();
URL.revokeObjectURL(url);
}
function clearChat(){$("chat").innerHTML="";}
renderReminders();
setInterval(checkReminders,10000);
if("speechSynthesis" in window)speechSynthesis.onvoiceschanged=()=>{};
log("JAHANGIR AI V1 initialized.");
</script>
</body>
</html>

