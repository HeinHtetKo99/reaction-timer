<template>
  <div class="app">
    <div class="bg-grid" aria-hidden="true"></div>
    <div class="bg-glow bg-glow--left" aria-hidden="true"></div>
    <div class="bg-glow bg-glow--right" aria-hidden="true"></div>

    <main class="game-shell">
      <header v-if="!isGameStarted && !endGame" class="hero">
        <span class="badge">Reaction Test</span>
        <h1 class="title">
          How fast<br />
          <span class="title-accent">can you click?</span>
        </h1>
        <p class="subtitle">
          Wait for the block to turn green, then click as fast as you can.
          Click too early and you'll have to try again.
        </p>
        <button class="btn btn--primary" @click="start">
          <span class="btn__text">Start Game</span>
          <span class="btn__icon" aria-hidden="true">→</span>
        </button>
      </header>

      <Block
        v-if="isGameStarted"
        :delay="delay"
        @updateScore="updateScore"
        @tooEarly="handleTooEarly"
      />

      <div v-if="tooEarly" class="toast toast--error">
        Too early! Wait for green.
      </div>

      <Result
        v-if="endGame"
        :score="score"
        @playAgain="resetGame"
      />
    </main>

    <footer class="footer">
      <span>Best under 300ms · Good under 600ms</span>
    </footer>
  </div>
</template>

<script>
import Block from './components/Block.vue';
import Result from './components/Result.vue';

export default {
  name: 'App',
  components: {
    Block,
    Result,
  },
  data() {
    return {
      isGameStarted: false,
      delay: null,
      score: 0,
      endGame: false,
      tooEarly: false,
    };
  },
  methods: {
    start() {
      this.endGame = false;
      this.tooEarly = false;
      this.isGameStarted = true;
      this.delay = 2000 + Math.random() * 5000;
    },
    updateScore(score) {
      this.score = score;
      this.endGame = true;
      this.isGameStarted = false;
    },
    handleTooEarly() {
      this.tooEarly = true;
      this.isGameStarted = false;
      setTimeout(() => {
        this.tooEarly = false;
      }, 2500);
    },
    resetGame() {
      this.endGame = false;
      this.score = 0;
      this.tooEarly = false;
    },
  },
};
</script>

<style>
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background: #07070f;
  overflow-x: hidden;
}

#app {
  font-family: 'Outfit', system-ui, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.app {
  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
  color: #e8eaf0;
}

.bg-grid {
  position: fixed;
  inset: 0;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
  background-size: 48px 48px;
  mask-image: radial-gradient(ellipse 80% 60% at 50% 40%, black 20%, transparent 100%);
  pointer-events: none;
}

.bg-glow {
  position: fixed;
  width: 520px;
  height: 520px;
  border-radius: 50%;
  filter: blur(120px);
  opacity: 0.35;
  pointer-events: none;
}

.bg-glow--left {
  top: -120px;
  left: -160px;
  background: #6c3bff;
}

.bg-glow--right {
  bottom: -160px;
  right: -120px;
  background: #00e5a0;
}

.game-shell {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 560px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
}

.hero {
  text-align: center;
  animation: fadeUp 0.6s ease-out;
}

.badge {
  display: inline-block;
  padding: 0.35rem 0.9rem;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #00e5a0;
  background: rgba(0, 229, 160, 0.1);
  border: 1px solid rgba(0, 229, 160, 0.25);
  margin-bottom: 1.5rem;
}

.title {
  font-size: clamp(2.4rem, 7vw, 3.5rem);
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: -0.03em;
  margin-bottom: 1rem;
}

.title-accent {
  background: linear-gradient(135deg, #00e5a0 0%, #6c3bff 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.subtitle {
  font-size: 1.05rem;
  line-height: 1.6;
  color: rgba(232, 234, 240, 0.6);
  max-width: 420px;
  margin: 0 auto 2rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.95rem 2rem;
  border: none;
  border-radius: 14px;
  font-family: inherit;
  font-size: 1.05rem;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
}

.btn--primary {
  color: #07070f;
  background: linear-gradient(135deg, #00e5a0, #00c484);
  box-shadow:
    0 0 0 1px rgba(0, 229, 160, 0.3),
    0 8px 32px rgba(0, 229, 160, 0.25);
}

.btn--primary:hover {
  transform: translateY(-2px);
  box-shadow:
    0 0 0 1px rgba(0, 229, 160, 0.5),
    0 12px 40px rgba(0, 229, 160, 0.35);
}

.btn--primary:active {
  transform: translateY(0);
}

.btn__icon {
  transition: transform 0.2s ease;
}

.btn--primary:hover .btn__icon {
  transform: translateX(4px);
}

.toast {
  padding: 0.85rem 1.4rem;
  border-radius: 12px;
  font-weight: 600;
  font-size: 0.95rem;
  animation: fadeUp 0.3s ease-out;
}

.toast--error {
  color: #ff6b7a;
  background: rgba(255, 107, 122, 0.12);
  border: 1px solid rgba(255, 107, 122, 0.3);
}

.footer {
  position: relative;
  z-index: 1;
  margin-top: 3rem;
  font-size: 0.8rem;
  color: rgba(232, 234, 240, 0.3);
  letter-spacing: 0.02em;
}

@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
