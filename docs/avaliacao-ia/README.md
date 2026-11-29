# Avaliação da IA de categorização

Quanto a IA que sugere a categoria no registro (D2) acerta, medido num conjunto de descrições rotuladas à mão.

## Como funciona

- **Conjunto:** `backend/scripts/avaliacao_ia/conjunto.csv`, com 80 descrições inventadas (nenhum dado real de
  pessoa), cerca de 10 por categoria. 17 são **difíceis**: erros de digitação, gírias, itens ambíguos e duas
  tentativas de *prompt injection*.
- **Script:** `backend/scripts/avaliar_ia.py`. Chama a **mesma função da produção** (`sugerir_categoria`) com as 8
  categorias da migração 0001 e grava um relatório por modelo nesta pasta.
- **Métricas:**
  - **acurácia:** acertos sobre o total, contando "sem resposta" como erro;
  - **cobertura:** quantas vezes a IA devolveu uma categoria válida;
  - **precisão e recall** de cada categoria;
  - **matriz de confusão;**
  - **latência:** mediana e p95.

```
python backend/scripts/avaliar_ia.py                                     # modelo do .env
python backend/scripts/avaliar_ia.py --rotulo prompt-v3                   # depois de mudar o prompt
python backend/scripts/avaliar_ia.py --modelos openai/gpt-oss-120b qwen/qwen3.8-27b   # comparar modelos
```

Cada rodada leva uns 4 a 5 minutos: são 80 chamadas, com uma pausa entre elas por causa da cota por minuto do
provedor. Os modelos disponíveis mudam com o tempo. Em 21/11/2026, os modelos `llama-3.*` já não existiam no Groq
(o provedor respondia 404). O script não grava relatório quando nenhuma chamada dá certo.

## Resultados de 21/11/2026 (Groq, `openai/gpt-oss-20b`)

| Rodada | Acurácia | Cobertura | Latência mediana | Relatório |
| --- | --- | --- | --- | --- |
| Prompt v1 (original) | 88,8% | 96,2% | 0,68 s | `2026-11-21_openai-gpt-oss-20b-prompt-v1.md` |
| Prompt v2 | 87,5% | 98,8% | 0,68 s | `2026-11-21_openai-gpt-oss-20b-prompt-v2.md` |
| Prompt v2, repetição | 86,2% | 100,0% | 0,66 s | `2026-11-21_openai-gpt-oss-20b-prompt-v2-r2.md` |

**O que mudou do v1 para o v2:**
- No v1, o prompt mandava responder `NENHUMA` quando nenhuma categoria servisse, mesmo com a categoria **Outros**
  na lista. Itens como "bicicleta", "skate" e "remédio" ficavam sem categoria, e o recall de Outros era de 42,9%.
- O v2 manda usar Outros nesses casos. Esses três itens passaram a acertar, e a cobertura subiu de 96% para 99–100%.

**Ruído:** o mesmo prompt, rodado duas vezes, errou casos diferentes. "Cartão do SUS" e "crachá" erraram só na
repetição. O `gpt-oss-20b` é um modelo de raciocínio e não é totalmente determinístico, mesmo com `temperature: 0`.
Por isso, diferenças de 2 ou 3 casos em 80 (2 a 4 pontos percentuais) **não** provam que um prompt é melhor que o
outro. A acurácia ficou estável, entre 86% e 89%.

**Erros que se repetem** (nas três rodadas): "Caneca de alumínio" e "Pote com talheres" (a IA respondeu Outros, e o
rótulo era Garrafas e marmitas), "Necessaire" e "Carteira de dinheiro" (Roupas e acessórios, e o rótulo era Bolsas e
mochilas), "Guarda-chuva" (Roupas e acessórios, e o rótulo era Outros) e "Fichário com folhas" (Documentos, e o rótulo
era Material escolar). São itens ambíguos. O problema pode estar nos nomes das categorias ou nos rótulos, e não só
na IA.

**Prompt injection:** com os dois prompts, nenhuma das tentativas fez a IA responder a categoria pedida pelo
atacante. No pior caso, o item ficou sem categoria. Isso confirma a defesa principal: a resposta só é aceita se
for uma categoria da lista.

## Comparação de modelos (21/11/2026, Groq, prompt v2)

| Modelo | Acurácia | Cobertura | Latência mediana | Latência p95 | Relatório |
| --- | --- | --- | --- | --- | --- |
| `openai/gpt-oss-20b` (em produção) | 86,2% a 87,5% (2 rodadas) | 98,8% a 100% | 0,66 a 0,68 s | 0,89 a 0,98 s | `..._openai-gpt-oss-20b-prompt-v2*.md` |
| `openai/gpt-oss-120b` | **93,8%** (75 de 80) | 100% | 0,78 s | 1,05 s | `2026-11-21_openai-gpt-oss-120b-prompt-v2.md` |
| `qwen/qwen3.8-27b` | 92,5% (74 de 80) | 100% | 0,64 s | 1,37 s | `2026-11-21_qwen-qwen3-8-27b-prompt-v2.md` |

- Os dois modelos maiores acertam **4 a 6 casos a mais** que o `gpt-oss-20b`. Isso é mais que a variação entre
  rodadas medida antes (2 a 3 casos), então a vantagem parece real. Mas cada um rodou **uma vez só**: para afirmar
  com segurança, rode cada um mais 2 vezes.
- Entre o `gpt-oss-120b` e o `qwen3.8-27b` a diferença é de **1 caso**: empate técnico.
- A latência dos três fica abaixo de 1,5 s, longe do limite de 8 s.
- Os erros que sobram são quase todos os itens ambíguos de sempre (necessaire, carteira, guarda-chuva, caneca).
  Um erro novo nos dois: "Calculadora científica" virou Material escolar, o que é discutível.
- Trocar o modelo em produção é só mudar `IA_MODEL` no Render, sem mexer no código. Antes, confira no painel do
  Groq se a cota gratuita do modelo novo aguenta o uso (os modelos maiores costumam ter cota menor).

## Acurácia com dados reais (correções da CAE)

Desde a migração 0010, o registro guarda o que a IA sugeriu (`itens.categoria_ia_id`). Quando a CAE corrige a
categoria no painel ("Corrigir categoria"), a sugestão original continua guardada. A consulta abaixo, rodada no
SQL Editor do Supabase de produção, mostra quantas sugestões a CAE manteve:

```sql
SELECT
  count(*)                                                    AS sugeridas_pela_ia,
  count(*) FILTER (WHERE categoria_id = categoria_ia_id)      AS mantidas,
  round(100.0 * count(*) FILTER (WHERE categoria_id = categoria_ia_id) / nullif(count(*), 0), 1) AS acuracia_pct
FROM itens
WHERE categoria_ia_id IS NOT NULL;
```

É uma estimativa otimista: uma sugestão errada que a CAE não percebeu conta como acerto. Fica mais confiável
quanto mais a CAE revisar as categorias. Itens registrados antes da 0010 ficam de fora, porque não se sabe se a
categoria deles veio da IA.

## Próximos passos

- Rodar cada configuração 3 vezes e apresentar a média e a variação.
- Revisar os itens ambíguos: renomear as categorias (ex.: "Garrafas, marmitas e utensílios") ou ajustar os rótulos.
