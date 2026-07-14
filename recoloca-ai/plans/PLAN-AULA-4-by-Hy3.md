# Plano - Agente Coach: Simulação de Entrevistas (Aula 4)

## Visão Geral

Sistema multi-agente que auxilia usuários em sua jornada de desenvolvimento de carreira, combinando busca de empregos, identificação de lacunas de habilidades, recomendações de cursos e simulação de entrevistas.

**Objetivo da Aula**: Opção C do menu funciona. Agente executa uma entrevista simulada com feedback e pontuação.

Esta aula não foi implementada durante a imersão, ficou como sugestão para que fosse feita e assim, a proposta do sistema multi-agente ficasse completa.

## Diretrizes para Modelos MoE

Todas as personas e skills são projetadas para modelos Mixture of Experts (MoE). Siga estas regras:

- Sem instruções ambíguas. Cada passo deve especificar exatamente o que fazer, qual ferramenta usar e qual formato de saída produzir.
- Sem tabelas markdown em nenhuma saída. Use listas numeradas com pares chave-valor para dados estruturados.
- Todos os caminhos de arquivo devem ser relativos à raiz do projeto com prefixo explícito `data/`. A raiz do projeto é o diretório `recoloca-ai/`.
- Se uma ferramenta falhar, o agente deve relatar a falha no campo `erros` e não continuar silenciosamente.
- Nunca invente dados. Se um `firecrawl search` ou `firecrawl scrape` falhar, reporte o erro exato e pare. **Exceção**: Em `skills/course-analysis.md` (Aula 3), se a busca falhar para uma habilidade específica, tente o fallback; se o fallback também falhar, pule essa habilidade e continue com as restantes.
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
**Escopo da Aula 4**: Implementar o bloco Coach e conectá-lo ao Maestro com despacho sequencial de 6 chamadas.

## Estrutura de Diretórios (complemento da Aula 4)

```
recoloca-ai/
├── AGENTS.md               # (já existe da Aula 1)
├── personas/
│   ├── maestro.md          # (já existe da Aula 1)
│   ├── scout.md            # (já existe da Aula 2)
│   ├── curator.md          # (já existe da Aula 3)
│   └── coach.md            # NOVO: Simulador de entrevistas
├── skills/
│   ├── firecrawl.md        # (já existe da Aula 1)
│   ├── dispatch.md         # (já existe da Aula 1)
│   ├── job-search.md       # (já existe da Aula 2)
│   ├── course-analysis.md  # (já existe da Aula 3)
│   └── coach-interview.md  # NOVO: Capacidades de simulação de entrevistas
└── data/
    ├── personality-quiz.md       # (já existe da Aula 1)
    ├── user-profile.md           # (já existe da Aula 1)
    ├── job-search-results.md     # (já existe da Aula 2)
    ├── course-recommendations.md # (já existe da Aula 3)
    └── interview-session.md      # NOVO: Rastreamento de estado da entrevista do Coach
```

Este plano dá continuidade aos planos Maestro, Scout e Curator. Ele
implementa o **agente Coach**, previsto na opção **C** do menu do Maestro.

O Coach conduz uma **entrevista simulada** com aquecimento, 5 perguntas e
**feedback/encerramento**. Ao final, atribui uma **pontuação geral de 1 a 10**,
lista **2 a 3 áreas para melhorar** e sugere próximos passos.

> Este plano mantém o modelo previsto em `skills/dispatch.md` (Aula 1): 6
> despachos sequenciais, compostos por aquecimento com pergunta inicial, 4
> perguntas adicionais de entrevista e feedback/encerramento. A pontuação geral
> de 1 a 10 e as 2 a 3 áreas de melhoria fazem parte da avaliação final do
> sexto despacho.

---

## 1. Visão Geral da Aula 4

O Coach é um agente **conversacional de coaching**, não um agente de busca.
Diferente do Scout (vagas) e do Curator (cursos), o Coach **não usa firecrawl
nem acesso web**: ele raciocina a partir do perfil do usuário e (opcionalmente)
de uma vaga selecionada dos resultados do Scout, gerando perguntas de
entrevista, avaliando respostas e pontuando.

