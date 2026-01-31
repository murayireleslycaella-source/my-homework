<template>
  <div class="app">

    <!-- ===== TOP BAR ===== -->
    <header class="topbar">
      <div class="brand">♟ GLORY <span>ACADEMY</span></div>

      <div class="center-title">
        <div class="mode">L3 SOD MULTIPLAYER GAME</div>
        <div class="match">Player 1 vs Player 2</div>
      </div>

      <div class="settings">⚙</div>
    </header>

    <!-- ===== MAIN LAYOUT ===== -->
    <div class="layout">

      <!-- ===== LEFT SIDEBAR ===== -->
      <aside class="sidebar">
        <button class="nav active">▶ Active Game</button>
        <button class="nav">📄 Post-Match</button>
        <button class="nav">🧩 Puzzles</button>
        <button class="nav">👥 Friends</button>

        <div class="spacer"></div>

        <button class="resign">🚩 Resign</button>
      </aside>

      <!-- ===== CENTER BOARD AREA ===== -->
      <main class="center">

        <div class="board-wrapper">
          <div class="board">
            <div
              v-for="(square, i) in 64"
              :key="i"
              :class="['square', (Math.floor(i / 8) + i) % 2 === 0 ? 'light' : 'dark']"
            ></div>
          </div>
        </div>

        <!-- ===== PLAYER + TIMER ===== -->
        <div class="bottom-bar">
          <div class="player-card">
            <img
              src="https://i.pravatar.cc/40"
              alt="player"
            />
            <span>You</span>
          </div>

          <div class="timer">05:42</div>
        </div>

      </main>

    </div>

  </div>
</template>

<script setup>
/* Static UI only — no logic needed */
</script>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.app {
  min-height: 100vh;
  background: radial-gradient(circle at top, #0b1220, #05070d);
  color: white;
  font-family: system-ui, sans-serif;
}

/* ===== TOP BAR ===== */
.topbar {
  height: 64px;
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  padding: 0 24px;
  border-bottom: 1px solid #1e293b;
}

.brand {
  font-weight: 700;
  letter-spacing: 1px;
  color: #2563eb;
}

.brand span {
  color: white;
}

.center-title {
  text-align: center;
  font-size: 12px;
  opacity: 0.8;
}

.mode {
  letter-spacing: 1px;
}

.match {
  margin-top: 2px;
  font-size: 13px;
}

.settings {
  justify-self: end;
  font-size: 18px;
  cursor: pointer;
}

/* ===== MAIN LAYOUT ===== */
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;
  height: calc(100vh - 64px);
}

/* ===== SIDEBAR ===== */
.sidebar {
  background: linear-gradient(to bottom, #070b14, #05070d);
  border-right: 1px solid #1e293b;
  padding: 20px 14px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.nav {
  background: transparent;
  color: #94a3b8;
  border: none;
  padding: 10px 14px;
  border-radius: 10px;
  text-align: left;
  font-size: 14px;
  cursor: pointer;
  transition: 0.2s;
}

.nav:hover {
  background: #0f172a;
  color: white;
}

.nav.active {
  background: linear-gradient(to right, #2563eb, #1d4ed8);
  color: white;
}

.spacer {
  flex: 1;
}

.resign {
  background: transparent;
  border: none;
  color: #ef4444;
  font-size: 14px;
  cursor: pointer;
  text-align: left;
}

/* ===== CENTER AREA ===== */
.center {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
}

/* ===== BOARD ===== */
.board-wrapper {
  background:pink;
  padding: 16px;
  border-radius: 12px;
  box-shadow: 0 30px 60px rgba(0, 0, 0, 0.6);
}

.board {
  width: 420px;
  height: 420px;
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  border-radius: 6px;
  overflow: hidden;
}

.square {
  width: 100%;
  height: 100%;
}

.square.light {
  background:grey;
}

.square.dark {
  background: black;
}

/* ===== BOTTOM BAR ===== */
.bottom-bar {
  position: absolute;
  bottom: 24px;
  left: 24px;
  right: 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.player-card {
  background: #020617;
  padding: 6px 10px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  gap: 8px;
  border: 1px solid #1e293b;
}

.player-card img {
  width: 28px;
  height: 28px;
  border-radius: 50%;
}

.player-card span {
  font-size: 13px;
}

.timer {
  background: linear-gradient(to right, #2563eb, #1d4ed8);
  padding: 8px 14px;
  border-radius: 10px;
  font-weight: 700;
  letter-spacing: 1px;
  font-size: 14px;
}
</style>