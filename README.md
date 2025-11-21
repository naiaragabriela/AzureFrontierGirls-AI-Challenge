# AzureFrontierGirls-AI-Challenge
Build My First Copilot Challenge (Foundry Edition)

# 📝 Introdução
 Este projeto foi desenvolvido para entrega do Challenge do curso Azure Frontier Girls realizado pela We WoMakersCode. Com a criação de um agente dentro do Azure AI Foundry.
 
# :computer: Descrição do Agente 
Este projeto implementa um Agente de IA para apoiar a retenção de clientes em agências de viagem. O agente atua como um Assistente de Marketing que usa o histórico de viagens do cliente para sugerir e-mails de acompanhamento personalizados. 

# :dart: Objetivo do Agente
O agente tem como objetivo sugerir novos destinos e promoções aos clientes da agência, enviando e-mails personalizados com base na lista de clientes e em seu histórico de compras. Ele utiliza o Azure para pré-processar os dados de viagens e o Foundry para orquestrar um follow up individualizada, recomendando destinos relevantes de acordo com o perfil e o histórico de cada cliente.

# 🧱 Arquitetura e fluxo de Execução 
O fluxo de trabalho do agente será o seguinte: 
<img width="1405" height="861" alt="image" src="https://github.com/user-attachments/assets/b5e7e10a-26af-4507-ae65-25b07649a4b7" />


1- Entrada de dados (Travel Purchase List) - Arquivo de dados contendo o nome, telefone, email, origem e destino da viagem, data da viagem

2- Processamento do arquivo - Arquivo enviado para um cointainer no Azure Blob Storage

3- Agente Foundry - O usuário interage com o agente, fornecendo o nome do cliente para enviar o e-mail

4- Ativação funcional  - O agente reconhece a intenção do usuário e chama a ação funcional

5- Ação Funcional - A função, codificada no foundry, utiliza o nome do cliente e o destino da viagem para criar o e-mail

6- E-mail enviado - Promoção de viagem enviada ao cliente



# ⚙️ Roteiro de Implementação e Passo a Passo

## 1- Configuração do azure
Criação do grupo de recursos: <img width="2543" height="1054" alt="image" src="https://github.com/user-attachments/assets/4a857014-aee3-4ab1-8294-53b3537ccb5a" />
Foi criado um grupo de recursos chamado Travel Agents usando o acrônimo da Azure, também foi escolhida a reigão do Canadá para criar esse recurso, conforme a figura abaixo:
<img width="2539" height="1257" alt="image" src="https://github.com/user-attachments/assets/65d403b6-590a-4603-9255-1fc626d8ec17" />
Foram criadas tags owner e purpose <img width="2559" height="1259" alt="image" src="https://github.com/user-attachments/assets/a61eaeea-b33e-407b-afee-033e837bd03b" />
Foi revisado e criado o grupo de recursos
<img width="2539" height="1255" alt="image" src="https://github.com/user-attachments/assets/527d3db8-5ca7-4456-a6e6-5ea97dd06908" />
<img width="2551" height="1258" alt="image" src="https://github.com/user-attachments/assets/6db49b6f-62e1-4cc3-98bb-e31dcbeff0bc" />
Entro dentro do grupo de recursos:
<img width="2551" height="1255" alt="image" src="https://github.com/user-attachments/assets/a8469e20-6c6c-44fd-9c41-091a9cc91b79" />

## 2- Preparação do Agente no Foundry
Vou criar o azure foundry: 
<img width="2557" height="1277" alt="image" src="https://github.com/user-attachments/assets/4fb4c4db-ecdf-4804-8b92-7f677c632cc5" />
Para criar o foundry também utilizei um acrônimo aif para criar o nome do foundry resource, e o acrônimo proj para criar o nome do projeto, conforme mostrado abaixo:
<img width="2555" height="1250" alt="image" src="https://github.com/user-attachments/assets/128689f3-55c3-448f-a0b8-cf0c43d1ae0a" />
Foi criado a storage, com valores padrão: 
<img width="2527" height="1248" alt="image" src="https://github.com/user-attachments/assets/3cecb2f1-ac47-4a8d-9ad1-fb9c3558ff15" />
Selecionado as redes:
<img width="2556" height="1254" alt="image" src="https://github.com/user-attachments/assets/de0880d0-f933-4bca-84a6-5e5ec320bce7" />
Selecionado o tipo de usuário:
<img width="2553" height="1247" alt="image" src="https://github.com/user-attachments/assets/72c79b15-7960-4d31-94c6-8215613a3db6" />
A encriptação foi deixada a padrão:
<img width="2557" height="1253" alt="image" src="https://github.com/user-attachments/assets/a0924edc-20c4-4a1e-aa14-501e323536ea" />
Foi colocado as tags:
<img width="2546" height="1244" alt="image" src="https://github.com/user-attachments/assets/6bac2d9c-c563-4330-bb9c-627d45e6e859" />
Revisado e criado o Foundry:
<img width="2559" height="1261" alt="image" src="https://github.com/user-attachments/assets/f5025443-5aa5-4982-a843-a692a55fd915" />
Começou a fazer a implementação:
<img width="2555" height="1249" alt="image" src="https://github.com/user-attachments/assets/8c99c402-25b2-4e69-9c79-b216552cd490" />
<img width="2550" height="1273" alt="image" src="https://github.com/user-attachments/assets/87dc0338-78d6-4745-b1ac-880641d7ade1" />
Entro no projeto e vou para o portal da Foundry 
<img width="2552" height="1190" alt="image" src="https://github.com/user-attachments/assets/0d3366a6-760a-4ccf-8487-345f82d172ea" />
<img width="2556" height="1272" alt="image" src="https://github.com/user-attachments/assets/44b1d435-286d-414d-9212-c5849960a4e2" />


## 3- Criação do Agente no Foundry 

## 4- Validação e demonstração

# 📖 Referências 
📌 [Visão Geral do AI Foundry](https://github.com/Miyake-Diogo/AzureFrontierGirls-AI-Challenge/blob/main/Aula%201/Azure_AI_Foundry.md)

📌 [AI Foundry - AI Agent Services](https://github.com/Miyake-Diogo/AzureFrontierGirls-AI-Challenge/blob/main/Aula%202/AI_Agent_Services.md)

📌 [Microsoft Agent Framework](https://github.com/Miyake-Diogo/AzureFrontierGirls-AI-Challenge/blob/main/Aula%203/Agent_Framework.md)

📌 [What is Foundry Agent Service?](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/overview?view=foundry-classic)

# ⭐ Give a Star!!!

🚀 Sinta-se à vontade para  contribuir
Se gostou do projeto, não deixe de deixar uma estrelinha!! 😄
