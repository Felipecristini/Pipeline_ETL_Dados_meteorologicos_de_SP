# 🌦️ Pipeline de Dados Meteorológicos (ETL)

## 📌 Descrição do Projeto

Este projeto consiste no desenvolvimento de um pipeline de dados completo (ETL) para ingestão, processamento e armazenamento de dados meteorológicos obtidos via API.

A solução foi projetada com foco em automação, organização e escalabilidade, permitindo a atualização periódica dos dados e sua posterior utilização para análises.

---

## 🏗️ Arquitetura do Projeto

O pipeline segue as etapas clássicas de ETL:

1. **Extração:**
   Coleta automatizada de dados meteorológicos por meio de API utilizando Python

2. **Transformação:**
   Limpeza, tratamento e estruturação dos dados com Pandas

3. **Carga:**
   Armazenamento em banco de dados PostgreSQL para consultas analíticas

4. **Orquestração:**
   Automação do fluxo com Apache Airflow (agendamento e execução de tarefas)

5. **Containerização:**
   Ambiente isolado utilizando Docker para garantir portabilidade

---

## ⚙️ Tecnologias Utilizadas

* **Python** (Pandas)
* **PostgreSQL**
* **Apache Airflow**
* **Docker**
* **SQL**
* **Git/GitHub**

---

## 🔄 Fluxo do Pipeline

1. Requisição de dados meteorológicos via API
2. Processamento e limpeza dos dados
3. Estruturação e transformação para análise
4. Inserção no banco PostgreSQL
5. Execução automatizada via Airflow

---

## 📊 Possíveis Aplicações

* Análise de padrões climáticos
* Monitoramento de variáveis meteorológicas
* Base para dashboards e visualizações (Power BI, etc.)
* Suporte à tomada de decisão baseada em dados

---

## 🚀 Como Executar o Projeto

### Pré-requisitos:

* Docker instalado
* Python 3.x
* PostgreSQL (caso não utilize via container)

### Passos:

```bash
# Clonar o repositório
git clone https://github.com/seu-usuario/seu-repositorio.git

# Acessar a pasta
cd seu-repositorio

# Subir os containers
docker-compose up -d

# Executar o Airflow
# (ou acessar via interface web, dependendo da configuração)
```

---

## 📁 Estrutura do Projeto

```
├── dags/                # Definições do Airflow
├── scripts/             # Scripts de ETL
├── data/                # Dados (se aplicável)
├── docker/              # Configurações Docker
├── requirements.txt     # Dependências
└── README.md
```

---

## 🧠 Aprendizados

* Construção de pipelines de dados end-to-end
* Orquestração de workflows com Airflow
* Manipulação e tratamento de dados com Pandas
* Modelagem e consultas em banco de dados relacional
* Containerização de aplicações com Docker

---

## 📌 Próximos Passos

* Integração com ferramentas de visualização (Power BI)
* Implementação de monitoramento e logs
* Escalabilidade do pipeline
* Deploy em ambiente cloud (AWS/GCP)

---

## 👨‍💻 Autor

**Felipe Cristini**
Estudante de Ciência de Dados
[LinkedIn](https://linkedin.com/in/felipe-cristini-56a47122a)

---
