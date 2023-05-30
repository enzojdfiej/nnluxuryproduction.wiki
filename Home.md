<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Titre de votre site</title>
  <style>
    /* Styles CSS */
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
    }
    header {
      background-color: #333;
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    main {
      padding: 20px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Titre de votre site</h1>
  </header>
  <main>
    <h2>Contenu principal</h2>
    <p>Bienvenue sur mon site Internet !</p>
  </main>
  <footer>
    <p>Pied de page - Tous droits réservés</p>
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Production Audiovisuelle</title>
  <style>
    /* Styles CSS */
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
    }
    header {
      background-color: #333;
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    main {
      padding: 20px;
    }
    .video-container {
      position: relative;
      padding-bottom: 56.25%;
      padding-top: 30px;
      height: 0;
      overflow: hidden;
    }
    .video-container iframe,
    .video-container object,
    .video-container embed {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
    }
  </style>
</head>
<body>
  <header>
    <h1>Production Audiovisuelle</h1>
  </header>
  <main>
    <h2>Services</h2>
    <ul>
      <li>Production de vidéos promotionnelles</li>
      <li>Réalisation de spots publicitaires</li>
      <li>Tournage et montage de films d'entreprise</li>
      <li>Création de contenus pour les réseaux sociaux</li>
    </ul>

    <h2>Réalisations</h2>
    <div class="video-container">
      <iframe width="560" height="315" src="https://www.youtube.com/embed/VIDEO_ID" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
    </div>

    <h2>Contactez-nous</h2>
    <form action="#" method="post">
      <label for="name">Nom :</label>
      <input type="text" id="name" name="name" required>
      <label for="email">Email :</label>
      <input type="email" id="email" name="email" required>
      <label for="message">Message :</label>
      <textarea id="message" name="message" required></textarea>
      <input type="submit" value="Envoyer">
    </form>
  </main>
  <footer>
    <p>Pied de page - Tous droits réservés</p>
  </footer>
</body>
</html>

