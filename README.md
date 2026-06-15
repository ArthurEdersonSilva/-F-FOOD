# CP1_Engenharia_de_Software  
# 🍔 F-FOOD

## 🛠️ Tecnologias Utilizadas

<div align="center">

![Python](https://img.shields.io/badge/python-%233776AB.svg?style=for-the-badge&logo=python&logoColor=white)
![CustomTkinter](https://img.shields.io/badge/CustomTkinter-%232d3238.svg?style=for-the-badge&logo=visual-studio-code&logoColor=61dafb)
![Supabase](https://img.shields.io/badge/Supabase-%233ECF8E.svg?style=for-the-badge&logo=supabase&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)

</div>
---

## 📌 Descrição do Problema
Os pedidos na cantina são realizados de forma manual, tornando o processo sujeito a erros, atrasos e filas longas. Isso impacta diretamente os alunos, que possuem pouco tempo de intervalo, gerando frustração e perda de tempo. Além disso, os funcionários enfrentam dificuldades para organizar e processar os pedidos de forma eficiente.

---

## 🚀 Solução Proposta
O **F-FOOD** é um aplicativo mobile integrado ao sistema da FIAP que permite:

- Visualizar o cardápio da cantina  
- Selecionar múltiplos itens  
- Realizar o pagamento antecipado  
- Retirar o pedido sem enfrentar filas  

Com isso, o sistema reduz o tempo de espera, melhora a organização e aumenta a eficiência do atendimento.

---

## 🛠️ Tecnologias Utilizadas

- 📱 Frontend: Python
- 🌐 Backend: Python  
- 🗄️ Banco de Dados: Supabase
- 🧑‍💻 Versionamento: Git e GitHub  
- 🎨 Prototipação: Miro e Figma

---

## 🔧 Pré-requisitos
- **Python 3.10 ou superior:** Caso não tenha, baixe em python.org (Marque a opção "Add Python to PATH" durante a instalação).
- **Conexão com a Internet:** Necessária para validar o login e atualizar os pedidos em tempo real.

## ⚙️ Como Executar

```bash
# Clone o repositório
git clone https://github.com/JulianaSandes/CP1_Engenharia_de_Software-.git
```

```bash
# Acesse a pasta
cd Projeto_F-Food
```

```bash
# Abra o seu Terminal ou Prompt de Comando (CMD), navegue até a pasta do projeto e execute o comando abaixo: 
pip install customtkinter supabase 
```

```bash
# *Nota: Se o comando acima falhar, tente usar:*
python -m pip install customtkinter supabase
```
---

## 📂 Estrutura do Projeto

```bash
Projeto_F-Food/
├── backend/            # Contém a lógica de backend do projeto
├── visual/             # Contém os arquivos relacionados ao frontend e interface visual
├── database.py         # Script de configuração e manipulação do banco de dados
├── main.py             # Arquivo principal para execução do projeto
├── _pycache_           # Diretório gerado automaticamente pelo Python para armazenar arquivos compilados
└── README.md           # Documento com informações sobre o projeto
```

---

## 🧩 Funcionalidades Implementadas
- UC01 - Fazer Cadastro
- UC02 - Consultar Cardápio
- UC03 - Realizar Pedido e Pagamento
- UC04 - Gerenciar Fila de Preparo (Status)
- UC05 - Validar Entrega de Pedido
- UC06 - Gerenciar Estoque e Itens
- UC07 - Visualizar Relatórios de Vendas
- UC08 - Gerenciar Usuários e Segurança

---
## 📷 Demonstração do Sistema (Screenshots)

<table align="center" width="100%">
  <tr>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Tela_Login.jpeg" width="100%" alt="Tela Login" />
      <br/><sub><b>Tela Login</b></sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Menu_Usuario.jpeg" width="100%" alt="Menu Usuário" />
      <br/><sub><b>Menu Usuário</b></sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Menu_Usuario1.jpeg" width="100%" alt="Menu Usuário 1" />
      <br/><sub><b>Menu Usuário 1</b></sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Menu_Usuario2.jpeg" width="100%" alt="Menu Usuário 2" />
      <br/><sub><b>Menu Usuário 2</b></sub>
    </td>
  </tr>
  
  <tr>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Menu_Usuario3.jpeg" width="100%" alt="Menu Usuário 3" />
      <br/><sub><b>Menu Usuário 3</b></sub>
    </td>
    <td width="25%"></td>
    <td width="25%"></td>
    <td width="25%"></td>
  </tr>
  
  <tr>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Menu_Gerente.jpeg" width="100%" alt="Menu Gerente" />
      <br/><sub><b>Menu Gerente</b></sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Menu_Gerente1.jpeg" width="100%" alt="Menu Gerente 1" />
      <br/><sub><b>Menu Gerente 1</b></sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Menu_Gerente2.jpeg" width="100%" alt="Menu Gerente 2" />
      <br/><sub><b>Menu Gerente 2</b></sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Menu_Gerente3.jpeg" width="100%" alt="Menu Gerente 3" />
      <br/><sub><b>Menu Gerente 3</b></sub>
    </td>
  </tr>
  
  <tr>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Menu_Cozinha.jpeg" width="100%" alt="Menu Cozinha" />
      <br/><sub><b>Menu Cozinha</b></sub>
    </td>
    <td width="25%"></td>
    <td width="25%"></td>
    <td width="25%"></td>
  </tr>
  
  <tr>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Tela_Login.jpeg" width="100%" alt="Tela Login" />
      <br/><sub><b>Tela Login</b></sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Menu_Cozinha1.jpeg" width="100%" alt="Menu Cozinha 1" />
      <br/><sub><b>Menu Cozinha 1</b></sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/Cadastro_Novos_Usuarios.jpeg" width="100%" alt="Cadastro" />
      <br/><sub><b>Cadastro</b></sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/DB_Cardapio.jpeg" width="100%" alt="DB Cardápio" />
      <br/><sub><b>DB Cardápio</b></sub>
    </td>
  </tr>
  
  <tr>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/DB_Usuarios.jpeg" width="100%" alt="DB Usuários" />
      <br/><sub><b>DB Usuários</b></sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="screenshots/DB_Vendas.jpeg" width="100%" alt="DB Vendas" />
      <br/><sub><b>DB Vendas</b></sub>
    </td>
    <td width="25%"></td>
    <td width="25%"></td>
  </tr>
</table>
---
        
## 👩‍💻 Integrantes
- **Arthur Ederson** (Escolha do tema, levantamento de requisitos, desenvolvimento Python, gravação da demo)
- **Arthur Gouvea** (Escolha do tema, levantamento de requisitos, personas, SRS simplificado)
- **Clara Jullia Kondrasovas** (Escolha do tema, levantamento de requisitos, SRS simplificado)
- **Juliana Sandes** (Escolha do tema, criação do repositório, levantamento de requisitos, documentação)
- **Lucas Cima** (Escolha do tema, board no Miro, levantamento de requisitos, diagramas UML no Miro)

---
## 🔗 Links
- Repositório: https://github.com/JulianaSandes/CP1_Engenharia_de_Software-.git
- Miro: https://miro.com/app/board/uXjVGq5z4lU=/?share_link_id=272181486856
- Vídeo: https://youtu.be/OLF9XOC8TfE


