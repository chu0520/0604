<template>
  <div class="panel">
    <section class="card">
      <h2>🏆 小組競賽記分板</h2>
      <div class="field-group">
        <label>新增組別名稱</label>
        <div style="display:grid; grid-template-columns: 1fr auto auto auto; gap:12px;">
          <input v-model="newTeam" placeholder="例如：紅隊" @keyup.enter="addTeam" />
          <button class="primary" @click="addTeam">新增組別</button>
          <button class="secondary" @click="removeTeamByName">刪除組別</button>
          <button class="danger" style="padding: 11px 22px; font-size: 0.95rem; border-radius: 12px;" @click="clearAllTeams">刪除全部</button>
        </div>
      </div>

      <div v-if="teams.length" class="list-grid" style="margin-top:16px;">
        <div v-for="(team, index) in sortedTeams" :key="team.id" class="team-card" :style="{ zIndex: activeEffects[team.id] ? 99 : 1 }">
          <button class="delete-btn" @click="removeTeam(team.id)" title="刪除">×</button>

          <transition name="effect-pop">
            <div v-if="activeEffects[team.id]" class="score-effect" :class="`effect-${activeEffects[team.id]}`">
              <span v-if="activeEffects[team.id] === 'plus1'">WOW!</span>
              <span v-if="activeEffects[team.id] === 'plus5'">GOOD 👍</span>
              <span v-if="activeEffects[team.id] === 'minus1'">Oh...</span>
            </div>
          </transition>

          <div class="team-info">
            <div class="team-avatar">{{ getAvatar(team.id) }}</div>
            <strong class="team-name">{{ team.name }}</strong>
            <span :class="['rank-tag', rankClass(index)]">#{{ index + 1 }}</span>
          </div>

          <div class="score-display">
            <div class="score-circle">{{ team.score }}</div>
          </div>

          <div class="team-actions">
            <button class="score-btn minus" @click="changeScore(team.id, -1)">-1</button>
            <button class="score-btn plus" @click="changeScore(team.id, 1)">+1</button>
            <button class="score-btn plus-five" @click="changeScore(team.id, 5)">+5</button>
          </div>
        </div>
      </div>

      <div v-else class="card" style="margin-top:16px; text-align:center; padding:32px;">
        <p style="color:var(--muted); margin:0;">尚無小組，請先新增組別名稱</p>
      </div>
    </section>

    <section class="card">
      <h2>目前排名</h2>
      <div class="ranking-list">
        <div v-for="(team, index) in sortedTeams" :key="team.id" :class="['ranking-item', index === 0 ? 'ranking-top' : '']">
          <span :class="['rank-badge', rankClass(index)]">{{ index + 1 }}</span>
          <span class="ranking-name">{{ team.name }}</span>
          <span class="ranking-score">{{ team.score }} 分</span>
        </div>
      </div>
    </section>

    <div class="fullscreen-confetti-layer">
      <template v-for="(effect, teamId) in activeEffects" :key="teamId">
        <div v-if="effect === 'plus1' || effect === 'plus5'" class="confetti-container">
          <div v-for="i in 150" :key="`${teamId}-${i}`" class="confetti-piece" :style="getConfettiStyle()"></div>
        </div>
      </template>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watchEffect, nextTick } from 'vue';

const newTeam = ref('紅隊');
const teams = ref([
  { id: 1, name: '紅隊', score: 0 },
  { id: 2, name: '藍隊', score: 0 }
]);
const activeEffects = ref({});
const effectTimeouts = {};

let nextId = 3;

const avatars = ['🦊', '🐰', '🐯', '🐶', '🐻', '🐼', '🐨', '🦁', '🐮', '🐷', '🐸', '🐵', '🦉', '🐺', '🦄'];
const getAvatar = (id) => avatars[(id - 1) % avatars.length];

const sortedTeams = computed(() => {
  return [...teams.value].sort((a, b) => b.score - a.score || a.name.localeCompare(b.name));
});

