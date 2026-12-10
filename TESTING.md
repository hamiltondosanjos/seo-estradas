# Validação

| Cenário | Evidência esperada |
| --- | --- |
| WordPress tradicional | Comparação entre Yoast e Estradas SEO nas mesmas URLs da amostra. Verificar HTML, cabeçalhos e respostas relevantes para canônicas, robots, metadados, schema, sitemaps e redirecionamentos que o inventário confirmar. |
| Cobertura do acervo | Incluir reportagens antigas e recentes, páginas iniciais e de arquivo, taxonomias, campos vazios e preenchidos, exceções e herança de padrões. |
| Configurações globais | Conferir valores importados e comportamento ligado/desligado, tanto no estado migrado quanto ao mudar o controle em homologação. |
| Migração e reversão | Simular, interromper, retomar e repetir lotes. Conferir integridade da origem, do destino e dos sinais públicos na reversão. |
| Fluxo editorial | Checar campo manual, marca de geração, instrução, slug em rascunho, solicitação em matéria antiga e publicação quando a IA estiver indisponível ou pausada. Testar edição manual enquanto uma geração está em andamento. |
| Desempenho e custo | Comparar com IA ligada e pausada. Medir latência editorial e pública, tempo por geração e recursos consumidos com carga representativa. Registrar limites de aceite antes da aprovação. |
| Headless futuro | Validar os campos e sinais fornecidos pelo WordPress e a saída renderizada pelo Astro na fase de integração. |

Toda divergência relevante tem de ser explicada e resolvida ou submetida a Hamilton antes de liberar a mudança. A validação compara sinais técnicos observáveis. O comportamento de indexação e tráfego deve continuar sendo acompanhado depois de uma eventual troca.
