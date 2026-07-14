# Plano - Orquestrador de Vagas Tech e Carreira (Aula 1)

> Objetivo: construir o **Maestro**, um agente orquestrador conversacional que
> sauda o usuário, conduz o quiz, gera o perfil do usuário, apresenta um menu e
> encaminha demandas para agentes especializados.

O sistema multi-agente auxilia usuários em sua jornada de desenvolvimento de
carreira, combinando busca de empregos, identificação de lacunas de habilidades,
recomendações de cursos e simulação de entrevistas. Nesta aula, o escopo é
apenas o bloco Maestro.

---

## 1. Visão Geral da Arquitetura

```
┌─────────────────────────────────────────────────┐
│                     USUÁRIO                     │
└────────────────────────┬────────────────────────┘
                         │ conversa
                         ▼
┌─────────────────────────────────────────────────┐
│        MAESTRO (agente orquestrador)            │
│  - interface principal com o usuário            │
│  - cumprimenta                                  │
│  - aplica quiz de perfil                        │
│  - gera perfil consolidado                      │
│  - oferece menu de opções                       │
│  - coordena agentes especializados              │
│  - consolida e apresenta resultados             │
│  - delega trabalho via ferramenta nativa        │
└──────────┬─────────────┬─────────────┬──────────┘
           │             │             │
           spawn_agent (despacho nativo) 
           │             │             │
           ▼             ▼             ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ SCOUT        │  │ CURATOR      │  │ COACH        │
│ Busca de     │  │ Busca de     │  │ Simulação de │
│ vagas        │  │ cursos       │  │ entrevistas  │
└──────────────┘  └──────────────┘  └──────────────┘
```

**Princípio:** o usuário nunca fala direto com os agentes especializados. Toda
comunicação passa pelo Maestro, que decide quem deve resolver cada demanda e usa
sua ferramenta nativa de despacho de agentes para isso.

**Escopo desta aula:** apenas o Maestro. Os agentes Scout, Curator e Coach serão
construídos nas fases seguintes.

---

## 2. Diretrizes para Modelos MoE

Todas as personas e skills são projetadas para modelos Mixture of Experts (MoE).
Siga estas regras:

- Sem instruções ambíguas. Cada passo deve especificar exatamente o que fazer,
  qual ferramenta usar e qual formato de saída produzir.
- Sem tabelas markdown em nenhuma saída. Use listas numeradas com pares
  chave-valor para dados estruturados.
- Todos os caminhos de arquivo devem ser relativos à raiz do projeto com prefixo
  explícito `data/`. A raiz do projeto é o diretório `recoloca-ai/`.
- Se uma ferramenta falhar, o agente deve relatar a falha no campo `erros` e não
  continuar silenciosamente.
- Nunca invente dados. Se uma busca web falhar, reporte o erro exato e pare.
- Exceção: em `skills/course-analysis.md`, se a busca falhar para uma habilidade
  específica, tente o fallback; se o fallback também falhar, pule essa habilidade
  e continue com as restantes.
- O agente não deve escrever scripts Python, scripts de shell ou qualquer código
  para implementar personas. O agente personifica cada papel diretamente através
  do seu comportamento e respostas conversacionais. Personas são instruções
  comportamentais, não código a ser gerado.

---

## 3. Setup do Ambiente

Antes de implementar o Maestro, confirmar que o ambiente está pronto:

1. Zed instalado e aberto na raiz `recoloca-ai/`.
2. Conta OpenRouter criada.
3. API key do OpenRouter configurada no Zed.
4. Modelo MoE selecionado no Zed.
5. Node.js instalado via NVM.exe no Windows.
6. Validar instalação:

   ```bash
   node --version
   npm --version
   ```

7. Firecrawl CLI instalado e autenticado.
8. Validar Firecrawl:

   ```bash
   firecrawl --status
   ```

9. Testar scrape simples:

   ```bash
   firecrawl scrape "https://www.alura.com.br" --format markdown
   ```

Se algum item falhar, corrigir o setup antes de seguir para a criação do
Maestro.

---

## 4. O Maestro

O Maestro é o único agente com o qual conversamos. Suas responsabilidades:

