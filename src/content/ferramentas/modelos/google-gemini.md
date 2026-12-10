---
name: "Google Gemini"
description: "A família Gemini do Google — Gemini 4 Carbon, Gemini 3.1 Pro e tiers Flash — com preços por token, janela de 1M e benchmarks verificados em fonte oficial."
pubDate: 2026-09-24
updatedDate: 2026-12-10
vendor: "Google"
category: "Modelos de IA"
pricing: "Pago por token (API) + Gemini app"
platforms: ["API", "Gemini app", "Google Cloud", "Workspace"]
rating: 9.4
url: "https://ai.google.dev"
featured: true
---

**Gemini** é a família de modelos de linguagem do Google, acessada pela API do Google AI, pelo aplicativo Gemini, pelo Google Cloud (Vertex AI) e integrada ao Workspace. São modelos **fechados**, com o diferencial de **entrada multimodal ampla** (texto, imagem, áudio, vídeo e repositórios inteiros de código) e **janela de 1 milhão de tokens**. O flagship atual da geração Gemini 4 é o **Gemini 4 Carbon** (US$ 4 de entrada e US$ 20 de saída por milhão de tokens, saída de até 1M tokens). Entre os modelos disponíveis para todos, a linha **Gemini 3** segue ativa, com o **Gemini 3.1 Pro** no topo e vários tiers **Flash** de baixo custo.

## Gemini 4: Argon descontinuado, Carbon assume

Em 30/09/2026 o Google anunciou o **Gemini 4 Argon**, primeiro modelo da geração Gemini 4, focado em engenharia de software de longo prazo, trabalho corporativo (jurídico e financeiro) e defesa cibernética. Os pontos principais, segundo o [anúncio oficial](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/):

- **Saída de até 1M tokens**, contra 64K da geração anterior.
- **Preço de lançamento:** US$ 2 por 1M tokens de entrada e US$ 10 por 1M de saída, com 95% de desconto em entrada em cache. Depois do período introdutório: US$ 4 / US$ 20.
- **Acesso:** por enquanto só para defensores cibernéticos do Fairwind Program. Clientes pagos da API e assinantes Google AI Ultra serão os primeiros na expansão, sem data anunciada.
- **Benchmarks divulgados:** DeepSWE v1.1 77,9%; AutomationBench 51,3%; LVBench 91,7%; CWE-bench v1 68%.

**Descontinuação: o Gemini 4 Argon será descontinuado em 15/12/2026. A partir dessa data ele não estará mais disponível no AI Studio e as chamadas de API serão roteadas automaticamente para o Gemini 4 Carbon, às tarifas do Carbon (US$ 4 de entrada, US$ 0,20 em cache, US$ 20 de saída por milhão de tokens).** O Carbon é o modelo de raciocínio mais capaz da geração, também com saída de até 1M tokens. O **Gemini 4 Neon** (US$ 3 / US$ 0,15 / US$ 15) é o tier intermediário da geração.

Detalhes, comparação de preço com o Gemini 3.1 Pro e o que ainda não está confirmado: [Gemini 4 Argon: lançamento, preço e quando chega a devs](/noticias/gemini-4-argon-lancamento-preco-disponibilidade/).

## Todos os modelos e preços

