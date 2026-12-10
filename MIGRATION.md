# Migração do Yoast

1. Preparar uma cópia isolada a partir de backup, com reportagens de épocas variadas, campos preenchidos e vazios, taxonomias, autores, configurações globais, redirecionamentos, registros com exceções e os arquivos necessários à amostra. Preservar vínculos entre registros. Restringir acesso e impedir indexação pública.
2. Registrar a saída de referência do Yoast e as configurações do mesmo ambiente antes de mudar o responsável pelo SEO. Usar as mesmas URLs ou normalizar apenas a diferença de domínio do ambiente de teste.
3. Mapear os dados realmente encontrados. Distinguir valor explícito, campo vazio e padrão herdado. Registrar tipos, origem, exceções e regras de precedência.
4. Simular em leitura e importar em lotes com pontos de retomada, registros de resultado e proteção contra sobrescrita. Reexecutar um lote deve produzir o mesmo resultado esperado. Preservar as tabelas e os campos originais do Yoast.
5. Comparar registros e saídas, investigar divergências e ensaiar a reversão. Evitar saídas simultâneas do Yoast e do Estradas SEO.
6. Aplicar os pré-requisitos de [DEPLOYMENT.md](DEPLOYMENT.md) para qualquer mudança futura em produção.

O mapeamento e os procedimentos de importação concretos dependem do inventário. A migração de dados independe da geração por IA.
