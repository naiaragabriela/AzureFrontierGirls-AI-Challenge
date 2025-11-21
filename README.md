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
1- Entrada de dados - Arquivo de dados contendo o nome, email, ultima_viagem, data_viagem
2- Processamento do arquivo - Arquivo enviado para um cointainer no Azure Blob Storage
3- Agente Foundry - O usuário interage com o agente, fornecendo o nome do cliente para enviar o e-mail
4- Ativação funcional  - O agente reconhece a intenção do usuário e chama a ação funcional
5- Ação Funcional - A função, codificada no foundry, utiliza o nome do cliente e o destino da viagem para criar o e-mail
6- E-mail enviado - Promoção de viagem enviada ao cliente
<img width="1405" height="861" alt="image" src="https://github.com/user-attachments/assets/b5e7e10a-26af-4507-ae65-25b07649a4b7" />


# ⚙️ Roteiro de Implementação e Passo a Passo
## 1- Configuração do azure
## 2- Preparação do Agente no Foundry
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
