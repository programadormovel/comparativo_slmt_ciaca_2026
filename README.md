# Comparação de modelos de linguagem na tradução de glosas de Libras para português

**Adriano Domingues, Vagner Luiz Gava, Angelina da Silva Inacio, Fabio Rogerio Lins Pereira de Souza e Felipe Augusto Frazão Kleine**

Mestrado Profissional em Computação Aplicada, Instituto de Pesquisas Tecnológicas do Estado de São Paulo (IPT)

Este documento é a versão ampliada para o repositório do artigo homônimo da **CIACA 2026**, com base no manuscrito final local **v40.1**. As tabelas incluem os hiperparâmetros, o histórico de ajuste e os resultados dos cinco notebooks. O BLEU de teste e as comparações pareadas foram conferidos a partir das exportações originais. A seção de reprodução localiza, em cada notebook, as células que registram o procedimento e os resultados.

## Resumo

O estudo investiga a tradução de glosas da Língua Brasileira de Sinais (Libras) para frases em português brasileiro. Glosas são rótulos escritos que representam sinais e podem registrar informações gramaticais. Cinco modelos pré-treinados foram ajustados com pares do VLibrasBD. Depois da preparação, ficaram 117.980 pares, dos quais 11.798 foram reservados para teste. O PTT5-v2 obteve o maior BLEU pós-processado de teste, **43,13**, seguido pelo SONAR-NLLB, com **41,22**. A diferença foi de 1,91 ponto, com intervalo de confiança de 95% de 1,51 a 2,31 para as traduções já geradas. Os exemplos revelam diferenças de tempo verbal, de papéis na ação e de informação expressa na tradução. O experimento oferece uma referência para comparar configurações de tradução textual no mesmo corpus.

**Palavras-chave** — Tradução automática, Libras, glosas, Transformers, aprendizagem por transferência, SacreBLEU.

## Sumário

