# naHora API

<img src="https://img.shields.io/badge/JAVA_17-161b22?style=for-the-badge&logo=openjdk&logoColor=f89820" alt="JAVA_17"/> <img src="https://img.shields.io/badge/SPRING_BOOT-161b22?style=for-the-badge&logo=springboot&logoColor=6DB33F" alt="SPRING_BOOT"/> <img src="https://img.shields.io/badge/SPRING_SECURITY-161b22?style=for-the-badge&logo=springsecurity&logoColor=6DB33F" alt="SPRING_SECURITY"/> <img src="https://img.shields.io/badge/MYSQL-161b22?style=for-the-badge&logo=mysql&logoColor=4479A1" alt="MYSQL"/> <img src="https://img.shields.io/badge/JWT-161b22?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT"/> <img src="https://img.shields.io/badge/FLYWAY-161b22?style=for-the-badge&logo=flyway&logoColor=CC0200" alt="FLYWAY"/> <img src="https://img.shields.io/badge/MAVEN-161b22?style=for-the-badge&logo=apachemaven&logoColor=C71A36" alt="MAVEN"/> <img src="https://img.shields.io/badge/AWS-161b22?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMjggMTI4Ij48cGF0aCBmaWxsPSIjZjkwIiBkPSJNMTA4LjYgMjYuMWMtMS45IDAtMy42LjItNS4zLjctMS43LjUtMy4xIDEuMi00LjQgMi4yYTEwLjggMTAuOCAwIDAgMC0zIDMuNWMtLjggMS4zLTEuMSAyLjktMS4xIDQuNyAwIDIuMi43IDQuMyAyLjEgNi4xIDEuNCAxLjkgMy43IDMuMyA2LjcgNC4zbDYuMSAxLjljMi4xLjcgMy41IDEuNCA0LjMgMi4yLjguOCAxLjEgMS44IDEuMSAyLjkgMCAxLjctLjggMy4xLTIuMiA0LTEuNC45LTMuNSAxLjQtNi4xIDEuNC0xLjcgMC0zLjMtLjItNS0uNWEyMy4xIDIzLjEgMCAwIDEtNC42LTEuNWMtLjQtLjItLjgtLjMtMS4xLS40YTIuNCAyLjQgMCAwIDAtLjgtLjFjLS42IDAtMS40LTEgMS4zdjIuMWEyLjkgMi45IDAgMCAwIC4zIDEuMmMuMi40LjYuOCAxLjMgMS4yIDEuMS42IDIuNyAxLjIgNC44IDEuNyAyLjEuNSA0LjMuOCA2LjUuOCAyLjIgMCA0LjEtLjMgNi0uOSAxLjgtLjYgMy40LTEuMyA0LjctMi40IDEuMy0xIDIuMy0yLjMgMy4xLTMuNy43LTEuNCAxLjEtMy4xIDEuMS00LjkgMC0yLjItLjYtNC4yLTEuOS01LjktMS4zLTEuNy0zLjUtMy4xLTYuNS00bC02LTEuOWMtMi4yLS43LTMuOC0xLjUtNC42LTIuMy0uOC0uOC0xLjMtMS44LTEuMy0zIDAtMS43LjctMi45IDItMy43IDEuMy0uOCAzLjItMS4yIDUuNi0xLjIgMyAwIDUuNy41IDguMSAxLjYuNy4zIDEuMy41IDEuNi41LjYgMCAxLS41MS0xLjN2LTJjMC0uNi0uMS0xLjEtLjQtMS40LS4yLS40LS43LS43LTEuMy0xLjEtLjQtLjMtMS0uNS0xLjgtLjhhMzIuNSAzMi41IDAgMCAwLTIuNC0uN2MtLjktLjItMS44LS4zLTIuNy0uNWEyMS4zIDIxLjMgMCAwIDAtMi44LS4yem0tODYuOC4xYy0yLjMgMC00LjUuMy02LjYuOC0yLjEuNS0zLjggMS4xLTUuMyAxLjktLjYuMy0xLjYtMS4yLjktLjIuMy0uMy44LS4zIDEuNXYyLjFjMCAuOS4zIDEuMy45IDEuMy4yIDAgLjQwLjctLjEuMy0uMS44LS4zIDEuNS0uNWEzMy40IDMzLjQgMCAwIDEgNC41LTEuNEExOS4yIDE5LjIgMCAwIDEgMjAuNSAzMmMzLjIgMCA1LjUuNiA2LjkgMS45IDEuMyAxLjMgMiAzLjUgMiA2Ljd2My4xYy0xLjctLjQtMy4zLS43LTQuOC0uOS0xLjYtLjItMy0uMy00LjUtLjMtNC4zIDAtNy43IDEuMS0xMC4zIDMuMy0yLjYgMi4yLTMuOCA1LjEtMy44IDguNyAwIDMuNCAxLjEgNi4xIDMuMSA4LjEgMi4xIDIgNC45IDMgOC40IDMgNSAwIDkuMS0xLjkgMTIuNC01LjhhMzQuMiAzNC4yIDAgMCAwIDEuMyAyLjUgMTMuMyAxMy4zIDAgMCAwIDEuNSAyYy40LjQuOC42IDEuMy42LjMgMCAuNy0uMSAxLjEtLjRsMi43LTEuOGMuNS0uNC44LS44LjgtMS4zYTEuOSAxLjkgMCAwIDAtLjMtMSAyMi41IDIyLjUgMCAwIDEtMS4zLTNjLS4zLS45LS41LTIuMi0uNS0zLjdoLS4xVjQwYzAtNC42LTEuMi04LjEtMy41LTEwLjQtMi40LTIuMy02LTMuNC0xMS0zLjR6bTE5LjYgMWMtLjcgMC0xLjQtMSAxLjEgMCAuMy4xLjguNCAxLjdsOS45IDMyLjVjLjMuOC41IDEuNC45IDEuNi4zLjMuOC40IDEuNi40aDMuNmMuOCAwIDEuMy0uMSAxLjctLjQuMy0uMy42LS44LjgtMS43bDYuNS0yNy4xIDYuNSAyNy4yYy4yLjguNSAxLjQuOCAxLjcuMy4zLjkuNCAxLjcuNGgzLjZjLjcgMCAxLjMtLjIgMS42LS40LjMtLjMuNi0uOC45LTEuNkw5MC45IDMwYy4yLS41LjMtLjguMy0xLjEwLS4zLjEtLjUuMS0uNyAwLS43LS40LTEtMS4xLTFIODYuNGMtLjggMC0xLjMuMi0xLjYuNC0uMy4zLS42LjgtLjggMS42TDc2LjYgNTcuNWwtNi43LTI4LjJjLS4yLS44LS41LTEuNC0uOC0xLjYtLjMtLjMtLjktLjQtMS43LS40aC0zLjRjLS44IDAtMS4zLjItMS43LjQtLjMuMy0uNi44LS44IDEuNmwtNi42IDI3LjktNy4xLTI3LjljLS4yLS44LS41LTEuNC0uOC0xLjYtLjMtLjMtLjgtLjQtMS42LS40aC00LjF6TTIxLjYgNDcuNWEzMS44IDMxLjggMCAwIDEgNC4zIDM0LjQgMzQuNCAwIDAgMSAzLjkuN3YxLjhjMCAxLjQtLjIgMi43LS40IDMuNy0uMiAxLS44IDEuOS0xLjQgMi43LTEuMSAxLjMtMi41IDIuMi00IDIuNy0xLjUuNS0yLjkuOC00LjMuOC0xLjkgMC0zLjQtLjUtNC40LTEuNi0xLjEtMS0xLjYtMi41LTEuNi00LjUgMC0yLjEuNy0zLjcgMi4xLTQuOCAxLjQtMS4xIDMuNS0xLjcgNi4zLTEuN3pNMTE4IDczLjNjLTQuNC4xLTkuNyAxLjEtMTMuNiAzLjgtMS4yLjktMSAyLjEuMyAxLjkgNC41LS41IDE0LjQtMS43IDE2LjIuNSAxLjggMi4yLTIgMTEuNi0zLjcgMTUuOC0uNSAxLjMuNiAxLjggMS43LjggNy40LTYuMiA5LjMtMTkuMiA3LjgtMjEuMS0uOC0uOS00LjQtMS44LTguOC0xLjd6TTEuNiA3NS45Yy0uOS4xLTEuMyAxLjItLjQgMi4xIDE2LjUgMTQuOSAzOC40IDIzLjkgNjIuNiAyMy45IDE3LjMgMCAzNy40LTUuNCA1MS4zLTE1LjcgMi4zLTEuNy4zLTQuMy0yLTMuMi0xNS41IDYuNi0zMi40IDkuOC00Ny44IDkuOC0yMi44IDAtNDQuOC02LjMtNjIuNy0xNi42LS40LS4yLS44LS4zLTEuMS0uM3oiLz48L3N2Zz4%3D" alt="AWS"/>

