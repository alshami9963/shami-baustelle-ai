<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shami Baustelle AI</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#111827;
color:#fff;
}

header{
background:#1f2937;
padding:20px;
display:flex;
justify-content:space-between;
align-items:center;
}

header h1{
color:#fbbf24;
}

nav button{
margin-left:10px;
padding:10px 15px;
background:#374151;
color:#fff;
border:none;
border-radius:8px;
cursor:pointer;
}

.container{
padding:20px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
gap:15px;
margin-top:20px;
}

.card{
background:#1f2937;
padding:20px;
border-radius:12px;
}

.card h2{
color:#fbbf24;
margin-bottom:10px;
}

table{
width:100%;
margin-top:20px;
border-collapse:collapse;
}

th,td{
padding:12px;
border-bottom:1px solid #374151;
}

input,select{
width:100%;
padding:12px;
margin-top:10px;
background:#1f2937;
color:white;
border:none;
border-radius:8px;
}

.action{
margin-top:15px;
padding:12px;
width:100%;
background:#fbbf24;
border:none;
border-radius:8px;
font-weight:bold;
cursor:pointer;
}

#login{
display:flex;
justify-content:center;
align-items:center;
height:100vh;
}

.login-box{
background:#1f2937;
padding:30px;
width:320px;
border-radius:15px;
}

.login-btn{
width:100%;
padding:12px;
margin-top:10px;
background:#fbbf24;
border:none;
border-radius:8px;
font-weight:bold;
cursor:pointer;
}
</style>

</head>

<body>

<div id="login">

<div class="login-box">

<h2>Shami Baustelle AI</h2>

<input id="user" placeholder="Benutzername">

<input id="pass" type="password" placeholder="Passwort">

<button class="login-btn" onclick="login()">
Anmelden
</button>

<p style="margin-top:15px;">
admin / 1234
</p>

</div>

</div>

<div id="app" style="display:none;">

<header>

<h1>Shami Baustelle AI</h1>

<nav>

<button>Dashboard</button>

<button>Mitarbeiter</button>

<button>Baustellen</button>

<button>Kalender</button>

<button>Lohn</button>

<button>KI</button>

</nav>

</header>

<div class="container">

<div class="cards">

<div class="card">
<h2>12</h2>
<p>Mitarbeiter</p>
</div>

<div class="card">
<h2>4</h2>
<p>Baustellen</p>
</div>

<div class="card">
<h2>86 h</h2>
<p>Heute</p>
</div>

<div class="card">
<h2>18.450 €</h2>
<p>Monatslohn</p>
</div>

</div>

<h2 style="margin-top:40px;">Mitarbeiter</h2>

<input id="name" placeholder="Name">

<input id="rate" placeholder="Stundenlohn">

<button class="action" onclick="addWorker()">
+ Mitarbeiter
</button>

<table id="workerTable">

<tr>

<th>Name</th>

<th>Stunden</th>

<th>Stundenlohn</th>

<th>Lohn</th>

</tr>

<tr>

<td>Ali</td>

<td>176</td>

<td>22 €</td>

<td>3872 €</td>

</tr>

<tr>

<td>Ahmed</td>

<td>170</td>

<td>24 €</td>

<td>4080 €</td>

</tr>

</table>const aiReplies = {
  "stunden": "Heute wurden insgesamt 86 Stunden gearbeitet.",
  "lohn": "Der aktuelle Monatslohn beträgt 18.450 €.",
  "überstunden": "Ahmed hat 18 Überstunden.",
  "baustellen": "Aktiv: München Zentrum, Dachau, Freising.",
  "mitarbeiter": "Es sind aktuell 12 Mitarbeiter registriert."
};

function askAI() {
  const input = document.getElementById("aiInput").value.toLowerCase();
  let answer = "Diese Frage kenne ich noch nicht.";

  for (const key in aiReplies) {
    if (input.includes(key)) {
      answer = aiReplies[key];
      break;
    }
  }

  document.getElementById("aiAnswer").innerHTML = answer;
}<hr style="margin:40px 0;">

<h2>🏗 Baustellen</h2>

<input id="siteName" placeholder="Baustellenname">

<input id="siteAddress" placeholder="Adresse">

<select id="siteStatus">
<option>🟢 Aktiv</option>
<option>🟡 Pause</option>
<option>🔴 Fertig</option>
</select>

