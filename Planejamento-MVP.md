# 🎯 Planejamento do MVP — SGOPI Sentinela

Este documento formaliza o planejamento de escopo, priorização e estratégia de implementação do **MVP (Minimum Viable Product)** do SGOPI Sentinela.

O MVP tem como objetivo validar o fluxo técnico e operacional principal do sistema, desde o registro de uma ocorrência policial, sua revisão e validação pelo Delegado, até o monitoramento de viaturas e execução do despacho tático com coordenadas simuladas em tempo real.

A implementação seguirá a arquitetura e a stack tecnológica definidas na **Documentação de Engenharia de Software** do projeto.

> **Princípio do MVP:** validar o fluxo principal do sistema antes de expandir para os demais módulos.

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

Para orientar o desenvolvimento incremental, os requisitos foram classificados utilizando a técnica **MoSCoW**:

* **Must Have (Essencial / MVP):** requisitos indispensáveis para validar o fluxo principal da primeira versão.
* **Should Have (Importante):** funcionalidades de alto valor destinadas às próximas iterações.
* **Could Have (Desejável):** funcionalidades que agregam valor e poderão ser incorporadas posteriormente.
* **Won't Have (Neste ciclo):** funcionalidades que não fazem parte do primeiro ciclo de implementação.

A priorização original dos requisitos permanece como referência para definição do escopo do MVP.

---

## 2. Matriz de Priorização de Requisitos

A priorização seguiu critérios técnicos de viabilidade, dependência funcional e valor de entrega para a Engenharia de Software.

- **Must Have (MVP atual):** requisitos indispensáveis para o funcionamento ponta a ponta da primeira versão.
- **Should Have (Evolução prioritária):** requisitos importantes para as próximas iterações, mas fora do MVP atual.
- **Could Have (Evolução futura):** requisitos desejáveis que podem ser implementados posteriormente sem comprometer o fluxo principal.
- **Won't Have (Fora do escopo deste ciclo):** requisitos que não fazem parte do ciclo atual de desenvolvimento.

| Categoria | ID | Requisito | Justificativa de Engenharia |
| :--- | :--- | :--- | :--- |
| **Must Have** *(MVP Essencial)* | **RF01** | Gestão de Ocorrência Policial | Núcleo de entrada de dados; indispensável para alimentar todo o ecossistema e as demais funcionalidades. |
| **Must Have** *(MVP Essencial)* | **RF04** | Fluxo de Aprovação e Revisão | Garante a revisão e validação da ocorrência pelo Delegado antes do encaminhamento tático. |
| **Must Have** *(MVP Essencial)* | **RF02** | Monitoramento e Despacho Tático | Valida a integração entre ocorrência, geolocalização, viaturas, comunicação em tempo real e despacho. |
| **Should Have** *(Alta Prioridade)* | **RF03** | Gestão de Inventário de Apreensões | Inicia a formalização jurídica de bens e objetos apreendidos vinculados às ocorrências. |
| **Should Have** *(Alta Prioridade)* | **RF05** | Inteligência Criminal e Manchas Criminais | Introduz análise georreferenciada e aplicação de inteligência sobre os dados criminais. |
| **Should Have** *(Alta Prioridade)* | **RF07** | Gestão de Laudos Periciais | Integra a Polícia Científica ao fluxo através da gestão de laudos técnicos. |
| **Could Have** *(Média Prioridade)* | **RF06** | Gestão de Inquéritos e Vinculação | Permite agrupar ocorrências e identificar possíveis conexões entre casos. |
| **Could Have** *(Média Prioridade)* | **RF08** | Autenticação e Validação Pública de Documentos | Permite a consulta pública da autenticidade de documentos por chave de segurança ou QR Code. |
| **Could Have** *(Média Prioridade)* | **RF09** | Medidas Protetivas e Restrições | Permite o controle de medidas judiciais e alertas relacionados aos seus prazos. |
| **Won't Have** *(Próximos Ciclos)* | **RF10** | Comunicação Interagências | Canal de comunicação formal entre diferentes departamentos, previsto para uma evolução futura. |

> **Observação:** Para o MVP atual, somente os requisitos classificados como **Must Have**
> (**RF01, RF04 e RF02**) fazem parte do escopo de implementação.
> Os requisitos classificados como **Should Have**, **Could Have** e **Won't Have**
> permanecem como funcionalidades planejadas para evoluções futuras e não fazem parte
> deste MVP.

---

## 3. Visão Geral do MVP

O SGOPI Sentinela é um Sistema de Gestão de Ocorrências Policiais Integradas concebido para centralizar o registro, a revisão e o encaminhamento de ocorrências policiais.

