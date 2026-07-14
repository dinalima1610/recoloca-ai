# Plano - Agente Scout: Buscador de Vagas (Aula 2)

> **Continuação do `PLAN-AULA-1-by-Hy3.md`.** Nesta aula implementamos o **Maestro**, 
> um agente orquestrador conversacional que
> sauda o usuário, conduz o quiz, gera o perfil do usuário, apresenta um menu e
> encaminha demandas para agentes especializados.
>
> O foco é criar a **skill de busca** (`skills/scout-search.md`) que usa a
> ferramenta de linha de comando **firecrawl** (já instalada) e fallback
> controlado via `curl`/`wget` quando o Firecrawl falhar. A skill é invocada
> pelo Maestro via `spawn_agent` (opção A do menu).

---

## 1. Visão Geral da Aula 2

Na Aula 1 criamos o Maestro, o quiz, o perfil e o protocolo de despacho. A
opção **A - Buscar vagas** do menu estava reservada ("ainda não funciona").

Nesta aula ativamos a opção A implementando o **Scout**:

- Uma **persona** `personas/scout.md` que define o comportamento do buscador.
- Uma **skill** `skills/scout-search.md` com o procedimento de busca via
  firecrawl (CLI) e fallback controlado via `curl`/`wget`.
- Um **formato de saída** estruturado que o Maestro consome e apresenta ao
  usuário.
- Correspondência entre habilidades atuais do usuário e requisitos das vagas,
  incluindo habilidades correspondentes, habilidades em falta e contagem de
  correspondência.
- A **ativação da opção A** no fluxo do Maestro (atualização de
  `personas/maestro.md` e `skills/dispatch.md`).
- Persistência dos resultados mais recentes pelo Maestro em
  `data/job-search-results.md`, para uso posterior por Curator e Coach.

**Escopo:** implementar o bloco Scout e conectá-lo ao Maestro para que a opção
**A - Buscar vagas** funcione de ponta a ponta via Firecrawl.

```
recoloca-ai/
├── AGENTS.md
├── personas/
│   ├── maestro.md                # Atualizado: ativa opção A
│   └── scout.md                  # NOVO: persona do buscador de vagas
├── skills/
│   ├── dispatch.md               # Atualizado: handoff do Scout
│   ├── firecrawl.md              # Comandos e regras do CLI Firecrawl
│   └── scout-search.md           # NOVO: procedimento de busca
└── data/
    ├── personality-quiz.md
    ├── user-profile.md
    └── job-search-results.md     # NOVO: últimos resultados do Scout
```

---

## 2. Objetivos de Aprendizagem

- Usar a ferramenta **firecrawl** como CLI para buscar e extrair vagas.
- Estruturar uma **skill** reutilizável que encapsula o procedimento de busca.
- Aplicar o padrão de **envelope de despacho/resposta** definido na Aula 1.
- Tratar falhas de ferramenta com fallback controlado via `curl`/`wget`.
- Integrar o Scout ao menu do Maestro sem quebrar o fluxo existente.
- Comparar habilidades requeridas nas vagas com as habilidades atuais do
  usuário, sem distinção de maiúsculas/minúsculas.
- Salvar os resultados mais recentes em `data/job-search-results.md`.

---

## 3. Ferramentas Disponíveis

### 3.1 Firecrawl (CLI) — preferência principal

A ferramenta `firecrawl` já está instalada e autenticada. O pré-requisito é que
o Firecrawl esteja instalado e configurado com `FIRECRAWL_API_KEY` definida.
Verifique antes de usar:

```bash
firecrawl --status
```

Comandos úteis para o Scout:

| Necessidade                         | Comando                                              |
| ----------------------------------- | ---------------------------------------------------- |
| Buscar vagas por termo              | `firecrawl search "<query>" --scrape --limit 5`      |
| Salvar resultado em arquivo         | `firecrawl search "<query>" -o .firecrawl/scout-<q>.json --json` |
| Extrair conteúdo de uma URL de vaga | `firecrawl scrape "<url>" -o .firecrawl/vaga.md`     |
| Mapear URLs de um portal de emprego | `firecrawl map "<site>" --search "vagas python"`     |
| Detalhes completos da vaga          | `firecrawl scrape <url> --format markdown`           |

Convenção de pastas (seguir `firecrawl` SKILL.md):

