# PORTFOLIO_CONTEXT.md — Documentação Técnica Central

> **Última auditoria:** 17/12/2026  
> **Responsável pela auditoria:** Antigravity (inspeção local em modo somente leitura)  
> **Destinatários:** Dom (proprietário) e Mira (arquitetura, estratégia e revisão técnica)  
> **Finalidade:** Referência técnica fiel da versão atual do portfólio de João Castro antes das próximas evoluções planejadas.

---

## 1. Ambiente Local, Git e Sincronização

| Item | Valor verificado |
| --- | --- |
| **Caminho local** | `C:\Users\domga\OneDrive\Área de Trabalho\portfolio` |
| **Branch atual** | `main` |
| **Commit local (`HEAD`)** | `c886a481a25834045dd907d6566761cf26437a53` (`portfolio README`) |
| **Remoto (`origin`)** | `https://github.com/Domkaio/portfolio.git` (fetch e push) |
| **Commit remoto (`origin/main`)** | `c886a481a25834045dd907d6566761cf26437a53` (100% sincronizado) |
| **Estado do Git (antes deste arquivo)** | Working tree limpa (`nothing to commit`), sem arquivos modificados ou não rastreados |
| **Página publicada** | `https://domkaio.github.io/portfolio/` |
| **Paridade Local × GitHub × Publicado** | **Idênticos em conteúdo.** Os hashes SHA-256 de `index.html`, `style.css` e `script.js` publicados correspondem exatamente aos arquivos locais após normalização de quebra de linha (`CRLF` no Windows local × `LF` no GitHub Pages). |

### Histórico recente relevante (somente leitura)
- `c886a48` — `portfolio README`: restaurou o `README.md` do portfólio.
- `52ae144` — `add comprehensive ColorAid README`: sobrescreveu temporariamente o `README.md` do portfólio com o README do ColorAid (revertido em `c886a48`).
- `0ba5e9d` / `4a2d69d` — `v1.2`: adição do Cat Mine e separação em projetos principais e miniprojetos (`V10.8` no README).
- `7ee65f6` — `v1.1`: remoção das cópias locais dos miniprojetos (`projetos/`), migrando os links para o GitHub Pages e movendo `lamp_on.png` para `assets/project-previews/` (`V10.7` no README).
- `6b29737` — `fix bug`: limpeza de arquivos soltos na raiz subidos em `a2b4227`; porém `git.svg` e `github.svg` permaneceram na raiz por esquecimento.

---

## 2. Estrutura Real de Arquivos e Assets

Arquitetura web estática tradicional, **sem bundler, sem framework frontend e sem `package.json`**.

```text
portfolio/
├── index.html                          (41.211 B | 369 linhas | HTML5 principal)
├── style.css                           (62.368 B | 682 linhas | CSS3 completo)
├── script.js                           (24.396 B | 512 linhas | JS puro em IIFE)
├── README.md                           ( 3.386 B |  61 linhas | Documentação e changelog V10.1–V10.8)
├── PORTFOLIO_CONTEXT.md                (este arquivo — documentação técnica central)
├── git.svg                             (   406 B | NÃO UTILIZADO — duplicata exata de assets/technologies/git.svg)
├── github.svg                          (   621 B | NÃO UTILIZADO — duplicata exata de assets/technologies/github.svg)
└── assets/
    ├── favicon.svg                     (   354 B | Usado em <link rel="icon"> — monograma "JC.")
    ├── ilustracao-perfil.svg           ( 3.275 B | NÃO UTILIZADO — ilustração antiga substituída por foto WebP)
    ├── joao-castro-400.webp            (29.052 B | 400×500 px, VP8 | Usado no srcset do retrato)
    ├── joao-castro-800.webp            (83.022 B | 800×1000 px, VP8 | Usado no src/srcset do retrato)
    ├── project-previews/
    │   └── lamp_on.png                 (48.194 B | 240×360 px, PNG | Usado no card "Lâmpada Interativa")
    └── technologies/
        ├── html.svg                    (   343 B | 32×32 viewBox | Usado no marquee)
        ├── css.svg                     (   362 B | 32×32 viewBox | Usado no marquee)
        ├── javascript.svg              (   540 B | 32×32 viewBox | Usado no marquee)
        ├── python.svg                  (   403 B | 32×32 viewBox | Usado no marquee)
        ├── git.svg                     (   406 B | 32×32 viewBox | Usado no marquee)
        └── github.svg                  (   621 B | 32×32 viewBox | Usado no marquee)
```

