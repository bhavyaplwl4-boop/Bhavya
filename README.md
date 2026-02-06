<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bhondu Valentine 💖</title>
  <style>
    *{
      box-sizing:border-box;
      font-family:'Poppins','Segoe UI',sans-serif;
    }
    body{
      margin:0;
      height:100vh;
      display:flex;
      align-items:center;
      justify-content:center;
      background:linear-gradient(135deg,#ffc1d9,#ffe6f0);
      overflow:hidden;
    }
    .slide{
      display:none;
      text-align:center;
      animation:fade 0.8s ease;
    }
    .slide.active{display:block;}h1{color:#7a003c;margin-bottom:15px;}
.subtitle{color:#8a1453;margin-bottom:25px;}

button{
  padding:16px 28px;
  border:none;
  border-radius:30px;
  font-size:18px;
  cursor:pointer;
  color:white;
  box-shadow:0 10px 20px rgba(0,0,0,0.25);
  transition:transform 0.2s, box-shadow 0.2s;
  margin:10px;
}
button:hover{
  transform:translateY(-3px);
  box-shadow:0 14px 26px rgba(0,0,0,0.3);
}

.btn-red{background:#c4001a;}
.btn-blue{background:#0b2c5d;}
.btn-yes{background:#ff4d88;}

/* GAME */
#gameArea{
  width:300px;
  height:220px;
  background:#ffe0ec;
  border-radius:20px;
  margin:20px auto;
  position:relative;
  overflow:hidden;
}
.rose{
  position:absolute;
  font-size:32px;
  cursor:pointer;
  animation:float 3s infinite alternate ease-in-out;
}

#targetArea{
  margin-top:15px;
  font-size:34px;
}

.locked{
  opacity:0.4;
  pointer-events:none;
}

.final-rose{font-size:90px;margin-bottom:10px;}

.letter{
  background:white;
  padding:20px;
  border-radius:15px;
  box-shadow:0 10px 25px rgba(0,0,0,0.25);
  max-width:340px;
  margin:auto;
}

.letter p{
  color:#b30047;
  font-size:17px;
  line-height:1.6;
  font-weight:600;
}

@keyframes fade{
  from{opacity:0;transform:translateY(20px);}to{opacity:1;transform:translateY(0);}
}
@keyframes float{
  from{transform:translateY(0);}to{transform:translateY(-12px);}
}

  </style>
</head>
<body>  <!-- Slide 1 -->  <div class="slide active" id="s1">
    <h1>🚫 Entry Check 🚫</h1>
    <p class="subtitle">Only elite category allowed</p>
    <button class="btn-red" onclick="go(2)">Only bhondu people are allowed to tap 😌</button>
  </div>  <!-- Slide 2 -->  <div class="slide" id="s2">
    <h1>🔐 Verification 🔐</h1>
    <p class="subtitle">Think carefully before tapping</p>
    <button class="btn-blue" onclick="go(3)">Only Bhavya ka pati can tap to open 💙</button>
  </div>  <!-- Slide 3 -->  <div class="slide" id="s3">
    <h1>💘 Are you ready for Valentine’s Week? 💘</h1>
    <p class="subtitle">There is only one correct answer 😏</p>
    <button class="btn-yes" onclick="go(4)">Yes 💕</button>
    <button class="btn-yes" onclick="go(4)">Yes 😌</button>
  </div>  <!-- Slide 4 GAME -->  <div class="slide" id="s4">
    <h1>🌹 Rose Alignment Game 🌹</h1>
    <p class="subtitle">Catch 5 moving roses and align them below</p><div id="gameArea"></div>

<div id="targetArea">🌹 🌹 🌹 🌹 🌹</div>
<p class="subtitle" id="gameText">Aligned: 0 / 5</p>

<button id="finishBtn" class="btn-yes locked" onclick="go(5)">Unlock the surprise 💖</button>

  </div>  <!-- Slide 5 FINAL -->  <div class="slide" id="s5">
    <div class="final-rose">🌹</div>
    <div class="letter">
      <p>
        Happiest Rose Day mere gulab ke phool with zero kaatein 🌹<br><br>
        I love you the most and will forever love you <b>THE MOST</b> mere bhondu 😭💕<br><br>
        This rose is special because this flower is for the prettiest flower 🥹<br><br>
        Aur tere roses ki value mere liye kabhi kam nahi hongi bhondu 🥹💕<br>
        Tu aur tere flowers hamesha mere liye special rahenge 🌸<br><br>
        I love you so much Sumit. You da real rose 💋
      </p>
    </div>
  </div><script>
  function go(n){
    document.querySelectorAll('.slide').forEach(s=>s.classList.remove('active'));
    document.getElementById('s'+n).classList.add('active');
  }

  /* GAME LOGIC */
  const gameArea = document.getElementById('gameArea');
  const gameText = document.getElementById('gameText');
  const finishBtn = document.getElementById('finishBtn');
  let collected = 0;

  function createRose(){
    const r = document.createElement('div');
    r.className = 'rose';
    r.innerText = '🌹';
    r.style.left = Math.random()*260 + 'px';
    r.style.top = Math.random()*180 + 'px';
    r.onclick = () => {
      r.remove();
      collected++;
      gameText.innerText = `Aligned: ${collected} / 5`;
      document.getElementById('targetArea').innerText = '🌹 '.repeat(collected);
      if(collected>=5){
        finishBtn.classList.remove('locked');
      }
    };
    gameArea.appendChild(r);
    setTimeout(()=>r.remove(),5000);
  }

  setInterval(()=>{
    if(document.getElementById('s4').classList.contains('active') && collected<5){
      createRose();
    }
  },700);
</script></body>
</html>
