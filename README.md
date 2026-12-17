Ex-09- Event Registration using Figma

AIM:

To design, develop and deploy a web application for event registration using the Figma UI tool.

UI DESIGN TOOL:
Figma

DESIGN STEPS:

Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using the Anima plugin.

CODE:
Home Page
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>All India Hackathon</title>
  <style>
    :root {
      --bg-color: #ffffff;
      --ink-color: #1e1e1e;
      --accent-color: #8b3a3a;
      --muted-border: #e6e0e0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg-color);
      color: var(--ink-color);
      min-height: 100vh;
      position: relative;
      overflow-x: hidden;
    }

    /* Top navigation / utility links */
    .navbar {
      position: relative;
      z-index: 2;
      max-width: 1440px;
      margin: 0 auto;
      padding: 24px 48px;
      display: flex;
      justify-content: flex-end;
      align-items: center;
      gap: 28px;
    }

    .nav-link {
      text-decoration: none;
      color: var(--ink-color);
      font-size: 0.95rem;
      font-weight: 500;
      transition: color 0.2s ease, opacity 0.2s ease;
    }

    .nav-link:hover {
      color: var(--accent-color);
      opacity: 0.85;
    }

    .nav-link--login {
      padding: 8px 18px;
      border: 1px solid var(--ink-color);
      border-radius: 6px;
    }

    .nav-link--login:hover {
      border-color: var(--accent-color);
    }

    /* Main hero content positioned in open space away from the illustration */
    .hero {
      position: relative;
      z-index: 2;
      max-width: 1440px;
      margin: 0 auto;
      padding: 80px 48px 160px;
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      text-align: right;
    }

    .hero-eyebrow {
      font-size: 1.1rem;
      color: var(--accent-color);
      margin-bottom: 12px;
      letter-spacing: 0.04em;
    }

    .hero-title {
      font-size: clamp(2.5rem, 6vw, 4.75rem);
      font-weight: 700;
      line-height: 1.08;
      letter-spacing: -0.02em;
      text-transform: lowercase;
      max-width: 16ch;
      margin-bottom: 28px;
    }

    .cta-button {
      display: inline-block;
      padding: 14px 28px;
      background-color: var(--accent-color);
      color: #ffffff;
      text-decoration: none;
      font-size: 1rem;
      font-weight: 600;
      text-transform: lowercase;
      border-radius: 8px;
      transition: transform 0.15s ease, opacity 0.2s ease;
    }

    .cta-button:hover {
      opacity: 0.92;
      transform: translateY(-1px);
    }

    /* Trimmed botanical circuit illustration anchored to bottom-left */
    .sprout-artwork {
      position: fixed;
      left: 0;
      bottom: 0;
      width: min(46vw, 560px);
      max-height: 75vh;
      pointer-events: none;
      z-index: 1;
    }

    .sprout-artwork img {
      display: block;
      width: 100%;
      height: 100%;
      object-fit: contain;
      object-position: left bottom;
    }

    @media (max-width: 768px) {
      .navbar {
        padding: 20px 24px;
        gap: 16px;
        flex-wrap: wrap;
        justify-content: center;
      }

      .hero {
        padding: 48px 24px 220px;
        align-items: center;
        text-align: center;
      }

      .sprout-artwork {
        width: 75vw;
        max-height: 45vh;
      }
    }
  </style>
</head>
<body>
  <header class="navbar">
    <a href="#sponsor-us" class="nav-link">sponsor us</a>
    <a href="#faq" class="nav-link">FAQ</a>
    <a href="#login" class="nav-link nav-link--login">login</a>
  </header>

  <main class="hero">
    <div class="hero-eyebrow" aria-hidden="true">✦</div>
    <h1 class="hero-title">all india hackathon</h1>
    <a href="#register" class="cta-button">register now</a>
  </main>

  <!-- Replace trimmed-sprout.png with the file name you save from our chat -->
  <div class="sprout-artwork" aria-hidden="true">
    <img src="trimmed-sprout.png" alt="" />
  </div>
</body>
</html>
---
OUTPUT:
<img width="1083" height="756" alt="Screenshot 2026-12-17 232147" src="https://github.com/user-attachments/assets/1decc19d-5526-4715-a452-d297c6f49ab7" />

RESULT:

The program to design, develop, and deploy a web application for event registration using the Figma UI tool is completed successfully.
