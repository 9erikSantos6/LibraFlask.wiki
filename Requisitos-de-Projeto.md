# 📘 Documento de Requisitos – **Sistema Marcador de Livros (BookMarker)**

## 🧭 Visão Geral

O sistema será um **marcador de livros com operações CRUD**, desenvolvido com arquitetura **API REST em Flask (Python)** e **frontend em HTML, CSS e JavaScript puro**. O sistema usará **SQLite3** como banco de dados local.  

O objetivo inicial é permitir que usuários gerenciem livros cadastrando, consultando, atualizando e removendo registros. Futuramente, novas funcionalidades serão adicionadas, como marcação de páginas, notas e categorias.

---

## ✅ Requisitos Funcionais

### RF001 – Cadastrar livro  
O sistema deve permitir o cadastro de um novo livro, recebendo os seguintes campos via API:  
- Título (obrigatório)  
- Autor (obrigatório)  
- Ano de publicação (opcional)  
- Gênero (opcional)  
- Sinopse (opcional)

**Regra de negócio**: não devem ser aceitos cadastros com campos obrigatórios em branco.

---

### RF002 – Consultar livros  
O sistema deve permitir que o frontend consulte a lista de livros cadastrados via requisição `GET /livros`.  
- A resposta deve retornar todos os livros em formato JSON.  
- Deve ser possível aplicar filtros por título, autor ou gênero via query params (`?titulo=`, `?autor=`, `?genero=`).  

---

### RF003 – Atualizar informações de um livro  
O sistema deve permitir que o usuário atualize as informações de um livro existente, enviando uma requisição `PUT /livros/<id>`.  
- O sistema deve validar se o ID existe antes de atualizar.  
- Apenas os campos enviados devem ser atualizados (parcial ou total).  

---

### RF004 – Remover um livro  
O sistema deve permitir a exclusão de um livro por meio do endpoint `DELETE /livros/<id>`.  
- Se o ID informado não existir, o sistema deve retornar um erro apropriado (404).

---

### RF005 – Exibir dados no frontend  
O frontend deve consumir os dados da API e exibi-los ao usuário de forma clara, através de:  
- Lista de livros  
- Interface de busca e filtros  
- Interface para edição e exclusão  
- Formulário para adicionar novo livro

---

### RF006 – Validação de dados no frontend  
O frontend deve realizar validações básicas (ex: campos obrigatórios, tipos válidos) antes de enviar dados à API.

---

### RF007 – Comunicação com a API  
Toda ação do usuário (adicionar, buscar, atualizar, remover) no frontend deve ser feita via requisições assíncronas (`fetch`) à API.

---

## 🚫 Requisitos Não Funcionais

### RNF001 – Arquitetura desacoplada  
O frontend e o backend devem ser desenvolvidos de forma desacoplada, se comunicando exclusivamente via requisições HTTP.

---

### RNF002 – Persistência local com SQLite3  
O sistema deve armazenar os dados dos livros de forma persistente usando SQLite3, com um arquivo `.db` local.

---

### RNF003 – Conformidade com REST  
A API deve seguir os princípios RESTful:  
- `GET` para leitura  
- `POST` para criação  
- `PUT`/`PATCH` para atualização  
- `DELETE` para remoção  

---

### RNF004 – Segurança básica  
A API deve:  
- Proteger-se contra injeção de comandos no SQL (usar SQLAlchemy ou statements parametrizados).  
- Validar e sanitizar entradas do usuário.  
- Rejeitar requisições com dados inválidos.  
- Rejeitar métodos HTTP não permitidos.

---

### RNF005 – Interface responsiva e acessível  
A interface HTML/CSS/JS deve ser funcional em diferentes tamanhos de tela (mobile, desktop) e atender boas práticas de acessibilidade (uso de `label`, contraste, navegação por teclado, etc.).

---

### RNF006 – Documentação da API  
A API deve ser documentada com exemplos de uso e formato esperado de requisições e respostas (ex: com Swagger ou README detalhado).

---

### RNF007 – Performance e escalabilidade mínima  
Mesmo com SQLite3, o sistema deve ser capaz de manipular pelo menos algumas centenas de livros sem degradação perceptível de desempenho no frontend.

---

### RNF008 – Estrutura modular do projeto  
O código deve seguir uma estrutura organizada com separação clara entre **modelo (model)**, **controle (controller)** e **apresentação (view/frontend)**.