# JSM: Prioridades, filas com JQL e automação

Laboratório 4 da minha trilha prática de estudos em **Atlassian: Jira + Confluence**.

## Objetivo

Explorar recursos de gerenciamento de serviços do **Jira Service Management (JSM)**, trabalhando com prioridades de atendimento, metas de SLA (Service Level Agreement), filas personalizadas utilizando JQL e regras de automação.

O laboratório tem como objetivo compreender como esses recursos ajudam a organizar chamados, acompanhar prazos de atendimento e automatizar tarefas repetitivas em um ambiente de Help Desk.

## Arquitetura

![Arquitetura](prints/Arquitetura.png)

## O que foi realizado

1. Configurei prioridades em dois tickets para diferenciar o nível de urgência das solicitações.
2. Explorei os SLAs disponíveis no projeto e conheci suas metas de atendimento.
3. Consultei o relógio do SLA dentro de um ticket para acompanhar o tempo de atendimento.
4. Criei uma fila personalizada chamada **Alta prioridade**, utilizando uma consulta JQL para filtrar os chamados.
5. Configurei uma regra de automação simples para executar uma ação automaticamente de acordo com uma condição definida.
6. Testei a regra de automação e consultei o registro de auditoria para verificar sua execução.

## Conceitos aplicados

### 1. Prioridades

As prioridades permitem classificar os chamados de acordo com sua urgência e impacto, ajudando a equipe a identificar quais solicitações precisam de maior atenção.

### 2. SLAs (Service Level Agreements)

Os SLAs estabelecem metas de tempo para atendimento e resolução dos chamados. O relógio exibido no ticket permite acompanhar o prazo e identificar se a solicitação está dentro da meta definida.

### 3. Filas personalizadas com JQL

As filas permitem organizar os tickets de acordo com critérios específicos. Neste laboratório, utilizei JQL para criar uma fila que exibe chamados classificados como alta prioridade.

### 4. Regras de automação

A automação permite executar ações automaticamente quando determinadas condições são atendidas, reduzindo tarefas manuais e tornando o fluxo de atendimento mais eficiente.

## Evidências do laboratório

Os prints abaixo demonstram as configurações realizadas e os testes dos recursos utilizados durante o exercício.

<!-- Salve os prints na pasta /prints e adicione as referências abaixo. -->

### 1. Prioridades dos tickets

![Prioridades dos tickets](prints/NivelPrioridade.png)

### 2. Configuração dos SLAs

![Configuração dos SLAs](prints/SLA.png)

### 3. Fila de alta prioridade com JQL (project = GDT AND resolution = Unresolved AND priority in (Highest, High) ORDER BY created ASC)

![Fila de alta prioridade](prints/Prioridade.png)

### 4. Regra de automação

![Regra de automação](prints/Automação.png)

### 5. Registro de auditoria

![Registro de auditoria](prints/Comentário.png)

## O que aprendi

- Como utilizar prioridades para organizar e classificar chamados de suporte.
- Como funcionam os SLAs e suas metas de tempo de atendimento e resolução.
- Como acompanhar o cumprimento dos prazos por meio do relógio de SLA.
- Como utilizar JQL para criar filas personalizadas e visualizar tickets de acordo com critérios específicos.
- Como configurar regras de automação para executar ações sem intervenção manual.
- Como utilizar o registro de auditoria para verificar e analisar a execução de regras automatizadas.
- Como esses recursos contribuem para melhorar a organização e a eficiência de um Help Desk.

## Área de conhecimento

**Jira Service Management —** gerenciamento de tickets, prioridades, SLAs, JQL, filas personalizadas, automação e auditoria.

## Limpeza e gerenciamento de recursos

O laboratório foi realizado utilizando o plano **Atlassian Free**, respeitando os limites de utilização disponíveis.

Não realize upgrade nem aceite períodos de avaliação (trial) de planos pagos.

Como medida de controle, a regra de automação pode ser desativada em **Automação > interruptor da regra**, evitando execuções desnecessárias e preservando a cota disponível no plano Free.
