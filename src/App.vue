<template>
  <div class="calc" :class="{ dark: isDark }">
    <button class="theme-btn" @click="toggleTheme">
      {{ isDark ? '浅色模式' : '深色模式' }}
    </button>

    <CalculatorDisplay
      :expression="expressionText"
      :display="currentInput"
    />

    <ButtonPad
      @number="inputNumber"
      @operator="inputOperator"
      @decimal="inputDecimal"
      @clear="clear"
      @backspace="backspace"
      @calculate="calculate"
    >
      <template #custom-buttons>
        <div class="row sci-row">
          <button class="sci" @click="scientificCalculate('sin')">sin</button>
          <button class="sci" @click="scientificCalculate('cos')">cos</button>
          <button class="sci" @click="scientificCalculate('tan')">tan</button>
          <button class="sci" @click="scientificCalculate('sqrt')">√</button>
        </div>
        <div class="row sci-row">
          <button class="sci" @click="scientificCalculate('square')">x²</button>
          <button class="sci" @click="scientificCalculate('cube')">x³</button>
          <button class="sci" @click="scientificCalculate('log')">log</button>
          <button class="sci" @click="scientificCalculate('ln')">ln</button>
        </div>
        <div class="row sci-row">
          <button class="sci" @click="scientificCalculate('pi')">π</button>
          <button class="sci" @click="scientificCalculate('e')">e</button>
        </div>
      </template>
    </ButtonPad>

    <HistoryPanel
      :history="history"
      @clear-history="clearHistory"
      @use-result="useHistoryResult"
    />

    <UnitConverter />
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import CalculatorDisplay from './components/CalculatorDisplay.vue'
import ButtonPad from './components/ButtonPad.vue'
import HistoryPanel from './components/HistoryPanel.vue'
import UnitConverter from './components/UnitConverter.vue'

// 必写状态
const previousValue = ref(null)
const currentInput = ref('0')
const operator = ref(null)
const shouldResetInput = ref(false)
const history = ref([])
const isDark = ref(false)

const expressionText = computed(() => {
  if (previousValue.value && operator.value) {
    return `${previousValue.value} ${operator.value}`
  }
  return ''
})

function inputNumber(num) {
  if (shouldResetInput.value) {
    currentInput.value = num
    shouldResetInput.value = false
  } else {
    currentInput.value = currentInput.value === '0' ? num : currentInput.value + num
  }
}

function inputDecimal() {
  if (shouldResetInput.value) {
    currentInput.value = '0.'
    shouldResetInput.value = false
    return
  }
  if (!currentInput.value.includes('.')) {
    currentInput.value += '.'
  }
}

function inputOperator(op) {
  const val = parseFloat(currentInput.value)
  if (previousValue.value !== null && operator.value && !shouldResetInput.value) {
    calculate()
  }
  previousValue.value = parseFloat(currentInput.value)
  operator.value = op
  shouldResetInput.value = true
}

function calculate() {
  if (operator.value === null || previousValue.value === null) return
  const a = previousValue.value
  const b = parseFloat(currentInput.value)
  let res
  switch (operator.value) {
    case '+': res = a + b; break
    case '-': res = a - b; break
    case '*': res = a * b; break
    case '/':
      if (b === 0) { currentInput.value = 'Error'; resetState(); return }
      res = a / b; break
    case '%': res = a % b; break
    default: return
  }
  const exp = `${a} ${operator.value} ${b}`
  currentInput.value = String(res)
  addHistory(exp, res)
  resetState(true)
}

function scientificCalculate(func) {
  let num = parseFloat(currentInput.value)
  let res
  switch (func) {
    case 'sin': res = Math.sin(num * Math.PI / 180); break
    case 'cos': res = Math.cos(num * Math.PI / 180); break
    case 'tan': res = Math.tan(num * Math.PI / 180); break
    case 'sqrt':
      if (num < 0) { currentInput.value = 'Error'; return }
      res = Math.sqrt(num); break
    case 'square': res = num ** 2; break
    case 'cube': res = num ** 3; break
    case 'log':
      if (num <= 0) { currentInput.value = 'Error'; return }
      res = Math.log10(num); break
    case 'ln':
      if (num <= 0) { currentInput.value = 'Error'; return }
      res = Math.log(num); break
    case 'pi': res = Math.PI; break
    case 'e': res = Math.E; break
    default: return
  }
  currentInput.value = String(Number(res.toPrecision(10)))
  shouldResetInput.value = true
}

// ✅ 修复后的clear（AC全清、C清当前）
function clear(type) {
  if (type === 'AC') {
    previousValue.value = null
    operator.value = null
    currentInput.value = '0'
    shouldResetInput.value = false
  } else {
    currentInput.value = '0'
  }
}

function backspace() {
  if (currentInput.value.length > 1) {
    currentInput.value = currentInput.value.slice(0, -1)
  } else {
    currentInput.value = '0'
  }
}

function resetState(full = false) {
  if (full) {
    previousValue.value = null
    operator.value = null
  }
  shouldResetInput.value = true
}

function addHistory(expression, result) {
  history.value.unshift({ expression, result, timestamp: Date.now() })
  if (history.value.length > 10) history.value.pop()
  saveHistory()
}

function saveHistory() {
  localStorage.setItem('calculator-history', JSON.stringify(history.value))
}

function loadHistory() {
  const s = localStorage.getItem('calculator-history')
  if (s) history.value = JSON.parse(s)
  const t = localStorage.getItem('calc-theme')
  if (t) isDark.value = t === 'dark'
}

function clearHistory() {
  history.value = []
  saveHistory()
}

function useHistoryResult(val) {
  currentInput.value = String(val)
  shouldResetInput.value = true
}

function toggleTheme() {
  isDark.value = !isDark.value
  localStorage.setItem('calc-theme', isDark.value ? 'dark' : 'light')
}

function handleKey(e) {
  if (e.key >= '0' && e.key <= '9') inputNumber(e.key)
  else if (e.key === '+') inputOperator('+')
  else if (e.key === '-') inputOperator('-')
  else if (e.key === '*') inputOperator('*')
  else if (e.key === '/') inputOperator('/')
  else if (e.key === 'Enter') calculate()
  else if (e.key === 'Escape') clear('AC')
  else if (e.key === 'Backspace') backspace()
  else if (e.key === '.') inputDecimal()
}

onMounted(() => {
  loadHistory()
  window.addEventListener('keydown', handleKey)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKey)
})
</script>

<style>
.calc {
  max-width: 320px;
  margin: 30px auto;
  padding: 12px;
  border-radius: 10px;
  background: #fff;
  box-shadow: 0 4px 12px #0002;
  transition: background .3s;
}
.calc.dark {
  background: #1a1a1a;
  color: #eee;
}
.theme-btn {
  width: 100%;
  margin-bottom: 10px;
  padding: 8px;
  border-radius: 6px;
  border: none;
  cursor: pointer;
}
.sci-row { margin-top: 6px; }
.sci { background: #9c27b0; color: white; }
</style>