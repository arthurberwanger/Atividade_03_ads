📚 Biblioteca API

API REST para gerenciamento de biblioteca desenvolvida com Spring Boot, permitindo o cadastro, consulta, busca e remoção de livros e autores.

🚀 Tecnologias Utilizadas

Java 21
Maven
Spring Boot
Spring Web
Spring Data JPA
Spring Validation
Spring Boot DevTools

⚙️ Como Executar o Projeto
Pré-requisitos
Antes de iniciar, certifique-se de ter instalado:
Java 21
Maven (ou utilizar o wrapper incluído no projeto)

▶️ Executando a aplicação
./mvnw spring-boot:run

A aplicação será iniciada em:

http://localhost:8080
📌 Endpoints Disponíveis
📖 Livros

Base URL:

/api/livros
Endpoints

GET /api/livros → Lista todos os livros
GET /api/livros/{id} → Busca livro por ID
GET /api/livros/buscar?titulo=xxx → Busca livros por título
POST /api/livros → Cadastra novo livro
DELETE /api/livros/{id} → Remove livro por ID

Exemplo de JSON para cadastro de livro
{
  "titulo": "Clean Code",
  "autor": "Robert C. Martin",
  "anoPublicacao": 2008,
  "isbn": "9780132350884",
  "disponivel": true
}
✍️ Autores

Base URL:

/api/autores
Endpoints

GET /api/autores → Lista todos os autores
GET /api/autores/{id} → Busca autor por ID
POST /api/autores → Cadastra novo autor
DELETE /api/autores/{id} → Remove autor por ID

Exemplo de JSON para cadastro de autor
{
  "nome": "J.R.R. Tolkien",
  "nacionalidade": "Britânico",
  "dataNascimento": "1892-01-03"
}
🗂️ Dados de Exemplo Pré-Cadastrados
Livros

Dom Casmurro
O Senhor dos Anéis
1984

Autores

Machado de Assis
George Orwell