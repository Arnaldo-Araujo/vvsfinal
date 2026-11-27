# Etapa 1: Definição do Projeto - Validação e Verificação de Sistemas

**Estudante:** Arnaldo Bezerra de Araujo Junior  
**Professor:** Rodrigo Prestes Machado  
**Disciplina:** Validação e Verificação de Sistemas - IFRS  

---

### 1. Sistema Escolhido
**Nome do Sistema:** Biblioteca Guiar  
**Descrição:** O sistema é uma aplicação voltada para a gestão de uma biblioteca (originalmente idealizada para a Igreja Metodista de Palmas, no projeto Extensionista da Unitins). Ele tem como objetivo facilitar o controle do acervo de livros, o gerenciamento de usuários e o acompanhamento de empréstimos e devoluções. O sistema possui diferentes níveis de acesso (Leitor, Administrador e Super Administrador), permitindo que os administradores controlem o estoque, aprovem/rejeitem empréstimos e gerenciem os usuários, enquanto os leitores podem consultar o catálogo, solicitar empréstimos de obras disponíveis e se comunicar com a administração através de um sistema de chat integrado.

Este projeto apresenta funcionalidades variadas (CRUD de livros, fluxos de autorização, regras de negócio baseadas em controle de estoque e de níveis de acesso), tornando-o altamente viável e com complexidade adequada para a aplicação prática das técnicas de verificação e validação (análise estática, testes unitários, testes de componente, testes de sistema, carga e segurança) requisitadas pela disciplina.

### 2. Linguagem de Programação Utilizada
O sistema é desenvolvido utilizando a linguagem **Java (JDK 21)**.

### 3. Frameworks e Tecnologias Utilizadas
O sistema é construído sobre a seguinte stack tecnológica:
* **Quarkus:** Framework Java principal utilizado para a construção do backend RESTful (Quarkus REST / JAX-RS), interface web integrada e gerenciamento do ciclo de vida da aplicação.
* **Jakarta CDI (Quarkus ArC):** Framework utilizado para a injeção de dependências e gerenciamento de componentes e serviços de negócio (`@ApplicationScoped`, `@Inject`).
* **Hibernate ORM com Panache & H2/SQLite:** Camada de persistência relacional para armazenamento estruturado de livros, empréstimos, usuários e mensagens do chat.
* **Apache Maven:** Ferramenta de automação de build e gerenciamento de dependências, integrando o pipeline de verificação e validação (**JUnit 5**, **Mockito**, **JaCoCo**, **RestAssured**, **PMD**, **Checkstyle** e **Playwright/Selenium**).
