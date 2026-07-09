# Plano - Agente Scout: Buscador de Vagas (Aula 2) [L1-?]

> **Continuação do `PLAN-AULA-1.md`.** Nesta aula implementamos o
> primeiro agente especializado: o **Scout**, responsável por buscar vagas de
> emprego em tecnologia e devolver resultados estruturados ao Maestro.
>
> O foco é criar a **skill de busca** (`skills/scout-search.md`) que usa a
> ferramenta de linha de comando **firecrawl** (já instalada) e, como fallback,
> a ferramenta de acesso web nativa do agente. A skill é invocada pelo Maestro
> via `spawn_agent` (opção A do menu).

---

## 1. Visão Geral da Aula 2

Na Aula 1 criamos o Maestro, o quiz, o perfil e o protocolo de despacho. A
opção **A - Buscar vagas** do menu estava reservada ("ainda não funciona").

Nesta aula ativamos a opção A implementando o **Scout**:

- Uma **persona** `personas/scout.md` que define o comportamento do buscador.
- Uma **skill** `skills/scout-search.md` com o procedimento de busca via
  firecrawl (CLI) e fallback web nativo.
- Um **formato de saída** estruturado que o Maestro consome e apresenta ao
  usuário.
- A **ativação da opção A** no fluxo do Maestro (atualização de
  `personas/maestro.md` e `skills/dispatch.md`).

```
recoloca-ai/
├── AGENTS.md
├── personas/
│   ├── maestro.md                # atualizado: ativa opção A
│   └── scout.md                  # NOVO: persona do buscador de vagas
├── skills/
│   ├── dispatch.md               # atualizado: handoff do Scout
│   └── scout-search.md           # NOVO: procedimento de busca
└── data/
    ├── personality-quiz.md
    └── user-profile.md
```

---

## 2. Objetivos de Aprendizagem

- Usar a ferramenta **firecrawl** como CLI para buscar e extrair vagas.
- Estruturar uma **skill** reutilizável que encapsula o procedimento de busca.
- Aplicar o padrão de **envelope de despacho/resposta** definido na Aula 1.
- Tratar falhas de ferramenta com fallback para acesso web nativo.
- Integrar o Scout ao menu do Maestro sem quebrar o fluxo existente.

---

## 3. Ferramentas Disponíveis

### 3.1 Firecrawl (CLI) — preferência principal

A ferramenta `firecrawl` já está instalada e autenticada. Verifique antes de
usar:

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

Convenção de pastas (seguir `firecrawl` SKILL.md):

```
.firecrawl/scout-<query>.json        # resultados de busca
.firecrawl/scout-<query>-scraped.json# busca + scrape das páginas
.firecrawl/<site>-vaga.md            # conteúdo de uma vaga específica
```

> Adicionar `.firecrawl/` ao `.gitignore` do projeto.

### 3.2 Fallback: acesso web nativo do agente

Se `firecrawl --status` indicar que a ferramenta não está autenticada ou
falhar em tempo de execução, o Scout usa a **ferramenta de acesso web nativa**
do agente (busca/fetch de URLs) para obter os mesmos dados. O procedimento é
equivalente: buscar nos portais, extrair título/empresa/local/modalidade/link
e requisitos, e devolver no formato de saída.

A skill deve deixar claro: **firecrawl primeiro; web nativa se firecrawl
falhar.** Nunca inventar dados quando ambas falharem — reportar no campo
`erros`.

---

## 4. Portais-Alvo

O Scout deve priorizar estes portais (em ordem de tentativa):

1. **InfoJobs** — `https://www.infojobs.com.br`
2. **Vagas.com** — `https://www.vagas.com.br`
3. **Indeed** — `https://www.indeed.com.br`

> O plano da Aula 1 também cita Catho, LinkedIn e Glassdoor. Eles podem ser
> adicionados como fontes secundárias, mas os três acima são os obrigatórios
> desta aula (conforme solicitado: infojobs, vagas e indeed).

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
- **Saída:** lista estruturada de vagas (ver seção 7).
- **Regras:**
  - Usar a skill `skills/scout-search.md` para executar a busca.
  - Preferir firecrawl; usar web nativa como fallback.
  - Filtrar vagas fora do nível/área/modalidade quando possível.
  - Não inventar vagas. Se a busca falhar, reportar em `erros`.
  - Limitar a ~10 vagas mais relevantes por padrão.
- **Tom:** objetivo, direto, sem enrolação.

---

## 6. Skill de Busca (`skills/scout-search.md`)

Esta é a peça central da Aula 2. Ela documenta o **procedimento passo a passo**
que o Scout segue. Deve ser escrita como instrução acionável.

### 6.1 Estrutura da skill

