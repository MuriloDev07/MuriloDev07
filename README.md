# Olá! Sou o Murilo Costa 👋

🎓 **Estudante de Ciência da Computação (UEPB) | 💻 Desenvolvedor Back-end**

Sou apaixonado por resolver problemas lógicos e construir soluções de software estruturadas, eficientes e escaláveis. Atualmente no 2º período de Computação na UEPB, tenho focado meus estudos e projetos pessoais no ecossistema **Python** e **C** (além de integrações com **Java/Spring Boot**), com ênfase em **arquitetura de APIs REST e microsserviços**, desenvolvimento em ambiente **Linux (Fedora)**, otimização de leitura de dados com **Redis (Cache-Aside)**, observabilidade, documentação **OpenAPI/Swagger**, **esteiras de CI/CD (GitHub Actions)**, **conteinerização (Docker)**, **bancos de dados relacionais (PostgreSQL)** e boas práticas de engenharia (testes integrados via Pytest, **Application Factory**, arquitetura em camadas e modularização). 🧠⚡

🎯 Estou ativamente em busca de uma oportunidade de **estágio em desenvolvimento de software**, bem como engajamento em **projetos na universidade**, onde eu possa gerar impacto prático, aplicar meus conhecimentos em arquitetura de dados e evoluir tecnicamente junto a equipes experientes! 🚀

### 🛠️ Tecnologias e Ferramentas

| Linguagens & Frameworks / Bancos de Dados | Infraestrutura, DevOps & Versionamento |
| :---: | :---: |
| **Linguagens & Frameworks**<br><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=py,c,fastapi,flask&theme=light" alt="Linguagens e Frameworks" /></a> | **Infraestrutura & DevOps**<br><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=docker,linux,bash&theme=light" alt="Infraestrutura e DevOps" /></a> |
| **Bancos de Dados & Cache**<br><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=postgres,redis,sqlite&theme=light" alt="Bancos de Dados e Cache" /></a> | **Ferramentas & Versionamento**<br><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=git,github,vscode&theme=light" alt="Ferramentas e Versionamento" /></a> |

> 💡 **Foco principal:** Arquitetura de APIs RESTful e Microsserviços, Cache-Aside (Redis), Observabilidade (Logs ISO 8601), Documentação OpenAPI (Swagger), POO, Estruturas de Dados, modelagem relacional (PostgreSQL), Docker, CI/CD e testes automatizados (Pytest).

### 🚀 Projetos em Destaque

