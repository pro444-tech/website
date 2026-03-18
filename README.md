<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Spin & Win Event</title>

<style>
body {
  margin: 0;
  font-family: Arial;
  text-align: center;
  color: white;
  background: linear-gradient(135deg, #000000, #1a1a1a);
}

h1 {
  margin-top: 20px;
  color: gold;
}

.container {
  margin-top: 20px;
}

/* Wheel */
.wheel-container {
  position: relative;
  width: 260px;
  height: 260px;
  margin: auto;
}

.wheel {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  border: 8px solid gold;
  background: conic-gradient(
    #ff0000 0deg 60deg,
    #00ff00 60deg 120deg,
    #0000ff 120deg 180deg,
    #ffff00 180deg 240deg,
    #ff00ff 240deg 300deg,
    #00ffff 300deg 360deg
  );
  transition: transform 4s ease-out;
}

/* Pointer */
.pointer {
  position: absolute;
  top: -10px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 30px;
}

/* Buttons */
button {
  margin-top: 20px;
  padding: 12px 25px;
  font-size: 18px;
  border: none;
  background: gold;
  color: black;
  border-radius: 5px;
  cursor: pointer;
}

input {
  padding: 10px;
  margin-top: 10px;
  border-radius: 5px;
  border: none;
}

#result {
  margin-top: 20px;
  font-size: 22px;
  color: gold;
}
</style>

</head>

<body>

<h1>🔥 Spin & Win Event 🔥</h1>

<div class="container">

  <div class="wheel-container">
    <div class="pointer">🔻</div>
    <div class="wheel" id="wheel"></div>
  </div>

  <button onclick="spin()">SPIN NOW</button>

  <div id="result"></div>

  <div>
    <h3>Login</h3>
    <input type="text" id="username" placeholder="Enter your name">
    <br>
    <button onclick="login()">Login</button>
  </div>

</div>

<audio id="spinSound" src="https://www.soundjay.com/button/beep-07.wav"></audio>

<script>
let user = "";
let spinning = false;

function login() {
  let name = document.getElementById("username").value;
  if(name === "") {
    alert("Enter your name!");
    return;
  }
  user = name;
  alert("Welcome " + user);
}

function spin() {
  if(user === "") {
    alert("Please login first!");
    return;
  }

  if(spinning) return;
  spinning = true;

  let wheel = document.getElementById("wheel");
  let result = document.getElementById("result");

  let rewards = [
    "10 Coins",
    "50 Coins",
    "100 Coins",
    "200 Coins",
    "Better luck next time",
    "500 Coins"
  ];

  let index = Math.floor(Math.random() * rewards.length);

  let angle = index * 60;
  let rotation = 3600 + angle;

  wheel.style.transform = "rotate(" + rotation + "deg)";

  document.getElementById("spinSound").play();

  setTimeout(() => {
    result.innerHTML = "🎉 " + user + ", You won: " + rewards[index];
    spinning = false;
  }, 4000);
}
</script>

</body>
</html>
