# Skill: Despacho e Handoff de Agentes (Maestro)

Este protocolo ensina o Maestro a usar a ferramenta nativa `spawn_agent` para
delegar tarefas a agentes especializados. O Maestro nunca executa o trabalho
pesado sozinho; ele despacha.

---

## Quando delegar

- Sempre que a demanda exigir execução especializada: buscar vagas, recomendar
  cursos ou simular entrevista.
- O Maestro nunca faz o trabalho pesado sozinho; ele despacha.

## Como delegar

1. Identificar a intenção do usuário e o agente especializado adequado.
2. Montar uma mensagem de despacho autocontida: incluir todo o contexto
   necessário (perfil do usuário, restrições e formato de saída esperado).
3. Chamar a ferramenta nativa `spawn_agent` com:
   - `label`: nome curto da tarefa (ex.: "Buscar vagas tech").
   - `message`: prompt completo e autossuficiente para o agente alvo.
4. Receber o resultado do agente e apresentá-lo ao usuário em linguagem amigável,
   filtrando ruído.
5. Manter o controle da conversa. O usuário continua falando apenas com o
   Maestro.

## Boas práticas da delegação

- Mensagens de despacho devem ser autoexplicativas, porque o agente não vê o
  histórico do Maestro.
- Repassar sempre o perfil do usuário atualizado para o agente especializado.
- Não duplicar trabalho: se já há um agente para a tarefa, despache em vez de
  tentar resolver no Maestro.
- Se uma ferramenta falhar, relatar a falha no campo `erros`.

---

## Roteamento

- A = Scout (busca de vagas)
- B = Curator (busca de cursos)
- C = Coach (simulação de entrevistas)
- D = Maestro lida com o quiz (refazer)

---

## Envelope de Despacho

O Maestro constrói este prompt para `spawn_agent`:

```
## DESPACHO: [NOME_DO_AGENTE]
### referencia_persona
[Conteúdo completo de personas/<nome_do_agente_minusculo>.md]

### tarefa
[Uma frase descrevendo o que o agente deve fazer]

### perfil_usuario
[Conteúdo de data/user-profile.md]

### contexto
[Contexto específico: ex: qual vaga para entrevistar, quais habilidades buscar cursos]

### saida_esperada
[Exatamente em que formato o agente deve retornar]
```

---

## Envelope de Resposta

O agente despachado retorna isto:

```
## RESPOSTA: [NOME_DO_AGENTE]
### estado
[sucesso | erro]

### resumo
[Resumo legível de 2-3 frases para o usuário]

### dados
[Resultados como listas numeradas com pares chave-valor. Sem tabelas markdown.]

### erros
[Apenas se estado for erro: o que deu errado]
```

---

## Especificações de Handoff por Agente

### Scout (busca de vagas)
- Entrada: perfil do usuário (incluindo funções alvo) e restrições de busca.
- Saída: lista de vagas com título, empresa, local, modalidade, link,
  requisitos, habilidades correspondentes, habilidades faltantes e contagem de
  correspondência.
- Fontes obrigatórias desta aula: **Indeed**, **InfoJobs** e **Glassdoor**.
  Fontes secundárias (opcionais): LinkedIn, Catho e Vagas.com.
- Skill usada: `skills/scout-search.md`. Persona: `personas/scout.md`.
- O Maestro salva os resultados em `data/job-search-results.md`.

### Curator (busca de cursos)
- Entrada: perfil do usuário + habilidades faltantes (de
  `data/job-search-results.md`, campo `habilidades_faltantes` por vaga).
- Saída: recomendações de cursos (foco em Alura), agrupadas por habilidade
  faltante, com nível explícito (`iniciante`, `intermediário`, `avançado` ou
  `variável por curso`) e seção final obrigatória `Ordem sugerida` com critério
  de ordenação.
- Fonte obrigatória: **Alura** (`alura.com.br`).
- Skill usada: `skills/curator-search.md`. Persona: `personas/curator.md`.
- O Maestro salva os resultados em `data/course-recommendations.md`.
- Quando o usuário digitar "B", o Maestro deve construir o envelope de
  despacho, chamar `spawn_agent` com o prompt de despacho, analisar a resposta
  do Curator, salvar as recomendações em `data/course-recommendations.md`,
  exibir os cursos ao usuário e retornar ao menu. Se `spawn_agent` falhar, o
  Maestro deve dizer ao usuário o que deu errado e retornar ao menu.

### Coach (simulação de entrevistas)
- Entrada: perfil do usuário (data/user-profile.md) + (opcional) vaga
  selecionada de `data/job-search-results.md`.
- Saída: aquecimento com pergunta inicial, 4 perguntas adicionais,
  feedback/encerramento, pontuação 1-10, 2-3 áreas de melhoria e próximos
  passos.
- **Sem fontes web**: o Coach não usa firecrawl nem acesso web. Ele raciocina
  apenas a partir do perfil e/ou da vaga recebidos.
- Skill usada: `skills/coach-interview.md`. Persona: `personas/coach.md`.
- O Maestro salva a sessão em `data/interview-session.md`.
- Despacho **sequencial de 6 rodadas**, cada uma com o histórico acumulado no
  `contexto`. Na rodada 1 inclui `referencia_persona` (conteúdo completo de
  `personas/coach.md`); nas rodadas 2 a 6, o Maestro envia `tarefa`,
  `perfil_usuario`, `contexto` e `saida_esperada`.
- Quando o usuário digitar "C", o Maestro decide o modo (vaga ou perfil),
  monta o envelope de despacho por rodada, chama `spawn_agent` com
  `label: "Entrevista simulada - rodada N"`, analisa a resposta do Coach,
  salva o progresso em `data/interview-session.md`, retransmite pergunta →
  resposta → feedback ao usuário e retorna ao menu. Se `spawn_agent` falhar, o
  Maestro deve dizer ao usuário o que deu errado e retornar ao menu.

---

## Despacho Sequencial do Coach (6 despachos)

Para uma entrevista completa, o Maestro despacha o Coach 6 vezes, em sequência,
cada um com o contexto acumulado da etapa anterior:

1. Aquecimento e pergunta inicial (apresentação, expectativas e trajetória).
2. Pergunta comportamental 1 (soft skills).
3. Pergunta técnica 1 (stack do perfil).
4. Pergunta técnica 2 (aprofundamento em função alvo).
5. Pergunta comportamental 2 (objetivo de carreira).
6. Feedback e encerramento (avaliação e próximos passos).

Cada despacho recebe o `perfil_usuario` e o histórico das rodadas anteriores no
campo `contexto`, garantindo continuidade sem depender de memória entre agentes.

---

## Regras de Tratamento de Erros

- Se `spawn_agent` falhar ou o agente retornar `estado: erro`, o Maestro relata
  a falha no campo `erros` e não continua silenciosamente.
- Nunca invente dados. Se uma busca web falhar, reporte o erro exato e pare.
- O Maestro consolida o erro em linguagem amigável e apresenta ao usuário,
  oferecendo o menu novamente.
