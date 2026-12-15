# GRIS Solidário — site

Site institucional do **GRIS Espaço Solidário — Casa Maria de Lourdes**, associação comunitária da Vila Arraes, Várzea, Recife/PE, ativa desde agosto de 2018.

- **Produção:** https://gris-solidario.vercel.app
- **Repositório:** https://github.com/neoonzy/gris
- **Hospedagem:** Vercel, projeto `gris`, deploy a partir da branch `main`

## Como o site funciona hoje

O site atual é **um único arquivo `index.html` autocontido** (cerca de 3,2 MB): HTML, CSS e JavaScript inline, imagens embutidas em base64 (data URI) e fontes do Google Fonts. Não há build necessário para o site atual: abrir o `index.html` no navegador já mostra a página completa.

> ⚠️ Os arquivos do app React antigo (`src/`, `package.json`, `tests/`, `public/`) continuam neste repositório, mas **não são usados pelo site atual**. A limpeza deles está pendente e requer aprovação do responsável. O site antigo está preservado na branch `backup/site-atual`.

## Estrutura da página

Hero → marquee verde ("Solidariedade que salva vidas") → emergência → 01 Quem somos → 02 Onde estamos/Território → 03 O que fazemos → campanha Se liga aí, bença → 04 Nossa caminhada → 05 Conexões/Parceiros (Rede GERA) → 06 Em circulação → Registros (galeria) → 07 Fortaleça essa rede → 08 Faça parte (formulário `mailto:`, não armazena nada) → footer.

## Para quem vai manter

Leia primeiro o **[Guia de manutenção](docs/GUIA_DE_MANUTENCAO.md)** — ele explica como editar conteúdo e fotos, o fluxo branch → preview → merge → deploy, as regras de design que não devem ser quebradas e os problemas comuns.

Resumo do fluxo: trabalhe sempre em **branch separada**, gere **preview na Vercel**, valide visualmente (computador e celular) e só faça **merge com aprovação explícita** do responsável.

## Documentação

| Arquivo | Conteúdo |
|---|---|
| [docs/GUIA_DE_MANUTENCAO.md](docs/GUIA_DE_MANUTENCAO.md) | Guia completo para próximos mantenedores |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Arquitetura atual (arquivo único) e legado React |
| [docs/CONTENT.md](docs/CONTENT.md) | Fatos de conteúdo oficiais e o que nunca publicar sem confirmação |
| [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md) | Regras visuais do site |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Deploy na Vercel (preview e produção) |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Decisões tomadas e pendentes |
| [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) | Problemas conhecidos e pendências |
| [docs/OPERATIONS.md](docs/OPERATIONS.md) | Operação do dia a dia |
| [docs/PRIVACY_AND_ASSETS.md](docs/PRIVACY_AND_ASSETS.md) | Privacidade, fotos e autorização de imagem |
| [docs/TESTING.md](docs/TESTING.md) | Como validar antes de publicar |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Problemas comuns e soluções |
| [ACCESSIBILITY.md](ACCESSIBILITY.md) | Acessibilidade |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Como contribuir |

## Contato do GRIS

- Endereço: Rua Diogo Barbosa Machado, 15 — Vila Arraes, Várzea, Recife/PE, CEP 50810-290
- E-mail: grisespacosolidario@gmail.com
- Instagram: https://instagram.com/grisespacosolidario
- CNPJ: 45.534.157/0001-35
