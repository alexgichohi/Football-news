<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Alex Gichohi News - Football Updates</title>
  <meta name="description" content="Latest football updates, transfer news, and match highlights.">
  <style>
    /* --- Basic Styling --- */
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background-color: #000; /* black background */
      color: #fff; /* white text */
    }

    header {
      background-color: #FFD700; /* yellow header */
      color: #000;
      padding: 15px 20px;
      text-align: center;
    }

    header h1 {
      margin: 0;
    }

    nav {
      background-color: #222;
      display: flex;
      justify-content: center;
      gap: 20px;
      padding: 10px 0;
    }

    nav a {
      color: #FFD700;
      text-decoration: none;
      font-weight: bold;
    }

    nav a:hover {
      text-decoration: underline;
    }

    .container {
      padding: 20px;
      max-width: 1000px;
      margin: auto;
    }

    .section {
      margin-bottom: 40px;
    }

    h2 {
      color: #FFD700;
      margin-bottom: 15px;
    }

    .article {
      background-color: #111;
      padding: 15px;
      margin-bottom: 15px;
      border-radius: 8px;
    }

    footer {
      background-color: #222;
      text-align: center;
      padding: 15px;
      margin-top: 40px;
      color: #FFD700;
    }

    /* Welcome popup */
    #welcome-popup {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background-color: #111;
      color: #FFD700;
      padding: 20px;
      border-radius: 10px;
      display: none;
      z-index: 1000;
      text-align: center;
    }

    #welcome-popup button {
      margin-top: 10px;
      padding: 8px 12px;
      background-color: #FFD700;
      border: none;
      color: #000;
      font-weight: bold;
      cursor: pointer;
      border-radius: 5px;
    }
  </style>
</head>
<body>

  <!-- Welcome Popup -->
  <div id="welcome-popup">
    <h3>Welcome to Alex Gichohi News!</h3>
    <p>Your daily dose of football updates, transfers, and highlights.</p>
    <button onclick="closePopup()">Close</button>
  </div>

  <header>
    <h1>Alex Gichohi News</h1>
    <p>Fast. Accurate. Exciting Football News.</p>
  </header>

  <!-- Navigation Menu -->
  <nav>
    <a href="#latest">Latest News</a>
    <a href="#transfers">Transfers</a>
    <a href="#matches">Match Reports</a>
    <a href="#opinions">Opinions</a>
    <a href="#fun">Fun & Trivia</a>
  </nav>

  <div class="container">

    <!-- Latest News -->
    <div id="latest" class="section">
      <h2>Latest Football Updates</h2>
      <div class="article">
        <h3>Premier League Match Highlights</h3>
        <p>Manchester United beats Chelsea 2-1 in an exciting clash. Key moments included...</p>
      </div>
      <div class="article">
        <h3>Barcelona Midfield Dominates Real Madrid</h3>
        <p>A tactical masterclass by Barcelona saw them control the game completely...</p>
      </div>
    </div>

    <!-- Transfers -->
    <div id="transfers" class="section">
      <h2>Transfer News & Rumors</h2>
      <div class="article">
        <h3>Chelsea Interested in Kylian Mbappé</h3>
        <p>Reports suggest Chelsea are considering a bold move for Mbappé this summer transfer window...</p>
      </div>
      <div class="article">
        <h3>PSG Confirms Player Transfer to Real Madrid</h3>
        <p>PSG has officially confirmed the transfer of star player to Real Madrid. Here's what it means...</p>
      </div>
    </div>

    <!-- Match Reports -->
    <div id="matches" class="section">
      <h2>Match Reports & Analysis</h2>
      <div class="article">
        <h3>Lionel Messi Shines Again</h3>
        <p>Messi scored a brilliant goal in PSG’s latest match, taking the fans by storm...</p>
      </div>
    </div>

    <!-- Opinions -->
    <div id="opinions" class="section">
      <h2>Opinions & Editorials</h2>
      <div class="article">
        <h3>Why Mohamed Salah Deserves the Ballon d'Or</h3>
        <p>Salah's consistent performances make him a top contender for the award...</p>
      </div>
    </div>

    <!-- Fun & Trivia -->
    <div id="fun" class="section">
      <h2>Fun & Trivia</h2>
      <div class="article">
        <h3>Football Trivia Quiz</h3>
        <p>Test your football knowledge with our fun weekly quiz!</p>
      </div>
    </div>

  </div>

  <footer>
    <p>&copy; 2026 Alex Gichohi News | Contact: <a href="mailto:alex@alexgichohinews.com" style="color:#FFD700;">alex@alexgichohinews.com</a></p>
  </footer>

  <script>
    // Show welcome popup once
    window.onload = function() {
      document.getElementById('welcome-popup').style.display = 'block';
    };

    function closePopup() {
      document.getElementById('welcome-popup').style.display = 'none';
    }
  </script>
</body>
</html>
