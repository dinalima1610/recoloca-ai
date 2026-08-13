# Recoloca AI 💼

Projeto desenvolvido durante uma imersão com IA proporcionada pela Alura https://www.alura.com.br/, com foco em agentes conversacionais aplicados à recolocação e ao desenvolvimento de carreira.

O **Recoloca AI** organiza personas, skills, planos de aula e arquivos de estado em Markdown para conduzir um fluxo de apoio profissional com múltiplos agentes.

## 🔎 Visão Geral

O projeto usa o **Maestro** como ponto único de contato com o usuário. Ele conduz o quiz inicial, consolida o perfil profissional e despacha tarefas especializadas para outros agentes.

Agentes previstos no roteiro:

- **Maestro**: orquestra a conversa, aplica o quiz, mantém o estado e despacha tarefas
- **Scout**: busca vagas alinhadas ao perfil do usuário
- **Curator**: recomenda cursos da Alura com base nas lacunas identificadas nas vagas
- **Coach**: conduz uma entrevista simulada em 6 rodadas

A quarta aula, relacionada ao agente **Coach**, não foi realizada durante a imersão, ficou como sugestão de implementação para completar o roteiro proposto.
O agente Coach foi implementado após a finalização da imersão, seguindo dicas sugeridas pelos instrutores.

## 📚 Origem dos Planos e Agentes

Os arquivos `PLAN-AULA-?-by-[model].md` foram inicialmente gerados a partir de prompts e posteriormente complementados durante a evolução do projeto. Como sugestão, os instrutores publicaram os planos gerados para a gravação da imersão.

A partir desses planos, foram criados os arquivos de agentes, personas, skills, estruturas de dados e evidências presentes no projeto.

## 🧭 Menu Principal

```text
A - Buscar vagas
B - Encontrar cursos para preencher lacunas de habilidades
C - Praticar com uma entrevista simulada
D - Refazer o quiz
```

## ⚙️ Como Funciona

1. O usuário interage com o Maestro.
2. O Maestro verifica ou conduz o quiz de perfil.
3. O perfil consolidado é salvo em `data/user-profile.md`.
4. O Maestro apresenta o menu A/B/C/D.
5. As opções A, B e C são delegadas para agentes especializados.
6. Os resultados são persistidos em arquivos Markdown dentro de `data/`.

## 🎬 Demonstração

![Fluxo do Recoloca AI](docs/assets/recoloca-ai-demo.png)

| Etapa | Evidência |
| --- | --- |
| Quiz e perfil consolidado | [Ver print](docs/assets/quiz-perfil.png) |
| Busca de vagas com Scout | [Ver print](docs/assets/opcao-a-vagas.png) |
| Recomendações de cursos com Curator | [Ver print](docs/assets/opcao-b-cursos.png) |
| Entrevista simulada com Coach | [Ver print](docs/assets/opcao-c-entrevista.png) |

## ✨ Conteúdos Praticados e Conceitos Aprendidos

Durante o desenvolvimento do Recoloca AI, foram praticados conceitos de
orquestração de agentes, definição de personas, uso de skills especializadas e
persistência de contexto em arquivos Markdown.

Principais pontos trabalhados:

- Criação de um sistema multiagente com papéis separados:
  - Maestro para orquestração
  - Scout para busca de vagas
  - Curator para recomendação de cursos
  - Coach para simulação de entrevistas
- Uso de arquivos Markdown como interface de configuração, memória e execução:
  - `AGENTS.md`
  - `personas/*.md`
  - `skills/*.md`
  - `data/*.md`
- Separação entre persona, skill e protocolo de despacho.
- Definição de envelopes de entrada e saída para comunicação entre agentes.
- Uso do Firecrawl como ferramenta de busca e extração de dados externos.
- Tratamento de fallback quando ferramentas externas não estão disponíveis.
- Construção de fluxos dependentes de artefatos anteriores:
  - quiz gera perfil
  - perfil orienta busca de vagas
  - vagas geram lacunas de habilidades
  - lacunas orientam cursos
  - perfil e vagas orientam entrevista simulada
- Persistência de resultados intermediários para permitir continuidade entre
  execuções.

## 📂 Estrutura do Projeto