const rankClass = (index) => {
  if (index === 0) return 'rank-1';
  if (index === 1) return 'rank-2';
  if (index === 2) return 'rank-3';
  return 'rank-n';
};

const addTeam = () => {
  const name = newTeam.value.trim();
  if (!name) return;
  teams.value.push({ id: nextId++, name, score: 0 });
  newTeam.value = '';
};

const removeTeamByName = () => {
  const name = newTeam.value.trim();
  if (!name) {
    alert('請輸入要刪除的組別名稱！');
    return;
  }
  teams.value = teams.value.filter((item) => item.name !== name);
  newTeam.value = '';
};

const clearAllTeams = () => {
  if (confirm('確定要刪除所有的組別嗎？')) {
    teams.value = [];
  }
};

const playSound = (effectType) => {
  try {
    const AudioContext = window.AudioContext || window.webkitAudioContext;
    if (!AudioContext) return;
    const ctx = new AudioContext();
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.connect(gain);
    gain.connect(ctx.destination);
    gain.gain.setValueAtTime(0.15, ctx.currentTime);

    switch (effectType) {
      case 'plus1':
        osc.type = 'sine';
        osc.frequency.setValueAtTime(600, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.5);
        break;
      case 'plus5':
        osc.type = 'triangle';
        [880, 1046.5, 1318.51].forEach((freq, idx) => {
          osc.frequency.setValueAtTime(freq, ctx.currentTime + (idx * 0.08));
        });
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.7);
        break;
      case 'minus1':
        osc.type = 'square';
        osc.frequency.setValueAtTime(300, ctx.currentTime);
        osc.frequency.linearRampToValueAtTime(150, ctx.currentTime + 0.4);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.6);
        break;
    }
    osc.start();
    osc.stop(ctx.currentTime + 1);
  } catch (e) {
    console.warn('音效播放失敗', e);
  }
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

const changeScore = (teamId, delta) => {
  const team = teams.value.find((item) => item.id === teamId);
  if (!team) return;

  team.score = Math.max(0, team.score + delta);

  const effectType = delta === 1 ? 'plus1' : delta === 5 ? 'plus5' : delta < 0 ? 'minus1' : '';
  if (effectType) {
    playSound(effectType);
    if (activeEffects.value[teamId]) delete activeEffects.value[teamId];
    if (effectTimeouts[teamId]) clearTimeout(effectTimeouts[teamId]);
    nextTick(() => {
      activeEffects.value[teamId] = effectType;
      effectTimeouts[teamId] = setTimeout(() => delete activeEffects.value[teamId], 1500);
    });
  }
};

const removeTeam = (teamId) => {
  teams.value = teams.value.filter((item) => item.id !== teamId);
};

const STORAGE_KEY = 'vue-classroom-scoreboard';

watchEffect(() => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(teams.value));
});

try {
  const saved = localStorage.getItem(STORAGE_KEY);
  if (saved) {
    teams.value = JSON.parse(saved);
    nextId = teams.value.reduce((max, item) => Math.max(max, item.id), 0) + 1;
  }
} catch (error) {
  console.warn('載入記分板儲存資料失敗', error);
}
</script>

<style scoped>
.list-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
}

.team-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
  gap: 16px;
  padding: 24px 20px;
  background: var(--surface-2);
  border: 1px solid var(--border);
  border-radius: 16px;
  transition: transform 0.2s, box-shadow 0.2s;
}

.team-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.25);
  border-color: rgba(56, 189, 248, 0.3);
}

.delete-btn {
  position: absolute;
  top: 10px;
  right: 10px;
  background: none;
  border: none;
  color: var(--muted);
  font-size: 1.5rem;
  cursor: pointer;
  opacity: 0;
  transition: opacity 0.2s, color 0.2s;
}

.team-card:hover .delete-btn {
  opacity: 1;
}

.delete-btn:hover {
  color: var(--danger);
}

.team-info {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  width: 100%;
}

