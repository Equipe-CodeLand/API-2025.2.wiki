
## Introdução

Esta documentação descreve o funcionamento dos principais algoritmos utilizados no sistema de chatbot para análise de estoque e faturamento. O foco está na **pipeline de processamento de linguagem natural (PLN)**, que gerencia consultas do usuário, e na **geração de texto para relatórios**, que transforma dados brutos em narrativas legíveis.

O sistema é construído em Python com bibliotecas como Transformers (Hugging Face), Pandas e Regex. Ele processa consultas em português, classifica intenções, extrai parâmetros e gera respostas ou relatórios baseados em dados de CSVs de estoque e faturamento.

- **Pipeline do Chatbot**: Detecta intenções, extrai parâmetros e roteia respostas (em `pipeline.py`, `model.py` e `param_extractor.py`).
- **Geração de Texto**: Calcula métricas e constrói narrativas resumidas (em `relatorio.py` e `generator.py`).

O sistema é stateless por consulta, mas suporta filtros de período e SKUs para relatórios customizados.

## Pipeline do Chatbot

A pipeline (`PipelinePLN` em `pipeline.py`) é o núcleo do processamento de consultas. Ela integra classificação de intenções, extração de parâmetros e geração de respostas. O fluxo é sequencial e robusto, com fallbacks para ambiguidades.

### 1. Classificação de Intenções (Intent Classification)

**Algoritmo Principal**: Zero-Shot Classification com modelo multilíngue.

- **Implementação**: Usa o modelo `MoritzLaurer/mDeBERTa-v3-base-mnli-xnli` da biblioteca Transformers (em `model.py`).
- **Funcionamento**:
  1. O texto da consulta é passado para o pipeline de zero-shot classification.
  2. Labels pré-definidos (em português para melhor matching): `["gerar_relatorio", "consulta", "saudacao", "despedida"]`.
  3. O modelo gera probabilidades para cada label e seleciona o de maior score.
  4. **Threshold de Confiança**: Se o score < 0.5, fallback para "outro" (evita classificações errôneas em consultas ambíguas).
- **Exemplo de Uso**:
  ```python
  classifier = pipeline("zero-shot-classification", model="MoritzLaurer/mDeBERTa-v3-base-mnli-xnli")
  resultado = classifier("Gera um relatório de estoque", candidate_labels=intencoes)
  intencao = resultado["labels"][0]  # Ex.: "gerar_relatorio"
  ```

### 2. Extração de Parâmetros (Parameter Extraction)

**Algoritmo Principal**: Expressões Regulares (Regex) com parsing heurístico.

- **Implementação**: Classe `ParamExtractor` (em `param_extractor.py`).
- **Funcionamento**:
  1. **Pré-processamento**: Texto é convertido para minúsculas.
  2. **Extração de Limite de SKUs**: Regex busca padrões como `(\d+)\s*(skus?|produtos?|itens?|top\s+\d+)`.
     - Ex.: "Top 5 SKUs" → `limite_skus = 5`.
  3. **Extração de Período**: Regex flexível para unidades de tempo.
     - Padrão: `últimos?\s*(\d+)\s*(dias?|semanas?|meses?)|período\s+de\s*(\d+)`.
     - Conversão: Dias (default), semanas (*7), meses (*30).
     - Fallback: "mês atual" → 30 dias.
     - Ex.: "Últimos 2 meses" → `periodo_dias = 60`.
  4. **Extração de Atributos**: Dicionário de keywords mapeia termos para categorias.
     - Ex.: `{"consumo": ["consumo", "vendas"]}` → Se "consumo" no texto, adiciona "consumo" à lista.
- **Saída**: Dicionário `{"limite_skus": int, "periodo_dias": int, "atributos": ["consumo", "aging"]}`.
- **Exemplo**:
  ```python
  extractor = ParamExtractor()
  params = extractor.extrair_parametros("Relatório dos últimos 30 dias com consumo e aging")
  # Saída: {'limite_skus': None, 'periodo_dias': 30, 'atributos': ['consumo', 'aging']}
  ```

### 3. Roteamento e Handling de Consultas

**Algoritmo Principal**: Fluxo condicional com detecção prioritária e fallbacks.