A solução completa prevê também recursos de apreensões, inteligência criminal, perícia, inquéritos, autenticação de documentos, medidas protetivas e comunicação interagências.

O MVP concentra-se no fluxo funcional necessário para validar a operação básica do sistema:

```text
Agente Policial
      ↓
Registro da Ocorrência
      ↓
Núcleo do SGOPI
      ↓
Persistência
      ↓
Delegado
      ↓
Revisão e Validação
      ↓
Ocorrência Validada
      ↓
Operador da Central
      ↓
Monitoramento das Viaturas
      ↓
GPS Simulado
      ↓
WebSocket
      ↓
Mapa em Tempo Real
      ↓
Cálculo de Proximidade
      ↓
Despacho Tático
````

O objetivo é demonstrar a integração entre as principais partes do sistema antes da expansão para os demais requisitos.

---

## 4. Objetivo do MVP

### 4.1 Objetivo principal

O objetivo do MVP é validar o fluxo técnico e operacional ponta a ponta:

```text
Agente
  ↓
Registra ocorrência
  ↓
Sistema persiste os dados
  ↓
Ocorrência aguardando revisão
  ↓
Delegado revisa
  ↓
Ocorrência validada
  ↓
Operador visualiza a ocorrência
  ↓
Viaturas enviam coordenadas
  ↓
Mapa é atualizado em tempo real
  ↓
Sistema calcula viaturas próximas
  ↓
Operador realiza despacho
```

### 4.2 O que o MVP deve validar

O MVP deverá demonstrar:

1. registro estruturado de ocorrências;
2. persistência dos dados;
3. revisão e validação pelo Delegado;
4. monitoramento das viaturas;
5. atualização do mapa em tempo real;
6. simulação de telemetria GPS;
7. cálculo de proximidade;
8. geração de uma ordem de despacho.

Esse fluxo constitui o **walking skeleton** da primeira versão.

---

## 5. Hipótese Técnica

A hipótese técnica do MVP é:

> Uma arquitetura baseada em **Ports & Adapters (Arquitetura Hexagonal)**, associada à utilização de WebSockets, permitirá manter o núcleo de domínio desacoplado das tecnologias externas enquanto suporta atualizações contínuas da telemetria das viaturas.

A solução utilizará o núcleo da aplicação separado dos adaptadores responsáveis pela comunicação HTTP, WebSocket, persistência, mapas e demais recursos externos.

---

## 6. Escopo do MVP

O MVP será composto pelos seguintes requisitos principais:

### RF01 — Gestão de Ocorrência Policial

O sistema deverá permitir:

* registrar uma ocorrência;
* registrar a descrição circunstanciada do fato;
* qualificar os envolvidos;
* registrar localização;
* informar a tipificação da ocorrência;
* armazenar evidências digitais previstas para o processo;
* gerar um número de protocolo;
* persistir os dados da ocorrência.

### RF04 — Fluxo de Aprovação e Revisão

O sistema deverá permitir:

* listar ocorrências pendentes;
* visualizar os dados da ocorrência;
* revisar as informações;
* inserir despacho da autoridade;
* validar a ocorrência;
* rejeitar ou solicitar correção;
* atualizar o status;
* liberar a ocorrência validada para o fluxo tático.

### RF02 — Monitoramento e Despacho Tático

O sistema deverá permitir:

* visualizar ocorrências disponíveis;
* visualizar viaturas;
* acompanhar suas posições em tempo real;
* utilizar mapa interativo;
* calcular proximidade;
* sugerir as viaturas mais próximas;
* selecionar uma viatura;
* emitir a ordem de despacho;
* atualizar o status da viatura e da ocorrência.

O escopo do MVP definido na Engenharia inclui explicitamente registro completo, revisão, painel tático, GPS simulado, cálculo de proximidade e despacho. 

---

## 7. Limites do MVP

O MVP não implementará todas as funcionalidades previstas para o sistema completo.

### 7.1 Funcionalidades futuras

Ficam fora do primeiro ciclo os requisitos:

* RF03 — Inventário de Apreensões;
* RF05 — Inteligência Criminal;
* RF06 — Inquéritos;
* RF07 — Laudos Periciais;
* RF08 — Autenticação Pública de Documentos;
* RF09 — Medidas Protetivas;
* RF10 — Comunicação Interagências.

### 7.2 Evidências

O RF01 prevê armazenamento de evidências digitais no sistema completo.

No MVP, não será implementado o armazenamento de arquivos multimídia pesados, especialmente áudio e vídeo pericial.

### 7.3 Documentos oficiais

Não será implementada, neste ciclo, a geração de PDF com carimbo de tempo ICP-Brasil.

### 7.4 GPS

Não haverá integração com hardware real de GPS veicular.

Será utilizado um simulador de telemetria.

### 7.5 Comunicação interagências

O módulo de comunicação interagências permanecerá fora do primeiro ciclo.

Os limites definidos na Documentação de Engenharia incluem explicitamente esses itens. 

---

## 8. Usuários do MVP

O MVP envolve principalmente os seguintes atores:

| Perfil                  | Responsabilidade                          |
| :---------------------- | :---------------------------------------- |
| **Agente Policial**     | Registrar e acompanhar ocorrências.       |
| **Delegado de Polícia** | Revisar, validar ou rejeitar ocorrências. |
| **Operador da Central** | Monitorar viaturas e realizar despachos.  |

A Documentação de Engenharia também prevê outros atores para os módulos futuros, como Perito, Supervisor e Cidadão.

Esses perfis não fazem parte do fluxo funcional central da primeira versão.

---

## 9. Fluxo Funcional Principal

O fluxo ponta a ponta do MVP será:

```text
┌──────────────────┐
│ Agente Policial  │
│ Registra         │
│ ocorrência       │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Backend / Core    │
│ Processa dados   │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Banco PostgreSQL │
│ Persistência     │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Delegado         │
│ Revisa/Valida    │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Ocorrência       │
│ Validada         │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Operador         │
│ Central Tática   │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ GPS Simulado     │
│ das Viaturas     │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ WebSocket        │
│ Tempo Real       │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Mapa Tático      │
│ Leaflet / OSM    │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Cálculo de       │
│ Proximidade      │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Despacho         │
│ da Viatura       │
└──────────────────┘
```

Esse fluxo corresponde à proposta de MVP registrada na Documentação de Engenharia. 

---

## 10. Registro da Ocorrência

O Agente Policial deverá acessar o módulo de ocorrências e iniciar um novo registro.

O formulário deverá contemplar os dados necessários ao registro da ocorrência, incluindo:

* descrição circunstanciada do fato;
* envolvidos;
* localização;
* tipificação;
* evidências previstas para a ocorrência.

Fluxo:

```text
Formulário
    ↓
