# Requisitos aprovados

## Substituição do Yoast

- **R01.** Construir um plugin próprio, independente do Astro, para substituir Yoast SEO e Yoast SEO Premium nos usos identificados no Estradas. Validar primeiro no WordPress tradicional.
- **R02.** Inventariar as configurações de Geral e Configurações do Yoast, além das áreas relevantes do Premium. Registrar opções ligadas e desligadas, valores e padrões herdados. Preservar os efeitos atuais. Cada opção desligada identificada nesse inventário deverá ter um controle funcional para ativação no novo painel e permanecer desligada após a migração.
- **R03.** Preservar os metadados históricos preenchidos e vazios e manter a origem Yoast intacta. Conservar os sinais técnicos em uso, incluindo, conforme o inventário, canônicas, regras de indexação, sitemaps, redirecionamentos, dados estruturados e padrões globais. Comparar também páginas iniciais, taxonomias e arquivos.
- **R04.** Evitar emissão duplicada de sinais de SEO durante coexistência ou troca. Validar a comparação de saídas em uma cópia local parcial representativa e depois em homologação.

## Redação e IA

- **R05.** Preservar os campos que os editores usam, inclusive palavra-chave, e os valores cadastrados. Oferecer instruções curtas e um indicador claro de preenchimento.
- **R06.** Ler o rascunho e preencher automaticamente campos vazios nas matérias novas. O conjunto inicial inclui palavra-chave principal, título SEO, meta descrição e slug. Identificar valores gerados, permitir edição e disponibilizá-los para publicação sem clique adicional. Preservar valores existentes e manuais. Gerar slug automaticamente apenas no rascunho.
- **R07.** Oferecer geração sob pedido em matérias publicadas. O redator decide se aplica a sugestão. Salvar e publicar continuam disponíveis com IA pausada, indisponível ou sem sugestões.
- **R08.** Processar internamente, em segundo plano, com recursos isolados do serviço público como desenho recomendado. Hamilton pode ativar e pausar pelo painel. Pausar impede o início de novas gerações e preserva os valores já preenchidos. Medir desempenho e estimar custo por matéria em homologação. Após validação, liberar para toda a redação, atualmente duas pessoas.

## Evolução

- **R09.** Projetar o plugin para futura integração headless. O Projeto Estradas Portal assume as mudanças no Astro. A migração do portal para Astro e WordPress headless fica para depois que os plugins do portal estiverem desenvolvidos.
- **R10.** Aplicar todos os critérios e a autorização previstos em [AGENTS.md](AGENTS.md) antes de qualquer alteração no portal oficial.
