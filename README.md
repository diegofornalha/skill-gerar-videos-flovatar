# skill-gerar-videos-flovatar

Skill do Claude Code que orquestra a produção dos vídeos da série "O Livro de Mórmon no traço do Flovatar": um
construtor por vídeo, um revisor independente, o commit só com o vídeo aprovado.

Ela é fina de propósito: as regras, os modelos de prompt e as ferramentas moram no repositório da série,
[`meu-bot-video-flovatar`](https://github.com/diegofornalha/meu-bot-video-flovatar) (`ferramentas/guia/` e
`ferramentas/`), e a skill só diz como conduzir o trabalho.

## Instalar

No meu-bot, importe a habilidade pelo link:

```
https://github.com/diegofornalha/skill-gerar-videos-flovatar
```

No terminal: clone em `~/.claude/skills/gerar-videos-flovatar`.

## O que ela espera na máquina que produz

- a pasta da série em `~/Desktop/vídeos/flovatar` (ou `SERIE_DIR`), com `motor/` = um clone de
  `meu-bot-video-flovatar` no ramo `main`;
- as narrações em `motor/audio/NNN_slug.mp3` (da skill `livro-de-mormon`) e o catálogo de peças do Flovatar em
  `motor/referencia/catalogo.json` (nenhum dos dois vai para o git);
- Node 20+, `ffmpeg`, `python3` e o renderizador lemo-opuscar (`video-flovatar/preparar-lemo.sh` do repositório).
