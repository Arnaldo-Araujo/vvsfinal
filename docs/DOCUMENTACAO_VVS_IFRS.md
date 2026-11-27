# 📖 Documentação do Projeto: Biblioteca Guiar (VVS - IFRS)

Bem-vindo à documentação do sistema **Biblioteca Guiar**.

> [!IMPORTANT]
> **Contexto Acadêmico**
> Este documento foi elaborado por **Arnaldo Bezerra de Araujo Junior** para a disciplina de **Validação e Verificação de Sistemas (VVS)** do **IFRS**, ministrada pelo professor **Rodrigo Prestes Machado**. O objetivo é apresentar os requisitos, a arquitetura em **Java com Quarkus** e o status de implementação do sistema, servindo de base para as atividades de verificação, validação e testes.

A documentação está estruturada para fornecer uma visão abrangente do sistema, desde as regras de negócio até as decisões técnicas e a estratégia de testes.

---

## 🗺️ Estrutura do Documento

1. **Requisitos do Produto e Casos de Uso:** O que estamos construindo? Visão geral do negócio, Requisitos Funcionais (RF), Requisitos Não Funcionais (RNF) e principais casos de uso.
2. **Arquitetura e Especificação Técnica (Quarkus/Java):** Como a aplicação está estruturada em camadas (`model`, `repository`, `service`, `resource`), endpoints REST e modelo de dados relacional.
3. **Implementação e Histórico (Agile):** Qual o status atual do desenvolvimento? Resumo das funcionalidades implementadas e foco de VVS.
4. **Funcionalidades e Regras de Negócio:** Detalhamento das regras específicas de empréstimos, níveis de acesso (`LEITOR`, `ADMIN`, `SUPER_ADMIN`) e comunicação interna.

---

# 📋 1. Requisitos de Produto e Casos de Uso

> **Sistema de gestão de biblioteca e controle de empréstimos em Quarkus/Java.**
> Controle de acervo, usuários, empréstimos e comunicação interna para a Igreja Metodista de Palmas (adaptado em Java com Quarkus como objeto de estudo para VVS).

## 🗂️ Informações do Produto

| Campo | Valor |
|---|---|
| **Nome** | Biblioteca Guiar |
| **Plataforma** | Web & API RESTful (Java 21 com Quarkus) |
| **Persistência** | Hibernate ORM com Panache (H2 / SQLite) |
| **Público-alvo** | Administradores da biblioteca e leitores/membros |
| **Modelo** | Gestão de acervo com níveis de acesso (Leitor, Admin, Super Admin) |
| **Stack de Produção e VVS** | Java 21 · Quarkus · Maven · JUnit 5 · Mockito · RestAssured · JaCoCo · PMD/Checkstyle · Playwright · K6 |

---

## 🛠️ Requisitos Funcionais (RF)

Os requisitos funcionais descrevem **o que** o sistema deve fazer.

- **RF01 - Gestão de Autenticação e Usuários:** Cadastro, autenticação e consulta de usuários com perfis de acesso (`LEITOR`, `ADMIN`, `SUPER_ADMIN`).
- **RF02 - Gestão de Acervo (Livros):** Cadastro, edição, listagem, busca e remoção de livros disponíveis na biblioteca.
- **RF03 - Controle de Empréstimos:** Solicitação de retirada de livros, aprovação/rejeição por administrador, definição de prazos de devolução e baixa (devolução) de livros emprestados.
- **RF04 - Histórico de Empréstimos:** Consulta do histórico de livros emprestados filtrada por usuário.
- **RF05 - Chat/Comunicação:** Sistema de mensagens interno para comunicação entre leitores e administradores (ex: dúvidas, solicitação de renovação).
- **RF06 - Gestão de Perfil:** Atualização de dados cadastrais do usuário.
- **RF07 - Operações Administrativas (Admin):** Funcionalidades restritas a administradores para gerenciar o acervo e aprovar/rejeitar empréstimos.
- **RF08 - Governança de Perfis (Super Admin):** Permissão exclusiva do Super Admin para promover outros usuários ao perfil de Administrador.

