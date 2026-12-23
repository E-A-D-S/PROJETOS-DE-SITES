# Projetos de sites da faculdade

Três sistemas web em PHP e MySQL feitos em duplas e grupos na faculdade de Sistemas de Informação.

![Estoque do Ateliê Fashion](docs/telas/atelie-estoque.webp)

## Os projetos

### Ateliê Fashion (`atelie fashion/`)

Controle de uma loja de roupas: cadastro de produtos e de clientes, estoque atual com edição e exclusão, e registro de venda com baixa no estoque.

| Menu | Cadastro de produtos |
|---|---|
| ![Menu do ateliê](docs/telas/atelie-menu.webp) | ![Cadastro de produtos](docs/telas/atelie-cadastro.webp) |

### Clínica (`clinica/`)

Cadastro de clientes, agendamento de consultas e busca por paciente, tratamento, data ou forma de pagamento.

| Menu | Consultas |
|---|---|
| ![Menu da clínica](docs/telas/clinica-menu.webp) | ![Listagem de consultas](docs/telas/clinica-consultas.webp) |

### Games (`games/`)

Formulário de cadastro de jogos, com quantidade e valor.

## O que pratiquei

Formulários HTML, conexão com banco via PDO, as operações de inserir, consultar, alterar e excluir, e o trabalho em equipe.

## Tecnologias

PHP 7 (o dump do ateliê foi gerado com PHP 7.1 e MariaDB 10.3), PDO, MySQL/MariaDB e HTML.

## Como rodar

1. Use PHP 7.x com MySQL ou MariaDB (um pacote como o XAMPP da época resolve). No PHP 8, menus, formulários e listagens abrem, mas parte das gravações para com erro no `bindParam`.
2. Crie o banco:
   - `atelie_fashion`: importe `atelie fashion/atelie_fashion.sql` (os dois clientes de exemplo usam o mesmo documento; altere um antes de importar).
   - `games`: importe `games/games.sql`.
   - `cliente` (clínica): não há dump; as tabelas são `cadastro_cliente` e `cadastro_clinica`, com as colunas usadas nos arquivos `cadastrar_cliente.php` e `cadastrar_agenda.php`.
3. Na raiz do repositório:

```bash
php -S localhost:8000
```

Abra, por exemplo, http://localhost:8000/atelie%20fashion/menu.php ou http://localhost:8000/clinica/Menu_clinica.php.

## Sobre o projeto

Trabalhos de faculdade, em dupla e em grupo, desenvolvidos por volta de 2019 e publicados aqui em maio de 2022. São projetos de estudo mantidos como registro; as versões são as da época.

Em 2026 reorganizei o repositório, revisando os dados de exemplo e a documentação, com IA como ferramenta de apoio nessa revisão.
