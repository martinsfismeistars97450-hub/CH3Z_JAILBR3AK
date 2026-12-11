# CH3Z_JAILBR3AK
A quick code lab whith matrix style

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#020a05">
<title>CH3Z JAILBR3AK v6.1</title>

<style>
:root {
  --green: #00ff66;
  --dark: #020a05;
  --panel: rgba(0,20,8,.93);
  --border: rgba(0,255,100,.35);
}

* { box-sizing: border-box; }

body {
  margin: 0;
  background: var(--dark);
  color: var(--green);
  font-family: Consolas, monospace;
  min-height: 100vh;
}

canvas {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
  pointer-events: none;
}

header {
  text-align: center;
  padding: 28px 15px;
  background: rgba(0,0,0,.9);
  border-bottom: 1px solid var(--border);
}

header h1 {
  margin: 0;
  font-size: clamp(24px,5vw,42px);
  letter-spacing: 4px;
  text-shadow: 0 0 15px var(--green);
}

header p {
  color: #72bd8b;
  font-size: 11px;
}

.status {
  color: #7dff9d;
  font-size: 12px;
}

nav {
  display: flex;
  gap: 8px;
  padding: 14px;
  overflow-x: auto;
  background: rgba(0,0,0,.95);
  border-bottom: 1px solid var(--border);
}

nav button {
  flex-shrink: 0;
  background: #001b0b;
  color: var(--green);
  border: 1px solid var(--border);
  padding: 12px 17px;
  font-family: inherit;
  cursor: pointer;
}

nav button.active,
nav button:hover {
  background: var(--green);
  color: black;
  box-shadow: 0 0 12px var(--green);
}

main {
  width: min(96%, 1600px);
  max-width: none;
  margin: auto;
  padding: 22px;
}

.page { display: none; }
.page.active { display: block; }

.panel {
  background: var(--panel);
  border: 1px solid var(--border);
  padding: 22px;
  margin-bottom: 18px;
  box-shadow: 0 0 15px rgba(0,255,80,.08);
  animation: appear .3s ease;
}

.panel h2 {
  margin-top: 0;
  font-size: 18px;
  text-shadow: 0 0 8px var(--green);
}

.panel p {
  color: #a0d9b1;
  line-height: 1.7;
}

@keyframes appear {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(260px,1fr));
  gap: 18px;
}

.action {
  background: #003b19;
  color: var(--green);
  border: 1px solid var(--green);
  padding: 12px 17px;
  font-family: inherit;
  cursor: pointer;
  margin: 5px 4px 5px 0;
}

.action:hover {
  background: var(--green);
  color: black;
}

input, textarea, select {
  width: 100%;
  background: #000;
  color: var(--green);
  border: 1px solid var(--border);
  padding: 13px;
  margin: 8px 0;
  font-family: inherit;
  outline: none;
}

input[type="checkbox"],
input[type="range"] {
  width: auto;
}

textarea {
  min-height: 140px;
  resize: vertical;
}

label {
  display: block;
  color: #72bd8b;
  font-size: 12px;
  margin-top: 12px;
}

.output {
  background: #000;
  border: 1px solid var(--border);
  min-height: 90px;
  padding: 15px;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
  color: #8dffa9;
  line-height: 1.6;
}

.clock {
  font-size: 32px;
  text-shadow: 0 0 12px var(--green);
}

.small {
  font-size: 11px;
  color: #6cae80;
}

footer {
  text-align: center;
  color: #43885a;
  padding: 30px;
  font-size: 11px;
}

@media(max-width:600px) {
  main {
    width: 100%;
    padding: 10px;
  }

  .panel {
    padding: 14px;
  }

  .grid {
    grid-template-columns: 1fr;
  }
}
</style>
</head>

<body>

<canvas id="matrix"></canvas>

<header>
  <h1>CH3Z JAILBR3AK</h1>
  <p>NEURAL INTERFACE // MATRIX EDITION</p>
  <div class="status">● SYSTEM ONLINE // V6.1</div>
</header>

