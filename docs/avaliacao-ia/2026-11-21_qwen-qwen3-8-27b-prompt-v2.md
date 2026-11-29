# Avaliação da IA de categorização: `qwen/qwen3.8-27b` (prompt-v2)

Data: 2026-11-21 · Provedor: api.groq.com · Casos: 80 (17 difíceis) · Gerado por `backend/scripts/avaliar_ia.py`

## Resumo

| Métrica | Valor |
| --- | --- |
| Acurácia (acertos / total) | **92,5%** (74 de 80) |
| Cobertura (devolveu uma categoria válida) | 100,0% |
| Precisão quando responde | 92,5% |
| Acurácia nos casos difíceis | 94,1% |
| Latência mediana | 0,64 s |
| Latência p95 | 1,37 s |

## Por categoria

| Categoria | Casos | Precisão | Recall |
| --- | --- | --- | --- |
| Documentos | 10 | 100,0% | 100,0% |
| Eletrônicos | 11 | 100,0% | 90,9% |
| Material escolar | 10 | 90,0% | 90,0% |
| Roupas e acessórios | 11 | 100,0% | 100,0% |
| Garrafas e marmitas | 11 | 100,0% | 72,7% |
| Chaves | 10 | 100,0% | 100,0% |
| Bolsas e mochilas | 10 | 90,0% | 90,0% |
| Outros | 7 | 63,6% | 100,0% |

## Matriz de confusão

Linhas: categoria esperada. Colunas: o que a IA respondeu.

| Esperada \ Obtida | Docume | Eletrô | Materi | Roupas | Garraf | Chaves | Bolsas | Outros | nenhuma |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Documentos | **10** | · | · | · | · | · | · | · | · |
| Eletrônicos | · | **10** | 1 | · | · | · | · | · | · |
| Material escolar | · | · | **9** | · | · | · | · | 1 | · |
| Roupas e acessórios | · | · | · | **11** | · | · | · | · | · |
| Garrafas e marmitas | · | · | · | · | **8** | · | 1 | 2 | · |
| Chaves | · | · | · | · | · | **10** | · | · | · |
| Bolsas e mochilas | · | · | · | · | · | · | **9** | 1 | · |
| Outros | · | · | · | · | · | · | · | **7** | · |

## Erros (6)

| Descrição | Esperada | Obtida | Difícil |
| --- | --- | --- | --- |
| Calculadora científica Casio | Eletrônicos | Material escolar | não |
| livro da biblioteca: Dom Casmurro | Material escolar | Outros | sim |
| Lancheira infantil com desenho | Garrafas e marmitas | Bolsas e mochilas | não |
| Pote de plástico com talheres | Garrafas e marmitas | Outros | não |
| Caneca de alumínio | Garrafas e marmitas | Outros | não |
| Necessaire com maquiagem | Bolsas e mochilas | Outros | não |