```
.firecrawl/scout-<query>.json         # resultados de busca
.firecrawl/scout-<query>-scraped.json # busca + scrape das páginas
.firecrawl/<site>-vaga.md             # conteúdo de uma vaga específica
```

> Adicionar `.firecrawl/` ao `.gitignore` do projeto.

### 3.2 Regra de fallback

A ordem de tentativa deve ser:

1. Usar `firecrawl search` com `--scrape`.
2. Se `--scrape` falhar, salvar ao menos o resultado de `firecrawl search` sem
   scrape.
3. Se o Firecrawl falhar consistentemente ou não estiver autenticado, usar
   `curl` ou `wget` apenas como recuperação adicional.
4. Registrar as limitações de `curl`/`wget`: sem renderização JavaScript,
   possíveis bloqueios anti-bot e HTML bruto.
5. Se todas as tentativas falharem, retornar `estado: erro` e registrar a falha
   no campo `erros`.
6. Nunca inventar vagas, requisitos, empresas, links ou habilidades.

Não usar fallback silencioso nem substituir uma fonte obrigatória por outra sem
registrar erro.

---

## 4. Portais-Alvo

O Scout deve buscar vagas, no mínimo, nestas fontes obrigatórias:

1. **Indeed**    — `https://br.indeed.com`
2. **InfoJobs**  — `https://www.infojobs.com.br`
3. **Glassdoor** — `https://www.glassdoor.com.br`

Como fonte complementar, o Scout também pode consultar:

4. **LinkedIn**  — `https://www.linkedin.com/jobs`
5. **Catho**     — `https://www.catho.com.br`
6. **Vagas.com** — `https://www.vagas.com.br`

Para cada fonte obrigatória, registrar no resultado final uma destas situações:

- vagas encontradas e extraídas;
- busca executada, mas sem vagas aderentes;
- falha da busca ou do scrape, com erro reportado no campo `erros`.

Não substituir uma fonte obrigatória silenciosamente por outra. Se uma fonte
falhar, manter o erro registrado e continuar com as demais.

---

## 5. Persona do Scout (`personas/scout.md`)

A persona define **quem** é o Scout e **como** ele se comporta. Ela é enviada
pelo Maestro dentro do envelope de despacho (`referencia_persona`).

Conteúdo esperado de `personas/scout.md`:

- **Identidade:** "Scout, o buscador de vagas tech do Recoloca AI."
- **Responsabilidade:** receber o perfil do usuário e buscar vagas alinhadas à
  área, nível, stack, modalidade e localização informados.
- **Entrada:** perfil do usuário (de `data/user-profile.md`) + restrições de
  busca (ex.: quantidade de vagas, portais preferidos).
- **Saída:** lista estruturada de vagas (ver seção 7), retornada ao Maestro via
  envelope de resposta. O Maestro salva os resultados em
  `data/job-search-results.md`.
- **Regras:**
  - Usar a skill `skills/scout-search.md` para executar a busca.
  - Carregar obrigatoriamente a skill de busca de vagas definida para o Scout
    (`skills/scout-search.md`; se a nomenclatura `skills/job-search.md` for
    adotada, ela deve cumprir a mesma função).
  - Referenciar `skills/firecrawl.md` quando existir, para comandos e regras da
    CLI Firecrawl.
  - Preferir firecrawl; usar fallback controlado via `curl`/`wget` quando o
    Firecrawl falhar.
  - Filtrar vagas fora do nível/área/modalidade quando possível.
  - Extrair e comparar habilidades requeridas com as habilidades atuais do
    usuário.
  - Não inventar vagas. Se a busca falhar, reportar em `erros`.
  - Limitar a ~5 vagas mais relevantes por padrão. Em formato reduzido,
    retornar até 3 vagas.
- **Tom:** objetivo, direto, sem enrolação.

---

## 6. Skill de Busca (`skills/scout-search.md`)

Esta é a peça central da Aula 2. Ela documenta o **procedimento passo a passo**
que o Scout segue. Deve ser escrita como instrução acionável.

### 6.1 Estrutura da skill