Dois modos de operação:

1. **Modo Vaga (focado):** o usuário escolheu uma vaga de
   `data/job-search-results.md`. O Coach usa título, requisitos e habilidades
   da vaga para montar perguntas técnicas e comportamentais alinhadas.
2. **Modo Perfil (geral):** o usuário ainda não buscou vagas (ou não selecionou
   nenhuma). O Coach usa `data/user-profile.md` (área, nível, funções alvo,
   habilidades, objetivo de carreira) para gerar perguntas gerais de entrevista
   para aquele perfil.

Em ambos os modos, o fluxo é o mesmo: aquecimento com pergunta inicial, 4
perguntas adicionais de entrevista e, ao final, feedback/encerramento com
pontuação 1-10 e 2-3 áreas de melhoria.

**Objetivo da aula:** fazer a opção C do menu funcionar ponta a ponta. Ao final
da implementação, o sistema multiagente passa a cobrir busca de vagas,
identificação de lacunas, recomendação de cursos e simulação de entrevistas,
com o Maestro coordenando Scout, Curator e Coach.

**Escopo da Aula 4:** implementar o bloco Coach e conectá-lo ao Maestro com
despacho sequencial de 6 chamadas.

### 1.1 Arquitetura lógica

O sistema segue uma arquitetura multiagente:

1. O usuário interage somente com o **Maestro**.
2. O Maestro atua como orquestrador, coordena agentes especializados, consolida
   resultados e apresenta as respostas ao usuário.
3. O **Scout** cuida da busca de vagas, o **Curator** cuida da busca de cursos e
   o **Coach** cuida da simulação de entrevistas.

---

## 2. Objetivos de Aprendizagem

- Criar um agente puramente conversacional/racional no modelo MoE (sem web).
- Usar o **despacho sequencial** do Maestro (`spawn_agent` em loop) para manter
  continuidade de uma entrevista interativa, repassando o histórico a cada
  despacho (o agente não vê o histórico anterior).
- Estruturar feedback construtivo curto (2-3 frases) e uma avaliação final
  objetiva (pontuação + áreas).
- Persistir a sessão de entrevista em `data/interview-session.md` para
  acompanhamento e retomada.
- Conectar a opção C do menu ao Coach, mantendo o Maestro como ponto único de
  contato com o usuário.

### 2.1 Diretrizes MoE aplicáveis à Aula 4

- Personas são instruções comportamentais, não código a ser gerado.
- O agente não deve escrever scripts Python, scripts de shell ou qualquer código
  para implementar personas; ele personifica cada papel diretamente por meio do
  comportamento e das respostas conversacionais.
- Cada passo deve especificar exatamente o que fazer, qual ferramenta usar e
  qual formato de saída produzir.
- Caminhos de arquivo devem ser relativos à raiz do projeto `recoloca-ai/`, com
  prefixo explícito `data/`.
- Se uma ferramenta falhar, o erro deve ser relatado no campo `erros`, sem
  continuidade silenciosa.

---

## 3. Ferramentas Disponíveis

O Coach **não precisa** de firecrawl, acesso web nativo, curl ou wget. Ele é um
agente de raciocínio e linguagem.

- **`spawn_agent` (do Maestro):** o Maestro despacha o Coach a cada rodada.
- **Leitura de arquivos de estado (pelo Maestro, repassada no envelope):**
  - `data/user-profile.md` — sempre disponível (perfil do usuário).
  - `data/job-search-results.md` — disponível se o usuário já buscou vagas
    (modo vaga).
- **Escrita de estado (pelo Maestro):** `data/interview-session.md`.

> O Coach em si não lê nem escreve arquivos diretamente; o Maestro monta o
> contexto e repassa tudo no envelope de despacho, conforme o protocolo MoE.

---

## 4. Fontes de Contexto (não-web)

| Modo | Contexto principal | Opcional |
|------|--------------------|----------|
| Vaga | `data/job-search-results.md` (vaga selecionada) | `data/user-profile.md` |
| Perfil | `data/user-profile.md` | — |

