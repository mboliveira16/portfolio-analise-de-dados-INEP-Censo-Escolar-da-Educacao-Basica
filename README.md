# Análise de Dados do Censo Escolar 2025
### Da coleta e tratamento dos dados à geração de insights educacionais

## Dashboard – Distribuição

![Dashboard Distribuição](P5(1).png)

##  Pública x Privada

![ Pública x Privada](P5(2).png)

## Infraestrutura

![Infraestrutura](P5(3).png)

## Alunos x Docentes

![Alunos x Docentes](P5(4).png)

## Etapas de ensino

![Etapas de ensino](P5(5).png)

## Rural x Urbano

![Rural x Urbano](P5(6).png)

## Cobertura

![Cobertura](P5(7).png)


## 1. Visão geral do projeto

Este projeto apresenta uma análise exploratória dos dados do Censo Escolar 2025, com o objetivo de investigar a distribuição das matrículas, a estrutura da rede de ensino, as condições de infraestrutura das escolas e as desigualdades educacionais entre regiões, estados e municípios brasileiros.

A solução utiliza um pipeline de dados que integra Python, Google Colab, Google BigQuery, SQL e Power BI.

O projeto busca demonstrar como ferramentas de análise de dados podem apoiar o planejamento educacional, a identificação de desigualdades e a definição de prioridades para investimentos públicos.

## 2. Objetivos da análise

- Identificar a distribuição das matrículas e escolas por região e estado.
- Comparar a participação das redes pública e privada.
- Avaliar as condições de infraestrutura das escolas.
- Investigar a relação entre matrículas, vínculos docentes e turmas.
- Analisar a distribuição das matrículas por etapa de ensino.
- Comparar as condições educacionais das áreas urbanas e rurais.
- Estimar a cobertura educacional da população de 4 a 17 anos.

## 3. Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Tratamento e preparação dos dados |
| Pandas e NumPy | Limpeza e transformação |
| Google Colab | Ambiente de desenvolvimento |
| Google BigQuery | Armazenamento e modelagem SQL |
| SQL | Consultas e construção do modelo analítico |
| API do IBGE | Dados populacionais |
| Power BI | Modelagem, indicadores e dashboards |
| DAX | Construção das medidas analíticas |

## 4. Fontes de dados

Foram utilizados quatro conjuntos de dados do Censo Escolar 2025:

- Escola
- Matrícula
- Docente
- Turma

Para a análise de cobertura educacional, foram utilizados dados populacionais do IBGE, referentes ao Censo Demográfico 2022.

## 5. Arquitetura do projeto

O fluxo de processamento foi organizado em quatro etapas:

1. **Extração e tratamento:** importação dos arquivos CSV e limpeza utilizando Python.
2. **Armazenamento e modelagem:** envio dos dados tratados para o BigQuery e construção de um modelo dimensional.
3. **Preparação analítica:** exportação das cinco tabelas modeladas em formato CSV.
4. **Visualização:** importação dos dados no Power BI e construção de sete páginas analíticas.

### Modelo dimensional

Foi adotado o modelo estrela, composto por:

- dim_municipio
- dim_escola
- dim_etapa
- fato_escola
- fato_matricula_etapa

Essa estrutura permite realizar análises por município, escola, rede de ensino, localização e etapa educacional.

## 6. Tratamento e qualidade dos dados

O processo de preparação contemplou:

- Identificação automática de codificação e separadores.
- Padronização dos nomes das colunas.
- Tratamento de textos vazios.
- Conversão de códigos sentinela em valores nulos.
- Tratamento de quantidades negativas.
- Conversão de variáveis numéricas para tipos apropriados.
- Identificação e remoção de registros duplicados.
- Verificação de chaves e relacionamentos.
- Identificação de registros órfãos.

Os valores ausentes foram preservados como nulos quando representavam ausência de informação, evitando distorções estatísticas.

## 7. Principais análises e insights

### 7.1 Distribuição das matrículas

![Dashboard Distribuição](P5(1).png)

**Pergunta:** Onde estão concentradas as matrículas da educação básica?

Indicadores:
- Total de matrículas.
- Quantidade de escolas.
- Vínculos docentes.
- Quantidade de turmas.
- Participação das matrículas por estado e região.

**Insight a destacar:** Identificar as cinco unidades federativas com maior participação nas matrículas e verificar a concentração territorial da demanda educacional.

**Recomendação:** Utilizar a distribuição da demanda como referência para o planejamento de recursos, infraestrutura e expansão da oferta educacional.

### 7.2 Rede pública x rede privada

![ Pública x Privada](P5(2).png)

**Pergunta:** Qual é a participação de cada rede de ensino?

Indicadores:
- Matrículas por dependência administrativa.
- Participação percentual das redes.
- Matrículas médias por escola.
- Distribuição por unidade federativa.

**Insight a destacar:** Identificar os estados com maior e menor participação da rede privada e avaliar as diferenças entre as redes.

**Recomendação:** Considerar as diferenças regionais na formulação de políticas de financiamento e expansão da rede pública.

### 7.3 Infraestrutura escolar

![Infraestrutura](P5(3).png)

**Pergunta:** Quais são as principais carências de infraestrutura?

Indicadores:
- Acesso à internet.
- Água potável.
- Biblioteca ou sala de leitura.
- Quadra de esportes.
- Banheiro acessível.


**Insight a destacar:** Identificar os indicadores com menor cobertura e as maiores diferenças entre escolas públicas e privadas e entre áreas urbanas e rurais.

