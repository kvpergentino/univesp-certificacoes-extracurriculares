# Segundo cérebro: limpeza e validação de dados com pandas

Desafio de projeto do bootcamp Accenture - Python para Análise e Automação de Dados, da DIO. A proposta é montar no Gemini Notebook (antigo NotebookLM) um especialista que responde só com base nas fontes escolhidas.

**[Abrir o notebook](https://notebook.google.com/notebook/487f2b10-a5f0-4e0c-8db9-3ea6d55ab3c9)** (precisa de uma conta Google)

## Objetivo

Aprender a limpar e validar tabelas com pandas sabendo explicar o que cada tratamento faz com os dados.

## Fontes

O critério foi usar poucas fontes: documentação oficial para a parte técnica, artigos para os conceitos e vídeos para ver os mesmos temas em outro formato.

| Fonte | Formato | Por que entrou |
| --- | --- | --- |
| [Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html) | Site | Guia oficial do pandas sobre valores ausentes |
| [DataFrame.drop_duplicates](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop_duplicates.html) | Site | Referência oficial do método, com exemplos de `subset` e `keep` |
| [Working with text data](https://pandas.pydata.org/docs/user_guide/text.html) | Site | Guia oficial do pandas sobre colunas de texto |
| [Tidy Data](https://www.jstatsoft.org/index.php/jss/article/view/v059i10/v59i10.pdf), Hadley Wickham, 2014 | PDF | Artigo do Journal of Statistical Software que define o conceito de tidy data |
| [pandera: Statistical Data Validation of Pandas Dataframes](https://proceedings.scipy.org/articles/Majora-342d178e-010.pdf), Niels Bantilan, 2020 | PDF | Artigo do criador do pandera, publicado nos anais da SciPy |
| [Documentação do pandera](https://pandera.readthedocs.io/en/latest/) | Site | Mostra como a biblioteca funciona hoje |
| [Referência de Column](https://pandera.readthedocs.io/en/stable/reference/generated/pandera.api.pandas.components.Column.html) | Site | Entrou depois, para corrigir uma resposta desatualizada (pergunta 3) |
| [Palestra do pandera na SciPy 2020](https://www.youtube.com/watch?v=PxTLD-ueNd4), Niels Bantilan | Vídeo | O autor explica a biblioteca com exemplos |
| [Dados faltantes e duplicados no Pandas](https://www.youtube.com/watch?v=tY6DwnDDWtI), Harve | Vídeo | Aula curta em português, com os mesmos métodos da documentação |

## Diretriz do notebook

> Comporte-se como um especialista em qualidade de dados que ensina uma estudante de Ciência de Dados. Responda em português, usando só as fontes deste notebook, e cite a fonte de cada afirmação. Quando a resposta não estiver nas fontes, diga isso em vez de completar por conta própria. Ao sugerir um tratamento, explique o que se perde com ele. Use exemplos curtos de código em pandas quando ajudarem.

## Perguntas e respostas

As respostas abaixo estão resumidas. Os prints mostram o chat com as citações.

### 1. Quando vale remover linhas com valores ausentes e quando vale preencher?

Remover depende do desenho do estudo: é ele que diz se os ausentes podem ser descartados com segurança. O custo é perder a linha inteira, mesmo com as outras colunas preenchidas. Preencher mantém a linha, mas apaga a diferença entre um dado observado e um desconhecido. O notebook avisou que as fontes não trazem regras estatísticas para escolher entre os dois.

**Fontes citadas:** Tidy Data, guia de valores ausentes do pandas e aula da Harve.

![Resposta sobre valores ausentes com o trecho do artigo Tidy Data aberto](prints/01-valores-ausentes.jpg)

### 2. Como escolher as colunas do `subset` no `drop_duplicates` e o que muda no `keep`?

Depende do que a coluna representa. Nome de aluno pode se repetir, mas um identificador único não. `keep="first"` guarda a primeira ocorrência, `keep="last"` guarda a última e `keep=False` remove todas as linhas repetidas. Com `subset`, as informações diferentes nas outras colunas também são descartadas.

**Fontes citadas:** referência do `drop_duplicates`, aula da Harve e artigo do pandera.

![Resposta sobre duplicatas com a transcrição do vídeo aberta](prints/02-duplicatas.jpg)

### 3. Como exigir no pandera id único, nota entre 0 e 10 e nenhum nulo?

A primeira resposta citou as fontes corretamente, mas o código não rodou. Ela usou `allow_duplicates=False`, que aparece no artigo de 2020 e não existe mais na versão atual:

```
TypeError: Column.__init__() got an unexpected keyword argument 'allow_duplicates'
```

Com a referência atual de `Column` entre as fontes, o notebook trocou o parâmetro por `unique=True` e explicou de onde vinha o erro. Esta versão funciona no pandas 3.1.2 com pandera 0.37.1:

```python
import pandas as pd
import pandera.pandas as pa

schema = pa.DataFrameSchema({
    "id": pa.Column(int, unique=True),
    "nota": pa.Column(float, pa.Check.in_range(0, 10)),
})

df = pd.DataFrame({"id": [1, 1, 2], "nota": [8.5, 12.0, None]})

try:
    schema.validate(df, lazy=True)
except pa.errors.SchemaErrors as erro:
    print(erro.failure_cases[["column", "check", "failure_case", "index"]])
```

```
  column             check  failure_case  index
0     id  field_uniqueness           1.0      0
1     id  field_uniqueness           1.0      1
2   nota      not_nullable           NaN      2
3   nota   in_range(0, 10)          12.0      1
```

**Fontes citadas:** artigo e documentação do pandera na primeira resposta, referência de `Column` na correção.

![Primeira resposta, com o parâmetro antigo](prints/03-pandera-erro.jpg)

![Resposta corrigida com a referência atual](prints/04-pandera-correcao.jpg)

### 4. Quais problemas comuns de dados bagunçados o Wickham descreve?

São cinco:

1. cabeçalhos de coluna que são valores, e não nomes de variáveis;
2. várias variáveis na mesma coluna;
3. variáveis guardadas em linhas e em colunas;
4. tipos diferentes de unidade observacional na mesma tabela;
5. uma unidade observacional espalhada em várias tabelas.

**Fonte citada:** Tidy Data.

![Resposta sobre os cinco problemas de dados bagunçados](prints/05-tidy-data.jpg)

### 5. Qual banco é melhor para guardar os dados limpos, PostgreSQL ou DuckDB?

Essa pergunta foi um teste, porque o assunto não está nas fontes. O notebook respondeu que elas não mencionam nenhum dos dois e que não dava para comparar com aquele material.

![Resposta dizendo que as fontes não cobrem o assunto](prints/06-fora-das-fontes.jpg)

## Materiais

- [Mapa mental](materiais/mapa-mental.png)
- [Slides](materiais/slides.pdf)
- [Quiz e glossário](materiais/quiz-e-glossario.md)

Duas ressalvas sobre os slides: no 3, `fillna(0)` só serve quando zero faz sentido naquela coluna. No 6, "tipagem estatística" é um erro do gerador, e o que o pandera checa ali é o tipo de cada coluna.

## O que ficou de aprendizado

- Citar a fonte não garante que a resposta esteja atualizada. O código da pergunta 3 só foi corrigido porque foi executado.
- Misturar um artigo antigo com a documentação atual pode gerar uma resposta que junta as duas versões.
- Os materiais gerados também precisam de revisão. O quiz tinha uma pergunta sem sentido sobre `reset_index()`, corrigida aqui.

[Voltar ao bootcamp](../README.md)
