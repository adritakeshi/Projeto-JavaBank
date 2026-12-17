# JavaBank

Projeto de estudo em Java que explora operações bancárias com persistência em MySQL via JDBC.

## Tecnologias

- Java
- JDBC
- MySQL

## Requisitos

- JDK
- MySQL com o schema `SistemaBancario` configurado
- Driver JDBC do MySQL disponível no classpath/IDE

## Configuração

Defina as variáveis de ambiente antes de executar a aplicação:

```bash
export DB_URL="jdbc:mysql://localhost:3306/SistemaBancario"
export DB_USER="seu_usuario"
export DB_PASSWORD="sua_senha"
```

No Windows PowerShell, use `$env:DB_URL`, `$env:DB_USER` e `$env:DB_PASSWORD`.

Configure o schema e as tabelas esperadas pelo código no MySQL e execute `src/Main.java` pela sua IDE, com o driver JDBC configurado. O programa apresenta um menu de operações no terminal.

> Não armazene credenciais no código nem as envie ao Git. Se uma senha real já foi publicada, troque-a: apagar ou alterar o arquivo não remove versões anteriores do histórico do Git.