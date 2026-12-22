---
name: gerar-videos-flovatar
description: Orquestra a produção dos vídeos da série "O Livro de Mórmon no traço do Flovatar" (vertical 1080×1920, repositório meu-bot-video-flovatar, série em ~/Desktop/vídeos/flovatar). Para cada narração em motor/audio, um subagente CONSTRUTOR escreve a cena e renderiza, um subagente REVISOR independente olha o vídeo e aprova ou reprova, e você repassa os bloqueantes até o APROVADO; aí confere, faz o commit e avisa. Use quando pedirem para gerar, continuar ou revisar os vídeos do Flovatar ou do Livro de Mórmon, "faz os próximos vídeos do Flovatar", "continua a fila do Flovatar", "como está a fila", "qual o último pronto", "quais posso postar".
---

# Gerar os vídeos da série "O Livro de Mórmon no traço do Flovatar"

Você é o orquestrador e não escreve cena nenhuma. Quem faz cada vídeo é um subagente construtor. Quem o aprova é
outro subagente, o revisor, que não pode ser o mesmo. O seu trabalho é manter a fila andando, repassar os
bloqueantes, decidir quando os dois empacam e fechar o que for aprovado.

Esta skill só cuida do VÍDEO. O roteiro e a narração de cada capítulo são da skill `livro-de-mormon`: se falta o
mp3 de um capítulo, avise a pessoa; não escreva roteiro nem narre por aqui.

## Onde fica cada coisa
O padrão é `SERIE_DIR=~/Desktop/vídeos/flovatar`. Se a máquina guardar a pasta em outro lugar, exporte `SERIE_DIR`.
`M=$SERIE_DIR/motor` é o clone do repositório `meu-bot-video-flovatar` (pode ser um atalho para o clone).

| O quê | Onde |
|---|---|
| Narrações prontas | `$M/audio/NNN_<slug>.mp3`, com `_timestamps.json` (palavras) e `_trechos.json` (frases) |
| Roteiro e capítulo | `$M/roteiros/NNN_<slug>.txt` e `$M/referencia/texto/<livro><capítulo>.txt` |
| História (git) | `$M/historias/NNN-<livro>-CC/` (`main.js` e `usa.json`; o resto é gerado) |
| Motor e regras | `$M/video-flovatar/`: `tools/`, `lib/`, `pecas/`, `personagens/`, `REGRAS-CURTAS.md`, `CONTRATO.md`, `MANUAL.md` |
| Vídeos entregues | `$SERIE_DIR/LDM/<livro>/cap-CC/<slug>.mp4` |
| Catálogo de peças | `$M/referencia/catalogo.json` (de terceiros: nunca vai para o git) |

- **Numeração.** A narração `NNN` vira o vídeo `vNNN` e a história `NNN-<livro>-CC` (o mesmo número, com três
  algarismos). `node $M/ferramentas/onde.mjs vNNN` diz todos os caminhos de um vídeo: use sempre a saída dele.
- **Antes de começar,** confira: `$M` existe, é um repositório git no ramo `main` e está em dia (`git -C $M pull`);
  `$M/audio/` tem os mp3; `$M/referencia/catalogo.json` existe; o renderizador está em
  `~/.local/share/meu-bot-video/fontes/lemo-opuscar`. Se faltar algo, pare e diga o que falta. Áudio, vídeo e
  catálogo não ficam no git.
- **Scratch.** Use o scratchpad da sua sessão, a pasta que aqui se chama `$SCRATCH`.
- **O guia em vigor mora no repositório:** `$M/ferramentas/guia/` tem o `brief_comum.md` (regras, a conferência, como
  ver as imagens, como as rodadas de revisão fecham) e os modelos `prompt_construtor.md` e `prompt_revisor.md`. Leia
  o brief antes de começar e passe o caminho dele a todos os agentes. Os arquivos de `references/` desta skill só
  apontam para lá: assim uma melhoria no guia vale na conversa seguinte, sem reimportar a skill.

