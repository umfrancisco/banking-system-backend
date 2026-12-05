## Banking System API: Java, Spring Boot, MySQL, Docker

API REST desenvolvida com **Spring Boot**, utilizando **MySQL** como banco de dados e **Docker** para containerização da aplicação. O projeto simula uma estrutura bancária simples, com gerenciamento de clientes e contas, servindo como base para estudos de arquitetura backend, organização de camadas e integração com banco de dados.  

#### Tecnologias usadas no projeto:
- JDK 17
- Maven
- Spring Boot 4
- Spring Data JPA
- MySQL
- Docker

#### Features:

| Endpoint | Objetivo | 
| --- | --- |
| GET /customers | Lista todos os clientes |
| POST /customers | Cria um novo cliente |
| GET /accounts | Lista todas as contas |
| POST /accounts | Cria uma nova conta |

## Como rodar o projeto com Docker

#### 1. Clonar o repositório

```bash
git clone https://github.com/umfrancisco/banking-system-backend.git
cd banking-system-backend
```

#### 2. Subir os containers

```bash
docker compose up
```

A aplicação estará disponível em:

```
http://localhost:8080
```

## Configuração do banco de dados

O projeto utiliza MySQL via Docker. As configurações padrão podem ser encontradas no arquivo:

```
application.properties
```

Exemplo:

```properties
spring.datasource.url=jdbc:mysql://mysql:3306/bankdb
spring.datasource.username=root
spring.datasource.password=root
```

## Objetivo do projeto

Este projeto foi desenvolvido com foco em aprendizado prático de:

- Construção de APIs REST com Spring Boot
- Integração com banco de dados relacional
- Uso de Docker para padronização de ambiente
- Organização de código em camadas

