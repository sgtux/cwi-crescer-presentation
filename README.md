# OWASP Top 10:2025 — Segurança para devs Java (Slidev)

## Rodar localmente

Requer Node.js LTS.

```bash
npm install
npm run dev        # abre em http://localhost:3030
```

- `slides.md` → configuração global, capa e a ordem dos slides (cada bloco `src:` importa um arquivo de `pages/`)
- `pages/` → conteúdo, um arquivo por seção (dentro de cada arquivo, `---` separa um slide):
  - `01-introducao.md` → agenda, pilares, OWASP, o que mudou, visão geral e glossário
  - `02-…` a `11-…` → Top 10:2025, uma categoria por arquivo (A01 a A10)
  - `12-checklist-e-ctf.md` → mensagem final, checklist, perguntas e o slide do mini CTF
  - `13-recapitulacao.md` → o que vem depois do CTF e recapitulação do Top 10
  - `14-correcao-ctf.md` → **modelo a preencher** com os desafios do CTF (duplique um bloco por desafio)
  - `15-api-top10.md` → OWASP API Security Top 10 (2023)
  - `16-llm-top10.md` → OWASP Top 10 para LLM (2026)
  - `17-encerramento.md` → checklist de APIs e IA, e agradecimento
- `public/img/` → imagens extraídas do PDF do workshop (WebP), usadas como `<img src="/img/…">`
- `style.css` → cores e estilos próprios (carregado automaticamente)
- Notas do apresentador ficam em `<!-- ... -->` no fim de cada slide. Aperte `P` para o modo apresentador.

## Trocar o tema

No topo do `slides.md`, mude a linha `theme:`:

```yaml
theme: seriph        # ou default, apple-basic, bricks, shibainu…
```

Ao rodar `npm run dev`, o Slidev pergunta se quer instalar o tema que falta. Ou instale antes: `npm install @slidev/theme-seriph`.
Galeria de temas: https://sli.dev/resources/theme-gallery

Para mudar só as cores, edite as variáveis em `style.css` (`--owasp-accent`, `--owasp-bg`…).
Algumas opções úteis no topo do `slides.md`:

- `colorSchema: dark` → troque para `light` ou `auto`
- `transition: fade` → também existe `slide-left`, `slide-up`…

Obs.: os layouts `two-cols-header`, `statement` e `end` vêm do tema padrão. A maioria dos temas os herda, mas se algum slide quebrar com outro tema, troque o `layout:` daquele slide.

## Publicar num site

### GitHub Pages (já configurado)
1. Suba esta pasta para um repositório no GitHub (branch `main`).
2. Em **Settings → Pages → Build and deployment**, escolha **GitHub Actions**.
3. A cada push, o workflow em `.github/workflows/deploy.yml` publica em
   `https://<seu-usuario>.github.io/<nome-do-repo>/`

### Netlify ou Vercel
Conecte o repositório no painel. Build: `npm run build`, pasta publicada: `dist`.
Depois adicione um redirecionamento de `/*` para `/index.html` (veja https://sli.dev/guide/hosting).

### Qualquer servidor estático
```bash
npm run build                     # gera a pasta dist/
npm run build -- --base /palestras/owasp/   # se for servir num subcaminho
```

## Exportar para PDF
```bash
npm i -D playwright-chromium
npm run export                    # gera slides-export.pdf
```