*   🚀 **[Rapadura Cósmica - Plataforma de Telemetria Espacial (NASA Space Apps 2026)](https://github.com/rapadura-cosmica-nasa/rapadura-cosmica-platform)**
    Plataforma distribuída de monitoramento biométrico e suporte à decisão clínica para astronautas, desenvolvida no **NASA Space Apps Challenge 2026**. Atuei como **Team Owner** e líder técnico responsável pela arquitetura multi-serviços, integração end-to-end, sincronização temporal no padrão aeroespacial **UTC** e orquestração da infraestrutura via **Git Submodules**, **Docker Compose** e **Makefile**. O ecossistema integra um gateway REST em **Java 21 (Spring Boot / H2 JPA)**, um motor analítico de regras clínicas em **Python 3.12 (Flask)** fundamentado em pesquisas da NASA (HRP) e da CSA, e um dashboard de controle em tempo real.

*   🏥 **[Sistema de Triagem e Atendimento Hospitalar - CLI em C (C11)](https://github.com/MuriloDev07/sistema-triagem-hospitalar)**
    Sistema modular de gerenciamento de triagem e atendimento médico de urgência baseado no **Protocolo de Manchester**, desenvolvido em **Linguagem C (padrão C11)**. Atuei na definição da **arquitetura em camadas** (separação estrita entre contratos públicos em `include/` e implementações encapsuladas em `src/`), no núcleo de dados e na esteira de CI. O sistema realiza classificação clínica automática por sintomas (`VERMELHO`, `AMARELO`, `VERDE`, `AZUL`), modelagem tipada com `struct`, `enum` e `union`, persistência em disco (`data/`) via padrão Fachada e evolução incremental para estruturas de dados dinâmicas (**Fila de Prioridade**, **Pilha LIFO** para *Undo*, **Lista Encadeada** de leitos e **Árvore Binária de Busca (ABB)** para indexação O(log n) de prontuários). Conta com compilação estrita (`-Wall -Wextra -std=c11`), automação via **Makefile**, ambiente isolado em **Docker**, análise de vazamentos de memória com **Valgrind** e **CI no GitHub Actions**.

*   🏪 **[Sistema Lan House - Gestão Full-Stack (v4.1.0)](https://github.com/MuriloDev07/Projeto-Sistema-LanHouse)**
    Sistema web conteinerizado criado para gerenciar o estoque e a tabela de serviços de um negócio físico real (*Taciana Variedades*). Evoluído no padrão **Application Factory** com arquitetura em camada `app/core/`, o back-end utiliza **PostgreSQL 15** com precisão financeira (`Numeric`), **Alembic** (migrações automatizadas no startup) e **Redis** como camada NoSQL em memória no padrão **Cache-Aside**, reduzindo a latência média de leitura em **48.2%** (validado via ApacheBench). Conta com matriz **RBAC** baseada em claims JWT `HttpOnly`, sanitização via Marshmallow, observabilidade com **logs estruturados em ISO 8601**, documentação interativa **OpenAPI/Swagger UI** (Flasgger) e **40 testes automatizados** no Pytest isolados em memória. Na v4.1.0, passou a entregar em origem única uma interface web responsiva (*mobile-first* em HTML5/CSS3/JS) com navegação por abas (**Produtos** e **Serviços**) e filtros dinâmicos, orquestrada via **Docker Compose** com *healthchecks* e esteira de **CI/CD no GitHub Actions**.

*   🏀 **[Radar de Quadras CG - API de Monitoramento Esportivo](https://github.com/MuriloDev07/radar-quadras-cg)**
    Back-end RESTful conteinerizado desenvolvido em colaboração para mapear em tempo real a disponibilidade, lotação e condições de infraestrutura de quadras públicas em Campina Grande - PB. Arquitetado em camadas (`api/`, `services/`, `models/`, `schemas/`, `core/`) com **Python 3.12**, **FastAPI**, **SQLAlchemy 2.0**, **Pydantic v2** e **PostgreSQL 16**, implementa regras de check-in rápido com expiração automática de **2 horas**, cálculo dinâmico de ocupação (`Livre`, `Movimentado`, `Lotado`), reporte colaborativo de problemas, script de *seed* idempotente e endpoint consolidado (`GET /courts/map`) projetado para evitar requisições N+1 no front-end. Conta com CORS configurado, linter **Ruff**, **100% de cobertura de testes no Pytest** (com banco isolado e *rollback* transacional) e esteira de **CI no GitHub Actions**.

*   🖥️ **[Sistema de Cadastro de Alunos - CLI em C](https://github.com/MuriloDev07/Sistema-de-Cadastro-de-Alunos)**
    Aplicação de linha de comandos (CLI) desenvolvida integralmente em C para gestão acadêmica. O projeto foca em arquitetura modularizada (separação de lógica de negócios, interfaces e manipulação de arquivos `.txt` para persistência de dados) e utiliza **Make** para automação da compilação em ambiente Linux. O sistema é conteinerizado com **Docker**, garantindo um ambiente isolado para compilação e execução.

*   🩺 **[Verificador de Receitas Médicas com OCR](https://github.com/bcord1/projeto_algoritmos)**
    Sistema acadêmico em equipe para automatizar a leitura de receitas médicas. Atuei no back-end arquitetando a lógica de validação de credenciais (CRM/UF), cruzando dados extraídos por Visão Computacional (OpenCV e Tesseract) com um banco relacional SQLite e implementando tratativas robustas para artefatos e falhas de leitura do OCR.

### 📫 Como me encontrar

<div align="left">
  <a href="https://www.linkedin.com/in/murilo-costa-1bb28a435/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:murilodev07@gmail.com" target="_blank">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
  </a>
  <a href="http://lattes.cnpq.br/6147409224511675" target="_blank">
    <img src="https://img.shields.io/badge/Lattes-00427E?style=for-the-badge&logoColor=white" alt="Lattes" />
  </a>
  <a href="https://www.instagram.com/muurilo.costa/" target="_blank">
    <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />
  </a>
</div>

### 🌍 Idiomas

- 🇧🇷 **Português:** Nativo
- 🇺🇸 **Inglês:** Intermediário (Foco em leitura técnica e documentação)

<br>

<details>
<summary>🇺🇸 <b>Click here for the English version</b></summary>

# Hi there! I'm Murilo Costa 👋

🎓 **Computer Science Student (UEPB) | 💻 Back-end Developer**

I am passionate about solving logical problems and building structured, efficient, and scalable software solutions. Currently in my 2nd semester of Computer Science at UEPB, I focus my studies and personal projects on the **Python** and **C** ecosystems (alongside **Java/Spring Boot** integrations), with an emphasis on **REST API and microservices architecture**, development in a **Linux (Fedora)** environment, data read-side caching optimization with **Redis (Cache-Aside)**, observability, **OpenAPI/Swagger** documentation, **CI/CD pipelines (GitHub Actions)**, **containerization (Docker)**, **relational databases (PostgreSQL)**, and software engineering best practices (integrated testing via Pytest, **Application Factory**, layered architecture, and modularization). 🧠⚡

🎯 I am actively looking for a **software development internship**, as well as involvement in **university projects**, where I can make a practical impact, apply my knowledge in data architecture, and grow technically alongside experienced teams! 🚀

### 🛠️ Technologies & Tools

| Languages & Frameworks / Databases | Infrastructure, DevOps & Version Control |
| :---: | :---: |
| **Languages & Frameworks**<br><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=py,c,fastapi,flask&theme=light" alt="Languages and Frameworks" /></a> | **Infrastructure & DevOps**<br><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=docker,linux,bash&theme=light" alt="Infrastructure and DevOps" /></a> |
| **Databases & Caching**<br><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=postgres,redis,sqlite&theme=light" alt="Databases and Caching" /></a> | **Tools & Version Control**<br><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=git,github,vscode&theme=light" alt="Tools and Version Control" /></a> |

> 💡 **Main focus:** RESTful API & Microservices Architecture, Cache-Aside (Redis), Observability (ISO 8601 Logs), OpenAPI Documentation (Swagger), OOP, Data Structures, relational modeling (PostgreSQL), Docker, CI/CD, and automated testing (Pytest).

### 🚀 Featured Projects

*   🚀 **[Rapadura Cósmica - Aerospace Telemetry Platform (NASA Space Apps 2026)](https://github.com/rapadura-cosmica-nasa/rapadura-cosmica-platform)**
    Distributed biometric monitoring and clinical decision-support platform for astronauts, built during the **NASA Space Apps Challenge 2026**. I served as **Team Owner** and technical lead responsible for the multi-service architecture, end-to-end integration, aerospace-standard **UTC** time synchronization, and infrastructure orchestration using **Git Submodules**, **Docker Compose**, and **Makefile**. The ecosystem integrates a REST gateway in **Java 21 (Spring Boot / H2 JPA)**, a clinical rules analytics engine in **Python 3.12 (Flask)** grounded in NASA (HRP) and CSA research, and a real-time mission control dashboard.

*   🏥 **[Hospital Triage & Emergency Care System - C CLI (C11)](https://github.com/MuriloDev07/sistema-triagem-hospitalar)**
    Modular emergency triage and clinical care management system inspired by the **Manchester Triage Protocol**, built in **C (C11 standard)**. I led the **layered architecture** design (strict separation between public contracts in `include/` and encapsulated implementations in `src/`), the core data engine, and the CI pipeline. The application features automated symptom-based risk classification (`RED`, `YELLOW`, `GREEN`, `BLUE`), strongly-typed domain modeling using `struct`, `enum`, and `union`, disk persistence (`data/`) via the Facade pattern, and incremental evolution toward dynamic data structures (**Priority Queue**, **LIFO Stack** for *Undo*, **Linked List** for observation beds, and **Binary Search Tree (BST)** for O(log n) medical record indexing). Includes strict compiler flags (`-Wall -Wextra -std=c11`), **Makefile** automation, isolated **Docker** environment, memory leak auditing with **Valgrind**, and **GitHub Actions CI**.

*   🏪 **[Lan House System - Full-Stack Management (v4.1.0)](https://github.com/MuriloDev07/Projeto-Sistema-LanHouse)**
    Containerized web application built to manage inventory and service pricing for a real physical business (*Taciana Variedades*). Architected using the **Application Factory** pattern with an `app/core/` layer, the back-end leverages **PostgreSQL 15** with financial decimal precision (`Numeric`), **Alembic** (automated startup migrations), and **Redis** as an in-memory caching layer following the **Cache-Aside** pattern, reducing average read latency by **48.2%** (empirically benchmarked via ApacheBench). It features an **RBAC** matrix based on HTTP-Only JWT claims, Marshmallow schema validation, observability with **structured ISO 8601 logging**, interactive **OpenAPI/Swagger UI** documentation (Flasgger), and **40 automated Pytest suites** isolated in memory. In v4.1.0, it evolved to single-origin delivery of a responsive web interface (*mobile-first* HTML5/CSS3/JS) featuring tabbed navigation (**Products** and **Services**) and dynamic filtering, orchestrated via **Docker Compose** with native healthchecks and an automated **CI/CD pipeline on GitHub Actions**.

*   🏀 **[Radar de Quadras CG - Sports Courts Monitoring API](https://github.com/MuriloDev07/radar-quadras-cg)**
    Containerized RESTful back-end developed collaboratively to track real-time availability, occupancy, and infrastructure conditions of public sports courts in Campina Grande - PB. Built with a layered architecture (`api/`, `services/`, `models/`, `schemas/`, `core/`) using **Python 3.12**, **FastAPI**, **SQLAlchemy 2.0**, **Pydantic v2**, and **PostgreSQL 16**, it features 2-hour auto-expiring check-ins, dynamic occupancy calculation (`Livre`, `Movimentado`, `Lotado`), collaborative maintenance reporting, an idempotent seeding utility, and a consolidated `GET /courts/map` endpoint engineered to prevent N+1 front-end requests. Includes CORS configuration, **Ruff** linting, **100% Pytest test coverage** (isolated test database with transactional rollback), and **GitHub Actions CI**.

*   🖥️ **[Student Registration System - CLI](https://github.com/MuriloDev07/Sistema-de-Cadastro-de-Alunos)**
    A Command-Line Interface (CLI) application built entirely in C for academic management. The project focuses on a modularized architecture (separating business logic, interfaces, and `.txt` file persistence) and utilizes **Make** for build automation in a Linux environment. The system is containerized using **Docker**, ensuring an isolated build and execution environment.

*   🩺 **[OCR Medical Prescription Verifier](https://github.com/bcord1/projeto_algoritmos)**
    A team-based academic project to automate the reading of medical prescriptions. I worked on the back-end architecting the credential validation logic (CRM/UF), cross-referencing data extracted via Computer Vision (OpenCV and Tesseract) with a relational SQLite database, and implementing robust exception handling for OCR artifacts and read failures.

### 📫 How to reach me

<div align="left">
  <a href="https://www.linkedin.com/in/murilo-costa-1bb28a435/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:murilodev07@gmail.com" target="_blank">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
  </a>
  <a href="http://lattes.cnpq.br/6147409224511675" target="_blank">
    <img src="https://img.shields.io/badge/Lattes-00427E?style=for-the-badge&logoColor=white" alt="Lattes" />
  </a>
  <a href="https://www.instagram.com/muurilo.costa/" target="_blank">
    <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />
  </a>
</div>

### 🌍 Languages

- 🇧🇷 **Portuguese:** Native
- 🇺🇸 **English:** Intermediate (Focused on technical reading and documentation)

</details>
