# Como contribuir

Obrigado por ajudar a manter o site do GRIS Solidário. Antes de mexer, leia o [Guia de manutenção](docs/GUIA_DE_MANUTENCAO.md).

## Regras básicas

1. **Nunca edite direto na `main`.** Crie uma branch separada (ex.: `feat/nome-curto`, `fix/nome-curto`).
2. O site atual é o **`index.html` único e autocontido**. Os arquivos do app React antigo (`src/`, `package.json`, `tests/`, `public/`) não são usados — não edite nem apague sem aprovação.
3. Gere um **preview na Vercel** da sua branch e valide visualmente no computador **e** no celular.
4. **Merge só com aprovação explícita** do responsável pelo site.
5. Não publique chave PIX, QR Code ou telefone sem confirmação da equipe do GRIS (ver [docs/CONTENT.md](docs/CONTENT.md)).
6. Fotos com crianças identificáveis em primeiro plano só com autorização de imagem confirmada (ver [docs/PRIVACY_AND_ASSETS.md](docs/PRIVACY_AND_ASSETS.md)).

## Passo a passo

```bash
git clone https://github.com/neoonzy/gris.git
cd gris
git checkout -b feat/minha-mudanca
# edite o index.html (ou a documentação)
# abra o index.html no navegador para conferir
git add index.html
git commit -m "feat: descrição curta da mudança"
git push origin feat/minha-mudanca
```

Depois, abra um Pull Request descrevendo o que mudou e cole o link do preview da Vercel. O template de PR já traz o checklist.

## Commits

Mensagens curtas em português, no padrão `feat:`, `fix:`, `docs:`, `chore:` seguido de descrição no imperativo. Exemplo: `fix: marquee infinita no desktop e guiada pelo scroll no celular`.

## O que conferir antes de pedir merge

- [ ] Página abre sem erro e sem imagem quebrada
- [ ] Computador e celular conferidos (layout, fotos, marquee)
- [ ] Nenhuma seção mudou de cor de fundo sem querer
- [ ] Textos alternativos (`alt`) das fotos novas preenchidos
- [ ] Nenhum dado novo (PIX, telefone, números) sem fonte/confirmação