Validação
    ↓
Persistência
    ↓
Geração de protocolo
    ↓
Status "Aguardando Revisão"
```

Toda ocorrência recém-criada deverá entrar no fluxo de revisão.

No processo descrito pela Engenharia, o Agente deve estar autenticado para realizar o registro. 

---

## 11. Revisão da Ocorrência

O Delegado deverá acessar a fila de ocorrências pendentes.

O fluxo principal será:

```text
Aguardando Revisão
        │
        ├── Validar
        │      ↓
        │   Validada
        │
        └── Rejeitar / Solicitar Correção
                   ↓
          Retorno ao fluxo do Agente
```

Durante a revisão, o Delegado poderá:

* analisar a narrativa;
* verificar os envolvidos;
* avaliar a tipificação;
* inserir despacho;
* validar;
* rejeitar ou solicitar correção.

Somente usuários com perfil de **Delegado** poderão realizar a validação.

Após a validação, a ocorrência fica liberada para o painel tático. A Documentação de Engenharia também prevê registro do ato e notificação ao Agente. 

---

## 12. Monitoramento das Viaturas

O Operador da Central terá acesso ao painel tático.

O painel deverá apresentar:

* ocorrências disponíveis;
* viaturas;
* posição das viaturas;
* situação das viaturas;
* mapa interativo;
* informações necessárias para o despacho.

A comunicação principal será:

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

O painel utilizará **Leaflet** com dados cartográficos provenientes do **OpenStreetMap**, conforme definido na stack do projeto. 

---

## 13. Simulação de GPS

Como o MVP não utilizará equipamentos físicos, a telemetria das viaturas será simulada.

O simulador deverá:

1. representar algumas viaturas;
2. definir posições iniciais;
3. alterar suas coordenadas;
4. enviar coordenadas periodicamente;
5. permitir visualizar o deslocamento no mapa.

O fluxo será:

```text
Simulador GPS
      ↓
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

O simulador poderá ser implementado como um script independente, inclusive utilizando Python, conforme previsto na documentação de engenharia. 

---

## 14. Estratégia de WebSockets

WebSockets serão utilizados nas funcionalidades que exigem comunicação em tempo real.

O principal uso será:

* atualização da posição das viaturas;
* atualização do estado relacionado ao monitoramento;
* comunicação das informações necessárias ao painel tático.

A stack definida na Engenharia utiliza **WebSockets com STOMP/SockJS**. 

Fluxo:

```text
Simulador
    ↕
WebSocket
    ↕
Backend
    ↕
WebSocket
    ↕
Frontend
```

Não será utilizado um broker de mensageria distribuída apenas para viabilizar o fluxo do MVP.