<nav>
  <button class="active" onclick="go('home',this)">HOME</button>
  <button onclick="go('terminal',this)">TERMINAL</button>
  <button onclick="go('code',this)">CODE LAB</button>
  <button onclick="go('debug',this)">DEBUG</button>
  <button onclick="go('security',this)">SECURITY</button>
  <button onclick="go('homework',this)">HOMEWORK</button>
  <button onclick="go('settings',this)">SETTINGS</button>
  <button onclick="go('about',this)">ABOUT</button>
</nav>

<main>

<!-- HOME -->
<section class="page active" id="home">

  <div class="panel">
    <h2>WELCOME BACK, OPERATOR</h2>
    <p>Your digital workspace is ready.</p>
    <div class="clock" id="clock">00:00:00</div>
    <div class="small" id="date"></div>
  </div>

  <div class="grid">

    <div class="panel">
      <h2>01 // TERMINAL</h2>
      <p>Open your command console.</p>
      <button class="action" onclick="goById('terminal')">OPEN</button>
    </div>

    <div class="panel">
      <h2>02 // CODE LAB</h2>
      <p>Write and test JavaScript.</p>
      <button class="action" onclick="goById('code')">OPEN</button>
    </div>

    <div class="panel">
      <h2>03 // DEBUG</h2>
      <p>Inspect JavaScript syntax.</p>
      <button class="action" onclick="goById('debug')">OPEN</button>
    </div>

    <div class="panel">
      <h2>04 // SECURITY</h2>
      <p>Learn defensive security.</p>
      <button class="action" onclick="goById('security')">OPEN</button>
    </div>

    <div class="panel">
      <h2>05 // HOMEWORK</h2>
      <p>Your personal study workspace.</p>
      <button class="action" onclick="goById('homework')">OPEN</button>
    </div>

  </div>

  <div class="panel">
    <h2>SYSTEM MESSAGE</h2>
    <div class="output">CH3Z JAILBR3AK V6.1
All modules initialized.
Welcome to the Matrix.</div>
  </div>

</section>

<!-- TERMINAL -->
<section class="page" id="terminal">

  <div class="panel">
    <h2>COMMAND TERMINAL</h2>
    <p>Type help to see available commands.</p>

    <input id="commandInput" placeholder="Enter command..."
      onkeydown="if(event.key==='Enter')runCommand()">

    <button class="action" onclick="runCommand()">EXECUTE</button>
    <button class="action" onclick="clearTerminal()">CLEAR</button>

    <div class="output" id="terminalOutput">CH3Z TERMINAL V6.1
Ready.</div>
  </div>

</section>

<!-- CODE LAB -->
<section class="page" id="code">

  <div class="panel">
    <h2>CODE LAB</h2>
    <p>Experiment with JavaScript in an isolated iframe.</p>

    <textarea id="codeInput" spellcheck="false"
      placeholder="console.log('Hello Matrix!');"></textarea>

    <button class="action" onclick="runCode()">RUN CODE</button>
    <button class="action" onclick="clearCode()">CLEAR</button>

    <h2>OUTPUT</h2>
    <div class="output" id="codeOutput">Waiting for execution...</div>
  </div>

</section>

<!-- DEBUG -->
<section class="page" id="debug">

  <div class="panel">
    <h2>DEBUG ASSISTANT</h2>
    <p>Check JavaScript for basic syntax errors.</p>

    <textarea id="debugInput" placeholder="Paste your code here..."></textarea>

    <button class="action" onclick="debugCode()">ANALYZE</button>

    <div class="output" id="debugOutput">Waiting for code...</div>
  </div>

</section>

<!-- SECURITY -->
<section class="page" id="security">

  <div class="panel">
    <h2>SECURITY LAB</h2>
    <p>Educational browser security information.</p>

    <button class="action" onclick="securityCheck()">RUN LOCAL CHECK</button>

    <div class="output" id="securityOutput">No checks performed.</div>
  </div>

  <div class="panel">
    <h2>SECURITY KNOWLEDGE</h2>
    <p>
      01 // Password security<br>
      02 // Authentication<br>
      03 // Encryption<br>
      04 // Safe coding<br>
      05 // Responsible disclosure
    </p>
  </div>

</section>

