# Hello
 <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>I'm Sorry Lizabel</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(to bottom, #ffe6f0, #fff);
      text-align: center;
      padding: 50px;
    }

    .card {
      background: white;
      padding: 40px;
      max-width: 500px;
      margin: auto;
      border-radius: 20px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.2);
    }

    h1 {
      color: #ff4d88;
      font-size: 2.5em;
    }

    p {
      font-size: 1.2em;
      color: #444;
    }

    button {
      margin-top: 20px;
      padding: 12px 25px;
      font-size: 1em;
      border: none;
      border-radius: 10px;
      background: #ff4d88;
      color: white;
      cursor: pointer;
    }

    button:hover {
      background: #e63e75;
    }

    #message {
      margin-top: 20px;
      font-size: 1.3em;
      color: #ff4d88;
      display: none;
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>I'm Sorry, Lizabel 💗</h1>
    <p>
      I just want to say I'm really sorry.<br>
      You mean a lot to me, and I hope we can still be friends.
    </p>

    <button onclick="showMessage()">Can we still be friends?</button>

    <p id="message">Thank you for reading this 🥺💞</p>
  </div>

  <script>
    function showMessage() {
      document.getElementById("message").style.display = "block";
    }
  </script>

</body>
</html>
