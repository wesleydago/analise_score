<div align="center">

# 💳 Previsão de Score de Crédito com Machine Learning

**Classificando clientes de um banco em _Poor_, _Standard_ ou _Good_ a partir de dados financeiros e de comportamento de pagamento**

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/status-v1%20concluída%20·%20v2%20em%20andamento-blue)
![License](https://img.shields.io/badge/licença-MIT-green)

</div>

---

## 🎯 O problema

Um banco precisa decidir **para quem conceder crédito, com que limite e com que juros**. Fazer isso
manualmente, cliente por cliente, é lento e inconsistente.

Neste projeto, construo um modelo que **lê o perfil de cada cliente e prevê a classe do seu score de crédito**,
para que a área de crédito possa automatizar e padronizar essa análise.

## 📊 Resultados em um olhar

<div align="center">

| Modelo | Acurácia no teste |
|:---|:---:|
| 🌳 **Random Forest** | **82,27%** |
| 📍 KNN | 73,72% |

</div>

O **Random Forest** teve o melhor desempenho e foi usado para pontuar os novos clientes:

| Novo cliente | Score previsto |
|:---:|:---:|
| 1 | 🔴 Poor |
| 2 | 🔴 Poor |
| 3 | 🟡 Standard |

> [!IMPORTANT]
> Esses números são da **versão 1** e provavelmente estão otimistas. Veja em [Lições aprendidas](#-lições-aprendidas)
> o porquê e o que está sendo corrigido na versão 2.

## 🗂️ Sobre os dados

| | |
|:---|:---|
| **Natureza** | ⚠️ **dados fictícios**, criados para estudo: não representam clientes reais |
| **Tamanho** | 100.000 registros × 25 colunas, sem valores ausentes |
| **Granularidade** | uma linha por cliente **por mês** |
| **Alvo** | `score_credito`: Poor / Standard / Good |
| **Novos clientes** | 3 registros para previsão |

<details>
<summary><b>Ver todas as variáveis</b></summary>

| Grupo | Variáveis |
|:---|:---|
| 👤 Perfil | idade, profissão, salário anual |
| 🏦 Relacionamento | número de contas, número de cartões, tempo de histórico de crédito |
| 💸 Endividamento | dívida total, número de empréstimos, juros, taxa de uso do crédito, mix de crédito |
| ⏰ Pagamento | dias de atraso, pagamentos atrasados, comportamento de pagamento |
| 🔎 Consultas | número de verificações de crédito |
| 💰 Finanças | investimento mensal, saldo no fim do mês |
| 📄 Produtos | empréstimo de carro, casa, pessoal, crédito e estudantil |

</details>

> [!NOTE]
> **Os dados são fictícios** e foram criados para fins de estudo. Nenhuma informação de clientes reais é usada.
> Os arquivos estão na pasta [`dados/`](dados/).

## 🔧 Como foi feito

```mermaid
flowchart LR
    A[📥 Leitura dos dados] --> B[🔤 Codificação das categóricas]
    B --> C[✂️ Treino 70% / Teste 30%]
    C --> D[🤖 Random Forest e KNN]
    D --> E[📏 Acurácia]
    E --> F[🔮 Previsão de novos clientes]
```

1. **Leitura e checagem** dos dados com pandas: tipos, valores ausentes e estrutura.
2. **Pré-processamento:** `LabelEncoder` em `profissao`, `mix_credito` e `comportamento_pagamento`.
3. **Separação:** remoção de `id_cliente` e do alvo; divisão 70/30 com `train_test_split`.
4. **Modelagem:** `RandomForestClassifier` e `KNeighborsClassifier` com parâmetros padrão.
5. **Avaliação:** comparação da acurácia no conjunto de teste.
6. **Aplicação:** previsão do score dos novos clientes com o melhor modelo.

## 💡 Lições aprendidas

Revisando o projeto, identifiquei pontos que **limitam a confiança nos resultados**. Saber reconhecê-los
faz parte do trabalho de um cientista de dados:

| ⚠️ Ponto | Por que importa |
|:---|:---|
| **Vazamento de dados** | A base tem vários meses por cliente, e a divisão foi feita por linha. O mesmo cliente aparece no treino e no teste, e o modelo "reconhece" a pessoa em vez de aprender o padrão. |
| **Só acurácia** | Sem baseline, sem métricas por classe e sem matriz de confusão, não dá para saber o ganho real nem onde o modelo erra. |
| **KNN sem padronização** | O salário (dezenas de milhares) domina o cálculo de distância e esconde o efeito das outras variáveis. |
| **Sem `random_state`** | Os resultados mudam um pouco a cada execução. |
| **Sem análise exploratória** | Faltou entender os dados antes de modelar. |
| **Alvo ≠ inadimplência** | O alvo é uma classe de score, e não um calote observado. |

## 🚀 Próximos passos (versão 2)

- [ ] Separar treino e teste **por cliente** e medir o efeito do vazamento
- [ ] Análise exploratória com visualizações
- [ ] Baseline, F1 por classe e matriz de confusão
- [ ] Modelo de risco binário com **WoE/IV + regressão logística**
- [ ] **Scorecard** em pontos e tabela de ponto de corte
- [ ] Avaliação com **AUC, Gini, KS** e estabilidade com **PSI**

## ▶️ Como executar

```bash
git clone https://github.com/wesleydago/analise_score.git
cd analise_score
pip install pandas scikit-learn jupyter
unzip dados/clientes.zip -d .   # o notebook da v1 lê clientes.csv da mesma pasta em que está
cp dados/novos_clientes.csv .
jupyter notebook inicial.ipynb
```

## 📁 Estrutura

```
analise_score/
├── dados/
│   ├── clientes.zip         # base histórica (fictícia), contém clientes.csv
│   ├── novos_clientes.csv   # clientes para previsão (fictícios)
│   └── LEIA-ME.md
├── inicial.ipynb   # notebook da versão 1
├── LICENSE
└── README.md
```

---

<div align="center">

Feito por **Wesley Dagoberto** · estudante de Análise de Dados e Machine Learning com foco em **risco de crédito**

⭐ Se este projeto foi útil, deixe uma estrela!

</div>
