# Como contribuir

Obrigado pelo interesse em melhorar o **youtube-chat-bot**! Contribuições são
feitas via branch e Pull Request.

## Antes de começar

- Abra uma issue para alinhar a mudança antes de investir em código.
- **Nunca** cole chaves de API, senhas, `config.yaml` real ou dados do canal.
  Use `config.yaml.example` com valores fictícios.

## Ambiente de desenvolvimento

Requisitos: **Python 3.11+** (o CI usa 3.12).

```bash
python -m venv .venv
pip install -e ".[dev]" ruff mypy pytest-cov
python -m pytest        # testes + cobertura mínima
ruff check src tests
mypy src
```

## Pull requests

- Um assunto por PR, CI verde e CHANGELOG atualizado.
- Não altere o README sem alinhar antes com o mantenedor.
