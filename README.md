# 🎮 InputForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/inputforge/actions/workflows/ci.yml/badge.svg)

**Editor de controles e remapeamento para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. Monte as **ações** do seu jogo (mover, pular, atacar, interagir…) por **categoria** (movimento, combate, interface) e **tipo** (botão ou eixo +/−), ligue cada uma ao **teclado** (com captura real da tecla, usando `e.code`), **mouse** (botões e rodinha), **gamepad** (botões nomeados Xbox/PlayStation, tipo `A / ✕`) e **toque** (botões virtuais nomeados) — com **detecção de conflitos**, **teclado visual ABNT2**, **desenho do gamepad**, **área de teste ao vivo** e exportação em JSON, JavaScript e Markdown.

👉 **Use agora:** https://allyxzs.github.io/inputforge/

![Demonstração: o exemplo Controles de Aurel — lista de ações, teclado visual com a tecla J em conflito e o gamepad, teste ao vivo com ações acesas e o painel de conflitos/QA](assets/demo.gif)

## Capturas

![Lista de ações do exemplo: 14 ações com selos de categoria e as ligações de cada uma — Atacar e Especial com alerta de conflito, Emote sem ligação](assets/print-acoes.png)

![Teclado visual ABNT2 simplificado com teclas coloridas por categoria e a tecla J com contorno vermelho de conflito, ao lado do gamepad em SVG com os botões ligados e o nome de cada ação](assets/print-teclado.png)

![Teste ao vivo: Mover para cima, Eixo horizontal (+), Pular e Atacar acesos com contador ×1 e o registro de eventos; o painel avisa que nenhum gamepad está conectado](assets/print-teste.png)

## Como usar

1. **Comece pelo exemplo** — a página abre com **“Controles de Aurel”**, um conjunto genérico de **14 ações** (exemplo para brincar sem medo, **não é cânone** de nenhum jogo), com **1 conflito plantado** (Atacar e Especial na mesma tecla `KeyJ`) e **1 ação sem ligação** (Emote) para o QA mostrar o que sabe fazer.
2. **Edite as ações** 🕹 — crie, edite, duplique e exclua ações: nome, **categoria**, **tipo** (botão ou eixo com lados positivo/negativo) e as ligações de cada dispositivo. No teclado, clique em **pressionar tecla** e aperte a tecla de verdade — vale segurar Ctrl/Alt para combos como `Ctrl+KeyW`, e **Esc cancela**. No mouse, **capturar** pega o próximo clique ou giro da rodinha.
3. **Confira conflitos e QA** ⚠️ — a lista de problemas é **clicável** e leva direto à ação. O teclado visual e o gamepad acendem as entradas ligadas com a cor da categoria, e tecla em conflito ganha contorno vermelho com ⚠.
4. **Aplique um preset de esquema** ⌨ — **WASD**, **Setas**, **Canhoto (IJKL)** ou **Só gamepad**, com confirmação antes de trocar. Os três primeiros trocam as teclas das ações conhecidas (mover, pular, atacar, interagir…) sem mexer em mouse/gamepad/toque; ações fora do esquema **mantêm** as ligações. O “Só gamepad” limpa teclado/mouse/toque de todas e garante os botões de gamepad das ações conhecidas.
5. **Teste ao vivo** 🔴 — aperte as teclas e clique com o mouse de verdade: a ação ligada **acende**, o contador sobe e o evento (ação, entrada, pressionou/soltou, horário) entra no registro. Com um **gamepad conectado**, os botões e analógicos também acendem via Gamepad API.
6. **Exporte e importe** ⬇ — **JSON do projeto** (para reimportar aqui), **JSON simples**, **código JavaScript** pronto para colar no jogo e **tabela Markdown** para documentar. O conjunto fica salvo automaticamente no navegador e dá para guardar versões na **biblioteca**.

## Conflitos e QA

O QA automático confere, a cada edição:

