# 🧪 Plano de Teste — Biblioteca Guiar (Quarkus/Java)

> **Sistema:** Biblioteca Guiar  
> **Estudante:** Arnaldo Bezerra de Araujo Junior  
> **Professor:** Rodrigo Prestes Machado  
> **Disciplina:** Validação e Verificação de Sistemas (VVS) — IFRS  
> **Arquitetura:** Java 21 + Quarkus + Hibernate ORM Panache + Maven

---

## 1. Escopo do Teste

### 1.1. O que SERÁ testado (In-Scope)
1. **Regras de Negócio de Acervo e Estoque (`BookService`):**
   - Cadastro, atualização, listagem, busca e remoção de livros.
   - Bloqueio automático de empréstimo quando `availableQuantity == 0`.
   - Decremento atômico (`availableQuantity - 1`) na aprovação do empréstimo e incremento (`availableQuantity + 1`) na devolução, respeitando o teto `totalQuantity`.
2. **Ciclo de Vida de Empréstimos (`LoanService` / `LoanResource`):**
   - Solicitação de empréstimo (`PENDING`), aprovação (`APPROVED`), rejeição (`REJECTED`) e devolução (`RETURNED`).
   - Impedimento de dupla devolução do mesmo empréstimo.
3. **Controle de Acesso Baseado em Papéis — RBAC (`UserService` / Segurança):**
   - Restrições de perfil para `LEITOR`, `ADMIN` e `SUPER_ADMIN`.
   - Garantia de que apenas `ADMIN` e `SUPER_ADMIN` gerenciam livros e aprovam empréstimos.
   - Garantia de que apenas `SUPER_ADMIN` promove um usuário a `ADMIN`.
4. **Validação de Dados (`CpfValidator` / Bean Validation):**
   - Validação de formato e dígitos verificadores de CPF, campos obrigatórios e quantidades não-negativas.
5. **Comunicação Interna (`ChatService` / `ChatResource`):**
   - Envio, persistência, sanitização contra XSS e listagem cronológica de mensagens entre leitores e administração.
6. **Interface Web e Endpoints REST:**
   - Contratos JSON da API RESTful (`/api/books`, `/api/loans`, `/api/users`, `/api/chats`) e fluxos ponta a ponta (E2E) na interface Web.
7. **Requisitos Não Funcionais Extras (Carga e Segurança):**
   - Desempenho sob múltiplas requisições simultâneas (K6) e resistência a falhas de controle de acesso, injeção de dados e exposição de dados sensíveis.

### 1.2. O que NÃO será testado (Out-of-Scope)
- Funcionamento interno do motor do framework Quarkus (Vert.x / Netty / ArC CDI) e do banco H2/SQLite.
- Infraestrutura de rede externa ou provedores de hospedagem em nuvem.
- Aspectos puramente estéticos de CSS que não afetem a usabilidade ou visibilidade funcional dos elementos.

---

## 2. Estratégia de Teste

A estratégia adota a **Pirâmide de Testes** combinada com **Análise Estática** e **Testes Não Funcionais (Carga e Segurança)**:

| Nível / Técnica | Objetivo Principal | Ferramentas (Quarkus/Java) |
| :--- | :--- | :--- |
| **1. Análise Estática** | Detectar *code smells*, variáveis não utilizadas, complexidade ciclomática excessiva e violações de padrão antes da execução. | **PMD** e **Checkstyle** integrados ao `pom.xml` (Maven). |
| **2. Teste Unitário** | Validar métodos e regras de negócio das classes de serviço e domínio (`BookService`, `LoanService`, `UserService`, `CpfValidator`) de forma isolada. | **JUnit 5**, **Mockito** e **JaCoCo** (relatório de cobertura de código). |
| **3. Teste de Componente** | Validar a integração entre `Resource` (REST) + `Service` + `Repository` (Panache) + Banco de Dados H2 em memória. | **`@QuarkusTest`** e **RestAssured**. |
| **4. Teste de Sistema (E2E)** | Validar os fluxos completos do sistema a partir da interface Web na perspectiva do usuário final (Leitor e Admin). | **Playwright** (ou **Selenium WebDriver**). |
| **5. Teste de Carga (Extra)** | Avaliar tempo de resposta (`p95`) e consistência transacional do estoque sob acessos simultâneos. | **K6** (`k6/load-test.js`). |
| **6. Teste de Segurança (Extra)** | Testar tentativas de quebra de RBAC (Privilege Escalation), SQL/JPQL Injection, XSS no chat e vazamento de senhas/CPFs. | **JUnit 5 + RestAssured** (Suíte `SecurityTest`). |

---

## 3. Critérios de Entrada e Saída

### 3.1. Critérios de Entrada (Quando os testes começam)
- Ambiente Java 21 e Apache Maven configurados.
- Código-fonte compilando sem erros (`mvn test-compile`).
- Configurações e credenciais padrão de teste carregadas a partir de `application.properties` (seed inicial de `SUPER_ADMIN`, `ADMIN`, `LEITOR` e acervo básico).