### Relacionamento entre arquivos
- `index.html` carrega:
  - Script inline no `<head>` (linhas 17–25): adiciona `html.js` e, quando `(hover: hover) and (pointer: fine)` corresponde, adiciona `html.has-cursor` antes da primeira pintura.
  - Google Fonts (`DM Sans`, `JetBrains Mono`, `Space Grotesk`) via `preconnect` + `<link rel="stylesheet">`.
  - `style.css` (bloqueante no `<head>`).
  - `script.js` com atributo `defer`.
  - `assets/favicon.svg`, `assets/technologies/*.svg` (duplicados em 2 `.marquee-group` para loop infinito), `assets/joao-castro-{400,800}.webp` e `assets/project-previews/lamp_on.png`.
  - Bloco `<noscript><style>.preloader{display:none!important}</style></noscript>` no fim do `<body>`.

---

## 3. Dependências e Integrações Externas

| Dependência / Serviço | Uso | Origem no código |
| --- | --- | --- |
| **Google Fonts** | Fontes `DM Sans` (400–700), `Space Grotesk` (400–700) e `JetBrains Mono` (400, 500, 700) | `index.html:27-29` |
| **FormSubmit** | Envio de mensagens do formulário de contato para `joaobrtcastro@gmail.com` | `index.html:342` (fallback POST) e `script.js:491` (`POST https://formsubmit.co/ajax/joaobrtcastro@gmail.com`) |
| **GitHub / GitHub Pages** | Hospedagem do portfólio, perfil (`Domkaio`), repositórios e demos de todos os 7 projetos (inclui repo de equipe `Kawhan010/BrightFuture`) | `index.html` e `README.md` |

Não há bibliotecas JS externas, CDNs de ícones (ícones são SVGs locais ou caracteres Unicode como `↗`, `⌖`, `⌘`, `◉`, `♠`, `⚑`, `✓`, `↑`) ou frameworks CSS.

---

## 4. Arquitetura do HTML (`index.html`)

### Metadados (`<head>`)
- `lang="pt-BR"`, `charset="UTF-8"`, `viewport="width=device-width, initial-scale=1.0"`.
- `theme-color="#07080f"`, `color-scheme="dark"`.
- `description` e tags Open Graph básicas (`og:type`, `og:title`, `og:description`, `og:locale`).
- **Ausentes:** `og:url`, `og:image`, `twitter:card`, `<link rel="canonical">`.

### Camadas globais e estrutura de seções
1. **Acessibilidade inicial:** `.skip-link` → `#conteudo`.
2. **Camadas globais fixas:** `#preloader`, `#scroll-progress`, `.aurora` (3 esferas desfocadas), `.grain` (SVG noise inline em data-URI), `#cursor-glow`, `#cursor-ring` (com `#cursor-label`), `#cursor-dot`.
3. **Header (`#topo`, `.site-header`):**
   - Marca `.brand` (`JC.` + `JOÃO CASTRO`).
   - Botão mobile `#menu-toggle` (`aria-expanded`, `aria-controls="main-nav"`).
   - Navegação `#main-nav`: `01 Sobre` (`#sobre`), `02 Projetos` (`#projetos`), `03 Habilidades` (`#habilidades`), `Contato ↗` (`#contato`, `.nav-contact`, `data-magnetic`).
