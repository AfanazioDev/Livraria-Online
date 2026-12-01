## 📌 Pré-requisitos

Antes de instalar o projeto, é necessário possuir:

- PHP 7.4 ou superior.
- MySQL 5.7+ ou MariaDB.
- Apache habilitado.
- PDO com suporte ao MySQL.
- Navegador atualizado.
- XAMPP, WAMP, Laragon ou servidor equivalente.

---

## 🚀 Instalação

### 1. Baixe ou clone o projeto

```bash
git clone https://github.com/SEU-USUARIO/livraria-online.git
```

Ou baixe o projeto diretamente pelo GitHub.

### 2. Copie para o servidor local

Caso esteja utilizando XAMPP, coloque a pasta do projeto dentro de:

```text
C:\xampp\htdocs\livraria-online
```

### 3. Inicie o servidor

No painel do XAMPP, inicie:

- Apache
- MySQL

### 4. Acesse o projeto

Abra o navegador e acesse:

```text
http://localhost/livraria-online/
```

---

## ⚙️ Configuração

### Configuração do banco de dados

Abra o arquivo `conexao.php` e configure os dados de conexão ao MySQL.

```php
<?php

$host = 'localhost';
$dbname = 'livraria_online';
$user = 'root';
$password = '';

try {
    $pdo = new PDO(
        "mysql:host=$host;dbname=$dbname;charset=utf8mb4",
        $user,
        $password
    );

    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    $pdo->setAttribute(PDO::ATTR_DEFAULT_FETCH_MODE, PDO::FETCH_ASSOC);

} catch (PDOException $e) {
    die("Erro na conexão com o banco de dados.");
}
```

### Criando o banco de dados

1. Acesse o phpMyAdmin.
2. Crie um banco de dados chamado `livraria_online`.
3. Importe o arquivo `database.sql`.
4. Verifique se as tabelas foram criadas corretamente.

---

## 📖 Como Usar

### 🌐 Área Pública

A página inicial permite que os visitantes:

1. Visualizem os livros disponíveis.
2. Pesquisem livros pelo título.
3. Pesquisem livros pelo nome do autor.
4. Filtrarem livros por categoria.
5. Naveguem pelo catálogo responsivo.

### ⚙️ Painel Administrativo

O painel administrativo permite:

1. Cadastrar novos livros.
2. Informar título, autor e categoria.
3. Adicionar descrição do livro.
4. Enviar a imagem da capa.
5. Visualizar os livros cadastrados.
6. Excluir livros do catálogo.

---

## 📱 Responsividade

O sistema foi desenvolvido para se adaptar a diferentes tamanhos de tela.

| Dispositivo | Resolução |
|---|---|
| Desktop | ≥ 901px |
| Tablet | 601px até 900px |
| Celular | ≤ 600px |
| Celulares pequenos | ≤ 380px |

A interface utiliza CSS responsivo, Grid Layout, Flexbox e Media Queries para garantir uma experiência de navegação adequada.

---

## 🗄️ Banco de Dados

O sistema utiliza MySQL ou MariaDB para armazenar as informações dos livros.

### Estrutura sugerida da tabela `livros`

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | INT | Identificador do livro |
| `titulo` | VARCHAR | Título do livro |
| `autor` | VARCHAR | Nome do autor |
| `categoria` | VARCHAR | Categoria do livro |
| `descricao` | TEXT | Descrição do livro |
| `capa` | VARCHAR | Caminho da imagem |
| `data_cadastro` | TIMESTAMP | Data de cadastro |

---

## 🔌 API Endpoints

O sistema utiliza PHP para processar solicitações AJAX por meio da Fetch API.

| Endpoint | Método | Descrição |
|---|---|---|
| `api/listar_livros.php` | GET | Lista os livros cadastrados |
| `api/buscar_livros.php` | GET | Pesquisa livros por título ou autor |
| `api/cadastrar_livro.php` | POST | Cadastra um novo livro |
| `api/excluir_livro.php` | POST | Exclui um livro cadastrado |

> Os endpoints acima representam uma estrutura sugerida de organização da API. Os nomes e métodos devem corresponder aos arquivos efetivamente implementados no projeto.

---

## 🔒 Segurança

O projeto deve utilizar boas práticas de segurança, incluindo:

- PDO com Prepared Statements para consultas SQL.
- Validação dos dados enviados pelo usuário.
- Validação de arquivos enviados por upload.
- Restrição dos formatos de imagem permitidos.
- Proteção contra SQL Injection.
- Escape de conteúdo HTML para prevenir XSS.
- Controle de acesso ao painel administrativo.
- Proteção contra exclusões não autorizadas.

---

## 🖼️ Screenshots

Adicione capturas de tela do projeto para demonstrar sua interface e funcionalidades.

```text
screenshots/
├── pagina-inicial.png
├── catalogo-livros.png
├── busca-livros.png
└── painel-administrativo.png
```

### Página Inicial

Adicione uma captura de tela da página principal da livraria.

### Catálogo de Livros

Adicione uma captura de tela mostrando a organização dos livros em grid.

### Painel Administrativo

Adicione uma captura de tela do painel de gerenciamento de livros.

---

## 🔮 Melhorias Futuras

- [ ] Sistema de autenticação administrativa.
- [ ] Recuperação de senha.
- [ ] Paginação do catálogo.
- [ ] Ordenação por título e autor.
- [ ] Filtro avançado por categorias.
- [ ] Página individual para cada livro.
- [ ] Sistema de favoritos.
- [ ] Integração com API de livros.
- [ ] Melhorias na acessibilidade.
- [ ] Otimização das imagens.
- [ ] Implementação de sistema de avaliações.

---

## 🤝 Contribuição

Contribuições são bem-vindas!

1. Faça um Fork do projeto.
2. Crie uma branch para sua funcionalidade.

```bash
git checkout -b minha-funcionalidade
```

3. Faça suas alterações.
4. Envie um Commit.

```bash
git commit -m "Adiciona nova funcionalidade"
```

5. Envie para o GitHub.

```bash
git push origin minha-funcionalidade
```

6. Abra um Pull Request.

---

## 📄 Licença

Este projeto está licenciado sob a licença MIT.

Você pode utilizar, modificar, distribuir e adaptar o projeto, respeitando os termos da licença.

---

## 👨‍💻 Autor

**AfanazioDev**

Desenvolvido por AfanazioDev.

- **Desenvolvedor:** Afanazio Gutterrez
- **Projeto:** Livraria Online
- **Tecnologias:** HTML5, CSS3, JavaScript, PHP, AJAX e MySQL.

---

<p align="center">
  <strong>CRIADO POR AFANAZIODEV 2026</strong>
</p>
