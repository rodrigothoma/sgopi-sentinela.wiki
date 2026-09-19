# 🤝 Guia de Contribuição e Git Flow — SGOPI Sentinela

Este guia define as diretrizes oficiais de desenvolvimento, fluxo de versionamento com **Git**, convenções de branch, padronização de commits (**Conventional Commits**), boas práticas de codificação em **Arquitetura Hexagonal** e critérios de aceitação em **Code Review** para a equipe do projeto **SGOPI Sentinela**.

---

## 🧭 Índice
1. [Visão Geral & Princípios](#1-visão-geral--princípios)
2. [Convenção de Mensagens de Commit](#2-convenção-de-mensagens-de-commit)
3. [Fluxo de Trabalho Passo a Passo](#3-fluxo-de-trabalho-passo-a-passo)
4. [Diretrizes de Pull Request (PR) ](#4-diretrizes-de-pull-request-pr)
5. [Boas Práticas na Arquitetura Hexagonal](#5-boas-práticas-na-arquitetura-hexagonal)
6. [Critérios de Aceitação & Definição de Pronto (DoD)](#6-critérios-de-aceitação--definição-de-pronto-dod)
7. [Diretrizes para Contribuições com IA e Agentes de Código](#7-diretrizes-para-contribuições-com-ia-e-agentes-de-código)

---

## 1. Visão Geral & Princípios

O projeto **SGOPI Sentinela** (*Sistema de Gestão de Ocorrências Policiais Integradas*) é desenvolvido na disciplina de **Resolução de Problemas IV (AL0343)** na **Unipampa - Campus Alegrete**. 

Para assegurar a integridade do código e a rastreabilidade exigida nas avaliações formativas e somativas dos Marcos 1, 2 e 3:
* **Nenhum código vai direto para a `main`.**
* **Todos os commits devem ser atômicos e autoexplicativos.**
* **Toda funcionalidade deve respeitar o isolamento do domínio (Ports & Adapters).**
* **Todo Pull Request deve ser validado e aprovado por pelo menos um colega de equipe.**

---

## 2. Convenção de Mensagens de Commit

Utilizamos o padrão **Conventional Commits** para padronizar o histórico do Git e facilitar a geração automática de changelogs.

### 📝 Formato Geral:
```text
<tipo>(<escopo>): <descrição no imperativo e em minúsculas>

[corpo opcional detalhando a motivação ou decisão técnica]

[rodapé opcional referenciando a issue ou requisito, ex: Ref #12, Closes #5]
```

### 🏷️ Tipos Aceitos:
| Tipo | Quando Utilizar | Exemplo |
| :--- | :--- | :--- |
| **`feat`** | Nova funcionalidade para o usuário/sistema | `feat(ocorrencia): adiciona validacao de integridade no upload de arquivos` |
| **`fix`** | Correção de um bug ou erro de validação | `fix(gps): implementa fallback de lista quando mapa falhar` |
| **`docs`** | Alterações em documentação ou diagramas UML | `docs(uml): atualiza diagrama de componentes executaveis` |
| **`refactor`**| Refatoração de código sem mudar comportamento | `refactor(domain): desacopla entidade Ocorrencia de adapters de saida` |
| **`style`** | Ajustes de formatação, lint, espaços em branco | `style(eslint): aplica padronizacao de formatacao nas interfaces de porta` |
| **`test`** | Inclusão ou ajuste de testes automatizados | `test(usecase): adiciona teste unitario para regra de despacho de viatura` |
| **`chore`** | Configurações de ambiente, dependências e build | `chore(deps): atualiza configuracao do driver de persistencia do banco` |

---

## 3. Fluxo de Trabalho Passo a Passo

### 1️⃣ Atualizar o repositório local
Sempre sincronize a branch de integração antes de criar uma nova ramificação:
```bash
git checkout dev
git pull origin dev
```

### 2️⃣ Criar e mudar para a sua branch de trabalho
```bash
git checkout -b sua-branch
```

### 3️⃣ Desenvolver e registrar commits atômicos
Faça commits graduais e bem descritos:
```bash
git status
git add src/application/usecases/RegistrarOcorrenciaUseCase.ts
git commit -m "feat(application): implementa logica de criacao de ocorrencia com status pendente"
```

### 4️⃣ Sincronizar com a `dev` antes de abrir o PR
Evite conflitos no GitHub atualizando sua branch local com a versão mais recente da `dev`:
```bash
git checkout dev
git pull origin dev
git checkout sua-branch
git merge dev
```
*Se houver conflitos, resolva-os localmente, teste o código e commite a resolução.*

### 5️⃣ Enviar a branch para o repositório remoto
```bash
git push -u origin sua-branch
```

### 6️⃣ Abrir o Pull Request no GitHub
Abra o PR da sua branch apontando **obrigatoriamente para a base `dev`**.

---

## 4. Diretrizes de Pull Request (PR)

### 📋 Template de Descrição do Pull Request:
```markdown
## 📌 Descrição da Alteração
Explique de forma concisa o que foi desenvolvido ou corrigido.

## 🎯 Requisitos Atendidos
- [x] RF01 - Gestão de Ocorrência Policial
- [x] RNF03 - Segurança e Auditoria (registro de logs imutáveis)

## 🧪 Como Testar?
1. Execute a aplicação localmente.
2. Acesse a rota de registro de ocorrência.
3. Tente salvar uma ocorrência sem anexar o tipo obrigatório e verifique a mensagem de erro.
4. Conclua o preenchimento e verifique o retorno do protocolo gerado com status "Aguardando Revisão".

## 📷 Screenshots / Evidências (Opcional)
[Inserir prints das telas ou testes executados com sucesso]

## 📋 Checklist do Autor
- [x] O código segue a arquitetura hexagonal (sem acoplamento de frameworks no core).
- [x] Os testes locais foram executados e passaram com sucesso.
- [x] Não há arquivos desnecessários no commit (respeita o `.gitignore`).

---

## 5. Boas Práticas na Arquitetura Hexagonal

1. **Camada de Domínio (`domain`):**
   * Não deve importar nenhuma biblioteca de persistência, controller HTTP ou framework.
   * Contém entidades, *Value Objects* e regras de negócio invariantes.
2. **Camada de Casos de Uso (`application`):**
   * Orquestra o fluxo de dados entre as portas de entrada e saída.
   * Interage apenas com **interfaces** (Portas), nunca com instâncias diretas de DAOs ou APIs externas.
3. **Camada de Adaptadores (`adapters`):**
   * **Inbound (Primários):** Controllers REST, Handlers de WebSocket, interfaces web.
   * **Outbound (Secundários):** Implementações de repositórios SQL/NoSQL, integração com serviços de mapas, geolocalização e envio de notificações.

---

## 6. Critérios de Aceitação & Definição de Pronto (DoD)

Uma tarefa ou requisito só é considerado **Pronto (*Done*)** quando:
1. ✅ O código correspondente estiver implementado conforme o Caso de Uso documentado.
2. ✅ Todas as validações e cenários de exceção do requisito forem tratados.
3. ✅ A branch estiver sincronizada com a `dev` e sem conflitos.
4. ✅ O PR tiver ao menos uma revisão formal aprovada no GitHub.
5. ✅ Os testes de unidade, integração e cobertura (`>= 80%`) passarem na esteira de CI.
6. ✅ O `import-linter` validar 100% dos contratos hexagonais (0 quebras).
7. ✅ O merge na branch `dev` for concluído com sucesso.

---

## 7. Diretrizes para Contribuições com IA e Agentes de Código

No ecossistema atual de desenvolvimento, integrantes utilizam assistentes de IA (Cursor, GitHub Copilot, Antigravity, Claude Code, etc.). Para certificar que o código gerado por qualquer IA obedeça à documentação oficial e aos princípios **SOLID** e **Clean Code**:

1. **Arquivos de Contexto no Repositório:**
   * Todo agente deve ser orientado através dos arquivos versionados na raiz do repositório:
     * [`AGENTS.md`](https://github.com/rodrigothoma/sgopi-sentinela/blob/main/AGENTS.md): Diretrizes canônicas para agentes autônomos.
     * [`.cursorrules`](https://github.com/rodrigothoma/sgopi-sentinela/blob/main/.cursorrules): Configuração de contexto para quem desenvolve no Cursor.
     * [`.github/copilot-instructions.md`](https://github.com/rodrigothoma/sgopi-sentinela/blob/main/.github/copilot-instructions.md): Regras consumidas pelo GitHub Copilot.

2. **Fluxo Canônico de Implementação (Passo a Passo):**
   * **1. Consultar o Diagrama:** Abra o diagrama de sequência correspondente em `docs/diagramas/sequencia/` para mapear os fluxos e assinaturas.
   * **2. Criar ou Ajustar as Portas:** Declare interfaces abstratas (`abc.ABC`) em `src/application/ports/` (Inbound para o caso de uso; Outbound para repositórios/serviços).
   * **3. Implementar a Regra de Negócio Pura:** Modele entidades e exceções em `src/domain/` como dataclasses puras (sem bibliotecas externas).
   * **4. Implementar o Caso de Uso:** Em `src/application/use_cases/`, orquestre o fluxo implementando a porta inbound com o método `executar(...)`.
   * **5. Implementar os Adaptadores:** Crie as rotas FastAPI em `src/adapters/inbound/` e os repositórios SQLAlchemy em `src/adapters/outbound/`.
   * **6. Conectar Dependências:** Registre as novas instâncias no Composition Root (`src/infrastructure/di.py`).

3. **Portões Automáticos de Validação Local:**
   * Antes de submeter commits gerados por IA, rode obrigatoriamente:
     ```bash
     cd backend
     PYTHONPATH=src uv run lint-imports --config pyproject.toml
     uv run pytest --cov
     cd ../frontend && npx tsc --noEmit && npm run build
     ```
   * A pipeline de **GitHub Actions** (`.github/workflows/ci.yml`) validará automaticamente esses requisitos em cada Pull Request, bloqueando merges que violem os contratos.

---
*Dúvidas sobre o fluxo de trabalho devem ser alinhadas com os colegas de equipe no início de cada ciclo.*