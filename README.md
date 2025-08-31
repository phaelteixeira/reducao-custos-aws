# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 31/08/2025
Empresa: Abstergo Industries
Responsável: Raphael Rosário Teixeira

## INTRODUÇÃO
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Raphael Rosário Teixeira.
O objetivo do projeto foi elencar 3 serviços AWS, com finalidade de realizar diminuição de custos imdediatos.

## Descrição do projeto
O projeto de implementação de ferramentas foi construido em 3 etapas, cada uma com seus objetivos especificados a seguir, serão descritas as etapas do projeto:

## Etapa 1
Nome da ferramenta: Amazon S3 Intelligent-Tiering

Foco da ferramenta: Armazenamento de objetos com otimização automática de custos.

Descrição de caso de uso: A Abstergo Industries possui grandes volumes de dados de diferentes departamentos, com padrões de acesso variados e imprevisíveis. A utilização do S3 Intelligent-Tiering permite que os dados sejam automaticamente movidos entre camadas de armazenamento de acordo com a frequência de acesso, garantindo que dados pouco acessados fiquem em camadas mais econômicas, sem impacto na disponibilidade. Isso reduz custos de armazenamento sem a necessidade de monitoramento manual constante.

## Etapa 2
Nome da ferramenta: Amazon EC2 Spot Instances

Foco da ferramenta: Redução de custos computacionais em cargas de trabalho flexíveis.

Descrição de caso de uso: A empresa realiza processamento de grandes volumes de dados em horários variados. A adoção de EC2 Spot Instances permite utilizar capacidade de computação ociosa da AWS a preços significativamente menores que instâncias sob demanda. Isso é ideal para tarefas que podem tolerar interrupções, como análises de big data e testes de sistemas, proporcionando economia imediata nos custos de infraestrutura.

## Etapa 3
Nome da ferramenta: AWS Lambda

Foco da ferramenta: Computação serverless baseada em eventos.

Descrição de caso de uso: Para automatizar processos internos e reduzir o overhead de servidores permanentes, a Abstergo Industries implementou funções Lambda que executam tarefas específicas, como processamento de arquivos, integração de dados e notificações. Com o pagamento apenas pelo tempo de execução real, a empresa reduz significativamente custos com infraestrutura ociosa e aumenta a escalabilidade de aplicações críticas.

## Conclusão
A implementação dessas três ferramentas AWS proporcionará uma redução imediata de custos operacionais e de infraestrutura, ao mesmo tempo que aumenta a eficiência e produtividade da Abstergo Industries. A automação do gerenciamento de dados, a utilização de capacidade computacional ociosa e a execução de tarefas serverless permitem que a empresa concentre recursos em atividades estratégicas, ao invés de manutenção de sistemas, garantindo maior agilidade, escalabilidade e competitividade no mercado.
