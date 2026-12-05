<script setup lang="ts">
defineProps<{
  eyebrow?: string
  eyebrowZh?: string
  eyebrowJa?: string
  eyebrowTone?: 'primary' | 'teal' | 'rose'
  meta?: string
}>()
</script>

<template>
  <div class="slidev-layout default">
    <div class="slide-card">
      <div
        v-if="eyebrow || eyebrowZh || meta"
        class="slide-header-row"
      >
        <span
          v-if="eyebrow || eyebrowZh"
          class="eyebrow"
          :class="eyebrowTone ? `eyebrow-${eyebrowTone}` : ''"
          :style="meta ? 'margin-bottom: 0' : ''"
        >
          <template v-if="eyebrow">{{ eyebrow }}</template>
          <template v-else>
            <span class="zh">{{ eyebrowZh }}</span>
            <span class="ja">{{ eyebrowJa }}</span>
          </template>
        </span>
        <span v-if="meta" class="slide-meta">{{ meta }}</span>
      </div>
      <slot />
    </div>
  </div>
</template>