<input id="siteWorkers" type="number" placeholder="Mitarbeiter">

<button class="action" onclick="addSite()">
+ Baustelle
</button>

<table id="siteTable">

<tr>

<th>Name</th>

<th>Adresse</th>

<th>Status</th>

<th>Mitarbeiter</th>

</tr>

<tr>

<td>München Zentrum</td>

<td>München</td>

<td>🟢 Aktiv</td>

<td>5</td>

</tr>

</table>

<hr style="margin:40px 0;">

<h2>📅 Stunden</h2>

<select id="worker">

<option>Ali</option>

<option>Ahmed</option>

<option>Mahmoud</option>

</select>

<input type="date" id="date">

<input type="number" id="hours" placeholder="Stunden">

<input type="number" id="hourRate" placeholder="Stundenlohn">

<button class="action" onclick="saveHours()">
Stunden speichern
</button>

<table id="hoursTable">

<tr>

<th>Mitarbeiter</th>

<th>Datum</th>

<th>Stunden</th>

<th>€/h</th>

<th>Lohn</th>

</tr>

</table>

</div>

</div>

<script>

function login(){

let u=document.getElementById("user").value;

let p=document.getElementById("pass").value;

if(u=="admin" && p=="1234"){

document.getElementById("login").style.display="none";

document.getElementById("app").style.display="block";

}else{

alert("Login falsch");

}

}

function addWorker(){

let n=document.getElementById("name").value;

let r=document.getElementById("rate").value;

if(n==""||r=="") return;

let t=document.getElementById("workerTable");

let row=t.insertRow(-1);

row.insertCell(0).innerHTML=n;

row.insertCell(1).innerHTML="0";

row.insertCell(2).innerHTML=r+" €";

row.insertCell(3).innerHTML="0 €";

document.getElementById("name").value="";

document.getElementById("rate").value="";

}

function addSite(){

let n=document.getElementById("siteName").value;

let a=document.getElementById("siteAddress").value;

let s=document.getElementById("siteStatus").value;

let w=document.getElementById("siteWorkers").value;

if(n==""||a=="") return;

let t=document.getElementById("siteTable");

let row=t.insertRow(-1);

row.insertCell(0).innerHTML=n;

row.insertCell(1).innerHTML=a;

row.insertCell(2).innerHTML=s;

row.insertCell(3).innerHTML=w;

document.getElementById("siteName").value="";

document.getElementById("siteAddress").value="";

document.getElementById("siteWorkers").value="";

}

function saveHours(){

let worker=document.getElementById("worker").value;

let date=document.getElementById("date").value;

let hours=parseFloat(document.getElementById("hours").value);

let rate=parseFloat(document.getElementById("hourRate").value);

if(!date||isNaN(hours)||isNaN(rate)) return;

let salary=hours*rate;

let t=document.getElementById("hoursTable");

let row=t.insertRow(-1);

row.insertCell(0).innerHTML=worker;

row.insertCell(1).innerHTML=date;

row.insertCell(2).innerHTML=hours;

row.insertCell(3).innerHTML=rate.toFixed(2)+" €";

row.insertCell(4).innerHTML=salary.toFixed(2)+" €";

document.getElementById("date").value="";

document.getElementById("hours").value="";

document.getElementById("hourRate").value="";

}

</script>

</body>

</html><hr style="margin:40px 0;">

<h2>🤖 Shami AI</h2>

<input id="aiInput" placeholder="Frage eingeben...">

<button class="action" onclick="askAI()">
Fragen
</button>

<div id="aiAnswer"
style="
margin-top:20px;
padding:20px;
background:#1f2937;
border-radius:12px;">
Hallo 👋 Ich bin Shami AI.
</div>

<hr style="margin:40px 0;">

<h2>📍 Karte</h2>

<div style="
height:300px;
background:#1f2937;
display:flex;
justify-content:center;
align-items:center;
border-radius:12px;">
Google Maps kommt in der nächsten Version.
</div><!-- Ende der Shami Baustelle AI Demo -->

<script>

function showSalary(){

let total=0;

let rows=document.querySelectorAll("#hoursTable tr");

rows.forEach((row,index)=>{

if(index>0){

let value=row.cells[4].innerHTML;

total+=parseFloat(value);

}

});

alert("Gesamtlohn: "+total.toFixed(2)+" €");

}

</script>

<hr style="margin:40px 0;">