---

## 15. Despacho Tático

Após uma ocorrência ser validada, o Operador poderá selecioná-la no painel tático.

O sistema deverá:

1. identificar as viaturas disponíveis;
2. consultar suas últimas posições;
3. calcular a distância até a ocorrência;
4. ordenar as viaturas;
5. apresentar as unidades mais próximas;
6. permitir a seleção da viatura;
7. gerar a ordem de despacho.

Fluxo:

```text
Ocorrência Validada
        ↓
Localização
        ↓
Viaturas Disponíveis
        ↓
Cálculo de Distância
        ↓
Ordenação
        ↓
Sugestão das Viaturas Mais Próximas
        ↓
Operador Seleciona
        ↓
Despacho
```

A proposta da Engenharia prevê a sugestão das **3 viaturas mais próximas**. 

Após o despacho:

```text
Viatura → Em Deslocamento
Ocorrência → Em Atendimento
```

---

## 16. Tratamento da Falha de GPS

Caso a última coordenada recebida esteja desatualizada ou o sinal da viatura seja perdido, o sistema deverá identificar essa condição.

O comportamento previsto é:

```text
Perda do sinal GPS
        ↓
Última posição conhecida
        ↓
Viatura sinalizada
        ↓
Despacho automático bloqueado
        ↓
Seleção manual disponível
```

A Documentação de Engenharia prevê que, em caso de falha de GPS, o despacho automático seja bloqueado e seja possível selecionar manualmente uma unidade utilizando a última posição conhecida. 

---

## 17. Arquitetura

O MVP seguirá a **Arquitetura Hexagonal (Ports & Adapters)** definida na Documentação de Engenharia.

A estrutura conceitual será:

```text
                 ┌────────────────────────┐
                 │ Adaptadores de Entrada │
                 │ REST / WebSocket / UI  │
                 └────────────┬───────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │ Portas de Entrada      │
                 │ Inbound Ports           │
                 └────────────┬───────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │ Núcleo da Aplicação    │
                 │                        │
                 │ Casos de Uso           │
                 │ Entidades de Domínio   │
                 │ Regras de Negócio      │
                 └────────────┬───────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │ Portas de Saída        │
                 │ Outbound Ports          │
                 └────────────┬───────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │ Adaptadores de Saída   │
                 │ JPA / PostgreSQL       │
                 │ GPS / Mapas / Auditoria│
                 └────────────────────────┘
```

A principal finalidade é impedir que as regras de negócio dependam diretamente de frameworks, banco de dados, mapas ou outros recursos externos.

Essa divisão está explicitamente descrita na Arquitetura de Engenharia. 

---

## 18. Estratégia de Implementação

### 18.1 Aplicação

O sistema será implementado utilizando:

* **Java 21+**;
* **Spring Boot 3**;
* **Maven ou Gradle**;
* **PostgreSQL**;
* **Spring Data JPA / Hibernate**;
* **Leaflet / OpenStreetMap**;
* **WebSocket com STOMP/SockJS**.

Essa é a stack definida na Documentação de Engenharia. 

### 18.2 Princípio arquitetural

O Spring deverá ser utilizado principalmente nas camadas de infraestrutura, adaptadores e inicialização da aplicação.

O núcleo de domínio deverá permanecer desacoplado das tecnologias externas.

### 18.3 Desenvolvimento incremental

A implementação deverá priorizar primeiro:

```text
RF01
  ↓
RF04
  ↓
RF02
```

Somente após o fluxo principal estar funcional deverão ser incorporados os requisitos das próximas iterações.

---

## 19. Organização do Backend

O backend utilizará uma organização baseada nos conceitos da Arquitetura Hexagonal.

Estrutura conceitual:

```text
src/
│
├── domain/
│   ├── entities/
│   └── rules/
│
├── application/
│   └── usecases/
│
├── ports/
│   ├── inbound/
│   └── outbound/
│
└── adapters/
    ├── inbound/
    │   ├── rest/
    │   └── websocket/
    │
    └── outbound/
        ├── persistence/
        ├── gps/
        ├── maps/
        └── audit/
```

Os nomes e pacotes concretos poderão ser ajustados durante a implementação, desde que preservem a separação entre:

* domínio;
* aplicação;
* portas;
* adaptadores.

A documentação oficial representa o núcleo da aplicação por meio de **Casos de Uso** e **Entidades de Domínio**, conectado aos adaptadores por portas de entrada e saída. 

---

## 20. Persistência

A persistência utilizará **PostgreSQL** como banco de dados relacional.

O acesso será realizado utilizando:

* Spring Data JPA;
* Hibernate.

A arquitetura prevê adaptadores de saída responsáveis pela comunicação entre o núcleo da aplicação e o banco de dados. 