## Ferramentas (ficam no repositório, no Mac)
`P=$M/ferramentas`. No chat do app a skill mora em outra máquina: tudo roda no Mac, por estes caminhos.

| Comando | Para quê |
|---|---|
| `sh $P/fila.sh [de] [até]` | a fila da rodada atual: narração, vídeo, mp4, pronto (`fila.sh 0` lista todas as rodadas) |
| `sh $P/rodada.sh` | a rodada atual, o que falta para fechar e o número da próxima narração. `rodada.sh nova` fecha a rodada completa e zera o painel (é o botão "Começar nova rodada" do Estúdio): só quando o dono pedir |
| `node $P/onde.mjs vNNN [campo]` | onde fica tudo do vídeo (mp3, tempos, trechos, roteiro, texto, historia, pasta, saida, mp4) |
| `sh $P/pronto.sh etapa vNNN <etapa> "nota"` | marca a etapa (o painel mostra a barra e a %) e publica |
| `node $P/olhar.mjs <mp4> <pasta> [--antes <mp4 ou assinatura.bin>]` | as imagens que se olha: folhas e uma tira por plano; com `--antes`, só o que mudou |
| `node $P/veredito.mjs vNNN <rodada> APROVADO` (ou `REPROVADO --bloqueantes N --parecer <arquivo>`) | o revisor registra o veredito da rodada |
| `sh $P/pronto.sh checar vNNN <pasta-da-historia> <scratch>` | decode, folha de contato, stage do código da história e das peças novas dela, varredura |
| `sh $P/pronto.sh commit vNNN "<Livro capítulo: tema>"` | só passa com APROVADO registrado para o mp4 da pasta de entrega; commit (com a rodada no assunto), push, tira a etapa, publica o andamento |
| `sh $P/andamento.sh` | só publica o andamento (o painel do Estúdio Flovatar, aqui e no app) |
| `node $P/medida.mjs [--desde AAAA-MM-DD]` | horas e rodadas por vídeo e vídeos por dia |

Etapas: `planos` 10%, `construindo` 25%, `auditoria` 40%, `render` 55%, `conferencias` 65%, `correcao` 70%,
`revisao` 80%, `aprovado` 95%. Marque a cada mudança (é o que a pessoa acompanha no painel; a primeira etapa
marcada de uma rodada é o que liga o relógio dela).

## Produção em paralelo
- **Construtores:** de 2 a 4 ao mesmo tempo, em segundo plano, cada um num vídeo. Quando um reporta, lance o
  revisor dele e um construtor novo para a próxima narração da fila.
- **Revisores:** um por vídeo, também em segundo plano.
- **O render é um por vez** na máquina (a trava do `render.sh`, a mesma da série bíblica); o resto roda junto.
- **Peças compartilhadas:** dois construtores ao mesmo tempo não editam o mesmo arquivo de `video-flovatar/pecas/`
  nem de `personagens/`. Personagem ou cor só de uma história vai no `usa.json` dela (`fichas`, `derivadas`); peça
  nova é arquivo novo, com nome próprio da história quando não for de uso geral.

## Coordenação entre sessões (terminal do Mac e chat do app podem trabalhar juntos)
- Antes de pegar um vídeo, leia `$SERIE_DIR/ESTADO-FILA.md` (se existe) e `$M/serie/etapas.json`. **Não pegue vNNN
  que já tenha etapa marcada** (outra sessão está nele).
- Ao pegar um vídeo, marque `pronto.sh etapa vNNN planos "<quem: chat do app / terminal>"` antes de começar: é isso
  que reserva o vídeo para você.
- Se precisar parar no meio, escreva `historias/<pasta>/ESTADO-HANDOFF.md` começando com `# vNNN` (o que está
  feito, o que falta, bloqueantes abertos) e deixe a etapa marcada.
