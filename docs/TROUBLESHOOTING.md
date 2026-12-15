# Problemas comuns e soluções

## Seções brancas ficaram verdes (ou herdaram cor de outra seção)

Causa clássica: **divs não fechadas**. Se o bloco da marquee (fundo verde) ficar sem fechar, as seções seguintes ficam aninhadas dentro dela e herdam o fundo. Já aconteceu ao duplicar grupos da marquee com substituição automática.

**Como resolver:** confira o balanço de `<div>`/`</div>` do trecho editado (contar aberturas e fechamentos), reconstrua o bloco limpo se necessário e só então suba. Nunca duplique blocos com regex sem conferir a estrutura resultante.

## Foto de seção gigante ou mal enquadrada no desktop

Foto em largura total sem limite de altura vira uma faixa enorme no monitor, e o corte central automático pode comer o assunto (principalmente foto vertical cortada para horizontal).

**Como resolver:** fotos de seção usam largura total com **altura limitada a 480px no desktop** e proporção **4/3 no celular**, com **ponto focal manual** (`object-position: center 30%`, `center bottom` etc., conforme onde está o assunto). Confira sempre nos dois tamanhos.

## Marquee com fim visível / parando

Com poucas repetições do lema, em tela larga aparece o fim da faixa antes do loop. Pausa no hover também já fez a faixa "parar" no meio da página.

**Como resolver:** a marquee atual é **dirigida por JavaScript** com várias repetições idênticas do grupo e deslocamento em módulo da largura de um grupo — loop sem buraco. No celular, o movimento vem do scroll da página. Não volte para animação CSS com poucas repetições nem reative pausa no hover sem testar em tela larga.

## Preview da Vercel pede login

É a proteção SSO dos previews. Quem valida precisa estar logado na Vercel (conta/time do projeto). Não é erro do site nem do deploy.

## Editor travando ao abrir o index.html

O arquivo tem ~3,2 MB por causa das imagens em base64. Evite abrir/rolar o arquivo inteiro com quebra de linha automática; faça buscas pontuais e edições localizadas. Ao adicionar fotos, comprima antes (largura máxima ~1100–1500px, JPEG qualidade ~78) para não inflar o arquivo.

## Deploy saiu mas produção não mudou

Confira se o deploy foi da branch certa: produção vem da **`main`**. Branch de feature gera só preview. Merge na `main` é o que publica — e só com aprovação explícita.
