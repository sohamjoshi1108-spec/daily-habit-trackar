<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Daily Habit Tracker</title>
  <style>
    * { box-sizing: border-box; }

    :root {
      --green: #2f765c;
      --ink: #1d2924;
      --muted: #78827d;
      --line: #e7ebe7;
      --background: #f7f8f6;
    }

    body {
      margin: 0;
      background: var(--background);
      color: var(--ink);
      font: 15px Arial, sans-serif;
    }

    .layout {
      max-width: 1200px;
      min-height: 100vh;
      margin: auto;
      display: grid;
      grid-template-columns: 220px 1fr;
    }

    aside {
      background: white;
      border-right: 1px solid var(--line);
      padding: 28px 18px;
    }

    .brand {
      margin: 0 0 38px;
      font-size: 19px;
      font-weight: bold;
    }

    .brand span { color: var(--green); }

    nav a {
      display: block;
      margin: 8px 0;
      padding: 13px;
      border-radius: 9px;
      color: #647069;
      text-decoration: none;
    }

    nav a.active {
      background: #edf5f0;
      color: var(--green);
      font-weight: bold;
    }

    main { padding: 42px; }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      margin-bottom: 28px;
    }

    .date {
      margin: 0 0 8px;
      color: var(--muted);
      font-size: 13px;
    }

    h1 { margin: 0; font-size: 30px; }

    .add-button {
      border: 0;
      border-radius: 8px;
      background: var(--green);
      color: white;
      padding: 12px 17px;
      font-weight: bold;
      cursor: pointer;
    }

    .summary {
      display: grid;
      grid-template-columns: 1.3fr 1fr 1fr;
      gap: 14px;
      margin-bottom: 34px;
    }

    .card, .habits {
      background: white;
      border: 1px solid var(--line);
      border-radius: 12px;
    }

    .card {
      min-height: 100px;
      padding: 20px;
      display: flex;
      align-items: center;
      gap: 15px;
    }

    .card-icon {
      width: 48px;
      height: 48px;
      border-radius: 50%;
      background: #edf5f0;
      display: grid;
      place-items: center;
      font-size: 22px;
    }

    .card p { margin: 0 0 7px; color: var(--muted); font-size: 13px; }
    .card strong { font-size: 18px; }

    .section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 13px;
    }

    h2 { margin: 0; font-size: 20px; }

    .habits { overflow: hidden; }

    .habit {
      min-height: 78px;
      padding: 14px 18px;
      display: grid;
      grid-template-columns: 25px 42px 1fr auto;
      align-items: center;
      gap: 14px;
      border-bottom: 1px solid var(--line);
    }

    .habit:last-child { border-bottom: 0; }

    .habit input {
      width: 19px;
      height: 19px;
      accent-color: var(--green);
      cursor: pointer;
    }

    .icon {
      width: 42px;
      height: 42px;
      display: grid;
      place-items: center;
      border-radius: 10px;
      background: #f1f3ff;
      font-size: 21px;
    }

    .habit:nth-child(2) .icon { background: #edf7fb; }
    .habit:nth-child(3) .icon { background: #fff3e9; }
    .habit:nth-child(4) .icon { background: #eff6ed; }
    .habit:nth-child(5) .icon { background: #f5eff8; }

    .habit h3 { margin: 0 0 5px; font-size: 15px; }
    .habit p { margin: 0; color: var(--muted); font-size: 13px; }
    .streak { color: #9a755a; font-size: 12px; white-space: nowrap; }

    @media (max-width: 760px) {
      .layout { grid-template-columns: 1fr; }
      aside { padding: 14px 18px; border-right: 0; border-bottom: 1px solid var(--line); }
      .brand { margin: 0 0 12px; }
      nav { display: flex; gap: 5px; }
      nav a { margin: 0; padding: 10px; }
      main { padding: 25px 18px; }
      .summary { grid-template-columns: 1fr 1fr; }
      .summary .card:first-child { grid-column: 1 / -1; }
    }

    @media (max-width: 480px) {
      h1 { font-size: 23px; }
      .add-button { padding: 10px 12px; }
      .summary { gap: 9px; }
      .card { padding: 14px; gap: 10px; }
      .habit { grid-template-columns: 22px 38px 1fr; gap: 10px; padding: 12px; }
      .icon { width: 38px; height: 38px; }
      .streak { display: none; }
    }
  </style>
</head>
<body>
  <div class="layout">
    <aside>
      <p class="brand"><span>✓</span> Habit Tracker</p>
      <nav aria-label="Main navigation">
        <a class="active" href="#">Today</a>
        <a href="#">My Habits</a>
        <a href="#">Insights</a>
      </nav>
    </aside>

    <main>
      <header>
        <div>
          <p class="date">YOUR DAILY ROUTINE</p>
          <h1>Today’s habits</h1>
        </div>
        <button class="add-button" type="button">＋ Add habit</button>
      </header>

      <section class="summary" aria-label="Habit summary">
        <article class="card">
          <div class="card-icon">◷</div>
          <div><p>Today's progress</p><strong>3 of 5 habits</strong></div>
        </article>
        <article class="card">
          <div class="card-icon">🔥</div>
          <div><p>Current streak</p><strong>12 days</strong></div>
        </article>
        <article class="card">
          <div class="card-icon">↗</div>
          <div><p>Weekly completion</p><strong>86%</strong></div>
        </article>
      </section>

      <div class="section-title">
        <h2>Daily checklist</h2>
      </div>

      <section class="habits" aria-label="Daily habits">
        <label class="habit">
          <input type="checkbox" checked>
          <span class="icon">🧘</span>
          <span><h3>Morning meditation</h3><p>10 minutes</p></span>
          <span class="streak">🔥 18 day streak</span>
        </label>

        <label class="habit">
          <input type="checkbox">
          <span class="icon">💧</span>
          <span><h3>Drink water</h3><p>8 glasses</p></span>
          <span class="streak">🔥 12 day streak</span>
        </label>

        <label class="habit">
          <input type="checkbox" checked>
          <span class="icon">📖</span>
          <span><h3>Read 20 pages</h3><p>Personal growth</p></span>
          <span class="streak">🔥 7 day streak</span>
        </label>

        <label class="habit">
          <input type="checkbox" checked>
          <span class="icon">🏃</span>
          <span><h3>Morning workout</h3><p>45 minutes</p></span>
          <span class="streak">🔥 5 day streak</span>
        </label>

        <label class="habit">
          <input type="checkbox">
          <span class="icon">✍️</span>
          <span><h3>Journal</h3><p>Evening reflection</p></span>
          <span class="streak">🔥 3 day streak</span>
        </label>
      </section>
    </main>
  </div>
</body>
</html>