Dados principais envolvidos no MVP:

* ocorrências;
* envolvidos;
* viaturas;
* coordenadas;
* despachos;
* estados das ocorrências;
* registros necessários à auditoria.

### 20.1 Dados geográficos

Os dados geográficos serão utilizados para:

* armazenar posições;
* representar localizações;
* calcular distâncias;
* apoiar o despacho tático.

---

## 21. Autenticação e Autorização

A Documentação de Engenharia define controle de acesso baseado em papéis (**RBAC**).

No MVP, os perfis principais serão:

* Agente;
* Delegado;
* Operador da Central.

A autenticação deverá impedir que usuários executem operações incompatíveis com seu papel.

Exemplo:

```text
Agente
  → Registrar ocorrência

Delegado
  → Revisar e validar ocorrência

Operador
  → Monitorar viaturas
  → Realizar despacho
```

O RNF02 estabelece controle de acesso baseado em papéis, e os casos de uso do MVP utilizam essas permissões como pré-condições. 

---

## 22. Máquina de Estados da Ocorrência

A ocorrência deverá possuir estados que representem o fluxo operacional.

Estados previstos na Documentação de Engenharia:

```text
Rascunho
    ↓
Aguardando Revisão
    ↓
Validada
    ↓
Em Despacho
    ↓
Concluída
```

Também existe a possibilidade de rejeição ou retorno para correção durante a revisão:

```text
Aguardando Revisão
        │
        ├──► Validada
        │
        └──► Rejeitada / Em Correção
```

O caso de uso de validação define que a ocorrência pode ser validada ou rejeitada com justificativa. 

O modelo definitivo das transições deverá permanecer consistente com os casos de uso e diagramas de sequência do projeto.

---

## 23. API REST

REST será utilizado para as operações de negócio realizadas pelo frontend.

Endpoints iniciais previstos para o fluxo do MVP:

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

Os contratos definitivos poderão ser refinados durante a implementação, mantendo compatibilidade com os casos de uso.

---

## 24. WebSocket

WebSockets serão utilizados para comunicação em tempo real entre backend, simulador e frontend.

Eventos iniciais previstos:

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

A comunicação utilizará WebSockets com **STOMP/SockJS**, conforme definido na stack tecnológica do projeto. 

---

## 25. Fluxo de Comunicação em Tempo Real

```text
┌────────────────┐
│ Simulador GPS  │
└───────┬────────┘
        │
        │ Coordenada
        ▼
┌────────────────┐
│ Adaptador      │
│ WebSocket      │
└───────┬────────┘
        │
        ▼
┌────────────────┐
│ Núcleo da      │
│ Aplicação      │
└───────┬────────┘
        │
        │ Evento
        ▼
┌────────────────┐
│ WebSocket      │
│ STOMP/SockJS   │
└───────┬────────┘
        │
        ▼
┌────────────────┐
│ Frontend       │
└───────┬────────┘
        │
        ▼
┌────────────────┐
│ Mapa Leaflet   │
└────────────────┘
```

O principal objetivo é garantir que uma nova coordenada recebida seja refletida no mapa sem necessidade de recarregar a página.

---

## 26. Cálculo de Proximidade

O sistema deverá identificar as viaturas mais próximas da ocorrência.

Fluxo:

```text
Localização da ocorrência
          ↓
Localização das viaturas
          ↓
Cálculo da distância
          ↓
Ordenação
          ↓
Sugestões ao Operador
```

A Documentação de Engenharia prevê cálculo de proximidade utilizando algoritmo **Euclidiano ou Haversine**, com suporte dos dados geográficos disponíveis. 

A regra principal será:

> **quanto menor a distância até a ocorrência, maior a prioridade da viatura na sugestão.**

O sistema deverá considerar apenas viaturas elegíveis para despacho.

---

## 27. Critérios de Aceite do MVP

### RF01 — Gestão de Ocorrência

O MVP deverá permitir:

* registrar uma ocorrência;
* persistir os dados;
* manter a integridade dos envolvidos;
* gerar protocolo;
* armazenar os dados necessários à ocorrência.

### RF04 — Aprovação e Revisão

O MVP deverá permitir:

* listar ocorrências pendentes;
* selecionar uma ocorrência;
* revisar suas informações;
* validar;
* rejeitar ou solicitar correção;
* atualizar o status;
* liberar a ocorrência validada para o fluxo tático.

### RF02 — Monitoramento e Despacho

O MVP deverá permitir:

* visualizar viaturas;
* receber suas posições;
* atualizar o mapa em tempo real;
* identificar viaturas disponíveis;
* calcular proximidade;
* selecionar uma viatura;
* emitir uma ordem de despacho;
* alterar os estados correspondentes.

