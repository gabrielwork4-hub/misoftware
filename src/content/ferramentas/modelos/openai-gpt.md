---
name: "OpenAI GPT"
description: "A família de modelos GPT da OpenAI — linha GPT-6.2 (Astra e Sol), GPT-6.1 Sol, Luna, GPT-5.6, GPT-5.5 e os modelos de raciocínio da série o — com preços por token e benchmarks verificados em fonte oficial."
pubDate: 2026-09-24
updatedDate: 2026-12-10
vendor: "OpenAI"
category: "Modelos de IA"
pricing: "Pago por token (API) + ChatGPT"
platforms: ["API", "ChatGPT", "Azure"]
rating: 9.5
url: "https://openai.com"
featured: true
---

A família **GPT** da OpenAI é o conjunto de modelos de linguagem por trás do ChatGPT e da API da OpenAI. São modelos **fechados** (acessados por API ou pelos produtos ChatGPT), com o ecossistema de ferramentas mais amplo do mercado. O flagship atual é o **GPT-6.2 Astra** (US$ 8 de entrada e US$ 40 de saída por milhão de tokens), mais barato que o GPT-6 Astra anterior. A linha se organiza em três blocos: a geração **GPT-6.2/6.1/6** (topo), a geração anterior **GPT-5.6/5.5** e os modelos de raciocínio da **série o**.

## Todos os modelos e preços

