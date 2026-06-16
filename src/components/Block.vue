<template>
  <div class="block-area">
    <div
      v-if="!isReady"
      class="block block--waiting"
      @click="handleEarlyClick"
    >
      <div class="block__pulse" aria-hidden="true"></div>
      <span class="block__label">Wait for it</span>
      <span class="block__hint">Don't click yet</span>
    </div>

    <div
      v-else
      class="block block--ready"
      @click="stopGame"
    >
      <div class="block__shine" aria-hidden="true"></div>
      <span class="block__timer">{{ score }}</span>
      <span class="block__unit">ms</span>
      <span class="block__cta">Click now!</span>
    </div>
  </div>
</template>

<script>
export default {
  props: ['delay'],
  emits: ['updateScore', 'tooEarly'],
  data() {
    return {
      isReady: false,
      score: 0,
      interval: null,
    };
  },
  mounted() {
    this.timeout = setTimeout(() => {
      this.isReady = true;
      this.startGame();
    }, this.delay);
  },
  beforeUnmount() {
    clearTimeout(this.timeout);
    clearInterval(this.interval);
  },
  methods: {
    startGame() {
      this.interval = setInterval(() => {
        this.score += 50;
      }, 50);
    },
    stopGame() {
      clearInterval(this.interval);
      this.$emit('updateScore', this.score);
    },
    handleEarlyClick() {
      clearTimeout(this.timeout);
      this.$emit('tooEarly');
    },
  },
};
</script>

<style scoped>
.block-area {
  width: 100%;
  animation: fadeUp 0.4s ease-out;
}

.block {
  position: relative;
  width: 100%;
  height: 220px;
  border-radius: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  overflow: hidden;
  user-select: none;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.block:active {
  transform: scale(0.98);
}

.block--waiting {
  background: linear-gradient(145deg, #1a1028, #12081c);
  border: 1px solid rgba(108, 59, 255, 0.35);
  box-shadow:
    0 0 0 1px rgba(108, 59, 255, 0.1),
    0 16px 48px rgba(0, 0, 0, 0.4);
}

.block__pulse {
  position: absolute;
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: rgba(108, 59, 255, 0.2);
  animation: pulse 2s ease-in-out infinite;
}

.block__label {
  position: relative;
  font-size: 1.5rem;
  font-weight: 700;
  color: rgba(232, 234, 240, 0.9);
  letter-spacing: -0.02em;
}

.block__hint {
  position: relative;
  margin-top: 0.4rem;
  font-size: 0.85rem;
  color: rgba(232, 234, 240, 0.4);
  font-weight: 500;
}

.block--ready {
  background: linear-gradient(145deg, #00c484, #00e5a0);
  border: 1px solid rgba(0, 229, 160, 0.6);
  box-shadow:
    0 0 0 1px rgba(0, 229, 160, 0.3),
    0 0 60px rgba(0, 229, 160, 0.35),
    0 16px 48px rgba(0, 0, 0, 0.3);
  animation: popIn 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.block__shine {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    105deg,
    transparent 40%,
    rgba(255, 255, 255, 0.15) 50%,
    transparent 60%
  );
  animation: shine 2.5s ease-in-out infinite;
}

.block__timer {
  position: relative;
  font-family: 'JetBrains Mono', monospace;
  font-size: 3.5rem;
  font-weight: 700;
  color: #07070f;
  line-height: 1;
  letter-spacing: -0.04em;
}

.block__unit {
  position: relative;
  font-family: 'JetBrains Mono', monospace;
  font-size: 1rem;
  font-weight: 500;
  color: rgba(7, 7, 15, 0.55);
  margin-top: 0.15rem;
}

.block__cta {
  position: relative;
  margin-top: 0.6rem;
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: rgba(7, 7, 15, 0.5);
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
    opacity: 0.6;
  }
  50% {
    transform: scale(1.6);
    opacity: 0;
  }
}

@keyframes popIn {
  from {
    opacity: 0;
    transform: scale(0.92);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes shine {
  0%, 100% {
    transform: translateX(-100%);
  }
  50% {
    transform: translateX(100%);
  }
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
