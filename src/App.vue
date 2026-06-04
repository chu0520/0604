<template>
  <div v-if="!isStudentView" class="app-shell">
    <header class="top-header">
      <div class="title-area">
        <h1>互動式課堂管理平台</h1>
        <p>413730242 朱玉萍</p>
      </div>
      <div class="action-area">
        <div class="header-buttons">
          <a href="https://www.et.tku.edu.tw/" target="_blank" rel="noopener noreferrer" style="text-decoration: none;">
            <button class="secondary small" style="margin-bottom: 0;">教育科技</button>
          </a>
          <button class="secondary small theme-toggle-btn" @click="toggleTheme" style="margin-bottom: 0;">
            {{ isDarkMode ? '☀️ 日間模式' : '🌙 夜間模式' }}
          </button>
        </div>
        <div class="current-time">{{ currentTime }}</div>
      </div>
    </header>

    <nav class="tool-tabs">
      <button
        v-for="tab in tabs"
        :key="tab.id"
        :class="{ active: activeTab === tab.id }"
        @click="activeTab = tab.id"
      >
        {{ tab.label }}
      </button>
    </nav>

    <main>
      <transition name="fade" mode="out-in">
        <component :is="activeComponent" :key="activeTab" />
      </transition>
    </main>

    <footer>
      <p>Vue 3 + Vite 範例專案 | 可延伸為即時互動課堂平台</p>
    </footer>
  </div>
  <StudentVote v-else />
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import LotteryTool from './components/LotteryTool.vue';
import ScoreboardTool from './components/ScoreboardTool.vue';
import TimerTool from './components/TimerTool.vue';
import ExamTool from './components/ExamTool.vue';
import DrawingBoardTool from './components/DrawingBoardTool.vue';
import LiveQATool from './components/LiveQATool.vue';
import StudentVote from './components/StudentVote.vue';

const activeTab = ref('lottery');
const tabs = [
  { id: 'lottery', label: '🎲 抽籤機' },
  { id: 'scoreboard', label: '🏆 小組計分' },
  { id: 'timer', label: '⏱️ 報告計時' },
  { id: 'exam', label: '📝 數位測驗' },
  { id: 'drawing', label: '🎨 互動畫板' },
  { id: 'liveQA', label: '🙋 即時問答' }
];

const componentMap = {
  lottery: LotteryTool,
  scoreboard: ScoreboardTool,
  timer: TimerTool,
  exam: ExamTool,
  drawing: DrawingBoardTool,
  liveQA: LiveQATool
};

const activeComponent = computed(() => componentMap[activeTab.value]);

const isStudentView = ref(false);

const isDarkMode = ref(localStorage.getItem('theme') === 'dark');

const toggleTheme = () => {
  isDarkMode.value = !isDarkMode.value;
  localStorage.setItem('theme', isDarkMode.value ? 'dark' : 'light');
  applyTheme();
};

const applyTheme = () => {
  if (isDarkMode.value) {
    document.documentElement.classList.add('dark-theme');
  } else {
    document.documentElement.classList.remove('dark-theme');
  }
};

const checkRoute = () => {
  isStudentView.value = window.location.hash === '#student-vote';
};

const currentTime = ref('');
let timeInterval;

const updateTime = () => {
  const now = new Date();
  currentTime.value = now.toLocaleString('zh-TW', { hour12: false });
};

onMounted(() => {
  window.addEventListener('hashchange', checkRoute);
  checkRoute();
  applyTheme(); // Apply theme on mount
  updateTime();
  timeInterval = setInterval(updateTime, 1000);
});

onUnmounted(() => {
  window.removeEventListener('hashchange', checkRoute);
  clearInterval(timeInterval);
});
</script>

<style scoped>
.top-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 8px;
  text-align: left;
  padding: 0;
}
.title-area h1 {
  margin: 0;
  font-size: clamp(1.5rem, 3vw, 2.2rem);
  font-weight: 800;
  letter-spacing: -0.02em;
  background: var(--header-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.title-area p {
  margin: 6px 0 0 0;
  color: var(--muted);
  font-size: 0.95rem;
}
.action-area {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 8px;
}
.header-buttons {
  display: flex;
  gap: 8px;
}
.current-time {
  color: var(--muted);
  font-size: 0.95rem;
  font-family: monospace;
}
</style>