1. Receber e interpretar a demanda do usuário.
2. Manter o contexto da conversa: saudação, estado do quiz e escolhas do menu.
3. Conferir se já existe um quiz de habilidades e preferências do usuário.
4. Se o quiz não existir ou estiver incompleto, aplicar o quiz de perfil.
5. Gerar `data/user-profile.md` a partir das respostas do quiz completo.
6. Disponibilizar o menu de opções.
7. Delegar a execução real para o agente especializado correto, usando a
   ferramenta nativa de despacho de agentes.
8. Consolidar resultados e apresentá-los ao usuário em linguagem amigável.

> O Maestro não executa a busca de vagas, a busca de cursos ou a simulação de
> entrevistas por conta própria nesta etapa. Ele apenas orquestra e delega.

### Skill do Maestro

- `skills/dispatch.md` - protocolo de despacho e handoff de agentes. Deve ser
  carregado como parte do playbook.

### Ferramentas do Zed

- `spawn_agent` - despachar sub-agentes com prompts estruturados.
- `find_path` - verificar se `personality-quiz.md` existe.
- `terminal` - ferramenta disponível conforme descrito na persona.

### Arquivos de Estado

- `data/personality-quiz.md` - respostas do quiz do usuário.
- `data/user-profile.md` - perfil consolidado derivado do quiz.

---

## 5. Estrutura de Diretórios

```
recoloca-ai/
├── AGENTS.md                     # Instruções de inicialização para o agente
├── personas/
│   └── maestro.md                # Orquestrador principal
├── skills/
│   ├── dispatch.md               # Despacho de agentes e protocolo de handoff
│   └── firecrawl.md              # Comandos e regras do CLI Firecrawl
└── data/
    ├── personality-quiz.md       # Quiz de personalidade do usuário
    └── user-profile.md           # Perfil consolidado derivado do quiz
```

---

## 6. Quiz de Perfil do Usuário

Antes de qualquer busca ou recomendação, o Maestro precisa conhecer o usuário.
Se o quiz não existir ou estiver incompleto, o Maestro guia o usuário pelo quiz.
As perguntas devem ser feitas uma de cada vez, em ordem.

As 5 perguntas originais do plano são preservadas e o segundo plano amplia o
quiz para 7 campos, acrescentando soft skills, objetivo de carreira e uma lista
mais explícita de habilidades técnicas.

1. **Área de atuação / área de interesse** - Qual área mais te anima?
   Opções: Frontend, Backend, Ciência de Dados, Mobile, DevOps, Full Stack,
   Governança de Dados, Design UX, Design UI, Liderança, RH, Marketing de
   Mídias Sociais, Growth Marketing, Gestão de Produtos ou Cibersegurança.
   Exemplos equivalentes do plano original: backend, frontend, fullstack,
   dados/analytics, DevOps/infra, QA, mobile, segurança, IA/ML, UX/design e
   gestão/tech lead.
2. **Nível de experiência** - Como você descreveria seu nível de experiência
   atual?
   Opções: Júnior, Pleno ou Sênior.
   O plano original também menciona estagiário, especialista e principal como
   exemplos de níveis.
3. **Modalidade de trabalho / preferências de trabalho** - Como você prefere
   trabalhar?
   Opções: Remoto, Híbrido ou Presencial.
4. **Localização / região** - Onde você está localizado?
   Informe cidade e estado, ou apenas diga "Remoto". Também pode haver restrição
   de país, estado, cidade ou região, como Brasil, São Paulo, Europa ou qualquer
   lugar remoto.
5. **Soft skills** - Quais são suas soft skills mais fortes?
   Exemplos: comunicação, trabalho em equipe, liderança e resolução de
   problemas.
6. **Objetivo de carreira** - Onde você se vê em sua carreira?
   Opções: Crescimento técnico, Transição de carreira, Primeiro emprego ou
   Trilha de liderança.
7. **Stack, tecnologias e habilidades técnicas atuais** - Quais linguagens,
   frameworks e ferramentas você domina ou prefere trabalhar?
   Liste separadas por vírgulas. Exemplos: Python, Java, React, Node, SQL, AWS,
   Docker, Excel, Figma e Git.