<h2>💶 Lohnabrechnung</h2>

<button class="action" onclick="showSalary()">
Monatslohn berechnen
</button>


<div style="
margin-top:20px;
background:#1f2937;
padding:20px;
border-radius:12px;">

<p>
Automatische Berechnung:
</p>

<p>
Stunden × Stundenlohn = Gesamtlohn
</p>

</div><hr style="margin:40px 0;">

<h2>⚙️ Einstellungen</h2>

<div style="
background:#1f2937;
padding:20px;
border-radius:12px;
margin-top:15px;
">

<p>Firma: Shami Bau GmbH</p>

<p>Version: Demo 1.0</p>

<p>Status: 🟢 Online</p>

</div>


<hr style="margin:40px 0;">

<h2>📊 Monatsübersicht</h2>

<table>

<tr>

<th>Bereich</th>

<th>Wert</th>

</tr>

<tr>

<td>Mitarbeiter</td>

<td>12 Personen</td>

</tr>

<tr>

<td>Baustellen</td>

<td>4 Aktiv</td>

</tr>

<tr>

<td>Arbeitsstunden</td>

<td>1.240 Stunden</td>

</tr>

<tr>

<td>Lohnkosten</td>

<td>18.450 €</td>

</tr>

</table>


<hr style="margin:40px 0;">

<h2>🔔 Benachrichtigungen</h2>

<div style="
background:#1f2937;
padding:20px;
border-radius:12px;
">

<p>✅ Stunden erfolgreich gespeichert</p>

<p>🏗 Neue Baustelle hinzugefügt</p>

<p>💶 Lohnabrechnung bereit</p>

</div>


<script>

console.log("Shami Baustelle AI gestartet");

</script><!-- Shami Baustelle AI Erweiterung -->

<hr style="margin:40px 0;">

<h2>👷 Mitarbeiter Profil</h2>

<select id="profileWorker">
<option>Ali</option>
<option>Ahmed</option>
<option>Mahmoud</option>
</select>

<button class="action" onclick="showProfile()">
Profil anzeigen
</button>

<div id="profileBox"
style="
margin-top:20px;
background:#1f2937;
padding:20px;
border-radius:12px;
">

Noch kein Mitarbeiter ausgewählt.

</div>


<hr style="margin:40px 0;">

<h2>📄 Lohnabrechnung erstellen</h2>

<button class="action" onclick="createPDFDemo()">
Lohnabrechnung vorbereiten
</button>

<div id="salaryBox"
style="
margin-top:20px;
background:#1f2937;
padding:20px;
border-radius:12px;
">

Keine Abrechnung erstellt.

</div>


<script>

function showProfile(){

let name=document.getElementById("profileWorker").value;

let data={
Ali:{
lohn:"22 €",
stunden:"176",
baustelle:"München Zentrum"
},

Ahmed:{
lohn:"24 €",
stunden:"170",
baustelle:"Dachau"
},

Mahmoud:{
lohn:"20 €",
stunden:"165",
baustelle:"Freising"
}

};

document.getElementById("profileBox").innerHTML=
`
<h3>${name}</h3>
<p>Stundenlohn: ${data[name].lohn}</p>
<p>Arbeitsstunden: ${data[name].stunden} h</p>
<p>Baustelle: ${data[name].baustelle}</p>
`;

}


function createPDFDemo(){

document.getElementById("salaryBox").innerHTML=
`
<h3>Lohnabrechnung</h3>
<p>Firma: Shami Bau GmbH</p>
<p>Mitarbeiter: Ali</p>
<p>Stunden: 176 h</p>
<p>Gesamt: 3872 €</p>
<p>Status: Bereit ✅</p>
`;

}

</script><hr style="margin:40px 0;">

<h2>📱 Mobile Ansicht</h2>

<div style="
background:#1f2937;
padding:20px;
border-radius:12px;
">

<p>✅ App für Handy optimiert</p>
<p>✅ Touch Buttons</p>
<p>✅ Schnelle Eingabe</p>
<p>✅ Offline Demo möglich</p>

</div>


<hr style="margin:40px 0;">


<h2>📸 Baustellen Fotos (Demo)</h2>

<input type="file" accept="image/*" id="photo">

<button class="action" onclick="savePhoto()">
Foto speichern
</button>

<div id="photoBox"
style="
margin-top:20px;
background:#1f2937;
padding:20px;
border-radius:12px;
">

