<div align="center">

# Industrial Production Optimizer

**Planejamento de produção industrial com Java e Angular**

[Português](README.md) | [English](README.en.md)

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.0-6DB33F?logo=springboot)
![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)

</div>

Aplicação full stack para controle de produção industrial, permitindo o cadastro de matérias-primas, produtos, composição de produtos e cálculo da melhor combinação de produção com base no estoque disponível.

O objetivo do sistema é maximizar o valor total de venda dos produtos produzidos, respeitando as limitações de estoque das matérias-primas.

## Tecnologias utilizadas

### Backend

- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- Bean Validation
- PostgreSQL
- Flyway
- JUnit
- Mockito
- Swagger/OpenAPI

### Frontend

- Angular 21
- Angular Router
- Angular Reactive Forms
- Angular HTTP Client
- RxJS

## Funcionalidades

- Cadastro, edição, listagem e exclusão de matérias-primas;
- Cadastro, edição, listagem e exclusão de produtos;
- Definição da composição de cada produto;
- Validação de regras de negócio;
- Cálculo automático do melhor plano de produção;
- Exibição do valor total de venda;
- Exibição das sobras de matérias-primas após o cálculo;
- Interface web integrada com a API REST.

## Estrutura do projeto

```text
industrial-production-optimizer/
├── backend/
│   └── API REST desenvolvida com Spring Boot
├── frontend/
│   └── Interface web desenvolvida com Angular
└── README.md
```

## Arquitetura

```mermaid
flowchart LR
    U[Usuário] --> F[Angular]
    F -->|HTTP / JSON| C[Spring MVC Controllers]
    C --> S[Services]
    S --> R[Spring Data JPA]
    R --> D[(PostgreSQL)]
    M[Flyway] --> D
```

A API separa controllers, serviços, DTOs, entidades e repositórios. A interface possui rotas para dashboard, matérias-primas, produtos e plano de produção.

## Estratégia de otimização

O serviço `ProductionOptimizationService` utiliza busca recursiva de combinações inteiras com poda por viabilidade de estoque. Calcula limites individuais por produto, descarta combinações parciais inviáveis e compara o valor total de venda usando `BigDecimal`. Em caso de empate, prioriza o maior número de unidades. A transação é somente leitura.

Exemplo baseado no teste unitário existente: com 10 unidades de madeira, um produto de R$ 1.000 consome 10 unidades, enquanto outro de R$ 600 consome 5. O plano escolhe duas unidades do segundo produto, totalizando R$ 1.200.

**Limitação:** a busca combinatória pode crescer rapidamente com o número de produtos e quantidades possíveis. Não há benchmark de escala nesta documentação. O objetivo é valor de venda, não lucro líquido.

## Regras principais

### Matérias-primas

Cada matéria-prima possui:

- Código;
- Nome;
- Quantidade disponível em estoque;
- Unidade de medida.

### Produtos

Cada produto possui:

- Código;
- Nome;
- Valor de venda;
- Composição com uma ou mais matérias-primas.

A composição define a quantidade necessária de cada matéria-prima para produzir uma unidade do produto.

### Plano de produção

O sistema calcula a melhor combinação de produtos a serem produzidos com base no estoque disponível.

O cálculo considera:

- Estoque atual de cada matéria-prima;
- Quantidade necessária de matéria-prima por produto;
- Valor de venda de cada produto;
- Restrições de estoque;
- Maximização do valor total de venda.

## Como rodar o backend

### Pré-requisitos

- Java 21
- Maven
- PostgreSQL

### Banco de dados

Crie um banco PostgreSQL com o nome:

```text
industrial_production_optimizer
```

Configure localmente `backend/src/main/resources/application-local.properties` (ignorado pelo Git). Não versione senhas reais:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/industrial_production_optimizer
spring.datasource.username=postgres
spring.datasource.password=SUA_SENHA_DO_POSTGRES

