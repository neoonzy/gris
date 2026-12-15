# Problemas conhecidos e pendências

Atualizado para refletir o site atual (arquivo único). Itens do app React antigo foram removidos daqui porque aquele código não roda mais.

## Pendências

1. **Branch `feat/fotos-drive` não mergeada.** Fotos reais das oficinas, seção 04 reformulada sem imagem e marquee nova estão só no preview, aguardando validação e aprovação de merge.
2. **Autorização de imagem das crianças** a confirmar com a equipe antes de publicar fotos com closes identificáveis.
3. **Marca d'água "GRIS"** nas fotos da oficina de sandálias (canto inferior) — pode brigar com as formas sobrepostas; posicionar a forma cobrindo ou aceitar como assinatura.
4. **Limpeza do legado React** (`src/`, `package.json`, `tests/`, `public/`) pendente; requer aprovação explícita.
5. **Veredito da Google Sans Flex nos títulos** pendente.
6. **Peso do `index.html`** (~3,2 MB, imagens em base64): cada foto nova aumenta o arquivo e o tempo de carregamento. Comprimir sempre.
7. **Sem testes automatizados** sobre o site atual; a suíte antiga era do app React. Validação é manual (ver TESTING.md).
8. **Preview da Vercel com login (SSO):** validação externa pode travar na tela de login.
9. Pastas de fotos vazias no Drive de origem (Desenho; Shampoo e sabão ecológico) e ausência de foto ampla só do território e de retratos formais da equipe.

## Resolvidos recentemente (não reintroduzir)

- Marquee com fim visível no desktop e faixa deslizável com começo/fim no celular → marquee infinita via JS.
- Fotos de seção gigantes/mal enquadradas no desktop → largura total com altura limitada a 480px e ponto focal manual.
- Seções brancas herdando fundo verde da marquee por divs não fechadas → estrutura da marquee reconstruída; conferir balanço de divs ao editar.