<!-- HOMEWORK -->
<section class="page" id="homework">

  <div class="panel">
    <h2>HOMEWORK COMMAND CENTER</h2>
    <p>Study smarter. Understand your assignments.</p>

    <label>SUBJECT</label>
    <select id="hwSubject">
      <option>Mathematics</option>
      <option>Physics</option>
      <option>Chemistry</option>
      <option>Biology</option>
      <option>English</option>
      <option>History</option>
      <option>Geography</option>
      <option>Computer Science</option>
      <option>Other</option>
    </select>

    <label>GRADE LEVEL</label>
    <select id="hwLevel">
      <option>Middle school</option>
      <option>High school</option>
      <option>Advanced</option>
    </select>

    <label>YOUR HOMEWORK QUESTION</label>
    <textarea id="hwQuestion"
      placeholder="Paste your homework question here..."></textarea>

    <label>STUDY MODE</label>
    <select id="hwMode">
      <option value="explain">Explain the concept</option>
      <option value="steps">Step-by-step guide</option>
      <option value="hints">Give me hints</option>
      <option value="check">Check my work</option>
      <option value="plan">Create a study plan</option>
    </select>

    <button class="action" onclick="homeworkHelper()">GENERATE STUDY GUIDE</button>
    <button class="action" onclick="clearHomework()">CLEAR</button>
  </div>

  <div class="panel">
    <h2>STUDY ASSISTANT</h2>
    <div class="output" id="hwOutput">Waiting for your assignment...</div>
  </div>

  <div class="panel">
    <h2>MY STUDY CHECKLIST</h2>

    <label><input type="checkbox"> Read the assignment</label>
    <label><input type="checkbox"> Understand the topic</label>
    <label><input type="checkbox"> Complete the exercises</label>
    <label><input type="checkbox"> Check my answers</label>
    <label><input type="checkbox"> Review my work</label>
  </div>

  <div class="panel">
    <h2>ACADEMIC MODE</h2>
    <p>Use your own reasoning, verify facts and write your final work in your own words.</p>
    <div class="status">LEARN IT // UNDERSTAND IT // MASTER IT</div>
  </div>

</section>

<!-- SETTINGS -->
<section class="page" id="settings">

  <div class="panel">
    <h2>INTERFACE SETTINGS</h2>

    <label>GREEN INTENSITY</label>
    <input type="range" min="0.3" max="1" step="0.1"
      value="1" oninput="setIntensity(this.value)">

    <label>MATRIX RAIN SPEED</label>
    <input type="range" min="1" max="10" value="4"
      oninput="rainSpeed=Number(this.value)">

    <button class="action" onclick="toggleRain()">TOGGLE RAIN</button>
    <button class="action" onclick="resetSettings()">RESET</button>
  </div>

</section>

<!-- ABOUT -->
<section class="page" id="about">

  <div class="panel">
    <h2>ABOUT CH3Z JAILBR3AK</h2>
    <p>Version: 6.1 MATRIX EDITION</p>
    <p>Interface: HTML / CSS / JavaScript</p>
    <p>Mode: Local browser application</p>
    <p>Modules: 8</p>
    <p>Designed as a personal coding and learning workspace.</p>
    <div class="status">BUILD THE FUTURE.</div>
  </div>

</section>

</main>

<footer>
CH3Z JAILBR3AK // MATRIX EDITION<br>
LOCAL INTERFACE // 2026
</footer>

<script>

// NAVIGATION

function go(id,button) {
  document.querySelectorAll(".page").forEach(p =>
    p.classList.remove("active")
  );

  document.getElementById(id).classList.add("active");

  document.querySelectorAll("nav button").forEach(b =>
    b.classList.remove("active")
  );

  if(button) button.classList.add("active");
}

function goById(id) {
  const button = [...document.querySelectorAll("nav button")]
    .find(b => b.getAttribute("onclick")?.includes("'" + id + "'"));

  go(id,button);
}

// CLOCK

function updateClock() {
  const now = new Date();

  document.getElementById("clock").textContent =
    now.toLocaleTimeString();

  document.getElementById("date").textContent =
    now.toDateString();
}

setInterval(updateClock,1000);
updateClock();

// MATRIX BACKGROUND

const canvas = document.getElementById("matrix");
const ctx = canvas.getContext("2d");

