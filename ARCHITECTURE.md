# Arquitetura

O Estradas SEO é um plugin WordPress com responsabilidades de configuração global, edição de metadados, geração dos sinais de SEO, migração do Yoast e geração de sugestões. O modelo de dados e a estrutura do código dependem do inventário. O WordPress tradicional é o primeiro ambiente de entrega. A futura interface headless exporá os dados necessários ao Astro, com a renderização pública sob responsabilidade do Projeto Estradas Portal.

A saída de SEO deve ter um único responsável por modo de execução. Na fase de comparação, o plugin novo pode inspecionar ou calcular a saída sem publicá-la junto com a do Yoast. A estratégia de coexistência e troca será demonstrada em homologação.

A IA deve processar rascunhos internamente e em segundo plano. A geração usa o texto disponível na versão enfileirada e deve respeitar mudanças manuais posteriores. A separação dos recursos de processamento do servidor público é a recomendação de arquitetura a validar. Modelo, limites, fila, esquema de dados, temas compatíveis e contratos REST permanecem em definição.