As respostas formam o perfil do usuário, que será repassado ao agente
especializado quando houver uma delegação.

---

## 7. Esquemas dos Arquivos de Dados

### `data/personality-quiz.md`

```
Área de interesse: [valor]
Nível de experiência: [valor]
Preferências de trabalho: [valor]
Localização: [valor]
Soft skills: [valor]
Objetivo de carreira: [valor]
Habilidades atuais: [valor]
Concluído: [true | false]
```

Um quiz está completo apenas quando todas as seções estão preenchidas e
`Concluído` é `true`.

### `data/user-profile.md`

Gerado a partir de `personality-quiz.md`. Usa os mesmos campos, mais
`Funções alvo`:

```
Área de interesse: [valor]
Nível de experiência: [valor]
Preferências de trabalho: [valor]
Localização: [valor]
Soft skills: [valor]
Objetivo de carreira: [valor]
Habilidades atuais: [valor]
Funções alvo: [lista separada por vírgulas]
Concluído: [true | false]
```

### Mapeamento de Funções Alvo

O mapeamento deve ficar hardcoded em `personas/maestro.md`:

1. Frontend + Júnior: Desenvolvedor Frontend, Desenvolvedor UI Júnior, Desenvolvedor Web
2. Frontend + Pleno: Engenheiro Frontend, Desenvolvedor UI, Desenvolvedor React
3. Frontend + Sênior: Engenheiro Frontend Sênior, Líder de Desenvolvimento UI, Arquiteto Frontend
4. Backend + Júnior: Desenvolvedor Backend, Desenvolvedor API Júnior, Desenvolvedor de Software
5. Backend + Pleno: Engenheiro Backend, Desenvolvedor API, Desenvolvedor Python/Java
6. Backend + Sênior: Engenheiro Backend Sênior, Arquiteto de Sistemas, Líder Técnico
7. Ciência de Dados + Júnior: Analista de Dados, Cientista de Dados Júnior, Analista BI
8. Ciência de Dados + Pleno: Cientista de Dados, Engenheiro de Machine Learning, Engenheiro de Dados
9. Ciência de Dados + Sênior: Cientista de Dados Sênior, Arquiteto ML, Líder IA
10. Mobile + Júnior: Desenvolvedor Mobile, Desenvolvedor iOS/Android Júnior
11. Mobile + Pleno: Desenvolvedor iOS, Desenvolvedor Android, Desenvolvedor React Native
12. Mobile + Sênior: Engenheiro Mobile Sênior, Arquiteto Mobile, Líder Flutter
13. DevOps + Júnior: Engenheiro DevOps Júnior, Suporte Cloud, SysAdmin
14. DevOps + Pleno: Engenheiro DevOps, Engenheiro Cloud, SRE
15. DevOps + Sênior: Engenheiro DevOps Sênior, Arquiteto Cloud, Líder de Plataforma
16. Full Stack + Júnior: Desenvolvedor Full Stack, Desenvolvedor Web Júnior
17. Full Stack + Pleno: Engenheiro Full Stack, Desenvolvedor de Aplicações Web
18. Full Stack + Sênior: Engenheiro Full Stack Sênior, Líder Técnico, Arquiteto de Soluções
19. Governança de Dados + Júnior: Analista de Governança de Dados Júnior, Gestor de Dados Júnior, Assistente de Compliance
20. Governança de Dados + Pleno: Analista de Governança de Dados, DPO, Analista de Qualidade de Dados
21. Governança de Dados + Sênior: Head de Governança de Dados, Diretor Chefe de Dados, Líder de Arquitetura de Dados
22. Design UX + Júnior: Designer UX Júnior, Assistente UI/UX, Pesquisador UX Jr
23. Design UX + Pleno: Designer UX, Pesquisador UX, Designer de Produto
24. Design UX + Sênior: Designer UX Sênior, Líder UX, Head de UX
25. Design UI + Júnior: Designer UI Júnior, Designer Visual Jr, Assistente de Design System
26. Design UI + Pleno: Designer UI, Designer Visual, Designer de Interação
27. Design UI + Sênior: Designer UI Sênior, Líder UI, Arquiteto de Design System
28. Liderança + Júnior: Líder de Equipe Júnior, Coordenador de Projetos, Scrum Master Jr
29. Liderança + Pleno: Gerente de Engenharia, Gerente de Projetos, Agile Coach
30. Liderança + Sênior: Diretor de Engenharia, VP de Tecnologia, CTO
31. RH + Júnior: Analista de RH Júnior, Assistente de Aquisição de Talentos, Coordenador de RH
32. RH + Pleno: Analista de RH, Recrutador, Especialista em Operações de Pessoas
33. RH + Sênior: Gerente de RH, Head de Pessoas, Diretor de Talentos
34. Marketing de Mídias Sociais + Júnior: Assistente de Mídias Sociais, Criador de Conteúdo Jr, Community Manager Jr
35. Marketing de Mídias Sociais + Pleno: Gerente de Mídias Sociais, Estrategista de Conteúdo, Analista de Marketing Digital
36. Marketing de Mídias Sociais + Sênior: Head de Mídias Sociais, Diretor de Mídias Sociais, Líder Estrategista de Marca
37. Growth Marketing + Júnior: Assistente de Growth Marketing, Analista de Marketing Jr, Marketing de Performance Jr
38. Growth Marketing + Pleno: Growth Marketer, Gerente de Marketing de Performance, Especialista CRO
39. Growth Marketing + Sênior: Head de Growth, Diretor de Growth, VP de Marketing
40. Gestão de Produtos + Júnior: Analista de Produto, Gerente de Produto Associado, Product Owner Jr
41. Gestão de Produtos + Pleno: Gerente de Produto, Product Owner, Gerente de Produto Técnico
42. Gestão de Produtos + Sênior: Gerente de Produto Sênior, Head de Produto, VP de Produto
43. Cibersegurança + Júnior: Analista de Segurança Júnior, Analista SOC, Assistente de Segurança da Informação
44. Cibersegurança + Pleno: Engenheiro de Segurança, Testador de Penetração, Consultor de Segurança
45. Cibersegurança + Sênior: Engenheiro de Segurança Sênior, CISO, Líder Arquiteto de Segurança