| Problema | Severidade | Quando acontece |
|---|---|---|
| `conflito` | **erro** se mesma categoria, **aviso** se categorias diferentes | a mesma entrada (tecla, botão do mouse, gamepad ou toque) ligada a 2+ ações |
| `sem-ligacao` | erro | ação sem nenhuma ligação em nenhum dispositivo |
| `eixo-incompleto` | erro | ação de eixo sem ligação no lado positivo (+) ou no negativo (−) |
| `reservada` | aviso | tecla reservada do navegador, como `F5`, `F12`, `Ctrl+KeyW`, `Ctrl+KeyT`, `Alt+F4` |
| `nome-duplicado` | erro | duas ações com o mesmo nome |

No exemplo, o QA encontra exatamente **2 problemas**: o conflito plantado `KeyJ` entre Atacar e Especial (erro, mesma categoria: combate) e o Emote sem ligação.

API pública para usar/depurar no console: `window.InputForge = { state(), getSet(), loadPreset(), actions(), qa(), conflitos(), aplicarPreset('wasd'|'setas'|'canhoto'|'gamepad'), exportProject(), exportSimpleJSON(), exportJS(), exportMarkdown(), importProject(texto), selectAction(nome), addAction(), duplicateAction(), deleteAction(), startCapture(caminho), simularTecla(codigo, pressionou), simularMouse(valor, pressionou), simularGamepad(valor, pressionou), testState(), clearTest(), version: "1.0.0" }`.

## Formatos de exportação

- **JSON simples**: `{ "Pular": { "teclado": "Space", "mouse": "", "gamepad": "A / ✕", "toque": "Botão pular" }, … }`. Tecla principal + alternativa viram lista (`["KeyW", "ArrowUp"]`); ação de eixo vira `{ "teclado": { "positivo": …, "negativo": … }, … }` em cada dispositivo.
- **Código JavaScript**: mapa `CONTROLES` (ação → códigos `e.code`; eixo vira `"Eixo horizontal (+)"` / `"(−)"`) + helper `isDown("Pular")` ouvindo `keydown`/`keyup` com `e.code` — posição física da tecla, então funciona em qualquer layout.
- **Tabela Markdown**: ação, categoria, tipo e as ligações por dispositivo (eixo como `+ … / − …`).
- **JSON do projeto** (formato próprio, validado no import):

```json
{ "app": "inputforge", "version": 1, "name": "Controles de Aurel",
  "actions": [ { "name": "Pular", "category": "movimento", "type": "botao",
                 "bindings": { "teclado": { "principal": "Space", "alternativa": "" },
                               "mouse": "", "gamepad": "A / ✕", "toque": "Botão pular" } } ] }
```

Importações inválidas são **recusadas sem trocar o conjunto atual**: JSON de outro app, arquivo que não é JSON, ação duplicada, categoria ou tipo inválidos e ligação inválida (tecla que não é um `e.code` válido, mouse ou gamepad fora das listas).

## Limites honestos

- **Gamepad depende do navegador e do dispositivo**: o teste ao vivo usa a Gamepad API (polling de botões e analógicos com limiar de 0,5) e **não foi testado com um controle físico** — só o estado “nenhum gamepad conectado” e a lógica de mapeamento foram verificados. Alguns navegadores só expõem o controle depois de apertar um botão dele.
- **Teclado visual é um ABNT2 simplificado**: fileiras principais, setas e espaço, sem teclado numérico nem teclas multimídia. Teclas fora do desenho continuam valendo nas ligações, só não aparecem no teclado visual.
- **Toque é só nomeação**: os botões virtuais são nomes livres para documentar/exportar — não há área de toque jogável nem editor de posição/tamanho dos botões na tela.
- **Combos são só com modificadores** (Ctrl/Alt/Shift/Meta + tecla); não há sequências de teclas nem ligações de “segurar por X ms”.
- **Biblioteca e autosave só neste navegador** (localStorage, chave `inputforge:v1`) — exporte o JSON do projeto para guardar/compartilhar de verdade.
- O conjunto **“Controles de Aurel” é um exemplo genérico, não-cânone**, feito só para demonstrar os recursos (inclusive o conflito e a ação sem ligação plantados de propósito).

---

Feito com 💜 pela família Forge — arquivo único `index.html`, zero dependências.
