<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Titli 🦋</title>

<style>
body {
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    margin:0;
    background: linear-gradient(135deg,#ffd6e0,#ffe8cc);
    font-family:Arial;
    overflow:hidden;
    text-align:center;
}

.container {
    background:white;
    padding:30px;
    border-radius:25px;
    box-shadow:0 10px 30px rgba(0,0,0,0.1);
    max-width:400px;
    width:85%;
}

.gif-img {
    width:100%;
    max-width:180px;
    border-radius:15px;
    margin-bottom:10px;
}

h1 { color:#ff4d6d; }
p { color:#555; }

button {
    padding:12px 25px;
    border:none;
    border-radius:50px;
    font-size:16px;
    background:#ff4d6d;
    color:white;
    cursor:pointer;
    margin-top:15px;
}

.hidden { display:none; }

.fade-in {
    animation:fadeIn 0.5s ease-in;
}

@keyframes fadeIn {
    from {opacity:0; transform:scale(0.9);}
    to {opacity:1; transform:scale(1);}
}
</style>
</head>

<body onclick="playMusic()">

<audio id="music" loop>
<source src="song.mp3" type="audio/mpeg">
</audio>

<!-- Screen 1 -->
<div id="screen1" class="container">
<img src="https://media.tenor.com/6e4cC6y1b0kAAAAi/birthday-cake.gif" class="gif-img">
<h1>🎂 Happy Birthday TITLI 🦋</h1>
<p>Not just a girl… you’re a whole vibe 💖</p>
<p>Ready to feel something special? 🎁</p>
<button onclick="nextScreen(2)">Start 💕</button>
</div>

<!-- Screen 2 -->
<div id="screen2" class="container hidden fade-in">
<h1>✨ Our Little Memories ✨</h1>
<p>Remember when we were neighbours? 🏡</p>
<p>When my ball landed on your terrace…</p>
<p>and almost hit my face 😭</p>
<p>But somehow… that moment became one of the cutest memories with you 💖</p>
<p>From that day… you became someone special 🦋</p>
<button onclick="nextScreen(3)">Next ➡</button>
</div>

<!-- Screen 3 -->
<div id="screen3" class="container hidden fade-in">
<h1>😍 That Saree Moment 😍</h1>
<p>The day you wore that saree at farewell…</p>
<p>I swear, time literally stopped ⏳</p>
<p>I looked at you and got completely shocked…</p>
<p>Like… how can someone look THAT beautiful? 💖</p>
<p>And that bullet ride… 🏍️</p>
<p>Felt like I was living a dream with the most beautiful girl beside me ✨</p>
<button onclick="nextScreen(4)">Next 💫</button>
</div>

<!-- Screen 4 -->
<div id="screen4" class="container hidden fade-in">
<h1>💖 Why Kush Loves You 💖</h1>
<p>Your smile hits different 😊</p>
<p>Your presence feels like peace 🕊️</p>
<p>You’re not just special… you’re irreplaceable 💞</p>
<p>And honestly… my heart chose you without asking me ❤️</p>

<p style="margin-top:15px; font-weight:bold; color:#ff4d6d;">
You’re not just my favorite person…  
you’re my favorite feeling 💫
</p>

<button onclick="nextScreen(5)">Next 🎁</button>
</div>

<!-- Screen 5 -->
<div id="screen5" class="container hidden fade-in">
<h1>🎉 Happy Birthday Once Again 🎉</h1>
<p>❤️ Titli & Kush ❤️</p>

<p>You are my today, my tomorrow, and my forever 💞</p>

<p style="font-weight:bold; color:#ff4d6d;">
Be ready… 👀  
Your surprises and lovely gifts are waiting for you 🎁💖
</p>

<p style="margin-top:10px;">
Made with love by Kush ❤️
</p>
</div>

<script>
function playMusic(){
    var audio=document.getElementById("music");
    if(audio.paused){
        audio.play().catch(e=>{});
    }
}

function nextScreen(num){
    document.querySelectorAll('.container').forEach(c=>c.classList.add('hidden'));
    document.getElementById('screen'+num).classList.remove('hidden');
}
</script>

</body>
</html>
