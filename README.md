#  Mini-RPG API - Spring Boot 

Uma API RESTful desenvolvida em **Java** e **Spring Boot** para gerenciar as regras de negócio, personagens e mecânicas de um jogo de RPG(Mini-RPG). 

Este é um projeto autoral, desenvolvido de forma evolutiva. Ele funciona como um laboratório prático onde eu aplico, em um domínio de negócio completamente diferente, os conceitos e arquiteturas de back-end que estou absorvendo em meus estudos contínuos de desenvolvimento Java.

##  Objetivo do Projeto

Construir o motor de um RPG clássico no back-end. A API será responsável por gerenciar a criação de heróis, progressão de atributos, inventários, monstros e, futuramente, a resolução de combates, tudo através de requisições HTTP seguras e padronizadas.

##  Funcionalidades (Roadmap de Desenvolvimento)

Como o projeto está em desenvolvimento contínuo, as funcionalidades serão adicionadas em etapas:

* **Setup da API:** Configuração inicial, padronização de rotas e injeção de dependências.
* **Gestão de Personagens (CRUD):** Criação de heróis, listagem, atualização de atributos (nível/XP) e deleção.
* **Padrão DTO:** Proteção das entidades do banco de dados no tráfego de requisições.
* **Validações (Bean Validation):** Garantir que um personagem não seja criado com atributos negativos ou nomes inválidos.
* **Persistência de Dados:** Integração com banco de dados (PostgreSQL) usando Spring Data JPA.
* **Mecânicas de Combate/Ações:** Endpoints para processar interações entre entidades do jogo.

##  Tecnologias e Ferramentas Base

Até o momento, a estrutura do projeto conta com:
* **Java**  **Spring Boot**  **Spring Web**
* **Maven**

*(Novas tecnologias e frameworks serão documentados aqui conforme a evolução da arquitetura).*
