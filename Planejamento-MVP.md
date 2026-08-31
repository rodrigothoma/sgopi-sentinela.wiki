# 🎯 Planejamento do MVP — SGOPI Sentinela

Este documento formaliza o planejamento de escopo e a matriz de priorização de requisitos (**MoSCoW**).

O MVP tem como foco principal validar o fluxo de dados do SGOPI Sentinela, desde o preenchimento de uma ocorrência até sua persistência no banco de dados e a visualização das coordenadas das viaturas em tempo real no mapa.

---

## 🧭 Índice

1. [Metodologia de Priorização (MoSCoW)](#1-metodologia-de-priorização-moscow)
2. [Matriz de Priorização de Requisitos](#2-matriz-de-priorização-de-requisitos)
3. [Visão Geral do MVP](#3-visão-geral-do-mvp)
4. [Objetivo do MVP](#4-objetivo-do-mvp)
5. [Hipótese Técnica](#5-hipótese-técnica)
6. [Escopo do MVP](#6-escopo-do-mvp)
7. [Limites do MVP](#7-limites-do-mvp)
8. [Usuários do MVP](#8-usuários-do-mvp)
9. [Fluxo Funcional Principal](#9-fluxo-funcional-principal)
10. [Registro da Ocorrência](#10-registro-da-ocorrência)
11. [Revisão da Ocorrência](#11-revisão-da-ocorrência)
12. [Monitoramento das Viaturas](#12-monitoramento-das-viaturas)
13. [Simulação de GPS](#13-simulação-de-gps)
14. [Estratégia de WebSockets](#14-estratégia-de-websockets)
15. [Despacho Tático](#15-despacho-tático)
16. [Tratamento da Falha de GPS](#16-tratamento-da-falha-de-gps)
17. [Arquitetura](#17-arquitetura)
18. [Estratégia de Implementação](#18-estratégia-de-implementação)
19. [Organização do Backend](#19-organização-do-backend)
20. [Persistência](#20-persistência)
21. [Autenticação e Autorização](#21-autenticação-e-autorização)
22. [Máquina de Estados da Ocorrência](#22-máquina-de-estados-da-ocorrência)
23. [API REST](#23-api-rest)
24. [WebSocket](#24-websocket)
25. [Fluxo de Comunicação em Tempo Real](#25-fluxo-de-comunicação-em-tempo-real)
26. [Cálculo de Proximidade](#26-cálculo-de-proximidade)
27. [Critérios de Aceite do MVP](#27-critérios-de-aceite-do-mvp)
28. [Requisitos Não Funcionais do MVP](#28-requisitos-não-funcionais-do-mvp)
29. [Estratégia de Testes](#29-estratégia-de-testes)
30. [Métricas de Validação](#30-métricas-de-validação)
31. [Dados de Demonstração](#31-dados-de-demonstração)
32. [Escopo Técnico da Primeira Iteração](#32-escopo-técnico-da-primeira-iteração)
33. [O que não deve ser feito agora](#33-o-que-não-deve-ser-feito-agora)
34. [Decisões Técnicas Pendentes](#34-decisões-técnicas-pendentes)
35. [Riscos Técnicos](#35-riscos-técnicos)
36. [Critério de Conclusão do MVP](#36-critério-de-conclusão-do-mvp)
37. [Próxima Evolução](#37-próxima-evolução)
38. [Resumo das Decisões para Início do Desenvolvimento](#38-resumo-das-decisões-para-início-do-desenvolvimento)
39. [Status do Documento](#39-status-do-documento)

---

## 1. Metodologia de Priorização (MoSCoW)

Para garantir uma entrega iterativa e alinhada às expectativas da Engenharia de Software, os requisitos foram categorizados em:

* **Must Have (Essencial / MVP):** Requisitos indispensáveis para o funcionamento ponta a ponta da primeira versão do sistema.
* **Should Have (Importante):** Funcionalidades de alto valor que não fazem parte do atual MVP, mas possuem prioridade para as próximas iterações.
* **Could Have (Desejável):** Funcionalidades que agregam valor ao sistema, mas podem ser implementadas em etapas posteriores sem comprometer o fluxo principal.
* **Won't Have (Neste ciclo):** Requisitos que não fazem parte do MVP atual e possuem menor prioridade de implementação neste momento.


---

## 2. Matriz de Priorização de Requisitos

| Categoria       | ID       | Requisito                                 | Justificativa de Engenharia                                                       |
| :-------------- | :------- | :---------------------------------------- | :-------------------------------------------------------------------------------- |
| **Must Have**   | **RF01** | Gestão de Ocorrência Policial             | Núcleo de entrada de dados; indispensável para alimentar todo o ecossistema.      |
| **Must Have**   | **RF04** | Fluxo de Aprovação e Revisão              | Garante o ciclo de validação formal pelo Delegado antes do encaminhamento tático. |
| **Must Have**   | **RF02** | Monitoramento e Despacho Tático           | Valida a comunicação em tempo real entre backend, simulador e mapa.               |
| **Should Have** | **RF03** | Gestão de Inventário de Apreensões        | Inicia a formalização jurídica e a cadeia de custódia vinculada à ocorrência.     |
| **Should Have** | **RF05** | Inteligência Criminal e Manchas Criminais | Introduz cálculo georreferenciado e aplicação de inteligência sobre os dados.     |
| **Should Have** | **RF07** | Gestão de Laudos Periciais                | Integra a Polícia Científica ao fluxo através de anexação de laudos técnicos.     |
| **Could Have**  | **RF06** | Gestão de Inquéritos e Vinculação         | Agrupa ocorrências com identificação automática de padrões criminais.             |
| **Could Have**  | **RF08** | Autenticação e Validação de Documentos    | Portal público de consulta por chave de segurança, sem autenticação prévia.             |
| **Could Have**  | **RF09** | Medidas Protetivas e Restrições           | Monitoramento de prazos judiciais e alertas de vencimento em 72h.                 |
| **Won't Have**  | **RF10** | Comunicação Interagências                 | Canal de mensagens sigilosas entre departamentos, desenvolvido como extensão.     |

> **Observação:** Para o MVP atual, somente os requisitos classificados como **Must Have**
> (RF01, RF04 e RF02) fazem parte do escopo de implementação.
> Os requisitos classificados como **Should Have** e **Could Have** representam prioridades
> de evolução para iterações posteriores e não fazem parte do escopo deste MVP.

---

## 3. Visão Geral do MVP

O SGOPI Sentinela é um Sistema de Gestão de Ocorrências Policiais Integradas concebido para centralizar o registro, a revisão e o encaminhamento de ocorrências policiais, além de possibilitar futuramente a integração com recursos de geolocalização, inteligência criminal, perícia, inquéritos, documentos e comunicação interagências.

Para esta primeira versão, o sistema será tratado como um **MVP técnico e funcional**, concentrado no fluxo principal de dados:

```text
Formulário
    ↓
API
    ↓
Banco Relacional
    ↓
Regra de Negócio
    ↓
Mapa / Interface em Tempo Real
```

O objetivo é validar a comunicação entre as principais partes do sistema antes da implementação dos módulos secundários.

---

## 4. Objetivo do MVP

### 4.1 Objetivo principal

Construir uma primeira versão funcional capaz de executar o fluxo:

```text
Agente
  ↓
Preenche ocorrência
  ↓
Sistema salva no banco
  ↓
Ocorrência aguarda revisão
  ↓
Delegado revisa
  ↓
Ocorrência é validada
  ↓
Operador visualiza a ocorrência
  ↓
Viaturas enviam coordenadas
  ↓
Mapa recebe atualização em tempo real
  ↓
Operador seleciona viatura
  ↓
Despacho
```

### 4.2 O que o MVP deve validar

O MVP deverá validar principalmente:

1. O envio dos dados do formulário para a API.
2. A persistência dos dados no banco relacional.
3. O fluxo básico de revisão da ocorrência.
4. A comunicação em tempo real das posições das viaturas.
5. A atualização do mapa sem recarregar a página.
6. A seleção de uma viatura para atendimento.

---

## 5. Hipótese Técnica

A hipótese técnica do MVP é:

> Uma aplicação construída com TypeScript e NestJS, utilizando uma estrutura modular, banco relacional, WebSockets e dados geográficos, será capaz de sustentar o fluxo básico de registro, revisão e despacho, mantendo implementação simples e suficiente para a validação técnica do projeto.

A Arquitetura Hexagonal definida anteriormente será mantida como referência, porém sua aplicação no MVP deverá ser feita de forma pragmática, evitando abstrações que não contribuam diretamente para o fluxo validado.

---

## 6. Escopo do MVP

O MVP será composto pelos três requisitos classificados como **Must Have**:

### RF01 — Gestão de Ocorrência Policial

Permitir o preenchimento e armazenamento de uma ocorrência.

### RF04 — Fluxo de Aprovação e Revisão

Permitir que uma ocorrência registrada seja revisada, corrigida ou validada.

### RF02 — Monitoramento e Despacho Tático

Permitir visualizar as viaturas no mapa, receber suas coordenadas em tempo real e realizar o despacho.

Esses três requisitos formam o menor fluxo funcional capaz de representar o objetivo central do MVP.

---

## 7. Limites do MVP

Para evitar overengineering e expansão do escopo, o MVP terá os seguintes limites:

### 7.1 Dados do formulário

O formulário trabalhará apenas com dados necessários para o fluxo principal.

Nesta primeira versão, as informações textuais da ocorrência serão armazenadas como texto.

Não será implementado armazenamento de arquivos ou evidências digitais.

### 7.2 Autenticação

Não haverá autenticação real ou validação de segurança no backend.

A troca de perfil será simulada pela própria interface.

### 7.3 Dados de viaturas

As viaturas serão simuladas.

Não haverá integração com dispositivos GPS reais.

### 7.4 Infraestrutura

Não serão introduzidos serviços distribuídos, filas ou brokers de mensagens neste ciclo.

### 7.5 Auditoria e Observabilidade

Não será implementado um sistema específico de auditoria ou observabilidade neste MVP.

O acompanhamento básico do funcionamento será realizado por meio dos **logs nativos do console da aplicação**.

---

## 8. Usuários do MVP

O MVP terá três perfis simulados:

| Perfil              | Responsabilidade                       |
| :------------------ | :------------------------------------- |
| Agente Policial     | Registrar e corrigir ocorrência        |
| Delegado            | Revisar e validar ocorrência           |
| Operador da Central | Monitorar viaturas e realizar despacho |

A troca de usuário será feita pela interface através de controles como:

```text
[ Entrar como Agente ]

[ Entrar como Delegado ]

[ Entrar como Operador ]
```

Esses controles representam apenas uma simulação de perfil para a demonstração do fluxo.

---

## 9. Fluxo Funcional Principal

O fluxo principal do MVP será:

```text
┌─────────────────┐
│ Agente          │
│ Preenche dados  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ API NestJS      │
│ Valida e salva  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Banco Relacional│
│ Ocorrência      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Delegado        │
│ Revisa          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Ocorrência      │
│ Validada        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Central         │
│ Monitoramento   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ WebSocket       │
│ Coordenadas GPS │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Mapa            │
│ Tempo real      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Despacho        │
└─────────────────┘
```

---

## 10. Registro da Ocorrência

O Agente deverá preencher um formulário para registrar uma nova ocorrência.

O formulário deverá conter apenas os dados necessários para demonstrar o fluxo principal.

Como base inicial:

* descrição do fato;
* envolvidos;
* localização;
* dados necessários para identificação da ocorrência.

Ao enviar o formulário:

1. O frontend envia os dados para a API.
2. A API valida os campos obrigatórios.
3. A ocorrência é persistida no banco.
4. Um protocolo é gerado.
5. O status inicial é definido.
6. O frontend recebe a confirmação.

Fluxo:

```text
Formulário
    ↓
POST /occurrences
    ↓
Validação
    ↓
INSERT no banco
    ↓
Protocolo
    ↓
Aguardando revisão
```

---

## 11. Revisão da Ocorrência

O Delegado deverá visualizar as ocorrências que aguardam revisão.

O fluxo será:

```text
Aguardando Revisão
        │
        ├── Validar ─────────► Validada
        │
        └── Solicitar Correção
                    │
                    ▼
               Em Correção
                    │
                    ▼
                  Agente
```

O objetivo deste fluxo é validar a comunicação entre diferentes etapas do sistema sem introduzir mecanismos adicionais de autenticação ou auditoria.

---

## 12. Monitoramento das Viaturas

O Operador da Central terá acesso a um painel de monitoramento.

O painel deverá apresentar:

* viaturas cadastradas;
* posição atual;
* situação da viatura;
* ocorrências disponíveis para atendimento;
* mapa com atualização em tempo real.

O foco técnico desta funcionalidade é:

```text
Coordenada
    ↓
Backend
    ↓
WebSocket
    ↓
Frontend
    ↓
Mapa
```

---

## 13. Simulação de GPS

As posições das viaturas serão geradas por um simulador.

O simulador deverá:

1. possuir algumas viaturas;
2. definir uma posição inicial;
3. alterar as coordenadas ao longo do tempo;
4. enviar as novas posições;
5. permitir visualizar o deslocamento no mapa.

Fluxo:

```text
Simulador
    ↓
Coordenada
    ↓
WebSocket
    ↓
NestJS
    ↓
WebSocket
    ↓
Frontend
    ↓
Mapa
```

O objetivo é demonstrar o comportamento de tempo real sem depender de equipamentos físicos.

---

## 14. Estratégia de WebSockets

WebSockets serão utilizados exclusivamente nas partes que realmente precisam de comunicação em tempo real.

Neste MVP, o principal uso será a atualização das posições das viaturas.

### Não utilizar neste momento

* RabbitMQ;
* Kafka;
* sistemas de mensageria distribuída;
* mecanismos adicionais de processamento assíncrono.

A comunicação será direta:

```text
Simulador
    ↕
WebSocket
    ↕
NestJS
    ↕
WebSocket
    ↕
Frontend
```

Essa abordagem reduz a infraestrutura necessária e facilita a demonstração do comportamento em tempo real.

---

## 15. Despacho Tático

Ao selecionar uma ocorrência, o Operador deverá visualizar as viaturas disponíveis.

O sistema deverá apresentar as viaturas próximas à ocorrência com base em suas coordenadas.

Fluxo:

```text
Ocorrência
    ↓
Localização
    ↓
Buscar viaturas disponíveis
    ↓
Calcular distância
    ↓
Ordenar viaturas
    ↓
Operador seleciona
    ↓
Despacho
```

Após o despacho:

```text
Viatura
    ↓
Vinculada à ocorrência
    ↓
Ocorrência em atendimento
```

---

## 16. Tratamento da Falha de GPS

Caso uma viatura pare de enviar coordenadas, o sistema deverá considerar sua última posição recebida.

No MVP:

```text
Sem nova coordenada
        ↓
Última posição conhecida
        ↓
Viatura marcada como indisponível para cálculo automático
```

A implementação de mecanismos complexos de recuperação não faz parte deste ciclo.

O objetivo é apenas impedir que uma posição desatualizada seja tratada como posição atual.

---

## 17. Arquitetura

A arquitetura continuará baseada no conceito de **Arquitetura Hexagonal**, porém será aplicada de maneira simplificada.

```text
             ┌──────────────────────┐
             │      Frontend        │
             │   Formulários/Mapa   │
             └──────────┬───────────┘
                        │
                  REST / WebSocket
                        │
                        ▼
             ┌──────────────────────┐
             │    NestJS Backend    │
             │                      │
             │ Ocorrências          │
             │ Revisão              │
             │ Viaturas             │
             │ Despacho             │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │   Banco Relacional   │
             │    + dados geográficos│
             └──────────────────────┘
```

A principal preocupação arquitetural neste momento é separar:

* interface;
* regras básicas da aplicação;
* persistência;
* comunicação em tempo real.

Não será criada uma quantidade excessiva de abstrações apenas para reproduzir formalmente uma arquitetura mais complexa.

---

## 18. Estratégia de Implementação

### 18.1 Monólito Modular

O MVP será implementado como uma única aplicação NestJS.

Os módulos deverão ser separados por responsabilidade:

```text
SGOPI Backend
│
├── occurrences
├── review
├── vehicles
├── dispatch
└── common
```

Essa estrutura permite desenvolver rapidamente mantendo o código organizado.

### 18.2 Princípio para o MVP

A prioridade será:

> **Código simples, modular e direto, evitando abstrações antes de existir uma necessidade real.**

A Arquitetura Hexagonal servirá como orientação para manter o desacoplamento, mas sem exigir uma implementação extensa de DDD, múltiplas camadas ou padrões que não sejam necessários para o fluxo.

---

## 19. Organização do Backend

A organização deverá utilizar a estrutura modular nativa do NestJS.

Exemplo:

```text
src/
├── occurrences/
│   ├── occurrences.controller.ts
│   ├── occurrences.service.ts
│   ├── occurrences.module.ts
│   ├── dto/
│   └── entities/
│
├── review/
│   ├── review.controller.ts
│   ├── review.service.ts
│   └── review.module.ts
│
├── vehicles/
│   ├── vehicles.gateway.ts
│   ├── vehicles.service.ts
│   └── vehicles.module.ts
│
├── dispatch/
│   ├── dispatch.controller.ts
│   ├── dispatch.service.ts
│   └── dispatch.module.ts
│
└── app.module.ts
```

Não será exigida uma separação rígida entre `domain`, `application`, `infrastructure` e `presentation`.

O código deverá priorizar:

* módulos bem definidos;
* responsabilidades claras;
* baixo acoplamento;
* facilidade de manutenção;
* baixo volume de boilerplate.

---

## 20. Persistência

A persistência deverá utilizar um banco relacional.

### Recomendação

**PostgreSQL + PostGIS**

O banco será responsável por armazenar:

* ocorrências;
* envolvidos;
* viaturas;
* coordenadas;
* despachos;
* status das ocorrências.

As informações geográficas deverão permitir consultas de distância entre ocorrência e viatura.

### 20.1 Estratégia para GeoJSON

GeoJSON será utilizado principalmente para comunicação com o frontend.

Fluxo:

```text
Banco
  ↓
Dados geográficos
  ↓
API
  ↓
GeoJSON
  ↓
Mapa
```

---

## 21. Autenticação e Autorização

Não será implementado um mecanismo real de autenticação neste MVP.

A seleção do perfil será feita diretamente pela interface.

Exemplo:

```text
[ Entrar como Agente ]

[ Entrar como Delegado ]

[ Entrar como Operador ]
```

Ao selecionar um perfil, a interface carregará a visão correspondente.

Essa seleção terá apenas finalidade de simulação.

Não haverá:

* JWT;
* refresh token;
* validação de credenciais;
* autorização real no backend;
* integração com provedor de identidade.

O objetivo é permitir demonstrar o fluxo entre os diferentes atores sem investir tempo em infraestrutura de autenticação que não é necessária para validar a hipótese principal do MVP.

---

## 22. Máquina de Estados da Ocorrência

A máquina de estados não será modelada como uma estrutura formal separada.

O status será representado diretamente por um campo `ENUM` na tabela de ocorrência.

Exemplo:

```sql
status ENUM(
    'AGUARDANDO_REVISAO',
    'EM_CORRECAO',
    'VALIDADA',
    'EM_ATENDIMENTO',
    'FINALIZADA'
)
```

Fluxo básico:

```text
AGUARDANDO_REVISAO
        │
        ├──► EM_CORRECAO
        │
        ▼
     VALIDADA
        │
        ▼
   EM_ATENDIMENTO
        │
        ▼
     FINALIZADA
```

A definição exata dos valores poderá ser ajustada durante a implementação.

---

## 23. API REST

REST será utilizado para as operações de negócio.

Endpoints iniciais:

```http
POST   /occurrences
GET    /occurrences
GET    /occurrences/:id
PATCH  /occurrences/:id

GET    /occurrences/pending-review
POST   /occurrences/:id/approve
POST   /occurrences/:id/request-correction

GET    /vehicles
POST   /dispatches
GET    /dispatches
```

Esses endpoints representam uma proposta inicial.

Os contratos definitivos serão definidos conforme o desenvolvimento.

---

## 24. WebSocket

WebSocket será utilizado principalmente para atualização das posições das viaturas.

Eventos iniciais:

```text
vehicle.position.updated
vehicle.status.updated
```

Exemplo:

```json
{
  "event": "vehicle.position.updated",
  "data": {
    "vehicleId": "VTR-001",
    "latitude": -29.7900,
    "longitude": -55.7900,
    "timestamp": "..."
  }
}
```

O contrato definitivo poderá ser ajustado durante a implementação.

---

## 25. Fluxo de Comunicação em Tempo Real

```text
┌───────────────┐
│ GPS Simulator │
└───────┬───────┘
        │
        │ posição
        ▼
┌───────────────┐
│ NestJS        │
│ WebSocket     │
└───────┬───────┘
        │
        │ evento
        ▼
┌───────────────┐
│ Frontend      │
│ WebSocket     │
└───────┬───────┘
        │
        ▼
┌───────────────┐
│ Mapa          │
│ Atualizado    │
└───────────────┘
```

O principal critério é que uma alteração de posição no simulador seja refletida no mapa sem recarregar a página.

---

## 26. Cálculo de Proximidade

O sistema deverá identificar as viaturas disponíveis mais próximas da ocorrência.

Fluxo:

```text
Coordenada da ocorrência
          ↓
Coordenadas das viaturas
          ↓
Consulta de distância
          ↓
Ordenação
          ↓
Sugestões para o operador
```

A implementação deverá utilizar os recursos geográficos do banco.

A regra deve permanecer simples neste primeiro ciclo: **quanto menor a distância, maior a prioridade da sugestão**.

---

## 27. Critérios de Aceite do MVP

### RF01 — Gestão de Ocorrência

O MVP deverá permitir:

* preencher o formulário;
* validar campos obrigatórios;
* enviar os dados para a API;
* salvar a ocorrência no banco;
* gerar protocolo;
* visualizar a ocorrência registrada.

### RF04 — Aprovação e Revisão

O MVP deverá permitir:

* visualizar ocorrências pendentes;
* selecionar uma ocorrência;
* validar a ocorrência;
* solicitar correção;
* alterar o status;
* retornar a ocorrência ao fluxo do Agente.

### RF02 — Monitoramento e Despacho

O MVP deverá permitir:

* visualizar viaturas;
* receber suas posições;
* atualizar o mapa em tempo real;
* identificar viaturas disponíveis;
* ordenar viaturas por proximidade;
* realizar despacho;
* alterar o status da ocorrência.

---

## 28. Critérios Técnicos do MVP

### CT01 — Tempo Real

As posições das viaturas devem ser refletidas no frontend sem recarregamento manual da página.

### CT02 — Simplicidade

A implementação deverá evitar componentes e infraestrutura que não sejam necessários para o fluxo principal.

### CT03 — Confiabilidade Básica

Erros de comunicação ou persistência devem resultar em mensagens claras para o usuário.

### CT04 — Manutenibilidade

Os módulos devem possuir responsabilidades claras e baixo acoplamento.

### CT05 — Desenvolvimento Incremental

A estrutura deve permitir que os requisitos futuros sejam adicionados sem necessidade de reescrever todo o MVP.

### 28.1 Relação com os Requisitos Não Funcionais Originais

Os critérios técnicos definidos para o MVP complementam, mas não substituem,
os requisitos não funcionais definidos originalmente para o SGOPI Sentinela.

| Requisito | Atendimento no MVP | Justificativa |
| :-------- | :----------------- | :------------ |
| **RNF01 — Desempenho e Tempo Real** | Parcial | O MVP contempla atualização em tempo real das posições simuladas das viaturas e do mapa. |
| **RNF02 — Proteção e Controle de Acesso** | Parcial | Os perfis de Agente, Delegado e Operador serão simulados na interface, sem autenticação e autorização reais no backend. |
| **RNF03 — Segurança e Auditoria** | Adiado | Não será implementado um mecanismo específico de auditoria neste MVP; serão utilizados apenas logs básicos da aplicação. |
| **RNF04 — Confiabilidade e Tolerância a Falhas** | Parcial | O MVP prevê tratamento simplificado da falha de GPS, utilizando a última posição conhecida e impedindo o despacho automático baseado em informação desatualizada. |
| **RNF05 — Manutenibilidade e Desacoplamento** | Atendido no escopo do MVP| A organização modular e a aplicação simplificada da Arquitetura Hexagonal buscam manter responsabilidades claras e baixo acoplamento. |

---

## 29. Estratégia de Testes

A validação será concentrada no fluxo principal.

### Testes unitários

Validar principalmente:

* regras de ocorrência;
* mudança de status;
* seleção de viaturas;
* cálculo de proximidade;
* regras de despacho.

### Testes de integração

Validar:

```text
Formulário
    ↓
API
    ↓
Banco
```

e:

```text
Simulador
    ↓
WebSocket
    ↓
Frontend
```

### Teste ponta a ponta

Executar:

```text
Registrar ocorrência
       ↓
Salvar no banco
       ↓
Revisar
       ↓
Validar
       ↓
Exibir na Central
       ↓
Receber coordenadas
       ↓
Atualizar mapa
       ↓
Selecionar viatura
       ↓
Despachar
```

Esse será o principal teste de aceitação do MVP.

---

## 30. Métricas de Validação

As principais métricas serão:

### 30.1 Persistência

Verificar se os dados preenchidos no formulário chegam corretamente ao banco.

### 30.2 Tempo de fluxo

Medir o tempo entre:

```text
Registro
    ↓
Validação
```

### 30.3 Latência em tempo real

Medir:

```text
Coordenada gerada
      ↓
Coordenada exibida no mapa
```

### 30.4 Conclusão do fluxo

Verificar o percentual de execuções que conseguem concluir:

```text
Registro
→ Revisão
→ Validação
→ Monitoramento
→ Despacho
```

sem intervenção técnica.

---

## 31. Dados de Demonstração

Os dados utilizados no MVP poderão ser simulados.

### Viaturas

Exemplo:

```text
VTR-001
VTR-002
VTR-003
VTR-004
```

### Ocorrências

Deverão existir dados suficientes para demonstrar:

* ocorrência aguardando revisão;
* ocorrência em correção;
* ocorrência validada;
* ocorrência pronta para despacho;
* ocorrência em atendimento.

A quantidade definitiva de registros permanece como decisão de implementação.

---

## 32. Escopo Técnico da Primeira Iteração

A primeira implementação deverá concentrar-se apenas nestes componentes:

```text
                 SGOPI MVP
                     │
       ┌─────────────┼─────────────┐
       │             │             │
       ▼             ▼             ▼
 Ocorrências      Revisão      Despacho
       │             │             │
       └─────────────┼─────────────┘
                     │
                     ▼
              Banco Relacional
                     │
                     ▼
                WebSocket/GPS
                     │
                     ▼
                    Mapa
```

O fluxo de dados deve ser o centro da implementação.

---

## 33. O que não deve ser feito agora

Para preservar a velocidade do MVP, não deverão ser implementados neste ciclo:

### RF03 — Inventário de Apreensões

Não implementar cadeia de custódia, auto de apreensão ou assinatura digital.

### RF05 — Inteligência Criminal

Não implementar manchas criminais, análise de reincidência ou alertas automáticos.

### RF07 — Laudos Periciais

Não implementar integração com perícia, assinatura ou versionamento de laudos.

### RF06 — Inquéritos

Não implementar agrupamento e análise automática de ocorrências.

### RF08 — Autenticação de Documentos

Não implementar portal público ou validação por chave de segurança.

### RF09 — Medidas Protetivas

Não implementar monitoramento de medidas e alertas.

### RF10 — Comunicação Interagências

Não implementar comunicação entre departamentos.

Também não deverão ser adicionados neste ciclo:

* microserviços;
* Kafka;
* RabbitMQ;
* autenticação real;
* JWT;
* armazenamento de arquivos;
* infraestrutura específica de observabilidade;
* mecanismos complexos de auditoria;
* DDD formal;
* camadas excessivamente abstratas.

---

## 34. Decisões Técnicas Pendentes

As decisões abaixo permanecem abertas e poderão ser tomadas durante a implementação:

| Decisão                     | Estado                                    |
| :-------------------------- | :---------------------------------------- |
| Backend                     | **A definir pelo grupo**                                    |
| Linguagem                   | **A definir pelo grupo**                               |
| Arquitetura                 | Hexagonal, aplicada de forma simplificada |
| Estilo de aplicação         | Monólito modular                          |
| Banco                       | PostgreSQL + PostGIS — recomendação       |
| Frontend                    | **A definir**                             |
| Biblioteca de mapas         | **A definir**                             |
| ORM                         | **A definir**                             |
| Biblioteca WebSocket        | **A definir**                             |
| Storage                     | Não necessário para o MVP                 |
| Autenticação                | Mock de interface                         |
| GPS                         | Simulado                                  |
| Quantidade de viaturas      | **A definir**                             |
| Formato final dos contratos | **A definir**                             |

---

## 35. Riscos Técnicos

### Risco 1 — Escopo excessivo

A implementação dos requisitos secundários pode consumir o tempo necessário para validar o MVP.

**Mitigação:** manter o foco exclusivo nos RF01, RF04 e RF02.

### Risco 2 — Overengineering

A introdução de microserviços, mensageria e camadas excessivas pode aumentar a complexidade sem gerar valor para a primeira validação.

**Mitigação:** utilizar uma aplicação NestJS modular e direta.

### Risco 3 — WebSocket excessivamente complexo

Adicionar infraestrutura de mensageria antes de validar o fluxo básico de coordenadas pode dificultar a implementação.

**Mitigação:** utilizar WebSocket diretamente entre simulador, backend e frontend.

### Risco 4 — Mistura de responsabilidades

Regras de negócio diretamente acopladas ao frontend, banco ou WebSocket podem dificultar a evolução.

**Mitigação:** manter as regras principais nos serviços do backend e tratar WebSocket como mecanismo de comunicação.

---

## 36. Critério de Conclusão do MVP

O MVP será considerado concluído quando for possível executar a seguinte demonstração de ponta a ponta:

```text
1. Entrar como Agente
        ↓
2. Preencher ocorrência
        ↓
3. Enviar formulário
        ↓
4. Salvar no banco
        ↓
5. Gerar protocolo
        ↓
6. Entrar como Delegado
        ↓
7. Revisar ocorrência
        ↓
8. Validar ocorrência
        ↓
9. Entrar como Operador
        ↓
10. Visualizar ocorrência
        ↓
11. Receber coordenadas das viaturas
        ↓
12. Atualizar mapa em tempo real
        ↓
13. Identificar viatura mais próxima
        ↓
14. Realizar despacho
        ↓
15. Atualizar status da ocorrência
```

Esse fluxo representa o **walking skeleton** do MVP.

---

## 37. Próxima Evolução

Após a validação do MVP, os demais requisitos poderão ser incorporados de forma incremental:

```text
MVP
 │
 ├── RF03 → Apreensões
 ├── RF07 → Laudos
 ├── RF05 → Inteligência
 ├── RF06 → Inquéritos
 ├── RF09 → Medidas Protetivas
 ├── RF08 → Autenticação Pública
 └── RF10 → Comunicação Interagências
```

A ordem de implementação poderá ser revisada após a avaliação dos resultados do MVP.

---

## 38. Resumo das Decisões para Início do Desenvolvimento

A primeira versão deverá seguir a seguinte estratégia:

```text
                SGOPI
                  │
                  ▼
          NestJS + TypeScript
                  │
                  ▼
         Monólito Modular
                  │
       ┌──────────┼──────────┐
       ▼          ▼          ▼
 Ocorrências   Revisão   Despacho
       │          │          │
       └──────────┼──────────┘
                  │
                  ▼
        PostgreSQL + PostGIS
                  │
                  ▼
           WebSocket + GPS
                  │
                  ▼
                 Mapa
```

O princípio central do MVP será:

> **fazer o dado fluir corretamente antes de adicionar complexidade.**

O primeiro objetivo é demonstrar:

```text
Formulário
    ↓
API
    ↓
Banco
    ↓
Regra de negócio
    ↓
WebSocket
    ↓
Mapa em tempo real
```

Toda decisão técnica deverá ser avaliada com base nessa finalidade.

---

## 39. Status do Documento

Este documento representa a **versão inicial do planejamento técnico do MVP**.

As demais seções detalham o escopo necessário para iniciar o desenvolvimento com foco em velocidade, simplicidade e validação do fluxo principal.

As decisões que ainda não foram definidas permanecem explicitamente identificadas como pendentes e poderão ser refinadas durante a implementação.
