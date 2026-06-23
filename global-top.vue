<script setup lang="ts">
import { computed } from 'vue'
import { useNav } from '@slidev/client'

const { currentPage, total, currentLayout } = useNav()

const pad = (n: number) => String(n).padStart(2, '0')
const showHud = computed(() => currentLayout.value !== 'cover' && currentLayout.value !== 'end')
</script>

<template>
  <div class="hud" aria-hidden="true">
    <div class="bracket tl" />
    <div class="bracket tr" />
    <div class="bracket bl" />
    <div class="bracket br" />

    <div v-if="showHud" class="hud-bar">
      <div class="hud-left">
        <span class="dot" />
        <span class="mono">devops://pipeline</span>
      </div>
      <div class="hud-right mono">
        {{ pad(currentPage) }}<span class="sep">/</span>{{ pad(total) }}
      </div>
    </div>
  </div>
</template>

<style scoped>
.hud {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 5;
}

.bracket {
  position: absolute;
  width: 26px;
  height: 26px;
  border-color: rgba(34, 211, 238, 0.5);
  border-style: solid;
  border-width: 0;
}
.tl { top: 14px; left: 14px; border-top-width: 2px; border-left-width: 2px; }
.tr { top: 14px; right: 14px; border-top-width: 2px; border-right-width: 2px; }
.bl { bottom: 14px; left: 14px; border-bottom-width: 2px; border-left-width: 2px; }
.br { bottom: 14px; right: 14px; border-bottom-width: 2px; border-right-width: 2px; }

.hud-bar {
  position: absolute;
  top: 18px;
  left: 52px;
  right: 52px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.hud-left {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.mono {
  font-family: var(--font-mono);
  font-size: 0.66rem;
  letter-spacing: 0.16em;
  color: rgba(232, 237, 247, 0.62);
  text-transform: uppercase;
}

.dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--green, #34d399);
  box-shadow: 0 0 10px #34d399;
  animation: blink 1.6s ease-in-out infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.25; }
}

.hud-right .sep {
  color: var(--cyan, #22d3ee);
  margin: 0 0.25rem;
}
</style>
