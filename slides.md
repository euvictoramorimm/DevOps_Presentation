---
theme: default
title: DevOps & Versionamento
info: Do commit ao deploy — uma jornada DevOps em 10 minutos.
class: text-center
canvasWidth: 980
aspectRatio: 16/9
colorSchema: dark
mdc: true
routerMode: hash
transition: fade-blur
duration: 10min
fonts:
  sans: Inter
  serif: Sora
  mono: JetBrains Mono
drawings:
  persist: false
---

<!-- ===================== 01 · COVER ===================== -->
<div class="h-full flex flex-col items-center justify-center text-center">

<div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { duration: 700 } }" class="chip chip-cyan mb-7">
  <span class="dot-live" /> system · online
</div>

<h1 v-motion :initial="{ opacity: 0, y: 40 }" :enter="{ opacity: 1, y: 0, transition: { delay: 150, duration: 800 } }" class="text-7xl! leading-none! mb-3">
  <span class="gradient-text">DevOps</span>
</h1>

<h2 v-motion :initial="{ opacity: 0, y: 30 }" :enter="{ opacity: 1, y: 0, transition: { delay: 350, duration: 800 } }" class="text-3xl! font-normal! opacity-80 mb-8">
  & Versionamento
</h2>

<div v-motion :initial="{ opacity: 0, scaleX: 0 }" :enter="{ opacity: 1, scaleX: 1, transition: { delay: 650, duration: 600 } }" class="glow-line w-56 mb-8" />

<div v-motion :initial="{ opacity: 0 }" :enter="{ opacity: 1, transition: { delay: 900, duration: 600 } }" class="mono text-sm opacity-50">
  <span class="t-green">~/code</span> <span class="t-cyan">$</span> git push origin main <span class="cursor">▋</span>
</div>

</div>

