<template>
  <div class="pad">
    <!-- 功能行 -->
    <div class="row">
      <button @click="$emit('clear','AC')">AC</button>
      <button @click="$emit('clear','C')">C</button>
      <button @click="$emit('backspace')">←</button>
      <button class="op" @click="$emit('operator','/')">÷</button>
    </div>
    <!-- 数字行1 -->
    <div class="row">
      <button @click="$emit('number','7')">7</button>
      <button @click="$emit('number','8')">8</button>
      <button @click="$emit('number','9')">9</button>
      <button class="op" @click="$emit('operator','*')">×</button>
    </div>
    <!-- 数字行2 -->
    <div class="row">
      <button @click="$emit('number','4')">4</button>
      <button @click="$emit('number','5')">5</button>
      <button @click="$emit('number','6')">6</button>
      <button class="op" @click="$emit('operator','-')">-</button>
    </div>
    <!-- 数字行3 -->
    <div class="row">
      <button @click="$emit('number','1')">1</button>
      <button @click="$emit('number','2')">2</button>
      <button @click="$emit('number','3')">3</button>
      <button class="op" @click="$emit('operator','+')">+</button>
    </div>
    <!-- 0 . % = -->
    <div class="row">
      <button @click="$emit('number','0')">0</button>
      <button @click="$emit('decimal')">.</button>
      <button @click="$emit('operator','%')">%</button>
      <button class="eq" @click="$emit('calculate')">=</button>
    </div>

    <!-- 具名插槽：科学按钮 -->
    <slot name="custom-buttons"></slot>
  </div>
</template>

<script setup></script>

<style scoped>
.pad { display: grid; gap: 6px; margin-top: 10px; }
.row { display: flex; gap: 6px; }
button {
  flex: 1;
  padding: 12px;
  font-size: 18px;
  border: none;
  border-radius: 6px;
  background: #eee;
  cursor: pointer;
}
button:hover { background: #ddd; }
.op { background: #ff9800; color: white; }
.eq { background: #2196f3; color: white; }
</style>