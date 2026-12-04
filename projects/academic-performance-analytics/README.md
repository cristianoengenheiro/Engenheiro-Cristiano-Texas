
# PROJECTO 01 — ACADEMIC PERFORMANCE ANALYTICS SYSTEM
### Sistema de Gestão e Análise do Desempenho Académico

**Autor:** Eng. Cristiano Texas  
**Área:** Engenharia de Dados e Análise de Dados  
**Tecnologia principal:** Microsoft Excel  
**Categoria:** Solução de Gestão e Inteligência de Dados  
**Estado:** Concluído — Estudo de Caso  
**Ano:** 2026

---

# 1. VISÃO GERAL DO PROJECTO

O Academic Performance Analytics System é uma solução desenvolvida em Microsoft Excel, destinada à organização, gestão, automatização e análise de dados académicos.

O projecto foi concebido para responder a desafios comuns na gestão de avaliações escolares, permitindo registar notas, calcular médias automaticamente, acompanhar o desempenho dos alunos, gerar boletins individuais e consolidar os resultados académicos através de um dashboard de gestão.

A solução integra diferentes funcionalidades num único ficheiro, transformando uma folha de cálculo convencional num sistema estruturado de gestão e análise de informação académica.

O projecto demonstra a aplicação prática de conceitos de organização de dados, automatização de processos, validação de informação, análise de indicadores e visualização de dados.

---

# 2. CONTEXTO E PROBLEMA IDENTIFICADO

A gestão de informações académicas envolve diferentes actividades, desde o registo das avaliações até à preparação de pautas, boletins e relatórios de desempenho.

Quando estes processos são realizados manualmente ou através de folhas de cálculo sem automatização, podem surgir dificuldades operacionais que comprometem a eficiência e a qualidade da informação.

Durante a concepção da solução, foram considerados os seguintes problemas:

### 2.1 Problemas operacionais

**1. Cálculo manual das médias**

A necessidade de calcular individualmente as médias dos alunos aumenta o tempo de trabalho e a possibilidade de erros.

**2. Desorganização dos registos académicos**

A ausência de uma estrutura organizada dificulta a consulta, actualização e consolidação dos resultados.

**3. Preparação manual de pautas e boletins**

A elaboração repetitiva de documentos académicos aumenta a carga administrativa dos professores.

**4. Introdução de valores inválidos**

A falta de mecanismos de validação permite a introdução de notas fora dos limites definidos para a avaliação.

**5. Dificuldade em acompanhar o desempenho dos alunos**

A ausência de indicadores consolidados dificulta a identificação de alunos com dificuldades e a avaliação global da turma.

**6. Classificação manual dos resultados**

A identificação dos alunos aprovados e reprovados pode tornar-se repetitiva e susceptível a inconsistências.

**7. Falta de visualização dos indicadores académicos**

Os dados apresentados exclusivamente em tabelas não permitem uma interpretação tão rápida dos resultados e da evolução do desempenho.

---

# 3. SOLUÇÃO DESENVOLVIDA

Para responder aos problemas identificados, foi desenvolvido um sistema integrado em Microsoft Excel, com funcionalidades de gestão académica, automatização de cálculos, controlo da qualidade dos dados, geração de relatórios e análise visual.

A solução permite:

- Organizar os registos dos alunos.
- Registar as avaliações P1, P2 e MAC.
- Calcular automaticamente as médias trimestrais.
- Consolidar os resultados dos três trimestres.
- Calcular a média anual.
- Classificar automaticamente a situação académica.
- Gerar boletins individuais através da selecção do aluno.
- Validar os valores introduzidos.
- Apresentar indicadores de desempenho num dashboard.
- Visualizar os resultados através de gráficos.

A solução foi estruturada para centralizar as principais operações académicas num único ambiente de trabalho.

---

# 4. ARQUITECTURA E ORGANIZAÇÃO DO SISTEMA

O ficheiro foi organizado em seis folhas de trabalho, cada uma com uma responsabilidade específica.

### 4.1 MINI_PAUTA_1TRI

Responsável pelo registo e acompanhamento das avaliações do primeiro trimestre.

Principais funcionalidades:
- Registo dos alunos.
- Introdução das notas P1, P2 e MAC.
- Cálculo automático das médias.
- Apresentação dos resultados através de formatação condicional.

### 4.2 MINI_PAUTA_2TRI

Responsável pela gestão das avaliações do segundo trimestre, mantendo a mesma estrutura funcional da primeira folha.

### 4.3 MINI_PAUTA_3TRI

Responsável pela gestão das avaliações do terceiro trimestre, permitindo acompanhar o desempenho dos alunos durante a última etapa do ano lectivo.

### 4.4 PAUTA_FINAL

Folha destinada à consolidação dos resultados académicos dos três trimestres.

Principais funcionalidades:
- Reunião das avaliações dos três trimestres.
- Apresentação das médias trimestrais.
- Cálculo automático da média anual.
- Classificação automática dos alunos em APROVADO ou REPROVADO.

