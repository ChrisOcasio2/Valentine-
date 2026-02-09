<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Happy Valentine's Day Taina</title>  
  
<style>  
body{  
    margin:0;  
    overflow:hidden;  
    font-family:Arial, sans-serif;  
    background: linear-gradient(#ff9a9e,#fad0c4);  
    display:flex;  
    justify-content:center;  
    align-items:center;  
    height:100vh;  
    text-align:center;  
    color:white;  
}  
  
.card{  
    background:rgba(255,255,255,0.15);  
    padding:40px;  
    border-radius:20px;  
    backdrop-filter:blur(8px);  
    box-shadow:0 8px 20px rgba(0,0,0,0.2);  
    position:relative;  
    z-index:2;  
}  
  
button{  
    margin:10px;  
    padding:15px 25px;  
    font-size:18px;  
    border:none;  
    border-radius:30px;  
    background:#ff4b5c;  
    color:white;  
    cursor:pointer;  
}  
  
#noBtn{  
    position:absolute;  
}  
  
#answer{  
    display:none;  
    margin-top:20px;  
    font-size:1.6em;  
}  
  
/* falling hearts */  
.heart{  
    position:fixed;  
    top:-10px;  
    color:red;  
    animation:fall linear forwards;  
    z-index:1;  
}  
  
@keyframes fall{  
    to{  
        transform:translateY(110vh);  
    }  
}  
</style>  
</head>  
  
<body>  
  
<div class="card">  
    <h1>Happy Valentine's Day Taina ❤️</h1>  
    <p>You make my world brighter every single day.</p>  
  
    <h2>Will you be my Valentine?</h2>  
  
    <button onclick="yesClicked()">Yes ❤️</button>  
    <button id="noBtn" onmouseover="moveNo()">No</button>  
  
    <div id="answer">Yay! I love you ❤️</div>  
</div>  
  
<!-- music -->  
<audio autoplay loop>  
    <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mpeg">  
</audio>  
  
<script>  
/* YES click */  
function yesClicked(){  
    document.getElementById("answer").style.display="block";  
}  
  
/* moving NO button */  
function moveNo(){  
    const btn=document.getElementById("noBtn");  
    btn.style.left=Math.random()*300+"px";  
    btn.style.top=Math.random()*200+"px";  
}  
  
/* falling hearts generator */  
function createHeart(){  
    const heart=document.createElement("div");  
    heart.classList.add("heart");  
    heart.innerHTML="❤️";  
    heart.style.left=Math.random()*100+"vw";  
    heart.style.animationDuration=(Math.random()*3+2)+"s";  
    document.body.appendChild(heart);  
  
    setTimeout(()=>heart.remove(),5000);  
}  
setInterval(createHeart,300);  
</script>  
  
</body>  
</html>  
