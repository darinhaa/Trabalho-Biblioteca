# 📚 Sistema de Gerenciamento de Biblioteca

## 📌 Tema do Projeto
Banco de dados relacional para um **Sistema de Empréstimos de Biblioteca**.

## 📝 Descrição do Problema Modelado
Uma biblioteca precisa organizar acervo, usuários e controlar empréstimos. O modelo inclui:
- Catálogo de livros e categorias;
- Autores e a relação N:N entre livros e autores;
- Exemplares físicos (cópias) e sua disponibilidade;
- Usuários e empréstimos com datas e status.

## 🏗️ Entidades e Relacionamentos
- **Categoria (1:N) Livro**
- **Livro (N:N) Autor** via `LivroAutor`
- **Livro (1:N) Exemplar`
- **Exemplar (1:N) Emprestimo**
- **Usuario (1:N) Emprestimo**
