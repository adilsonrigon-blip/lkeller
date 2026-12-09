# LKeller v2.0 — candidata demonstrativa
Copie os arquivos extraídos para a raiz do repositório main, sem excluir auth/callback ou outros arquivos existentes. Faça backup antes. A versão utiliza uma chave localStorage nova para separar exemplos dos dados v1.3; os dados anteriores não são migrados automaticamente.

Inclui portal fictício, histórico, materiais, cancelamento e reagendamento simulados, catálogo fictício, pedidos, estoque, gestão de famílias e sessões, financeiro demonstrativo e três textos editoriais adicionais. Preserva os arquivos de imagem e módulos anteriores.

Validação: node --check app.js e node --test tests/static.test.cjs aprovados. Teste Chromium bloqueado por política do ambiente (ERR_BLOCKED_BY_ADMINISTRATOR); não houve homologação funcional ou visual mobile. Suite browser_test.py incluída para execução em ambiente autorizado. Não considerar produção. Não inserir dados reais. Sem autenticação, Supabase ou pagamento real. Conteúdo e preços fictícios sujeitos à revisão. Não houve deploy.
