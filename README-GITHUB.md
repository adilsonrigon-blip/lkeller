# LKeller — preparação para GitHub Pages

Este pacote é para publicação temporária. **Não publica o demonstrador local** (`app.js` e o painel sem login). A raiz usa a vitrine Supabase; o painel real está em `admin-supabase.html`.

URL esperada após ativar Pages: `https://adilsonrigon-blip.github.io/lkeller/`
Callback: `https://adilsonrigon-blip.github.io/lkeller/auth/callback/`

## Publicação
1. Criar repositório `lkeller` separado do PROTEGE.
2. Enviar apenas o conteúdo desta pasta (não incluir `demo-local/`).
3. Settings > Pages > Deploy from a branch > main > /(root).
4. Confirmar a URL HTTPS publicada e testar callback antes de novo convite.
5. No Supabase Authentication > URL Configuration, adicionar a URL de callback acima às Redirect URLs e definir Site URL como a URL temporária base enquanto o domínio definitivo não está publicado.
6. Em Authentication > Email Templates, verificar que o convite aponta para a URL de callback autorizada (por exemplo usando `{{ .RedirectTo }}` com fluxo que realmente envia `redirectTo`). Convites enviados pelo painel podem usar a Site URL por padrão.
7. Enviar novo convite e verificar ativação antes de inserir o usuário em `staff_members`.

## Segurança e limitações
- Chave pública publishable no frontend; jamais incluir service_role/secret.
- A página callback suporta token_hash, fragmento de sessão e code, mas o fluxo PKCE requer o verificador original no mesmo navegador e armazenamento adequado; testar o fluxo real.
- O painel administrativo usa sessão em memória e login por senha; precisa homologação real de perfis, MFA e controles LGPD.
- Não usar para dados pessoais reais antes da homologação.
