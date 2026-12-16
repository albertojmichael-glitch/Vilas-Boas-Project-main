# contribuindo com o vilas boas

obrigado pelo interesse em ajudar. este guia mostra como preparar o ambiente, onde fica cada coisa e o que conferir antes de abrir um pull request.

o jeito de escrever do projeto está em [`instruções.md`](instruções.md). vale para README, documentação, títulos e descrições de PR, comentários de PR e comentários no código. a regra principal: todo texto começa com letra minúscula.

## preparar o ambiente

você precisa de python 3.11 ou mais novo. o node.js 22 só é necessário para compilar o cliente e rodar os testes no navegador.

as dependências ficam no `pyproject.toml`. não existe `requirements-dev.txt`: as de desenvolvimento estão no extra `dev`.

```bash
git clone https://github.com/albertojmichael-glitch/Vilas-Boas-Project-main.git
cd Vilas-Boas-Project-main

python -m venv venv
source venv/bin/activate        # no windows: .\venv\Scripts\Activate.ps1

pip install -U pip
pip install -e ".[dev]"
```

em unix ou wsl, `make setup` faz a mesma coisa. o `uv.lock` também está no repositório, então quem usa o uv pode rodar `uv sync`.

## fluxo de trabalho

1. faça um fork do repositório e crie uma branch para a mudança, por exemplo `git checkout -b corrige-sala-de-energia`.
2. faça as mudanças no lugar certo (veja a próxima seção).
3. rode as verificações de código e os testes.
4. abra o pull request contando o que mudou, por que mudou e como você conferiu.

## onde mexer

- **mapa, salas e itens:** `server/data/game_data.json`.
- **números de dificuldade e perfil da "ela":** `server/data/balance_config.json`. a edição offline em rust usa o mesmo arquivo.
- **finais:** `server/data/finais.pt-BR.json`.
- **fliperamas, cofre e pianista:** `server/data/minigames.pt-BR.json`.
- **engine do jogo:** `server/villas_boas/`. rotas da api em `server/routes/` e serviços (saves, telemetria) em `server/services/`.
- **cliente web:** `client/script.ts` e `client/modules/`, em typescript. não edite o `client/script.js`, que é gerado na compilação.
- **edição offline:** `offline/`. veja o [guia da edição offline](offline/README.md).

o `server/data.py` não guarda mais o conteúdo do jogo. ele carrega os arquivos json, deixa as constantes prontas para a engine e guarda as artes ascii. só mexa nele para incluir uma arte nova ou expor uma constante nova.

ao editar os arquivos json, preserve os ids de estado, sala, item e conquista. os saves e a engine dependem deles.

## verificações antes do pull request

o projeto usa o [ruff](https://docs.astral.sh/ruff/) para lint e formatação, e o mypy para checar tipos. o black não é mais usado.

```bash
ruff check .
ruff format --check .
MYPYPATH=server mypy --explicit-package-bases server/
PYTHONPATH=server pytest tests/ --cov=server --cov-report=term-missing
```

esses são os mesmos comandos do ci. para corrigir a formatação automaticamente, use `ruff check --fix .` e `ruff format .`.

pelo makefile, com o `venv/` criado pelo `make setup`:

```bash
make format   # corrige lint e formata com o ruff
make lint     # ruff e mypy, sem alterar arquivos
make test     # pytest com cobertura
```

evite o `make push`: ele faz `git add .`, cria um commit com mensagem fixa e já envia, sem você revisar.

se quiser rodar o ruff e o mypy a cada commit, instale o pre-commit (`pip install pre-commit`) e rode `pre-commit install`. a configuração está em `.pre-commit-config.yaml`.

### mudanças no cliente ou nos fluxos do jogo

rode também os testes de navegador:

```bash
npm ci
npx playwright install --only-shell chromium
npm run test:e2e
```

### mudanças no balanceamento

se mexer em `balance_config.json` ou na ia, rode o lote pesado do simulador:

```bash
PYTHONPATH=server pytest -m slow tests/test_balanceamento.py
```

### mudanças que o jogador vê

os testes automatizados rodam só no chromium de desktop. se a mudança afeta a tela, o áudio, os controles ou os saves, confira também em um celular ou em outro navegador e conte no pull request o que testou. o [roteiro de validação manual](docs/validacao-manual.md) lista os aparelhos e os fluxos que valem a pena olhar.

## pull request

o título deve ser curto, começar com letra minúscula e dizer o que mudou, por exemplo "corrige o progresso salvo das trilhas". na descrição, explique o motivo da mudança e como ela foi conferida.

o ci roda o ruff, o mypy, o pytest, a auditoria de dependências, o build do cliente, os testes no chromium e o balanceamento. o pull request precisa passar em todos.
