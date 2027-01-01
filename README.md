<div align="center">

# 🤖 YouTube Chat Bot — TV IEBT

**Respostas automáticas e naturais no chat ao vivo, com IA e integração ao OBS Studio.**

[![CI](https://img.shields.io/github/actions/workflow/status/ariellaureanorosas/youtube-chat-bot/ci.yml?branch=master&style=flat-square&label=CI)](https://github.com/ariellaureanorosas/youtube-chat-bot/actions/workflows/ci.yml)
[![CodeQL](https://img.shields.io/github/actions/workflow/status/ariellaureanorosas/youtube-chat-bot/codeql.yml?branch=master&style=flat-square&label=CodeQL)](https://github.com/ariellaureanorosas/youtube-chat-bot/actions/workflows/codeql.yml)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue?style=flat-square)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue?style=flat-square)](https://www.python.org/downloads/)
[![Windows](https://img.shields.io/badge/plataforma-Windows-0078D6?style=flat-square)](#como-usar)

[Como usar](#como-usar) · [Configuração](#configuracao) · [OBS Studio](#obs) · [Problemas comuns](#problemas-comuns) · [Desenvolvimento](#desenvolvimento)

</div>

Bot de chat ao vivo para YouTube que responde automaticamente às mensagens dos
espectadores durante as lives. Usa **Playwright** para automação do chat e
**IA (via API NVIDIA / OpenCode Zen)** para gerar respostas naturais e variadas.

Inclui **interface gráfica com ícone na bandeja do sistema** para controle
facilitado do bot, e **modo OBS integrado** que inicia/para automaticamente
conforme a transmissão ao vivo do OBS Studio — tudo em um único aplicativo.

## ✨ Destaques

- **Respostas inteligentes com IA** — variadas e naturais, nos modos IA total, híbrido (keywords + IA) ou regras fixas.
- **Integração com o OBS Studio** — o bot inicia e para junto com a transmissão ao vivo.
- **Interface gráfica** com ícone na bandeja do sistema (Windows) e editor de configuração embutido.
- **Proteções embutidas**: anti-loop (ignora as próprias mensagens), anti-detecção do navegador, login persistente e rate limiting em 3 camadas (intervalo, por minuto e deduplicação de resposta).
- **Resiliência**: fallback para respostas fixas se a IA falhar, modo manual se o OBS estiver offline, reconexão automática (até 3 tentativas) e cache de IA com limpeza automática.
- **Navegadores suportados**: Brave, Chrome e Chromium.

<a id="como-usar"></a>

## 🚀 Como usar

### 1. Instalar dependências

```bash
pip install -r requirements.txt
pip install -e .              # instala o pacote (entry points + python -m)
playwright install chromium
```

### 2. Configurar a chave de API

Defina a variável de ambiente (NVIDIA ou OpenCode Zen):

```bash
set NVIDIA_API_KEY=sua_chave_aqui
```

Ou crie um arquivo `.env` na raiz do projeto:

```
NVIDIA_API_KEY=sua_chave_aqui
```

> A chave `NVIDIA_API_KEY` também pode ser configurada diretamente em
> `config.yaml` → `ai.api_key` (a `api_key` do config tem prioridade sobre
> a variável de ambiente e o `.env`).

### 3. Fazer login

```bash
python -m youtube_chat_bot.login
```

Isso abre o navegador na página de login do Google. Faça login e feche a janela.
A sessão fica salva em `browser_profile/`.

### 4. Rodar

**Modo GUI (recomendado):**

Clique duas vezes em `dist/YouTubeChatBot.exe` ou execute:

```bash
python -m youtube_chat_bot
```

O ícone aparece na bandeja do sistema (perto do relógio) e a janela abre
automaticamente. Clique com o botão direito na bandeja para acessar o menu:

- **Abrir** — abre a janela com log e configuração
- **Iniciar Bot** — começa a monitorar o chat ao vivo
- **Sair** — fecha o bot completamente

**Modo OBS (inicia/para com a transmissão):**

O modo OBS é integrado ao mesmo aplicativo. Configure no `config.yaml`:

```yaml
obs:
  enabled: true    # ativa modo OBS automático
  host: "localhost"
  port: 4455
  password: "123456"
  poll_interval: 2
```

Com `obs.enabled: true`, o bot:

1. Conecta no OBS WebSocket ao iniciar
2. Mostra "Aguardando transmissão..." na interface
3. Inicia automaticamente quando a transmissão começa
4. Para automaticamente quando a transmissão encerra

Se o OBS não estiver disponível, cai em modo fallback (polling YouTube).

Para forçar o modo OBS independente do config:

```bash
python -m youtube_chat_bot --obs
```

Para iniciar sem mostrar a janela (só bandeja):

```bash
python -m youtube_chat_bot --no-window
```

**Modo console (caso prefira):**

```bash
python -m youtube_chat_bot.bot
```

<a id="configuracao"></a>

## ⚙️ Configuração

Edite o `config.yaml` manualmente ou pela aba "Config" na interface gráfica
(use o [`config.yaml.example`](config.yaml.example) como ponto de partida):

```yaml
channel:
  name: "tviebt"            # @ do canal

ai:
  enabled: true
  mode: ai                  # ai | hybrid | off
  model: poolside/laguna-xs-2.1
  api_url: https://integrate.api.nvidia.com/v1/chat/completions
  # Horários REAIS dos cultos — o bot só responde com estes horários
  culto_horarios:
    - "Quarta-feira - 19:30"
    - "Domingo (manhã) - 10:00"
    - "Domingo (noite) - 18:00"
  # Resposta (sem IA) para perguntas de conteúdo bíblico/doutrinário
  resposta_pergunta_biblica: "Essa é uma ótima pergunta! Procure nossa equipe pastoral na igreja. Deus abençoe! :pray:"
```

> No modo `ai` **não** há fallback para as regras fixas — se a IA não responder
> (SKIP ou falha), nada é postado. As perguntas de **horário** e de
> **conteúdo bíblico** são respondidas de forma determinística (sem depender
> do modelo), evitando que a IA invente horários ou versículos.

### Configuração da IA

O system prompt no `config.yaml` define a personalidade do bot. Por padrão:

- Fala em 1ª pessoa do plural ("nós da TV IEBT")
- Responde apenas quando apropriado (perguntas, orações, saudações)
- Ignora reações emocionais genéricas
- Mantém tom respeitoso e institucional
- Retorna "SKIP" quando não deve responder

<a id="obs"></a>

## 🎥 OBS Studio (opcional)

Para usar o modo OBS, ative o WebSocket no OBS Studio:

1. **OBS Studio → Ferramentas → WebSocket Server Settings**
2. Marque "Enable WebSocket server"
3. Defina uma senha (opcional, mas recomendado)
4. Anote a porta (padrão: 4455)
5. Edite o `config.yaml`:

```yaml
obs:
  enabled: true
  host: "localhost"
  port: 4455
  password: "minha_senha"
  poll_interval: 2
```

### Compilar o .exe (para distribuir)

```bash
scripts\build_exe.bat
```

Gera um único executável em `dist/`:

- `YouTubeChatBot.exe` — versão unificada (GUI + OBS)

<a id="problemas-comuns"></a>

## 🛠 Problemas comuns

**O bot não encontra o navegador:**
O `browser_utils.py` procura Brave, Chrome e Chromium em locais comuns.
Se seu navegador estiver em local diferente, defina a variável:

```
set BROWSER_PATH=C:\caminho\do\seu\navegador.exe
```

**A IA não responde:**

- Verifique se `NVIDIA_API_KEY` está configurada (no `.env`, variável de ambiente ou `ai.api_key` no `config.yaml`)
- Verifique os logs em `logs/`
- Em modo `ai` sem fallback, o bot fica quieto se a API cair

**O chat para de responder:**
O bot tem reconexão automática (até 3 tentativas). Verifique os logs.

**Aparece uma aba "about:blank" e depois a live:**
O bot reutiliza uma única aba do navegador para checar e monitorar a live.
Se ainda vir abas brancas, verifique se há outra instância do bot rodando
(abra o Gerenciador de Tarefas e encerre `YouTubeChatBot.exe` ou `python`).

**A janela não abre:**
O app inicia com a janela visível por padrão. Se usou `--no-window`,
o ícone fica só na bandeja — clique em "Abrir" para mostrar a janela.

<a id="desenvolvimento"></a>

## 💻 Desenvolvimento

**Tecnologias:** Python 3.11+, Playwright (automação de navegador), aiohttp
(cliente HTTP async), IA via API NVIDIA / OpenCode Zen, PySide6 (interface
gráfica), qasync (event loop async + Qt), obsws-python (conexão OBS WebSocket)
e PyYAML.

### Qualidade

O núcleo lógico é coberto por **106 testes**, com **cobertura mínima de 55% exigida no CI** (GUI, login, OBS e a camada de navegador do Playwright ficam fora do escopo, de forma declarada). A verificação inclui **mypy** (tipagem), **Ruff** com regras expandidas e análise de segurança com **CodeQL**, tudo no **CI** do GitHub Actions. As dependências são mantidas pelo **Dependabot**.

```bash
python -m pytest   # testes + cobertura mínima do núcleo
ruff check src tests
mypy src
```

### Arquitetura (Clean Architecture simplificada)

O `bot.py` é um orquestrador fino (~300 linhas) que delega responsabilidades
a módulos especializados:

- **`ResponseRouter`** — decide o que responder: descarte, modo puro, regras,
  detecção de perguntas bíblicas/horários, cooldowns. Não depende de I/O.
- **`MessageStore`** — persiste o histórico de mensagens já respondidas em disco.
  Encapsula leitura/escrita do `responded_messages.json`.
- **`LiveChatClient`** — toda a interação com o browser via Playwright:
  navegar até a live, abrir chat pop-out, detectar canal próprio, extrair
  mensagens do DOM e enviar respostas visuais/JS.
- **`AIResponder`** — integração com a API NVIDIA/OpenAI-compatível.
  Trata retries, parsing e limpeza de respostas do modelo.

<a id="estrutura"></a>

## 🗂 Estrutura do projeto

```
youtube-chat-bot/
  src/youtube_chat_bot/
    __main__.py               Entry point: python -m youtube_chat_bot
    app.py                    Aplicação GUI (janela + bandeja + OBS)
    bot.py                    Orquestrador principal (thin controller)
    ai_responder.py           Integração com IA (NVIDIA / OpenAI-compat)
    response_router.py        Decisão de resposta (descarte, intenções, regras)
    storage.py                Persistência de mensagens processadas
    live_chat.py              Interação com o YouTube (Playwright/DOM)
    browser_utils.py          Detecção do navegador e script anti-detecção
    config.py                 Caminhos (config, perfil, logs) + load_config
    login.py                  Login no Google/YouTube
    gui/
      bot_controller.py       Controla o bot + integração OBS
      main_window.py          Janela principal (log + config + status OBS)
      tray_manager.py         Ícone na bandeja do sistema (PySide6)
      log_handler.py          Redireciona logs para a interface
    obs/
      monitor.py              Monitor OBS WebSocket (streaming start/stop)
  scripts/
    build_exe.bat             Script para compilar o .exe único
    iniciar_bot.bat           Atalho pra iniciar o bot (modo definido no config)
    iniciar_bot_obs.bat       Atalho pra iniciar com modo OBS forçado
  tests/                      Testes unitários
  pyproject.toml              Configuração do projeto (instalação, testes)
  config.yaml.example         Template seguro de configuração
  requirements.txt            Dependências Python
```

---

<div align="center">

Projeto da **TV IEBT** — Igreja Evangélica Batista em Timbi.<br>
Contribuições são bem-vindas — leia o [guia de contribuição](CONTRIBUTING.md) e o [código de conduta](CODE_OF_CONDUCT.md).<br>
Falhas de segurança: siga a [política de segurança](SECURITY.md) (não abra issue pública). Histórico no [CHANGELOG](CHANGELOG.md).<br>
Licenciado sob a **MIT License** — consulte o arquivo [LICENSE](LICENSE).

</div>
