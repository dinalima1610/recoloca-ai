# Skill: Busca de Cursos na Alura (Curator)

Procedimento para buscar cursos em `alura.com.br` que complementam as
habilidades faltantes do usuário, usando a CLI firecrawl, com fallback para
acesso web nativo. Siga os passos na ordem. Esta skill é invocada pelo Curator
(persona em `personas/curator.md`), que por sua vez é despachado pelo Maestro via
`spawn_agent` (opção B do menu).

---

## Pré-requisitos

- Ler o perfil do usuário (habilidades atuais, área, nível, funções alvo) em
  `data/user-profile.md`.
- Ler os resultados do Scout (`data/job-search-results.md`) para obter as
  `habilidades_faltantes` por vaga.
- Se `data/job-search-results.md` não existir ou estiver vazio, retornar
  `estado: erro`, preencher `erros` e orientar o Maestro a pedir que o usuário
  execute a opção A primeiro.
- Verificar firecrawl: `firecrawl --status`.
- Confirmar que `FIRECRAWL_API_KEY` está definida.
- Criar a pasta de trabalho se necessário: `.firecrawl/` (já coberta pelo
  `.gitignore`).

---

## Passo 1 — Derivar habilidades faltantes

Usar as vagas do Scout como fonte das lacunas:

- Coletar todas as `habilidades_faltantes` de `data/job-search-results.md`.
- Normalizar (minúsculas, remover duplicatas por correspondência de string).
- Ranquear por frequência de ocorrência nas vagas (habilidade que falta em mais
  vagas = prioridade maior).
- Não derivar lacunas apenas pelo perfil no fluxo principal. Sem resultados do
  Scout, interromper com erro e pedir a execução da opção A primeiro.
- Limitar a ~5 habilidades faltantes prioritárias para a busca.

---

## Passo 2 — Montar a query por habilidade

Para cada habilidade faltante prioritária:

  query = "curso <habilidade> alura.com.br"

Exemplo: habilidade "NestJS" => "curso nestjs alura.com.br"

> **Endpoint de busca na Alura:** a busca interna de cursos fica em
> `https://www.alura.com.br/busca?query=<habilidade>` (NÃO use
> `/cursos-online/busca?...`, que retorna 404). Se essa URL mudar ou
> retornar 404, reporte no campo `erros` e tente o fallback web nativo
> buscando `"curso <habilidade> alura.com.br"` em mecanismo de busca.

---

## Passo 3 — Buscar (firecrawl)

Para cada habilidade (até 5):

```bash
firecrawl search "curso <habilidade> alura.com.br" --scrape --limit 5 \
  -o .firecrawl/curator-<habilidade>.json --json
```

- Se `--scrape` falhar, salvar ao menos o `search` (sem scrape).
- O JSON da busca deve ser analisado buscando campos como `url`, `título`,
  `descrição` e `trilha/formação` quando disponíveis.
- Convenção de pastas:
  - `.firecrawl/curator-<habilidade>.json` — resultados de busca por habilidade
  - `.firecrawl/curator-<habilidade>-scraped.json` — busca + scrape das páginas
  - `.firecrawl/<site>-curso.md` — conteúdo de um curso específico

Leitura parcimoniosa dos resultados (não ler arquivos inteiros):

```bash
wc -l .firecrawl/curator-nestjs.json
grep -n "title\|url\|description" .firecrawl/curator-nestjs.json | head -40
```

---

## Passo 4 — Fallback web nativo

Se `firecrawl --status` indicar que a ferramenta não está autenticada ou
falhar em tempo de execução, usar a **ferramenta de acesso web nativa** do
agente para buscar `"curso <habilidade> alura.com.br"` e extrair o conteúdo
das páginas. O procedimento é equivalente: buscar na Alura, extrair
título/carga_horaria/nível/trilha_formacao/descrição/link e devolver no formato
de saída.

