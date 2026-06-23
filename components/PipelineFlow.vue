<script setup lang="ts">
const steps = [
  { icon: 'i-carbon:logo-github', label: 'Git', sub: 'commit + PR', color: '#e8edf7' },
  { icon: 'i-carbon:test-tool', label: 'CI', sub: 'testes', color: '#22d3ee' },
  { icon: 'i-carbon:cube', label: 'Build', sub: 'container', color: '#8b5cf6' },
  { icon: 'i-carbon:rocket', label: 'CD', sub: 'deploy', color: '#34d399' },
  { icon: 'i-carbon:chart-line', label: 'Monitor', sub: 'feedback', color: '#f472b6' },
]
</script>

<template>
  <div class="flow">
    <template v-for="(step, i) in steps" :key="step.label">
      <div v-click="i + 1" class="node" :style="{ '--c': step.color }">
        <div class="ico"><div :class="step.icon" /></div>
        <div class="lbl">{{ step.label }}</div>
        <div class="sub mono">{{ step.sub }}</div>
      </div>
      <div v-if="i < steps.length - 1" v-click="i + 2" class="conn">
        <span class="pulse" />
      </div>
    </template>
  </div>
</template>

<style scoped>
.flow {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.25rem;
}

.node {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.3rem;
  min-width: 92px;
}

.ico {
  width: 58px;
  height: 58px;
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.55rem;
  color: var(--c);
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid color-mix(in srgb, var(--c) 35%, transparent);
  box-shadow: 0 0 30px -8px var(--c);
}

.lbl {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 0.98rem;
  color: var(--c);
}

.sub {
  font-size: 0.6rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  opacity: 0.5;
}

.conn {
  position: relative;
  width: 44px;
  height: 2px;
  background: linear-gradient(90deg, rgba(255, 255, 255, 0.12), rgba(34, 211, 238, 0.55));
  border-radius: 2px;
  overflow: hidden;
  margin-bottom: 1.1rem;
}

.pulse {
  position: absolute;
  top: 0;
  left: -40%;
  width: 40%;
  height: 100%;
  background: linear-gradient(90deg, transparent, #22d3ee, transparent);
  animation: run 1.6s linear infinite;
}

@keyframes run {
  to { left: 110%; }
}
</style>
