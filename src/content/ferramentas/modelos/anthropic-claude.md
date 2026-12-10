---
name: "Anthropic Claude"
description: "Família Claude da Anthropic (Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5): preços, benchmarks, contexto de 1M e o que muda no Claude Code com limites e mods"
pubDate: 2026-09-24
updatedDate: 2026-12-10
vendor: "Anthropic"
category: "Modelos de IA"
pricing: "Pago por token (API) + Claude.ai"
platforms: ["API", "Claude.ai", "AWS", "Google Cloud", "Azure"]
rating: 9.6
url: "https://www.anthropic.com"
featured: true
---

**Claude** é a família de modelos de linguagem da Anthropic, acessada pela API, pelo Claude.ai e pelas principais nuvens. São modelos **fechados**, reconhecidos por desempenho em código, trabalho agêntico de longo horizonte e fidelidade a instruções. A linha atual reúne os modelos 5.2 (Fable e Mythos), a família 5.5 (Opus, Sonnet e Haiku) e o Fable 5.1 anterior, todos com entrada de texto e imagem, saída em texto, uso de ferramentas e *thinking* adaptativo.

## Todos os modelos e preços

Preços de entrada/saída por 1 milhão de tokens. **Verificado em 10/12/2026** na [pricing oficial da Anthropic](https://docs.claude.com/en/docs/about-claude/pricing) — preços mudam; confirme na fonte.

| Modelo | Input (US$/1M) | Output (US$/1M) | Contexto | Saída máx. | Para quê |
|---|---|---|---|---|---|
| **Fable 5.2** | **8** | **40** | 1M | 128k | **Raciocínio e agêntico exigente (novo)** |
| **Mythos 5.2** | **8** | **40** | 1M | 128k | **Novo modelo da linha 5.2** |
| Fable 5.1 | 10 | 50 | 1M | 128k | Raciocínio e agêntico exigente (anterior) |
| Opus 5.5 | 4 | 20 | 1M | 128k | Código longo e trabalho de conhecimento |
| Sonnet 5.5 | 2 | 10 | 1M | 128k | Rápido e barato para tarefas bem delimitadas e código |
| **Haiku 5.5** | **0,10 / 0,50¹** | **0,50 / 2,50¹** | — | — | **O mais rápido, quase-fronteira (substitui o Haiku 4.5)** |

¹ Preço do Haiku 5.5 por faixa de tamanho do prompt: até 100k tokens, US$ 0,10 de entrada e US$ 0,50 de saída; acima de 100k, US$ 0,50 e US$ 2,50. Contexto e saída máxima não confirmados na pricing oficial em 10/12/2026. Cache do Fable 5.2: US$ 0,20 por milhão de tokens em cache hit. Cache do Sonnet 5.5: **US$ 0,10 em cache hit** (não US$ 0,20, como dizia a versão anterior desta página) e US$ 2,50 em escrita.

A escala vai do **Haiku 5.5** (mais rápido e barato) ao **Fable 5.2** (raciocínio de ponta), com **Opus** e **Sonnet** no meio. Modelos anteriores (Sonnet 5, Opus 5, Opus 4.x, Sonnet 4.x) seguem disponíveis como *legacy*, com uma exceção já marcada: em **30/09/2026** a Anthropic avisou que o **Claude Sonnet 4.5** (`claude-sonnet-4-5-20250929`) será **aposentado na API em 30/11/2026**, com o `claude-sonnet-5-5` como substituto recomendado ([página de descontinuações](https://platform.claude.com/docs/en/about-claude/model-deprecations)). Quem ainda chama o Sonnet 4.5 deve revisar o [checklist de migração para o Sonnet 5.5](/noticias/claude-sonnet-5-5-lancamento-preco-o-que-muda/).

## Lançamento

**Claude Fable 5.2 e Mythos 5.2** são os modelos novos da linha, listados na pricing oficial em 10/12/2026 a US$ 8 de entrada e US$ 40 de saída por milhão de tokens — mais baratos que o Fable 5.1 (US$ 10 / US$ 50). O **Haiku 5.5** substitui o Haiku 4.5 (US$ 1 / US$ 5), com preço por faixa a partir de US$ 0,10 / US$ 0,50.

**Claude Opus 5.5** foi anunciado em **22 de setembro de 2026**, abrindo a família Claude 5.5. Segundo a Anthropic, entrega o nível do Fable 5.1 na maior parte do trabalho e custa cerca de **40% menos** para operar que o Opus 5. Está disponível na API, no Claude.ai e nas nuvens AWS, Google Cloud e Azure.

**Claude Sonnet 5.5** foi lançado em **28 de setembro de 2026**, como segundo modelo da família Claude 5.5. Mantém o preço do Sonnet 5 (US$ 2/US$ 10 por milhão de tokens; cache: US$ 0,10 leitura e US$ 2,50 escrita), mas, segundo a Anthropic, gera respostas mais de 30% mais rápido e custa até 30% menos por tarefa por usar menos tokens. Marcou 70,6% no Terminal-Bench 4.0, acima do Opus 5.5 nesse teste, e 55,5% no CursorBench 4.0 ([anúncio oficial](https://www.anthropic.com/claude-sonnet-5-5)). O ID na API é `claude-sonnet-5-5`, e a migração tem mudanças que quebram código (`thinking: disabled` e `tool_choice` forçado passam a dar erro 400). Detalhes, benchmarks e checklist de migração: [Claude Sonnet 5.5: lançamento, preço e o que muda](/noticias/claude-sonnet-5-5-lancamento-preco-o-que-muda/).

## Claude Code e disponibilidade em ferramentas de código (setembro e outubro de 2026)

O **Claude Code** é o agente de código da Anthropic: roda no terminal e em IDEs (VS Code, Cursor e outros forks do VS Code, e JetBrains) e usa os modelos Claude para ler o repositório, editar arquivos e executar comandos. Nos planos **Pro** e **Max**, o uso do Claude Code e do Claude (web, desktop e celular) conta contra **o mesmo limite**, segundo a [central de ajuda da Anthropic](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan). O comando `/status` mostra quanto resta da cota.

**Novidade de 25/09/2026:** ao atingir o limite de sessão de 5 horas no meio de uma tarefa, o Claude Code agora tenta encontrar um ponto de parada controlado em vez de cortar no meio de uma edição, usando uma cota pequena e fixa retirada do limite semanal. Durante a implantação, vale uma vez por semana no plano Pro e toda vez que o limite é atingido nos planos Max e Team Premium ([anúncio oficial](https://x.com/ClaudeDevs/status/2103561342057943314)). Detalhes e o que muda na prática: [Claude Code muda limite de uso de 5 horas](/noticias/claude-code-limite-de-uso-5-horas-parada-controlada/).

**Novidade de 01/10/2026 — mods:** o Claude Code passou a aceitar **mods**, plugins com funções em JavaScript ou TypeScript que rodam dentro do próprio agente e reagem a eventos como tool calls, prompts e o desenho da interface. Um mod pode reescrever um prompt, bloquear ou alterar uma chamada de ferramenta, aprovar uma permissão, remover segredos da saída de uma ferramenta e criar painéis e comandos `/` próprios. Exige o **Claude Code v2.1.287 ou superior** e vem ligado por padrão; instala-se como plugin, com `/plugin install nome@marketplace` ([anúncio oficial](https://claude.com/blog/claude-code-mods), [documentação](https://code.claude.com/docs/en/plugins/mods/overview)). Mods **não rodam em sandbox**: têm o mesmo acesso à máquina que o Claude Code, por isso a Anthropic recomenda instalar só de fontes confiáveis e auditar com `claude plugin validate`. Empresas podem bloquear mods de usuários com a opção `allowManagedModsOnly` em managed settings. Como funcionam, como criar um e o que muda na segurança: [Claude Code ganha mods: o que são e o que muda](/noticias/claude-code-mods-lancamento-o-que-muda/).

**Opus 5.5 no GitHub Copilot:** desde 22/09/2026, o Claude Opus 5.5 está disponível no GitHub Copilot para os planos Pro+, Max, Business e Enterprise ([GitHub Changelog](https://github.blog/changelog/2026-09-25-github-copilot-weekly-releases-september-21/)). Para comparar editores e agentes, veja [melhores editores de código com IA](/comparativos/melhores-editores-codigo-ia/).

**Sonnet 5.5 no GitHub Copilot:** desde 28/09/2026, o Claude Sonnet 5.5 está disponível de forma geral no GitHub Copilot para os planos Pro, Pro+, Max, Business e Enterprise; em planos corporativos, o administrador precisa habilitar o modelo ([GitHub Changelog](https://github.blog/changelog/2026-09-28-claude-sonnet-5-5-in-github-copilot/)). No Claude Code e nos apps, o esforço padrão do Sonnet 5.5 é Medium; na API, High.

**Opus 4.7 fora do GitHub Copilot:** em 02/10/2026, o GitHub descontinuou o Claude Opus 4.7 em todas as experiências do Copilot e indicou o Claude Opus 5.5 como substituto. Em planos corporativos, o administrador pode precisar habilitar o novo modelo nas políticas do Copilot ([GitHub Changelog](https://github.blog/changelog/2026-10-02-selected-models-in-github-copilot-deprecated/)).

## Benchmarks (Opus 5.5)

Resultados divulgados pela Anthropic para o Opus 5.5. **Verificado em 24/09/2026** ([Claude Opus 5.5](https://www.anthropic.com/claude-opus-5-5)). Números entre marcas diferentes não são diretamente comparáveis — cada uma roda os testes no próprio ambiente.

| Benchmark | Opus 5.5 | O que mede |
|---|---|---|
| Terminal-Bench 4.0 | 66,4% | Código agêntico em terminal |
| CursorBench 4.0 | 57,8% | Código agêntico |
| Humanity's Last Exam (c/ ferramentas) | 67,7% | Raciocínio multidisciplinar |
| OSWorld 2.1 | 81,8% | Uso de computador (parcial) |
| GDPval-AA v2.1 | 1846 Elo | Trabalho de conhecimento (44 profissões) |
| Chartography (c/ ferramentas) | 89,0% | Leitura de gráficos |

A própria Anthropic observa que, nesse nível de capacidade, "margens de benchmark são um guia menos confiável para diferenças no mundo real" — mais um motivo para validar na sua tarefa.

### Sonnet 5.5 contra Opus 5.5

Dados da Anthropic, **verificados em 29/09/2026** ([Claude Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5)).

| Benchmark | Sonnet 5.5 | Opus 5.5 |
| --- | --- | --- |
| Terminal-Bench 4.0 | 70,6% | 66,4% |
| CursorBench 4.0 | 55,5% | 57,8% |
| Humanity's Last Exam (c/ ferramentas) | 64,5% | 67,7% |
| OSWorld 2.1 (parcial) | 80,1% | 81,8% |
| GDPval-AA v2.1 | 1844 Elo | 1846 Elo |

Pelo preço por token, o Sonnet 5.5 custa metade do Opus 5.5. A Anthropic ainda recomenda o Opus para trabalho complexo e aberto.

## Modalidades e arquitetura

Todos os modelos atuais aceitam **texto e imagem** na entrada e produzem texto, com **uso de ferramentas** e **1M de tokens de contexto** (exceto o Haiku 5.5, cujo contexto não foi confirmado na pricing oficial em 10/12/2026 — ver tabela). O diferencial de operação é o *thinking* adaptativo: o modelo decide quanto "pensar" antes de responder, ajustável por um parâmetro de esforço — útil em tarefas de raciocínio, dispensável em tarefas simples.

## Características de teste e limites

- **Código e agentes:** o ponto mais forte da família — Opus e Fable lideram em benchmarks de código agêntico e trabalho de longo horizonte.
- **Fidelidade a instruções:** Claude tende a seguir o prompt com literalidade; bom para pipelines previsíveis, exige prompts claros.
- **Custo:** Haiku e Sonnet cobrem alto volume barato; reserve Opus/Fable para o que realmente exige a fronteira.
- **Limite:** benchmark não substitui teste próprio — ver [como avaliar prompts em produção](/artigos/como-avaliar-prompts-em-producao/).

## Para quem faz sentido

Boa escolha quando código, agentes que rodam por muitos passos e obediência precisa ao prompt são prioridade — e quando você quer 1M de contexto sem premium. Para tirar mais de qualquer Claude, veja [engenharia de prompt](/ia/engenharia-de-prompt/); para comparar com GPT, Gemini e Llama, o hub de [modelos de linguagem](/ia/modelos-de-linguagem/).
