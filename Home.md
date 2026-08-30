# 🛡️ SGOPI Sentinela — Wiki Oficial

Seja bem-vindo à documentação técnica e de engenharia do **SGOPI Sentinela** (*Sistema de Gestão de Ocorrências Policiais Integradas*).

Este projeto e sua arquitetura foram concebidos e modelados inicialmente na disciplina de **Análise e Projeto de Software (AL0332)**. Na disciplina atual de **Resolução de Problemas IV (AL0343)** do curso de **Engenharia de Software da Universidade Federal do Pampa (Unipampa - Campus Alegrete)**, a equipe realizou a refatoração completa da documentação técnica, modelagem UML e planejamento do MVP para guiar o ciclo de desenvolvimento e implementação do software.

---

## 📌 Visão Geral do Sistema

O **SGOPI Sentinela** tem como propósito centralizar, padronizar e otimizar o fluxo operacional de segurança pública.

A solução contempla desde o registro circunstanciado de ocorrências e despacho tático de viaturas em tempo real até a inteligência criminal preditiva por meio de manchas criminais georreferenciadas e cadeia de custódia de evidências.

---

## 🧭 Mapa da Documentação (Navegação Rápida)

| Seção | Descrição |
| :--- | :--- |
| [📋 Requisitos do Sistema](Requisitos-do-Sistema) | Especificação detalhada dos Requisitos Funcionais (RF01 a RF10) e Não Funcionais (RNF01 a RNF05). |
| [🎯 Planejamento do MVP](Planejamento-MVP) | Estratégia de priorização de requisitos (Matriz MoSCoW) e fluxo da 1ª iteração. |
| [🏛️ Arquitetura](Arquitetura) | Detalhamento da Arquitetura Hexagonal (*Ports & Adapters*), Diagrama de Pacotes, Componentes e Implantação. |
| [📊 Modelagem UML](Modelagem-UML) | Especificação detalhada de Casos de Uso, Diagramas de Sequência Refatorados, Classes de Domínio e Componentes. |
| [🛠️ Guia de Instalação & Setup](Guia-de-Instalacao) | Instruções para configuração do ambiente local, dependências, variáveis de ambiente e execução. |
| [🤝 Guia de Contribuição & Git Flow](Guia-de-Contribuicao) | Padrões de branch, convenções de commits (*Conventional Commits*) e fluxo de Pull Requests. |

---

## ⚙️ Arquitetura do Software

O sistema adota a **Arquitetura Hexagonal (Ports & Adapters)** com foco em alto desacoplamento, testabilidade e manutenibilidade das regras de negócio:

* **Domínio e Casos de Uso (Core):** Regras de negócio puras (Registro de Ocorrências, Despacho, Laudos, Inquéritos e Medidas Protetivas).
* **Portas de Entrada & Adaptadores Primários:** Interfaces Web, APIs REST e endpoints WebSocket para atualizações reativas do painel tático.
* **Portas de Saída & Adaptadores Secundários:** Repositórios de persistência (SGBD), integração com serviços de mapas, geolocalização de viaturas (GPS), mensageria assíncrona e gerador de documentos com assinatura digital.

---

## 👥 Equipe de Desenvolvimento

* **Fade Hassan Husein Kanaan**
* **Gabriel Ortiz**
* **Gustavo Fernandes dos Anjos**
* **Mateus Estivalet Valau**
* **Matheus Cabral**
* **Rodrigo Thoma da Silva**

### 🎓 Corpo Docente / Orientação
* **Prof. Dr. Fabio Paulo Basso**
* **Prof. Dr. Gilleanes Thorwald Araujo Guedes**
