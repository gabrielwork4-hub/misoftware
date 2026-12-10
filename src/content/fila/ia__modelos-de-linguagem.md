---
title: "Modelos de linguagem (LLMs): panorama e comparação"
description: "O que são LLMs, quem faz os principais modelos, quanto custam por token e como escolher — com tabela comparativa verificada em fonte oficial."
pubDate: "2026-09-24"
updatedDate: "2026-12-10"
author: "gabriel-barboza"
category: "IA & Modelos"
silo: ia
kind: "hub"
canonicalPath: "/ia/modelos-de-linguagem/"
primaryKeyword: "modelos de linguagem"
sources:
  - "https://platform.claude.com/docs/en/about-claude/models/overview"
  - "https://developers.openai.com/api/docs/pricing"
  - "https://ai.google.dev/gemini-api/docs/pricing"
  - "https://ai.meta.com/blog/llama-4-multimodal-intelligence/"
  - "https://docs.mistral.ai/getting-started/models/models_overview/"
  - "https://api-docs.deepseek.com/quick_start/pricing"
  - "https://www.alibabacloud.com/blog/alibaba-unveils-qwen3-8-max-its-largest-and-most-capable-flagship-model-to-date_603420"
  - "https://docs.x.ai/docs/models"
  - "https://docs.cohere.com/docs/models"
  - "https://aws.amazon.com/bedrock/pricing/"
  - "https://ai.google.dev/gemma/docs/core"
  - "https://azure.microsoft.com/en-us/products/phi"
draft: false
faq:
  - q: "Qual é o melhor modelo de linguagem hoje?"
    a: >-
      Não existe "melhor LLM" em abstrato — existe o melhor para a sua tarefa e
      o seu orçamento. Classificar chamados em alto volume e redigir um parecer
      jurídico pedem tiers diferentes. A tabela desta página é uma fotografia
      para comparar preço, contexto e abertura; a decisão vem de rodar os seus
      casos reais e escolher o tier mais barato que passa nos seus testes.
  - q: "O modelo mais caro é sempre o melhor?"
    a: >-
      Não. Os tiers intermediários (linhas "mini", "flash" ou equivalentes)
      resolvem a maioria das tarefas de alto volume por uma fração do custo do
      flagship. Suba de tier só quando um caso concreto reprovar no seu conjunto
      de testes — pagar pelo topo "por garantia" costuma ser desperdício.
  - q: "Devo usar um modelo aberto ou fechado?"
    a: >-
      Modelo fechado roda só via API do fornecedor e costuma entregar o topo de
      capacidade sem você gerir infraestrutura. Modelo aberto (open weights)
      pode ser baixado e executado no seu ambiente, o que muda o cálculo a favor
      de privacidade e de custo em escala. Se o dado é sensível ou o volume é
      enorme, um aberto rodando em IA local pode sair melhor que qualquer API.
  - q: "Preciso de uma janela de contexto de 1 milhão de tokens?"
    a: >-
      Quase nunca. A maioria das tarefas cabe com folga em janelas bem menores,
      e contexto gigante custa mais caro por chamada. Quando a aplicação precisa
      responder com base em muitos documentos, montar um RAG que envia só os
      trechos relevantes costuma sair melhor e mais barato do que despejar tudo
      num contexto enorme.
  - q: "Posso confiar nos preços desta tabela?"
    a: >-
      Trate-os como referência verificada na data indicada, não como cotação
      em tempo real — preços e modelos mudam rápido nesse mercado, com faixas
      por volume de contexto e horários de pico em alguns fornecedores. Antes de
      fechar orçamento, confirme o valor atual na página oficial do modelo
      escolhido.
---

Modelos de linguagem (LLMs, de *large language models*) são sistemas treinados para prever texto e, a partir disso, executar tarefas como escrever, resumir, classificar, programar e raciocinar em várias etapas. Escolher um LLM não é procurar "o melhor" em abstrato — é casar a tarefa, o orçamento por token, a janela de contexto e as restrições de privacidade com o modelo certo. Esta página mapeia o ecossistema por família e mantém uma comparação verificada em fonte oficial.

## O que muda de um modelo para outro

Quatro variáveis decidem quase toda escolha prática:

- **Preço por token** — cobrado separadamente para entrada (o que você envia) e saída (o que o modelo gera), quase sempre por milhão de tokens. Saída costuma custar de 3 a 5 vezes mais que entrada.
- **Janela de contexto** — quanto texto o modelo lê de uma vez. Define se um documento grande cabe no prompt ou precisa de [RAG](/ia/rag/).
- **Modalidades** — só texto, ou também imagem, áudio e vídeo.
- **Aberto vs. fechado** — modelo fechado roda só via API do fornecedor; modelo aberto (*open weights*) pode ser baixado e executado localmente, o que muda o cálculo de custo e privacidade (ver [IA local](/ia/ia-local/)).

## Comparação das principais famílias

