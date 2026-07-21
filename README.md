<div align="center">

# 📊 Dashboard de Salários na Área de Dados

Aplicação interativa desenvolvida em Python para explorar e visualizar dados salariais de profissionais da área de dados em diferentes países, níveis de experiência e modelos de trabalho.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge\&logo=python\&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge\&logo=streamlit\&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Análise_de_Dados-150458?style=for-the-badge\&logo=pandas\&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Visualização-3F4F75?style=for-the-badge\&logo=plotly\&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-success?style=for-the-badge)

</div>

---

## 📌 Sobre o projeto

Este projeto apresenta um dashboard interativo para análise de salários de profissionais da área de dados.

A aplicação foi desenvolvida durante a **Imersão Dados com Python da Alura**, utilizando Python e bibliotecas voltadas para manipulação, análise e visualização de dados.

O dashboard permite explorar diferentes características do mercado de trabalho em dados, como:

* salários anuais;
* cargos mais frequentes;
* níveis de senioridade;
* tipos de contrato;
* tamanho das empresas;
* modelos de trabalho presencial, híbrido ou remoto;
* diferenças salariais entre países.

Por meio de filtros interativos, o usuário pode modificar o conjunto de dados analisado e observar como os indicadores e gráficos se comportam em diferentes cenários.

---

## 🎯 Objetivos

Os principais objetivos deste projeto são:

* praticar análise de dados utilizando Python;
* manipular dados tabulares com Pandas;
* criar visualizações interativas com Plotly;
* desenvolver dashboards com Streamlit;
* aplicar filtros dinâmicos sobre um conjunto de dados;
* transformar dados brutos em informações compreensíveis;
* construir uma aplicação de dados acessível por meio do navegador;
* desenvolver uma visão crítica sobre indicadores salariais.

---

## 🖥️ Funcionalidades

O dashboard oferece as seguintes funcionalidades:

### Filtros interativos

O usuário pode filtrar os dados por:

* ano;
* nível de senioridade;
* tipo de contrato;
* tamanho da empresa.

Todos os indicadores, gráficos e registros apresentados são atualizados de acordo com os filtros selecionados.

### Indicadores principais

A aplicação apresenta quatro indicadores gerais:

* salário médio anual;
* maior salário registrado;
* quantidade total de registros;
* cargo mais frequente no conjunto filtrado.

Os valores salariais são apresentados em dólares americanos.

### Visualizações

O dashboard contém diferentes formas de visualização dos dados:

* gráfico dos dez cargos com maior salário médio;
* histograma da distribuição dos salários anuais;
* gráfico de proporção dos modelos de trabalho;
* mapa do salário médio de cientistas de dados por país;
* tabela detalhada com os registros filtrados.

---

## 📊 Análises disponíveis

### Top 10 cargos por salário médio

Apresenta os dez cargos com os maiores salários médios anuais dentro do conjunto de dados selecionado.

Esse gráfico permite comparar a remuneração média entre diferentes funções da área de dados.

### Distribuição salarial

O histograma mostra como os salários estão distribuídos em diferentes faixas.

Essa visualização ajuda a identificar:

* concentração de salários;
* amplitude dos valores;
* assimetria da distribuição;
* possíveis valores extremos.

### Modelos de trabalho

O gráfico de rosca apresenta a proporção dos diferentes modelos de trabalho encontrados nos dados, como:

* presencial;
* híbrido;
* remoto.

### Salário de cientistas de dados por país

O mapa apresenta o salário médio anual de profissionais com o cargo de **Data Scientist**, agrupado pelo país de residência.

### Dados detalhados

Ao final da página, o usuário pode consultar a tabela completa com os dados resultantes dos filtros aplicados.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia     | Aplicação                                       |
| -------------- | ----------------------------------------------- |
| Python         | Linguagem principal do projeto                  |
| Streamlit      | Criação da interface e do dashboard             |
| Pandas         | Carregamento, filtragem e manipulação dos dados |
| Plotly Express | Construção dos gráficos interativos             |
| Git            | Controle de versão                              |
| GitHub         | Hospedagem e documentação do código             |

---

## 🧱 Funcionamento da aplicação

O fluxo geral da aplicação pode ser representado da seguinte forma:

```mermaid
flowchart LR
    A[Dataset CSV] --> B[Pandas]
    B --> C[Filtros do usuário]
    C --> D[DataFrame filtrado]
    D --> E[Indicadores]
    D --> F[Gráficos Plotly]
    D --> G[Tabela detalhada]
    E --> H[Dashboard Streamlit]
    F --> H
    G --> H
```

### Fluxo interno

1. O dataset é carregado por meio do Pandas.
2. Os valores disponíveis em cada coluna são utilizados para criar os filtros.
3. O usuário seleciona os critérios desejados na barra lateral.
4. O DataFrame original é filtrado.
5. Os indicadores são recalculados.
6. Os gráficos são reconstruídos.
7. A tabela detalhada é atualizada.
8. Os resultados são exibidos na interface do Streamlit.

---

## 📁 Estrutura do projeto

```text
Imers-o_Dados_em_Python_Alura/
│
├── app.py
├── requeriments.txt
└── README.md
```

### Arquivos principais

