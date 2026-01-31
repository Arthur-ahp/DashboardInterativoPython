---

# 📊 Dashboard de Salários na Área de Dados

Este projeto foi desenvolvido com base nos conteúdos apresentados no curso **Imersão de Dados em Python – Alura** e tem como objetivo criar um dashboard interativo para análise de salários na área de dados, utilizando Python, Streamlit e Plotly.

A aplicação permite explorar dados reais de mercado, aplicando filtros e visualizações para apoiar a análise de cargos, níveis de senioridade, tipos de contrato, formatos de trabalho e distribuição geográfica dos salários.

---

## 🎯 Objetivo do projeto

Desenvolver um dashboard interativo que possibilite:

* Analisar salários na área de dados ao longo dos anos;
* Comparar cargos e níveis de senioridade;
* Visualizar a distribuição salarial;
* Identificar padrões por tipo de trabalho (remoto, híbrido ou presencial);
* Explorar a média salarial de Cientistas de Dados por país.

O projeto foi construído como prática dos conceitos abordados durante a **Imersão de Dados em Python da Alura**.

---

## 🧠 Funcionalidades

* Filtros interativos por:

  * Ano
  * Senioridade
  * Tipo de contrato
  * Tamanho da empresa
* Métricas principais (KPIs):

  * Salário médio
  * Salário máximo
  * Total de registros
  * Cargo mais frequente
* Gráficos interativos:

  * Top 10 cargos por salário médio
  * Distribuição dos salários
  * Proporção dos tipos de trabalho
  * Mapa com salário médio de Data Scientist por país
* Tabela com os dados filtrados

---

## 🛠️ Tecnologias utilizadas

* Python
* Streamlit
* Pandas
* Plotly Express

---

## 📂 Fonte dos dados

Os dados são carregados diretamente de um arquivo CSV hospedado no GitHub:

```
https://raw.githubusercontent.com/vqrca/dashboard_salarios_dados/refs/heads/main/dados-imersao-final.csv
```

---

## ▶️ Como executar o projeto

### 1. Clone o repositório

```bash
git clone <url-do-repositorio>
cd DashboardInterativoPython
```

### 2. Crie e ative o ambiente virtual

```bash
python -m venv env
```

No PowerShell:

```powershell
.\env\Scripts\Activate.ps1
```

---

### 3. Instale as dependências

```bash
pip install streamlit pandas plotly
```

---

### 4. Execute a aplicação

```bash
streamlit run app.py
```

A aplicação ficará disponível no navegador, normalmente em:

```
http://localhost:8501
```

---

## 🗂️ Estrutura do projeto

```
DashboardInterativoPython/
│
├── app.py
├── env/
└── README.md
```

---

## 📈 Visões implementadas no dashboard

* Ranking dos cargos com maior média salarial;
* Histograma da distribuição dos salários anuais;
* Gráfico de pizza com a proporção de tipos de trabalho;
* Mapa interativo com a média salarial de Cientistas de Dados por país;
* Visualização tabular dos registros filtrados.

---

## 📚 Contexto educacional

Este projeto foi desenvolvido como parte dos estudos na **Imersão de Dados em Python da Alura**, com foco em:

* manipulação de dados com Pandas;
* criação de dashboards com Streamlit;
* visualização interativa com Plotly;
* construção de aplicações de dados para apoio à tomada de decisão.

---

## 👨‍💻 Autor

Arthur Haupt Pacheco
Projeto desenvolvido para fins educacionais, como prática dos conteúdos da Imersão de Dados em Python – Alura.