4. **Main (`#conteudo`):**
   - **Hero (`#hero-wrap`):** `<canvas id="network">`, apresentação (`#hero-heading`), cargo com texto digitado (`#typed`), descrição, CTAs (`Explorar projetos` e `Meu GitHub`), metadados (`Aracaju, SE · Brasil` | `UNIT · Sistemas de Informação`), janela de código decorativa `.code-window` (`sobre-mim.js`, `data-tilt="7"`), badges flutuantes (`Criatividade & código` e `07 projetos interativos`) e `.scroll-hint`.
   - **Marquee (`.marquee`):** faixa contínua com 6 SVGs (`HTML`, `CSS`, `JavaScript`, `Python`, `Git`, `GitHub`) duplicados em 2 grupos.
   - **Seção 01 — Sobre (`#sobre`):** retrato em `.portrait-border` (`data-tilt="5"`) com `joao-castro-800.webp` / `400.webp`, legenda `JC`, 4 parágrafos bio, 3 cards `.about-highlights > .spot` (Formação, Interesses, Objetivo) e link `Vamos conversar ↗`.
   - **Seção 02 — Projetos (`#projetos`):**
     - Grupo 1 (`#main-projects-title`, `04 projetos`, `.project-grid-main`): VALORANT Hub (`01`), BrightFuture (`02`), Cat Solitaire (`03`), Cat Mine (`04`). Todos usam miniaturas ilustrativas criadas 100% em HTML/CSS (sem imagens externas).
     - Grupo 2 (`#mini-projects-title`, `03 projetos`, `.project-grid-mini`): Calculadora JavaScript (`05`, com `#mini-result-value` animado por JS), Lista de Tarefas (`06`, miniatura HTML/CSS animada), Lâmpada Interativa (`07`, imagem `assets/project-previews/lamp_on.png`).
     - Banner `.github-banner` direcionando para `https://github.com/Domkaio`.
   - **Seção 03 — Habilidades (`#habilidades`):**
     - `.skills-list`: 5 itens (`.skill-item`) com ícone quadrado colorido (`.skill-square`), subtítulo, rótulo qualitativo (`.skill-level`) e 3 barras/pips (`.skill-pips`):
       - HTML (`H`) — Aplicação prática — 3/3 pips
       - CSS (`#`) — Aplicação prática — 3/3 pips
       - JavaScript (`JS`) — Aplicação prática — 3/3 pips
       - Python (`Py`) — Aplicação prática — 2/3 pips
       - Git & GitHub (`G`) — Uso em projetos — 2/3 pips
     - Nota de rodapé `.skills-disclaimer`: *"Indicadores qualitativos de familiaridade, sem notas ou porcentagens."*
     - Card `.learning-card` (`MINHA ABORDAGEM`): *"Tecnologia com propósito."*, 3 passos (`01 Entender`, `02 Desenvolver`, `03 Aprimorar`) e status `.learning-bottom` com `.pulse-dot`.
   - **Seção 04 — Contato (`#contato`):**
     - Coluna esquerda `.contact-info`: orb `</>`, título, texto, 3 blocos `.contact-detail` (Localização, GitHub, E-mail direto `joaobrtcastro@gmail.com` com botão `#copy-email`).
     - Coluna direita `.contact-form-wrap`: `#contact-form` com campos `#name` (2–100 chars), `#email` (até 254 chars), `#message` (10–2000 chars), campos ocultos `_subject`, `_captcha`, `_template`, honeypot `_honey`, botão `#send-button` e `#form-status` (`role="status"`, `aria-live="polite"`).
5. **Footer (`.site-footer`):** marca gigante vazada `João Castro.`, logo `JC.`, copyright com `#year`, link `Voltar ao topo ↑`.
6. **Controles flutuantes:** `#to-top` e `#toast`.

