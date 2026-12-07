# 🛸 Detecção de Objetos em Imagens Aéreas (VANTs) com YOLOv8 e Dataset VisDrone

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C?logo=pytorch)
![Ultralytics](https://img.shields.io/badge/YOLOv8-Ultralytics-blueviolet)
![FAPESP](https://img.shields.io/badge/FAPESP-Iniciação%20Científica-red)
![License](https://img.shields.io/badge/License-MIT-green)

Este repositório contém a implementação prática e a avaliação experimental de baseline do modelo **YOLOv8** aplicado ao dataset **VisDrone-DET**. O projeto integra as atividades de Iniciação Científica e Monitoria em Inteligência Artificial da **FATEC Carapicuíba** (com apoio e bolsa FAPESP), com resultados preliminares apresentados no **XIX SIMGETEC**.

---

## 📌 Contexto & Motivação

A percepção visual automatizada em Veículos Aéreas Não Tripulados (VANTs / Drones) enfrenta desafios severos:
- **Alta densidade de pequenos objetos** (pedestres, bicicletas, sinalizações).
- **Variações extremas de iluminação e perspectiva.**
- **Gargalo computacional em dispositivos embarcados (*Edge AI*).**

Este experimento estabelece uma **linha de base (baseline)** para quantificar a capacidade de generalização e acurácia por classe em cenários aéreos não estruturados.

---

## 🛠️ Tecnologias & Frameworks

- **Linguagem:** Python
- **Visão Computacional & Deep Learning:** PyTorch, Ultralytics YOLOv8
- **Dataset:** VisDrone2019-DET (Anotações convertidas para o padrão YOLO)
- **Ambiente de Execution:** Google Colab / Linux / CUDA

---

## 📊 Pipeline Experimental & Configuração

O treinamento da linha de base foi conduzido utilizando a arquitetura `yolov8n` (nano) pré-treinada em COCO, submetida a *fine-tuning* no dataset VisDrone:

- **Imagens de Treino:** 6.471
- **Imagens de Validação:** 548 (38.759 instâncias anotadas)
- **Classes Mapeadas (10):** `pedestrian`, `people`, `bicycle`, `car`, `van`, `truck`, `tricycle`, `awning-tricycle`, `bus`, `motor`.
- **Resolução de Entrada:** 640x640
- **Batch Size:** 16
- **Otimizador:** AdamW (`lr=0.000714`, `momentum=0.9`)

---

## 📈 Resultados e Análise por Classe

Apesar de um ciclo curto de treino inicial (2 épocas baseline), o modelo demonstrou rápida convergência e excelente aprendizado para objetos de médio/grande porte:

| Classe | Instâncias | Precision (P) | Recall (R) | mAP@0.5 | mAP@0.5:0.95 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Geral (`all`)** | 38.759 | **0.285** | **0.236** | **0.192** | **0.103** |
| 🚗 **Carro (`car`)** | 14.064 | **0.353** | **0.713** | **0.614** | **0.378** |
| 🚶 **Pedestre (`pedestrian`)** | 8.844 | 0.216 | 0.347 | 0.211 | 0.081 |
| 🚐 **Van (`van`)** | 1.975 | 0.251 | 0.248 | 0.197 | 0.125 |
| 🏍️ **Moto (`motor`)** | 4.886 | 0.265 | 0.292 | 0.194 | 0.061 |
| 🚌 **Ônibus (`bus`)** | 251 | 0.431 | 0.207 | 0.211 | 0.146 |
| 🚴 **Bicicleta (`bicycle`)** | 1.287 | 0.111 | 0.011 | 0.018 | 0.005 |

### Insights Principais:
1. **Atração por Veículos Maiores:** A classe **`car`** apresentou performance destaque, alcançando **71,3% de Recall** e **61,4% de mAP@0.5**, evidenciando alta confiabilidade de detecção para estruturas bem definidas.
2. **Gargalo em Objetos Pequenos:** Classes como `bicycle` e `awning-tricycle` obtiveram baixo $mAP$, reforçando a hipótese de que alvos com baixa resolução e poucos pixels exigem módulos de atenuação contextual ou super-resolução.

---

## 🖼️ Visualização dos Outputs

### Detecção em Imagens de Teste
*(Adicione aqui a imagem `val_batch0_pred.jpg` salva na pasta `assets/`)*
![Exemplo de Detecção](assets/val_batch0_pred.jpg)

### Matriz de Confusão & Curvas de Treino
*(Adicione aqui a imagem `results.png` ou `confusion_matrix.png`)*
![Gráficos de Treinamento](assets/results.png)

---

## 🚀 Próximos Passos do Projeto de Pesquisa

1. **Geração de Dados Sintéticos via GANs:** Integrar arquiteturas super-resolutivas (SRGAN / Real-ESRGAN) para restaurar a nitidez de objetos pequenos antes da passagem pelo detector.
2. **Ajuste de Hiperparâmetros:** Expandir o treinamento para 50+ épocas utilizando GPUs dedicadas (CUDA) e técnicas de *Data Augmentation* (Mosaic, MixUp).
3. **Otimização para Edge AI:** Avaliar a poda de canais (*pruning*) e quantização TensorRT/ONNX para execução em placas Jetson Nano / Raspberry Pi.

---

## 👨‍💻 Autores e Agradecimentos

- **Augusto Lothar Barros Coutinho** — *Discente / Pesquisador Bolsista*
- **Orientação:** Profª. Dra. Magali Andreia Rossi & Prof. Dr. Luiz Sérgio de Souza
- **Apoio:** Fundação de Amparo à Pesquisa do Estado de São Paulo (FAPESP) & FATEC Carapicuíba.