### 4.5 BOLETIM

Folha destinada à consulta individual dos resultados académicos.

Principais funcionalidades:
- Selecção do aluno através de uma lista suspensa.
- Selecção do trimestre.
- Recuperação automática das notas.
- Apresentação das médias e situação académica.
- Preparação do documento para impressão.

### 4.6 DASHBOARD

Folha destinada à análise global do desempenho da turma.

Apresenta indicadores de desempenho, estatísticas e gráficos que permitem interpretar os resultados académicos de forma visual.

---

# 5. FUNCIONALIDADES IMPLEMENTADAS

## 5.1 Gestão e organização de dados

- Estruturação dos registos académicos.
- Utilização de tabelas estruturadas do Excel.
- Organização dos dados por trimestre.
- Separação entre registo, consolidação, relatórios e análise.

## 5.2 Automatização de cálculos

- Cálculo automático das médias trimestrais.
- Cálculo automático da média anual.
- Classificação automática da situação académica.
- Actualização dos resultados com base nas notas introduzidas.

## 5.3 Validação e controlo da qualidade dos dados

Foram implementados mecanismos de validação para garantir a integridade dos valores introduzidos.

Funcionalidades:
- Restrição das notas ao intervalo de 0 a 20.
- Bloqueio da introdução de valores negativos.
- Impedimento da introdução de notas superiores a 20.
- Listas suspensas para selecção de alunos.
- Listas suspensas para selecção dos trimestres.

Estes mecanismos reduzem a possibilidade de erros no registo e contribuem para a qualidade da informação.

## 5.4 Formatação condicional

Foi implementada formatação condicional para facilitar a interpretação visual dos resultados.

Regras aplicadas:
- Notas inferiores a 10: vermelho.
- Notas iguais ou superiores a 10: azul.
- Situação REPROVADO: vermelho.
- Situação APROVADO: azul.

A utilização destas regras permite identificar rapidamente os resultados que exigem maior atenção.

## 5.5 Automatização de relatórios

O sistema permite gerar uma visualização individual dos resultados académicos através da selecção do aluno e do trimestre.

A informação é recuperada automaticamente das respectivas folhas de registo, reduzindo a necessidade de consulta e preenchimento manual.

## 5.6 Consolidação de resultados

A pauta final reúne os resultados dos três trimestres, permitindo obter uma visão consolidada do desempenho anual dos alunos.

---

# 6. IMPLEMENTAÇÃO TÉCNICA — FUNÇÕES E FÓRMULAS EXCEL

Durante o desenvolvimento foram utilizadas funções do Microsoft Excel para automatizar cálculos, recuperar informação e produzir indicadores.

| Função | Aplicação no sistema |
|---|---|
| MÉDIA | Cálculo de médias e indicadores de desempenho |
| SE | Classificação automática da situação académica |
| CONTAR.VAL | Contagem de registos preenchidos |
| CONTAR.SE | Contagem de alunos aprovados e reprovados |
| ÍNDICE | Recuperação de informações de outras folhas |
| CORRESP | Localização do aluno seleccionado |

### Exemplos de aplicação

**Cálculo da média trimestral:**

=(P1+P2+MAC)/3

**Cálculo da média anual:**

=(Média_1º_Trimestre+Média_2º_Trimestre+Média_3º_Trimestre)/3

**Classificação académica:**

=SE(Média>=10;"APROVADO";"REPROVADO")

**Contagem de alunos aprovados:**

=CONTAR.SE(Intervalo;"APROVADO")

**Contagem de registos preenchidos:**

=CONTAR.VAL(Intervalo)

As funções ÍNDICE e CORRESP foram utilizadas em conjunto para localizar e recuperar os dados do aluno seleccionado no boletim.

---

# 7. DASHBOARD E VISUALIZAÇÃO DE DADOS

Foi desenvolvido um dashboard para apresentar uma visão geral do desempenho académico da turma.

O objectivo é transformar os registos individuais em indicadores que permitam acompanhar os resultados e apoiar a interpretação da informação.

## 7.1 Indicadores-chave de desempenho (KPIs)

O dashboard apresenta quatro indicadores principais:

**Total de alunos:** quantidade de alunos registados na turma.

**Média da turma:** indicador do desempenho académico global.

**Alunos aprovados:** quantidade de alunos com média igual ou superior a 10 valores.

**Alunos reprovados:** quantidade de alunos com média inferior a 10 valores.

## 7.2 Gráficos implementados

**Gráfico de colunas**

Permite comparar as médias dos três trimestres.

**Gráfico circular**

Apresenta a distribuição dos alunos aprovados e reprovados.

**Gráfico de linhas**

Permite observar a evolução das médias da turma ao longo dos três trimestres.

## 7.3 Benefícios do dashboard

- Interpretação visual dos resultados.
- Comparação do desempenho trimestral.
- Identificação da distribuição dos resultados.
- Acompanhamento dos indicadores académicos.
- Apoio à tomada de decisões com base em dados.

