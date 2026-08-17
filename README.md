

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Important Notice 😂</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #111;
      color: white;
      font-family: Arial, sans-serif;
      text-align: center;
    }

    #box {
      padding: 30px;
      max-width: 500px;
    }

    h1 {
      font-size: 32px;
    }

    button {
      padding: 15px 25px;
      border: 0;
      border-radius: 10px;
      background: #00c853;
      color: white;
      font-size: 18px;
      cursor: pointer;
    }

    #joke {
      display: none;
      font-size: 35px;
    }
  </style>
</head>

<body>
  <div id="box">
    <h1>⚠️ VERY IMPORTANT ⚠️</h1>
    <p>Your phone has been selected for a mandatory...</p>
    <button onclick="prank()">CLICK TO CONTINUE</button>

    <div id="joke">
      😂 YOU'VE BEEN PRANKED! 😂
      <p>Don't worry — your phone is completely fine.</p>
    </div>
  </div>

  <script>
    function prank() {
      document.querySelector("h1").style.display = "none";
      document.querySelector("p").style.display = "none";
      document.querySelector("button").style.display = "none";
      document.getElementById("joke").style.display = "block";
    }
  </script>
</body>
</html>You can upload this as index.html to GitHub Pages and send the resulting URL to your friend.
