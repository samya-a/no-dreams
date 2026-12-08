<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Ma playlist</title>
  <style>
    body {
      margin: 0;
      padding: 40px 20px;
      background: #121212;
      color: white;
      font: 16px Arial, sans-serif;
    }

    .playlist {
      max-width: 600px;
      margin: auto;
      padding: 28px;
      border-radius: 12px;
      background: linear-gradient(135deg, #57769e, #6774a1 55%);
      zoom: 0.5;
    }

    .cover {
      width: 150px;
      height: 150px;
      flex-shrink: 0;
      background: #57769e;
      object-fit: cover;
    }

    .playlist-header {
      display: flex;
      align-items: center;
      gap: 24px;
    }

    .playlist-info p { margin: 0 0 8px; }
    .playlist-info h1 { margin: 0; }

    section { margin-top: 24px; }

    .song {
      display: flex;
      justify-content: space-between;
      padding: 10px 8px;
    }

    .song:hover { background: #6774a1; }
    .duration { color: #aaa; }
  </style>
</head>
<body>
  <main class="playlist">
    <div class="playlist-header">
      <img class="cover" src="https://i.pinimg.com/736x/3c/a1/4b/3ca14b4b92f2273b518bded31e4e79ad.jpg" alt="Pochette de la playlist">
      <div class="playlist-info">
        <p>Mini album</p>
        <h1>No dreams</h1>
        <p>Dawn・2026・5 songs</p>
      </div>
    </div>

    <section>

      <div class="song">1. Universe <span class="duration">3:20</span></div>
      <div class="song">2. Pineapple slice <span class="duration">3:15</span></div>
      <div class="song">3. Chocolate <span class="duration">2:47</span></div>
      <div class="song">4. In my room <span class="duration">3:14</span></div>
      <div class="song">5. Lucky one <span class="duration">4:08</span></div>
    </section>
  </main>
</body>
</html>
