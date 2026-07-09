# Evidência de Adoção da Persona Maestro - Aula 1

## Objetivo

Validar que o agente principal adotou a persona Maestro e executou o fluxo inicial de recolocação e carreira previsto para a Aula 1.

## Escopo Validado

1. Leitura das instruções do projeto em `AGENTS.md`.
2. Adoção da persona definida em `personas/maestro.md`.
3. Verificação do estado do quiz em `data/personality-quiz.md`.
4. Condução do quiz de perfil até a conclusão.
5. Geração de perfil consolidado em `data/user-profile.md`.
6. Apresentação do menu principal A/B/C/D.
7. Respeito ao escopo da Aula 1: as opções A, B e C foram apresentadas como funcionalidades de fases seguintes.

## Dados Anonimizados

1. Área de interesse: perfil técnico generalista.
2. Nível de experiência: perfil experiente.
3. Modalidade: remoto.
4. Localização: não informada de forma identificável.
5. Objetivo de carreira: crescimento técnico.
6. Stack: resumida por categorias técnicas, sem lista completa de tecnologias do usuário.

## Resultado

A primeira etapa funcionou do início ao fim. O Maestro atuou como ponto único de contato, coletou o perfil, persistiu o estado em arquivos Markdown e apresentou o menu principal sem executar tarefas especializadas fora do escopo da Aula 1.

## Privacidade dos Dados

Os arquivos reais de estado em `data/` foram usados apenas localmente e não são publicados. As informações apresentadas nesta evidência foram resumidas e anonimizadas. Exemplos fictícios de estrutura estão disponíveis em `data/examples/`.

## Menu Validado

```text
A - Buscar vagas
B - Encontrar cursos para preencher lacunas de habilidades
C - Praticar com uma entrevista simulada
D - Refazer o quiz
```

Na Aula 1, A, B e C permaneceram previstas para fases seguintes com os agentes Scout, Curator e Coach.

## Arquivos Relacionados

1. `AGENTS.md`
2. `personas/maestro.md`
3. `skills/dispatch.md`
4. `data/examples/personality-quiz.example.md`
5. `data/examples/user-profile.example.md`

## Itens Excluídos da Evidência Pública

1. Transcript completo da interação.
2. Respostas originais do usuário.
3. Perfil profissional detalhado real.
4. Caminhos absolutos locais.
5. Saídas de terminal.
6. Logs e chamadas de ferramenta.
