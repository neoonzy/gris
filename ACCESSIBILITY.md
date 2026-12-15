# Acessibilidade

O site do GRIS atende crianças, jovens, famílias e parceiros — acessibilidade não é opcional.

## O que já existe no `index.html`

- HTML semântico com seções nomeadas (`aria-labelledby`) e hierarquia de títulos.
- Texto alternativo (`alt`) descritivo nas fotos de conteúdo.
- Link "pular para o conteúdo" e foco visível para navegação por teclado.
- Contraste alto: seções coloridas usam texto branco sobre fundo saturado; seções brancas usam texto escuro.
- Cursor nativo sempre visível (nada de cursor customizado).
- Formulário "Faça parte" com rótulos (`label`) associados aos campos; ele usa `mailto:` e não armazena dados.
- Marquee decorativa: o conteúdo essencial ("Solidariedade que salva vidas", "Faça parte") também aparece no corpo da página; repetições da faixa são `aria-hidden`.

## Regras ao editar

1. Toda foto nova precisa de `alt` que descreva a cena (quem, onde, fazendo o quê). Foto puramente decorativa: `alt=""` e `aria-hidden="true"` no elemento decorativo.
2. Não baixe o contraste: texto sobre cor saturada é branco; não coloque texto claro sobre fundo claro.
3. Não remova o foco visível nem o link de pular conteúdo.
4. Alvos de toque com pelo menos ~44px de altura no celular.
5. Respeite `prefers-reduced-motion` ao adicionar animações novas; movimento nunca pode ser a única forma de acessar um conteúdo.
6. Títulos em ordem (h1 → h2 → h3), sem pular nível só por estética.

## Pendências conhecidas

- A suíte antiga de testes de acessibilidade (Playwright/axe) pertencia ao app React legado e **não roda sobre o `index.html` atual**. Validação hoje é manual (ver [docs/TESTING.md](docs/TESTING.md)).
- Auditoria completa de acessibilidade do site atual ainda não foi feita.
