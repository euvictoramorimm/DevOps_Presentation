<template>
  <div class="bg-root" aria-hidden="true">
    <div class="bg-base" />
    <div class="bg-grid" />
    <div class="orb orb-cyan" />
    <div class="orb orb-violet" />
    <div class="orb orb-pink" />
    <div class="bg-scan" />
    <div class="bg-vignette" />
  </div>
</template>

<style scoped>
.bg-root {
  position: absolute;
  inset: 0;
  overflow: hidden;
  z-index: -1;
}

.bg-base {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse 90% 60% at 20% 0%, rgba(34, 211, 238, 0.10), transparent 60%),
    radial-gradient(ellipse 80% 60% at 100% 100%, rgba(139, 92, 246, 0.12), transparent 60%),
    #04060d;
}

.bg-grid {
  position: absolute;
  inset: -48px;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.045) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.045) 1px, transparent 1px);
  background-size: 46px 46px;
  mask-image: radial-gradient(ellipse 75% 75% at 50% 45%, black 30%, transparent 100%);
  -webkit-mask-image: radial-gradient(ellipse 75% 75% at 50% 45%, black 30%, transparent 100%);
  will-change: transform;
  animation: grid-pan 24s linear infinite;
}

/* transform instead of background-position → composited, no per-frame repaint */
@keyframes grid-pan {
  from { transform: translate3d(0, 0, 0); }
  to { transform: translate3d(46px, 46px, 0); }
}

.orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(90px);
  opacity: 0.5;
  will-change: transform;
}

.orb-cyan {
  width: 460px;
  height: 460px;
  background: radial-gradient(circle, rgba(34, 211, 238, 0.55), transparent 70%);
  top: -160px;
  right: -120px;
  animation: drift-a 18s ease-in-out infinite;
}

.orb-violet {
  width: 420px;
  height: 420px;
  background: radial-gradient(circle, rgba(139, 92, 246, 0.5), transparent 70%);
  bottom: -160px;
  left: -100px;
  animation: drift-b 22s ease-in-out infinite;
}

.orb-pink {
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, rgba(244, 114, 182, 0.4), transparent 70%);
  top: 35%;
  left: 40%;
  opacity: 0.32;
  animation: drift-c 26s ease-in-out infinite;
}

@keyframes drift-a {
  0%, 100% { transform: translate(0, 0) scale(1); }
  50% { transform: translate(-50px, 40px) scale(1.12); }
}
@keyframes drift-b {
  0%, 100% { transform: translate(0, 0) scale(1); }
  50% { transform: translate(60px, -30px) scale(1.1); }
}
@keyframes drift-c {
  0%, 100% { transform: translate(0, 0) scale(1); }
  50% { transform: translate(-40px, -50px) scale(0.9); }
}

.bg-scan {
  position: absolute;
  left: 0;
  right: 0;
  top: 0;
  height: 38%;
  background: linear-gradient(to bottom, transparent, rgba(34, 211, 238, 0.05), transparent);
  will-change: transform;
  animation: scan 7s linear infinite;
}

/* transform instead of top → composited, no per-frame layout/paint */
@keyframes scan {
  0% { transform: translate3d(0, -110%, 0); }
  100% { transform: translate3d(0, 285%, 0); }
}

.bg-vignette {
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse 100% 100% at 50% 50%, transparent 55%, rgba(0, 0, 0, 0.55) 100%);
}
</style>