### Inventário de IDs e atributos `data-*`
- **IDs:** `preloader`, `scroll-progress`, `cursor-glow`, `cursor-ring`, `cursor-label`, `cursor-dot`, `topo`, `menu-toggle`, `main-nav`, `conteudo`, `hero-wrap`, `network`, `hero-heading`, `typed`, `sobre`, `about-title`, `projetos`, `projects-title`, `main-projects-title`, `mini-projects-title`, `mini-result-value`, `habilidades`, `skills-title`, `contato`, `contact-title`, `copy-email`, `contact-form`, `name`, `name-error`, `email`, `email-error`, `message`, `message-error`, `send-button`, `form-status`, `year`, `to-top`, `toast`.
- **Atributos `data-*` usados pelo JS/CSS:** `data-hero` (`2`–`6`), `data-hero-word` (`1`, `2`), `data-reveal`, `data-spot`, `data-tilt` (`5`, `7`), `data-magnetic`, `data-email`. *(Nota: `data-cursor-label` é suportado no JS/CSS, mas não está atribuído a nenhum elemento do HTML).*

---

## 5. Identidade Visual e Sistema de Design (`style.css`)

### Variáveis CSS (`:root`, linhas 7–28)

| Variável | Valor | Papel |
| --- | --- | --- |
| `--bg` | `#07080f` | Fundo principal (dark navy quase preto) |
| `--bg-2` | `#0b0d17` | Fundo secundário |
| `--surface` | `#10121f` | Superfície de cards/blocos |
| `--surface-2` | `#161929` | Superfície elevada |
| `--line` | `#262a40` | Bordas padrão |
| `--line-soft` | `#ffffff12` | Bordas translúcidas sutis |
| `--text` | `#f4f5ff` | Texto principal |
| `--muted` | `#a6acc0` | Texto secundário |
| `--muted-2` | `#8b92a8` | Texto terciário / metadados |
| `--purple` | `#a78bfa` | Acento roxo claro |
| `--violet` | `#7c5cf0` | Acento violeta (seleção, glow) |
| `--blue` | `#67e8f9` | Acento ciano (ponto do monograma, foco, cursor, links) |
| `--green` | `#86efac` | Verde de status/sucesso |
| `--amber` | `#fcd34d` | Âmbar (acento Lâmpada) |
| `--grad` | `linear-gradient(110deg, #c4a7ff 0%, #8fb4ff 50%, #67e8f9 100%)` | Gradiente assinatura roxo → azul → ciano |
| `--font` | `'DM Sans', system-ui, -apple-system, 'Segoe UI', Arial, sans-serif` | Corpo de texto |
| `--heading` | `'Space Grotesk', system-ui, -apple-system, 'Segoe UI', Arial, sans-serif` | Títulos e marca |
| `--mono` | `'JetBrains Mono', 'Consolas', 'Courier New', monospace` | Rótulos técnicos, código, tags |
| `--ease` | `cubic-bezier(.22, 1, .36, 1)` | Curva de animação padrão (expo out suave) |

### Cores de destaque específicas por card de projeto (`--accent`)
- VALORANT Hub: `#ff6875`
- BrightFuture: `#81b4ff`
- Cat Solitaire: `#b79bff`
- Cat Mine: `#67e8f9`
- Calculadora JavaScript: `#a78bfa`
- Lista de Tarefas: `#5eead4`
- Lâmpada Interativa: `#fcd34d`