A Documentação de Engenharia estabelece como critérios de validação do MVP a persistência da ocorrência, controle da validação pelo Delegado, atualização do mapa, tratamento de falha de GPS e registro do despacho. 

---

## 28. Requisitos Não Funcionais do MVP

Os requisitos não funcionais originais permanecem aplicáveis ao sistema, porém seu atendimento no MVP estará concentrado nas necessidades do primeiro fluxo.

| Requisito                                        | Aplicação no MVP                                                                                   |
| :----------------------------------------------- | :------------------------------------------------------------------------------------------------- |
| **RNF01 — Desempenho e Tempo Real**              | Atualização das posições das viaturas por WebSocket e visualização no mapa sem recarregamento.     |
| **RNF02 — Proteção e Controle de Acesso**        | Controle de acesso por perfil para as operações de Agente, Delegado e Operador.                    |
| **RNF03 — Segurança, Imutabilidade e Auditoria** | Registro das operações sensíveis e proteção das operações definidas pela arquitetura.              |
| **RNF04 — Confiabilidade e Tolerância a Falhas** | Tratamento de falhas de GPS e utilização da última posição conhecida conforme definido no projeto. |
| **RNF05 — Manutenibilidade e Desacoplamento**    | Aplicação da Arquitetura Hexagonal para separar domínio, aplicação, portas e adaptadores.          |

Os cinco RNFs estão definidos na especificação oficial do sistema. 

---

## 29. Estratégia de Testes

A estratégia de testes deverá validar principalmente os fluxos do MVP.

### Testes unitários

Devem validar:

* regras relacionadas às ocorrências;
* mudança de estados;
* validações;
* cálculo de proximidade;
* regras de despacho.

### Testes de integração

Devem validar a comunicação entre:

```text
API
 ↓
Aplicação
 ↓
Persistência
 ↓
Banco
```

e:

```text
Simulador GPS
 ↓
WebSocket
 ↓
Backend
 ↓
WebSocket
 ↓
Frontend
```

### Teste ponta a ponta

O cenário principal será:

```text
Registrar ocorrência
       ↓
Persistir
       ↓
Revisar
       ↓
Validar
       ↓
Visualizar na Central
       ↓
Receber coordenadas
       ↓
Atualizar mapa
       ↓
Calcular proximidade
       ↓
Selecionar viatura
       ↓
Despachar
```

---

## 30. Métricas de Validação

### 30.1 Persistência

Verificar se os dados informados no formulário são armazenados corretamente.

### 30.2 Fluxo de revisão

Verificar se a ocorrência percorre corretamente:

```text
Registro
    ↓
Aguardando Revisão
    ↓
Validação
```

### 30.3 Latência em tempo real

Medir o intervalo entre:

```text
Coordenada gerada
      ↓
Coordenada exibida
```

A Documentação de Engenharia utiliza como referência uma atualização inferior a **1 segundo** para o mapa. 

### 30.4 Despacho

Verificar se uma ocorrência validada consegue chegar até a etapa de despacho.

### 30.5 Conclusão do fluxo

Verificar se o fluxo ponta a ponta pode ser concluído sem intervenção técnica.

---

## 31. Dados de Demonstração

Serão utilizados dados simulados para permitir testes e demonstração.

### Viaturas

Exemplo:

```text
VTR-001
VTR-002
VTR-003
VTR-004
```

### Ocorrências

Deverão existir registros representando diferentes situações:

* aguardando revisão;
* validada;
* rejeitada ou em correção;
* pronta para despacho;
* em atendimento.

### Coordenadas

As viaturas deverão possuir posições simuladas suficientes para demonstrar:

* movimentação;
* atualização em tempo real;
* cálculo de proximidade;
* seleção de uma unidade para despacho.

---

## 32. Escopo Técnico da Primeira Iteração

A primeira iteração deverá concentrar-se nos componentes necessários para sustentar o fluxo principal:

```text
                    SGOPI MVP
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
    Ocorrências      Revisão         Despacho
        │               │               │
        └───────────────┼───────────────┘
                        │
                        ▼
                 Núcleo da Aplicação
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
      PostgreSQL/JPA          WebSocket
             │                     │
             ▼                     ▼
         Dados                 GPS Simulado
       persistidos                  │
                                    ▼
                                  Mapa
```

O foco da primeira implementação é validar a integração entre:

```text
Ocorrência
   ↓
Revisão
   ↓
Despacho
   ↓
Telemetria
   ↓
Mapa
```

---

## 33. O que não deve ser feito agora

Para preservar o foco do MVP, não deverão ser implementados neste ciclo os módulos completos:

