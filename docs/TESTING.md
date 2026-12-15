# Testes e validação

## Situação atual

Não há testes automatizados rodando sobre o site atual. A suíte antiga (Playwright/axe, `tests/`) pertencia ao app React legado e não valida o `index.html`. **A validação hoje é manual e visual** — e é obrigatória antes de merge.

## Validação manual (checklist)

Abra o preview da branch (ou o `index.html` local) e confira:

### Computador
- [ ] Hero, marquee e todas as seções carregam, sem imagem quebrada
- [ ] Marquee roda contínua, sem fim visível e sem pausar
- [ ] Fotos de seção em largura total com altura contida (≤480px), bem enquadradas
- [ ] Nenhuma seção branca ficou colorida (ou vice-versa) sem querer
- [ ] Ondas sem emenda visível; topo da marquee reto
- [ ] Links: Instagram, e-mail, âncoras da nav, formulário abre o e-mail

### Celular (~390px e, se possível, ~320px)
- [ ] Marquee em uma linha só, andando com o scroll (desce → corre; sobe → volta)
- [ ] Fotos de seção em 4/3, assunto visível
- [ ] Chips de emergência inteiros em uma linha; selo "Casa Maria de Lourdes" visível
- [ ] Sem rolagem horizontal da página; textos sem corte
- [ ] Botões e links tocáveis sem precisão cirúrgica

### Conteúdo e acessibilidade
- [ ] `alt` descritivo em toda foto nova
- [ ] Números/fatos conferem com [CONTENT.md](CONTENT.md)
- [ ] Nenhum PIX/telefone/dado novo sem confirmação
- [ ] Navegação por teclado: foco visível, ordem lógica

## Se um dia voltarem os testes automatizados

Eles precisam mirar o `index.html` atual (não o legado): carregamento sem erro de console, imagens com `alt`, contraste e ausência de rolagem horizontal nos tamanhos-chave já cobririam o essencial.
