<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const lang = ref<'zh' | 'ja'>('zh')

function applyLang(next: 'zh' | 'ja') {
  lang.value = next
  if (typeof document !== 'undefined') {
    document.documentElement.classList.toggle('lang-zh', next === 'zh')
    document.documentElement.classList.toggle('lang-ja', next === 'ja')
    document.documentElement.lang = next === 'ja' ? 'ja' : 'zh-Hant'
  }
}

function toggleLang() {
  applyLang(lang.value === 'zh' ? 'ja' : 'zh')
}

function onKeydown(e: KeyboardEvent) {
  if (e.ctrlKey || e.metaKey || e.altKey) return
  const tag = (e.target as HTMLElement | null)?.tagName
  if (tag === 'INPUT' || tag === 'TEXTAREA' || (e.target as HTMLElement | null)?.isContentEditable) return
  if (e.key.toLowerCase() === 'l') {
    toggleLang()
  }
}

onMounted(() => {
  applyLang('zh')
  window.addEventListener('keydown', onKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <div class="progress-track">
    <div
      class="progress-fill"
      :style="{ width: `${(($nav?.currentPage || 1) / ($nav?.total || 8)) * 100}%` }"
    />
  </div>

  <button
    class="lang-toggle-btn"
    type="button"
    title="切換語言 / 言語切替 (L)"
    @click="toggleLang"
  >
    {{ lang === 'zh' ? '日本語' : '中文' }}
  </button>
</template>
