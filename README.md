# FIAP - Faculdade de Informática e Administração Paulista

![FIAP Logo](https://www.fiap.com.br/wp-content/themes/fiap2016/images/sharing/fiap.png)

<br>

# Visao Computacional com YOLOv5 - Deteccao de Macas e Garrafas

## Capitulo 1 - O Despertar da Rede Neural

### 👨‍🎓 Integrantes:
- Diogo Ferreira Pereira 
- André Victor Gonçalves Toledo 
- Johnathan da Cruz Gatt
- Laisa Cristina Capodifoglio Andrade
- Filipe Augusto Lima Silva

### 👩‍🏫 Professores:
**Tutor(a)**
- Sabrina Otoni

**Coordenador(a)**
- ANDRÉ GODOI CHIOVATO

## 📜 Descrição

O projeto explora diferentes abordagens de **visão computacional** para detecção e classificação de **maçãs** e **garrafas**, utilizando um dataset customizado com 80 imagens rotuladas no formato YOLO (via [MakeSense.ai](https://www.makesense.ai/)).

### Entrega 1 — YOLO Customizada
YOLOv5 fine-tuned no dataset customizado com duas simulações de treinamento (**30** e **60 épocas**) para comparar acurácia, erro e desempenho. Melhor resultado: mAP@0.5 = 80.76% com 60 épocas.

### Entrega 2 — Comparação de Abordagens
Comparação de três abordagens aplicadas ao mesmo dataset:

| Abordagem | Acurácia/mAP | Tempo Treinamento | Tempo Inferência |
|---|---|---|---|
| **YOLO Customizada** (fine-tuned) | mAP@0.5 = 80.76% | ~240s (GPU) | ~262ms/img |
| **YOLO Padrão** (COCO, sem fine-tuning) | 62.5% | 0s | ~3825ms/img |
| **CNN do Zero** (PyTorch) | 87.5% | 272s (CPU) | ~49.8ms/img |

Todo o projeto foi executado no **Google Colab**.


## 📁 Estrutura de pastas

```
├── DiogoPereira_rm568326__pbl_fase6.ipynb            # Notebook Entrega 1 (YOLO customizada)
├── DiogoPereira_rm568326__pbl_fase6_entrega2.ipynb   # Notebook Entrega 2 (YOLO padrao + CNN do zero)
├── train/
│   ├── images/   (32 maçãs + 32 garrafas = 64 imagens)
│   └── labels/   (anotações no formato YOLO)
├── val/
│   ├── images/   (4 maçãs + 4 garrafas = 8 imagens)
│   └── labels/
├── test/
│   ├── images/   (4 maçãs + 4 garrafas = 8 imagens)
│   └── labels/
└── README.md
```

## 🔧 Como executar o código

Os notebooks foram desenvolvidos para execução no **Google Colab**. Siga os passos abaixo:

### Pre-requisitos

1. Ter uma conta Google com acesso ao [Google Colab](https://colab.research.google.com/) e ao Google Drive.
2. Fazer upload das pastas `train/`, `val/` e `test/` (com suas subpastas `images/` e `labels/`) para o seu Google Drive, no caminho:
   ```
   My Drive/dataset_yolo/
   ├── train/
   │   ├── images/
   │   └── labels/
   ├── val/
   │   ├── images/
   │   └── labels/
   └── test/
       ├── images/
       └── labels/
   ```

### Entrega 1 — `DiogoPereira_rm568326__pbl_fase6.ipynb`

1. Abra o notebook no Google Colab.
2. Na primeira celula, autorize o acesso ao Google Drive (sera solicitado automaticamente).
3. Execute todas as celulas sequencialmente. O notebook ira:
   - Clonar o repositorio do YOLOv5 e instalar as dependencias (`torch`, `opencv`, `ultralytics`, etc.)
   - Criar o arquivo de configuracao `dataset.yaml` apontando para o dataset no Drive
   - Treinar o modelo YOLOv5s com **30 epocas** (Simulacao 1) e **60 epocas** (Simulacao 2)
   - Gerar graficos de metricas (mAP, Precision, Recall, Box Loss), matrizes de confusao e curvas F1/PR
   - Executar deteccao nas 8 imagens de teste ineditas e exibir os resultados com bounding boxes

### Entrega 2 — `DiogoPereira_rm568326__pbl_fase6_entrega2.ipynb`

1. Abra o notebook no Google Colab.
2. Autorize o acesso ao Google Drive e execute todas as celulas sequencialmente. O notebook ira:
   - **YOLO Padrao (COCO):** Aplicar o modelo YOLOv5s pre-treinado no dataset COCO (80 classes) diretamente nas imagens de teste, sem nenhum fine-tuning. Avalia se as classes `apple` e `bottle` do COCO sao suficientes para o nosso dominio
   - **CNN do Zero:** Construir e treinar uma rede neural convolucional (4 camadas convolucionais + classificador) do zero com PyTorch para classificacao binaria (maca vs garrafa). Inclui data augmentation, curvas de treinamento e matriz de confusao
   - **Comparacao Final:** Gerar tabela e graficos comparando as tres abordagens (YOLO customizada, YOLO padrao e CNN) em termos de:
     - Facilidade de uso/integracao
     - Precisao do modelo
     - Tempo de treinamento/customizacao
     - Tempo de inferencia (predicao)
   - **Avaliacao Critica:** Celulas markdown com analise detalhada dos resultados, pontos fortes e limitacoes de cada abordagem

## 📽️ Vídeos

   - Cap 1 - Parte 1 (https://youtu.be/sfgToSedXg8)
   - Cap 1 - Parte 2 (https://youtu.be/dKxYxkJNmts)
   - Ir Além (https://youtu.be/883T1icmTTo)

## 📋 Licença

<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1"><p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/"><a property="dct:title" rel="cc:attributionURL" href="https://github.com/agodoi/template">MODELO GIT FIAP</a> por <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="https://fiap.com.br">Fiap</a> está licenciado sobre <a href="http://creativecommons.org/licenses/by/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">Attribution 4.0 International</a>.</p>

