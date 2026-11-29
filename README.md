# 📊 Desafios Técnicos — Análise de Dados

Repositório dedicado ao desenvolvimento e entrega dos desafios técnicos do bootcamp de **Análise de Dados**. Todos os projetos estão ancorados no domínio de negócio **Atendimento ao Cliente**, evoluindo desde a geração e integração automatizada de bases via API até a análise estatística descritiva e a construção de relatórios dinâmicos e dashboards executivos para tomada de decisão.

---

## 📁 Estrutura do Repositório

```text
Desafios_tecnicos/
├── Desafio1_API_Python.ipynb                        # Integração com Google Sheets API e geração de dados mockados
├── Desafio2_Estatistica_Python.ipynb                # Análise estatística descritiva e diagnóstico operacional
├── Desafio3_Excel_funcoes_relatorio_Dashboard.xlsx  # Relatório dinâmico, fórmulas avançadas e Dashboard no Excel
├── Desafio_01_Atendimento_Cliente - clientes.csv    # Amostra da tabela dimensão gerada via Python/Faker
└── README.md                                        # Documentação geral do repositório
```

---

## 🎯 Domínio de Negócio: Atendimento ao Cliente

A escolha do tema **Atendimento ao Cliente** permite explorar gargalos operacionais comuns a operações de suporte, como SLA, tempo médio de atendimento (TMA), taxa de resolução no primeiro contato (FCR) e comportamento por canal. O modelo de dados segue a arquitetura dimensional (*Star Schema* simplificado):
* **Tabela Dimensão (`clientes`):** Cadastro único de clientes (`cliente_id`, `segmento`, `canal_preferido`, `data_cadastro`).
* **Tabela Fato (`chamados`):** Registro transacional dos atendimentos, contendo métricas de tempo, satisfação e resolução.

---

## 🚀 Desafios Desenvolvidos

### 1. Integração com Google Sheets API e Geração de Dados
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cristina-vatanabe/Desafios_tecnicos/blob/main/Desafio1_API_Python.ipynb)

* **Arquivo:** [`Desafio1_API_Python.ipynb`](./Desafio1_API_Python.ipynb)
* **Saída gerada:** [`Desafio_01_Atendimento_Cliente - clientes.csv`](./Desafio_01_Atendimento_Cliente%20-%20clientes.csv)

**Objetivos de Aprendizagem e Entregas:**
* **Conceito e Aplicação de APIs:** Utilização de APIs como contrato de comunicação entre scripts externos (Google Colab) e serviços em nuvem (Google Workspace) para automatizar pipelines de escrita e leitura de dados.
* **Autenticação Segura:** Configuração de credenciais via *Service Account* do Google Cloud Platform armazenadas nos *Secrets* do Google Colab, garantindo que chaves privadas (`JSON`) não fiquem expostas no código-fonte.
* **Manipulação de Planilhas via Código:** Conexão com a **Google Sheets API** utilizando a biblioteca `gspread` para criar cabeçalhos, inserir registros em lote (`append_rows`) e validar a integridade da escrita em tempo real.
* **Geração Ética e Reprodutível de Dados Mockados:** Uso da biblioteca `Faker` (com sementes fixas `seed(42)`) para simular dados sintéticos aderentes ao esquema definido, respeitando boas práticas de governança e privacidade (sem exposição de dados pessoais reais e sem fabricação de estatísticas apresentadas como reais).

---

### 2. Relatório de Estatística Descritiva e Insights de Negócio
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cristina-vatanabe/Desafios_tecnicos/blob/main/Desafio2_Estatistica_Python.ipynb)

* **Arquivo:** [`Desafio2_Estatistica_Python.ipynb`](./Desafio2_Estatistica_Python.ipynb)

**Objetivos de Aprendizagem e Entregas:**
* **Auditoria e Integridade de Dados:** Validação de tipos de dados, verificação de valores ausentes, checagem de duplicatas e validação de integridade referencial entre chave estrangeira e primária (`cliente_id`) antes da modelagem.
* **Análise Univariada (Tendência Central, Dispersão e Distribuição):**
  * Avaliação da variável `tempo_atendimento_min` (42.000 registros), identificando assimetria positiva (`skewness = 1.39`), com **média de 15,60 min**, **mediana de 13,00 min** e **desvio padrão de 11,28 min**.
  * Tratamento fundamentado de *outliers* via regra do IQR (`1.247` chamados acima de `42,00 min`), optando pela manutenção dos registros extremos por representarem casos operacionais reais e críticos.
