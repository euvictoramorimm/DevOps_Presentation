<script setup lang="ts">
defineProps<{
  title?: string
}>()
</script>

<template>
  <div class="term">
    <div class="term-head">
      <span class="tdot r" />
      <span class="tdot y" />
      <span class="tdot g" />
      <span class="term-title mono">{{ title ?? 'bash' }}</span>
    </div>
    <div class="term-body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.term {
  border-radius: 14px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  background: rgba(3, 6, 14, 0.85);
  backdrop-filter: blur(10px);
  overflow: hidden;
  box-shadow: 0 24px 50px -22px rgba(0, 0, 0, 0.85);
}

.term-head {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.5rem 0.8rem;
  background: rgba(255, 255, 255, 0.04);
  border-bottom: 1px solid rgba(255, 255, 255, 0.07);
}

.tdot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
}
.r { background: #ff5f57; }
.y { background: #febc2e; }
.g { background: #28c840; }

.term-title {
  margin-left: 0.5rem;
  font-family: var(--font-mono);
  font-size: 0.66rem;
  letter-spacing: 0.1em;
  color: rgba(232, 237, 247, 0.45);
}

.term-body {
  padding: 0.85rem 1rem;
  font-family: var(--font-mono);
  font-size: 0.8rem;
  line-height: 1.65;
  text-align: left;
}

.term-body :deep(pre),
.term-body :deep(.slidev-code) {
  text-align: left;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
}
</style>
