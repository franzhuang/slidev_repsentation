<script setup lang="ts">
defineProps<{
  name:
    | 'scales'
    | 'chart'
    | 'shield'
    | 'compass'
    | 'user'
    | 'building'
    | 'search'
    | 'doc'
    | 'agent'
    | 'prompt'
    | 'rag'
    | 'context'
    | 'harness'
  framed?: boolean
  tone?: 'default' | 'amber' | 'rose' | 'teal'
  size?: number
}>()
</script>

<template>
  <div v-if="framed" class="illus-box" :class="tone && tone !== 'default' ? `illus-${tone}` : ''">
    <SvgArt :name="name" :size="size" />
  </div>

  <!-- Large Illustrations -->
  <svg v-else-if="name === 'scales'" viewBox="0 0 360 320" fill="none" xmlns="http://www.w3.org/2000/svg">
    <circle cx="180" cy="160" r="125" fill="#EEF2FF"/>
    <circle cx="180" cy="160" r="95" stroke="#C7D2FE" stroke-width="2" stroke-dasharray="6 6"/>
    <rect x="172" y="88" width="16" height="156" rx="8" fill="#4F46E5"/>
    <rect x="128" y="236" width="104" height="18" rx="9" fill="#312E81"/>
    <rect x="82" y="100" width="196" height="10" rx="5" fill="#4F46E5"/>
    <circle cx="180" cy="105" r="12" fill="#FFFFFF" stroke="#4F46E5" stroke-width="5"/>
    <path d="M104 110 L82 178 H126 L104 110Z" stroke="#6366F1" stroke-width="3" fill="#FFFFFF" fill-opacity="0.7"/>
    <path d="M74 178 C74 196 134 196 134 178 Z" fill="#4F46E5"/>
    <path d="M256 110 L234 178 H278 L256 110Z" stroke="#0D9488" stroke-width="3" fill="#FFFFFF" fill-opacity="0.7"/>
    <path d="M226 178 C226 196 286 196 286 178 Z" fill="#0D9488"/>
    <circle cx="256" cy="152" r="10" fill="#14B8A6"/>
    <circle cx="90" cy="70" r="8" fill="#F59E0B"/>
    <circle cx="275" cy="72" r="11" fill="#818CF8"/>
    <path d="M98 70 L172 95 M264 74 L188 95" stroke="#94A3B8" stroke-width="2" stroke-dasharray="4 4"/>
  </svg>

  <svg v-else-if="name === 'chart'" viewBox="0 0 340 280" fill="none" xmlns="http://www.w3.org/2000/svg">
    <rect x="28" y="34" width="284" height="212" rx="18" fill="#FFFFFF" stroke="#E2E8F0" stroke-width="2"/>
    <line x1="56" y1="205" x2="284" y2="205" stroke="#CBD5E1" stroke-width="2"/>
    <line x1="56" y1="160" x2="284" y2="160" stroke="#F1F5F9" stroke-width="2"/>
    <line x1="56" y1="115" x2="284" y2="115" stroke="#F1F5F9" stroke-width="2"/>
    <line x1="56" y1="70" x2="284" y2="70" stroke="#F1F5F9" stroke-width="2"/>
    <rect x="74" y="155" width="28" height="50" rx="6" fill="#C7D2FE"/>
    <rect x="122" y="130" width="28" height="75" rx="6" fill="#818CF8"/>
    <rect x="170" y="102" width="28" height="103" rx="6" fill="#4F46E5"/>
    <rect x="218" y="68" width="28" height="137" rx="6" fill="#0D9488"/>
    <path d="M72 150 L136 122 L184 94 L256 54" stroke="#F59E0B" stroke-width="4" stroke-linecap="round"/>
    <path d="M242 52 L258 53 L253 68" stroke="#F59E0B" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
    <circle cx="256" cy="54" r="7" fill="#F59E0B"/>
  </svg>

  <svg v-else-if="name === 'shield'" viewBox="0 0 300 280" fill="none" xmlns="http://www.w3.org/2000/svg">
    <path d="M150 36L242 74V142C242 200 202 240 150 258C98 240 58 200 58 142V74L150 36Z" fill="#FFFFFF" stroke="#E11D48" stroke-width="6"/>
    <path d="M150 56L224 87V141C224 188 192 221 150 236C108 221 76 188 76 141V87L150 56Z" fill="#FFF1F2"/>
    <rect x="122" y="136" width="56" height="44" rx="10" fill="#E11D48"/>
    <path d="M134 136V122C134 113 141 106 150 106C159 106 166 113 166 122V136" stroke="#E11D48" stroke-width="7" stroke-linecap="round"/>
    <circle cx="150" cy="155" r="5" fill="#FFFFFF"/>
    <rect x="148" y="158" width="4" height="10" rx="2" fill="#FFFFFF"/>
  </svg>

  <svg v-else-if="name === 'compass'" viewBox="0 0 320 300" fill="none" xmlns="http://www.w3.org/2000/svg">
    <circle cx="160" cy="150" r="110" fill="#FFFFFF" stroke="#C7D2FE" stroke-width="3"/>
    <circle cx="160" cy="150" r="88" stroke="#E2E8F0" stroke-width="2" stroke-dasharray="6 6"/>
    <polygon points="160,72 182,150 160,164 138,150" fill="#4F46E5"/>
    <polygon points="160,228 182,150 160,136 138,150" fill="#14B8A6"/>
    <circle cx="160" cy="150" r="10" fill="#FFFFFF" stroke="#0F172A" stroke-width="4"/>
    <circle cx="160" cy="54" r="5" fill="#F59E0B"/>
    <circle cx="256" cy="150" r="5" fill="#94A3B8"/>
    <circle cx="160" cy="246" r="5" fill="#94A3B8"/>
    <circle cx="64" cy="150" r="5" fill="#94A3B8"/>
  </svg>

  <!-- Icons -->
  <svg v-else-if="name === 'user'" :width="size || 36" :height="size || 36" viewBox="0 0 48 48" fill="none">
    <circle cx="24" cy="24" r="24" fill="#EEF2FF"/>
    <circle cx="24" cy="18" r="6" fill="#4F46E5"/>
    <path d="M13 35C13 29.5 17.5 26 24 26C30.5 26 35 29.5 35 35" stroke="#4F46E5" stroke-width="3.5" stroke-linecap="round"/>
  </svg>

  <svg v-else-if="name === 'building'" :width="size || 36" :height="size || 36" viewBox="0 0 48 48" fill="none">
    <circle cx="24" cy="24" r="24" fill="#CCFBF1"/>
    <rect x="14" y="14" width="20" height="22" rx="3" stroke="#0D9488" stroke-width="3"/>
    <path d="M20 20H28M20 26H28M20 32H24" stroke="#0D9488" stroke-width="2.5" stroke-linecap="round"/>
  </svg>

  <svg v-else-if="name === 'search'" :width="size || 40" :height="size || 40" viewBox="0 0 48 48" fill="none">
    <circle cx="21" cy="21" r="11" stroke="#4F46E5" stroke-width="3.5"/>
    <path d="M30 30L39 39" stroke="#4F46E5" stroke-width="4" stroke-linecap="round"/>
    <path d="M17 21H25M21 17V25" stroke="#818CF8" stroke-width="2.5" stroke-linecap="round"/>
  </svg>

  <svg v-else-if="name === 'doc'" :width="size || 40" :height="size || 40" viewBox="0 0 48 48" fill="none">
    <rect x="11" y="8" width="26" height="32" rx="4" stroke="#0D9488" stroke-width="3.5"/>
    <path d="M17 17H31M17 24H31M17 31H24" stroke="#14B8A6" stroke-width="3" stroke-linecap="round"/>
  </svg>

  <svg v-else-if="name === 'agent'" :width="size || 40" :height="size || 40" viewBox="0 0 48 48" fill="none">
    <rect x="12" y="14" width="24" height="20" rx="6" stroke="#D97706" stroke-width="3.5"/>
    <circle cx="19" cy="24" r="2.5" fill="#D97706"/>
    <circle cx="29" cy="24" r="2.5" fill="#D97706"/>
    <path d="M24 8V14M8 24H12M36 24H40" stroke="#F59E0B" stroke-width="3" stroke-linecap="round"/>
  </svg>

  <svg v-else-if="name === 'prompt'" :width="size || 42" :height="size || 42" viewBox="0 0 48 48" fill="none">
    <rect width="48" height="48" rx="12" fill="#F1F5F9"/>
    <path d="M14 18L20 24L14 30M24 30H34" stroke="#475569" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
  </svg>

  <svg v-else-if="name === 'rag'" :width="size || 42" :height="size || 42" viewBox="0 0 48 48" fill="none">
    <rect width="48" height="48" rx="12" fill="#EEF2FF"/>
    <ellipse cx="24" cy="16" rx="11" ry="5" stroke="#4F46E5" stroke-width="2.5"/>
    <path d="M13 16V32C13 34.8 18 37 24 37C30 37 35 34.8 35 32V16" stroke="#4F46E5" stroke-width="2.5"/>
    <path d="M13 24C13 26.8 18 29 24 29C30 29 35 26.8 35 24" stroke="#818CF8" stroke-width="2.5"/>
  </svg>

  <svg v-else-if="name === 'context'" :width="size || 42" :height="size || 42" viewBox="0 0 48 48" fill="none">
    <rect width="48" height="48" rx="12" fill="#F0FDFA"/>
    <rect x="11" y="13" width="26" height="7" rx="2.5" fill="#14B8A6"/>
    <rect x="11" y="23" width="26" height="7" rx="2.5" fill="#0D9488"/>
    <rect x="11" y="33" width="16" height="5" rx="2.5" fill="#99F6E4"/>
  </svg>

  <svg v-else-if="name === 'harness'" :width="size || 42" :height="size || 42" viewBox="0 0 48 48" fill="none">
    <rect width="48" height="48" rx="12" fill="#4F46E5"/>
    <circle cx="24" cy="24" r="9" stroke="#FFFFFF" stroke-width="3"/>
    <path d="M24 10V15M24 33V38M10 24H15M33 24H38" stroke="#C7D2FE" stroke-width="3" stroke-linecap="round"/>
  </svg>
</template>
