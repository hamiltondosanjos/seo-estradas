# Instruções para agentes do Estradas SEO

## Regra crítica — proteção do ambiente de produção

Esta regra tem prioridade sobre as demais diretrizes técnicas do projeto. O portal https://estradas.com.br está em produção, com audiência ativa e operação jornalística diária. Desenvolva e teste exclusivamente em ambiente local e, posteriormente, em homologação controlada. Consulte o portal público somente para análise, diagnóstico e referência em leitura.

É proibido nesta etapa alterar o portal ou usá-lo como ambiente de testes. A proibição inclui instalar, atualizar ou desativar plugins, inclusive Yoast SEO e Yoast SEO Premium, modificar arquivos, banco de dados, configurações do WordPress, URLs, redirecionamentos, sitemaps ou metadados públicos, alterar DNS, VPS ou serviços e executar escritas por API ou implantações automáticas.

Qualquer implantação futura exige desenvolvimento concluído, testes locais, validação em homologação, auditoria técnica de SEO, validação da migração, backups, plano de reversão e autorização expressa de Hamilton. Permissão para operar localmente só se aplica ao ambiente local. Em caso de dúvida sobre o ambiente, interrompa a operação e confirme com Hamilton.

## Retomada do trabalho

- Leia [STATUS.md](STATUS.md), [REQUIREMENTS.md](REQUIREMENTS.md), [DECISIONS.md](DECISIONS.md) e [ENVIRONMENT.md](ENVIRONMENT.md).
- Consulte o guia operacional de Hamilton quando ele estiver disponível no contexto autorizado. Antes de compartilhar conteúdo, reorganizar o workspace ou agendar rotinas, peça autorização a Hamilton. Preserve fontes, datas e incertezas ao registrar decisões.
- Trabalhe no plugin Estradas SEO. O Projeto Estradas Portal é responsável pelo front-end Astro e pela integração geral. Documente necessidades de integração em [API.md](API.md). Alterar o código do front-end principal exige autorização de Hamilton.
- Reuse os ambientes existentes. Consulte a documentação, confirme caminhos e versões, WordPress ativo, REST API, porta do Astro e plugins próprios antes de implementar. Atualize [ENVIRONMENT.md](ENVIRONMENT.md) com a evidência. A criação de outra instalação WordPress ou projeto Astro exige autorização de Hamilton. Uma cópia local parcial para comparar o Yoast já foi autorizada para a fase de validação.
- O plugin será construído do zero. A instalação local de `estradas-seo-fields` serve como contexto do ambiente.
- Separe requisitos aprovados, opções em avaliação e funcionalidades verificadas. Registre decisões, evidências e pendências nos arquivos correspondentes. Para escolhas de escopo ou arquitetura ainda em aberto, use o Grill Me com uma pergunta por turno, explicando a recomendação e o trade-off.