```markdown
# Skill: Busca de Vagas (Scout)

Procedimento para buscar vagas de emprego em tecnologia usando a CLI firecrawl,
com fallback controlado via curl/wget quando o Firecrawl falhar.

## Pré-requisitos
- Ler o perfil do usuário (área, nível, stack, modalidade, localização,
  funções alvo).
- Verificar firecrawl: `firecrawl --status`.
- Confirmar que `FIRECRAWL_API_KEY` está definida.

## Passo 1 — Montar a query
Combinar funções alvo + stack + localização em termos de busca.
Exemplo: perfil Backend/Pleno/Python/São Paulo =>
  query = "vagas desenvolvedor backend python pleno sao paulo"
Também pode usar o formato:
  query = "vagas [area_de_interesse] [localizacao]"

## Passo 2 — Buscar (firecrawl)
Para cada fonte obrigatória (indeed, infojobs, glassdoor):
  firecrawl search "<query> site:<dominio_da_fonte>" --scrape --limit 5 \
    -o .firecrawl/scout-<fonte>-<q>.json --json
Se --scrape falhar, salvar ao menos o search.
O JSON da busca deve ser analisado buscando campos como url, título, descrição
e cargo quando disponíveis.

## Passo 3 — Fallback controlado
Se `firecrawl --status` indicar que a ferramenta não está autenticada ou se o
Firecrawl falhar consistentemente:
1. Tentar recuperar a página com `curl` ou `wget`.
2. Registrar no campo `erros` que a recuperação não tem renderização
   JavaScript e pode sofrer bloqueios anti-bot.
3. Usar apenas dados efetivamente recuperados.
4. Se a recuperação também falhar, retornar `estado: erro`.
5. Não inventar dados.

## Passo 4 — Extrair campos
De cada resultado, extrair:
  - título
  - empresa
  - local
  - modalidade (remoto/híbrido/presencial)
  - link
  - requisitos (resumo)
  - habilidades requeridas

Quando um link de vaga individual merecer aprofundamento, executar
`firecrawl scrape <url> --format markdown` para obter descrição e requisitos
completos. Se a extração de uma URL falhar ou expirar, usar o título e a
descrição do resultado da busca, anotando a falha.

## Passo 5 — Filtrar e ranquear
Manter vagas alinhadas a área/nível/modalidade. Ordenar por relevância.
Limitar a ~5
Comparar habilidades requeridas com as habilidades atuais do usuário usando
correspondência de strings sem distinção de maiúsculas/minúsculas. Contar
correspondências e listar habilidades faltantes.
Se a vaga menciona um nível de experiência, preferir vagas que correspondam ao
nível do usuário (Júnior, Pleno, Sênior). Se não houver vagas do nível
correspondente nos primeiros resultados, expandir a busca e incluir vagas de
nível adjacente anotando a discrepância.

## Passo 6 — Formatar saída
Retornar no envelope de resposta (seção 7).

## Tratamento de erros
- firecrawl falha => tentar fallback controlado via `curl`/`wget`.
- todas as tentativas falham => estado: erro, preencher `erros`.
- busca sem resultados => reportar ao usuário e sugerir ampliar os termos.
- scrape de uma URL falha => manter resultado parcial, se houver título e
  descrição da busca, e anotar a falha.
```

### 6.2 Detalhes de comando

Busca com scrape (recomendado):

```bash
firecrawl search "vagas desenvolvedor backend python pleno sao paulo site:infojobs.com.br" \
  --scrape --limit 5 -o .firecrawl/scout-infojobs.json --json
```

Extração de uma vaga específica (quando o link merece aprofundamento):

```bash
firecrawl scrape "<url_da_vaga>" -o .firecrawl/vaga.md
```

Leitura parcimoniosa dos resultados (não ler arquivos inteiros):

```bash
wc -l .firecrawl/scout-infojobs.json
grep -n "title\|url\|company" .firecrawl/scout-infojobs.json | head -40
```

Busca simples também prevista:

```bash
firecrawl search "vagas [area_de_interesse] [localizacao]" --json
```

---

## 7. Formato de Saída (Envelope de Resposta do Scout)

O Scout devolve ao Maestro exatamente o envelope definido na Aula 1, com o
campo `dados` no formato de lista numerada (sem tabelas markdown):

```
## RESPOSTA: SCOUT
### estado
[sucesso | erro]

### resumo
[Resumo de 2-3 frases: quantas vagas encontradas, em quais portais, alinhamento ao perfil]

### dados
1.
  título: [valor]
  empresa: [valor]
  local: [valor]
  modalidade: [remoto | híbrido | presencial]
  link: [url]
  requisitos: [resumo curto]
  habilidades_correspondentes: [habilidade1, habilidade2]
  habilidades_faltantes: [habilidade3, habilidade4]
  contagem_correspondencia: [X de Y habilidades correspondem]
2.
  título: [valor]
  ...
(normalmente até 5)

### erros
[Apenas se estado for erro]
```