### RF03 — Inventário de Apreensões

Fora do MVP:

* cadeia de custódia completa;
* auto de apreensão;
* fluxos periciais relacionados;
* demais recursos específicos do módulo.

### RF05 — Inteligência Criminal

Fora do MVP:

* manchas criminais;
* análise de reincidência;
* alertas automáticos de criticidade.

### RF06 — Inquéritos

Fora do MVP:

* agrupamento de ocorrências;
* identificação automática de conexões;
* análise de padrões entre casos.

### RF07 — Laudos Periciais

Fora do MVP:

* fluxo completo de perícia;
* anexação de laudos periciais;
* validação completa de assinatura pericial.

### RF08 — Autenticação Pública de Documentos

Fora do MVP:

* portal público;
* consulta pública;
* QR Code para validação pública.

### RF09 — Medidas Protetivas

Fora do MVP:

* monitoramento de medidas;
* alertas de vencimento;
* controle completo de restrições.

### RF10 — Comunicação Interagências

Fora do MVP:

* troca formal de mensagens entre departamentos;
* comunicação entre diferentes órgãos;
* infraestrutura específica para esse módulo.

### Complexidade adicional

Também não faz parte do primeiro ciclo introduzir tecnologias ou estruturas que não sejam necessárias para o fluxo definido, como:

* microserviços;
* infraestrutura distribuída de mensageria;
* brokers adicionais;
* integrações com GPS físico;
* infraestrutura de mapas diferente da definida;
* funcionalidades dos requisitos secundários.

Os limites oficiais do MVP também estabelecem que comunicação interagências e inquéritos consolidados ficam fora do primeiro ciclo. 

---

## 34. Decisões Técnicas Pendentes

As principais decisões técnicas já definidas pela Documentação de Engenharia são:

| Decisão                        | Definição                                    |
| :----------------------------- | :------------------------------------------- |
| **Backend**                    | Java 21+ / Spring Boot 3                     |
| **Linguagem**                  | Java                                         |
| **Arquitetura**                | Arquitetura Hexagonal                        |
| **Padrão arquitetural**        | Ports & Adapters                             |
| **Build**                      | Maven ou Gradle                              |
| **Banco**                      | PostgreSQL                                   |
| **Persistência**               | Spring Data JPA / Hibernate                  |
| **Frontend / Mapa**            | Leaflet / OpenStreetMap                      |
| **Comunicação em tempo real**  | WebSockets / STOMP / SockJS                  |
| **Simulador GPS**              | Script independente, podendo utilizar Python |
| **Autenticação**               | Controle de acesso baseado em papéis         |
| **GPS real**                   | Fora do MVP                                  |
| **Comunicação interagências**  | Fora do MVP                                  |
| **PDF com carimbo ICP-Brasil** | Fora do MVP                                  |

A stack tecnológica está formalmente especificada na Documentação de Engenharia. 

As decisões ainda não detalhadas, como contratos finais de determinados serviços, deverão ser registradas conforme forem definidas durante a implementação.

---

## 35. Riscos Técnicos

### Risco 1 — Escopo excessivo

A implementação de requisitos secundários pode comprometer o tempo destinado à validação do MVP.

**Mitigação:** manter o foco em RF01, RF04 e RF02.

### Risco 2 — Complexidade arquitetural

A aplicação de abstrações excessivas pode aumentar a complexidade sem contribuir para o objetivo da primeira versão.

**Mitigação:** utilizar a Arquitetura Hexagonal de forma coerente com o projeto, mantendo as responsabilidades bem definidas.

### Risco 3 — Comunicação em tempo real

Uma implementação inadequada dos WebSockets pode comprometer a atualização do mapa.

**Mitigação:** manter o fluxo de telemetria simples e utilizar a tecnologia definida na stack.

### Risco 4 — Dados GPS desatualizados

Uma posição antiga pode produzir uma sugestão incorreta de viatura.

**Mitigação:** identificar coordenadas desatualizadas e aplicar o comportamento de contingência definido no RNF04.

### Risco 5 — Acoplamento tecnológico

A dependência direta do domínio em Spring, JPA ou tecnologias externas pode dificultar a evolução.

**Mitigação:** manter o núcleo de domínio isolado por meio de portas e adaptadores.

---

## 36. Critério de Conclusão do MVP

O MVP será considerado concluído quando for possível realizar a seguinte demonstração ponta a ponta:

