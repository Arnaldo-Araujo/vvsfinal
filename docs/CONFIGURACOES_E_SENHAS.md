# 🔐 Configurações, Variáveis de Ambiente e Senhas do Sistema — Biblioteca Guiar (Quarkus/Java)

> **Finalidade:** Este documento centraliza todas as credenciais, senhas padrão, configurações de banco de dados e parâmetros de autenticação do sistema **Biblioteca Guiar** para que o professor avaliador e as suítes automatizadas (**JUnit 5**, **RestAssured**, **Playwright/Selenium** e **K6**) possam reproduzir 100% dos cenários sem necessidade de configuração externa.

---

## 1. Credenciais e Senhas Padrão dos Usuários (Seed Inicial)

Ao iniciar a aplicação Quarkus (`mvn quarkus:dev` ou `mvn test`), o sistema cadastra automaticamente os seguintes usuários para validação dos três níveis de acesso (**RBAC**):

| ID | Perfil (`Role`) | Nome Completo | E-mail (Login) | Senha | CPF Válido | Header REST de Teste (`X-User-Role` / `X-User-Email`) |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | **`SUPER_ADMIN`** | Arnaldo Super Admin | `superadmin@guiar.org` | `Guiar@Super2026!` | `11144477735` | `X-User-Role: SUPER_ADMIN` |
| `2` | **`ADMIN`** | Bibliotecário Admin | `admin@guiar.org` | `Guiar@Admin2026!` | `52998224725` | `X-User-Role: ADMIN` |
| `3` | **`LEITOR`** | Maria Leitora | `leitor@guiar.org` | `Guiar@Leitor2026!` | `12345678909` | `X-User-Role: LEITOR` |
| `4` | **`LEITOR`** | João Membro | `joao@guiar.org` | `Guiar@Joao2026!` | `98765432100` | `X-User-Role: LEITOR` |

---

## 2. Credenciais do Banco de Dados e Segurança da Aplicação

As credenciais do banco de dados local (H2 / SQLite) e tokens da aplicação definidas em [config/application.properties](file:///c:/Projetos/vvsfinal/config/application.properties) e [.env.example](file:///c:/Projetos/vvsfinal/.env.example) são:

| Parâmetro | Propriedade Quarkus / Variável `.env` | Valor Configurado |
| :--- | :--- | :--- |
| **Tipo do Banco** | `quarkus.datasource.db-kind` | `h2` |
| **URL JDBC (Dev/Prod)** | `quarkus.datasource.jdbc.url` | `jdbc:h2:mem:biblioteca_guiar;DB_CLOSE_DELAY=-1` |
| **URL JDBC (Testes)** | `%test.quarkus.datasource.jdbc.url` | `jdbc:h2:mem:biblioteca_guiar_test;DB_CLOSE_DELAY=-1` |
| **Usuário do Banco** | `quarkus.datasource.username` (`DB_USER`) | `guiar_admin` |
| **Senha do Banco** | `quarkus.datasource.password` (`DB_PASSWORD`) | `Guiar@DbPass2026` |
| **Chave de Assinatura / Token** | `biblioteca.security.secret` (`APP_SECRET_KEY`) | `VVS-IFRS-Quarkus-SecretKey-2026-BibliotecaGuiar` |
| **Senha Mestre de Bootstrap** | `biblioteca.bootstrap.master-password` | `IFRS@VVS2026#Master` |

---

## 3. Portas e Endpoints de Acesso

| Ambiente | Porta HTTP | URL Base da Aplicação / UI Web | URL Base da API REST |
| :--- | :---: | :--- | :--- |
| **Desenvolvimento (`%dev`)** | `8080` | `http://localhost:8080` | `http://localhost:8080/api` |
| **Testes Automatizados (`%test`)** | `8081` | `http://localhost:8081` | `http://localhost:8081/api` |

### Endpoints REST Disponíveis:
- `POST /api/users/login` — Autenticação com `email` e `password` (retorna perfil e token de sessão).
- `GET /api/users` | `POST /api/users` | `PUT /api/users/{id}/promote` — Gestão de usuários e promoção de RBAC (`SUPER_ADMIN`).
- `GET /api/books` | `POST /api/books` | `PUT /api/books/{id}` | `DELETE /api/books/{id}` — Gestão do acervo de livros.
- `POST /api/loans` | `PUT /api/loans/{id}/approve` | `PUT /api/loans/{id}/return` | `GET /api/loans/user/{userId}` — Controle de empréstimos e devoluções.
- `GET /api/chats` | `POST /api/chats` — Módulo de mensagens internas entre leitores e administração.
