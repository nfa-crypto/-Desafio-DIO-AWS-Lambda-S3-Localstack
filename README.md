# 🚀 Desafio DIO — AWS Lambda + S3 + Localstack
Este laboratório tem como objetivo consolidar seus conhecimentos em tarefas automatizadas com AWS Lambda e Amazon S3.  

---

### 🧩 Descrição do Desafio
Este laboratório tem como objetivo **consolidar seus conhecimentos em tarefas automatizadas com AWS Lambda e Amazon S3**.  
O entregável é um **repositório organizado** contendo anotações, comandos e insights adquiridos durante a prática — servindo como material de apoio para estudos e futuras implementações.

Nesta atividade, exploramos a **automação de infraestrutura local com o Localstack**, simulando serviços AWS (S3, Lambda, DynamoDB e API Gateway) para testar a integração entre eles.  
O foco é aplicar conceitos de **infraestrutura como código (IaC)**, **event-driven architecture** e **automação serverless**.

---


## ☁️ Ferramentas Utilizadas

- **AWS CLI**  
- **Localstack** (simulador local da AWS)    
- **Docker**  
- **GitHub**  
- **PowerShell**  
- **DynamoDB Local / NoSQL Workbench** (para consultas)

---

### 🧰 Explicando as Ferramentas

#### ⚙️ AWS CLI (Command Line Interface)
A **AWS CLI** é a ferramenta de linha de comando oficial da Amazon Web Services.  
Ela permiter escrever scripts  para automatização de tarefas, comom iniciar instancias ou criar bucket S3.

---

#### 🧱 Localstack *(Simulador local da AWS)*
O **Localstack** é uma ferramenta que **emula os principais serviços da AWS** no seu computador.  
É uma ferramenta Open Source que simula localmente a AWS. Sendo possível testar aplicações que usam Lambda, S3, DynamoDB e API Gateway sem precisar estar conectado à nuvem real, economizando custos e tornando o desenvolvimento mais rápido.

---

#### 🐳 Docker
O **Docker** é uma plataforma que permite **executar aplicações em ambientes isolados**, chamados *containers*.  
No desafio, o Docker é usado para rodar o **Localstack**, simulando os serviços da AWS localmente e garantindo que tudo funcione igual ao ambiente real.

---

#### 💻 GitHub
O **GitHub** é uma plataforma para **armazenar, versionar e compartilhar projetos**.  
Aqui, ele é usado para hospedar o código, documentar o processo e criar um portfólio técnico com o progresso do aprendizado.

---

#### 🧾 PowerShell
São **terminais de comando** utilizados para executar scripts e comandos da AWS CLI.  
- **PowerShell** é usado em sistemas Windows.  


---

#### 🗄️ DynamoDB Local / NoSQL Workbench
O **DynamoDB Local** é uma versão local do banco de dados NoSQL da AWS.  
Já o **NoSQL Workbench** é uma ferramenta gráfica que facilita a **visualização, consulta e gerenciamento dos dados** armazenados.  
Eles permitem testar e validar o fluxo do Lambda sem precisar acessar o serviço na nuvem.

---


## ⚙️ Passos de Configuração com Localstack

### 🧩 1. Instalação do Localstack

Baixe e instale conforme a documentação oficial:
- [Localstack - Getting Started](https://docs.localstack.cloud/getting-started/installation/)
- [Localstack Desktop](https://docs.localstack.cloud/user-guide/tools/localstack-desktop/)
<img width="1882" height="857" alt="Local_Stack" src="https://github.com/user-attachments/assets/7507b2f9-662d-4ccf-a20c-9b563ed1f268" />


Verifique a instalação PowerShell:
localstack --version
<img width="1669" height="881" alt="Captura de tela 2025-11-02 223315" src="https://github.com/user-attachments/assets/2a8526fa-a93d-4981-b161-f289d0aae79b" />
--

### 🧠 Aprendizados

- Uso do Localstack para simular serviços AWS localmente;
- Integração entre S3, Lambda e DynamoDB;
- Criação e exposição de API Gateway;
- Prática de infraestrutura como código (IaC);
- Conceitos de arquitetura serverless e event-driven;
- Versionamento e documentação técnica no GitHub.

---
👩‍💻 Desenvolvido como parte do desafio da **Digital Innovation One (DIO)**.

