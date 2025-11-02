# protecturheart
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>❤️ Spread the Health: Heart Edition</title>
  <style>
    body {
      font-family: "Poppins", sans-serif;
      background: linear-gradient(135deg, #ffe6e6, #ffcccc);
      text-align: center;
      padding: 20px;
    }
    .container {
      background: white;
      padding: 30px;
      border-radius: 25px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      max-width: 600px;
      margin: auto;
    }
    input, button {
      margin: 10px;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid #ccc;
      width: 80%;
    }
    button {
      background: #ff5c8d;
      color: white;
      cursor: pointer;
      border: none;
      transition: 0.3s;
    }
    button:hover {
      background: #ff3377;
    }
    .result {
      background: #fff0f5;
      border-radius: 20px;
      padding: 20px;
      margin-top: 20px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>❤️ Spread the Health: Heart Edition</h1>

    <form id="quizForm">
      <input type="text" id="name" placeholder="Your name" required><br>
      <input type="text" id="grade" placeholder="Your grade" required><br>
      <input type="number" id="age" placeholder="Your age" required><br><hr>

      <p>1️⃣ How often do you exercise (1–5)?</p>
      <input type="number" min="1" max="5" id="q1" required><br>

      <p>2️⃣ How often do you eat fruits & veggies (1–5)?</p>
      <input type="number" min="1" max="5" id="q2" required><br>

      <p>3️⃣ How hydrated are you usually (1–5)?</p>
      <input type="number" min="1" max="5" id="q3" required><br>

      <p>4️⃣ On a scale 1–5, how stressed are you? (5 = very stressed)</p>
      <input type="number" min="1" max="5" id="q4" required><br>

      <p>5️⃣ How balanced is your sugar/salt intake (1–5)?</p>
      <input type="number" min="1" max="5" id="q5" required><br>

      <p>6️⃣ How well do you sleep (1–5)?</p>
      <input type="number" min="1" max="5" id="q6" required><br>

      <p>7️⃣ Do you avoid smoking/vaping (1–5)?</p>
      <input type="number" min="1" max="5" id="q7" required><br>

      <button type="submit">Submit</button>
    </form>

    <div id="result" class="result" style="display:none;"></div>
    <button id="viewData" style="margin-top:20px;">📋 View Saved Results</button>
    <div id="savedData" style="display:none; text-align:left;"></div>
  </div>

  <script>
    const form = document.getElementById('quizForm');
    const resultDiv = document.getElementById('result');
    const savedDataDiv = document.getElementById('savedData');
    const viewDataBtn = document.getElementById('viewData');

    form.addEventListener('submit', (e) => {
      e.preventDefault();

      const name = document.getElementById('name').value;
      const grade = document.getElementById('grade').value;
      const age = document.getElementById('age').value;
      const q1 = +document.getElementById('q1').value;
      const q2 = +document.getElementById('q2').value;
      const q3 = +document.getElementById('q3').value;
      const q4 = +document.getElementById('q4').value;
      const q5 = +document.getElementById('q5').value;
      const q6 = +document.getElementById('q6').value;
      const q7 = +document.getElementById('q7').value;

      // reverse stress score (5 = bad)
      const stressScore = 6 - q4;

      const total = q1 + q2 + q3 + stressScore + q5 + q6 + q7;

      let feedback = "";
      if (total >= 25) {
        feedback = "❤️ Amazing! Your heart is thriving!";
      } else if (total >= 18) {
        feedback = "💓 Pretty good! Keep building those healthy habits.";
      } else {
        feedback = "⚠️ Your heart needs more love — try moving more and relaxing!";
      }

      resultDiv.innerHTML = `<h2>Hi ${name}!</h2><p>${feedback}</p><p>Your score: ${total}/35</p>`;
      resultDiv.style.display = "block";

      // save to localStorage
      const entry = { name, grade, age, total, feedback };
      let data = JSON.parse(localStorage.getItem("heartData")) || [];
      data.push(entry);
      localStorage.setItem("heartData", JSON.stringify(data));

      form.reset();
    });

    viewDataBtn.addEventListener('click', () => {
      const data = JSON.parse(localStorage.getItem("heartData")) || [];
      if (data.length === 0) {
        savedDataDiv.innerHTML = "<p>No data yet 😢</p>";
      } else {
        let html = "<h3>Saved Responses:</h3><table border='1' cellpadding='5'><tr><th>Name</th><th>Grade</th><th>Age</th><th>Score</th><th>Feedback</th></tr>";
        data.forEach(r => {
          html += `<tr><td>${r.name}</td><td>${r.grade}</td><td>${r.age}</td><td>${r.total}</td><td>${r.feedback}</td></tr>`;
        });
        html += "</table>";
        savedDataDiv.innerHTML = html;
      }
      savedDataDiv.style.display = "block";
    });
  </script>
</body>
</html>