* **Cruzamento Dimensional e Diagnóstico de Causa Raiz:**
  * Junção (*Left Join*) entre fato e dimensão para isolar variáveis de impacto.
  * Descoberta do principal fator de variação: chamados **não resolvidos no primeiro contato** apresentam média de **23,46 min**, quase o triplo da média dos atendimentos resolvidos de imediato (**8,67 min**).
* **Visualização de Dados e Recomendação Executiva:** Construção de histograma (com curva KDE), boxplot geral e boxplot comparativo por grupo para sustentar a recomendação de triagem inteligente e roteamento especializado.

---

### 3. Relatório Dinâmico, Fórmulas Avançadas e Dashboard no Excel
* **Arquivo:** [`Desafio3_Excel_funcoes_relatorio_Dashboard.xlsx`](./Desafio3_Excel_funcoes_relatorio_Dashboard.xlsx)

**Objetivos de Aprendizagem e Entregas:**
* **Modelagem e Auditoria de Dados:** Estruturação da pasta de trabalho em 7 guias (`Leitura`, `Relatorio`, `Dinamica`, `Conferencia`, `Fato`, `Dimensao` e `Dashboard`), com checagem prévia de volumetria (42.000 chamados e 10.400 clientes), ausência de nulos/duplicatas e integridade de chaves (`cliente_id`).
* **Cruzamento Dimensional e Tratamento de Dados:**
  * Uso de `PROCX` combinado com `SEERRO` para integrar o cadastro da tabela dimensão (`segmento`) à tabela fato (`tbl_fato`), com 100% de correspondência (zero registros "Sem cadastro").
  * Padronização e saneamento de textos, vazios e datas com `ARRUMAR`, `ÉCEL.VAZIA`, `MÊS`, `ANO` e `DIAS`.
* **Análise por Critérios e Diagnóstico de FCR (*First Call Resolution*):**
  * Aplicação de `SOMASE`, `SOMASES`, `CONT.SE`, `CONT.SES`, `MÉDIA`, `MÉDIASE`, `MÉDIASES` e `SE` para investigar o volume e o impacto dos atendimentos não resolvidos no primeiro contato.
  * **Principais Achados:** Dos 42.000 chamados totais, **22.309 (53,1%)** foram resolvidos no primeiro contato e **19.691 (46,9%)** não foram resolvidos de imediato. O gargalo concentra-se nos motivos de **Reclamação** (6.208 não resolvidos, tempo médio de **26,5 min**) e **Solicitação Técnica** (5.149 não resolvidos, tempo médio de **28,3 min**), que juntos somam mais de 57% das falhas de FCR.
* **Auditoria, Visualização e Dashboard Interativo (Diferencial):**
  * Cruzamento e validação cruzada entre fórmulas condicionais e Tabela Dinâmica, apoiados por Validação de Dados e Formatação Condicional.
  * Construção de gráficos analíticos e um **Dashboard executivo** interativo com segmentadores de dados (Canal, Segmento e Ano) para subsidiar a criação de fluxos de triagem inteligente e capacitação técnica nas filas críticas.

---

## 🛠️ Tecnologias Utilizadas

* **Linguagem & Análise:** Python 3 (`pandas`, `numpy`)
* **Integração & Dados Sintéticos:** Google Sheets API (`gspread`), `faker`
* **Visualização de Dados:** `matplotlib`, `seaborn`
* **Planilhas & Business Intelligence:** Microsoft Excel / Excel para a Web (Tabelas Dinâmicas, Fórmulas Condicionais, Validação de Dados, Formatação Condicional e Dashboards)
* **Ambiente:** Google Colab e GitHub

---

## 👩‍💻 Autora

**Cristina Satie Vatanabe**  
*Engenheira de Produção | Pós-graduanda em Análise Estratégica de Dados*  
[![GitHub](https://img.shields.io/badge/GitHub-cristina--vatanabe-181717?style=flat&logo=github)](https://github.com/cristina-vatanabe)