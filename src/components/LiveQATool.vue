<template>
  <div class="panel">
    <section class="card">
      <!-- QR Code 彈窗 -->
      <div v-if="showQRCode" class="modal-overlay" @click="showQRCode = false">
        <div class="modal-content" @click.stop>
          <h3>讓學生掃描 QR Code 加入問答</h3>
          <img v-if="studentVoteUrl" :src="'https://api.qrserver.com/v1/create-qr-code/?size=256x256&data=' + encodeURIComponent(studentVoteUrl)" alt="QR Code" class="qr-image" />
          <p>或分享此連結：<a :href="studentVoteUrl" target="_blank">{{ studentVoteUrl }}</a></p>
          <button class="secondary" @click="showQRCode = false">關閉</button>
        </div>
      </div>

      <h2>🙋 即時問答</h2>
      
      <!-- 設定模式 -->
      <div v-if="state === 'setup'" class="setup-container">
        <div class="field-group">
          <label>請輸入問題 (選填)</label>
          <input v-model="question" type="text" placeholder="例如：今天課堂上提到的最重要概念是？" />
        </div>
        
        <div class="field-group" style="margin-top:12px;">
          <label>選擇選項類型</label>
          <div class="type-buttons">
            <button class="secondary" :class="{ 'active-type': optionType === 'abcd' }" @click="setOptionType('abcd')">A / B / C / D</button>
            <button class="secondary" :class="{ 'active-type': optionType === 'tf' }" @click="setOptionType('tf')">⭕ / ❌</button>
            <button class="secondary" :class="{ 'active-type': optionType === 'custom' }" @click="setOptionType('custom')">自訂選項</button>
          </div>
        </div>

        <transition name="fade">
          <div v-if="optionType === 'custom'" class="field-group" style="margin-top:12px;">
            <label>自訂選項 (使用逗號分隔)</label>
            <input v-model="customOptionsText" type="text" placeholder="例如：選項一, 選項二, 選項三" />
          </div>
        </transition>

        <div style="display: flex; gap: 16px; margin-top: 12px; flex-wrap: wrap;">
          <div class="field-group" style="flex: 1; min-width: 150px;">
            <label>作答時間</label>
            <select v-model.number="timeLimit">
              <option value="0">無限制</option>
              <option value="10">10 秒</option>
              <option value="30">30 秒</option>
              <option value="60">1 分鐘</option>
              <option value="120">2 分鐘</option>
            </select>
          </div>
          <div class="field-group" style="flex: 1; min-width: 150px;">
            <label>作答身份</label>
            <select v-model="requireName">
              <option :value="false">🕵️ 匿名作答</option>
              <option :value="true">📝 記名作答</option>
            </select>
          </div>
        </div>

        <div style="margin-top:24px; text-align:center;">
          <button class="primary" style="font-size: 1.1rem; padding: 12px 32px; box-shadow: 0 0 20px rgba(56, 189, 248, 0.4);" @click="startQA">▶ 開始問答</button>
        </div>
      </div>

      <!-- 進行模式 / 結果模式 -->
      <div v-else class="qa-container">
        <h3 class="qa-title">{{ question || '即時問答進行中...' }}</h3>
        <div v-if="timeRemaining !== null && state === 'active'" class="qa-timer" :class="{ 'warning': timeRemaining <= 5 }">
          ⏳ 剩餘時間：{{ timeRemaining }} 秒
        </div>
        
        <div class="options-grid">
          <div v-for="(opt, index) in options" :key="index" class="option-card" :class="{ 'is-winner': state === 'result' && isWinner(opt) }" @click="vote(index, $event)">
            
            <div class="option-content">
              <div class="option-label">
                <span class="opt-index">{{ String.fromCharCode(65 + index) }}</span>
                {{ opt.label }}
              </div>
              <div class="option-stats">
                <span class="votes">{{ opt.votes }} 票</span>
                <span class="percentage">{{ getPercentage(opt.votes) }}%</span>
              </div>
            </div>

            <div class="option-bar-bg">
              <div class="option-bar-fill" :style="{ width: getPercentage(opt.votes) + '%', backgroundColor: colors[index % colors.length] }"></div>
            </div>
            
            <!-- 顯示投票者名單 (如果是記名作答且在結算模式) -->
            <div v-if="state === 'result' && requireName && getVotersForOption(index).length" class="voters-list">
              👤 {{ getVotersForOption(index).join(', ') }}
            </div>

            <!-- 投票特效 +1 -->
            <transition-group name="float-up">
              <span v-for="effect in activeEffects[index]" :key="effect.id" class="vote-effect" :style="{ left: effect.x + 'px', top: effect.y + 'px' }">+1</span>
            </transition-group>
          </div>
        </div>

        <div class="controls-row">
          <button class="secondary" @click="generateQRCode">顯示 QR Code</button>
          <button v-if="state === 'active'" class="danger" @click="endQA" style="margin-left: auto;">結束問答結算</button>
          <button v-if="state === 'result'" class="primary" @click="resetQA">重新出題</button>
          <div class="total-votes-badge">總投票數：<span>{{ totalVotes }}</span></div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';