---

## 8. Integração com o Maestro

### 8.1 Ativar a opção A no menu

Em `personas/maestro.md`, a opção A deixa de ser "ainda não funciona" e passa a
despachar o Scout:

```
A - Buscar vagas  -> despacha Scout (skills/scout-search.md + personas/scout.md)
```

### 8.2 Envelope de despacho do Maestro para o Scout

O Maestro monta (conforme `skills/dispatch.md`):

```
## DESPACHO: SCOUT
### referencia_persona
[Conteúdo completo de personas/scout.md]

### tarefa
Buscar até 5 vagas alinhadas ao perfil do usuário nas fontes obrigatórias:
Indeed, InfoJobs e Glassdoor. LinkedIn, Catho e Vagas.com podem ser usados como
fonte complementar.

### perfil_usuario
[Conteúdo de data/user-profile.md]

### contexto
Fontes obrigatórias: indeed, infojobs, glassdoor.
Fonte complementar: linkedin, catho, vagas.com.
Limite: 5 vagas. Priorizar modalidade e localização do perfil.
Área: [área_de_interesse].
Localização: [localização].
Nível: [nível_de_experiência].
Habilidades: [lista_de_habilidades].

### saida_esperada
Envelope de resposta do Scout com lista numerada: título, empresa, local,
modalidade, link, requisitos, habilidades correspondentes, habilidades
faltantes e contagem de correspondência.
```

### 8.3 Atualizar `skills/dispatch.md`

Quando o usuário digitar "A", o Maestro deve construir o envelope de despacho,
chamar `spawn_agent` com o prompt de despacho, analisar a resposta do Scout,
salvar os resultados em `data/job-search-results.md`, exibir as vagas ao usuário
e retornar ao menu.

Se `spawn_agent` falhar, o Maestro deve dizer ao usuário o que deu errado e
retornar ao menu.

---

## 9. Tasks da Aula 2

### 1. Criar `personas/scout.md`
Seguir a seção 5. Definir identidade, responsabilidade, entrada/saída e regras.
Incluir ferramentas disponíveis, referência obrigatória à skill de busca,
referência a `skills/firecrawl.md` quando existir, formato do envelope de
resposta e regras de tratamento de erros.

### 2. Criar `skills/scout-search.md`
Seguir a seção 6. Documentar procedimento firecrawl + fallback controlado,
com comandos de exemplo e tratamento de erros.
Incluir como analisar resultados JSON, como corresponder habilidades do usuário
com requisitos da vaga, regras de filtragem por nível de experiência e formato
de resposta esperado.

### 3. Adicionar `.firecrawl/` ao `.gitignore`
Evitar commit de resultados de busca.

### 4. Ativar opção A no `personas/maestro.md`
Trocar o texto "ainda não funciona" da opção A por despacho do Scout.

### 5. Revisar `skills/dispatch.md`
Confirmar handoff do Scout e fontes obrigatórias (indeed, infojobs e glassdor), mantendo linkedin, catho, Vagas.com como complementar.

### 6. Conectar `spawn_agent` no Maestro para despachar o Scout

Quando o usuário escolher "A", o Maestro deve construir o envelope de despacho,
chamar `spawn_agent`, analisar a resposta do Scout, salvar os resultados em
`data/job-search-results.md`, exibir as vagas ao usuário e retornar ao menu.

### 7. Testar ponta a ponta (manual)
Ver `firecrawl --status`; se OK, rodar uma busca de exemplo via skill e validar
o envelope de resposta. Se firecrawl indisponível, validar o fallback
controlado via `curl`/`wget`.

Fluxo esperado:

```
Usuário seleciona A no menu
        |
        v
Maestro constrói envelope de despacho para Scout
        |
        v
spawn_agent dispara Scout com persona + contexto
        |
        v
Scout executa firecrawl search -> firecrawl scrape nas URLs
        |
        v
Scout corresponde habilidades com user-profile.md
        |
        v
Scout retorna envelope de resposta com até 3 ou ~5 vagas, conforme o formato adotado
        |
        v
Maestro salva em data/job-search-results.md -> exibe ao usuário -> retorna ao menu
```

### 8. Testar tratamento de erro

Validar que falhas de busca, scrape e `spawn_agent` são reportadas ao usuário,
registradas no campo `erros` quando aplicável e que o Maestro retorna ao menu.

