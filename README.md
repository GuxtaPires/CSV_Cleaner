<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0d1117,55:35156b,100:813dd1&text=CSV%20Cleaner&fontColor=ffffff&fontSize=42&fontAlignY=40&desc=Data%20Quality%20%7C%20Python%203%20%7C%20Pandas%20%7C%20Streamlit&descAlignY=62&descSize=16" width="100%" alt="CSV Cleaner"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3-813dd1?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-Data_Processing-813dd1?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-Web_Application-813dd1?style=for-the-badge&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/Data_Quality-ETL-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
</p>

<p align="center">
  <b>Aplicação web desenvolvida em Python com Pandas e Streamlit para diagnóstico, validação, limpeza e exportação de arquivos CSV tratados.</b>
</p>

---

## 📌 Sobre o projeto

O **CSV Cleaner** é uma aplicação web interativa desenvolvida em Python para análise, validação e tratamento de arquivos CSV.

A ferramenta permite identificar problemas de qualidade nos dados, aplicar regras automatizadas de limpeza e exportar bases tratadas, proporcionando uma experiência prática e intuitiva para preparação de dados (*Data Preparation* e *Data Quality*).

---

## 🎯 Objetivos

- Desenvolver uma ferramenta prática para preparação e melhoria da qualidade de dados (*Data Quality*).
- Aplicar técnicas de manipulação, padronização e tratamento de dados utilizando Pandas.
- Implementar regras automatizadas de validação e identificação de inconsistências por tipo de dado.
- Automatizar rotinas de limpeza em arquivos CSV e disponibilizar exportação direta.
- Construir uma interface web interativa e intuitiva com Streamlit.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| **Python 3** | Linguagem principal para desenvolvimento da aplicação e regras de tratamento |
| **Pandas** | Manipulação, diagnóstico estatístico, validação de tipos e transformação de dados |
| **Streamlit** | Construção da interface web interativa, upload e download de arquivos |
| **Git & GitHub** | Controle de versão e documentação do repositório |

---

## 🏗️ Arquitetura e estrutura

A aplicação separa a camada de interface web da lógica de diagnóstico e tratamento de dados, organizando o fluxo em quatro etapas principais:

- **Diagnóstico de Dados:** Identificação da volumetria (linhas e colunas), contagem de duplicatas, análise individual por coluna, tipos de dados, valores únicos e percentual de valores ausentes.
- **Validação de Dados:** Verificação de colunas numéricas e de datas, identificando e exibindo valores incompatíveis com o tipo esperado.
- **Limpeza e Tratamento (`cleaner.py`):** Remoção de linhas duplicadas, limpeza de espaços extras (*trim*), padronização de textos vazios como nulos, conversão para formatos numéricos/datas e substituição de valores inválidos por ausentes sem descartar registros.
- **Interface e Exportação (`app.py`):** Comparação visual lado a lado entre a base original e a base tratada, com botão para download do arquivo CSV processado.

<pre>
CSV_Cleaner/
├── app.py                      # Interface web em Streamlit, upload, visualização e exportação
├── cleaner.py                  # Módulo com as regras de diagnóstico, validação e limpeza de dados
├── data/
│   └── dirty_cafe_sales.csv    # Base de exemplo para testes de diagnóstico e limpeza
├── requirements.txt            # Dependências do projeto
└── README.md                   # Documentação do repositório
</pre>

---

## ⚙️ Pré-requisitos

Para executar o projeto localmente, é necessário ter:

- **Python 3.8** ou superior instalado.
- Gerenciador de pacotes **pip** atualizado.
- Editor de código, como **Visual Studio Code** ou **PyCharm** (opcional).
- Git instalado para clonar o repositório.

---

## 🚀 Como executar o projeto

### 1. Clone o repositório

<pre>
git clone https://github.com/GuxtaPires/CSV_Cleaner.git
</pre>

### 2. Acesse a pasta do projeto

<pre>
cd CSV_Cleaner
</pre>

### 3. Crie e ative o ambiente virtual

**Windows (PowerShell):**

<pre>
py -m venv .venv
.\.venv\Scripts\Activate.ps1
</pre>

**Linux / macOS:**

<pre>
python3 -m venv .venv
source .venv/bin/activate
</pre>

### 4. Instale as dependências

<pre>
py -m pip install -r requirements.txt
</pre>

### 5. Execute a aplicação

<pre>
py -m streamlit run app.py
</pre>

A aplicação será aberta automaticamente no navegador. Envie um arquivo CSV (ou utilize o arquivo de exemplo em `data/dirty_cafe_sales.csv`) para iniciar o diagnóstico, validar inconsistências, aplicar os tratamentos e baixar o arquivo limpo.

---

## 📚 Conhecimentos aplicados

O desenvolvimento deste projeto envolve conceitos essenciais de Engenharia e Análise de Dados com Python:

- Diagnóstico exploratório e auditoria de qualidade de dados (*Data Profiling* e *Data Quality*).
- Tratamento de valores ausentes, duplicatas, strings sujas e coerção de tipos numéricos e temporais com **Pandas**.
- Separação modular entre motor de processamento (`cleaner.py`) e camada de apresentação (`app.py`).
- Criação de aplicações de dados interativas com upload/download de arquivos em memória usando **Streamlit**.
- Isolamento de ambiente e gerenciamento de dependências com `venv` e `requirements.txt`.

---

## 🔮 Possíveis evoluções

- Suporte para leitura e exportação de arquivos Excel (`.xlsx`) e Parquet além de CSV.
- Detecção automática de delimitadores (`,`, `;`, `\t`) e codificação de caracteres (`UTF-8`, `Latin-1`).
- Geração de relatório resumido (log de auditoria) detalhando quantos registros foram alterados ou corrigidos em cada coluna.
- Opções configuráveis de imputação de valores ausentes (média, mediana, moda ou preenchimento customizado).
- Deploy público no **Streamlit Community Cloud**.

---

## 👨‍💻 Desenvolvedor

**Gustavo Pires**

Estudante e profissional da área de tecnologia, com interesse em desenvolvimento de software, análise de dados, Business Intelligence e automação de processos.

<p align="left">
  <a href="https://github.com/GuxtaPires">
    <img src="https://img.shields.io/badge/GitHub-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/gustavodasilvapires">
    <img src="https://img.shields.io/badge/LinkedIn-813dd1?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <i>Projeto desenvolvido para fins educacionais e de portfólio, aplicando conceitos de Data Analytics, Data Quality e Python.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:813dd1,55:35156b,100:0d1117&section=footer" width="100%" alt="Footer"/>
</p>
