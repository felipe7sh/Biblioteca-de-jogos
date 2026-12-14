# 🎮 Biblioteca de Jogos

Uma aplicação web desenvolvida em **ASP.NET Core MVC** para gerenciamento e catalogação de jogos.

---

## 📋 Sobre o Projeto

O **Biblioteca de Jogos** permite organizar sua coleção pessoal de games, facilitando o controle de títulos, plataformas, gêneros e status de progresso.

### ✨ Funcionalidades
- [ ] Cadastro de novos jogos (Título, Gênero, Plataforma, etc.)
- [ ] Listagem e visualização detalhada dos jogos cadastrados
- [ ] Edição de informações dos títulos
- [ ] Exclusão de jogos da biblioteca

---

## 🚀 Tecnologias Utilizadas

Este projeto foi desenvolvido com as seguintes tecnologias:

- **[C#](https://microsoft.com)**
- **[ASP.NET Core MVC](https://microsoft.com)**
- **[Entity Framework Core](https://microsoft.com)**
- **HTML5, CSS3 & Bootstrap** 
- **Banco de Dados:SQL Server**

---

## ⚙️ Como Executar o Projeto

### Pré-requisitos
Antes de começar, certifique-se de ter instalado em sua máquina:
- [.NET SDK](https://microsoft.com) (versão 8.0 ou superior)
- [Git](https://git-scm.com)
- Um editor de código de sua preferência (ex: [Visual Studio 2022](https://microsoft.com) ou [VS Code](https://visualstudio.com))

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd Biblioteca-de-jogos/jogosmvc
   ```

3. **Restaure as dependências:**
   ```bash
   dotnet restore
   ```

4. **Configure o banco de dados (se aplicável):**
   *Atualize a string de conexão no arquivo `appsettings.json` e execute as migrations:*
   ```bash
   dotnet ef database update
   ```

5. **Execute a aplicação:**
   ```bash
   dotnet run
   ```

6. **Acesse no navegador:**
   Abra o endereço exibido no terminal (geralmente `http://localhost:5000` ou `https://localhost:5001`).

---

## 📁 Estrutura de Pastas

```text
Biblioteca-de-jogos/
├── jogosmvc/
│   ├── Controllers/      # Controladores da aplicação
│   ├── Models/           # Modelos de dados e entidades
│   ├── Views/            # Páginas Razor (.cshtml)
│   ├── wwwroot/          # Arquivos estáticos (CSS, JS, imagens)
│   └── Program.cs        # Ponto de entrada e configurações
└── jogosmvc.slnx         # Arquivo de solução do projeto
```

---

## 📸 Capturas de Tela

<img width="1919" height="942" alt="image" src="https://github.com/user-attachments/assets/e817b45a-d33e-41c2-91a4-5eb1dfe7ea97" />
<img width="1919" height="945" alt="image" src="https://github.com/user-attachments/assets/e2b98582-f847-4fe3-85ba-7faf4536d2a6" />

---

## 👨‍💻 Autor

Desenvolvido por **[felipe sá](https://github.com/felipe7sh)**.