const QA_STORAGE_KEY = 'vue-live-qa-data';

const state = ref('setup'); // 'setup', 'active', 'result'
const question = ref('');
const optionType = ref('abcd');
const customOptionsText = ref('');

const timeLimit = ref(0);
const requireName = ref(false);
const timeRemaining = ref(null);

const showQRCode = ref(false);
const studentVoteUrl = ref('');

const options = ref([]);
const activeEffects = ref({});
const colors = ['#38bdf8', '#4ade80', '#fbbf24', '#f87171', '#c084fc', '#f472b6'];
const votersList = ref([]);
let audioCtx = null;
let pollInterval = null;

const initAudio = () => {
  if (!audioCtx) {
    const AudioContext = window.AudioContext || window.webkitAudioContext;
    audioCtx = new AudioContext();
  }
  if (audioCtx.state === 'suspended') audioCtx.resume();
};

const playVoteSound = () => {
  if (!audioCtx) return;
  try {
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.type = 'sine';
    osc.frequency.setValueAtTime(600 + Math.random() * 200, audioCtx.currentTime);
    gain.gain.setValueAtTime(0.1, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.15);
    osc.start();
    osc.stop(audioCtx.currentTime + 0.15);
  } catch (e) {}
};

const setOptionType = (type) => {
  optionType.value = type;
};

const generateQRCode = () => {
  // 學生頁面的路徑，這裡我們用 hash route
  studentVoteUrl.value = `${window.location.origin}${window.location.pathname}#student-vote`;
  showQRCode.value = true;
};

const publishToLocalStorage = () => {
  const endTime = timeLimit.value > 0 ? Date.now() + timeLimit.value * 1000 : null;
  const dataToPublish = {
    questionId: Date.now(), // 每次發布都產生新 ID
    question: question.value,
    options: options.value,
    requireName: requireName.value,
    endTime: endTime,
    voters: [] // 記錄投票者資訊
  };
  localStorage.setItem(QA_STORAGE_KEY, JSON.stringify(dataToPublish));
};

const startQA = () => {
  initAudio();
  let labels = [];
  if (optionType.value === 'abcd') {
    labels = ['選項 A', '選項 B', '選項 C', '選項 D'];
  } else if (optionType.value === 'tf') {
    labels = ['⭕ 是 (True)', '❌ 否 (False)'];
  } else {
    labels = customOptionsText.value.split(',').map(s => s.trim()).filter(Boolean);
    if (labels.length === 0) labels = ['自訂選項 1', '自訂選項 2'];
  }

  options.value = labels.map(label => ({ label, votes: 0 }));
  labels.forEach((_, i) => activeEffects.value[i] = []);
  state.value = 'active';
  publishToLocalStorage();
  votersList.value = [];

  // 開始輪詢讀取學生投票結果
  if (!pollInterval) pollInterval = setInterval(syncVotesFromStorage, 1000);
};

const vote = (index, event) => {
  if (state.value !== 'active') return;
  initAudio();
  options.value[index].votes++;
  playVoteSound();

  // 添加浮動特效
  if (event) {
    const rect = event.currentTarget.getBoundingClientRect();
    const x = event.clientX - rect.left;
    const y = event.clientY - rect.top;
    const effectId = Date.now() + Math.random();
    
    activeEffects.value[index].push({ id: effectId, x, y });
    setTimeout(() => {
      activeEffects.value[index] = activeEffects.value[index].filter(e => e.id !== effectId);
    }, 800);
  }
};

const endQA = () => {
  state.value = 'result';
  // 停止輪詢
  if (pollInterval) {
    clearInterval(pollInterval);
    pollInterval = null;
  }
};

const resetQA = () => {
  state.value = 'setup';
  question.value = '';
  customOptionsText.value = '';
  options.value = [];
  localStorage.removeItem(QA_STORAGE_KEY);
};

const syncVotesFromStorage = () => {
  const data = JSON.parse(localStorage.getItem(QA_STORAGE_KEY));
  if (data && data.options) {
    // 只更新票數，避免畫面閃爍
    options.value.forEach((opt, i) => opt.votes = data.options[i]?.votes || 0);
    votersList.value = data.voters || [];

    if (data.endTime) {
      const left = Math.max(0, Math.ceil((data.endTime - Date.now()) / 1000));
      timeRemaining.value = left;
      // 時間到自動結束問答
      if (left === 0 && state.value === 'active') endQA();
    } else {
      timeRemaining.value = null;
    }
  }
};

const totalVotes = computed(() => {
  return options.value.reduce((sum, opt) => sum + opt.votes, 0);
});

