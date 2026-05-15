<template>
  <div class="display">
    <div class="exp">{{ expression }}</div>
    <div class="val">{{ display }}</div>
  </div>
</template>

<script setup>
defineProps(['display', 'expression'])
</script>

<style scoped>
.display {
  background: #222;
  color: #fff;
  padding: 12px;
  text-align: right;
  border-radius: 6px;
  margin-bottom: 10px;
}
.exp { font-size: 14px; opacity: .7; }
.val { font-size: 28px; margin-top: 4px; }
</style>