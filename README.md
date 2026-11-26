# Classificação de Imagens com Redes Neurais Convolucionais

## Sobre o projeto

Projeto desenvolvido em Python utilizando técnicas de Deep Learning e Redes Neurais Convolucionais (CNN) para classificação de imagens entre duas categorias: gatos e cachorros.

O objetivo é explorar o processamento de imagens e compreender como uma rede neural identifica características visuais e utiliza essas informações para realizar classificações.

O desenvolvimento foi realizado no Google Colab, com implementação, treinamento e avaliação de uma CNN construída do zero, sem utilização de modelos pré-treinados.

## Tecnologias utilizadas

- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- OpenCV
- Scikit-learn
- SciPy

## Desenvolvimento

O projeto foi dividido em etapas:

1. **Exploração dos dados:** carregamento das imagens, identificação das classes e análise das dimensões e características dos arquivos.
2. **Pré-processamento:** redimensionamento das imagens para 128 × 128 pixels e normalização dos valores RGB para o intervalo entre 0 e 1.
3. **Operação de convolução:** aplicação manual de um filtro 3 × 3 para detecção de bordas, permitindo visualizar como características são extraídas de uma imagem.
4. **Construção da CNN:** implementação de uma rede com três camadas convolucionais, funções de ativação ReLU, MaxPooling2D, GlobalAveragePooling2D e camadas densas.
5. **Treinamento:** configuração do otimizador Adam, função de perda Binary Crossentropy e treinamento por 20 épocas.
6. **Avaliação:** análise das previsões utilizando acurácia, precisão, recall, F1-score e matriz de confusão.

## Arquitetura do modelo

A rede neural foi construída utilizando a API Sequential do Keras, com três blocos convolucionais e uma camada de saída com ativação sigmoid.

As imagens são classificadas de acordo com a probabilidade estimada pelo modelo, utilizando 0,5 como limiar de decisão.

- Classe 0: Gatos
- Classe 1: Cachorros

## Resultados e análise

A avaliação considera um conjunto de teste separado dos dados utilizados durante o treinamento e a validação.

Além das métricas de classificação, o projeto apresenta gráficos das curvas de treinamento, matriz de confusão, exemplos de previsões e análise dos erros cometidos pelo modelo.

Na execução de referência, a acurácia registrada foi de 63,1% na validação, demonstrando o funcionamento do processo de aprendizado e também as limitações de uma arquitetura simples treinada com uma base de dados relativamente pequena.

## Objetivos de aprendizagem

- Compreender os fundamentos de Redes Neurais Convolucionais.
- Trabalhar com processamento e manipulação de imagens.
- Entender operações de convolução e extração de características.
- Implementar e treinar modelos de Deep Learning.
- Interpretar métricas de classificação e identificar erros.
- Analisar o comportamento de modelos durante as etapas de treinamento e validação.

## Execução

O notebook pode ser aberto e executado diretamente pelo Google Colab, sem necessidade de configuração de um ambiente Python local.

As células devem ser executadas em ordem para garantir a preparação dos dados, construção do modelo, treinamento e avaliação.
