## Sumário

1. [Sobre](#1---sobre)
2. [Repositórios](#2---repositórios)
3. [O que este produto resolve?](#3---o-que-este-produto-resolve)
4. [Exemplo prático](#4---exemplo-prático)
5. [Fluxo resumido](#5---fluxo-resumido)
6. [Stack técnica](#6---stack-técnica)
7. [Microservices](#7---microservices)
8. [Bibliotecas e repositórios de apoio](#8---bibliotecas-e-repositórios-de-apoio)
9. [Responsabilidade dos serviços](#9---responsabilidade-dos-serviços)
10. [Arquitetura Hexagonal](#10---arquitetura-hexagonal)
11. [Comunicação entre serviços](#11---comunicação-entre-serviços)
12. [Autenticação e autorização](#12---autenticação-e-autorização)
13. [Banco de dados](#13---banco-de-dados)
14. [Regras de aplicação de provas](#14---regras-de-aplicação-de-provas)
15. [Gabarito e acesso pós-prova](#15---gabarito-e-acesso-pós-prova)
16. [Relatórios de desempenho](#16---relatórios-de-desempenho)
17. [Padrões aplicados](#17---padrões-aplicados)
18. [Observabilidade](#18---observabilidade)
19. [Tecnologias](#19---tecnologias)
20. [Modelo de negócio](#20---modelo-de-negócio)
21. [Roadmap de desenvolvimento](#21---roadmap-de-desenvolvimento)
22. [Ordem de desenvolvimento dos repositórios](#22---ordem-de-desenvolvimento-dos-repositórios)

---

## 1 - Sobre

É uma plataforma digital de simulação realista de provas, exames, vestibulares, concursos e processos seletivos.

O objetivo não é apenas disponibilizar questões para estudo.

A proposta é reproduzir digitalmente, da forma mais fiel possível, a experiência do dia real de uma prova.

O candidato poderá:

- Realizar inscrição em uma aplicação;
- Escolher município, quando aplicável;
- Receber local e sala virtual;
- Aguardar o dia e horário definidos;
- Entrar em uma sessão controlada;
- Realizar a prova com cronômetro sincronizado pelo servidor;
- Cumprir regras de permanência, saída e finalização;
- Responder exatamente à estrutura definida para aquele exame;
- Ter eventos de segurança registrados durante a sessão;
- Receber resultado, classificação e ranking;
- Acessar o gabarito quando cumprir as regras de permanência definidas;
- Consultar relatórios individuais de desempenho;
- Identificar matérias, assuntos e tipos de questão em que mais errou;
- Receber recomendações de revisão e dicas de estudo;
- Acompanhar sua evolução entre diferentes aplicações.

A plataforma será construída para suportar diferentes tipos de provas, seletivos e concursos, adaptada a cada cenário específico. Como base inicial, iremos trabalhar com o ENEM.

Exemplos:

```text
ENEM
Vestibulares
Concursos públicos
OAB
Residência médica
Certificações profissionais
Processos seletivos
Provas institucionais
```

---

## 2 - Repositórios

| Repositório | Responsabilidade |
|---|---|
| [diad-auth-service](https://github.com/diogobackend/dia-d-auth-service) | Login, autenticação, JWT, refresh token, roles e permissões |
| `diad-api-gateway` | Entrada única, roteamento, segurança e filtros técnicos |
| `diad-candidate-service` | Cadastro, perfil e dados do candidato |
| `diad-exam-service` | Tipos de prova, edições, estruturas e políticas |
| `diad-question-service` | Banco de questões, disciplinas, assuntos e alternativas |
| `diad-application-service` | Aplicação da prova, horários, sessão, sala e regras operacionais |
| `diad-answer-service` | Recebimento e persistência das respostas |
| `diad-orchestrator-service` | Coordenação de workflows distribuídos entre microservices |
| `diad-scoring-service` | Correção e cálculo de notas |
| `diad-performance-service` | Relatórios de desempenho, evolução e recomendações |
| `diad-ranking-service` | Rankings e classificações |
| `diad-security-service` | Eventos de segurança e integridade da sessão |
| `diad-communication-service` | E-mail, WhatsApp, notificações, lembretes, retry e DLQ |
| `diad-config-server` | Configuração centralizada |
| `diad-shared-contracts` | OpenAPI, AsyncAPI e schemas de eventos |
| [diad-observability-starter](https://github.com/diogobackend/diad-observability-starter) | Logs, tracing, correlationId e métricas |
| `diad-platform-infra` | Docker, Kubernetes, bancos, mensageria e observabilidade |
| `diad-web` | Frontend React |

---

## 3 - O que este produto resolve?

Plataformas tradicionais de simulado normalmente concentram a experiência em:

- banco de questões;
- resolução livre;
- cronômetro;
- correção;
- estatísticas básicas.

A **Dia D Simulation Platform** adiciona uma camada de experiência operacional.

O sistema deve simular o contexto em que uma prova realmente acontece.

Isso inclui:

- inscrição em aplicação específica;
- horário oficial de abertura;
- horário limite para início;
- duração real da prova;
- cronômetro controlado pelo backend;
- regras de permanência mínima;
- regras de saída;
- local e sala virtual;
- sessão única;
- controle de múltiplos logins;
- registro de troca de aba;
- registro de perda de foco;
- encerramento automático;
- envio definitivo da prova;
- cálculo de resultado;
- classificação;
- ranking;
- liberação de gabarito conforme regras;
- análise pós-prova;
- histórico de aplicações.

A experiência não deve terminar quando a prova acaba.

Após a aplicação, a plataforma também deve ajudar o candidato a entender onde errou e onde precisa melhorar.

Os relatórios deverão permitir identificar:

- disciplinas com maior quantidade de erros;
- assuntos com maior dificuldade;
- áreas com melhor e pior desempenho;
- questões corretas, incorretas e não respondidas;
- percentual de acertos por disciplina;
- percentual de acertos por assunto;
- evolução entre aplicações;
- comparação com médias da aplicação;
- pontos fortes;
- pontos fracos;
- prioridades de revisão;
- recomendações e dicas de estudo.

Os fluxos distribuídos que dependem da conclusão de múltiplas etapas poderão ser coordenados pelo `diad-orchestrator-service`.

Exemplo:

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/2da9d27a-fcc2-4d88-be1e-9bdd403a4a39" />

## 4 - Exemplo prático

Imagine o seguinte cenário.

1. Diogo cria uma conta.
2. O [diad-auth-service](https://github.com/diogobackend/dia-d-auth-service) autentica o usuário.
3. O `diad-candidate-service` mantém seu perfil.
4. Diogo escolhe uma aplicação disponível.
5. O `diad-exam-service` fornece a estrutura e as regras da prova.
6. Diogo realiza a inscrição.
7. O `diad-application-service` cria sua participação.
8. O sistema associa município, local virtual e sala.
9. No dia da prova, Diogo entra na sala de espera.
10. O servidor libera a prova no horário configurado.
11. O `diad-question-service` fornece as questões.
12. O `diad-answer-service` registra as respostas.
13. O `diad-security-service` registra eventos de integridade.
14. A aplicação é finalizada pelo candidato ou automaticamente pelo servidor.
15. O `diad-application-service` publica o evento de finalização.
16. O `diad-orchestrator-service` inicia o workflow pós-prova e acompanha suas etapas.
17. O `diad-scoring-service` calcula o resultado.
18. O `diad-performance-service` gera a análise de desempenho.
19. O `diad-ranking-service` atualiza as classificações.
20. O `diad-application-service` verifica se o candidato cumpriu os critérios para acessar o gabarito.
21. O `diad-orchestrator-service` consolida o status do fluxo e identifica quando o resultado está pronto para disponibilização.
22. O `diad-communication-service` notifica o candidato quando resultado e relatório estiverem disponíveis.

---

## 5 - Fluxo resumido

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/f5f9d388-0d24-49e6-be47-63b308194b9d" />

O `diad-orchestrator-service` não substitui Kafka nem os eventos de domínio.

Sua função é coordenar processos distribuídos que possuem dependências entre etapas, mantendo o estado do workflow e acompanhando sua conclusão.

Fluxo pós-prova:

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/9deb8fde-9d3c-40a3-8a6f-c16cdf86caff" />

Eventos simples que não exigem coordenação de múltiplas etapas poderão continuar utilizando coreografia diretamente entre os serviços.

---

## 6 - Stack técnica

Principais objetivos:

- Kotlin;
- Java 25;
- Spring Boot 4.0.8;
- Gradle com Kotlin DSL;
- Arquitetura Hexagonal;
- microservices;
- event-driven architecture;
- orquestração de workflows distribuídos;
- database per service;
- API Gateway;
- autenticação centralizada;
- JWT;
- Spring Security;
- Kafka;
- RabbitMQ;
- Redis;
- Outbox Pattern;
- Inbox Pattern;
- Saga / Process Manager quando aplicável;
- idempotência;
- Feature Toggles;
- Flyway;
- OpenAPI;
- AsyncAPI;
- correlationId;
- logs estruturados;
- logging declarativo;
- mascaramento de dados sensíveis;
- Spring AOP;
- OpenTelemetry;
- OpenTelemetry Collector;
- Micrometer;
- Prometheus;
- Grafana;
- Loki;
- Tempo;
- GitHub Packages;
- GitHub Actions;
- CI/CD;
- Docker;
- Kubernetes;
- escalabilidade horizontal;
- regras configuráveis por prova;
- backend como autoridade de tempo;
- desenvolvimento incremental entre backend e frontend.

---

## 7 - Microservices

| Serviço | Responsabilidade |
|---|---|
| [diad-auth-service](https://github.com/diogobackend/dia-d-auth-service) | Autenticação e autorização |
| `diad-api-gateway` | Entrada técnica e roteamento |
| `diad-candidate-service` | Cadastro e perfil do candidato |
| `diad-exam-service` | Estrutura e políticas das provas |
| `diad-question-service` | Banco de questões |
| `diad-application-service` | Sessão, horário, sala e regras de aplicação |
| `diad-answer-service` | Respostas |
| `diad-orchestrator-service` | Coordenação de workflows distribuídos |
| `diad-scoring-service` | Correção e nota |
| `diad-performance-service` | Desempenho, evolução e recomendações |
| `diad-ranking-service` | Ranking e classificação |
| `diad-security-service` | Integridade da sessão |
| `diad-communication-service` | Comunicações |
| `diad-config-server` | Configuração centralizada |

---

## 8 - Bibliotecas e repositórios de apoio

| Repositório | Responsabilidade |
|---|---|
| `diad-platform-infra` | Docker Compose, Kubernetes, Kafka, RabbitMQ, Redis, bancos, OpenTelemetry Collector, Prometheus, Grafana, Loki e Tempo |
| `diad-shared-contracts` | OpenAPI, AsyncAPI e schemas de eventos |
| [diad-observability-starter](https://github.com/diogobackend/diad-observability-starter) | Logs textuais e estruturados, logging declarativo, mascaramento, correlationId, tracing, MDC e métricas |
| `diad-web` | Frontend React |

O `diad-observability-starter` será utilizado como biblioteca compartilhada pelos microservices da plataforma.

Sua distribuição é realizada por meio do GitHub Packages, evitando duplicação de código relacionado à observabilidade.

A biblioteca não possui servidor, banco de dados ou infraestrutura própria.

---

## 9 - Responsabilidade dos serviços

[diad-auth-service](https://github.com/diogobackend/dia-d-auth-service)

Responsável por:

- cadastro de usuário;
- login;
- validação de senha;
- JWT;
- refresh token;
- logout;
- roles;
- permissões;
- consulta de usuários;
- atualização de usuários;
- exclusão de usuários;
- gerenciamento de status e acesso dos usuários.

Roles iniciais:

```text
CANDIDATE
SCHOOL_ADMIN
PLATFORM_ADMIN
```

Tecnologias utilizadas na implementação:

```text
Kotlin
Java 25
Spring Boot 4.0.8
Spring Security
Spring Data JPA
PostgreSQL
Flyway
JWT
OpenAPI
Swagger
Gradle
GitHub Actions
diad-observability-starter
```

O serviço segue Arquitetura Hexagonal, mantendo as regras de negócio separadas das implementações de infraestrutura.

O serviço está implementado dentro do escopo inicial, com autenticação, gerenciamento de usuários e integração com a biblioteca de observabilidade.

O pipeline de integração contínua foi configurado e validado no GitHub Actions.

---

### diad-api-gateway

Responsável por:

- receber requisições externas;
- validar JWT;
- aplicar CORS;
- aplicar rate limit;
- propagar correlationId;
- rotear chamadas.

Não deve conter regra de negócio.

---

### diad-candidate-service

Responsável por:

- criar candidato;
- consultar candidato;
- atualizar perfil;
- manter município;
- vincular candidato a escola;
- manter dados básicos do candidato.

Eventos:

```text
CandidateCreated
CandidateUpdated
CandidateSchoolLinked
```

---

### diad-exam-service

Responsável pela definição das provas.

Conceitos principais:

```text
ExamType
ExamEdition
ExamDay
ExamSection
QuestionStructure
ApplicationPolicy
ScoringPolicy
RankingPolicy
```

Responsabilidades:

- cadastrar tipo de prova;
- cadastrar edição;
- definir duração;
- definir número de dias;
- definir seções;
- definir tipos de questão;
- definir pesos;
- definir critérios de eliminação;
- definir políticas de aplicação;
- definir políticas de pontuação;
- definir políticas de ranking.

---

### diad-question-service

Responsável pelo banco de questões.

Responsabilidades:

- cadastrar questão;
- importar questão;
- definir disciplina;
- definir assunto;
- definir área;
- definir alternativas;
- definir resposta correta;
- registrar ano;
- registrar banca;
- registrar fonte;
- registrar dificuldade.

Tipos possíveis:

```text
MULTIPLE_CHOICE
TRUE_FALSE
DISCURSIVE
ESSAY
PRACTICAL
```

---

### diad-application-service

Responsável pela experiência real de aplicação.

Responsabilidades:

- inscrição;
- associação do candidato à aplicação;
- sala virtual;
- local virtual;
- horário de início;
- horário limite;
- duração;
- permanência mínima;
- sessão;
- status;
- encerramento automático;
- regras de saída;
- regras de submissão;
- avaliação de acesso ao gabarito.

Conceitos:

```text
Application
ApplicationSession
VirtualLocation
VirtualRoom
ApplicationStatus
ApplicationPolicy
AnswerKeyAccessPolicy
```

Status possíveis:

```text
REGISTERED
WAITING
AVAILABLE
IN_PROGRESS
FINISHED
EXPIRED
CANCELLED
DISQUALIFIED
```

O `diad-application-service` mantém a autoridade sobre o estado da aplicação.

O `diad-orchestrator-service` poderá coordenar processos que se iniciam após mudanças relevantes de estado, mas não poderá alterar regras internas da aplicação por conta própria.

---

### diad-answer-service

Responsável por:

- registrar resposta;
- alterar resposta durante a sessão;
- garantir idempotência;
- registrar data/hora;
- bloquear alteração após finalização;
- consolidar respostas.

Eventos:

```text
AnswerSubmitted
AnswerChanged
ExamAnswersFinalized
```

---

### diad-orchestrator-service

Responsável por coordenar workflows distribuídos que atravessam múltiplos microservices.

O serviço atua como **Process Manager / Saga Orchestrator** quando um fluxo exige acompanhamento explícito das etapas.

Responsabilidades:

- iniciar workflows a partir de eventos relevantes;
- acompanhar o estado de processos distribuídos;
- coordenar a sequência lógica entre serviços;
- emitir comandos ou eventos de continuidade;
- aguardar eventos de conclusão;
- controlar timeout de etapas;
- registrar tentativas;
- evitar execução duplicada de um mesmo workflow;
- permitir retomada após falhas;
- marcar workflows como concluídos ou falhos;
- propagar correlationId e identificadores de processo;
- fornecer rastreabilidade do fluxo completo.

Exemplo:

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/4d4ee19c-a28c-4f00-8aa8-0f4fbfaf027a" />

O serviço não deve:

- calcular nota;
- gerar relatório de desempenho;
- calcular ranking;
- decidir permanência mínima;
- decidir regras de aplicação;
- armazenar respostas;
- executar regra de negócio pertencente a outro domínio.

Regra central:

```text
Orchestrator coordena.
Serviços de domínio decidem.
```

Fluxos simples e independentes continuarão utilizando coreografia por eventos sem necessidade do Orchestrator.

---

### diad-scoring-service

Responsável exclusivamente pela correção e cálculo de nota.

Responsabilidades:

- corrigir respostas;
- calcular nota;
- aplicar pesos;
- aplicar regras de pontuação;
- consolidar acertos;
- consolidar erros;
- consolidar não respondidas;
- publicar resultado de pontuação.

Estratégias possíveis:

```text
SimpleScore
WeightedScore
NegativeScore
CebraspeScore
TriScore
PercentageScore
CustomScore
```

---

### diad-performance-service

Responsável pela análise pós-prova.

Responsabilidades:

- gerar relatório individual;
- analisar desempenho geral;
- analisar desempenho por área;
- analisar desempenho por disciplina;
- analisar desempenho por assunto;
- identificar pontos fortes;
- identificar pontos fracos;
- identificar assuntos prioritários;
- comparar aplicações anteriores;
- calcular evolução;
- gerar recomendações;
- gerar dicas de estudo;
- disponibilizar dados para dashboards;
- gerar relatórios agregados para escolas.

---

### diad-ranking-service

Responsável por:

- ranking global;
- ranking por país;
- ranking por estado;
- ranking por município;
- ranking por escola;
- ranking por turma;
- ranking por prova;
- ranking por curso;
- ranking por categoria.

Redis poderá ser utilizado para leitura frequente de rankings.

---

### diad-security-service

Responsável por eventos de integridade.

Eventos possíveis:

```text
TabChanged
WindowBlurred
FullscreenExited
CopyAttempted
PasteAttempted
MultipleLoginDetected
ConnectionLost
IpChanged
SessionDuplicated
```

---

### diad-communication-service

Responsável pelas comunicações.

Exemplos:

- confirmação de cadastro;
- confirmação de inscrição;
- cartão de confirmação;
- local e sala;
- lembrete da prova;
- aviso de início;
- aviso de resultado;
- aviso de gabarito disponível;
- envio de relatório de desempenho;
- notificações institucionais.

Canais possíveis:

```text
E-mail
WhatsApp
Push
SMS
```

RabbitMQ será utilizado para filas de comunicação, retry e DLQ.

---

### diad-config-server

Responsável pela configuração centralizada dos microservices.

Responsabilidades previstas:

- disponibilizar configurações compartilhadas;
- gerenciar configurações específicas de cada serviço;
- separar configurações por ambiente;
- reduzir duplicação de configurações técnicas;
- centralizar propriedades de infraestrutura e observabilidade;
- permitir evolução independente das configurações.

Credenciais, tokens e senhas não deverão ser versionados diretamente nos arquivos de configuração.

---

### diad-shared-contracts

Responsável pelos contratos compartilhados entre os microservices.

Responsabilidades previstas:

- contratos REST;
- especificações OpenAPI;
- especificações AsyncAPI;
- schemas de eventos;
- versionamento de contratos;
- padronização de eventos;
- compatibilidade entre produtores e consumidores.

O repositório não deverá concentrar regras de negócio nem entidades de domínio compartilhadas.

---

### diad-observability-starter

Biblioteca compartilhada responsável pela padronização da observabilidade dos microservices.

Responsabilidades implementadas:

- configuração automática de observabilidade;
- logs textuais personalizados;
- logs estruturados JSON;
- logging declarativo por annotation;
- mascaramento de dados sensíveis;
- registro de parâmetros e resultados;
- registro de duração de operações;
- registro de exceções;
- correlationId;
- traceId;
- spanId;
- MDC;
- tracing distribuído;
- instrumentação de requisições HTTP;
- instrumentação de métricas;
- propagação de contexto assíncrono;
- suporte a aplicações servlet e reativas;
- propagação de correlationId em clientes HTTP.

Tecnologias:

```text
Java 25
Spring Boot 4.0.8
Spring AOP
SLF4J
Logback
Micrometer
OpenTelemetry
Prometheus
Gradle
JUnit
Mockito
JaCoCo
Checkstyle
GitHub Packages
```

A biblioteca está implementada, testada, publicada e integrada ao Auth Service.

---

### diad-platform-infra

Responsável por disponibilizar a infraestrutura compartilhada da plataforma.

Responsabilidades previstas:

- ambientes locais com Docker Compose;
- infraestrutura Kubernetes;
- bancos de dados;
- Kafka;
- RabbitMQ;
- Redis;
- OpenTelemetry Collector;
- Prometheus;
- Grafana;
- Loki;
- Tempo;
- centralização de logs;
- armazenamento e consulta de métricas;
- armazenamento e consulta de traces;
- dashboards de observabilidade;
- monitoramento dos microservices.

A infraestrutura será desenvolvida incrementalmente, começando pela observabilidade.

O objetivo inicial será integrar o Auth Service à infraestrutura de monitoramento, utilizando o `diad-observability-starter`.

---

### diad-web

Responsável pela interface da plataforma.

Responsabilidades previstas:

- cadastro;
- login;
- gerenciamento de perfil;
- listagem de provas;
- inscrição em aplicações;
- cartão de confirmação;
- sala de espera;
- realização de provas;
- exibição do cronômetro;
- envio de respostas;
- consulta de resultados;
- consulta de gabaritos;
- rankings;
- relatórios de desempenho;
- dashboards.

O frontend não deverá concentrar regras críticas de negócio.

---

## 10 - Arquitetura Hexagonal

Cada microservice deve seguir:

```text
src/main/kotlin/com/diadsimulation/{service}/
├── core/
│   ├── common/
│   ├── domain/
│   │   ├── model/
│   │   ├── exception/
│   │   └── valueobject/
│   ├── port/
│   │   ├── input/
│   │   └── output/
│   └── usecase/
└── app/
    ├── adapter/
    │   ├── input/
    │   │   ├── web/
    │   │   └── messaging/
    │   └── output/
    │       ├── persistence/
    │       ├── messaging/
    │       └── client/
    └── configuration/
```

No `diad-orchestrator-service`, o mesmo padrão será utilizado.

Seu domínio será relacionado ao estado do workflow:

```text
Workflow
WorkflowStep
WorkflowStatus
WorkflowContext
ProcessInstance
```

Princípios de implementação:

- regras de negócio concentradas nos UseCases e modelos de domínio;
- portas de entrada e saída definidas no core;
- implementações de infraestrutura concentradas nos Adapters;
- entidades de persistência separadas dos modelos de domínio;
- mapeamento explícito entre domínio, persistência e contratos externos;
- injeção de dependências por construtor;
- configuração dos UseCases por meio de beans;
- utilização de bibliotecas compartilhadas para responsabilidades transversais.

O uso de `@LogExecution` nos UseCases representa uma dependência técnica intencional da biblioteca de observabilidade, sem transferir regras de negócio para a infraestrutura.

---

## 11 - Comunicação entre serviços

### REST

Para operações síncronas.

### Kafka

Para eventos de domínio e integração entre contextos.

Exemplos:

```text
CandidateCreated
ExamPublished
ApplicationRegistered
ApplicationStarted
AnswerSubmitted
ApplicationFinished
PostExamWorkflowStarted
ScoreCalculated
PerformanceReportGenerated
RankingUpdated
AnswerKeyAccessGranted
ResultAvailable
PostExamWorkflowCompleted
```

O `diad-orchestrator-service` poderá consumir eventos de domínio e publicar comandos/eventos necessários para continuidade dos workflows.

### RabbitMQ

Para filas de trabalho.

Exemplos:

```text
SendRegistrationEmail
SendExamReminder
SendResultAvailableNotification
SendPerformanceReport
RetryNotification
ReprocessFailedJob
```

---

## 12 - Autenticação e autorização

Fluxo:

```text
1. usuário realiza login
2. Auth Service valida credenciais
3. Auth Service gera JWT
4. frontend envia JWT
5. API Gateway valida token
6. Gateway propaga contexto
7. requisição segue para o serviço interno
```

O `diad-orchestrator-service` não será exposto diretamente ao candidato para execução de workflows internos.

O Auth Service já possui implementação de autenticação, emissão de tokens, refresh token, logout e gerenciamento de usuários.

A integração com o API Gateway será realizada durante o desenvolvimento do `diad-api-gateway`.

---

## 13 - Banco de dados

Estratégia:

```text
database per service
```

| Serviço | Banco |
|---|---|
| [diad-auth-service](https://github.com/diogobackend/dia-d-auth-service) | `auth_db` |
| `diad-candidate-service` | `candidate_db` |
| `diad-exam-service` | `exam_db` |
| `diad-question-service` | `question_db` |
| `diad-application-service` | `application_db` |
| `diad-answer-service` | `answer_db` |
| `diad-orchestrator-service` | `orchestrator_db` |
| `diad-scoring-service` | `scoring_db` |
| `diad-performance-service` | `performance_db` |
| `diad-ranking-service` | `ranking_db` |
| `diad-security-service` | `security_db` |
| `diad-communication-service` | `communication_db` |

O `orchestrator_db` deverá armazenar somente informações de coordenação do processo:

```text
workflow_id
workflow_type
aggregate_id
correlation_id
current_step
workflow_status
started_at
updated_at
completed_at
retry_count
failure_reason
```

Tecnologia inicial:

```text
PostgreSQL
```

O versionamento das estruturas dos bancos relacionais será realizado com Flyway.

Cada serviço será responsável pelo gerenciamento das próprias migrations.

---

## 14 - Regras de aplicação de provas

As regras não devem ficar fixas para um exame específico.

```text
ApplicationPolicy
├── StartPolicy
├── EndPolicy
├── MinimumStayPolicy
├── ExitPolicy
├── SecurityPolicy
├── SessionPolicy
├── SubmissionPolicy
└── AnswerKeyAccessPolicy
```

O Orchestrator não implementará essas regras.

Ele apenas reagirá ao resultado das decisões produzidas pelos serviços responsáveis.

---

## 15 - Gabarito e acesso pós-prova

O acesso ao gabarito será controlado pelo `diad-application-service`.

O `diad-orchestrator-service` poderá aguardar essa avaliação como parte do workflow pós-prova, mas não decidirá a regra.

---

## 16 - Relatórios de desempenho

O `diad-performance-service` deverá gerar relatórios pós-prova.

O `diad-orchestrator-service` poderá coordenar o momento em que a geração deve ocorrer dentro do workflow, sem absorver a regra analítica.

---

## 17 - Padrões aplicados

- Arquitetura Hexagonal;
- Ports and Adapters;
- Microservices;
- Event-driven architecture;
- Database per service;
- API Gateway;
- Orchestration;
- Saga / Process Manager;
- Use Cases;
- DTOs nas bordas;
- mappers explícitos;
- entidades JPA separadas de domínio;
- Constructor Injection;
- Strategy Pattern;
- Policy Pattern;
- Spring Security;
- JWT;
- Kafka;
- RabbitMQ;
- Redis;
- idempotência;
- Outbox Pattern;
- Inbox Pattern;
- Retry;
- DLQ;
- Feature Toggles;
- Correlation ID;
- logs estruturados;
- logging declarativo;
- mascaramento de dados sensíveis;
- tracing distribuído;
- Aspect-Oriented Programming;
- AutoConfiguration;
- bibliotecas compartilhadas;
- integração contínua;
- versionamento de dependências;
- testes automatizados;
- cobertura de código;
- Flyway;
- OpenAPI;
- AsyncAPI.

---

## 18 - Observabilidade

A observabilidade será uma responsabilidade transversal de todos os microservices da plataforma.

Sua implementação será dividida entre dois repositórios:

```text
diad-observability-starter
diad-platform-infra
```

### diad-observability-starter

Responsável pela instrumentação das aplicações.

Funcionalidades implementadas:

- logs textuais personalizados;
- logs estruturados JSON;
- configuração automática via Spring Boot;
- logging declarativo com `@LogExecution`;
- registro de parâmetros;
- registro de resultados;
- registro de exceções;
- duração de execução;
- mascaramento de dados sensíveis;
- traceId;
- spanId;
- correlationId;
- MDC;
- propagação de contexto assíncrono;
- instrumentação HTTP servlet;
- instrumentação HTTP reativa;
- integração com RestClient;
- integração com WebClient;
- integração com OpenFeign;
- integração com Micrometer;
- instrumentação de métricas Prometheus;
- integração com OpenTelemetry.

### Logging declarativo

A annotation `@LogExecution` permite registrar automaticamente a execução de operações sem a necessidade de adicionar logs manualmente dentro dos métodos.

Nos UseCases, a annotation poderá ser utilizada no nível da classe:

```kotlin
@LogExecution
open class AuthenticateUserUseCaseImplementation(
    private val authenticateUserOutputPort: AuthenticateUserOutputPort,
) : AuthenticateUserInputPort {

    override fun execute(): AuthenticationTokens {
        // Regra de negócio
    }
}
```

A annotation no nível da classe intercepta métodos públicos chamados `execute`.

Nos Controllers, a annotation deverá ser utilizada diretamente nos métodos que serão monitorados:

```kotlin
@LogExecution
@PostMapping("/login")
override fun login(request: LoginRequest): ResponseEntity<LoginResponse> {
    // Execução da operação
}
```

A interceptação depende de proxies gerenciados pelo Spring AOP.

Métodos privados, chamadas internas da própria classe e métodos finais quando utilizado proxy de classe não são interceptados.

### Padrão de utilização

| Camada | Utilização |
|---|---|
| UseCases | Annotation no nível da classe |
| Controllers | Annotation diretamente nos métodos |
| Adapters de persistência | Não recomendado como padrão |
| Repositories | Não recomendado |
| Mappers | Não recomendado |
| Utils e Helpers | Não recomendado |
| DTOs e Entities | Não recomendado |

O objetivo é manter os logs relevantes, evitando duplicação excessiva, exposição de dados e poluição das informações.

### Formato dos logs

Exemplo de execução com sucesso, utilizando dados ilustrativos:

```text
[INFO] [07/12/2026 22:53:19.204] [traceId=18c8e992c410caf4c3661d05ba4f7e0b | spanId=57b18b6086558461] AuthenticateUserUseCaseImplementation.execute | Duration: 736ms | Params: {email: null, login: "example", password: [REDACTED]} | Result: AuthenticationTokens {accessToken: [REDACTED], refreshToken: [REDACTED]}
```

Exemplo de execução com erro:

```text
[ERROR] [07/12/2026 22:39:55.383] [traceId=d24ba1d2ece0e7dcb91b7f83c58f1e05 | spanId=660bd985799f6044] AuthenticateUserUseCaseImplementation.execute | Duration: 12ms | Params: {email: null, login: "example", password: [REDACTED]} | Exception: BadCredentialsException
```

Informações registradas:

```text
Level
Timestamp
TraceId
SpanId
Class
Method
Duration
Params
Result
Exception
```

Os logs textuais são utilizados por padrão.

O formato JSON poderá ser habilitado por configuração:

```yaml
diad:
  observability:
    logging:
      structured: true
```

### Segurança dos logs

A biblioteca possui mecanismos de mascaramento de campos sensíveis e padrões reconhecidos nas mensagens.

Exemplos:

```text
password: [REDACTED]
accessToken: [REDACTED]
refreshToken: [REDACTED]
CPF: [REDACTED]
Authorization: Bearer [REDACTED]
```

O mascaramento deverá ser validado conforme os dados manipulados por cada novo microservice.

Dados pessoais desnecessários não deverão ser registrados.

Objetos aninhados e estruturas não suportadas poderão ser omitidos para evitar exposição indevida e logs excessivamente grandes.

### Distribuição da biblioteca

O `diad-observability-starter` é distribuído como uma biblioteca JAR reutilizável.

Coordenadas Maven:

```text
groupId: com.diadsimulation
artifactId: diad-observability-starter
version: 0.0.1-SNAPSHOT
```

Dependência:

```kotlin
implementation(
    "com.diadsimulation:diad-observability-starter:0.0.1-SNAPSHOT"
)
```

Repositório:

```kotlin
repositories {
    maven {
        name = "GitHubPackages"

        url = uri(
            "https://maven.pkg.github.com/diogobackend/diad-observability-starter"
        )

        credentials {
            username = System.getenv("GITHUB_ACTOR")
            password = System.getenv("GITHUB_TOKEN")
        }

        content {
            includeModule(
                "com.diadsimulation",
                "diad-observability-starter"
            )
        }
    }

    mavenCentral()
}
```

A publicação no Maven Local permanece disponível para desenvolvimento e validação da biblioteca.

O consumo pelos microservices será realizado por meio do GitHub Packages.

As credenciais deverão ser fornecidas por variáveis de ambiente ou secrets do pipeline, sem armazenamento de tokens no código-fonte.

### Qualidade da biblioteca

Última validação informada:

| Indicador | Resultado |
|---|---|
| Testes automatizados | 328 aprovados |
| Cobertura de instruções JaCoCo | 100% |
| Build | Aprovado |
| Checkstyle | Aprovado |
| Maven Local | Validado |
| GitHub Packages | Publicado |
| Integração com Auth Service | Validada |
| Logs de sucesso | Validados |
| Logs de erro | Validados |
| Mascaramento de dados sensíveis | Validado nos cenários testados |
| GitHub Actions do Auth Service | Validado |

### Infraestrutura de observabilidade

A infraestrutura externa será implementada no `diad-platform-infra`.

Componentes previstos:

| Tecnologia | Responsabilidade |
|---|---|
| OpenTelemetry Collector | Recepção, processamento e encaminhamento de telemetria |
| Prometheus | Coleta, armazenamento e consulta de métricas |
| Loki | Centralização e consulta de logs |
| Tempo | Armazenamento e consulta de traces distribuídos |
| Grafana | Dashboards e visualização de logs, métricas e traces |

Arquitetura prevista:

```text
Microservices
     │
     ▼
diad-observability-starter
     │
     ├── Logs
     ├── Métricas
     └── Traces
             │
             ▼
Infraestrutura de coleta de telemetria
     │
     ├── Loki
     ├── Prometheus
     └── Tempo
             │
             ▼
          Grafana
```

O OpenTelemetry Collector poderá ser utilizado para recepção e encaminhamento de telemetria, conforme a estratégia de coleta definida para cada sinal.

A instrumentação está implementada na biblioteca.

A infraestrutura externa e a validação completa da coleta de logs, métricas e traces serão realizadas durante o desenvolvimento do `diad-platform-infra`.

### Observabilidade dos workflows

Campos adicionais para workflows:

```text
workflowId
workflowType
workflowStep
```

Métricas adicionais:

```text
orchestrator_workflows_started_total
orchestrator_workflows_completed_total
orchestrator_workflows_failed_total
orchestrator_workflow_duration_seconds
```

Essas métricas serão implementadas durante o desenvolvimento do `diad-orchestrator-service`.

---

## 19 - Tecnologias

Backend:

```text
Kotlin
Java 25
Spring Boot 4.0.8
Gradle Kotlin DSL
Spring Web
Spring Security
Spring Data JPA
Spring Cloud Gateway
Spring Cloud Config
Spring Cloud Stream
Spring AOP
```

Frontend:

```text
HTML
CSS
Javascript
TypeScript
React
Next
Vite
```

Infraestrutura:

```text
PostgreSQL
Redis
Flyway
Kafka
RabbitMQ
Docker
Kubernetes
```

Observabilidade:

```text
OpenTelemetry
OpenTelemetry Collector
Micrometer
Prometheus
Grafana
Loki
Tempo
SLF4J
Logback
Logs estruturados
Logs textuais
MDC
Correlation ID
Distributed Tracing
```

Qualidade de código:

```text
JUnit
Mockito
MockK
JaCoCo
Checkstyle
KtLint
```

Build, distribuição e CI/CD:

```text
Gradle
Maven Local
GitHub
GitHub Packages
GitHub Actions
```

As tecnologias relacionadas aos repositórios ainda não desenvolvidos representam o planejamento técnico da plataforma.

---

## 20 - Modelo de negócio

A plataforma será SaaS, com modelos B2C e B2B.

---

## 21 - Roadmap de desenvolvimento

O desenvolvimento será realizado incrementalmente, priorizando as dependências técnicas, a infraestrutura compartilhada e a responsabilidade de cada microservice.

### Fase 1 - Fundação técnica

```text
1. diad-auth-service
2. diad-observability-starter
3. diad-platform-infra
4. diad-config-server
5. diad-shared-contracts
6. diad-api-gateway
```

Objetivos:

- autenticação e autorização;
- gerenciamento de usuários;
- JWT e refresh token;
- biblioteca compartilhada de observabilidade;
- publicação no GitHub Packages;
- pipelines de integração contínua;
- infraestrutura Docker Compose;
- OpenTelemetry Collector;
- Prometheus;
- Grafana;
- Loki;
- Tempo;
- configuração centralizada;
- contratos REST;
- contratos de eventos;
- entrada única através do API Gateway.

### Fase 2 - Domínios fundamentais

```text
7. diad-candidate-service
8. diad-exam-service
9. diad-question-service
```

Objetivos:

- cadastro e perfil do candidato;
- estrutura de provas;
- tipos e edições de exames;
- políticas de aplicação;
- banco de questões;
- disciplinas;
- assuntos;
- alternativas;
- estrutura da prova.

### Fase 3 - Aplicação de provas

```text
10. diad-application-service
11. diad-answer-service
12. diad-security-service
```

Objetivos:

- inscrição em aplicações;
- local e sala virtual;
- sessão de prova;
- cronômetro sincronizado pelo backend;
- regras de início, permanência e finalização;
- política de acesso ao gabarito;
- registro de respostas;
- idempotência;
- encerramento automático;
- eventos de integridade;
- proteção contra múltiplas sessões;
- Kafka;
- Outbox Pattern;
- Inbox Pattern;
- contratos de eventos.

### Fase 4 - Processamento pós-prova

```text
13. diad-scoring-service
14. diad-ranking-service
15. diad-performance-service
16. diad-communication-service
```

Objetivos:

- correção de respostas;
- cálculo de notas;
- aplicação de políticas de pontuação;
- rankings e classificações;
- relatórios de desempenho;
- recomendações e evolução;
- comunicações;
- RabbitMQ;
- retry;
- DLQ.

### Fase 5 - Orquestração distribuída

```text
17. diad-orchestrator-service
```

Objetivos:

- modelo de Workflow / Process Manager;
- workflow pós-prova;
- coordenação entre serviços;
- controle de estado dos workflows;
- tratamento de falhas;
- timeout;
- idempotência;
- recuperação de workflows;
- observabilidade dos workflows;
- tracing distribuído entre serviços.

O Orchestrator será desenvolvido após a implementação dos principais serviços de domínio, permitindo que sua integração aconteça sobre operações e contratos já definidos.

### Fase 6 - Frontend

```text
18. diad-web
```

Objetivos:

- cadastro React;
- login React;
- integração frontend → gateway → serviços;
- listagem de provas React;
- inscrição React;
- cartão de confirmação React;
- sala de espera;
- tela de prova React;
- integração com cronômetro sincronizado pelo backend;
- resultado React;
- relatório de desempenho React;
- recomendações e evolução;
- ranking React.

O frontend poderá evoluir incrementalmente durante a implementação dos serviços, mesmo estando listado como a última etapa principal de desenvolvimento.

### Fase 7 - Consolidação da infraestrutura e MVP

```text
Docker Compose
Kubernetes
Testes de carga
Testes de concorrência
Testes de integração
Testes de falha e retomada do Orchestrator
Hardening de segurança
Preparação do MVP
```

Os testes automatizados, a segurança, a observabilidade e os pipelines de integração contínua deverão evoluir durante todo o desenvolvimento.

A infraestrutura será construída incrementalmente, acompanhando as necessidades dos microservices.

---

## 22 - Ordem de desenvolvimento dos repositórios

A ordem foi definida considerando as dependências entre os serviços, a infraestrutura compartilhada e a necessidade de reduzir retrabalho durante a implementação.

| Ordem | Repositório | Status |
|---:|---|---|
| 1 | [diad-auth-service](https://github.com/diogobackend/dia-d-auth-service) | Concluído |
| 2 | [diad-observability-starter](https://github.com/diogobackend/diad-observability-starter) | Concluído |
| 3 | `diad-platform-infra` | Próximo |
| 4 | `diad-config-server` | Pendente |
| 5 | `diad-shared-contracts` | Pendente |
| 6 | `diad-api-gateway` | Pendente |
| 7 | `diad-candidate-service` | Pendente |
| 8 | `diad-exam-service` | Pendente |
| 9 | `diad-question-service` | Pendente |
| 10 | `diad-application-service` | Pendente |
| 11 | `diad-answer-service` | Pendente |
| 12 | `diad-security-service` | Pendente |
| 13 | `diad-scoring-service` | Pendente |
| 14 | `diad-ranking-service` | Pendente |
| 15 | `diad-performance-service` | Pendente |
| 16 | `diad-communication-service` | Pendente |
| 17 | `diad-orchestrator-service` | Pendente |
| 18 | `diad-web` | Pendente |

### Progresso geral

| Indicador | Resultado |
|---|---:|
| Total de repositórios planejados | 18 |
| Repositórios concluídos no escopo inicial | 2 |
| Repositórios pendentes | 16 |
| Percentual de repositórios concluídos | 11,11% |

O percentual representa a quantidade de repositórios concluídos, não o esforço total de desenvolvimento da plataforma.

### Repositórios concluídos

```text
diad-auth-service
diad-observability-starter
```

### Próximo repositório

```text
diad-platform-infra
```

A implementação inicial do `diad-platform-infra` será direcionada à infraestrutura de observabilidade.

Objetivos iniciais:

- configurar OpenTelemetry Collector;
- configurar Prometheus;
- configurar Grafana;
- configurar Loki;
- configurar Tempo;
- integrar o Auth Service;
- validar centralização de logs;
- validar coleta de métricas;
- validar tracing distribuído;
- validar dashboards;
- disponibilizar infraestrutura compartilhada para os próximos microservices.

A ordem representa a prioridade principal de desenvolvimento e poderá ser ajustada conforme novas dependências técnicas forem identificadas.

---

## Princípios do projeto

```text
domínio independente de framework
baixo acoplamento
responsabilidade única por contexto
contratos explícitos
idempotência
observabilidade
segurança por padrão
escalabilidade horizontal
regras configuráveis
backend como autoridade da prova
frontend sem regra crítica de negócio
orquestração sem absorção de regras de domínio
coreografia para eventos simples
orquestração para workflows distribuídos complexos
evolução incremental
```

**Dia D Simulation Platform**

> Viva o dia antes dele chegar.
