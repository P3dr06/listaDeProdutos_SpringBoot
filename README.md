# Lista de Produtos — Spring Boot MVC

Aplicação web de cadastro de produtos (CRUD completo) construída com **Java 17 + Spring Boot**, arquitetura em camadas (Controller → Service → Repository), persistência em **MySQL** via Spring Data JPA e views server-side com **Thymeleaf**.

Projeto de estudo/portfólio focado em back-end: validação de entrada, DTOs, injeção de dependência por construtor e containerização com Docker.

## Funcionalidades

- Listar produtos cadastrados
- Cadastrar produto (nome, marca, país de fabricação e preço)
- Editar produto existente
- Excluir produto
- Validação de formulário com Bean Validation (campos obrigatórios, tamanhos, preço > 0) e mensagens de erro na tela
- Mensagens de sucesso após salvar/excluir (padrão Post-Redirect-Get)

## Stack

| Camada | Tecnologia |
|---|---|
| Linguagem | Java 17 |
| Framework | Spring Boot 4.1.2 (Web MVC) |
| Persistência | Spring Data JPA / Hibernate + MySQL |
| Views | Thymeleaf |
| Validação | Jakarta Bean Validation |
| Build | Maven (wrapper incluso) |
| Container | Docker (build multi-stage, JRE 17 Alpine) |
| Utilitários | Lombok |

## Arquitetura

```
src/main/java/com/lab/mvc/springbootlist/
├── controller/   # ProductController — rotas MVC
├── service/      # ProductService — regras e transações
├── repository/   # ProductRepository — Spring Data JPA
├── model/        # Product — entidade JPA
└── dto/          # ProductRequestDTO / ProductResponseDTO (records)
src/main/resources/
├── templates/    # views Thymeleaf
└── application.properties
```

Decisões de projeto:

- **DTOs como `record`** separados de request/response — a entidade JPA não vaza para a view.
- **Injeção por construtor**, sem `@Autowired` em campo.
- **Service transacional** (`@Transactional`) concentrando a lógica; controller só orquestra request/response.
- **Configuração por variáveis de ambiente** (`SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`), pronta para deploy em nuvem.

## Rotas

| Método | Rota | Descrição |
|---|---|---|
| GET | `/products` | Lista de produtos |
| GET | `/products/new` | Formulário de cadastro |
| POST | `/products/save` | Salva (cria ou atualiza, conforme o `id`) |
| GET | `/products/edit/{id}` | Formulário de edição |
| GET | `/products/delete/{id}` | Exclui o produto |

## Como rodar

Pré-requisitos: JDK 17+ e MySQL rodando localmente (ou ajuste as variáveis de ambiente abaixo).

```bash
# 1. Clone
git clone https://github.com/P3dr06/listaDeProdutos_SpringBoot.git
cd listaDeProdutos_SpringBoot

# 2. (Opcional) Configure o banco — os padrões apontam para
#    jdbc:mysql://localhost:3306/sales, usuário root
export SPRING_DATASOURCE_URL="jdbc:mysql://localhost:3306/sales?createDatabaseIfNotExist=true"
export SPRING_DATASOURCE_USERNAME="root"
export SPRING_DATASOURCE_PASSWORD="sua-senha"

# 3. Rode
./mvnw spring-boot:run
```

Acesse `http://localhost:8080/products`. O schema é criado/atualizado automaticamente (`hibernate.ddl-auto=update`).

### Com Docker

```bash
docker build -t lista-produtos .
docker run -p 8080:8080 \
  -e SPRING_DATASOURCE_URL="jdbc:mysql://host.docker.internal:3306/sales?createDatabaseIfNotExist=true" \
  -e SPRING_DATASOURCE_USERNAME="root" \
  -e SPRING_DATASOURCE_PASSWORD="sua-senha" \
  lista-produtos
```

## Autor

**Pedro Stefanin de Andrade** — estudante de ADS (FATEC Mogi Mirim), foco em desenvolvimento back-end e automação.
[LinkedIn](https://www.linkedin.com/in/pedro-stefanin-de-andrade) · [GitHub](https://github.com/P3dr06)