- [1. Introdução](#1-introdução)
- [2. Fundamentação e trabalhos relacionados](#2-fundamentação-e-trabalhos-relacionados)
- [3. Materiais e métodos](#3-materiais-e-métodos)
- [4. Resultados](#4-resultados)
- [5. Discussão e conclusão](#5-discussão-e-conclusão)
- [6. Reprodução e conferência](#6-reprodução-e-conferência)
- [Agradecimentos e referências](#agradecimentos-e-referências)

## 1. Introdução

A Libras usa movimentos, localização no espaço, expressões faciais e outros recursos para estabelecer relações entre os elementos de um enunciado. No português escrito, parte dessas relações aparece na ordem das palavras, nas flexões e em elementos como artigos, pronomes e preposições. A glosa registra por escrito uma seleção da informação expressa em Libras. Quando o registro omite contexto ou marcas do sinal, a frase em português pode admitir mais de uma interpretação. [Müller et al. (2023)](https://aclanthology.org/2023.acl-short.60/)

O experimento avalia a etapa chamada *Gloss2Text*, que recebe uma sequência de glosas já transcritas e gera uma frase em português. Seu escopo é textual. O VLibrasBD fornece pares alinhados de português e glosas, originalmente apresentados na direção português–glosa. O estudo inverteu a direção de uso desses pares para colocar a glosa na entrada e a frase original em português como referência de saída. [Publicação do VLibrasBD v2](https://data.mendeley.com/datasets/ryj88ckjww/2)

O artigo formulou duas questões de pesquisa.

1. **QP1.** Qual configuração obteve o maior BLEU no conjunto de teste?
2. **QP2.** O que os exemplos revelam sobre a construção de frases em português e a preservação de sentido?

## 2. Fundamentação e trabalhos relacionados

### Glosas e corpus paralelo

Um **corpus paralelo** reúne textos alinhados em pares. Neste estudo, cada par contém uma sequência de glosas e a frase em português associada a ela. A frase em português é a **referência** usada no treinamento e na avaliação. O corpus inclui fontes governamentais e não governamentais. Uma glosa pode corresponder a mais de uma formulação em português, e o experimento avalia cada saída contra uma referência por item. [VLibrasBD v2](https://data.mendeley.com/datasets/ryj88ckjww/2) · [Müller et al. (2023)](https://aclanthology.org/2023.acl-short.60/)

### De texto a texto com Transformers

Os modelos usam uma arquitetura com **codificador** (*encoder*) e **decodificador** (*decoder*). O tokenizador converte o texto em unidades chamadas **tokens**, que podem ser palavras, partes de palavras ou marcadores como `<interrogacao>`. Cada unidade recebe um identificador associado a um vetor numérico, o *embedding*. O codificador usa esses vetores e informação sobre a posição dos tokens para representar a glosa de entrada. [Vaswani et al. (2017)](https://arxiv.org/abs/1706.03762) · [Kudo e Richardson (2018)](https://aclanthology.org/D18-2012/)

Na **autoatenção** do codificador, cada token é representado considerando os demais tokens da sequência. Na geração, o decodificador combina o texto produzido até aquele ponto com a representação da entrada por meio da **atenção cruzada**. A cada passo, o modelo atribui pontuações às continuações possíveis. Durante o ajuste, as previsões são comparadas com os tokens de referência para atualizar os parâmetros aprendidos. [Vaswani et al. (2017)](https://arxiv.org/abs/1706.03762)

A **aprendizagem por transferência** parte dos pesos de um modelo treinado anteriormente e os ajusta com os pares glosa–português. Os cinco pontos de partida têm histórias de pré-treinamento diferentes. O PTT5-v2 continuou o pré-treinamento do T5 com dados em português. O M2M100 foi desenvolvido para tradução multilíngue, e o mBART-50 foi pré-treinado para reconstruir textos alterados em vários idiomas. A escolha do MarianMT inglês–espanhol teve como precedente o trabalho de De Martino e Christinele, que investigou a direção português–glosa. [Raffel et al. (2020)](https://jmlr.org/papers/v21/20-074.html) · [Piau et al. (2024)](https://arxiv.org/abs/2406.10806) · [Fan et al. (2021)](https://www.jmlr.org/papers/v22/20-1307.html) · [Tang et al. (2021)](https://aclanthology.org/2021.findings-acl.304/) · [De Martino e Christinele (2024)](https://aclanthology.org/2024.propor-1.7/)

### Revisão da literatura no artigo

O manuscrito v40.1 registra, nas seções 2.4 e 2.5, uma busca estruturada de trabalhos de 2021 a 2026 na Web of Science Core Collection, na Scopus e na IEEE Xplore. Os termos cobriram línguas de sinais, tradução, glosas e métodos neurais. Das 766 entradas iniciais, 553 vieram da Web of Science, 140 da Scopus e 73 da IEEE Xplore. A equipe identificou 313 duplicatas e excluiu 358 registros na triagem, chegando a 95 para a etapa seguinte. A seleção final reuniu 13 trabalhos da busca e quatro de outras fontes. A revisão orientou a escolha do corpus, o tratamento de marcadores e a análise das traduções.

A documentação do VLibrasBD fundamentou a escolha dos pares e o tratamento de suas marcas. Trabalhos de tradução de glosas em outros corpora ajudaram a formular o problema da ambiguidade. Por exemplo, Fayyazsanavi et al. estudaram maneiras de considerar múltiplas formulações plausíveis no treinamento com o PHOENIX Weather 2014T. Neste experimento, a ambiguidade é investigada pela inspeção das traduções do VLibrasBD. [Lima et al. (2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12341731/) · [Fayyazsanavi et al. (2024)](https://aclanthology.org/2024.findings-emnlp.947/)

## 3. Materiais e métodos

O artigo adota a *Design Science Research*, abordagem que organiza a pesquisa em torno da construção e avaliação de um artefato. O artefato deste estudo é o fluxo em Python que prepara os dados, ajusta os modelos e avalia a geração em português. A implementação usa PyTorch, Transformers, Datasets e Evaluate. A comparação mantém as partições comuns e vincula cada tradução à referência do mesmo item. [Peffers et al. (2007)](https://doi.org/10.2753/MIS0742-1222240302)

```mermaid
flowchart TD
    A["Pares de glosa e referência"] --> B["Normalização, filtros e deduplicação"]
    B --> C["Treino"]
    B --> D["Validação"]
    B --> E["Teste reservado"]
    C --> F["Ajuste dos pesos"]
    F --> G["Seleção do checkpoint"]
    D --> G
    G --> H["Geração e pós-processamento"]
    E --> H
    H --> I["Exportação das traduções e das referências"]
    I --> J["BLEU e análise de exemplos"]
```

### 3.1 Dados e preparação

A cópia usada no estudo tinha 127.349 registros. Os notebooks usaram `libras-gloss` como entrada, `pt-br` como referência e `is_government_source` como indicador de origem governamental. A coluna de tradução em inglês do corpus ficou fora das entradas e dos alvos.

1. Foram selecionadas as três colunas do experimento, removidas as linhas com campos ausentes e eliminadas as duplicatas nessas colunas.
2. As glosas e as referências foram normalizadas com **Unicode NFKC**, que uniformiza representações de caracteres equivalentes por compatibilidade. As glosas passaram para minúsculas. O código mapeou, entre outras marcas, `[INTERROGAÇÃO]` para `<interrogacao>`, `[PONTO]` para `<ponto>` e `(+)` para `<superlativo>`. Nas referências, removeu `__pt__` quando presente, tratou grafias como `(s)` e ajustou espaços e pontuação. [Unicode Standard Annex #15](https://www.unicode.org/reports/tr15/tr15-58.html#Normalization_Forms)
3. O filtro manteve entradas e referências de **2 a 250 caracteres**, com caracteres admitidos pela regra do notebook. Restaram 118.026 pares.
4. A remoção de 46 ocorrências repetidas do par completo, glosa normalizada e referência normalizada, deixou **117.980 pares**.

A divisão foi **estratificada pela origem governamental**. Isso significa que o sorteio procurou manter a proporção dessa categoria em treino, validação e teste. A primeira chamada a `train_test_split` reservou 20% dos pares. A segunda dividiu essa reserva em duas partes iguais. Em ambas, `random_state=42` fixou o **valor inicial do gerador de números pseudoaleatórios**, também chamado *semente*. O valor 42 serve apenas para repetir o sorteio com os mesmos dados, na mesma ordem e sob a mesma implementação.

| Partição | Pares | Proporção | De origem governamental | Finalidade |
| --- | ---: | ---: | ---: | --- |
| Treino | 94.384 | 80% | 39.810 | Atualizar os pesos do modelo |
| Validação | 11.798 | 10% | 4.976 | Acompanhar a perda e selecionar o checkpoint para uso final |
| Teste | 11.798 | 10% | 4.976 | Medir o desempenho das traduções geradas ao final |

A reconstrução local produziu as mesmas partições ordenadas nos cinco notebooks. As verificações de interseção encontraram zero **pares completos idênticos** em partições diferentes. Ao comparar somente o texto normalizado da glosa, havia **1.408 formas distintas em comum** entre treino e teste. Como os pares completos foram deduplicados, nesses casos as referências associadas variam. A unidade da divisão foi o par glosa–referência.

### 3.2 Modelos e tokenização

| Notebook | Modelo-base usado no ajuste | Parâmetros no início do ajuste | Tokenizador | Entrada ou configuração de idioma |
| --- | --- | ---: | --- | --- |
| [PTT5-v2 v42](tradutor_T5_adamw_mmt_40_ep_evaluated_gloss_portuguese_v42.ipynb) | `unicamp-dl/ptt5-v2-base` | 222.903.552 | `T5Tokenizer` | Prefixo textual de tradução |
| [SONAR-NLLB v45](tradutor_SONAR_NLLB_adamw_mmt_40_ep_evaluated_gloss_portuguese_v45.ipynb) | `mtmlt/sonar-nllb-200-1.3B` | 1.370.664.960 | `AutoTokenizer` | `por_Latn` na origem e no destino |
| [mBART-50 v43](tradutor_mBart_adamw_mmt_40_ep_evaluated_gloss_portuguese_v43.ipynb) | `facebook/mbart-large-50` | 610.880.512 | `MBartTokenizerFast` | Prefixo textual de tradução |
| [M2M100 v40](tradutor_M2M100_adamw_mmt_50_ep_evaluated_gloss_portuguese_v40.ipynb) | `facebook/m2m100_418M` | 483.926.016 | `M2M100Tokenizer` | `pt` na origem e no destino |
| [MarianMT v44](tradutor_MarianMT_adamw_mmt_40_ep_evaluated_gloss_portuguese_v44.ipynb) | `Helsinki-NLP/opus-mt-en-es` | 77.957.632 | `MarianTokenizer` | Prefixo textual de tradução |

Cada notebook preservou o tokenizador do modelo correspondente e cadastrou **28 marcadores de glosa** como tokens especiais. As matrizes de *embeddings* foram redimensionadas para acomodar o vocabulário após a inclusão dos marcadores. As contagens na tabela são as registradas pela célula de configuração do treinamento, após esse redimensionamento. A v40 também contém células exploratórias do M2M100 de 1,2 bilhão de parâmetros. A configuração que gerou o resultado da tabela é a da célula 30, com `facebook/m2m100_418M`.

PTT5-v2, mBART-50 e MarianMT acrescentam à glosa o prefixo literal `traduzir libras para portugues: `. M2M100 e SONAR-NLLB usam os códigos de idioma dos respectivos tokenizadores. Em todos os casos, a origem e o alvo são truncados a **128 tokens cada** na preparação do modelo. Para formar lotes, as sequências mais curtas recebem preenchimento, e a máscara de atenção identifica quais posições contêm tokens da sequência. A contagem em tokens depende do tokenizador e é distinta do filtro de 250 caracteres aplicado antes dessa etapa.

### 3.3 Hiperparâmetros e seleção do modelo

**Pesos** são valores aprendidos pelo modelo. **Hiperparâmetros** são valores definidos para conduzir o ajuste, como a taxa de aprendizagem e o tamanho do lote. A **taxa de aprendizagem** regula a magnitude das atualizações. O **aquecimento** (*warmup*) faz a taxa subir gradualmente no começo da programação do treino. Um **lote** é o grupo de exemplos processado de uma vez. A **acumulação de gradientes** reúne a contribuição de mais de um lote antes de atualizar os pesos. As cinco configurações usaram um lote efetivo nominal de 32 exemplos por dispositivo.

| Notebook | Taxa de aprendizagem | Lote de treino por dispositivo | Lote de validação por dispositivo | Acumulação | Aquecimento (passos) | Épocas sem melhora para parar | Limite de épocas |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| PTT5-v2 v42 | 0,00003 | 16 | 16 | 2 | 500 | 3 | 40 |
| SONAR-NLLB v45 | 0,00003 | 16 | 16 | 2 | 500 | 3 | 40 |
| mBART-50 v43 | 0,00001 | 16 | 16 | 2 | 500 | 3 | 40 |
| M2M100 v40 | 0,00003 | 32 | 32 | 1 | 1.000 | 4 | 50 |
| MarianMT v44 | 0,00001 | 16 | 16 | 2 | 500 | 3 | 40 |

O ajuste foi integral, com atualização dos pesos de todo o modelo. As cinco configurações usaram o otimizador **AdamW** na implementação fusionada do PyTorch (`adamw_torch_fused`), com decaimento de pesos de 0,1 e limite de 1,0 para a norma do gradiente. O primeiro valor controla uma forma de regularização. O segundo limita a magnitude do gradiente usado em cada atualização. O cálculo em **BF16** usa um formato numérico de 16 bits para reduzir o uso de memória. M2M100 e SONAR-NLLB também receberam explicitamente `dropout=0.30` e `attention_dropout=0.10` na configuração de ajuste. *Dropout* desativa aleatoriamente parte das ativações durante o treinamento como forma de regularização.

Uma **época** é uma passagem pelo conjunto de treino. Um **passo** corresponde a uma atualização dos pesos. O treinador (`Seq2SeqTrainer`) calcula a **perda de validação** (`eval_loss`) a cada época. A perda resume o erro do modelo ao prever os tokens de referência, com valores menores indicando previsões mais próximas das referências segundo a função de treinamento. Ao fim de cada época, o treinador salva um **checkpoint**, um registro que permite recuperar os pesos e o progresso do treino. O código carrega ao final o checkpoint de menor perda de validação. A regra de **parada antecipada** encerra o ajuste depois do número configurado de avaliações consecutivas sem melhora.

Os notebooks buscam o último checkpoint na pasta em `output_dir`. Quando encontram um, retomam a execução desse estado. Ao terminar, exportam os pesos selecionados e o tokenizador em `modelo_final`. O código de treino limita a retenção a três checkpoints na v40 e dois nas demais. Os números de época abaixo distinguem o limite configurado do progresso exibido nas saídas.

### 3.4 Geração e avaliação

A geração de teste processou até **128 glosas por lote** e até **128 novos tokens por saída**. A **busca em feixe** (*beam search*) mantém as continuações mais bem pontuadas e as expande a cada passo. A configuração de geração associada ao treinador usa três candidatos. As células de geração usadas na avaliação usam **cinco**. Para M2M100 e SONAR-NLLB, a geração indica o código de destino português no início da sequência.

As referências exportadas são os alvos já tokenizados e depois convertidos de volta em texto, com remoção dos tokens especiais. Por isso, a frase de referência usada na métrica pode diferir da frase anterior à tokenização. O **pós-processamento** remove marcadores técnicos residuais, aplica NFKC, uniformiza espaços, põe a primeira letra em maiúscula e acrescenta pontuação final quando a regra prevê. Também pode excluir o marcador `<ligacao>` ou `&` e a palavra imediatamente seguinte. Para o BLEU bruto de teste do artigo, remove-se apenas o marcador técnico `__pt__` quando presente e aparam-se os espaços das extremidades.

**BLEU** (*Bilingual Evaluation Understudy*) compara as sequências de uma a quatro unidades da tradução com as da referência. O cálculo limita as contagens ao que aparece na referência e aplica uma penalidade quando o conjunto de saídas é curto em relação às referências. A pontuação é calculada sobre o corpus inteiro. Um resultado como 43,13 é uma pontuação em escala de 0 a 100. A métrica mede proximidade textual segundo suas regras. [Papineni et al. (2002)](https://aclanthology.org/P02-1040/)

O recálculo de teste usou **SacreBLEU 2.6.0**, com uma referência por item, distinção de maiúsculas e minúsculas, tokenizador `13a` e suavização exponencial. O tokenizador `13a` aplica a mesma regra de separação de palavras e pontuação às traduções e às referências para fins de avaliação. A assinatura registra as opções exatas usadas no recálculo. As células de validação dos notebooks também usam `13a`. A versão original do SacreBLEU usada nessas células ficou sem registro. [Post (2018)](https://aclanthology.org/W18-6319/) · [SacreBLEU 2.6.0](https://github.com/mjpost/sacrebleu/tree/v2.6.0)

```text
nrefs:1|case:mixed|eff:no|tok:13a|smooth:exp|version:2.6.0
```

### 3.5 Comparações pareadas

O artigo usa as traduções pós-processadas nas comparações estatísticas. Um **pareamento** associa traduções de modelos diferentes ao mesmo item. A ordem das linhas e a igualdade da referência serviram para conferir o alinhamento das exportações. Para PTT5-v2 e SONAR-NLLB, todas as 11.798 referências coincidiram na mesma ordem depois de aparar espaços nas extremidades.

O **intervalo de confiança por reamostragem pareada** foi obtido sorteando 10.000 amostras de itens de teste, cada uma do mesmo tamanho da partição analisada. O sorteio é com reposição, de modo que um item pode aparecer mais de uma vez. As mesmas posições sorteadas são aplicadas aos dois modelos do par. A diferença de BLEU de corpus é recalculada em cada amostra, e seus percentis 2,5 e 97,5 delimitam o intervalo. [Koehn (2004)](https://aclanthology.org/W04-3250/)

Nos dez contrastes entre os cinco modelos, o teste de **randomização pareada bilateral** simulou 10.000 trocas de rótulos dos modelos, decididas item por item. O teste mede a frequência com que as trocas produzem uma diferença em valor absoluto tão grande quanto a observada. Os valores de `p` foram ajustados pelo procedimento de Holm para controlar a chance de um falso positivo no conjunto dos dez testes. A reamostragem usou o gerador PCG64 do NumPy com valor inicial 42. A randomização usou 43. São sorteios da etapa de análise, independentes da divisão do corpus. [Koehn (2004)](https://aclanthology.org/W04-3250/) · [Holm (1979)](https://www.jstor.org/stable/4615733)

## 4. Resultados

### 4.1 Trajetórias de treinamento e ambiente

| Notebook | Início da sessão registrada | Épocas exibidas | Época e passo finais | Menor perda de validação exibida | Perda de validação na época final |
| --- | --- | --- | --- | --- | ---: |
| PTT5-v2 v42 | Retomada de `checkpoint-85550` | 30 a 32 | 32 · 94.400 | 0,796679 (época 31) | 0,797284 |
| SONAR-NLLB v45 | Retomada de `checkpoint-23600` | 9 a 22 | 22 · 64.900 | 0,755196 (época 19) | 0,757424 |
| mBART-50 v43 | Retomada de `checkpoint-8850` | 1 a 6 | 6 · 17.700 | 0,792111 (época 3) | 0,817743 |
| M2M100 v40 | A partir do modelo-base | 1 a 9 | 9 · 26.550 | 0,812706 (época 5) | 0,831745 |
| MarianMT v44 | A partir do modelo-base | 1 a 29 | 29 · 85.550 | 0,785411 (época 26) | 0,787348 |

A menor perda exibida vem das linhas visíveis de cada saída. Na v42, a tabela mostra somente o trecho final do ajuste. Para a v45, `trainer_state.json` confirma que o checkpoint selecionado foi `checkpoint-56050`, da época 19, com perda de validação de aproximadamente 0,7552. O checkpoint da época 22 registrou a parada antecipada. A v45 é a execução do SONAR-NLLB usada no manuscrito final, em substituição à v41.

| Notebook | GPU no diagnóstico | Sessão de treino (h) | Célula de geração no teste (s) | Geração no teste (sentenças/s) |
| --- | --- | ---: | ---: | ---: |
| PTT5-v2 v42 | NVIDIA RTX PRO 6000 Blackwell Server Edition | 0,26 | 471,142 | 25,04 |
| SONAR-NLLB v45 | NVIDIA A100 de 80 GB | 5,68 | 446,619 | 26,42 |
| mBART-50 v43 | NVIDIA A100 de 80 GB | 1,50 | 304,799 | 38,71 |
| M2M100 v40 | NVIDIA A100 de 40 GB | 0,93 | 230,637 | 51,15 |
| MarianMT v44 | NVIDIA A100 de 80 GB | 3,67 | 193,197 | 61,07 |

As durações de treino e as taxas são as da Tabela 5 do manuscrito v40.1. Os tempos medem a execução das células no Colab. A sessão de treino inclui as validações e gravações periódicas e, nas retomadas, cobre parte da trajetória. A taxa divide as 11.798 sentenças pelo tempo da célula de geração, que inclui preparação de lotes, geração, decodificação e pós-processamento. As v42 a v45 registram PyTorch 2.14.1+cu130 e CUDA 13.0 no diagnóstico. A configuração exportada da v45 registra Transformers 5.22.1. Os nomes das GPUs vêm das saídas de diagnóstico. Algumas mensagens de configuração citam um equipamento diferente.

### 4.2 BLEU de teste e de validação

A tabela, ordenada pelo BLEU pós-processado de teste, corresponde à Tabela 4 do manuscrito. O teste foi conferido com SacreBLEU 2.6.0 nas cinco exportações de **11.798 linhas**. Os números de validação vêm das saídas dos notebooks para **11.798 pares**.

| Notebook | Teste bruto | Teste pós-processado | Validação bruta | Validação pós-processada |
| --- | ---: | ---: | ---: | ---: |
| PTT5-v2 v42 | 43,14 | **43,13** | 42,73 | **42,72** |
| SONAR-NLLB v45 | 41,23 | 41,22 | 41,20 | 41,20 |
| mBART-50 v43 | 39,92 | 39,92 | 39,37 | 39,37 |
| M2M100 v40 | 37,86 | 37,85 | 37,67 | 37,67 |
| MarianMT v44 | 34,30 | 34,29 | 34,09 | 34,09 |

O **PTT5-v2 obteve o maior BLEU** em teste e validação, com o SONAR-NLLB em segundo nas duas partições. Nos cinco resultados de teste, a diferença entre as versões bruta e pós-processada foi inferior a 0,01 ponto nos valores antes do arredondamento. Essa proximidade na pontuação agregada é compatível com alterações em traduções individuais.

### 4.3 Comparações no teste

Nas 11.798 posições comuns ao PTT5-v2 e ao SONAR-NLLB, a diferença pós-processada foi de **1,91 ponto de BLEU**, com **IC de 95% de 1,51 a 2,31**. Para a análise envolvendo os cinco modelos, a posição **6.406** foi excluída de todos os arquivos porque a referência exportada pelo MarianMT divergia nessa posição. A família de dez contrastes usa os **11.797 itens restantes**.

| Contraste em 11.797 itens | Diferença de BLEU | IC de 95% |
| --- | ---: | --- |
| PTT5-v2 − SONAR-NLLB | 1,90 | 1,49 a 2,30 |
| PTT5-v2 − mBART-50 | 3,20 | 2,80 a 3,60 |
| PTT5-v2 − M2M100 | 5,28 | 4,85 a 5,69 |
| PTT5-v2 − MarianMT | 8,83 | 8,39 a 9,28 |
| SONAR-NLLB − mBART-50 | 1,30 | 0,90 a 1,71 |
| SONAR-NLLB − M2M100 | 3,38 | 2,99 a 3,77 |
| SONAR-NLLB − MarianMT | 6,93 | 6,50 a 7,36 |
| mBART-50 − M2M100 | 2,08 | 1,68 a 2,48 |
| mBART-50 − MarianMT | 5,63 | 5,20 a 6,07 |
| M2M100 − MarianMT | 3,55 | 3,17 a 3,94 |

O valor de `p` ajustado por Holm foi aproximadamente **0,001** em todos os contrastes. Os intervalos da tabela são percentis por par. Eles descrevem a variação decorrente da reamostragem dos itens com os pesos dos modelos fixos. Estimar a variação introduzida pelo treinamento exigiria repetir o ajuste.

### 4.4 Métrica complementar registrada pelos notebooks

O manuscrito final responde à QP1 pelo BLEU. Os notebooks também exibem **chrF++**, uma métrica que combina sequências de caracteres e de palavras. Ela dá crédito a coincidências parciais dentro da palavra, além de considerar sequências de palavras. Os valores abaixo reproduzem as saídas dos notebooks e acrescentam contexto à comparação pelo BLEU. [Documentação do chrF++ no SacreBLEU](https://github.com/mjpost/sacrebleu/tree/v2.6.0#chrf--chrf)

| Notebook | chrF++ teste bruto | chrF++ teste pós-processado | chrF++ validação bruta | chrF++ validação pós-processada |
| --- | ---: | ---: | ---: | ---: |
| PTT5-v2 v42 | 69,50 | 69,50 | 69,10 | 69,10 |
| SONAR-NLLB v45 | 68,50 | 68,50 | 68,39 | 68,39 |
| mBART-50 v43 | 67,77 | 67,77 | 67,40 | 67,40 |
| M2M100 v40 | 66,69 | 66,68 | 66,42 | 66,42 |
| MarianMT v44 | 64,41 | 64,41 | 64,26 | 64,25 |

### 4.5 O que as traduções mostram

A tabela usa as posições dos CSVs de teste com numeração iniciada em 1. As glosas vêm da reconstrução da partição com os marcadores preservados. As traduções são as saídas pós-processadas dos CSVs.

| Posição | Glosa normalizada | Referência |
| ---: | --- | --- |
| 2 | `ele bravo <superlativo> <ponto>` | Ele está muito bravo. |
| 10 | `querer começar já <ponto>` | Quero que comece já. |
| 4.203 | `eu feliz <ponto>` | Eu também estou feliz. |
| 8.966 | `confiar mim <ponto>` | Apenas confie em mim. |

| Notebook | Posição 2 | Posição 10 | Posição 4.203 | Posição 8.966 |
| --- | --- | --- | --- | --- |
| PTT5-v2 v42 | Ele está muito bravo. | Eu quero começar já. | Estou feliz. | Confie em mim. |
| SONAR-NLLB v45 | Ele está muito bravo. | Quero começar já. | Estou feliz. | Confie em mim. |
| mBART-50 v43 | Ele estava muito bravo. | Quero começar já. | Eu estou feliz. | Confie em mim. |
| M2M100 v40 | Ele está muito bravo. | Quero começar já. | Eu estava feliz. | Eles confiaram em mim. |
| MarianMT v44 | Ele está muito bravo. | Quero começar já. | Estou feliz. | Confie em mim. |

- **Tempo verbal e intensidade, posição 2.** A demonstração do notebook exibe `ele bravo` porque a decodificação usa `skip_special_tokens=True`. A entrada preparada inclui `<superlativo>`, que oferece uma pista para “muito”. A escolha entre presente e passado continua em aberto na glosa. O mBART-50 escreveu “estava”, enquanto os demais acompanharam “está”, da referência.
- **Quem inicia a ação, posição 10.** Em “Quero começar já”, o sujeito de “começar” é quem fala. Em “Quero que comece já”, a ação de começar pode caber a outra pessoa, dependendo do contexto. O PTT5-v2 também explicitou o pronome “Eu”.
- **Informação de adição, posição 4.203.** As cinco traduções omitiram “também”, para o qual a glosa normalizada carece de um marcador explícito. A saída do M2M100 também mudou o tempo verbal para o passado.
- **Modo verbal e papel do sujeito, posição 8.966.** A referência faz um pedido. A saída do M2M100 relata uma ação no passado e introduz “Eles” como sujeito. As outras mantêm o imperativo e omitem “apenas”. A glosa fornece uma pista de quem recebe a confiança por meio de “mim”.

O artigo também usa o par de exemplos de treino “Em quem posso confiar?” e “Quem pode confiar?” para ilustrar uma diferença de papéis. No primeiro, a pergunta é sobre quem recebe a confiança. No segundo, é sobre quem confia. Os casos servem para identificar diferenças linguísticas a examinar com mais exemplos e julgamento humano.

## 5. Discussão e conclusão

Na QP1, o PTT5-v2 obteve a maior concordância com as referências pelo BLEU no teste. A conclusão se aplica às **configurações avaliadas no VLibrasBD**. Cada resultado combina modelo-base, tokenizador, representação da entrada, hiperparâmetros e trajetória de treino. O desenho do estudo permite comparar os resultados conjuntos dessas escolhas. Determinar o efeito isolado da arquitetura, do pré-treinamento ou da taxa de aprendizagem exigiria um experimento que variasse somente o fator investigado.

Na QP2, os exemplos mostram que os modelos conseguem completar frases em português e que as escolhas feitas na geração podem mudar a interpretação. O BLEU usa apenas a referência disponível para cada item. Um resultado agregado de proximidade textual deixa em aberto quais traduções preservam a intenção da glosa. A análise qualitativa do artigo é ilustrativa. Uma avaliação futura por pessoas com domínio de Libras e português poderia avaliar fluência e preservação de sentido em uma amostra de tamanho definido.

A ausência de pares completos idênticos entre partições permite avaliar combinações glosa–referência reservadas. As glosas compartilhadas entre treino e teste limitam o que se pode concluir sobre formas de entrada inéditas. A comparação de velocidade exigiria hardware e condições de geração iguais. A estabilidade da classificação entre novos treinamentos depende de execuções repetidas. Uma comparação com pesos inicializados aleatoriamente também permitiria estimar a contribuição do pré-treinamento nas condições do experimento.

## 6. Reprodução e conferência

### Identificar a cópia do corpus

A edição pública do VLibrasBD v2 está disponível no Mendeley Data sob CC BY-SA 4.0. Sua leitura usa UTF-8 com vírgula. A cópia histórica do projeto usa Latin-1 com ponto e vírgula. Os dois arquivos têm 127.349 registros de origem e geram partições diferentes com o mesmo código. O SHA-256 é uma impressão digital do conteúdo do arquivo para identificar cada cópia. [VLibrasBD v2 no Mendeley Data](https://data.mendeley.com/datasets/ryj88ckjww/2)

| Arquivo | Após limpeza | Após deduplicação do par | Treino | Validação | Teste |
| --- | ---: | ---: | ---: | ---: | ---: |
| Cópia histórica do projeto | 118.026 | 117.980 | 94.384 | 11.798 | 11.798 |
| Edição pública VLibrasBD v2 | 117.927 | 117.879 | 94.303 | 11.788 | 11.788 |

| Arquivo | SHA-256 |
| --- | --- |
| Cópia histórica do projeto | `30ac98ebc310a3ffa797923efd748426e32cb7f45acc1dd926b6e747f46ae754` |
| Edição pública VLibrasBD v2 | `de0f1ddf8368b7f343b07c00e5f122ac46193d1aea2c36b642e0805c5c73fcbf` |

A preparação pode ser repetida em CPU. As contagens e os pares ordenados foram conferidos com pandas 2.3.0 e scikit-learn 1.7.1, executando as células de preparação das duas cópias. Para refazer a divisão histórica, obtenha a cópia com o primeiro hash e mantenha a ordem do CSV. Para repetir o procedimento na edição pública, ajuste as duas leituras possíveis do notebook, incluindo a leitura usada quando `df` ainda não existe. Em ambos os casos, a coluna `is_government_source` deve estar presente.

### Consultar as células de cada notebook

A numeração começa em 1 e inclui células de texto Markdown. As duas primeiras colunas numéricas apontam para as etapas anteriores ao ajuste. A coluna de BLEU indica onde consultar os valores e a célula de exportação do CSV.

| Notebook | Carga, preparação e divisão | Tokenização | Configuração, treino e exportação do modelo | Geração e BLEU de teste | CSV de teste | BLEU de validação |
| --- | --- | --- | --- | --- | ---: | ---: |
| PTT5-v2 v42 | 7, 9, 11–12, 14 | 21–22, 24–26 | 31, 34, 36 | 45, 52–53 | 54 | 57 |
| SONAR-NLLB v45 | 6, 8, 10–11, 13 | 20–21, 23–25 | 30, 33, 35 | 44, 51–52 | 53 | 56 |
| mBART-50 v43 | 8, 10, 12–13, 15 | 22–23, 25–27 | 32, 35, 37 | 46, 53–54 | 55 | 58 |
| M2M100 v40 | 6, 8, 10–11, 13 | 20–21, 23–25 | 30, 33, 35 | 43, 50–51 | 52 | 55 |
| MarianMT v44 | 8, 10, 12–13, 15 | 22–23, 25–27 | 32, 35, 37 | 46, 53–54 | 55 | 58 |

A sequência de células final de cada notebook inclui análises auxiliares e exportação de amostras. Para conferir os resultados do artigo, use as células identificadas na tabela. Há saídas auxiliares que mencionam 12.735 amostras ou uma avaliação sem tokenização. Os resultados da comparação vêm do teste de 11.798 pares com o tokenizador `13a`.

### Executar um novo ajuste ou gerar com pesos salvos

1. Abra uma cópia do notebook no Colab com GPU compatível com CUDA e BF16. Execute as células de instalação de dependências e monte o Google Drive.
2. Defina `csv_path` para a cópia identificada acima e confira as contagens produzidas pela preparação. Na v40, carregue o tokenizador e o modelo da configuração `facebook/m2m100_418M` antes da tokenização e do treinamento.
3. Configure `output_dir` e os destinos de exportação. Uma pasta vazia inicia um novo ajuste a partir do modelo-base. Para retomar, use a pasta de checkpoints da execução correspondente.
4. Na mesma sessão, use o modelo ajustado carregado pelo treinador para a geração. Em outra sessão, carregue explicitamente o modelo e o tokenizador de `modelo_final` e confira os códigos de idioma nas v40 e v45. Células de demonstração de alguns notebooks podem carregar o modelo-base quando a variável `model` está ausente.
5. Execute a geração de teste completa, o pós-processamento e a exportação. Confira a contagem de linhas e conserve a ordem da partição para comparar as referências entre notebooks. Registre as versões instaladas, o checkpoint selecionado e a cópia do corpus usada.

O Git contém os notebooks e suas saídas salvas. Os pesos históricos, os estados de treino e as exportações CSV são artefatos externos ao repositório. A reprodução com os pesos históricos depende do acesso a esses arquivos.

### Identificar as exportações de teste

Cada execução gravou um `resultados_sacrebleu.csv` no diretório de avaliação da sua versão. Os valores abaixo identificam os arquivos usados para conferir a avaliação. Em PowerShell, o comando `Get-FileHash resultados_sacrebleu.csv -Algorithm SHA256` calcula o hash da cópia local.

| Notebook | SHA-256 da exportação de teste |
| --- | --- |
| PTT5-v2 v42 | `72b6e650d76255dc788269d046eb6cb25f4f8c0baf94e3a88a4b0468de2bec4a` |
| SONAR-NLLB v45 | `b8fa4cd166394f6513f6b8ff3333299e89a492913d717594431d2346652ff482` |
| mBART-50 v43 | `54b79bf01e6d8dc3ef2e2c81610e0221507db8ed3115919e35a670a75d16ed34` |
| M2M100 v40 | `573f9f37fa669dbb420fc4eb74bc748305eb440c98f95d831070c4cd85411474` |
| MarianMT v44 | `f6d679ec6ecfc8ffeedac811d2a84cc2802d53c2f640a43d36d986a878d5b3f1` |

### Recalcular o BLEU a partir de um CSV da execução

Instale `sacrebleu==2.6.0`. Execute o código abaixo em um diretório que contenha o `resultados_sacrebleu.csv` exportado pela célula indicada. Ele aplica o protocolo de teste do artigo às colunas `referencia`, `predicao_bruta` e `predicao_pos_processada`.

```python
import csv
from pathlib import Path

from sacrebleu.metrics import BLEU

arquivo = Path("resultados_sacrebleu.csv")
with arquivo.open(encoding="utf-8-sig", newline="") as entrada:
    linhas = list(csv.DictReader(entrada))

referencias = [linha["referencia"].strip() for linha in linhas]
brutas = [linha["predicao_bruta"].replace("__pt__", "").strip() for linha in linhas]
pos_processadas = [linha["predicao_pos_processada"].strip() for linha in linhas]

metrica = BLEU(tokenize="13a", lowercase=False, smooth_method="exp", effective_order=False)
print("Pares avaliados", len(linhas))
print("BLEU bruto", metrica.corpus_score(brutas, [referencias]).score)
print("BLEU pós-processado", metrica.corpus_score(pos_processadas, [referencias]).score)
print(metrica.get_signature())
```

## Agradecimentos e referências

O trabalho integra as atividades do Centro de Ciência para o Desenvolvimento em Tecnologia Assistiva e Acessibilidade (CCD-TAAL). O manuscrito registra o apoio do IPT, da Fundação de Amparo à Pesquisa do Estado de São Paulo (FAPESP, processo 2024/00914-7) e da bolsa de produtividade do Conselho Nacional de Desenvolvimento Científico e Tecnológico (CNPq) concedida a Vagner Luiz Gava (314608/2026-5). Os autores declaram ausência de conflitos de interesse no manuscrito.

A revisão deste documento usou a habilidade *Scientific Writing*, da biblioteca *Scientific Agent Skills*, para conferir a correspondência entre a documentação e as fontes primárias do experimento. [Kassis et al. (2026)](https://doi.org/10.48550/arXiv.2609.00065)

- Lima et al. (2025). Corpus bilíngue de português brasileiro e glosas de Libras. [Artigo do VLibrasBD](https://pmc.ncbi.nlm.nih.gov/articles/PMC12341731/) · [Conjunto de dados v2](https://data.mendeley.com/datasets/ryj88ckjww/2)
- Müller et al. (2023). Considerações sobre representação por glosas e avaliação de tradução em línguas de sinais. [ACL Anthology](https://aclanthology.org/2023.acl-short.60/)
- De Martino e Christinele (2024). Comparação de Transformers pré-treinados para traduzir português em glosas de Libras. [PROPOR](https://aclanthology.org/2024.propor-1.7/)
- Vaswani et al. (2017), Raffel et al. (2020), Fan et al. (2021) e Tang et al. (2021). Arquitetura Transformer e trabalhos de base dos modelos. [Transformer](https://arxiv.org/abs/1706.03762) · [T5](https://jmlr.org/papers/v21/20-074.html) · [M2M100](https://www.jmlr.org/papers/v22/20-1307.html) · [mBART-50](https://aclanthology.org/2021.findings-acl.304/)
- Piau, Lotufo e Nogueira (2024). Pré-treinamento continuado do T5 em português. [PTT5-v2](https://arxiv.org/abs/2406.10806)
- Papineni et al. (2002), Post (2018), Koehn (2004) e Holm (1979). Cálculo, registro e comparação das pontuações. [BLEU](https://aclanthology.org/P02-1040/) · [SacreBLEU](https://aclanthology.org/W18-6319/) · [Reamostragem pareada](https://aclanthology.org/W04-3250/) · [Ajuste de Holm](https://www.jstor.org/stable/4615733)
