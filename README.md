# EcoSense IoT — Automação Predial e Eficiência Energética (Indústria 4.0)

Pipeline completo de Ciência de Dados e Machine Learning desenvolvido para o projeto avaliativo do módulo **SCTEC Aperfeiçoar - Integração de IA com Dados [T1]**.

## Sobre o Projeto
Em complexos industriais e escritórios operacionais equipados com sensores ambientais IoT, manter sistemas de climatização (HVAC) e iluminação ligados em salas vazias gera alto desperdício energético.

O **EcoSense IoT** resolve esse problema prevendo em tempo real se um ambiente está **ocupado (`1`)** ou **desocupado (`0`)** a partir de leituras de temperatura, umidade, luminosidade e concentração de CO₂, permitindo o acionamento inteligente e automatizado da infraestrutura predial.

## Tecnologias e Técnicas Utilizadas
- **Linguagem:** Python 3
- **Bibliotecas:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`
- **Algoritmo:** Árvore de Decisão (`DecisionTreeClassifier`)
- **Estrutura do Pipeline (6 Fases):**
  1. **Análise Exploratória (EDA):** Inspeção dimensional (20.560 registros e 7 colunas), `.info()`, `.describe()`, descarte da coluna temporal `date`, matriz de correlação de Pearson, proporção da variável alvo (`76,9%` desocupado vs. `23,1%` ocupado) e histogramas.
  2. **Limpeza e Tratamento (Data Prep):** Remoção de 1.441 linhas duplicadas (restando 19.119 registros), verificação de nulos e análise de *outliers* via *boxplots*.
  3. **Feature Engineering:** Criação da variável `indice_calor_umidade = Temperature * Humidity` para capturar a carga térmica associada à presença humana.
  4. **Divisão Treino/Teste:** Split estratificado **80/20** (`stratify=y`, `random_state=42`, resultando em 15.295 amostras de treino e 3.824 de teste), realizado antes de qualquer transformação estatística para evitar *Data Leakage*.
  5. **Ajuste de Hiperparâmetros e Combate ao Overfitting:** Testes com `max_depth` em `[3, 5, 8, 10, 12, 15, None]`, comparando acurácia de treino vs. teste.
  6. **Avaliação Final e Veredito:** Seleção da Árvore de Decisão com poda **`max_depth = 5`**, alcançando **98,88% de acurácia no conjunto de teste** com excelente estabilidade (`99,02%` no treino — diferença de apenas `0,14 p.p.`), evitando o *overfitting* observado em árvores mais profundas (`max_depth = None` atingiu `100%` no treino e `99,01%` no teste).

## Estrutura do Repositório
├── data/
│   └── occupancy_completo.csv
├── Projeto.ipynb
├── requirements.txt
└── README.md

## Apresentação
A apresentação do projeto se encontra em: https://drive.google.com/file/d/10wc-fdo7FIMCxUvnEbLD8GhHahxrVsCA/view?usp=sharing 