## Requisitos Funcionais

| ID | Requisito | Descrição |
| :--- | :--- | :--- |
| **RF01** | Gestão de Ocorrência Policial | O sistema deve permitir o registro integral de ocorrências, incluindo a descrição do fato, a qualificação dos envolvidos (vítimas, testemunhas, suspeitos) e o armazenamento de evidências digitais vinculadas. |
| **RF02** | Monitoramento e Despacho Tático de Resposta | O sistema deve permitir que a central de comando visualize a localização das viaturas em tempo real e emita ordens de serviço (despacho) para as unidades mais próximas ao local de uma ocorrência registrada. |
| **RF03** | Gestão de Inventário de Apreensões | O sistema deve registrar todos os objetos, armas ou substâncias apreendidas. |
| **RF04** | Fluxo de Aprovação e Revisão | O sistema deve permitir que um delegado ou superior revise, solicite correções ou valide a ocorrência lavrada pelo agente. |
| **RF05** | Inteligência Criminal e Alertas Georreferenciados | O sistema deve gerar visualizações gráficas de *manchas criminais e, de forma integrada, emitir alertas automáticos para supervisores baseados em gatilhos de alta criticidade, como reincidência de suspeitos ou ocorrências em áreas mapeadas como críticas. |
| **RF06** | Gestão de Inquéritos e Vinculação de Ocorrências | O sistema deve permitir agrupar múltiplas ocorrências sob um mesmo inquérito policial, identificando automaticamente possíveis conexões entre casos por critérios como suspeitos em comum, localização, modus operandi ou intervalo temporal, auxiliando na investigação de crimes seriais ou organizados. |
| **RF07** | Gestão de Laudos Periciais | O sistema deve permitir a solicitação, o acompanhamento e a anexação de laudos periciais emitidos pela polícia científica. |
| **RF08** | Autenticação e Validação de Documentos | O sistema deve disponibilizar uma funcionalidade para que órgãos externos ou cidadãos validem a autenticidade de documentos gerados (como o Boletim de Ocorrência) por meio de uma chave de segurança. |
| **RF09** | Gestão de Medidas Protetivas e Restrições | O sistema deve permitir o registro e o monitoramento de medidas protetivas de urgência ou restrições judiciais vinculadas a indivíduos em ocorrências. |
| **RF10** | Comunicação Interagências | O sistema deve possuir um módulo de comunicação oficial interna que permita a troca de informações sigilosas e documentos entre diferentes departamentos (ex: Civil, Militar e Perícia) vinculados a um mesmo número de protocolo. |

*\*Manchas criminais: Manchas criminais são representações visuais da densidade de ocorrências em uma região geográfica, utilizadas para identificar áreas de alto risco.*

---

## Requisitos Não Funcionais

Nesta seção, define-se os requisitos não funcionais a fim de fornecer a visão arquitetural do software.

| ID | Requisito | Descrição |
| :--- | :--- | :--- |
| **RNF01** | Desempenho e Tempo Real | O sistema deve processar dados georreferenciados dinamicamente, exibindo mapas de manchas criminais atualizados e monitorando a localização GPS das viaturas para cálculo de despacho em tempo real |
| **RNF02** | Proteção e Controle de Acesso | O sistema deve garantir acesso restrito por perfis (ex: apenas Delegados validam ocorrências e Peritos anexam laudos), além de proteger a privacidade ocultando dados sensíveis dos envolvidos no módulo de consulta pública |
| **RNF03** | Segurança e Auditoria | O sistema deve evitar falhas críticas e perdas garantindo a imutabilidade de documentos oficiais (autos, laudos) e comunicações interagências, que não podem ser excluídos, apenas retificados. Deve também manter logs inalteráveis de consultas, autenticações e alertas |
| **RNF04** | Confiabilidade e Tolerância a Falhas | O sistema deve possuir contingências para operar de forma resiliente. Em caso de falha de GPS, bloqueia-se o despacho automático e mostra posições conhecidas; em falha no carregamento de mapas, exibe-se os dados em formato de lista/tabela; e falhas de notificação ou timeout em bases de dados geram logs e reagendamentos automáticos |
| **RNF05** | Manutenibilidade e Desacoplamento | A arquitetura deve facilitar a manutenção ao separar os produtores dos consumidores de dados, garantindo que o fluxo de comunicação sigilosa interagências (Polícia Civil, Militar, Perícia) funcione de forma modular |