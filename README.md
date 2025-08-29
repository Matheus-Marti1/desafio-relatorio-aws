# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 29/08/2025

Empresa: Abstergo Industries

Responsável: Matheus Augusto Marti

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Matheus Augusto Marti. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido  em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas  do projeto:

Etapa 1:
- Nome da ferramenta: AWS Cost Explorer
- Foco da ferramenta: Análise e Visualização de Custos
- Descrição de caso de uso: A empresa possuía uma visão limitada sobre quais serviços e recursos específicos estavam consumindo a maior parte do orçamento da AWS. Com a ativação e utilização do AWS Cost Explorer, foi possível criar relatórios personalizados para visualizar os custos por serviço (EC2, S3, RDS), por tags de projeto e por conta. Essa análise detalhada permitiu identificar rapidamente instâncias EC2 ociosas e volumes EBS não atachados, que foram subsequentemente desligados ou removidos, gerando uma economia imediata.

Etapa 2:
- Nome da ferramenta: AWS Compute Optimizer
- Foco da ferramenta: Otimização de Recursos de Computação (Right-Sizing)
- Descrição de caso de uso: Muitas das instâncias EC2 da Abstergo Industries foram provisionadas com base em estimativas de pico, resultando em um subaproveitamento constante da capacidade computacional. O AWS Compute Optimizer foi utilizado para analisar o histórico de métricas de utilização (CPU, Memória, Rede) e, com base em machine learning, recomendou tipos de instância mais adequados e econômicos para cada carga de trabalho. A aplicação dessas recomendações em ambientes de desenvolvimento e homologação reduziu os custos de computação em até 25% nessas áreas, sem impacto na performance.

Etapa 3:
- Nome da ferramenta: Amazon S3 Intelligent-Tiering
- Foco da ferramenta: Otimização Automática de Custos de Armazenamento
- Descrição de caso de uso: A empresa armazena um volume crescente de dados (logs, backups, documentos) no Amazon S3, com padrões de acesso que se tornam imprevisíveis com o tempo. Manter todos os dados na classe de armazenamento S3 Standard era ineficiente e caro. Ao habilitar a classe de armazenamento S3 Intelligent-Tiering para os buckets relevantes, a AWS passou a mover automaticamente os objetos menos acessados para camadas de armazenamento de menor custo (Acesso Infrequente e Acesso de Arquivo Instantâneo), sem a necessidade de intervenção manual ou impacto na performance de recuperação. Isso otimizou os custos de armazenamento de forma contínua e automática.

## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado uma redução mensurável nos custos mensais da AWS, maior governança e visibilidade sobre os gastos em nuvem, e a garantia de que os recursos de computação e armazenamento estão dimensionados de forma eficiente, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos

Assinatura do Responsável pelo Projeto:

Matheus Augusto Marti