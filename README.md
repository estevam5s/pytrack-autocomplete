<p align="center">
  <img src="media/icon.png" alt="Logo PyTrack Autocomplete" width="128">
</p>

<h1 align="center">PyTrack Autocomplete</h1>

<p align="center">Autocompletar de Python e criação de projetos, para assinantes da PyTrack.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-autocomplete"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-1.0.1-0078D4"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.85.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-autocomplete">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.pytrack-autocomplete">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/pytrack-autocomplete/issues">Problemas</a>
</p>

## Índice

- [Instalação](#instalação)
- [O que ela faz](#o-que-ela-faz)
- [Plano necessário](#plano-necessário)
- [⌨Comandos](#comandos)
- [Configurações](#configurações)
- [FAQ](#faq)
- [Ecossistema PyTrack](#ecossistema-pytrack)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **PyTrack Autocomplete, Python Pro + Projetos** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.pytrack-autocomplete
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/pytrack-autocomplete/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.pytrack-autocomplete) e usar **Instalar do VSIX** no menu do painel de extensões.

## O que ela faz

### 1. Autocomplete de Python, completo e contextual

Sugestões inteligentes para **todo o Python**, ativadas automaticamente ao abrir um arquivo `.py`:

- **Palavras-chave** da linguagem (`def`, `class`, `async`, `match`, `await`, `yield`…).
- **Builtins**, 70+ funções e tipos (`print`, `len`, `enumerate`, `zip`, `sorted`, `map`, `filter`, `isinstance`…), com **assinatura e descrição** ao lado.
- **Biblioteca padrão**, 25+ módulos (`os`, `sys`, `json`, `datetime`, `pathlib`, `collections`, `itertools`, `functools`, `re`, `math`, `random`, `typing`, `asyncio`, `subprocess`, `logging`, `dataclasses`, `enum`, `hashlib`, `csv`, `shutil`, `uuid`, `base64`…).
- **Membros de módulo** com **reconhecimento de contexto**: digite `os.` e veja `getcwd`, `listdir`, `path`, `environ`…; digite `json.` e veja `loads`, `dumps`…
- **`import` inteligente**: ao escrever `import ` ou `from `, a extensão sugere os módulos disponíveis.
- **Snippets profissionais** (20+): `main`, `class`, `dataclass`, `def`, `adef` (async), `try`, `with`, `prop`, `ctx` (context manager), `test`, `fixture`, `enum`, `typeddict`, comprehensions e mais, com **tab stops** para preencher rápido.

> Funciona junto com o Pylance: a PyTrack adiciona snippets e dicas do ecossistema; o Pylance cuida da análise de tipos do seu código.

### 2. Criar projetos, 28 tipos prontos

Comando **`PyTrack: Criar novo projeto Python…`** (paleta `Ctrl+Shift+P` / `⌘⇧P`). Escolha o tipo, dê um nome e pronto, os arquivos são criados com **conteúdo real**, não stubs:

| Categoria | Tipos de projeto |
|-----------|------------------|
| **API / Web** | FastAPI, FastAPI estruturado, Flask, Django, GraphQL (Strawberry), WebSocket, Cliente HTTP (httpx) |
| **CLI** | Typer, argparse |
| **Dados / IA** | Data Science (pandas), Machine Learning (scikit-learn), RAG com LLM, Streamlit, ETL, Notebook Jupyter |
| **Backend / BD** | Pydantic + Settings, SQLAlchemy 2.0 |
| **Bots** | Telegram, Discord |
| **Automação** | Web Scraping, Script de automação |
| **Fundamentos** | POO (classes, ABC, dataclasses) |
| **Biblioteca** | Pacote PyPI (pyproject) |
| **Qualidade** | Testes com pytest |
| **Performance** | Assíncrono (asyncio) |
| **Jogos / Desktop** | pygame, tkinter |
| **DevOps** | Microsserviço (FastAPI + Docker) |

Cada projeto vem com `requirements.txt`, `.gitignore`, `README.md` e o arquivo principal já aberto.

## Plano necessário

Esta extensão é **exclusiva do plano Completo (R$19/mês)** ou superior (Suprema, Vitalício). Ela verifica seu plano com segurança através da sua conta PyTrack.

### Como ativar
1. Instale a extensão.
2. Abra a paleta de comandos e rode **`PyTrack Autocomplete: Entrar`**.
3. Informe o **e-mail e a senha** da sua conta PyTrack.
4. Pronto, o status na barra inferior mostra **`PyTrack Pro`**.

> **Segurança:** seu token de sessão fica no **SecretStorage** do VS Code (keychain do sistema), nunca em texto puro. A extensão só conversa com `www.pytrack.com.br` para verificar o plano.

Ainda não tem o plano Completo? [Assine aqui](https://www.pytrack.com.br/assinar).

## ⌨Comandos

| Comando | O que faz |
|---------|-----------|
| **PyTrack: Criar novo projeto Python…** | Abre o seletor com os 28 tipos de projeto. |
| **PyTrack Autocomplete: Entrar** | Login + verificação do plano Completo. |
| **PyTrack Autocomplete: Status do plano** | Mostra seu plano e o estado do autocomplete. |
| **PyTrack Autocomplete: Sair** | Remove o token e desativa o autocomplete. |

## Configurações

| Configuração | Padrão | Descrição |
|--------------|--------|-----------|
| `pytrackAutocomplete.enableCompletions` | `true` | Liga/desliga o autocomplete de Python. |
| `pytrackAutocomplete.apiBaseUrl` | `https://www.pytrack.com.br` | URL base da API (para ambientes de teste). |

## FAQ

**O autocomplete substitui o Pylance?**
Não, ele **complementa**. A PyTrack foca em snippets do ecossistema, builtins documentados e criação de projetos. Mantenha o Pylance para análise de tipos.

**Funciona offline?**
O autocomplete funciona offline depois de logado (a verificação de plano é cacheada). A criação de projetos é 100% local.

**Por que pede login?**
Porque a extensão é um benefício do plano **Completo**. O login confirma seu plano com segurança.

## Ecossistema PyTrack

- [Plataforma](https://www.pytrack.com.br), trilhas, +5.000 exercícios, IDE no navegador, IA.
- **PyTrack Themes** (grátis), 5 temas para Python.
- **PyTrack** (Suprema), projetos, aulas, exercícios e IA dentro do editor.

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/pytrack-autocomplete.git
cd pytrack-autocomplete
npm install
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension pytrack-autocomplete-1.0.1.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão, compila e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v1.0.1 && git push origin v1.0.1`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/pytrack-autocomplete/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE).
