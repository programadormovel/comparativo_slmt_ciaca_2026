# Comparação de modelos de linguagem na tradução de glosas de Libras para português

A glosa `ele bravo` deixa em aberto o tempo verbal da frase em português. No teste deste estudo, quatro modelos escreveram **“Ele está muito bravo”**, como na referência do corpus. O mBART-50 usou o passado e escreveu **“Ele estava muito bravo”**. A pesquisa compara cinco modelos pré-treinados e examina escolhas como essa na tradução de glosas da Língua Brasileira de Sinais (Libras) para português brasileiro.

Este repositório reúne os notebooks do artigo em desenvolvimento para a **CIACA 2026**. Eles registram a preparação dos dados, o ajuste dos modelos, a geração das traduções e a avaliação. Os resultados abaixo seguem a versão v38 do manuscrito.

## Como o estudo tomou forma

Uma glosa é um rótulo escrito usado para representar um sinal. Uma sequência de glosas pode registrar a ordem dos sinais e algumas marcas gramaticais. Informações como expressão facial, uso do espaço e contexto discursivo podem ficar de fora. O estudo isola a etapa textual, chamada *Gloss2Text*, em que os modelos recebem glosas já transcritas e geram frases em português. [Müller et al. (2023)](https://aclanthology.org/2023.acl-short.60/)

O VLibrasBD reúne pares de frases em português e glosas de Libras. A pesquisa inverteu a direção desses pares para usar a glosa como entrada e a frase em português como referência. A experiência de De Martino e Christinele na direção português–glosa orientou a escolha do MarianMT inglês–espanhol como linha de base. [VLibrasBD v2](https://data.mendeley.com/datasets/ryj88ckjww/2) · [De Martino e Christinele (2024)](https://aclanthology.org/2024.propor-1.7/)

O fluxo do M2M100 foi adaptado ao PTT5-v2. A adaptação ao mBART-50 e ao MarianMT partiu do notebook do PTT5-v2. Cada modelo manteve seu tokenizador, com a inclusão de marcadores de glosa. Na revisão do artigo, a execução v45 passou a representar o SONAR-NLLB. Ela retomou o treino a partir de outro checkpoint, completou a geração de teste e preservou as 11.798 referências da v41 na mesma ordem.

O artigo pergunta qual configuração obteve o maior BLEU no teste (**QP1**) e o que as traduções revelam sobre a construção das frases e a preservação de sentido (**QP2**).

## Dos pares ao teste

A cópia do corpus usada no estudo tinha **127.349 pares**. Após normalizar glosas e referências e aplicar os filtros de caracteres e de comprimento (2 a 250 caracteres), restaram 118.026. A deduplicação dos pares completos levou aos **117.980 pares** da comparação.

| Partição | Pares | Proporção | Uso |
| --- | ---: | ---: | --- |
| Treino | 94.384 | 80% | Ajuste dos pesos |
| Validação | 11.798 | 10% | Acompanhamento da perda e seleção do checkpoint |
| Teste | 11.798 | 10% | Geração e avaliação das traduções |

A divisão usa semente `42` e é estratificada pela coluna `is_government_source`, que indica a origem governamental da frase. Os notebooks verificam que cada par completo de glosa e referência aparece em uma única partição. A preparação usa normalização Unicode NFKC e converte marcas como `[INTERROGAÇÃO]` no token `<interrogacao>`. O ajuste usa AdamW, com parada antecipada baseada na perda de validação.

## Notebooks e resultados

Os valores de teste são os da Tabela 1 do manuscrito. O BLEU foi recalculado a partir dos CSVs das execuções com o SacreBLEU 2.6.0, tokenização `13a` e uma referência por tradução. A coluna bruta já incorpora a remoção do marcador técnico `__pt__`. O pós-processamento também ajusta espaços, capitalização e pontuação. [SacreBLEU 2.6.0](https://github.com/mjpost/sacrebleu/tree/v2.6.0)

| Modelo | Modelo-base no Hugging Face | BLEU bruto | BLEU pós-processado | Notebook |
| --- | --- | ---: | ---: | --- |
| PTT5-v2 | `unicamp-dl/ptt5-v2-base` | 43,14 | **43,13** | [v42](tradutor_T5_adamw_mmt_40_ep_evaluated_gloss_portuguese_v42.ipynb) |
| SONAR-NLLB | `mtmlt/sonar-nllb-200-1.3B` | 41,23 | 41,22 | [v45](tradutor_SONAR_NLLB_adamw_mmt_40_ep_evaluated_gloss_portuguese_v45.ipynb) |
| mBART-50 | `facebook/mbart-large-50` | 39,92 | 39,92 | [v43](tradutor_mBart_adamw_mmt_40_ep_evaluated_gloss_portuguese_v43.ipynb) |
| M2M100 | `facebook/m2m100_418M` | 37,86 | 37,85 | [v40](tradutor_M2M100_adamw_mmt_50_ep_evaluated_gloss_portuguese_v40.ipynb) |
| MarianMT | `Helsinki-NLP/opus-mt-en-es` | 34,30 | 34,29 | [v44](tradutor_MarianMT_adamw_mmt_40_ep_evaluated_gloss_portuguese_v44.ipynb) |

O PTT5-v2 obteve o maior BLEU de teste. Depois do pós-processamento, a diferença para o SONAR-NLLB foi de **1,91 ponto**, com intervalo de confiança de 95% de **1,51 a 2,31** em 10.000 reamostragens pareadas do teste. O intervalo descreve a variação entre amostras do teste com os pesos fixos. Cada configuração teve uma execução avaliada, com hiperparâmetros e trajetórias de treino próprios.

O BLEU mede a sobreposição de sequências de palavras com a referência. A inspeção dos exemplos mostra outras diferenças. Diante de `confiar mim <ponto>`, o M2M100 trocou o imperativo da referência (“Apenas confie em mim”) pelo indicativo e introduziu um sujeito explícito (“Eles confiaram em mim”). Os outros quatro omitiram “apenas”. O manuscrito propõe uma avaliação futura de fluência e preservação de sentido por pessoas com domínio de Libras e português.

## Como consultar e executar

**Consultar os experimentos.** Abra um dos notebooks da tabela e procure pelas etapas de divisão do conjunto, treinamento, geração e avaliação. As saídas salvas incluem as contagens das partições e o BLEU de teste, que podem ser consultados no GitHub.

**Refazer a preparação dos dados.** Abra uma cópia do notebook no Colab, monte o Google Drive e ajuste `csv_path` nas células de carregamento. As colunas usadas são `libras-gloss`, `pt-br` e `is_government_source`. Os notebooks esperam `pt_br2libras_gloss.csv` em Latin-1, separado por ponto e vírgula.

Para usar a edição pública, distribuída sob CC BY-SA 4.0, ajuste a leitura para UTF-8 e vírgula. Com a mesma preparação, essa edição produziu **117.879 pares** após a deduplicação e **11.788** no teste. A reprodução das partições da tabela requer a cópia usada no estudo, cujo SHA-256 é `30ac98ebc310a3ffa797923efd748426e32cb7f45acc1dd926b6e747f46ae754`. [Baixar o VLibrasBD v2 no Mendeley Data](https://data.mendeley.com/datasets/ryj88ckjww/2)

**Treinar e gerar traduções.** Use um ambiente Colab com GPU CUDA compatível com BF16 e execute a instalação das dependências no início do notebook. Configure as pastas de checkpoints e de exportação no seu Drive. Use uma pasta de checkpoints vazia para iniciar o ajuste a partir dos pesos do modelo-base. Para retomar, aponte para a pasta da execução correspondente. Se for gerar traduções em uma nova sessão, carregue o modelo ajustado e seu tokenizador salvos em `modelo_final`. Na v40, a configuração avaliada usa `facebook/m2m100_418M`, definido na etapa de treinamento.

**Conferir o BLEU de uma execução.** A exportação de teste `resultados_sacrebleu.csv` contém `referencia`, `predicao_bruta` e `predicao_pos_processada`. Com o CSV original e `sacrebleu==2.6.0`, execute o trecho abaixo em Python para conferir o BLEU de corpus nas duas colunas. Os CSVs das execuções e os pesos ajustados ficam fora do Git.

```python
import csv

from sacrebleu.metrics import BLEU

with open("resultados_sacrebleu.csv", encoding="utf-8-sig", newline="") as arquivo:
    linhas = list(csv.DictReader(arquivo))

referencias = [linha["referencia"].strip() for linha in linhas]
brutas = [linha["predicao_bruta"].replace("__pt__", "").strip() for linha in linhas]
pos_processadas = [linha["predicao_pos_processada"].strip() for linha in linhas]

metrica = BLEU(tokenize="13a", lowercase=False, smooth_method="exp", effective_order=False)
print("BLEU bruto", metrica.corpus_score(brutas, [referencias]).score)
print("BLEU pós-processado", metrica.corpus_score(pos_processadas, [referencias]).score)
print(metrica.get_signature())
```

A assinatura registrada no artigo é `nrefs:1|case:mixed|eff:no|tok:13a|smooth:exp|version:2.6.0`.

## Autoria e contexto

O artigo é de Adriano Domingues, Vagner Luiz Gava, Angelina da Silva Inacio, Fabio Rogerio Lins Pereira de Souza e Felipe Augusto Frazão Kleine, do Mestrado Profissional em Computação Aplicada do Instituto de Pesquisas Tecnológicas do Estado de São Paulo (IPT).

O estudo integra as atividades do Centro de Ciência para o Desenvolvimento em Tecnologia Assistiva e Acessibilidade (CCD-TAAL). O trabalho contou com o apoio do IPT, da FAPESP (processo 2024/00914-7) e da bolsa de produtividade do CNPq concedida a Vagner Luiz Gava (314608/2026-5).
