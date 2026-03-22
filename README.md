<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For You ❤️</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #0f0f0f, #1a0000);
    color: white;
    overflow: hidden;
    text-align: center;
}

.container {
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
}

h1 {
    font-size: 2.5rem;
    margin-bottom: 30px;
}

.buttons button {
    display: block;
    margin: 10px auto;
    padding: 12px 25px;
    border: none;
    border-radius: 10px;
    background: #ff0040;
    color: white;
    font-size: 18px;
    cursor: pointer;
    transition: 0.3s;
}

.buttons button:hover {
    background: #ff3366;
    transform: scale(1.1);
}

/* Second page */
#page2 {
    display: none;
    position: relative;
}

.message {
    font-size: 1.8rem;
    line-height: 1.5;
    max-width: 90%;
}

/* Hearts animation */
.heart {
    position: absolute;
    color: red;
    font-size: 20px;
    animation: float 4s linear infinite;
}

@keyframes float {
    0% {
        transform: translateY(0) scale(1);
        opacity: 1;
    }
    100% {
        transform: translateY(-800px) scale(1.5);
        opacity: 0;
    }
}
</style>
</head>

<body>

<!-- Page 1 -->
<div class="container" id="page1">
    <h1>Will you marry me?</h1>
    <div class="buttons">
        <button onclick="nextPage()">A. Yes</button>
        <button onclick="nextPage()">B. A</button>
        <button onclick="nextPage()">C. B</button>
        <button onclick="nextPage()">D. C</button>
    </div>
</div>

<!-- Page 2 -->
<div class="container" id="page2">
    <div class="message">
        💖 Баярлалаа хайраа 100 дахь өдрийн мэндийг хүргэе 💖 <br><br>
        Хайр нь зөвшөөрнө гэдэгт итгэлтэй байлаа. <br>
        Хайр нь чамдаа хязгааргүй их хайртай шүү ❤️
    </div>
</div>

<!-- Romantic music -->
<audio id="music" autoplay loop>
    <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mp3">
</audio>

<script>
function nextPage() {
    document.getElementById("page1").style.display = "none";
    document.getElementById("page2").style.display = "flex";
    startHearts();
    document.getElementById("music").play();
}

function startHearts() {
    setInterval(() => {
        let heart = document.createElement("div");
        heart.className = "heart";
        heart.innerHTML = "❤️";
        heart.style.left = Math.random() * window.innerWidth + "px";
        heart.style.fontSize = (Math.random() * 20 + 10) + "px";
        document.body.appendChild(heart);

        setTimeout(() => {
            heart.remove();
        }, 4000);
    }, 200);
}
</script>

</body>
</html>
