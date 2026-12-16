# Dados

> ⚠️ **Dados fictícios.** Estes arquivos foram criados para fins de estudo e **não representam clientes reais**.
> Nenhuma informação pessoal ou bancária verdadeira está incluída.

| Arquivo | Conteúdo |
|---|---|
| `clientes.zip` | contém `clientes.csv`: 100.000 registros (12.500 clientes × 8 meses), 25 colunas, incluindo o alvo `score_credito` (Poor / Standard / Good) |
| `novos_clientes.csv` | 3 clientes para previsão, com as mesmas colunas exceto `id_cliente` e `score_credito` |

O `clientes.csv` está compactado em `clientes.zip` por causa do tamanho (17 MB). O pandas lê o zip direto
(`pd.read_csv("dados/clientes.zip")`); para abrir em outro programa, basta descompactar.

**Origem:** base fictícia disponibilizada em um curso de Análise de Dados, usada aqui como exercício de modelagem.
