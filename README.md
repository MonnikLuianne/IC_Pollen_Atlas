# Pollen AI Atlas × classificação de pólen por vistas (CPD1, POLEN23E e POLLEN73S)

Iniciação científica — Universidade Federal do Piauí (UFPI)
**Autora:** Monnik Luianne Oliveira Nascimento Veloso Barbosa · **Orientador:** Prof. Dr. Kelson Rômulo Teixeira Aires

Este repositório integra o **[Pollen AI Atlas](https://github.com/abiricz/pollen-ai-atlas-paper)** — um Vision Transformer (ViT-S/14, família DINOv2) ajustado com cerca de 1,5 milhão de grãos de pólen — ao pipeline de classificação por **vista equatorial e polar** de [Soares et al. (2025)](https://ieeexplore.ieee.org/document/10948458). A avaliação usa três bases: o **Cretan Pollen Dataset (CPD1)** e as bases brasileiras **POLEN23E** e **POLLEN73S**.

**Perguntas:**

1. Usar o Pollen AI Atlas melhora os resultados obtidos com a DenseNet201 de Soares et al.?
2. O pré-treino em pólen ajuda em relação ao mesmo ViT sem esse pré-treino (DINOv2 genérico)?
3. Quando o Atlas recebe o mesmo aumento de dados offline que a DenseNet201 recebeu (400 imagens por classe), o resultado muda?

![Metodologia](figuras/metodologia.png)

## Resultados

Acurácia (%) no teste, média ± desvio-padrão nos 10 folds de Soares et al. Comparações pelo teste de Wilcoxon pareado por fold (α = 0,05). "FT" = fine-tuning completo; "+ aumento 400" = aumento offline até 400 imagens de treino por classe, feito dentro de cada fold.

### CPD1 (4.025 imagens, 20 classes)

| Modelo | Vista equatorial | Vista polar |
|---|---|---|
| DenseNet201 (Soares et al.) | 98,94 ± 1,17 | 99,18 ± 0,79 |
| Atlas — linear probe | 96,44 ± 0,89 | 97,45 ± 1,14 |
| DINOv2 genérico — linear probe | 96,44 ± 1,42 | 97,92 ± 1,03 |
| **Atlas — FT** | **98,76 ± 0,85** | **99,38 ± 0,48** |
| DINOv2 genérico — FT | 98,33 ± 1,39 | 98,95 ± 0,97 |
| Atlas — FT + aumento 400 | 98,76 ± 0,56 | 99,22 ± 0,77 |
| DINOv2 genérico — FT + aumento 400 | 98,91 ± 0,63 | 99,01 ± 0,76 |

- **Linear probe × DenseNet201:** a DenseNet201 foi significativamente melhor nas duas vistas (p ≤ 0,004).
- **Atlas FT × DenseNet201:** sem diferença significativa (p = 0,59 na equatorial; p = 0,66 na polar), com menor desvio-padrão.
- **Atlas FT × DINOv2 FT:** Atlas +0,43 ponto nas duas vistas; significativo na polar (p = 0,031), não na equatorial (p = 0,46).
- **Aumento 400 no CPD1:** não mudou o resultado do Atlas (p = 0,91 na equatorial; p = 0,34 na polar) e manteve o empate com a DenseNet201 (p = 0,63 na equatorial; p = 1,00 na polar).

![CPD1: médias por vista](figuras/medias_por_vista.png)
![CPD1: fine-tuning por fold](figuras/finetuning_por_fold.png)
![CPD1: média ± desvio com aumento 400](figuras/cpd1_aumento400_media_desvio.png)
![CPD1: acurácia por fold com aumento 400](figuras/cpd1_aumento400_por_fold.png)
![CPD1: efeito do aumento](figuras/cpd1_efeito_aumento.png)

### POLEN23E (784 imagens, 23 classes)

| Modelo | Todas | Vista equatorial | Vista polar |
|---|---|---|---|
| DenseNet201 (Soares et al.) | 96,18 ± 1,69 | 95,86 ± 2,14 | 99,00 ± 3,16 |
| Atlas — FT | 94,77 ± 2,99 | 94,23 ± 3,14 | 99,23 ± 2,43 |
| DINOv2 genérico — FT | 94,90 ± 2,34 | 94,36 ± 2,45 | 99,23 ± 2,43 |
| **Atlas — FT + aumento 400** | **97,19 ± 1,44** | **96,97 ± 1,74** | 98,75 ± 3,95 |
| DINOv2 genérico — FT + aumento 400 | 96,69 ± 1,80 | 96,41 ± 2,18 | 99,23 ± 2,43 |

- **Sem aumento offline**, o Atlas ficou 1,41 ponto abaixo da DenseNet201, sem diferença significativa (p = 0,17).
- **Com aumento 400**, o Atlas passou a DenseNet201 em 1,02 ponto, também sem diferença significativa (p = 0,17).
- **O aumento offline melhorou o próprio Atlas** de forma significativa: +2,42 pontos no total (p = 0,023) e +2,74 na vista equatorial (p = 0,008).
- **Atlas × DINOv2 genérico:** sem diferença significativa em nenhuma comparação.
- A vista polar tem só 5 a 13 imagens por fold. Muitos folds dão 100% para todos os modelos, e o teste perde força.
- Seis imagens da classe *urochloa* foram renomeadas na base de Soares et al. e não puderam ser identificadas no ZIP. Elas foram excluídas dos dois lados da comparação (790 → 784 imagens).

![POLEN23E: média ± desvio](figuras/polen23e_media_desvio.png)
![POLEN23E: acurácia por fold](figuras/polen23e_por_fold.png)
![POLEN23E: efeito do aumento](figuras/polen23e_efeito_aumento.png)

### POLLEN73S (2.523 imagens, 73 classes)

| Modelo | Todas | Vista equatorial | Vista polar |
|---|---|---|---|
| DenseNet201 (Soares et al.) | 97,98 ± 1,13 | 97,91 ± 1,25 | 98,04 ± 3,21 |
| Atlas — FT | 97,19 ± 0,96 | 97,05 ± 1,07 | 97,52 ± 1,84 |
| DINOv2 genérico — FT | 97,07 ± 0,99 | 97,00 ± 1,25 | 97,22 ± 1,62 |
| Atlas — FT + aumento 400 | *em execução* | *em execução* | *em execução* |
| DINOv2 genérico — FT + aumento 400 | *em execução* | *em execução* | *em execução* |

- **Atlas FT × DenseNet201:** 0,79 ponto abaixo, sem diferença significativa (p = 0,24).
- **DINOv2 FT × DenseNet201:** 0,91 ponto abaixo, com diferença significativa (p = 0,047).
- **Atlas FT × DINOv2 FT:** sem diferença significativa (p = 0,75).

![POLLEN73S: média ± desvio](figuras/pollen73s_media_desvio.png)
![POLLEN73S: acurácia por fold](figuras/pollen73s_por_fold.png)

Os gráficos da POLLEN73S com aumento 400 entram quando a rodada terminar.

### Resumo

Com fine-tuning, o Atlas não teve diferença significativa em relação à DenseNet201 em nenhuma das bases avaliadas até agora. O aumento offline igual ao de Soares et al. melhorou o Atlas na POLEN23E, a menor base, e não alterou o resultado no CPD1. A vantagem do pré-treino em pólen sobre o DINOv2 genérico foi pequena e só significativa na vista polar do CPD1.

Relatório completo da primeira fase, só com o CPD1 (formato SBC): [`docs/relatorio_sbc.pdf`](docs/relatorio_sbc.pdf) · Guia visual didático: [`docs/guia_visual.pdf`](docs/guia_visual.pdf)

## Estrutura

```
FineTuning_Atlas_POLEN23E_executado.ipynb               FT do Atlas e do DINOv2 na POLEN23E, sem aumento offline
FineTuning_Atlas_POLEN73S_executado.ipynb               FT do Atlas e do DINOv2 na POLLEN73S, sem aumento offline
FineTuning_Atlas_Aumento400_CPD1_executado.ipynb        FT + aumento offline de 400 imagens por classe no CPD1
FineTuning_Atlas_Aumento400_POLEN23E_executado.ipynb    FT + aumento offline de 400 imagens por classe na POLEN23E
notebooks/
  Experimento1_Integracao_Atlas_v2_FoldsTese.ipynb      Experimento 1 no CPD1: ViT congelado + regressão logística (Atlas e DINOv2)
  Experimento2_FineTuning_Atlas (1).ipynb               Experimento 2 no CPD1: fine-tuning completo (Atlas) e controle (DINOv2)
dados/
  vistas_folds_julio_CPD1.csv                           fold (1–10) e vista de cada uma das 4.025 imagens do CPD1
  baseline_DenseNet201_tese_por_fold.xlsx               métricas por fold da DenseNet201 no CPD1 (referência)
resultados/
  linear_probe/acuracia_por_fold.csv                    Experimento 1 (acurácia)
  linear_probe/metricas_por_fold (1).csv                Experimento 1 (acurácia, precisão, recall, F1, kappa por vista)
  finetuning/metricas_por_fold.csv                      Experimento 2 e controle no CPD1
docs/                                                   relatório SBC e guia visual
figuras/                                                metodologia e gráficos de resultados de cada base
```

Os notebooks executados na raiz guardam as saídas de cada rodada, incluindo as tabelas de média ± desvio e os testes de Wilcoxon.

## Como reproduzir

**1. Preparar a base CPD1 (no PC, com o código de Soares et al.).** Clone [Pollen_classification_view](https://github.com/jczars/Pollen_classification_view), crie um ambiente Conda com Python 3.10.13 e rode, com `PYTHONPATH` apontando para a raiz do projeto:

```bash
python preprocess/rename_folders.py --path_data "BD/Cropped Pollen Grains/"
python preprocess/resize_img_bd.py --config preprocess/config_resize.yaml
python preprocess/split_aug_bd_k.py --config preprocess/config_origin_format.yaml
```

A base CPD1 está em <https://zenodo.org/records/4756361> (arquivo *Cropped Pollen Grains*). Os notebooks usam só as imagens originais da pasta `BD/CPD1_Cr_Rs_400/Test`; os folds e as vistas vêm de `dados/vistas_folds_julio_CPD1.csv`.

**2. Bases brasileiras.** Para a POLEN23E e a POLLEN73S, cada notebook precisa de três arquivos por base: o ZIP com as imagens (`POLEN23E.zip` ou `POLLEN73S.zip`), a tabela de folds e vistas (`vistas_folds_julio_<BASE>.csv`) e o resultado da DenseNet201 por fold (`baseline_DenseNet201_julio_<BASE>_por_fold.csv`). As tabelas foram montadas a partir dos resultados de Soares et al. no repositório [Pollen-Classification-CBAM](https://github.com/jczars/Pollen-Classification-CBAM).

**3. Baixar os pesos do Atlas:** `weights_vit_small_lvd_20250620_0312.pth`, disponível no [repositório do Pollen AI Atlas](https://github.com/abiricz/pollen-ai-atlas-paper) e no pacote de dados do Zenodo indicado lá.

**4. Rodar no Google Colab (GPU T4).** Coloque no Google Drive, em `IC_Polen/`, o ZIP da base, as tabelas e o arquivo `.pth`. Abra o notebook e ajuste só a célula de configuração (`BASE`, `MODELOS_FT`, `FOLDS` e, nos notebooks com aumento, `AUMENTO_POR_CLASSE`). Os resultados são salvos fold a fold no Drive, e o treino continua de onde parou se o Colab desconectar.

**Tempo.** Sem aumento offline, cada fold de fine-tuning leva de 3 a 7 minutos no CPD1. Com aumento de 400 imagens por classe, cada época fica cerca de 13 vezes maior: a POLEN23E leva de 3 a 5 horas para os dois modelos, e a POLLEN73S passa de 10 horas no Colab gratuito. Numa RTX 3080, a POLLEN73S com aumento leva cerca de 12 minutos por fold, ou 4 horas no total.

**Fora do Colab.** O mesmo código de treino pode rodar como script em máquina local (`python -u treinar_local.py <BASE> <IMAGENS_POR_CLASSE>`), com os caminhos ajustados no início do arquivo.

**Dependências.** No Colab, PyTorch e torchvision já vêm instalados; o restante está em `requirements.txt`. Em máquina local, instale o PyTorch compatível com o driver da GPU. A biblioteca `imgaug` é antiga e não funciona com o NumPy 2 sem um ajuste em `np.sctypes`, que os notebooks com aumento já fazem antes de importá-la.

## Notas técnicas

- **Folds e vistas de Soares et al.** A base com as vistas separadas não estava mais disponível, e gerar os folds de novo não reproduz a divisão original (a ordem dos arquivos muda entre Linux e Windows). Por isso, folds e vistas foram reconstruídos a partir de `results/phase3/CPD1_TEST_VIEW` do repositório [Pollen-Classification-CBAM](https://github.com/jczars/Pollen-Classification-CBAM), e o mesmo foi feito para a POLEN23E e a POLLEN73S.
- **Nomes de arquivo na POLLEN73S.** Em 33 classes, os arquivos foram renomeados em lote no padrão do Windows Explorer (`Figura10.TIF` → `planta (10).jpg`). Os notebooks refazem essa correspondência pela posição dos arquivos em ordem natural, e a regra foi conferida com as vistas de cada classe.
- **Aumento de dados.** Nos notebooks sem aumento offline, o aumento é feito durante o treino, com transformações equivalentes às de Soares et al. Nos notebooks `Aumento400`, o aumento é offline, com o mesmo código e os mesmos parâmetros de Soares et al. (biblioteca `imgaug`: desfoque gaussiano, contraste, brilho, rotação de ±25°, translação de ±20% e espelhamentos), até 400 imagens de treino por classe. Em ambos os casos, o aumento é feito **dentro de cada fold, só com as imagens de treino**: as imagens de teste nunca são aumentadas nem entram no treino.
- **Validação.** 10% do treino de cada fold é separado como validação **antes** do aumento, só com imagens originais, e usado para escolher a melhor época. No código de Soares et al., a validação saía da pasta já aumentada.
- **Imagens `aug_*` antigas do CPD1 não são usadas:** foram geradas a partir de outra divisão de folds e poderiam levar informação do teste para o treino.
- **Correção para Windows no código de Soares et al.** Em `models/split_BD_Views_k.py`, a função `copy_images` separava caminhos com `/`. Substituir:
  ```python
  folder = file_path.split('/')[-2]
  filename = file_path.split('/')[-1]
  ```
  por:
  ```python
  folder = os.path.basename(os.path.dirname(file_path))
  filename = os.path.basename(file_path)
  ```
- **Dependências no Windows para o pré-processamento.** `tensorflow-addons==0.23.0` não tem versão para Windows; bastam: `numpy==1.26.4 pandas==2.2.3 opencv-python==4.8.1.78 imageio==2.33.1 imgaug==0.4.0 tqdm==4.66.2 PyYAML==6.0.1 scikit-learn==1.4.0 matplotlib==3.8.0 seaborn==0.13.2 openpyxl==3.1.2`.

## Limitações

Uma execução por fold (uma semente); hiperparâmetros não otimizados; resultados da DenseNet201 reaproveitados dos repositórios de Soares et al., sem reexecução. Com 10 folds, "não significativo" indica ausência de evidência de diferença, e não equivalência comprovada. Na vista polar da POLEN23E, o número pequeno de imagens por fold reduz o poder do teste.

## Referências

- Soares, J. C. d. S., Aires, K. R. T., Bendini, J. d. N., Brandão, W. V. B. e Veras, R. d. M. S. (2025). Enhanced pollen classification via hybrid neural network with attention mechanism and view separation: an equatorial and polar approach. *IEEE Access*, 13:77365–77381.
- Biricz, A. et al. (2026). Million-scale multimodal pollen microscopy with expert-guided foundation models. *arXiv:2606.17809*.
- Tsiknakis, N. et al. (2022). Pollen grain classification based on ensemble transfer learning on the Cretan Pollen Dataset. *Plants*, 11(7):919.
- Astolfi, G. et al. (2020). POLLEN73S: an image dataset for pollen grains classification. *Ecological Informatics*, 60:101165.
- Sevillano, V. e Aznarte, J. L. (2018). Improving classification of pollen grain images of the POLEN23E dataset through three different applications of deep learning convolutional neural networks. *PLOS ONE*, 13(9):e0201807.
- Oquab, M. et al. (2024). DINOv2: Learning robust visual features without supervision. *Transactions on Machine Learning Research*.
