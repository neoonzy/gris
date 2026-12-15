# Operação

## Rotina de manutenção

- **Conteúdo:** textos e números vivem direto no `index.html`. Fatos oficiais em [CONTENT.md](CONTENT.md); qualquer número novo precisa de fonte/confirmação da equipe.
- **Fotos novas:** origem atual é a pasta pública do Google Drive "CInCoders/Material" (oficinas de argila, serigrafia e personalização de sandálias). Processo completo no [Guia de manutenção](GUIA_DE_MANUTENCAO.md).
- **Contato:** e-mail grisespacosolidario@gmail.com; Instagram https://instagram.com/grisespacosolidario. O formulário do site é `mailto:` — não há caixa de entrada do site para monitorar, as mensagens vão para o e-mail de quem envia/abre o cliente de e-mail.

## Acessos necessários

- GitHub: repositório `neoonzy/gris` (branch + PR; merge com aprovação).
- Vercel: projeto `gris` (preview e produção; previews podem pedir login SSO).
- Google Drive: pasta de material fotográfico, quando houver fotos novas.

## Antes de qualquer publicação

Siga o checklist do Guia de manutenção: branch separada, preview, validação visual nos dois tamanhos de tela, conferência de fundos de seção, `alt` nas fotos, nenhum dado sem confirmação.

## Incidentes

- Site fora do ar ou quebrado após deploy: reverta o último commit da `main` e redeploye (ver [DEPLOYMENT.md](DEPLOYMENT.md)).
- Preview pedindo login: é o SSO da Vercel, não defeito do site.