Preços de entrada/saída por 1 milhão de tokens, do modelo *flagship* de cada família. As fechadas de fronteira aparecem primeiro; depois, as principais desafiantes abertas e regionais. **Verificado em 10/12/2026 nas páginas oficiais** — preços e modelos mudam rápido; confirme na fonte antes de decidir.

| Família | Criador | Flagship | Contexto | Preço in / out (US$/1M) | Aberto? |
|---|---|---|---|---|---|
| [GPT](/ferramentas/modelos/openai-gpt/) | OpenAI | GPT-6.2 Astra⁹ | grande | 8 / 40 | Não |
| [Claude](/ferramentas/modelos/anthropic-claude/) | Anthropic | Opus 5.5¹⁰ | 1M | 4 / 20 | Não |
| [Gemini](/ferramentas/modelos/google-gemini/) | Google | Gemini 4 Carbon⁸ | 1M | 4 / 20¹ | Não |
| [Grok](/ferramentas/modelos/xai-grok/) | xAI | Grok 4.7 | 500k | 2 / 6⁶ | Não |
| [Nova](/ferramentas/modelos/amazon-nova/) | Amazon | Nova Premier¹¹ | 1M | 2,50 / 12,50 | Não |
| [Llama](/ferramentas/modelos/meta-llama/) | Meta | Llama 4 | até 10M² | self-host³ | Sim |
| [Mistral](/ferramentas/modelos/mistral/) | Mistral AI | Mistral Large 4 | 1M | 0,70 / 2,10 | Sim |
| [DeepSeek](/ferramentas/modelos/deepseek/) | DeepSeek | V4-Pro-0813 | 1M | 0,66 / 1,98⁴ | Sim |
| [Qwen](/ferramentas/modelos/qwen/) | Alibaba | Qwen4-Max⁵ | até 1M | 1,50 / 4,50⁵ | Parcial⁵ |
| [Command](/ferramentas/modelos/cohere-command/) | Cohere | Command A+ | 128k | self-host³ | Sim |
| [Gemma](/ferramentas/modelos/google-gemma/) | Google | Gemma 4 (31B) | até 256k | 0,14 / 0,40¹² | Sim |
| [Phi](/ferramentas/modelos/microsoft-phi/) | Microsoft | Phi-4 | até 128k⁷ | 0,125 / 0,50¹³ | Sim |

¹ Gemini 4 Carbon: US$ 4/1M de entrada e US$ 20/1M de saída, cache US$ 0,20/1M. O Gemini 3.1 Pro cobra por faixa de contexto: US$ 2/1M (entrada até 200k) e US$ 4/1M acima; saída US$ 12/1M (até 200k) e US$ 18/1M acima.
² Llama 4 Scout anuncia janela de até 10M tokens.
³ Modelos abertos (Llama, Mistral, Cohere Command, Gemma, Phi) não têm preço de licença: o custo depende do provedor de inferência ou do seu próprio hardware.
⁴ DeepSeek: preço fora de pico; no horário de pico é o dobro.
⁵ Qwen4-Max (fechado) é o novo flagship, acessado pela API da Alibaba Cloud: Internacional US$ 1,50/US$ 4,50, Global US$ 1,413/US$ 4,24 por milhão de tokens. O Qwen3.8-Max segue listado (Internacional US$ 2/US$ 6). A linha 3.6 é aberta e gratuita para self-host — por isso "Parcial".
⁶ Grok 4.7 sobe para US$ 4/12 acima de 200k tokens de contexto.
⁷ Phi: contexto de 128k no Phi-4, confirmado na tabela oficial do Azure Foundry em 10/12/2026.
¹¹ Nova Premier: US$ 2,50/US$ 12,50 por milhão de tokens no Bedrock (Standard on-demand), verificado em 10/12/2026; o Nova 2 Lite, 2ª geração, custa US$ 0,30/US$ 2,50. O Premier segue como flagship — sem confirmação de depreciação.
¹² Gemma: sem preço de licença (Apache 2.0). US$ 0,14/US$ 0,40 é o preço da API hospedada no Bedrock (US East), verificado em 10/12/2026; outros hosts cobram valores próprios.
¹³ Phi: sem preço de licença (MIT). US$ 0,125/US$ 0,50 é o preço do endpoint serverless do Azure Foundry, verificado em 10/12/2026.
⁸ O Gemini 4 Argon (US$ 4 / 20) será descontinuado em 15/12/2026; a partir dessa data as chamadas de API são roteadas automaticamente para o Gemini 4 Carbon, às mesmas tarifas. Veja a [página do Gemini](/ferramentas/modelos/google-gemini/).
⁹ Em 10/12/2026 o flagship da OpenAI na pricing oficial é o GPT-6.2 Astra (US$ 8 / 40, cache de entrada a US$ 0,40), mais barato que o GPT-6 Astra (US$ 10 / 50). O GPT-6.2 Sol acompanha o preço do GPT-6.1 Sol (US$ 2 / 10, cache US$ 0,10), o modelo recomendado para código e agentes na linha GPT-6. Veja a [notícia](/noticias/gpt-6-1-sol-lancamento-preco-o-que-muda/).
¹⁰ Claude: os novos Fable 5.2 e Mythos 5.2 custam US$ 8/US$ 40 por milhão de tokens (mais baratos que o Fable 5.1, US$ 10/US$ 50). O Haiku 4.5 foi substituído pelo Haiku 5.5, com preço por faixa a partir de US$ 0,10/US$ 0,50. O cache do Sonnet 5.5 é US$ 0,10 em cache hit.