### Breakpoints responsivos
- `min-width: 1100px`: `.project-grid-mini` passa para 3 colunas (`repeat(3, minmax(0, 1fr))`).
- `max-width: 1050px`: redução de `gap` em `.hero`, `.about-grid`, `.skills-grid`, `.project-grid` e fonte de `.code-content` (`11.5px`).
- `max-width: 850px` (tablet): `.hero`, `.about-grid`, `.skills-grid`, `.contact-grid` passam para 1 coluna; `.project-grid` mantém 2 colunas; `.main-nav a i` (números `01/02/03`) ocultos; padding vertical das seções reduzido para `96px`.
- `max-width: 700px`: `.section-heading` empilha título e descrição.
- `max-width: 600px` (mobile): container `min(100% - 32px, 480px)`; ativa `#menu-toggle` e menu dropdown `.main-nav.open`; `.project-grid` passa para 1 coluna; `.scroll-hint` oculto; padding das seções `76px`.
- `max-width: 360px` (mobile estreito): ajustes de tipografia, largura total dos botões do hero e redução das miniaturas `.valorant-preview`, `.bf-preview` e `.cat-preview`.
- `@media (prefers-reduced-motion: reduce)`: desativa `scroll-behavior: smooth`, reduz durações de animações/transições para `.01ms`, pausa marquee, revela `[data-reveal]`/`[data-hero]` imediatamente e oculta `.cursor-glow`.

### Animações CSS (`@keyframes`)
`gradientShift`, `drift1`, `drift2`, `drift3`, `preloaderFailsafe`, `markIn`, `barLoad`, `pulse`, `blink`, `haloPulse`, `lineIn`, `floatA`, `floatB`, `wheel`, `marquee`, `revealFailsafe`, `spin`, `keyTap`, `taskDone`, `taskText`, `lampGlow`, `lampBright`, `menuIn`.

### Elementos da identidade visual JC que devem ser preservados
1. **Monograma `JC.`** com o ponto final em ciano (`#67e8f9`) — presente no preloader, header, footer e `favicon.svg` (no favicon o ponto é `#a18aff`).
2. **Paleta escura com gradiente assinatura** (`#07080f` + `#c4a7ff → #8fb4ff → #67e8f9`) e textura sutil `.grain` + `.aurora`.
3. **Tipografia em 3 camadas:** `Space Grotesk` (display/títulos), `DM Sans` (leitura) e `JetBrains Mono` (rótulos `01 /`, tags, métricas e bloco de código).
4. **Estética de componentes:** cards `.spot` com spotlight reativo na borda/fundo, `.code-window` no hero, miniaturas autorais em CSS puro para projetos, e indicadores qualitativos (sem porcentagens arbitrárias) na seção de habilidades.
5. **Acessibilidade e degradação graciosa:** suporte completo a `prefers-reduced-motion`, fallback sem JS (`html:not(.js)` e `<noscript>`), failsafes CSS para preloader (`4.5s`) e reveal (`7s`).

---

## 6. Funcionalidades JavaScript (`script.js`)

Todo o script está encapsulado em uma **IIFE** em `"use strict"` com helper `safe(fn)` (isola cada módulo em `try/catch`, registrando avisos via `console.warn("[portfolio]", error)` sem quebrar o restante da página).

