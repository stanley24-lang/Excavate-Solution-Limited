#<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Faith Bloom Foundation</title>
    <meta name="description" content="Faith Bloom Foundation helps young children, especially girls, learn about their community and stay in school for a brighter future." />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <header class="hero">
      <nav class="nav container">
        <a href="index.html" class="brand">Faith Bloom Foundation</a>
        <div class="nav-links">
          <a href="index.html">Home</a>
          <a href="about.html">About</a>
          <a href="programs.html">Programs</a>
          <a href="impact.html">Impact</a>
          <a href="contact.html">Contact</a>
        </div>
      </nav>

      <section id="home" class="hero-content container">
        <div>
          <p class="eyebrow">Empowering girls • Strengthening communities</p>
          <h1>Helping children grow, learn, and stay in school.</h1>
          <p class="hero-text">
            Faith Bloom Foundation creates safe, inspiring spaces where young children, especially girls,
            learn life skills, discover their purpose, and build a future rooted in dignity and opportunity.
          </p>
          <div class="hero-actions">
            <a href="contact.html" class="btn btn-primary">Support the mission</a>
            <a href="programs.html" class="btn btn-secondary">See our programs</a>
          </div>
        </div>
        <div class="hero-card">
          <h3>Why this matters</h3>
          <ul>
            <li>Mentorship for school retention</li>
            <li>Community education and leadership</li>
            <li>Practical support for families</li>
          </ul>
        </div>
      </section>
    </header>

    <main>
      <section class="section container">
        <div class="story-card">
          <div>
            <p class="eyebrow">Community focus</p>
            <h2>Rural school children are at the heart of our mission.</h2>
            <p>We help children in underserved villages access educational support, mentorship, and safe learning spaces that nurture confidence, dignity, and opportunity.</p>
          </div>
          <img class="page-image" src="https://images.unsplash.com/photo-1509062522246-3755977927d7?auto=format&fit=crop&w=900&q=80" alt="Rural school children learning together in a bright classroom" />
        </div>
      </section>

      <section id="about" class="section container">
        <div class="section-heading">
          <p class="eyebrow">Our mission</p>
          <h2>Every child deserves a chance to flourish.</h2>
        </div>
        <div class="card-grid">
          <article class="card">
            <h3>Community learning</h3>
            <p>We teach children about their environment, rights, health, and the importance of education in a joyful and age-appropriate way.</p>
          </article>
          <article class="card">
            <h3>Girl-centered support</h3>
            <p>We focus on girls by providing mentorship, encouragement, and tools that help them stay confident and engaged in school.</p>
          </article>
          <article class="card">
            <h3>Future-focused</h3>
            <p>Our work helps children see a path to a better tomorrow through learning, leadership, and lasting community support.</p>
          </article>
        </div>
      </section>

      <section id="programs" class="section alt-section">
        <div class="container">
          <div class="section-heading">
            <p class="eyebrow">Programs</p>
            <h2>What we offer to children and families</h2>
          </div>
          <div class="program-list">
            <article>
              <h3>School Readiness Clubs</h3>
              <p>Interactive learning spaces that build literacy, confidence, and curiosity in young children.</p>
            </article>
            <article>
              <h3>Girls’ Leadership Sessions</h3>
              <p>Workshops focused on self-esteem, rights, health, and leadership so girls can thrive in school and beyond.</p>
            </article>
            <article>
              <h3>Community Awareness Outreach</h3>
              <p>Programs that teach families and neighbors how education, safety, and support shape a brighter future.</p>
            </article>
          </div>
        </div>
      </section>

      <section id="impact" class="section container">
        <div class="section-heading">
          <p class="eyebrow">Impact</p>
          <h2>Small acts of support create lasting change.</h2>
        </div>
        <div class="stats-grid">
          <div class="stat">
            <strong>300+</strong>
            <span>children engaged</span>
          </div>
          <div class="stat">
            <strong>85%</strong>
            <span>school retention support</span>
          </div>
          <div class="stat">
            <strong>12</strong>
            <span>community workshops</span>
          </div>
        </div>
      </section>

      <section id="contact" class="section contact-section">
        <div class="container contact-box">
          <div>
            <p class="eyebrow">Get involved</p>
            <h2>Join us in building brighter futures.</h2>
            <p>Whether you are a donor, partner, volunteer, or caring supporter, your involvement can help a child stay in school and dream bigger.</p>
          </div>
          <form id="contact-form">
            <input type="text" name="name" placeholder="Your name" required />
            <input type="email" name="email" placeholder="Your email" required />
            <textarea name="message" rows="4" placeholder="How would you like to help?" required></textarea>
            <button type="submit" class="btn btn-primary">Send message</button>
            <p id="form-message" class="form-message"></p>
          </form>
        </div>
      </section>
    </main>

    <footer class="footer">
      <div class="container footer-content">
        <p>© 2026 Faith Bloom Foundation. All rights reserved.</p>
        <p>Empowering children. Inspiring communities.</p>
      </div>
    </footer>

    <script src="script.js"></script>
  </body>
</html>
