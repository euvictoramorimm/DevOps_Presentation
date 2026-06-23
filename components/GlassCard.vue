<script setup lang="ts">
defineProps<{
  accent?: 'cyan' | 'violet' | 'green' | 'amber' | 'pink'
  glow?: boolean
}>()
</script>

<template>
  <div class="gc" :class="[accent ? `a-${accent}` : '', glow ? 'glow' : '']">
    <slot />
  </div>
</template>

<style scoped>
.gc {
  background: rgba(255, 255, 255, 0.035);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.09);
  border-radius: 16px;
  padding: 0.85rem 1rem;
  transition: border-color 0.3s, box-shadow 0.3s, transform 0.3s;
}

.a-cyan { border-color: rgba(34, 211, 238, 0.22); }
.a-violet { border-color: rgba(139, 92, 246, 0.22); }
.a-green { border-color: rgba(52, 211, 153, 0.22); }
.a-amber { border-color: rgba(251, 191, 36, 0.22); }
.a-pink { border-color: rgba(244, 114, 182, 0.22); }

.glow.a-cyan { box-shadow: 0 0 34px -14px rgba(34, 211, 238, 0.6); }
.glow.a-violet { box-shadow: 0 0 34px -14px rgba(139, 92, 246, 0.6); }
.glow.a-green { box-shadow: 0 0 34px -14px rgba(52, 211, 153, 0.6); }
.glow.a-amber { box-shadow: 0 0 34px -14px rgba(251, 191, 36, 0.6); }
.glow.a-pink { box-shadow: 0 0 34px -14px rgba(244, 114, 182, 0.6); }
</style>
