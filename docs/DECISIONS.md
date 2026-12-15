# Decisões

Registro das decisões que moldaram o site atual. Antes de desfazer alguma, converse com o responsável.

## Decidido

1. **Arquivo único autocontido.** O site atual é um `index.html` com tudo inline e imagens em base64, substituindo o app React antigo (preservado em `backup/site-atual`).
2. **Tema claro apenas.** Sem tema escuro.
3. **Paleta saturada.** Seções que tinham fundo claro ganharam fundo colorido forte com texto branco; seções brancas continuam brancas.
4. **Ondas só branco → colorido.** Colorido → branco é reto; topo da marquee é reto, com onda só abaixo dela. Cada onda tem forma/altura própria, sem emenda visível.
5. **Formas orgânicas sobrepostas às fotos** (z-index), inspiradas na Rede GERA. Nada de simplificação exagerada.
6. **Sem barra fixa inferior** e **sem barra de progresso de leitura**.
7. **Sem sombras.** Border-radius sempre em múltiplos de 4px.
8. **Logo original:** laranja no header, branca no footer.
9. **Asterisco orgânico** como motivo decorativo. Guarda-chuva de frevo foi testado e rejeitado.
10. **Marquee verde em uma linha** também no celular; infinita no desktop e guiada pelo scroll no celular.
11. **Sem PIX/telefone no site.** Contribuir é falar com a equipe.
12. **Fluxo de trabalho:** branch separada → preview na Vercel → validação visual → merge só com aprovação explícita.

## Em teste / pendente de veredito

- **Google Sans Flex nos títulos** (Bricolage Grotesque segue nos números de impacto, na marquee e no slogan do footer).
- **Branch `feat/fotos-drive`:** fotos reais das oficinas, seção 04 sem imagem e marquee nova aguardando validação/merge.
- **Limpeza do legado React** (`src/`, `package.json`, `tests/`, `public/`): pendente, requer aprovação.