```text
1. Agente acessa o sistema
        ↓
2. Registra uma ocorrência
        ↓
3. Sistema persiste os dados
        ↓
4. Ocorrência recebe protocolo
        ↓
5. Delegado acessa a fila
        ↓
6. Delegado revisa a ocorrência
        ↓
7. Delegado valida a ocorrência
        ↓
8. Operador acessa o painel tático
        ↓
9. Viaturas enviam coordenadas
        ↓
10. Mapa recebe atualizações em tempo real
        ↓
11. Sistema calcula as viaturas mais próximas
        ↓
12. Operador seleciona uma viatura
        ↓
13. Sistema gera o despacho
        ↓
14. Viatura assume "Em Deslocamento"
        ↓
15. Ocorrência assume "Em Atendimento"
```

Esse fluxo representa o **walking skeleton do MVP**.

---

## 37. Próxima Evolução

Após a validação do MVP, os demais requisitos poderão ser incorporados de forma incremental:

```text
MVP
 │
 ├── RF03 → Inventário de Apreensões
 │
 ├── RF05 → Inteligência Criminal
 │
 ├── RF07 → Laudos Periciais
 │
 ├── RF06 → Inquéritos
 │
 ├── RF08 → Autenticação Pública de Documentos
 │
 ├── RF09 → Medidas Protetivas
 │
 └── RF10 → Comunicação Interagências
```

A ordem de implementação poderá ser revisada conforme os resultados obtidos com o MVP.

---

## 38. Resumo das Decisões para Início do Desenvolvimento

A primeira versão deverá seguir a seguinte estratégia:

```text
                    SGOPI
                      │
                      ▼
                 Java 21+
                      │
                      ▼
                Spring Boot 3
                      │
                      ▼
             Arquitetura Hexagonal
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
     Ocorrências    Revisão    Despacho
          │           │           │
          └───────────┼───────────┘
                      │
                      ▼
              PostgreSQL + JPA
                      │
                      ▼
             WebSocket STOMP/SockJS
                      │
                      ▼
              GPS Simulado
                      │
                      ▼
             Leaflet / OpenStreetMap
```

### Prioridade funcional

```text
RF01 → Gestão de Ocorrência
        ↓
RF04 → Aprovação e Revisão
        ↓
RF02 → Monitoramento e Despacho
```

### Prioridade técnica

```text
Registro
    ↓
Persistência
    ↓
Revisão
    ↓
Validação
    ↓
Telemetria
    ↓
Mapa
    ↓
Proximidade
    ↓
Despacho
```

### Princípio central

> **Validar primeiro o fluxo principal do sistema e evoluir a solução incrementalmente.**

---

## 39. Status do Documento

Este documento representa o **planejamento do MVP do SGOPI Sentinela na Wiki**, alinhado à **Documentação de Engenharia de Software oficial do projeto**.

Ele define:

* o escopo funcional do MVP;
* a matriz de priorização;
* o fluxo principal;
* os atores envolvidos;
* a estratégia arquitetural;
* a stack tecnológica;
* a persistência;
* a comunicação em tempo real;
* o monitoramento de viaturas;
* o despacho tático;
* os critérios de aceite;
* a estratégia de testes;
* as métricas de validação;
* os riscos;
* os limites da primeira versão;
* as funcionalidades previstas para evolução.

A fonte oficial das decisões arquiteturais, requisitos e modelagem permanece sendo a **Documentação de Engenharia de Software**.

Este planejamento deve ser atualizado sempre que houver uma alteração formal de escopo ou de decisão técnica na documentação oficial do projeto.



### Uma observação importante

Nesta versão eu **não mantive a ideia de “mock de autenticação” nem troquei a stack para NestJS**, porque isso estaria contradizendo a documentação oficial que você determinou como base. A Engenharia define Java/Spring Boot, JPA/Hibernate e WebSocket STOMP/SockJS. :contentReference[oaicite:25]{index=25}

Também mantive **autenticação/RBAC e auditoria** no planejamento, porque a documentação de engenharia efetivamente os utiliza nos requisitos e casos de uso; por exemplo, o UC04 exige perfil formal de Delegado, registra auditoria e prevê assinatura do ato de validação. :contentReference[oaicite:26]{index=26}

Há, porém, uma **inconsistência interna que permanece na própria `DOCUMENTACAO_DE_ENGENHARIA.md`**: ela define no escopo do MVP uma máquina `Rascunho → Aguardando Revisão → Validada/Rejeitada → Em Despacho → Concluída`, enquanto outros trechos dos casos de uso detalham `Em Correção`, `Em Deslocamento` e `Em Atendimento`. :contentReference[oaicite:27]{index=27} :contentReference[oaicite:28]{index=28} Isso **não deve ser resolvido somente na Wiki**; o ideal é posteriormente padronizar a máquina de estados no documento oficial e nos diagramas UML.

Prefere que o próximo passo seja **:contentReference[oaicite:29]{index=29}** ou **:contentReference[oaicite:30]{index=30}**?

