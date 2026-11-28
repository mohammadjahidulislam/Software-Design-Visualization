<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Software Design Visualizer · ICT 3107 · MBSTU</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{--bg:#070c18;--card:#111a2e;--ink:#e8eef9;--mute:#93a1bd;--acc:#22d3ee;--ad:#164e63;--vio:#a78bfa;--lime:#a3e635;--warn:#fb7185;--wd:#4c1d2b;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:dark}
*{box-sizing:inherit}
html{background:var(--bg);scroll-padding-top:70px}
body{margin:0;color:var(--ink);font:16px/1.65 Inter,system-ui,sans-serif;background-image:linear-gradient(#ffffff08 1px,transparent 1px),linear-gradient(90deg,#ffffff08 1px,transparent 1px);background-size:36px 36px;min-height:100vh}
body::before{content:"";position:fixed;top:0;left:0;right:0;height:env(safe-area-inset-top,0px);background:var(--bg);z-index:50}
.mono{font-family:"JetBrains Mono",ui-monospace,monospace}
.wrap{max-width:1000px;margin:0 auto;padding:0 20px}
header{display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap;padding:26px 0 22px}
.badge{display:inline-block;border:1px solid var(--vio);color:var(--vio);padding:5px 12px;font-size:12px;letter-spacing:.08em;text-transform:uppercase;box-shadow:0 0 12px #a78bfa30}
h1{font:700 clamp(32px,6vw,54px)/1.1 "Playfair Display",Georgia,serif;margin:12px 0 6px;background:linear-gradient(90deg,#e8eef9,#22d3ee 55%,#a78bfa);-webkit-background-clip:text;background-clip:text;color:transparent}
.sub{color:var(--mute);margin:0}
.teach{text-align:right;font-size:14px;color:var(--mute)}
.teach b{display:block;color:var(--ink);font-size:16px}
nav.tabs{border-top:1px solid #ffffff12;border-bottom:1px solid #ffffff12;background:#070c18ee;position:sticky;top:env(safe-area-inset-top,0px);z-index:20;backdrop-filter:blur(6px)}
nav.tabs .wrap{display:flex;overflow-x:auto}
.tab{flex:none;background:none;border:0;border-bottom:2px solid transparent;color:var(--mute);padding:16px 18px;font-size:14px;cursor:pointer;transition:color .2s,border-color .2s}
.tab sup{color:var(--vio);font-size:10px;margin-left:3px}
.tab:hover{color:var(--ink)}
.tab[aria-selected=true]{color:var(--acc);border-color:var(--acc)}
.hero{position:relative;overflow:hidden;margin-top:34px;padding:34px 36px;border:1px solid #22d3ee55;border-radius:6px;background:linear-gradient(110deg,#0d1730,#1b2a6b)}
.hero h2{font:600 32px "Playfair Display",serif;margin:0 0 6px}
.hero p{margin:0;color:#c3cde3;max-width:52ch}
.wm{position:absolute;right:24px;top:50%;transform:translateY(-50%);font:700 clamp(50px,11vw,120px) "JetBrains Mono",monospace;color:#22d3ee26;pointer-events:none;white-space:nowrap}
.pills{display:flex;flex-wrap:wrap;gap:10px;margin:22px 0}
.pill{border:1px solid;border-radius:999px;padding:4px 14px;font-size:13px}
.p-g{color:var(--lime);border-color:#a3e63588}.p-r{color:var(--acc);border-color:#22d3ee88}.p-n{color:var(--vio);border-color:#a78bfa88}
.sub-tabs{display:flex;gap:6px;border-bottom:1px solid #22d3ee44;margin-bottom:18px;overflow-x:auto}
.st{flex:none;background:none;border:0;border-bottom:2px solid transparent;color:var(--mute);padding:12px 16px;font-size:14px;cursor:pointer}
.st[aria-selected=true]{color:var(--acc);border-color:var(--acc)}
details.ac{background:var(--card);border:1px solid #22d3ee2a;border-radius:5px;margin:0 0 12px}
details.ac>summary{list-style:none;cursor:pointer;padding:16px 20px;font-weight:600;display:flex;justify-content:space-between;gap:12px}
details.ac>summary::-webkit-details-marker{display:none}
details.ac>summary::after{content:"\25BC";color:var(--acc);font-size:14px;transition:transform .25s}
details.ac[open]>summary::after{transform:rotate(180deg)}
.in{padding:0 20px 18px;color:#cdd6ea}
.in p{margin:8px 0}.in ul,.in ol{padding-left:20px}
code,pre{font-family:"JetBrains Mono",monospace;font-size:13px}
pre{background:#0a1122;border:1px solid #ffffff14;border-radius:4px;padding:12px;overflow-x:auto}
code{color:var(--lime)}
.scroll{overflow-x:auto}
table{border-collapse:collapse;width:100%;min-width:420px;font-size:14px}
th,td{border:1px solid #ffffff1a;padding:7px 10px;text-align:left}
th{background:#0a1122;color:var(--acc)}
.lab{background:var(--card);border:1px solid #22d3ee2a;border-radius:5px;padding:20px}
.lab h3{margin:0 0 4px;font:600 20px "Playfair Display",serif}
.lab .hint{color:var(--mute);font-size:14px;margin:0 0 14px}
.btn{font:500 13px "JetBrains Mono",monospace;background:#0a1122;color:var(--ink);border:1px solid #ffffff2a;border-radius:4px;padding:8px 12px;cursor:pointer;margin:0 6px 8px 0;transition:border-color .2s,background .2s}
.btn:hover{border-color:var(--acc)}
.btn.on{background:var(--ad);border-color:var(--acc)}
.box{display:inline-block;border:1px solid #ffffff2a;border-radius:4px;padding:10px 14px;margin:4px;background:#0a1122;font-size:14px;color:var(--ink);transition:all .3s}
.box.hit{border-color:var(--warn);background:var(--wd);box-shadow:0 0 14px #fb718555}
.box.ok{border-color:var(--lime);color:var(--lime)}
.meter{height:12px;background:#0a1122;border:1px solid #ffffff22;border-radius:6px;overflow:hidden;margin:10px 0}
.meter i{display:block;height:100%;background:linear-gradient(90deg,var(--lime),var(--acc),var(--warn));transition:width .4s}
.out{margin-top:10px;padding:10px 14px;border-left:3px solid var(--vio);background:#0a1122;font-size:14px;min-height:42px}
.qa{background:var(--card);border:1px solid #22d3ee2a;border-radius:5px;margin-bottom:12px}
.qa summary{cursor:pointer;padding:14px 18px;display:flex;justify-content:space-between;gap:12px;font-weight:600;list-style:none}
.qa summary::-webkit-details-marker{display:none}
.mk{flex:none;color:var(--vio);border:1px solid #a78bfa88;border-radius:4px;font-size:12px;padding:0 8px;height:fit-content}
button:focus-visible,summary:focus-visible{outline:2px solid var(--vio);outline-offset:2px}
footer{color:var(--mute);font-size:14px;padding:40px 0}
@media (max-width:640px){.teach{text-align:left}.hero{padding:24px}}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<div class="wrap"><header>
<div><span class="badge mono">ICT 3107 · Software Engineering &amp; Project Management · MBSTU</span>
<h1>Software Design Visualizer</h1><p class="sub">Dept. of ICT · Mawlana Bhashani Science and Technology University</p></div>
<div class="teach"><b>Student</b>Md Jahidul Islam<br>ID: IT24018<br>Dept. of ICT, MBSTU</div>
</header></div>
<nav class="tabs" aria-label="Topics"><div class="wrap mono" id="tabs" role="tablist"></div></nav>
<main class="wrap" id="main"></main>
<div class="wrap"><footer>Built for the Software Design assessment, 2026. Md Jahidul Islam (IT24018).</footer></div>
<script>
var T=[
{id:'modularity',name:'Modularity',wm:'[ M ]',desc:'Divide a large system into small, independent modules that can be built, tested, and changed separately.',pills:['Type: Design principle','Key idea: Divide and conquer','Goal: Easy maintenance'],
tut:[['What is modularity?','<p>Modularity is the division of a large software system into smaller, independent modules. Each module performs a specific function and can be developed, tested, and maintained separately.</p>'],
['How it improves maintainability','<ol><li>A change affects only one module.</li><li>Bugs stay localized.</li><li>Modules are tested independently.</li><li>Teams work in parallel.</li><li>Modules are reused and extended easily.</li></ol>'],
['Example: Student Management System','<p>Registration, Attendance, and Result Processing are separate modules. Changing the result rules touches only the Result module.</p>']],
qa:[['What is modularity in software design?',2,'Modularity is the division of a large software system into smaller, independent modules. Each module performs a specific function and can be developed, tested, and maintained separately.'],['Explain how modularity improves maintainability of a Student Management System.',5,'Easy modification (a result-rule change affects only the Result module), localized errors, independent testing, parallel development, reusability of student data, and easy extension (e.g., a Fee module).']]},
{id:'coupling',name:'Coupling',wm:'A↔B',desc:'How strongly one module depends on another. Lower is better.',pills:['Type: Inter-module measure','Key idea: Interdependence','Goal: Low coupling'],
tut:[['What is coupling?','<p>Coupling is the degree of interdependence between modules. Low coupling is desirable because a change in one module has little effect on the others.</p>'],
['Types (worst to best)','<div class="scroll"><table><tr><th>Type</th><th>Meaning</th></tr><tr><td>Content</td><td>One module changes another’s internal data</td></tr><tr><td>Common</td><td>Modules share global data</td></tr><tr><td>Control</td><td>One module controls another’s flow</td></tr><tr><td>Stamp</td><td>Whole data structure passed</td></tr><tr><td>Data</td><td>Only needed values passed</td></tr></table></div>']],
qa:[['Define coupling.',2,'Coupling is the degree of interdependence between different modules. Low coupling is desirable because a change in one module has little effect on the others.'],['Differentiate between coupling and cohesion.',5,'Coupling is between modules (should be low); cohesion is within a module (should be high). High coupling spreads change; high cohesion makes a module easy to understand, test, and reuse. Coupling types: content, common, control, stamp, data. Cohesion types: coincidental, logical, procedural, communicational, sequential, functional.']]},
{id:'cohesion',name:'Cohesion',wm:'{ }',desc:'How closely the parts inside one module belong together. Higher is better.',pills:['Type: Intra-module measure','Key idea: One clear purpose','Goal: High cohesion'],
tut:[['What is cohesion?','<p>Cohesion is the degree to which the elements within a module are related and work together for one well-defined purpose. High cohesion is desirable.</p>'],
['Types (worst to best)','<p>Coincidental, logical, temporal, procedural, communicational, sequential, functional.</p>'],
['Single Responsibility Principle','<p>Each class should have only one reason to change. Split a class that does unrelated tasks into focused classes.</p>']],
qa:[['Define cohesion.',2,'Cohesion is the degree to which the elements within a module are related and work together for one well-defined purpose. High cohesion is desirable.'],['A class performs several unrelated tasks. How would you redesign it to improve cohesion?',5,'It has coincidental cohesion. Identify responsibilities, apply the Single Responsibility Principle, split into FileHandler, EmailService, SalaryCalculator, and InputValidator, move related methods and data, and connect the classes through interfaces to keep coupling low. Result: functional cohesion.']]},
{id:'abstraction',name:'Abstraction & Encapsulation',wm:'abs',desc:'Hide what is complicated, protect what is sensitive.',pills:['Type: OOP principles','Key idea: What, not how','Goal: Safe, simple interfaces'],
tut:[['Abstraction','<p>Shows only the essential features and hides implementation details: <i>what</i> an object does, not <i>how</i>. Example: an ATM user selects Withdraw without seeing how the bank updates the balance.</p><pre>abstract class Shape { abstract double area(); }</pre>'],
['Encapsulation','<p>Binds data and methods into one class and restricts direct access using access modifiers.</p><pre>class Account {\n  private double balance;\n  public void deposit(double a){ if(a>0) balance+=a; }\n  public double getBalance(){ return balance; }\n}</pre>']],
qa:[['Explain abstraction and encapsulation with suitable examples.',5,'Abstraction hides unnecessary details (an abstract Shape with area(); an ATM user only picks Withdraw). Encapsulation wraps data and methods in a class and protects data with private fields and validated methods, e.g., Account with a private balance changed only through deposit().']]},
{id:'mvc',name:'MVC',wm:'M V C',desc:'Split an application into Model, View, and Controller.',pills:['Type: Architectural pattern','Key idea: Separation of concerns','Goal: Easy to test and maintain'],
tut:[['What is MVC?','<p>MVC divides an application into three interconnected components. It separates business logic from the user interface, making the system easier to develop, test, and maintain.</p>'],
['Responsibilities','<ul><li><b>Model:</b> data, business logic, rules, database; notifies the View of changes.</li><li><b>View:</b> displays data; no business logic.</li><li><b>Controller:</b> receives input, calls the Model, selects the View.</li></ul><p>Flow: User → Controller → Model → Controller → View → User</p>']],
qa:[['What is the MVC pattern? Explain the responsibilities of Model, View, and Controller.',5,'MVC splits an application into Model (data, logic, database), View (presentation, no logic), and Controller (takes input, calls Model, picks View). Flow: User → Controller → Model → Controller → View → User. Advantages: separation of concerns, parallel development, easy maintenance, multiple views per model.']]},
{id:'patterns',name:'Design Patterns',wm:'</>',desc:'Reusable, proven solutions to common design problems.',pills:['Type: Reusable solutions','Key idea: Learn from past designs','Goal: Faster, cleaner design'],
tut:[['What is a design pattern?','<p>A reusable, proven solution to a commonly occurring problem in software design.</p>'],
['Common patterns','<ul><li><b>Singleton:</b> exactly one instance.</li><li><b>Factory:</b> creates objects without exposing the creation logic.</li><li><b>Observer:</b> subscribers are notified when a subject changes.</li><li><b>MVC:</b> architectural pattern for UI apps.</li></ul>']],
qa:[['What is a software design pattern?',2,'A software design pattern is a reusable, proven solution to a commonly occurring problem in software design. Examples: Singleton, Factory, Observer, MVC.'],['Identify three essential modules of an Online Shopping System.',5,'User Management (registration, login, profiles); Product Catalog (product data, search, admin updates); Order and Payment (cart, checkout, payment, invoice, order tracking).']]}
];
var cur=0,sub='tut',$=function(s,e){return(e||document).querySelector(s)};
function tabs(){$('#tabs').innerHTML=T.map(function(t,i){return '<button class="tab" role="tab" aria-selected="'+(i==cur)+'" data-i="'+i+'">'+t.name+'<sup>0'+(i+1)+'</sup></button>'}).join('');
document.querySelectorAll('.tab').forEach(function(b){b.onclick=function(){cur=+b.dataset.i;sub='tut';location.hash=T[cur].id;draw()}})}
function draw(){tabs();var t=T[cur],m=$('#main');
m.innerHTML='<section class="hero"><h2>'+t.name+'</h2><p>'+t.desc+'</p><div class="wm">'+t.wm+'</div></section><div class="pills mono"><span class="pill p-g">'+t.pills[0]+'</span><span class="pill p-r">'+t.pills[1]+'</span><span class="pill p-n">'+t.pills[2]+'</span></div>'+
'<div class="sub-tabs mono" role="tablist">'+[['tut','📖 Tutorial'],['lab','🔬 Lab'],['qa','📝 Exam Q&amp;A']].map(function(s){return '<button class="st" role="tab" aria-selected="'+(sub==s[0])+'" data-s="'+s[0]+'">'+s[1]+'</button>'}).join('')+'</div><div id="pane"></div>';
document.querySelectorAll('.st').forEach(function(b){b.onclick=function(){sub=b.dataset.s;draw()}});
var p=$('#pane');
if(sub=='tut')p.innerHTML=t.tut.map(function(x,i){return '<details class="ac"'+(i==0?' open':'')+'><summary>'+x[0]+'</summary><div class="in">'+x[1]+'</div></details>'}).join('');
else if(sub=='qa'){p.innerHTML='<button class="btn" id="pm">Practice mode: hide answers</button><button class="btn" id="sa">Show all answers</button>'+t.qa.map(function(x){return '<details class="qa" open><summary><span>'+x[0]+'</span><span class="mk mono">'+x[1]+' marks</span></summary><div class="in"><p>'+x[2]+'</p></div></details>'}).join('');
$('#pm').onclick=function(){p.querySelectorAll('.qa').forEach(function(d){d.open=false})};$('#sa').onclick=function(){p.querySelectorAll('.qa').forEach(function(d){d.open=true})}}
else{p.innerHTML='<div class="lab" id="lab"></div>';LAB[t.id]($('#lab'))}}
function sel(el,sl,fn){el.querySelectorAll(sl).forEach(function(b){b.onclick=function(){fn(b)}})}
var LAB={
modularity:function(el){var mods=['Registration','Attendance','Result'],mono=false,hit=-1;
function r(){el.innerHTML='<h3>Change impact</h3><p class="hint">Click a module to apply a change request. Switch to a monolith to see the difference.</p><button class="btn '+(mono?'on':'')+'" id="mo">'+(mono?'Monolith (one big program)':'Modular design')+'</button><button class="btn" id="ad">+ Add Fee module</button><div>'+mods.map(function(m,i){return '<button class="btn box '+(hit>=0&&(mono||hit==i)?'hit':hit>=0?'ok':'')+'" data-i="'+i+'">'+m+'</button>'}).join('')+'</div><div class="out">'+(hit<0?'Pick a module to change.':mono?'Change in '+mods[hit]+': all '+mods.length+' parts must be re-checked and retested.':'Change in '+mods[hit]+': only this module is retested. The other '+(mods.length-1)+' are untouched.')+'</div>';
$('#mo',el).onclick=function(){mono=!mono;r()};$('#ad',el).onclick=function(){if(mods.indexOf('Fee')<0)mods.push('Fee');r()};sel(el,'.box',function(b){hit=+b.dataset.i;r()})}r()},
coupling:function(el){var ty=[['Content',100,'Module A edits B’s internal variables directly.'],['Common',80,'Modules share a global variable.'],['Control',60,'A passes a flag that decides B’s logic.'],['Stamp',40,'A passes a whole object when B needs one field.'],['Data',20,'A passes only the values B needs.']];
el.innerHTML='<h3>Coupling strength</h3><p class="hint">Choose a coupling type.</p><div>'+ty.map(function(x,i){return '<button class="btn" data-i="'+i+'">'+x[0]+'</button>'}).join('')+'</div><div class="meter"><i style="width:0"></i></div><div class="out">Nothing selected.</div>';
sel(el,'.btn',function(b){var x=ty[+b.dataset.i];el.querySelectorAll('.btn').forEach(function(o){o.classList.remove('on')});b.classList.add('on');$('i',el).style.width=x[1]+'%';$('.out',el).innerHTML='<b>'+x[0]+' coupling</b> ('+x[1]+'% strength). '+x[2]+(x[1]<=40?' Closer to the goal.':' Avoid this.')})},
cohesion:function(el){var ms=[['readFile()','FileHandler'],['sendEmail()','EmailService'],['calcSalary()','SalaryCalculator'],['validate()','InputValidator']],moved={};
function r(){var n=Object.keys(moved).length,sc=n==4?100:25+Math.round(n*18);
el.innerHTML='<h3>Split the Utility class</h3><p class="hint">Click a method to move it into its own focused class.</p><div class="box '+(n==4?'ok':'')+'"><b class="mono">class Utility</b><br>'+ms.filter(function(m,i){return !moved[i]}).map(function(m){return '<button class="btn" data-i="'+ms.indexOf(m)+'">'+m[0]+'</button>'}).join('')+(n==4?'<br>(empty)':'')+'</div><div>'+ms.map(function(m,i){return moved[i]?'<div class="box ok"><b class="mono">'+m[1]+'</b><br>'+m[0]+'</div>':''}).join('')+'</div><div class="meter"><i style="width:'+sc+'%"></i></div><div class="out">Cohesion score: <b>'+sc+'%</b>. '+(n==0?'Coincidental cohesion: four unrelated tasks in one class.':n==4?'Functional cohesion: one responsibility per class.':'Getting better. Keep splitting.')+'</div>';
sel(el,'button[data-i]',function(b){moved[b.dataset.i]=1;r()})}r()},
abstraction:function(el){var bal=100,pub=false,msg='';
function r(){el.innerHTML='<h3>Account class</h3><p class="hint">Toggle the field between private and public, then try to change it.</p><button class="btn '+(pub?'':'on')+'" id="tg">balance: '+(pub?'public':'private')+'</button><div class="box"><b class="mono">balance = '+bal+'</b></div><div><button class="btn" id="d1">account.balance = -500</button><button class="btn" id="d2">deposit(-500)</button><button class="btn" id="d3">deposit(50)</button></div><div class="out">'+(msg||'Try an action.')+'</div>';
$('#tg',el).onclick=function(){pub=!pub;msg='';r()};
$('#d1',el).onclick=function(){if(pub){bal=-500;msg='Direct access worked. The balance is now invalid. This is why data should be encapsulated.'}else msg='Compile error: balance has private access in Account.';r()};
$('#d2',el).onclick=function(){msg='deposit() validated the input (amt &gt; 0) and rejected -500. Balance unchanged.';r()};
$('#d3',el).onclick=function(){bal+=50;msg='deposit(50) accepted through the controlled method.';r()}}r()},
mvc:function(el){var n=['User','Controller','Model','Controller','View','User'],busy=0;
el.innerHTML='<h3>Request flow</h3><p class="hint">Send a request and watch it travel.</p><button class="btn" id="go">Send request</button><div id="nodes">'+n.map(function(x,i){return '<span class="box" data-i="'+i+'">'+x+'</span>'}).join(' → ')+'</div><div class="out">Waiting.</div>';
var say=['User clicks “Submit”.','Controller receives the input.','Model updates / fetches data.','Controller gets the result.','Controller selects the View.','User sees the updated page.'];
$('#go',el).onclick=function(){if(busy)return;busy=1;el.querySelectorAll('.box').forEach(function(b){b.className='box'});var i=0;(function s(){var b=el.querySelectorAll('.box');if(i>0)b[i-1].className='box ok';if(i>=6){busy=0;return}b[i].className='box hit';$('.out',el).textContent=(i+1)+'. '+say[i];i++;setTimeout(s,700)})()}},
patterns:function(el){var inst={};
function pick(p){var o=$('.out',el);if(p=='Singleton'){o.innerHTML='Calling getInstance() twice returns the <b>same object</b> (id #'+(inst.s=inst.s||Math.floor(Math.random()*900+100))+').'}
else if(p=='Factory'){var s=['Circle','Rectangle'][Math.floor(Math.random()*2)];o.innerHTML='ShapeFactory.create() returned a new <b>'+s+'</b>. The caller never wrote <code>new '+s+'()</code>.'}
else{o.innerHTML='Subject changed to “price = '+Math.floor(Math.random()*90+10)+'”.<br>Observer A notified. Observer B notified.'}}
el.innerHTML='<h3>Pattern demo</h3><p class="hint">Run a small live demo.</p><div>'+['Singleton','Factory','Observer'].map(function(p){return '<button class="btn">'+p+'</button>'}).join('')+'</div><div class="out">Pick a pattern.</div>';
sel(el,'.btn',function(b){el.querySelectorAll('.btn').forEach(function(o){o.classList.remove('on')});b.classList.add('on');pick(b.textContent)})}
};
var h=location.hash.slice(1);T.forEach(function(t,i){if(t.id==h)cur=i});draw();
</script>
</body>
</html>
