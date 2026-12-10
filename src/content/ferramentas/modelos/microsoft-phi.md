---
name: "Microsoft Phi"
description: "A família Phi da Microsoft — small language models (SLMs) abertos sob MIT, como Phi-4, Phi-4-mini e Phi-4-multimodal, feitos para raciocínio eficiente em hardware modesto. Specs verificados em fonte oficial."
pubDate: 2026-09-24
updatedDate: 2026-12-10
vendor: "Microsoft"
category: "Modelos de IA"
pricing: "Aberto (MIT) — sem custo de licença"
platforms: ["Self-host", "Azure AI", "Hugging Face", "Edge"]
rating: 8.7
url: "https://azure.microsoft.com/products/phi"
featured: true
---

**Phi** é a família de **small language models (SLMs)** da Microsoft: modelos abertos e pequenos, sob licença **MIT**, cuja proposta é entregar raciocínio e código acima do que o tamanho sugere. São feitos para rodar **localmente, no edge ou em Azure AI** com custo baixo — a aposta oposta à dos flagships gigantes. A geração atual é a **Phi-4**.

## Todos os modelos

**Verificado em 10/12/2026** na [página oficial do Phi (Azure)](https://azure.microsoft.com/en-us/products/phi) e nos *model cards* no [Hugging Face](https://huggingface.co/microsoft/phi-4). Todos sob **licença MIT** (uso comercial livre).

| Modelo | Foco | Modalidades | Contexto |
|---|---|---|---|
| Phi-4 | SLM de raciocínio (flagship da linha) | texto | 128k |
| Phi-4-mini | Ainda menor, com function calling embutido | texto | 128k |
| Phi-4-multimodal | 5,6B; fala + visão + texto num só modelo | texto, imagem, áudio | 128k |

## Preço como API hospedada (Azure Foundry)

Não há custo de licença — os pesos são MIT. Para quem usa o endpoint gerenciado do Azure Foundry (serverless, pay-per-token), os preços por 1M de tokens são:

| Modelo | Input (US$/1M) | Output (US$/1M) |
|---|---|---|
| **Phi-4** | **0,125** | **0,50** |
| **Phi-4-mini** | **0,075** | **0,30** |
| **Phi-4-multimodal** (texto e imagem) | **0,08** | **0,32** |

**Verificado em 10/12/2026** na [pricing do Foundry Models](https://azure.microsoft.com/en-us/pricing/details/ai-foundry-models/microsoft/): a página oficial lista os modelos e o contexto de 128K, mas renderiza os valores por JS (a leitura direta mostra "$-"). Os valores acima são os da tabela oficial, conforme a cópia indexada da própria página, e convergem em 5 listas de preço independentes (azurespeed, getmaxim, llmlearner, hokai, zmime) — preços mudam; confirme na fonte.

O **Phi-4-multimodal** unifica reconhecimento e tradução de fala, visão e texto, com vocabulário de 200 mil tokens e suporte a mais de 20 idiomas. O **Phi-4-mini** traz atenção *grouped-query* e chamada de função nativa.

## Lançamento

A linha Phi-4 sucede a Phi-3, ampliando as capacidades de raciocínio e adicionando as variantes **mini** e **multimodal**. A Microsoft mantém a estratégia de publicar os pesos abertos sob MIT a cada geração.

## Benchmarks

A Microsoft avalia o Phi-4 em benchmarks padrão — **MMLU** (conhecimento), **MATH** e **MGSM** (matemática), **GPQA** (ciência), **HumanEval** (código), **DROP** e **SimpleQA**. **Verificado em 24/09/2026** ([Azure — Phi](https://azure.microsoft.com/en-us/products/phi)). Os números por benchmark estão nos *model cards* oficiais; consulte-os e valide na sua tarefa ([como avaliar prompts em produção](/artigos/como-avaliar-prompts-em-producao/)). O argumento recorrente da linha é competir com modelos bem maiores em raciocínio e matemática — impressionante para o tamanho, mas confirme no seu caso.

## Modalidades e arquitetura

O foco é **eficiência**: modelos pequenos, com contexto de 128k no Phi-4 (confirmado na tabela oficial do Azure Foundry em 10/12/2026). O **Phi-4-multimodal** (5,6B) integra fala, visão e texto numa arquitetura única — raro num modelo tão compacto.

## Características de teste e limites

- **Raciocínio por tamanho:** a proposta central — SLMs que rendem em matemática, código e raciocínio acima do peso, ideais para rodar local ([IA local](/ia/ia-local/)).
- **Aberto e MIT:** licença permissiva, uso comercial livre, pesos no Hugging Face.
- **Multimodal compacto:** fala + visão + texto no Phi-4-multimodal.
- **Limite:** por serem pequenos, ficam atrás dos grandes em tarefas amplas e de contexto muito longo — a troca é custo e portabilidade.

## Para quem faz sentido

Faz sentido para **edge, dispositivos e aplicações locais** onde custo, latência e privacidade importam mais que a capacidade máxima — e para quem já usa Azure. Combine com [hardware para IA local](/ferramentas/hardware/). Para comparar com as demais famílias, veja o hub de [modelos de linguagem](/ia/modelos-de-linguagem/).