.team-avatar {
  font-size: 3.5rem;
  line-height: 1;
  margin-bottom: 4px;
  filter: drop-shadow(0 4px 8px rgba(0,0,0,0.3));
}

.team-name {
  font-weight: 700;
  font-size: 1.3rem;
  color: var(--text);
  text-align: center;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  width: 100%;
}

.rank-tag {
  font-size: 0.85rem;
  padding: 2px 8px;
  border-radius: 12px;
  font-weight: bold;
}

.score-display {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.score-circle {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  font-size: 2.2rem;
  font-weight: 900;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--tab-active-bg);
  color: var(--primary);
  border: 2px solid var(--tab-active-border);
  box-shadow: var(--tab-active-shadow);
}

.team-actions {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 6px;
  width: 100%;
  margin-top: 4px;
}

.score-btn {
  border: none;
  border-radius: 10px;
  padding: 10px 0;
  font-size: 1.1rem;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.1s cubic-bezier(0.4, 0, 0.2, 1);
  margin-bottom: 5px;
}

.score-btn:hover {
  transform: translateY(-2px);
  filter: brightness(1.2);
}

.score-btn:active {
  transform: translateY(5px);
}

.score-btn.minus {
  background: linear-gradient(to bottom, #fca5a5, #ef4444);
  color: #450a0a;
  box-shadow: 0 5px 0 #b91c1c, 0 4px 8px rgba(0,0,0,0.2);
}
.score-btn.minus:active {
  box-shadow: 0 0 0 #b91c1c;
}

.score-btn.plus {
  background: linear-gradient(to bottom, #7dd3fc, #0ea5e9);
  color: #082f49;
  box-shadow: 0 5px 0 #0369a1, 0 4px 8px rgba(0,0,0,0.2);
}
.score-btn.plus:active {
  box-shadow: 0 0 0 #0369a1;
}

.score-btn.plus-five {
  background: linear-gradient(to bottom, #86efac, #22c55e);
  color: #052e16;
  box-shadow: 0 5px 0 #15803d, 0 4px 8px rgba(0,0,0,0.2);
}
.score-btn.plus-five:active {
  box-shadow: 0 0 0 #15803d;
}

.ranking-list {
  display: grid;
  gap: 8px;
}

.ranking-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 14px;
  border-radius: 12px;
  background: var(--surface-2);
  border: 1px solid transparent;
}

.ranking-top {
  background: rgba(245, 158, 11, 0.06);
  border-color: rgba(245, 158, 11, 0.15);
}

.ranking-name {
  flex: 1;
  font-weight: 500;
}

.ranking-score {
  font-weight: 700;
  color: var(--primary);
  font-size: 1rem;
}

.score-effect {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 7.5rem;
  font-weight: 900;
  z-index: 10;
  pointer-events: none;
  text-shadow: 0 0 30px rgba(0, 0, 0, 0.9), 0 8px 25px rgba(0, 0, 0, 0.6);
  white-space: nowrap;
}

.effect-plus1 { color: #fde047; }
.effect-plus5 { color: #4ade80; }
.effect-minus1 { color: #94a3b8; animation-timing-function: ease-in-out; }

.effect-pop-enter-active {
  animation: pop-out 1.5s forwards;
}

@keyframes pop-out {
  0% { transform: translate(-50%, -50%) scale(0.3); opacity: 0; }
  20% { transform: translate(-50%, -50%) scale(1.15); opacity: 1; }
  80% { transform: translate(-50%, -50%) scale(1); opacity: 1; }
  100% { transform: translate(-50%, -150%) scale(0.7); opacity: 0; }
}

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
  0% {
    transform: translate(0, 0) scale(0.5) rotateZ(0) rotateY(0);
    opacity: 1;
  }
  10% {
    opacity: 1;
  }
  100% {
    transform: translate(var(--x-end), var(--y-end)) scale(1.2) rotateZ(var(--rz-end)) rotateY(var(--ry-end));
    opacity: 0;
  }
}
</style>