Kein Foto ausgewählt

</div>


<hr style="margin:40px 0;">


<h2>🔔 Erinnerungen</h2>

<input id="reminder" placeholder="Erinnerung">

<button class="action" onclick="addReminder()">
Speichern
</button>

<div id="reminderList"
style="
margin-top:20px;
background:#1f2937;
padding:20px;
border-radius:12px;
">

</div>


<script>

function savePhoto(){

let file=document.getElementById("photo").files[0];

if(!file) return;

let reader=new FileReader();

reader.onload=function(e){

document.getElementById("photoBox").innerHTML=
`
<img src="${e.target.result}" 
style="width:100%;border-radius:10px;">
`;

}

reader.readAsDataURL(file);

}


function addReminder(){

let text=document.getElementById("reminder").value;

if(text=="") return;

document.getElementById("reminderList").innerHTML +=
`
<p>🔔 ${text}</p>
`;

document.getElementById("reminder").value="";

}

</script><hr style="margin:40px 0;">

<h2>📈 Erweiterte Statistik</h2>

<div class="cards">

<div class="card">
<h2 id="totalHours">0</h2>
<p>Gesamt Stunden</p>
</div>

<div class="card">
<h2 id="totalSalary">0 €</h2>
<p>Gesamt Lohn</p>
</div>

<div class="card">
<h2>24</h2>
<p>Aktive Mitarbeiter</p>
</div>

<div class="card">
<h2>8</h2>
<p>Baustellen</p>
</div>

</div>


<hr style="margin:40px 0;">


<h2>📋 Aufgaben</h2>

<input id="taskInput" placeholder="Neue Aufgabe">

<button class="action" onclick="addTask()">
Aufgabe hinzufügen
</button>

<ul id="taskList"
style="
margin-top:20px;
background:#1f2937;
padding:20px;
border-radius:12px;
list-style:none;
">

</ul>


<hr style="margin:40px 0;">


<h2>🔐 Rollen</h2>

<table>

<tr>
<th>Benutzer</th>
<th>Rolle</th>
<th>Status</th>
</tr>

<tr>
<td>Admin</td>
<td>Administrator</td>
<td>🟢 Aktiv</td>
</tr>

<tr>
<td>Ali</td>
<td>Mitarbeiter</td>
<td>🟢 Aktiv</td>
</tr>

<tr>
<td>Ahmed</td>
<td>Bauleiter</td>
<td>🟢 Aktiv</td>
</tr>

</table>


<script>

function addTask(){

let task=document.getElementById("taskInput").value;

if(task=="") return;

let li=document.createElement("li");

li.style.padding="10px";

li.innerHTML="⬜ "+task;

document.getElementById("taskList").appendChild(li);

document.getElementById("taskInput").value="";

}


function updateStats(){

let rows=document.querySelectorAll("#hoursTable tr");

let hours=0;

let salary=0;


rows.forEach((row,index)=>{

if(index>0){

hours += Number(row.cells[2].innerHTML)||0;

salary += Number(
row.cells[4].innerHTML.replace("€","")
)||0;

}

});


document.getElementById("totalHours").innerHTML=
hours+" h";

document.getElementById("totalSalary").innerHTML=
salary.toFixed(2)+" €";

}


setInterval(updateStats,1000);

</script><hr style="margin:40px 0;">

<h2>📍 Baustellen Standort</h2>

<input id="locationName" placeholder="Standort">

<button class="action" onclick="saveLocation()">
Standort speichern
</button>

<div id="locationBox"
style="
margin-top:20px;
background:#1f2937;
padding:20px;
border-radius:12px;
">

Kein Standort gespeichert

</div>


<hr style="margin:40px 0;">


<h2>📝 Tagesbericht</h2>

<input id="reportWorker" placeholder="Mitarbeiter">

<input id="reportText" placeholder="Bericht">

<button class="action" onclick="addReport()">
Bericht speichern
</button>


<table id="reportTable">

<tr>

<th>Mitarbeiter</th>

<th>Bericht</th>

<th>Zeit</th>

</tr>

</table>


<hr style="margin:40px 0;">


<h2>🤖 Shami AI - Bau Assistent</h2>

<input id="aiQuestion" placeholder="Frage an die KI">

<button class="action" onclick="shamiAnswer()">
KI fragen
</button>