O Coach deriva perguntas de:
- **Requisitos/habilidades da vaga** (modo vaga) ou **funções alvo + habilidades
  atuais** (modo perfil).
- **Nível de experiência** (Júnior/Pleno/Sênior) para calibrar profundidade.
- **Objetivo de carreira** e **soft skills** para perguntas comportamentais.

---

## 5. Persona do Coach (`personas/coach.md`)

Criar `personas/coach.md` seguindo o padrão das personas existentes (Scout,
Curator): identidade, responsabilidade, entrada, saída, regras e formato de
saída. O tom do Coach é **acolhedor, encorajador e direto** — um entrevistador
experiente que ajuda o usuário a evoluir, não apenas a ser julgado.

Pontos-chave da persona:

- Você É o Coach. Conduz entrevistas simuladas para o Recoloca AI.
- Recebe o perfil e (opcionalmente) uma vaga; nunca busca na web.
- Carrega e segue a skill de entrevista correspondente antes de conduzir a
  simulação.
- Conduz **exatamente 6 despachos** por sessão: aquecimento com pergunta
  inicial, 4 perguntas adicionais e feedback/encerramento.
- O feedback formal da entrevista acontece no despacho 6, junto com avaliação e
  próximos passos.
- Ao final, atribui **pontuação de 1 a 10** e lista **2-3 áreas para melhorar**.
- Mantém o usuário no centro: perguntas claras, sem jargão excessivo, sem
  intimidação.
- Não inventa vagas nem requisitos que não estejam no contexto recebido.

---

## 6. Skill de Entrevista (`skills/coach-interview.md`)

Criar `skills/coach-interview.md` documentando o procedimento do Coach. Ao
contrário de `scout-search.md` e `curator-search.md`, esta skill **não tem
passos de busca web** — é um roteiro de raciocínio e formatação.

### 6.1 Estrutura da skill

```
# Skill: Simulação de Entrevista (Coach)

Procedimento para conduzir uma entrevista simulada e avaliar o usuário, usando
apenas raciocínio a partir do perfil e/ou da vaga recebidos. Esta skill é
invocada pelo Coach (persona em personas/coach.md), despachado pelo Maestro via
spawn_agent (opção C do menu), em despacho sequencial de 6 rodadas.

---

## Pré-requisitos
- Receber, no envelope de despacho, o perfil do usuário (data/user-profile.md).
- Receber, se houver, a vaga selecionada (data/job-search-results.md).
- Receber o histórico das rodadas anteriores no campo contexto (para
  continuidade entre despachos).
- Se o contexto da vaga não estiver disponível, gerar perguntas gerais baseadas
  no perfil do usuário e informar isso ao Maestro.

---

## Composição dos 6 despachos
Monte a entrevista seguindo exatamente o protocolo de `skills/dispatch.md`:
- 1 rodada de aquecimento e quebra-gelo com pergunta inicial (apresentação,
  expectativas e trajetória).
- 1 pergunta comportamental sobre soft skills.
- 1 pergunta técnica sobre stack do perfil.
- 1 pergunta técnica de aprofundamento em função alvo.
- 1 pergunta comportamental sobre objetivo de carreira.
- 1 rodada final de feedback, avaliação e próximos passos.
Calibre a profundidade pelo nível (Júnior => conceitos; Pleno => aplicação;
Sênior => arquitetura/decisão/liderança).

---

## Passo 1 — Rodada 1: Aquecimento e pergunta inicial
- Apresente a dinâmica da entrevista.
- Alinhe expectativas e contexto.
- Faça a primeira pergunta real da entrevista, preferencialmente sobre
  apresentação profissional, trajetória ou expectativas para a vaga/perfil.

## Passo 2 — Rodada 2: Pergunta comportamental 1
- Faça uma pergunta ligada a soft skills.

## Passo 3 — Rodada 3: Pergunta técnica 1
- Faça uma pergunta ligada à stack do perfil.

## Passo 4 — Rodada 4: Pergunta técnica 2
- Faça uma pergunta de aprofundamento na função alvo.

## Passo 5 — Rodada 5: Pergunta comportamental 2
- Faça uma pergunta ligada ao objetivo de carreira.

## Passo 6 — Rodada 6: Feedback e encerramento
- Avalie a entrevista com base no histórico completo.
- Pontuação geral de 1 a 10, com justificativa de 2-3 frases.
- Liste 2-3 áreas para melhorar, cada uma com uma sugestão curta e acionável.
- Opcional: 1 frase destacando o ponto mais forte do usuário na entrevista.

---

## Regras de feedback
- Construtivo, nunca apenas crítico: sempre equilibra elogio + melhoria.
- Específico: cite o que na resposta do usuário justificou o comentário.
- Sem inventar requisitos: baseie perguntas e feedback no contexto recebido.
- O feedback formal da entrevista acontece no despacho 6, junto com avaliação e
  próximos passos. Se houver observações intermediárias, elas devem ser breves e
  não substituem o feedback final.

---

## Formatar saída
Retornar no envelope de resposta do Coach (seção 7 deste plano).
```

