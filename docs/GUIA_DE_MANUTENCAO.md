# Guia de manutenção — site do GRIS Solidário

Guia para quem assumir o site. Se você só ler um documento, leia este.

## 1. O que é este site

Site institucional do **GRIS Espaço Solidário — Casa Maria de Lourdes** (Vila Arraes, Várzea, Recife/PE, desde agosto de 2018).

- Produção: https://gris-solidario.vercel.app
- Repositório: https://github.com/neoonzy/gris
- Hospedagem: Vercel, projeto `gris`, a partir da branch `main`

Estrutura da página: hero → marquee verde → emergência → 01 Quem somos → 02 Onde estamos/Território → 03 O que fazemos → campanha Se liga aí, bença → 04 Nossa caminhada (marcos 2018/2023/2026) → 05 Conexões/Parceiros Rede GERA → 06 Em circulação → Registros (galeria) → 07 Fortaleça essa rede → 08 Faça parte → footer.

## 2. Como o site funciona (arquitetura real)

O site é **um único arquivo `index.html` autocontido** (~3,2 MB) na raiz do repositório:

- HTML + CSS + JavaScript **inline**;
- imagens **embutidas em base64** (data URI) — não existe pasta de imagens do site atual;
- fontes do Google Fonts;
- **sem build, sem servidor, sem banco de dados**. Abrir o arquivo no navegador mostra o site inteiro.

> ⚠️ **Legado:** `src/`, `package.json`, `tests/` e `public/` são do app React antigo e **não são usados**. Não edite nem apague sem aprovação explícita do responsável (limpeza pendente). O site antigo está na branch `backup/site-atual`.

Consequências: editar o site é editar o `index.html`; o arquivo é pesado por causa das fotos em base64, então faça **edições pontuais** (buscar o trecho, trocar o trecho) e comprima toda foto nova.

## 3. Fluxo de trabalho (não pule etapas)

1. **Branch separada** a partir da `main`: `git checkout -b feat/nome-curto` (ou `fix/…`, `docs/…`). Nunca edite direto na `main`.
2. Faça a alteração e confira abrindo o `index.html` localmente.
3. `git push` da branch e gere/confira o **preview na Vercel** (URL `gris-<hash>-<time>.vercel.app`). Previews podem pedir **login na Vercel (SSO)** — quem valida precisa estar logado.
4. **Validação visual** no computador **e** no celular (checklist na seção 8).
5. Abra o **Pull Request** com o link do preview e o checklist preenchido.
6. **Merge só com aprovação explícita do responsável.** Merge na `main` = deploy de produção.

Commits curtos em português: `feat: …`, `fix: …`, `docs: …`.

## 4. Como editar conteúdo

- Textos, números e links estão direto no HTML das seções. Busque pelo título da seção (ex.: `id="caminhada"`) e edite o trecho.
- **Fatos oficiais** (endereço, CNPJ, 59 famílias, 1.100+ residências, slogan, e-mail, Instagram) estão em [CONTENT.md](CONTENT.md). Não invente números nem datas; mudou algo, confirme com a equipe e atualize o CONTENT.md junto.
- O formulário "Faça parte" é `mailto:` e **não armazena nada** — não troque por serviço de formulário sem conversar (privacidade).

### Conteúdo que nunca entra sem confirmação da equipe

- ❌ Chave PIX, QR Code ou dados bancários
- ❌ Telefone/WhatsApp
- ❌ Números de impacto sem fonte
- ❌ Nomes de crianças/famílias atendidas

Hoje, contribuir pelo site é falar com a equipe (e-mail grisespacosolidario@gmail.com). Instagram só como link, sem o @ como texto.

## 5. Como trocar/adicionar fotos

Origem atual: pasta pública do Google Drive **"CInCoders/Material"** (oficinas de argila, serigrafia e personalização de sandálias; logos; cartaz Se liga aí, bença).

1. **Escolha** pensando na seção: hero pede coletivo + território; detalhes de mãos dão respiro sem expor rostos; foto posada de grupo funciona no fechamento (Faça parte).
2. **Autorização:** crianças identificáveis em primeiro plano só com autorização de imagem confirmada com a equipe. Na dúvida, prefira plano médio, costas/perfil ou detalhe.
3. **Comprima** antes de embutir: largura máxima ~1500px (hero) ou ~1100px (demais), JPEG qualidade ~78. Foto de celular sem compressão pode ter vários MB e travar a página.
4. **Embuta em base64**: converta o JPEG para data URI (`data:image/jpeg;base64,…`) e use como `src` do `<img>`. Ferramentas: qualquer conversor local ou um script curto em Python (`base64` + Pillow para redimensionar). Nunca cole a foto "crua" sem comprimir.
5. **`alt` descritivo** sempre: quem aparece, onde, fazendo o quê.
6. **Enquadramento:** fotos de seção têm largura total com **altura limitada a 480px no desktop** e proporção **4/3 no celular**. Defina o **ponto focal** com `object-position` (ex.: `center 30%` para rostos no terço superior, `center bottom` para mostrar a parte inferior) e confira nos dois tamanhos — corte central automático já estragou foto vertical aqui.
7. Fotos de sandálias têm **marca d'água "GRIS"** no canto inferior: posicione forma/recorte para não brigar com ela, ou aceite como assinatura.