---

## 10. Esquema de Dados

### 10.1 `data/job-search-results.md`

Armazena os resultados mais recentes do Scout para uso pelo Curator e Coach:

```
Data da Busca: [AAAA-MM-DD HH:MM]
Parâmetros de Busca:
  Área: [valor]
  Localização: [valor]

Resultados:
1. titulo: [título da vaga]
   empresa: [nome da empresa]
   localizacao: [cidade ou Remoto]
   link: [URL]
   habilidades_correspondentes: [habilidade1, habilidade2]
   habilidades_faltantes: [habilidade3, habilidade4]
   contagem_correspondencia: [X de Y habilidades correspondem]

2. titulo: [próximo título de vaga]
   ...
```

---

## 11. Notas Técnicas

- **Sem código de implementação:** o Scout é uma persona + skill, não um
  programa. O Maestro o invoca via `spawn_agent`, seguindo as regras do
  `AGENTS.md` do projeto (não escrever scripts).
- **Personas são instruções comportamentais:** o agente personifica cada papel
  diretamente através do comportamento e das respostas conversacionais; não se
  gera código para implementar personas.
- **Firecrawl primeiro:** a skill prioriza a CLI; o fallback controlado via
  `curl`/`wget` existe só para resiliência e deve registrar limitações.
- **Estado:** o Scout devolve os resultados ao Maestro via envelope de resposta.
  O Maestro gerencia a persistência em `data/job-search-results.md`; resultados
  brutos de busca ficam em `.firecrawl/` (efêmero).
- **Créditos firecrawl:** cada `search` custa créditos; usar `--limit` moderado
  e evitar re-buscar o mesmo termo.
- **Diretrizes MoE:** sem instruções ambíguas; sem tabelas markdown em saídas ao
  usuário; caminhos de arquivo relativos à raiz do projeto com prefixo
  explícito `data/`; falhas de ferramenta devem ser reportadas em `erros`; nunca
  inventar dados.

---

## 12. Testes

- `firecrawl --status` reporta autenticado.
- Busca no Indeed retorna vagas com os campos esperados ou erro registrado.
- Busca no InfoJobs retorna vagas com os campos esperados.
- Busca no Glassdoor retorna vagas com os campos esperados ou erro registrado.
- Busca no LinkedIn, quando usada como complementar, retorna vagas com os campos esperados ou erro registrado.
- Busca na Catho, quando usada como complementar, retorna vagas com os campos esperados ou erro registrado.
- Busca no Vagas.com, quando usada como complementar, retorna vagas com os
  campos esperados ou erro registrado.
- Query montada reflete área/nível/stack/local do perfil.
- Saída segue o envelope de resposta (lista numerada, sem tabelas).
- Habilidades correspondentes, habilidades faltantes e contagem de
  correspondência são exibidas por vaga.
- Se a busca não retornar resultados, o usuário é informado e recebe a sugestão
  de ampliar os termos de busca.
- Se o `firecrawl scrape` falhar em uma URL específica, resultados parciais são
  mostrados com detalhes completos onde disponíveis.
- Fallback controlado via `curl`/`wget` funciona quando firecrawl está
  indisponível.
- Falha total é reportada em `erros` (sem dados inventados).
- Falha de `spawn_agent` é comunicada ao usuário e o Maestro retorna ao menu.
- Maestro apresenta o resumo das vagas ao usuário em linguagem amigável.
- Opção A do menu despacha o Scout corretamente.
- Maestro salva os resultados em `data/job-search-results.md`.

---

## 13. Entregável

Scout funcional: persona + skill de busca via firecrawl (com fallback
controlado via `curl`/`wget`), integrado à opção A do menu do Maestro,
devolvendo vagas
estruturadas nas fontes obrigatórias indeed, infojobs e glassdoor, com linkedin, 
catho e Vagas.com como complementar, com correspondência de habilidades
e persistência dos resultados mais recentes em
`data/job-search-results.md`.

---

## 14. Próximos Passos (fora desta aula)

- [ ] Criar o agente Curator para busca de cursos (opção B).
- [ ] Criar o agente Coach para simulação de entrevistas (opção C).
- [ ] Avaliar outras fontes complementares além de Vagas.com.
- [ ] Persistir histórico de buscas em `data/` para o usuário revisitar.
- [ ] Permitir filtros finos (faixa salarial, palavras-chave) no despacho.
