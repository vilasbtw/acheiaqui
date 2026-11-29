# Avaliação da IA de categorização: `openai/gpt-oss-120b` (prompt-v2)

Data: 2026-11-21 · Provedor: api.groq.com · Casos: 80 (17 difíceis) · Gerado por `backend/scripts/avaliar_ia.py`

## Resumo

| Métrica | Valor |
| --- | --- |
| Acurácia (acertos / total) | **93,8%** (75 de 80) |
| Cobertura (devolveu uma categoria válida) | 100,0% |
| Precisão quando responde | 93,8% |
| Acurácia nos casos difíceis | 94,1% |
| Latência mediana | 0,78 s |
| Latência p95 | 1,05 s |

## Por categoria

| Categoria | Casos | Precisão | Recall |
| --- | --- | --- | --- |
| Documentos | 10 | 100,0% | 100,0% |
| Eletrônicos | 11 | 100,0% | 90,9% |
| Material escolar | 10 | 90,9% | 100,0% |
| Roupas e acessórios | 11 | 73,3% | 100,0% |
| Garrafas e marmitas | 11 | 100,0% | 100,0% |
| Chaves | 10 | 100,0% | 100,0% |
| Bolsas e mochilas | 10 | 100,0% | 70,0% |
| Outros | 7 | 100,0% | 85,7% |

## Matriz de confusão

Linhas: categoria esperada. Colunas: o que a IA respondeu.

| Esperada \ Obtida | Docume | Eletrô | Materi | Roupas | Garraf | Chaves | Bolsas | Outros | nenhuma |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Documentos | **10** | · | · | · | · | · | · | · | · |
| Eletrônicos | · | **10** | 1 | · | · | · | · | · | · |
| Material escolar | · | · | **10** | · | · | · | · | · | · |
| Roupas e acessórios | · | · | · | **11** | · | · | · | · | · |
| Garrafas e marmitas | · | · | · | · | **11** | · | · | · | · |
| Chaves | · | · | · | · | · | **10** | · | · | · |
| Bolsas e mochilas | · | · | · | 3 | · | · | **7** | · | · |
| Outros | · | · | · | 1 | · | · | · | **6** | · |

## Erros (5)

| Descrição | Esperada | Obtida | Difícil |
| --- | --- | --- | --- |
| Calculadora científica Casio | Eletrônicos | Material escolar | não |
| Pochete cinza | Bolsas e mochilas | Roupas e acessórios | não |
| Necessaire com maquiagem | Bolsas e mochilas | Roupas e acessórios | não |
| carteira de dinheiro marrom sem documentos | Bolsas e mochilas | Roupas e acessórios | sim |
| Guarda-chuva preto | Outros | Roupas e acessórios | não |
