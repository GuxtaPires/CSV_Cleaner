# 🧹 CSV Cleaner | Python

<p align="center">
  <img src="https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Processing-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-Web%20Application-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Data%20Quality-ETL-2E8B57?style=for-the-badge" />
</p>

## 📌 Sobre o projeto

O **CSV Cleaner** é uma aplicação web desenvolvida em Python para análise, validação e tratamento de arquivos CSV.

A ferramenta permite identificar problemas de qualidade nos dados, aplicar regras de limpeza e exportar arquivos tratados, proporcionando uma experiência prática e intuitiva para preparação de bases de dados.

O projeto busca aplicar conceitos de análise e engenharia de dados, explorando técnicas de manipulação, validação, padronização e transformação de informações.

## 🎯 Objetivos

- Desenvolver uma ferramenta para preparação e qualidade de dados.
- Aplicar técnicas de manipulação e tratamento utilizando Pandas.
- Implementar regras de validação e identificação de inconsistências.
- Automatizar processos de limpeza de arquivos CSV.
- Desenvolver uma interface web interativa com Streamlit.
- Aplicar conceitos de ETL e Data Quality em uma solução prática.

## 🛠️ Tecnologias e ferramentas

| Tecnologia | Aplicação |
|---|---|
| Python 3 | Desenvolvimento da aplicação e regras de tratamento |
| Pandas | Manipulação, análise e transformação de dados |
| Streamlit | Desenvolvimento da interface web |
| Git e GitHub | Versionamento e documentação |

## ⚙️ Funcionalidades

### 1. Diagnóstico de dados
- Identificação da quantidade de linhas e colunas.
- Contagem de registros duplicados.
- Identificação de valores ausentes.
- Análise individual das colunas.
- Identificação de tipos de dados e valores únicos.
- Cálculo do percentual de valores ausentes por coluna.

### 2. Validação de dados
- Validação de colunas numéricas.
- Validação de datas.
- Identificação de valores incompatíveis com o tipo esperado.
- Exibição dos valores inconsistentes encontrados.

### 3. Limpeza e tratamento
- Remoção de linhas duplicadas.
- Remoção de espaços extras em textos.
- Padronização de textos vazios como valores ausentes.
- Conversão de colunas para formatos numéricos.
- Conversão de colunas para formatos de data.
- Substituição de valores inválidos por valores ausentes, preservando os registros.

### 4. Exportação
- Visualização dos dados originais e tratados.
- Download dos arquivos processados em formato CSV.

## 🔄 Processo de desenvolvimento

O projeto foi desenvolvido seguindo as seguintes etapas:

1. **Entrada de dados:** carregamento de arquivos CSV pelo usuário.
2. **Diagnóstico:** análise da estrutura e identificação de problemas de qualidade.
3. **Validação:** aplicação de regras para identificar inconsistências e valores incompatíveis.
4. **Tratamento:** execução de operações de limpeza, padronização e conversão de dados.
5. **Visualização:** comparação entre os dados originais e tratados.
6. **Exportação:** disponibilização dos arquivos processados para download.

## 🚀 Como executar

**1. Clone o repositório:**

```bash
git clone <URL_DO_REPOSITORIO>
```

**2. Acesse a pasta do projeto:**

```bash
cd CSV_Cleaner
```

**3. Crie o ambiente virtual:**

```powershell
py -m venv .venv
```

**4. Ative o ambiente virtual:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**5. Instale as dependências:**

```bash
py -m pip install -r requirements.txt
```

**6. Execute a aplicação:**

```bash
py -m streamlit run app.py
```

A aplicação será aberta no navegador. Envie um arquivo CSV para iniciar o diagnóstico, validar os dados, aplicar tratamentos e exportar o resultado.

## 📁 Estrutura do projeto

```text
CSV_Cleaner/
├── app.py
├── cleaner.py
├── requirements.txt
├── README.md
└── data/
    └── dirty_cafe_sales.csv
```

## 📌 Status do projeto

**Concluído.**

Aplicação funcional desenvolvida como projeto de portfólio, com foco em preparação de dados, qualidade da informação, automação de processos e desenvolvimento de aplicações web com Python.

## 👨‍💻 Autor

**Gustavo Pires**

Profissional de tecnologia com interesse em Business Intelligence, Data Analytics, automação de processos e soluções orientadas a dados.

- GitHub: [Gustavo Pires](https://github.com/SEU-USUARIO)

---

*Projeto desenvolvido para fins educacionais e de portfólio, aplicando conceitos de Data Analytics, Data Quality e Python.*
