# Skill: Busca de Vagas (Scout)

Procedimento para buscar vagas de emprego em tecnologia usando a CLI firecrawl,
com fallback para acesso web nativo. Siga os passos na ordem. Esta skill é
invocada pelo Scout (persona em `personas/scout.md`), que por sua vez é
despachado pelo Maestro via `spawn_agent` (opção A do menu).

---

## Pré-requisitos

- Ler o perfil do usuário (área, nível, stack, modalidade, localização,
  funções alvo) em `data/user-profile.md`.
- Verificar firecrawl: `firecrawl --status`.
- Confirmar que `FIRECRAWL_API_KEY` está definida.
- Criar a pasta de trabalho se necessário: `.firecrawl/` (já coberta pelo
  `.gitignore`).

---

## Passo 1 — Montar a query

Combinar funções alvo + stack + localização em termos de busca.

Exemplo: perfil Backend / Pleno / Python / São Paulo =>
  query = "vagas desenvolvedor backend python pleno sao paulo"

Também pode usar o formato:
  query = "vagas [area_de_interesse] [localizacao]"

Para buscas por portal específico, anexe o operador `site:`:
  query = "vagas [função_alvo] [stack] [local] site:[portal]"

---

## Passo 2 — Buscar (firecrawl)

Para cada portal obrigatório (indeed, infojobs, glassdoor):

```bash
firecrawl search "<query> site:<portal>" --scrape --limit 5 \
  -o .firecrawl/scout-<portal>-<q>.json --json
```

- Se `--scrape` falhar, salvar ao menos o `search` (sem scrape).
- O JSON da busca deve ser analisado buscando campos como `url`, `título`,
  `descrição` e `cargo` quando disponíveis.
- Convenção de pastas:
  - `.firecrawl/scout-<query>.json` — resultados de busca
  - `.firecrawl/scout-<query>-scraped.json` — busca + scrape das páginas
  - `.firecrawl/<site>-vaga.md` — conteúdo de uma vaga específica

Leitura parcimoniosa dos resultados (não ler arquivos inteiros):

```bash
wc -l .firecrawl/scout-infojobs.json
grep -n "title\|url\|company" .firecrawl/scout-infojobs.json | head -40
```

---

## Passo 3 — Fallback web nativo

Se `firecrawl --status` indicar que a ferramenta não está autenticada ou
falhar em tempo de execução, usar a **ferramenta de acesso web nativa** do
agente para buscar `"<query> site:<portal>"` e extrair o conteúdo das páginas.
O procedimento é equivalente: buscar nos portais, extrair
título/empresa/local/modalidade/link e requisitos, e devolver no formato de
saída.

Como recuperação adicional, usar `curl` ou `wget` apenas registrando as
limitações (sem renderização JS, possíveis bloqueios anti-bot, HTML bruto em
vez de markdown limpo). O método primário continua sendo `firecrawl search`.

> Nunca inventar dados quando ambas falharem — reportar no campo `erros`.

---

## Passo 4 — Extrair campos

De cada resultado, extrair:

- título
- empresa
- local
- modalidade (remoto / híbrido / presencial)
- link
- requisitos (resumo)
- habilidades requeridas

Quando um link de vaga individual merecer aprofundamento, executar:

```bash
firecrawl scrape <url> --format markdown -o .firecrawl/vaga.md
```

para obter descrição e requisitos completos. Se a extração de uma URL falhar
ou expirar, usar o título e a descrição do resultado da busca, anotando a
falha.

---

## Passo 5 — Filtrar e ranquear

- Manter vagas alinhadas a área / nível / modalidade. Ordenar por relevância.
- Limitar a ~5 vagas.
- Comparar habilidades requeridas com as habilidades atuais do usuário usando
  correspondência de strings **sem distinção de maiúsculas/minúsculas**.
  Contar correspondências e listar habilidades faltantes.
- Se a vaga menciona um nível de experiência, preferir vagas que correspondam
  ao nível do usuário (Júnior, Pleno, Sênior). Se não houver vagas do nível
  correspondente nos primeiros resultados, expandir a busca e incluir vagas de
  nível adjacente anotando a discrepância.

---

## Passo 6 — Formatar saída

Retornar no envelope de resposta (seção "Formato de Saída" em
`personas/scout.md` e no plano da Aula 2), lista numerada, sem tabelas markdown.

---

## Tratamento de erros

- firecrawl falha => tentar web nativa.
- ambas falham => `estado: erro`, preencher `erros`.
- busca sem resultados => reportar ao usuário e sugerir ampliar os termos.
- scrape de uma URL falha => manter resultado parcial (título e descrição da
  busca) e anotar a falha.

---

## Detalhes de comando

Busca com scrape (recomendado):

```bash
firecrawl search "vagas desenvolvedor backend python pleno sao paulo site:infojobs.com.br" \
  --scrape --limit 5 -o .firecrawl/scout-infojobs.json --json
```

Extração de uma vaga específica (quando o link merece aprofundamento):

```bash
firecrawl scrape "<url_da_vaga>" -o .firecrawl/vaga.md
```

Busca simples também prevista:

```bash
firecrawl search "vagas [area_de_interesse] [localizacao]" --json
```
