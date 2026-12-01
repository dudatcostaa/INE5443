# Declaração de uso de inteligência artificial generativa

## Ferramentas Utilizadas
Declaramos que, durante o desenvolvimento deste trabalho, foram utilizadas ferramentas de Inteligência Artificial Generativa (**Google Gemini**, **Chat GPT** e **Anthropic Claude**) como apoio na estruturação dos scripts em Python, no tratamento e unificação dos conjuntos de dados, na configuração do pipeline de treinamento com YOLOv8 e na revisão textual da documentação.

Abaixo, seguem os prompts que foram utilizados no desenvolvimento do trabalho.

## Prompts

### 1. Planejamento das células do notebook

> Estou desenvolvendo um notebook para detecção e classificação de armas utilizando YOLOv8. Me ajude a entender quais células serão necessárias, o que cada uma deve conter e qual a função de cada etapa do projeto.

### 2. Preparação do dataset

> Tenho imagens de diferentes datasets, com classes e formatos de anotação distintos. Quais cuidados devo tomar para unificar essas bases e garantir que possam ser utilizadas no mesmo treinamento?

### 3. Verificação das anotações

> Como posso verificar automaticamente se as anotações de um dataset no formato YOLO estão corretas? Gostaria de identificar classes inválidas, coordenadas fora dos limites da imagem e arquivos de anotação inconsistentes.

### 4. Identificação de imagens duplicadas

> Estou preparando um dataset para treinamento, validação e teste. Como posso verificar se existem imagens duplicadas entre essas partições?

### 5. Configuração do treinamento

> Estou utilizando YOLOv8n com pesos pré-treinados para detectar armas de fogo e facas. Como funcionam os parâmetros epochs, batch, imgsz e patience? Como eles influenciam o treinamento e o desempenho do modelo?

### 6. Revisão e melhoria do código

> Analise as células que desenvolvi no meu notebook e verifique possíveis erros, melhorias e otimizações. Explique as alterações sugeridas e procure preservar a estrutura e a lógica do código original.

### 7. Interpretação das métricas

> Meu modelo apresentou resultados de Precision, Recall, mAP@50 e mAP@50-95. Você pode explicar o significado de cada métrica e como interpretar diferenças de desempenho entre as classes arma e faca?

### 8. Análise da matriz de confusão

> Como interpretar uma matriz de confusão de um modelo YOLO que possui duas classes de detecção e imagens negativas? O que representam os valores associados à categoria background?

### 9. Investigação das limitações

> O modelo apresentou dificuldades para detectar armas pequenas e confundiu um guarda-chuva com uma arma de fogo. Quais fatores podem explicar esses erros e quais estratégias poderiam ser investigadas para melhorar o desempenho?

## Compreensão e documentação do código

A inteligência artificial generativa foi utilizada como **ferramenta de apoio**. Os códigos foram executados, verificados e ajustados durante o desenvolvimento do projeto, de acordo com as necessidades encontradas no processamento dos dados, no treinamento e na avaliação do modelo.

**As explicações detalhadas sobre o funcionamento do código podem ser encontradas nos próprios notebooks e arquivos disponibilizados no repositório.** As células e os principais trechos de código contêm comentários que descrevem suas finalidades, as funções utilizadas, o tratamento das imagens e anotações, a configuração do treinamento e os procedimentos de avaliação. Essa documentação permite acompanhar as etapas da solução e compreender como cada parte contribui para o funcionamento do projeto.