<style>
.dot-live { width: 7px; height: 7px; border-radius: 50%; background: #34d399; box-shadow: 0 0 10px #34d399; display: inline-block; animation: blk 1.4s infinite; }
.cursor { animation: blk 1s steps(2) infinite; color: #22d3ee; }
@keyframes blk { 50% { opacity: 0.2; } }
.mono { font-family: var(--font-mono); }
</style>

<!--
Abrir com energia: "Em 10 minutos vamos do commit até produção."
-->

---
layout: center
transition: glitch
---

<!-- ===================== 02 · PROBLEMA ===================== -->
<div class="w-full max-w-4xl mx-auto">

<div class="mono-label mb-3"><span class="kicker-line" />01 — o problema</div>

<h1 class="text-5xl! mb-8">Sexta, <span class="gradient-text">18h</span>. Hora do deploy.</h1>

<div class="grid grid-cols-2 gap-4">

<GlassCard v-click accent="amber" glow>
  <div class="flex items-center gap-3">
    <div class="i-carbon:terminal text-2xl t-amber shrink-0" />
    <div class="text-left">
      <div class="font-bold">Deploy manual</div>
      <div class="text-xs opacity-55">SSH, copiar arquivo na mão e rezar</div>
    </div>
  </div>
</GlassCard>

<GlassCard v-click accent="pink" glow>
  <div class="flex items-center gap-3">
    <div class="i-carbon:laptop text-2xl t-pink shrink-0" />
    <div class="text-left">
      <div class="font-bold">"Na minha máquina funciona"</div>
      <div class="text-xs opacity-55">Ambientes diferentes, surpresas em produção</div>
    </div>
  </div>
</GlassCard>

<GlassCard v-click accent="violet" glow>
  <div class="flex items-center gap-3">
    <div class="i-carbon:group text-2xl t-violet shrink-0" />
    <div class="text-left">
      <div class="font-bold">Silos Dev × Ops</div>
      <div class="text-xs opacity-55">Um joga código, o outro apaga incêndio</div>
    </div>
  </div>
</GlassCard>

<GlassCard v-click accent="cyan" glow>
  <div class="flex items-center gap-3">
    <div class="i-carbon:locked text-2xl t-cyan shrink-0" />
    <div class="text-left">
      <div class="font-bold">Medo de mexer</div>
      <div class="text-xs opacity-55">"Não toca que tá funcionando"</div>
    </div>
  </div>
</GlassCard>

</div>

<p v-click class="text-center mt-7 text-lg opacity-80">DevOps existe para <strong class="t-cyan">matar esse medo</strong>.</p>

</div>

<!--
Perguntar à plateia: "Quem já ouviu 'não mexe que tá funcionando'?" — pausa.
-->

---
layout: center
---

<!-- ===================== 03 · DEVOPS / CALMS ===================== -->
<div class="w-full max-w-4xl mx-auto text-center">

<div class="mono-label mb-3"><span class="kicker-line" />02 — o que é devops</div>

<h1 class="text-4xl! mb-2">Entregar <span class="gradient-text">pequeno</span>, frequente e seguro</h1>
<p class="opacity-55 mb-8">Não é ferramenta — é cultura + automação + feedback. O modelo <strong>CALMS</strong>:</p>

<CalmsStrip />

<p v-click class="mt-8 text-sm opacity-60">Hoje o foco prático: <strong class="t-cyan">Git</strong> (versionar) + <strong class="t-violet">Pipeline</strong> (automatizar)</p>

</div>

<!--
CALMS em 20s. Cultura é a base; hoje mostramos a automação que torna possível.
-->

---
layout: two-cols
layoutClass: gap-8 px-14
transition: slide-left
---

<!-- ===================== 04 · GIT ===================== -->
<div class="mono-label mb-3"><span class="kicker-line" />03 — versionamento</div>

<h1 class="text-4xl! mb-5">Git é o <span class="gradient-text">contrato</span> da equipe</h1>

<div class="flex flex-col gap-3">

<GlassCard v-click accent="cyan">
  <div class="flex items-center gap-3 text-left">
    <div class="i-carbon:commit text-xl t-cyan" />
    <div><div class="font-bold text-sm">Commit</div><div class="text-xs opacity-50">cada mudança registrada com autor</div></div>
  </div>
</GlassCard>

<GlassCard v-click accent="violet">
  <div class="flex items-center gap-3 text-left">
    <div class="i-carbon:branch text-xl t-violet" />
    <div><div class="font-bold text-sm">Branch</div><div class="text-xs opacity-50">trabalho em paralelo sem conflito</div></div>
  </div>
</GlassCard>

<GlassCard v-click accent="green">
  <div class="flex items-center gap-3 text-left">
    <div class="i-carbon:pull-request text-xl t-green" />
    <div><div class="font-bold text-sm">Pull Request</div><div class="text-xs opacity-50">revisão antes do merge</div></div>
  </div>
</GlassCard>

</div>

::right::

<div class="flex flex-col justify-center h-full">

```mermaid {scale: 0.8}
gitGraph
  commit id: "init"
  branch feature
  commit id: "feat: login"
  commit id: "fix: bug"
  checkout main
  merge feature id: "PR #42"
  commit id: "deploy"
```

<p class="text-center text-xs opacity-45 mt-3 mono">"quem mudou isso?" → resposta em 10s</p>

</div>

<!--
Sem versionamento não há rastreabilidade nem colaboração segura.
-->

---
layout: two-cols
layoutClass: gap-8 px-14
---

<!-- ===================== 05 · CI/CD ===================== -->
<div class="mono-label mb-3"><span class="kicker-line" />04 — automação</div>

<h1 class="text-4xl! mb-5"><span class="gradient-text-cool">CI</span> · integração</h1>

<GlassCard accent="green" glow>
  <div class="text-left text-sm opacity-75 leading-relaxed">
    Cada commit dispara <strong>testes automáticos</strong>. O erro aparece em <strong class="t-green">minutos</strong> — não na frente do cliente.
  </div>
</GlassCard>

<div v-click class="flex gap-2 flex-wrap mt-4">
  <span class="chip chip-green">test</span>
  <span class="chip chip-cyan">lint</span>
  <span class="chip chip-violet">build</span>
</div>

::right::

<h1 class="text-4xl! mb-5 mt-9"><span class="gradient-text">CD</span> · entrega</h1>

<div class="flex flex-col gap-3">

<GlassCard v-click accent="cyan" glow>
  <div class="text-left"><div class="font-bold text-sm t-cyan">Entrega Contínua</div><div class="text-xs opacity-55">código validado, pronto pra subir a qualquer hora</div></div>
</GlassCard>

<GlassCard v-click accent="violet" glow>
  <div class="text-left"><div class="font-bold text-sm t-violet">Implantação Contínua</div><div class="text-xs opacity-55">deploy em produção 100% automático</div></div>
</GlassCard>

</div>

<!--
Diferenciar Entrega (pronto) vs Implantação (automático). A maioria confunde.
-->

---
layout: center
transition: glitch
---

<!-- ===================== 06 · PIPELINE (hero) ===================== -->
<div class="w-full max-w-4xl mx-auto text-center">

<div class="mono-label mb-2"><span class="kicker-line" />05 — o coração</div>

<h1 class="text-3xl! mb-1">A <span class="gradient-text">linha de montagem</span> do software</h1>
<p class="opacity-50 text-sm mb-6">Todo commit percorre o mesmo caminho — previsível e automático</p>

<PipelineFlow />

<div v-click="6" class="mt-6 max-w-2xl mx-auto">
<TerminalWindow title=".github/workflows/deploy.yml">

```yaml
on: push
jobs:
  ship:
    steps:
      - uses: actions/checkout@v4   # Git
      - run: npm test               # CI
      - run: docker build .         # Container
      - run: kubectl apply -f .     # CD
```

</TerminalWindow>
</div>

</div>

<!--
SLIDE MAIS IMPORTANTE. Percorrer cada etapa. "Automatizar não é mágica — é linha de montagem."
-->

---
layout: two-cols
layoutClass: gap-8 px-14
transition: slide-left
---

<!-- ===================== 07 · CONTAINER ===================== -->
<div class="mono-label mb-3"><span class="kicker-line" />06 — container</div>

<h1 class="text-4xl! mb-5">Mesmo pacote, <span class="gradient-text">qualquer lugar</span></h1>

<GlassCard accent="violet" glow>
  <div class="flex items-center gap-3 text-left">
    <div class="i-carbon:cube text-3xl t-violet" />
    <div><div class="font-bold">Docker</div><div class="text-xs opacity-55">app + dependências num ambiente isolado</div></div>
  </div>
</GlassCard>

<p v-click class="text-sm opacity-60 leading-relaxed mt-4 text-left">
  Como uma <strong class="t-violet">mala padronizada</strong>: cabe no mesmo avião em qualquer aeroporto. Acabou o "na minha máquina funciona".
</p>

::right::

<div class="flex flex-col justify-center h-full gap-4">

<div class="glass-strong p-4 flex items-center justify-between text-xs">
  <div class="flex flex-col items-center gap-1"><div class="i-carbon:laptop text-2xl opacity-50" /><span class="opacity-50">dev</span></div>
  <div class="i-carbon:arrow-right opacity-30" />
  <div class="flex flex-col items-center gap-1"><div class="i-carbon:cube text-2xl t-violet" /><span class="t-violet">image</span></div>
  <div class="i-carbon:arrow-right opacity-30" />
  <div class="flex flex-col items-center gap-1"><div class="i-carbon:cloud text-2xl opacity-50" /><span class="opacity-50">prod</span></div>
</div>

<TerminalWindow title="docker">

```bash
docker build -t app .
docker run app
```

</TerminalWindow>

</div>

<!--
Container em 1 minuto. Não aprofundar Kubernetes.
-->

---
layout: center
---

<!-- ===================== 08 · ANTES x DEPOIS + CTA ===================== -->
<div class="w-full max-w-4xl mx-auto">

<div class="mono-label mb-3 text-center"><span class="kicker-line" />07 — o resultado</div>

<h1 class="text-4xl! mb-6 text-center">Antes <span class="opacity-40">vs</span> <span class="gradient-text-cool">Depois</span></h1>

<div class="grid grid-cols-2 gap-5">

<div class="glass p-5 border-l-2! border-red-400/60">
  <div class="mono-label mb-3">antes</div>
  <ul class="space-y-2 text-sm opacity-75">
    <li class="flex gap-2"><span class="text-red-400">✗</span> deploy manual via SSH</li>
    <li class="flex gap-2"><span class="text-red-400">✗</span> medo de sexta-feira</li>
    <li class="flex gap-2"><span class="text-red-400">✗</span> "quem mudou isso?"</li>
    <li class="flex gap-2"><span class="text-red-400">✗</span> ambientes diferentes</li>
  </ul>
</div>

<div v-click class="glass p-5 border-l-2! border-green-400/60">
  <div class="mono-label mb-3">depois</div>
  <ul class="space-y-2 text-sm opacity-75">
    <li class="flex gap-2"><span class="t-green">✓</span> pipeline automatizado</li>
    <li class="flex gap-2"><span class="t-green">✓</span> deploy diário e confiante</li>
    <li class="flex gap-2"><span class="t-green">✓</span> histórico completo no Git</li>
    <li class="flex gap-2"><span class="t-green">✓</span> paridade total com container</li>
  </ul>
</div>

</div>

<div v-click class="glass-strong mt-6 p-4 flex items-center justify-around text-center">
  <div><div class="text-xl font-bold t-cyan">1</div><div class="text-xs opacity-55">Git + PR</div></div>
  <div class="opacity-20">→</div>
  <div><div class="text-xl font-bold t-violet">2</div><div class="text-xs opacity-55">CI nos PRs</div></div>
  <div class="opacity-20">→</div>
  <div><div class="text-xl font-bold t-green">3</div><div class="text-xs opacity-55">1 deploy automático</div></div>
</div>

</div>

<!--
Comece amanhã com 3 passos simples.
-->

---
layout: center
class: text-center
transition: fade-blur
---

<!-- ===================== 09 · ENCERRAMENTO ===================== -->
<div class="flex flex-col items-center justify-center">

<div class="mono text-xs opacity-40 mb-6">
  <span class="t-green">~/code</span> <span class="t-cyan">$</span> git push <span class="t-green">→ deploy ✓</span>
</div>

<h1 class="text-5xl! leading-tight! mb-6">
  Versiona no <span class="t-cyan">Git</span>,<br/>
  valida no <span class="t-green">CI</span>,<br/>
  entrega no <span class="t-violet">CD</span>.
</h1>

<div class="glow-line w-56 mb-6" />

<p v-motion :initial="{ opacity: 0 }" :enter="{ opacity: 1, transition: { delay: 300 } }" class="text-xl">
  <span class="gradient-text font-bold">DevOps é jornada, não projeto.</span>
</p>

<p class="mt-6 mono text-xs opacity-40">obrigado · perguntas?</p>

</div>

<!--
Fechar com a frase-âncora repetida. Energia no final.
-->