**Recomendação:** Priorizar investimentos nas condições básicas de funcionamento e nos recursos que apresentam maiores desigualdades.

### 7.4 Relação entre alunos, docentes e turmas

![Alunos x Docentes](P5(4).png)

**Pergunta:** Onde existem possíveis situações de sobrecarga educacional?

Indicadores:
- Alunos por vínculo docente.
- Alunos por turma.
- Matrículas por estado.
- Comparação entre redes de ensino.

**Insight a destacar:** Identificar estados e grupos de escolas com indicadores elevados de alunos por vínculo docente ou por turma.

**Recomendação:** Investigar a distribuição dos profissionais e das turmas para identificar possíveis desequilíbrios na alocação de recursos.

### 7.5 Distribuição por etapa de ensino

![Etapas de ensino](P5(5).png)

**Pergunta:** Quais etapas concentram o maior volume de matrículas?

Análises:
- Educação infantil.
- Ensino fundamental.
- Ensino médio.
- Educação profissional.

**Insight a destacar:** Comparar a participação das diferentes etapas e identificar possíveis diferenças na distribuição da oferta educacional.

**Recomendação:** Investigar a transição entre etapas utilizando também dados longitudinais e indicadores de fluxo escolar.

### 7.6 Desigualdade entre áreas rurais e urbanas

![Rural x Urbano](P5(6).png)

**Pergunta:** Existem diferenças significativas nas condições educacionais entre o campo e a cidade?

Indicadores:
- Matrículas.
- Escolas.
- Matrículas por escola.
- Acesso à internet.
- Água potável.
- Infraestrutura esportiva e tecnológica.

**Insight a destacar:** Identificar as maiores diferenças de infraestrutura e oferta educacional entre escolas rurais e urbanas.

**Recomendação:** Desenvolver estratégias específicas para reduzir as desigualdades de infraestrutura e acesso à educação nas áreas rurais.

### 7.7 Estimativa de cobertura educacional

![Cobertura](P5(7).png)

**Pergunta:** Quais municípios apresentam possíveis lacunas na oferta educacional?

Indicadores:
- População de 4 a 17 anos.
- Matrículas de alunos de 4 a 17 anos.
- Cobertura educacional estimada.

**Insight a destacar:** Identificar os 20 municípios com menores índices de cobertura estimada e investigar possíveis desigualdades territoriais.

**Recomendação:** Utilizar os resultados como ferramenta de triagem para estudos locais sobre acesso e oferta educacional.

A cobertura é uma estimativa, pois considera a população do Censo 2022 e as matrículas de 2025. Além disso, os alunos podem estudar em municípios diferentes daqueles onde residem.

## 8. Principais indicadores DAX

Foram desenvolvidas medidas para acompanhar:

- Matrículas totais.
- Quantidade de escolas.
- Vínculos docentes.
- Quantidade de turmas.
- Participação percentual das matrículas.
- Matrículas por escola.
- Alunos por vínculo docente.
- Alunos por turma.
- Matrículas por etapa.
- Indicadores de infraestrutura.
- População de 4 a 17 anos.
- Cobertura educacional estimada.

## 9. Dashboard Power BI

O dashboard foi organizado em sete páginas:

1. Distribuição das matrículas.
2. Rede pública x privada.
3. Infraestrutura escolar.
4. Alunos x docentes.
5. Etapas de ensino.
6. Rural x urbano.
7. Cobertura educacional.

A organização permite explorar os indicadores por região, estado, rede de ensino e localização, facilitando a identificação de padrões e desigualdades.

## 10. Principais conclusões

A análise do Censo Escolar 2025 permite investigar diferentes dimensões da educação básica brasileira.

Os resultados devem ser utilizados para responder a três questões estratégicas:

1. **Distribuição:** onde estão concentradas as matrículas e a infraestrutura educacional?
2. **Desigualdade:** quais grupos e territórios apresentam maiores diferenças nas condições de ensino?
3. **Planejamento:** quais localidades e indicadores merecem maior atenção na formulação de políticas educacionais?

## 11. Limitações metodológicas

- A tabela Escola possui uma linha por escola, e não por aluno ou professor.
- Vínculos docentes não representam necessariamente pessoas distintas.
- A etapa profissional pode apresentar sobreposição com outras etapas.
- Valores nulos não devem ser interpretados automaticamente como ausência de infraestrutura.
- As matrículas são contabilizadas no município da escola.
- A cobertura educacional é uma estimativa, não uma medida direta de acesso individual.
- A população utilizada é de 2022, enquanto as matrículas são de 2025.
- Diferenças entre matrículas por etapa não representam diretamente evasão escolar.

## 12. Competências demonstradas

Este projeto demonstra conhecimentos práticos em:

- Análise exploratória de dados (EDA).
- Python e Pandas.
- Engenharia e tratamento de dados.
- Modelagem dimensional.
- SQL e Google BigQuery.
- Integração de diferentes fontes de dados.
- Construção de indicadores e medidas DAX.
- Modelagem de dados no Power BI.
- Desenvolvimento de dashboards analíticos.
- Interpretação de indicadores e geração de insights.

## 13. Considerações finais

O projeto demonstra a aplicação de um fluxo completo de análise de dados, desde a obtenção e preparação dos dados até a construção de indicadores e visualizações interativas.

Mais do que apresentar números, a proposta é utilizar dados públicos para identificar padrões, investigar desigualdades e produzir informações que possam contribuir para decisões relacionadas ao planejamento educacional.

**Projeto desenvolvido para fins de estudo, análise de dados e composição de portfólio profissional.**