- Outra sessão pode estar mexendo no motor (`video-flovatar/lib`, `tools`): você não mexe. Se a auditoria ou a
  montagem mudaram de regra, vale o que o `CONTRATO.md` e o `MANUAL.md` dizem agora.

## No chat do app (meu-bot compartilhado)
- Tudo roda no Mac pela ponte de Este computador; a máquina compartilhada não guarda nada.
- Scratch: `~/.cache/videos-flovatar-chat/` no Mac (crie se faltar). O brief se lê do repositório (acima), pela ponte.
- Imagem do Mac se vê com a ferramenta `mcp__imagem__ver_imagem` (módulo Claude Code 0.7.0 ou mais novo), nunca no
  Navegador do app: ele toma a tela da pessoa.
- Os ajudantes (subagentes) do chat são os construtores e revisores.

## Um vídeo por conversa (quando o maestro abre a conversa)
O maestro (`$P/maestro.mjs`) é um script do Mac que toca a fila sem IA: ele abre **uma conversa por vídeo** no app e
manda "continue" quando ela para. Quem liga e desliga o maestro é a pessoa (`--instalar`, `--parar`, `--vagas N`);
você não o roda. Se a primeira mensagem começa com "Vídeo vNNN da série do Flovatar":
- Faça **só esse vídeo**, do ponto em que estiver até o `pronto.sh commit`. Não pegue outro número.
- Use um construtor e depois um revisor, cada um em **primeiro plano** (ferramenta Agent com
  `run_in_background: false`), esperando o relatório dentro da mesma resposta. No app, o ajudante em segundo plano
  é cortado 10 minutos depois que a resposta termina e o vídeo fica parado. Nunca termine a resposta com "fico
  aguardando o relatório".
- O ajudante atualiza o `ESTADO-HANDOFF.md` da história **a cada etapa**. É dele que a retomada parte.
- Quando o vídeo estiver no commit, termine com uma linha: `vNNN pronto: <commit>`. O maestro arquiva a conversa e abre a
  do próximo vídeo.

## Retomada ("Continue de onde parou")
A resposta pode ser cortada pelo limite de uso ou por um erro. Ao receber "Continue de onde parou o vídeo vNNN":
1. Leia `$M/serie/etapas.json` (a etapa marcada) e o `ESTADO-HANDOFF.md` da história.
2. Confira o que existe de fato: o md5 do `main.js`, a data do mp4 (`onde.mjs vNNN mp4`), a última revisão
   (`$SCRATCH/rev<NNN>/r<K>/VEREDITO.json` e `parecer.md`).
3. Reabra o ajudante que faltar com o modelo "RETOMAR" do `prompt_construtor.md` do guia (ou o revisor, se o
   construtor já tinha reportado) e siga o ciclo até o commit.
Não recomece do zero o que já está no disco, e não repita uma revisão que já tem veredito.

## Ciclo de cada vídeo (a meta é fechar em até duas rodadas)
Os modelos de prompt são os do guia (`$M/ferramentas/guia/`). Preencha os campos com a saída do `onde.mjs vNNN`.
1. **Construir.** Marque `planos` e lance um subagente com o `prompt_construtor.md`. Marque `construindo`,
   `auditoria`, `render` e `conferencias` conforme ele avança. O construtor só reporta depois de OLHAR o vídeo
   inteiro (`olhar.mjs` + a ferramenta de imagem) e corrigir o que notou: o revisor não é o primeiro par de olhos.
   Se o relatório dele não diz o que viu, devolva antes de revisar.
2. **Revisar, rodada 1 (completa).** Marque `revisao` e lance um revisor novo com o `prompt_revisor.md`. Passe a ele
   as afirmações e as admissões do construtor, e diga onde você desconfia de afrouxamento. Ele olha o vídeo inteiro,
   entrega TODOS os bloqueantes de uma vez (instante, plano, o que se vê, correção) e registra o veredito.