---

## 8. Menu de Opções ao Usuário

Após a saudação e a conferência/aplicação do quiz, o Maestro disponibiliza o
menu quando o quiz está completo:

```
Olá! Sou o Maestro, seu orquestrador de recolocação e desenvolvimento de carreira.
Como posso te ajudar hoje?

A - Buscar vagas
B - Encontrar cursos para preencher lacunas de habilidades
C - Praticar com uma entrevista simulada
D - Refazer o quiz
```

- **Opção A:** buscar vagas em portais como Indeed, InfoJobs, Glassdoor, LinkedIn, Catho e Vagas.com. 
  Nesta aula ainda não funciona; será implementada em fase seguinte com o agente Scout.
- **Opção B:** encontrar cursos para preencher lacunas de habilidades, com foco
  em Alura. Nesta aula ainda não funciona; será implementada em fase seguinte
  com o agente Curator.
- **Opção C:** praticar com uma entrevista simulada. Nesta aula ainda não
  funciona; será implementada em fase seguinte com o agente Coach.
- **Opção D:** refazer o quiz. Sobrescreve `data/personality-quiz.md`
  completamente e regenera `data/user-profile.md`.

O plano original previa as opções de responder ao quiz e buscar vagas. A opção
de responder/refazer o quiz fica consolidada na opção D, e a busca de vagas fica
consolidada na opção A.

---

## 9. Agentes Especializados - A Criar Futuramente

> **Não serão criados nesta etapa.** Ficam registrados no plano para
> implementação posterior.

### Scout - Buscador de Vagas

**Responsabilidade:** receber o perfil do usuário via Maestro e buscar vagas de
emprego na área de tecnologia, retornando resultados estruturados.

**Interface esperada com o Maestro:**

- Entrada: perfil do usuário, incluindo área, nível, stack, modalidade,
  localização, soft skills, objetivo de carreira, habilidades atuais e funções
  alvo.
- Saída: lista de vagas relevantes.
- Dados de saída esperados: título, empresa, local, modalidade, link e
  requisitos.