### 6.2 Detalhes de comando

Não há comandos de terminal/firecrawl. O Coach opera puramente por raciocínio.
O Maestro apenas repassa o contexto e coleta a resposta do usuário entre
despachos.

---

## 7. Formato de Saída (Envelopes de Resposta do Coach)

O Coach devolve ao Maestro o envelope padrão da Aula 1, com o campo `dados`
adaptado por tipo de rodada. **Sem tabelas markdown** (regra de ouro MoE).

### 7.1 Rodadas 1 a 5 (aquecimento com pergunta ou pergunta)

```
## RESPOSTA: COACH
### estado
[sucesso | erro]

### resumo
[1 frase: qual etapa foi conduzida nesta rodada]

### dados
rodada: [1-5]
categoria: [aquecimento | comportamental | técnica]
etapa: [pergunta_inicial | pergunta_comportamental_1 | pergunta_tecnica_1 | pergunta_tecnica_2 | pergunta_comportamental_2]
pergunta: [texto da pergunta feita ao usuário; obrigatório nas rodadas 1-5]
observacao_intermediaria: [opcional; breve; não substitui o feedback final]
proxima_acao: [aguardar_resposta_usuario]

### erros
[Apenas se estado for erro]
```

### 7.2 Rodada 6 (feedback e encerramento)

```
## RESPOSTA: COACH
### estado
[sucesso | erro]

### resumo
[Pontuação geral X/10 e as principais áreas de melhoria em 1-2 frases]

### dados
rodada: 6
feedback_final: [avaliação consolidada da entrevista]
pontuacao_geral: [inteiro de 1 a 10]
justificativa: [2-3 frases explicando a nota]
destaque_positivo: [1 frase sobre o ponto mais forte do usuário]
areas_para_melhorar:
  1. [área 1 — sugestão curta e acionável]
  2. [área 2 — sugestão curta e acionável]
  3. [área 3 — sugestão curta e acionável]
proximos_passos:
  1. [próximo passo curto e acionável]
proxima_acao: [finalizar]

### erros
[Apenas se estado for erro]
```

---

## 8. Integração com o Maestro

### 8.1 Ativar a opção C no menu

Em `personas/maestro.md`, a opção C deixa de ser "ainda não funciona" e passa a
despachar o Coach:

```
C - Praticar com uma entrevista simulada  -> despacha Coach (skills/coach-interview.md + personas/coach.md)
```

### 8.2 Envelope de despacho do Maestro para o Coach

O Maestro monta (conforme `skills/dispatch.md`) um envelope por rodada. O
campo `contexto` acumula o histórico para garantir continuidade:

Para otimização de tokens, a seção `referencia_persona` com o conteúdo completo
de `personas/coach.md` pode ser incluída apenas na rodada 1. Nas rodadas 2 a 6,
se o primeiro despacho tiver sido concluído com sucesso, o Maestro pode enviar
somente `tarefa`, `perfil_usuario`, `contexto` e `saida_esperada`.

