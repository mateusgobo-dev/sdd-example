CONTRIBUTING

Obrigado por contribuir! Este documento descreve o fluxo de contribuição e as expectativas da equipe.

1) Antes de começar
- Busque por issues existentes e, se relevante, abra uma issue descrevendo a proposta.
- Crie uma branch com nome descritivo seguindo a convenção da equipe (ex.: feature/ISSUE-123-short-description).

2) Desenvolvimento e TDD
- Siga TDD: escreva um teste que falha primeiro, implemente o código mínimo para fazer passar, depois refatore.
- Escreva testes unitários para lógica de domínio e testes de integração para adapters/ports.
- Execute os testes localmente usando a ferramenta de build do projeto (Maven ou Gradle):
  - Maven: mvn test
  - Gradle: ./gradlew test

3) Commit e mensagens
- Use mensagens de commit claras e descritivas. Referencie a issue no corpo do commit quando aplicável.
- Mantenha commits focados e fáceis de revisar.

4) Pull request
- Preencha a PR usando o template em .github/pull_request_template.md
- Garanta que todos os testes passem e que o CI esteja verde antes de solicitar revisão.
- Atribua pelo menos um revisor. Alterações de alto risco devem ter dois revisores.

5) Código, estilo e revisão
- Siga os princípios de Clean Code e SOLID.
- Mantenha separação entre domain, application, infrastructure e presentation.
- Use interfaces para comunicar pacotes e reduzir acoplamento.
- Verificações do revisor:
  - Cobertura de testes para novos comportamentos
  - Correção do escopo das mudanças
  - Segurança e tratamento de dados sensíveis
  - Nomes e documentação adequados

6) Segurança e segredos
- Não coloque segredos em commits. Use ferramentas de gestão de segredos.
- Escaneie dependências para vulnerabilidades e corrija findings críticos/altos.

7) Diagramas e documentação
- Coloque diagramas em docs/diagrams/ (ex.: docs/diagrams/hexagonal-architecture.svg)
- Atualize docs/architecture.md ao fazer alterações estruturais significativas.

8) Recursos adicionais
- Arquivos de políticas e checklists: .github/prompts/speckit.constitution.detailed.prompt.md

Obrigado por melhorar o projeto!