## As famílias, uma a uma

Cada família tem sua página com lançamento, preços por tier, características de teste e para quem faz sentido:

- **[OpenAI — GPT](/ferramentas/modelos/openai-gpt/):** a linha GPT-6.2/6.1/6 (Astra, GPT-6.2 Sol, GPT-6.1 Sol e Luna) mais os modelos de raciocínio da série o. Ecossistema mais amplo e integrado ao ChatGPT.
- **[Anthropic — Claude](/ferramentas/modelos/anthropic-claude/):** Fable 5.2 e Mythos 5.2 (novos), Opus 5.5, Sonnet 5.5 e Haiku 5.5. Forte em código, trabalho agêntico longo e seguir instruções com fidelidade.
- **[Google — Gemini](/ferramentas/modelos/google-gemini/):** família Gemini 4 (Carbon e Neon) e Gemini 3, com contexto de 1M e tiers Flash de baixo custo; o Gemini 4 Argon será descontinuado em 15/12/2026 e substituído pelo Carbon. Integrada ao Google Cloud e ao Workspace.
- **[Meta — Llama](/ferramentas/modelos/meta-llama/):** família aberta (open weights) com arquitetura MoE e contexto de até 10M. Baixe os pesos e rode no seu ambiente quando privacidade ou custo em escala pesam mais que o topo absoluto.
- **[Mistral AI](/ferramentas/modelos/mistral/):** a desenvolvedora europeia com a estratégia mais aberta — generalistas sob Apache 2.0/MIT, do compacto Ministral ao Large 4.
- **[DeepSeek](/ferramentas/modelos/deepseek/):** modelos abertos (MIT) com raciocínio embutido e a melhor relação capacidade/custo em código, por API baratíssima ou self-host.
- **[Alibaba — Qwen](/ferramentas/modelos/qwen/):** combina flagship fechado (Qwen4-Max) e linha aberta (3.6), forte em multimodal e multilíngue.
- **[xAI — Grok](/ferramentas/modelos/xai-grok/):** flagship fechado (Grok 4.7) com integração ao X e acesso a dados em tempo real.
- **[Amazon Nova](/ferramentas/modelos/amazon-nova/):** os modelos próprios da AWS, multimodais e focados em preço/desempenho dentro do Bedrock — Premier a US$ 2,50/US$ 12,50, e o Nova 2 Lite a US$ 0,30/US$ 2,50.
- **[Cohere — Command](/ferramentas/modelos/cohere-command/):** foco empresarial (RAG, multilíngue), com o flagship Command A+ aberto sob Apache 2.0 e gratuito na API dentro dos limites de taxa.
- **[Google — Gemma](/ferramentas/modelos/google-gemma/):** os modelos abertos do Google (2B a 31B), compactos e multimodais, feitos para rodar localmente — como API hospedada no Bedrock, o 31B sai a US$ 0,14/US$ 0,40.
- **[Microsoft — Phi](/ferramentas/modelos/microsoft-phi/):** *small language models* abertos (MIT) que priorizam raciocínio eficiente em hardware modesto e no edge — no Azure Foundry, o Phi-4 sai a US$ 0,125/US$ 0,50.

## Como escolher sem se prender à moda

Não existe "melhor LLM" — existe o melhor para a sua tarefa e o seu orçamento. Um roteiro curto:

1. **Comece pela tarefa e pelo critério de aceitação**, não pelo modelo. Classificar chamados e escrever um relatório jurídico pedem tiers diferentes.
2. **Prefira o tier mais barato que passa nos seus testes.** Modelos "mini/flash/luna" resolvem a maioria das tarefas de alto volume por uma fração do custo do flagship.
3. **Meça antes de trocar.** Monte um conjunto de casos reais e compare saída, custo e latência — o mesmo método de [como avaliar prompts em produção](/artigos/como-avaliar-prompts-em-producao/).
4. **Considere abertura e privacidade.** Se o dado é sensível ou o volume é enorme, um modelo aberto rodando em [IA local](/ia/ia-local/) pode sair melhor que qualquer API.

## Próximo passo

Para o panorama do silo, volte a [como usar inteligência artificial](/ia/). Para transformar a tarefa numa especificação que qualquer modelo executa bem, veja [engenharia de prompt](/ia/engenharia-de-prompt/). Quando a aplicação precisa responder com base nos seus documentos, o caminho é [RAG](/ia/rag/).

Esta página é atualizada por lote conforme novas famílias e versões entram no comparativo.