<div id="aiBox"
style="
margin-top:20px;
background:#1f2937;
padding:20px;
border-radius:12px;
">

Hallo, ich bin Shami AI 👋

</div>


<script>

function saveLocation(){

let loc=document.getElementById("locationName").value;

document.getElementById("locationBox").innerHTML=
"📍 Aktueller Standort: "+loc;

}


function addReport(){

let worker=document.getElementById("reportWorker").value;

let text=document.getElementById("reportText").value;

let table=document.getElementById("reportTable");

let row=table.insertRow(-1);

row.insertCell(0).innerHTML=worker;

row.insertCell(1).innerHTML=text;

row.insertCell(2).innerHTML=
new Date().toLocaleString();

}


function shamiAnswer(){

let q=document.getElementById("aiQuestion").value.toLowerCase();

let answer="Ich habe diese Information noch nicht.";

if(q.includes("stunden")){
answer="Die Mitarbeiterstunden können im Stundenbereich geprüft werden.";
}

if(q.includes("lohn")){
answer="Der Lohn wird automatisch aus Stunden × Stundenlohn berechnet.";
}

if(q.includes("baustelle")){
answer="Öffne den Baustellenbereich für alle Projekte.";
}

if(q.includes("mitarbeiter")){
answer="Du kannst Mitarbeiter hinzufügen und verwalten.";
}


document.getElementById("aiBox").innerHTML=
"🤖 "+answer;

}

</script><hr style="margin:40px 0;">

<h2>💶 Erweiterte Lohnabrechnung</h2>

<select id="salaryWorker">

<option>Ali</option>
<option>Ahmed</option>
<option>Mahmoud</option>

</select>

<input id="salaryHours" type="number" placeholder="Arbeitsstunden">

<input id="salaryRate" type="number" placeholder="Stundenlohn">

<input id="salaryBonus" type="number" placeholder="Bonus">

<button class="action" onclick="calculateSalary()">
Lohn berechnen
</button>


<div id="salaryResult"
style="
margin-top:20px;
background:#1f2937;
padding:20px;
border-radius:12px;
">

Noch keine Berechnung

</div>


<hr style="margin:40px 0;">


<h2>📄 Abrechnungen</h2>

<table id="salaryTable">

<tr>

<th>Mitarbeiter</th>

<th>Stunden</th>

<th>Lohn</th>

<th>Bonus</th>

<th>Gesamt</th>

</tr>

</table>


<script>

function calculateSalary(){

let worker=document.getElementById("salaryWorker").value;

let hours=Number(document.getElementById("salaryHours").value);

let rate=Number(document.getElementById("salaryRate").value);

let bonus=Number(document.getElementById("salaryBonus").value);


let total=(hours*rate)+bonus;


document.getElementById("salaryResult").innerHTML=
`
<h3>${worker}</h3>
<p>Grundlohn: ${(hours*rate).toFixed(2)} €</p>
<p>Bonus: ${bonus.toFixed(2)} €</p>
<p><b>Gesamt: ${total.toFixed(2)} €</b></p>
`;


let table=document.getElementById("salaryTable");

let row=table.insertRow(-1);


row.insertCell(0).innerHTML=worker;

row.insertCell(1).innerHTML=hours+" h";

row.insertCell(2).innerHTML=(hours*rate).toFixed(2)+" €";

row.insertCell(3).innerHTML=bonus+" €";

row.insertCell(4).innerHTML=total.toFixed(2)+" €";

}

</script><hr style="margin:40px 0;">

<h2>📆 Arbeitskalender</h2>

<select id="calendarWorker">
<option>Ali</option>
<option>Ahmed</option>
<option>Mahmoud</option>
</select>

<input type="date" id="calendarDate">

<select id="calendarStatus">

<option>Arbeit</option>
<option>Urlaub</option>
<option>Krank</option>
<option>Feiertag</option>

</select>

<button class="action" onclick="addCalendar()">
Kalender speichern
</button>


<table id="calendarTable">

<tr>

<th>Mitarbeiter</th>

<th>Datum</th>

<th>Status</th>

</tr>

</table>


<hr style="margin:40px 0;">


<h2>💰 Überstunden</h2>

<input id="overtimeWorker" placeholder="Mitarbeiter">

<input id="overtimeHours" type="number" placeholder="Überstunden">

<button class="action" onclick="addOvertime()">
Überstunden speichern
</button>


<table id="overtimeTable">

