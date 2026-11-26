ï»¿# Use Both ê¢â¬â Claude + Codex Workflow Kit

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![Use Both](guia/assets/banner.jpg)](https://inematds.github.io/use-both-claude-codex/guia/)

**Planeje com um. Desafie com o outro. Mantenha o projeto andando.**

Kit gratuito para usar Claude e Codex juntos: seis fluxos, prompts prontos, templates, um guia em PDF e duas skills (`handoff` e `prime`) para trocar de assistente sem reexplicar o projeto.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/use-both-claude-codex/guia/**

## Origem e licenêÂ§a

Este repositêÂ³rio espelha o kit **Use Both: Claude + Codex Workflow Kit v1.0.0**, de Prompt Advisers (Mark Kashef), publicado sob licenêÂ§a MIT em
[earlyaidopters/gumroad-resources](https://github.com/earlyaidopters/gumroad-resources/tree/main/resources/use-both-claude-codex-workflow-kit) (commit `860b383`, baixado em 27/09/2026).
O INEMA acrescentou o guia trilêÂ­ngue (`guia/`), a capa (`capa/`) e os READMEs em PT e ES. Os documentos do kit (`GUIDE.md`, `PROMPTS.md`, `START-HERE.md`, `docs/`, `skills/`, `templates/`) estêÂ£o no original em **inglêÂªs**. Veja [LICENSE](LICENSE) e [ASSET-NOTICE.md](ASSET-NOTICE.md).

## Os seis nêÂ­veis

1. **Deixe discutirem:** um assistente escreve, o outro critica o mesmo artefato. No mêÂ¡ximo duas rodadas.
2. **Gerar imagem:** sêÂ³ com a ferramenta disponêÂ­vel na sessêÂ£o e sabendo como ela cobra; o entregêÂ¡vel êÂ© o arquivo.
3. **Dividir o trabalho:** um constrêÂ³i numa branch, o outro revisa o diff. Testes e sua aprovaêÂ§êÂ£o decidem.
4. **Computer use supervisionado:** senha, pagamento e envios com consequêÂªncia ficam com vocêÂª.
5. **Linha de chegada:** meta mensurêÂ¡vel e condiêÂ§êÂ£o de parada.
6. **Handoff:** o estado vai para um arquivo portêÂ¡til, e o prêÂ³ximo assistente lêÂª e confere antes de continuar.

## ComeêÂ§o rêÂ¡pido

```bash
python3 -m unittest discover -s tests -v
python3 examples/task-board/test_task_board.py

# prêÂ©via (nada muda) e depois aplicar num projeto seu
python3 scripts/install_skills.py --project /caminho/do/projeto --target both
python3 scripts/install_skills.py --project /caminho/do/projeto --target both --apply
```

No Claude Code: `/handoff` no fim da sessêÂ£o e `/prime` na prêÂ³xima. No Codex: `$handoff` e `$prime`.

## O vêÂ­deo

Resumo do vêÂ­deo "Use Both" e o que ele acrescenta ao kit (conexêÂ£o por CLI, custo do `/goal`, imagem pela assinatura do Codex, onde seguimos o kit e nêÂ£o o vêÂ­deo): [docs/RESUMO-VIDEO.md](docs/RESUMO-VIDEO.md).

## Relacionados no INEMA

- [agente-claude-codex](https://inematds.github.io/agente-claude-codex/guia/): migrar do Claude para o Codex ou ficar agnêÂ³stico
- [Curso Claude ê¢â â Codex](https://inematds.github.io/curso-claude-codex/)
- [êÂrea Codex + Claude no INEMA Eventos](https://eventos.inema.pro/claude-codex/)

Material educacional independente, sem vêÂ­nculo com a OpenAI nem com a Anthropic.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>