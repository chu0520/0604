<template>
  <div class="panel split-layout">
    <!-- 左側：設定區 -->
    <section class="card">
      <h2>🎲 隨機抽籤機</h2>
      <div class="field-group">
        <label>輸入學生名單或組別（每行一筆）</label>
        <textarea v-model="rawList" placeholder="例如：小明&#10;小華&#10;小美"></textarea>
        <div class="result-row">
          <button class="primary" @click="loadList">匯入名單</button>
          <button class="secondary" @click="resetLottery">重設抽籤</button>
          <span class="status-chip">剩餘 {{ availableNames.length }} 人</span>
        </div>
      </div>
    </section>

    <section class="card">
      <h2>抽籤結果</h2>
      <div class="winner-card" :class="{ flash: isDrawing }">
        <p v-if="!currentName" class="empty-hint">按下「抽一名」開始</p>
        <template v-else>
          <div class="winner-emoji">🎉</div>
          <div class="winner-name">{{ currentName }}</div>
        </template>
      </div>
      <div style="display:flex; justify-content:center; margin-top:16px;">
        <button class="primary" @click="drawName" :disabled="availableNames.length === 0">抽一名</button>
      </div>

      <template v-if="pickedNames.length">
        <h3 style="margin-top:20px;">已抽中名單</h3>
        <div class="picked-list">
          <div v-for="(name, index) in pickedNames" :key="index" class="picked-item">
            <span class="picked-num">{{ index + 1 }}</span>
            <span>{{ name }}</span>
          </div>
        </div>
      </template>
    </section>
  </div>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue';

const rawList = ref('小明\n小華\n小美\n小強');
const names = ref([]);
const pickedNames = ref([]);
const currentName = ref('');
const isDrawing = ref(false);
const showConfetti = ref(false);
const floatingNames = ref([]);

let drawInterval = null;
let audioCtx = null;

const availableNames = computed(() => names.value.filter((name) => !pickedNames.value.includes(name)));

const initAudio = () => {
  if (!audioCtx) {
    const AudioContext = window.AudioContext || window.webkitAudioContext;
    audioCtx = new AudioContext();
  }
  if (audioCtx.state === 'suspended') {
    audioCtx.resume();
  }
};

const playTickSound = () => {
  if (!audioCtx) return;
  try {
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.type = 'sine';
    osc.frequency.setValueAtTime(800 + Math.random() * 400, audioCtx.currentTime);
    gain.gain.setValueAtTime(0.05, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.1);
    osc.start();
    osc.stop(audioCtx.currentTime + 0.1);
  } catch (e) {}
};

const playWinSound = () => {
  if (!audioCtx) return;
  try {
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.type = 'triangle';
    [523.25, 659.25, 783.99, 1046.50].forEach((freq, idx) => {
      osc.frequency.setValueAtTime(freq, audioCtx.currentTime + (idx * 0.1));
    });
    gain.gain.setValueAtTime(0.2, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 1.2);
    osc.start();
    osc.stop(audioCtx.currentTime + 1.2);
  } catch (e) {}
};

const loadList = () => {
  const parsed = rawList.value
    .split(/\r?\n/)
    .map((item) => item.trim())
    .filter(Boolean);
  names.value = Array.from(new Set(parsed));
  pickedNames.value = [];
  currentName.value = '';
};

const drawName = () => {
  if (availableNames.value.length === 0 || isDrawing.value) return;

  initAudio();

  isDrawing.value = true;
  showConfetti.value = false;
  currentName.value = '';
  floatingNames.value = [];

  let ticks = 0;
  const maxTicks = 18; // 動畫總共跑約 2.5 秒 (140ms * 18)

  drawInterval = setInterval(() => {
    playTickSound();
    
    // 每次產生 1 到 3 個隨機人名在框內跳動
    const numNames = Math.floor(Math.random() * 3) + 1;
    const newFloating = [];
    for(let i = 0; i < numNames; i++) {
      const randName = availableNames.value[Math.floor(Math.random() * availableNames.value.length)];
      newFloating.push({
        id: Date.now() + i,
        text: randName,
        x: 10 + Math.random() * 80, // X 軸 10% ~ 90%
        y: 10 + Math.random() * 80  // Y 軸 10% ~ 90%
      });
    }
    floatingNames.value = newFloating;

    ticks++;
    if (ticks >= maxTicks) {
      clearInterval(drawInterval);
      finishDraw();
    }
  }, 140);
};

const finishDraw = () => {
  floatingNames.value = [];
  const index = Math.floor(Math.random() * availableNames.value.length);
  currentName.value = availableNames.value[index];
  pickedNames.value.push(currentName.value);
  
  isDrawing.value = false;
  showConfetti.value = true;
  playWinSound();
  
  setTimeout(() => {
    showConfetti.value = false;
  }, 3500); // 3.5 秒後隱藏彩帶
};

