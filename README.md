
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Portfolio</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, sans-serif;
      background: #0b1120;
      color: white;
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px 8%;
      background: #111827;
      position: sticky;
      top: 0;
      z-index: 10;
    }

    .logo {
      color: #38bdf8;
      font-size: 25px;
      font-weight: bold;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 25px;
    }

    nav a:hover {
      color: #38bdf8;
    }

    section {
      padding: 90px 10%;
    }

    .hero {
      min-height: 85vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    .hero h1 {
      font-size: 55px;
      margin: 15px 0;
    }

    .hero span {
      color: #38bdf8;
    }

    .hero p {
      color: #cbd5e1;
      font-size: 18px;
      max-width: 550px;
      line-height: 1.7;
    }

    .btn {
      display: inline-block;
      margin-top: 25px;
      padding: 13px 25px;
      background: #38bdf8;
      color: #0b1120;
      text-decoration: none;
      border-radius: 6px;
      font-weight: bold;
      width: fit-content;
    }

    h2 {
      font-size: 35px;
      margin-bottom: 25px;
      color: #38bdf8;
    }

    .about p {
      line-height: 1.8;
      color: #cbd5e1;
    }

    .skills, .projects {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 20px;
    }

    .card {
      background: #1e293b;
      padding: 25px;
      border-radius: 10px;
      transition: 0.3s;
    }

    .card:hover {
      transform: translateY(-7px);
      background: #26364d;
    }

    .card h3 {
      color: #38bdf8;
      margin-bottom: 12px;
    }

    .card p {
      color: #cbd5e1;
      line-height: 1.6;
    }

    .contact p {
      margin: 15px 0;
      color: #cbd5e1;
    }

    footer {
      text-align: center;
      padding: 25px;
      background: #111827;
      color: #94a3b8;
    }

    @media(max-width: 600px) {
      header {
        flex-direction: column;
        gap: 15px;
      }

      nav a {
        margin: 0 7px;
        font-size: 14px;
      }

      .hero h1 {
        font-size: 38px;
      }

      section {
        padding: 65px 7%;
      }
    }
  </style>
</head>

<body>

  <header>
    <div class="logo">MyPortfolio.</div>
    <nav>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero" id="home">
    <p>Hello, I'm</p>
    <h1>Your <span>Name</span></h1>
    <h2>I'm a Web Developer</h2>
    <p>
      I create modern, beautiful and responsive websites.
      Welcome to my personal portfolio!
    </p>
    <a href="#contact" class="btn">Contact Me</a>
  </section>

  <section class="about" id="about">
    <h2>About Me</h2>
    <p>
      Hi! I'm Your Name, a passionate web developer.
      I love learning new technologies and creating
      amazing digital experiences. My goal is to build
      websites that are beautiful, useful and user-friendly.
    </p>
  </section>

  <section id="skills">
    <h2>My Skills</h2>
    <div class="skills">
      <div class="card"><h3>HTML</h3><p>Website structure</p></div>
      <div class="card"><h3>CSS</h3><p>Design and styling</p></div>
      <div class="card"><h3>JavaScript</h3><p>Website functionality</p></div>
      <div class="card"><h3>React</h3><p>Frontend development</p></div>
    </div>
  </section>

  <section id="projects">
    <h2>My Projects</h2>
    <div class="projects">
      <div class="card">
        <h3>Project 01</h3>
        <p>My first responsive website.</p>
      </div>
      <div class="card">
        <h3>Project 02</h3>
        <p>A modern landing page design.</p>
      </div>
      <div class="card">
        <h3>Project 03</h3>
        <p>A JavaScript-based web application.</p>
      </div>
    </div>
  </section>

  <section class="contact" id="contact">
    <h2>Contact Me</h2>
    <p>Email: yourname@email.com</p>
    <p>Phone: +91 XXXXX XXXXX</p>
    <a href="mailto:yourname@email.com" class="btn">
      Send Email
    </a>
  </section>

  <footer>
    <p>© 2026 Your Name. All Rights Reserved.</p>
  </footer>

</body>
</html>
