# Azure Data Factory | Cost Monitoring

<p align="center">
  <img src="https://img.shields.io/badge/Azure-Data%20Factory-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure Data Factory" />
  <img src="https://img.shields.io/badge/DIO-Lab%20Pr%C3%A1tico-7B2CBF?style=for-the-badge" alt="DIO Lab Prático" />
  <img src="https://img.shields.io/badge/Status-Etapa%20inicial%20conclu%C3%ADda-2E8B57?style=for-the-badge" alt="Etapa inicial concluída" />
</p>

<p align="center">
  <strong>Da criação do recurso à visibilidade de custos: primeiros passos para uma operação Azure mais consciente.</strong>
</p>

---

## Visão geral

Este repositório documenta a etapa inicial do laboratório **“Criando um monitoramento de Custos no Data Factory”**, realizado durante a formação da [DIO](https://www.dio.me/).

O objetivo desta entrega foi provisionar uma instância do **Azure Data Factory V2**, organizar os recursos em um Resource Group e conhecer os ambientes do serviço e de análise de custos do Azure.

> **Transparência sobre o escopo:** a aula acompanhada foi concluída na etapa de criação do recurso. Portanto, este repositório registra o ambiente provisionado e as verificações realizadas — não afirma que pipelines, alertas ou orçamentos específicos do projeto tenham sido configurados.

## O que foi realizado

- Criação do Resource Group `rg-adf-cost-monitoring`.
- Provisionamento do Azure Data Factory V2: `adf-cost-monitoring-valquiria`.
- Região selecionada: **East US**.
- Abertura do Azure Data Factory Studio.
- Acesso ao painel **Monitor** para conhecer a área de acompanhamento de execuções.
- Consulta à **Análise de custos** da assinatura. Na captura registrada, o portal informa que não há custo relatado no período selecionado e não apresenta um valor numérico.

## Arquitetura da etapa entregue

```mermaid
flowchart TD
    A[Azure Subscription] --> B[Resource Group<br/>rg-adf-cost-monitoring]
    B --> C[Azure Data Factory V2<br/>adf-cost-monitoring-valquiria]
    C --> D[Data Factory Studio]
    A --> E[Cost Management<br/>Cost Analysis]
    D -. painel consultado .-> F[Monitor]
```

O painel **Monitor** do Data Factory acompanha execuções e atividades de pipelines. Já a **Análise de custos** pertence ao Cost Management do Azure e apresenta os custos associados ao escopo selecionado. São recursos com finalidades diferentes.

## Ambiente e configurações

| Item | Configuração |
|---|---|
| Plataforma | Microsoft Azure |
| Serviço | Azure Data Factory |
| Versão | V2 |
| Resource Group | `rg-adf-cost-monitoring` |
| Data Factory | `adf-cost-monitoring-valquiria` |
| Região | East US |
| Rede | Ponto de extremidade público |
| Status desta entrega | Recurso criado e Studio acessado |

## Evidências do projeto

As capturas de tela do ambiente foram organizadas na pasta `images/`:

### 1. Resource Group e recurso provisionado

![Resource Group com o Azure Data Factory](images/01-resource-group.png)

### 2. Visão inicial do Data Factory Studio

![Tela inicial do Azure Data Factory Studio](images/02-data-factory-studio.png)

### 3. Painel Monitor

![Painel Monitor sem execuções](images/03-monitor.png)

A ausência de execuções é esperada nesta etapa: nenhum pipeline foi criado ou executado.

### 4. Análise de custos

![Análise de custos da assinatura](images/04-cost-analysis.png)

Na captura, o portal informa que não há custo relatado durante o período selecionado, mas os indicadores aparecem sem valor numérico. Portanto, a imagem não comprova um total de US$ 0,00. A consulta é uma evidência pontual, não uma garantia de custo futuro nem um limite de gastos.

### 5. Confirmação da implantação\n\n![Implantação do Azure Data Factory concluída](images/05-deployment-success.png)\n\nA tela confirma que a implantação do grupo de recursos foi concluída com sucesso.\n\n## Controle de custos e boas práticas

Como o ambiente foi criado para fins de estudo, foram adotadas precauções para evitar consumo desnecessário:

- Não foram criados nem executados pipelines.
- Não foram habilitados gatilhos.
- Não foi configurado Integration Runtime adicional.
- Não foram iniciadas atividades de movimentação ou transformação de dados.
- A Análise de custos foi consultada para observar o consumo registrado.

**Importante:** o Azure Data Factory pode gerar custos conforme os recursos e operações utilizados. Orçamentos e alertas ajudam a acompanhar gastos, mas não bloqueiam automaticamente o consumo. Antes de ampliar o laboratório, consulte a [página oficial de preços do Azure Data Factory](https://azure.microsoft.com/pricing/details/data-factory/data-pipeline/) e a [documentação do Cost Management](https://learn.microsoft.com/azure/cost-management-billing/costs/).

## Próximas etapas possíveis

As etapas abaixo não fazem parte da entrega atual. Poderão ser desenvolvidas caso sejam solicitadas na continuação do laboratório:

- [ ] Aprofundar a análise de custos por serviço e período.
- [ ] Estudar a criação de orçamento e alertas de custo.
- [ ] Documentar novas configurações e evidências, caso sejam realizadas.

## Aprendizados

Este laboratório permitiu praticar o provisionamento de recursos no Azure, a organização por grupos de recursos e a navegação entre o Data Factory Studio e o Cost Management.

Mais do que criar um serviço, a proposta é desenvolver o hábito de observar o consumo e registrar com clareza o que foi efetivamente configurado — uma prática essencial para trabalhar com ambientes em nuvem de forma responsável.

---

<p align="center">
  <strong>Projeto de aprendizagem • DIO + Microsoft Azure</strong><br/>
  <sub>Documentação da etapa efetivamente realizada.</sub>
</p>
