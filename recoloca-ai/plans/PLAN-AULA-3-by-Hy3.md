# Plano - Agente Curator: Buscador de Cursos na Alura (Aula 3)

## Visão Geral

Sistema multi-agente que auxilia usuários em sua jornada de desenvolvimento de carreira, combinando busca de empregos, identificação de lacunas de habilidades, recomendações de cursos e simulação de entrevistas.

**Objetivo da Aula**: Opção B do menu funciona. Agente busca na Alura via Firecrawl, recomenda cursos para lacunas de habilidades.

> **Continuação dos planos `PLAN-AULA-1-by-Hy3.md` e `PLAN-AULA-2-by-Hy3.md`.**
> Na Aula 1 criamos o **Maestro** (orquestrador) e o protocolo de despacho. Na
> Aula 2 implementamos o **Scout** (busca de vagas via firecrawl). Nesta Aula 3
> ativamos a opção **B - Encontrar cursos** do menu implementando o **Curator**.
>
> O foco é criar a **persona** `personas/curator.md` e a **skill de busca**
> `skills/curator-search.md` que usa a ferramenta de linha de comando
> **firecrawl** para navegar em `alura.com.br` e recomendar cursos que
> complementam as **habilidades faltantes** do usuário em relação às vagas
> encontradas pelo Scout.


## Diretrizes para Modelos MoE

Todas as personas e skills são projetadas para modelos Mixture of Experts (MoE). Siga estas regras:

- Sem instruções ambíguas. Cada passo deve especificar exatamente o que fazer, qual ferramenta usar e qual formato de saída produzir.
- Sem tabelas markdown em nenhuma saída. Use listas numeradas com pares chave-valor para dados estruturados.
- Todos os caminhos de arquivo devem ser relativos à raiz do projeto com prefixo explícito `data/`. A raiz do projeto é o diretório `recoloca-ai/`.
- Se uma ferramenta falhar, o agente deve relatar a falha no campo `erros` e não continuar silenciosamente.
- Nunca invente dados. Se um `firecrawl search` ou `firecrawl scrape` falhar, reporte o erro exato e pare. **Exceção**: Nesta aula, se a busca falhar para uma habilidade específica, tente o fallback; se o fallback também falhar, pule essa habilidade e continue com as restantes. Não pare o processamento inteiro por uma única falha de busca de cursos.
- O agente NÃO deve escrever scripts Python, scripts de shell ou qualquer código para implementar personas. O agente personifica cada papel diretamente através do seu comportamento e respostas conversacionais. Personas são instruções comportamentais, não código a ser gerado.

## Arquitetura

```
┌─────────────────────────────────────────────────┐
│                  Usuário                        │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│              MAESTRO (Orquestrador)             │
│  - Interface principal com o usuário            │
│  - Coordena os agentes especializados           │
│  - Consolida resultados e apresenta ao usuário  │
└──┬──────────────┬──────────────┬────────────────┘
   │              │              │
   ▼              ▼              ▼
┌─────────┐  ┌──────────┐  ┌──────────────┐
│ SCOUT   │  │ CURATOR  │  │ COACH        │
│ (Busca  │  │ (Busca   │  │ (Simulação   │
│  de     │  │  de      │  │  de          │
│  Vagas) │  │  Cursos) │  │  Entrevistas)│
└─────────┘  └──────────┘  └──────────────┘
```


---

## 1. Visão Geral da Aula 3

Na Aula 2 ativamos a opção **A - Buscar vagas**. O Scout devolve vagas
estruturadas e persiste os resultados em `data/job-search-results.md`, incluindo
por vaga as `habilidades_faltantes` (o que a vaga exige e o usuário ainda não
domina) e a `contagem_correspondencia`.

O sistema continua seguindo uma arquitetura multiagente para desenvolvimento de
carreira: o **Maestro** mantém a conversa com o usuário, coordena agentes
especializados, consolida resultados e aciona o **Scout** para vagas, o
**Curator** para cursos e, em etapa posterior, o **Coach** para entrevistas
simuladas.

Nesta aula ativamos a opção **B - Encontrar cursos** implementando o **Curator**:

- Uma **persona** `personas/curator.md` que define o comportamento do curador de
  cursos.
