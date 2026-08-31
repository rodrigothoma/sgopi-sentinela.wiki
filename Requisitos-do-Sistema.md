# Requisitos do Sistema — SGOPI Sentinela

Esta página apresenta os **Requisitos Funcionais (RF)** e **Requisitos Não Funcionais (RNF)** do SGOPI Sentinela.

Os requisitos representam as funcionalidades e os atributos de qualidade definidos para o sistema. A priorização desses requisitos e a definição de quais funcionalidades fazem parte do MVP estão descritas na página de [Planejamento do MVP](Planejamento-do-MVP).

---

## Requisitos Funcionais

Os requisitos funcionais descrevem as principais funcionalidades que o SGOPI Sentinela deverá oferecer.

| ID | Requisito | Descrição |
| :--- | :--- | :--- |
| **RF01** | **Gestão de Ocorrência Policial** | O sistema deve permitir o registro integral de ocorrências policiais, incluindo a descrição circunstanciada do fato, a qualificação completa dos envolvidos (vítimas, testemunhas e suspeitos) e o armazenamento permanente de evidências digitais anexadas. |
| **RF02** | **Monitoramento e Despacho Tático de Resposta** | O sistema deve permitir que a central de comando visualize a localização das viaturas em tempo real e emita ordens de serviço (despacho) para as unidades mais próximas ao local de uma ocorrência registrada. |
| **RF03** | **Gestão de Inventário de Apreensões** | O sistema deve registrar todos os objetos, armas, veículos ou substâncias apreendidas, mantendo a cadeia de custódia e a vinculação unívoca à ocorrência de origem. |
| **RF04** | **Fluxo de Aprovação e Revisão** | O sistema deve permitir que um Delegado ou autoridade policial superior revise, solicite correções formais ou valide a ocorrência lavrada pelo Agente. |
| **RF05** | **Inteligência Criminal e Alertas Georreferenciados** | O sistema deve gerar visualizações gráficas de *manchas criminais* e, de forma integrada, emitir alertas automáticos para supervisores baseados em gatilhos de alta criticidade, como reincidência de suspeitos ou aumento expressivo de crimes em determinada área geográfica. |
| **RF06** | **Gestão de Inquéritos e Vinculação de Ocorrências** | O sistema deve permitir agrupar múltiplas ocorrências sob um mesmo inquérito policial, identificando automaticamente possíveis conexões entre casos por critérios como suspeitos em comum, localização, *modus operandi* ou intervalo temporal. |
| **RF07** | **Gestão de Laudos Periciais** | O sistema deve permitir a solicitação, o acompanhamento do status pericial e a anexação segura de laudos emitidos pela Polícia Científica/Instituto de Perícias com validação de assinatura digital. |
| **RF08** | **Autenticação e Validação Pública de Documentos** | O sistema deve disponibilizar funcionalidade pública para que órgãos externos, órgãos judiciais ou cidadãos validem a autenticidade e a integridade de documentos emitidos, como Boletins de Ocorrência e certidões, por meio de chave de segurança alfanumérica ou QR Code. |
| **RF09** | **Gestão de Medidas Protetivas e Restrições** | O sistema deve permitir o registro, o controle de prazos e o monitoramento ativo de medidas protetivas de urgência ou restrições judiciais vinculadas a indivíduos, emitindo alertas automáticos de vencimento próximo. |
| **RF10** | **Comunicação Interagências** | O sistema deve possuir um módulo de comunicação oficial interna e sigilosa que permita a troca formal de mensagens, despachos e documentos entre diferentes departamentos policiais, vinculados a um número de protocolo. |

> **Observação:** Os requisitos acima representam o escopo funcional do **sistema completo**. A priorização define quais deles serão implementados em cada ciclo de desenvolvimento.

### Conceito de Manchas Criminais

> *Manchas criminais são representações visuais da densidade e concentração de ocorrências em uma região geográfica específica, utilizadas para direcionar o policiamento ostensivo e apoiar a inteligência preventiva.*

---

## Requisitos Não Funcionais

Os requisitos não funcionais definem os principais atributos de qualidade e os direcionadores arquiteturais do SGOPI Sentinela.