Preços por 1 milhão de tokens, nível padrão, contexto curto. **Verificado em 10/12/2026** na [pricing oficial da OpenAI](https://platform.openai.com/docs/pricing) — preços mudam; confirme na fonte.

| Modelo | Input (US$/1M) | Input em cache (US$/1M) | Output (US$/1M) | Para quê |
|---|---|---|---|---|
| **GPT-6.2 Astra** | **8** | **0,40** | **40** | **Flagship atual: máxima capacidade, alinhamento** |
| **GPT-6.2 Sol** | **2** | **0,10** | **10** | **Código, uso de computador e trabalho agêntico (atual)** |
| GPT-6 Astra | 10 | 1 | 50 | Máxima capacidade, alinhamento (anterior) |
| **GPT-6.1 Sol** | **2** | **0,10** | **10** | Código, uso de computador e trabalho agêntico (atual) |
| GPT-6 Sol | 2 | 0,20 | 10 | Versão anterior do Sol (substituída pelo 6.1) |
| GPT-6 Luna | 0,10 | 0,01 | 0,50 | Alto volume, tarefas focadas |
| GPT-5.6 Sol | 4 | — | 20 | Geração anterior, capaz |
| GPT-5.6 Terra | 2 | — | 12 | Intermediário 5.6 |
| GPT-5.6 Luna | 0,20 | — | 1,20 | Econômico 5.6 |
| GPT-5.5 | 5 | — | 30 | Contexto até 272k |
| o1 | 15 | — | 60 | Raciocínio (1ª geração) |
| o1-pro | 150 | — | 600 | Raciocínio máximo |
| o3 | 2 | — | 8 | Raciocínio custo-benefício |
| o3-pro | 20 | — | 80 | Raciocínio pesado |
| o3-mini | 1,10 | — | 4,40 | Raciocínio econômico |

Nos níveis **Batch** e **Flex**, os preços da linha GPT-6 caem pela metade (GPT-6.1 Sol: US$ 1 / US$ 0,05 / US$ 5). Pedidos de **contexto longo** custam o dobro na entrada (GPT-6.1 Sol: US$ 4 / US$ 0,20 / US$ 15). O traço (—) na coluna de cache indica valor não conferido nesta atualização. GPT-6 Sol, GPT-6 Luna, GPT-6.1 Terra, GPT-5.6 e GPT-5.5 não foram confirmados na pricing oficial nesta leitura (10/12/2026); os valores acima são mantidos com a verificação anterior, de 02/10/2026.

A nomenclatura da linha GPT-6 segue três nomes: **Astra** (capacidade máxima), **Sol** (código/agêntico) e **Luna** (alto volume, mais barato) — o mesmo padrão se repete em GPT-5.6.

## Lançamento

**GPT-6.2 Astra** é o flagship atual da linha, listado na pricing oficial em 10/12/2026 a US$ 8 de entrada (US$ 0,40 em cache) e US$ 40 de saída por milhão de tokens — mais barato que o GPT-6 Astra (US$ 10 / US$ 50). O **GPT-6.2 Sol** acompanha o mesmo preço do GPT-6.1 Sol (US$ 2 / US$ 0,10 / US$ 10).

**GPT-6 Astra** foi anunciado em **3 de setembro de 2026** como o modelo mais capaz e alinhado da OpenAI. Em **22 de setembro de 2026**, a família ganhou **GPT-6 Sol** (código e fluxos agênticos) e **GPT-6 Luna** (alto volume), a preços por token menores que os da geração GPT-5.6.

Em **29 de setembro de 2026**, no DevDay, a OpenAI lançou o **GPT-6.1 Sol** (`gpt-6.1-sol`), uma atualização do GPT-6 Sol com ganhos em código agêntico, uso de computador e trabalho profissional. O preço padrão de entrada e saída não mudou, e a entrada em cache caiu pela metade, para US$ 0,10 por milhão de tokens. Segundo a OpenAI, o modelo empata com o GPT-6 Astra no DeepSWE v1.1 a cerca de um quinto do custo. Ele está na API e no ChatGPT Work e Codex (Plus, Pro, Business, Enterprise e Edu), mas ainda não no Chat. Detalhes, benchmarks e um exemplo de custo na notícia [GPT-6.1 Sol: lançamento, preço e o que muda na API](/noticias/gpt-6-1-sol-lancamento-preco-o-que-muda/).

## Novidades de setembro/outubro de 2026

- **GPT-6.1 Sol (29/09/2026):** novo Sol, mesmo preço por token, cache 50% mais barato. Veja a [notícia completa](/noticias/gpt-6-1-sol-lancamento-preco-o-que-muda/) ([fonte oficial](https://openai.com/index/introducing-gpt-6-1-sol/)).
- **Ultrafast (29/09/2026):** nível de velocidade premium com até 8x mais tokens por segundo no Codex e até 6x na API. Disponível para o GPT-6 Astra (parâmetro `service_tier="ultrafast"`, US$ 60 / US$ 300 por milhão de tokens em contexto curto); para o 6.1 Sol, "em breve" ([guia oficial](https://developers.openai.com/api/docs/guides/ultrafast-mode)).
- **Agents API com uso de computador (29/09/2026):** agentes que operam software pela interface, com infraestrutura hospedada pela OpenAI ([resumo do DevDay](https://openai.com/index/devday-2026-recap/)).
- **Codex CLI renovado (29/09/2026):** nova versão anunciada no mesmo DevDay ([recap do DevDay 2026](https://openai.com/index/devday-2026-recap/)).

## Benchmarks (GPT-6 Astra)

Resultados divulgados pela OpenAI para o flagship. **Verificado em 24/09/2026** ([GPT-6 Astra](https://openai.com/index/gpt-6-astra/), system card). Compare com cautela: cada fornecedor roda os testes no seu próprio ambiente, então números entre marcas diferentes não são diretamente comparáveis.

| Benchmark | GPT-6 Astra | O que mede |
|---|---|---|
| GPQA Diamond | 96,0% | Raciocínio científico nível pós-graduação |
| DeepSWE v1.1 | 74% | Engenharia de software (recorde à época) |
| Terminal-Bench 4.0 | 57,9% | Código agêntico em terminal |

A OpenAI destaca a **eficiência**: no Terminal-Bench 4.0, Astra atinge 57,9% com custo por tarefa estimado menor que o de concorrentes diretos.

## Modalidades e arquitetura

As linhas GPT-6 e GPT-5.6 aceitam **texto e imagem** na entrada (visão), com saída em texto. A janela de contexto não é detalhada na pricing oficial para toda a linha; o GPT-5.5 é documentado com contexto de **até 272k tokens**. A série **o** (o1, o3) é otimizada para raciocínio explícito em várias etapas — o modelo "pensa" antes de responder, ao custo de mais tokens e latência.

## Características de teste e limites

- **Uso geral e agêntico:** a linha GPT-6 cobre a maioria das tarefas; o **GPT-6.1 Sol** é o recomendado para código e agentes. A OpenAI ainda indica o **Astra** para as tarefas científicas mais difíceis (68,1% no Terminal-Bench Science 0.1, a maior nota entre os modelos testados).
- **Raciocínio:** para matemática, lógica e decisões condicionais, a série o costuma render mais que os modelos GPT de mesmo preço — mas infla custo em tarefas simples.
- **Alto volume:** os tiers **Luna** cortam o custo em uma ordem de grandeza; ideais para classificação e extração em escala.
- **Limite:** benchmark alto não garante acerto na *sua* tarefa. Valide no seu conjunto de casos, como em [como avaliar prompts em produção](/artigos/como-avaliar-prompts-em-producao/).

## Para quem faz sentido

Vale quando você quer o ecossistema mais completo — ChatGPT, API madura, ampla oferta de ferramentas e tiers do flagship ao econômico. Para escrever e manter prompts com previsibilidade, comece por [engenharia de prompt](/ia/engenharia-de-prompt/); para comparar com Claude, Gemini e Llama, veja o hub de [modelos de linguagem](/ia/modelos-de-linguagem/).