API multi-tenant de agendamento para negócios que trabalham com horário marcado, como barbearias, salões e clínicas de estética. Cada negócio (tenant) tem seus próprios clientes, serviços, equipe e agenda, isolados dos demais. O deploy foi feito em uma instância EC2 na AWS.

## Arquitetura

```mermaid
flowchart LR
    A[Cliente final] -->|página pública /public/slug| B[API Spring Boot]
    C[Dono / Profissional] -->|JWT| B
    B --> D[(MySQL)]
    E[Flyway] -->|migrations| D
    B -.->|hospedada em| F[AWS EC2]
```

Camadas: `controller` → `service` → `repository`, com DTOs e MapStruct para converter entidades, validação com Bean Validation e um `GlobalExceptionHandler` para respostas de erro padronizadas.

## Funcionalidades

- Cadastro de negócios com período de teste e planos, com limite por plano
- Login por e-mail ou telefone, com autenticação JWT
- Equipe com perfis de dono e profissional, e comissão por profissional
- Agenda com duração dos serviços e bloqueio de horário ocupado
- Página pública de agendamento com os horários livres de cada profissional
- Histórico de clientes com visitas, valor gasto e faltas
- Planos mensais para clientes (memberships) com controle de créditos e pagamentos
- Painel com faturamento, ticket médio, faltas e comissões
- Rate limit por requisição (janela deslizante) e CORS configurável

