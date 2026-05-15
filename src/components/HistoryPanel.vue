<template>
  <div class="history">
    <h4>历史记录</h4>
    <div v-if="!history.length" class="empty">暂无记录</div>
    <div v-for="(item,i) in history" :key="i"
         class="item"
         @click="$emit('use-result', item.result)">
      {{ item.expression }} = {{ item.result }}
    </div>
    <button class="clear-btn" @click="$emit('clear-history')">清空历史</button>
  </div>
</template>

<script setup>
defineProps(['history'])
defineEmits(['clear-history','use-result'])
</script>

<style scoped>
.history { margin-top: 12px; }
.item {
  padding: 6px;
  border-bottom: 1px solid #eee;
  cursor: pointer;
}
.clear-btn { margin-top: 8px; width: 100%; }
</style>