---
title: "DevOps: CI/CD, deploy e observabilidade"
description: "DevOps na prática: pipeline com etapas claras, ambientes e secrets separados, deploy com rollback e observabilidade."
pubDate: "2026-09-22"
updatedDate: "2026-12-10"
author: "gabriel-barboza"
category: "Desenvolvimento"
silo: desenvolvimento
kind: "hub"
canonicalPath: "/desenvolvimento/devops/"
primaryKeyword: "DevOps e entrega contínua"
draft: false
sources:
  - "https://docs.github.com/en/actions"
  - "https://docs.docker.com/"
faq:
  - q: "O que um pipeline de CI/CD precisa validar?"
    a: >-
      Lint, testes, build, artefato e deploy, com fronteiras claras e feedback
      rápido primeiro. O que roda em cada etapa segue a pirâmide de testes —
      e o pipeline bloqueia a publicação quando falhas relevantes permanecem.
  - q: "Como separar ambientes sem vazar secrets?"
    a: >-
      Configuração isolada por ambiente e segredos por mecanismo seguro —
      nunca no código ou no log — com permissões mínimas e identidade de
      curta duração quando disponível. Um vazamento raramente vem de um ataque
      sofisticado; vem de um token com permissão demais impresso num log.
  - q: "O que é deploy blue-green e canary?"
    a: >-
      Blue-green mantém dois ambientes idênticos e troca entre eles
      instantaneamente; canary libera a nova versão para uma fração dos
      usuários antes de todos. Os dois reduzem o risco de cada publicação, e
      infraestrutura como código torna os ambientes reprodutíveis.
  - q: "Deploy sem rollback é seguro?"
    a: >-
      Não. Deploy sem rollback definido é aposta: antes de automatizar a
      entrega, saiba como desfazê-la — qual artefato anterior restaurar, qual
      a condição de voltar atrás e quem decide e executa.
---

DevOps conecta desenvolvimento e operação por automação, feedback rápido e responsabilidade compartilhada. O objetivo não é ter muitas ferramentas — é reduzir o tempo entre escrever código e vê-lo funcionando em produção com segurança, e o tempo entre uma falha e a recuperação. Duas métricas resumem a saúde: frequência de entrega e tempo de recuperação.

## O pipeline como porta de qualidade

Um pipeline confiável executa validações antes do deploy e deixa rastros do que foi publicado. As etapas mínimas — lint, testes, build, artefato e deploy — devem ter fronteiras claras e feedback rápido primeiro. Veja [CI/CD com GitHub Actions e Docker](/artigos/pipelines-cicd-github-actions-docker/) para a implementação, e conecte com a [pirâmide de testes](/artigos/piramide-de-testes-pratica/) para decidir o que roda em cada etapa.

## Ambientes e secrets

Separe desenvolvimento, teste e produção com configuração isolada. Trate segredos por mecanismo seguro (nunca no código ou no log), aplique permissões mínimas e prefira identidade de curta duração quando disponível. Um vazamento de secret raramente vem de um ataque sofisticado — vem de um token com permissão demais impresso num log.

## Deploy seguro e reversível

| Elemento | Pergunta que responde |
|---|---|
| Artefato imutável | o que exatamente foi publicado? |
| Condição de rollback | quando voltar atrás automaticamente? |
| Artefato anterior | para onde voltar? |
| Responsável | quem decide e executa? |

Estratégias como **blue-green** (dois ambientes idênticos, com troca instantânea) e **canary** (liberar para uma fração dos usuários antes de todos) reduzem o risco de cada publicação. Tratar a infraestrutura como código (IaC) — com ferramentas como Terraform — torna os ambientes reprodutíveis e versionados. Deploy sem rollback definido é aposta: antes de automatizar a entrega, saiba como desfazê-la.

## Observabilidade fecha o ciclo

Automação de entrega sem observabilidade é entregar às cegas. Monitore logs, métricas, traces e SLOs para saber se o deploy melhorou ou piorou o sistema — o tema é aprofundado em [observabilidade para aplicações web](/artigos/observabilidade-para-aplicacoes-web/). As referências do [GitHub Actions](https://docs.github.com/en/actions) e do [Docker](https://docs.docker.com/) cobrem a parte de automação e empacotamento.

## Trilha deste cluster

Implemente o pipeline em [CI/CD com GitHub Actions e Docker](/artigos/pipelines-cicd-github-actions-docker/), decida a cobertura com a [pirâmide de testes](/artigos/piramide-de-testes-pratica/) e instrumente com [observabilidade](/artigos/observabilidade-para-aplicacoes-web/). Volte ao pilar de [desenvolvimento de software](/desenvolvimento/).
