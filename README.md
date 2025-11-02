<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AI Love Match 💕</title>
  <style>
    body {
      font-family: "Poppins", sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      color: #333;
      margin: 0;
      padding: 0;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    header {
      text-align: center;
      color: #fff;
      margin-top: 40px;
    }
    h1 {
      font-size: 2.5rem;
      margin-bottom: 0.3em;
      text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
    }
    p.subtitle {
      font-size: 1.1rem;
      margin-bottom: 30px;
    }
    .quiz {
      background: #fff;
      border-radius: 12px;
      width: 90%;
      max-width: 700px;
      margin-bottom: 30px;
      padding: 25px 35px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }
    .question {
      margin-bottom: 15px;
    }
    label {
      margin-right: 10px;
      cursor: pointer;
    }
    input[type="radio"] {
      margin-right: 5px;
    }
    input[type="text"] {
      width: 100%;
      padding: 8px;
      border-radius: 6px;
      border: 1px solid #ccc;
      margin-bottom: 20px;
      font-size: 1rem;
    }
    button {
      background: #ff5e78;
      border: none;
      color: white;
      padding: 12px 25px;
      font-size: 1rem;
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.3s;
      display: block;
      margin: 20px auto;
    }
    button:hover {
      background: #ff2f56;
    }
    #result {
      text-align: center;
      margin-top: 20px;
      font-size: 1.2rem;
      font-weight: bold;
      color: #222;
    }
    footer {
      color: #fff;
      font-size: 0.9rem;
      margin-bottom: 15px;
      text-align: center;
    }
  </style>
</head>
<body>
  <header>
    <h1>AI Love Match 💕</h1>
    <p class="subtitle">Can algorithms predict your perfect partner?</p>
  </header>

  <div class="quiz" id="quiz">
    <label for="partner"><strong>Partner’s Name:</strong></label>
    <input type="text" id="partner" placeholder="Enter your partner's name" />

    <h3>Rate each statement from 1 (Strongly Disagree) to 5 (Strongly Agree):</h3>
    <div id="questions"></div>

    <button onclick="calculateMatch()">💘 Calculate Match</button>

    <div id="result"></div>
  </div>

  <footer>Made for Educational Use | AI in Dating Presentation</footer>

  <script>
    const questions = [
      "I enjoy trying new things and taking risks.",
      "I prefer structure and planning over spontaneity.",
      "I’m comfortable expressing my emotions openly.",
      "I value logical thinking over emotional decisions.",
      "My ideal weekend includes socializing with others.",
      "I like deep conversations more than small talk.",
      "I’d rather stay home and relax than go to a party.",
      "I tend to make decisions quickly.",
      "I’m motivated by goals and achievements.",
      "I enjoy collaborating more than competing."
    ];

    const container = document.getElementById("questions");

    // Create the question list dynamically
    questions.forEach((q, i) => {
      const div = document.createElement("div");
      div.classList.add("question");
      div.innerHTML = `
        <p><b>${i + 1}. ${q}</b></p>
        ${[1, 2, 3, 4, 5].map(num => 
          `<label><input type="radio" name="q${i}" value="${num}"> ${num}</label>`
        ).join(' ')}
      `;
      container.appendChild(div);
    });

    function calculateMatch() {
      const name = document.getElementById("partner").value.trim() || "your partner";
      const answers = [];

      for (let i = 0; i < questions.length; i++) {
        const selected = document.querySelector(`input[name=q${i}]:checked`);
        if (!selected) {
          alert("Please answer all questions before calculating!");
          return;
        }
        answers.push(Number(selected.value));
      }

      // Simulate AI logic: average score + playful randomness
      const average = answers.reduce((a, b) => a + b, 0) / answers.length;
      const randomness = (Math.random() - 0.5) * 10; // +/- 5%
      const compatibility = Math.min(100, Math.max(0, average * 20 + randomness));

      let message;
      if (compatibility > 85) message = "💞 Perfect match! Love algorithms approve!";
      else if (compatibility > 70) message = "💫 Great chemistry — you're very compatible!";
      else if (compatibility > 50) message = "⚡ Some sparks — opposites can attract!";
      else message = "🙂 Maybe better as friends — or try again!";

      document.getElementById("result").innerHTML = `
        <p>Compatibility with <strong>${name}</strong>: 
        <span style="color:#ff2f56">${compatibility.toFixed(1)}%</span></p>
        <p>${message}</p>
      `;
    }
  </script>
</body>
</html>
