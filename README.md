# DevOps & Versionamento — Apresentação Slidev

Apresentação de **10 minutos** sobre DevOps e versionamento, construída com [Slidev](https://sli.dev) e publicada no GitHub Pages.

## Desenvolvimento local

```bash
npm install
npm run dev
```

Abre em `http://localhost:3030` — use `→` ou `Space` para avançar os slides.

## Publicar no GitHub Pages

1. Faça push deste repositório para o GitHub
2. Vá em **Settings → Pages → Build and deployment**
3. Selecione **GitHub Actions** como source
4. O workflow `.github/workflows/deploy.yml` publica automaticamente a cada push na branch `main`

URL da apresentação:

```
https://<seu-usuario>.github.io/DevOps_Presentation/
```

> Se o nome do repositório for diferente, o workflow ajusta o `base` automaticamente.

## No dia da apresentação

Abra a URL no navegador da escola e pressione **F11** (tela cheia). Funciona offline após o primeiro carregamento, desde que a página já esteja em cache — recomendado abrir antes da aula com internet.

## Exportar PDF (backup)

```bash
npm run export
```

Gera um PDF como plano B caso a internet falhe.

## Estrutura

| Arquivo | Descrição |
|---------|-----------|
| `slides.md` | Conteúdo dos 8 slides |
| `styles/index.css` | Design system (dark, glass, gradientes) |
| `components/` | Componentes visuais (pipeline, CALMS, background) |
| `.github/workflows/deploy.yml` | Deploy automático |
