<script setup lang="ts">
defineProps<{
  icon: 'search' | 'doc' | 'agent'
  zh: string
  ja: string
  tone?: 'primary' | 'teal' | 'amber'
}>()
</script>

<template>
  <div
    class="card"
    :style="tone === 'amber' ? 'background: linear-gradient(180deg, #FFFBEB 0%, #FFFFFF 100%); border-color: rgba(217, 119, 6, 0.35);' : undefined"
  >
    <div
      class="icon-pill"
      :class="`icon-pill-${tone || 'primary'}`"
    >
      <SvgArt :name="icon" :size="40" />
    </div>
    <div class="card-title">
      <Bi :zh="zh" :ja="ja" />
    </div>
  </div>
</template>
