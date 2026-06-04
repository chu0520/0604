<template>
  <div class="panel">
    <section class="card">
      <h2>⏱️ 小組報告計時器</h2>
      <div class="preset-row">
        <button class="small secondary" @click="setPreset(180)">3 分</button>
        <button class="small secondary" @click="setPreset(300)">5 分</button>
        <button class="small secondary" @click="setPreset(600)">10 分</button>
        <input v-model.number="customSeconds" type="number" min="10" class="custom-input" />
        <button class="primary small" @click="setPreset(customSeconds)">設定秒數</button>
      </div>

      <div class="timer-display" :class="{ flash: timeLeft > 0 && timeLeft <= 10, 'is-running': running }" :style="{ '--timer-color': timerColor }">
        <p class="timer-label">剩餘時間</p>
        <p class="timer-digits" :style="{ color: timerColor }">{{ displayTime }}</p>
        <p v-if="timeLeft === 0" class="timer-done">時間到！</p>
      </div>

      <div style="display:flex; justify-content:center; gap:12px; margin-top:4px; flex-wrap:wrap;">
        <button class="primary" @click="toggleRunning">{{ running ? '⏸ 暫停' : '▶ 開始' }}</button>
        <button class="secondary" @click="resetTimer">↺ 重設</button>
      </div>
    </section>

    <section class="card">
      <h2>倒數提示</h2>
      <p style="color:var(--muted); margin:0; line-height:1.7;">
        當剩餘時間少於 10 秒時，數字會<span style="color:var(--warning);">閃爍</span>提醒。可用於小組簡報、發表或限時競賽。
      </p>
    </section>
  </div>
</template>

<script setup>
import { ref, computed, watchEffect, onUnmounted } from 'vue';

const defaultSeconds = ref(180);
const customSeconds = ref(180);
const timeLeft = ref(defaultSeconds.value);
const running = ref(false);
let timerId = null;

const displayTime = computed(() => {
  const minutes = Math.floor(timeLeft.value / 60).toString().padStart(2, '0');
  const seconds = (timeLeft.value % 60).toString().padStart(2, '0');
  return `${minutes}:${seconds}`;
});

const timerColor = computed(() => {
  if (timeLeft.value === 0) return '#f87171';
  if (timeLeft.value <= 10) return '#fbbf24';
  if (timeLeft.value <= 30) return '#fb923c';
  return 'var(--primary)';
});

let audioCtx = null;

const initAudio = () => {
  if (!audioCtx) {
    const AudioContext = window.AudioContext || window.webkitAudioContext;
    audioCtx = new AudioContext();
  }
  if (audioCtx.state === 'suspended') audioCtx.resume();
};

const playAlarmSound = () => {
  try {
    if (!audioCtx) initAudio();
    if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();

    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.connect(gain);
    gain.connect(audioCtx.destination);

    osc.type = 'square';
    osc.frequency.setValueAtTime(880, audioCtx.currentTime); // 較高頻的警報聲

    gain.gain.setValueAtTime(0, audioCtx.currentTime);
    // 播放 4 次短促的嗶聲
    for (let i = 0; i < 4; i++) {
      gain.gain.setValueAtTime(0.3, audioCtx.currentTime + i * 0.3);
      gain.gain.setValueAtTime(0, audioCtx.currentTime + i * 0.3 + 0.15);
    }

    osc.start(audioCtx.currentTime);
    osc.stop(audioCtx.currentTime + 1.5);
  } catch (e) {
    console.warn('鬧鐘音效播放失敗', e);
  }
};

const startTimer = () => {
  if (timerId !== null) return;
  running.value = true;
  timerId = window.setInterval(() => {
    if (timeLeft.value > 0) {
      timeLeft.value -= 1;
      if (timeLeft.value === 0) {
        playAlarmSound();
        stopTimer();
      }
    } else {
      stopTimer();
    }
  }, 1000);
};

const stopTimer = () => {
  running.value = false;
  if (timerId !== null) {
    clearInterval(timerId);
    timerId = null;
  }
};

const toggleRunning = () => {
  initAudio(); // 在使用者點擊按鈕的當下先喚醒音效引擎，避免被瀏覽器阻擋
  if (running.value) {
    stopTimer();
  } else {
    startTimer();
  }
};

const resetTimer = () => {
  stopTimer();
  timeLeft.value = defaultSeconds.value;
};

const setPreset = (seconds) => {
  if (!seconds || seconds <= 0) return;
  defaultSeconds.value = seconds;
  customSeconds.value = seconds;
  timeLeft.value = seconds;
};

watchEffect(() => {
  if (timeLeft.value === 0 && running.value) {
    running.value = false;
  }
});

onUnmounted(() => {
  if (timerId !== null) {
    clearInterval(timerId);
  }
});
</script>

<style scoped>
.preset-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  margin-bottom: 20px;
}

.custom-input {
  width: 110px !important;
}

.timer-display {
  position: relative;
  text-align: center;
  padding: 36px 20px 28px;
  background: var(--surface-2);
  border: 1px solid var(--border);
  border-radius: 16px;
  margin-bottom: 20px;
  overflow: hidden;
  z-index: 1;
}

.timer-display > * {
  position: relative;
  z-index: 2;
}

.timer-display.is-running {
  background: transparent;
  border-color: transparent;
}

.timer-display.is-running::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: conic-gradient(transparent 250deg, var(--timer-color) 360deg);
  animation: rotate-border 2s linear infinite;
  z-index: -2;
}

.timer-display.is-running::after {
  content: '';
  position: absolute;
  inset: 2px;
  background: var(--surface);
  border-radius: 14px;
  z-index: -1;
}

.timer-label {
  font-size: 0.8rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--muted);
  margin: 0 0 10px;
}

.timer-digits {
  font-family: 'Courier New', Courier, monospace;
  font-size: 5rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  margin: 0;
  transition: color 0.6s ease;
  line-height: 1;
}

.timer-done {
  margin: 14px 0 0;
  font-size: 1.5rem;
  font-weight: 800;
  color: var(--danger);
  letter-spacing: 0.05em;
  animation: pulse-scale 0.5s ease-in-out infinite alternate;
}

@keyframes pulse-scale {
  0% { transform: scale(1); text-shadow: 0 0 10px rgba(248, 113, 113, 0.4); }
  100% { transform: scale(1.3); text-shadow: 0 0 20px rgba(248, 113, 113, 0.9); }
}

@keyframes rotate-border {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
</style>
