# 🏛️ Arquitetura e Padrões de Projeto — SGOPI Sentinela

## 1. Visão Geral da Arquitetura

O **SGOPI Sentinela** adota o padrão arquitetural **Hexagonal (*Ports and Adapters*)**, concebido para isolar completamente as regras de negócio de domínio e os fluxos de casos de uso de qualquer dependência tecnológica externa (frameworks web, bancos de dados, bibliotecas de terceiros ou serviços externos).

---

## 2. Justificativa Arquitetural (Atendimento aos RNFs)

* **RNF01 (Desempenho e Tempo Real):** Permite acoplar *WebSockets* nos adaptadores de entrada para atualização do mapa tático sem *refresh* de página, além de mensageria assíncrona nas portas de saída para telemetria contínua de GPS das viaturas.
* **RNF02 (Controle de Acesso):** As validações de papéis de usuário (Delegado, Perito, Agente, Operador) ficam protegidas nas portas e orquestradas nos casos de uso antes da execução de operações de domínio sensíveis.
* **RNF03 (Segurança e Auditoria):** Garante a imutabilidade de documentos oficiais e laudos por meio de portas dedicadas de auditoria que registram carimbos de data/hora de forma inalterável.
* **RNF04 (Tolerância a Falhas):** Falhas em serviços externos (ex: indisponibilidade de GPS ou servidor de mapas) são tratadas e absorvidas nos adaptadores secundários com rotinas de *fallback* (exibição em tabela e despacho manual) sem quebrar o núcleo da aplicação.
* **RNF05 (Manutenibilidade e Desacoplamento):** Separação estrita entre produtores e consumidores de dados, permitindo a evolução e substituição modular de módulos como o de comunicação interagências.

---

## 3. Diagrama de Pacotes (Arquitetura Hexagonal)

O Diagrama de Pacotes abaixo formaliza a organização estrutural do código-fonte em camadas concêntricas:

![Diagrama de Pacotes](images/diagrama-pacotes-arquitetura-hexagonal.png)

---

## 4. Divisão em Camadas e Módulos

### 4.1. Núcleo da Aplicação (Core)
* **Entidades (`domain/entities`):** Contêm o modelo de domínio puro e suas validações invariantes (`Ocorrencia`, `Viatura`, `LaudoPericial`, `AutoDeApreensao`, `MedidaProtetiva`, etc.).
* **Casos de Uso (`application/usecases`):** Orquestram o fluxo de execução das regras de negócio do sistema (UC01 a UC12).

### 4.2. Portas (*Ports*)
* **Portas de Entrada (`Driving / Inbound Ports`):** Interfaces que expõem as operações dos casos de uso para o mundo externo (`InterfaceRegistrarOcorrenciaPolicial`, `InterfaceDespacharViaturaTatica`, etc.).
* **Portas de Saída (`Driven / Outbound Ports`):** Interfaces que definem os contratos que o domínio exige para persistência e integrações externas (`RepositorioOcorrencia`, `InterfaceSinalGPS`, `InterfaceServicoMapas`, `InterfaceAssinaturaDigital`).

### 4.3. Adaptadores (*Adapters*)
* **Adaptadores Primários / Entrada (`adapters/inbound`):**
  * *Controllers REST / Web:* Recebem requisições HTTP e direcionam para os casos de uso.
  * *WebSockets:* Atualização reativa em tempo real das posições das viaturas e alertas no painel tático.
* **Adaptadores Secundários / Saída (`adapters/outbound`):**
  * *DAOs / Repositórios:* Implementação da persistência de dados em banco relacional (PostgreSQL via SQLAlchemy 2.0 async).
  * *Adaptador Geolocalização / Mapas:* Consumo de serviços de mapas externos (OpenStreetMap/Leaflet) e cálculo de distâncias em tempo real.
  * *Adaptador de Assinatura e Documentos:* Geração de PDFs com chave de validação pública e assinatura digital.

### 4.4. Stack Tecnológica e Ferramentas

* **Linguagem e Framework Base (Backend):** **Python** aliado ao **FastAPI** para criação das APIs e gerenciamento das conexões WebSocket.
* **Gestão de Dependências e Execução:** **uv** para instalação rápida e padronização do ambiente de desenvolvimento.
* **Persistência de Dados:** **PostgreSQL 16** como banco de dados relacional, utilizando **SQLAlchemy 2.0 (async)** para mapeamento objeto-relacional e **Alembic** para versionamento de migrações de esquema.
* **Interface Gráfica (Frontend):** **JavaScript/TypeScript** com **React** e **Vite**.
  * *Painel Tático:* Renderização e interação com o mapa utilizando a biblioteca **Leaflet**, conectada aos tiles do **OpenStreetMap**.
  * *Comunicação em Tempo Real:* **WebSockets nativos do FastAPI** para atualização reativa das viaturas e ordens de serviço sem recarregamento de página.

---

## 5. Diagramas de Componentes

### 5.1. Versão Executável (Build & Deploy)
Estrutura de empacotamento, bibliotecas, contêineres e artefatos de compilação necessários para execução:

![Diagrama de Componentes - Versão Executável](images/diagrama-componentes-versao-executavel.png)

### 5.2. Módulos Lógicos (Arquitetura Hexagonal)
Estruturado dentro do diagrama de pacotes, refletindo os componentes de software e suas interfaces de portas e adaptadores:

![Diagrama de Componentes - Módulos Hexagonal](images/diagrama-componentes-modulos-hexagonal.png)

---

## 6. Diagrama de Implantação e Topologia Física

Mapeamento da distribuição de servidores, nós de mensageria, banco de dados e dispositivos clientes:

![Diagrama de Implantação](images/diagrama-implantacao-arquitetura-hexagonal.png)

---

## 7. Mapeamento Relacional e Esquema de Banco de Dados

O diagrama abaixo representa a **modelagem conceitual relacional** elaborada originalmente na disciplina de Análise e Projeto de Software (APS), cobrindo o ecossistema policial corporativo completo (~28 tabelas):

![Mapeamento Relacional](images/mapeamento-relacional.png)

### 7.1 Esquema Físico do MVP (PostgreSQL 16 / SQLAlchemy 2.0 async)

Para o software executável implementado, o esquema físico é consolidado em **11 tabelas relacionais**:
1. `usuarios` — Operadores do sistema com RBAC (`AGENTE`, `DELEGADO`, `OPERADOR_CENTRAL`) via Single Table Inheritance.
2. `ocorrencias` — Registro central com UUIDv4, protocolo oficial `SGOPI-AAAA-NNNNNN`, hash SHA-256 e lock otimista (`versao`).
3. `envolvidos` — Vítimas, testemunhas e suspeitos vinculados univocamente à ocorrência.
4. `tipificacoes_penais` — Artigos da legislação penal associados à ocorrência.
5. `historico_status_ocorrencia` — Rastreabilidade temporal em tabela *append-only* (sem `UPDATE`/`DELETE`).
6. `evidencias_digitais` — Arquivos anexados com hash SHA-256 e chave no armazenamento.
7. `registros_auditoria` — Trilha de auditoria imutável (RNF03) de operações sensíveis.
8. `sequencias_protocolo` — Controle de concorrência atômico para numeração sequencial anual.
9. `viaturas` — Frota tática monitorada com coordenadas GPS e situação operacional.
10. `ordens_despacho` — Despacho formal de viaturas (`OD-AAAA-NNNNNN`) com rastreamento de operador.
11. `sequencias_ordem_despacho` — Gerador sequencial atômico para ordens de despacho por ano.
