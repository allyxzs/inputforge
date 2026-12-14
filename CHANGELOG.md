# Changelog — InputForge

Todas as mudanças relevantes deste projeto são registradas aqui, em pt-BR.
O formato segue a ideia do [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
e o versionamento semântico.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar pelo teclado: contorno de 3 px na cor de destaque
  do projeto (`:focus-visible`), para deixar claro qual controle está focado.

## [1.0.0]

Versão atual publicada. Recursos conforme descrito no `README.md`:

- Editor de controles e remapeamento para jogos, em arquivo único, zero dependências e pt-BR.
- Ações por categoria (movimento, combate, interface) e tipo (botão ou eixo +/−).
- Ligações para teclado (captura real da tecla, com `e.code`), mouse, gamepad (botões nomeados Xbox/PlayStation) e toque.
- Detecção de conflitos e QA, teclado visual ABNT2, desenho do gamepad e área de teste ao vivo.
- Presets de esquema e exportação em JSON, JavaScript e Markdown, com importação.
- Exemplo inicial “Controles de Aurel”, com 14 ações (genérico, não é cânone de nenhum jogo).
