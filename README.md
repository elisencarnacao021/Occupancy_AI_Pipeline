# Occupancy AI Pipeline

## 1. Apresentação

**Curso:** Aperfeiçoar — Integração de IA com Dados | SENAI

**Projeto Avaliativo — Módulo Único**

Este projeto desenvolve um pipeline preditivo de Machine Learning
para identificar a ocupação de ambientes a partir de sensores IoT.

O objetivo é apoiar o estudo de soluções de automação predial
e eficiência energética, especialmente em sistemas de
climatização (HVAC) e iluminação.

## 2. Problema de negócio

O sistema procura classificar ambientes como:

- Occupancy = 0: ambiente desocupado.
- Occupancy = 1: ambiente ocupado.

Para isso, utiliza dados ambientais históricos e
algoritmos supervisionados de classificação.

## 3. Base de dados

**Fonte:** Occupancy Detection Dataset — UCI Machine
Learning Repository, em versão ajustada fornecida
para o projeto avaliativo.

**Arquivo:** `data/occupancy_completo.csv`

**Quantidade de registros:** 20.560.

**Variáveis originais:**

- Temperature: temperatura em graus Celsius.
- Humidity: umidade relativa do ar.
- Light: luminosidade em lux.
- CO2: concentração de dióxido de carbono.
- HumidityRatio: razão de umidade.
- Occupancy: variável-alvo binária.
- date: data e hora da medição.

**Variável criada:**

`indice_calor_umidade = Temperature * Humidity`

## 4. Tecnologias utilizadas

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Git e GitHub

## 5. Metodologia

### Fase 1 — Análise Exploratória

Inspeção das dimensões, tipos de dados e estatísticas
descritivas.

Construção de histogramas, gráfico das proporções
de Occupancy e mapa de correlação de Pearson.

### Fase 2 — Limpeza e Tratamento

Verificação de duplicatas, valores ausentes, assimetria
e possíveis outliers por meio de boxplots.

Não foram identificadas duplicatas completas nem
valores ausentes na base utilizada.

### Fase 3 — Feature Engineering

Criação da variável `indice_calor_umidade`,
combinando temperatura e umidade por multiplicação.

### Fase 4 — Divisão Treino/Teste

Divisão de 80% para treinamento e 20% para teste,
utilizando `stratify=y` e `random_state=42`.

- Treino: 16.448 registros.
- Teste: 4.112 registros.

### Fase 5 — Escalonamento

Aplicação de StandardScaler nas entradas do KNN.

O ajuste foi realizado nos dados de treino,
e os dados de teste foram transformados com
os parâmetros aprendidos no treino.

A Árvore de Decisão utilizou os dados sem escalonamento.

### Fase 6 — Hiperparâmetros

Foram avaliadas três configurações de KNN:

- K = 3
- K = 5
- K = 7

Também foram avaliadas três profundidades
da Árvore de Decisão:

- max_depth = 3
- max_depth = 5
- max_depth = None

As acurácias de treino e teste foram comparadas
para identificar sinais de overfitting.

### Fase 7 — Avaliação Final

Comparação dos melhores classificadores com base
na acurácia do conjunto de teste.

## 6. Resultados

| Modelo              | Configuração | Acurácia no teste |
| ------------------- | -------------- | ------------------ |
| KNN                 | K = 3          | 99,27%             |
| Árvore de Decisão | max_depth = 3  | 98,83%             |

O KNN com K = 3 apresentou a maior acurácia
entre as configurações avaliadas.

A Árvore sem limite de profundidade apresentou
100% de acurácia no treino e 98,78% no teste,
indicando sinais de sobreajuste.

## 7. Estrutura do projeto

```text
Occupancy_AI_Pipeline/
    Occupancy_AI_Pipeline.ipynb
    README.md
    requirements.txt
    data/
        occupancy_completo.csv
```

## 8. Como executar

1. Baixar ou clonar o repositório completo.
2. Manter a estrutura de pastas indicada.
3. Abrir um terminal na pasta principal do projeto.
4. Instalar as dependências:

```bash
pip install -r requirements.txt
```

5. Abrir `Occupancy_AI_Pipeline.ipynb` no
   Jupyter Notebook ou Google Colab.
6. Garantir que a pasta de trabalho contenha `data/`.
7. Executar as células do notebook em sequência.

No Google Colab, caso o CSV não esteja disponível
na sessão, a célula inicial permite selecionar
manualmente o arquivo correspondente.

## 9. Limitações

A acurácia isoladamente não demonstra quais
tipos de erros foram cometidos pelo classificador.

Como os dados são temporais, a divisão aleatória
pode resultar em desempenho mais otimista do que
uma avaliação com períodos futuros independentes.

Os resultados não constituem validação suficiente
para controlar automaticamente sistemas reais
de iluminação ou climatização.

## 10. Possíveis melhorias

- Avaliar precisão, recall e matriz de confusão.
- Utilizar validação temporal independente.
- Aplicar validação cruzada na escolha dos parâmetros.
- Investigar mudanças nas medições dos sensores.
- Avaliar o desempenho com novos dados.

## 11. Organização do versionamento

O código final será disponibilizado na branch `main`.

A branch `develop` será utilizada na integração
do projeto, com branches de funcionalidades
para organizar o histórico de alterações.

## 12. Vídeo de apresentação

Link do vídeo: [www.loom.com/share/4e23de46091f409abe582afe4b9ed876](https://www.loom.com/share/4e23de46091f409abe582afe4b9ed876).

O vídeo apresenta o objetivo, a organização,
a execução do notebook, os resultados
e as possibilidades de melhoria.