| Módulo | Linhas | Funcionamento |
| --- | --- | --- |
| **Utilitários** | 10–21 | `CONTACT_EMAIL`, `$`, `$$`, `reduceMotion`, `finePointer` (via `html.has-cursor`), `clamp`, `safe`. |
| **Ano no rodapé** | 24 | Preenche `#year` com `new Date().getFullYear()`. |
| **Preloader & Hero** | 27–47 | Aguarda `window.load` com tempo mínimo de `1000ms` (`0ms` se `reduceMotion`) e failsafe de `3500ms`. Adiciona `.is-done` em `#preloader` e `.is-loaded` em `body`. |
| **Menu mobile** | 50–70 | Alterna `.open` em `#main-nav` e `aria-expanded`/`aria-label` em `#menu-toggle`. Fecha ao clicar em link, pressionar `Escape`, clicar fora ou redimensionar acima de `600px`. |
| **Header, barra de progresso e topo** | 73–105 | Listener `scroll` otimizado com `requestAnimationFrame` (`passive: true`): ativa `.is-scrolled` (`y > 24`), atualiza `scaleX` de `#scroll-progress`, mostra `#to-top` (`y > 700`). Clique em `#to-top` ou `.brand` rola suavemente ao topo. |
| **Reveal ao rolar** | 108–131 | `IntersectionObserver` (`threshold: 0.12`, `rootMargin: "0px 0px -6% 0px"`) aplica `.is-in` em `[data-reveal]` e desobserva. Escalona `--rd` em múltiplos de `110ms` (até `550ms`) por elemento pai. Fallback imediato se não houver `IntersectionObserver`. |
| **Scrollspy** | 134–156 | `IntersectionObserver` (`rootMargin: "-45% 0px -50% 0px"`) define `aria-current="true"` no link da seção visível e limpa ao voltar para `#hero-wrap`. |
| **Texto digitado** | 159–174 | Alterna `["JavaScript", "Python", "Interfaces web", "Lógica & criatividade", "Soluções digitais"]` em `#typed` (inicia após `3200ms`; desativado se `reduceMotion`). |
| **Partículas Canvas** | 177–255 | Renderiza entre 24 e 85 partículas em `#network` com DPR até `2`, linhas entre partículas próximas (`95px`/`130px`), atração suave e linhas ciano (`#67e8f9`) ao cursor (`< 170px`). Pausa quando aba oculta (`visibilitychange`) ou fora do viewport (`IntersectionObserver`). Desenha frame estático se `reduceMotion`. |
| **Spotlight + Tilt 3D** | 258–279 | Atualiza `--mx`/`--my` em `[data-spot], [data-tilt]` (ignora `touch`). Em `finePointer && !reduceMotion`, aplica `perspective(1000px) rotateX/Y` proporcional a `data-tilt` e restaura `rotate(-1.5deg)` em `.code-window` ao sair. |
| **Botões magnéticos** | 282–293 | Em `finePointer && !reduceMotion`, desloca `[data-magnetic]` em `0.22x` / `0.32y` em direção ao ponteiro. |
| **Mini visuais** | 296–305 | Escalona `animationDelay` das teclas `.mini-keys i` (`idx * 0.45s`) e alterna `#mini-result-value` a cada `2600ms` entre `["128", "42", "3.14", "2026", "7"]`. |
| **Cursor personalizado** | 308–361 | Ativo apenas em `finePointer`. Loop `rAF` com interpolação (`0.2` para ring, `0.07` para glow). Detecta estados `is-text`, `is-link`, `is-label` (`[data-cursor-label]`) e `is-down`. |
| **Cópia de e-mail** | 364–402 | Usa `navigator.clipboard.writeText` em contexto seguro com fallback via `<textarea>` + `document.execCommand("copy")`. Atualiza botão para `"Copiado ✓"` e exibe `#toast` por `2200ms`. |
| **Formulário FormSubmit** | 405–511 | Valida nome (`>= 2`), regex de e-mail e mensagem (`>= 10`). Bloqueia envio em `file://`, aplica cooldown de `60s` via `sessionStorage` (`jc-portfolio-contact-last-sent`), checa honeypot `_honey`, envia JSON via `fetch` para `https://formsubmit.co/ajax/joaobrtcastro@gmail.com` com `_captcha: "false"`, `_template: "table"`. Reseta campos somente em caso de sucesso confirmado. |

---

## 7. Auditoria dos Projetos e Links (19 URLs verificadas)

Todos os links externos do `index.html` e `README.md` foram testados em **17/12/2026** e retornaram **HTTP 200 OK**:

