---
slug: pt-br/real-world-development/cli
title: "CLI do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O **[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** leva o GitHub Copilot ao terminal como um assistente de programação baseado em agentes. Ele explora bases de código, gera código, executa comandos e se conecta a ferramentas externas, tudo pela linha de comando, para que você mantenha o foco sem alternar para um editor gráfico.

Neste workshop, você começará instalando o Copilot CLI e adicionando avaliações por estrelas ao catálogo. Em seguida, partirá de uma issue para planejar e implementar a filtragem, e orientará o agente com instruções personalizadas e skills reutilizáveis. Você usará o servidor MCP do Playwright para testar o recurso em um navegador real, criará um agente personalizado de QA para reunir as evidências e usará o Agent Merge para mesclar o pull request. Por fim, explorará comandos de barra para gerenciar contexto, modelos, compartilhamento e delegação opcional à nuvem. Você também pode seguir uma [série opcional de três módulos com o GitHub Copilot CLI e o Foundry][foundry] para preparar um modelo, criar e implantar um agente hospedado e conectá-lo ao site.

## Lições

| Lição | Tópico | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie seu repositório e Codespace |
| [1. Instalar o Copilot CLI][ex1] | Instalação | Instale e autentique o Copilot CLI |
| [2. Adicionar avaliações por estrelas][ex2] | Primeiro recurso | Faça uma alteração pequena e abra seu primeiro pull request |
| [3. Modos de agente][ex3] | Planejamento | Use Plan e Autopilot para implementar a filtragem |
| [4. Instruções personalizadas][ex4] | Contexto | Atualize as instruções do repositório e aplique-as ao recurso |
| [5. Skills de agente][ex5] | Skills | Personalize uma skill reutilizável de verificações |
| [6. Validar com o Playwright MCP][ex6] | Ferramentas externas | Use um navegador para verificar o recurso |
| [7. Criar e usar um agente de QA][ex7] | Agentes personalizados | Reúna requisitos, verificações e evidências do navegador |
| [8. Criar e mesclar o PR do recurso][ex8] | Pull requests | Revise as alterações e use o Agent Merge |
| [9. Comandos de barra][ex9] | Recursos da CLI | Explore contexto, modelos, compartilhamento e delegação opcional |
| [10. Encerramento e próximos passos][ex10] | Resumo | Recapitule o fluxo de trabalho e continue aprendendo |
| [Opcional: Incorporar o Foundry][foundry] | Agentes hospedados | Prepare um modelo, crie e implante um Backer Concierge baseado no catálogo e conecte-o ao site |

## Pré-requisitos

Antes de participar deste workshop, verifique se você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] Familiaridade básica com operações de terminal e linha de comando
- [ ] O Git instalado e configurado

> [!TIP]
> Não tem um plano pago? Estudantes verificados podem obter o GitHub Copilot gratuitamente pelo [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui os recursos de agente, MCP, revisão de código e Copilot CLI usados neste workshop, portanto você pode concluir todos os percursos com ele.

> [!NOTE]
> Se você usa o Copilot Business ou Enterprise, confirme com o administrador se o Copilot CLI está habilitado para sua organização.

## Começar

[**Comece pela Lição 0: Pré-requisitos →**][ex0]

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
[callout-student-plan-education]: https://github.com/education/students
