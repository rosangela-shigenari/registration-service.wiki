Esta página descreve a infraestrutura (gerada por [Terraform](https://github.com/rosangela-shigenari/aws-terraform)) completa da aplicação de cadastro com notificações por e-mail. O objetivo é apresentar os componentes que suportam a aplicação, como eles se relacionam e como são provisionados, incluindo:

- Deploy automatizado via **CI/CD**  
- Exposição da API via **API Gateway**  
- Backend conteinerizado no **ECS**  
- Banco de dados PostgreSQL  
- Sistema de mensageria **Kafka** para notificações assíncronas  
- Observability (logs, métricas e tracing) com o CloudWatch
- Segurança e controle de acesso: Toda comunicação entre API Gateway, Load Balancer e ECS é feita via **TLS** dentro da **VPC**, garantindo tráfego seguro e privado.

<img width="746" height="479" alt="image" src="https://github.com/user-attachments/assets/5ccc561c-b73c-4f7c-9d31-3f9f027af65e" />


## Deploy da Aplicação

O processo de CI/CD é totalmente automatizado via **GitHub Actions**. O workflow executa os seguintes passos:

1. **Build do projeto**  
   - Compila a aplicação Spring Boot.  
   - Garante que todas as dependências estão corretas.  

2. **Execução de Testes Unitários**  
   - Roda todos os testes configurados no projeto.  
   - O build só prossegue caso todos os testes passem com sucesso.  

3. **Criação da Imagem Docker**  
   - A aplicação é empacotada em um container Docker.  
   - a cada criação é gerada uma imagem com o github SHA e outra que sobrescreve a imagem com a versão latest, que será usada pela Task Definition no momento de fazer a inicialização no ECS.  

4. **Push para o Amazon ECR (Elastic Container Registry)**  
   - A imagem gerada é publicada no ECR para ser consumida pelo ECS (versão latest).  

5. **Atualização da Task no Amazon ECS (Elastic Container Service)**  
   - Uma nova task definition é criada/atualizada com a imagem publicada.  
   - O ECS lança uma nova versão do serviço usando a task atualizada.  

6. **Load Balancer + Health Check**  
   - O ECS está integrado a um **Application Load Balancer (ALB)**.  
   - O ALB faz health checks automáticos na rota:  

     ```
     /actuator/health
     ```

   - Apenas containers saudáveis recebem tráfego. 


---
## Github workflow

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/59297fac-3d5a-485c-afcb-d270d8c87a1b" />


Task gerada com a nova imagem no ECS
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/b9cc1c62-8f7c-4720-b260-47155b6d98b2" />


## Fluxo do Deploy (CI/CD)

```mermaid
flowchart TD
    Dev[Developer] -->|Push/PR| GitHub[GitHub Actions Workflow]

    GitHub --> Build[Build + Unit Tests]
    Build --> Docker[Build Docker Image]
    Docker --> ECR[Amazon ECR - Push Image]
    ECR --> ECS[ECS Task Definition Update]
    ECS --> ALB[Application Load Balancer]
    ALB -->|/actuator/health| App[Spring Boot App]
```


## API Gateway

O **Amazon API Gateway** é responsável por expor os endpoints da aplicação para consumo externo de forma segura e padronizada.  

### Métodos Disponíveis

A API implementa os seguintes métodos REST:

- **GET** – Consulta um cadastro ou lista todos os cadastros  
- **POST** – Cria um novo cadastro  
- **PATCH** – Atualiza parcialmente um cadastro existente  
- **DELETE** – Remove um cadastro  

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/2479dea4-3ddf-4842-84c1-810c682692af" />



Após o deploy da API para o stage "prod"

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/cd32fbe0-d8fe-4cee-9adc-82b4516388f6" />


### Autenticação

O acesso à API requer uma **API Key**.  
A chave deve ser enviada no header da requisição com o nome: 
```bash
x-api-key: <API_KEY_VALUE>
```

### Integração com Backend

- O API Gateway utiliza **VPC Link** para se conectar ao **Load Balancer** que distribui tráfego para as tasks no **ECS**.  
- O **Load Balancer** roda em **EC2** e está configurado para health checks.  

---

## Workflow do API Gateway

```mermaid
sequenceDiagram
    participant Client as Cliente
    participant APIGW as API Gateway
    participant LB as Load Balancer (EC2)
    participant ECS as ECS Task (Spring Boot)
    participant DB as PostgreSQL
    participant Kafka as Kafka (notifications)

    Client->>APIGW: Request (GET/POST/PATCH/DELETE + x-api-key)
    APIGW->>LB: Forward via VPC Link
    LB->>ECS: Roteia requisição
    ECS->>DB: CRUD no PostgreSQL
    ECS->>Kafka: Publica evento (em caso de novo cadastro)
    ECS->>LB: Resposta
    LB->>APIGW: Retorna status
    APIGW->>Client: Resposta HTTP

```

## Observabilidade

A observabilidade da aplicação é essencial para garantir **resiliência, monitoramento e troubleshooting** em ambientes distribuídos.  
Todos os logs da aplicação Spring Boot são enviados para o **CloudWatch** e também é possível observar métricas de performance, consumo de recursos e health checks estão disponíveis no CloudWatch.  

Application Logs

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/cbc05a4b-87fe-4a1c-87a2-82fe0be67412" />


API gateway status tracing 

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/3f97893e-2ed0-4d85-9896-dd35ebead51c" />


E na view do ECS também podemos ver as métricas de saúde da aplicação, gerenciado pelo Load Balancer 
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/eff63d59-6dae-4745-964a-4364ad9677a0" />
