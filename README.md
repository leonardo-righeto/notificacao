# 📧 Notificação — Microsserviço de E-mails

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=for-the-badge&logo=thymeleaf&logoColor=white)
![Gmail SMTP](https://img.shields.io/badge/Gmail-SMTP-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

Microsserviço responsável por **enviar lembretes de tarefas por e-mail** no sistema **Agendador de Tarefas**.

Ele recebe os dados de uma tarefa, monta um **e-mail em HTML com Thymeleaf** e envia por **SMTP** (Gmail). Quem chama este serviço é o BFF, de forma automática, quando uma tarefa está chegando perto do horário.

> Faz parte de uma arquitetura de microsserviços. Veja o projeto completo no [BFF Agendador de Tarefas](https://github.com/leonardo-righeto/bff-agendador-tarefas).

---

## 🧩 Onde ele se encaixa

```mermaid
flowchart LR
    CRON[⏰ Agendamento no BFF<br/>a cada 5 min] --> BFF[BFF<br/>:8083]
    BFF -- POST /email --> N[Notificação<br/>:8082]
    N -- SMTP --> G[📬 Caixa de entrada<br/>do usuário]
    style N fill:#EA4335,color:#fff
```

---

## ✨ Funcionalidades

- Endpoint REST que recebe uma tarefa e **dispara o e-mail**
- E-mail em **HTML** gerado com template **Thymeleaf**, com o nome da tarefa, o horário e a descrição
- Envio com **JavaMailSender** (Spring Mail) via SMTP com TLS
- Nome e endereço do remetente configuráveis
- Exceção própria (`EmailException`) para falhas no envio

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Linguagem | Java 21 |
| Framework | Spring Boot 4.2 (Spring Web MVC) |
| E-mail | Spring Boot Starter Mail (JavaMailSender) |
| Template | Thymeleaf |
| Produtividade | Lombok |
| Build | Gradle |
| Infra | Docker |
| CI | GitHub Actions (build a cada Pull Request para `master`) |

---

## 📁 Estrutura do projeto

```
src/main
├── java/com/leonardorigheto/notificacao
│   ├── controller/      # EmailController
│   ├── business/        # EmailService + DTO e enum de status
│   └── infrastructure/  # EmailException
└── resources
    ├── application.yaml
    └── templates/
        └── notificacao.html   # Template do e-mail (Thymeleaf)
```

---

## 🔌 Endpoint

Base URL: `http://localhost:8082`

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/email` | Envia o e-mail de lembrete de uma tarefa |

### Exemplo

```http
POST /email
Content-Type: application/json

{
  "nomeTarefa": "Reunião com o time",
  "descricao": "Revisar as entregas da sprint",
  "dataEvento": "15-01-2027 14:30:00",
  "emailUsuario": "maria@email.com"
}
```

O usuário recebe um e-mail com o assunto **"Notificação de Tarefa"** avisando o nome, o horário e a descrição da tarefa.

---

## ▶️ Como rodar

### Pré-requisitos
- Java 21
- Uma conta de e-mail com acesso SMTP. No Gmail, use uma [senha de app](https://support.google.com/accounts/answer/185833).

### Configuração

As credenciais **não ficam no código**. Informe-as por variáveis de ambiente:

| Propriedade | Variável de ambiente | Descrição |
|---|---|---|
| `spring.mail.username` | `SPRING_MAIL_USERNAME` | Login da conta SMTP |
| `spring.mail.password` | `SPRING_MAIL_PASSWORD` | Senha de app da conta |
| `envio.email.remetente` | `ENVIO_EMAIL_REMETENTE` | E-mail que aparece como remetente |
| `envio.email.nomeRemetente` | `ENVIO_EMAIL_NOMEREMETENTE` | Nome que aparece como remetente |

### Localmente

```bash
./gradlew bootRun
```

A aplicação sobe na porta `8082`.

### Com Docker Compose

Para subir o sistema inteiro (os 4 microsserviços e os bancos) com um único comando, veja o [Docker Compose do BFF](https://github.com/leonardo-righeto/bff-agendador-tarefas), na seção "Como rodar o sistema completo". Lá também está o trecho do `docker-compose.yml` para passar as credenciais de e-mail para este serviço.

---

## 📚 O que eu aprendi neste projeto

- Enviar e-mails com **Spring Mail** e configurar **SMTP com TLS**
- Gerar **HTML dinâmico com Thymeleaf** fora de uma aplicação web tradicional
- Manter **credenciais fora do código**, usando variáveis de ambiente
- Criar um microsserviço **pequeno e com uma única responsabilidade**

---

## 🔗 Projetos relacionados

| Serviço | Papel |
|---|---|
| [bff-agendador-tarefas](https://github.com/leonardo-righeto/bff-agendador-tarefas) | Porta de entrada única e agendamento das notificações |
| [usuario](https://github.com/leonardo-righeto/usuario) | Usuários e autenticação JWT |
| [agendador-tarefas](https://github.com/leonardo-righeto/agendador-tarefas) | Cadastro e consulta de tarefas (MongoDB) |
| **notificacao** (este) | Envio de e-mails de lembrete |

---

## 👨‍💻 Autor

**Leonardo Righeto**, Desenvolvedor Back-End Java

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/leonardo-righeto/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/leonardo-righeto)
