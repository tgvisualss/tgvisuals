#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>TGVisuals Portfolio</title>  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    
  <style>  
    body {  
      margin: 0;  
      font-family: -apple-system, BlinkMacSystemFont, sans-serif;  
      background: #ffffff;  
      color: #111;  
    }  
  
    header {  
      display: flex;  
      justify-content: space-between;  
      padding: 20px 40px;  
      border-bottom: 1px solid #eee;  
    }  
  
    header h1 {  
      font-size: 20px;  
    }  
  
    nav a {  
      margin-left: 20px;  
      text-decoration: none;  
      color: #555;  
      font-size: 14px;  
    }  
  
    .hero {  
      padding: 80px 40px;  
      max-width: 900px;  
    }  
  
    .hero h2 {  
      font-size: 42px;  
      margin-bottom: 10px;  
    }  
  
    .hero p {  
      color: #666;  
      font-size: 18px;  
    }  
  
    .portfolio {  
      padding: 40px;  
    }  
  
    .portfolio h3 {  
      margin-bottom: 20px;  
    }  
  
    .grid {  
      display: grid;  
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));  
      gap: 20px;  
    }  
  
    .grid img {  
      width: 100%;  
      border-radius: 8px;  
    }  
  
    .about {  
      padding: 60px 40px;  
      background: #f7f7f7;  
      max-width: 900px;  
    }  
  
    .contact {  
      padding: 60px 40px;  
    }  
  
    .btn {  
      display: inline-block;  
      margin-top: 15px;  
      padding: 10px 20px;  
      border: 1px solid black;  
      text-decoration: none;  
      color: black;  
      border-radius: 5px;  
      font-size: 14px;  
    }  
  
    footer {  
      text-align: center;  
      padding: 30px;  
      font-size: 13px;  
      color: #888;  
    }  
  </style>  
</head>  
  
<body>  
  
<header>  
  <h1>TGVisuals</h1>  
  <nav>  
    <a href="#work">Work</a>  
    <a href="#about">About</a>  
    <a href="#contact">Contact</a>  
  </nav>  
</header>  
  
<section class="hero">  
  <h2>Sports Videographer & Photographer</h2>  
  <p>I create high-quality visuals for athletes, teams, and organizations.</p>  
  <a class="btn" href="https://instagram.com/tgvisualss_" target="_blank">View Instagram</a>  
</section>  
  
<section class="portfolio" id="work">  
  <h3>Selected Work</h3>  
  <div class="grid">  
    <img src="https://via.placeholder.com/600x400">  
    <img src="https://via.placeholder.com/600x400">  
    <img src="https://via.placeholder.com/600x400">  
  </div>  
</section>  
  
<section class="about" id="about">  
  <h3>About Me</h3>  
  <p>  
    I'm Tyson, a sports videographer and photographer based in BC.   
    I’ve worked with teams like the Langley Trappers and continue to create   
    content for athletes at a high level.  
  </p>  
</section>  
  
<section class="contact" id="contact">  
  <h3>Contact</h3>  
  <p>Interested in working together?</p>  
  <a class="btn" href="mailto:tysonbaseball23@gmail.com">Email Me</a>  
</section>  
  
<footer>  
  © 2026 TGVisuals  
</footer>  
  
</body>  
</html>  
