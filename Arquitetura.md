# 🏛️ Arquitetura e Padrões de Projeto — SGOPI Sentinela

## 1. Visão Geral da Arquitetura

O **SGOPI Sentinela** adota o padrão arquitetural **Hexagonal (*Ports and Adapters*)**. O objetivo central é isolar completamente as regras de negócio de domínio e os fluxos de casos de uso de qualquer dependência tecnológica externa (frameworks web, bancos de dados, bibliotecas de terceiros ou serviços externos).

---

## 2. Justificativa Arquitetural (Atendimento aos RNFs)

* **RNF01 (Desempenho e Tempo Real):** Permite acoplar *WebSockets* nos adaptadores de entrada para atualização do mapa tático sem refresh de página, além de mensageria assíncrona nas portas de saída para telemetria contínua de GPS.
* **RNF02 (Controle de Acesso):** As validações de papéis de usuário (Delegado, Perito, Agente) ficam protegidas nos casos de uso antes da execução de operações de domínio sensíveis.
* **RNF03 (Segurança e Auditoria):** Garante a imutabilidade de documentos oficiais e laudos por meio de portas dedicadas de auditoria que registram carimbos de data/hora de forma inalterável.
* **RNF04 (Tolerância a Falhas):** Falhas em serviços externos (ex: indisponibilidade de GPS ou servidor de mapas) são tratadas e absorvidas nos adaptadores secundários com rotinas de fallback (exibição em tabela e despacho manual) sem quebrar o núcleo da aplicação.
* **RNF05 (Manutenibilidade e Desacoplamento):** Separação estrita entre produtores e consumidores de dados, permitindo a evolução e substituição modular de módulos como o de comunicação interagências.

---

## 3. Divisão em Camadas e Módulos

### 3.1. Núcleo da Aplicação (Core)
* **Entidades (`domain/entities`):** Contêm o modelo de domínio puro e suas validações invariantes (`Ocorrencia`, `Viatura`, `LaudoPericial`, `AutoDeApreensao`, `MedidaProtetiva`, etc.).
* **Casos de Uso (`application/usecases`):** Orquestram o fluxo de execução das regras de negócio do sistema (UC01 a UC12).

### 3.2. Portas (*Ports*)
* **Portas de Entrada (`Driving / Inbound Ports`):** Interfaces que expõem as operações dos casos de uso para o mundo externo (`InterfaceRegistrarOcorrenciaPolicial`, `InterfaceDespacharViaturaTatica`, etc.).
* **Portas de Saída (`Driven / Outbound Ports`):** Interfaces que definem os contratos que o domínio exige para persistência e integrações externas (`RepositorioOcorrencia`, `InterfaceSinalGPS`, `InterfaceServicoMapas`, `InterfaceAssinaturaDigital`).

### 3.3. Adaptadores (*Adapters*)
* **Adaptadores Primários / Entrada (`adapters/inbound`):**
  * *Controllers REST / Web:* Recebem requisições HTTP e direcionam para os casos de uso.
  * *WebSockets:* Atualização em tempo real das posições das viaturas e alertas no painel tático.
* **Adaptadores Secundários / Saída (`adapters/outbound`):**
  * *DAOs / Repositórios:* Implementação da persistência de dados em banco relacional.
  * *Adaptador Geolocalização / Mapas:* Consumo de serviços de mapas externos e cálculo de distâncias em tempo real.
  * *Adaptador de Assinatura e Documentos:* Geração de PDFs com chave de validação pública e assinatura digital.