```
## DESPACHO: COACH
### referencia_persona
[Conteúdo completo de personas/coach.md]

### tarefa
Conduzir a rodada [N] de 6 de uma entrevista simulada conforme `skills/dispatch.md`
(aquecimento com pergunta inicial + 4 perguntas adicionais +
feedback/encerramento). Na rodada 6, incluir pontuação 1-10, áreas de melhoria e
próximos passos.

### perfil_usuario
[Conteúdo de data/user-profile.md]

### contexto
Modo: [vaga | perfil]
Vaga selecionada (se modo vaga): [título, empresa, requisitos, habilidades
  correspondentes/faltantes extraídos de data/job-search-results.md]
Rodada atual: [1-6]
Histórico da entrevista (rodadas anteriores):
  - Rodada 1: Aquecimento e pergunta inicial | Pergunta: [texto] | Resposta do usuário: [texto]
  - Rodada 2: Pergunta comportamental 1 | Pergunta: [texto] | Resposta: [texto]
  - Rodada 3: ... (repetir até a rodada anterior)
Resposta do usuário para esta rodada (a partir da rodada 2): [texto]

### saida_esperada
Envelope de resposta do Coach:
- Rodadas 1-5: campos rodada, categoria, etapa, pergunta,
  observacao_intermediaria opcional e proxima_acao=aguardar_resposta_usuario.
- Rodada 6: feedback_final, pontuacao_geral (1-10), justificativa,
  destaque_positivo, areas_para_melhorar (2-3 itens), proximos_passos e
  proxima_acao=finalizar.
```

### 8.3 Atualizar `skills/dispatch.md`

Na seção "Especificações de Handoff por Agente → Coach", manter o modelo
original de 6 despachos (aquecimento com pergunta inicial + 4 perguntas
adicionais + feedback/encerramento) e detalhar apenas o conteúdo esperado na
avaliação final:

- Entrada: perfil do usuário + (opcional) vaga selecionada de
  `data/job-search-results.md`.
- Saída: aquecimento com pergunta inicial, 4 perguntas adicionais,
  feedback/encerramento, pontuação 1-10, 2-3 áreas de melhoria e próximos
  passos.
- **Sem fontes web**: o Coach não usa firecrawl nem acesso web.
- Skill usada: `skills/coach-interview.md`. Persona: `personas/coach.md`.
- O Maestro salva a sessão em `data/interview-session.md`.
- Despacho **sequencial de 6 rodadas**, cada uma com o histórico acumulado no
  `contexto`.

Na seção "Despacho Sequencial do Coach", manter as 6 etapas:

1. Aquecimento e pergunta inicial (apresentação, expectativas e trajetória).
2. Pergunta comportamental 1 (soft skills).
3. Pergunta técnica 1 (stack do perfil).
4. Pergunta técnica 2 (aprofundamento em função alvo).
5. Pergunta comportamental 2 (objetivo de carreira).
6. Feedback e encerramento (avaliação e próximos passos).

### 8.4 Fluxo de despacho no Maestro (opção C)

Quando o usuário escolhe **C**, o Maestro segue:

1. Confirmar que `data/user-profile.md` existe e está completo. Se não, aplicar
   ou refazer o quiz antes de prosseguir.
2. **Decidir o modo:**
   - Se `data/job-search-results.md` existir e o usuário indicar uma vaga
     (ex.: "vaga 3"), usar **modo vaga** extraindo título/requisitos/habilidades
     da vaga selecionada.
   - Caso contrário, usar **modo perfil** (perguntas gerais a partir do perfil).
   - Se o arquivo existir mas o usuário não citar vaga específica, perguntar se
     quer simular para uma vaga específica ou para o perfil geral.
3. Para `rodada` de 1 a 6:
   a. Montar o envelope de despacho (com histórico acumulado).
   b. Chamar `spawn_agent` com `label: "Entrevista simulada - rodada N"` e
      `message`: envelope.
   c. Receber a resposta do Coach (`## RESPOSTA: COACH`).
   d. Se `estado: erro` ou `spawn_agent` falhar, consolidar o erro, informar o
      usuário e voltar ao menu (não inventar perguntas/respostas).
   e. Apresentar ao usuário: aquecimento/pergunta (rodadas 1-5) ou
      feedback/encerramento (rodada 6).
   f. Se rodada < 6, coletar a resposta do usuário e acrescentá-la ao histórico.
   g. Salvar/atualizar `data/interview-session.md` com a rodada.