---

# 8. RELATÓRIOS E PREPARAÇÃO PARA IMPRESSÃO

O sistema inclui mecanismos de apresentação e preparação dos documentos académicos.

Foram implementados:
- Pauta final consolidada.
- Boletim individual dinâmico.
- Definição da área de impressão.
- Configuração de página em formato A4.
- Ajuste da impressão para uma página.

Estas funcionalidades permitem apresentar a informação de forma organizada e adequada à consulta e impressão.

---

# 9. TECNOLOGIAS E RECURSOS UTILIZADOS

**Tecnologia principal:**
- Microsoft Excel.

**Recursos técnicos:**
- Fórmulas e funções Excel.
- Tabelas estruturadas.
- Validação de dados.
- Formatação condicional.
- Listas suspensas.
- Gráficos.
- Indicadores KPI.
- Dashboard.
- Configuração de impressão.

---

# 10. ÂMBITO E LIMITAÇÕES DO PROJECTO

O projecto foi desenvolvido como uma demonstração prática de uma solução de gestão e análise de informação académica.

O cenário utilizado contempla:

- 25 alunos fictícios.
- Uma turma.
- Uma disciplina.
- Três trimestres.
- Dados académicos simulados.

### Limitações actuais

A versão desenvolvida está orientada para uma turma e uma disciplina, não constituindo ainda um sistema completo de gestão escolar.

Não inclui actualmente uma base de dados centralizada, gestão de múltiplas disciplinas ou uma plataforma multiutilizador.

### Possíveis evoluções futuras

- Integração de várias disciplinas.
- Gestão de múltiplas turmas.
- Base de dados centralizada.
- Automatização da emissão de documentos PDF.
- Desenvolvimento de uma aplicação web.
- Integração com ferramentas de Business Intelligence.
- Migração para uma arquitectura de dados mais escalável.

---

# 11. RESULTADOS E VALOR DA SOLUÇÃO

O desenvolvimento permitiu construir uma solução funcional que integra organização de dados, automatização, validação, relatórios e visualização de indicadores.

A solução demonstra como processos administrativos podem ser estruturados e melhorados através da aplicação de ferramentas de análise de dados.

### Principais benefícios alcançados

- Redução de tarefas manuais repetitivas.
- Automatização dos cálculos académicos.
- Maior controlo sobre a introdução de dados.
- Organização centralizada da informação da turma.
- Consulta dinâmica dos resultados individuais.
- Consolidação dos resultados anuais.
- Visualização dos indicadores de desempenho.
- Melhor apresentação da informação para análise.

---

# 12. COMPETÊNCIAS TÉCNICAS DEMONSTRADAS

Este projecto permitiu aplicar e demonstrar competências nas seguintes áreas:

- Organização e estruturação de dados.
- Análise de dados.
- Automatização de processos.
- Desenvolvimento de fórmulas.
- Validação e controlo da qualidade dos dados.
- Pesquisa e recuperação de informação.
- Desenvolvimento de indicadores KPI.
- Construção de dashboards.
- Visualização de dados.
- Elaboração de relatórios.
- Resolução de problemas operacionais.
- Desenvolvimento de soluções orientadas às necessidades de negócio.

---

# 13. CONCLUSÃO

O Academic Performance Analytics System representa a aplicação prática de conceitos de análise de dados e automatização na resolução de um problema operacional.

Mais do que organizar notas, a solução demonstra a capacidade de transformar dados dispersos em informação estruturada, automatizar processos e disponibilizar indicadores úteis para acompanhamento do desempenho académico.

O projecto constitui uma base prática para a evolução para soluções mais avançadas de Engenharia de Dados, Business Intelligence, Cloud Computing e Inteligência Artificial.

---

# 14. AUTOR

**ENG. CRISTIANO TEXAS**

Engenharia Informática e Comunicação  
Technology · Engineering · Innovation

**Data. Cloud. Intelligent Solutions.**

LinkedIn: https://linkedin.com/in/cristianotexas

Portefólio: https://cristianoengenheiro.github.io/Engenheiro-Cristiano-Texas/


---

## Acesso rápido ao projecto

- [Descarregar o ficheiro Excel](./Academic_Performance_Analytics_System.xlsx)
- [Ver a página do projecto no portefólio](../../academic-performance-analytics.html)
- [Consultar a pasta do projecto no GitHub](https://github.com/cristianoengenheiro/Engenheiro-Cristiano-Texas/tree/main/projects/academic-performance-analytics)

## Galeria de capturas

![Captura do sistema académico — 1](./1.png)

![Captura do sistema académico — 2](./3.png)

![Captura do sistema académico — 3](./4.png)

![Captura do sistema académico — 4](./5.png)

![Captura do sistema académico — 5](./6.png)

![Captura complementar do sistema académico](./Captura%20de%20ecr%C3%A3%202026-12-04%20140137.png)

