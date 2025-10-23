# ☁️ Implementando Stacks com AWS CloudFormation

Este repositório foi criado como parte do desafio da DIO para consolidar os conhecimentos adquiridos sobre **AWS CloudFormation**.  
O objetivo é demonstrar, na prática, como criar e gerenciar **stacks automatizadas** na nuvem utilizando o conceito de **Infraestrutura como Código (IaC)**.

## 📚 Tópicos Abordados nas Aulas

Durante o laboratório, foram estudados e aplicados os seguintes conceitos:

1. **O que é AWS CloudFormation**  
   - Entendimento do serviço como ferramenta de automação e provisionamento de infraestrutura.  
   - Conceito de *templates* e *stacks* como base da Infraestrutura como Código.

2. **Criando Stacks no AWS CloudFormation**  
   - Implementação prática de uma stack usando um template YAML ou JSON.  
   - Provisionamento automático de recursos AWS (como EC2, VPC, Security Groups, etc).

3. **Criando Stacks de Firewall no CloudFormation**  
   - Configuração de recursos de segurança dentro da stack.  
   - Criação de regras e políticas de firewall automatizadas via template.

4. **Entendendo o Desafio**  
   - Aplicação dos conceitos em um projeto prático e documentação do aprendizado em um repositório GitHub.


## 🎯 Objetivos de Aprendizagem

Ao concluir este desafio, foi possível:

- Aplicar os conceitos aprendidos em um ambiente prático;  
- Documentar processos técnicos de forma clara e estruturada;  
- Utilizar o **GitHub** como ferramenta de registro e compartilhamento técnico;  
- Compreender a importância da **Infraestrutura como Código (IaC)** no gerenciamento de ambientes na nuvem.


## 🛠️ Tecnologias Utilizadas

- **AWS CloudFormation** → para criação e gerenciamento das stacks;  
- **Amazon EC2 / VPC / Security Groups** → recursos provisionados pelas stacks;  
- **AWS Management Console** → para visualização e testes;  
- **GitHub** → para versionamento e documentação do projeto.


## 🧩 Estrutura do Projeto

O projeto foi desenvolvido com base em templates YAML que descrevem os recursos a serem criados na AWS.  
Cada template define parâmetros, recursos e saídas da stack, tornando o processo automatizado e reproduzível.

1. Criação de uma stack principal com EC2 e VPC.  
2. Adição de regras de segurança simulando um firewall.  
3. Testes e monitoramento da execução.  
4. Documentação e registro do processo neste repositório.


## 💭 Insights e Aprendizados

Durante o desafio, foi possível entender que o **AWS CloudFormation** facilita a criação e o gerenciamento de infraestrutura na nuvem de forma **automatizada, segura e padronizada**.  
Com ele, é possível:
- Reduzir erros manuais de configuração;  
- Garantir consistência entre ambientes;  
- Versionar e reaproveitar templates em múltiplos projetos;  
- Integrar a infraestrutura ao fluxo de desenvolvimento (DevOps).

Essa prática reforçou a importância da **automação e documentação** para manter ambientes em nuvem mais eficientes e escaláveis.


## 🔗 Referências

- [AWS CloudFormation - Documentação Oficial](https://docs.aws.amazon.com/cloudformation/)  
- [GitHub Docs - Guia de Markdown](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github)  
- [Formação GitHub Certification - GitBook](https://gitbook.io/)  
- [DIO - Formação AWS Cloud](https://www.dio.me/)


## ✨ Conclusão

Este laboratório foi fundamental para entender na prática o poder da **Infraestrutura como Código (IaC)** através do **AWS CloudFormation**, permitindo automatizar a criação de recursos, stacks e regras de segurança na nuvem.

📚 *Desafio proposto pela Digital Innovation One (DIO).*  
👩‍💻 *Desenvolvido por Jully Serra.*
