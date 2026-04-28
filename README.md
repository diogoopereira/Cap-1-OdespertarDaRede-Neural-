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

Os notebooks foram desenvolvidos para execução no **Google Colab**.

1. Faça upload das pastas `train/`, `val/` e `test/` para o seu Google Drive no caminho `My Drive/dataset_yolo/`.
2. Abra o notebook desejado no [Google Colab](https://colab.research.google.com/) e execute as células sequencialmente.

### Entrega 1 — `DiogoPereira_rm568326__pbl_fase6.ipynb`
- Clona o YOLOv5 e instala dependências
- Treina o modelo com **30 épocas** e depois com **60 épocas**
- Exibe métricas comparativas (mAP, Precision, Recall, Box Loss)
- Executa detecção em imagens de teste inéditas

### Entrega 2 — `DiogoPereira_rm568326__pbl_fase6_entrega2.ipynb`
- Aplica a YOLO padrão (pré-treinada no COCO) sem fine-tuning
- Treina uma CNN do zero para classificação binária (maçã vs garrafa)
- Compara as três abordagens em precisão, tempo de treinamento e tempo de inferência
- Inclui avaliação crítica com tabela e gráficos comparativos

## 📋 Licença

<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1"><p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/"><a property="dct:title" rel="cc:attributionURL" href="https://github.com/agodoi/template">MODELO GIT FIAP</a> por <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="https://fiap.com.br">Fiap</a> está licenciado sobre <a href="http://creativecommons.org/licenses/by/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">Attribution 4.0 International</a>.</p>

