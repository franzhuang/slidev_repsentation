<script setup lang="ts">
defineProps<{
  stage: string
  zh: string
  ja: string
  en: string
  icon: 'prompt' | 'rag' | 'context' | 'harness'
  tone?: 'default' | 'teal' | 'highlight'
}>()
</script>

<template>
  <div class="stage-card" :class="{ highlight: tone === 'highlight' }">
    <div>
      <span
        class="stage-badge"
        :class="tone && tone !== 'default' ? `stage-badge-${tone}` : ''"
      >
        {{ stage }}
      </span>
      <h3
        class="stage-title"
        :style="tone === 'highlight' ? 'color: var(--primary);' : undefined"
      >
        <Bi :zh="zh" :ja="ja" />
      </h3>
      <div class="stage-en">{{ en }}</div>
    </div>
    <SvgArt :name="icon" :size="42" />
  </div>
</template>
