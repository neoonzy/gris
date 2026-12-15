# Deploy

## Produção

- **URL:** https://gris-solidario.vercel.app
- **Vercel:** projeto `gris` (`prj_2DV2A3Ve0jsEwOwZDTQ7xeHC2ZpD`), time do responsável
- **Fonte:** branch `main` do GitHub `neoonzy/gris`

Push/merge na `main` gera deploy de produção. Como o site é um `index.html` estático, não há etapa de build do site atual (se a Vercel mostrar framework Vite, é resíduo da configuração do app antigo — o que vale é o `index.html` da raiz).

## Preview (branches)

Cada branch pode gerar um **deploy de preview** na Vercel, com URL própria no formato `gris-<hash>-<time>.vercel.app`. É esse link que deve acompanhar o Pull Request para validação visual.

> ⚠️ Previews podem exigir **login na Vercel (SSO)**. Quem valida precisa estar logado na conta/time. Se o link abrir tela de login para alguém de fora, não é erro do site.

## Fluxo recomendado

1. Crie a branch e faça as alterações no `index.html`.
2. Push da branch → confira o preview gerado (ou dispare o deploy da branch no painel da Vercel).
3. Valide no computador e no celular.
4. Abra o PR com o link do preview.
5. **Merge só com aprovação explícita** do responsável → produção atualiza a partir da `main`.

## Se algo der errado em produção

- Reverter o commit na `main` (ou restaurar o `index.html` anterior) e fazer novo deploy é o caminho mais rápido, já que o site é um arquivo só.
- O site antigo continua acessível na branch `backup/site-atual`, se um dia for preciso consultá-lo.
