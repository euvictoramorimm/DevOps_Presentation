# HANDOFF — Apresentação DevOps & Versionamento

> Documento de contexto para continuar o trabalho em um **novo chat**.
> Cole/anexe este arquivo no início da próxima conversa.

---

## 1. O que é este projeto

Apresentação de **~10 minutos** sobre **DevOps & Versionamento**, feita em **Slidev**
(slides em Markdown + Vue), com visual dark "HUD / terminal de DevOps".
Será **publicada via GitHub Pages** e apresentada no PC da escola (abrir a URL no navegador, F11).

- **Stack:** Slidev v52, Vue 3, UnoCSS (vem com o Slidev), Mermaid (git graph), ícones Carbon (`i-carbon:*`).
- **Canvas fixo:** 980×552px (16/9). **Regra de ouro:** conteúdo precisa caber nesse espaço,
  senão **corta** (foi o problema da 1ª versão). Manter slides centrados e compactos.
- **Idioma:** Português (BR).

### Comandos

```bash
npm install                                   # instalar deps
npm run dev                                   # preview local em http://localhost:3030
npm run build -- --base /DevOps_Presentation/ # build p/ GitHub Pages (gera dist/)
npm run export                                # PDF de backup (precisa playwright-chromium)
npx slidev export --format png --output exports   # PNGs p/ revisar proporções
```

> **Dica de verificação visual:** exportar PNG e abrir as imagens é a forma mais confiável
> de checar se algo está cortando, já que o canvas é fixo.

---

## 2. Estrutura de arquivos (só o que é nosso)

```
DevOps_Presentation/
├─ slides.md                 # OS 9 SLIDES (conteúdo + headmatter)
├─ global-bottom.vue         # Fundo animado global (grid, orbes, scanline, vinheta)
├─ global-top.vue            # HUD global (brackets nos cantos + barra com contador)
├─ styles/index.css          # DESIGN SYSTEM: tokens, fontes, classes, TRANSIÇÕES
├─ components/
│  ├─ PipelineFlow.vue       # Pipeline horizontal animado (Git→CI→Build→CD→Monitor)
│  ├─ CalmsStrip.vue         # Faixa CALMS (5 letras)
│  ├─ GlassCard.vue          # Card de vidro com glow por cor (prop accent + glow)
│  └─ TerminalWindow.vue     # Janela estilo terminal macOS (title + slot)
├─ .github/workflows/deploy.yml  # Deploy automático no GitHub Pages
├─ package.json
├─ README.md
└─ .gitignore                # ignora node_modules, dist, exports, etc.
```

Camadas globais (não precisam ser importadas — o Slidev detecta pelo nome do arquivo):
`global-bottom.vue` fica **atrás** de todo slide; `global-top.vue` fica **na frente**.
Por isso o fundo animado **não empurra o layout** (foi a correção do bug de corte).

---

## 3. Os 9 slides (em `slides.md`)

1. **Capa** — título "DevOps & Versionamento" + linha de terminal `git push`
2. **Problema** — 4 dores em grid 2×2 (`layout: center`)
3. **DevOps + CALMS** — frase + `<CalmsStrip />`
4. **Git** — 3 conceitos + git graph Mermaid (`layout: two-cols`)
5. **CI/CD** — duas colunas (`layout: two-cols`)
6. **Pipeline** (o coração) — `<PipelineFlow />` + `<TerminalWindow>` com YAML
7. **Container** — analogia da mala + terminal docker (`layout: two-cols`)
8. **Antes vs Depois** + 3 passos pra começar
9. **Encerramento** — "Versiona no Git, valida no CI, entrega no CD"

Cada slide tem **notas do palestrante** em comentário `<!-- ... -->` no final.

---

## 4. Design system atual (referência)

### Fontes (a MUDAR — ver seção 6)
Definidas em **3 lugares**:
- `slides.md` headmatter → `fonts: { sans: Space Grotesk, serif: Syne, mono: JetBrains Mono }`
- `styles/index.css` (topo) → `@import url('...Syne...Space+Grotesk...JetBrains+Mono...')`
- `styles/index.css` → `body`/`.slidev-layout` usam **Space Grotesk**;
  `h1,h2,h3` usam **Syne**; `code/pre/.mono` usam **JetBrains Mono**.
- ⚠️ Vários **componentes** também referenciam `'Syne'` e `'JetBrains Mono'` hardcoded
  (PipelineFlow `.lbl`, CalmsStrip `.letter`, TerminalWindow, global-top). Trocar a fonte
  exige atualizar esses lugares também (ou centralizar via variável CSS).

