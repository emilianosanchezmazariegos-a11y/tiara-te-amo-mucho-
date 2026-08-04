# tiara-te-amo-mucho-
Una sorpresa para Tiara ❤️
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para Tiara ❤️</title>

<style>
body{
    margin:0;
    background:linear-gradient(135deg,#ff7eb3,#ff4d6d);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    font-family:Arial,sans-serif;
    color:white;
    text-align:center;
}

.caja{
    background:rgba(255,255,255,0.15);
    padding:30px;
    border-radius:20px;
    backdrop-filter:blur(10px);
    width:85%;
}

button{
    background:white;
    color:#ff4d6d;
    border:none;
    padding:15px 30px;
    border-radius:30px;
    font-size:18px;
    cursor:pointer;
}

#mensaje{
    display:none;
    margin-top:20px;
    font-size:22px;
}
</style>
</head>

<body>

<div class="caja">
<h1>💖 Para Tiara 💖</h1>
<p>Tengo una sorpresa para ti...</p>

<button onclick="mostrar()">Ábrela ❤️</button>

<div id="mensaje">
Te amo muchísimo, Tiara. ❤️<br><br>
Gracias por existir.
</div>

</div>

<script>
function mostrar(){
document.getElementById("mensaje").style.display="block";
}
</script>

</body>
</html>