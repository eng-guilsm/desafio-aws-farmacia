# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 17 de Maio de 2026
Empresa: Abstergo Industries 
Responsável: Guilherme Santos Macedo

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Guilherme Santos Macedo. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar a diminuição de custos imediatos, aplicando princípios de FinOps (Financial Operations) para eliminar o desperdício de capital e otimizar a infraestrutura em nuvem.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos focados na fronteira eficiente de alocação de recursos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- **Nome da ferramenta:** Amazon S3 Intelligent-Tiering
- **Foco da ferramenta:** Otimização de custos de armazenamento de dados inativos.
- **Descrição de caso de uso:** Farmácias geram alto volume de dados transacionais (notas fiscais, receitas digitais e logs de PDV) que perdem a frequência de acesso após 30 dias, mas exigem retenção legal de longo prazo. A ferramenta move automaticamente esses arquivos "frios" para camadas de armazenamento mais baratas (como o S3 Glacier), reduzindo a conta de storage em até 70% sem exigir esforço de engenharia ou refatoração de código.

Etapa 2: 
- **Nome da ferramenta:** Amazon EC2 Auto Scaling
- **Foco da ferramenta:** Elasticidade computacional e corte de ociosidade (Scale Out/Scale In).
- **Descrição de caso de uso:** O tráfego de vendas flutua drasticamente ao longo do dia, com picos no fim da tarde e ociosidade de madrugada. O Auto Scaling ajusta a quantidade de servidores ativos de forma dinâmica para espelhar a demanda real. Isso evita o provisionamento estático e garante que a empresa pague estritamente pela capacidade computacional que está gerando receita no momento.

Etapa 3: 
- **Nome da ferramenta:** AWS Budgets associado ao AWS Cost Explorer
- **Foco da ferramenta:** Governança financeira, auditoria e prevenção de anomalias de faturamento.
- **Descrição de caso de uso:** Implementação de limites de gastos customizados e alertas em tempo real. Caso algum serviço, banco de dados ou filial ultrapasse o *baseline* de custo diário esperado (devido a picos anômalos de processamento ou erros de script), o sistema notifica imediatamente a diretoria e o time de risco, atuando como um freio de mão para impedir vazamentos no fluxo de caixa.

## Conclusão
A implementação dessas ferramentas na empresa Abstergo Industries tem como esperado a redução sistêmica do desperdício financeiro e a otimização da escalabilidade, o que aumentará a eficiência técnica e a previsibilidade do fluxo de caixa da organização. Recomenda-se a continuidade da utilização das métricas implementadas para a governança do ambiente e a busca por novas arquiteturas *Serverless* que possam mitigar ainda mais o risco de infraestrutura ociosa.

## Anexos

* Matriz de Custos AWS (Estimativa Mensal de Redução).
* Logs de Padrões de Acesso do E-commerce (Amostragem de 30 dias).
* Arquitetura de Referência do Auto Scaling.

Assinatura do Responsável pelo Projeto:

*Guilherme Santos Macedo*