```text
recoloca-ai/
|-- AGENTS.md
|-- personas/
|   |-- maestro.md
|   |-- scout.md
|   |-- curator.md
|   |-- coach.md
|-- skills/
|   |-- dispatch.md
|   |-- scout-search.md
|   |-- curator-search.md
|   |-- coach-interview.md
│   |-- firecrawl.md
|-- data/
|   |-- personality-quiz.md
|   |-- user-profile.md
|   |-- job-search-results.md
|   |-- course-recommendations.md
|   |-- interview-session.md
|-- plans/
|   |-- PLAN-AULA.md
|   |-- PLAN-AULA-1-by-Hy3.md
|   |-- PLAN-AULA-2-by-Hy3.md
|   |-- PLAN-AULA-3-by-Hy3.md
|   |-- PLAN-AULA-4-by-Hy3.md
|-- .firecrawl/

```

## 👥 Personas

### 🎼 Maestro

Arquivo: `personas/maestro.md`

Responsável por:

- Saudação e condução da conversa
- Verificação do quiz
- Geração do perfil consolidado
- Apresentação do menu
- Despacho para Scout, Curator e Coach
- Consolidação das respostas para o usuário

### 🔍 Scout

Arquivo: `personas/scout.md`

Busca vagas alinhadas ao perfil do usuário em portais como:

- Indeed
- InfoJobs
- Glassdoor
- LinkedIn
- Catho
- Vagas.com

A saída é salva em `data/job-search-results.md`.

### 🎓 Curator

Arquivo: `personas/curator.md`

Busca cursos na Alura com base nas habilidades faltantes identificadas nas vagas.

A saída é salva em `data/course-recommendations.md`.

### 🎤 Coach

Arquivo: `personas/coach.md`

Conduz uma entrevista simulada em 6 rodadas:

1. Aquecimento com pergunta inicial.
2. Pergunta comportamental.
3. Pergunta técnica.
4. Pergunta técnica de aprofundamento.
5. Pergunta comportamental.
6. Feedback final.

A sessão é salva em `data/interview-session.md`.

No roteiro da imersão, esta etapa ficou como sugestão para completar o fluxo proposto.

## 🧩 Skills

- `skills/dispatch.md`: protocolo de despacho entre Maestro e agentes especializados
- `skills/scout-search.md`: busca, extração, filtro e ranqueamento de vagas
- `skills/curator-search.md`: busca de cursos na Alura
- `skills/coach-interview.md`: roteiro da entrevista simulada

## 🛠️ Ferramentas Necessárias

Para executar os fluxos conforme descritos nos arquivos do projeto, é necessário um ambiente de agentes capaz de ler arquivos Markdown, manter contexto conversacional e despachar tarefas para agentes especializados.

Exemplos de ferramentas e recursos compatíveis com o que o projeto descreve:

- **Zed IDE com agentes**
  - Ambiente citado em `AGENTS.md` e `personas/maestro.md`
  - Deve oferecer suporte a ferramentas como `spawn_agent`, `find_path` e `terminal`
  - Usado para o Maestro atuar como orquestrador e delegar tarefas para Scout, Curator e Coach

- **OpenRouter API key**
  - Necessaria para configurar o provedor/modelo de IA usado pelos agentes no Zed
  - Deve ser configurada no Zed conforme o fluxo da Aula 1

- **`spawn_agent`**
  - Ferramenta usada pelo Maestro para despachar agentes especializados
  - Exemplos de despacho:
    - Scout: buscar vagas tech
    - Curator: buscar cursos na Alura
    - Coach: conduzir entrevista simulada em rodadas

- **`find_path`**
  - Ferramenta usada pelo Maestro para verificar se arquivos de estado existem
  - Exemplo de uso previsto:
    - verificar se `data/personality-quiz.md` existe
    - decidir se o quiz deve continuar, recomeçar ou ser considerado concluído

- **`terminal`**
  - Ferramenta disponível no ambiente do agente, conforme descrito na persona Maestro
  - Pode ser usada para apoiar verificações locais e execução de comandos necessários ao fluxo

