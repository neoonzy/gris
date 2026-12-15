# Design system (regras visuais)

Estas regras vieram de rodadas de revisão com o responsável. Não quebre sem conversar.

## Tema e cores

- **Tema claro apenas.**
- Paleta **saturada**: seções coloridas têm fundo forte com texto branco de alto contraste; seções brancas continuam brancas.
- Laranja da logo sempre presente; fundo branco é permitido e bem-vindo.
- Sem padrão de fundo nas seções de Parceiros e da campanha de letramento climático; Parceiros centralizado.
- Cards sem borda superior colorida.

## Transições entre seções (ondas)

- Onda **só de branco para colorido**. Colorido → branco: corte reto.
- Topo da marquee reto; onda só **abaixo** da marquee.
- Cada onda com forma e altura diferentes; sem emenda visível (sobreposição de 1px).

## Formas e fotos

- **Formas orgânicas sobrepostas às fotos** (z-index por cima da imagem), referência: Rede GERA.
- Asterisco orgânico é o motivo decorativo; **nada de guarda-chuva de frevo**.
- Sem marca d'água gigante de asterisco sobre fundos.
- Fotos de seção: no **desktop**, largura total com **altura limitada a 480px**; no **celular**, proporção **4/3**. Ponto focal manual por foto (`object-position`), nunca corte central automático sem conferir.
- Logo laranja no header, branca no footer.

## Tipografia

- **Bricolage Grotesque**: números de impacto, marquee e slogan do footer.
- **Google Sans Flex**: em teste nos títulos (veredito pendente — não troque por conta própria).

## Componentes e comportamento

- **Marquee verde** em **uma linha só**, inclusive no celular; infinita no desktop, guiada pelo scroll no celular.
- **Sem barra fixa inferior. Sem barra de progresso de leitura.**
- **Sem sombras** em cards/botões.
- **Border-radius em múltiplos de 4px** (4, 8, 12, 16, 20, 24…).
- Nav desktop: item ativo sem sublinhado, só fundo laranja claro sutil.
- Botão voltar ao topo pequeno, aparece só ao rolar para cima.
- Chips de emergência inteiros em uma linha no celular; selo verde "Casa Maria de Lourdes" visível no mobile.
