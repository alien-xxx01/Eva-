<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Valentine Challenge</title>
<style>
    * { margin:0; padding:0; box-sizing:border-box; font-family:'Arial', sans-serif; }
    body { min-height:100vh; display:flex; justify-content:center; align-items:center; background: linear-gradient(to bottom, #ffc0cb, #ff69b4); overflow:hidden; }
    .page { position:absolute; top:0; left:0; width:100%; height:100%; display:flex; flex-direction:column; justify-content:center; align-items:center; transition: opacity 0.6s, transform 0.6s; }
    .hidden { opacity:0; pointer-events:none; transform:scale(0.95); }
    .card { background:rgba(255,255,255,0.2); padding:30px 50px; border-radius:20px; text-align:center; color:#fff; backdrop-filter: blur(10px); }
    h1 { margin-bottom:20px; font-size:2rem; }
    button { margin:10px; padding:12px 25px; font-size:1.2rem; border:none; border-radius:12px; cursor:pointer; background:#ff69b4; color:#fff; transition:0.3s; }
    button:hover { background:#ff1493; }
    .keypad { display:grid; grid-template-columns: repeat(3, 80px); gap:10px; margin-top:20px; }
    .keypad button { font-size:1.5rem; }
    input[type="text"] { padding:10px 15px; font-size:1.2rem; border-radius:10px; border:none; text-align:center; margin-top:15px; width:200px; }
    .message { margin-top:15px; font-size:1.2rem; }
    .aura { color:#fff; text-shadow:0 0 8px #fff,0 0 12px #ff69b4,0 0 18px #ff1493,0 0 24px #ff1493; animation:pulse 1.5s infinite; }
    @keyframes pulse { 0%,100% { text-shadow:0 0 8px #fff,0 0 12px #ff69b4,0 0 18px #ff1493,0 0 24px #ff1493; } 50% { text-shadow:0 0 12px #fff,0 0 18px #ff69b4,0 0 24px #ff1493,0 0 30px #ff1493; } }
    .hearts { position:absolute; animation: floatUp 5s linear infinite; }
    @keyframes floatUp { 0% { transform:translateY(100vh) rotate(0deg); } 100% { transform:translateY(-10vh) rotate(360deg); } }
</style>
</head>
<body>

<!-- Page 1 -->
<div class="page" id="page1">
    <div class="card">
        <h1>Hey Eva!</h1>
        <p>I have small tests so we can reach the final level 💖</p>
        <button onclick="nextPage(2)">Ready</button>
    </div>
</div>

<!-- Page 2 - Birthday -->
<div class="page hidden" id="page2">
    <div class="card">
        <h1>My Birthday?</h1>
        <input type="text" id="birthdayInput" placeholder="DD/MM/YYYY">
        <div class="keypad">
            <button onclick="addKey('1')">1</button>
            <button onclick="addKey('2')">2</button>
            <button onclick="addKey('3')">3</button>
            <button onclick="addKey('4')">4</button>
            <button onclick="addKey('5')">5</button>
            <button onclick="addKey('6')">6</button>
            <button onclick="addKey('7')">7</button>
            <button onclick="addKey('8')">8</button>
            <button onclick="addKey('9')">9</button>
            <button onclick="addKey('0')">0</button>
            <button onclick="addKey('/')">/</button>
            <button onclick="clearInput()">C</button>
        </div>
        <button onclick="checkBirthday()">Submit</button>
        <div class="message" id="birthdayMsg"></div>
    </div>
</div>

<!-- Page 3 - Favorite Color -->
<div class="page hidden" id="page3">
    <div class="card">
        <h1>My Favorite Color?</h1>
        <input type="text" id="colorInput" placeholder="Type your answer">
        <button onclick="checkColor()">Submit</button>
        <div class="message" id="colorMsg"></div>
    </div>
</div>

<!-- Page 4 - Sisters -->
<div class="page hidden" id="page4">
    <div class="card">
        <h1>How many sisters do I have?</h1>
        <button onclick="checkSisters(this)">2</button>
        <button onclick="checkSisters(this)">3</button>
        <button onclick="checkSisters(this)">1</button>
        <button onclick="checkSisters(this)">4</button>
        <div class="message" id="sistersMsg"></div>
    </div>
</div>

<!-- Page 5 - First Kiss -->
<div class="page hidden" id="page5">
    <div class="card">
        <h1>Where was our first kiss?</h1>
        <input type="text" id="kissInput" placeholder="Type your answer">
        <button onclick="checkKiss()">Submit</button>
        <div class="message" id="kissMsg"></div>
    </div>
</div>

<!-- Page 6 - What I Like Most -->
<div class="page hidden" id="page6">
    <div class="card">
        <h1>What do I like most about you?</h1>
        <p>Pick 2 emojis</p>
        <button onclick="selectEmoji(this)">🍑</button>
        <button onclick="selectEmoji(this)">🐱</button>
        <button onclick="selectEmoji(this)">🍒</button>
        <button onclick="selectEmoji(this)">👁️</button>
        <button onclick="selectEmoji(this)">🫦</button>
        <button onclick="selectEmoji(this)">😁</button>
        <div class="message" id="emojiMsg"></div>
    </div>
</div>

<!-- Page 7 - Final -->
<div class="page hidden" id="page7">
    <div class="card">
        <h1>Would you be my Valentine?</h1>
        <button onclick="finalAnswer(true)">YES ❤️</button>
        <button onclick="finalAnswer(false)">NO 🖤</button>
        <div class="message" id="finalMsg"></div>
    </div>
</div>

<script>
let selectedEmojis = [];
function nextPage(n){
    document.querySelectorAll('.page').forEach(p=>p.classList.add('hidden'));
    document.getElementById('page'+n).classList.remove('hidden');
}

function addKey(k){
    document.getElementById('birthdayInput').value += k;
}
function clearInput(){
    document.getElementById('birthdayInput').value = '';
}
function checkBirthday(){
    const val = document.getElementById('birthdayInput').value;
    if(val==='20/01/2003'){
        document.getElementById('birthdayMsg').innerHTML='✅ Correct!';
        setTimeout(()=>nextPage(3),500);
    } else {
        document.getElementById('birthdayMsg').innerHTML='❌ Incorrect!';
    }
}

function checkColor(){
    const val = document.getElementById('colorInput').value.trim().toLowerCase();
    if(val==='black'){
        document.getElementById('colorMsg').innerHTML='✅ Correct!';
        setTimeout(()=>nextPage(4),500);
    } else {
        document.getElementById('colorMsg').innerHTML='❌ Incorrect!';
    }
}

function checkSisters(btn){
    if(btn.innerText==='2'){
        document.getElementById('sistersMsg').innerHTML='✅ Correct!';
        setTimeout(()=>nextPage(5),500);
    } else {
        document.getElementById('sistersMsg').innerHTML='❌ Incorrect!';
    }
}

function checkKiss(){
    const val = document.getElementById('kissInput').value.toLowerCase();
    const valid = ['beach','sea','sand','la plage','ramla dyal lab7ar','lab7ar'];
    if(valid.some(v=>val.includes(v))){
        document.getElementById('kissMsg').innerHTML='✅ Correct!';
        setTimeout(()=>nextPage(6),500);
    } else {
        document.getElementById('kissMsg').innerHTML='❌ Incorrect!';
    }
}

function selectEmoji(btn){
    if(selectedEmojis.includes(btn.innerText)){
        selectedEmojis = selectedEmojis.filter(e=>e!==btn.innerText);
        btn.style.opacity='1';
    } else if(selectedEmojis.length<2){
        selectedEmojis.push(btn.innerText);
        btn.style.opacity='0.5';
    }
    if(selectedEmojis.length===2){
        if(selectedEmojis.includes('🍑') && selectedEmojis.includes('👁️')){
            document.getElementById('emojiMsg').innerHTML='✅ Correct!';
            setTimeout(()=>nextPage(7),500);
        } else {
            document.getElementById('emojiMsg').innerHTML='❌ Incorrect!';
        }
    } else {
        document.getElementById('emojiMsg').innerHTML='Pick exactly 2 emojis';
    }
}

function finalAnswer(isYes){
    const msg = document.getElementById('finalMsg');
    if(isYes){
        msg.innerHTML='<span class="aura">You’ve stolen my heart… 💖✨</span>';
    } else {
        msg.innerHTML='<span class="aura">Siri, tqawdi 😏🔥</span>';
    }
}
</script>
</body>
</html>
