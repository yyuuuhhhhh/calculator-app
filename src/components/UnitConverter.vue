<template>
  <div class="converter">
    <h4>单位转换</h4>
    <select v-model="type" @change="reset">
      <option value="length">长度</option>
      <option value="weight">重量</option>
      <option value="temp">温度</option>
    </select>
    <input v-model.number="val" @input="convert" placeholder="输入数值" />
    <div class="result">{{ result }}</div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const type = ref('length')
const val = ref(0)
const result = ref('')

const units = {
  length: { m: '米', km: '千米', cm: '厘米', mm: '毫米' },
  weight: { kg: '千克', g: '克', mg: '毫克', t: '吨' },
  temp: { c: '℃', f: '℉', k: 'K' }
}

function reset() { val.value = 0; result.value = '' }

function convert() {
  const v = val.value
  if (isNaN(v)) { result.value = '无效数值'; return }
  switch (type.value) {
    case 'length':
      result.value = `${v}米 = ${v/1000}千米 = ${v*100}厘米 = ${v*1000}毫米`
      break
    case 'weight':
      result.value = `${v}千克 = ${v*1000}克 = ${v*1e6}毫克 = ${v/1000}吨`
      break
    case 'temp':
      const f = v*1.8+32
      const k = v+273.15
      result.value = `${v}℃ = ${f.toFixed(2)}℉ = ${k.toFixed(2)}K`
      break
  }
}
</script>

<style scoped>
.converter { margin-top: 12px; }
input { width: 100%; margin: 8px 0; padding: 8px; }
</style>