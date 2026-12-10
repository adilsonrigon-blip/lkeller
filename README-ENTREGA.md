# LKeller v2.2 — candidata demonstrativa
Base: ZIP v2.1. Mantém o mesmo armazenamento local e adiciona coleções de dependentes e lançamentos. Exporte backup antes de atualizar. Não use dados reais.

Novidades: calendário mensal administrativo, seleção opcional de horários de 60 minutos conforme disponibilidade e bloqueios, cadastro de dependentes, receitas e despesas com situação e totais liquidados. Mantidos os módulos de banners, loja, artigos e configurações da v2.1. Não há checkout novo, relatórios financeiros completos ou integração operacional.

Testes: node --check app.js; node --test tests/*.test.cjs (2 aprovados, 27 rotas em DOM simulado). Teste Chromium bloqueado por ERR_BLOCKED_BY_ADMINISTRATOR; homologação visual e fluxos reais de navegador pendentes. Não é versão final.

Deploy: extraia na raiz da branch main do repositório LKeller, preserve arquivos externos ao pacote, faça commit. Sem conexão ao Supabase. Não altere PROTEGE.
