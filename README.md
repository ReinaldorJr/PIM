# 👥 PIM – Sistema de RH e Folha de Pagamento

Aplicação desktop em **C# (Windows Forms)** com banco **MySQL**, desenvolvida como Projeto Integrado Multidisciplinar (PIM) do curso de Análise e Desenvolvimento de Sistemas da UNIP.

## Funcionalidades

- **Login** de usuários
- **Cadastro de funcionários** com endereço e telefones
- **Controle de frequência** (registro de presença)
- **Folha de pagamento:** cálculo de salário com descontos e geração de demonstrativo

## Tecnologias

![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%206-512BD4?logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows%20Forms-0078D6?logo=windows&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

## Como executar

1. Instale o .NET 6 SDK e um servidor MySQL.
2. Crie o banco `folhadepagamento`.
3. Defina a variável de ambiente `PIM_DB_CONNECTION` com a sua string de conexão, por exemplo `server=127.0.0.1;uid=SEU_USUARIO;pwd=SUA_SENHA;database=folhadepagamento`.
4. Abra `FolhaPagamento.sln` no Visual Studio e execute (F5).

## Estrutura

```
Classes/          # modelos (Funcionario, Folha, Frequencia, Salario...) e acesso a dados (DB.cs)
Login / Menu      # telas de acesso e navegação
Cadastrar_funcionario, Controle_frequencia, Folha_pagamento   # telas do sistema
```

## Autor

**Reinaldo Rodrigues** · [LinkedIn](https://www.linkedin.com/in/reinaldo-rodrigues-12897947/) · [GitHub](https://github.com/ReinaldorJr)