| Arquivo            | Descrição                               |
| ------------------ | --------------------------------------- |
| `app.py`           | Código principal da aplicação Streamlit |
| `requeriments.txt` | Dependências utilizadas pelo projeto    |
| `README.md`        | Documentação do projeto                 |

---

## 📦 Dependências

O projeto utiliza as seguintes bibliotecas:

```text
pandas==2.2.3
streamlit==1.44.1
plotly==5.24.1
```

---

## 🚀 Como executar o projeto

### Pré-requisitos

Antes de iniciar, certifique-se de possuir:

* Python 3 instalado;
* Git instalado;
* terminal ou prompt de comando;
* acesso à internet para o carregamento do dataset.

### 1. Clone o repositório

```bash
git clone https://github.com/ONestoDev/Imers-o_Dados_em_Python_Alura.git
```

### 2. Acesse o diretório

```bash
cd Imers-o_Dados_em_Python_Alura
```

### 3. Crie um ambiente virtual

No Windows:

```bash
python -m venv .venv
```

No Linux ou macOS:

```bash
python3 -m venv .venv
```

### 4. Ative o ambiente virtual

No Windows:

```bash
.venv\Scripts\activate
```

No Linux ou macOS:

```bash
source .venv/bin/activate
```

### 5. Instale as dependências

```bash
pip install -r requeriments.txt
```

### 6. Execute a aplicação

```bash
streamlit run app.py
```

### 7. Acesse o dashboard

Após a execução, o Streamlit abrirá a aplicação automaticamente no navegador.

Caso isso não aconteça, acesse:

```text
http://localhost:8501
```

---

## 🗃️ Fonte dos dados

O dataset é carregado diretamente de um arquivo CSV hospedado em um repositório público utilizado durante a Imersão Dados com Python.

A base contém registros relacionados a profissionais da área de dados, incluindo informações como:

* ano;
* cargo;
* senioridade;
* tipo de contrato;
* salário anual em dólar;
* país de residência;
* modelo de trabalho;
* tamanho da empresa.

Como os dados são carregados remotamente durante a execução, é necessário estar conectado à internet.

---

## 📈 Interpretação dos resultados

Os valores apresentados pelo dashboard descrevem apenas os registros presentes no dataset.

Eles não devem ser interpretados automaticamente como uma representação completa do mercado mundial de trabalho em dados.

Alguns fatores que podem influenciar os resultados incluem:

* quantidade de registros por país;
* concentração de determinadas profissões;
* diferença no custo de vida;
* conversão monetária;
* período em que os dados foram coletados;
* distribuição desigual entre níveis de senioridade;
* empresas e regiões representadas na amostra;
* possíveis valores extremos.

Por isso, o projeto deve ser utilizado como exercício de análise exploratória e visualização de dados, e não como uma pesquisa salarial definitiva.

---

## ⚠️ Limitações

Entre as principais limitações do projeto estão:

* dependência de um dataset externo;
* ausência de armazenamento local dos dados;
* ausência de testes automatizados;
* ausência de tratamento detalhado de valores ausentes;
* possível desigualdade na representação dos países;
* análise baseada em dados históricos;
* salários apresentados em uma única moeda;
* ausência de ajuste por custo de vida ou inflação.

Essas limitações não invalidam o projeto, mas precisam ser consideradas ao interpretar os resultados.

---

## 📚 Aprendizados desenvolvidos

Durante o desenvolvimento foram trabalhados conceitos como:

* carregamento de arquivos CSV;
* manipulação de DataFrames;
* seleção e filtragem de dados;
* agregação com `groupby`;
* cálculo de médias e valores máximos;
* identificação de valores mais frequentes;
* ordenação e seleção dos maiores resultados;
* criação de interfaces com Streamlit;
* construção de filtros com `multiselect`;
* criação de indicadores com `metric`;
* gráficos de barras;
* histogramas;
* gráficos de rosca;
* mapas coropléticos;
* organização de dashboards responsivos;
* apresentação de tabelas interativas.

---

## 🗺️ Possíveis melhorias

Como evoluções futuras, o projeto poderá incluir:

* publicação do dashboard no Streamlit Community Cloud;
* carregamento local ou parametrizado do dataset;
* tratamento de erros durante a leitura dos dados;
* cache do dataset com `st.cache_data`;
* filtro por cargo e país;
* cálculo do salário mediano;
* comparação salarial entre senioridades;
* análise da evolução salarial por ano;
* opção para download dos dados filtrados;
* testes automatizados;
* organização do código em módulos;
* inclusão de capturas de tela no README;
* padronização e validação das colunas do dataset.

---

## 🎓 Contexto educacional

Projeto desenvolvido durante a **Imersão Dados com Python da Alura**, com o objetivo de praticar análise de dados e construção de dashboards interativos.

O repositório foi organizado como parte do portfólio de estudos em Python, análise de dados e visualização de informações.

---

## 👨‍💻 Autor

Desenvolvido por **Ernesto — ONestoDev**.

[![GitHub](https://img.shields.io/badge/GitHub-ONestoDev-181717?style=for-the-badge\&logo=github)](https://github.com/ONestoDev)

---

## 📄 Licença

Este projeto possui finalidade educacional.

Os materiais, marcas e conjuntos de dados mencionados pertencem aos seus respectivos autores e organizações.
