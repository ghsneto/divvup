# Site (divvup.app.br)

Páginas estáticas em pt-BR, sem build: início, termos de uso, política de privacidade e exclusão
de conta (URL pedida pela Play Store: `https://divvup.app.br/excluir-conta/`). O app abre
`/termos` e `/privacidade` (A2, A4, E6).

Publicação na Cloudflare (issue #30) como Worker só de arquivos estáticos, configurado em
`wrangler.jsonc`: Workers e Pages › Criar aplicativo › Continuar com GitHub, este repositório,
nome do projeto `divvup-site`, diretório raiz `site`, comando de implantação `npx wrangler deploy`.
Os domínios `divvup.app.br` e `www.divvup.app.br` são ligados pelo próprio deploy (`routes`).
`.assetsignore` impede que a configuração e este README sejam servidos.

Os textos legais foram escritos para o app como ele funciona hoje. Revise com quem responde
juridicamente pelo app antes de publicar na Play Store.