<tr>

<th>Mitarbeiter</th>

<th>Überstunden</th>

</tr>

</table>


<script>

function addCalendar(){

let worker=document.getElementById("calendarWorker").value;

let date=document.getElementById("calendarDate").value;

let status=document.getElementById("calendarStatus").value;


if(!date) return;


let table=document.getElementById("calendarTable");

let row=table.insertRow(-1);


row.insertCell(0).innerHTML=worker;

row.insertCell(1).innerHTML=date;

row.insertCell(2).innerHTML=status;


}


function addOvertime(){

let worker=document.getElementById("overtimeWorker").value;

let hours=document.getElementById("overtimeHours").value;


if(worker=="" || hours=="") return;


let table=document.getElementById("overtimeTable");

let row=table.insertRow(-1);


row.insertCell(0).innerHTML=worker;

row.insertCell(1).innerHTML=hours+" h";


document.getElementById("overtimeWorker").value="";

document.getElementById("overtimeHours").value="";

}

</script><hr style="margin:40px 0;">

<h2>🔔 Benachrichtigungen</h2>

<input id="noticeInput" placeholder="Neue Nachricht">

<button class="action" onclick="addNotice()">
Nachricht senden
</button>

<div id="noticeList"
style="
margin-top:20px;
background:#1f2937;
padding:20px;
border-radius:12px;
">

</div>


<hr style="margin:40px 0;">


<h2>📋 Projekt Aufgaben</h2>

<input id="projectTask" placeholder="Aufgabe">

<select id="taskStatus">

<option>Offen</option>
<option>In Arbeit</option>
<option>Fertig</option>

</select>

<button class="action" onclick="addProjectTask()">
Aufgabe hinzufügen
</button>


<table id="taskTable">

<tr>

<th>Aufgabe</th>

<th>Status</th>

</tr>

</table>


<hr style="margin:40px 0;">


<h2>👥 Team Übersicht</h2>


<table>

<tr>

<th>Name</th>

<th>Rolle</th>

<th>Status</th>

</tr>


<tr>

<td>Admin</td>

<td>Chef</td>

<td>🟢 Online</td>

</tr>


<tr>

<td>Ali</td>

<td>Mitarbeiter</td>

<td>🟢 Aktiv</td>

</tr>


<tr>

<td>Ahmed</td>

<td>Bauleiter</td>

<td>🟢 Aktiv</td>

</tr>


</table>


<script>


function addNotice(){

let text=document.getElementById("noticeInput").value;

if(text=="") return;


document.getElementById("noticeList").innerHTML +=
`
<p>🔔 ${text}</p>
`;

document.getElementById("noticeInput").value="";

}



function addProjectTask(){

let task=document.getElementById("projectTask").value;

let status=document.getElementById("taskStatus").value;


if(task=="") return;


let table=document.getElementById("taskTable");

let row=table.insertRow(-1);


row.insertCell(0).innerHTML=task;

row.insertCell(1).innerHTML=status;


document.getElementById("projectTask").value="";

}


</script><hr style="margin:40px 0;">

<h2>📊 Dashboard Live Statistik</h2>

<div class="cards">

<div class="card">
<h2 id="liveWorkers">12</h2>
<p>Mitarbeiter</p>
</div>

<div class="card">
<h2 id="liveSites">4</h2>
<p>Baustellen</p>
</div>

<div class="card">
<h2 id="liveHours">0</h2>
<p>Gesamt Stunden</p>
</div>

<div class="card">
<h2 id="liveMoney">0 €</h2>
<p>Lohnkosten</p>
</div>

</div>


<hr style="margin:40px 0;">


<h2>📥 Daten speichern</h2>

<button class="action" onclick="saveData()">
Demo Daten speichern
</button>

<button class="action" onclick="loadData()">
Daten laden
</button>


<div id="saveMessage"
style="
margin-top:20px;
background:#1f2937;
padding:20px;
border-radius:12px;
">

Bereit

</div>


<hr style="margin:40px 0;">


<h2>🛠 System Status</h2>

<table>

<tr>
<th>Modul</th>
<th>Status</th>
</tr>

<tr>
<td>Login</td>
<td>✅ Aktiv</td>
</tr>

<tr>
<td>Mitarbeiter</td>
<td>✅ Aktiv</td>
</tr>

<tr>
<td>Baustellen</td>
<td>✅ Aktiv</td>
</tr>

