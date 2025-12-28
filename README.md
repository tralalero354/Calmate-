<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Roblox</title>
<style>
body{
  margin:0;
  font-family: Arial, sans-serif;
  background:#f2f2f2;
}
.header{
  background:white;
  padding:15px;
  font-size:22px;
  font-weight:bold;
}
.overlay{
  position:fixed;
  top:0;left:0;
  width:100%;height:100%;
  background:rgba(0,0,0,.5);
  display:flex;
  align-items:center;
  justify-content:center;
}
.popup{
  background:#1f1f1f;
  color:white;
  width:85%;
  max-width:320px;
  border-radius:12px;
  text-align:center;
  padding:20px;
}
.btn{
  margin-top:15px;
  padding:12px;
  border:none;
  border-radius:8px;
  width:100%;
  font-size:16px;
}
.green{background:#00b06f;color:white;}
.gray{background:#3a3a3a;color:white;}
.meme{display:none;}
</style>
</head>

<body>
<div class="header">Inicio</div>

<div class="overlay" id="pop">
  <div class="popup">
    <h2>🎉 ¡Ganaste 500 Robux!</h2>
    <p>Felicidades, tu cuenta fue seleccionada.</p>
    <button class="btn green" onclick="meme()">Reclamar</button>
    <button class="btn gray" onclick="alert('Error inesperado 😅')">Cerrar</button>
  </div>
</div>

<div class="overlay meme" id="meme">
  <div class="popup">
    <h2>💀 ERA BROMA</h2>
    <p>JAJAJA caíste bro</p>
    <img src="https://i.imgflip.com/4/30b1gx.jpg" width="100%" style="border-radius:8px">
    <button class="btn green" onclick="location.reload()">Aceptar derrota</button>
  </div>
</div>

<script>
function meme(){
  document.getElementById("pop").style.display="none";
  document.getElementById("meme").style.display="flex";
}
</script>
</body>
</html>