- **Implementação**: Método `processar_consulta` em `pipeline.py`.
- **Funcionamento**:
  1. **Detecção Prioritária de Explicações** (`_detectar_explicacao`): Regex para perguntas como "o que é aging?" (keywords: "o que", "explique" + termos técnicos).
     - Se match, chama `_handle_explicacao` para retornar definição + dado real.
  2. **Classificação de Intenção**: Usa o classifier; roteia com base no resultado.
     - **"consulta"**: Gera resumo geral de métricas (chama `RelatorioEstoque.geral()`).
     - **"saudacao"/"despedida"**: Respostas fixas e conversacionais.
     - **"gerar_relatorio"**: (Comentado no código atual; pode ser ativado para relatórios por SKU).
     - **Fallback ("outro")**: Chama `_handle_geral` para respostas baseadas em keywords (ex.: aging → explicação + métrica).
  3. **Integração com Relatórios**: Instancia `RelatorioEstoque` com `dias` extraídos; formata respostas com quebras de linha (`\n\n`) para legibilidade.
- **Exemplo de Resposta para Consulta**:
  ```
  Claro! Aqui vai um resumo rápido do estoque (período de 365 dias):

  • 1. Estoque consumido (ton): 1234.56
  • 2. Frequência de compra (meses): 12
  ...
  Precisa de mais detalhes? 😊
  ```

## Geração de Texto para Relatórios

A geração de texto transforma métricas numéricas em narrativas coerentes, usadas em relatórios por SKU ou gerais.

### 1. Cálculo de Métricas (RelatorioEstoque)

**Algoritmo Principal**: Agregações Pandas + Heurísticas Simples.

- **Implementação**: Classe `RelatorioEstoque` (em `relatorio.py`).
- **Funcionamento**:
  1. **Carregamento e Filtros**: Lê CSVs com `pd.read_csv(sep="|")`; filtra por data/SKU usando `pd.to_datetime` e máscaras booleanas.
     - Período: `hoje - timedelta(days=dias)`.
  2. **Métricas Individuais** (métodos como `estoque_consumido`):
     - **Consumo**: `df["es_totalestoque"].sum()`.
     - **Frequência**: Meses únicos com `zs_peso_liquido > 0` via `dt.to_period("M").nunique()`.
     - **Aging**: Média de `dias_em_estoque / 7`.
     - **Clientes**: `cod_cliente.nunique()`.
     - **Alto Giro Sem Estoque**: Interseção de SKUs com `giro_sku_cliente > média` e `es_totalestoque <= 0`.
     - **Itens a Repor**: SKUs com `es_totalestoque <= 0`.
     - **Risco**: `semanas_cobertura = estoque_total / (consumo_total / (dias / 7))`; thresholds: <4 (alto), 4-12 (médio), >12 (baixo).
  3. **Relatórios**:
     - `geral()`: Dict com métricas globais.
     - `por_sku()`: Loop por SKU, filtrando DataFrames e aplicando métricas; garante SKUs vazios com defaults.
- **Exemplo de Saída (`por_sku`)**:
  ```python
  {
      "SKU_1": {
          "1. Estoque consumido (ton)": 8.84,
          "3. Aging médio do estoque (semanas)": 32.0,
          ...
      }
  }
  ```
- **Vantagens**: Eficiente com Pandas; thresholds configuráveis.
- **Limitações**: Assume dados limpos; `_get_dias()` corrige Timedelta para float.

### 2. Construção Narrativa (Gerador de Texto)

**Algoritmo Principal**: Template-based com Heapq para Ranking.

- **Implementação**: Função `gerar_relatorio_texto` (em `generator.py`).
- **Funcionamento**:
  1. **Tópicos Default**: Lista fixa de 7 métricas; filtra por `topicos` se fornecido.
  2. **Título e Resumo**: Formata período e data atual; soma médias para overview.
  3. **Parágrafos Dinâmicos**:
     - **Rankings**: Usa `heapq.nlargest` para top N itens (ex.: maiores consumos).
     - **Riscos**: Agrupa SKUs por categoria (alto/médio/baixo/sem consumo) e lista explicitamente altos.
     - **Alertas**: Verifica flags booleanas para "alto giro sem estoque" ou "itens a repor".
  4. **Formatação**: Quebras com `\n\n`; arredondamentos para legibilidade.
- **Exemplo de Saída**:
  ```
  Relatório sobre estoque e faturamento da empresa, entre 01/01/2025 e 31/12/2025 - gerado em 23/11/2025

  No período analisado, os SKUs tiveram consumo total de 1234.56 toneladas...

  Os SKUs com maior consumo: SKU_1 consumiu 8.84 toneladas.
  ```
