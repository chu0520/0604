<template>
  <div class="panel">
    <section class="card">
      <h2>📝 數位測驗卷</h2>
      <p style="color:var(--muted); margin:0 0 4px;">支援單選、複選與是非題。提交後即時計分並顯示正確答案與解析。</p>
    </section>

    <section class="card">
      <div v-for="question in questions" :key="question.id" class="question-card">
        <p class="question-text">
          <span class="question-num">Q{{ question.id }}</span>
          {{ question.text }}
        </p>

        <div v-if="question.type === 'single'" class="options-grid">
          <label
            v-for="option in question.options"
            :key="option.value"
            class="option-label"
            :class="[
              { 'option-selected': answers[question.id] === option.value },
              getOptionClass(question, option.value)
            ]"
          >
            <input
              type="radio"
              :name="`question-${question.id}`"
              :value="option.value"
              v-model="answers[question.id]"
              :disabled="submitted"
            />
            <span>{{ option.label }}</span>
          </label>
        </div>

        <div v-else-if="question.type === 'multiple'" class="options-grid">
          <label
            v-for="option in question.options"
            :key="option.value"
            class="option-label"
            :class="[
              { 'option-selected': answers[question.id]?.includes(option.value) },
              getOptionClass(question, option.value)
            ]"
          >
            <input
              type="checkbox"
              :value="option.value"
              @change="toggleMultiple(question.id, option.value, $event.target.checked)"
              :checked="answers[question.id]?.includes(option.value)"
              :disabled="submitted"
            />
            <span>{{ option.label }}</span>
          </label>
        </div>

        <div v-else-if="question.type === 'boolean'" class="options-grid">
          <label
            class="option-label"
            :class="[
              { 'option-selected': answers[question.id] === 'true' },
              getOptionClass(question, 'true')
            ]"
          >
            <input type="radio" :name="`question-${question.id}`" value="true" v-model="answers[question.id]" :disabled="submitted" />
            <span>是</span>
          </label>
          <label
            class="option-label"
            :class="[
              { 'option-selected': answers[question.id] === 'false' },
              getOptionClass(question, 'false')
            ]"
          >
            <input type="radio" :name="`question-${question.id}`" value="false" v-model="answers[question.id]" :disabled="submitted" />
            <span>否</span>
          </label>
        </div>

        <div v-if="submitted" class="result-info">
          <span class="answer-badge">✓ 正確答案：{{ formatAnswer(question) }}</span>
          <span class="explanation">{{ question.explanation }}</span>
        </div>
      </div>

      <div class="exam-footer">
        <button class="primary" @click="submitExam">提交測驗</button>
        <button class="secondary" @click="resetExam">重設答案</button>
        <span v-if="submitted" class="status-chip">總分：{{ score }} / {{ maxScore }}</span>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import questionsData from '../data/questions.json';

const questions = ref(questionsData);
const answers = ref({});
const submitted = ref(false);
const score = ref(0);

const maxScore = computed(() => questions.value.length);

const toggleMultiple = (questionId, value, checked) => {
  const current = answers.value[questionId] || [];
  if (checked) {
    answers.value[questionId] = [...current, value];
  } else {
    answers.value[questionId] = current.filter((item) => item !== value);
  }
};

const normalizeAnswer = (question) => {
  const answer = answers.value[question.id];
  if (question.type === 'multiple') {
    return Array.isArray(answer) ? [...answer].sort() : [];
  }
  if (question.type === 'boolean') {
    return answer === 'true';
  }
  return answer;
};

const getOptionClass = (question, val) => {
  if (!submitted.value) return '';

  let isSelected = false;
  let isCorrectOption = false;

  if (question.type === 'multiple') {
    isSelected = answers.value[question.id]?.includes(val);
    isCorrectOption = question.answer.includes(val);
  } else if (question.type === 'boolean') {
    isSelected = answers.value[question.id] === val;
    isCorrectOption = String(question.answer) === val;
  } else {
    isSelected = answers.value[question.id] === val;
    isCorrectOption = question.answer === val;
  }

  if (isCorrectOption) return 'option-correct';
  if (isSelected && !isCorrectOption) return 'option-wrong';
  return 'option-dimmed';
};

