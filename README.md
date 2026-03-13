# Blog Writer Agent

Agent pro Claude Code que escreve artigos técnicos de blog na sua voz.

## Estrutura

```
.claude/agents/
├── blog-writer.md                  # o agent
└── blog-writer/
    ├── voice-profile.md            # seu tom de voz (gerado na entrevista)
    └── voice-profile.example.md    # template de referência
```

## Como usar

1. Copie a pasta `.claude/agents/` pro seu projeto
2. Abra o Claude Code no projeto
3. Peça pra escrever um artigo

```
> escreve um artigo sobre outbox pattern
```

Se for a primeira vez e não tiver `voice-profile.md`, o agent vai te entrevistar pra criar seu tom de voz. Responde como se tivesse falando com um amigo dev, sem caprichar. Não usa IA pra responder.

Se já tiver o `voice-profile.md`, ele escreve direto.

## Dicas

- O voice profile é o que mais impacta a qualidade. Se o resultado não tiver bom, refine o voice profile
- O `voice-profile.example.md` é só referência de formato, não precisa mexer nele
- Se quiser usar em todos os projetos, copia pra `~/.claude/agents/`
- Se quiser refazer a entrevista, deleta o `voice-profile.md` e roda de novo