| # | Grupo | Projeto | Demo (HTTP) | Repositório (HTTP) | Observações |
| --- | --- | --- | --- | --- | --- |
| 01 | Principal | **VALORANT Hub** | `domkaio.github.io/valorant-hub/` (200) | `github.com/Domkaio/valorant-hub` (200) | Tags temáticas (`Aplicação web`, `Interface interativa`, `Gaming`) em vez de stack técnica. |
| 02 | Principal | **BrightFuture** | `kawhan010.github.io/BrightFuture/login.html` (200) | `github.com/Kawhan010/BrightFuture` (200) | Projeto acadêmico em equipe; hospedado na conta `Kawhan010`. |
| 03 | Principal | **Cat Solitaire** | `domkaio.github.io/cat-solitaire/` (200) | `github.com/Domkaio/cat-solitaire` (200) | Miniatura HTML/CSS própria. |
| 04 | Principal | **Cat Mine** | `domkaio.github.io/cat-mine/` (200) | `github.com/Domkaio/cat-mine` (200) | Miniatura HTML/CSS própria. |
| 05 | Miniprojeto | **Calculadora JavaScript** | `domkaio.github.io/miniprojeto-calculadora/` (200) | `github.com/Domkaio/miniprojeto-calculadora` (200) | Miniatura animada com valores fixos no JS (`"2026"` hardcoded). |
| 06 | Miniprojeto | **Lista de Tarefas** | `domkaio.github.io/miniprojeto-lista-de-tarefas/` (200) | `github.com/Domkaio/miniprojeto-lista-de-tarefas` (200) | Miniatura HTML/CSS animada. |
| 07 | Miniprojeto | **Lâmpada Interativa** | `domkaio.github.io/miniprojeto-lampada/` (200) | `github.com/Domkaio/miniprojeto-lampada` (200) | Único card que usa imagem raster (`assets/project-previews/lamp_on.png`). |

Links gerais também validados com HTTP 200: `https://domkaio.github.io/portfolio/`, `https://github.com/Domkaio`, `https://github.com/Domkaio/portfolio`.

---

## 8. Resultados dos Testes Locais no Navegador

Testado via servidor HTTP local (`python -m http.server 8765 --bind 127.0.0.1`) sem envio real ao FormSubmit:

- **Console e rede:** `0` erros no console; `11/11` recursos locais carregados com HTTP `200 OK`; fontes do Google Fonts renderizadas corretamente.
- **Desktop (`1440×900`):** sem overflow horizontal (`1425px`); preloader finalizado e `body.is-loaded` aplicado; `32/32` elementos `[data-reveal]` ativados ao rolar; scrollspy funcionando nas 4 seções; `#scroll-progress` e `#to-top` operacionais; canvas `#network` renderizado (`1425×890.75px`); `#year` exibindo `2026`; `#copy-email` atualizou estado e disparou `#toast`; validação do formulário exibiu todos os erros e `aria-invalid="true"` com `0` requisições a `formsubmit.co`.
- **Tablet (`768×1024`):** sem overflow horizontal (`753px`); grids ajustados conforme esperado (`.project-grid` em 2 colunas; `.about-grid`, `.skills-grid` e `.contact-grid` em 1 coluna); menu desktop inline visível sem prefixos numéricos.
- **Mobile (`390×844`):** sem overflow horizontal ou clipping (`375px` em todos os 17 seletores verificados); `#menu-toggle` visível; `.scroll-hint` oculto; abertura do menu (`.open` + `aria-expanded="true"`) e fechamento via `Escape` e clique em link validados.

---

## 9. Problemas Confirmados, Inconsistências e Débitos Técnicos