## Segurança

- Rotas protegidas por JWT, exceto login, cadastro, páginas públicas e `/actuator/health`
- Autorização por perfil com `@PreAuthorize("hasRole('OWNER')")` nas operações do dono
- Todo dado é filtrado pelo negócio do usuário autenticado (multi-tenant)
- Filtro de rate limit com janela deslizante

## Endpoints

| Recurso | Rotas |
|---|---|
| Autenticação | `POST /auth/signup`, `POST /auth/login`, `GET /auth/me` |
| Negócio | `GET/PUT /business`, `GET/PUT /business/hours`, `GET /business/billing`, `PUT /business/billing/plan` |
| Equipe | `GET/POST /team`, `PUT/DELETE /team/{id}`, `PUT /team/me`, `PUT /team/me/password` |
| Serviços | `GET/POST /services`, `PUT/DELETE /services/{id}` |
| Agenda | `GET/POST /appointments`, `GET/PUT/DELETE /appointments/{id}`, `PATCH /appointments/{id}/status` |
| Clientes | `GET/POST /clients`, `GET/PUT/DELETE /clients/{id}` |
| Planos de clientes | `GET/POST /memberships/plans`, `PUT/DELETE /memberships/plans/{id}`, `GET/POST /memberships`, `POST /memberships/{id}/payments`, `POST /memberships/{id}/cancel` |
| Painel | `GET /dashboard` |
| Página pública | `GET /public/{slug}`, `GET /public/{slug}/availability`, `POST /public/{slug}/bookings` |

## Fluxo de agendamento público

1. O cliente abre a página do negócio em `/public/{slug}`
2. Consulta os horários livres em `/public/{slug}/availability`, calculados pela duração dos serviços e pelos horários já ocupados
3. Confirma o horário em `POST /public/{slug}/bookings` e o cliente é criado ou reaproveitado no histórico

## Banco de dados

O schema é versionado com Flyway em `src/main/resources/db/migration` (de `V1__init_schema.sql` até `V8`, incluindo a evolução para multi-tenant). Entidades principais: `Business`, `BusinessHours`, `User`, `Service`, `Schedule`, `Membership`, `MembershipPlan` e `MembershipPayment`.

## Como rodar

Pré-requisitos: Java 17 e MySQL.

```bash
git clone https://github.com/cauaadev/naHora-backEnd.git
cd naHora-backEnd

# configure a conexão com o MySQL e o segredo do JWT em
# src/main/resources/application.properties

./mvnw spring-boot:run
```

As migrations do Flyway são aplicadas na inicialização. A API sobe na porta `8080` por padrão e o health check fica em `/actuator/health`.

## Tecnologias

Java 17, Spring Boot 3.3.5, Spring Web, Spring Data JPA, Hibernate, Spring Security, JWT (jjwt), Bean Validation, MapStruct, Lombok, Flyway, MySQL, Maven e AWS EC2.

## Autor

Cauã Diniz · [LinkedIn](https://www.linkedin.com/in/cauadiniz/) · [GitHub](https://github.com/cauaadev)