<tr>
<td>Lohn</td>
<td>✅ Aktiv</td>
</tr>

<tr>
<td>KI Demo</td>
<td>✅ Aktiv</td>
</tr>

</table>


<script>

function saveData(){

let data={
date:new Date().toLocaleString(),
status:"Shami Demo gespeichert"
};


localStorage.setItem(
"shamiData",
JSON.stringify(data)
);


document.getElementById("saveMessage").innerHTML=
"✅ Daten gespeichert";

}



function loadData(){

let data=localStorage.getItem("shamiData");


if(data){

let obj=JSON.parse(data);

document.getElementById("saveMessage").innerHTML=
"📂 Letzte Speicherung: "+obj.date;

}else{

document.getElementById("saveMessage").innerHTML=
"Keine Daten vorhanden";

}

}



function updateDashboard(){

let hoursRows=document.querySelectorAll("#hoursTable tr");

let totalHours=0;

let totalMoney=0;


hoursRows.forEach((row,index)=>{

if(index>0){

totalHours+=Number(row.cells[2].innerHTML)||0;

totalMoney+=Number(
row.cells[4].innerHTML.replace("€","")
)||0;

}

});


document.getElementById("liveHours").innerHTML=
totalHours+" h";


document.getElementById("liveMoney").innerHTML=
totalMoney.toFixed(2)+" €";

}


setInterval(updateDashboard,2000);

</script><hr style="margin:40px 0;">

<h2>🔒 Benutzer Verwaltung</h2>

<input id="newUser" placeholder="Benutzername">

<select id="userRole">

<option>Admin</option>
<option>Bauleiter</option>
<option>Mitarbeiter</option>

</select>

<button class="action" onclick="addUser()">
Benutzer hinzufügen
</button>


<table id="userTable">

<tr>

<th>Name</th>

<th>Rolle</th>

<th>Status</th>

</tr>

</table>


<hr style="margin:40px 0;">


<h2>📦 Material Verwaltung</h2>

<input id="materialName" placeholder="Material">

<input id="materialCount" type="number" placeholder="Menge">


<button class="action" onclick="addMaterial()">
Material speichern
</button>


<table id="materialTable">

<tr>

<th>Material</th>

<th>Menge</th>

</tr>

</table>


<script>


function addUser(){

let name=document.getElementById("newUser").value;

let role=document.getElementById("userRole").value;


if(name=="") return;


let table=document.getElementById("userTable");

let row=table.insertRow(-1);


row.insertCell(0).innerHTML=name;

row.insertCell(1).innerHTML=role;

row.insertCell(2).innerHTML="🟢 Aktiv";


document.getElementById("newUser").value="";

}



function addMaterial(){

let name=document.getElementById("materialName").value;

let count=document.getElementById("materialCount").value;


if(name=="") return;


let table=document.getElementById("materialTable");

let row=table.insertRow(-1);


row.insertCell(0).innerHTML=name;

row.insertCell(1).innerHTML=count;


document.getElementById("materialName").value="";

document.getElementById("materialCount").value="";

}


</script><hr style="margin:40px 0;">

<h2>📦 Lager Verwaltung</h2>

<input id="itemName" placeholder="Artikel">

<input id="itemAmount" type="number" placeholder="Anzahl">


<select id="itemStatus">

<option>Verfügbar</option>

<option>Niedrig</option>

<option>Leer</option>

</select>


<button class="action" onclick="addItem()">
Artikel hinzufügen
</button>


<table id="stockTable">

<tr>

<th>Artikel</th>

<th>Menge</th>

<th>Status</th>

</tr>

</table>


<hr style="margin:40px 0;">


<h2>🚚 Lieferungen</h2>


<input id="deliveryName" placeholder="Lieferung">

<input id="deliveryDate" type="date">


<button class="action" onclick="addDelivery()">
Lieferung speichern
</button>


<table id="deliveryTable">

<tr>

<th>Lieferung</th>

<th>Datum</th>

</tr>

</table>


<script>


function addItem(){

let name=document.getElementById("itemName").value;

let amount=document.getElementById("itemAmount").value;

let status=document.getElementById("itemStatus").value;


if(name=="") return;


let table=document.getElementById("stockTable");

let row=table.insertRow(-1);


row.insertCell(0).innerHTML=name;

row.insertCell(1).innerHTML=amount;

row.insertCell(2).innerHTML=status;


document.getElementById("itemName").value="";

document.getElementById("itemAmount").value="";

}



