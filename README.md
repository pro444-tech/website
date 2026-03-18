<!DOCTYPE html>
<html>
<head>
  <title>Spin Event</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      font-family: Arial;
      text-align: center;
      color: white;
      background: url('https://images.unsplash.com/photo-1605902711622-cfb43c44367f') no-repeat center/cover;
    }

    h1 {
      margin-top: 20px;
      text-shadow: 0 0 10px gold;
    }

    .container {
      margin-top: 30px;
    }

    .wheel {
      width: 250px;
      height: 250px;
      border-radius: 50%;
      margin: auto;
      border: 8px solid gold;
      background: conic-gradient(
        #ff0000 0deg 90deg,
        #00ff00 90deg 180deg,
        #0000ff 180deg 270deg,
        #ffff00 270deg 360deg
      );
      transition: transform 4s ease-out;
    }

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

    #result {
      margin-top: 20px;
      font-size: 22px;
      color: gold;
    }

    .login-box {
      margin-top: 20px;
    }

    input {
      padding: 10px;
      margin: 5px;
      border: none;
      border-radius: 5px;
    }
  </style>
</head>

<body>

<h1>🔥 Spin & Win Event 🔥</h1>

<div class="container">
  <div class="wheel" id="wheel"></div>
  <button onclick="spin()">SPIN NOW</button>

  <div id="result"></div>

  <div class="login-box">
    <h3>Login (Demo)</h3>
    <input type="text" placeholder="Enter Name" id="name">
    <button onclick="login()">Login</button>
  </div>
</div>

<script>
let user = "";

function login() {
  user = document.getElementById("name").value;
  if(user === "") {
    alert("Enter name first!");
  } else {
    alert("Welcome " + user);
  }
}

function spin() {
  if(user === "") {
    alert("Login first!");
    return;
  }

  let wheel = document.getElementById("wheel");
  let result = document.getElementById("result");

  let rewards = ["10 Coins", "50 Coins", "100 Coins", "200 Coins"];
  let index = Math.floor(Math.random() * rewards.length);

  let rotation = 3600 + (index * 90);
  wheel.style.transform = "rotate(" + rotation + "deg)";

  setTimeout(() => {
    result.innerHTML = "🎉 " + user + ", You won " + rewards[index];
  }, 4000);
}
</script>

</body>
</html>