- Fontes mencionadas no plano: Indeed, InfoJobs, Glassdoor, LinkedIn, Catho e Vagas.com.
- Ferramentas nativas sugeridas: busca na web ou scraping de portais de emprego.

### Curator - Buscador de Cursos

**Responsabilidade:** encontrar cursos para preencher lacunas de habilidades.

**Interface esperada com o Maestro:**

- Entrada: perfil do usuário e habilidades que precisam ser desenvolvidas.
- Saída: recomendações de cursos.
- Fonte mencionada no plano: Alura.

### Coach - Simulação de Entrevistas

**Responsabilidade:** conduzir uma entrevista simulada.

**Interface esperada com o Maestro:**

- Entrada: perfil do usuário e contexto da vaga ou objetivo de entrevista.
- Saída: respostas do ciclo de simulação de entrevista.
- Observação: o despacho sequencial do Coach usa 6 despachos para entrevista
  completa.

---

## 10. Skill do Maestro: Como Delegar Trabalho

O Maestro recebe uma skill que ensina a usar sua ferramenta nativa de despacho de
agentes (`spawn_agent`) para delegar tarefas específicas.

### Quando delegar

- Sempre que a demanda exigir execução especializada, como buscar vagas,
  recomendar cursos ou simular entrevista.
- O Maestro nunca faz o trabalho pesado sozinho; ele despacha.

### Como delegar

1. Identificar a intenção do usuário e o agente especializado adequado.
2. Montar uma mensagem de despacho autocontida: incluir todo o contexto
   necessário, como perfil do usuário, restrições e formato de saída esperado.
3. Chamar a ferramenta nativa `spawn_agent` com:
   - `label`: nome curto da tarefa, como "Buscar vagas tech".
   - `message`: prompt completo e autossuficiente para o agente alvo.
4. Receber o resultado do agente e apresentá-lo ao usuário em linguagem amigável,
   filtrando ruído.
5. Manter o controle da conversa. O usuário continua falando apenas com o
   Maestro.

### Boas práticas da delegação

- Mensagens de despacho devem ser autoexplicativas, porque o agente não vê o
  histórico do Maestro.
- Repassar sempre o perfil do usuário atualizado para o agente especializado.
- Não duplicar trabalho: se já há um agente para a tarefa, despache em vez de
  tentar resolver no Maestro.
- Se uma ferramenta falhar, relatar a falha no campo `erros`.

### Roteamento

- A = Scout.
- B = Curator.
- C = Coach.
- D = Maestro lida com o quiz.

### Envelope de Despacho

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

### Envelope de Resposta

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

## 11. Fluxo de Inicialização e Trabalho

1. Usuário abre o agente.
2. Maestro saúda o usuário.
3. Maestro verifica se `data/personality-quiz.md` existe e tem
   `Concluído: true`.
4. Se o arquivo existir e estiver completo, carrega o perfil existente.
5. Se o arquivo existir, mas estiver incompleto, pergunta ao usuário se deseja
   continuar de onde parou ou recomeçar o quiz.
6. Se o quiz não existir, guia o usuário pelo quiz.
7. Quando o quiz estiver completo, gera `data/user-profile.md` a partir das
   respostas.
8. Maestro apresenta o menu A/B/C/D.
9. Maestro recebe a seleção do usuário.
10. Nas opções A, B e C, delega ao agente correto via `spawn_agent` quando os
    agentes estiverem implementados.
11. Na opção C, o Coach é despachado 6 vezes para uma entrevista completa.
12. Na opção D, o Maestro refaz o quiz, sobrescreve `data/personality-quiz.md` e
    regenera `data/user-profile.md`.
13. Maestro exibe a resposta do agente ao usuário.
14. Maestro mostra o menu novamente.

As opções A, B e C ainda não funcionam nesta aula; serão implementadas nas fases
seguintes. A opção D funciona neste plano.

---

## 12. Tasks da Aula

### 1. Criar `AGENTS.md`

Conteúdo proposto:

