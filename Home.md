## Descrição do projeto

Este projeto consiste em desenvolver uma **API REST** que permite cadastrar, consultar, atualizar e excluir dados pessoais, com notificação por e-mail para aprovação de cadastros pendentes. A API segue **arquitetura hexagonal**, é **conteinerizada** e preparada para **observabilidade**, testes e deployment em ambiente cloud.

## 2. Requisitos Funcionais

A API expoe os seguintes endpoints:

| Método | Endpoint           | Descrição                                   |
|--------|------------------|--------------------------------------------|
| POST   | `/registrations`      | Cadastrar um novo usuário                  |
| GET    | `/registrations?id={id}` | Consultar um cadastro por ID           |
| GET    | `/registrations`      | Listar todos os cadastros                  |
| PATCH  | `/registrations/{id}` | Atualizar um dado específico do cadastro   |
| DELETE | `/registrations/{id}` | Excluir um cadastro                         |

**Campos recebidos no cadastro:**
- Nome
- Sobrenome
- Idade
- País
- Email

**Regra de negócio:** A notificação de cadastro não deve ser enviada antes de 2 minutos do registro.

## 🛠 Tecnologias

- **Linguagem de programação**: Java 17 com SpringBoot
- **Gerenciamento de dependências**: Gradle
- **Mensageria**: Kafka
- **Armazenamento**: PostgresSQL
- **Monitoramento**: AWS CloudWatch 
- **Cloud**: AWS
- **IaaS**: [Terraform](https://github.com/rosangela-shigenari/aws-terraform)

