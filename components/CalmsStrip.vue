<script setup lang="ts">
const items = [
  { letter: 'C', word: 'Culture', desc: 'quebrar silos', color: '#22d3ee' },
  { letter: 'A', word: 'Automation', desc: 'pipelines', color: '#8b5cf6' },
  { letter: 'L', word: 'Lean', desc: 'sem desperdício', color: '#34d399' },
  { letter: 'M', word: 'Measurement', desc: 'métricas', color: '#fbbf24' },
  { letter: 'S', word: 'Share', desc: 'aprendizado', color: '#f472b6' },
]
</script>

<template>
  <div class="strip">
    <div
      v-for="(item, i) in items"
      :key="item.letter"
      v-click="i + 1"
      class="item"
      :style="{ '--c': item.color }"
    >
      <span class="letter">{{ item.letter }}</span>
      <span class="word">{{ item.word }}</span>
      <span class="desc mono">{{ item.desc }}</span>
    </div>
  </div>
</template>

<style scoped>
.strip {
  display: flex;
  gap: 0.7rem;
  justify-content: center;
}

.item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0.9rem 0.6rem;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.035);
  border: 1px solid color-mix(in srgb, var(--c) 25%, transparent);
  box-shadow: 0 0 30px -16px var(--c);
}

.letter {
  font-family: var(--font-display);
  font-size: 1.9rem;
  font-weight: 800;
  line-height: 1;
  color: var(--c);
}

.word {
  margin-top: 0.3rem;
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.02em;
}

.desc {
  margin-top: 0.15rem;
  font-size: 0.6rem;
  letter-spacing: 0.06em;
  opacity: 0.5;
  text-transform: uppercase;
}
</style>
