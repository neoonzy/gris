# Arquitetura

## Site atual (produção)

Um único arquivo **`index.html`** na raiz do repositório, autocontido (~3,2 MB):

- **HTML** semântico, seções numeradas de 01 a 08 mais hero, marquee, emergência, campanha, registros e footer.
- **CSS inline** em `<style>`: tema claro, paleta saturada, ondas entre seções, formas orgânicas sobrepostas às fotos.
- **JavaScript inline** em `<script>`: marquee infinita (contínua no desktop, guiada pelo scroll no celular), contadores de impacto, galeria de registros com ampliação, formulário `mailto:`.
- **Imagens embutidas em base64** (data URI) — não há pasta de assets do site atual.
- **Fontes** via Google Fonts (Bricolage Grotesque; Google Sans Flex em teste nos títulos).

Não há build, servidor nem banco de dados. Servir o arquivo basta. Hospedagem: Vercel, projeto `gris`, produção a partir da branch `main` em https://gris-solidario.vercel.app.

### Consequências práticas

- Editar o site = editar o `index.html`. Cuidado: ele é grande por causa das imagens em base64; editores podem travar ao abrir/rolar. Prefira edições pontuais (buscar e substituir trechos) a reescrever o arquivo inteiro.
- Cada foto nova aumenta o tamanho do arquivo. Comprima antes de embutir (ver Guia de manutenção).
- Sem cache de assets separados: quem acessa baixa o arquivo inteiro. Manter o total sob controle é parte da manutenção.

## Legado (não usado)

O repositório ainda contém o app React antigo: `src/`, `package.json`, `tests/`, `public/` e configurações associadas. **Nada disso é usado pelo site atual.** A limpeza está pendente e requer aprovação explícita do responsável — não apague por conta própria.

O site antigo completo está preservado na branch **`backup/site-atual`**.

## Branches

- `main` — produção.
- `backup/site-atual` — site React antigo, só referência.
- `feat/fotos-drive` — fotos reais das oficinas (Drive "CInCoders/Material"), seção 04 reformulada e marquee nova. **Não mergeada**; preview na Vercel protegido por login. Merge só com aprovação.
