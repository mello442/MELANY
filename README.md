# MELANY
PARA QUE ME DESBLOQUEEN Y ME PERDONEN 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para Melanii ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    height:100vh;
    overflow:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#5b2c83,#8e44ad,#6d4c41);
    font-family:Arial, sans-serif;
    text-align:center;
    color:white;
}

.mensaje{
    position:relative;
    z-index:10;
    max-width:800px;
    padding:30px;
    background:rgba(255,255,255,0.12);
    backdrop-filter:blur(10px);
    border-radius:25px;
    box-shadow:0 0 30px rgba(255,255,255,0.2);
}

h1{
    font-size:3rem;
    margin-bottom:20px;
}

p{
    font-size:1.5rem;
    line-height:1.7;
}

.corazon-central{
    font-size:5rem;
    animation:latido 1s infinite;
    margin-bottom:15px;
}

@keyframes latido{
    0%{transform:scale(1);}
    50%{transform:scale(1.2);}
    100%{transform:scale(1);}
}

.corazon{
    position:absolute;
    bottom:-50px;
    animation:flotar linear infinite;
    opacity:0.85;
}

@keyframes flotar{
    0%{
        transform:translateY(0) rotate(0deg);
        opacity:0;
    }
    10%{
        opacity:1;
    }
    100%{
        transform:translateY(-120vh) rotate(360deg);
        opacity:0;
    }
}
</style>
</head>
<body>

<div class="mensaje">
    <div class="corazon-central">💜</div>

    <h1>Melanii, perdóname por favor 💜</h1>

    <p>
        Desbloquéame de WhatsApp.<br><br>

        Te quiero muchísimo, te amo mi morocha hermosa 🤍🤎💜<br><br>

        Espero que puedas leer este mensaje y recordar lo importante que eres para mí. ❤️
    </p>
</div>

<script>
const colores = ["💜","🤎","🤍"];

function crearCorazon(){
    const corazon = document.createElement("div");
    corazon.classList.add("corazon");

    corazon.innerHTML =
        colores[Math.floor(Math.random()*colores.length)];

    corazon.style.left = Math.random()*100 + "vw";
    corazon.style.fontSize =
        (20 + Math.random()*40) + "px";

    corazon.style.animationDuration =
        (5 + Math.random()*8) + "s";

    document.body.appendChild(corazon);

    setTimeout(()=>{
        corazon.remove();
    },13000);
}

setInterval(crearCorazon, 250);
</script>

</body>
</html>
