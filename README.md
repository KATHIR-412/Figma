# Ex09 Event Registration Web Application
## Date:03/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TechFest 2026 - Event Registration | KATHIR T.</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: #f4f6fb;
      color: #1e293b;
      line-height: 1.6;
    }

    /* Navbar */
    header {
      background: #0f172a;
      color: #ffffff;
      padding: 16px 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.15);
    }

    .logo {
      font-size: 1.4rem;
      font-weight: 700;
      color: #38bdf8;
    }

    nav a {
      color: #e2e8f0;
      text-decoration: none;
      margin-left: 24px;
      font-weight: 500;
      transition: color 0.2s;
    }

    nav a:hover {
      color: #38bdf8;
    }

    /* Hero Section */
    .hero {
      background: linear-gradient(135deg, #1d4ed8, #4f46e5);
      color: #ffffff;
      text-align: center;
      padding: 64px 20px;
    }

    .hero h1 {
      font-size: 2.5rem;
      margin-bottom: 12px;
    }

    .hero p {
      font-size: 1.1rem;
      max-width: 650px;
      margin: 0 auto 24px;
      color: #e0e7ff;
    }

    .hero-btn {
      display: inline-block;
      background-color: #facc15;
      color: #0f172a;
      padding: 12px 28px;
      border-radius: 8px;
      font-weight: 700;
      text-decoration: none;
      transition: transform 0.2s;
    }

    .hero-btn:hover {
      transform: translateY(-2px);
    }

    /* Main Container */
    .container {
      max-width: 960px;
      margin: -30px auto 50px;
      padding: 0 20px;
    }

    .card {
      background: #ffffff;
      border-radius: 16px;
      padding: 36px;
      box-shadow: 0 12px 30px rgba(15, 23, 42, 0.08);
    }

    .card h2 {
      font-size: 1.6rem;
      color: #0f172a;
      margin-bottom: 6px;
    }

    .card .subtitle {
      color: #64748b;
      margin-bottom: 24px;
      font-size: 0.95rem;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px;
    }

    .form-group {
      display: flex;
      flex-direction: column;
    }

    .form-group.full-width {
      grid-column: 1 / -1;
    }

    label {
      font-weight: 600;
      font-size: 0.9rem;
      margin-bottom: 6px;
      color: #334155;
    }

    input, select, textarea {
      padding: 12px 14px;
      border: 1.5px solid #cbd5e1;
      border-radius: 8px;
      font-size: 0.95rem;
      outline: none;
      transition: border-color 0.2s;
    }

    input:focus, select:focus, textarea:focus {
      border-color: #2563eb;
    }

    .submit-btn {
      margin-top: 24px;
      width: 100%;
      padding: 14px;
      background-color: #2563eb;
      color: #ffffff;
      border: none;
      border-radius: 8px;
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
      transition: background-color 0.2s;
    }

    .submit-btn:hover {
      background-color: #1d4ed8;
    }

    .success-msg {
      display: none;
      margin-top: 20px;
      padding: 16px;
      background-color: #dcfce7;
      color: #166534;
      border-left: 5px solid #22c55e;
      border-radius: 8px;
      font-weight: 600;
    }

    footer {
      background: #0f172a;
      color: #94a3b8;
      text-align: center;
      padding: 20px;
      font-size: 0.9rem;
    }

    footer strong {
      color: #ffffff;
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">Saveetha TechFest 2026</div>
    <nav>
      <a href="#home">Home</a>
      <a href="#register">Register</a>
    </nav>
  </header>

  <section class="hero" id="home">
    <h1>National Level Technical Symposium</h1>
    <p>Join workshops, hackathons, and coding challenges hosted by the Department of Artificial Intelligence &amp; Machine Learning.</p>
    <a href="#register" class="hero-btn">Register Now</a>
  </section>

  <main class="container" id="register">
    <div class="card">
      <h2>Participant Registration Form</h2>
      <p class="subtitle">Fill in your details below to reserve your spot for TechFest 2026.</p>

      <form id="eventForm">
        <div class="form-grid">
          <div class="form-group">
            <label for="fullName">Full Name</label>
            <input type="text" id="fullName" placeholder="e.g., KATHIR T." required>
          </div>

          <div class="form-group">
            <label for="regNo">Register Number</label>
            <input type="text" id="regNo" placeholder="e.g., 26011621" required>
          </div>

          <div class="form-group">
            <label for="email">Email Address</label>
            <input type="email" id="email" placeholder="student@example.com" required>
          </div>

          <div class="form-group">
            <label for="phone">Phone Number</label>
            <input type="tel" id="phone" placeholder="9876543210" required>
          </div>

          <div class="form-group">
            <label for="department">Department</label>
            <select id="department" required>
              <option value="">-- Select Department --</option>
              <option value="AIML">B.Tech - AI &amp; Machine Learning</option>
              <option value="CSE">B.E - Computer Science &amp; Engineering</option>
              <option value="ECE">B.E - Electronics &amp; Communication</option>
              <option value="IT">B.Tech - Information Technology</option>
            </select>
          </div>

          <div class="form-group">
            <label for="eventSelect">Select Event</label>
            <select id="eventSelect" required>
              <option value="">-- Choose an Event --</option>
              <option value="AI Hackathon">24-Hour AI Hackathon</option>
              <option value="Web UI/UX Design">Figma UI/UX Design Challenge</option>
              <option value="Code Debugging">Competitive Code Debugging</option>
              <option value="Paper Presentation">Technical Paper Presentation</option>
            </select>
          </div>
        </div>

        <button type="submit" class="submit-btn">Complete Registration</button>
      </form>

      <div class="success-msg" id="successMsg"></div>
    </div>
  </main>

  <footer>
    &copy; 2026 Saveetha Engineering College | Designed using Figma by <strong>KATHIR T.</strong> (Reg No: 26011621)
  </footer>

  <script>
    document.getElementById('eventForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('fullName').value;
      const eventName = document.getElementById('eventSelect').value;
      const msg = document.getElementById('successMsg');
      msg.textContent = `Registration Successful! Thank you, ${name}, for registering for "${eventName}".`;
      msg.style.display = 'block';
    });
  </script>

</body>
</html>


## OUTPUT:
![alt text](<Screenshot 2026-12-16 175957.png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
