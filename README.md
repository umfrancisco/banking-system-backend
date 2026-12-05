# Banking System API - Java, Spring Boot, MySQL, Docker

> Desenvolvimento de uma API RESTful para um sistema bancário, utilizando Java e Spring Boot no desenvolvimento do backend, MySQL para gerenciamento e persistência de dados e Docker para containerização. O projeto tem como objetivo implementar funcionalidades e operações bancárias, aplicando conceitos de arquitetura de software, organização de código e boas práticas de desenvolvimento.

[![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)](#licença)
[![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow.svg)](#status-do-projeto)
<!-- Opcional: adicione badges de build, testes ou deploy -->

---

## 📸 Demonstração

<!-- Substitua por um GIF curto, captura de tela ou vídeo demonstrando o fluxo principal -->
![Demonstração do projeto](./demo.gif)

---

## 🛠️ Tecnologias Utilizadas

**Backend:**
- JDK 17
- Spring Boot 4
- Spring Data JPA

**Banco de Dados & Infraestrutura:**
- MySQL
- Docker Compose

---

## 🏗️ Arquitetura e Decisões Técnicas

```text
src/
├── controller/   # Recebe requisições HTTP, traduz parâmetros/corpo em objetos Java
├── service/      # Concentra as regras de negócio e converte entre DTOs e entidades
├── repository/   # Abstrai o acesso ao banco de dados, entrega operações CRUD e paginação prontas
├── dto/          # Define exatamente quais dados entram na API (request) e quais saem (response)
└── model/        # Representa os conceitos e dados centrais do sistema
```

---

## 🚀 Como Executar Localmente

### Pré-requisitos

Certifique-se de ter instalado na sua máquina:
- Apache Maven `3.8.7+`
- JDK `17+`
- Docker `29.10.1+`

### Passo a passo

1. **Clone o repositório:**  
   ```bash
   git clone https://github.com/umfrancisco/banking-system-backend
   cd banking-system-backend
   ```

2. **Faça a compilação das dependencias:**  
   ```bash
   mvn clean package
   ```

3. **Baixe a imagem do banco de dados MySQL com Docker:**  
   ```bash
   docker compose up
   ```

4. **Em src/main/resources, faça as seguintes alterações:**  
   ```text
   Selecione as configurações do MySQL e comente as do H2.  
   ```

5. **Execute a aplicação:**  
   ```bash
   java -jar target/banking-system-api-0.0.1-SNAPSHOT.jar
   ```

A aplicação estará disponível em `http://localhost:8080`  
E os endpoints com Swagger em `http://localhost:8080/swagger-ui/index.html`

---

## 📄 Licença

Este projeto está sob a licença **MIT**. Veja o arquivo [LICENSE](./LICENSE) para mais detalhes.

---

## 👤 Autor

**Seu Nome**
- GitHub: [@umfrancisco](https://github.com/umfrancisco)
- LinkedIn: [linkedin.com/in/francisco-guitler](https://www.linkedin.com/in/francisco-guitler/)

---
