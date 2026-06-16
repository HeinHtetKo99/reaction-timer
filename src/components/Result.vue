<template>
  <div class="result" :class="tier.class">
    <div class="result__card">
      <span class="result__badge">{{ tier.label }}</span>

      <p class="result__label">Your reaction time</p>
      <div class="result__score">
        <span class="result__value">{{ score }}</span>
        <span class="result__unit">ms</span>
      </div>

      <p class="result__message">{{ tier.message }}</p>

      <div class="result__bar">
        <div class="result__bar-fill" :style="{ width: barWidth }"></div>
      </div>
      <div class="result__scale">
        <span>0</span>
        <span>300</span>
        <span>600</span>
        <span>1000+</span>
      </div>

      <button class="btn btn--secondary" @click="$emit('playAgain')">
        Play Again
      </button>
    </div>
  </div>
</template>

<script>
export default {
  props: ['score'],
  emits: ['playAgain'],
  computed: {
    tier() {
      if (this.score < 300) {
        return {
          label: 'Lightning',
          message: "Incredible reflexes — you're in the top tier!",
          class: 'result--lightning',
        };
      }
      if (this.score < 600) {
        return {
          label: 'Solid',
          message: "Nice work! A few more tries and you'll be lightning fast.",
          class: 'result--solid',
        };
      }
      return {
        label: 'Keep Going',
        message: 'Room to improve — focus and try again!',
        class: 'result--slow',
      };
    },
    barWidth() {
      const clamped = Math.min(this.score, 1000);
      return `${(clamped / 1000) * 100}%`;
    },
  },
};
</script>

<style scoped>
.result {
  width: 100%;
  animation: fadeUp 0.5s ease-out;
}

.result__card {
  padding: 2rem 1.75rem;
  border-radius: 20px;
  text-align: center;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(12px);
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.3);
}

.result--lightning .result__card {
  border-color: rgba(0, 229, 160, 0.3);
  box-shadow:
    0 0 40px rgba(0, 229, 160, 0.12),
    0 16px 48px rgba(0, 0, 0, 0.3);
}

.result--solid .result__card {
  border-color: rgba(108, 59, 255, 0.3);
  box-shadow:
    0 0 40px rgba(108, 59, 255, 0.1),
    0 16px 48px rgba(0, 0, 0, 0.3);
}

.result--slow .result__card {
  border-color: rgba(255, 180, 80, 0.25);
}

.result__badge {
  display: inline-block;
  padding: 0.3rem 0.85rem;
  border-radius: 999px;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 1.25rem;
}

.result--lightning .result__badge {
  color: #00e5a0;
  background: rgba(0, 229, 160, 0.12);
  border: 1px solid rgba(0, 229, 160, 0.3);
}

.result--solid .result__badge {
  color: #a78bfa;
  background: rgba(108, 59, 255, 0.12);
  border: 1px solid rgba(108, 59, 255, 0.3);
}

.result--slow .result__badge {
  color: #ffb450;
  background: rgba(255, 180, 80, 0.1);
  border: 1px solid rgba(255, 180, 80, 0.25);
}

.result__label {
  font-size: 0.85rem;
  color: rgba(232, 234, 240, 0.45);
  font-weight: 500;
  margin-bottom: 0.5rem;
}

.result__score {
  display: flex;
  align-items: baseline;
  justify-content: center;
  gap: 0.3rem;
  margin-bottom: 0.75rem;
}

.result__value {
  font-family: 'JetBrains Mono', monospace;
  font-size: 4rem;
  font-weight: 700;
  line-height: 1;
  letter-spacing: -0.04em;
}

.result--lightning .result__value {
  color: #00e5a0;
}

.result--solid .result__value {
  color: #a78bfa;
}

.result--slow .result__value {
  color: #ffb450;
}

.result__unit {
  font-family: 'JetBrains Mono', monospace;
  font-size: 1.1rem;
  color: rgba(232, 234, 240, 0.35);
  font-weight: 500;
}

.result__message {
  font-size: 0.95rem;
  color: rgba(232, 234, 240, 0.55);
  line-height: 1.5;
  margin-bottom: 1.5rem;
}

.result__bar {
  height: 6px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.06);
  overflow: hidden;
  margin-bottom: 0.5rem;
}

.result__bar-fill {
  height: 100%;
  border-radius: 999px;
  transition: width 0.8s cubic-bezier(0.34, 1.2, 0.64, 1);
}

.result--lightning .result__bar-fill {
  background: linear-gradient(90deg, #00e5a0, #00c484);
}

.result--solid .result__bar-fill {
  background: linear-gradient(90deg, #6c3bff, #a78bfa);
}

.result--slow .result__bar-fill {
  background: linear-gradient(90deg, #ffb450, #ff8c42);
}

.result__scale {
  display: flex;
  justify-content: space-between;
  font-size: 0.7rem;
  color: rgba(232, 234, 240, 0.25);
  font-family: 'JetBrains Mono', monospace;
  margin-bottom: 1.75rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.85rem 2rem;
  border: none;
  border-radius: 14px;
  font-family: inherit;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.2s ease, background 0.2s ease, border-color 0.2s ease;
}

.btn--secondary {
  color: #e8eaf0;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.12);
}

.btn--secondary:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: rgba(255, 255, 255, 0.2);
  transform: translateY(-1px);
}

.btn--secondary:active {
  transform: translateY(0);
}

@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