spring.jpa.hibernate.ddl-auto=validate
spring.flyway.enabled=true

server.port=8080
```

### Executar a aplicação

Entre na pasta do backend:

```bash
cd backend
```

No Linux ou macOS, execute:

```bash
./mvnw spring-boot:run
```

No Windows, execute:

```powershell
.\mvnw.cmd spring-boot:run
```

A API ficará disponível em <http://localhost:8080>.

### Swagger

A documentação da API pode ser acessada em:

- <http://localhost:8080/swagger-ui.html>
- <http://localhost:8080/swagger-ui/index.html>

## Como rodar o frontend

### Pré-requisitos

- Node.js
- npm

Entre na pasta do frontend:

```bash
cd frontend
```

Instale as dependências:

```bash
npm install
```

Execute o projeto:

```bash
npm start
```

O frontend ficará disponível em <http://localhost:4200>.

## Endpoints principais

### Matérias-primas

```http
GET    /api/raw-materials
POST   /api/raw-materials
GET    /api/raw-materials/{id}
PUT    /api/raw-materials/{id}
DELETE /api/raw-materials/{id}
```

### Produtos

```http
GET    /api/products
POST   /api/products
GET    /api/products/{id}
PUT    /api/products/{id}
DELETE /api/products/{id}
```

### Plano de produção

```http
POST /api/production-plans/calculate
```

## Exemplo de produto

```json
{
  "code": "PRD-001",
  "name": "Mesa Industrial",
  "salePrice": 850.00,
  "compositions": [
    {
      "rawMaterialId": 1,
      "requiredQuantity": 15.000
    },
    {
      "rawMaterialId": 2,
      "requiredQuantity": 20.000
    }
  ]
}
```

## Exemplo de resposta do plano de produção

```json
{
  "items": [
    {
      "productCode": "PRD-001",
      "productName": "Mesa Industrial",
      "quantity": 12,
      "unitSalePrice": 850.00,
      "totalSaleValue": 10200.00
    }
  ],
  "totalProductionUnits": 12,
  "totalSaleValue": 10200.00,
  "remainingRawMaterials": [
    {
      "rawMaterialCode": "MP-001",
      "rawMaterialName": "Aço",
      "initialQuantity": 500.000,
      "usedQuantity": 180.000,
      "remainingQuantity": 320.000,
      "unit": "KG"
    }
  ]
}
```

## Testes

Para executar os testes do backend, entre na pasta correspondente:

```bash
cd backend
```

No Linux ou macOS, execute:

```bash
./mvnw test
```

No Windows, execute:

```powershell
.\mvnw.cmd test
```

Os testes validam principalmente:

- Cadastro de matérias-primas;
- Cadastro de produtos;
- Validações de regras de negócio;
- Cálculo do plano de produção;
- Cenários de estoque insuficiente;
- Escolha da combinação com maior valor total de venda.

## Observações

- O cálculo do plano de produção é uma simulação e não altera o estoque das matérias-primas.
- A exclusão de matérias-primas vinculadas a produtos é bloqueada para manter a integridade dos dados.
- O backend possui validações de negócio e mensagens de erro em português.

## Verificação e próximos passos

- O teste `ProductionOptimizationServiceTest` contém quatro cenários: cálculo, escolha pelo maior valor de venda, ausência de produtos e estoque insuficiente. A existência dos testes foi verificada por inspeção estática; não foram executados nesta revisão.
- Frontend: `npm ci`, `npm run build` e `npm test -- --watch=false` (validar no ambiente local).
- Melhorias propostas: CI para build e testes, benchmark do algoritmo, revisão de segurança e capturas reais da interface. Não são funcionalidades homologadas.
- Utilize dados fictícios e credenciais locais. A autenticação e a prontidão para produção não foram verificadas.

## Autor

[Wastênio da Silva Rocha](https://github.com/wastenio) · [LinkedIn](https://www.linkedin.com/in/wastenio-da-silva-rocha)
