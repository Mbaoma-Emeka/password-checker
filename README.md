<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Password Strength Checker</title>

  <style>
    
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f4f4f4;
      color: #333;
    }

    header, footer {
      background-color: #333;
      color: #fff;
      text-align: center;
      padding: 1em;
    }

    main {
      padding: 1.5em;
    }

    button {
      padding: 10px 20px;
      background-color: teal;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    button:hover {
      background-color: darkcyan;
    }

    
    .checker-container {
      background: white;
      padding: 20px;
      border-radius: 10px;
      max-width: 400px;
      margin: 20px auto;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }

    #passwordInput {
      width: 100%;
      padding: 10px;
      font-size: 16px;
      border-radius: 5px;
      border: 1px solid #ccc;
      margin-top: 10px;
    }

    #scoreText {
      font-weight: bold;
      margin-top: 15px;
      font-size: 18px;
    }

    #suggestions li {
      margin: 5px 0;
    }
  </style>
</head>

<body>

  <header>
    <h1>Check your password strength</h1>
  </header>

  <main>

    <button onclick="sayHello()">Click Me</button>

    <div class="checker-container">
      <h2>Password Strength Checker</h2>

      <input 
        type="password" 
        id="passwordInput" 
        placeholder="Enter a password..."
        oninput="checkPassword()"
      >

      <p id="scoreText"></p>
      <ul id="suggestions"></ul>
    </div>

  </main>

  <footer>
    <p>© 2025 My Static Site</p>
  </footer>

  <script>
    function sayHello() {
      alert("Hello Check your password strength!");
    }

    
    function checkPassword() {
      let password = document.getElementById("passwordInput").value;
      let score = 0;
      let issues = [];

      
      if (password.length >= 8) score += 20;
      else issues.push("Use at least 8 characters.");

      
      if (/[a-z]/.test(password)) score += 20;
      else issues.push("Add lowercase letters.");

      
      if (/[A-Z]/.test(password)) score += 20;
      else issues.push("Add uppercase letters.");

      
      if (/[0-9]/.test(password)) score += 20;
      else issues.push("Add numbers (0-9).");

      
      if (/[^A-Za-z0-9]/.test(password)) score += 20;
      else issues.push("Add at least one special symbol (!, @, #, $, etc).");

      
      let common = ["password", "123456", "admin", "welcome", "qwerty"];
      if (common.includes(password.toLowerCase())) {
        score = 0;
        issues = ["Password is too common. Choose something unique."];
      }

      
      document.getElementById("scoreText").innerHTML =
        "Strength Score: " + score + "/100";

      
      let list = document.getElementById("suggestions");
      list.innerHTML = "";
      issues.forEach(issue => {
        let li = document.createElement("li");
        li.textContent = issue;
        list.appendChild(li);
      });
    }
  </script>

</body>
</html>
