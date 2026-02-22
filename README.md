# 🏦 Modelo de Credit Scoring - Avaliação de Risco de Crédito

## 📌 Visão Geral do Projeto
Este projeto tem como objetivo desenvolver um modelo preditivo de **Credit Scoring** para avaliação de risco de crédito. O modelo analisa dados de clientes e atribui um "Score" baseado na probabilidade de inadimplência, transformando cálculos estatísticos em uma **decisão de negócio automatizada** (Aprovação ou Negação de crédito).

## 🎯 O Problema de Negócio
Instituições financeiras perdem milhões anualmente devido à concessão de crédito para perfis de alto risco. O objetivo deste projeto é otimizar essa esteira de aprovação. O modelo não apenas prevê se um cliente será bom ou mau pagador, mas entrega uma saída executável:
- **Score >= 50:** ✅ Aprovado (Risco Baixo)
- **Score < 50:** ❌ Negado (Risco Alto)

## 📊 Dados Utilizados
O modelo foi treinado com uma base de dados robusta (1.000 registros e 21 atributos), avaliando variáveis críticas para análise de crédito, tais como:
- `saldo_conta`: Situação financeira atual.
- `duracao_emprestimo_meses`: Tempo de exposição ao risco.
- `historico_credito`: Comportamento de pagamentos anteriores.
- `valor_emprestimo` & `objetivo`: Finalidade e volume do crédito solicitado.

## 🛠️ Tecnologias e Bibliotecas Aplicadas
- **Linguagem:** Python
- **Manipulação e Análise de Dados:** `pandas`, `numpy`
- **Visualização de Dados:** `seaborn`, `matplotlib`
- **Machine Learning:** `scikit-learn` (predição e extração de probabilidades - `predict_proba`)
- **Ambiente:** Jupyter Notebook

## 🚀 Como a Decisão é Tomada (Lógica Final)
No pipeline de execução, o modelo extrai a probabilidade do cliente pertencer à "Classe 0" (Bom Pagador). Essa probabilidade é multiplicada por 100 para gerar o **Score Final** do cliente. Com base nesse Score, o sistema aplica a regra de negócio e retorna o status em tempo real, mitigando o risco de exposição da instituição.

## 💼 Sobre o Autor
**Rafael Costa** Analista de Dados especializado em soluções para o mercado financeiro, focado em transformar dados complexos em decisões de negócio estratégicas e rentáveis.