Preços de entrada/saída por 1 milhão de tokens. **Verificado em 10/12/2026** na [pricing do Gemini API](https://ai.google.dev/gemini-api/docs/pricing); Gemini 4 Argon conforme o [anúncio do Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/) de 30/09/2026 — preços mudam; confirme na fonte.

| Modelo | Input (US$/1M) | Output (US$/1M) | Observação |
|---|---|---|---|
| **Gemini 4 Carbon** | **4** | **20** | **Flagship atual da geração 4; cache US$ 0,20; saída de até 1M tokens** |
| **Gemini 4 Neon** | **3** | **15** | **Cache US$ 0,15; contexto/saída 1M** |
| Gemini 4 Argon | 4 | 20 | **Descontinuado em 15/12/2026** — API roteia para o Carbon |
| Gemini 3.1 Pro | 2 (≤200k) / 4 (>200k) | 12 (≤200k) / 18 (>200k) | Flagship da geração 3; cobra por faixa de contexto; cache US$ 0,20 / US$ 0,40 |
| Gemini 3.8 Flash | 0,75 | 3,75 | Promo até 31/12/2026 (depois 1,50 / 7,50) |
| Gemini 3.7 Flash | 0,75 | 3,75 | Promo até 31/12/2026 (depois 1,50 / 7,50) |
| Gemini 3.5 Flash | 1,50 | 9,00 | Tier Flash anterior |

O Google também mantém variantes especializadas da linha 3 (imagem, áudio) fora da tabela de texto. Os tiers **Flash** priorizam latência baixa e custo; o **Pro** mira as tarefas mais complexas.

## Lançamento

A família **Gemini 3** sucede as gerações anteriores; o **Gemini 3.1 Pro** entrou em *preview* por volta de **março de 2026** para validar melhorias antes da disponibilidade geral, mantendo a janela de 1M da linha. Ao longo de 2026 o Google seguiu lançando tiers Flash (3.5, 3.7, 3.8) e variantes de imagem e áudio.

Em **30 de setembro de 2026** o Google anunciou o **Gemini 4 Argon**, primeiro modelo da geração Gemini 4, com liberação em fases: começa por defensores cibernéticos do Fairwind Program e deve seguir para clientes pagos da API e assinantes do Google AI Ultra antes da disponibilidade geral ([notícia completa](/noticias/gemini-4-argon-lancamento-preco-disponibilidade/)). O Argon será **descontinuado em 15/12/2026** e substituído pelo **Gemini 4 Carbon** (ver seção acima).

## Benchmarks (Gemini 3.1 Pro)

Resultados do model card oficial. **Verificado em 24/09/2026** ([Gemini 3.1 Pro — model card, Google DeepMind](https://deepmind.google/models/model-cards/gemini-3-1-pro/)). Números entre marcas diferentes não são diretamente comparáveis.

| Benchmark | Gemini 3.1 Pro | O que mede |
|---|---|---|
| GPQA Diamond | 94,3% | Raciocínio científico pós-graduação |
| SWE-Bench Verified | 80,6% | Engenharia de software |
| Terminal-Bench 2.0 | 68,5% | Código agêntico em terminal |
| ARC-AGI-2 | 77,1% | Raciocínio abstrato |
| Humanity's Last Exam (busca + código) | 51,4% | Raciocínio multidisciplinar |
| τ2-bench (Telecom) | 99,3% | Uso de ferramentas/agêntico |
| MMMU-Pro | 80,5% | Raciocínio multimodal |
| MRCR v2 (1M) | 26,3% | Recuperação em contexto de 1M |

O contraste entre MRCR em 128k (84,9%) e em 1M (26,3%) mostra um limite prático importante: janela grande não significa recuperação perfeita ao longo de todo o contexto.

## Modalidades e arquitetura

O Gemini 3.1 Pro processa **texto, áudio, imagem, vídeo e repositórios de código** na entrada, com **contexto de 1M** e saída de até **64k tokens**. É a família com a entrada multimodal mais ampla do grupo.

O **Gemini 4 Carbon** amplia o limite de saída para **1M tokens**. Para a maioria dos usuários, o 3.1 Pro continua sendo o modelo de topo disponível da geração 3.

## Características de teste e limites

- **Contexto e multimodalidade:** o diferencial mais forte — 1M de tokens e entrada de áudio/vídeo/imagem, útil para documentos e bases grandes sem sempre recorrer a [RAG](/ia/rag/).
- **Custo:** os tiers **Flash** estão entre os mais baratos dos modelos fechados, com preço promocional agressivo.
- **Atenção às faixas:** no Pro, acima de 200k tokens o preço por token sobe; e recuperação em 1M ainda é limitada (ver MRCR acima).
- **Limite:** valide no seu conjunto de casos ([como avaliar prompts em produção](/artigos/como-avaliar-prompts-em-producao/)).

## Para quem faz sentido

Faz sentido para quem já vive no ecossistema Google (Cloud, Workspace), para quem precisa de **contexto muito grande** ou **entrada multimodal** (áudio/vídeo) e para alto volume com os tiers Flash. Para comparar com GPT, Claude e Llama, veja o hub de [modelos de linguagem](/ia/modelos-de-linguagem/).
