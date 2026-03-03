Para garantir a manutenibilidade e a clareza do projeto **Mercado Livro**,
adotamos os seguintes padrões de codificação. Todo Pull Request será revisado com base nestas diretrizes.

1. Nomenclatura (Naming Conventions)
Usamos o padrão **CamelCase** em quase todo o projeto,
com variações específicas para cada tipo de arquivo:

* Classes e Interfaces: `PascalCase` (ex: `BookService`, `CustomerRepository`).
* Variáveis e Propriedades: `camelCase` (ex: `bookPrice`, `customerEmail`).
* Funções e Métodos: `camelCase` (ex: `findAllActiveBooks()`, `createOrder()`).
* Constantes: `SCREAMING_SNAKE_CASE` (ex: `DEFAULT_PAGE_SIZE`, `MAX_RETRY_ATTEMPTS`).
* Pacotes: `lowercase` e sem caracteres especiais (ex: `com.mercadolivro.services`).

2. Padrões de Projeto (Spring Boot)
Seguimos a arquitetura de camadas padrão:

* **Controller**: Responsável apenas pelo roteamento e validação inicial de entrada.
* **Service**: Onde reside toda a regra de negócio.
* **Repository**: Interface de comunicação com o banco de dados.
* **DTO (Data Transfer Object)**: Usado para entrada e saída de dados da API, evitando expor a Entidade diretamente.
* **Extension Functions (Kotlin)**: Use para converter Models em DTOs e vice-versa (ex: `BookModel.toResponse()`).

3. Idioma do Código
Todo o código (nomes de variáveis, métodos, classes e comentários) deve ser escrito em `Inglês`.

* **Motivo**: Padronização com as bibliotecas do Spring/Kotlin e preparação para o mercado global.
* **Exemplo**: Use `status `em vez de `estado`, `price` em vez de `preco`.

4. Boas Práticas (Clean Code)

* **Funções Pequenas**: Se uma função tem mais de 20 linhas, ela provavelmente faz coisas demais. Tente extrair lógica para funções privadas.
* Nomes Descritivos: Evite nomes genéricos como `data`, `info` ou `x`. Prefira `purchaseDate` ou `customerInfo`.
* Comentários: O código deve ser autoexplicativo. Use comentários apenas para explicar o "porquê" de algo complexo, não o "quê" o código faz.

5. Formatação
* Use a formatação padrão do IntelliJ IDEA (Ctrl + Alt + L).
* Remova imports não utilizados antes de realizar o commit.