- Uma **skill** `skills/curator-search.md` com o procedimento de navegação em
  `alura.com.br` via firecrawl (CLI) e fallback web nativo.
- Um **formato de saída** estruturado que o Maestro consome e apresenta ao
  usuário.
- Derivação das **habilidades faltantes** a partir de
  `data/job-search-results.md` (`habilidades_faltantes`), usando
  `data/user-profile.md` apenas como contexto do usuário e priorizando as
  lacunas mais frequentes.
- A **ativação da opção B** no fluxo do Maestro (atualização de
  `personas/maestro.md` e `skills/dispatch.md`).
- Persistência das recomendações mais recentes pelo Maestro em
  `data/course-recommendations.md`, para uso posterior pelo Coach.

**Escopo:** implementar o bloco Curator e conectá-lo ao Maestro para que a opção
**B - Encontrar cursos** funcione de ponta a ponta via Firecrawl, buscando em
`alura.com.br` cursos que fechem as lacunas de habilidades do usuário.

Arquitetura lógica da Aula 3:

```
Usuário
  |
  v
Maestro (orquestrador)
  |-- Scout   (busca de vagas)
  |-- Curator (busca de cursos)
  `-- Coach   (simulação de entrevistas, etapa posterior)
```

## Estrutura de Diretórios (complemento da Aula 3)

```
recoloca-ai/
├── AGENTS.md
├── personas/
│   ├── maestro.md                # Atualizado: ativa opção B
│   ├── scout.md                  # Inalterado
│   └── curator.md                # NOVO: persona do buscador de cursos
├── skills/
│   ├── dispatch.md               # Atualizado: handoff do Curator
│   ├── firecrawl.md              # Ccomandos e regras da CLI
│   ├── scout-search.md           # Inalterado
│   └── curator-search.md         # NOVO: procedimento de busca na Alura
└── data/
    ├── personality-quiz.md
    ├── user-profile.md
    ├── job-search-results.md     # Entrada: habilidades faltantes das vagas
    └── course-recommendations.md # NOVO: últimas recomendações do Curator
