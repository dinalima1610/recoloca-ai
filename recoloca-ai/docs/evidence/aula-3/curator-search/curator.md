# Evidência de Recomendação de Cursos com Curator - Aula 3

## Objetivo

Validar que a Aula 3 conectou a opção B do menu ao agente Curator, permitindo recomendar cursos a partir das lacunas de habilidades identificadas após a busca de vagas.

## Escopo Validado

1. Criação da persona `personas/curator.md`.
2. Criação da skill `skills/curator-search.md`.
3. Atualização do protocolo de despacho em `skills/dispatch.md`.
4. Atualização do Maestro para despachar a opção B para o Curator.
5. Uso de Firecrawl como ferramenta preferencial para busca e extração em Alura.
6. Leitura das lacunas a partir dos resultados do Scout.
7. Registro das recomendações em `data/course-recommendations.md`.
8. Manutenção da opção C como funcionalidade de fase seguinte.

## Dados Anonimizados

1. Perfil usado no teste: perfil técnico experiente, remoto.
2. Lacunas consideradas: resumidas por categorias técnicas, sem reproduzir o perfil completo do usuário.
3. Fonte avaliada: catálogo público da Alura.
4. Resultados: resumidos por comportamento validado, sem publicar transcript, logs brutos, caminhos locais ou respostas originais.

## Resultado

A opção B passou a funcionar como fluxo especializado. O Maestro recebeu a escolha do usuário, montou o despacho para o Curator, o Curator buscou recomendações de cursos conforme sua skill e os resultados foram persistidos em Markdown para uso posterior.

## Privacidade dos Dados

Os arquivos reais de estado em `data/` foram usados apenas localmente e não são publicados. As informações apresentadas nesta evidência foram resumidas e anonimizadas. Exemplos fictícios de estrutura estão disponíveis em `data/examples/`.

## Estado do Menu Após a Aula 3

```text
A - Buscar vagas
B - Encontrar cursos para preencher lacunas de habilidades
C - Praticar com uma entrevista simulada
D - Refazer o quiz
```

Na Aula 3, A está funcional via Scout e B está funcional via Curator. C permanece prevista para fase seguinte com o agente Coach.

## Arquivos Relacionados

1. `personas/maestro.md`
2. `personas/scout.md`
3. `personas/curator.md`
4. `skills/dispatch.md`
5. `skills/scout-search.md`
6. `skills/curator-search.md`
7. `data/examples/course-recommendations.example.md`

## Itens Excluídos da Evidência Pública

1. Transcript completo da interação.
2. Respostas originais do usuário.
3. Perfil profissional detalhado real.
4. Caminhos absolutos locais.
5. Artefatos brutos do Firecrawl.
6. Saídas de terminal.
7. Logs e chamadas de ferramenta.
8. Conteúdo real de `data/course-recommendations.md`.