Se a busca interna `https://www.alura.com.br/busca?query=<habilidade>`
retornar 404 ou página vazia, isso é um sinal de que o endpoint mudou:
- Reportar a falha no campo `erros` (ex.: "busca interna da Alura retornou
  404 para <habilidade>").
- Tentar o fallback web nativo buscando `"curso <habilidade> alura.com.br"`
  em mecanismo de busca e extrair os links de cursos da Alura que aparecerem.
- Nunca inventar cursos; se nada for encontrado, devolver `estado: erro` com
  o detalhe em `erros`.

Como recuperação adicional, usar `curl` ou `wget` apenas registrando as
limitações (sem renderização JS, possíveis bloqueios anti-bot, HTML bruto em
vez de markdown limpo). O método primário continua sendo `firecrawl search`.

> Nunca inventar dados quando ambas falharem — reportar no campo `erros`.

---

## Passo 5 — Extrair campos

De cada resultado da Alura, extrair:

- título
- link
- carga_horaria (quando disponível)
- nível (iniciante / intermediário / avançado)
- trilha_formacao (quando disponível)
- descricao (resumo curto)
- habilidade_relacionada (a habilidade faltante que o curso atende)

Se a página da Alura não informar o nível, não use `não informado` para cursos
recomendados. Classifique por heurística:

- `iniciante`: título ou descrição contém "introdução", "primeira aplicação",
  "fundamentos", "básico", "conhecendo", "começando" ou equivalente.
- `intermediário`: curso prático com API, CRUD, integração, aplicação completa,
  framework específico ou pressupõe conhecimento prévio.
- `avançado`: formação ou curso com escala, arquitetura, microsserviços,
  segurança, performance, mensageria, liderança técnica ou decisões de projeto.

Se o item for um catálogo amplo e não um curso/formação específico, use
`nível: variável por curso` e explique isso na descrição.

Quando uma página de curso individual merecer aprofundamento, executar:

```bash
firecrawl scrape <url> --format markdown -o .firecrawl/curso.md
```

para obter descrição, ementa e pré-requisitos completos. Se a extração de uma
URL falhar ou expirar, usar o título e a descrição do resultado da busca,
anotando a falha.

---

## Passo 6 — Filtrar e ranquear

- Manter cursos realmente da Alura (url contendo `alura.com.br`). Ordenar por
  (1) prioridade da habilidade faltante e (2) relevância do curso.
- Limitar a ~2 cursos por habilidade, ~5 no total.
- Agrupar por habilidade faltante para facilitar a leitura do usuário.
- Opcionalmente sugerir uma Formação/Trilha quando várias habilidades faltantes
  pertencerem a uma mesma trilha (anotar no campo `trilha_formacao`).
- Incluir obrigatoriamente uma seção final `Ordem sugerida`, priorizando
  frequência da lacuna nas vagas, dependências entre temas e progressão de
  nível.

---

## Passo 7 — Formatar saída

Retornar no envelope de resposta (seção "Formato de Saída" em
`personas/curator.md` e no plano da Aula 3), lista numerada agrupada por
habilidade faltante, sem tabelas markdown, com todos os níveis explícitos e com
a seção final `Ordem sugerida`.

---

## Tratamento de erros

- firecrawl falha => tentar web nativa.
- ambas falham => `estado: erro`, preencher `erros`.
- busca sem resultados para uma habilidade => reportar e sugerir termo
  alternativo (ex.: "nestjs" -> "nodejs", "angular" -> "frontend").
- scrape de uma URL falha => manter resultado parcial (título e descrição da
  busca) e anotar a falha.

---

## Detalhes de comando

Busca com scrape (recomendado):

```bash
firecrawl search "curso nestjs alura.com.br" \
  --scrape --limit 5 -o .firecrawl/curator-nestjs.json --json
```

Mapear URLs de cursos na Alura:

```bash
firecrawl map "https://www.alura.com.br" --search "cursos react"
```

Extração de um curso específico (quando o link merece aprofundamento):

```bash
firecrawl scrape "<url_do_curso>" -o .firecrawl/curso.md
```
