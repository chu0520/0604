<template>
  <div class="student-vote-shell">
    <div v-if="!currentQuestion.question" class="waiting-card">
      <h2>等待老師發布問題...</h2>
      <p>請稍候，老師發布問題後這裡會自動顯示選項。</p>
    </div>

    <div v-else class="voting-card">
      <div v-if="timeRemaining !== null && !voted" class="timer-badge" :class="{ 'warning': timeRemaining <= 5 }">
        ⏳ 剩餘時間：{{ timeRemaining }} 秒
      </div>
      <h2 class="question-title">{{ currentQuestion.question }}</h2>

      <!-- 時間到 -->
      <div v-if="isTimeUp && !voted" class="time-up-feedback">
        <h3>⏳ 時間到！</h3>
        <p>作答時間已結束，請看老師螢幕上的結果。</p>
      </div>

      <!-- 記名模式輸入畫面 -->
      <div v-else-if="currentQuestion.requireName && !nameSubmitted" class="name-entry">
        <h3>請輸入你的名字</h3>
        <input v-model="studentName" type="text" placeholder="你的姓名或座號" @keyup.enter="submitName" />
        <button class="primary" @click="submitName" :disabled="!studentName.trim()">進入問答</button>
      </div>

      <!-- 選項畫面 -->
      <div v-else-if="!voted" class="options-grid">
        <button
          v-for="(option, index) in currentQuestion.options"
          :key="index"
          class="vote-btn"
          @click="submitVote(index)"
        >
          <span class="opt-index">{{ String.fromCharCode(65 + index) }}</span>
          {{ option.label }}
        </button>
      </div>
      <div v-else class="voted-feedback">
        <h3>✓ 感謝你的作答！</h3>
        <p>你的答案已成功送出，請留意老師螢幕上的即時結果。</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const QA_STORAGE_KEY = 'vue-live-qa-data';

const currentQuestion = ref({});
const voted = ref(false);

const studentName = ref('');
const nameSubmitted = ref(false);
const timeRemaining = ref(null);
const isTimeUp = ref(false);
let pollInterval = null;

const loadQuestion = () => {
  try {
    const data = JSON.parse(localStorage.getItem(QA_STORAGE_KEY));
    if (data && data.questionId) {
      // 如果問題 ID 不同，重設投票狀態
      if (currentQuestion.value.questionId !== data.questionId) {
        voted.value = false;
        nameSubmitted.value = false;
        studentName.value = '';
      }
      currentQuestion.value = data;

      if (data.endTime) {
        const left = Math.max(0, Math.ceil((data.endTime - Date.now()) / 1000));
        timeRemaining.value = left;
        isTimeUp.value = left === 0;
      } else {
        timeRemaining.value = null;
        isTimeUp.value = false;
      }
    } else {
      currentQuestion.value = {};
      voted.value = false;
      isTimeUp.value = false;
    }
  } catch (e) {
    currentQuestion.value = {};
  }
};

const submitName = () => {
  if (studentName.value.trim()) nameSubmitted.value = true;
};

const submitVote = (index) => {
  if (voted.value || isTimeUp.value) return;
  const data = JSON.parse(localStorage.getItem(QA_STORAGE_KEY));
  if (data && data.options[index]) {
    data.options[index].votes++;
    if (!data.voters) data.voters = [];
    data.voters.push({ name: currentQuestion.value.requireName ? studentName.value : '匿名', option: index });
    localStorage.setItem(QA_STORAGE_KEY, JSON.stringify(data));
    voted.value = true;
  }
};

onMounted(() => {
  loadQuestion();
  // 每秒輪詢一次 localStorage 的變化
  pollInterval = setInterval(loadQuestion, 1000);
});

onUnmounted(() => {
  clearInterval(pollInterval);
});
</script>

<style scoped>
.student-vote-shell {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 80vh;
  padding: 20px;
}
.waiting-card, .voting-card {
  width: 100%;
  max-width: 500px;
  background: var(--surface);
  border: 1px solid var(--border); /* Use var for border */
  border-radius: 20px;
  padding: 32px;
  text-align: center;
}
.question-title {
  font-size: 1.8rem;
  margin-bottom: 24px;
}
.timer-badge {
  display: inline-block;
  padding: 6px 12px;
  background: var(--tab-active-bg);
  color: var(--primary);
  border: 1px solid var(--tab-active-border);
  border-radius: 999px;
  font-weight: bold;
  margin-bottom: 16px;
}
.timer-badge.warning {
  color: #f87171;
  background: rgba(248, 113, 113, 0.1);
  border-color: rgba(248, 113, 113, 0.3);
}
.name-entry {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.name-entry input {
  text-align: center;
  margin-bottom: 8px;
}
.options-grid {
  display: grid;
  gap: 12px;
}
.vote-btn {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 1.2rem;
  padding: 16px;
  border-radius: 12px; /* Use var for border-radius */
  background: var(--btn-secondary-bg);
  color: var(--text);
  border: var(--btn-secondary-border);
  font-weight: 700;
  box-shadow: var(--btn-secondary-shadow);
  transition: all 0.1s cubic-bezier(0.4, 0, 0.2, 1);
  margin-bottom: 5px;
}
.vote-btn:hover {
  transform: translateY(-2px);
  box-shadow: var(--btn-secondary-shadow-hover);
  background: var(--btn-secondary-bg-hover);
}
.vote-btn:active {
  transform: translateY(5px);
  box-shadow: var(--btn-secondary-shadow-active);
}
.voted-feedback, .time-up-feedback {
  color: var(--success);
}
.time-up-feedback { color: var(--danger); }
</style>