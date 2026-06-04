<template>
  <div class="panel">
    <section class="card">
      <h2>🎨 互動畫板</h2>
      <div class="toolbar">
        <div class="tool-group">
          <label>筆刷類型</label>
          <div class="button-group">
            <button :class="['small secondary', { active: currentTool === 'normal' }]" @click="setTool('normal')">一般畫筆</button>
            <button :class="['small secondary', { active: currentTool === 'highlighter' }]" @click="setTool('highlighter')">螢光筆</button>
            <button :class="['small secondary', { active: currentTool === 'crayon' }]" @click="setTool('crayon')">蠟筆</button>
            <button :class="['small secondary', { active: currentTool === 'dashed' }]" @click="setTool('dashed')">虛線筆</button>
            <button :class="['small secondary', { active: currentTool === 'eraser' }]" @click="setTool('eraser')">橡皮擦</button>
          </div>
        </div>

        <div class="tool-group" v-if="currentTool !== 'eraser'">
          <label>畫筆顏色</label>
          <div class="button-group">
            <input type="color" v-model="currentColor" class="color-picker" title="選擇顏色" />
          </div>
        </div>

        <div class="tool-group" style="margin-left: auto;">
          <label>操作</label>
          <div class="button-group">
            <button @click="clearCanvas" class="small danger">清除畫布</button>
          </div>
        </div>
      </div>

      <div class="canvas-container">
        <canvas
          ref="canvasRef"
          class="drawing-canvas"
          @mousedown="startDrawing"
          @mousemove="draw"
          @mouseup="stopDrawing"
          @mouseleave="stopDrawing"
        ></canvas>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const canvasRef = ref(null);
let ctx = null;
const currentTool = ref('normal');
const currentColor = ref('#f472b6'); // 預設櫻花粉色
const isDrawing = ref(false);
let lastX = 0;
let lastY = 0;

const setTool = (tool) => {
  currentTool.value = tool;
};

const initCanvas = () => {
  const canvas = canvasRef.value;
  // 取得容器的寬度來設定 Canvas 實際大小
  const rect = canvas.parentElement.getBoundingClientRect();
  canvas.width = rect.width;
  canvas.height = 450; // 設定畫板預設高度
  ctx = canvas.getContext('2d');
  
  // 確保繪圖平滑
  ctx.lineJoin = 'round';
  ctx.lineCap = 'round';
};

const clearCanvas = () => {
  if (!ctx) return;
  ctx.clearRect(0, 0, canvasRef.value.width, canvasRef.value.height);
};

const startDrawing = (e) => {
  isDrawing.value = true;
  const rect = canvasRef.value.getBoundingClientRect();
  lastX = e.clientX - rect.left;
  lastY = e.clientY - rect.top;
  
  ctx.beginPath();
  ctx.moveTo(lastX, lastY);
};

const draw = (e) => {
  if (!isDrawing.value || !ctx) return;
  const rect = canvasRef.value.getBoundingClientRect();
  const x = e.clientX - rect.left;
  const y = e.clientY - rect.top;

  // 每次重設基本樣式，避免受到上一筆影響
  ctx.globalAlpha = 1.0;
  ctx.setLineDash([]);
  ctx.globalCompositeOperation = 'source-over';
  ctx.shadowBlur = 0;

  if (currentTool.value === 'eraser') {
    // 橡皮擦模式（使用 destination-out 將路徑變透明）
    ctx.globalCompositeOperation = 'destination-out';
    ctx.lineWidth = 30;
    ctx.strokeStyle = 'rgba(0,0,0,1)';
  } else {
    ctx.strokeStyle = currentColor.value;

    switch (currentTool.value) {
      case 'normal':
        ctx.lineWidth = 4;
        break;
      case 'highlighter':
        ctx.lineWidth = 24;
        ctx.globalAlpha = 0.3; // 半透明效果
        break;
      case 'crayon':
        ctx.lineWidth = 8;
        ctx.globalAlpha = 0.8;
        // 利用陰影模擬蠟筆的微粗糙感
        ctx.shadowColor = currentColor.value;
        ctx.shadowBlur = 4;
        ctx.shadowOffsetX = 1;
        ctx.shadowOffsetY = 1;
        break;
      case 'dashed':
        ctx.lineWidth = 4;
        ctx.setLineDash([12, 12]); // 虛線設定 [實線長度, 空白長度]
        break;
    }
  }

  ctx.lineTo(x, y);
  ctx.stroke();
  
  lastX = x;
  lastY = y;
};

const stopDrawing = () => {
  isDrawing.value = false;
  if (ctx) ctx.closePath();
};

onMounted(() => {
  initCanvas();
});
</script>

<style scoped>
.toolbar {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin-bottom: 20px;
  background: var(--surface-2);
  padding: 16px;
  border-radius: 12px;
  border: 1px solid var(--border);
}
.tool-group label {
  display: block;
  font-size: 0.85rem;
  color: var(--muted);
  margin-bottom: 8px;
}
.button-group {
  display: flex;
  gap: 8px;
}
.button-group button.active {
  background: var(--tab-active-bg);
  border-color: var(--tab-active-border);
  color: var(--primary);
}
.color-picker {
  width: 36px;
  height: 36px;
  padding: 0;
  border-radius: 8px;
  cursor: pointer;
  border: 1px solid var(--border);
  background: none;
}
.canvas-container {
  background: var(--surface-2); /* 深色畫布背景，配合整體暗黑模式 */
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid var(--border);
  box-shadow: inset 0 4px 20px rgba(0,0,0,0.2);
}
.drawing-canvas {
  display: block;
  width: 100%;
  cursor: crosshair;
}
</style>