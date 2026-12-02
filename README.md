# Manual do WOS para parceiros

Como o parceiro da Woba usa o WOS, tela por tela. Este repositório é atualizado automaticamente sempre que sai uma versão nova do WOS em produção. A leitura é livre: não precisa de login nem de token.

Os prints usam apenas dados fictícios ("Coworking Exemplo").

## Para agentes (Hubia, Laura e outros)

Comece pelo índice:

```
https://raw.githubusercontent.com/alexsandrasa-ux/manual-wos/main/index.json
```

Cada item de `artigos` traz `id`, `titulo`, `arquivo`, `resumo`, `sha256`, `atualizado_em` e `prints`. O texto de cada artigo fica em:

```
https://raw.githubusercontent.com/alexsandrasa-ux/manual-wos/main/<arquivo>
```

Regras do contrato:

- **O `id` nunca muda.** O arquivo correspondente é `manual-wos-<id>.md`.
- **O `sha256` muda sempre que o artigo muda.** Guarde o último hash lido e reimporte só os artigos com hash diferente.
- **`versao_wos`** é a versão de produção do WOS que o manual descreve.
- O conteúdo muda no máximo uma vez por dia. Consultar uma vez por dia basta.
- Os artigos são Markdown com frontmatter e links no formato Obsidian (`[[manual-wos-<id>|Título]]`). Botões e menus aparecem em **negrito** e mensagens da tela entre crases. As linhas de imagem (`prints/`) podem ser ignoradas por quem só usa texto.
- O que mudou em cada versão está em `manual-wos-novidades.md`.

## Origem

O conteúdo é gerado pela rotina diária do manual a partir do código de produção do WOS. Não edite os arquivos à mão: a próxima atualização sobrescreve a mudança.
