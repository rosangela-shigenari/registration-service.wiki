# Registration Service

## Introdução
Este projeto foi desenvolvido em **Java 11**, utilizando o **Spring Boot** como framework principal para construção de APIs e serviços, e o **Gradle** como ferramenta de build e gerenciamento de dependências.  

A arquitetura adotada segue os princípios da **Arquitetura Hexagonal**.  
Essa abordagem promove:
- Separação de responsabilidades  
- Isolamento da lógica de negócio  
- Facilidade de manutenção  
- Alta testabilidade  
- Flexibilidade para trocar tecnologias sem impactar o núcleo do sistema  

---

## Estrutura do Projeto

A organização do código está centralizada no pacote `com.itau.registration` e dividida nas seguintes camadas:

<img width="376" height="542" alt="image" src="https://github.com/user-attachments/assets/bd3acc7b-e477-483b-8cdd-72190614cb22" />

## Camadas e Responsabilidades

### **Adapter (Interfaces com o mundo externo)**
- **in**
  - `GlobalExceptionHandler`: Centraliza o tratamento de exceções da aplicação.  
  - `RegistrationController`: Exposição da API REST para criar e consultar registros.  

- **out**
  - **model**
    - `RegistrationCreatedEvent`: Evento gerado após a criação de um registro.  
  - **notification**
    - `EmailService`: Responsável pelo envio de notificações por e-mail.  
    - `KafkaNotificationConsumer`: Consumidor de mensagens Kafka.  
    - `KafkaNotificationPublisher`: Publicador de eventos no Kafka.  
  - **persistence**
    - `RegistrationRepository`: Interface de persistência para acesso ao banco de dados.  

---

### **Application (Casos de uso da aplicação)**
- **dto**
  - `RegistrationRequest`: Objeto de entrada (dados recebidos no cadastro).  
  - `RegistrationResponse`: Objeto de saída (resposta enviada ao cliente).  

- **service.impl**
  - `RegistrationService`: Implementação da lógica de negócios.  

---

### **Domain (Regras de Negócio)**
- `Registration`: Entidade de domínio que representa um registro.  
- `RegistrationApplication`: Classe central do domínio.  


# Fluxo de Dados

A aplicação utiliza **Kafka** (AWS MSK) como solução de mensageria para garantir comunicação assíncrona entre a API e o serviço de notificação por e-mail.  

### Passo a Passo do Fluxo

1. **Cadastro de Usuário**  
   - Ao receber um novo cadastro via `POST /registrations`, a API:
     - Persiste o registro no **PostgreSQL** (AWS RDS) com o status inicial **`PROCESSING`**.
     - Publica uma mensagem no tópico Kafka chamado **`notifications`** contendo os dados necessários para envio de e-mail.

2. **Fila Kafka – Retenção de Mensagens**  
   - As mensagens ficam na fila **pelo menos 2 minutos** antes de serem consumidas.  
   - Essa estratégia garante que a notificação não seja enviada imediatamente, respeitando o requisito funcional.

3. **Consumidor de Mensagens**  
   - Um consumidor do Kafka lê as mensagens do tópico `notifications` após o tempo mínimo de retenção.  
   - Para cada mensagem:
     - Envia o e-mail de notificação informando que existe um cadastro pendente (o projeto tem apenas o disparo de um log, que pode ser visualizado no AWS CloudWatch).
     - Atualiza o registro correspondente no PostgreSQL para o status **`PROCESSED`**.

A estrutura da tabela no Postgres fica da seguinte forma:
<img width="949" height="244" alt="image" src="https://github.com/user-attachments/assets/695862af-d5a5-4ca3-b2b6-6cef44be99ce" />

---

### Diagrama do Fluxo

```mermaid
sequenceDiagram
    participant Client as Cliente
    participant API as API Backend
    participant DB as PostgreSQL
    participant Kafka as Kafka (topic: notifications)
    participant Consumer as Consumer Service
    participant Email as Email Service

    Client->>API: POST /registrations
    API->>DB: Inserir registro (status = PROCESSING)
    API->>Kafka: Publicar evento (cadastro)
    Kafka-->>Kafka: Retenção mínima de 2 minutos
    Consumer->>Kafka: Consumir evento
    Consumer->>Email: Enviar notificação
    Consumer->>DB: Atualizar registro (status = PROCESSED)
```

## Testes

### Testes Unitários
Os testes unitários foram implementados utilizando o **JUnit 5** em conjunto com o **Mockito** para criação de mocks e simulação de dependências externas.  

Objetivos principais:
- Garantir o correto funcionamento da **lógica de negócio** no `RegistrationService`.  
- Validar a exposição da API através do `RegistrationController`.  
- Testar o fluxo de publicação e consumo de eventos (`KafkaNotificationPublisher` e `KafkaNotificationConsumer`).  
- Garantir que o envio de notificações (`EmailService`) é corretamente acionado em cenários válidos.  
- Cobrir cenários de falhas e exceções, validados pelo `GlobalExceptionHandler`.  

Exemplos de cenários testados:
- Criação de um registro válido deve retornar **200 OK**.  
- Requisições inválidas devem retornar erros de validação.  
- Eventos devem ser corretamente publicados e consumidos via Kafka.  

---

### Test Coverage
Para análise da cobertura de testes, foi utilizado o **JaCoCo** integrado ao Gradle.  

Configuração aplicada:
- Geração automática do relatório após a execução dos testes (ao rodar o comando: `./gradlew test jacocoTestReport`, é possível ver o report gerado em `build/reports/jacocoHtml/index.html` ).  
- Cobertura atingida: **93%**.  

<img width="1100" height="360" alt="image" src="https://github.com/user-attachments/assets/872d5e9d-57be-4860-9b97-f61892c30912" />

## Executando o Ambiente Local

Para facilitar o desenvolvimento e os testes, este projeto inclui um arquivo **`docker-compose.yml`** que provisiona os serviços necessários localmente:  

- **PostgreSQL**: banco de dados para persistência dos cadastros.  
- **Zookeeper**: requerido pelo Kafka.  
- **Kafka**: mensageria para processamento assíncrono dos eventos.  

### Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) instalado  
- [Docker Compose](https://docs.docker.com/compose/) instalado  

### Subindo os containers

Na raiz do projeto, execute:  

```bash
docker-compose up -d
```
Para rodar o projeto localmente rode: `./gradlew bootRun`
```bash
./gradlew bootRun
```