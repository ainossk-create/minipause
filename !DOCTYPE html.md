<!DOCTYPE html>  
<html lang="fr">  
<head>  
<meta charset="UTF-8">  
<title>Mini Pause Magique 🌙</title>  
  
<style>  
body {  
    margin: 0;  
    overflow: hidden;  
    font-family: Arial, sans-serif;  
    background: linear-gradient(to bottom, #1e2a38, #2c5364);  
    color: white;  
    transition: background 0.8s;  
}  
  
/* MODE NUIT */  
body.night {  
    background: linear-gradient(to bottom, #05070d, #0b1a2a);  
}  
  
/* étoiles */  
.star {  
    position: absolute;  
    width: 2px;  
    height: 2px;  
    background: white;  
    border-radius: 50%;  
    animation: twinkle 2s infinite alternate;  
}  
  
@keyframes twinkle {  
    from { opacity: 0.2; }  
    to { opacity: 1; }  
}  
  
/* lune */  
.moon {  
    position: absolute;  
    top: 60px;  
    right: 80px;  
    width: 80px;  
    height: 80px;  
    background: #fff8dc;  
    border-radius: 50%;  
    box-shadow: 0 0 30px rgba(255,255,255,0.6);  
    transition: 0.5s;  
}  
  
body.night .moon {  
    transform: scale(1.2);  
}  
  
/* étoile filante */  
.shooting-star {  
    position: absolute;  
    width: 120px;  
    height: 2px;  
    background: linear-gradient(-45deg, white, transparent);  
    transform: rotate(45deg);  
    animation: shoot 6s infinite;  
}  
  
@keyframes shoot {  
    0% { top: -50px; left: -50px; opacity: 0; }  
    10% { opacity: 1; }  
    100% { top: 100%; left: 100%; opacity: 0; }  
}  
  
/* bulles */  
.bubble-float {  
    position: absolute;  
    width: 20px;  
    height: 20px;  
    border-radius: 50%;  
    background: rgba(255,255,255,0.1);  
    animation: floatUp 10s linear infinite;  
}  
  
@keyframes floatUp {  
    from { transform: translateY(100vh); opacity: 0; }  
    to { transform: translateY(-10vh); opacity: 1; }  
}  
  
/* nuages */  
.cloud {  
    position: absolute;  
    background: rgba(255,255,255,0.15);  
    border-radius: 50%;  
    width: 120px;  
    height: 60px;  
    filter: blur(10px);  
    animation: moveCloud 40s linear infinite;  
}  
  
@keyframes moveCloud {  
    from { transform: translateX(-150px); }  
    to { transform: translateX(110vw); }  
}  
  
/* contenu */  
.container {  
    position: relative;  
    z-index: 2;  
    text-align: center;  
    top: 50%;  
    transform: translateY(-50%);  
}  
  
h1 {  
    font-size: 28px;  
}  
  
p {  
    opacity: 0.8;  
}  
  
/* bouton bulle */  
#bubble {  
    width: 120px;  
    height: 120px;  
    border-radius: 50%;  
    background: rgba(255,255,255,0.15);  
    backdrop-filter: blur(8px);  
    display: flex;  
    align-items: center;  
    justify-content: center;  
    font-size: 40px;  
    margin: 20px auto;  
    cursor: pointer;  
    transition: 0.2s;  
}  
  
#bubble:active {  
    transform: scale(0.9);  
}  
  
.message {  
    margin-top: 15px;  
    min-height: 20px;  
}  
  
/* boutons */  
button {  
    margin: 5px;  
    padding: 8px 14px;  
    border-radius: 20px;  
    border: none;  
    background: rgba(255,255,255,0.2);  
    color: white;  
    cursor: pointer;  
}  
</style>  
</head>  
  
<body>  
  
<div class="moon"></div>  
<div class="shooting-star"></div>  
  
<div class="container">  
    <h1>Mini Pause 🌙</h1>  
    <p>Respire… clique… relâche ✨</p>  
  
    <div id="bubble">☁️</div>  
    <div class="message" id="message"></div>  
  
    <button onclick="toggleSound()">🎶 Son</button>  
    <button onclick="toggleNight()">🌙 Mode nuit</button>  
</div>  
  
<audio id="sound" loop>  
<source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_c8b1b7d7c2.mp3?filename=relaxing-music-11750.mp3">  
</audio>  
  
<script>  
// étoiles  
for (let i = 0; i < 120; i++) {  
    let star = document.createElement("div");  
    star.className = "star";  
    star.style.top = Math.random() * window.innerHeight + "px";  
    star.style.left = Math.random() * window.innerWidth + "px";  
    document.body.appendChild(star);  
}  
  
// bulles  
for (let i = 0; i < 20; i++) {  
    let b = document.createElement("div");  
    b.className = "bubble-float";  
    b.style.left = Math.random() * 100 + "vw";  
    b.style.animationDuration = (8 + Math.random() * 5) + "s";  
    document.body.appendChild(b);  
}  
  
// nuages  
for (let i = 0; i < 5; i++) {  
    let c = document.createElement("div");  
    c.className = "cloud";  
    c.style.top = Math.random() * 50 + "vh";  
    document.body.appendChild(c);  
}  
  
// messages  
const messages = [  
    "Respire doucement 🌿",  
    "Tu es en sécurité 🌙",  
    "Relâche ton cœur 💫",  
    "Tout est calme ✨",  
    "Un moment pour toi ☁️"  
];  
  
const bubble = document.getElementById("bubble");  
const message = document.getElementById("message");  
  
bubble.onclick = () => {  
    const random = messages[Math.floor(Math.random() * messages.length)];  
    message.textContent = random;  
};  
  
// son  
let sound = document.getElementById("sound");  
let playing = false;  
  
function toggleSound() {  
    if (!playing) {  
        sound.play();  
        playing = true;  
    } else {  
        sound.pause();  
        playing = false;  
    }  
}  
  
// mode nuit  
function toggleNight() {  
    document.body.classList.toggle("night");  
}  
</script>  
  
</body>  
</html>  
