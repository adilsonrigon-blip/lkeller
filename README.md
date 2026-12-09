# LKeller — v1.3 demonstração completa sem Supabase

## Executar
Abra `index.html` ou rode `python -m http.server 8080` nesta pasta e acesse `http://localhost:8080`. Funciona sem Supabase, sem instalação de dependências e sem conexão à internet (exceto links externos).

## Módulos navegáveis
- Site público: home, banners, identidade LKeller, biografia, serviços, artigos e loja.
- Atendimentos: solicitação de agendamento e visualização administrativa simulada.
- Famílias: apresentação da área reservada; login e documentos privados **não disponíveis** sem backend.
- Loja: catálogo, carrinho e registro demonstrativo de pedidos; sem pagamentos reais.
- Retaguarda: painel, clientes fictícios, banners, conteúdos, serviços, produtos, solicitações, disponibilidade, pedidos, contatos, configurações e importação/exportação JSON.
- Layout responsivo com menu mobile e fotografias sem corte.

## Importante
**Ambiente exclusivamente demonstrativo.** Os dados são salvos no `localStorage` do navegador; não sincronizam entre computadores, não possuem backup automático nem proteção de acesso. Não cadastre informações pessoais reais, CPF, dados de crianças ou registros de atendimentos. Não publique este pacote como sistema operacional de clientes.

O código do Supabase em `supabase/schema.sql` é apenas referência para integração futura; não é executado pela demonstração. O projeto PROTEGE não é utilizado.

## Testes
`node --check app.js` e `node --test tests/static.test.cjs`. Testes automatizados de segurança, pagamentos e autenticação real dependem de backend e não fazem parte desta versão.