const getPercentage = (votes) => {
  if (totalVotes.value === 0) return 0;
  return Math.round((votes / totalVotes.value) * 100);
};

const isWinner = (opt) => {
  if (totalVotes.value === 0) return false;
  const maxVotes = Math.max(...options.value.map(o => o.votes));
  return opt.votes === maxVotes && maxVotes > 0;
};

const getVotersForOption = (index) => {
  return votersList.value.filter(v => v.option === index).map(v => v.name);
};

onMounted(() => {
  // 頁面載入時清除舊資料
  localStorage.removeItem(QA_STORAGE_KEY);
});

onUnmounted(() => {
  if (pollInterval) {
    clearInterval(pollInterval);
  }
});
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0,0,0,0.7);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
}
.modal-content {
  background: var(--surface-2);
  padding: 24px 32px;
  border-radius: 16px;
  text-align: center;
  border: 1px solid var(--border);
}
.qr-image {
  border: 4px solid #fff;
  border-radius: 8px;
  width: 256px;
  height: 256px;
}
.modal-content p {
  margin: 16px 0;
  color: var(--muted);
}

.setup-container {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 10px 0;
}

.type-buttons {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.active-type {
  background: var(--tab-active-bg) !important;
  border-color: var(--tab-active-border) !important;
  color: var(--primary) !important;
}

.qa-title {
  text-align: center;
  font-size: 1.8rem;
  margin-bottom: 24px;
  color: var(--text);
  font-weight: 800;
}

.qa-timer {
  text-align: center;
  font-size: 1.2rem;
  font-weight: bold;
  color: var(--primary);
  margin-bottom: 16px;
}
.qa-timer.warning {
  color: #f87171;
  animation: pulse-scale 0.5s infinite alternate;
}
@keyframes pulse-scale { from { transform: scale(1); } to { transform: scale(1.05); } }

.options-grid {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.option-card {
  background: var(--surface-2);
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 16px 20px;
  cursor: pointer;
  transition: transform 0.15s, box-shadow 0.15s, border-color 0.15s;
  position: relative;
  overflow: hidden;
  user-select: none;
}

.option-card:active {
  transform: scale(0.98);
}

.option-card:hover {
  border-color: rgba(56, 189, 248, 0.4);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.option-card.is-winner {
  border-color: #fbbf24;
  box-shadow: 0 0 20px rgba(251, 191, 36, 0.3);
  background: rgba(251, 191, 36, 0.05);
}

.option-card.is-winner::before {
  content: '👑 最高票';
  position: absolute;
  top: -20px;
  right: -30px;
  background: #fbbf24;
  color: #000;
  font-size: 0.75rem;
  font-weight: bold;
  padding: 24px 30px 4px;
  transform: rotate(45deg);
  z-index: 10;
}

.option-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  position: relative;
  z-index: 2;
}

.option-label {
  font-size: 1.2rem;
  font-weight: 700;
  display: flex;
  align-items: center;
  gap: 12px;
}

.opt-index {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  background: rgba(255,255,255,0.1);
  border-radius: 8px;
  font-size: 0.9rem;
  color: var(--muted);
}

.option-stats {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
}

.votes {
  font-size: 1.1rem;
  font-weight: bold;
}

.percentage {
  font-size: 0.85rem;
  color: var(--muted);
}

.option-bar-bg {
  background: var(--border);
  height: 8px;
  border-radius: 4px;
  overflow: hidden;
  position: relative;
  z-index: 2;
}

.option-bar-fill {
  height: 100%;
  width: 0;
  transition: width 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.voters-list {
  margin-top: 12px;
  font-size: 0.9rem;
  color: var(--text);
  background: rgba(255, 255, 255, 0.05);
  padding: 8px 12px;
  border-radius: 8px;
}

.vote-effect {
  position: absolute;
  font-size: 1.5rem;
  font-weight: 900;
  color: #4ade80;
  text-shadow: 0 2px 8px rgba(0,0,0,0.5);
  pointer-events: none;
  z-index: 10;
}

.float-up-enter-active {
  animation: float-up-anim 0.8s ease-out forwards;
}

@keyframes float-up-anim {
  0% { opacity: 1; transform: translate(-50%, -50%) scale(0.5); }
  50% { opacity: 1; transform: translate(-50%, -80px) scale(1.2); }
  100% { opacity: 0; transform: translate(-50%, -120px) scale(1); }
}

.controls-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 32px;
  padding-top: 20px;
  border-top: 1px solid var(--border);
}

.total-votes-badge {
  background: var(--tab-active-bg);
  border: 1px solid var(--tab-active-border);
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 0.95rem;
  color: var(--muted);
}

.total-votes-badge span {
  font-weight: bold;
  font-size: 1.2rem;
  color: var(--primary);
  margin-left: 6px;
}
</style>