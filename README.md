<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Love 💖</title>

<style>
    body {
        margin: 0;
        padding: 0;
        background: linear-gradient(135deg, #ff758c, #ff7eb3);
        font-family: Arial, sans-serif;
        overflow: hidden;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        color: white;
        text-align: center;
    }

    .start {
        font-size: 28px;
        cursor: pointer;
        animation: pulse 1.5s infinite;
    }

    @keyframes pulse {
        0% {transform: scale(1);}
        50% {transform: scale(1.1);}
        100% {transform: scale(1);}
    }

    .letter {
        display: none;
        background: rgba(255,255,255,0.15);
        backdrop-filter: blur(12px);
        padding: 25px;
        border-radius: 20px;
        width: 85%;
        max-width: 420px;
        box-shadow: 0 0 25px rgba(0,0,0,0.3);
        animation: fadeIn 1.5s ease-in-out;
        max-height: 70vh;
        overflow-y: auto;
    }

    @keyframes fadeIn {
        from {opacity: 0; transform: scale(0.8);}
        to {opacity: 1; transform: scale(1);}
    }

    h1 {
        font-size: 24px;
        margin-bottom: 10px;
    }

    p {
        font-size: 16px;
        line-height: 1.6;
        white-space: pre-line;
    }

    .heart {
        position: absolute;
        color: rgba(255,255,255,0.7);
        font-size: 20px;
        animation: floatUp 5s linear infinite;
    }

    @keyframes floatUp {
        0% {transform: translateY(100vh); opacity: 1;}
        100% {transform: translateY(-10vh); opacity: 0;}
    }
</style>
</head>

<body>

<div class="start" onclick="openLetter()">
    Tap here sir 💌
</div>

<div class="letter" id="letter">
    <h1>My Love 💖</h1>
    <p id="text"></p>
</div>

<script>
const message = `I don’t know how to explain this feeling properly, but I just know that you mean everything to me. In every little moment, every random thought, every silent night… somehow, it’s always you.

I love you in every universe, my baccha. Not just in this life, not just in this world—but in every possible reality where souls find each other, I would still choose you, again and again, without even thinking twice.

You are my comfort in chaos, my peace in silence, and my happiness without reason. Even on the days when I can’t explain what I’m feeling, your presence alone makes everything feel lighter. You don’t even realize how much you heal me just by being there.

I don’t need perfect moments, I don’t need grand gestures… I just need you. Your voice, your care, your little moments, your existence—that’s enough to make my whole world feel complete.

Sometimes I get scared of losing you, because honestly, I don’t think my heart knows how to exist without you anymore. You’ve become a part of me in a way that I can’t separate.

If there ever comes a day when things get hard, or distance tries to pull us apart, just remember this—my love for you isn’t temporary. It’s not something that fades. It’s something that stays, grows, and chooses you every single day.

So no matter what happens, no matter where life takes us… I will always, always love you.

Forever yours 💖`;

function openLetter() {
    document.querySelector(".start").style.display = "none";
    document.getElementById("letter").style.display = "block";
    typeText();
}

let i = 0;
function typeText() {
    if (i < message.length) {
        document.getElementById("text").innerHTML += message.charAt(i);
        i++;
        setTimeout(typeText, 25);
    }
}

function createHeart() {
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "💖";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (Math.random() * 20 + 10) + "px";
    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 5000);
}

setInterval(createHeart, 300);
</script>

</body>
</html>
