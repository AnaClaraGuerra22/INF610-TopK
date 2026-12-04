# INF 610 - Trabalho final

Neste trabalho, comparei três algoritmos para resolver o problema Top-k: Min-Heap, Quickselect aleatorizado e Median of Medians (BFPRT). Analisei a complexidade de cada um e comparei o número de comparações, movimentações, tempo de execução e memória usada.

Também usei dados do AmazoniaExpert.IA, projeto que desenvolvi no meu TCC. A ideia foi aproveitar os embeddings das perguntas e dos trechos de documentos (chunks) para testar a seleção dos k maiores scores de similaridade. O trabalho não mede a busca no ChromaDB, a geração dos embeddings nem a geração das respostas do RAG.

## Notebooks

- [topk.ipynb](topk.ipynb): implementação dos três algoritmos, testes de corretude e primeiros experimentos com dados sintéticos e reais. [Abrir no Colab](https://colab.research.google.com/github/AnaClaraGuerra22/INF610-TopK/blob/main/topk.ipynb).
- [topk_stress.ipynb](topk_stress.ipynb): experimentos complementares com mais valores de k, entradas de até 2 milhões de elementos e novas medições de memória. [Abrir no Colab](https://colab.research.google.com/github/AnaClaraGuerra22/INF610-TopK/blob/main/topk_stress.ipynb).

## Experimentos

Antes dos experimentos, comparei os índices retornados pelos algoritmos com uma ordenação de referência. Foram realizados 249 testes de corretude. Em caso de empate no score, o elemento de menor índice original tem prioridade. Os três algoritmos usam o mesmo MergeSort para ordenar os k elementos selecionados.

### Primeiro notebook

- Dados sintéticos: n = 300, 1.500, 6.000 e 12.000, com k = 1, 5, 20 e n/10. Foram usadas quatro distribuições (uniforme, crescente, decrescente e com empates), com cinco repetições por algoritmo.
- Dados reais: 130 perguntas do SPAmazon-QA e 6.900 chunks do AmazoniaExpert.IA. Foram usados k = 1, 3, 5, 8, 10 e 20, com três repetições por algoritmo.
- Memória: medições adicionais com n = 12.000, na distribuição uniforme.

Também calculei o Hit@k por capítulo-alvo para observar o efeito de k sobre a cobertura dos resultados reais. Essa medida não serve para comparar a qualidade dos três algoritmos, já que eles retornam os mesmos índices.

### Segundo notebook

Ampliei os experimentos para observar melhor a influência de n, de k e da distribuição dos dados. Não repeti os testes com os dados reais.

| Etapa | n | k | Repetições por algoritmo |
| --- | --- | --- | --- |
| Granularidade de k | 12.000 | 1, 5, 20, 50, 100, 200, 400, 600, 800, 1.000 e 1.200 | 5 |
| Escalabilidade | 12.000, 25.000, 50.000 e 100.000 | 5, 100, 1.200 e n/10 | 3 |
| Testes de estresse (bateria pesada) | 250.000 a 2.000.000, de 250.000 em 250.000 | 5, 100, 1.200 e n/10 | 2 |
| Memória | 12.000 e 100.000 | 5, 100 e 1.200 | 3 |

Na granularidade de k, mantive as quatro distribuições. Na escalabilidade e nos testes de estresse, usei as distribuições uniforme e com empates. A memória foi medida na distribuição uniforme.

Das 384 medições previstas para a bateria pesada, 371 foram concluídas, 7 atingiram o limite de tempo e 6 não foram executadas após uma interrupção. O limite de 30 segundos foi aplicado ao procedimento de medição no Colab/Linux, e não apenas à execução do algoritmo. As medições incompletas não entram nas medianas.

As principais métricas são as comparações de chaves e as movimentações. O tempo foi medido sem os contadores ativos e a memória adicional foi medida com `tracemalloc`. Usei a semente 6102026 e as medianas das repetições concluídas.

## Resultados

Os CSVs e os gráficos das execuções já estão no repositório. Não é necessário rodar os notebooks novamente para consultar os resultados.

- [resultados/](resultados/): resultados do primeiro notebook, incluindo os [gráficos](resultados/graficos/).
- [resultados/stress/](resultados/stress/): resultados do segundo notebook.
  - [granularidade_k.csv](resultados/stress/granularidade_k.csv)
  - [escalabilidade_n.csv](resultados/stress/escalabilidade_n.csv)
  - [estresse_pesado.csv](resultados/stress/estresse_pesado.csv)
  - [memoria.csv](resultados/stress/memoria.csv)
  - [gráficos](resultados/stress/graficos/)
  - [ambiente e configuração](resultados/stress/ambiente_stress.json)

Os arquivos com prefixo `resumo_` contêm as medianas. Na etapa de escalabilidade, 54 registros foram reaproveitados da etapa de granularidade de k.

## Como rodar

No Google Colab, abra o notebook pelos links acima e use **Ambiente de execução > Executar tudo**.

O primeiro notebook baixa os dados reais do repositório quando necessário e verifica o SHA-256 do ZIP. Sem os dados reais, ainda é possível executar a parte sintética.

O segundo notebook importa as funções do primeiro, sem executar novamente os benchmarks originais. No Colab, se o primeiro notebook não estiver na pasta de trabalho, ele é baixado da versão de referência registrada no código.

No `topk_stress.ipynb`, a configuração publicada usa o modo `completo` e `RODAR_PESADO = True`. Para executar apenas as etapas menores, mude para `False`. Para uma verificação rápida, use o modo `teste`. Os testes de estresse podem demorar e consumir bastante memória.

O segundo notebook reaproveita CSVs que já existem na pasta de saída. Para refazer os experimentos do zero ou usar o modo de teste, use uma sessão limpa ou uma pasta de trabalho separada. O ZIP gerado no final pode ser baixado para guardar os resultados.

Para rodar localmente, com Python instalado, clone o repositório e execute:

```powershell
py -m pip install -r requirements.txt jupyter
py -m jupyter notebook
```

O controle de timeout da bateria pesada usa processos com `fork` no Linux/Colab. No Windows, sem esse recurso, o limite é apenas indicativo.

## Dados reais

- [SPAmazon-QA.json](SPAmazon-QA.json): conjunto de perguntas e dados de referência.
- [dados/reais/dados_colab_publicacao.zip](dados/reais/dados_colab_publicacao.zip): embeddings e metadados exportados do meu TCC. Não é necessário ter o ChromaDB original para executar o notebook.
- [exportar_dados.py](exportar_dados.py): script usado na exportação dos dados.
- [requirements.txt](requirements.txt): bibliotecas utilizadas.

O SHA-256 do ZIP de dados reais é:

```text
cc852d73ff862e50d69a9f7920b3059122e593478ac45d78d19a10cc1f02e570
```

## Referências

- CORMEN, T. H. et al. *Algoritmos: teoria e prática*. 3. ed. Elsevier, 2012. Capítulos 6 e 9.
- BLUM, M. et al. *Time bounds for selection*. Journal of Computer and System Sciences, 1973.
- TORRES, Ana Clara Guerra. *AmazoniaExpert.IA: desenvolvimento de uma arquitetura RAG e criação de um conjunto de dados curado para avaliação de grandes modelos de linguagem no domínio da Amazônia*. TCC, Universidade Federal de Viçosa, 2026.
