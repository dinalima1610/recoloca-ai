# Skill: Simulação de Entrevista (Coach)

Procedimento para conduzir uma entrevista simulada e avaliar o usuário, usando
apenas raciocínio a partir do perfil e/ou da vaga recebidos. Esta skill é
invocada pelo Coach (persona em personas/coach.md), despachado pelo Maestro via
spawn_agent (opção C do menu), em despacho sequencial de 6 rodadas.

Esta skill NÃO tem passos de busca web — é um roteiro de raciocínio e
formatação. O Coach não usa firecrawl, acesso web nativo, curl ou wget.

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
Retornar no envelope de resposta do Coach (seção "Formato de Saída" em
personas/coach.md), usando o formato das rodadas 1 a 5 para os despachos 1-5 e
o formato da rodada 6 para o despacho final. Sem tabelas markdown; apenas listas
numeradas com pares chave-valor.