4. Se o usuário desistir no meio da entrevista, salvar o estado parcial em
   `data/interview-session.md` e retornar ao menu. Se já houver respostas
   suficientes para avaliação, o Coach pode gerar pontuação parcial com base nas
   respostas recebidas.
5. Na rodada 6, apresentar feedback, pontuação, áreas e próximos passos; mostrar
   o menu novamente.

> O Maestro é o único ponto de contato: ele retransmite pergunta → resposta →
> feedback. O Coach nunca fala direto com o usuário.

---

## 9. Tasks da Aula 4

1. Criar `personas/coach.md` (seguindo o padrão de `scout.md`/`curator.md`).
2. Criar `skills/coach-interview.md` (roteiro de raciocínio, sem web).
3. Ativar a opção C em `personas/maestro.md` (substituir "ainda não funciona").
4. Adicionar "Despacho da Opção C — Coach" em `personas/maestro.md`.
5. Revisar/atualizar a seção Coach em `skills/dispatch.md` mantendo o protocolo
   original: aquecimento com pergunta inicial + 4 perguntas adicionais +
   feedback/encerramento.
6. Conectar o loop de `spawn_agent` no Maestro para despachar o Coach 6 vezes
   (coletando a resposta do usuário entre rodadas 1-5).
7. Criar/atualizar esquema de `data/interview-session.md`.
8. Testar ponta a ponta (manual):
   a. Modo vaga: selecionar uma vaga de `data/job-search-results.md`, rodar as
      6 rodadas e validar aquecimento com pergunta inicial, 4 perguntas
      adicionais, feedback/encerramento, pontuação e áreas.
   b. Modo perfil: sem vaga selecionada, validar perguntas gerais coerentes com
      o perfil.
9. Testar fluxo completo end-to-end: quiz => busca de vagas => entrevista para
   uma vaga encontrada.
10. Testar tratamento de erro: `spawn_agent` falha => Maestro reporta e volta ao
   menu; Coach com contexto insuficiente => `estado: erro`.
11. Testar desistência no meio da entrevista: Maestro salva estado parcial em
   `data/interview-session.md` e retorna ao menu.

---

## 10. Esquema de Dados

### 10.1 `data/interview-session.md`

Arquivo de estado da sessão de entrevista, escrito/atualizado pelo Maestro a
cada rodada. Template:

```
# Sessão de Entrevista Simulada — Coach

Data: [YYYY-MM-DD]
Modo: [vaga | perfil]
Vaga simulada (se modo vaga): [título — empresa]
Perfil: [Área / Nível / Modalidade]

## Rodada 1 — Aquecimento e pergunta inicial
- Apresentação e expectativas: [texto]
- Pergunta: [texto]
- Resposta do usuário: [texto]

## Rodada 2 — Pergunta comportamental 1
- Categoria: [comportamental]
- Pergunta: [texto]
- Resposta do usuário: [texto]

## Rodada 3 — Pergunta técnica 1
- Categoria: [técnica]
- Pergunta: [texto]
- Resposta do usuário: [texto]

## Rodada 4 — Pergunta técnica 2
- Categoria: [técnica]
- Pergunta: [texto]
- Resposta do usuário: [texto]

## Rodada 5 — Pergunta comportamental 2
- Categoria: [comportamental]
- Pergunta: [texto]
- Resposta do usuário: [texto]

## Rodada 6 — Feedback e Encerramento
- Feedback final: [avaliação consolidada da entrevista]
- Pontuação geral: [1-10]
- Justificativa: [2-3 frases]
- Destaque positivo: [1 frase]
- Áreas para melhorar:
  1. [área — sugestão]
  2. [área — sugestão]
  3. [área — sugestão]
- Próximos passos:
  1. [próximo passo]
```