const playSubmitSound = (isFullMark) => {
  try {
    const AudioContext = window.AudioContext || window.webkitAudioContext;
    if (!AudioContext) return;
    const ctx = new AudioContext();
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    
    osc.connect(gain);
    gain.connect(ctx.destination);
    
    if (isFullMark) {
      osc.type = 'sine';
      [523.25, 659.25, 783.99, 1046.50].forEach((freq, idx) => {
        osc.frequency.setValueAtTime(freq, ctx.currentTime + (idx * 0.1));
      });
      gain.gain.setValueAtTime(0.1, ctx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.8);
      osc.start();
      osc.stop(ctx.currentTime + 0.8);
    } else {
      osc.type = 'triangle';
      osc.frequency.setValueAtTime(440, ctx.currentTime);
      osc.frequency.setValueAtTime(554.37, ctx.currentTime + 0.15);
      gain.gain.setValueAtTime(0.1, ctx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.5);
      osc.start();
      osc.stop(ctx.currentTime + 0.5);
    }
  } catch (e) {
    console.warn('音效播放失敗', e);
  }
};

const submitExam = () => {
  score.value = questions.value.reduce((total, question) => {
    const normalized = normalizeAnswer(question);
    const correct = question.answer;
    if (question.type === 'multiple') {
      const expected = [...correct].sort();
      if (Array.isArray(normalized) && normalized.length === expected.length && normalized.every((item, idx) => item === expected[idx])) {
        return total + 1;
      }
      return total;
    }
    if (question.type === 'boolean') {
      return normalized === correct ? total + 1 : total;
    }
    return normalized === correct ? total + 1 : total;
  }, 0);

  submitted.value = true;
  playSubmitSound(score.value === maxScore.value);
};

const resetExam = () => {
  answers.value = {};
  submitted.value = false;
  score.value = 0;
};

const formatAnswer = (question) => {
  if (question.type === 'multiple') {
    return question.answer.map((value) => question.options.find((option) => option.value === value)?.label || value).join('、');
  }
  if (question.type === 'boolean') {
    return question.answer ? '是' : '否';
  }
  return question.options.find((option) => option.value === question.answer)?.label || question.answer;
};
</script>

<style scoped>
.question-text {
  margin: 0 0 14px;
  line-height: 1.65;
  font-size: 1rem;
  display: flex;
  align-items: baseline;
  gap: 10px;
}

.question-num {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 36px;
  height: 26px;
  border-radius: 8px;
  background: var(--tab-active-bg);
  color: var(--primary);
  font-size: 0.8rem;
  font-weight: 700;
  padding: 0 8px;
  flex-shrink: 0;
}

.options-grid {
  display: grid;
  gap: 8px;
}

.option-label {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 14px;
  border-radius: 10px;
  border: 1px solid var(--border);
  cursor: pointer;
  transition: background 0.15s ease, border-color 0.15s ease;
  background: var(--bg);
  font-size: 0.95rem;
  user-select: none;
}

.option-label:hover {
  background: var(--surface);
  border-color: var(--tab-active-border);
}

.option-selected {
  background: var(--tab-active-bg) !important;
  border-color: var(--tab-active-border) !important;
  color: var(--primary);
}

.option-label input {
  width: auto;
  flex-shrink: 0;
  accent-color: var(--primary);
}

.option-correct {
  background: rgba(34, 197, 94, 0.1) !important;
  border-color: rgba(34, 197, 94, 0.3) !important;
  color: var(--success);
}

.option-correct::after {
  content: '✓';
  margin-left: auto;
  color: var(--success);
  font-weight: bold;
}

.option-wrong {
  background: rgba(239, 68, 68, 0.1) !important;
  border-color: rgba(239, 68, 68, 0.3) !important;
  color: var(--danger);
}

.option-wrong::after {
  content: '✗';
  margin-left: auto;
  color: var(--danger);
  font-weight: bold;
}

.option-dimmed {
  opacity: 0.4;
}

.result-info {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 10px;
  margin-top: 14px;
  padding-top: 14px;
  border-top: 1px solid var(--border);
  animation: slideDown 0.4s ease-out forwards;
}

.explanation {
  color: var(--muted);
  font-size: 0.88rem;
  line-height: 1.5;
}

.exam-footer {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid var(--border);
}

.status-chip {
  animation: popIn 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
  font-size: 1.05rem;
  padding: 8px 16px;
  background: var(--tab-active-bg);
  border: 1px solid var(--tab-active-border);
  color: var(--primary);
  border-radius: 20px;
}

@keyframes slideDown {
  0% { opacity: 0; transform: translateY(-10px); }
  100% { opacity: 1; transform: translateY(0); }
}

@keyframes popIn {
  0% { transform: scale(0.8); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}
</style>