- **Firecrawl CLI**
  - Ferramenta preferencial para busca e extração de conteúdo usada pelos agentes Scout e Curator
  - Scout usa Firecrawl para buscar vagas em portais como Indeed, InfoJobs e Glassdoor, alternativamente
    em LinkedIn, Catho e Vagas.com
  - Curator usa Firecrawl para buscar cursos em `alura.com.br`

- **Chave de API do Firecrawl**
  - Necessária para autenticar a CLI do Firecrawl (criar uma conta gratuita)
  - Deve estar configurada na variável de ambiente `FIRECRAWL_API_KEY`

Verificação sugerida da CLI:

```bash
firecrawl --status
```

Variável esperada:

```bash
FIRECRAWL_API_KEY
```

Exemplos de comandos previstos nas skills:

```bash
firecrawl search "vagas desenvolvedor backend python pleno sao paulo site:infojobs.com.br" \
  --scrape --limit 5 -o .firecrawl/scout-infojobs.json --json
```

```bash
firecrawl search "curso nestjs alura.com.br" \
  --scrape --limit 5 -o .firecrawl/curator-nestjs.json --json
```

```bash
firecrawl scrape "<url_da_vaga>" -o .firecrawl/vaga.md
```

```bash
firecrawl scrape "<url_do_curso>" -o .firecrawl/curso.md
```

## 🔐 Arquivos de Estado e Privacidade

Os arquivos em `data/` são reais e armazenam o estado local da execução:

- `personality-quiz.md`: respostas do quiz
- `user-profile.md`: perfil consolidado
- `job-search-results.md`: resultados do Scout
- `course-recommendations.md`: recomendações do Curator
- `interview-session.md`: histórico da entrevista simulada


## 🚀 Como Executar

Este projeto é executado em um ambiente de agentes, não por meio de um servidor, API ou aplicação tradicional.

1. Abra o diretório `recoloca-ai/` em um ambiente com suporte a agentes, como o Zed IDE.

2. Garanta que o agente principal leia o arquivo:

```text
AGENTS.md
```

3. O `AGENTS.md` instrui o agente a adotar imediatamente a persona:

```text
personas/maestro.md
```

4. A partir disso, interaja com o Maestro pela conversa. Ele deve:

- verificar `data/personality-quiz.md`
- aplicar ou retomar o quiz, se necessário
- gerar ou carregar `data/user-profile.md`
- apresentar o menu A/B/C/D
- despachar Scout, Curator ou Coach conforme a opção escolhida

5. Para usar os fluxos de busca de vagas e cursos, configure o Firecrawl antes da execução:

```bash
firecrawl --status
```

E garanta que a variável esteja configurada:

```bash
FIRECRAWL_API_KEY
```

6. Exemplo de início de interação com o agente:

```text
Olá, quero começar meu processo de recolocação.
```

Ou simplesmente:

```text
Leia e siga o AGENTS.md
```

Ou, caso o perfil já esteja preenchido:

```text
A
```

para buscar vagas, ou:

```text
B
```

para buscar cursos com base nas lacunas identificadas.

7. Os resultados serão salvos localmente nos arquivos de estado em `data/`.

```text
data/personality-quiz.md
data/user-profile.md
data/job-search-results.md
data/course-recommendations.md
data/interview-session.md
```

## 📝 Observação sobre Execução

Este projeto não contém uma aplicação executável tradicional, API, frontend ou manifesto de dependências. 
Não há scripts em nenhuma linguagem de programação, scripts de shell ou qualquer código para implementar os agentes, somente scripts artefatos auxiliares do Firecrawl.

A execução acontece por meio de um ambiente de agentes, que se personificam diretamente através do seu
comportamento e por respostas conversacionais. 
O agente principal é capaz de interpretar `AGENTS.md`, adotar a persona Maestro, ler e escrever arquivos Markdown em `data/` e acionar ferramentas como `spawn_agent`, `find_path`, `terminal` e Firecrawl, e os demais agentes.

Os agentes não devem inventar dados. Quando uma busca ou ferramenta falhar, a falha deve ser registrada no campo `erros`.

## 👤 Autor

Desenvolvido por **Diná Andrade Lima**

*   🔗 [**LinkedIn**](https://www.linkedin.com/in/din%C3%A1-andrade-lima/)
*   📂 [**GitHub**](https://github.com/dinalima1610)