```markdown
# Skill: Busca de Vagas (Scout)

Procedimento para buscar vagas de emprego em tecnologia usando a CLI firecrawl,
com fallback para acesso web nativo.

## Pré-requisitos
- Ler o perfil do usuário (área, nível, stack, modalidade, localização,
  funções alvo).
- Verificar firecrawl: `firecrawl --status`.

## Passo 1 — Montar a query
Combinar funções alvo + stack + localização em termos de busca.
Exemplo: perfil Backend/Pleno/Python/São Paulo =>
  query = "vagas desenvolvedor backend python pleno sao paulo"

## Passo 2 — Buscar (firecrawl)
Para cada portal (infojobs, vagas, indeed):
  firecrawl search "<query> site:<portal>" --scrape --limit 5 \
    -o .firecrawl/scout-<portal>-<q>.json --json
Se --scrape falhar, salvar ao menos o search.

## Passo 3 — Fallback web nativo
Se firecrawl não estiver disponível, usar a ferramenta de acesso web nativa
para buscar "<query> site:<portal>" e extrair o conteúdo das páginas.

## Passo 4 — Extrair campos
De cada resultado, extrair:
  - título
  - empresa
  - local
  - modalidade (remoto/híbrido/presencial)
  - link
  - requisitos (resumo)

## Passo 5 — Filtrar e ranquear
Manter vagas alinhadas a área/nível/modalidade. Ordenar por relevância.
Limitar a ~10.

## Passo 6 — Formatar saída
Retornar no envelope de resposta (seção 7).

## Tratamento de erros
- firecrawl falha => tentar web nativa.
- ambas falham => estado: erro, preencher `erros`.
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
2.
  título: [valor]
  ...
(normalmente até 10)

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
Buscar até 10 vagas alinhadas ao perfil do usuário nos portais infojobs,
vagas.com e indeed.

### perfil_usuario
[Conteúdo de data/user-profile.md]

### contexto
Portais: infojobs, vagas, indeed.
Limite: 10 vagas. Priorizar modalidade e localização do perfil.

### saida_esperada
Envelope de resposta do Scout com lista numerada: título, empresa, local,
modalidade, link, requisitos.
```

### 8.3 Atualizar `skills/dispatch.md`

A seção "Especificações de Handoff por Agente → Scout" já existe e bate com
este plano. Apenas confirmar que as fontes obrigatórias desta aula são
infojobs, vagas e indeed (as demais permanecem como secundárias).

---

## 9. Tasks da Aula 2

### 1. Criar `personas/scout.md`
Seguir a seção 5. Definir identidade, responsabilidade, entrada/saída e regras.

### 2. Criar `skills/scout-search.md`
Seguir a seção 6. Documentar procedimento firecrawl + fallback web nativo,
com comandos de exemplo e tratamento de erros.

### 3. Adicionar `.firecrawl/` ao `.gitignore`
Evitar commit de resultados de busca.

### 4. Ativar opção A no `personas/maestro.md`
Trocar o texto "ainda não funciona" da opção A por despacho do Scout.

### 5. Revisar `skills/dispatch.md`
Confirmar handoff do Scout e fontes (infojobs, vagas, indeed como obrigatórias).

### 6. Testar ponta a ponta (manual)
Ver `firecrawl --status`; se OK, rodar uma busca de exemplo via skill e validar
o envelope de resposta. Se firecrawl indisponível, validar o fallback web
nativo.

---

## 10. Notas Técnicas

- **Sem código de implementação:** o Scout é uma persona + skill, não um
  programa. O Maestro o invoca via `spawn_agent`, seguindo as regras do
  `AGENTS.md` do projeto (não escrever scripts).
- **Firecrawl primeiro:** a skill prioriza a CLI; o fallback web nativo existe
  só para resiliência.
- **Estado:** o Scout não persiste nada em `data/` além do que o Maestro já
  gerencia. Resultados de busca ficam em `.firecrawl/` (efêmero).
- **Créditos firecrawl:** cada `search` custa créditos; usar `--limit` moderado
  e evitar re-buscar o mesmo termo.

---

## 11. Testes

- `firecrawl --status` reporta autenticado.
- Busca no InfoJobs retorna vagas com os campos esperados.
- Busca no Vagas.com retorna vagas com os campos esperados.
- Busca no Indeed retorna vagas com os campos esperados.
- Query montada reflete área/nível/stack/local do perfil.
- Saída segue o envelope de resposta (lista numerada, sem tabelas).
- Fallback web nativo funciona quando firecrawl está indisponível.
- Falha total é reportada em `erros` (sem dados inventados).
- Maestro apresenta o resumo das vagas ao usuário em linguagem amigável.
- Opção A do menu despacha o Scout corretamente.

---

## 12. Entregável

Scout funcional: persona + skill de busca via firecrawl (com fallback web
nativo), integrado à opção A do menu do Maestro, devolvendo vagas
estruturadas nos portais infojobs, vagas.com e indeed.

---

## 13. Próximos Passos (fora desta aula)

- [ ] Criar o agente Curator para busca de cursos (opção B).
- [ ] Criar o agente Coach para simulação de entrevistas (opção C).
- [ ] Adicionar Catho, LinkedIn e Glassdoor como fontes secundárias do Scout.
- [ ] Persistir histórico de buscas em `data/` para o usuário revisitar.
- [ ] Permitir filtros finos (faixa salarial, palavras-chave) no despacho.