---

## ⚙️ Requisitos Não Funcionais (RNF)

- **RNF01 - Injeção de Dependências e Modularidade:** Utilização do Jakarta CDI (`@ApplicationScoped`, `@Inject`) no Quarkus para desacoplar regras de negócio (`Service`) da infraestrutura (`Repository` e `Resource`).
- **RNF02 - Tratamento de Erros:** Exceções de domínio mapeadas via `ExceptionMapper` no Quarkus REST, retornando códigos HTTP semânticos (`400 Bad Request`, `403 Forbidden`, `404 Not Found`, `409 Conflict`) e mensagens padronizadas em JSON.
- **RNF03 - Persistência Transacional:** Operações de aprovação e devolução de empréstimos executadas de forma atômica (`@Transactional`) via Hibernate ORM com Panache.
- **RNF04 - Qualidade e Análise Estática:** Código validado automaticamente via **PMD** e **Checkstyle** integrados ao build do Maven (`pom.xml`).
- **RNF05 - Segurança e Controle de Acesso (RBAC):** Validação rigorosa de perfil nos serviços e endpoints REST para impedir que leitores executem ações administrativas.
- **RNF06 - Validação de Dados:** Validação algorítmica e de formato de CPF (`CpfValidator`) e Bean Validation nas entidades e DTOs.

---

## 🧑‍💻 Principais Casos de Uso (UC)

### UC01 - Realizar Empréstimo de Livro
1. Usuário (`LEITOR`) consulta o catálogo de livros e seleciona um livro com estoque disponível (`availableQuantity > 0`).
2. Solicita o empréstimo do livro através da interface Web ou endpoint `POST /api/loans`.
3. O sistema cria um registro de empréstimo (`Loan`) com status `PENDING`.
4. Um `ADMIN` aprova o empréstimo (`PUT /api/loans/{id}/approve`), decrementando em 1 unidade o estoque disponível do livro e definindo a data limite de devolução.

### UC02 - Cadastrar Novo Livro (Admin)
1. Administrador acessa o módulo de gestão do acervo.
2. Preenche os dados do livro (título, autor, descrição, quantidade total) e envia a requisição (`POST /api/books`).
3. O sistema valida o perfil `ADMIN`, persiste a entidade `Book` no banco de dados via Panache e disponibiliza o livro no catálogo.

### UC03 - Comunicação via Chat
1. Leitor acessa a seção de Chat na interface Web.
2. Envia uma mensagem (`POST /api/chats`) para a administração.
3. O administrador visualiza a mensagem e envia a resposta, mantendo o histórico ordenado cronologicamente (`GET /api/chats`).

---

# 📘 2. Arquitetura e Especificação Técnica (Quarkus/Java)

A aplicação segue uma arquitetura em camadas limpa no ecossistema **Quarkus**, separando claramente a lógica de negócio, os endpoints HTTP/Web e a camada de persistência.

## 1. Estrutura de Pacotes (`src/main/java/br/edu/ifrs/vvs/biblioteca/`)

- `model/`: Entidades de domínio e enums (`Book.java`, `User.java`, `Loan.java`, `ChatMessage.java`, `Role.java`, `LoanStatus.java`).
- `repository/`: Classes de acesso a dados utilizando Panache (`BookRepository.java`, `UserRepository.java`, `LoanRepository.java`, `ChatMessageRepository.java`).
- `service/`: Classes de regras de negócio e validações (`BookService.java`, `LoanService.java`, `UserService.java`, `ChatService.java`, `CpfValidator.java`).
- `resource/`: Endpoints REST Quarkus JAX-RS (`BookResource.java`, `LoanResource.java`, `UserResource.java`, `ChatResource.java`).
- `exception/`: Exceções de negócio (`BusinessException.java`, `UnauthorizedException.java`, `ResourceNotFoundException.java`) e mapeador HTTP (`GlobalExceptionMapper.java`).

