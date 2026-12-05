<script setup lang="ts">
defineProps<{
  num?: string
  color?: 'primary' | 'teal'
  zh: string
  ja: string
  descZh?: string
  descJa?: string
  accent?: 'primary' | 'teal'
}>()
</script>

<template>
  <div
    class="card-white"
    :style="accent ? { borderLeft: `5px solid var(--${accent})` } : undefined"
  >
    <div class="card-title">
      <span v-if="num" :style="{ color: `var(--${color || 'primary'})` }">{{ num }}</span>
      <Bi :zh="zh" :ja="ja" />
    </div>
    <p v-if="descZh" class="card-desc">
      <Bi :zh="descZh" :ja="descJa || descZh" />
    </p>
  </div>
</template>