function addDelivery(){

let name=document.getElementById("deliveryName").value;

let date=document.getElementById("deliveryDate").value;


if(name=="") return;


let table=document.getElementById("deliveryTable");

let row=table.insertRow(-1);


row.insertCell(0).innerHTML=name;

row.insertCell(1).innerHTML=date;


document.getElementById("deliveryName").value="";

document.getElementById("deliveryDate").value="";

}


</script><hr style="margin:40px 0;">

<h2>🧾 Rechnungen</h2>

<input id="invoiceClient" placeholder="Kunde">

<input id="invoiceAmount" type="number" placeholder="Betrag €">


<select id="invoiceStatus">

<option>Offen</option>

<option>Bezahlt</option>

<option>Überfällig</option>

</select>


<button class="action" onclick="addInvoice()">
Rechnung erstellen
</button>


<table id="invoiceTable">

<tr>

<th>Kunde</th>

<th>Betrag</th>

<th>Status</th>

</tr>

</table>


<hr style="margin:40px 0;">


<h2>📞 Kunden Verwaltung</h2>


<input id="customerName" placeholder="Kundenname">

<input id="customerPhone" placeholder="Telefon">


<button class="action" onclick="addCustomer()">
Kunde speichern
</button>


<table id="customerTable">

<tr>

<th>Name</th>

<th>Telefon</th>

</tr>

</table>


<script>


function addInvoice(){

let client=document.getElementById("invoiceClient").value;

let amount=document.getElementById("invoiceAmount").value;

let status=document.getElementById("invoiceStatus").value;


if(client=="") return;


let table=document.getElementById("invoiceTable");

let row=table.insertRow(-1);


row.insertCell(0).innerHTML=client;

row.insertCell(1).innerHTML=amount+" €";

row.insertCell(2).innerHTML=status;


document.getElementById("invoiceClient").value="";

document.getElementById("invoiceAmount").value="";

}



function addCustomer(){

let name=document.getElementById("customerName").value;

let phone=document.getElementById("customerPhone").value;


if(name=="") return;


let table=document.getElementById("customerTable");

let row=table.insertRow(-1);


row.insertCell(0).innerHTML=name;

row.insertCell(1).innerHTML=phone;


document.getElementById("customerName").value="";

document.getElementById("customerPhone").value="";

}


</script><hr style="margin:40px 0;">

<h2>📁 Dokumente Verwaltung</h2>

<input id="docName" placeholder="Dokument Name">

<select id="docType">

<option>Vertrag</option>
<option>Rechnung</option>
<option>Lohnabrechnung</option>
<option>Bericht</option>

</select>


<button class="action" onclick="addDocument()">
Dokument speichern
</button>


<table id="docTable">

<tr>

<th>Name</th>

<th>Typ</th>

<th>Status</th>

</tr>

</table>


<hr style="margin:40px 0;">


<h2>🛡 Sicherheit</h2>


<div style="
background:#1f2937;
padding:20px;
border-radius:12px;
">

<p>🔐 Login Schutz: Aktiv</p>

<p>👤 Benutzer Kontrolle: Aktiv</p>

<p>💾 Datensicherung: Demo Aktiv</p>

<p>🟢 System läuft</p>

</div>


<hr style="margin:40px 0;">


<h2>🚀 Shami App Status</h2>


<table>

<tr>

<th>Funktion</th>

<th>Status</th>

</tr>


<tr>
<td>Dashboard</td>
<td>✅ Fertig</td>
</tr>


<tr>
<td>Mitarbeiter</td>
<td>✅ Fertig</td>
</tr>


<tr>
<td>Baustellen</td>
<td>✅ Fertig</td>
</tr>


<tr>
<td>Lohn</td>
<td>✅ Fertig</td>
</tr>


<tr>
<td>KI Assistent</td>
<td>✅ Demo</td>
</tr>


</table>


<script>


function addDocument(){

let name=document.getElementById("docName").value;

let type=document.getElementById("docType").value;


if(name=="") return;


let table=document.getElementById("docTable");

let row=table.insertRow(-1);


row.insertCell(0).innerHTML=name;

row.insertCell(1).innerHTML=type;

row.insertCell(2).innerHTML="🟢 Gespeichert";


document.getElementById("docName").value="";

}



