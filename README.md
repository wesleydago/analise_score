#💳 Previsão de Score de Crédito com Machine Learning
Classificando clientes de um banco em Poor, Standard ou Good a partir de dados financeiros e de comportamento de pagamento

#Python pandas scikit-learn Jupyter Status License

#🎯 O problema
Um banco precisa decidir para quem conceder crédito, com que limite e com que juros. Fazer isso manualmente, cliente por cliente, é lento e inconsistente.

Neste projeto, construo um modelo que lê o perfil de cada cliente e prevê a classe do seu score de crédito, para que a área de crédito possa automatizar e padronizar essa análise.

#📊 Resultados em um olhar
Modelo	Acurácia no teste
🌳 Random Forest	82,27%
📍 KNN	73,72%
O Random Forest teve o melhor desempenho e foi usado para pontuar os novos clientes:

#Novo cliente	Score previsto
1	🔴 Poor
2	🔴 Poor
3	🟡 Standard
Importante

Esses números são da versão 1 e provavelmente estão otimistas. Veja em Lições aprendidas o porquê e o que está sendo corrigido na versão 2.

#🗂️ Sobre os dados
Tamanho	100.000 registros × 25 colunas, sem valores ausentes
Granularidade	uma linha por cliente por mês
Alvo	score_credito: Poor / Standard / Good
Novos clientes	3 registros para previsão
Ver todas as variáveis
Os arquivos CSV não estão no repositório.

#🔧 Como foi feito
📥 Leitura dos dados
🔤 Codificação dascategóricas
✂️ Treino 70% / Teste 30%
🤖 Random Forest e KNN
📏 Acurácia
🔮 Previsão de novosclientes
Leitura e checagem dos dados com pandas: tipos, valores ausentes e estrutura.
Pré-processamento: LabelEncoder em profissao, mix_credito e comportamento_pagamento.
Separação: remoção de id_cliente e do alvo; divisão 70/30 com train_test_split.
Modelagem: RandomForestClassifier e KNeighborsClassifier com parâmetros padrão.
Avaliação: comparação da acurácia no conjunto de teste.
Aplicação: previsão do score dos novos clientes com o melhor modelo.
