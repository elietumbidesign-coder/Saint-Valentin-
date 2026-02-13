# Saint-Valentin-
Cadeau 
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MY HAPPINESS ❤️</title>

<style>
body {
    margin: 0;
    padding: 0;
    background: #b3002d;
    overflow: hidden;
    font-family: 'Segoe UI', sans-serif;
    text-align: center;
    color: white;
}

/* ❤️ Grand cœur central */
.big-heart {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 300px;
    height: 300px;
    background: #ff1a4d;
    transform: translate(-50%, -50%) rotate(-45deg);
    animation: pulse 2s infinite;
    box-shadow: 0 0 80px rgba(255, 0, 80, 0.9);
}

.big-heart::before,
.big-heart::after {
    content: "";
    position: absolute;
    width: 300px;
    height: 300px;
    background: #ff1a4d;
    border-radius: 50%;
}

.big-heart::before {
    top: -150px;
    left: 0;
}

.big-heart::after {
    left: 150px;
    top: 0;
}

/* 💓 Animation battement */
@keyframes pulse {
    0% { transform: translate(-50%, -50%) rotate(-45deg) scale(1); }
    50% { transform: translate(-50%, -50%) rotate(-45deg) scale(1.1); }
    100% { transform: translate(-50%, -50%) rotate(-45deg) scale(1); }
}

/* ✨ Contenu */
.container {
    position: relative;
    z-index: 2;
    padding-top: 120px;
}

h1 {
    font-size: 55px;
    text-shadow: 0 0 20px rgba(255,255,255,0.8);
}

p {
    font-size: 20px;
    width: 80%;
    margin: auto;
    margin-bottom: 20px;
}

button {
    padding: 15px 35px;
    font-size: 18px;
    border: none;
    border-radius: 30px;
    background: white;
    color: #b3002d;
    cursor: pointer;
    margin-top: 20px;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.08);
}

#secret {
    display: none;
    margin-top: 20px;
    font-size: 22px;
    font-weight: bold;
}

/* 💥 Explosion */
.explosion {
    position: fixed;
    pointer-events: none;
    font-size: 20px;
    animation: explode 0.8s ease-out forwards;
}

@keyframes explode {
    to {
        transform: translate(var(--x), var(--y));
        opacity: 0;
    }
}
</style>
</head>

<body>

<div class="big-heart"></div>

<div class="container">
    <h1>MY HAPPINESS ❤️</h1>

    <p>
        Tu es la plus belle partie de ma vie.
        Mon cœur bat pour toi chaque seconde.
    </p>

    <button onclick="showLove()">Clique ici mon amour 💕</button>

    <div id="secret">
        Je t’aime infiniment.
        Tu es mon bonheur éternel ❤️ Ton sourire illumine mes jours,Ton cœur guide mes pas. Chaque instant avec toi est un poème que je veux lire éternellement. Tu es mon infini… MY HAPPINESS ❤️
    </div>
</div>

<script>
function showLove() {
    document.getElementById("secret").style.display = "block";
}

/* 💥 Explosion de cœurs au clic */
document.addEventListener("click", function(e) {
    for (let i = 0; i < 8; i++) {
        const explosion = document.createElement("div");
        explosion.classList.add("explosion");
        explosion.innerHTML = "❤️";

        const x = (Math.random() - 0.5) * 200 + "px";
        const y = (Math.random() - 0.5) * 200 + "px";

        explosion.style.left = e.clientX + "px";
        explosion.style.top = e.clientY + "px";
        explosion.style.setProperty('--x', x);
        explosion.style.setProperty('--y', y);

        document.body.appendChild(explosion);

        setTimeout(() => explosion.remove(), 800);
    }
});
</script>

</body>
</html>