### 3.2. Critérios de Saída (Quando os testes são considerados concluídos)
- **Análise Estática:** `0` violações críticas/bloqueantes no relatório do PMD e Checkstyle.
- **Testes Unitários:** 100% dos testes unitários passando e **cobertura de linhas/branches $\ge 80\%$** nas classes de negócio medida pelo **JaCoCo**.
- **Testes de Componente e Sistema:** 100% dos cenários de API REST (RestAssured) e E2E (Playwright/Selenium) aprovados sem regressões.
- **Testes Extras (Carga e Segurança):** Latência `p(95) < 300ms` com `0%` de erro inesperado no K6 e `100%` das tentativas de ataque bloqueadas nos testes de segurança.

---

## 4. Riscos e Mitigação

| ID | Risco Identificado | Impacto | Probabilidade | Estratégia de Mitigação |
| :---: | :--- | :---: | :---: | :--- |
| **R01** | **Condição de Corrida (Race Condition) no Estoque:** Dois leitores solicitarem/aprovarem simultaneamente o último exemplar (`availableQuantity == 1`), gerando estoque negativo. | Alto | Média | Uso de transações atômicas (`@Transactional`) e validação sincronizada no `LoanService`, verificado pelo teste de carga com K6. |
| **R02** | **Poluição de Estado entre Testes de Componente:** Um teste alterar o banco em memória e causar falha falso-positiva no teste seguinte. | Médio | Alta | Limpeza/reinicialização controlada da massa de dados antes de cada caso de teste (`@BeforeEach`). |
| **R03** | **Fragilidade em Seletores de UI nos Testes de Sistema (E2E):** Mudanças visuais quebrarem testes automatizados de navegador. | Médio | Média | Utilização de atributos `id` e `data-testid` dedicados e estáveis nos elementos HTML da interface Web do Quarkus. |
| **R04** | **Contorno de Controle de Acesso (RBAC) via API:** Usuário `LEITOR` chamar diretamente endpoints administrativos fora da interface gráfica. | Alto | Média | Validação obrigatória do perfil (`Role`) diretamente na camada de serviço/recurso do Quarkus e bateria dedicada em `SecurityTest`. |

---

## 5. Cronograma das Atividades

| Fase | Atividade | Entregável no Repositório | Status |
| :---: | :--- | :--- | :---: |
| **Etapa 1** | Definição do sistema **Biblioteca Guiar**, linguagem Java e framework Quarkus | `docs/ETAPA_1_DEFINICAO_PROJETO.md` e `.odt` | ✅ Concluído |
| **Etapa 2.1** | Elaboração do Plano de Teste, Documentação de Arquitetura e Credenciais | `docs/plano-de-teste.md` e `docs/CONFIGURACOES_E_SENHAS.md` | ✅ Concluído |
| **Etapa 2.2** | Configuração do projeto Quarkus/Maven e Análise Estática (PMD / Checkstyle) | `pom.xml` e `docs/relatorios/` | 🔄 Planejado |
| **Etapa 2.3** | Implementação dos Testes Unitários (JUnit 5 + Mockito) e Cobertura (JaCoCo) | `src/test/.../unit/` e relatório JaCoCo | 🔄 Planejado |
| **Etapa 2.4** | Implementação dos Testes de Componente (RestAssured) e Sistema (Playwright/Selenium) | `src/test/.../component/` e `src/test/.../system/` | 🔄 Planejado |
| **Etapa 2.5** | Implementação dos Testes Extras de Carga (K6) e Segurança (OWASP) | `k6/load-test.js`, `src/test/.../security/` e `docs/relatorios/` | 🔄 Planejado |

---

## 6. Ambiente e Ferramentas Utilizadas

| Categoria | Ferramenta / Tecnologia | Versão Referência | Finalidade no Projeto |
| :--- | :--- | :--- | :--- |
| **Linguagem** | Java (OpenJDK) | 21 LTS | Linguagem base do sistema e das suítes de teste. |
| **Framework Backend & Web** | Quarkus (`quarkus-rest-jackson`, `quarkus-hibernate-orm-panache`) | 3.15.x | API REST, injeção CDI, persistência transacional e servidor Web. |
| **Banco de Dados** | H2 Database / SQLite | 2.2.x | Banco relacional em memória/arquivo para execução rápida e reproduzível. |
| **Automação de Build** | Apache Maven | 3.9+ | Gerenciamento de dependências, build e execução unificada dos relatórios. |
| **Análise Estática** | Maven PMD Plugin & Checkstyle Plugin | 3.21+ / 3.3+ | Verificação estática de qualidade, padrões e possíveis defeitos no código Java. |
| **Testes Unitários & Mocks** | JUnit 5 (Jupiter) + Mockito | 5.10+ / 5.11+ | Testes unitários isolados das regras de negócio do domínio. |
| **Cobertura de Código** | JaCoCo Maven Plugin | 0.8.12 | Medição e geração de relatório HTML/XML de cobertura de código. |
| **Testes de Componente** | RestAssured + `@QuarkusTest` | 5.4+ | Testes de integração dos endpoints REST com a camada de persistência. |
| **Testes de Sistema (E2E)** | Playwright for Java / Selenium WebDriver | 1.45+ / 4.21+ | Testes automatizados de ponta a ponta no navegador. |
| **Teste de Carga (Extra)** | Grafana K6 | 0.50+ | Simulação de usuários concorrentes e avaliação de latência/throughput. |
| **Teste de Segurança (Extra)** | JUnit 5 + RestAssured Security Suite | 5.10+ | Verificação automatizada de RBAC, SQLi/XSS e proteção de dados sensíveis. |
