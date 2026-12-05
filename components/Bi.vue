<script setup lang="ts">
defineProps<{
  zh: string
  ja: string
}>()
</script>

<template>
  <span class="zh" v-html="zh" />
  <span class="ja" v-html="ja" />
</template>