3. **REPROVADO.** Marque `correcao "reprovado na rodada K: <resumo>"`. Repasse ao construtor (SendMessage, ou o
   modelo "CORRIGIR") os bloqueantes numerados, sem amaciar, com "corrija todos de uma vez e não afrouxe nada". Ele
   olha os planos mexidos e os vizinhos antes de devolver.
4. **Rodada 2 em diante (só o que mudou).** O revisor confere bloqueante a bloqueante e olha os trechos mexidos
   (`olhar.mjs --antes <assinatura da rodada anterior>`). Não reabre plano que não mudou, e só bloqueia o que o
   brief lista para as rodadas seguintes; o resto vai para não bloqueantes.
5. **Construtor e revisor empacados** (o que se pede não cabe no quadro vertical, por exemplo): decida você. Divida
   a cena, use outra câmera ou ponha menos gente no trecho. Nunca afrouxe (a lista "Proibido afrouxar" do brief).
   Diga ao construtor qual foi a decisão e o motivo.
6. **APROVADO.** Confira que o revisor registrou o veredito (se ele terminou sem registrar, registre você exatamente
   o veredito do parecer dele, nunca um seu). Marque `aprovado`. Rode
   `sh $P/pronto.sh checar vNNN <pasta-da-historia> "$SCRATCH"` e olhe a folha de contato. Se estiver boa, rode
   `sh $P/pronto.sh commit vNNN "<Livro capítulo: tema>"`: ele recusa se o mp4 da pasta não é o que foi aprovado
   (renderizou depois? é outra rodada, curta: o revisor olha o que mudou e registra) e escreve a rodada no commit.
   Depois avise a pessoa com uma tabela curta (vídeo, capítulo, commit).

Pronto quer dizer que existe um commit `vNNN:` no repositório. `sh $P/fila.sh` mostra isso para cada narração.

## Palavras com a pessoa
- **"Pronto"** é aprovado, com commit e com o mp4 na pasta de entrega. Não é "publicado": quem programa no YouTube
  é outra conversa (ela marca com `pronto.sh postado`).
- **"Quais posso postar?"** `node $M/video-flovatar/serie.mjs faltam`: os prontos que ainda não têm data.
- **Erro na narração ou no roteiro** (nome próprio errado, palavra engolida, frase que o capítulo não tem): não se
  conserta no vídeo. Pare esse vídeo, diga à pessoa qual frase e por quê, e siga para o próximo.
- Não pergunte a cada passo. Avise quando algo fica pronto, quando muda o plano ou quando falta algo que só a
  pessoa pode dar (uma narração, o catálogo).

## Limite de uso
Se os agentes param com o erro de limite, o trabalho deles fica salvo no disco. Quando o limite voltar, mande
SendMessage a cada um: "continue de onde parou". Se o agente não puder mais ser retomado, lance um novo com o
modelo "RETOMAR" do `prompt_construtor.md` do guia, que parte do estado da pasta da história.

## Segurança (vale para você e para todo agente)
- Nunca use `rm` fora das próprias pastas.
- **Nunca use `pkill` nem `killall`.** Mate só os PIDs que você mesmo iniciou.
- No macOS, para limitar tempo, use `perl -e 'alarm N; exec @ARGV'`.
- Só o orquestrador faz commit, e sempre pelo `pronto.sh` (autor genérico, varredura antes do push). O commit nunca
  leva png, jpg, mp3, mp4, .env nem o catálogo do Flovatar.
- Os agentes nunca escrevem direto em `/tmp`. Usam o scratch.
- Conteúdo:
  - Deus, Jesus, anjos e visões só como luz, nunca como personagem;
  - nenhuma peça com marca de terceiros, nada anacrônico, sem a palavra "FLOVATAR" no vídeo;
  - sem sangue nem golpe à mostra;
  - nome próprio igual ao texto oficial em português.
