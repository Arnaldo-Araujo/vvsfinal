# 🎯 Planejamento Simples do Projeto — Rumo à Nota Máxima (VVS - IFRS)

> **Estudante:** Arnaldo Bezerra de Araujo Junior  
> **Professor:** Rodrigo Prestes Machado  
> **Disciplina:** Validação e Verificação de Sistemas (VVS) — IFRS  
> **Sistema Base:** **Biblioteca Guiar** (Gestão de Acervo, Empréstimos, Chat e Controle de Acesso RBAC)  
> **Stack Oficial:** **Java 21 + Quarkus + Maven**  
> **Agentes Selecionados (`.agents`):** `arquiteto` + `qa-tester` + `gerente`

---

## 1. Diagnóstico: Enunciado x Proposta Adaptada para Quarkus/Java

O sistema **Biblioteca Guiar** foi integralmente planejado e estruturado em **Java com Quarkus**, alinhando-se de forma direta à recomendação do [ENUNCIADO.md](file:///c:/Projetos/vvsfinal/docs/ENUNCIADO.md) (que sugere **Java** como linguagem principal por compatibilidade nativa com o ecossistema de verificação e validação utilizado na disciplina).

| Item da Etapa 1 | Definição Consolidada no Projeto | Status |
| :--- | :--- | :---: |
| **Sistema Escolhido** | **Biblioteca Guiar** — sistema web e API REST para gestão de acervo de livros, usuários, empréstimos/devoluções, chat interno e 3 níveis de acesso (*Leitor*, *Admin*, *Super Admin*), originado no projeto extensionista da Unitins (Igreja Metodista de Palmas). | ✅ Completo |
| **Linguagem Principal** | **Java (JDK 21)** | ✅ 100% Alinhado ao Enunciado |
| **Frameworks** | **Quarkus** (Quarkus REST / JAX-RS,Jakarta CDI, Hibernate ORM com Panache, Bean Validation e interface Web integrada) gerenciado via **Apache Maven**. | ✅ Completo |

---

## 2. Mapa dos Entregáveis Obrigatórios + Extras (Checklist da Nota 10)

Para garantir **100% da rubrica + pontuação extra** (considerando que a avaliação é feita exclusivamente sobre o repositório Git), o projeto terá a seguinte estrutura limpa e reproduzível:

```text
vvsfinal/
├── pom.xml                            # Build Maven com Quarkus, JUnit 5, Mockito, RestAssured, JaCoCo, PMD e Checkstyle
├── README.md                          # Instruções passo a passo para rodar o sistema e todos os testes com 1 comando
├── docs/
│   ├── ENUNCIADO.md                   # Enunciado oficial da disciplina
│   ├── ETAPA_1_DEFINICAO_PROJETO.md   # Definição do sistema Biblioteca Guiar em Quarkus/Java
│   ├── DOCUMENTACAO_VVS_IFRS.md       # Requisitos (RF/RNF), Casos de Uso, Arquitetura Quarkus e Regras de Negócio
│   ├── plano-de-teste.md              # [ENTREGÁVEL 1] Plano de Teste completo exigido no enunciado
│   └── relatorios/                    # Evidências salvas (relatórios PMD/Checkstyle, cobertura JaCoCo, Playwright e K6)
├── src/
│   ├── main/
│   │   ├── java/br/edu/ifrs/vvs/biblioteca/
│   │   │   ├── model/                 # Entidades e DTOs (Book, User, Loan, Message, Role)
│   │   │   ├── repository/            # Repositórios Panache / Persistência
│   │   │   ├── service/               # Regras de negócio (Estoque, Empréstimos, RBAC, Validação de CPF)
│   │   │   ├── resource/              # Endpoints REST Quarkus (/api/books, /api/loans, /api/users, /api/chats)
│   │   │   └── exception/             # Exceções de domínio e ExceptionMapper HTTP
│   │   └── resources/
│   │       ├── META-INF/resources/    # Interface Web (HTML/JS) do Biblioteca Guiar para os Testes de Sistema (E2E)
│   │       └── application.properties # Configuração do Quarkus e banco de dados (H2/SQLite)
│   └── test/
│       └── java/br/edu/ifrs/vvs/biblioteca/
│           ├── unit/                  # [ENTREGÁVEL 3] Testes Unitários (JUnit 5 + Mockito)
│           ├── component/             # [ENTREGÁVEL 4] Testes de Componente (QuarkusTest + RestAssured + Banco)
│           ├── system/                # [ENTREGÁVEL 5] Testes de Sistema E2E (Playwright / Selenium)
│           └── security/              # [BÔNUS] Testes de Segurança (OWASP RBAC, Injection, Exposição de Dados)
└── k6/
    └── load-test.js                   # [BÔNUS] Script de Teste de Carga com K6
```

---

## 3. Planejamento Simples por Etapa (O Que Fazer em Cada Item)

### Passo 1 — Plano de Teste (`docs/plano-de-teste.md`)
Documento objetivo contendo os **6 tópicos obrigatórios** do enunciado:
1. **Escopo:**
   - *Será testado:* Regras de negócio de estoque de livros, fluxo de solicitação/aprovação/devolução de empréstimos, controle de acesso baseado em papéis (`LEITOR`, `ADMIN`, `SUPER_ADMIN`), validação de CPF/entidades, endpoints REST do Quarkus e interface Web do usuário.
   - *Não será testado:* Internals do framework Quarkus/Netty, motor interno do banco de dados H2/SQLite e bibliotecas de terceiros da JVM.
2. **Estratégia de Teste:** Pirâmide completa em Java/Quarkus:
   - **Análise Estática:** PMD e Checkstyle via Maven.
   - **Teste Unitário:** JUnit 5 + Mockito + JaCoCo.
   - **Teste de Componente:** `@QuarkusTest` + RestAssured + Repositórios Panache.
   - **Teste de Sistema:** Playwright / Selenium WebDriver na interface Web servida pelo Quarkus.
   - **Extras:** Teste de Carga com K6 e Testes de Segurança automatizados (JUnit 5 + RestAssured).
3. **Critérios de Entrada e Saída:**
   - *Entrada:* Projeto compilando via `mvn test-compile` e banco de dados em memória inicializado com massa de teste limpa.
   - *Saída:* 0 violações críticas no PMD/Checkstyle, 100% dos testes automatizados passando e **cobertura de código JaCoCo $\ge 80\%$** nas classes de domínio e serviço.
4. **Riscos e Mitigação:**
   - *Condição de corrida (Race Condition) no empréstimo do último exemplar:* Mitigado com validação transacional no `LoanService` e validado pelo teste de carga com K6.
   - *Acoplamento com banco nos testes unitários:* Mitigado com injeção de dependências via CDI e isolamento com Mockito.
5. **Cronograma:** Dividido em 4 etapas sequenciais (Planejamento $\rightarrow$ Análise Estática e Testes Unitários $\rightarrow$ Testes de Componente e Sistema $\rightarrow$ Carga, Segurança e Relatórios Finais).
6. **Ambiente e Ferramentas:** Java 21, Quarkus 3.x, Maven 3.9+, JUnit 5, Mockito, JaCoCo, PMD, Checkstyle, RestAssured, Playwright/Selenium e K6.

---

### Passo 2 — Análise Estática (Integrada ao Build Maven)
Configurar os plugins de análise estática diretamente no `pom.xml` para que qualquer avaliador execute com um único comando:
- **Ferramentas:** **Apache Maven PMD Plugin** + **Apache Maven Checkstyle Plugin**.
- **Comando Reproduzível:**
  ```bash
  mvn pmd:pmd pmd:check checkstyle:check
  ```
- **Evidência Entregue:** Relatórios gerados automaticamente em `target/site/pmd.html` e `target/site/checkstyle.html`, com cópia versionada em `docs/relatorios/`.

---

### Passo 3 — Testes Unitários + Cobertura JaCoCo ($\ge 80\%$)
Testar as **classes de serviço e domínio (`BookService`, `LoanService`, `UserService`, `CpfValidator`)** de forma 100% isolada utilizando **JUnit 5 + Mockito**:

**5 Casos Unitários Essenciais (Biblioteca Guiar em Quarkus/Java):**
1. **`UT01` - Bloqueio por Estoque Zero:** Solicitar empréstimo no `LoanService` quando `book.getAvailableQuantity() == 0` deve lançar `BusinessException` ("Livro indisponível para empréstimo").
2. **`UT02` - Decremento e Incremento Atômico de Estoque:** Aprovar empréstimo reduz `availableQuantity` em exata `1` unidade; registrar devolução incrementa em `1` unidade (sem ultrapassar `totalQuantity`).
3. **`UT03` - Regra de RBAC (Bloqueio de Leitor):** Usuário com perfil `Role.LEITOR` tentando cadastrar/deletar livro ou aprovar empréstimo deve receber `UnauthorizedException` (HTTP 403).
4. **`UT04` - Promoção Exclusiva por Super Admin:** Apenas um usuário com `Role.SUPER_ADMIN` pode promover um `LEITOR` ao perfil `ADMIN`.
5. **`UT05` - Validação de CPF e Dados Obrigatórios:** Rejeitar cadastro de `User` com CPF inválido ou `Book` com título vazio / quantidade total menor ou igual a zero.

- **Cobertura de Código:** Plugin **JaCoCo** configurado no `pom.xml` (`mvn test jacoco:report`), gerando o relatório HTML em `target/site/jacoco/index.html` (e cópia em `docs/relatorios/jacoco/`).

---

### Passo 4 — Testes de Componente (`@QuarkusTest` + RestAssured)
Validar os componentes do sistema integrando **Resources REST + Services + Repositories + Banco de Dados de Teste**:

**4 Casos de Componente Essenciais:**
1. **`CT01` - CRUD Completo de Livros via API REST (`/api/books`):** `POST /api/books` como `ADMIN` $\rightarrow$ `GET /api/books` validando persistência JSON $\rightarrow$ `PUT /api/books/{id}` atualizando estoque.
2. **`CT02` - Ciclo Completo de Empréstimo (`/api/loans`):**
   - Leitor solicita empréstimo (`POST /api/loans` $\rightarrow$ status `PENDING`);
   - Admin aprova (`PUT /api/loans/{id}/approve` $\rightarrow$ status `APPROVED` e `availableQuantity` do livro cai em 1 no banco);
   - Admin registra devolução (`PUT /api/loans/{id}/return` $\rightarrow$ status `RETURNED` e `availableQuantity` sobe em 1).
3. **`CT03` - Consulta de Histórico por Usuário (`/api/loans/user/{userId}`):** Retornar exatamente os empréstimos vinculados ao leitor especificado.
4. **`CT04` - Módulo de Chat Interno (`/api/chats`):** Leitor envia mensagem (`POST /api/chats`), Admin responde e `GET /api/chats` retorna o histórico ordenado.

---

### Passo 5 — Testes de Sistema / E2E (Playwright ou Selenium no Quarkus Web)
Validar o software como um todo, do **ponto de vista do usuário final**, interagindo pelo navegador com a interface Web do **Biblioteca Guiar** servida pelo Quarkus:

**3 Fluxos de Sistema (E2E):**
1. **`ST01` - Jornada do Administrador (Cadastro no Acervo):** Admin acessa a tela web, preenche o formulário de novo livro (*"A Cabana"*, autor *"William P. Young"*, quantidade `2`), clica em salvar e vê o livro listado na tabela do acervo com 2 unidades disponíveis.
2. **`ST02` - Jornada do Leitor (Solicitação de Empréstimo):** Leitor seleciona o livro no catálogo web, clica em *"Solicitar Empréstimo"* e visualiza o registro com status *"PENDENTE"* na seção *"Meus Empréstimos"*.
3. **`ST03` - Jornada de Aprovação, Baixa de Estoque e Chat:** Admin clica em *"Aprovar"* no painel de empréstimos (a interface atualiza o estoque disponível de `2` para `1`), e o Leitor envia uma mensagem de confirmação pelo módulo de Chat na interface.

---

### Passo 6 — Pontuação Extra (Teste de Carga com K6 + Testes de Segurança)
Para garantir pontuação máxima com folga:

1. **⚡ Teste de Carga com K6 (`k6/load-test.js`):**
   - Simular **30 usuários virtuais (VUs)** simultâneos consultando `GET /api/books` e disparando solicitações `POST /api/loans` no servidor Quarkus.
   - **Critérios de Sucesso (Thresholds):** `http_req_duration: ['p(95)<300']` (95% das respostas abaixo de 300ms) e garantia de que o estoque disponível jamais fica negativo sob concorrência.
   - Relatório salvo em `docs/relatorios/k6-load-test-summary.json` / `.txt`.

2. **🔒 Testes de Segurança (`SecurityTest.java` + Relatório em `docs/relatorios/`):**
   - **`SEC01` - Quebra de Controle de Acesso (OWASP A01 - Broken Access Control):** Requisições REST com header/perfil de `LEITOR` tentando executar `DELETE /api/books/{id}`, `PUT /api/loans/{id}/approve` e `PUT /api/users/{id}/promote` devem ser bloqueadas com `HTTP 403 Forbidden`.
   - **`SEC02` - Injeção de Dados e XSS (OWASP A03 - Injection):** Envio de payloads `' OR '1'='1 --` na busca de livros e `<script>alert('xss')</script>` nas mensagens do chat, validando que o Hibernate/Panache usa *prepared statements* parametrizados e a API sanitiza/escapa tags maliciosas.
   - **`SEC03` - Exposição de Dados Sensíveis:** Verificar que o endpoint `GET /api/users` oculta hashes de senha e protege o CPF de outros usuários para perfis não administrativos.

---

## 4. Ordem de Execução Prática

| Etapa | Ação | Artefato no Repositório |
| :---: | :--- | :--- |
| **1** | Gerar o `docs/plano-de-teste.md` completo com todos os itens do enunciado | `docs/plano-de-teste.md` |
| **2** | Criar a aplicação **Biblioteca Guiar** em **Quarkus/Java** (`pom.xml` + domínio + API REST + UI Web) | `pom.xml` e `src/main/...` |
| **3** | Configurar e rodar **PMD + Checkstyle** via Maven e salvar relatórios | `docs/relatorios/analise-estatica.md` |
| **4** | Implementar os **Testes Unitários (JUnit 5 + Mockito)** e gerar cobertura **JaCoCo** | `src/test/.../unit/` e `docs/relatorios/jacoco/` |
| **5** | Implementar os **Testes de Componente (RestAssured)** e **Testes de Sistema (Playwright/Selenium)** | `src/test/.../component/` e `src/test/.../system/` |
| **6** | Implementar os **Testes de Segurança** e o **Teste de Carga (K6)** + `README.md` final | `src/test/.../security/`, `k6/load-test.js` e `README.md` |
