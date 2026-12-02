<h1 align="center">🖥️ Microsserviços de Tarefas: Frontend</h1>

<p align="center">
  Frontend em Angular da aplicação de gerenciamento de tarefas construída com microsserviços Spring Boot.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white" alt="Angular 21" />
  <img src="https://img.shields.io/badge/Angular_Material-21-3F51B5?logo=materialdesign&logoColor=white" alt="Angular Material" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/status-em_desenvolvimento-yellow" alt="Em desenvolvimento" />
</p>

---

## 📌 Sobre o projeto

Este repositório é a **interface web** do ecossistema de microsserviços de tarefas. O frontend conversa apenas com o **BFF (Backend for Frontend)**, que orquestra os demais serviços:

```
                    ┌──────────────────────┐
                    │  Frontend (Angular)  │  ◀── este repositório
                    └──────────┬───────────┘
                               │ HTTP
                    ┌──────────▼───────────┐
                    │         BFF          │
                    └──┬────────┬───────┬──┘
                       │        │       │
               ┌───────▼──┐ ┌───▼────┐ ┌▼─────────────┐
               │ Usuários │ │Tarefas │ │ Notificação  │
               └──────────┘ └────────┘ └──────────────┘
```

| Repositório | Responsabilidade |
|---|---|
| [microservice-bff](https://github.com/DiegoReso/microservice-bff) | Ponto único de entrada para o front; orquestra as chamadas via Feign |
| [microservice-user](https://github.com/DiegoReso/microservice-user) | Cadastro, login (JWT), endereços e telefones |
| [microservice-scheduler](https://github.com/DiegoReso/microservice-scheduler) | CRUD e status de tarefas |
| [microservice-notification](https://github.com/DiegoReso/microservice-notification) | Envio de e-mails de notificação |

## ✨ O que já está pronto

- **Tela de cadastro** (`/register`) com Angular Material: card, campos de nome, e-mail e senha
- **Reactive Forms** com `FormBuilder`
- **Componente reutilizável de senha** (`PasswordField`), que recebe o `FormControl` via `@Input` e tem botão de mostrar/ocultar controlado por **signal**
- Tema do **Angular Material** configurado
- Standalone components e roteamento

## 🗺️ Roadmap

- [x] Setup do projeto com Angular Material e tema
- [x] Tela de cadastro com Reactive Forms
- [x] Componente compartilhado de campo de senha
- [ ] Integração do cadastro com o BFF (`POST /register`)
- [ ] Validações de formulário e mensagens de erro
- [ ] Login com JWT e *interceptor* para enviar o token
- [ ] *Guards* de rota para páginas autenticadas
- [ ] Listagem, criação, edição e exclusão de tarefas
- [ ] Atualização de status das tarefas
- [ ] Perfil do usuário (endereços e telefones)

## 🗂️ Estrutura

```
src/app/
├── pages/
│   └── register/                # Página de cadastro
├── shared/
│   └── components/
│       └── password-field/      # Campo de senha reutilizável
├── app.routes.ts
└── app.config.ts
```

## 🚀 Como rodar

**Pré-requisito:** Node.js 20+.

```bash
git clone https://github.com/DiegoReso/microservice-frontend-angular.git
cd microservice-frontend-angular
npm install
npm start
```

Acesse **http://localhost:4200/register**.

## 🛠️ Tecnologias

- [Angular 21](https://angular.dev/) (standalone components, signals)
- [Angular Material](https://material.angular.io/) e CDK
- Reactive Forms
- TypeScript e RxJS
- Vitest (testes unitários)

## 👨‍💻 Autor

Feito por **Diego Reis**: [GitHub](https://github.com/DiegoReso)
