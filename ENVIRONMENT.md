# Ambiente técnico

Verificação em 10/12/2026, a partir do sistema de arquivos, configuração do LocalWP e consultas locais desta sessão. Versões observadas devem ser reconfirmadas antes de implementar.

| Componente | Evidência |
| --- | --- |
| Workspace Estradas SEO | Checkout separado dos diretórios do LocalWP e do Projeto Estradas Portal. |
| WordPress LocalWP | Instalação headless existente. WordPress 7.2 no arquivo local de versão. |
| PHP | LocalWP configurado para 8.4.28. O PHP de linha de comando também informou 8.4.28. Versão em execução no site pendente de verificação. |
| WordPress HTTP | Use o endereço apresentado pelo LocalWP e verifique as rotas de administração e REST API. A sessão de 10/12/2026 não conseguiu resolver o hostname local. Status ativo e REST API pendentes. |
| Plugins locais encontrados | `classic-editor`, `estradas-community`, `estradas-enquetes`, `estradas-seo-fields`, `wordpress-seo` e `wordpress-seo-premium`. A listagem de pastas confirma presença em disco. Estado de ativação pendente. |
| Astro | Projeto existente do Estradas Portal. Encontrados `astro.config.mjs` e `package.json`, com `astro dev` no script iniciado por `npm run dev`. Astro 7.4.14 instalado, dependência declarada `^7.4.14`. Node.js do terminal v26.13.1. |
| Astro HTTP | Endereços informados: `http://localhost:4321/` e `http://127.0.0.1:4321/`. Porta documentada 4321. A consulta a 127.0.0.1 falhou e nenhum listener foi observado nesta sessão. |
| Homologação | Ambiente isolado e URL a confirmar antes da validação. |
| Produção | `https://estradas.com.br/`, VPS Hostinger, AlmaLinux, CyberPanel e LiteSpeed, conforme informado por Hamilton. Alterações proibidas nesta etapa. |
| GitHub | [hamiltondosanjos/seo-estradas](https://github.com/hamiltondosanjos/seo-estradas). |

O plugin deve permanecer em workspace próprio. Os diretórios do WordPress local e do Astro podem ser vinculados como referência de leitura. Para instalar em LocalWP futuramente, use o diretório do novo plugin dentro de `wp-content/plugins`, após confirmar o ambiente. Backups e amostras de dados ficam em armazenamento isolado.
