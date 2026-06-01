# racing-drdign-xtreme
link order desain
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Racing Design Xtreme</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;800&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
background:#000;
min-height:100vh;
display:flex;
justify-content:center;
align-items:center;
padding:20px;
overflow-x:hidden;
}

/* Background Neon */
body::before{
content:"";
position:fixed;
width:500px;
height:500px;
background:#ff008c;
filter:blur(180px);
opacity:.25;
top:-150px;
right:-100px;
z-index:-1;
}

body::after{
content:"";
position:fixed;
width:400px;
height:400px;
background:#ff008c;
filter:blur(160px);
opacity:.15;
bottom:-100px;
left:-100px;
z-index:-1;
}

.container{
width:100%;
max-width:520px;
}

.card{
background:rgba(20,20,20,.85);
backdrop-filter:blur(20px);
border:1px solid rgba(255,0,140,.3);
border-radius:30px;
padding:35px;
box-shadow:
0 0 20px rgba(255,0,140,.2),
0 0 60px rgba(255,0,140,.1);
}

/* Logo Text */
.logo{
text-align:center;
margin-bottom:20px;
}

.logo h1{
font-size:42px;
font-weight:800;
line-height:1;
color:#fff;
text-transform:uppercase;
}

.logo span{
color:#ff008c;
}

.tagline{
margin-top:10px;
font-size:14px;
color:#ccc;
}

.location{
margin-top:8px;
color:#ff008c;
font-weight:700;
}

/* Neon Line */
.line{
height:3px;
width:100px;
margin:20px auto;
background:#ff008c;
box-shadow:0 0 15px #ff008c;
border-radius:20px;
}

/* Buttons */
.btn{
display:flex;
justify-content:center;
align-items:center;
text-decoration:none;
padding:18px;
margin:12px 0;
border-radius:18px;
font-weight:700;
color:#fff;
transition:.3s;
}

.btn:hover{
transform:translateY(-3px);
}

.whatsapp{
background:linear-gradient(135deg,#25D366,#128C7E);
}

.tiktok{
background:linear-gradient(135deg,#ff008c,#c3006b);
}

.order{
background:#111;
border:1px solid #ff008c;
}

/* List */
.services{
margin-top:25px;
}

.services h2{
text-align:center;
color:#ff008c;
margin-bottom:15px;
font-size:22px;
}

.list{
display:grid;
grid-template-columns:1fr 1fr;
gap:10px;
}

.item{
background:#111;
padding:12px;
border-radius:12px;
border-left:4px solid #ff008c;
font-size:14px;
}

/* Footer */
.footer{
margin-top:25px;
text-align:center;
color:#888;
font-size:13px;
}

.badge{
display:inline-block;
margin-top:15px;
padding:8px 16px;
background:#ff008c;
border-radius:50px;
font-size:12px;
font-weight:700;
}

</style>
</head>

<body>

<div class="container">

<div class="card">

<div class="logo">

<h1>
<span>RACING</span><br>
DESIGN XTREME
</h1>

<div class="tagline">
Jasa Desain Racing • Sound • Jersey • Banner
</div>

<div class="location">
📍 MALANG
</div>

<div class="badge">
FAST RESPONSE
</div>

</div>

<div class="line"></div>

<a href="https://wa.me/message/NHGVLBQLVR7WK1"
class="btn whatsapp"
target="_blank">
📱 CHAT WHATSAPP
</a>

<a href="https://tiktok.com/@racing.design.xtreme21"
class="btn tiktok"
target="_blank">
🎵 FOLLOW TIKTOK
</a>

<a href="https://wa.me/message/NHGVLBQLVR7WK1"
class="btn order"
target="_blank">
🔥 ORDER DESAIN SEKARANG
</a>

<div class="services">

<h2>LIST DESAIN</h2>

<div class="list">

<div class="item">🏁 Logo Racing</div>
<div class="item">🔊 Logo Sound</div>
<div class="item">👥 Logo Gank</div>
<div class="item">🔥 Logo Pemuda</div>
<div class="item">👕 Logo Jersey</div>
<div class="item">📢 Banner</div>
<div class="item">🎭 Pamflet Karnaval</div>
<div class="item">▶️ Thumbnail YouTube</div>
<div class="item">👕 Mockup Kaos</div>
<div class="item">⭐ Dan Lain-lain</div>

</div>

</div>

<div class="footer">
© 2025 Racing Design Xtreme
</div>

</div>

</div>

</body>
</html>