let fontSize = 14;
let drops = [];
let rainSpeed = 4;
let rainEnabled = true;

function resizeCanvas() {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
  drops = Array(Math.ceil(canvas.width/fontSize)).fill(1);
}

window.addEventListener("resize",resizeCanvas);
resizeCanvas();

function drawMatrix() {
  if(rainEnabled) {
    ctx.fillStyle = "rgba(0,0,0,0.08)";
    ctx.fillRect(0,0,canvas.width,canvas.height);

    ctx.fillStyle = "#00ff66";
    ctx.font = fontSize+"px monospace";

    const chars = "01アイウエオカキクケコサシスセソ";

    for(let i=0;i<drops.length;i++) {
      const char = chars[Math.floor(Math.random()*chars.length)];

      ctx.fillText(char,i*fontSize,drops[i]*fontSize);

      if(drops[i]*fontSize>canvas.height && Math.random()>.975) {
        drops[i]=0;
      }

      drops[i]+=rainSpeed/4;
    }
  }

  requestAnimationFrame(drawMatrix);
}

drawMatrix();

// TERMINAL

function runCommand() {
  const input = document.getElementById("commandInput");
  const output = document.getElementById("terminalOutput");

  const command = input.value.trim().toLowerCase();

  const commands = {
    help:"COMMANDS:\nhelp\nabout\nstatus\ntime\nversion\nclear",
    about:"CH3Z JAILBR3AK V6.1 MATRIX EDITION",
    status:"SYSTEM ONLINE\nINTERFACE READY",
    time:new Date().toLocaleString(),
    version:"CH3Z JAILBR3AK VERSION 6.1"
  };

  if(command==="clear") {
    output.textContent="Terminal cleared.";
  } else {
    output.textContent += "\n> "+command+"\n"+
      (commands[command]||"Unknown command. Type help.");
  }

  input.value="";
}

function clearTerminal() {
  document.getElementById("terminalOutput").textContent =
    "CH3Z TERMINAL V6.1\nReady.";
}

// CODE LAB

let activeFrame = null;
let codeTimer = null;

function runCode() {
  clearTimeout(codeTimer);

  if(activeFrame) activeFrame.remove();

  const source = document.getElementById("codeInput").value;
  const output = document.getElementById("codeOutput");

  output.textContent="Running...";

  const frame = document.createElement("iframe");
  frame.setAttribute("sandbox","allow-scripts");
  frame.style.display="none";

  activeFrame=frame;

  frame.srcdoc = `
    <script>
    const safeConsole = {};

    ["log","warn","error","info"].forEach(method => {
      safeConsole[method] = (...args) => {
        parent.postMessage({
          type:"ch3z-log",
          method,
          values:args.map(value => {
            try {
              return typeof value === "object"
                ? JSON.stringify(value)
                : String(value);
            } catch(e) {
              return "[Unprintable]";
            }
          })
        },"*");
      };
    });

    try {
      const run = new Function("console",${JSON.stringify(source)});
      run(safeConsole);

      parent.postMessage({type:"ch3z-done"},"*");
    } catch(error) {
      parent.postMessage({
        type:"ch3z-error",
        message:error.message
      },"*");
    }
    <\/script>
  `;

  document.body.appendChild(frame);

  const handler = event => {
    if(!activeFrame || event.source!==activeFrame.contentWindow)
      return;

    if(event.data?.type==="ch3z-log") {
      output.textContent +=
        event.data.method.toUpperCase()+": "+
        event.data.values.join(" ")+"\n";
    }

    if(event.data?.type==="ch3z-error") {
      output.textContent += "ERROR: "+event.data.message;
      finish();
    }

    if(event.data?.type==="ch3z-done") {
      if(!output.textContent.trim()) {
        output.textContent="Execution complete. No output.";
      }
      finish();
    }
  };

  function finish() {
    clearTimeout(codeTimer);
    window.removeEventListener("message",handler);
    if(activeFrame) activeFrame.remove();
    activeFrame=null;
  }

  window.addEventListener("message",handler);

  codeTimer=setTimeout(() => {
    window.removeEventListener("message",handler);
    if(activeFrame) activeFrame.remove();
    activeFrame=null;
    output.textContent+="\nExecution stopped: time limit reached.";
  },1500);
}

