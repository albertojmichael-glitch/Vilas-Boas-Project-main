# roteiro de validação manual

os testes automatizados (pytest e playwright) garantem que a engine, a api e os fluxos principais funcionam, mas só no chromium de desktop. eles não mostram como o jogo se comporta num celular, no safari ou no firefox, nem se a experiência faz sentido para quem joga pela primeira vez.

este roteiro organiza essa parte que falta: testes à mão em aparelhos e navegadores reais e conversa com jogadores. a validação só fecha quando as duas partes estiverem registradas.

## 1. aparelhos e navegadores

o mínimo para considerar a validação feita:

| aparelho | navegador | por quê |
| :--- | :--- | :--- |
| iphone (ios recente) | safari | webkit tem regras próprias de áudio, teclado virtual e cookies |
| celular android | chrome | maior parte dos jogadores no celular |
| computador | firefox | motor diferente do chromium |
| computador (mac) | safari | webkit no desktop, bloqueio de cookies de terceiros |
| computador | chrome ou edge | referência, para comparar com os outros |

se der, inclua um android mais antigo ou de entrada (tela pequena, pouca memória) e um tablet.

## 2. o que testar em cada um

anote em cada item: ok, problema (com descrição curta) ou não testado.

### tela e leitura

- [ ] a tv liga e o boot aparece inteiro, sem cortar texto.
- [ ] o terminal é legível em pé e deitado. o texto não passa da borda.
- [ ] o hud (vida, luz, inventário) aparece e não cobre o terminal.
- [ ] os modais (saves, configurações, placar, conquistas) abrem, rolam e fecham.
- [ ] os efeitos visuais (crt, tremor, flashes) não travam o aparelho. desligados nas preferências, somem de verdade.

### entrada de comandos

- [ ] o teclado virtual abre ao tocar no campo de comando e não esconde a última linha do terminal.
- [ ] enviar pelo botão "enter" do teclado virtual funciona.
- [ ] o corretor automático e a capitalização do celular não atrapalham os comandos.
- [ ] depois de um comando, o foco continua no campo (dá pra digitar o próximo sem tocar de novo).

### áudio

- [ ] o som começa depois do primeiro toque, inclusive no safari do iphone.
- [ ] com o celular no silencioso, o comportamento é aceitável.
- [ ] ao trocar de aba ou bloquear a tela e voltar, o áudio volta sem ficar travado nem dobrado.
- [ ] desligar os sons de susto nas preferências funciona.

### saves e sessão

- [ ] o autosave confirma a gravação. ao recarregar a página, dá para retomar.
- [ ] exportar o save baixa o arquivo (no iphone, conferir onde ele vai parar).
- [ ] importar o arquivo exportado restaura a partida.
- [ ] desfazer, voltar ao capítulo e reiniciar funcionam pelo gerenciador de saves.
- [ ] o link de compartilhamento abre em outro aparelho e pede confirmação antes de carregar.
- [ ] no safari, com a proteção contra rastreamento ligada, a sessão não se perde entre comandos.

### rede ruim

- [ ] com o modo avião ligado no meio da partida, o jogo avisa e deixa tentar de novo.
- [ ] numa rede lenta (3g ou wi-fi fraco), o aviso de comando lento aparece e o terminal é liberado.

### partida completa

- [ ] jogar pelo menos uma partida do começo até um final em cada aparelho, sem usar o modo desenvolvedor.
- [ ] login com google e registro no placar funcionam (pelo menos em um celular e um desktop).

## 3. como registrar

para cada sessão de teste, anote:

- aparelho, sistema e versão do navegador;
- data e versão do jogo (o sha do commit publicado);
- itens com problema, com print ou vídeo curto quando der;
- o que estava fazendo quando o problema apareceu.

abra uma issue para cada problema encontrado, com o aparelho e o navegador no título. o resumo da rodada pode ficar numa issue só, com a tabela da seção 1 preenchida.

## 4. feedback de jogadores

o objetivo é saber se o jogo funciona para quem não conhece o código. vale chamar pelo menos cinco pessoas, com pelo menos duas jogando no celular.

como conduzir:

1. mande só o link do jogo, sem explicar os comandos.
2. se der, acompanhe por chamada ou ao vivo e anote onde a pessoa trava, sem ajudar.
3. depois da partida, faça as perguntas abaixo.

perguntas sugeridas:

- o que você achou que tinha que fazer nos primeiros minutos?
- teve algum momento em que não sabia o que digitar? qual?
- algum comando que você tentou não foi entendido?
- o terror funcionou? teve susto, tensão, ou ficou cansativo?
- a dificuldade pareceu justa? por quê?
- teve algum problema de tela, som ou save?
- você jogaria de novo para ver outro final?

junte as respostas, agrupe os problemas que se repetem e transforme os mais frequentes em issues. comandos que os jogadores tentaram e o parser não entendeu são bons candidatos para entrar como sinônimos.

## 5. prontidão operacional

antes de chamar o jogo de pronto, confira também:

- [ ] as variáveis obrigatórias de produção estão configuradas na vercel (veja a tabela no readme).
- [ ] o redis está ligado e as sessões funcionam com mais de um worker.
- [ ] o `/ping` da api responde no domínio público.
- [ ] um save gravado antes de um deploy continua carregando depois dele.
- [ ] existe um jeito combinado de voltar para a versão anterior se um deploy der problema.
- [ ] alguém olha os logs e os erros da api depois de cada publicação.

## status

| etapa | situação |
| :--- | :--- |
| testes automatizados (pytest, chromium, balanceamento) | rodam em todo pr |
| testes manuais em celulares e outros navegadores | pendente |
| feedback de jogadores | pendente |
| prontidão operacional | pendente |

atualize esta tabela quando cada etapa for concluída.
