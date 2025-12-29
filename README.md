
# ETL Simples

Pipeline ETL básico para extração, transformação e carga de dados usando Pandas.

ETL (Extract, Transform, Load) é um processo que extrai dados de fontes, transforma-os conforme necessário e carrega-os em um destino final.

![Processo ETL](./etl-process.png)

## 📋 Descrição

Este projeto implementa um pipeline ETL simples que processa dados de arquivos CSV e Excel, realizando transformações e carregamento dos resultados.

## 🛠️ Tecnologias

- Python 3.x
- Pandas
- Jupyter Notebook

## 📁 Estrutura

```
etl-simples/
├── data/
    ├── input/       # Dados de origem (fonte)
    └── output/      # Dados tratados
├── pipeline_etl.ipynb    # Pipeline ETL completo (E, T, L)
├── .gitignore
├── requirements.txt
└── README.md
```

## 🚀 Instalação

1. Clone o repositório
2. Crie um ambiente virtual:
    ```bash
    python -m venv venv
    ```
3. Ative o ambiente:
    - Windows: `venv\Scripts\activate`
    - Linux/Mac: `source venv/bin/activate`
4. Instale as dependências:
    ```bash
    pip install -r requirements.txt
    ```

## 📝 Uso

Abra o notebook `pipeline_etl.ipynb` e execute as células para:
- **Extração**: Leitura de dados (Origem: data/input)
- **Transformação**: Limpeza e processamento
- **Carga**: Salvamento dos resultados (Destino: data/output)

