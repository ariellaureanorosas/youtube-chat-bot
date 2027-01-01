# Changelog

Todas as mudanças notáveis deste projeto são documentadas aqui.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-br/1.1.0/) e o
projeto adere ao [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [Não publicado]

### Adicionado

- CI no GitHub Actions (lint, tipagem, testes e cobertura) e CodeQL.
- Cobertura mínima exigida de 55% no núcleo lógico (GUI, login, OBS e a
  camada de navegador do Playwright ficam fora do escopo, declarado no
  `pyproject.toml`).
- Governança: changelog, guia de contribuição, código de conduta, política
  de segurança, templates de issue/PR e Dependabot.

### Corrigido

- Envio de mensagem no chat: o Enter era pressionado no frame, que não tem
  `keyboard` no Playwright; agora usa o teclado da página.
- Teste `test_enabled_by_default` contradizia o comportamento sem chave de
  API e falhava fora da máquina do autor.
- Lint expandido do Ruff e mypy com zero erros.

## [1.1.0]

Versão anterior a este changelog.
