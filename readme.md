# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 07 de fevereiro de 2026
Empresa: Abstergo Industries 
Responsável: Liedson Marchioro

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Liedson Marchioro. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

**Etapa 1:**
- **Amazon EC2 Auto Scaling**
- **Foco:** Otimização automática de recursos computacionais
- **Descrição de caso de uso:** Implementação de escalabilidade automática para ajustar a capacidade das instâncias EC2 conforme a demanda real. Durante horários de baixo tráfego (noites e fins de semana), o sistema reduz automaticamente o número de instâncias ativas, diminuindo custos em até 40%. Nos períodos de pico, a capacidade aumenta automaticamente, garantindo performance sem desperdício de recursos.

**Etapa 2:**
- **Amazon S3 Intelligent-Tiering**
- **Foco:** Gestão inteligente de armazenamento de dados
- **Descrição de caso de uso:** Migração de dados armazenados para classes de armazenamento otimizadas automaticamente. Arquivos raramente acessados são movidos para camadas de menor custo (S3 Glacier), enquanto dados frequentemente utilizados permanecem em acesso rápido. Essa estratégia pode reduzir custos de armazenamento em até 70% sem necessidade de gerenciamento manual.

**Etapa 3:**
- **AWS Cost Explorer e AWS Budgets**
- **Foco:** Monitoramento e controle de gastos em tempo real
- **Descrição de caso de uso:** Implementação de dashboards de monitoramento de custos com alertas automáticos quando os gastos ultrapassam limites predefinidos. O Cost Explorer identifica recursos ociosos e oportunidades de economia, enquanto o AWS Budgets envia notificações preventivas, permitindo ações corretivas antes do fim do ciclo de faturamento. Estimativa de economia de 15-25% através de identificação de desperdícios.

## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado a redução de 50-60% dos custos operacionais com infraestrutura em nuvem, maior previsibilidade orçamentária e eliminação de desperdícios com recursos ociosos, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos

- Manual de configuração do Auto Scaling
- Política de migração de dados para S3 Intelligent-Tiering
- Dashboard de monitoramento de custos AWS
- Relatório de baseline de custos pré-implementação
- Planilha de projeção de economia trimestral

Assinatura do Responsável pelo Projeto:

Liedson Marchioro