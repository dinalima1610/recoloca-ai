# Sessão de Entrevista Simulada — Coach

Modo: perfil (sem vaga específica)
Perfil: Full Stack · Pleno · Remoto · Crescimento técnico
Status: concluída (rodada 6 de 6)

---

## Rodada 1 — Aquecimento e pergunta inicial

**Categoria:** aquecimento
**Etapa:** pergunta_inicial

**Pergunta do Coach:**
> Olá! Vamos simular uma entrevista para uma vaga Full Stack Pleno remota, com foco em aplicação prática do seu dia a dia. Para começar, conte como foi sua trajetória até aqui: você tem um perfil híbrido forte, saindo do ecossistema Java empresarial (EJB, JPA, JSF) e incorporando frontend moderno (React, Vue, TypeScript) e práticas de arquitetura (Clean Architecture, DDD, SOLID). Como você descreveria essa transição para um entrevistador e qual o tipo de desafio que mais te atrai hoje, considerando seu objetivo de crescimento técnico?

**Observação intermediária:** Modo perfil ativo — as perguntas serão baseadas no seu perfil, sem uma vaga específica. A dinâmica terá 6 rodadas: aquecimento agora, 4 perguntas (comportamental e técnicas) e um feedback final com nota de 1 a 10.

**Resposta do usuário:**
> Minha trajetória começou forte no ecossistema Java empresarial (EJB, JPA, JSF). Essa fase foi fundamental para eu entender profundamente estruturas de dados, processamento no lado do servidor e otimização de banco de dados.
> Com a evolução das arquiteturas de software, percebi que precisava enxergar a aplicação como um todo. Adicionar React, Vue e TypeScript ao meu stack me permitiu melhorar a integração entre o backend e a UI e entender melhor a experiência do usuário.
> Para manter o código sustentável, naturalmente migrei para práticas de Clean Architecture, DDD e SOLID. Hoje, independente de onde o código roda, meu foco é escrever lógicas limpas, modulares, testáveis e com baixo acoplamento.
> O que mais me atrai hoje é o desafio de projetar e escalar sistemas backend robustos que integrem capacidades de Inteligência Artificial. Meu foco técnico está em arquitetar microsserviços preparados para orquestrar LLMs, gerenciar pipelines de dados assíncronos e implementar bancos de dados vetoriais. Quero aplicar os princípios de Clean Architecture e DDD para isolar essa camada complexa de IA, garantindo que o sistema continue escalável, seguro e performático enquanto consome esses serviços.

---

## Rodada 2 — Pergunta comportamental 1 (soft skills)

**Categoria:** comportamental
**Etapa:** pergunta_comportamental_1

**Pergunta do Coach:**
> Cenário: Você é o dev Full Stack Pleno de um time 100% remoto. Um colega de frontend quer entregar uma nova feature o quanto antes reutilizando um componente existente com acoplamento alto, enquanto você avalia que isso gera dívida técnica e prefere fazer uma pequena refatoração modular antes. Vocês discordam, o prazo está apertado e o PM está pressionando por entrega.
>
> Como você conduziria essa conversa para resolver o conflito e chegar a um acordo, usando suas habilidades analíticas de negociação e sua inteligência emocional? Descreva a abordagem concreta que adotaria no dia a dia — o que diria, para quem, e como equilibraria qualidade de código com urgência do negócio.

**Resposta do usuário:**
> Proporia um meio-termo colaborativo focando nos impactos a curto e longo prazo. Usaria empatia para validar o desejo do colega de entregar rápido, ofereceria uma solução modular de baixo custo e alinharia com o PM com dados de risco.
> Reunião rápida por call/áudio (Slack/Teams) para mostrar que ouvi o objetivo dele, validando a urgência e a pressão do PM, e que reutilizar o componente faz sentido para poupar tempo. Mas meu receio é que, pelo alto acoplamento, possamos gerar efeito cascata de bugs ou dificuldades de manutenção futuras, o que pode atrasar a feature no QA.
> Sugeriria um meio-termo: refatoração apenas do trecho crítico para a nova feature, ou isolar os dados para minimizar impacto: "Para não barrar o seu avanço nem acumular dívida técnica severa, que tal fazermos uma refatoração pontual de isolamento agora? Demorará apenas algumas horas e garante que a sua entrega saia com qualidade e sem riscos de regressão no que já está em produção."
> Para o PM, abordagem de gestão de riscos com transparência, mostrando o impacto real do tempo investido vs. custo de corrigir bugs depois: "Para garantir essa entrega no prazo, temos dois caminhos: o mais rápido (usar o componente atual) tem risco X de gerar bugs e atrasar a homologação; o segundo (com refatoração rápida) nos custa algumas horas extras agora, mas elimina a chance de retrabalho. O que você prioriza neste momento?"

