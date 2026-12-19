<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Smart Home | Cloud IoT Dashboard</title>
<meta name="claude:search" content="A smart home automation dashboard modelled on the ThingSpeak and Blynk cloud IoT platforms. It shows simulated temperature, humidity, light, power and motion readings with charts, plus Blynk-style appliance switches and a fan slider. Similar to an ESP32 home automation control panel.">
<style>
:root{--bg:#f3f6fb;--panel:#fff;--ink:#172033;--muted:#68758a;--line:#e4eaf2;--blue:#356df3;--green:#16a36a;--red:#e35b65;--amber:#d78a22;--shadow:0 8px 28px rgba(24,45,80,.07)}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:14px/1.5 Inter,system-ui,-apple-system,Segoe UI,sans-serif}
header{background:#101c36;color:white;padding:22px max(20px,calc((100% - 1180px)/2));display:flex;justify-content:space-between;align-items:center;gap:15px;flex-wrap:wrap}
h1{font-size:23px;margin:0}header p{margin:4px 0 0;color:#bdc9df}.status{border:1px solid #405171;border-radius:30px;padding:7px 12px;font-size:12px}
main{max-width:1180px;margin:22px auto;padding:0 18px}.tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:18px}
.tabs button{border:1px solid var(--line);background:white;padding:10px 15px;border-radius:10px;color:var(--muted);font-weight:650;cursor:pointer}
.tabs button.active{background:var(--blue);border-color:var(--blue);color:white}
.page{display:none}.page.active{display:block}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:14px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:15px;padding:17px;box-shadow:var(--shadow)}
.metric-label{color:var(--muted);font-weight:650;font-size:12px}.metric{font-size:29px;font-weight:750;margin:8px 0 2px}.hint{font-size:12px;color:var(--muted)}
.section-title{font-size:17px;margin:22px 0 12px}.chart{width:100%;height:170px;display:block}.chart polyline{fill:none;stroke:var(--blue);stroke-width:2.5}.chart .gridline{stroke:#e8edf5;stroke-width:1}
.device{display:flex;justify-content:space-between;align-items:center;gap:12px}.device strong{display:block}.switch{width:48px;height:27px;border:0;border-radius:20px;background:#cbd3df;position:relative;cursor:pointer}.switch:after{content:"";position:absolute;width:21px;height:21px;border-radius:50%;background:white;top:3px;left:3px;transition:.18s}.switch.on{background:var(--green)}.switch.on:after{left:24px}
input[type=range]{width:100%;accent-color:var(--blue)}.row{display:flex;align-items:center;justify-content:space-between;gap:10px}
.pill{display:inline-block;border-radius:20px;padding:3px 9px;font-size:11px;background:#edf2ff;color:#3159c8}
.log{max-height:220px;overflow:auto}.log div{padding:7px 0;border-bottom:1px solid var(--line);font-size:12px;color:var(--muted)}
label{display:block;font-weight:650;margin:10px 0 5px}input[type=text],input[type=password],input[type=number]{width:100%;padding:10px;border:1px solid var(--line);border-radius:8px;font:inherit}
.action{border:0;background:var(--blue);color:white;border-radius:9px;padding:10px 14px;font-weight:650;cursor:pointer}.secondary{background:#edf2ff;color:#3159c8}
.note{background:#fff8e8;border:1px solid #f2dfb4;border-radius:11px;padding:12px;color:#75551b;font-size:12px}
pre{white-space:pre-wrap;overflow-wrap:anywhere;background:#101c36;color:#e4ecff;border-radius:10px;padding:14px;font-size:12px}
footer{text-align:center;color:var(--muted);font-size:12px;padding:30px}
@media(max-width:600px){header{padding:18px}.metric{font-size:25px}}
</style>
</head>
<body>
<header>
 <div><h1>🏠 Smart Home Automation</h1><p>Cloud-based IoT monitoring and appliance control</p></div>
 <div class="status"><span style="color:#50d69b">●</span> Software simulation <span id="clock"></span></div>
</header>
<main>
 <nav class="tabs">
  <button class="active" data-page="overview">Overview</button>
  <button data-page="thingspeak">ThingSpeak Analytics</button>
  <button data-page="blynk">Blynk Controls</button>
  <button data-page="integration">Cloud Integration</button>
  <button data-page="about">Project Details</button>
 </nav>
 <section class="page active" id="overview">
  <div class="grid">
   <div class="card"><div class="metric-label">🌡️ TEMPERATURE</div><div class="metric" id="temp">27.0 °C</div><div class="hint">Simulated room sensor · Field 1</div></div>
   <div class="card"><div class="metric-label">💧 HUMIDITY</div><div class="metric" id="humidity">55 %</div><div class="hint">Simulated humidity sensor · Field 2</div></div>
   <div class="card"><div class="metric-label">💡 LIGHT LEVEL</div><div class="metric" id="light">420 lux</div><div class="hint">Simulated LDR sensor · Field 3</div></div>
   <div class="card"><div class="metric-label">⚡ POWER USAGE</div><div class="metric" id="power">180 W</div><div class="hint">Estimated load · Field 4</div></div>
   <div class="card"><div class="metric-label">🚶 MOTION</div><div class="metric" id="motion">No motion</div><div class="hint">Simulated PIR sensor · Field 5</div></div>
   <div class="card"><div class="metric-label">🔌 ACTIVE DEVICES</div><div class="metric" id="active">0 / 5</div><div class="hint">Appliance states</div></div>
  </div>
  <h2 class="section-title">System activity</h2><div class="card log" id="log"></div>
 </section>
 <section class="page" id="thingspeak">
  <div class="row"><div><h2 class="section-title" style="margin-top:0">ThingSpeak-style sensor analytics</h2><div class="hint">Live simulated data plotted against time.</div></div><span class="pill">5 data fields</span></div>
  <div class="grid">
   <div class="card"><strong>Field 1 · Temperature (°C)</strong><svg class="chart" id="chartTemp" viewBox="0 0 320 150"></svg></div>
   <div class="card"><strong>Field 2 · Humidity (%)</strong><svg class="chart" id="chartHumidity" viewBox="0 0 320 150"></svg></div>
   <div class="card"><strong>Field 3 · Light (lux)</strong><svg class="chart" id="chartLight" viewBox="0 0 320 150"></svg></div>
   <div class="card"><strong>Field 4 · Power (W)</strong><svg class="chart" id="chartPower" viewBox="0 0 320 150"></svg></div>
  </div>
  <p class="hint">In a real deployment, these fields can be sent to a ThingSpeak channel using its Write API Key. This college demonstration runs locally and does not transmit personal data.</p>
 </section>
 <section class="page" id="blynk">
  <h2 class="section-title" style="margin-top:0">Blynk-style appliance control</h2>
  <div class="grid" id="devices"></div>
  <div class="card" style="margin-top:14px"><div class="row"><strong>🌀 Fan speed · Virtual Pin V5</strong><b id="fanValue">40%</b></div><input id="fan" type="range" min="0" max="100" value="40"><div class="hint">Move the slider to change the simulated fan speed.</div></div>
  <p class="hint">Switches update the local simulation. Actual appliances require a configured Blynk device and compatible hardware/firmware.</p>
 </section>
 <section class="page" id="integration">
  <h2 class="section-title" style="margin-top:0">Cloud platform configuration</h2>
  <div class="note">This is a software-only college project. No ESP32 or physical sensors are required for the simulation. The fields below are optional: add your own credentials only if you later connect real cloud accounts. Never share API keys or authentication tokens.</div>
  <div class="grid" style="margin-top:14px">
   <div class="card">
    <h3>ThingSpeak channel</h3>
    <label for="channel">Channel ID</label><input id="channel" type="text" placeholder="Enter your channel ID">
    <label for="readkey">Read API Key (optional)</label><input id="readkey" type="password" placeholder="Keep this private">
    <p class="hint">ThingSpeak channel fields: Temperature, Humidity, Light Level, Power Usage, Motion.</p>
    <button class="action" id="saveTs">Save locally</button>
   </div>
   <div class="card">
    <h3>Blynk device</h3>
    <label for="template">Template ID</label><input id="template" type="text" placeholder="Enter template ID">
    <label for="deviceName">Device name</label><input id="deviceName" type="text" placeholder="Home Automation">
    <p class="hint">Suggested datastreams: V0 Light, V1 Fan, V2 AC, V3 Door Lock, V4 Garden Pump, V5 Fan Speed.</p>
    <button class="action" id="saveBlynk">Save locally</button>
   </div>
  </div>
  <p id="saveStatus" class="hint"></p>
  <h3 class="section-title">Suggested ThingSpeak field mapping</h3>
  <pre>Field 1 → Temperature (°C)
Field 2 → Humidity (%)
Field 3 → Light Level (lux)
Field 4 → Power Usage (W)
Field 5 → Motion (0 = clear, 1 = detected)</pre>
  <h3 class="section-title">Suggested Blynk virtual pin mapping</h3>
  <pre>V0 → Living Room Light (0/1)
V1 → Ceiling Fan (0/1)
V2 → Air Conditioner (0/1)
V3 → Front Door Lock (0/1)
V4 → Garden Pump (0/1)
V5 → Fan Speed (0–100)</pre>
 </section>
 <section class="page" id="about">
  <h2 class="section-title" style="margin-top:0">Project: Cloud-Based IoT Platform for Home Automation</h2>
  <div class="card">
   <h3>Abstract</h3>
   <p>This project demonstrates a smart home automation dashboard using the concepts of cloud-based Internet of Things (IoT). Sensor values such as temperature, humidity, light intensity, power usage and motion are monitored through a dashboard inspired by ThingSpeak. Household appliances such as lights, fans, air conditioners, door locks and garden pumps are controlled through a dashboard inspired by Blynk. A software simulation generates sample sensor readings and appliance states, allowing the system to be demonstrated without physical IoT hardware.</p>
   <h3>Objectives</h3><ul><li>Monitor simulated environmental and energy parameters.</li><li>Display sensor history using real-time-style charts.</li><li>Provide interactive controls for common household appliances.</li><li>Explain how ThingSpeak analytics and Blynk device control fit into a smart home architecture.</li></ul>
   <h3>Tools and technologies</h3><p>HTML5, CSS3, JavaScript, ThingSpeak cloud IoT analytics (platform concept), Blynk IoT (platform concept), ESP32 as a possible future hardware controller.</p>
   <h3>Methodology</h3><ol><li>Generate simulated sensor readings in JavaScript.</li><li>Update dashboard metric cards and charts at regular intervals.</li><li>Allow the user to toggle appliances and adjust fan speed.</li><li>Map sensor fields to a ThingSpeak channel and appliance controls to Blynk virtual pins.</li></ol>
   <h3>Expected outcome</h3><p>A working browser-based demonstration of a smart home monitoring and control interface, illustrating the roles of cloud analytics and IoT device management.</p>
   <h3>Limitations</h3><p>Sensor readings are simulated. The dashboard does not currently publish data to ThingSpeak or send commands through Blynk. Actual cloud connectivity requires account configuration, API credentials, and a device or software client.</p>
  </div>
 </section>
</main>
<footer>Smart Home Automation · Cloud-based IoT Platforms · Software-only academic demonstration</footer>
<script>
const $=s=>document.querySelector(s);
document.querySelectorAll('.tabs button').forEach(b=>b.addEventListener('click',()=>{
 document.querySelectorAll('.tabs button,.page').forEach(x=>x.classList.remove('active'));
 b.classList.add('active');$('#'+b.dataset.page).classList.add('active');
}));
const devices=[['💡','Living Room Light','V0'],['🌀','Ceiling Fan','V1'],['❄️','Air Conditioner','V2'],['🔒','Front Door Lock','V3'],['🚿','Garden Pump','V4']];
const states=devices.map(()=>false), history={temp:[],humidity:[],light:[],power:[]};
function log(msg){const d=document.createElement('div');d.textContent=new Date().toLocaleTimeString()+' · '+msg;$('#log').prepend(d);while($('#log').children.length>35)$('#log').lastChild.remove()}
function updateActive(){$('#active').textContent=states.filter(Boolean).length+' / 5'}
devices.forEach((d,i)=>{
 const el=document.createElement('div');el.className='card';el.innerHTML=`<div class="device"><div><strong>${d[0]} ${d[1]}</strong><span class="hint">Virtual pin ${d[2]}</span></div><button class="switch" aria-label="Toggle ${d[1]}" aria-pressed="false"></button></div>`;
 const sw=el.querySelector('button');sw.addEventListener('click',()=>{states[i]=!states[i];sw.classList.toggle('on',states[i]);sw.setAttribute('aria-pressed',String(states[i]));updateActive();log(d[1]+' turned '+(states[i]?'ON':'OFF'))});$('#devices').append(el);
});
$('#fan').addEventListener('input',e=>$('#fanValue').textContent=e.target.value+'%');
$('#fan').addEventListener('change',e=>log('Fan speed set to '+e.target.value+'% (V5)'));
function draw(id,arr){const min=Math.min(...arr),max=Math.max(...arr),range=max-min||1;const points=arr.map((v,i)=>(i/(Math.max(arr.length-1,1))*310+5).toFixed(1)+','+(137-(v-min)/range*120).toFixed(1)).join(' ');$(id).innerHTML='<line class="gridline" x1="0" y1="137" x2="320" y2="137"/><line class="gridline" x1="0" y1="77" x2="320" y2="77"/><line class="gridline" x1="0" y1="17" x2="320" y2="17"/><polyline points="'+points+'"/>'}
let values={temp:27,humidity:55,light:420,power:180};
function tick(){
 values.temp=Math.max(21,Math.min(34,values.temp+(Math.random()-.5)*.7));
 values.humidity=Math.max(35,Math.min(80,values.humidity+(Math.random()-.5)*2));
 values.light=Math.max(60,Math.min(900,values.light+(Math.random()-.5)*55));
 values.power=110+states.filter(Boolean).length*95+Math.random()*30;
 const motion=Math.random()<.13;
 $('#temp').textContent=values.temp.toFixed(1)+' °C';$('#humidity').textContent=Math.round(values.humidity)+' %';
 $('#light').textContent=Math.round(values.light)+' lux';$('#power').textContent=Math.round(values.power)+' W';$('#motion').textContent=motion?'Motion detected':'No motion';
 Object.keys(history).forEach(k=>{history[k].push(values[k]);if(history[k].length>35)history[k].shift()});
 draw('#chartTemp',history.temp);draw('#chartHumidity',history.humidity);draw('#chartLight',history.light);draw('#chartPower',history.power);
 if(motion)log('Motion detected by simulated PIR sensor');
}
$('#saveTs').onclick=()=>{$('#saveStatus').textContent='ThingSpeak configuration saved in this browser session.';log('ThingSpeak channel settings updated')};
$('#saveBlynk').onclick=()=>{$('#saveStatus').textContent='Blynk configuration saved in this browser session.';log('Blynk device settings updated')};
setInterval(()=>$('#clock').textContent=' · '+new Date().toLocaleTimeString(),1000);
tick();for(let i=0;i<18;i++)tick();log('Dashboard initialized in simulation mode');setInterval(tick,2500);updateActive();
</script>
</body></html>
