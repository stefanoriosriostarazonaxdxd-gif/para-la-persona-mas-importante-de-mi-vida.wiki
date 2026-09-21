<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>💛 Feliz Día de las Flores Amarillas</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; font-family:'Segoe UI', Arial, sans-serif; }
  body {
    background: linear-gradient(135deg, #FFF9C4, #FFE082, #C8E6C9, #81C784);
    min-height:100vh; display:flex; align-items:center; justify-content:center;
    overflow-x:hidden;
  }
  .flower { position:fixed; font-size:28px; opacity:.55; animation:float 6s infinite alternate; z-index:0; }
  .flower:nth-child(1){ top:5%; left:5%; animation-delay:0s; }
  .flower:nth-child(2){ top:15%; left:85%; animation-delay:1s; }
  .flower:nth-child(3){ top:70%; left:8%; animation-delay:2s; }
  .flower:nth-child(4){ top:80%; left:80%; animation-delay:3s; }
  .flower:nth-child(5){ top:40%; left:50%; animation-delay:1.5s; }
  .flower:nth-child(6){ top:90%; left:45%; animation-delay:2.5s; }
  .flower:nth-child(7){ top:25%; left:30%; animation-delay:.5s; }
  .flower:nth-child(8){ top:60%; left:92%; animation-delay:3.5s; }
  @keyframes float { from{ transform:translateY(0) rotate(0deg);} to{ transform:translateY(-25px) rotate(20deg);} }

  .card {
    background: rgba(255,255,255,.92);
    border-radius:30px; padding:40px 45px; max-width:720px; width:92%;
    box-shadow:0 15px 35px rgba(0,0,0,.18), 0 0 0 8px #FFD54F, 0 0 0 14px #66BB6A;
    text-align:center; position:relative; z-index:1;
    animation:pop .7s ease;
  }
  @keyframes pop { from{ transform:scale(.85); opacity:0;} to{ transform:scale(1); opacity:1;} }

  h1 { color:#B8860B; font-size:2.4rem; text-shadow:2px 2px 4px #FFE082; margin-bottom:8px; }
  h2 { color:#6B8E23; font-size:1.6rem; margin-bottom:20px; }
  p   { color:#5D5D5D; font-size:1.15rem; line-height:1.7; margin-bottom:18px; }

  .btn {
    background: linear-gradient(135deg, #FFD54F, #FFB300);
    color:#4A3B00; border:none; padding:14px 38px; font-size:1.25rem; font-weight:bold;
    border-radius:50px; cursor:pointer; margin:10px;
    box-shadow:0 6px 15px rgba(255,179,0,.5); transition:.2s;
  }
  .btn:hover { transform:scale(1.07); background:linear-gradient(135deg,#FFC107,#FFA000); }
  .btn-green {
    background: linear-gradient(135deg, #66BB6A, #43A047);
    color:#fff; border:none; padding:14px 38px; font-size:1.25rem; font-weight:bold;
    border-radius:50px; cursor:pointer; margin:10px;
    box-shadow:0 6px 15px rgba(67,160,71,.5); transition:.2s;
  }
  .btn-green:hover { transform:scale(1.07); background:linear-gradient(135deg,#4CAF50,#388E3C); }

  .hidden { display:none; }
  .screen { display:block; }

  .portrait {
    width:260px; height:260px; margin:10px auto; border-radius:50%;
    border:6px solid #FFD54F; box-shadow:0 0 0 6px #66BB6A;
    background: linear-gradient(145deg,#FFF3B0,#FFE082);
    position:relative; overflow:hidden;
  }
  .portrait .mom { position:absolute; top:30px; left:35px; width:100px; height:120px; background:#F5C9A0; border-radius:50% 50% 40% 40%; }
  .portrait .mom .hair { position:absolute; top:-20px; left:-8px; width:116px; height:50px; background:#5D4037; border-radius:50% 50% 20% 20%; }
  .portrait .mom .eye{ position:absolute; top:40px; width:10px; height:10px; background:#333; border-radius:50%; }
  .portrait .mom .eye.l{ left:22px; } .portrait .mom .eye.r{ left:58px; }
  .portrait .mom .smile{ position:absolute; top:72px; left:32px; width:30px; height:8px; border-bottom:3px solid #B85C38; border-radius:50%; }
  .portrait .mom .body{ position:absolute; top:95px; left:10px; width:80px; height:90px; background:#FFD54F; border-radius:20px; }
  .portrait .kid { position:absolute; top:60px; right:30px; width:85px; height:100px; background:#F5C9A0; border-radius:50% 50% 40% 40%; }
  .portrait .kid .hair{ position:absolute; top:-15px; right:-5px; width:95px; height:42px; background:#3E2723; border-radius:50% 50% 15% 15%; }
  .portrait .kid .eye{ position:absolute; top:34px; width:9px; height:9px; background:#333; border-radius:50%; }
  .portrait .kid .eye.l{ left:20px; } .portrait .kid .eye.r{ left:50px; }
  .portrait .kid .smile{ position:absolute; top:60px; left:28px; width:26px; height:7px; border-bottom:3px solid #B85C38; border-radius:50%; }
  .portrait .kid .body{ position:absolute; top:80px; left:8px; width:70px; height:75px; background:#66BB6A; border-radius:20px; }
  .portrait .heart{ position:absolute; top:110px; left:105px; font-size:30px; }

  .fade { animation:pop .8s ease; }
</style>
</head>
<body>

<div class="flower">🌻</div><div class="flower">🌼</div><div class="flower">🌷</div>
<div class="flower">🌻</div><div class="flower">🌼</div><div class="flower">🌷</div>
<div class="flower">🌻</div><div class="flower">🌼</div>

<div class="card screen" id="s1">
  <h1>💛 Feliz Día de las Flores Amarillas 💛</h1>
  <h2>🌼 Para ti, mi mamá 🌼</h2>
  <p>Hoy es un día muy especial, y quería dedicártelo a ti, porque nadie lo merece más que tú. 🌻</p>
  <p>¿Me aceptas este regalo hecho con todo mi corazón?</p>
  <button class="btn" onclick="goYes()">Sí 💛</button>
  <button class="btn" onclick="goNo()">No 🙈</button>
</div>

<div class="card hidden" id="s2">
  <h1>🌷 Gracias por decir que sí 🌷</h1>
  <p>Mamá, quiero que sepas que eres la persona más importante que me queda en la vida.</p>
  <p>Te quiero, te amo, aunque a veces sea molestoso… pero así es mi forma de querer. 💛</p>
  <p>Recuerda que aquí estaré siempre, yo, tu hijo <b>Stefano</b>. 🌻</p>
  <button class="btn" onclick="showS3()">Siguiente ➡️</button>
</div>

<div class="card hidden" id="s3">
  <h1>👩‍👦 Tú y yo, siempre</h1>
  <div class="portrait">
    <div class="mom"><div class="hair"></div><div class="eye l"></div><div class="eye r"></div><div class="smile"></div><div class="body"></div></div>
    <div class="kid"><div class="hair"></div><div class="eye l"></div><div class="eye r"></div><div class="smile"></div><div class="body"></div></div>
    <div class="heart">💛</div>
  </div>
  <p><i>"Aunque sea malcriado, seré tu malcriado."</i></p>
  <button class="btn" onclick="showS4()">Siguiente ➡️</button>
</div>

<div class="card hidden" id="s4">
  <h1>💛 Feliz Día de las Flores Amarillas 💛</h1>
  <p>Abajo, no pienses que serás una espectadora… y menos sabiendo que soy tu hijo. 🌻</p>
  <p>Recuerda que yo soy tu hijo, tú eres mi mamá, mi todo, mi causa. Tú solita, cualquier cosa… pero ahí estoy yo. 🥰</p>
  <p>Aunque a veces me porte mal, o ya empiece a salir tal vez mucho, yo siempre voy a estar ahí. 💛</p>
  <p>Quiero decir también que <b>tú eres la persona más importante que me queda</b>. Te quiero, te amo, aunque sea molestoso… pero así es mi forma de querer. 🌼</p>
  <p>Recuerda que aquí estaré yo, tu hijo <b>Stefano</b>. 💛</p>
  <button class="btn-green" onclick="showS5()">Siguiente último ➡️</button>
</div>

<div class="card hidden" id="s5">
  <h1 style="font-size:2.8rem;">🌻 FELIZ DÍA DE LAS FLORES AMARILLAS!! 🌻</h1>
  <p style="font-size:3rem;">💛🌼💛</p>
  <p>Te amo, mamá. Siempre serás mi flor amarilla favorita. 🌷💛</p>
  <p style="font-size:1.2rem; color:#6B8E23;">— Con todo mi amor, tu hijo <b>Stefano</b> 💛</p>
</div>

<script>
  var noCount = 0;
  var noMessages = ["😅 Tan mal hijo…", "🙈 ¿Por qué nooo?", "😲 Me sorprendo…"];

  function goNo(){
    noCount++;
    var msg = noMessages[(noCount - 1) % noMessages.length];
    alert("💛 " + msg + "\n\nInténtalo de nuevo, mamá 😊");
  }

  function goYes(){
    document.getElementById('s1').classList.add('hidden');
    var s2 = document.getElementById('s2');
    s2.classList.remove('hidden');
    s2.classList.add('fade');
  }
  function showS3(){
    document.getElementById('s2').classList.add('hidden');
    var s3 = document.getElementById('s3');
    s3.classList.remove('hidden');
    s3.classList.add('fade');
  }
  function showS4(){
    document.getElementById('s3').classList.add('hidden');
    var s4 = document.getElementById('s4');
    s4.classList.remove('hidden');
    s4.classList.add('fade');
  }
  function showS5(){
    document.getElementById('s4').classList.add('hidden');
    var s5 = document.getElementById('s5');
    s5.classList.remove('hidden');
    s5.classList.add('fade');
  }
</script>
</body>
</html>