### Cores (tokens em `styles/index.css :root`)
`--cyan #22d3ee` · `--violet #8b5cf6` · `--green #34d399` · `--amber #fbbf24` · `--pink #f472b6`
· fundo `--bg #04060d`. Gradiente principal: cyan→violet→pink (`.gradient-text`).

### Transições (a ACELERAR — ver seção 6)
Em `styles/index.css`:
- **`.fade-blur-*`** (default, no headmatter `transition: fade-blur`): `transition: ... 0.55s ...`
  com `filter: blur(12px)` + `transform: scale(...)`. **O `blur` é caro** e é o principal
  suspeito da sensação de "10 fps"/travado.
- **`.glitch-*`** (slides 2 e 6): animações de 0.6s / 0.45s com `skewX` + blur.
- Slides individuais usam `transition: slide-left` ou `transition: glitch` no frontmatter.

### Classes utilitárias úteis
`.chip` (+ `.chip-cyan/violet/green/amber/pink`), `.gradient-text`, `.gradient-text-cool`,
`.glass` / `.glass-strong`, `.glow-line`, `.mono-label`, `.kicker-line`, `.t-cyan` etc.

---

## 5. Deploy (GitHub Pages)

1. `git add . && git commit -m "..." && git push origin main`
2. No GitHub: **Settings → Pages → Source: GitHub Actions**
3. O workflow `.github/workflows/deploy.yml` builda com
   `--base /<nome-do-repo>/` e publica.
4. URL final: `https://<usuario>.github.io/DevOps_Presentation/`
   (se o repo tiver outro nome, o `--base` se ajusta sozinho ao nome do repo).

> Ainda **não foi feito commit/push** — o projeto está só local.

---

## 6. ⭐ PENDÊNCIAS PARA O PRÓXIMO CHAT (pedidos do usuário)

O usuário gostou do layout/estrutura, mas pediu **3 mudanças**:

### 6.1. Trocar a tipografia / estilo de fonte
- **Não gostou** das fontes atuais (Syne + Space Grotesk).
- Definir uma nova direção tipográfica. Sugestões a propor (decidir com o usuário):
  - Mais "tech/limpa": `Inter` ou `Geist` (corpo) + `Space Grotesk`/`Sora` (títulos)
  - Mais "dev/mono-statement": títulos em mono pesada (`JetBrains Mono`/`Geist Mono`)
  - Mais "editorial moderna": `Clash Display`/`Sora` títulos + `Inter` corpo
- **Atualizar nos 3 lugares** da seção 4 (headmatter, `@import`, regras CSS) **e** nos
  componentes que têm fonte hardcoded. Ideal: criar variáveis CSS
  (`--font-display`, `--font-body`, `--font-mono`) em `:root` e referenciá-las em todo lugar,
  pra facilitar trocas futuras.

### 6.2. Transições estão MUITO LENTAS ("parecem 10 fps")
- Causa provável: `filter: blur()` em tela cheia + durações de 0.55s.
- Ações recomendadas:
  - Reduzir durações para ~**0.25–0.35s**.
  - **Remover ou reduzir muito o `blur`** das transições (`.fade-blur-*` e `.glitch-*`);
    preferir só `opacity` + `transform: translate/scale` (animação composta na GPU = suave).
  - Considerar trocar o default para algo leve: `fade` puro ou `slide-left` enxuto.
  - Revisar o `.glitch` (skew+blur) — pode ser a parte mais pesada.
  - Testar fps no `npm run dev` depois de ajustar.

### 6.3. Tirar o "10 min" da capa
- Em `slides.md`, **slide 1 (capa)**, no chip:
  `<div ... class="chip chip-cyan mb-7"><span class="dot-live" /> system · online · 10 min</div>`
  → remover o `· 10 min` (deixar algo como `system · online`, ou repensar o texto do chip).
- (Opcional) headmatter tem `duration: 10min` e `info:` mencionando 10 min — **não aparecem
  no slide**, são só metadados; pode deixar ou limpar.

---

## 7. Notas / decisões já tomadas

- **playwright-chromium** está instalado (devDep) — serve para `npm run export` (PDF de backup)
  e para exportar PNGs de revisão. Vive só em `node_modules` (gitignored). Manter, salvo se
  o usuário quiser instalação mais leve (`npm uninstall playwright-chromium`).
- O **contador do HUD** (canto sup. direito, ex: `03 / 09`) usa `useNav()` e **funciona ao vivo**
  no navegador, mas **não aparece nos PNGs exportados** (limitação do export sem `--per-slide`).
  Não é bug.
- Já houve limpeza dos arquivos de template (`Counter.vue`, `pages/`, `snippets/` removidos).
- Último `npm run build` rodou **sem erros**.
```