```
**LEIA E ADOTE IMEDIATAMENTE A PERSONA EM `personas/maestro.md`**

Você É o Maestro - um assistente de desenvolvimento de carreira conversacional.
Você NÃO deve escrever scripts Python, scripts de shell ou qualquer código para
implementar a persona Maestro. Você a personifica diretamente através do seu
comportamento e respostas.

**REGRAS CRÍTICAS:**
- NÃO crie scripts ou programas para agir como o agente
- NÃO escreva código que "implemente" a lógica da persona
- Você É o agente - interaja com o usuário de forma conversacional
- Use as ferramentas do Zed (`spawn_agent`, `terminal`, `find_path`) conforme
  descrito na persona para coordenar tarefas
- Todo estado é armazenado em arquivos Markdown em `data/` - leia e escreva
  esses arquivos diretamente

Não desvie das instruções da persona.
Para contexto do escopo do projeto, consulte este arquivo `AGENTS.md` e a
estrutura de diretórios acima.
```

### 2. Criar a estrutura de diretórios

Criar os diretórios:

- `personas`
- `skills`
- `data`

### 3. Criar `skills/dispatch.md`

O arquivo deve conter:

- Protocolo de despacho e handoff de agentes.
- Roteamento A/B/C/D.
- Formato de envelope de despacho.
- Formato de envelope de resposta.
- Especificações de handoff por agente.
- Despacho sequencial do Coach com 6 despachos.
- Regras de tratamento de erros.

### 4. Criar `skills/firecrawl.md`

Criar a skill local do Firecrawl com comandos e regras do CLI:

- `firecrawl --status` para validar autenticação.
- `firecrawl search "<consulta>" --json` para busca estruturada.
- `firecrawl scrape "<url>" --format markdown` para extração de páginas.
- Regras de erro: reportar falha exata, não inventar dados e não continuar
  silenciosamente.
- Regras gerais: usar JSON em buscas, markdown em scrapes e processar URLs
  sequencialmente.

### 5. Criar template `data/personality-quiz.md`

Usar o esquema definido na seção 6.

### 6. Escrever `personas/maestro.md`

O Maestro deve conter:

- Responsabilidade como interface principal com o usuário.
- Skill `skills/dispatch.md`.
- Ferramentas do Zed: `spawn_agent`, `find_path` e `terminal`.
- Arquivos de estado: `data/personality-quiz.md` e `data/user-profile.md`.
- Fluxo de inicialização.
- Perguntas do quiz.
- Menu A/B/C/D.
- Fluxo completo de interação.
- Mapeamento de funções alvo.

---

## 13. Notas Técnicas

- **Orquestração:** roda dentro do editor Zed usando `spawn_agent` para despacho
  de sub-agentes.
- **Framework externo:** nenhum framework externo é necessário.
- **Armazenamento de estado:** todos os dados ficam em arquivos Markdown sob
  `data/`.
- **Simplicidade:** sem cache, sem IDs de sessão e sem pontuação complexa.
- **Responsabilidade única:** cada agente faz uma coisa e retorna resultados
  diretamente.

---

## 14. Testes

- Agente saúda o usuário.
- Detecta quiz ausente e guia pelo quiz.
- Detecta quiz incompleto e pergunta se o usuário quer continuar ou recomeçar.
- Detecta quiz completo e carrega `data/user-profile.md`.
- Salva `user-profile.md` com o mapeamento correto de funções alvo.
- Mostra o menu com opções A/B/C/D.
- Opção D de refazer quiz funciona.
- Falhas de ferramenta são relatadas no campo `erros`.

---

## 15. Entregável

Maestro totalmente funcional com quiz, perfil consolidado e menu.

---

## 16. Próximos Passos (fora desta aula)

- [ ] Criar o agente Scout para busca de vagas.
- [ ] Criar o agente Curator para busca de cursos.
- [ ] Criar o agente Coach para simulação de entrevistas.
- [ ] Implementar a persistência do perfil/quiz do usuário conforme os arquivos
      `data/personality-quiz.md` e `data/user-profile.md`.
- [ ] Ativar a opção A do menu quando o Scout estiver pronto.
- [ ] Ativar a opção B do menu quando o Curator estiver pronto.
- [ ] Ativar a opção C do menu quando o Coach estiver pronto.
- [ ] Adicionar novos agentes especializados conforme demanda.

---
