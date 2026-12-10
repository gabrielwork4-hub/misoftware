---
name: "Alibaba Qwen"
description: "A família Qwen da Alibaba — o flagship fechado Qwen4-Max e os modelos abertos da linha 3.6 — com contexto de até 1M, arquitetura MoE e benchmarks verificados em fonte oficial."
pubDate: 2026-09-24
updatedDate: 2026-12-10
vendor: "Alibaba"
category: "Modelos de IA"
pricing: "Aberto (linha 3.6) + API (Alibaba Cloud)"
platforms: ["Self-host", "Alibaba Cloud Model Studio", "Hugging Face"]
rating: 9.0
url: "https://qwen.ai"
featured: true
---

**Qwen** é a família de modelos da Alibaba e uma das mais completas do ecossistema aberto: combina um **flagship proprietário** (Qwen4-Max, acessado por API) com uma linha de **modelos abertos** (série 3.6, com pesos no Hugging Face e no ModelScope). Cobre desde modelos densos compactos até um MoE de escala massiva, com forte desempenho em código e tarefas multilíngues.

## Todos os modelos e specs

**Verificado em 24/09/2026** no [anúncio do Qwen3.8-Max (Alibaba Cloud)](https://www.alibabacloud.com/blog/alibaba-unveils-qwen3-8-max-its-largest-and-most-capable-flagship-model-to-date_603420) e no [blog oficial Qwen](https://qwen.ai/blog?id=qwen3.6-27b).

| Modelo | Parâmetros | Contexto | Aberto? | Acesso |
|---|---|---|---|---|
| **Qwen4-Max** | — | **até 1M** | Não | **API Alibaba Cloud** |
| Qwen3.8-Max | 2,4T total / 95B ativos (MoE) | até 1M | Não | API Alibaba Cloud |
| Qwen3.6-35B-A3B | 35B (MoE) | grande | Sim | HF / ModelScope / API (qwen3.6-flash) |
| Qwen3.6-27B | 27B (denso) | 262k nativo / até ~1M | Sim | HF / ModelScope |

O **Qwen4-Max** é o novo flagship proprietário; o **3.8-Max** segue como o topo anterior. A **linha 3.6** entrega os pesos abertos para self-host — inclusive um 27B denso que roda em hardware acessível.

## Preços da API

Preços por 1 milhão de tokens. **Verificado em 10/12/2026** na [pricing oficial do Model Studio](https://www.alibabacloud.com/help/en/model-studio/model-pricing) — preços mudam; confirme na fonte.

| Modelo | Input — Internacional (US$/1M) | Output — Internacional (US$/1M) | Input — Global (US$/1M) | Output — Global (US$/1M) |
|---|---|---|---|---|
| **Qwen4-Max** | **1,50** | **4,50** | **1,413** | **4,24** |
| Qwen3.8-Max | 2 | 6 | 1,65 | 4,951 |

Contexto de até 1M nos dois flagships. Cache: acerto de cache custa 10% da entrada; criação de cache explícito, 125%. Batch tem 50% de desconto. Esta página não tinha tabela de preços antes desta atualização — os valores acima são a primeira versão verificada.

## Lançamento

O **Qwen4-Max** é o novo flagship da família, listado na pricing oficial do Model Studio em 10/12/2026 — 25% mais barato que o Qwen3.8-Max na tabela internacional. O **Qwen3.8-Max** foi anunciado em **agosto de 2026** como o maior e mais capaz modelo da Alibaba até então. Os abertos **Qwen3.6-27B** (abril de 2026) e **Qwen3.6-35B-A3B** vieram antes, consolidando a estratégia de manter aberto e fechado em paralelo.

## Benchmarks (Qwen3.8-Max)

Resultados divulgados pela Alibaba para o flagship. **Verificado em 24/09/2026** ([Alibaba Cloud](https://www.alibabacloud.com/blog/alibaba-unveils-qwen3-8-max-its-largest-and-most-capable-flagship-model-to-date_603420)). Benchmarks entre marcas diferentes não são diretamente comparáveis.

| Benchmark | Qwen3.8-Max | O que mede |
|---|---|---|
| PaperBench | 93,0 | Pesquisa/leitura de artigos |
| GPQA Diamond | 92,6 | Raciocínio científico pós-graduação |
| OSWorld | 86,1 | Uso de computador |
| BabyVision | 82,0 | Raciocínio visual |

A Alibaba reporta ainda 5º lugar no Text Arena e 2º no Vision Arena — sinal de força em tarefas multimodais.

## Modalidades e arquitetura

O **Qwen3.8-Max** usa **MoE esparso** (2,4T totais, mas só 95B ativos por token) com atenção híbrida, equilibrando escala e eficiência de inferência, e **contexto de até 1M**. A linha aberta 3.6 vai de um **27B denso** (fácil de rodar) a um **35B MoE** — boa cobertura para self-host.

## Características de teste e limites

- **Aberto e fechado:** você escolhe entre o topo por API (3.8-Max) ou pesos abertos para rodar no seu ambiente (3.6).
- **Multimodal e multilíngue:** forte em visão e em idiomas além do inglês.
- **Atenção a dados:** para a API (Alibaba Cloud), avalie residência e retenção antes de enviar dado sensível — ou use os pesos abertos localmente ([IA local](/ia/ia-local/)).
- **Limite:** valide na sua tarefa ([como avaliar prompts em produção](/artigos/como-avaliar-prompts-em-producao/)).

## Para quem faz sentido

Faz sentido para quem quer **flexibilidade entre aberto e fechado** na mesma família, precisa de bom desempenho multilíngue/multimodal, ou quer um modelo aberto denso (27B) que rode em hardware modesto. Para comparar com as demais famílias, veja o hub de [modelos de linguagem](/ia/modelos-de-linguagem/).
