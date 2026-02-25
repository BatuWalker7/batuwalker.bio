# batuwalker.bio[batuwalker.html](https://github.com/user-attachments/files/25560560/batuwalker.html)
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BatuWalker Bio</title>

<style>

/* =================== GENEL =================== */
html,body{
margin:0;
padding:0;
height:100%;
font-family:Arial, sans-serif;
overflow:hidden;
}

/* =================== ARKA PLAN VİDEO =================== */
video{
position:fixed;
min-width:100%;
min-height:100%;
object-fit:cover;
z-index:-1;
}

/* =================== KARARTMA =================== */
.overlay{
position:fixed;![walker jpg](https://github.com/user-attachments/assets/99225794-0d01-4353-92d2-b5117124fd51)

width:100%;
height:100%;
background:rgba(0,0,0,0.65);
z-index:0;
}

/* =================== İÇERİK =================== */
.content{
position:relative;
z-index:2;
text-align:center;
color:white;
top:50%;
transform:translateY(-50%);
animation:fadeIn 1.5s ease-in-out;
}

/* =================== PROFİL =================== */
.profile{
width:160px;
height:160px;
border-radius:50%;
border:4px solid white;
object-fit:cover;
transition:0.3s;
}

.profile:hover{
transform:scale(1.1);
}

/* =================== BAŞLIK =================== */
h1{
font-size:45px;
text-shadow:0 0 10px white,0 0 20px white;
}

/* =================== BUTON =================== */
.btn{
display:block;
width:230px;
margin:15px auto;
padding:12px;
background:white;
color:black;
text-decoration:none;
border-radius:30px;
font-weight:bold;
transition:0.3s;
box-shadow:0 0 10px white;
}

.btn:hover{
background:black;
color:white;
box-shadow:0 0 25px white;
}

/* =================== BİLGİ =================== */
.info{
margin-top:20px;
color:#aaa;
}

/* =================== SES BUTONU =================== */
.soundBtn{
position:fixed;
bottom:20px;
right:20px;
padding:10px 15px;
background:white;
color:black;
border-radius:20px;
cursor:pointer;
font-weight:bold;
}

/* =================== ANİMASYON =================== */
@keyframes fadeIn{
from{opacity:0; transform:translateY(-30px);}
to{opacity:1; transform:translateY(0);}
}

</style>
</head>
<body>

<!-- 🔥 ARKA PLAN -->
<video id="bgVideo" autoplay muted loop>
<source src="supra.mp4" type="video/mp4">
</video>

<div class="overlay"></div>

<!-- 🔥 İÇERİK -->
<div class="content">

<img src="walker.jpg" class="profile">

<h1>BatuWalker Bio</h1>
<p>Risk almadan kazanılmaz.</p>

<a class="btn" href="https://instagram.com/batuz067" target="_blank">
Instagram @batuz_067
</a>

<div class="info">
İletişim - Bulabilirsen :)
</div>

</div>

<!-- 🔊 SES KONTROL -->
<div class="soundBtn" onclick="toggleSound()">
🔊 Ses Aç
</div>

<script>

let video = document.getElementById("bgVideo");
let btn = document.querySelector(".soundBtn");

function toggleSound(){
if(video.muted){
video.muted = false;
btn.innerHTML = "🔇 Ses Kapat";
}else{
video.muted = true;
btn.innerHTML = "🔊 Ses Aç";
}
}

</script>

</body>
</html>
