# TesteBenner

> Uma API desenvolvida para gerenciar o fluxo de veículos dentro de um estacionamento.

Este projeto foi desenvolvido como parte do desafio técnico da plataforma Coodesh.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

* **Linguagem:** C#
* **Framework:** .NET 8 (ASP.NET Core MVC)
* **Banco de Dados:** SQLite
* **ORM:** Entity Framework Core

---

## 🚀 Como Instalar e Executar o Projeto

Siga as instruções abaixo para configurar o ambiente e rodar a aplicação localmente.

### 📋 Pré-requisitos

Antes de começar, você vai precisar instalado em sua máquina:
* SDK do .NET 8
* IDE Visual Studio (ou VS Code)
* Git

### 🔧 Passo a Passo

1. **Clonar o repositório:**
   ```bash
   git clone [https://github.com/MarianiReis/TesteBenner.git](https://github.com/MarianiReis/TesteBenner.git)
   cd TesteBenner
   ```

2. **Instalar as dependências do projeto:**
   dotnet add package Microsoft.EntityFrameworkCore --version 8.0.*
   dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version 8.0.*
   dotnet add package Microsoft.EntityFrameworkCore.Tools --version 8.0.*

3. **Atualizar o Banco de Dados (Migrations):**
   dotnet ef database update

4. **Executar a aplicação:**

   dotnet run




> This is a challenge by Coodesh
