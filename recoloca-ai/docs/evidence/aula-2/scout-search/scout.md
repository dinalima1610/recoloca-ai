# Evidência de Busca de Vagas com Scout - Aula 2

## Objetivo

Validar que a Aula 2 conectou a opção A do menu ao agente Scout, permitindo uma busca de vagas orquestrada pelo Maestro.

## Escopo Validado

1. Criação da persona `personas/scout.md`.
2. Criação da skill `skills/scout-search.md`.
3. Atualização do protocolo de despacho em `skills/dispatch.md`.
4. Atualização do Maestro para despachar a opção A para o Scout.
5. Uso de Firecrawl como ferramenta preferencial de busca e extração.
6. Registro dos resultados mais recentes em `data/job-search-results.md`.
7. Manutenção das opções B e C como funcionalidades de fases seguintes.

## Dados Anonimizados

1. Perfil usado no teste: perfil técnico experiente, remoto.
2. Consulta de busca: derivada de área, senioridade e stack do perfil, sem reproduzir a lista completa de habilidades do usuário.
3. Fontes avaliadas: portais públicos de vagas.
4. Resultados: resumidos por comportamento validado, sem publicar transcript, logs brutos ou caminhos locais.

## Resultado

A opção A passou a funcionar como fluxo especializado. O Maestro recebeu a escolha do usuário, montou o despacho para o Scout, o Scout executou a busca conforme sua skill e os resultados foram persistidos em Markdown para uso posterior.

## Privacidade dos Dados

Os arquivos reais de estado em `data/` foram usados apenas localmente e não são publicados. As informações apresentadas nesta evidência foram resumidas e anonimizadas. Exemplos fictícios de estrutura estão disponíveis em `data/examples/`.

## Estado do Menu Após a Aula 2

```text
A - Buscar vagas
B - Encontrar cursos para preencher lacunas de habilidades
C - Praticar com uma entrevista simulada
D - Refazer o quiz
```

Na Aula 2, A está funcional via Scout. B e C permanecem previstas para fases seguintes com os agentes Curator e Coach.

## Arquivos Relacionados

1. `personas/maestro.md`
2. `personas/scout.md`
3. `skills/dispatch.md`
4. `skills/scout-search.md`
5. `data/examples/job-search-results.example.md`

## Itens Excluídos da Evidência Pública

1. Transcript completo da interação.
2. Respostas originais do usuário.
3. Perfil profissional detalhado real.
4. Caminhos absolutos locais.
5. Artefatos brutos do Firecrawl.
6. Saídas de terminal.
7. Logs e chamadas de ferramenta.
