# 🎯 Planejamento do MVP— SGOPI Sentinela

Este documento formaliza o planejamento de escopo e a matriz de priorização de requisitos (**MoSCoW**).

---

## 🧭 Índice
1. [Metodologia de Priorização (MoSCoW)](#1-metodologia-de-priorização-moscow)
2. [Matriz de Priorização de Requisitos](#2-matriz-de-priorização-de-requisitos)
---

## 1. Metodologia de Priorização (MoSCoW)

Para garantir uma entrega iterativa e alinhada às expectativas da Engenharia de Software, os requisitos foram categorizados em:
* **Must Have (Essencial / MVP):** Requisitos sem os quais o sistema não possui viabilidade funcional de ponta a ponta.
* **Should Have (Importante):** Funcionalidades de alto valor para inteligência e extensão do domínio policial.
* **Could Have (Desejável):** Módulos especializados e canais públicos que agregam valor sem bloquear o fluxo principal.
* **Won't Have (Neste ciclo):** Requisitos complexos deixados como opcionais ou para a fase final de polimento.

---

## 2. Matriz de Priorização de Requisitos

| Categoria | ID | Requisito | Justificativa de Engenharia |
| :--- | :--- | :--- | :--- |
| **Must Have** | **RF01** | Gestão de Ocorrência Policial | Núcleo de entrada de dados; indispensável para alimentar todo o ecossistema. | 
| **Must Have** | **RF04** | Fluxo de Aprovação e Revisão | Garante o ciclo de validação formal pelo Delegado antes do encaminhamento tático. |
| **Must Have** | **RF02** | Monitoramento e Despacho Tático | Valida a Arquitetura Hexagonal com adaptadores reativos (WebSockets) e GPS. | 
| **Should Have** | **RF03** | Gestão de Inventário de Apreensões | Inicia a formalização jurídica e a cadeia de custódia vinculada à ocorrência. |
| **Should Have** | **RF05** | Inteligência Criminal e Manchas Criminais | Introduz cálculo georreferenciado e aplicação dos padrões *Observer* e *Strategy*. |
| **Should Have** | **RF07** | Gestão de Laudos Periciais | Integra a Polícia Científica ao fluxo através de anexação de laudos técnicos. |
| **Could Have** | **RF06** | Gestão de Inquéritos e Vinculação | Agrupa ocorrências com identificação automática de padrões criminais. |
| **Could Have** | **RF08** | Autenticação e Validação de Documentos | Portal público de consulta via chave/QR Code sem autenticação prévia. |
| **Could Have** | **RF09** | Medidas Protetivas e Restrições | Monitoramento de prazos judiciais e alertas de vencimento em 72h. |
| **Won't Have** | **RF10** | Comunicação Interagências | Canal de mensagens sigilosas entre departamentos (desenvolvido como extensão). |

---

