# Quiz e glossário

Gerado pelo Gemini Notebook a partir das fontes do projeto, com o texto enxugado. A pergunta 3 foi corrigida: a original falava em remover colunas e depois renumerar as linhas, mas `reset_index()` só faz sentido depois de remover linhas.

## Perguntas

1. Qual é a diferença entre zero e um valor ausente no pandas? Como contar os ausentes de cada coluna?
2. O que acontece ao comparar `np.nan == np.nan` e `pd.NA == pd.NA`?
3. Qual parâmetro do `dropna()` remove colunas em vez de linhas? E como renumerar o índice depois de remover linhas?
4. Para que servem `unique()` e `value_counts()` em uma série?
5. Qual parâmetro de `pa.Column` garante que a coluna não tenha valores repetidos?
6. O que diferencia uma verificação determinística de uma probabilística?
7. Como `@pa.check_input` e `@pa.check_output` trabalham juntos em um pipeline?
8. O que o pandera faz quando a validação usa `lazy=True`?

## Gabarito

1. Zero é um valor preenchido. O ausente indica falta de informação (`np.nan` ou `pd.NA`). Para contar, use `df.isna().sum()`.
2. A primeira comparação dá `False` e a segunda dá `<NA>`. Por isso a checagem correta é com `isna()`.
3. `axis=1` remove colunas. Depois de remover linhas, `reset_index(drop=True)` renumera o índice.
4. `unique()` lista os valores distintos na ordem em que aparecem. `value_counts()` conta quantas vezes cada um aparece.
5. `unique=True`.
6. A determinística aplica uma regra lógica direta. A probabilística considera a variação da amostra e usa testes de hipótese.
7. O primeiro valida o DataFrame que entra na função e o segundo valida o que sai.
8. Executa todas as regras antes de levantar a exceção e junta as falhas em um único `SchemaErrors`.

## Glossário

| Termo | Significado |
| --- | --- |
| `dropna()` | Remove linhas ou colunas com valores ausentes |
| `fillna()` | Troca os valores ausentes por um valor definido |
| `pd.NA` | Marcador de ausência dos tipos anuláveis do pandas, como `Int64` e `boolean` |
| `pa.Column` | Define tipo, nulos, unicidade e regras de uma coluna no pandera |
| Tidy data | Cada variável em uma coluna, cada observação em uma linha e cada tipo de unidade observacional em uma tabela |
| Validação lazy | Junta todas as violações em um relatório, em vez de parar na primeira |