```

---

## 2. Objetivos de Aprendizagem

- Usar a ferramenta **firecrawl** como CLI para navegar e extrair cursos da
  Alura (`alura.com.br`).
- Estruturar uma **skill** reutilizável que encapsula o procedimento de busca de
  cursos por habilidade.
- Aplicar o padrão de **envelope de despacho/resposta** definido na Aula 1.
- Tratar falhas de ferramenta com fallback para acesso web nativo.
- Integrar o Curator ao menu do Maestro sem quebrar o fluxo existente.
- Derivar **habilidades faltantes** a partir das vagas do Scout, usando o perfil
  do usuário apenas como contexto, sem distinção de maiúsculas/minúsculas.
- Validar a existência de `data/job-search-results.md` no fluxo da opção B e
  bloquear o despacho do Curator quando esse insumo estiver ausente ou vazio,
  orientando o usuário a buscar vagas primeiro.
- Classificar o nível dos cursos e sugerir uma ordem de estudo, priorizando
  cursos iniciantes antes dos intermediários e avançados.
- Salvar as recomendações mais recentes em `data/course-recommendations.md`.

---

## 3. Ferramentas Disponíveis

### 3.1 Firecrawl (CLI) — preferência principal

A ferramenta `firecrawl` já está instalada e autenticada. O pré-requisito é que
o Firecrawl esteja instalado e configurado com `FIRECRAWL_API_KEY` definida.
Verifique antes de usar:

```bash
firecrawl --status
```

Comandos úteis para o Curator (navegando em `alura.com.br`):

| Necessidade                                  | Comando                                                                 |
| -------------------------------------------- | ----------------------------------------------------------------------- |
| Buscar cursos por habilidade                 | `firecrawl search "curso <habilidade> alura.com.br" --scrape --limit 5`  |
| Salvar resultado em arquivo                  | `firecrawl search "curso <habilidade> alura" -o .firecrawl/curator-<h>.json --json` |
| Fallback por domínio                         | `firecrawl search "site:alura.com.br <habilidade>" --json`               |
| Mapear URLs de cursos na Alura               | `firecrawl map "https://www.alura.com.br" --search "cursos <habilidade>"` |
| Extrair conteúdo de uma página de curso      | `firecrawl scrape "<url_curso>" -o .firecrawl/curso.md`                 |
| Detalhes completos do curso                  | `firecrawl scrape <url> --format markdown`                              |

Convenção de pastas (seguir `firecrawl` SKILL.md):

```
.firecrawl/curator-<habilidade>.json     # resultados de busca por habilidade
.firecrawl/curator-<habilidade>-scraped.json # busca + scrape das páginas
.firecrawl/<site>-curso.md               # conteúdo de um curso específico
```

> `.firecrawl/` já está no `.gitignore` do projeto (adicionado na Aula 2).

### 3.2 Fallback: acesso web nativo do agente

Se `firecrawl --status` indicar que a ferramenta não está autenticada ou falhar
em tempo de execução, o Curator usa a **ferramenta de acesso web nativa** do
agente (busca/fetch de URLs) para obter os mesmos dados. O procedimento é
equivalente: buscar em `alura.com.br`, extrair título, carga horária, nível,
trilha, descrição e link, e devolver no formato de saída.

A skill deve deixar claro: **firecrawl primeiro; web nativa se firecrawl
falhar.** Nunca inventar dados quando ambas falharem — reportar no campo
`erros`.

Se `firecrawl search` falhar apenas para uma habilidade específica, tentar a
query de fallback `site:alura.com.br <habilidade>`. Se esse fallback também
falhar, pular essa habilidade, registrar a falha em `erros` e continuar com as
demais lacunas, sem interromper todo o processamento por uma única falha.

Como recuperação adicional, `curl` ou `wget` podem ser usados quando o Firecrawl
falhar consistentemente, com as limitações registradas: sem renderização JS,
possíveis bloqueios anti-bot e HTML bruto em vez de markdown limpo. O método
primário continua sendo `firecrawl search` via terminal.

---

## 4. Fonte-Alvo

O Curator foca exclusivamente em **Alura** (`https://www.alura.com.br`), conforme
definido no plano da Aula 1 (agente Curator — "Fonte mencionada no plano:
Alura").

Pontos de entrada na Alura:

1. **Formações:** `https://www.alura.com.br/formacoes`, priorizadas quando uma
   formação atender várias habilidades faltantes relacionadas.
2. **Busca de cursos:** `https://www.alura.com.br/cursos-online` e a busca
   interna `https://www.alura.com.br/cursos-online/busca?query=<habilidade>`.
3. **Mapa de cursos:** `firecrawl map "https://www.alura.com.br"` com
   `--search "cursos <habilidade>"` para localizar URLs de cursos específicos.
4. **Página de um curso:** `https://www.alura.com.br/curso-online/<slug>` —
   extrair título, carga horária, nível, trilha/formação, descrição e
   pré-requisitos.

Use a busca para descobrir cursos relevantes antes de aprofundar uma URL
específica com `scrape`.

> A Alura também oferece **Formações** e **Trilhas**; o Curator pode sugerir uma
> formação quando várias habilidades faltantes pertencerem a uma mesma trilha
> (ex.: "Backend Java", "React", "DevOps com Docker"). Isso é opcional e deve ser
> anotado no campo `trilha`/`formacao` quando identificado.

---

## 5. Persona do Curator (`personas/curator.md`)

A persona define **quem** é o Curator e **como** ele se comporta. Ela é enviada
pelo Maestro dentro do envelope de despacho (`referencia_persona`).

Conteúdo esperado de `personas/curator.md`:

- **Identidade:** "Curator, o curador de cursos tech do Recoloca AI."
- **Responsabilidade:** receber o perfil do usuário e as habilidades faltantes
  (derivadas das vagas do Scout) e buscar, em `alura.com.br`, cursos que
  complementam essas lacunas, priorizando as mais frequentes nas vagas alvo.
- **Entrada:** perfil do usuário (de `data/user-profile.md`) + habilidades
  faltantes (de `data/job-search-results.md`, campo `habilidades_faltantes` por
  vaga) + restrições de busca (ex.: quantidade de cursos por habilidade).
- **Saída:** lista estruturada de cursos (ver seção 7), retornada ao Maestro via
  envelope de resposta. O Maestro salva os resultados em
  `data/course-recommendations.md`.
- **Regras:**
  - Usar a skill `skills/curator-search.md` para executar a busca.
  - Carregar obrigatoriamente a skill de busca de cursos definida para o Curator
    (`skills/curator-search.md`).
  - Referenciar `skills/firecrawl.md` quando existir, para comandos e regras da
    CLI Firecrawl.
  - Usar `find_path` para verificar se `data/job-search-results.md` existe no
    fluxo normal da opção B; se estiver ausente ou vazio, reportar erro e pedir
    ao usuário para executar a busca de vagas primeiro.
  - Preferir firecrawl; usar web nativa como fallback.
  - Focar em `alura.com.br`.
  - Priorizar habilidades faltantes mais frequentes nas vagas (ranque por
    contagem de ocorrências).
  - Classificar todos os cursos por nível, usando heurística quando a Alura não
    informar o dado, e sugerir uma ordem de estudo: iniciante primeiro, depois
    intermediário, depois avançado.
  - Não inventar cursos. Se a busca falhar, reportar em `erros`.
  - Limitar a ~2 cursos por habilidade faltante por padrão; até ~5 cursos no
    total.
- **Tom:** objetivo, direto, sem enrolação.

---

## 6. Skill de Busca (`skills/curator-search.md`)

Esta é a peça central da Aula 3. Ela documenta o **procedimento passo a passo**
que o Curator segue. Deve ser escrita como instrução acionável.

As capacidades descritas como `skills/course-analysis.md` no plano de referência
alternativo ficam consolidadas nesta skill `skills/curator-search.md`: validação
de pré-requisitos, extração de lacunas, comandos Firecrawl, classificação de
nível, ordenação, formato de resposta e tratamento de erros.

### 6.1 Estrutura da skill

```markdown
# Skill: Busca de Cursos na Alura (Curator)

Procedimento para buscar cursos em alura.com.br que complementam as habilidades
faltantes do usuário, usando a CLI firecrawl, com fallback para acesso web
nativo.

## Pré-requisitos
- Ler o perfil do usuário (habilidades atuais, área, nível, funções alvo).
- Ler os resultados do Scout (data/job-search-results.md) para obter as
  habilidades_faltantes por vaga.
- No fluxo normal da opção B, verificar com `find_path` se
  data/job-search-results.md existe e não está vazio; se ausente ou vazio,
  retornar erro e pedir que o usuário execute a opção A primeiro.
- Verificar firecrawl: `firecrawl --status`.
- Confirmar que `FIRECRAWL_API_KEY` está definida.

## Passo 1 — Derivar habilidades faltantes
Usar as vagas do Scout como fonte das lacunas:
- Coletar todas as `habilidades_faltantes` de data/job-search-results.md.
- Normalizar (minúsculas, remover duplicatas por correspondência de string).
- Ranquear por frequência de ocorrência nas vagas (habilidade que falta em mais
  vagas = prioridade maior).
- Não derivar lacunas apenas pelo perfil no fluxo principal da Aula 3. Se
  data/job-search-results.md estiver ausente ou vazio, retornar erro e pedir que
  o usuário execute a opção A primeiro.
- Limitar a ~5 habilidades faltantes prioritárias para a busca.

## Passo 2 — Montar a query por habilidade
Para cada habilidade faltante prioritária:
  query = "curso <habilidade> alura.com.br"
Exemplo: habilidade "NestJS" => "curso nestjs alura.com.br"
Fallback por habilidade:
  query = "site:alura.com.br <habilidade>"

## Passo 3 — Buscar (firecrawl)
Para cada habilidade (até 5):
  firecrawl search "curso <habilidade> alura.com.br" --scrape --limit 5 \
    -o .firecrawl/curator-<habilidade>.json --json
Se --scrape falhar, salvar ao menos o search.
Se a busca principal falhar para uma habilidade, tentar:
  firecrawl search "site:alura.com.br <habilidade>" --json
O JSON da busca deve ser analisado buscando campos como url, título, descrição e
(trilha/formação) quando disponíveis.
Priorizar resultados do domínio alura.com.br/formacoes quando eles cobrirem a
lacuna; caso contrário, usar cursos específicos da Alura.

## Passo 4 — Fallback web nativo
Se firecrawl não estiver disponível, usar a ferramenta de acesso web nativa para
buscar "curso <habilidade> alura.com.br" e extrair o conteúdo das páginas.
Como recuperação adicional, usar curl ou wget apenas registrando as limitações.

## Passo 5 — Extrair campos
De cada resultado da Alura, extrair:
  - título
  - link
  - carga_horaria (quando disponível)
  - nível (iniciante/intermediário/avançado)
  - trilha_formacao (quando disponível)
  - descricao (resumo curto)
  - habilidade_relacionada (a habilidade faltante que o curso atende)

Classificar o nível pelo título quando o dado não estiver explícito:
  - iniciante: título contém "Introdução", "Primeiros Passos", "Fundamentos",
    "Básico" ou "Para Iniciantes".
  - intermediário: título contém "Intermediário" ou implica conhecimento prévio.
  - avançado: título contém "Avançado", "Profundo", "Expert", "Arquitetura" ou
    "Especialista".
  - variável por curso: apenas para páginas de catálogo amplo, quando o item
    não for um curso ou formação específica.

Não usar `nível: não informado` nas recomendações finais. Quando a página não
informar o nível, aplicar a heurística acima.

Quando uma página de curso individual merecer aprofundamento, executar
`firecrawl scrape <url> --format markdown` para obter descrição, ementa e
pré-requisitos completos. Se a extração de uma URL falhar ou expirar, usar o
título e a descrição do resultado da busca, anotando a falha.

## Passo 6 — Filtrar e ranquear
Manter cursos realmente da Alura (url contendo alura.com.br). Ordenar por
(1) prioridade da habilidade faltante, (2) relevância do curso e (3) nível,
com iniciantes primeiro, depois intermediários, depois avançados. Limitar a ~2
cursos por habilidade,5 no total. Agrupar por habilidade faltante para
facilitar a leitura do usuário e incluir uma ordem sugerida de estudo.

## Passo 7 — Formatar saída
Retornar no envelope de resposta (seção 7).

## Tratamento de erros
- firecrawl falha => tentar web nativa.
- ambas falham => estado: erro, preencher `erros`.
- busca principal falha para uma habilidade específica => tentar
  `firecrawl search "site:alura.com.br <habilidade>" --json`; se também falhar,
  pular a habilidade, registrar a falha em `erros` e continuar com as demais.
- busca sem resultados para uma habilidade => reportar e sugerir termo alternativo
  (ex.: "nestjs" -> "nodejs", "angular" -> "frontend").
- scrape de uma URL falha => manter resultado parcial, se houver título e
  descrição da busca, e anotar a falha.
```

### 6.2 Detalhes de comando

Busca com scrape (recomendado):

```bash
firecrawl search "curso nestjs alura.com.br" \
  --scrape --limit 5 -o .firecrawl/curator-nestjs.json --json
```

Mapear URLs de cursos na Alura:

```bash
firecrawl map "https://www.alura.com.br" --search "cursos react"
```

Fallback por domínio:

```bash
firecrawl search "site:alura.com.br react" --json
```

Extração de um curso específico (quando o link merece aprofundamento):

```bash
firecrawl scrape "<url_do_curso>" -o .firecrawl/curso.md
```

Leitura parcimoniosa dos resultados (não ler arquivos inteiros):

```bash
wc -l .firecrawl/curator-nestjs.json
grep -n "title\|url\|description" .firecrawl/curator-nestjs.json | head -40
```

---

## 7. Formato de Saída (Envelope de Resposta do Curator)

O Curator devolve ao Maestro exatamente o envelope definido na Aula 1, com o
campo `dados` no formato de lista numerada (sem tabelas markdown). Os cursos
devem ser agrupados por **habilidade faltante** que eles atendem:

```
## RESPOSTA: CURATOR
### estado
[sucesso | erro]

### resumo
[Resumo de 2-3 frases: quantas habilidades faltantes cobertas, quantos cursos
encontrados na Alura, alinhamento às vagas do Scout]

### dados
Habilidade faltante: [habilidade1]
1.
  título: [valor]
  link: [url]
  carga_horaria: [valor ou "não informado"]
  nível: [iniciante | intermediário | avançado | variável por curso]
  trilha_formacao: [valor ou "não informado"]
  descricao: [resumo curto]
  habilidade_relacionada: [habilidade1]
2.
  título: [valor]
  ...

Habilidade faltante: [habilidade2]
3.
  título: [valor]
  ...

(normalmente até ~5 cursos, ~2 por habilidade)

Ordem sugerida:
1. [título do curso iniciante ou mais básico]
2. [título do próximo curso]
3. [título do curso mais avançado]

Critério:
[1-2 frases explicando a ordem, priorizando frequência da lacuna nas vagas,
dependências entre temas e progressão de nível.]

### erros
[Apenas se estado for erro]
```

---

## 8. Integração com o Maestro

### 8.1 Ativar a opção B no menu

Em `personas/maestro.md`, a opção B deixa de ser "ainda não funciona" e passa a
despachar o Curator:

```
B - Encontrar cursos  -> despacha Curator (skills/curator-search.md + personas/curator.md)
```

### 8.2 Envelope de despacho do Maestro para o Curator

O Maestro monta (conforme `skills/dispatch.md`):

```
## DESPACHO: CURATOR
### referencia_persona
[Conteúdo completo de personas/curator.md]

### tarefa
Buscar na Alura cursos que complementem as habilidades faltantes do usuário em
relação às vagas encontradas pelo Scout.

### perfil_usuario
[Conteúdo de data/user-profile.md]

### contexto
Fontes: alura.com.br (obrigatória).
Entrada de lacunas: data/job-search-results.md (campo habilidades_faltantes por vaga).
Pré-requisito: data/job-search-results.md deve existir e conter resultados; se
ausente ou vazio, reportar erro e pedir a execução da opção A.
Limite: ~2 cursos por habilidade faltante, ~5 no total.
Priorizar habilidades faltantes mais frequentes nas vagas.
Habilidades atuais do usuário: [lista_de_habilidades].
Funções alvo: [funções_alvo].

### saida_esperada
Envelope de resposta do Curator com cursos agrupados por habilidade faltante:
título, link, carga_horaria, nível, trilha_formacao, descricao e
habilidade_relacionada, incluindo obrigatoriamente ordem sugerida de estudo e
critério de ordenação.
```

### 8.3 Atualizar `skills/dispatch.md`

Na seção "Especificações de Handoff por Agente → Curator", detalhar:

- Entrada: perfil do usuário + habilidades faltantes (de
  `data/job-search-results.md`).
- Saída: recomendações de cursos (foco em Alura), agrupadas por habilidade
  faltante, com ordem sugerida de estudo.
- Fonte obrigatória: **Alura** (`alura.com.br`).
- Skill usada: `skills/curator-search.md`. Persona: `personas/curator.md`.
- O Maestro salva os resultados em `data/course-recommendations.md`.

Quando o usuário digitar "B", o Maestro deve construir o envelope de despacho,
chamar `spawn_agent` com o prompt de despacho, analisar a resposta do Curator,
salvar as recomendações em `data/course-recommendations.md`, exibir os cursos ao
usuário e retornar ao menu.

Antes do despacho, o Maestro deve verificar se `data/job-search-results.md`
existe e contém habilidades faltantes. Se o arquivo não existir ou estiver vazio,
deve informar que é necessário buscar vagas primeiro pela opção A e retornar ao
menu.

Se `spawn_agent` falhar, o Maestro deve dizer ao usuário o que deu errado e
retornar ao menu.

---

## 9. Tasks da Aula 3

### 1. Criar `personas/curator.md`
Seguir a seção 5. Definir identidade, responsabilidade, entrada/saída e regras.
Incluir ferramentas disponíveis, referência obrigatória à skill de busca,
referência a `skills/firecrawl.md` quando existir, formato do envelope de
resposta e regras de tratamento de erros.

### 2. Criar `skills/curator-search.md`
Seguir a seção 6. Documentar procedimento firecrawl + fallback web nativo, com
comandos de exemplo e tratamento de erros. Incluir como extrair habilidades
faltantes de `data/job-search-results.md`, usando `data/user-profile.md` apenas
como contexto, como ranquear por frequência, como corresponder cursos da Alura às
lacunas e formato de resposta esperado. Incluir também a validação de
pré-requisito do arquivo
`data/job-search-results.md`, a query de fallback `site:alura.com.br
<habilidade>`, a classificação de nível e a ordem sugerida de estudo.

### 3. Ativar opção B no `personas/maestro.md`
Trocar o texto "ainda não funciona" da opção B por despacho do Curator e adicionar
a seção "Despacho da Opção B — Curator" espelhada à "Despacho da Opção A".

### 4. Revisar/atualizar `skills/dispatch.md`
Preencher a especificação de handoff do Curator (fonte Alura, entrada de lacunas,
saída agrupada, persistência em `data/course-recommendations.md`).

### 5. Conectar `spawn_agent` no Maestro para despachar o Curator
Quando o usuário escolher "B", o Maestro deve construir o envelope de despacho,
chamar `spawn_agent`, analisar a resposta do Curator, salvar as recomendações em
`data/course-recommendations.md`, exibir os cursos ao usuário e retornar ao menu.

### 6. Testar ponta a ponta (manual)
Ver `firecrawl --status`; se OK, rodar uma busca de exemplo na Alura via skill e
validar o envelope de resposta. Se firecrawl indisponível, validar o fallback web
nativo.

Fluxo esperado:

```
Usuário seleciona B no menu
        |
        v
Maestro verifica se data/job-search-results.md existe e não está vazio
        |
        v
Maestro lê data/job-search-results.md (habilidades_faltantes) + user-profile.md
        |
        v
Maestro constrói envelope de despacho para Curator
        |
        v
spawn_agent dispara Curator com persona + contexto (lacunas derivadas)
        |
        v
Curator executa firecrawl search "curso <habilidade> alura.com.br" -> scrape
        |
        v
Curator agrupa cursos por habilidade faltante e ranqueia por frequência
        |
        v
Curator classifica cursos por nível e retorna envelope de resposta com cursos da Alura
        |
        v
Maestro salva em data/course-recommendations.md -> exibe ao usuário -> retorna ao menu
```

### 7. Testar tratamento de erro
Validar que falhas de busca, scrape e `spawn_agent` são reportadas ao usuário,
registradas no campo `erros` quando aplicável e que o Maestro retorna ao menu.
Validar também que, se `data/job-search-results.md` não existir ou estiver vazio,
o usuário é orientado a executar a opção A antes da opção B.

---

## 10. Esquema de Dados

### 10.1 `data/course-recommendations.md`

Armazena as recomendações mais recentes do Curator para uso pelo Coach e revisão
do usuário:

```
Data da Recomendação: [AAAA-MM-DD HH:MM]
Perfil de Origem: [área / nível / modalidade]
Fonte: alura.com.br

Habilidades Faltantes Prioritárias (derivadas das vagas do Scout):
  - [habilidade1] (faltante em N vagas)
  - [habilidade2] (faltante em M vagas)

Recomendações:
Habilidade faltante: [habilidade1]
1. título: [título do curso]
   link: [URL]
   carga_horaria: [valor ou "não informado"]
   nível: [iniciante | intermediário | avançado | variável por curso]
   trilha_formacao: [valor ou "não informado"]
   descricao: [resumo curto]
   habilidade_relacionada: [habilidade1]

Habilidade faltante: [habilidade2]
2. título: [próximo título de curso]
   ...

Ordem sugerida:
1. [título do curso iniciante ou mais básico]
2. [título do próximo curso]
3. [título do curso mais avançado]

Critério:
[1-2 frases explicando a ordem, priorizando frequência da lacuna nas vagas,
dependências entre temas e progressão de nível.]
```

---

## 11. Notas Técnicas

- **Sem código de implementação:** o Curator é uma persona + skill, não um
  programa. O Maestro o invoca via `spawn_agent`, seguindo as regras do
  `AGENTS.md` do projeto (não escrever scripts).
- **Personas são instruções comportamentais:** o agente personifica cada papel
  diretamente através do comportamento e das respostas conversacionais; não se
  gera código para implementar personas.
- **Firecrawl primeiro:** a skill prioriza a CLI; o fallback web nativo existe
  só para resiliência.
- **Fallback por habilidade:** se uma busca falhar para uma habilidade
  específica, tentar `site:alura.com.br <habilidade>`; se também falhar, pular a
  habilidade, registrar a falha e continuar com as demais.
- **Derivação de lacunas:** o Curator NÃO adivinha — ele usa
  `data/job-search-results.md` (`habilidades_faltantes`) como fonte obrigatória
  das lacunas. `data/user-profile.md` é contexto do usuário, não substituto para
  a busca de vagas. Derivação de lacunas apenas pelo perfil é fora do escopo
  desta aula.
- **Pré-requisito da opção B:** no fluxo do Maestro, a opção B depende de
  `data/job-search-results.md`; se o arquivo estiver ausente ou vazio, não
  despachar o Curator, orientar o usuário a executar a opção A primeiro e
  retornar ao menu.
- **Estado:** o Curator devolve os resultados ao Maestro via envelope de
  resposta. O Maestro gerencia a persistência em `data/course-recommendations.md`;
  resultados brutos de busca ficam em `.firecrawl/` (efêmero).
- **Créditos firecrawl:** cada `search` custa créditos; usar `--limit` moderado
  (5) e limitar a ~5 habilidades faltantes prioritárias por execução.
- **Diretrizes MoE:** sem instruções ambíguas; sem tabelas markdown em saídas ao
  usuário; caminhos de arquivo relativos à raiz do projeto com prefixo
  explícito `data/`; falhas de ferramenta devem ser reportadas em `erros`; nunca
  inventar dados.

---

## 12. Testes

- `firecrawl --status` reporta autenticado.
- Busca "curso nestjs alura.com.br" retorna cursos com os campos esperados.
- Busca "curso angular alura.com.br" retorna cursos com os campos esperados.
- Busca "curso graphql alura.com.br" retorna cursos com os campos esperados.
- Habilidades faltantes derivadas de `data/job-search-results.md` batem com as
  vagas do Scout (ex.: NestJS, Angular, GraphQL, CI/CD, .NET/C#).
- Cursos são agrupados por habilidade faltante no envelope de resposta.
- Saída segue o envelope de resposta (lista numerada, sem tabelas).
- Carga horária, nível e trilha/formação são exibidos quando disponíveis.
- Cursos são classificados por nível e ordenados com iniciantes antes de
  intermediários e avançados.
- A resposta inclui sempre ordem sugerida de estudo e critério de ordenação.
- Se a busca não retornar resultados para uma habilidade, o usuário é informado e
  recebe sugestão de termo alternativo.
- Se a busca principal falhar para uma habilidade específica, a query
  `site:alura.com.br <habilidade>` é tentada; se também falhar, a habilidade é
  registrada em `erros` e as demais continuam sendo processadas.
- Se o `firecrawl scrape` falhar em uma URL específica, resultados parciais são
  mostrados com detalhes completos onde disponíveis.
- Fallback web nativo funciona quando firecrawl está indisponível.
- Falha total é reportada em `erros` (sem dados inventados).
- Falha de `spawn_agent` é comunicada ao usuário e o Maestro retorna ao menu.
- Ausência ou vazio de `data/job-search-results.md` gera orientação para buscar
  vagas primeiro pela opção A.
- Maestro apresenta o resumo dos cursos ao usuário em linguagem amigável.
- Opção B do menu despacha o Curator corretamente.
- Maestro salva as recomendações em `data/course-recommendations.md`.

---

## 13. Entregável

Curator funcional: persona + skill de busca via firecrawl (com fallback web
nativo) navegando em `alura.com.br`, integrado à opção B do menu do Maestro,
devolvendo cursos estruturados agrupados por habilidade faltante (derivada das
vagas do Scout), com persistência das recomendações mais recentes em
`data/course-recommendations.md`.

---

## 14. Próximos Passos (fora desta aula)

- [ ] Criar o agente Coach para simulação de entrevistas (opção C).
- [ ] Permitir que o Curator sugira Formações/Trilhas completas da Alura quando
  várias habilidades faltantes pertencerem a uma mesma trilha.
- [ ] Cruzar `data/course-recommendations.md` com o Coach para indicar quais
  cursos preparar antes da entrevista simulada.
- [ ] Adicionar fontes secundárias de cursos (ex.: Coursera, Udemy, freeCodeCamp)
  como fallback opcional além da Alura.
- [ ] Persistir histórico de recomendações em `data/` para o usuário revisitar.