function clearCode() {
  clearTimeout(codeTimer);
  if(activeFrame) activeFrame.remove();
  activeFrame=null;

  document.getElementById("codeInput").value="";
  document.getElementById("codeOutput").textContent=
    "Waiting for execution...";
}

// DEBUG

function debugCode() {
  const code=document.getElementById("debugInput").value;
  const output=document.getElementById("debugOutput");

  if(!code.trim()) {
    output.textContent="Please paste code first.";
    return;
  }

  try {
    new Function(code);
    output.textContent=
      "No basic JavaScript syntax errors detected.\n"+
      "This is not a full code audit.";
  } catch(error) {
    output.textContent=
      "Possible syntax error:\n"+error.message;
  }
}

// SECURITY

function securityCheck() {
  const output=document.getElementById("securityOutput");

  output.textContent=
    "LOCAL INTERFACE CHECK\n\n"+
    "Browser: "+navigator.userAgent+"\n"+
    "Online: "+(navigator.onLine?"Yes":"No")+"\n"+
    "JavaScript: Enabled\n"+
    "HTTPS: "+(location.protocol==="https:"?"Yes":"No")+
    "\n\nThis is informational only, not a security audit.";
}

// HOMEWORK

function homeworkHelper() {
  const subject=document.getElementById("hwSubject").value;
  const level=document.getElementById("hwLevel").value;
  const question=document.getElementById("hwQuestion").value.trim();
  const mode=document.getElementById("hwMode").value;
  const output=document.getElementById("hwOutput");

  if(!question) {
    output.textContent="ERROR: Enter your homework question first.";
    return;
  }

  const guides={

    explain:
`SUBJECT: ${subject}
LEVEL: ${level}

CONCEPT EXPLANATION GUIDE

1. Identify the main topic.
2. Find important definitions.
3. Review the relevant rules.
4. Connect the concepts.
5. Explain what you learned.

YOUR QUESTION:
${question}

TASK:
Write down what you already understand.`,

    steps:
`STEP-BY-STEP GUIDE

STEP 1: Read the question carefully.
STEP 2: Identify the information provided.
STEP 3: Find the relevant formula or concept.
STEP 4: Apply the correct method.
STEP 5: Check your reasoning.

QUESTION:
${question}

Start with STEP 1.`,

    hints:
`STUDY HINTS

HINT 1: Identify important keywords.
HINT 2: Think about the topic being tested.
HINT 3: Remember examples from your lessons.
HINT 4: Try the first part independently.

QUESTION:
${question}

Discover the solution yourself.`,

    check:
`WORK REVIEW CHECKLIST

QUESTION:
${question}

[ ] Did I answer the actual question?
[ ] Did I use the correct method?
[ ] Are my calculations correct?
[ ] Did I explain my reasoning?
[ ] Did I review the final result?

This local tool cannot automatically verify
whether your answer is correct.`,

    plan:
`HOMEWORK STUDY PLAN

SUBJECT: ${subject}
LEVEL: ${level}

1. Read the assignment.
2. Divide it into smaller tasks.
3. Start with the easiest section.
4. Review your class notes.
5. Take short breaks.
6. Check your completed work.
7. Review everything before submission.

ASSIGNMENT:
${question}

GOAL:
Understand the material.`
  };

  output.textContent=guides[mode];
}

function clearHomework() {
  document.getElementById("hwQuestion").value="";
  document.getElementById("hwOutput").textContent=
    "Waiting for your assignment...";
}

// SETTINGS

function setIntensity(value) {
  document.documentElement.style.setProperty(
    "--green","rgba(0,255,102,"+value+")"
  );
}

function toggleRain() {
  rainEnabled=!rainEnabled;
  if(rainEnabled) {
    ctx.clearRect(0,0,canvas.width,canvas.height);
  }
}

function resetSettings() {
  rainEnabled=true;
  rainSpeed=4;

  document.documentElement.style.setProperty(
    "--green","#00ff66"
  );

  ctx.clearRect(0,0,canvas.width,canvas.height);
}

// INITIALIZATION

console.log("CH3Z JAILBR3AK V6.1 INITIALIZED");

</script>

</body>
</html>