const resetLottery = () => {
  pickedNames.value = [];
  currentName.value = '';
  showConfetti.value = false;
};

const getConfettiStyle = () => {
  const colors = ['#f44336', '#e91e63', '#9c27b0', '#673ab7', '#3f51b5', '#2196f3', '#03a9f4', '#00bcd4', '#009688', '#4caf50', '#8bc34a', '#ffeb3b', '#ffc107', '#ff9800'];
  return {
    '--x-end': `${Math.random() * 3000 - 1500}px`,
    '--y-end': `${Math.random() * 2000 + 500}px`,
    '--rz-end': `${Math.random() * 1080}deg`,
    '--ry-end': `${Math.random() * 1080}deg`,
    'background-color': colors[Math.floor(Math.random() * colors.length)],
    'animation-delay': `${Math.random() * 0.15}s`,
    'animation-duration': `${1.5 + Math.random() * 2}s`,
    'width': `${Math.random() * 10 + 8}px`,
    'height': `${Math.random() * 20 + 12}px`,
  };
};

onUnmounted(() => {
  if (drawInterval) clearInterval(drawInterval);
});

loadList();
</script>

<style scoped>
.split-layout {
  grid-template-columns: 1fr 1.2fr;
  align-items: start;
}

@media (max-width: 800px) {
  .split-layout {
    grid-template-columns: 1fr;
  }
}

.winner-card {
  text-align: center;
  padding: 0;
  min-height: 130px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: var(--surface-2);
  border: 1px solid var(--border);
  border-radius: 16px;
  gap: 8px;
  position: relative;
  overflow: hidden;
  transition: background 0.3s;
}

.winner-card.is-drawing {
  background: var(--surface);
  box-shadow: inset 0 0 20px var(--tab-active-border);
}

.winner-emoji {
  font-size: 2rem;
  line-height: 1;
}

.winner-name {
  font-size: 2.4rem;
  font-weight: 800;
  color: var(--primary);
  letter-spacing: -0.02em;
  text-shadow: 0 0 20px var(--tab-active-bg);
}

.floating-container {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  pointer-events: none;
  border-radius: inherit;
}

.floating-name {
  position: absolute;
  transform: translate(-50%, -50%);
  font-size: 1.8rem;
  font-weight: 800;
  color: rgba(255, 255, 255, 0.9);
  text-shadow: 0 0 15px var(--primary);
  white-space: nowrap;
  animation: pop-fade 0.15s ease-out forwards;
}

@keyframes pop-fade {
  0% { opacity: 0; transform: translate(-50%, -50%) scale(0.5); }
  50% { opacity: 1; transform: translate(-50%, -50%) scale(1.3); }
  100% { opacity: 0; transform: translate(-50%, -50%) scale(1.1); }
}

.pop-in {
  animation: final-pop 0.7s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
}

@keyframes final-pop {
  0% { transform: scale(0.2); opacity: 0; }
  60% { transform: scale(1.2); opacity: 1; }
  100% { transform: scale(1); opacity: 1; }
}

.empty-hint {
  color: var(--muted);
  font-size: 0.95rem;
  margin: 0;
}

.picked-section {
  max-height: 300px;
  overflow-y: auto;
  padding-right: 8px;
}

.picked-section::-webkit-scrollbar {
  width: 6px;
}
.picked-section::-webkit-scrollbar-thumb {
  background: rgba(148, 163, 184, 0.3);
  border-radius: 4px;
}

.picked-list {
  display: grid;
  gap: 8px;
  margin-top: 8px;
}

.picked-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 14px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 12px;
  font-size: 0.95rem;
}

.picked-num {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 26px;
  border-radius: 50%;
  background: var(--tab-active-bg);
  color: var(--primary);
  font-size: 0.8rem;
  font-weight: 700;
  flex-shrink: 0;
}

/* 彩帶特效 */
.confetti-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  pointer-events: none;
  z-index: 9999;
  overflow: hidden;
}

.confetti-piece {
  position: absolute;
  background: var(--bg);
  top: 40%;
  left: 50%;
  opacity: 0;
  animation: confetti-fall ease-out forwards;
}

@keyframes confetti-fall {
  0% { transform: translate(0, 0) scale(0.5) rotateZ(0) rotateY(0); opacity: 1; }
  10% { opacity: 1; }
  100% { transform: translate(var(--x-end), var(--y-end)) scale(1.2) rotateZ(var(--rz-end)) rotateY(var(--ry-end)); opacity: 0; }
}
</style>