---

## Rodada 3 — Pergunta técnica 1 (stack)

**Categoria:** técnica
**Etapa:** pergunta_tecnica_1

**Pergunta do Coach:**
> Cenário: num sistema que já roda como microsserviços, o time precisa entregar uma funcionalidade de "relatório sob demanda" que pode levar de segundos a minutos para ser gerado. O usuário dispara a geração pelo frontend (React/TypeScript) e não pode esperar o processamento travado na requisição — senão estoura o timeout e a experiência quebra.
>
> Desenhe a solução ponta a ponta e explique suas decisões práticas:
> - Como o frontend dispara o pedido e acompanha o progresso/resultado sem travar a tela?
> - Como o backend em Spring Boot publica o trabalho numa fila (RabbitMQ) para processamento assíncrono, e como você garante idempotência e tratamento de falha/retry?
> - Onde você persiste o status e o resultado — PostgreSQL ou Redis? Por quê? (pode usar os dois com papéis distintos)
> - Como aplicaria Ports and Adapters / Clean Architecture para isolar essa lógica de processamento e de mensageria do domínio?
> - Por fim, como você containerizaria isso (Docker/Kubernetes) e qual ponto de observabilidade considera essencial?

**Resposta do usuário:**
> Para evitar timeouts e garantir UX fluida, solução assíncrona baseada em Pub/Sub. Frontend inicia processo e usa polling para acompanhar progresso; backend isola regras via Arquitetura Hexagonal, processa via mensageria e persiste estados otimizados.
> 1. Frontend (React/TS): POST /relatorios retorna 202 Accepted com id de rastreio; tela não trava; React faz polling via useEffect (3-5s) em GET /relatorios/{id}; enquanto gera, status PROCESSING; ao terminar, COMPLETED com URL de download.
> 2. Backend (Spring Boot + RabbitMQ): publica em Exchange Direct; Message Listener consome fila assincronamente; idempotência via UUID (chave de negócio) — reenvio checa status existente; falha vai para DLQ com retry exponencial antes de descarte/notificação.
> 3. Persistência: Redis para status do job (PROCESSING/FAILED/COMPLETED) e payload temporário, com alta taxa de leitura/escrita e TTL para limpar cache; PostgreSQL apenas para auditoria/histórico permanente.
> 4. Ports and Adapters (Clean Architecture): domínio isento de frameworks (entidades + Output Ports); casos de uso orquestram sem saber S3/fila; adaptadores (Controller Spring entra, adaptador RabbitMQ consome e invoca caso de uso, adaptador S3 implementa porta de saída).
> 5. Containerização/Observabilidade: Docker + Kubernetes com HPA nos pods consumidores do RabbitMQ; observabilidade essencial via Distributed Tracing (OpenTelemetry/Micrometer Tracing) para rastrear ciclo completo React -> Spring Boot -> RabbitMQ -> job.

---

## Rodada 4 — Pergunta técnica 2 (aprofundamento em função alvo)

**Categoria:** técnica
**Etapa:** pergunta_tecnica_2

**Pergunta do Coach:**
> No seu aquecimento você apontou como desafio de crescimento arquitetar microsserviços para orquestrar LLMs, pipelines assíncronos e bancos vetoriais, mantendo a camada de IA isolada. Nesta rodada quero que você aprofunde duas decisões práticas de Engenheiro Full Stack:
>
> (a) Decomposição — Monolito modular vs. Microsserviços:
> Para esse cenário específico, como você decidiria entre um monolito modular bem limiteado e microsserviços? Quais sinais concretos (escala de inferência/custo de GPU, independência de times, acoplamento de domínio, necessidade de deploy independente, latência de banco vetorial) fariam você inclinar para um ou outro? Quais os trade-offs reais de cada caminho (complexidade operacional, consistência, observabilidade, custo) que um Pleno precisa enxergar antes de 'sair microservizando'?
>
> (b) Isolamento da camada de IA (Ports & Adapters):
> Dado seu domínio isento de frameworks (Hexagonal), como você modelaria os ports e adapters para que trocar o provedor de LLM (ex.: Claude para outro) ou o banco vetorial não vazasse para o domínio? Como você trataria o não-determinismo, retry/timeout e possíveis respostas parciais de chamadas de IA sem comprometer a consistência da operação de negócio — e onde essa preocupação se concentraria (caso de uso, adaptador, orquestrador)?