| ID | Requisito | Categoria | Descrição |
| :--- | :--- | :--- | :--- |
| **RNF01** | **Desempenho e Tempo Real** | Desempenho / Escalabilidade | O sistema deve processar dados georreferenciados dinamicamente, exibindo mapas de manchas criminais atualizados e monitorando a localização GPS das viaturas para cálculo de proximidade e despacho tático com baixa latência, utilizando WebSockets e mensageria assíncrona quando necessário. |
| **RNF02** | **Proteção e Controle de Acesso** | Segurança / RBAC | O sistema deve garantir controle de acesso baseado em papéis (*Role-Based Access Control* — Agente, Delegado, Perito, Operador de Central, Supervisor e Cidadão), além de proteger a privacidade ocultando dados sensíveis dos envolvidos no módulo de consulta pública. |
| **RNF03** | **Segurança, Imutabilidade e Auditoria** | Confiabilidade / Compliance | O sistema deve assegurar a integridade e a imutabilidade de documentos oficiais, como autos de apreensão, boletins, laudos periciais e mensagens interagências, que não podem ser excluídos, permitindo apenas retificações auditadas. Deve também manter logs inalteráveis das operações sensíveis. |
| **RNF04** | **Confiabilidade e Tolerância a Falhas** | Resiliência | O sistema deve possuir rotinas de contingência para operar de forma resiliente. Em caso de falha de GPS, deve bloquear o despacho automático e permitir seleção manual utilizando a última posição conhecida; em caso de falha no mapa, deve disponibilizar uma listagem alternativa; e falhas de integração ou *timeouts* devem ser tratados com mecanismos de retentativa e registro de erros. |
| **RNF05** | **Manutenibilidade e Desacoplamento** | Arquitetura / Evolução | A arquitetura deve isolar as regras de negócio puras, representadas pelo domínio e pelos casos de uso, de dependências tecnológicas externas, como frameworks, SGBDs, provedores de mapas e mecanismos de mensageria, utilizando a Arquitetura Hexagonal (*Ports & Adapters*). |

---

## Relação com o MVP

A existência de um requisito nesta página **não significa que ele será implementado na primeira versão**.

A priorização definida para o MVP estabelece:

| Categoria | Requisitos |
| :--- | :--- |
| **Must Have — MVP** | **RF01, RF04 e RF02** |
| **Should Have — Evolução prioritária** | **RF03, RF05 e RF07** |
| **Could Have — Evolução futura** | **RF06, RF08 e RF09** |
| **Won't Have — Fora do ciclo atual** | **RF10** |

Os requisitos **RF01, RF04 e RF02** formam o núcleo funcional do MVP, abrangendo o registro da ocorrência, sua revisão e validação e o monitoramento/despacho tático. :contentReference[oaicite:1]{index=1}

Os demais requisitos permanecem como funcionalidades previstas para futuras iterações do sistema.

---

## Relação com a Arquitetura

Os requisitos não funcionais também orientam a arquitetura do sistema.

### RNF01 → Tempo Real

Relaciona-se principalmente ao monitoramento GPS das viaturas e à atualização do mapa utilizando WebSockets.

### RNF02 → Controle de Acesso

Relaciona-se aos diferentes perfis e às permissões de cada ator do sistema.

### RNF03 → Segurança e Auditoria

Relaciona-se à proteção e integridade dos documentos e operações sensíveis.

### RNF04 → Tolerância a Falhas

Relaciona-se aos mecanismos de contingência para GPS, mapas e integrações externas.

### RNF05 → Desacoplamento

Direciona a adoção da **Arquitetura Hexagonal**, mantendo o núcleo de negócio independente das tecnologias utilizadas nos adaptadores. :contentReference[oaicite:2]{index=2}

---

## Documentos Relacionados

| Documento | Conteúdo |
| :--- | :--- |
| [Planejamento do MVP](Planejamento-MVP) | Priorização dos requisitos, escopo, fluxo e critérios de aceite do MVP. |
| [Documentação de Engenharia](https://github.com/rodrigothoma/sgopi-sentinela/blob/main/docs/DOCUMENTACAO_DE_ENGENHARIA.md) | Especificação completa dos requisitos, arquitetura, modelagem e casos de uso. |
| [Modelagem UML](https://github.com/rodrigothoma/sgopi-sentinela/tree/main/docs/diagramas) | Diagramas de casos de uso, pacotes, componentes, classes, implantação e sequência. |