# Pipeline de Supervisão Fraca para Extração de Entidades Nomeadas em Descrições de Madeira

Este projeto demonstra uma pipeline de Supervisão Fraca para extrair informações específicas, entidades nomeadas, de descrições não estruturadas de produtos de madeira. O objetivo é identificar:

* **ESPECIE**: Nomes comerciais e científicos das madeiras.
* **CORTE**: Tipos de corte da madeira (ex: tábua, viga).
* **DIMENSAO**: Dimensões dos produtos.

## Desafios do Problema

* Descrições não estruturadas e sem padrão fixo.
* Possibilidade de múltiplas entidades do mesmo tipo em uma descrição.
* Variações de ortografia, sinônimos e nomes científicos.
* Dados não rotulados.

## Solução Implementada

1.  **Criação de Funções de Rotulagem**:
    * Utilização de dicionários de sinônimos para `ESPECIE` e `CORTE`.
    * Heurística baseada em expressões regulares para `DIMENSAO`.
    * Uso de LLM (Qwen3.3 4b) para gerar rótulos fracos.
2.  **Anotação com GLiNER**:
    * Testes com modelos GLiNER para anotação zero-shot (resultados insatisfatórios).
3.  **Agregação de Funções de Rotulagem**:
    * Combinação das saídas das funções de rotulagem com `MajorityVoter` e `HMM`.
    * Eu me perdi um pouco nessa parte, acredito que não utilizei corretamente esse método.
4.  **Treino de Modelo de NER**:
    * Fine-tuning de um modelo BERT para a tarefa de NER usando os rótulos fracos gerados.
    * Objetivo: Generalizar os padrões rígidos das funções de rotulagem, com o objetivo do modelo ser capaz de identificar as entidades mesmo se essas não foram previstas nas funções de rotulgam.

## Resultados

O projeto demonstra a construção de uma pipeline de Weak Supervision para lidar com dados não rotulados e extrair informações relevantes de textos não estruturados.

## Pendências

* Explorar o uso de mais LLMs no processo de rotulagem para diversificar as fontes de rótulos fracos.
* Melhor aplicação das funções agregadas.
* Investigar a causa das métricas de Precisão, Recall e F1-score zeradas no modelo treinado.

## Dificuldades

* **Rotulagem com LLM Local**: O processo de rotulagem utilizando LLMs foi feito localmente com os modelos do Ollama, para o resultado atual o único modelo utilizado foi o Qwen3 de 4 b de parâmetros. Como esse processo está sendo feito localmente o critério mais importante para a seleção de uma LLM é a velocidade de resposta por requisição, o tempo médio de resposta do Qwen3 4b foi de 2.2 segundos, para o conjunto completo não rotulado esse processo dura 13 horas.
* **Qualidade da Rotulagem com LLMs**: As LLMs Hermes3 e Granite3.3, 3b e 2b respectivamente, apresentaram desempenho inferior ao Qwen, gerando rótulos de menor qualidade mesmo com o mesmo prompt. Exemplos das respostas desses modelos estão em `weak_labels_llm/`, enquanto as respostas completas do Qwen estão em `dataset/`. Para um caso extremo `conjunto de utensilios para cozi` a resposta do Hermes identificou a entidade UTENSILIOS que não foi mencionada.
* **Limitações da API da OpenAI**: A tentativa de usar o modelo `o1-mini` da OpenAI foi prejudicada por restrições de limite de requisições diárias. A rotulagem com a API da OpenAI está em andamento, com pequenas quantidade de instâncias sendo rotuladas todo dia.