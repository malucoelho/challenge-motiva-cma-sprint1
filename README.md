# CMA - Centro Inteligente de Monitoramento de Ativos Rodoviários

**Challenge Motiva 2026.2 - Sprint 1 (pesquisa e documentação)**

| | |
|---|---|
| **Equipe** | Joma |
| **Integrante** | Maria Luiza Coelho Inocencio - RM 576414 |

---

## Sumário

1. [Descrição do problema e do contexto](#1-descrição-do-problema-e-do-contexto)
2. [Frente 1 - Contexto e problema](#2-frente-1---contexto-e-problema)
3. [Frente 2 - Base técnica e organização dos dados](#3-frente-2---base-técnica-e-organização-dos-dados)
4. [Frente 3 - Arquitetura e inteligência de decisão](#4-frente-3---arquitetura-e-inteligência-de-decisão)
5. [Dados e indicadores](#5-dados-e-indicadores)
6. [Diagrama da arquitetura do CMA](#6-diagrama-da-arquitetura-do-cma)
7. [Regras de diagnóstico, classificação e priorização](#7-regras-de-diagnóstico-classificação-e-priorização)
8. [Funcionalidades e visualizações do painel](#8-funcionalidades-e-visualizações-do-painel)
9. [Papel da análise computacional e da Inteligência Artificial](#9-papel-da-análise-computacional-e-da-inteligência-artificial)
10. [Plano para a Sprint 02](#10-plano-para-a-sprint-02)
11. [Fontes consultadas](#11-fontes-consultadas)

---

## 1. Descrição do problema e do contexto

A Motiva opera rodovias e outros sistemas de transporte que dependem de equipamentos tecnológicos para manter a segurança dos usuários, a fluidez do tráfego e a continuidade dos serviços: câmeras de monitoramento (CFTV), painéis de mensagens variáveis (PMV), sistemas de análise de tráfego (SAT), estações meteorológicas (SCA) e telefones de emergência (Callbox).

Esses equipamentos geram alarmes, registros de funcionamento e históricos de manutenção, mas os dados costumam ficar espalhados em sistemas e planilhas diferentes. Isso dificulta decidir o que atender primeiro. Um equipamento com muitos alarmes pode não representar risco imediato, enquanto outro aparentemente estável pode estar se degradando e comprometer uma operação crítica.

**Pergunta central do desafio:** como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco, por meio de um Centro Inteligente de Monitoramento de Ativos?

**Proposta:** o CMA reúne os dados dos equipamentos em um cadastro único, calcula um **índice de saúde (0 a 100)**, classifica cada ativo como normal, atenção ou crítico, combina essa condição com a **criticidade operacional** para calcular o risco e recomenda a ação de manutenção. O resultado é apresentado em um painel para os gestores.

**Escopo desta Sprint:** pesquisa, definição da arquitetura, dos indicadores e dos critérios de decisão. Os cálculos mostrados foram feitos com dados **simulados**, conforme permitido no enunciado.

---

## 2. Frente 1 - Contexto e problema

### 2.1 Principais equipamentos e sua contribuição

| Equipamento | Papel na operação |
|---|---|
| **CFTV** | Dá ao centro de controle visão em tempo real da via, para detectar acidentes, congestionamentos e animais na pista. |
| **PMV** | Informa o motorista sobre ocorrências, obras e condições da via. A Motiva Sorocabana, ao instalar novos painéis, destacou que eles levam mensagens dinâmicas sobre tráfego, ocorrências, obras e campanhas educativas [1]. |
| **SAT** | Mede volume e velocidade do tráfego e ajuda a identificar congestionamentos. |
| **SCA** | Mede variáveis como chuva, vento e visibilidade, apoiando alertas de risco. |
| **Callbox** | Telefone de emergência que liga o usuário ao centro de controle (CCO). Costuma ser instalado a cada quilômetro nas rodovias concedidas [2]. |

### 2.2 Falhas, sinais e impactos

- **Falhas comuns:** perda de energia, queda de comunicação, desgaste de componentes, sujeira ou umidade, vandalismo e descalibração de sensores.
- **Informações que revelam o problema:** alarmes, status online/offline, tempo de indisponibilidade, histórico de ocorrências e manutenções, tempo de funcionamento.
- **Impactos da indisponibilidade:** atraso na detecção de acidentes, usuários sem alerta, emergência sem canal de contato, dados de tráfego e clima incorretos e risco de descumprir exigências do regulador. A ARTESP, por exemplo, mantém especificações técnicas para fiscalizar a operacionalidade desses equipamentos nas concessões paulistas [3].

### 2.3 Manutenção corretiva, preventiva e preditiva

| Tipo | Quando atua | Característica | Limitação |
|---|---|---|---|
| **Corretiva** | Depois da falha | Devolve o ativo à condição operacional o mais rápido possível, mas é associada a avarias e interrupções [4]. | Indisponibilidade já ocorreu. |
| **Preventiva** | Em intervalos fixos | Segue cronograma baseado em tempo ou uso, independentemente da condição real do equipamento [5]. | Pode trocar peças em bom estado ou deixar passar desgaste acelerado. |
| **Preditiva** | Quando os dados indicam necessidade | Usa dados, sensores e análises para conhecer a condição em tempo real [6]. | Exige coleta e organização de dados. |

**Benefícios de acompanhar continuamente a condição dos ativos:** menos paradas inesperadas, intervenção no momento certo, prioridade para os equipamentos mais críticos, decisões apoiadas em dados e rastreáveis, e histórico organizado para análises futuras.

**Conclusão própria:** a corretiva continuará necessária para falhas inesperadas, mas o CMA deve apoiar principalmente a manutenção preditiva, combinando condição do equipamento e criticidade do trecho.

### 2.4 Aprofundamento escolhido: Opção A - análise de equipamentos

#### CFTV (câmera de monitoramento)

- **Função:** câmera de monitoramento rodoviário com movimentação (PTZ), com ou sem análise inteligente de vídeo [7].
- **Problemas possíveis:** perda de imagem, travamento do giro, lente suja ou embaçada, queda de link, falha de energia, vandalismo.
- **Dados monitoráveis:** status online/offline, tempo de queda, qualidade do vídeo, resposta aos comandos, temperatura interna.
- **Consequência da falha:** o operador perde a visão de um trecho e demora a detectar ocorrências.

#### PMV (painel de mensagens variáveis)

- **Função:** comunicar ao motorista, em tempo real, a situação da via [1].
- **Problemas possíveis:** módulos de LED apagados, falha de comunicação com o CCO, falha de energia, superaquecimento, mensagem travada ou desatualizada.
- **Dados monitoráveis:** percentual de LEDs com defeito, status de comunicação, temperatura, tensão de alimentação, última mensagem exibida.
- **Consequência da falha:** o motorista não recebe alertas de acidente ou obra à frente, o que aumenta o risco de colisão e de congestionamento.

#### Callbox (telefone de emergência)

- **Função:** permitir que o usuário se comunique com o CCO. O equipamento registra dados como o quilômetro de origem e o horário da chamada [8].
- **Problemas possíveis:** falha de áudio, bateria ou painel solar degradado, perda de comunicação, dano físico, vandalismo.
- **Dados monitoráveis:** resultado de testes periódicos de chamada, nível de bateria, última comunicação com o CCO, número de falhas por trecho.
- **Consequência da falha:** é um canal de socorro importante porque nem sempre há sinal de celular contínuo nos trechos [9]. Um callbox sem comunicação pode atrasar um atendimento.

**Análise própria:** os três equipamentos falham de formas diferentes, mas todos dependem de energia e comunicação. Muitos alarmes não significam necessariamente risco alto, enquanto um callbox sem comunicação por dias é crítico. Por isso o índice de saúde precisa ser combinado com a criticidade operacional.

---

## 3. Frente 2 - Base técnica e organização dos dados

### 3.1 Cadastro e histórico dos equipamentos

Cada ativo tem um **cadastro** (informações estáveis) e um **histórico** (eventos ao longo do tempo).

**Cadastro**

| Campo | Descrição |
|---|---|
| `id` | Identificador único do equipamento |
| `tipo` | CFTV, PMV, SAT, SCA ou CALLBOX |
| `rodovia` e `km` | Localização na via |
| `latitude` e `longitude` | Posição para exibição no mapa |
| `data_instalacao` | Para calcular o tempo de funcionamento |
| `criticidade` | 1 (baixa), 2 (média) ou 3 (alta) |
| `estado_operacional` | operando, degradado ou fora de operação |

**Histórico**

| Registro | Campos |
|---|---|
| Alarmes | `id_equipamento`, `data_hora`, `tipo_alarme`, `duracao_min` |
| Manutenções e inspeções | `id_equipamento`, `data`, `tipo` (corretiva, preventiva, inspeção), `descricao` |
| Disponibilidade | `id_equipamento`, `periodo`, `disponibilidade_pct` |
| Índice de saúde | `id_equipamento`, `data`, `indice` |

### 3.2 Estruturas de dados, busca e ordenação

Em Python, cada equipamento pode ser um **dicionário**, e o conjunto de equipamentos uma **lista de dicionários** (ou um dicionário indexado pelo `id`).

- **Consulta por identificador:** um dicionário indexado por `id` encontra o equipamento em tempo praticamente constante.
- **Busca linear:** percorre a lista e filtra por critério (por exemplo, todos os PMV, ou todos os ativos de uma rodovia). Simples e suficiente para poucos registros.
- **Busca binária:** funciona em listas **já ordenadas** (por `id` ou `km`), com custo logarítmico. Útil quando a base cresce.
- **Ordenação:** os equipamentos são ordenados por risco (do maior para o menor) para montar o ranking de prioridades. Em Python, `sorted()` com `key` resolve; para fins didáticos, o mesmo resultado pode ser obtido com *bubble sort* ou *insertion sort*.

### 3.3 Algoritmos, condicionais, repetições e funções

- **Repetição (`for`):** percorre todos os equipamentos e seus registros.
- **Funções:** `calcular_notas()`, `calcular_indice()`, `classificar()`, `calcular_risco()`, `recomendar_acao()`. Cada uma faz uma coisa e pode ser testada separadamente.
- **Condicionais (`if/elif/else`):** transformam o índice em classe (normal, atenção ou crítica) e o risco em ação recomendada.
- **Indicadores produzidos:** índice de saúde por equipamento, quantidade de ativos por classe, média do índice por tipo ou rodovia, ranking de risco e tendência.

### 3.4 Aprofundamentos escolhidos: Opções A, B e C

#### Opção A - Estruturação dos dados (registros simulados)

Todos os registros abaixo são **simulados** e não representam equipamentos reais.

| id | tipo | rodovia | km | instalado há (anos) | criticidade | alarmes (30 dias) | dias desde a última manutenção | disponibilidade (30 dias) |
|---|---|---|---|---|---|---|---|---|
| CFTV-001 | CFTV | Rodovia A | 112 | 2 | 2 | 2 | 30 | 99,5% |
| PMV-014 | PMV | Rodovia B | 104 | 5 | 2 | 9 | 120 | 94,0% |
| CBX-230 | Callbox | Rodovia C | 48 | 8 | 3 | 20 | 200 | 70,0% |

Exemplo de registro em Python:

```python
equipamento = {
    "id": "PMV-014",
    "tipo": "PMV",
    "rodovia": "Rodovia B",
    "km": 104,
    "anos_funcionamento": 5,
    "criticidade": 2,
    "alarmes_30d": 9,
    "dias_desde_manutencao": 120,
    "disponibilidade_30d": 94.0,
}
```

**Consulta e atualização:** o equipamento é localizado pelo `id` (dicionário) e seus campos são atualizados quando chega um novo alarme, uma nova manutenção ou uma nova medição de disponibilidade. Após cada atualização, o índice de saúde é recalculado e o resultado é guardado no histórico.

#### Opção B - Algoritmo de classificação

![Fluxograma de classificação](images/fluxograma_classificacao.png.PNG)

- **Variáveis de entrada:** alarmes (A), disponibilidade (D), dias desde a manutenção (M), idade (I).
- **Regras de decisão:** IS >= 70 → **normal**; 40 <= IS < 70 → **atenção**; IS < 40 → **crítica**.
- **Resultado esperado:** uma classe por equipamento, registrada com data para formar o histórico.

#### Opção C - Modelo do índice de saúde (0 a 100)

**Notas das variáveis (todas de 0 a 100, onde 100 é a melhor situação):**

| Variável | Nota | Justificativa |
|---|---|---|
| Alarmes nos últimos 30 dias | `A = max(0, 100 - 4 x alarmes)` | Cada alarme reduz 4 pontos; 25 ou mais alarmes zera a nota. |
| Disponibilidade nos últimos 30 dias (%) | `D = disponibilidade` | Já está em escala de 0 a 100. |
| Dias desde a última manutenção | `M = max(0, 100 - dias x 100 / 180)` | Considera 180 dias sem manutenção como situação mais desfavorável. |
| Tempo de funcionamento (anos) | `I = max(0, 100 - anos x 100 / 10)` | Considera 10 anos como vida útil de referência. |

**Fórmula do índice de saúde:**

```
IS = 0,30 x A + 0,35 x D + 0,20 x M + 0,15 x I
```

**Escolha dos pesos (decisão própria, a ser calibrada com dados reais):**
- **Disponibilidade (35%)** tem o maior peso porque mede diretamente se o equipamento está cumprindo sua função.
- **Alarmes (30%)** são o sinal mais imediato de problemas.
- **Manutenção (20%)** indica o risco de degradação por falta de cuidado.
- **Idade (15%)** pesa menos porque um equipamento antigo bem mantido pode estar em boa condição.

Os pesos somam 100%. Os limites de 4 pontos por alarme, 180 dias e 10 anos são hipóteses de trabalho e deverão ser ajustados quando houver dados reais.

**Aplicação em três equipamentos simulados:**

| Equipamento | A | D | M | I | **IS** | Classe |
|---|---|---|---|---|---|---|
| CFTV-001 | 92,0 | 99,5 | 83,3 | 80,0 | **91,1** | Normal |
| PMV-014 | 64,0 | 94,0 | 33,3 | 50,0 | **66,3** | Atenção |
| CBX-230 | 20,0 | 70,0 | 0,0 | 20,0 | **33,5** | Crítica |

Cálculo do CFTV-001: `0,30 x 92 + 0,35 x 99,5 + 0,20 x 83,3 + 0,15 x 80 = 27,6 + 34,8 + 16,7 + 12,0 = 91,1`.

---

## 4. Frente 3 - Arquitetura e inteligência de decisão

### 4.1 Camadas e funcionalidades do CMA

1. **Fontes de dados:** equipamentos (CFTV, PMV, SAT, SCA, Callbox) e planilhas de manutenção.
2. **Aquisição:** leitura de arquivos (CSV) ou interfaces, com validação e limpeza dos registros.
3. **Organização:** cadastro dos ativos e histórico de alarmes, inspeções e manutenções.
4. **Processamento:** cálculo das notas, do índice de saúde, da classificação e da tendência.
5. **Decisão:** combinação de condição, risco e criticidade para recomendar a ação.
6. **Apresentação:** painel para os gestores.

### 4.2 Como combinar condição, risco de falha e criticidade

- **Condição:** índice de saúde (0 a 100) e sua classe.
- **Risco de falha:** `(100 - IS) / 100` indica o quanto o equipamento está longe do estado ideal; a **tendência** (regressão linear) indica se está piorando.
- **Criticidade operacional (C):** 1, 2 ou 3, conforme o impacto da indisponibilidade na segurança.
- **Pontuação de risco:** `R = (100 - IS) x C`. Quanto maior, mais urgente.

### 4.3 Apresentação ao gestor

O painel reúne gráficos de tendência, comparação dos índices e mapa dos ativos (detalhado na [seção 8](#8-funcionalidades-e-visualizações-do-painel)).

### 4.4 Aprofundamentos escolhidos: Opções A, B e C

As regras de diagnóstico (Opção A) estão na [seção 7](#7-regras-de-diagnóstico-classificação-e-priorização) e o diagrama (Opção C) na [seção 6](#6-diagrama-da-arquitetura-do-cma). A Opção B está abaixo.

#### Opção B - Análise de tendências com regressão linear simples

A regressão linear simples ajusta uma reta `y = a + b x` aos pontos observados. Aqui:

- **x** = semana de observação;
- **y** = índice de saúde do equipamento;
- **b** (coeficiente angular) = variação do índice por semana. Se for negativo, o equipamento está se degradando;
- **a** = valor do índice no ponto de partida da reta.

**Exemplo com dados simulados (PMV-014, 6 semanas):**

| Semana | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Índice | 82 | 79 | 75 | 73 | 68 | 66 |

Resultado do ajuste: `y = 85,33 - 3,29 x`.

![Tendência do índice do PMV](images/tendencia_pmv.png.PNG)

**Interpretação:** o índice cai cerca de 3,3 pontos por semana. Mantida a tendência, o índice estaria perto de 52 na semana 10 e atingiria o limite crítico (40) por volta da semana 14. Isso permite programar a manutenção **antes** de a falha acontecer, que é a essência da manutenção preditiva. Esta projeção é uma estimativa simples e deve ser usada com cautela, pois a degradação real pode não ser linear.

---

## 5. Dados e indicadores

**Dados de entrada por equipamento:** identificação, tipo, localização (rodovia, km, coordenadas), data de instalação, estado operacional, criticidade, quantidade e histórico de alarmes, histórico de inspeções e manutenções, e disponibilidade.

**Indicadores calculados:**

| Indicador | Descrição |
|---|---|
| Índice de saúde (IS) | De 0 a 100, a partir das quatro notas ponderadas |
| Classe | Normal, atenção ou crítica |
| Pontuação de risco (R) | `(100 - IS) x criticidade` |
| Tendência | Coeficiente angular da regressão linear do IS |
| Disponibilidade | Percentual de tempo operando no período |
| Ativos por classe | Contagem de equipamentos normais, em atenção e críticos |

---

## 6. Diagrama da arquitetura do CMA

![Arquitetura do CMA](images/arquitetura_cma.png.PNG)

**Fluxo de informações:**
1. **Recebimento:** os dados vêm das fontes (equipamentos e planilhas) e são lidos e validados.
2. **Organização:** registros ficam no cadastro e no histórico, consultáveis por `id`, tipo, rodovia ou classe.
3. **Processamento:** o sistema calcula as notas, o índice de saúde, a classe e a tendência de cada ativo.
4. **Diagnóstico e recomendação:** a condição é combinada com a criticidade para gerar o risco e a ação recomendada.
5. **Apresentação:** o painel exibe mapa, tendências, comparação de índices e ranking de prioridades.

---

## 7. Regras de diagnóstico, classificação e priorização

### 7.1 Classificação por condição

| Índice de saúde | Classe |
|---|---|
| 70 a 100 | Normal |
| 40 a 69,9 | Atenção |
| 0 a 39,9 | Crítica |

### 7.2 Criticidade operacional

| Nível | Critério | Exemplo |
|---|---|---|
| 3 (alta) | Falha afeta diretamente o socorro ou a segurança imediata | Callbox |
| 2 (média) | Falha reduz a capacidade de monitorar ou informar | CFTV, PMV |
| 1 (baixa) | Falha afeta dados auxiliares | Sensor de apoio |

### 7.3 Pontuação de risco e ação recomendada

`R = (100 - IS) x C`

| Pontuação de risco (R) | Ação recomendada |
|---|---|
| Abaixo de 50 | **Monitorar** |
| 50 a 89 | **Inspecionar** |
| 90 a 149 | **Programar manutenção** |
| 150 ou mais | **Priorizar atendimento** |

Regra adicional: se a tendência indicar que o índice atingirá o limite crítico em até 4 semanas, a ação sobe um nível.

Os limites de R são hipóteses de trabalho e serão calibrados na Sprint 02 com os dados simulados ampliados.

### 7.4 Exemplos de aplicação

| Equipamento | IS | Criticidade | R | Ação recomendada |
|---|---|---|---|---|
| CFTV-001 | 91,1 | 2 | 17,8 | Monitorar |
| PMV-014 | 66,3 | 2 | 67,5 | Inspecionar |
| CBX-230 | 33,5 | 3 | 199,5 | Priorizar atendimento |

**Leitura:** o PMV-014 está em atenção, mas a tendência de queda (cerca de 3,3 pontos por semana) indica que, mantido o ritmo, ele chegaria ao limite crítico por volta da semana 14, ou seja, cerca de 8 semanas depois da última medição, o que não aciona a regra adicional de 4 semanas. Já o CBX-230 combina índice crítico e criticidade alta, por isso é o primeiro da fila.

---

## 8. Funcionalidades e visualizações do painel

- **Mapa dos ativos:** pontos coloridos pela classe (verde, amarelo e vermelho), com a localização na rodovia.
- **Gráfico de tendência:** evolução do índice de saúde de um equipamento ao longo do tempo, com linhas dos limites de atenção e crítico.
- **Comparação de índices:** gráfico de barras com o índice de cada equipamento, filtrável por tipo e rodovia.
- **Ranking de prioridades:** tabela ordenada por pontuação de risco, com a ação recomendada.
- **Resumo geral:** quantidade de ativos normais, em atenção e críticos.
- **Detalhe do ativo:** cadastro, últimos alarmes, histórico de manutenção e justificativa da recomendação, para que cada decisão seja rastreável.

---

## 9. Papel da análise computacional e da Inteligência Artificial

**Análise computacional:** é o núcleo da solução. Funções, condicionais, repetições e estruturas de dados organizam os registros, calculam o índice de saúde, classificam os ativos e geram o ranking de prioridades. As regras são explícitas e explicáveis, o que ajuda a rastrear cada decisão.

**Inteligência Artificial / aprendizado de máquina:** nesta fase, entra a **regressão linear simples** para estimar a tendência de degradação do índice. Em etapas futuras, com dados reais, seria possível usar modelos mais avançados para detecção de anomalias e previsão de falhas. Nesta Sprint, a IA não substitui a decisão do gestor, apenas indica tendências e prioridades.

**Uso de IA no desenvolvimento deste documento:** utilizei o Claude (Anthropic) como apoio para pesquisar fontes, organizar a estrutura do README e gerar os diagramas e cálculos de exemplo. Revisei o conteúdo, e as decisões de arquitetura, pesos e limites são minhas e podem ser explicadas por mim.

---

## 10. Plano para a Sprint 02

**Funcionalidades a desenvolver**
1. Base de dados simulada com pelo menos 20 equipamentos de tipos variados e histórico de várias semanas.
2. Funções de cálculo do índice de saúde, classificação, risco e recomendação.
3. Consulta, busca e ordenação dos registros.
4. Regressão linear para tendência do índice.
5. Painel com mapa, gráfico de tendência, comparação de índices e ranking.

**Sequência de implementação**
1. Estruturar e gerar os dados simulados.
2. Implementar as funções de cálculo e testá-las com os exemplos deste documento.
3. Implementar busca, ordenação e ranking.
4. Implementar a tendência (regressão).
5. Montar o painel.
6. Calibrar pesos e limites e documentar os resultados.

**Tecnologias previstas**

| Tecnologia | Uso |
|---|---|
| Python | Linguagem principal |
| pandas | Manipulação dos dados |
| NumPy / scikit-learn | Regressão linear |
| matplotlib ou Plotly | Gráficos |
| Streamlit | Painel interativo |
| CSV | Armazenamento dos dados simulados |
| GitHub | Versionamento e entrega |

---

## 11. Fontes consultadas

As fontes foram consultadas durante a pesquisa. Os números entre colchetes correspondem às citações no texto.

1. Motiva Sorocabana. *Motiva Sorocabana implanta novos painéis de mensagens variáveis em rodovias do interior paulista*. 29/04/2026. https://rodovias.motiva.com.br/sorocabana/noticias/2026/abril/motiva-sorocabana-implanta-novos-paineis-de-mensagens-variaveis-/
2. ARTESP. *Especificação técnica - Sistema de Comunicação com o Usuário*. https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/de03f08f-a3f4-4363-bcef-7612c43a7b8b/download/et-surod-gefor-c-ope-rsc-sf.pdf
3. ARTESP. *Procedimentos de Fiscalização da Operacionalidade de Equipamentos*. https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/0f3170bf-d238-4180-9166-c71410993b75/download/et-surod-gefor-fis-eqp.pdf
4. IBM. *O que é manutenção corretiva?* https://www.ibm.com/br-pt/think/topics/corrective-maintenance
5. Tractian. *Por que a manutenção preventiva pode custar mais do que você imagina*. https://tractian.com/blog/manutencao-preventiva-custo-beneficio
6. SAP. *O que é manutenção preditiva?* https://www.sap.com/brazil/resources/what-is-predictive-maintenance
7. ARTESP. *Especificação técnica - Operacionalidade de Equipamentos (definições de CFTV e Callbox)*. https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/9037ae9c-f765-47cf-908c-be8625d9c162/download/et-surod-gefor-c-foe.pdf
8. CCR / Motiva. *Serviços - Callbox*. https://rodovias.grupoccr.com.br/en/riosp/services
9. Assembleia Legislativa de São Paulo. *Requerimento de Informação nº 402, de 2017*. https://www.al.sp.gov.br/spl/2017/10/Propositura/1000049528_1000109520_Propositura.doc

> Os conceitos sobre SAT e SCA e a lista de falhas comuns foram escritos com base em conhecimento geral e não têm fonte específica nesta versão.
