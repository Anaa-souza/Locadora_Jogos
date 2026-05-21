# 🎮 GamerZone — Sistema de Locadora de Jogos

<p align="center">
  <img src="https://img.shields.io/badge/PHP-7.4%20%7C%208.x-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP Version">
  <img src="https://img.shields.io/badge/Bootstrap-v5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap Version">
  <img src="https://img.shields.io/badge/Paradigma-POO-blue?style=for-the-badge" alt="POO">
</p>

---

## 📝 Sobre o Projeto

O **GamerZone** é um sistema web moderno para gerenciamento e locação de jogos de videogame e computador. Desenvolvido em **PHP estruturado sob o paradigma de Orientação a Objetos (POO)**, o sistema utiliza **Bootstrap 5** para fornecer uma interface fluida, responsiva e amigável.

A aplicação simula o dia a dia de uma locadora de games, controlando o catálogo por plataforma, calculando automaticamente o valor das diárias de aluguel e gerenciando as permissões do sistema com base no perfil do usuário conectado. 

> 💾 **Persistência de Dados:** O sistema não necessita de um banco de dados tradicional (SQL). Toda a persistência é feita de forma leve e rápida através de arquivos de dados estruturados em formato **JSON**.

---

## 🚀 Principais Funcionalidades

### 👥 Controle de Acesso por Perfil
O sistema possui dois níveis de permissões rigidamente controlados pela camada de autenticação:

| Funcionalidade | 👑 Administrador (`admin`) | 🕹️ Cliente Comum (`usuario`) |
| :--- | :---: | :---: |
| Visualizar Catálogo de Jogos | ✅ Sim | ✅ Sim |
| Calcular Previsão de Preço | ✅ Sim | ✅ Sim |
| Alugar um Jogo | ✅ Sim | ❌ Não |
| Devolver um Jogo | ✅ Sim | ❌ Não |
| Cadastrar Novos Jogos | ✅ Sim | ❌ Não |
| Excluir Jogos do Sistema | ✅ Sim | ❌ Não |

### 📊 Regras de Negócio e Precificação
O valor das locações é calculado dinamicamente com base nos dias pretendidos e na plataforma do jogo:

* **🕹️ Jogo de Console (PS5, Xbox, Switch):** Taxa fixa de **R$ 15,00 / dia** (Devido ao custo de mídias físicas e licenças restritas).
* **💻 Jogo de PC:** Taxa fixa de **R$ 10,00 / dia**.

---

## 🧬 Arquitetura de Código & Pilares POO

Este projeto foi desenhado seguindo as melhores práticas de desenvolvimento, utilizando padrões de projeto e conceitos fundamentais de POO exigidos no meio acadêmico:

1.  **Abstração:** Criação da classe abstrata mãe `Jogo`, que serve de molde para as categorias reais do sistema.
2.  **Herança:** As classes `Console` e `Pc` herdam os atributos e métodos base de `Jogo`, evitando duplicidade de código.
3.  **Polimorfismo:** O método abstrato `calcularAluguel()` é implementado de formas diferentes nas classes filhas, respeitando a regra de preço de cada plataforma.
4.  **Contratos (Interfaces):** Uso da Interface `Locavel` para isolar e garantir as regras obrigatórias de comportamento de um item alugável (`alugar()`, `devolver()`).
5.  **Autoloading (PSR-4):** Gerenciamento e carregamento automático das classes através de Namespaces configurados no `composer.json`.

---

## 📂 Estrutura do Diretório

```text
📂 locadora-jogos/
├── 📂 config/
│   └── 📄 config.php          # Constantes do sistema (Preços e caminhos de arquivos)
├── 📂 data/
│   ├── 📄 jogos.json          # Banco de dados Mock dos games cadastrados
│   └── 📄 usuarios.json       # Banco de dados Mock dos usuários e senhas (criptografadas)
├── 📂 interfaces/
│   └── 📄 Locavel.php         # Interface de regras para locação
├── 📂 models/
│   ├── 📄 Jogo.php            # Classe abstrata base
│   ├── 📄 Console.php         # Especialização para jogos de console
│   └── 📄 Pc.php              # Especialização para jogos de computador
├── 📂 services/
│   ├── 📄 Auth.php            # Serviço de autenticação, login, logout e sessão
│   └── 📄 Locadora.php        # Gerenciador do catálogo e manipulação do arquivo JSON
├── 📂 views/
│   └── 📄 template.php        # Interface visual HTML/CSS integrada com Bootstrap 5
├── 📂 public/
│   ├── 📄 index.php           # Controlador principal (Controller)
│   ├── 📄 login.php           # Tela de autenticação dos usuários
│   └── 📄 gerar_senha.php     # Script utilitário para gerar hashes seguros Bcrypt
├── 📄 composer.json           # Configuração de Namespaces e Autoloading (PSR-4)
└── 📄 README.md               # Documentação do projeto
