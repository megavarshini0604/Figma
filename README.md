# Figma
## Ex08 Event Registration Web Application
### Date: 07-12-2026

### AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

### UI DESIGN TOOL:
Figma

### DESIGN STEPS:
#### Step 1:
Use frames to represent screens or sections.

#### Step 2:
Add column grids for consistent spacing and alignment.

#### Step 3:
Insert shapes, text, buttons, and icons.

#### Step 4:
Use Auto Layout for flexible, responsive design.

#### Step 5:
Define color, text, and effect styles globally for consistency.

#### Step 6:
Name layers logically and group related elements.

#### Step 7:
Link frames to show navigation or interactions.

#### Step 8:
Select the specific frame while generating code using Anima plugin.

### CODE:
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Tech Fest 2026 — Registration</title>
  <style>
    :root {
      --outer: #fff4f2;
      --frame: #ffe9e7;
      --card: #fbd2cf;
      --border: #e9b7b3;
      --red: #a30e0d;
      --dark-red: #70120e;
      --brown: #542408;
      --button: #f8aaa4;
      --white: #fff;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 24px;
      background: var(--outer);
      color: var(--red);
      font-family: Georgia, "Times New Roman", serif;
    }

    .screen {
      position: relative;
      width: min(100%, 720px);
      min-height: 460px;
      padding: 42px 40px;
      overflow: hidden;
      display: grid;
      place-items: center;
      border: 1px solid var(--border);
      border-radius: 24px;
      background: var(--frame);
      text-align: center;
    }

    .card {
      position: relative;
      width: 100%;
      min-height: 380px;
      padding: 42px 30px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      border: 1px solid rgba(163, 14, 13, .12);
      border-radius: 16px;
      background: var(--card);
    }

    [hidden] { display: none !important; }

    h1, h2 {
      margin: 0;
      color: var(--dark-red);
      font-size: clamp(30px, 6vw, 46px);
      font-style: italic;
      font-weight: 900;
      line-height: 1.15;
    }

    .event-copy {
      max-width: 500px;
      margin: 20px 0 10px;
      font-size: 17px;
      font-style: italic;
      font-weight: 700;
      line-height: 1.5;
    }

    .event-date {
      margin: 0 0 28px;
      font-size: 15px;
      font-style: italic;
      font-weight: 700;
    }

    button {
      min-height: 46px;
      padding: 0 34px;
      border: 1px solid rgba(112, 18, 14, .16);
      border-radius: 14px;
      background: var(--button);
      color: var(--brown);
      font: italic 700 18px Georgia, "Times New Roman", serif;
      cursor: pointer;
      transition: transform .15s ease, filter .15s ease;
    }

    button:hover {
      transform: translateY(-2px);
      filter: brightness(.98);
    }

    button:focus-visible, input:focus-visible {
      outline: 3px solid var(--dark-red);
      outline-offset: 3px;
    }

    .medallion {
      position: absolute;
      z-index: 1;
      width: 76px;
      aspect-ratio: 1;
      display: grid;
      place-items: center;
      border: 8px solid #890907;
      border-radius: 50%;
      background: #e41718;
      box-shadow: inset 0 0 0 6px #b01010;
    }

    .medallion::after {
      width: 29px;
      aspect-ratio: 1;
      border: 5px solid #f4a39c;
      border-radius: 50%;
      background: #ffe3df;
      content: "";
    }

    .medallion.top { top: 12px; left: 12px; }

    .medallion.bottom {
      right: 12px;
      bottom: 12px;
      width: 66px;
      border-width: 7px;
    }

    .medallion.bottom::after { width: 25px; }

    .star {
      position: absolute;
      color: #fff9df;
      font-size: 24px;
      text-shadow: 0 1px 2px #c48c59;
    }

    .star.a { top: 18%; left: 16%; }
    .star.b { top: 18%; right: 16%; }
    .star.c { right: 14%; bottom: 18%; }

    .form-card {
      width: min(100%, 570px);
      min-height: 390px;
      padding: 34px 28px 28px;
    }

    .form-card h2 {
      margin-bottom: 28px;
      font-size: clamp(29px, 5vw, 40px);
    }

    .plus {
      position: absolute;
      top: 18px;
      right: 22px;
      width: 54px;
      height: 54px;
      display: grid;
      place-items: center;
      border-radius: 50%;
      background: #71310d;
      color: #fff;
      font: 400 42px/1 Arial, sans-serif;
    }

    form {
      width: min(100%, 460px);
      display: grid;
      grid-template-columns: 86px 1fr;
      gap: 11px 12px;
      align-items: center;
      text-align: left;
    }

    label {
      font-size: 17px;
      font-style: italic;
      font-weight: 800;
    }

    input {
      width: 100%;
      height: 38px;
      padding: 0 12px;
      border: 1px solid #e2c8c5;
      border-radius: 12px;
      background: var(--white);
      color: #39251f;
      font: 14px Arial, sans-serif;
    }

    input::placeholder { color: #aaa0a0; }

    .complete {
      grid-column: 1 / -1;
      justify-self: center;
      width: min(100%, 270px);
      margin-top: 8px;
      font-size: 23px;
    }

    .success-card { min-height: 380px; }

    .success-badge {
      width: 128px;
      aspect-ratio: 1;
      margin-bottom: 24px;
      display: grid;
      place-items: center;
      border: 11px solid #b81012;
      border-radius: 50%;
      background: #e51c20;
      box-shadow: inset 0 0 0 12px #bd1014;
    }

    .success-badge span {
      width: 59px;
      aspect-ratio: 1;
      display: grid;
      place-items: center;
      border-radius: 50%;
      background: #71310d;
      color: white;
      font: 700 36px Arial, sans-serif;
    }

    .success-card h2 { font-size: clamp(28px, 5vw, 39px); }

    .success-card button {
      margin-top: 24px;
      min-width: 230px;
    }

    @media (max-width: 520px) {
      body { padding: 12px; }

      .screen {
        min-height: 430px;
        padding: 24px 18px;
        border-radius: 20px;
      }

      .card {
        min-height: 360px;
        padding: 38px 18px;
      }

      .medallion.top {
        width: 58px;
        border-width: 6px;
      }

      .medallion.top::after {
        width: 24px;
        border-width: 4px;
      }

      .medallion.bottom {
        width: 52px;
        border-width: 6px;
      }

      .medallion.bottom::after {
        width: 20px;
        border-width: 4px;
      }

      .form-card { padding: 54px 16px 24px; }

      .plus {
        top: 12px;
        right: 14px;
        width: 42px;
        height: 42px;
        font-size: 34px;
      }

      form {
        grid-template-columns: 1fr;
        gap: 6px;
      }

      label { margin-top: 7px; }
      input { height: 40px; }
      .complete { margin-top: 12px; }
      .success-card h2 { max-width: 320px; }
    }
  </style>
</head>
<body>
  <main class="screen">
    <section class="card event-card" id="event-screen" aria-labelledby="event-title">
      <span class="medallion top" aria-hidden="true"></span>
      <span class="medallion bottom" aria-hidden="true"></span>
      <span class="star a" aria-hidden="true">✦</span>
      <span class="star b" aria-hidden="true">✦</span>
      <span class="star c" aria-hidden="true">✦</span>

      <h1 id="event-title">TECH FEST 2026</h1>
      <p class="event-copy">Join us for a day of technology, creativity, and innovation.</p>
      <p class="event-date">December 20, 2026 · 10:00 AM · Majestorium</p>
      <button id="register-button" type="button">Register Now</button>
    </section>

    <section class="card form-card" id="form-screen" aria-labelledby="form-title" hidden>
      <span class="plus" aria-hidden="true">+</span>
      <h2 id="form-title">Join The Event</h2>

      <form id="registration-form">
        <label for="name">Name:</label>
        <input id="name" name="name" type="text" autocomplete="name" required>

        <label for="email">Email:</label>
        <input id="email" name="email" type="email" autocomplete="email" required>

        <label for="school">School:</label>
        <input id="school" name="school" type="text" autocomplete="organization" required>

        <button class="complete" type="submit">Complete</button>
      </form>
    </section>

    <section class="card success-card" id="success-screen" aria-labelledby="success-title" hidden>
      <span class="success-badge" aria-hidden="true"><span>✓</span></span>
      <h2 id="success-title">Registration Successful!</h2>
      <button id="back-button" type="button">Back to Event</button>
    </section>
  </main>

  <script>
    const eventScreen = document.querySelector('#event-screen');
    const formScreen = document.querySelector('#form-screen');
    const successScreen = document.querySelector('#success-screen');
    const form = document.querySelector('#registration-form');
    const nameField = document.querySelector('#name');

    function showScreen(screen) {
      [eventScreen, formScreen, successScreen].forEach((item) => {
        item.hidden = item !== screen;
      });
    }

    document.querySelector('#register-button').addEventListener('click', () => {
      showScreen(formScreen);
      nameField.focus();
    });

    form.addEventListener('submit', (event) => {
      event.preventDefault();
      if (form.reportValidity()) showScreen(successScreen);
    });

    document.querySelector('#back-button').addEventListener('click', () => {
      form.reset();
      showScreen(eventScreen);
    });
  </script>
</body>
</html>

### OUTPUT:

<img width="496" height="829" alt="Screenshot 2026-12-07 104111" src="https://github.com/user-attachments/assets/2df74601-88ad-4f71-8812-3528f09e7d33" />

### RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
