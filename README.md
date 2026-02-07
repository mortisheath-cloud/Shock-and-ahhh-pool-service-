<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Shock & Ahhh Pool Service</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: #0b132b;
      color: #f5f5f5;
    }header {
  background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1501117716987-c8e9a8b3b6d2?auto=format&fit=crop&w=1600&q=80');
  background-size: cover;
  background-position: center;
  padding: 140px 20px;
  text-align: center;
}

header h1 {
  font-family: 'Playfair Display', serif;
  font-size: 3.2rem;
  margin-bottom: 10px;
}

header p {
  font-size: 1.2rem;
  letter-spacing: 1px;
}

header button {
  margin-top: 30px;
  padding: 15px 40px;
  border: none;
  border-radius: 30px;
  background: gold;
  color: black;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

header button:hover {
  transform: scale(1.05);
  box-shadow: 0 0 15px gold;
}

nav {
  display: flex;
  justify-content: center;
  gap: 30px;
  background: #000814;
  padding: 15px;
  position: sticky;
  top: 0;
  z-index: 1000;
}

nav a {
  text-decoration: none;
  color: gold;
  font-weight: 600;
  letter-spacing: 1px;
}

section {
  padding: 90px 20px;
  max-width: 1200px;
  margin: auto;
}

h2 {
  font-family: 'Playfair Display', serif;
  color: gold;
  text-align: center;
  font-size: 2.4rem;
  margin-bottom: 25px;
}

.services {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 30px;
  list-style: none;
  padding: 0;
}

.services li {
  background: #1c2541;
  padding: 35px;
  border-radius: 20px;
  text-align: center;
  box-shadow: 0 10px 25px rgba(0,0,0,0.5);
}

.contact-box {
  background: #1c2541;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.5);
  max-width: 520px;
  margin: auto;
}

.contact-box input, .contact-box textarea {
  width: 100%;
  padding: 14px;
  margin-bottom: 14px;
  border-radius: 10px;
  border: none;
  font-family: 'Poppins', sans-serif;
}

.contact-box button {
  width: 100%;
  padding: 15px;
  border: none;
  border-radius: 30px;
  background: gold;
  color: black;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
}

footer {
  background: #000814;
  color: gold;
  text-align: center;
  padding: 30px;
}

  </style>
</head>
<body><header>
  <h1>Shock & Ahhh Pool Service</h1>
  <p>Luxury Pool Care • Crystal Clear • Elite Service</p>
  <button onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Request a Private Quote</button>
</header><nav>
  <a href="#about">About</a>
  <a href="#services">Services</a>
  <a href="#contact">Contact</a>
</nav><section id="about">
  <h2>About Us</h2>
  <p style="text-align:center; max-width:750px; margin:auto;">Shock & Ahhh Pool Service provides high-end residential and commercial pool maintenance with a focus on precision, professionalism, and unmatched water quality. We serve clients who expect nothing less than perfection.</p>
</section><section id="services">
  <h2>Elite Services</h2>
  <ul class="services">
    <li>🏊 Weekly Luxury Pool Cleaning</li>
    <li>⚗️ Precision Chemical Balancing</li>
    <li>🧼 Deep Filter Cleaning</li>
    <li>🔧 Professional Equipment Repair</li>
    <li>🌿 Green Pool Restoration</li>
    <li>📆 Seasonal Pool Management</li>
  </ul>
</section><section id="contact">
  <h2>Contact</h2>
  <div class="contact-box">
    <p><strong>Phone:</strong> (Your Phone Number)</p>
    <p><strong>Email:</strong> your@email.com</p>
    <p><strong>Service Area:</strong> Houston, TX and surrounding areas</p><form action="mailto:your@email.com" method="post" enctype="text/plain">
  <input type="text" name="name" placeholder="Your Name" required>
  <input type="email" name="email" placeholder="Your Email" required>
  <textarea name="message" rows="4" placeholder="How can we help you?"></textarea>
  <button type="submit">Send Request</button>
</form>

  </div>
</section><footer>
  <p>&copy; 2026 Shock & Ahhh Pool Service. Luxury Pool Care.</p>
</footer></body>
</html>