## 6. Marquee (faixa verde)

- Uma linha só, inclusive no celular.
- **Infinita via JavaScript**: várias repetições idênticas do grupo de frases, deslocamento em módulo da largura de um grupo. No desktop anda continuamente; **no celular anda a partir do scroll** da página (desce → corre, sobe → volta).
- Não reduza o número de repetições (em tela larga aparece o fim da faixa), não reative pausa no hover sem testar, e ao duplicar grupos confira o **fechamento das divs** (ver seção 9).

## 7. Regras de design que não devem ser quebradas

Resumo de [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md):

- Tema **claro** apenas; paleta saturada, seções coloridas com texto branco, seções brancas continuam brancas.
- Ondas só **branco → colorido**; colorido → branco reto; topo da marquee reto, onda só abaixo dela; sem emenda visível.
- **Formas orgânicas sobrepostas** às fotos (z-index); asterisco orgânico sim, guarda-chuva de frevo não.
- **Sem sombras**; border-radius em **múltiplos de 4px**.
- Logo **laranja no header, branca no footer**.
- **Sem barra fixa inferior, sem barra de progresso de leitura.**
- Bricolage Grotesque nos números/marquee/slogan do footer; Google Sans Flex em teste nos títulos (veredito pendente).
- Nav desktop: item ativo sem sublinhado, fundo laranja claro sutil. Parceiros centralizado, sem padrão de fundo.

## 8. Checklist antes de publicar

- [ ] Branch separada, preview gerado e link no PR
- [ ] Computador: seções, fundos, ondas, marquee contínua sem fim, fotos contidas e enquadradas
- [ ] Celular: marquee em uma linha andando com o scroll, fotos 4/3, sem rolagem horizontal, chips de emergência inteiros
- [ ] Nenhuma seção mudou de cor sem querer
- [ ] `alt` em toda foto nova; autorização de imagem confirmada
- [ ] Fatos conferem com CONTENT.md; nenhum PIX/telefone sem confirmação
- [ ] Links funcionando (Instagram, e-mail, âncoras, formulário)
- [ ] Aprovação explícita do responsável antes do merge

## 9. Problemas comuns (já aconteceram)

| Sintoma | Causa provável | Correção |
|---|---|---|
| Seções brancas ficaram verdes | Divs da marquee não fechadas; seções aninhadas dentro dela herdam o fundo | Contar `<div>`/`</div>` do trecho; reconstruir o bloco limpo |
| Foto gigante/mal enquadrada no desktop | Largura total sem limite de altura; corte central automático | Altura ≤480px no desktop, 4/3 no celular, `object-position` manual |
| Marquee acaba / para no meio | Poucas repetições; pausa no hover | Manter repetições e o JS atual; testar em tela larga |
| Preview pede login | SSO da Vercel | Logar na conta/time do projeto; não é defeito |
| Editor travando no index.html | Arquivo de ~3,2 MB com base64 | Edições pontuais; comprimir fotos novas |
| Deploy ok mas produção igual | Deploy foi de branch (preview), não da `main` | Merge aprovado na `main` publica |

Detalhes em [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## 10. Estado atual e pendências

- **Branch `feat/fotos-drive`** (não mergeada): fotos reais das oficinas do Drive, seção 04 Nossa caminhada reformulada sem imagem (marcos 2018/2023/2026) e marquee infinita nova. Aguardando validação/merge.
- Limpeza do legado React pendente de aprovação.
- Veredito da Google Sans Flex nos títulos pendente.
- Sem testes automatizados sobre o site atual; validação manual (ver [TESTING.md](TESTING.md)).
- Lacunas de material: pastas Desenho e Shampoo/sabão ecológico vazias no Drive; falta foto ampla só do território e retratos da equipe.

## 11. Documentação relacionada

[README](../README.md) · [CONTRIBUTING](../CONTRIBUTING.md) · [ACCESSIBILITY](../ACCESSIBILITY.md) · [ARCHITECTURE](ARCHITECTURE.md) · [CONTENT](CONTENT.md) · [DESIGN_SYSTEM](DESIGN_SYSTEM.md) · [DEPLOYMENT](DEPLOYMENT.md) · [DECISIONS](DECISIONS.md) · [KNOWN_ISSUES](KNOWN_ISSUES.md) · [OPERATIONS](OPERATIONS.md) · [PRIVACY_AND_ASSETS](PRIVACY_AND_ASSETS.md) · [TESTING](TESTING.md) · [TROUBLESHOOTING](TROUBLESHOOTING.md)
