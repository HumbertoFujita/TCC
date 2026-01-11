# Arquitetura Híbrida de Deep Learning para Classificação de Patentes em Português

Este repositório contém o código-fonte e os experimentos desenvolvidos para o Trabalho de Conclusão de Curso (TCC) do **MBA em Ciência de Dados da USP/São Carlos**.

📄 **Título do Trabalho:** Arquitetura Híbrida de Deep Learning para Classificação de Patentes em Português<br>
👨‍💻 **Autor:** Humberto Fujita<br>

## 🎯 Objetivo do Projeto
O objetivo deste trabalho foi desenvolver e comparar modelos de Aprendizado de Máquina para realizar a **classificação automática** de pedidos de patente, usando os metadados publicados na Revista da Propriedade Industrial (RPI).

O foco foi a **classificação binária** (interesse/não interesse) para identificar se uma patente é de interesse estratégico para o negócio da empresa.

## 📊 Sobre os Dados (não disponíveis aqui)
* **Fonte:** Dados públicos da Revista da Propriedade Industrial (RPI) em formato txt.
* **Período:** 06/10/2020 a 15/07/2025 (treino, teste, validação)
* **Volume:** 125.145 registros processados após limpeza.
* **Balanceamento:** O dataset apresenta desbalanceamento (aprox. 1%), o que exigiu o uso da métrica **PR-AUC** (Área sob a Curva de Precisão-Recall).

## 🧠 Modelos e Abordagens
O estudo comparou três níveis de complexidade de processamento de linguagem natural (PLN):

1.  **TF-IDF (Baseline):** Representação estatística clássica combinada com classificadores lineares (Regressão Logística, LinearSVC, etc.).
2.  **FastText:** Modelo de *word embeddings* desenvolvido pelo Facebook, capaz de capturar informações de subpalavras.
3.  **BERT:** Utilização do modelo pré-treinado **BERTimbau** (`neuralmind/bert-base-portuguese-cased`), submetido a *Fine-Tuning* específico para o domínio de patentes.

## 📂 Estrutura do Repositório
O projeto segue o fluxo lógico de um pipeline de Data Science:

* **`0-EDA`**: Análise Exploratória de Dados. Parsing dos txts do INPI, limpeza de texto e análise de distribuição das classes.
* **`1-TF-IDF`**: Implementação da vetorização TF-IDF e testes com múltiplos classificadores (Logistic Regression, LightGBM, etc.).
* **`2-FastText`**: Treinamento e validação do modelo FastText, otimização de hiperparâmetros.
* **`3-BERT`**: Scripts de *Fine-Tuning* do BERT utilizando a biblioteca *Transformers* (Hugging Face) e PyTorch.

## 🏆 Principais Resultados
O modelo **BERT** apresentou o melhor desempenho geral, demonstrando superioridade na compreensão do contexto semântico dos resumos de patentes, seguido pelo FastText e TF-IDF.

*Os resultados indicam que o uso de Transfer Learning (BERT) oferece ganhos significativos na precisão da classificação automática de patentes.*

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Python
* **Bibliotecas:** Pandas, Scikit-learn, PyTorch, Transformers (Hugging Face), FastText, Matplotlib/Seaborn (visualização).
* **Ambiente:** Jupyter Notebooks.
---
**Instituição:** Universidade de São Paulo (USP) - São Carlos
**Curso:** MBA em Ciência de Dados
