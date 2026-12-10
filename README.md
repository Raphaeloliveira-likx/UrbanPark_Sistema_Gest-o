# UrbanPark — Sistema de Gestão de Estacionamento

Projeto de estudo em C# para a gestão de um estacionamento, com backend e telas em Windows Forms para registrar a entrada e a saída de veículos e acompanhar as movimentações e as vagas.

## O que o projeto faz

Sistema para controlar a operação de um estacionamento: registra quando um veículo entra, quando sai e quais vagas estão em uso, guardando o histórico de movimentações no banco de dados. O projeto está dividido em:

- `BackUrbanPark` — backend: `Model` (Vaga e os DTOs DadosEntradaVeiculo, DadosSaidaVeiculo e Movimentacao), `Repository` (Banco, EntradaRepository, SaidaVeiculoRepository, VagaRepository e MovimentacaoRepository) e `Utils`
- `FrmUrbanPark` — telas em Windows Forms: Form1, RegistrarEntrada e RegistrarSaida
- `UrbanParkGerenciamento.sln` — solução do projeto

## Tecnologias utilizadas

- **C#** — Windows Forms
- **MySQL / MariaDB** — banco de dados `urbanpark`
- **MySqlConnector** — acesso ao banco de dados

## Principais funcionalidades

- Registro de entrada de veículos
- Registro de saída de veículos
- Controle de vagas do estacionamento
- Registro e consulta de movimentações (entradas e saídas)

## Como executar

1. Instale o .NET SDK (com suporte a Windows Forms) e um servidor MySQL/MariaDB.
2. Crie o banco de dados `urbanpark` e as tabelas do projeto.
3. Defina a variável de ambiente DB_CONNECTION_STRING com a conexão do MySQL/MariaDB antes de executar o projeto.
4. Abra `UrbanParkGerenciamento.sln` no Visual Studio e execute o projeto `FrmUrbanPark`.