**Resposta do usuário:**
> Foco na separação rígida de responsabilidades; transição para microsserviços exige maturidade operacional para justificar custo; Hexagonal resolve acoplamento via contratos abstratos (interfaces) no domínio.
> (a) Decomposição: regra de ouro = nunca iniciar com microsserviços; usar monolito modular com Bounded Contexts isolados e migrar só quando a dor for real. Sinais para microsserviços: escala de inferência/custo de GPU (picos derrubam sistema, instâncias A100/H100), independência de times (sem gargalo de merge/deploy), latência de banco vetorial (rede causa gargalo se na mesma máquina). Trade-offs: complexidade (Distributed Tracing, Service Mesh, CI/CD), consistência (ACID local no monolito vs Sagas/Event Sourcing distribuído), custo (infra mínima de nuvem e monitoramento sobe muito).
> (b) Isolamento IA (Ports & Adapters): domínio define interfaces puras (Ports) sem libs externas, ex.: LLMProvider.gerarResposta(prompt); Adapters (ClaudeAdapter/OpenAIAdapter) implementam; trocar provedor = mudar Adapter no Composition Root, sem tocar domínio. Não-determinismo/retry/timeout tratados primariamente no Adaptador (retry/fallback transparente); Orquestrador consome eventos parciais do adaptador, monta payload final e só então executa regras de domínio (salvar/validar), garantindo consistência das transações.

---

## Rodada 5 — Pergunta comportamental 2 (objetivo de carreira)

**Categoria:** comportamental
**Etapa:** pergunta_comportamental_2

**Pergunta do Coach:**
> Seu objetivo de carreira declarado é o crescimento técnico rumo a Sênior, com foco em arquitetar sistemas que orquestram IA. O salto de Pleno para Sênior costuma envolver não só dominar a stack, mas assumir protagonismo em decisões e elevar o nível técnico de quem está ao redor. Numa entrevista, quero entender como você conduz esse plano de evolução na prática:
> - Quais são as 1-2 lacunas concretas que você identificou entre seu nível atual (Pleno) e o Sênior, e que ações específicas você tem tomado hoje para fechá-las (estudo direcionado, projetos, contribuição em código crítico, liderança técnica em alguma frente)?
> - Como você busca mentoria e aprendizado contínuo — você tem um "go-to person" ou comunidade, e como transforma o que aprende em aplicação no dia a dia do time?
> - Como você mede sua própria evolução rumo ao Sênior — que sinais (seus ou do time/gestor) te dizem que você está no caminho certo, e como você corrige o rumo se sentir estagnado?

**Resposta do usuário:**
> Transição para Sênior exige visão sistêmica e impacto multiplicador.
> 1. Lacunas/ações: visão de negócio vs técnica — Pleno foca em COMO implementar, Sênior no PORQUÊ; estuda metodologias de análise de ROI para impacto financeiro de latência/custo de inferência. Complexidade de arquitetura: participa ativamente de PoCs e desenha fluxos complexos em código crítico (resiliência, escalabilidade, segurança) para mitigar riscos de orquestração de IA (hallucinations, latência, streaming).
> 2. Mentoria/aprendizado: acompanha Hugging Face, arXiv, criadores técnicos e autores de LLMs (LangChain, LlamaIndex).
> 3. Métricas de evolução: nº de decisões arquiteturais em que foi protagonista/consultada (não só executor) e redução de complexidade nas PRs revisadas para juniores; correção de rota via feedback com gestores e assumindo liderança técnica em nova feature ou bloco de código complexo.

---

## Rodada 6 — Feedback e encerramento

**Status:** CONCLUÍDA (rodada 6 de 6)

**Pontuação geral:** 8/10

**Resumo do Coach:** Candidato Pleno consistentemente acima da média em profundidade técnica e soft skills, com lacunas pontuais em quantificação de impacto de negócio e em maturidade operacional/liderança técnica visível.

**Feedback final:**
> Ao longo das 6 rodadas, você demonstrou um perfil Pleno raro: domínio amplo e atualizado (Java/Spring + React/Vue/TS), raciocínio arquitetural maduro (Hexagonal/Ports & Adapters, isolamento da camada de IA, julgamento sólido de monolito modular vs microsserviços) e soft skills de alto nível (resolução de conflitos com empatia e gestão de riscos de dois caminhos, comunicação transparente com o PM). Suas respostas técnicas foram quase sempre production-grade — idempotência por UUID, DLQ com retry exponencial, Redis/PostgreSQL com papéis distintos e tracing distribuído. O ponto de atenção é que, nas questões de negócio e operação, você tende ao conceitual: cita ROI, PoCs e liderança técnica como intenção/plano, mas raramente traz números concretos (custo por inferência, SLA de latência) ou um exemplo real de PR revisada ou PoC liderada. Isso é exatamente a fronteira Pleno→Sênior que você mesmo identificou — e fechá-la é o que separa "executa bem" de "decide e eleva o time".