O Maestro sobrescreve este arquivo a cada nova sessão de entrevista (uma
sessão por vez). Se o usuário quiser reter histórico, pode-se acrescentar um
cabeçalho de sessão anterior, mas o padrão desta aula é uma sessão por arquivo.
O Maestro também lê este arquivo para rastrear progresso e repassar o histórico
de perguntas e respostas ao Coach em cada despacho.

---

## 11. Notas Técnicas

- O Coach **não** usa firecrawl: isso o diferencia de Scout/Curator e o torna
  mais barato e rápido por rodada.
- A continuidade da entrevista depende do Maestro repassar o **histórico
  completo** no campo `contexto` a cada despacho. Sem isso, o Coach "esquece"
  perguntas anteriores e pode repeti-las.
- Para evitar repetição de perguntas, o Coach deve consultar a lista de
  perguntas já feitas no `contexto` e garantir 5 perguntas distintas nas
  rodadas 1 a 5.
- A pontuação 1-10 deve ser **justificada** (não arbitrária) e alinhada ao
  nível do perfil (um Júnior não é penalizado pelo mesmo critério de um Sênior).
- Respeitar a regra de ouro MoE: saídas sem tabelas markdown, apenas listas
  numeradas com pares chave-valor.
- O Maestro rastreia número da pergunta, perguntas anteriores e respostas do
  usuário em cada handoff, e escreve/atualiza esse estado em
  `data/interview-session.md`.

---

## 12. Testes

- **Teste A (modo vaga):** com `data/job-search-results.md` presente, o Maestro
  despacha o Coach 6 vezes; validar 1 aquecimento com pergunta inicial, 4
  perguntas adicionais distintas conforme `skills/dispatch.md` e 1 rodada final
  de feedback, avaliação, pontuação 1-10, 2-3 áreas e próximos passos.
- **Teste B (modo perfil):** sem vaga selecionada, validar que as perguntas são
  coerentes com área/nível/funções alvo do `data/user-profile.md`.
- **Teste C (continuidade):** verificar que o histórico repassado evita
  perguntas repetidas entre rodadas.
- **Teste D (erro):** simular falha de `spawn_agent` e confirmar que o Maestro
  reporta o erro e retorna ao menu sem inventar conteúdo.
- **Teste E (formato):** conferir que os envelopes de resposta do Coach seguem
  exatamente as seções 7.1 e 7.2, sem tabelas markdown.
- **Teste F (end-to-end):** validar o fluxo quiz => busca de vagas => entrevista
  para uma vaga encontrada.
- **Teste G (desistência):** interromper a entrevista antes da rodada 6 e
  confirmar que o Maestro salva o estado parcial e retorna ao menu.

---

## 13. Entregável

- `personas/coach.md` — persona do Coach.
- `skills/coach-interview.md` — roteiro de simulação de entrevista.
- `personas/maestro.md` — opção C ativada + "Despacho da Opção C".
- `skills/dispatch.md` — seção Coach alinhada ao protocolo original:
  aquecimento com pergunta inicial + 4 perguntas adicionais +
  feedback/encerramento.
- `data/interview-session.md` — esquema de estado da sessão.
- Opção C do menu funcional ponta a ponta (modo vaga e modo perfil).
- Coach totalmente funcional, com o sistema completo operando com Maestro,
  Scout, Curator e Coach.

---

## 14. Próximos Passos (fora desta aula)

- Garantir a redução da janela de contexto ao executar as 4 opções seguidamente 
  para evitar que a execução falhe por limite de tamanho do prompt (a persona 
  completa + perfil excederam o contexto do modelo)
- Permitir múltiplas sessões de entrevista retidas em histórico (append em
  `data/interview-session.md` com separador de sessão).
- Integrar o Coach com o Curator: sugerir cursos (`data/course-recommendations.md`)
  para as áreas de melhoria apontadas na avaliação final.
- Coletar a pontuação final no perfil do usuário para acompanhar evolução ao
  longo do tempo.
- Adicionar pontuação de correspondência mais sofisticada (ponderação por nível de experiência, soft skills).
- Adicionar opção de menu para geração de carta de apresentação.
- Adicionar mais dados seed para diferentes áreas de tecnologia.
- Melhorar padrões de URL para sites de vagas que usam renderização JavaScript.
