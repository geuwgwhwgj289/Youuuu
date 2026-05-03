<!DOCTYPE html>
<html>
<head>
  <title>For You 💕</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      font-family: Arial;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      color: white;
    }

    .box {
      background: rgba(255,255,255,0.2);
      padding: 25px;
      border-radius: 20px;
    }

    button {
      margin-top: 15px;
      padding: 10px 20px;
      border: none;
      border-radius: 20px;
      background: #ff4d6d;
      color: white;
      cursor: pointer;
    }
  </style>
</head>

<body>

<div class="box">
  <h2>Hey you 💕</h2>
  <p>You make everything better just by being you ✨</p>
  <button onclick="show()">Click me 💌</button>
  <p id="msg" style="display:none;">You're really special to me 💖</p>
</div>

<script>
function show() {
  document.getElementById("msg").style.display = "block";
}
</script>

</body>
</html>
