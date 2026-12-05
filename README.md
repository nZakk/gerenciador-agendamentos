Gerenciador de Agendamentos para Barbearia
https://github.com/nZakk/gerenciador-agendamentos/actions/workflows/ci.yml/badge.svg

API REST para gerenciar agendamentos de uma barbearia, desenvolvida com Java e Spring Boot. A aplicação permite criar e cancelar agendamentos, listar os agendamentos existentes e consultar os horários disponíveis.

Este projeto foi desenvolvido para fins de estudo, com foco em entender o ciclo completo de desenvolvimento de software: da implementação e dos testes automatizados até a conteinerização com Docker e o deploy em produção.

Arquitetura
A aplicação segue uma arquitetura cliente-servidor simples, separando front-end, back-end e banco de dados em componentes independentes.

Navegador do usuário
     |
     v
Front-end React + Vite
(Render Static Site)
     |
     | HTTPS / API REST
     v
Back-end Java + Spring Boot
(Render Web Service)
     |
     | Spring Data JPA / JDBC
     v
Banco de dados PostgreSQL
(Render PostgreSQL)
O front-end se comunica com o back-end por requisições HTTP usando Axios. A API Spring Boot é responsável por tratar as requisições, aplicar as regras de negócio e acessar o banco de dados por meio do Spring Data JPA.

Em produção, o back-end roda dentro de um container Docker e se conecta ao PostgreSQL usando variáveis de ambiente para as credenciais e a configuração do banco.

Tecnologias
Back-end
Java 21
Spring Boot
Spring Web: desenvolvimento da API REST
Spring Data JPA: persistência de dados
Hibernate: implementação do ORM
Driver JDBC do PostgreSQL: comunicação entre Java e PostgreSQL
SLF4J: logs da aplicação
Spring Boot Actuator: monitoramento básico da saúde da aplicação
Front-end
React
Vite
Axios
JavaScript
HTML5
CSS
Banco de dados
PostgreSQL: banco de dados de produção
H2 Database: banco em memória usado nos testes
Testes
JUnit
Mockito
Spring Boot Test
Banco em memória H2
Build e deploy
Maven: gerenciamento de dependências, compilação, testes e empacotamento do JAR
Docker: conteinerização da aplicação
Git: controle de versão local
GitHub: repositório remoto do código-fonte
Render Web Service: deploy do Spring Boot
Render Static Site: deploy do React
Render PostgreSQL: hospedagem do banco de produção