1. **Arquivos órfãos/duplicados no repositório:** `git.svg` e `github.svg` na raiz são cópias idênticas de `assets/technologies/{git,github}.svg` e não são usados; `assets/ilustracao-perfil.svg` também não é usado.
2. **Divergência de `_captcha` no formulário:** `index.html:344` define `value="true"`, enquanto `script.js:485` envia `_captcha: "false"` via AJAX.
3. **CSS e hooks JS sem uso no HTML atual:** `.status-pill`, `.portrait-chip`, `body.is-locked`, `.cursor-dot.is-hidden` e `[data-cursor-label]` / `.cursor-ring.is-label`.
4. **Propriedade CSS duplicada:** `style.css:234` tem `background: #12142200; background: #121422;` em `.portrait-inner`.
5. **Versionamento inconsistente nos comentários/docs:** `style.css` e `script.js` citam `(v5)`, o `README.md` cita `V10.1`–`V10.8` e os commits usam `v1.1` / `v1.2`.
6. **Contagens e ano hardcoded em múltiplos pontos:** `"07 projetos interativos"` (`index.html:112`), `"04 projetos"` (`index.html:161`), `"03 projetos"` (`index.html:284`) e `"2026"` na animação da mini calculadora (`script.js:302`).
7. **Tags do card VALORANT Hub:** usam categorias genéricas em vez de tecnologias, destoando dos outros 6 cards.
8. **Metadados sociais incompletos:** ausência de `og:url`, `og:image`, `twitter:card` e `canonical`.
9. **Scrollspy no botão Contato:** `.nav-contact` não recebe indicador visual diferenciado quando `[aria-current="true"]` no desktop (além da mudança de cor de texto).
10. **Prefixo `-webkit-backdrop-filter`:** presente apenas em `.site-header.is-scrolled`, ausente nos demais componentes com `backdrop-filter` (impacta versões mais antigas do Safari).

---

## 10. Planejamento Futuro (NÃO implementado nesta etapa)

### Tecnologias planejadas para revisão/inclusão
`Python`, `JavaScript`, `HTML5`, `CSS3`, `Lua`, `SQL`, `PySide6`, `Three.js`, `Node.js`, `SQLite`, `Git` e `GitHub`.
- **Requisito definido:** diferenciar claramente tecnologias com **experiência prática** daquelas **em aprendizado**.
- **Pontos do código impactados:** seção `#habilidades` (`.skills-list`), `.marquee` (novos ícones SVG em `assets/technologies/`), `.code-window` no Hero, `#typed` em `script.js`, parágrafo de stack em `#sobre` e `meta description` / `og:description`.

### Novo projeto planejado: ColorAid
- **Pontos do código impactados:** seção `#projetos` (`.project-grid-main`), contagem no cabeçalho (`04` → `05 projetos`), badge do Hero (`07` → `08 projetos interativos`), eventual ajuste de grid para número ímpar de cards principais no desktop (5 cards em grid de 2 colunas deixa 1 card isolado na última linha, a menos que haja card em destaque/span-2 ou mudança de layout) e atualização do `README.md`.

### Pendências que dependem de decisão do Dom e da Mira
1. **Classificação das 12 tecnologias:** exatamente quais entram em *"experiência prática"* e quais entram em *"em aprendizado"* (e se `Git` e `GitHub` ficam separados ou juntos na lista de habilidades).
2. **Escopo do Marquee e do `code-window`:** exibir todas as 12 tecnologias no marquee ou apenas o núcleo principal? Atualizar `sobre-mim.js` e as palavras de `#typed`?
3. **Dados oficiais do ColorAid:** descrição final, categoria, tags de stack, cor `--accent`, link de demonstração (se houver) ou download/GitHub, e estilo da miniatura (CSS puro ou imagem).
4. **Layout da grade com 5 projetos principais:** manter 2 colunas com 1 card em destaque ocupando 2 colunas (`grid-column: span 2`), ou outra disposição?
5. **Limpeza de legado:** autorização para remover `git.svg`, `github.svg` da raiz, `assets/ilustracao-perfil.svg` e seletores CSS não utilizados (`.status-pill`, `.portrait-chip`, etc.).
6. **Formulário (`_captcha`):** confirmar se o comportamento desejado é manter `_captcha: "false"` no AJAX e alinhar o HTML, ou habilitar proteção adicional.
7. **Identidade editorial do `README.md` e SEO:** atualizar o texto acadêmico ("criado para Programação Web Frontend (UNIT)") para posicionamento profissional geral e definir imagem `og:image` para compartilhamento.