## 2. Endpoints REST Principais

- **Usuários (`/api/users`):** Cadastro, listagem, autenticação e promoção de perfil (`PUT /api/users/{id}/promote`).
- **Acervo de Livros (`/api/books`):** Listagem, busca por termo, cadastro (`POST`), atualização (`PUT`) e exclusão (`DELETE`).
- **Empréstimos (`/api/loans`):** Solicitação (`POST`), aprovação (`PUT /{id}/approve`), rejeição (`PUT /{id}/reject`), devolução (`PUT /{id}/return`) e histórico por usuário (`GET /user/{userId}`).
- **Chat (`/api/chats`):** Envio (`POST`) e listagem de mensagens (`GET`).
- **Interface Web (`/`):** Página HTML/JS servida pelo Quarkus em `src/main/resources/META-INF/resources/index.html` para interação do usuário final e execução dos Testes de Sistema (E2E).

## 3. Modelo de Dados (Entidade `Book`)

```json
{
  "id": 1,
  "title": "A Cabana",
  "author": "William P. Young",
  "description": "Uma jornada espiritual...",
  "totalQuantity": 5,
  "availableQuantity": 3,
  "createdAt": "2026-11-27T14:00:00Z"
}
```

---

# ⚙️ 3. Implementação e Histórico (Agile)

## 📈 Resumo do Projeto

- **Fase Atual:** Adaptação e Validação Completa em **Quarkus/Java** para VVS.
- **Funcionalidades do Escopo:**
  - Gestão de Usuários e Autenticação com validação de CPF.
  - CRUD completo de Livros no Acervo.
  - Fluxo completo de Empréstimos (Solicitação, Aprovação, Rejeição e Devolução).
  - Controle de Acesso Baseado em Roles (`LEITOR`, `ADMIN`, `SUPER_ADMIN`).
  - Comunicação interna via Chat.
- **Foco para Verificação e Validação (VVS):**
  - Análise estática automatizada com **PMD** e **Checkstyle** no Maven.
  - Testes unitários de limite de estoque, validação de CPF e RBAC com **JUnit 5 + Mockito + JaCoCo**.
  - Testes de componente da API e persistência com **RestAssured + `@QuarkusTest`**.
  - Testes de sistema (E2E) na interface Web com **Playwright / Selenium**.
  - Testes extras de carga (**K6**) e segurança (**OWASP RBAC / Injection**).

---

# 🎮 4. Funcionalidades e Regras de Negócio Específicas (Oráculos de Teste)

Para a disciplina de **Validação e Verificação de Sistemas**, os seguintes comportamentos constituem os oráculos principais de teste:

## 🛡️ Regras de Empréstimo e Estoque
- **Bloqueio por Indisponibilidade:** O sistema **não** deve permitir a solicitação ou aprovação de um empréstimo se `availableQuantity` de um `Book` for igual a `0` (lançando `BusinessException` / HTTP 400 ou 409).
- **Atualização Atômica:** Quando um empréstimo é `APPROVED`, a quantidade disponível (`availableQuantity`) do livro deve ser decrementada em exata `1` unidade. Quando `RETURNED`, deve ser incrementada em `1` unidade, nunca ultrapassando `totalQuantity`.
- **Prevenção de Dupla Devolução:** Um empréstimo já devolvido (`RETURNED`) não pode ser devolvido novamente para inflar artificialmente o estoque.

## 🔒 Controle de Acesso (RBAC)
O sistema gerencia três níveis de acesso no enum `Role` associado a `User`:
1. **`LEITOR`:** Consulta o acervo, solicita empréstimos, visualiza seu próprio histórico e envia mensagens no chat.
2. **`ADMIN`:** Pode adicionar, editar e remover livros, além de aprovar, rejeitar e registrar devolução de empréstimos de qualquer usuário.
3. **`SUPER_ADMIN`:** Possui todas as permissões de `ADMIN`, mais a permissão exclusiva de promover um `LEITOR` para `ADMIN`.
