<script setup lang="ts">
defineProps<{
  hero?: boolean
  cols?: string
}>()
</script>

<template>
  <div class="slidev-layout split" :class="{ 'is-hero': hero }">
    <div class="slide-card">
      <div class="split-2" :style="cols ? { gridTemplateColumns: cols } : undefined">
        <div>
          <slot />
        </div>
        <div>
          <slot name="right" />
        </div>
      </div>
    </div>
  </div>
</template>
