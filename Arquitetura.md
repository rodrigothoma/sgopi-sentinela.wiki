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
  * *DAOs / Repositórios:* Implementação da persistência de dados em banco relacional (PostgreSQL).
  * *Adaptador Geolocalização / Mapas:* Consumo de serviços de mapas externos (OpenStreetMap/Leaflet) e cálculo de distâncias em tempo real.
  * *Adaptador de Assinatura e Documentos:* Geração de PDFs com chave de validação pública e assinatura digital.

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

Esquema físico do banco de dados relacional (PostgreSQL), detalhando tabelas, colunas, tipos, chaves primárias e estrangeiras:

![Mapeamento Relacional](images/mapeamento-relacional.png)