**Justificativa (8/10):** Como Pleno, você ficou consistentemente acima da linha de base: entregou designs assíncronos e de mensageria prontos para produção e demonstrou maturidade comportamental rara para o nível. A nota 8 reflete que o raciocínio é forte em execução e arquitetura, mas ainda para na porta da propriedade de negócio e da liderança técnica visível — o gap que você mesmo apontou e que é o salto natural para Sênior.

**Destaque positivo:** Raciocínio arquitetural coerente e maduro — em especial o isolamento limpo da camada de IA via Ports & Adapters e o julgamento pragmático de "nunca começar com microsserviços" — somado a uma resolução de conflitos empática e baseada em dados.

**Áreas para melhorar:**
1. Quantificar o impacto de negócio com números concretos (custo por inferência, SLA de latência vs retenção/receita, ROI real) em vez de menções conceituais de ROI — feche a ponte negócio-técnica com dados.
2. Elevar a maturidade operacional além do tracing: definir SLOs, alertas, guardrails de custo para GPU/LLM e um runbook de incidentes/capacidade — um diferencial Pleno→Sênior que você pode começar a praticar já.
3. Tornar mentoria e liderança técnica concretas: cite um exemplo real de PR de júnior que você revisou/elevou ou de uma PoC que você liderou, em vez de enquadrá-las apenas como métrica futura.

**Próximos passos:**
1. Escolha um sistema real e escreva uma análise de impacto de negócio com números (custo por inferência, SLA de latência vs retenção) para exercitar a ponte negócio-técnica.
2. Lidere de ponta a ponta uma PoC ou a revisão de uma PR complexa de júnior e registre uma ADR (Architecture Decision Record) curta para construir liderança técnica visível.
3. Adicione um checklist de prontidão operacional (SLOs, alertas, guardrails de custo de LLM/GPU, runbook) ao seu próximo design e pratique apresentá-lo a um PM.

**Categoria:** feedback
**Etapa:** feedback_encerramento
**Modo:** perfil (sem vaga específica)
**Nível:** Pleno (foco em aplicação prática)
**Status:** concluída (rodada 6 de 6)

**Feedback do Coach:**
> Pontuação geral: 8/10.
>
> Avaliação consolidada: ao longo das 6 rodadas, você demonstrou um perfil Pleno raro — domínio amplo e atualizado (Java/Spring + React/Vue/TS), raciocínio arquitetural maduro (Hexagonal/Ports & Adapters, isolamento da camada de IA, julgamento sólido de monolito modular vs microsserviços) e soft skills de alto nível (resolução de conflitos com empatia e gestão de riscos de dois caminhos, comunicação transparente com o PM). Suas respostas técnicas foram quase sempre production-grade: idempotência por UUID, DLQ com retry exponencial, Redis/PostgreSQL com papéis distintos e tracing distribuído. O ponto de atenção é que, nas questões de negócio e operação, você tende ao conceitual — cita ROI, PoCs e liderança técnica como intenção/plano, mas raramente traz números concretos (custo por inferência, SLA de latência) ou um exemplo real de PR revisada ou PoC liderada. Isso é exatamente a fronteira Pleno→Sênior que você mesmo identificou.
>
> Destaque positivo: raciocínio arquitetural coerente e maduro — em especial o isolamento limpo da camada de IA via Ports & Adapters e o julgamento pragmático de "nunca começar com microsserviços" — somado a uma resolução de conflitos empática e baseada em dados.
>
> Áreas para melhorar:
> 1. Quantificar o impacto de negócio com números concretos (custo por inferência, SLA de latência vs retenção/receita) em vez de menções conceituais de ROI.
> 2. Elevar a maturidade operacional além do tracing: SLOs, alertas, guardrails de custo para GPU/LLM e runbook de incidentes/capacidade.
> 3. Tornar mentoria e liderança técnica concretas: cite um exemplo real de PR de júnior revisada/elevada ou PoC liderada.
>
> Próximos passos:
> 1. Escrever uma análise de impacto de negócio com números para um sistema real (custo por inferência, SLA vs retenção).
> 2. Liderar de ponta a ponta uma PoC ou revisão de PR complexa de júnior e registrar uma ADR curta.
> 3. Adicionar um checklist de prontidão operacional (SLOs, alertas, guardrails de custo, runbook) ao próximo design e apresentá-lo a um PM.

---
