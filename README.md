# Painel Financeiro | Business Intelligence com Agente de Consulta

Aplicação interativa de Business Intelligence desenvolvida para análise de desempenho financeiro, acompanhamento de indicadores e apoio à tomada de decisão gerencial.

O projeto surgiu a partir de um relatório financeiro desenvolvido em Power BI durante a graduação em Sistemas de Informação e evoluiu para uma aplicação web utilizando HTML, CSS e JavaScript, incorporando recursos de análise, simulação de cenários e o protótipo de um agente de consulta financeira.

**[Acessar demonstração do projeto](https://tavaresgrazi.github.io/painel-financeiro-ebitda/)**

![Tela de análise geral](imagens/analise-geral.png)

> **Nota:** Projeto desenvolvido para fins acadêmicos e demonstrativos. Os dados são fictícios e a empresa Nexa Serviços Empresariais não existe.

> **Protótipo:** O agente de consulta demonstra como um assistente pode funcionar dentro de um painel de BI. Nesta versão, ele responde por regras e cálculos sobre os dados, sem usar um modelo de IA.

> **Responsivo:** O painel pode ser usado no computador, no tablet e no celular. [Ver telas no celular](#versão-mobile).

## Objetivo do projeto

Desenvolver uma solução de BI que centralize informações financeiras e facilite a interpretação dos resultados da empresa, permitindo acompanhar indicadores, identificar variações e simular cenários para apoiar decisões gerenciais.

A aplicação reúne informações de faturamento, custos, despesas, DRE, fluxo de caixa e metas em um ambiente interativo, com filtros integrados e diferentes perspectivas de análise.

## Funcionalidades

O painel conta com sete módulos de análise:

| Módulo | Descrição |
|---|---|
| Análise Geral | Visão consolidada dos principais indicadores financeiros e operacionais. |
| Faturamento | Acompanhamento das receitas e desempenho por período. |
| Gastos Operacionais | Análise de custos e despesas por categoria. |
| DRE | Demonstração do Resultado do Exercício e indicadores de rentabilidade. |
| Unidades e Centros | Comparativo de desempenho entre unidades e centros de custo. |
| Fluxo de Caixa | Acompanhamento das movimentações financeiras. |
| Metas e Cenários | Monitoramento de metas e simulação de resultados. |

**Recursos disponíveis:**

- Filtros dinâmicos por ano, mês, unidade e centro de custo, com seleção múltipla.
- Indicadores financeiros e comparativos por período.
- Simulação de cenários com alterações independentes de receita, custos e despesas.
- Análise contextual da tela selecionada por meio do agente de consulta.
- Geração de relatórios executivos, com opção de copiar o conteúdo ou salvar em PDF.
- Interface responsiva, adaptada para computadores, tablets e celulares.

A base de dados contempla o período de janeiro de 2025 a agosto de 2026.

## Versão mobile

![Análise geral, simulador e agente de consulta na versão para celular](imagens/celular.png)

O painel é responsivo e mantém os sete módulos, os filtros, o simulador e o agente em telas menores. No celular:

- os indicadores são reorganizados em duas colunas;
- os gráficos são redesenhados na largura da tela;
- as tabelas que não cabem viram listas: ao tocar em uma linha, os demais valores aparecem.

Para testar, basta abrir a [demonstração](https://tavaresgrazi.github.io/painel-financeiro-ebitda/) no navegador do celular, sem instalar nada.

## Agente de consulta financeira (protótipo)

![Agente de consulta financeira](imagens/agente.png)

O agente de consulta é um **protótipo**. A proposta é demonstrar como um assistente integrado ao painel pode ajudar gestores a obter respostas rápidas e orientar quem ainda não conhece a localização das informações.

É possível escolher perguntas prontas ou digitar consultas simples. As respostas consideram os dados disponíveis e os filtros aplicados no painel.

**Exemplos de consultas:**

| Categoria | Exemplo |
|---|---|
| Indicadores | Estamos atingindo a meta de EBITDA? |
| Períodos | Qual foi a receita de maio de 2026? |
| Localização de informações | Onde encontro os gastos por conta? |
| Simulações | Qual seria o resultado se os custos caíssem 3%? |
| Conceitos financeiros | O que significa EBITDA? |

### Escopo do protótipo

| Nesta versão | Possível evolução |
|---|---|
| Perguntas prontas e consultas por palavras-chave | Interpretação de perguntas livres com um modelo de IA |
| Respostas calculadas com os dados do painel | Análises mais elaboradas, com contexto da conversa |
| Base de dados fictícia incluída na página | Conexão com uma base de dados real |

### Funcionamento e integração com IA

Na versão publicada, o agente utiliza um mecanismo próprio de reconhecimento de palavras-chave e regras de consulta, realizando cálculos diretamente com os dados do painel e respeitando os filtros ativos.

Essa implementação permite que o recurso funcione sem dependência de APIs externas, chaves de acesso ou custos de utilização de modelos de IA.

O projeto também possui uma estrutura preparada para integração com modelos de inteligência artificial, permitindo ampliar a capacidade de interpretação das perguntas e interação com os dados da aplicação em ambientes compatíveis, como o Claude Artifacts.

## Simulador de cenários financeiros

![Simulador de cenários](imagens/simulador.png)

O simulador permite avaliar possíveis impactos financeiros a partir de alterações nos valores de receita, custos e despesas.

A simulação utiliza como referência a base de agosto de 2026, considerando os dados consolidados da empresa.

Os parâmetros são independentes, permitindo analisar diferentes combinações e observar seus impactos nos resultados financeiros.

> **Importante:** As simulações representam cenários hipotéticos e não projeções ou previsões financeiras.

## Tecnologias e ferramentas

| Tecnologia | Aplicação no projeto |
|---|---|
| Power BI | Desenvolvimento do relatório financeiro original. |
| Excel | Organização e estruturação da base de dados. |
| HTML5 | Estrutura da aplicação web. |
| CSS3 | Estilização e responsividade da interface. |
| JavaScript | Lógica de negócio, filtros, cálculos, interações e agente de consulta. |
| GitHub Pages | Hospedagem e disponibilização da aplicação. |

A aplicação foi desenvolvida sem dependência de bibliotecas externas.

## Demonstração

**[Acessar o Painel Financeiro](https://tavaresgrazi.github.io/painel-financeiro-ebitda/)**

Explore os módulos de análise, indicadores financeiros, simulação de cenários e agente de consulta.

## Sobre o projeto

Este projeto representa a aplicação prática de conhecimentos em Business Intelligence, análise de dados, indicadores financeiros e desenvolvimento de soluções interativas.

A proposta foi transformar um relatório analítico em uma aplicação web que, além de apresentar informações, oferece recursos para exploração dos dados, simulação de cenários e consulta gerencial.

## Autora

**Graziele Tavares**

Estudante de Sistemas de Informação | Analista de Dados e Business Intelligence em formação.

- [LinkedIn](https://linkedin.com/in/graziele-tavares)
- [GitHub](https://github.com/tavaresgrazi)
