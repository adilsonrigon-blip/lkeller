# LKeller — Plataforma v1.0 (base funcional demonstrativa)

## Executar
Abra `index.html` no navegador, ou sirva a pasta com `python -m http.server 8080` e acesse `http://localhost:8080`.

## O que funciona agora
- Site público: Home com banners gerenciáveis, biografia e fotos originais, serviços, conteúdos, loja, solicitações e área de famílias.
- Retaguarda navegável: visão geral, CRUD (criar, editar, listar, pesquisar, excluir) de clientes, banners, conteúdos, produtos, serviços, agendamentos, disponibilidade, pedidos e contatos.
- Configurações do site; banners e publicações afetam imediatamente o site público.
- Carrinho e registro demonstrativo de pedido, formulário de solicitação, exportação/importação JSON, layout responsivo.
- Dados persistidos **apenas no localStorage deste navegador**. Não há sincronização entre dispositivos.
- Estrutura SQL inicial de banco Supabase **exclusivo da LKeller** em `supabase/schema.sql` com RLS restritiva.

## Limites essenciais — não é produção
- Não há autenticação ou autorização real: a retaguarda é visível para todos que abram este protótipo. NÃO publicar este pacote como plataforma real.
- Não há persistência de servidor, transações de pagamentos, frete, emissão fiscal, e-mail, WhatsApp, reservas de horários, videoconferência, controle real de estoque, upload de arquivos, consentimentos LGPD, acesso privado de famílias ou trilha de auditoria.
- O carrinho e o checkout não cobram; a agenda não reserva; o portal das famílias não revela registros sem autenticação.
- NÃO inserir dados pessoais reais, especialmente dados de crianças, documentos, prontuários ou registros de atendimentos.
- Imagens e logotipo são materiais extraídos do portfólio fornecido. Biografia necessita aprovação editorial da Luciane.

## Próximas integrações para produção
1. Criar projeto Supabase novo, **não reutilizar PROTEGE**. Revisar e executar schema SQL; criar conta administradora por fluxo seguro.
2. Conectar CRUD com APIs autenticadas e políticas RLS testadas; migrar dados fictícios de desenvolvimento.
3. Implementar autenticação de clientes e admin, recuperação de senha, MFA admin, consentimentos e retenção LGPD.
4. Agenda com disponibilidade e prevenção de conflito; notificações e envio transacional.
5. Gateway Pix/cartão via backend e webhooks verificados; frete, nota fiscal e entregas digitais protegidas.
6. Testes automatizados de fluxo real, segurança, performance e responsividade antes de qualquer deploy público.

## Testes
`node --check app.js`; testes automatizados de DOM/browser devem ser executados no ambiente disponível. Veja `tests/`.


## Integração Supabase v1.1 (etapa 1)

- Abra `admin-supabase.html` em um servidor HTTPS ou local. Login via Supabase Auth, sem guardar a senha ou sessão no localStorage.
- Requer usuário existente em Supabase Auth **e** linha ativa correspondente em `public.staff_members` com role `admin` ou `staff`. Não há credenciais iniciais padrão.
- CRUD conectado a `clients`, `banners`, `services`, `products`, `contents`. Os sete serviços cadastrados anteriormente estão no banco como rascunhos.
- O painel original em `index.html#admin` permanece **somente demonstrativo** e inseguro para dados reais; não publicá-lo como retaguarda de produção. O portal de famílias, agendamentos, pagamentos e site público ainda não foram integrados.
- O banco aplica RLS; a chave incluída no JS é **publishable**, nunca uma chave secreta.
- Sessão em memória: atualizar a página exige novo login. Não há recuperação de senha nem MFA nesta etapa.
- Verifique o cadastro do primeiro administrador com procedimento administrativo seguro, vinculando um usuário Auth real ao `staff_members`; não crie administradores por e-mail sem confirmar a identidade.
- Testes automatizados aqui são estáticos e sintáticos; ainda faltam testes ponta a ponta com usuários de teste, em desktop e mobile.

## v1.2 — vitrine pública conectada (incremental)
- `public-supabase.html`: página **somente leitura** que consulta serviços, produtos e conteúdos com `published=true` no Supabase. Não exibe rascunhos e não acessa dados privados.
- `public-supabase.js`: chave publishable, escaping de HTML, limite de 100 itens por seção, timeout e tratamento independente de erros.
- A página original `index.html` continua um protótipo com localStorage; **não está integrada** e não deve ser usada para dados reais. A vitrine é uma página adicional, não substituição completa do site.
- O primeiro administrador ainda precisa ser criado e vinculado à tabela `staff_members` com identidade confirmada; nenhum administrador foi criado automaticamente.
- Os serviços seguem não publicados até revisão editorial. Testes realizados: sintaxe JavaScript e verificações estáticas; testes de navegador, autorização por perfil e mobile real continuam pendentes.
