# vilas boas os (v1.982)

![Status](https://img.shields.io/badge/Status-Desenvolvimento-red?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.11+-blue?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-black?style=for-the-badge&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

> *"redenção dos meus erros. perdão por não ter vindo antes."*

**vilas boas** é um jogo de terror psicológico, ficção interativa (*text adventure*) e sobrevivência, com estética retrô de **ms-dos / crt**. tem cliente e servidor separados, uma ia que persegue o jogador pelo mapa usando busca em largura (bfs) e saves protegidos no servidor.

🔗 **[jogue agora no navegador](https://vilas-boas-project.vercel.app/)**

---

## sumário

1. [arquitetura do projeto](#arquitetura-do-projeto)
2. [edição offline](#edição-offline)
3. [instalação e execução local](#instalação-e-execução-local)
4. [variáveis de ambiente](#variáveis-de-ambiente)
5. [saves: o que é cifrado, o que é assinado](#saves-o-que-é-cifrado-o-que-é-assinado)
6. [testes, cobertura e qualidade de código](#testes-cobertura-e-qualidade-de-código)
7. [balanceamento e simulador](#balanceamento-e-simulador)
8. [mecânicas e sistemas da engine](#mecânicas-e-sistemas-da-engine)
9. [validação e prontidão](#validação-e-prontidão)
10. [operação em produção](#operação-em-produção)
11. [como contribuir](#como-contribuir)
12. [arquivo confidencial (lore e spoilers)](#arquivo-confidencial-lore-e-spoilers)
13. [licença](#licença)

---

## arquitetura do projeto

o projeto se divide entre o cliente web estático (hospedado na vercel) e a api com a engine em python (flask):

- **`server/app.py`**: ponto de entrada da api web (flask / gunicorn).
- **`server/cli.py`**: ponto de entrada da versão de terminal, para jogar sem navegador.
- **`server/app_factory.py`**: fábrica da aplicação flask (cors, rate limiting, oauth, cabeçalhos de segurança csp/hsts).
- **`server/villas_boas/`**: núcleo da engine (parser de linguagem natural com distância de levenshtein, ia da perseguidora por bfs, minigames, modo desenvolvedor e simulador).
- **`server/data/`**: conteúdo do jogo em json (mapa, finais, minigames e balanceamento). o `server/data.py` carrega esses arquivos e guarda as artes ascii.
- **`server/routes/`**: rotas da api (`/iniciar`, `/comando`, `/save/*`, `/share/*`, `/auth/*`, `/admin/*`).
- **`server/services/`**: saves cifrados com fernet (aes-128-cbc + hmac-sha256), validação de saves e worker assíncrono de telemetria.
- **`client/`**: interface crt em html5, css3 e typescript (`client/script.ts` e `client/modules/`), com sintetizador de áudio pela web audio api.
- **`offline/`**: edição offline em rust.
- **`tests/`**: testes automatizados com `pytest` (engine, gameplay, rotas da api, autenticação, compartilhamento, painel admin, segurança, redis e balanceamento).
- **`e2e/`**: testes de navegador com playwright.

---

## edição offline

dá pra jogar no windows com o executável nativo em rust. o jogo já vem com os arquivos necessários e salva o progresso localmente. veja o [guia da edição offline](offline/README.md) para compilar ou baixar o artefato do github actions.

## instalação e execução local

### pré-requisitos

- **python 3.11+**
- **node.js 22** (só para compilar o cliente em typescript e rodar os testes de navegador)

### 1. clonar e configurar o ambiente python

```bash
git clone https://github.com/albertojmichael-glitch/Vilas-Boas-Project-main.git
cd Vilas-Boas-Project-main

python -m venv venv
# linux / macos:
source venv/bin/activate
# windows (powershell):
.\venv\Scripts\Activate.ps1

pip install -U pip
pip install -e ".[dev]"
```

> em unix ou wsl, `make setup` faz a mesma coisa. as dependências ficam no `pyproject.toml`; o `uv.lock` também está no repositório para quem usa o `uv sync`.

### 2. executar a api (flask)

```bash
PYTHONPATH=server python server/app.py
```

a api responde em `http://localhost:5000` (healthcheck em `GET /ping`).

### 3. executar a versão de terminal (cli)

para jogar direto no terminal, sem navegador:

```bash
PYTHONPATH=server python server/cli.py
```

### 4. executar o frontend

instale as dependências com `npm ci` e gere a versão para publicação com `npm run build`. a pasta `dist/` fica com o cliente estático. para jogar, o servidor http também precisa encaminhar `/api/` para o flask, como faz o rewrite em `vercel.json`.

### conteúdo narrativo

- `server/data/game_data.json` tem o mapa, as descrições das salas e os itens.
- `server/data/finais.pt-BR.json` define a sequência de cada final. cada etapa mostra texto ou arte, faz uma pausa, limpa o terminal ou dispara um efeito. uma etapa com `velocidade` anima o texto. a propriedade `conquista` mantém o identificador usado nos saves.
- `server/data/minigames.pt-BR.json` define onde e como começa cada fliperama, os itens exigidos ou gastos, as falas iniciais, as pistas do cofre e as escolhas do pianista. para aceitar outro comando, inclua o texto normalizado em `comandos`. cada pergunta aponta para a próxima etapa pelo identificador.
- `server/data/balance_config.json` guarda os números de dificuldade (veja [balanceamento e simulador](#balanceamento-e-simulador)).

as edições web, cli e offline usam os mesmos catálogos. ao traduzir, preserve os ids de estado, sala, item e conquista usados pela engine.

---

## variáveis de ambiente

configure as variáveis abaixo num arquivo `.env` (desenvolvimento) ou no painel do provedor de hospedagem (produção):

| variável | obrigatória em produção | descrição |
| :--- | :---: | :--- |
| `APP_ENV` | **sim** | define o ambiente de execução (`production` ou `development`). |
| `SECRET_KEY` | **sim** | chave que assina os cookies de sessão do flask e o hmac. **sem ela o servidor não inicia em produção** (fora de produção usa uma chave de desenvolvimento e avisa no log). |
| `SAVE_ENCRYPTION_KEY` | **sim** | chave da cifra fernet dos saves **guardados no banco** (separada da `SECRET_KEY`). trocá-la deixa ilegíveis os saves já gravados. |
| `SAVE_SIGNING_KEY` | não | chave hmac que assina os saves exportados. se faltar, é derivada da `SECRET_KEY` com um rótulo próprio (nunca é igual à chave de cifra). |
| `ADMIN_TOKEN` | **sim** | token exigido no cabeçalho `X-Admin-Token` para acessar as rotas `/admin/*`. |
| `FRONTEND_URL` | **sim** | url pública do frontend (ex.: `https://vilas-boas-project.vercel.app`), usada no cors, na validação de `Origin` e no redirecionamento depois do oauth. precisa usar https. |
| `ALLOWED_ORIGINS` | não | origens extras permitidas no cors e na proteção csrf/origin, separadas por vírgula. |
| `SESSION_COOKIE_SAMESITE` | não | política `SameSite` do cookie de sessão (`Lax` por padrão; o ideal é usar subdomínios próprios). |
| `SESSION_COOKIE_DOMAIN` | não | domínio compartilhado do cookie de sessão (ex.: `.seudominio.com` para `jogo.seudominio.com` e `api.seudominio.com`). |
| `DATABASE_URL` | **sim** | conexão com o banco (`postgresql://...` em produção; em desenvolvimento cai para um sqlite local). |
| `DB_POOL_SIZE` / `DB_MAX_OVERFLOW` / `DB_POOL_RECYCLE` / `DB_POOL_TIMEOUT` | não | ajustes do pool de conexões do sqlalchemy para postgresql. |
| `REDIS_URL` (ou `KV_URL`) | **sim** | redis (`redis://...`) compartilhado entre os workers do gunicorn para sessões (`RedisSessionStore`) e rate limiting (`Flask-Limiter`). |
| `API_RATE_LIMIT` / `API_GLOBAL_RATE_LIMIT` | não | limite padrão por cliente e limite acumulado entre rotas. |
| `TRUSTED_PROXY_HOPS` | não | quantos proxies confiáveis ficam na frente da api. começa em 0; só aumente quando esses proxies controlam o cabeçalho encaminhado. |
| `GOOGLE_CLIENT_ID` | não | client id do google oauth 2.0, para registrar recordes no placar. |
| `GOOGLE_CLIENT_SECRET` | não | client secret do google oauth 2.0. |
| `OAUTH_REDIRECT_URI` | não | callback registrado no google, quando for diferente do padrão. |
| `DEV_MODE_ENABLED` | não | permite ativar o modo desenvolvedor (`1` / `true`). é ignorado e bloqueado em produção. |
| `DEV_MODE_CODE` | não | código para ativar o modo desenvolvedor em ambiente local ou de teste. não tem valor padrão. |

para os saves continuarem valendo entre reinícios em desenvolvimento, defina uma `SECRET_KEY` fixa.

---

## saves: o que é cifrado, o que é assinado

- **no servidor**, o progresso fica **cifrado** (fernet) no banco. as chaves nunca saem do servidor.
- **no navegador**, nada é escondido: o arquivo exportado (`formato: vilas-boas-save`, `versao: 2`) é um json **legível**, com uma **assinatura hmac** do servidor. o jogador pode ler o próprio save, mas qualquer alteração invalida a assinatura.
- **tudo o que entra no servidor é validado** (`server/services/save_validacao.py`): importação, autosave e link compartilhado.
  - vida, luz, inventário, salas e conquistas precisam ser possíveis.
  - o mapa é reconstruído a partir do original, só com as mudanças que o próprio jogo faz.
  - os presets de dificuldade e o perfil da "ela" vêm do servidor.
- **um estado inválido nunca sobrescreve o último save bom.** saves antigos em json puro ainda carregam e são migrados para o formato cifrado. arquivos exportados no formato antigo (`dados_seguros`) continuam importáveis.

o gerenciador de saves permite retomar o autosave, desfazer a última ação salva, voltar ao início de um capítulo já alcançado e reiniciar no menu de dificuldade. escolher uma nova dificuldade substitui os marcos da partida anterior. o indicador confirma as gravações e avisa quando alguma falha. as preferências de efeitos visuais e de sons de susto ficam disponíveis antes de ligar a tv e nas configurações durante a partida.

---

## testes, cobertura e qualidade de código

para rodar todos os testes automatizados com relatório de cobertura:

```bash
PYTHONPATH=server pytest tests/ --cov=server --cov-report=term-missing -v
```

com o ambiente python ativo e o node.js 22, rode os fluxos de navegador a partir da raiz do repositório:

```bash
npm ci
npx playwright install --only-shell chromium
npm run test:e2e
```

o playwright compila o cliente e sobe a api com um sqlite temporário. os testes acompanham o arquivo de save da exportação até a restauração, os quatro finais, a fuga em combate, o inventário e os seis minigames. para chegar nas etapas avançadas, a suíte prepara um autosave e carrega pelo menu do jogo. cada pr roda a suíte no chromium e publica o relatório html com os traces das falhas.

para conferir lint e formatação (`ruff`) e os tipos (`mypy`):

```bash
ruff check .
ruff format --check .
MYPYPATH=server mypy --explicit-package-bases server/
```

ou pelo `Makefile`:

```bash
make test
make lint
make format
```

o `make format` altera os arquivos (corrige o lint e formata com o ruff). o `make lint` só confere.

---

## balanceamento e simulador

os números de dificuldade ficam em `server/data/balance_config.json`, compartilhado entre a edição web e a offline em rust. o perfil de ia da "ela" fica em `dificuldades.<MODO>.ela`. o simulador roda milhares de partidas sem interface e determinísticas (uma semente por partida):

```bash
PYTHONPATH=server python -m villas_boas.simulacao --partidas 5000 \
    --dificuldade NORMAL PESADELO --estrategia competente aleatoria
```

- `competente`: segue a rota do final neutro como alguém que já conhece o jogo. reage aos avisos de passos e grades, se esconde, foge, cuida da luz e da energia e paga para checar os dutos na noite de segurança.
- `aleatoria`: passeio aleatório, a métrica original da issue #7.

a meta do pesadelo é de **15–30%** de vitórias para o bot `competente`; hoje está em ~27%. o normal fica em ~72%. o `tests/test_balanceamento.py` confere essas faixas, a ausência de travamentos e exceções, e que tropeços e o jon não matam mais um jogador atento. o lote pesado roda com:

```bash
PYTHONPATH=server pytest -m slow tests/test_balanceamento.py
```

## mecânicas e sistemas da engine

- **parser tolerante a erros**: normaliza acentos, ignora *stopwords* e corrige erros de digitação com a distância de levenshtein.
- **ia de perseguição (bfs)**: a perseguidora anda pelo grafo do mapa com busca em largura (*breadth-first search*), alternando entre patrulha e caça conforme o barulho que o jogador faz.
- **saves cifrados e compartilhamento seguro**: o progresso guardado no banco é cifrado com fernet e o arquivo exportado é assinado com hmac. os links de compartilhamento (`/share/<token>`) pedem confirmação por `POST`, para que bots de pré-visualização (whatsapp, discord) não consumam o link por engano.
- **modo desenvolvedor isolado**: só funciona fora de produção, com `DEV_MODE_ENABLED=1` e `DEV_MODE_CODE` definidos no ambiente. partidas com o modo ativo ficam fora do placar e da telemetria.

---

## validação e prontidão

a parte automatizada está bem coberta: engine, api, saves, segurança, os fluxos principais no chromium e o balanceamento rodam em todo pr. isso ainda não confirma a experiência real de quem joga.

o que falta para fechar a validação do produto:

- **testes manuais em celulares e outros navegadores** (safari no iphone, chrome no android, firefox e safari no desktop): tela, teclado virtual, áudio, saves e rede ruim.
- **feedback de jogadores** que não conhecem o código, com pelo menos parte deles jogando no celular.
- **prontidão operacional**: variáveis de produção, redis, healthcheck, compatibilidade dos saves entre deploys e plano para voltar à versão anterior.

o passo a passo, as perguntas para os jogadores e a tabela de status estão no [roteiro de validação manual](docs/validacao-manual.md).

---

## operação em produção

o ci roda o ruff, o mypy, o pytest, a auditoria de dependências (`pip-audit`), o build do typescript, os testes no chromium e o balanceamento. num push na main, a edição offline também precisa passar no windows e no linux. com todos os jobs aprovados, o github actions publica o mesmo sha na vercel, primeiro a api e depois o cliente. os dois projetos da vercel estão com o deploy automático pelo git desligado.

no ambiente **production** do github actions, configure o secret `VERCEL_TOKEN` e as variáveis `VERCEL_ORG_ID`, `VERCEL_BACKEND_PROJECT` e `VERCEL_FRONTEND_PROJECT`. as duas últimas aceitam o nome ou o id de projetos da vercel já vinculados ao repositório, com diretório raiz `server` e a raiz do repositório, nessa ordem. o token precisa de acesso de deploy aos dois.

configure as variáveis da api na vercel antes do primeiro deploy (veja [variáveis de ambiente](#variáveis-de-ambiente)) e preserve as chaves usadas pelos saves que já existem.

---

## como contribuir

o passo a passo para preparar o ambiente, onde mexer e o que conferir antes do pull request está no [CONTRIBUTING.md](CONTRIBUTING.md). o jeito de escrever textos, comentários e prs está em [`instruções.md`](instruções.md).

---

## arquivo confidencial (lore e spoilers)

<details>
<summary><strong> aviso de spoiler: clique para ver a história e os finais</strong></summary>

### a tragédia do restaurante vilas boas

em 1982, **Renato Fidelis Gomes**, um engenheiro brilhante de robótica e sistemas embarcados, construiu animatrônicos basicos a avançados para um restaurante famoso em curitiba. Só que pela falta de funcionários na administração, Renato teve que largar a robótica para cuidar de papéis, dinheiro e horários. O restaurante ia muito bem, era famoso e tinha proposta de abrir filiais, até que tudo desabou em 1994, com o caso mais conhecido da cidade: o **IPD**, incidente das pessoas desaparecidas. Três funcionários, entre eles o gerente renato, um cliente e uma garçonete sumiram como pó no fim do expediente. Em 1995, já com alta queda de clientes e com várias denúncias da vigilância sanitária, o restaurante fechou de vez, por decisão de **renato fidelis jr.**, filho do dono, com a ideia de reabrir nos anos 2000, após uma reestruturação da marca.

em 2007, o restaurante está abandonado, mas *Renato Jr.* e o funcionário *Michel* ainda cuidam do lugar e contratam serviços de limpeza e segurança. **caroline A.**, uma estudante universitária que precisava de dinheiro rápido, consegue a vaga de segurança e começa a trabalhar.

Depois de quatro dias no emprego, caroline desaparece no restaurante e nunca mais é encontrada. Nwsses quatro dias, ela mandava e-mails diários para **Rogério V.**, seu namorado, que estava na cidade vizinha procurando trabalho. Quando fica sabendo do desaparecimento, rogério não faz nada. Se fecha em casa, com medo e numa depressão profunda. Covarde.

Oito meses depois, em 2008, rogério não aguenta mais a culpa, as noites chorando e os sonhos turbulentos. ele vai atrás da redenção pelos próprios erros: vai procurar caroline no restaurante.

### os finais possíveis

o rumo da história depende de quão fundo o jogador decide ir na investigação. entre parênteses está o id da sala usado pela engine.

- **final medíocre (`saida`)**: apavorado com o restaurante, rogério foge covardemente e tenta voltar para casa.
- **final neutro (`final_bom`)**: rogério sobrevive até de manhã, vence a noite na sala de segurança e enfrenta todos os animatrônicos, mas não pega os "fios cortados". ao chegar ao hall de entrada, o animatrônico de caroline o cerca. os dois têm uma conversa profunda e ela o reconhece, mas a raiva fala mais alto: ela mata rogério e o condena a viver o terror dentro da máquina. o ciclo de almas presas no local continua.
- **final verdadeiro (`verdadeiro`)**: rogério consegue a chave dos fundos, vence o minigame do minotauro e pega os "fios cortados". na sala de fliperamas, passa por todos os minigames e pela prova final, o julgamento do pianista, e recebe o cartão nivel IV. vence a noite na sala de segurança, vai ao hall de entrada, põe fogo no lugar e com os fios, desliga o animatrônico onde caroline está. ela finalmente se lembra dele. sem raiva e sem lamento, os dois se despedem, o animatrônico pega fogo e todos os espíritos, inclusive o de caroline, descansam em paz.
- **morte (`morte`)**: rogério é encontrado morto no restaurante às 8 da manhã do dia seguinte. os peritos falam em semelhanças com o ataque brutal de um predador, como um urso.
- **final bons sonhos (`cama`)**: rogério entra na sala de descanso e decide dormir, se entregando à loucura dos pesadelos. ouve a porta abrir devagarzinho e sente braços etéreos envolvendo o pescoço.

</details>

---

## licença

distribuído sob a licença apache 2.0. veja o arquivo [LICENSE](LICENSE) para mais informações.
